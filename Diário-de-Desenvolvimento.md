# 29/09/2025

## Estudo, exploração e coleta de dados de cenários de testes específicos.
**Presentes:** Kid, Matheus A., Matheus O., Rivanildo, Tarcísio

**Atividades:**
* Coletar logs do bluetooth quando ocorre uma desconexão;
* Analisar logs do bluetooth quando ocorre uma desconexão;
* Tentativa de build do LineageOS;

**Problemas encontrados:**
* Compilação do Lineage não finalizado na aula;

**Evidências:**

[Logs](https://github.com/kidkmon/Hands-On-Bluetooth-01/tree/main/logs)

[Wiki](https://github.com/kidkmon/Hands-On-Bluetooth-01/wiki/1-%E2%80%90-Coleta-e-an%C3%A1lise-de-logs-quando-ocorre-uma-desconex%C3%A3o-Bluetooth)

**Próximos passos:**
* Tentativa de instalar LineageOS no moto G100;
* Pesquisar sobre como coletar dados do RSSI relacionados ao Bluetooth

***
# 01/10/2025

## Captura de RSSI de Dispositivos Bluetooth
**Presentes:** Tarcísio

**Atividades:**

O objetivo principal foi validar um método para capturar o RSSI de um dispositivo Bluetooth específico (um fone de ouvido) usando ferramentas de linha de comando no Linux, e verificar a correlação entre o valor do RSSI e a distância física entre o dispositivo e o receptor.

**Evidências:**

[Wiki](https://github.com/kidkmon/Hands-On-Bluetooth-01/wiki/2-%E2%80%90-Captura-de-RSSI-de-Dispositivos-Bluetooth)


**Próximos passos:**
- Tentativa de captura de dados do RSSI no Moto G100


***
# 03/10/2025

## Apresentação Ciclo 1
**Presentes:** Kid, Matheus A., Matheus O., Rivanildo e Tarcísio

**Atividades:**
- Criação de slides para apresentação;
- Apresentação para a turma.

**Evidências:**

[Slides](https://docs.google.com/presentation/d/1byrHjwWOglufpWIsDFtC-uUXcbwFQcwX61abw2Mu8m0/edit?usp=sharing)


***
# 08/10/2025

## Estudo, exploração de UI e Bluetooth.
**Presentes:** Kid, Matheus A., Rivanildo, Tarcísio

**Atividades:**
- Estudo de como alterar a UI de Settings na parte do Bluetooth;
- Início da implementação para adicionar reason de desconexão no Bluetooth;
- Capturar dados de RSSI Bluetooth no AOSP.

**Problemas encontrados:**

Em um dos emuladores do Android o botão switch não foi renderizado na tela de Settings do bluetooth, provavelmente porque o layout padrão que a tag `Preference` utiliza não contém o contêiner para o widget do switch. A solução será especificar o layout que deverá ser usado para o widget, através do código:
`settings:widgetLayout="@layout/preference_widget_switch_compat"`

**Evidências:**

[Screenshot da tela de Settings do Bluetooth com xml alterado](https://raw.githubusercontent.com/kidkmon/Hands-On-Bluetooth-01/refs/heads/main/wiki_imagens/5132018210126367558.jpg)


**Próximos passos:**
- Alterar o código xml da `Preference` do botão switch, para especificar qual layout deverá ser utilizado.
- Editar o arquivo `.java` referente ao xml `bluetooth_settings.xml` para adicionar a lógica de persistência das preferências do usuário.


***
# 10/10/2025

## Implementação UI, Bluetooth e alteração RSSI
**Presentes:** Kid, Matheus A., Matheus O., Rivanildo

**Atividades:**
- Adiciocionar método para reconhecer o status do botão switch de monitoramento da localiza
- Adicionar reason de desconexão de um dispositivo conectado.
- Habilitar logs de RSSI relacionados ao Bluetooth, ajuste e tratamento de métodos para a chamada de logs.
- Build LineageOS.

**Problemas encontrados:**
- Build do Lineage não concluída durante o período do lab.


**Evidências:**

[Bluetooth Reason Wiki](https://github.com/kidkmon/Hands-On-Bluetooth-01/wiki/3-%E2%80%90-Adicionar-reason-de-desconex%C3%A3o-no-BluetoothService)


**Próximos passos:**
- Terminar de buildar LineageOS.
- Corrigir valores retornados do RSSI.
- Testar implementação da reason de desconexão bluetooth.