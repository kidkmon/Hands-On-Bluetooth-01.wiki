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

`O erro Permission Denial: ... requires android.permission.FOREGROUND_SERVICE`. O ActivityManager está negando a chamada startForeground() porque o Bluetooth.apk que está rodando no dispositivo não tem a permissão FOREGROUND_SERVICE em seu manifesto.

ENTRETANTO: As modificações no AndroidManifest.xml (que adicionam a permissão) **foram feitas** no código-fonte.

Próximos passos é entender o que está acontecendo

## Alunos Responsáveis e Contribuições
|Aluno |Principais Contribuições | 
| -------- | -------- | 
|Matheus Fernandes Oliveira | Pesquisa, investigação, testes, implementação e documentação  |  