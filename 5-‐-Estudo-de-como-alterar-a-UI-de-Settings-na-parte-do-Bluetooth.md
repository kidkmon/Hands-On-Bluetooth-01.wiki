**Objetivo Geral**

O objetivo deste estudo é buscar como fazer alterações na interface de usuário (UI) da seção de Configurações de Bluetooth no AOSP, visando a criacao de um novo botao que liga e desliga o bluetooth.

**Metodologia**

A pesquisa para descobrir como realizar as alteracoes na interface de usuário (UI) foi realizada através do ACS (Android Code Search) e sites de comunidades de desenvolvedores Android.
Durante a pesquisa foi identificado o arquivo connected_devices.xml responsável pela interface do botao Bluetooth

Também foi identificado o arquivo BluetoothSwitchPreferenceController.java responsávél pela funcionalidade do botao liga/delisga do Bluetooth.

**Resultados**

Com os arquivos encontrados, basta apenas editar os blocos que correspondem ao botao bluetooth. Os arquivos encontrados estao na camada de “System Apps”, mais especificamente dentro do app “Settings”.
Os arquivos sao: 
bluetooth_settings.xml
<img width="736" height="33" alt="Screenshot_20251013_201039" src="https://github.com/user-attachments/assets/9230bf0d-ae6a-4f0a-97ba-f6365da130ed" />

Trecho do codigo para adiconar na tag PreferenceScreen no arquivo connected_devices.xml, como mostra a figura abaixo.

<img width="1019" height="100" alt="Screenshot_20251020_192332" src="https://github.com/user-attachments/assets/0dd8dfa7-eefa-4460-b0c9-46cec3606a99" />


BluetoothSwitchPreferenceController.java
<img width="1095" height="98" alt="Screenshot_20251013_191802" src="https://github.com/user-attachments/assets/2828cbd4-b82e-49ee-819e-1d22180bc449" />


