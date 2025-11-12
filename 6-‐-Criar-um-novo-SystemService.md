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

## Desafio Atual (Não Resolvido)

Logs:

```
shakka@shakka-b650md3hp:~/android/lineage$ adb logcat | grep -i "DisconnectNotificationService"*
11-12 13:49:13.437  2561  2561 I BluetoothAdapterService: SHAKKA_LOG: AdapterService.onCreate() - PRESTES A INICIAR DisconnectNotificationService com Ação...
11-12 13:49:13.437  2561  2561 I BluetoothAdapterService: SHAKKA_LOG: AdapterService.onCreate() - DEPOIS DE INICIAR DisconnectNotificationService
11-12 13:49:13.440  2561  2561 I DisconnectNotificationService: SHAKKA_LOG: DisconnectNotificationService.onCreate() - INICIO
11-12 13:49:13.440  2561  2561 I DisconnectNotificationService: SHAKKA_LOG: ... Pegou mNativeInterface
11-12 13:49:13.440  2561  2561 I DisconnectNotificationService: SHAKKA_LOG: ... Pegou NotificationManager
11-12 13:49:13.440  2561  2561 I DisconnectNotificationService: SHAKKA_LOG: ... Criou canal de notificação
11-12 13:49:13.440  2561  2561 I DisconnectNotificationService: SHAKKA_LOG: onStartCommand - Ação: com.android.bluetooth.btservice.action.START_MONITORING
11-12 13:49:13.440  2561  2561 I DisconnectNotificationService: SHAKKA_LOG: [Hello World] Serviço de monitoramento iniciado.
11-12 13:49:13.441  2561  2561 E DisconnectNotificationService: SHAKKA_LOG: FALHA ao chamar startForeground()
11-12 13:49:13.441  2561  2561 E DisconnectNotificationService: java.lang.SecurityException: Permission Denial: startForeground from pid=2561, uid=1002 requires android.permission.FOREGROUND_SERVICE
11-12 13:49:13.441  2561  2561 E DisconnectNotificationService:         at android.os.Parcel.createExceptionOrNull(Parcel.java:3205)
11-12 13:49:13.441  2561  2561 E DisconnectNotificationService:         at android.os.Parcel.createException(Parcel.java:3189)
11-12 13:49:13.441  2561  2561 E DisconnectNotificationService:         at android.os.Parcel.readException(Parcel.java:3172)
11-12 13:49:13.441  2561  2561 E DisconnectNotificationService:         at android.os.Parcel.readException(Parcel.java:3114)
11-12 13:49:13.441  2561  2561 E DisconnectNotificationService:         at android.app.IActivityManager$Stub$Proxy.setServiceForeground(IActivityManager.java:6960)
11-12 13:49:13.441  2561  2561 E DisconnectNotificationService:         at android.app.Service.startForeground(Service.java:776)
11-12 13:49:13.441  2561  2561 E DisconnectNotificationService:         at com.android.bluetooth.btservice.DisconnectNotificationService.sendHelloWorldNotification(DisconnectNotificationService.java:205)
11-12 13:49:13.441  2561  2561 E DisconnectNotificationService:         at com.android.bluetooth.btservice.DisconnectNotificationService.onStartCommand(DisconnectNotificationService.java:126)
11-12 13:49:13.441  2561  2561 E DisconnectNotificationService:         at android.app.ActivityThread.handleServiceArgs(ActivityThread.java:5082)
11-12 13:49:13.441  2561  2561 E DisconnectNotificationService:         at android.app.ActivityThread.-$$Nest$mhandleServiceArgs(Unknown Source:0)
11-12 13:49:13.441  2561  2561 E DisconnectNotificationService:         at android.app.ActivityThread$H.handleMessage(ActivityThread.java:2432)
11-12 13:49:13.441  2561  2561 E DisconnectNotificationService:         at android.os.Handler.dispatchMessage(Handler.java:107)
11-12 13:49:13.441  2561  2561 E DisconnectNotificationService:         at android.os.Looper.loopOnce(Looper.java:232)
11-12 13:49:13.441  2561  2561 E DisconnectNotificationService:         at android.os.Looper.loop(Looper.java:317)
11-12 13:49:13.441  2561  2561 E DisconnectNotificationService:         at android.app.ActivityThread.main(ActivityThread.java:8592)
11-12 13:49:13.441  2561  2561 E DisconnectNotificationService:         at java.lang.reflect.Method.invoke(Native Method)
11-12 13:49:13.441  2561  2561 E DisconnectNotificationService:         at com.android.internal.os.RuntimeInit$MethodAndArgsCaller.run(RuntimeInit.java:580)
11-12 13:49:13.441  2561  2561 E DisconnectNotificationService:         at com.android.internal.os.ZygoteInit.main(ZygoteInit.java:878)
11-12 13:49:13.441  2561  2561 E DisconnectNotificationService: Caused by: android.os.RemoteException: Remote stack trace:
11-12 13:49:13.441  2561  2561 E DisconnectNotificationService:         at com.android.server.am.ActivityManagerService.enforcePermission(ActivityManagerService.java:6206)
11-12 13:49:13.441  2561  2561 E DisconnectNotificationService:         at com.android.server.am.ActiveServices.setServiceForegroundInnerLocked(ActiveServices.java:2154)
11-12 13:49:13.441  2561  2561 E DisconnectNotificationService:         at com.android.server.am.ActiveServices.setServiceForegroundLocked(ActiveServices.java:1806)
11-12 13:49:13.441  2561  2561 E DisconnectNotificationService:         at com.android.server.am.ActivityManagerService.setServiceForeground(ActivityManagerService.java:13795)
11-12 13:49:13.441  2561  2561 E DisconnectNotificationService:         at android.app.IActivityManager$Stub.onTransact(IActivityManager.java:3483)
11-12 13:49:13.441  2561  2561 E DisconnectNotificationService: 
11-12 13:49:13.441  2561  2561 I DisconnectNotificationService: SHAKKA_LOG: ... Criou IntentFilter
11-12 13:49:13.441  2561  2561 I DisconnectNotificationService: SHAKKA_LOG: ... REGISTROU O RECEIVER (SUCESSO) com flag EXPORTED
```

`O erro Permission Denial: ... requires android.permission.FOREGROUND_SERVICE`. O ActivityManager está negando a chamada startForeground() porque o Bluetooth.apk que está rodando no dispositivo não tem a permissão FOREGROUND_SERVICE em seu manifesto.

ENTRETANTO: As modificações no AndroidManifest.xml (que adicionam a permissão) **foram feitas** no código-fonte.

Próximos passos é entender o que está acontecendo

## Alunos Responsáveis e Contribuições
|Aluno |Principais Contribuições | 
| -------- | -------- | 
|Matheus Fernandes Oliveira | Pesquisa, investigação, testes, implementação e documentação  |  