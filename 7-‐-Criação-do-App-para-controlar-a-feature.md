# Criação do Aplicativo de Configurações (`BReminder`)

Após a funcionalidade do serviço de notificação ser concluída e verificada, o próximo passo foi criar uma interface de usuário (UI) para que o usuário final pudesse ativar e desativar a feature. Isso substitui a necessidade de usar comandos `adb setprop` (que eram usados para depuração).

**Objetivo:** Criar um aplicativo de sistema privilegiado (`priv-app`) que:
1.  Forneça um botão "toggle" (liga/desliga) para a funcionalidade de notificação de timeout.
2.  Forneça um botão "toggle" (placeholder) para uma futura funcionalidade de "Zona Segura WiFi".
3.  Salve a escolha do usuário no banco de dados de configurações do sistema (`Settings.Global`).

## Criação do Novo Aplicativo (`DisconnectNotifierSettings`)

Um novo aplicativo foi criado no diretório `packages/apps/DisconnectNotifierSettings`.

* **Arquivo `Android.bp`:**
    * Define o nome do pacote (`package_name`) como `com.android.breminder.settings`.
    * Define `platform_apis: true` para permitir o acesso a APIs internas do sistema (como `Settings.Global`).
    * Define `privileged: true` para marcá-lo como um "priv-app", necessário para obter a permissão `WRITE_SECURE_SETTINGS`.

    **Arquivo:** [`packages/apps/DisconnectNotifierSettings/Android.bp`](https://github.com/kidkmon/Hands-On-Bluetooth-01/blob/b9739fa5ab46afad5f298220ce8a34a2200abeac/dev/packages/apps/DisconnectNotifierSettings/Android.bp)
    ```
    //
    // Build file para o App de Configurações (B-Reminder)
    //
    android_app {
        name: "DisconnectNotifierSettings",
        
        srcs: ["src/**/*.java"],
        resource_dirs: ["res"],

        // Nome do pacote final do app
        package_name: "com.android.breminder.settings",

        static_libs: [
            "androidx.appcompat_appcompat",
            "com.google.android.material_material",
        ],

        // Permite o acesso a APIs internas (Settings.Global)
        platform_apis: true,

        // Marca o app como um "priv-app"
        privileged: true,

        optimize: {
            enabled: true,
        },
    }
    ```

* **Arquivo `AndroidManifest.xml`:** 
    * Declara o nome do pacote (`com.android.breminder.settings`).
    * Solicita a permissão `android.permission.WRITE_SECURE_SETTINGS`, que permite ao app modificar o `Settings.Global`.

    **Arquivo:** [`packages/apps/DisconnectNotifierSettings/AndroidManifest.xml`](https://github.com/kidkmon/Hands-On-Bluetooth-01/blob/b9739fa5ab46afad5f298220ce8a34a2200abeac/dev/packages/apps/DisconnectNotifierSettings/AndroidManifest.xml)
    ```xml
    <?xml version="1.0" encoding="utf-8"?>
    <manifest xmlns:android="[http://schemas.android.com/apk/res/android](http://schemas.android.com/apk/res/android)"
        package="com.android.breminder.settings">

        <uses-permission android:name="android.permission.WRITE_SECURE_SETTINGS" />

        <application
            android:allowBackup="true"
            android:icon="@android:drawable/ic_menu_preferences"
            android:label="@string/app_name"
            android:theme="@style/Theme.AppCompat.DayNight"
            android:supportsRtl="true">

            <activity
                android:name=".MainActivity"
                android:exported="true">
                <intent-filter>
                    <action android:name="android.intent.action.MAIN" />
                    <category android:name="android.intent.category.LAUNCHER" />
                </intent-filter>
            </activity>
        </application>
    </manifest>
    ```

* **Código Java (`MainActivity.java`):**
    * Define a lógica da UI.
    * Usa `Settings.Global.getInt(...)` para ler o valor atual e definir o estado do botão "toggle".
    * Usa `Settings.Global.putInt(...)` para salvar o novo estado (0 ou 1) quando o usuário clica no "toggle".

    **Arquivo:** [`packages/apps/DisconnectNotifierSettings/src/com/android/breminder/settings/MainActivity.java`](https://github.com/kidkmon/Hands-On-Bluetooth-01/blob/b9739fa5ab46afad5f298220ce8a34a2200abeac/dev/packages/apps/DisconnectNotifierSettings/src/com/android/breminder/settings/MainActivity.java)
    ```java
    package com.android.breminder.settings;

    import androidx.appcompat.app.AppCompatActivity;
    import android.os.Bundle;
    import android.provider.Settings;
    import android.widget.CompoundButton;
    import android.util.Log;

    import com.google.android.material.switchmaterial.SwitchMaterial;

    public class MainActivity extends AppCompatActivity {

        private static final String TAG = "DisconnectNotifierSettings";

        // A "chave" global para nossa configuração.
        public static final String SETTING_BLUETOOTH_TIMEOUT_NOTIFY = "breminder_bt_timeout_notify";

        private SwitchMaterial mTimeoutSwitch;
        private SwitchMaterial mSafeZoneSwitch; // Placeholder

        @Override
        protected void onCreate(Bundle savedInstanceState) {
            super.onCreate(savedInstanceState);
            // Define o layout da UI (res/layout/activity_main.xml)
            setContentView(R.layout.activity_main); 

            mTimeoutSwitch = findViewById(R.id.switch_timeout_notifier);
            mSafeZoneSwitch = findViewById(R.id.switch_safe_zone_wifi);
            
            loadSettings();

            mTimeoutSwitch.setOnCheckedChangeListener(new CompoundButton.OnCheckedChangeListener() {
                @Override
                public void onCheckedChanged(CompoundButton buttonView, boolean isChecked) {
                    saveSetting(isChecked);
                }
            });

            mSafeZoneSwitch.setEnabled(false); // Placeholder
        }

        private void loadSettings() {
            // Carrega o valor do Settings.Global. O padrão é 1 (ATIVADO).
            boolean isEnabled = Settings.Global.getInt(getContentResolver(), 
                                    SETTING_BLUETOOTH_TIMEOUT_NOTIFY, 1) == 1;
            mTimeoutSwitch.setChecked(isEnabled);
        }

        private void saveSetting(boolean isEnabled) {
            int value = isEnabled ? 1 : 0;
            try {
                // Escreve o novo valor no Settings.Global
                Settings.Global.putInt(getContentResolver(), 
                                    SETTING_BLUETOOTH_TIMEOUT_NOTIFY, value);
            } catch (SecurityException e) {
                Log.e(TAG, "FALHA AO SALVAR CONFIGURAÇÃO! Verifique permissões.", e);
            }
        }
    }
    ```
    *(**Nota:** Os arquivos de layout `activity_main.xml` e strings `strings.xml` também foram criados em `res/layout/` e `res/values/`)*

## Modificação do `DisconnectNotificationService`

O serviço foi atualizado para ler a configuração do `Settings.Global` em vez da `SystemProperty` (que era usada para depuração).

**Arquivo:** [`packages/modules/Bluetooth/android/app/src/com/android/bluetooth/btservice/DisconnectNotificationService.java`](https://github.com/kidkmon/Hands-On-Bluetooth-01/blob/b9739fa5ab46afad5f298220ce8a34a2200abeac/dev/packages/modules/Bluetooth/android/app/src/com/android/bluetooth/btservice/DisconnectNotificationService.java)

* A constante `PROP_DISCONNECT_NOTIFY_ENABLED` foi trocada por `SETTING_BLUETOOTH_TIMEOUT_NOTIFY`.
* A lógica em `onAclDisconnected` foi modificada para usar `Settings.Global.getInt()`.

    ```java
    // Adicionar o import no topo
    import android.provider.Settings;
    
    public class DisconnectNotificationService extends Service {
        // ...
        // Constante antiga (REMOVIDA):
        // private static final String PROP_DISCONNECT_NOTIFY_ENABLED = "persist.bluetooth.disconnect_notify.enabled";
        
        // Constante NOVA:
        private static final String SETTING_BLUETOOTH_TIMEOUT_NOTIFY = 'breminder_bt_timeout_notify";
        // ...
    
        public void onAclDisconnected(byte[] address) {
            // ...  
            // ***** MODIFICAÇÃO *****
            // verificar se a feature está habilitada (lendo de Settings.Global)
            boolean isEnabled = Settings.Global.getInt(getContentResolver(), 
                                    SETTING_BLUETOOTH_TIMEOUT_NOTIFY, 1) == 1; // Padrão 1 (ATIVADO)
    
            if (!isEnabled) {
                Log.d(TAG, "SHAKKA_LOG: [onAclDisconnected] Notificação desabilitada via Settings.Global.");
                return;
            }
            // ***** FIM DA MODIFICAÇÃO *****
            // ... (resto da lógica) ...
        }
        // ...
    }
    ```

## Concessão de Permissões de `priv-app` (Correção do "Boot Loop")

* **Desafio:** Após adicionar o novo app (`DisconnectNotifierSettings`) e suas permissões, o dispositivo entrou em **boot loop** (reinicialização contínua).
* **Diagnóstico:** Conforme a documentação do AOSP [`Lista de permissões privilegiadas`](https://source.android.com/docs/core/permissions/perms-allowlist?hl=pt-br), o dispositivo não inicializa se um `priv-app` (nosso app) solicita uma permissão privilegiada (como `WRITE_SECURE_SETTINGS`) e ela não é explicitamente concedida em um arquivo de permissões do sistema.
* **Root cause:** A permissão estava sendo concedida no arquivo errado (`frameworks/base/...`). O build do LineageOS para este dispositivo (`nio`) herda do `sm8250-common`, que usa seus próprios arquivos de "overlay" de permissão.
* **Solução:** Adicionar a permissão ao arquivo de permissão de "overlay" correto do `vendor`.

    **Arquivo:** `vendor/motorola/sm8250-common/proprietary/etc/permissions/privapp-permissions-qti.xml`
    * Um novo bloco foi adicionado para conceder a permissão `WRITE_SECURE_SETTINGS` ao novo pacote.

    ```xml
    <!-- ... (outros blocos </privapp-permissions>) ... -->
    
    <!-- 
      Concede permissão de escrita de configurações
      ao aplicativo de UI (BReminder).
    -->
    <privapp-permissions package="com.android.breminder.settings">
        <permission name="android.permission.WRITE_SECURE_SETTINGS"/>
    </privapp-permissions>

    </permissions>
    ```

## 4. Inclusão do App no Build da ROM

* **Objetivo:** Garantir que o `DisconnectNotifierSettings` seja compilado e incluído na imagem final do sistema.
* **Arquivo:** `device/motorola/nio/lineage_nio.mk` (Makefile do dispositivo)
* **Adição:** O nome do app (`DisconnectNotifierSettings`) foi adicionado à lista `PRODUCT_PACKAGES`.

    ```makefile
    # ... (outros pacotes) ...
    PRODUCT_PACKAGES += \
        DisconnectNotifierSettings
    ```

## 5. MUDANÇA envolvendo priapp-permissions

* Foi alterado a forma que damos permissão ao app, removemos a mudança em `vendor/motorola/sm8250-common/proprietary/etc/permissions/privapp-permissions-qti.xml` e criamos dois arquivos:

**Arquivo:** [`packages/apps/DisconnectNotifierSettings/privapp-permissions-breminder.xml`](https://github.com/kidkmon/Hands-On-Bluetooth-01/blob/37429789da2da4cc1e811feca3e330eafa8a7c16/dev/packages/apps/DisconnectNotifierSettings/privapp-permissions-breminder.xml)

**Arquivo:** [`packages/apps/DisconnectNotifierSettings/default-permissions-breminder.xml`](https://github.com/kidkmon/Hands-On-Bluetooth-01/blob/37429789da2da4cc1e811feca3e330eafa8a7c16/dev/packages/apps/DisconnectNotifierSettings/default-permissions-breminder.xml)

Nesses arquivos definimos as permissões, o `default-permission-breminder.xml` foi criado para resolver um bug, onde o popup para pedir permissão (que aparece na primeira vez) não estava aparecendo.

### Imagem do app

<img width="300" height="720" alt="image" src="https://github.com/kidkmon/Hands-On-Bluetooth-01/blob/main/wiki_imagens/app.png?raw=true" />

## Alunos Responsáveis e Contribuições
|Aluno |Principais Contribuições | 
| -------- | -------- | 
|Matheus Fernandes Oliveira | Pesquisa, investigação, testes, implementação e documentação  |  