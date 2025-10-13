# Habilitando o Log Contínuo de RSSI no AOSP

## Objetivo Geral

Modificar o código-fonte do Android (AOSP/LineageOS) para que o sistema operacional gere logs contínuos (`logcat`) contendo o valor de RSSI de um dispositivo Bluetooth ativamente conectado.

## Problema

Por padrão, as compilações de produção do Android não registram o valor de RSSI de uma conexão ativa nos logs principais. Ferramentas como `dumpsys bluetooth_manager` e `logcat` geralmente não fornecem essa informação em tempo real para conexões de áudio (A2DP), pois essa prática é desativada para economizar bateria e reduzir a verbosidade dos logs. Esta modificação reativa essa funcionalidade no nível mais baixo da pilha Bluetooth

## Metodologia

Esta abordagem envolve a modificação direta do código-fonte da pilha Bluetooth do AOSP. 

## Investigação Inicial

A primeira abordagem foi investigar o código-fonte em busca de funções que já existissem para lidar com a leitura de RSSI, mas que pudessem estar desativadas. Uma busca recursiva (`grep`) pelo termo "ReadRssi" revelou uma pista promissora no arquivo da camada de compatibilidade (shim) da pilha Bluetooth.

**Arquivo:** `packages/modules/Bluetooth/system/main/shim/acl.cc`

Dentro deste arquivo, a seguinte função foi encontrada:
```cpp
void OnReadRssiComplete(uint8_t /* rssi */) override {
  LOG_INFO("UNIMPLEMENTED");
}
```
A presença de `LOG_INFO("UNIMPLEMENTED")` indicava que o 'trigger' para o evento existia, mas nenhuma lógica estava sendo executada. A primeira tentativa de modificação foi substituir essa linha para imprimir o valor de RSSI.

```cpp
// Em shim/acl.cc
void OnReadRssiComplete(uint8_t rssi) override { // Parâmetro "rssi" foi descomentado
  LOG_INFO("SHAKKA_LOG: OnReadRssiComplete -> rssi:%d", static_cast<int8_t>(rssi));
}
```

Após compilar e instalar uma ROM com essa alteração, os testes mostraram que nenhum log era gerado.

Conclusão da Investigação: Embora a função existisse, o sistema operacional não a estava chamando por padrão para uma conexão de áudio ativa. A simples "ativação" do log não era suficiente. Isso provou que era necessário criar um mecanismo ativo (um gatilho) para solicitar periodicamente o valor de RSSI ao hardware, o que levou à solução final.

## Implementação

A solução consistiu em criar um timer periódico que é iniciado quando um dispositivo se conecta e interrompido quando ele se desconecta. A cada disparo do timer, ele solicita ao hardware o valor de RSSI da conexão, e uma função modificada imprime esse valor no `logcat`.

As modificações se concentraram em dois arquivos principais:
* `packages/modules/Bluetooth/system/stack/acl/acl.h`
* `packages/modules/Bluetooth/system/stack/acl/btm_acl.cc`

### 1. Modificar a Estrutura de Dados da Conexão (`acl.h`)

Para que cada conexão Bluetooth possa ter seu próprio timer de monitoramento, adicionamos um ponteiro de `alarm_t` à estrutura de dados principal que representa uma conexão (a `struct tACL_CONN`).

**Arquivo:** `packages/modules/Bluetooth/system/stack/acl/acl.h`

```cpp
  // ... vários campos que já existiam na estrutura ...
  bool                in_use;

  // linha adicionada
  alarm_t* rssi_poll_timer;

  RawAddress          remote_addr;
  // ... o resto dos campos que já existem ...
};
```

### 2. Implementar a Lógica do Loop (btm_acl.cc)

Este arquivo contém toda a lógica para criar, executar, imprimir e destruir nosso loop.

Arquivo: `packages/modules/Bluetooth/system/stack/acl/btm_acl.cc`

**A.** Adicionar o #include do Timer
No topo do arquivo, incluímos a definição de alarm_t e suas funções.

```cpp
#include "osi/include/alarm.h"
```

**B.** Criar a Função de Callback do Loop
Esta nova função é o coração do monitoramento. Ela pede o RSSI e se reagenda para a próxima execução.

```cpp
// intervalo de monitoramento em milissegundos (aqui, 5 segundos)
#define RSSI_POLL_INTERVAL_MS 5000

// esta é a função que o nosso timer vai chamar repetidamente
static void poll_rssi_cb(void* data) {
  tACL_CONN* p_acl = static_cast<tACL_CONN*>(data);

  // verificação de segurança: se a conexão não existe mais, pare.
  if (p_acl == nullptr || !p_acl->in_use) {
    LOG_INFO("SHAKKA_LOG: poll_rssi_cb - Conexão ACL não existe mais, parando o monitoramento.");
    return;
  }

  // usa o comando de envio direto para o hardware com o handle da conexão
  LOG_INFO("SHAKKA_LOG: Monitorando RSSI para handle 0x%04x", p_acl->hci_handle);
  btsnd_hcic_read_rssi(p_acl->hci_handle);

  // reagenda o timer para a próxima execução, criando o loop
  alarm_set(p_acl->rssi_poll_timer, RSSI_POLL_INTERVAL_MS, poll_rssi_cb, p_acl);
}
```

**C.** Modificar `btm_acl_created` para Iniciar o Loop

Editamos a função que é chamada quando uma conexão é criada para que ela dê início ao nosso timer.

```cpp
void btm_acl_created(...) { // A função original completa
  // ... (início da função original)

  LOG_INFO(
      "SHAKKA_LOG: ACL criada. Iniciando monitoramento periódico de RSSI para %s.",
      bda.ToString().c_str());
  if (p_acl->rssi_poll_timer == nullptr) {
    p_acl->rssi_poll_timer = alarm_new("shakka.rssi_poll_timer");
  }
  alarm_set(p_acl->rssi_poll_timer, RSSI_POLL_INTERVAL_MS, poll_rssi_cb, p_acl);
  
  // ... (resto da função original)
}
```

**D.** Modificar btm_acl_removed para Parar o Loop

É crucial parar o timer quando o dispositivo se desconecta para evitar erros e consumo de bateria.

```cpp
void btm_acl_removed(uint16_t handle) {
  // ... (início da função original)
  if (p_acl != nullptr && p_acl->rssi_poll_timer != nullptr) {
    LOG_INFO(
        "SHAKKA_LOG: ACL removida. Parando monitoramento de RSSI para %s.",
        p_acl->remote_addr.ToString().c_str());
    alarm_free(p_acl->rssi_poll_timer);
    p_acl->rssi_poll_timer = nullptr;
  }

  // ... (resto da função original)
}
```

**E.** Modificar btm_read_rssi_complete para imprimir o Log

Finalmente, a função que recebe a resposta do hardware é modificada para extrair os dados corretamente e imprimi-los com nosso prefixo.

```cpp
void btm_read_rssi_complete(uint8_t* p, uint16_t evt_len) {
  if (evt_len < 4) {
      LOG_ERROR("SHAKKA_LOG: Pacote de resposta de RSSI muito curto!");
      return;
  }
  uint8_t status = p[0];
  uint16_t handle = p[1] | (p[2] << 8);
  int8_t rssi = (int8_t)p[3];
  LOG_INFO("SHAKKA_LOG: btm_read_rssi_complete -> handle:0x%04x, status:%d, rssi:%d",
           handle, status, rssi);

  // ... (resto do código original da função)
}
```

### 3. Verificação e Resultados (Evidências)

Com o dispositivo reiniciado e o periférico Bluetooth conectado, o monitoramento pode ser verificado com o logcat, filtrando pelo prefixo para facilitar achar os logs.

Comando: `adb logcat | grep 'SHAKKA_LOG'`

**Resultados:**

Ao iniciar a conexão:

<img width="958" height="306" alt="image" src="https://github.com/user-attachments/assets/c0c73678-841c-4c78-a5ea-d39ff5198bc6" />

Ao encerrar a conexão:

<img width="958" height="66" alt="image" src="https://github.com/user-attachments/assets/7b3225a8-d49a-40c0-b436-8224c9374f65" />

### Arquivos

[dev/packages/modules/Bluetooth/system/main/shim/acl.cc](https://github.com/kidkmon/Hands-On-Bluetooth-01/blob/main/dev/packages/modules/Bluetooth/system/main/shim/acl.cc)

[dev/packages/modules/Bluetooth/system/stack/acl/btm_acl.cc](https://github.com/kidkmon/Hands-On-Bluetooth-01/blob/main/dev/packages/modules/Bluetooth/system/stack/acl/btm_acl.cc)

[dev/packages/modules/Bluetooth/system/stack/acl/acl.h](https://github.com/kidkmon/Hands-On-Bluetooth-01/blob/main/dev/packages/modules/Bluetooth/system/stack/acl/acl.h)

## Conclusão

Com estas modificações, o sistema operacional passa a monitorar ativamente a força do sinal de qualquer dispositivo conectado, fornecendo dados para depuração de conectividade que antes estavam inacessíveis nos logs padrão do sistema. Assim, facilitando a futura implementação da lógica para o esquecimento do dispositivo Bluetooth. O método garante que o monitoramento seja iniciado e interrompido de forma segura, acompanhando o ciclo de vida da conexão.

## Alunos Responsáveis e Contribuições
|Aluno |Principais Contribuições | 
| -------- | -------- | 
|Matheus Fernandes Oliveira | Pesquisa, investigação, testes, implementação e documentação  |  