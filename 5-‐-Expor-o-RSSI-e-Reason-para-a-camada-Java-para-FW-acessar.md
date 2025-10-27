# Monitoramento Periódico de RSSI e Armazenamento de Motivo de Desconexão (C++ com Leitura JNI)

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
    * Adicionado `#include "stack/include/hci_error_code.h"` no topo para `HCI_RSSI_INVALID`.
    * Adicionados os campos `alarm_t* rssi_poll_timer;` e `int8_t last_known_rssi;` à `struct tACL_CONN`.
    * Adicionado o campo `tHCI_REASON last_disconnect_reason;` à `struct tACL_CONN`.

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
    * Modificada a **implementação** de `void tACL_CONN::Reset()` para inicializar os novos campos:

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
    * **Includes Adicionados:**
        ```c++
        #include "osi/include/alarm.h"
        #include "btif/include/btif_dm.h"
        #include "btif/include/btif_api.h"
        #include "stack/include/btm_api_types.h" // tBTM_CMPL_EVT_DATA
        ```
    * **Nova Função:** Adicionada a função `static void btm_acl_rssi_result_cb(void* p_data)` que faz o `static_cast` para `tBTM_RSSI_RESULT*` e atualiza `p_acl->last_known_rssi`.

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

        tACL_CONN* p_acl = btm_acl_for_bda(bda, BT_TRANSPORT_BR_EDR); // Ajuste transport se necessário
        if (p_acl != nullptr && p_acl->in_use) {
           p_acl->last_known_rssi = rssi;
           LOG_INFO("SHAKKA_LOG: RSSI (via BTM CB) para %s: %d", bda.ToString().c_str(), rssi);
        } else {
                LOG_WARN("SHAKKA_LOG: Callback RSSI BTM recebido para ACL não encontrada/inativa: %s",
                bda.ToString().c_str());
               }
        }        
        ```
    * **Função Modificada:** `static void poll_rssi_cb(void* data)` agora chama `BTM_ReadRssi(p_acl->remote_addr, btm_acl_rssi_result_cb)` e reagenda `alarm_set`.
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
        ```c++
         // Dentro de btm_acl_created, no fluxo de nova conexão
         LOG_INFO("SHAKKA_LOG: ACL criada. Iniciando monitoramento periódico...");
         if (p_acl->rssi_poll_timer == nullptr) {
           p_acl->rssi_poll_timer = alarm_new("shakka.rssi_poll_timer");
         }
         alarm_set(p_acl->rssi_poll_timer, RSSI_POLL_INTERVAL_MS, poll_rssi_cb, p_acl);
        ```
    * **Função Modificada:** `btm_acl_disconnected` armazena `p_acl->last_disconnect_reason = reason;` e para o timer (`alarm_free(p_acl->rssi_poll_timer)`).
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
    * **Includes Adicionados:**
        ```c++
        #include "stack/include/btm_api.h" // Para BTM_ReadRssi e tBTM_STATUS
        #include "stack/acl/acl.h"      // Para tACL_CONN e btm_acl_for_bda
        #include "stack/include/hci_error_code.h"
        ```
    * **Nova Função JNI:** Adicionada `static jint getConnectedDeviceRssiNative(JNIEnv* env, [[maybe_unused]] jobject obj, jbyteArray address)` que usa `btm_acl_for_bda` e retorna `p_acl->last_known_rssi` ou `-127`:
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

              tACL_CONN* p_acl = btm_acl_for_bda(bd_addr, BT_TRANSPORT_BR_EDR); // Ajuste transport se necessario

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
    * **Novos Métodos:** Adicionadas as declarações:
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

## Alunos Responsáveis e Contribuições
|Aluno |Principais Contribuições | 
| -------- | -------- | 
|Matheus Fernandes Oliveira | Pesquisa, investigação, testes, implementação e documentação  |  