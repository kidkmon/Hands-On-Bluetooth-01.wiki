# Criação de um SystemService para ler as informações enviadas para a JNI e disparar a notificação

**Objetivo:** Criar um serviço persistente no processo com.android.bluetooth para consumir os dados da JNI e disparar notificações.

**Status:** Em Andamento (Enfrentando Desafios)

## Criação do Serviço de Notificação

**Arquivo (Novo):** [`packages/modules/Bluetooth/android/app/src/com/android/bluetooth/btservice/DisconnectNotificationService.java`](https://github.com/kidkmon/Hands-On-Bluetooth-01/blob/a72578344c7dc41943b0718c4c458b17e395fe00/dev/packages/modules/Bluetooth/android/app/src/com/android/bluetooth/btservice/DisconnectNotificationService.java)

* Um Service é criado.
* No `onCreate()`, ele inicializa o `NotificationManager`, cria um `NotificationChannel`, e obtém a instância da `AdapterNativeInterface`.
* No `onStartCommand()`, ele registra um `BroadcastReceiver` (`mDisconnectReceiver`) para ouvir a ação `BluetoothDevice.ACTION_ACL_DISCONNECTED`.
* O `onReceive()` do receiver:
  * Verifica uma `SystemProperty `(`persist.bluetooth.disconnect_notify.enabled`) para ver se a feature está ativa.
  * Chama `mNativeInterface.getDisconnectionReasonNative(...)`.
  * Se `reason == HCI_REASON_CONNECTION_TIMEOUT` (0x08), ele chama `sendDisconnectNotification()`.

## Ativação do Serviço

**Arquivo (Modificado):** [`packages/modules/Bluetooth/android/app/src/com/android/bluetooth/btservice/AdapterService.java`](https://github.com/kidkmon/Hands-On-Bluetooth-01/blob/a72578344c7dc41943b0718c4c458b17e395fe00/dev/packages/modules/Bluetooth/android/app/src/com/android/bluetooth/btservice/AdapterService.java)

* Para garantir que o `DisconnectNotificationService` inicie junto com o Bluetooth, uma chamada `startService` foi adicionada ao `onCreate` do `AdapterService`

```java
 Log.i(TAG, "SHAKKA_LOG: AdapterService.onCreate() - PRESTES A INICIAR DisconnectNotificationService com Ação...");
 // Usa a action para iniciar o servico
 Intent intent = new Intent(DisconnectNotificationService.ACTION_START_MONITORING);
 // Define explicitamente a classe do servico
 intent.setClass(this, DisconnectNotificationService.class);
 startService(intent);
 Log.i(TAG, "SHAKKA_LOG: AdapterService.onCreate() - DEPOIS DE INICIAR DisconnectNotificationService");
```

## Registro do Serviço e Permissões (Manifest)

* `android:process="@string/process"`: Garante que o serviço rode no mesmo processo do AdapterService.
* `android:foregroundServiceType="connectedDevice"`: chamada startForeground().

**Arquivo (Modificado):** [`packages/modules/Bluetooth/android/app/AndroidManifest.xml`](https://github.com/kidkmon/Hands-On-Bluetooth-01/blob/a72578344c7dc41943b0718c4c458b17e395fe00/dev/packages/modules/Bluetooth/android/app/AndroidManifest.xml)

```java
<uses-permission android:name="android.permission.FOREGROUND_SERVICE"/>
```

```java
<service android:process="@string/process"
    android:name="com.android.bluetooth.btservice.DisconnectNotificationService"
    android:label="Disconnect Notification"
    android:foregroundServiceType="connectedDevice"
    android:exported="true"
    android:permission="android.permission.BLUETOOTH_PRIVILEGED">
    <intent-filter>
       <action android:name="com.android.bluetooth.btservice.action.START_MONITORING" />
    </intent-filter>
</service>
```

## Desafios na Implementação do Serviço Java

A implementação do `DisconnectNotificationService` apresentou uma série de desafios complexos de integração com o sistema Android 14, exigindo múltiplas iterações de depuração e mudanças de arquitetura.

### Desafio 1: Falha de Permissão `FOREGROUND_SERVICE`

* **Problema:** O serviço, ao ser iniciado pelo `AdapterService`, dava um erro.
* **Log de Erro:**
    ```log
    11-12 13:49:13.441  2561  2561 E DisconnectNotificationService: SHAKKA_LOG: FALHA ao chamar startForeground()
    11-12 13:49:13.441  2561  2561 E DisconnectNotificationService: java.lang.SecurityException: Permission Denial: startForeground from pid=2561, uid=1002 requires android.permission.FOREGROUND_SERVICE
    ```
* **Diagnóstico:** O `ActivityManager` estava negando a chamada `startForeground()` porque o `Bluetooth.apk` (UID 1002) não tinha a permissão `android.permission.FOREGROUND_SERVICE` concedida.
* **O Paradoxo:** As modificações no `AndroidManifest.xml` (para *pedir* a permissão) foram feitas, mas o erro persistiu
* **Causa Raiz:** O `Bluetooth.apk` é um **APEX** (Android Pony EXpress). Para apps de sistema privilegiados e APEXes, não basta *pedir* a permissão no `AndroidManifest.xml`; ela deve ser *explicitamente concedida* em um arquivo de configuração de permissões do sistema.
* **Solução (Concessão de Permissão):**
    1.  **Arquivo:** `packages/modules/Bluetooth/android/app/AndroidManifest.xml`
        * Adicionadas as permissões de "pedido":
        ```xml
        <uses-permission android:name="android.permission.FOREGROUND_SERVICE"/>
        <uses-permission android:name="android.permission.FOREGROUND_SERVICE_CONNECTED_DEVICE"/>
        ```
    2.  **Arquivo:** `packages/modules/Bluetooth/apex/permissions/com.android.bluetooth.xml` (O arquivo de permissão do APEX)
        * Adicionadas as permissões de "concessão":
        ```xml
        <privapp-permissions package="com.android.bluetooth">
            <!-- ... (outras permissões) ... -->
            <permission name="android.permission.FOREGROUND_SERVICE"/>
            <permission name="android.permission.FOREGROUND_SERVICE_CONNECTED_DEVICE"/>
        </privapp-permissions>
        ```
* **Resultado:** Após compilar, o `SecurityException` desapareceu.

### Desafio 2: Notificação "Hello World" Não Aparecia

* **Problema:** O `SecurityException` foi resolvido e o log `SHAKKA_LOG` confirmava que `startForeground()` estava sendo chamado, mas a notificação "Hello World" (usada para o `startForeground`) não aparecia.
* **Diagnóstico:** O `NotificationManager` estava descartando silenciosamente a notificação. O método `setSmallIcon()` requer um ícone de "barra de status" (ex: um drawable vetorial branco/transparente), mas estava sendo usado um ícone de "launcher" (`R.mipmap.bt_share`), que é inválido para `setSmallIcon`.
* **Solução:** Alterar o ícone em `DisconnectNotificationService.java` para um ícone de status padrão do sistema.
    ```java
    // Em sendHelloWorldNotification() e sendDisconnectNotification()
    int icon = android.R.drawable.stat_sys_data_bluetooth;
    ```
* **Resultado:** A notificação "Hello World" apareceu. O serviço foi confirmado como 100% funcional, rodando em primeiro plano e com permissão para enviar notificações.

---

## Mudança de Arquitetura (A Solução do "Singleton")

Com o serviço rodando, o próximo desafio foi acionar a lógica de notificação.

* **Problema Inicial:** A abordagem original de usar um `BroadcastReceiver` (ouvindo `ACTION_ACL_DISCONNECTED`) falhou. Os logs mostraram que o `onReceive()` nunca era chamado.
* **Diagnóstico:** O `AdapterService` não envia esse broadcast específico, e Broadcast, não era a lógica correta a se utilizar.
* **Nova Arquitetura:** Abandonar o `BroadcastReceiver` e acionar a lógica *diretamente* da camada de JNI (`JniCallbacks.java`) para o `DisconnectNotificationService`.

### 1. Transformação do `DisconnectNotificationService` em um Singleton

**Arquivo:** `packages/modules/Bluetooth/android/app/src/com/android/bluetooth/btservice/DisconnectNotificationService.java`

O serviço foi refatorado:
1.  **Lógica de `BroadcastReceiver` Removida:** Toda a lógica `registerReceiver`, `unregisterReceiver` e a classe interna `mDisconnectReceiver` foram removidas.
2.  **Padrão Singleton Adicionado:** Uma instância estática (`sInstance`) foi adicionada, junto com um método `getInstance()`, para permitir que outras classes (como `JniCallbacks`) encontrem o serviço.
    ```java
    private static DisconnectNotificationService sInstance = null;

    public static DisconnectNotificationService getInstance() {
        if (sInstance == null) {
            Log.e(TAG, "SHAKKA_LOG: ...getInstance() chamado, mas sInstance é nulo!");
        }
        return sInstance;
    }

    @Override
    public void onCreate() {
        super.onCreate();
        sInstance = this; // Define a instância do Singleton
        // ... (resto do onCreate)
    }
    ```
3.  **Novo "Gatilho" (Trigger):** Um novo método público `onAclDisconnected(byte[] address)` foi criado, projetado para ser chamado pelo `JniCallbacks`.

### 2. Desafio de Lógica: O "Gatilho Falso"

* **Problema:** A notificação de timeout não era disparada no momento da desconexão.
* **Logs:**
    ```log
    11-14 11:41:41.073 ... I DisconnectNotificationService: SHAKKA_LOG: [onAclDisconnected] Evento recebido!
    11-14 11:41:41.073 ... I DisconnectNotificationService: SHAKKA_LOG: [onAclDisconnected] Motivo buscado da JNI: 0x0
    ... (vários segundos depois) ...
    11-14 11:42:08.058 ... I btm_acl : SHAKKA_LOG: Armazenando motivo 0x08 para f8:ab:e5:3c:1c:e2
    ```
* **Diagnóstico:** A lógica inicial no `JniCallbacks.java` (`if (newState == 0)`) estava acionando o `DisconnectNotificationService` muito cedo. Ela disparava no "falso trigger" de conexão (onde `newState=0, hciReason=0x0`). O serviço chamava a JNI e (corretamente) lia o motivo `0x0`, pois o `0x08` (timeout) ainda não havia sido armazenado.
* **Tentativa de Solução 1:** Mudar o gatilho em `JniCallbacks.java` para `if (newState == 0 && hciReason != 0)`.
* **Resultado 1:** Falha. O log mostrou que o evento de desconexão real chegava com `newState=1, hciReason=0x08`, fazendo a condição falhar.
    ```log
    11-14 12:36:10.647 ... JniCallbacks: SHAKKA_LOG: aclStateChangeCallback!! newState=1, hciReason=0x08
    ```
* **Tentativa de Solução 2 (Correta):** Mudar o gatilho em `JniCallbacks.java` para `if (hciReason != 0)`.
* **Resultado 2:** Sucesso! O gatilho agora ignorava o `hciReason=0x0` (falso) e pegava o `hciReason=0x08` (real), acionando o serviço no momento correto.

### 3. Desafio Final (JNI vs. C++)

* **Problema:** O gatilho (`if (hciReason != 0)`) foi corrigido, mas a JNI agora retornava `-1` (`0xffffffff`).
* **Logs:**
    ```log
    11-14 13:51:46.820 ... W BluetoothServiceJni: getDisconnectionReasonNative: SHAKKA_LOG JNI: Nao foi encontrada conexao ACL (getReason) para %s
    11-14 13:51:46.820 ... I DisconnectNotificationService: SHAKKA_LOG: [onAclDisconnected] Motivo buscado da JNI: 0xffffffff
    ```
* **Diagnóstico:** Uma "condição de ordem":
    1.  `btm_acl_disconnected` (C++) armazena `0x08`.
    2.  `JniCallbacks` (Java) é acionado.
    3.  A pilha C++ chama `btm_acl_removed`, que define `p_acl->in_use = false`.
    4.  `onAclDisconnected` (Java) chama `getDisconnectionReasonNative` (JNI).
    5.  A JNI (C++) chama `btm_acl_for_bda`, que falha porque `in_use` já é `false`.
    6.  A JNI retorna `-1`.

---

## Modificações Finais para a Solução

Para resolver, foram necessárias três modificações principais:

### A. Modificação da Lógica de Reset (C++)

**Objetivo:** Garantir que `last_disconnect_reason` (ex: `0x08`) persista na memória C++ após a desconexão, para que a JNI possa lê-lo.

**Arquivo:** `packages/modules/Bluetooth/system/stack/acl/btm_acl.cc`

1.  **Em `btm_acl_removed(uint16_t handle)`:** A linha `p_acl->Reset();` foi **removida** (comentada) para impedir que o motivo da desconexão fosse apagado.

    ```c++
    void btm_acl_removed(uint16_t handle) {
      tACL_CONN* p_acl = internal_.acl_get_connection_from_handle(handle);
      // ...
      p_acl->in_use = false;
      NotifyAclLinkDown(*p_acl);
      // ...

      // ***** CORREÇÃO *****
      // Esta linha foi removida para impedir que o 'last_disconnect_reason'
      // seja apagado antes que a JNI possa lê-lo.
      // p_acl->Reset();
    }
    ```

2.  **Em `btm_acl_created(...)`:** A linha `p_acl->Reset();` foi **adicionada** no início da função. Isso garante que qualquer `tACL_CONN` (nova ou reutilizada) seja limpa *antes* de uma nova conexão ser estabelecida, movendo a lógica de limpeza para o início do ciclo de vida.

    ```c++
    void btm_acl_created(const RawAddress& bda, uint16_t hci_handle,
                         tHCI_ROLE link_role, tBT_TRANSPORT transport) {
      tACL_CONN* p_acl = internal_.btm_bda_to_acl(bda, transport);
      if (p_acl != (tACL_CONN*)NULL) {
        
        // ***** CORREÇÃO *****
        // Limpa a conexão ACL reutilizada ANTES de usá-la.
        p_acl->Reset();
        // ***** FIM DA CORREÇÃO *****

        p_acl->hci_handle = hci_handle;
        // ... (resto da função)
        return;
      }

      p_acl = internal_.acl_allocate_connection();
      // ... (verificação de p_acl nulo) ...

      // ***** CORREÇÃO *****
      // Limpa a conexão ACL alocada ANTES de usá-la.
      p_acl->Reset();
      // ***** FIM DA CORREÇÃO *****
      
      p_acl->in_use = true;
      // ... (resto da função)
    }
    ```

### B. Modificação da Busca JNI (C++)

**Objetivo:** Criar uma função JNI que possa encontrar a `tACL_CONN` pelo MAC address mesmo após `in_use` ser definido como `false`.

**Arquivo:** `packages/modules/Bluetooth/system/stack/acl/acl.h`

* Adicionada a declaração da nova função "segura" (que não verifica `in_use`):
    ```c++
    // ... (próximo de btm_acl_for_bda)
    tACL_CONN* btm_acl_for_bda(const RawAddress& bd_addr, tBT_TRANSPORT transport);

    // ***** ADIÇÃO *****
    tACL_CONN* btm_acl_for_bda_even_if_not_in_use(const RawAddress& bd_addr, tBT_TRANSPORT transport);
    ```

**Arquivo:** `packages/modules/Bluetooth/system/stack/acl/btm_acl.cc`

1.  A nova função foi adicionada à struct `StackAclBtmAcl` (para torná-la "amiga" e corrigir o erro de compilação `acl_db is private`):
    ```c++
    struct StackAclBtmAcl {
      // ...
      tACL_CONN* btm_bda_to_acl(const RawAddress& bda, tBT_TRANSPORT transport);
      
      // ***** ADIÇÃO *****
      tACL_CONN* btm_bda_to_acl_even_if_not_in_use(const RawAddress& bda,
                                                     tBT_TRANSPORT transport);
    };
    ```

2.  Implementada a função "amiga" (copiada de `btm_bda_to_acl` mas **sem** o `p_acl->in_use`):
    ```c++
    // ***** ADIÇÃO *****
    tACL_CONN* StackAclBtmAcl::btm_bda_to_acl_even_if_not_in_use(
        const RawAddress& bda, tBT_TRANSPORT transport) {
      tACL_CONN* p_acl = &btm_cb.acl_cb_.acl_db[0];
      for (uint8_t index = 0; index < MAX_L2CAP_LINKS; index++, p_acl++) {
        // A verificação (p_acl->in_use) foi removida
        if (p_acl->remote_addr == bda && p_acl->transport == transport) {
          return p_acl;
        }
      }
      return nullptr;
    }
    ```

3.  Implementada a função *global* (que a JNI chama):
    ```c++
    // ***** ADIÇÃO *****
    tACL_CONN* btm_acl_for_bda_even_if_not_in_use(const RawAddress& bd_addr,
                                                    tBT_TRANSPORT transport) {
      return internal_.btm_bda_to_acl_even_if_not_in_use(bd_addr, transport);
    }
    ```

**Arquivo:** `packages/modules/Bluetooth/android/app/jni/com_android_bluetooth_btservice_AdapterService.cpp`

* A função `getDisconnectionReasonNative` foi atualizada para usar a nova busca "segura":
    ```c++
    static jint getDisconnectionReasonNative(JNIEnv* env, [[maybe_unused]] jobject obj, jbyteArray address) {
      // ... (código de conversão de 'address' para 'bd_addr')
      
      // ***** CORREÇÃO *****
      // ANTES: tACL_CONN* p_acl = btm_acl_for_bda(bd_addr, BT_TRANSPORT_BR_EDR);
      // DEPOIS:
      tACL_CONN* p_acl = btm_acl_for_bda_even_if_not_in_use(bd_addr, BT_TRANSPORT_BR_EDR);

      if (p_acl != nullptr) {
          log::info("SHAKKA_LOG JNI: Retornando motivo %d...", p_acl->last_disconnect_reason);
          return static_cast<jint>(p_acl->last_disconnect_reason);
      }

      log::warn("SHAKKA_LOG JNI: Nao foi encontrada conexao ACL (getReason) para %s",
                bd_addr.ToString().c_str());
      return -1; // Indica que nao achou o registro
    }
    ```

### C. Modificação do Gatilho (Java)

**Arquivo:** `packages/modules/Bluetooth/android/app/src/com/android/bluetooth/btservice/JniCallbacks.java`

* A lógica do gatilho foi corrigida para `if (hciReason != 0)`, que ignora o "falso trigger" (com `hciReason=0x0`) e captura o "trigger real" (com `hciReason=0x08` ou `0x13`).

    ```java
    @Override
    public void aclStateChangeCallback(int status, byte[] address, int newState,
            int transportLinkType, int hciReason, int handle) {
        
        Log.i("JniCallbacks", "SHAKKA_LOG: aclStateChangeCallback!! newState=" + newState 
                + ", hciReason=0x" + Integer.toHexString(hciReason));

        mRemoteDevices.aclStateChangeCallback(status, address, newState,
                transportLinkType, hciReason, handle);

        // O gatilho final e correto:
        // Aciona *apenas* quando um motivo de erro/desconexão real (não 0x0) é recebido.
        if (hciReason != 0) { 
            DisconnectNotificationService service = DisconnectNotificationService.getInstance();
            if (service != null) {
                Log.i("JniCallbacks", "SHAKKA_LOG: hciReason!=0. ACIONANDO onAclDisconnected!");
                // Aciona o serviço, que então usará a JNI para buscar o motivo
                service.onAclDisconnected(address);
            }
        }
    }
    ```

### D. Modificação Final do Serviço (Java)

**Arquivo:** `packages/modules/Bluetooth/android/app/src/com/android/bluetooth/btservice/DisconnectNotificationService.java`

* **Lógica do Gatilho:** O método `onAclDisconnected` agora recebe apenas `(byte[] address)` e chama as JNI `getDisconnectionReasonNative` e `getConnectedDeviceRssiNative` para *buscar* os dados.
* **Correção de Bug:** A função `sendDisconnectNotification` (para o timeout) foi corrigida para usar `mNotificationManager.notify()` em vez de `startForeground()` (que já havia sido chamado pela notificação "Hello World").

    ```java
    // ...
    public void onAclDisconnected(byte[] address) {
        final String TAG = "DisconnectNotificationService";
        Log.i(TAG, "SHAKKA_LOG: [onAclDisconnected] Evento recebido!");

        if (!SystemProperties.getBoolean(PROP_DISCONNECT_NOTIFY_ENABLED, false)) {
            Log.d(TAG, "SHAKKA_LOG: [onAclDisconnected] Notificação desabilitada via prop.");
            return;
        }

        // 1. Chama a JNI para buscar o motivo
        int reason = mNativeInterface.getDisconnectionReasonNative(address);
        Log.i(TAG, "SHAKKA_LOG: [onAclDisconnected] Motivo buscado da JNI: 0x" + Integer.toHexString(reason));

        // 2. Verifica se é o motivo de Timeout
        if (reason == HCI_REASON_CONNECTION_TIMEOUT) {
            BluetoothDevice device = AdapterService.getAdapterService().getDeviceFromByte(address);
            if (device == null) {
                Log.e(TAG, "SHAKKA_LOG: [onAclDisconnected] Dispositivo nulo...");
                return;
            }
            
            // 3. Chama a JNI para buscar o RSSI
            int rssi = mNativeInterface.getConnectedDeviceRssiNative(address); 
            
            Log.i(TAG, "SHAKKA_LOG: [onAclDisconnected] Desconexão por Timeout (0x08) detectada. Enviando notificação.");
            sendDisconnectNotification(device, rssi);
        }
    }
    // ...
    private void sendDisconnectNotification(BluetoothDevice device, int rssi) {
        // ... (construção da notificação) ...

        // Correção de Bug: O serviço JÁ está em Foreground.
        // Enviando apenas a notificação usando notify() e o ID de timeout.
        try {
            // ID de notificação 42
            mNotificationManager.notify(DISCONNECT_NOTIFY_ID, notification); 
            Log.i(TAG, "SHAKKA_LOG: Notificação de TIMEOUT enviada para " + deviceName);
        } catch (Exception e) {
            Log.e(TAG, "SHAKKA_LOG: FALHA ao chamar mNotificationManager.notify()", e);
        }
    }
    // ...
    ```
### Imagem da funcionalidade disparando a notificação

<img width="240" height="480" alt="image" src="https://github.com/user-attachments/assets/f2f68267-530d-426b-b03e-5bfbdc00d894" />


## Alunos Responsáveis e Contribuições
|Aluno |Principais Contribuições | 
| -------- | -------- | 
|Matheus Fernandes Oliveira | Pesquisa, investigação, testes, implementação e documentação  |  