## Objetivo Geral

O objetivo deste estudo é buscar como fazer alterações na interface de usuário (UI) da seção de Configurações de Wi-Fi no AOSP, visando a criacao de um novo botao que liga e desliga o Wi-Fi.

## Metodologia

A pesquisa para descobrir como realizar as alteracoes na interface de usuário (UI) foi realizada através do ACS (Android Code Search) e sites de comunidades de desenvolvedores Android. Durante a pesquisa foi identificado o arquivo connected_devices.xml responsável pela interface do botao Wi-Fi.

Também foi identificado o Arquivo.java responsávél pela funcionalidade do botao liga/delisga do Wi-Fi.

## Resultados

Com os arquivos encontrados, basta apenas editar os blocos que correspondem ao botao Wi-Fi. Os arquivos encontrados estao na camada de “System Apps”, mais especificamente dentro do app “Settings”. Os arquivos sao: 

connected_devices.xml
Caminho:
<img width="736" height="40" alt="Screenshot_20251017_182002" src="https://github.com/user-attachments/assets/6ed01dcf-7c25-4abf-b9fc-d1fbdf24dfab" />

Trecho do código a ser adicionado na tag PreferenceScreen, como mostra a figura abaixo.

<img width="736" height="129" alt="Screenshot_20251020_190539" src="https://github.com/user-attachments/assets/5b63d7b4-6f4a-4b16-b230-b3daab76b114" />



Arquivo.java 

Primeira tentativa de monitorar o botao wi-fi sem sucesso. So consegui monitorar a tela pra conectividade, e nao o botao 



![WhatsApp Image 2025-10-17 at 20 32 00 (1)](https://github.com/user-attachments/assets/ca77e255-5e85-47b7-9d94-6a0212c290b7)




colocar Screenshot do caminho

Trecho do código a ser adicionado no Arquivo.java, como mostra a figura abaixo.

colocar print do trecho codigo


