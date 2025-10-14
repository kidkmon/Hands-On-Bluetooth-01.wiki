Objetivo Geral

O objetivo deste estudo é buscar como fazer alterações na interface de usuário (UI) da seção de Configurações de Bluetooth no AOSP, visando a criacao de um novo botao que liga e desliga o bluetooth.

Metodologia

A pesquisa para descobrir como realizar as alteracoes na interface de usuário (UI) foi realizada através do ACS (Android Code Search) e sites de comunidades de desenvolvedores Android.
Durante a pesquisa foi identificado o arquivo bluetooth_settings.xml responsável pela interface do botao Bluetooth

Também foi identificado o arquivo BluetoothSwitchPreferenceController.java responsávél pela funcionalidade do botao liga/delisga do Bluetooth.
O arquivo para tornar o botao funcional e bluetooth/BluetoothSwitchPreferenceController.java


Resultados

Com os arquivos encontrados, basta apenas editar os blocos que correspondem ao botao bluetooth. Os encontrados estao na camada de “System Apps”, mais especificamente dentro do app “Settings”.
Os arquivos sao: 
bluetooth_settings.xml
<img width="733" height="27" alt="Screenshot_20251013_193826" src="https://github.com/user-attachments/assets/3d5fad3a-3162-4a90-8791-fb014c755b24" />

BluetoothSwitchPreferenceController.java
<img width="1095" height="98" alt="Screenshot_20251013_191802" src="https://github.com/user-attachments/assets/2828cbd4-b82e-49ee-819e-1d22180bc449" />


