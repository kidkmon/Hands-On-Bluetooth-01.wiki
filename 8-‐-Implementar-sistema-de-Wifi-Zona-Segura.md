# Sistema de Wifi Zona Segura

A funcionalidade Zona Segura permite que o usuário designe redes Wi-Fi específicas como locais confiáveis. Isso otimiza a experiência ao fazer com que o sistema suprima automaticamente alertas de distanciamento Bluetooth desnecessários quando o dispositivo estiver conectado a essas redes, garantindo que o usuário seja alertado apenas em ambientes de risco.

**Objetivo:** Criar um sistema para:
1.  Fornecer um botão "toggle" para a funcionalidade "Zona Segura WiFi";
2.  Salvar o SSID do Wifi conectado em uma lista ao ativar o botão da Zona Segura;
3.  Salvar a lista de Wifis em Zona Segura com o SharedPreferences.

## Sistema Wifi Zona Segura

A funcionalidade é composta por três partes principais que trabalham em conjunto:

1. Interface de Usuário (MainActivity)

    * Switch de Ativação: Controla o estado principal da feature. Se estiver desligado, o monitoramento inteligente é de acordo com estado de ativação do monitoramento.
    * Lista de Zona Segura: Armazena os nomes das redes Wi-Fi (SSIDs) salvas pelo usuário. O usuário adiciona o SSID da rede atual ligando o switch e remove um SSID tocando no item da lista.
    * Ação de Adicionar: Ligar o switch dispara uma verificação de permissão e tenta adicionar o SSID da rede Wi-Fi atualmente conectada à lista.

2. Persistência de Dados (SharedPreferences)

    O aplicativo usa SharedPreferences para armazenar dois conjuntos de dados de forma persistente:

    * Estado do Switch: Salva se o mSafeZoneSwitch está ligado ou desligado (KEY_SAFE_ZONE_SWITCH_STATE).

    * Lista da Zona Segura: Salva a lista de redes Wi-Fi confiáveis (KEY_SAFE_ZONE_WIFIS).

3. Monitoramento em Segundo Plano (WifiMonitorService)

    Para garantir que a lógica continue funcionando mesmo com o aplicativo fechado, o monitoramento é delegado a um Service:

    * WifiMonitorService: É iniciado pela MainActivity quando o switch é ligado.

    * WifiStateReceiver: É um BroadcastReceiver registrado dentro do Service para escutar passivamente por mudanças na conectividade de rede (ação ConnectivityManager.CONNECTIVITY_ACTION).

    * Lógica de Controle: É executada sempre que há uma mudança de rede detectada.

***

### Permissões

Para que a funcionalidade Zona Segura Wi-Fi funcione corretamente, as seguintes permissões no app devem ser adicionados no `AndroidManifest.xml`:

    `android.permission.ACCESS_FINE_LOCATION`
    `android.permission.ACCESS_WIFI_STATE`
    `android.permission.ACCESS_NETWORK_STATE`

E adicionar o service do `WifiMonitorService` no `AndroidManifest.xml`:

`<service`
            `android:name=".WifiMonitorService"`
            `android:enabled="true"`
            `android:exported="false" />`

### Imagem do app

![Screenshot_20251126_154221_B-reminder 1](https://github.com/user-attachments/assets/f15d0d6a-4621-49dd-80c4-57b2eda2f8c5)


## Alunos Responsáveis e Contribuições
|Aluno |Principais Contribuições | 
| -------- | -------- | 
|Kid Mendes | Pesquisa, investigação, testes, implementação e documentação  |  
|Matheus Andrade| Implementação UI  |  