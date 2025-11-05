# Customização da UI da seção Bluetooth no Settings app

## **Objetivo Geral**

* Alterar o código do arquivo `connected_devices.xml` para implementar a tag `SwitchPreference` do botão que será responsável por ligar/desligar o recurso de monitoramento inteligente.

* Alterar o código da classe `ConnectedDeviceDashboardFragment.java` para implementar um método que irá confirmar que o botão switch está sendo reconhecido pela classe `.java`.

## **Metodologia**

A pesquisa para descobrir quais arquivos deveriam ser modificados foi realizada através da análise do código-fonte do LineageOS no GitHub.

Após o estudo, foi constatado que o arquivo responsável por renderizar a UI de dispositivos bluetooth conectados, é: `connected_devices.xml`, e o caminho para acessá-lo é: “~/aosp/packages/apps/Settings/res/xml/connected_devices.xml”.

Foi constatado também que o arquivo responsável pela interatividade da UI é:  `ConnectedDeviceDashboardFragment.java`, disponível pelo caminho: “~/aosp/packages/apps/Settings/src/com/android/settings/connecteddevice/ConnectedDeviceDashboardFragment.java”.

Com o conhecimento desses arquivos, foi iniciado o processo de implementação das alterações.

## **Resultados**

A alteração da UI connected_devices.xml consistiu em adicionar o seguinte código na estrutura do arquivo:

Imagem

A tag `SwitchPreference` implementa uma linha em uma lista de configurações, esta linha contém um título, fornecido no atributo `android:title`, um texto descritivo, fornecido no atributo `android:summary`, e um botão switch à direita, que o usuário pode interagir para alterar os estados entre ligado ou desligado (true/false). O atributo `android:key` serve para armazenar um valor que identificará unicamente este `SwitchPreference`, este identificador será utilizado pela classe Java responsável pela interatividade desse arquivo `.xml`.

Com isso, a UI passou a contar com um botão switch, que futuramente será responsável por ligar ou desligar a funcionalidade de monitoramento inteligente de dispositivos bluetooth. Abaixo é possível ver uma comparação da UI sem (à esquerda) e com (à direita) a alteração implementada.

A alteração da classe ConfirmarNomeDaClasse.java consistiu em adicionar o seguinte método na estrutura do arquivo:

No momento, as funções que o método “setupLeftBehindGlobalSwitch()” está exercendo são:

* Conectar o botão switch à classe Java, através do comando findPreference(), com o identificador único do switch no arquivo .xml sendo passado como parâmetro para o comando.

* Informar ao usuário, através de logs, quando ocorre uma mudança no valor do estado (“true” ou “false”) do botão switch. Essa operação é realizada pelo método “globalSwitch.setOnPreferenceChangeListener()”.

Assim, a classe passou a reconhecer as mudanças de estado do botão switch na UI e, futuramente, a partir dessas mudanças de estado, irá disparar funções que serão responsáveis por ligar ou desligar o monitoramento inteligente. Abaixo é possível ver os logs informando a mudança do estado do botão.

![Logs informando estado do botão](https://raw.githubusercontent.com/kidkmon/Hands-On-Bluetooth-01/refs/heads/main/wiki_imagens/WhatsApp%20Image%202025-10-10%20at%2019.44.34.jpeg)

***

# Monitoramento Periódico de RSSI e Armazenamento de Motivo de Desconexão (C++ com Leitura JNI)

Nota: A wiki para a captura de RSSI contínua de dispositivos Bluetooth no aosp, se encontra nessa [wiki](https://github.com/kidkmon/Hands-On-Bluetooth-01/wiki/3-%E2%80%90-Captura-de-RSSI-cont%C3%ADnua-de-Dispositivos-Bluetooth-no-AOSP)

## Objetivo Geral

1.  Monitorar periodicamente o valor de RSSI de um dispositivo Bluetooth conectado, registrando o valor no `logcat`.
2.  Armazenar internamente (na camada C++) o último valor de RSSI conhecido para a conexão.
3.  Armazenar internamente (na camada C++) o código HCI do motivo (`reason`) da última desconexão ocorrida para essa conexão.
4.  Expor esses valores armazenados (RSSI e Motivo) para a camada Java através de novas chamadas JNI, permitindo que aplicativos de sistema ou o próprio framework os consultem.

## Abordagem Implementada

Esta solução utiliza a API BTM (`Bluetooth Manager`) para gerenciar o fluxo assíncrono da leitura de RSSI:

1.  **Polling:** Um timer (`alarm_t`) é iniciado quando uma conexão ACL é estabelecida (`btm_acl_created`).
2.  **Requisição:** A cada disparo do timer (`poll_rssi_cb`), a função `BTM_ReadRssi` é chamada, solicitando o RSSI ao hardware e registrando um callback.
3.  **Callback e Armazenamento (RSSI):** Uma função de callback (`btm_acl_rssi_result_cb`) recebe o resultado assíncrono do `BTM_ReadRssi` e armazena o valor de RSSI em um novo campo (`last_known_rssi`) na estrutura `tACL_CONN` da conexão. Logs são gerados para indicar a atualização.
4.  **Armazenamento (Motivo):** Quando a desconexão ocorre, a função `btm_acl_disconnected` armazena o código HCI do motivo (`reason`) em um novo campo (`last_disconnect_reason`) na estrutura `tACL_CONN`.
5.  **Parada do Timer:** A função `btm_acl_disconnected` também é responsável por parar e liberar o timer de polling (`alarm_free`).
6.  **Acesso JNI:** Duas novas funções JNI (`getConnectedDeviceRssiNative` e `getDisconnectionReasonNative`) são criadas. Elas permitem que o código Java consulte os valores `last_known_rssi` e `last_disconnect_reason` armazenados na estrutura `tACL_CONN` correspondente a um endereço MAC.
7.  **Dependências de Compilação:** Modificações nos arquivos `Android.bp` são necessárias para garantir que os módulos C++ (`btif`, `stack`, `jni`) possam incluir os cabeçalhos uns dos outros e linkar com as bibliotecas necessárias (como `libnativehelper`).

## Modificações Detalhadas por Arquivo

### 1. Estrutura de Dados da Conexão (Stack C++)

* **Arquivo:** [`packages/modules/Bluetooth/system/stack/acl/acl.h`](https://github.com/kidkmon/Hands-On-Bluetooth-01/blob/1c2053cc30a60130a66c77e84c1a8cacee01852b/dev/packages/modules/Bluetooth/system/stack/acl/acl.h)
    * Este arquivo de cabeçalho (`.h`) define a estrutura C++ `tACL_CONN`, que é essencialmente o "objeto" que armazena todas as informações sobre uma conexão Bluetooth (ACL) ativa
    * Adicionado `#include "stack/include/hci_error_code.h"` no topo para `HCI_RSSI_INVALID`.
    * Adicionados os campos `alarm_t* rssi_poll_timer;` e `int8_t last_known_rssi;` à `struct tACL_CONN`. 
      * `alarm_t* rssi_poll_timer;` é um ponteiro para um timer. Cada conexão ACL terá seu próprio timer. Ele será usado para disparar a leitura de RSSI periodicamente.
      * `int8_t last_known_rssi;` é o campo de armazenamento para o RSSI. int8_t é um inteiro de 8 bits com sinal, que é o tipo perfeito para valores de RSSI (ex: -50, -80 dBm).
    * Adicionado o campo `tHCI_REASON last_disconnect_reason;` à `struct tACL_CONN`.
      * É o campo de armazenamento para o motivo da desconexão. `tHCI_REASON` armazena o código de erro HCI (ex: 0x08 para Timeout).

    ```c++
    // Em acl.h
    #include "stack/include/hci_error_code.h" // Adicionado
    #include "osi/include/alarm.h"
    // ...

    struct tACL_CONN {
      // ...
      alarm_t* rssi_poll_timer;       // Adicionado
      int8_t   last_known_rssi;       // Adicionado
      tHCI_REASON last_disconnect_reason; // Adicionado
      // ...
    };
    ```

* **Arquivo:** [`packages/modules/Bluetooth/system/stack/acl/acl.cc`](https://github.com/kidkmon/Hands-On-Bluetooth-01/blob/1c2053cc30a60130a66c77e84c1a8cacee01852b/dev/packages/modules/Bluetooth/system/stack/acl/acl.cc)
    * Implementa as funções definidas em `acl.h`. A modificação é na função `Reset()`, que é chamada para "limpar" e inicializar uma estrutura `tACL_CONN `(seja para uma nova conexão ou ao reciclar a estrutura).
    * Modificada a **implementação** de `void tACL_CONN::Reset()` para inicializar os novos campos:
      * `last_known_rssi = -127;`: Inicializa o RSSI com -127 (`HCI_RSSI_INVALID`). Isso indica que nenhum valor de RSSI foi lido ainda para esta conexão.
      * `rssi_poll_timer = nullptr;`: Inicializa o ponteiro do timer como nulo. Isso indica que nenhum timer foi alocado para esta conexão ainda.
      * `last_disconnect_reason = HCI_SUCCESS;`: Inicializa o motivo da desconexão com `HCI_SUCCESS `(valor 0x00). Isso significa "sem erro" e é um bom valor padrão antes que qualquer desconexão ocorra.
    ```c++
    // Em acl.cc
    void tACL_CONN::Reset() {
      // ...
      last_known_rssi = -127; // HCI_RSSI_INVALID
      rssi_poll_timer = nullptr;
      last_disconnect_reason = HCI_SUCCESS;
      // ...
    }
    ```

### 2. Lógica do Loop e Armazenamento (C++)

* **Arquivo:** [`packages/modules/Bluetooth/system/stack/acl/btm_acl.cc`](https://github.com/kidkmon/Hands-On-Bluetooth-01/blob/1c2053cc30a60130a66c77e84c1a8cacee01852b/dev/packages/modules/Bluetooth/system/stack/acl/btm_acl.cc)
    * Gerencia o ciclo de vida da conexão ACL (criação, desconexão) e é onde a lógica de polling e armazenamento é de fato implementada.
    * **Includes Adicionados:**
        ```c++
        #include "osi/include/alarm.h"
        #include "btif/include/btif_dm.h"
        #include "btif/include/btif_api.h"
        #include "stack/include/btm_api_types.h" // tBTM_CMPL_EVT_DATA
        ```
    * **Nova Função:** Adicionada a função `static void btm_acl_rssi_result_cb(void* p_data)` que faz o `static_cast` para `tBTM_RSSI_RESULT*` e atualiza `p_acl->last_known_rssi`.
      * `btm_acl_rssi_result_cb` é uma função de callback. Ela é chamada pela pilha Bluetooth depois que a leitura de RSSI do hardware é concluída.
      * `tBTM_RSSI_RESULT* p_rssi_result = static_cast<tBTM_RSSI_RESULT*>(p_data);` converte o dado genérico `void*` para a estrutura `tBTM_RSSI_RESULT`, que contém o status da operação, o MAC (bda) e o valor do RSSI.
      * `tACL_CONN* p_acl = btm_acl_for_bda(bda, BT_TRANSPORT_BR_EDR);` encontra a estrutura da conexão (`tACL_CONN`) que corresponde ao MAC (bda) retornado no callback.
      * `p_acl->last_known_rssi = rssi;` pega o valor de rssi lido do hardware e o armazena no campo `last_known_rssi` em acl.h.
      * `LOG_INFO("SHAKKA_LOG: ...")`: log customizado para depuração, permitindo ver no logcat que o valor foi atualizado.

        ```c++
        // Callback que recebe o resultado do BTM_ReadRssi
        static void btm_acl_rssi_result_cb(void* p_data) { // <-- Parâmetro void*
        // Faz o cast para o tipo DENTRO da função
        tBTM_RSSI_RESULT* p_rssi_result = static_cast<tBTM_RSSI_RESULT*>(p_data);
  
        // Verifica o ponteiro APÓS o cast
        if (p_rssi_result == nullptr) {
           LOG_WARN("SHAKKA_LOG: Callback RSSI BTM recebeu dados nulos (após cast).");
           return;
        }

        // Acessa os dados via p_rssi_result
        if (p_rssi_result->status != HCI_SUCCESS) {
           LOG_WARN("SHAKKA_LOG: Falha ao ler RSSI via BTM_ReadRssi. Status: %d",
                 p_rssi_result->status);
           return;
        }

        const RawAddress& bda = p_rssi_result->rem_bda;
        int8_t rssi = p_rssi_result->rssi;

        tACL_CONN* p_acl = btm_acl_for_bda(bda, BT_TRANSPORT_BR_EDR);
        if (p_acl != nullptr && p_acl->in_use) {
           p_acl->last_known_rssi = rssi;
           LOG_INFO("SHAKKA_LOG: RSSI (via BTM CB) para %s: %d", bda.ToString().c_str(), rssi);
        } else {
                LOG_WARN("SHAKKA_LOG: Callback RSSI BTM recebido para ACL não encontrada/inativa: %s",
                bda.ToString().c_str());
               }
        }        
        ```
    * **Função Modificada:** `static void poll_rssi_cb(void* data)` chama `BTM_ReadRssi(p_acl->remote_addr, btm_acl_rssi_result_cb)` e reagenda `alarm_set`.
      * `poll_rssi_cb` é a função que o timer chama periodicamente (a cada RSSI_POLL_INTERVAL_MS).
      * `tBTM_STATUS status = BTM_ReadRSSI(...)` inicia a solicitação de leitura de RSSI. Ela diz à pilha para ler o RSSI do dispositivo (`p_acl->remote_addr`) e, quando tiver o resultado, chama a `função btm_acl_rssi_result_cb`.
      * `alarm_set(...)` reagenda o timer. É o que cria o loop periódico. Assim que a solicitação é feita, o timer é configurado para chamar esta mesma função (`poll_rssi_cb`) novamente após o intervalo definido.

        ```c++
            static void poll_rssi_cb(void* data) {
            tACL_CONN* p_acl = static_cast<tACL_CONN*>(data);

            if (p_acl == nullptr || !p_acl->in_use) {
                LOG_INFO("SHAKKA_LOG: poll_rssi_cb - Conexão ACL não existe mais, parando poll.");
                return;
            }

            LOG_INFO("SHAKKA_LOG: Solicitando RSSI via BTM_ReadRssi para %s",
                    p_acl->remote_addr.ToString().c_str());

            tBTM_STATUS status = BTM_ReadRSSI(p_acl->remote_addr, btm_acl_rssi_result_cb);

            if (status != BTM_CMD_STARTED && status != BTM_SUCCESS) {
                LOG_WARN("SHAKKA_LOG: Falha ao iniciar BTM_ReadRssi, status: %d", status);
            }

            alarm_set(p_acl->rssi_poll_timer, RSSI_POLL_INTERVAL_MS, poll_rssi_cb, p_acl);
            }
        ```
    * **Função da [wiki 3](https://github.com/kidkmon/Hands-On-Bluetooth-01/wiki/3-%E2%80%90-Captura-de-RSSI-cont%C3%ADnua-de-Dispositivos-Bluetooth-no-AOSP) sem alterações:** `btm_acl_created` inicia o timer (`alarm_set(..., poll_rssi_cb, ...)`).
      * `btm_acl_created` é chamada quando uma nova conexão é estabelecida.
      * `if (p_acl->rssi_poll_timer == nullptr)` verifica se o timer já foi alocado (para evitar vazamento de memória).
      * `p_acl->rssi_poll_timer = alarm_new(...)` aloca um novo objeto de timer.
      * `alarm_set(...)` inicia o timer pela primeira vez. Agenda a primeira chamada para `poll_rssi_cb` (que então se reagendará).

        ```c++
         // Dentro de btm_acl_created, no fluxo de nova conexão
         LOG_INFO("SHAKKA_LOG: ACL criada. Iniciando monitoramento periódico...");
         if (p_acl->rssi_poll_timer == nullptr) {
           p_acl->rssi_poll_timer = alarm_new("shakka.rssi_poll_timer");
         }
         alarm_set(p_acl->rssi_poll_timer, RSSI_POLL_INTERVAL_MS, poll_rssi_cb, p_acl);
        ```
    * **Função Modificada:** `btm_acl_disconnected` armazena `p_acl->last_disconnect_reason = reason;` e para o timer (`alarm_free(p_acl->rssi_poll_timer)`).
      * `btm_acl_disconnected` é chamada quando uma conexão é encerrada.
      * `p_acl->last_disconnect_reason = reason;` pega o reason (0x08) passado para a função e o armazena no campo `last_disconnect_reason` em `acl.h`.
      * `alarm_free(p_acl->rssi_poll_timer);` para o timer e libera sua memória. Sem isso, o timer continuaria tentando rodar para uma conexão que não existe mais, causando erros (`crash`).

        ```c++
        void btm_acl_disconnected(tHCI_STATUS status, uint16_t handle,
                                tHCI_REASON reason) {
        tACL_CONN* p_acl = internal_.acl_get_connection_from_handle(handle);
        
        if (p_acl != nullptr) {
          // Armazena o motivo
          p_acl->last_disconnect_reason = reason;
            LOG_INFO("SHAKKA_LOG: Armazenando motivo 0x%02x para %s", reason,
                    p_acl->remote_addr.ToString().c_str());
          // Para o timer periódico          
          if (p_acl->rssi_poll_timer != nullptr) {
            LOG_INFO("SHAKKA_LOG: ACL desconectada. Parando monitoramento RSSI para %s.",
                    p_acl->remote_addr.ToString().c_str());
            alarm_free(p_acl->rssi_poll_timer);
            p_acl->rssi_poll_timer = nullptr;
          }
          // Log final com detalhes da desconexão
          LOG_INFO("SHAKKA_LOG: Desconexão completa. Handle: 0x%04x, Status: %d, Reason: 0x%02x (%s)",
                    handle, status, reason, hci_reason_code_text(reason).c_str());

        } else {
          log::warn("SHAKKA_LOG: Nao foi possivel encontrar ACL ativa para handle {}", handle);
        }
          // ...
        }
        ```
    * **Função Limpa:** `btm_read_rssi_complete` e `btm_acl_removed` tiveram o log `SHAKKA_LOG` removido/comentado, no caso das modificações feitas em `btm_acl_removed`, elas foram movidas para `btm_acl_disconnected`.

### 3. Ponte JNI para Leitura dos Valores (JNI C++)

* **Arquivo:** [`packages/modules/Bluetooth/android/app/jni/com_android_bluetooth_btservice_AdapterService.cpp`](https://github.com/kidkmon/Hands-On-Bluetooth-01/blob/1c2053cc30a60130a66c77e84c1a8cacee01852b/dev/packages/modules/Bluetooth/android/app/jni/com_android_bluetooth_btservice_AdapterService.cpp)
    * É a "ponte" entre o código C++ (nativo) e o código Java do Android. JNI (Java Native Interface) permite que o Java chame funções C++ e vice-versa.
    * **Includes Adicionados:**
        ```c++
        #include "stack/include/btm_api.h" // Para BTM_ReadRssi e tBTM_STATUS
        #include "stack/acl/acl.h"      // Para tACL_CONN e btm_acl_for_bda
        #include "stack/include/hci_error_code.h"
        ```
    * **Nova Função JNI:** Adicionada `static jint getConnectedDeviceRssiNative(JNIEnv* env, [[maybe_unused]] jobject obj, jbyteArray address)` que usa `btm_acl_for_bda` e retorna `p_acl->last_known_rssi` ou `-127`:
      * `getConnectedDeviceRssiNative` é a implementação C++ de uma função native do Java.
      * `RawAddress bd_addr; ... FromOctets(...)` converte o endereço MAC de `byte[]` (formato Java) para `RawAddress` (formato C++ da pilha Bluetooth).
      * `tACL_CONN* p_acl = btm_acl_for_bda(...)` encontra a estrutura da conexão C++ ativa para esse MAC.
      * `if (p_acl != nullptr && p_acl->in_use)` verifica se a conexão de fato existe e está ativa.
      * `return static_cast<jint>(p_acl->last_known_rssi);` lê o valor `last_known_rssi` (que foi armazenado pelo `callback`) e o retorna para o Java como um `jint` (inteiro Java).

        ```c++
          static jint getConnectedDeviceRssiNative(JNIEnv* env, [[maybe_unused]] jobject obj, jbyteArray address) {
              CallbackEnv sCallbackEnv(__func__);
              if (!sCallbackEnv.valid()) return -127; // Valor de erro

              // Converte jbyteArray para RawAddress
              RawAddress bd_addr;
              jbyte* addr = env->GetByteArrayElements(address, NULL);
              if (addr == nullptr) {
                log::error("SHAKKA_LOG JNI: Falha ao obter bytes do endereço");
                return -127; // Erro
              }
              bd_addr.FromOctets(reinterpret_cast<const uint8_t*>(addr));
              env->ReleaseByteArrayElements(address, addr, JNI_ABORT); // Libera memoria

              // encontra a conexao ACL
              tACL_CONN* p_acl = btm_acl_for_bda(bd_addr, BT_TRANSPORT_BR_EDR);

              // retorna o valor cacheado ou erro
              if (p_acl != nullptr && p_acl->in_use) {
                  log::info("SHAKKA_LOG JNI: Retornando RSSI cacheado %d para %s",
                            p_acl->last_known_rssi, bd_addr.ToString().c_str());
                  return static_cast<jint>(p_acl->last_known_rssi);
              }

              log::warn("SHAKKA_LOG JNI: Nao foi encontrada conexao ACL ativa para %s",
                        bd_addr.ToString().c_str());
              return -127; // Valor de erro
          }
        ```
    * **Nova Função JNI:** Adicionada `static jint getDisconnectionReasonNative(JNIEnv* env, [[maybe_unused]] jobject obj, jbyteArray address)` que usa `btm_acl_for_bda` e retorna `p_acl->last_disconnect_reason` ou `-1`:
      * `getDisconnectionReasonNative` é similar à anterior, mas para o motivo da desconexão.
      * `if (p_acl != nullptr)`: essa verificação não inclui `&& p_acl->in_use`. Isso é para poder ler o motivo da desconexão depois que o dispositivo já se desconectou (quando `in_use` seria false).
      * `return static_cast<jint>(p_acl->last_disconnect_reason);` lê o valor `last_disconnect_reason` (armazenado em `btm_acl_disconnected`) e o retorna para o Java.

        ```c++
              static jint getDisconnectionReasonNative(JNIEnv* env, [[maybe_unused]] jobject obj, jbyteArray address) {
              CallbackEnv sCallbackEnv(__func__);
              if (!sCallbackEnv.valid()) return -1; // Erro generico

              RawAddress bd_addr;
              jbyte* addr = env->GetByteArrayElements(address, NULL);
              if (addr == nullptr) {
                log::error("SHAKKA_LOG JNI: Falha ao obter bytes do endereço (getReason)");
                return -1;
              }
              bd_addr.FromOctets(reinterpret_cast<const uint8_t*>(addr));
              env->ReleaseByteArrayElements(address, addr, JNI_ABORT);

              tACL_CONN* p_acl = btm_acl_for_bda(bd_addr, BT_TRANSPORT_BR_EDR);

              if (p_acl != nullptr) { // Nao precisa checar in_use, queremos o ultimo motivo
                  log::info("SHAKKA_LOG JNI: Retornando motivo %d para %s",
                            p_acl->last_disconnect_reason, bd_addr.ToString().c_str());
                  return static_cast<jint>(p_acl->last_disconnect_reason);
              }

              log::warn("SHAKKA_LOG JNI: Nao foi encontrada conexao ACL (getReason) para %s",
                        bd_addr.ToString().c_str());
              return -1; // Indica que nao achou o registro
          }
        ```

    * **Registro JNI:** Adicionadas as entradas para `getConnectedDeviceRssiNative` e `getDisconnectionReasonNative` no array `methods` dentro de `register_com_android_bluetooth_btservice_AdapterService`:
      * `register_com_android_bluetooth_btservice_AdapterService` é o "registro" que diz à Máquina Virtual Java (JVM) quais funções C++ correspondem a quais declarações native do Java.
      * `{"getConnectedDeviceRssiNative", "([B)I", ...}` mapeia o método Java `getConnectedDeviceRssiNative` (que recebe um array de bytes [B e retorna um inteiro I) para a função C++ `getConnectedDeviceRssiNative`.
      * `{"getDisconnectionReasonNative", "([B)I", ...}` faz o mesmo mapeamento para a função de motivo de desconexão.

        ```c++
        int register_com_android_bluetooth_btservice_AdapterService(JNIEnv* env) {
        const JNINativeMethod methods[] = {
            // ...
            {"getConnectedDeviceRssiNative", "([B)I", (void*)getConnectedDeviceRssiNative},
            {"getDisconnectionReasonNative", "([B)I", (void*)getDisconnectionReasonNative},
        };
        ```

### 4. Declarações Nativas (Java Framework)

* **Arquivo:** [`packages/modules/Bluetooth/android/app/src/com/android/bluetooth/btservice/AdapterNativeInterface.java`](https://github.com/kidkmon/Hands-On-Bluetooth-01/blob/1c2053cc30a60130a66c77e84c1a8cacee01852b/dev/packages/modules/Bluetooth/android/app/src/com/android/bluetooth/btservice/AdapterNativeInterface.java)
    * É onde os métodos native são declarados. Ele informa ao compilador Java que os métodos existem, mas sua implementação está em código nativo (C++).
    * **Novos Métodos:** Adicionadas as declarações:
      * `public native int getConnectedDeviceRssiNative(byte[] address);` declara a função no lado Java. O nome e a assinatura (byte[] como entrada, int como saída) devem corresponder exatamente ao que foi registrado no JNI.
      *` public native int getDisconnectionReasonNative(byte[] address);` da mesma forma, declara a função para obter o motivo da desconexão.

        ```java
        public native int getConnectedDeviceRssiNative(byte[] address);
        public native int getDisconnectionReasonNative(byte[] address);
        ```

### 5. Sistema de Compilação (Build System)

* **Arquivo:** [`packages/modules/Bluetooth/system/btif/Android.bp`](https://github.com/kidkmon/Hands-On-Bluetooth-01/blob/1c2053cc30a60130a66c77e84c1a8cacee01852b/dev/packages/modules/Bluetooth/system/btif/Android.bp)
    * O bloco `cc_library_static { name: "libbtif-core", ... }` foi modificado para incluir dependências necessárias para compilar após a inclusão dos headers JNI (mesmo que indiretamente):
        * `include_dirs: btifCommonIncludes + ["packages/modules/Bluetooth/android/app/jni"]`
        * `header_libs: ["libbluetooth_headers", "libnativehelper_header_only", "jni_headers"]`
        * `shared_libs: ["libaaudio", "libnativehelper"]` dentro de `target: { android: { ... } }`

## Testes

1.  **Monitorando os Logs:** `adb logcat | grep 'SHAKKA_LOG'`
    * O log `SHAKKA_LOG: Solicitando RSSI via BTM_ReadRssi...` seguido por `SHAKKA_LOG: RSSI (via BTM CB) para ...: [VALOR]` periodicamente.
    * Ao desconectar, `SHAKKA_LOG: Armazenando motivo 0x08...` e `SHAKKA_LOG: Desconexão completa... Reason: 0x08...`.

## Evidências:

[logs do teste:](logs/logcatRSSI_JNI.txt)

```
10-23 14:18:46.854  2822  2984 I btm_acl : packages/modules/Bluetooth/system/stack/acl/btm_acl.cc:2604 - btm_acl_disconnected: SHAKKA_LOG: Armazenando motivo 0x08 para f8:ab:e5:3c:1c:e2
10-23 14:18:46.854  2822  2984 I btm_acl : packages/modules/Bluetooth/system/stack/acl/btm_acl.cc:2609 - btm_acl_disconnected: SHAKKA_LOG: ACL desconectada. Parando monitoramento RSSI para f8:ab:e5:3c:1c:e2.
10-23 14:18:46.854  2822  2984 I btm_acl : packages/modules/Bluetooth/system/stack/acl/btm_acl.cc:2614 - btm_acl_disconnected: SHAKKA_LOG: Desconexão completa. Handle: 0x0001, Status: 0, Reason: 0x08 (HCI_ERR_CONNECTION_TOUT)
```