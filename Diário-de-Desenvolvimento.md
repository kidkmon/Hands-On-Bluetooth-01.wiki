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

[Wiki](https://github.com/kidkmon/Hands-On-Bluetooth-01/wiki/2-%E2%80%90-Captura-de-RSSI-de-Dispositivos-Bluetooth-no-Linux)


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
- Adiciocionar método para reconhecer o status do botão switch de monitoramento.
- Adicionar reason de desconexão de um dispositivo conectado.
- Habilitar logs de RSSI relacionados ao Bluetooth, ajuste e tratamento de métodos para a chamada de logs.
- Build LineageOS.

**Problemas encontrados:**
- Build do Lineage não concluída durante o período do lab.

- Ao executar o Logcat para verificar se a mudança de estado do botão switch estava sendo monitorada foi retornado a seguinte resposta: `10-10 19:23:53.820   850   850 W LeftBehindFeature: Não foi possível encontrar o SwitchPreference com a chave: key_left_behind_feature_enabled`

Isso ocorreu porque o método `setupLeftBehindGlobalSwitch`, responsável por monitorar a mudança de estado, estava sendo chamado dentro do método `onAttach()`, que é executado assim que o fragmento se conecta a atividade, mas antes que a interface gráfica e as preferências do arquivo XML sejam de fato carregadas na memória, fazendo com que o método fosse procurar pelo switch antes que ele de fato existisse.

A solução foi mover a chamada do método `setupLeftBehindGlobalSwitch` para o método `onCreate()`, fazendo com que ele seja executado depois que o arquivo `connected_devices.xml` fosse lido.


**Evidências:**

[Bluetooth Reason Wiki](https://github.com/kidkmon/Hands-On-Bluetooth-01/wiki/4-%E2%80%90-Adicionar-reason-de-desconex%C3%A3o-no-BluetoothService)

[Confirmação de que a classe Java está monitorando a mudança de estado do botão](https://github.com/kidkmon/Hands-On-Bluetooth-01/blob/main/wiki_imagens/WhatsApp%20Image%202025-10-10%20at%2019.44.34.jpeg)


**Próximos passos:**
- Terminar de buildar LineageOS.
- Corrigir valores retornados do RSSI.
- Testar implementação da reason de desconexão bluetooth.
- Implementar a lógica para persistência das preferências do usuário.
- Alterar o arquivo “connected_devices.xml” para incluir o botão switch que irá confirmar a rede Wi-Fi atual como segura.

***
# 13/10/2025

## Implementação BluetoothBroadcastApp, escrita da wiki de RSSI, UI
**Presentes:** Kid, Rivanildo, Tarcísio

**Atividades:**
- Desenvolvimento de um app teste para registrar eventos relacionados à causa de desconexão por timeout de dispositivo conectado.
- Escrita da wiki de RSSI, estudo e implementação da UI.

**Problemas encontrados:**
- Não foi possível testar o app no dia.

**Evidências:**

[Commit do BluetoothBroadcastTestApp](https://github.com/kidkmon/Hands-On-Bluetooth-01/commit/b4e6c3461bb7ae436031eb00763ee5a193ee420f)


**Próximos passos:**
- Instalar e validar funcionalidade do BluetoothBroadcastTestApp.
- Implementar a lógica para persistência das preferências do usuário.
- Alterar o arquivo “connected_devices.xml” para incluir o botão switch que irá confirmar a rede Wi-Fi atual como segura.

***
# 15/10/2025

## Implementação do switch button de Wifi Zonas Seguras, escrita da wiki de UI, estudo de implementação de proximitymanager
**Presentes:** Matheus A., Rivanildo, Tarcísio

**Atividades:**
- Implementação do switch button de Wifi Zonas Seguras;
- Escrita da wiki de desenvolvimento da UI;
- Estudo de implementação de proximitymanager.

**Problemas encontrados:**
- Não foi possível testar o app no dia.

**Evidências:**

[Switch Button Wiki](https://github.com/kidkmon/Hands-On-Bluetooth-01/wiki/6-%E2%80%90-Implementar-Switch-Button-no-Settings-na-parte-do-Bluetooth)

**Próximos passos:**
- Instalar e validar funcionalidade do BluetoothBroadcastTestApp.
- Implementar a lógica para persistência das preferências do usuário.

***
# 17/10/2025

## Alteração do app, definição de atividades para o próximo ciclo
**Presentes:** Kid, Matheus A., Matheus O., Rivanildo, Tarcísio

**Atividades:**
- Adição de novos logs para identificar qual intent está sendo criada quando ocorre uma desconexão;
- Implementação dos switch buttons na UI do app;
- Estudo de como capturar valores da intent de Bluetooth Disconnect.

**Problemas encontrados:**
- Terminar de buildar LineageOS no notebook DevTITANS.

**Evidências:**

[Commit de Logs](https://github.com/kidkmon/Hands-On-Bluetooth-01/commit/29dcbe23c0f431bb4e456e7c5cd7eb5e243cd010)

**Próximos passos:**
- Identificar a intent de desconexão e adaptar o método do BluetoothBroadcastTestApp.
- Implementar a lógica para persistência das preferências do usuário.

***
# 20/10/2025

## Implementação da UI do app, tentativa de fix para reason do bluetooth
**Presentes:** Kid, Matheus A., Matheus O., Rivanildo

**Atividades:**
- Implementação dos switch buttons na UI do app;
- Análise do código e tentativas de fixes para reason do bluetooth na intent

**Problemas encontrados:**
- Não foi encontrado nenhum fix.

**Evidências:**


**Próximos passos:**
- Implementar fix da reason do bluetooth na intent
- Implementar a lógica para persistência das preferências do usuário.

***
# 22/10/2025

## Mudança de prioridades, novas soluções e implementação da UI do app
**Presentes:** Kid, Matheus A., Matheus O., Rivanildo

**Atividades:**
- Despriorização da solução de mandar a reason para a camada de aplicação;
- Priorização de mandar os sinais de RSSI para a camada de aplicação;
- Implementação dos switch buttons na UI do app;

**Problemas encontrados:**
- Dificuldades e aprendizados de implementar uma JNI para a utilização do método que adquire os dados do RSSI.

**Evidências:**

[Commit](https://github.com/kidkmon/Hands-On-Bluetooth-01/commit/5a2a32a181cebcbffe3196d9ac964e545c9f80ee)

**Próximos passos:**
- Implementar JNI para a captura de sinais do RSSI.
- Implementar a lógica para persistência das preferências do usuário.

***
# 29/10/2025

## Implementação do Broadcast ACL, refactor da UI e início do estudo para criar uma notificação
**Presentes:** Kid, Matheus A., Matheus O.,Rivanildo, Tarcísio

**Atividades:**
- Expor o RSSI e Reason para a camada Java para FW acessar;
- Implementação do Broadcast para ACL_DISCONNECTED;
- Refatoração da UI do app;
- Início do estudo para criar uma notificação.

**Problemas encontrados:**
- Não foi possível testar a implementação do broadcast no app.

**Evidências:**

[Wiki](https://github.com/kidkmon/Hands-On-Bluetooth-01/wiki/5-%E2%80%90-Expor-o-RSSI-e-Reason-para-a-camada-Java-para-FW-acessar)

[Commit](https://github.com/kidkmon/Hands-On-Bluetooth-01/commit/9dc1f647892d6e009b6fbc665fb85281322edd59)

**Próximos passos:**
- Validar broadcast da ACL no app.
- Implementar a lógica para criar notificação programada.

***
# 31/10/2025

## Teste app, customização da UI e estudo para criar uma notificação
**Presentes:**  Matheus A., Tarcísio

**Atividades:**
- Teste do broadcast da acl no app;
- Customização da UI do app;
- Continuação do estudo para criar uma notificação.

**Problemas encontrados:**

**Evidências:**

**Próximos passos:**
- Implementar a lógica para criar notificação programada.

***
# 03/11/2025

## Estudo de SystemService e criação da apresentação parcial
**Presentes:**  Kid, Matheus O.

**Atividades:**
- Estudo de como criar um system service;
- Início da escrita da apresentação parcial.

**Problemas encontrados:**
Falta de energia na universidade.

**Evidências:**

[Tutorial SystemService](https://medium.com/@mmohamedrashik/system-service-in-android-create-system-service-in-aosp-b3028d17b946)

**Próximos passos:**
- Implementar SystemService.

***
# 05/11/2025

## Apresentação parcial
**Presentes:** Kid, Matheus A., Matheus O., Rivanildo e Tarcísio

**Atividades:**
- Criação de slides para apresentação;
- Apresentação para a turma.

**Evidências:**

[Slides](https://www.canva.com/design/DAG3rYfOUKA/H0VG4rJstI4QUxnzWDqfyA/view?utm_content=DAG3rYfOUKA&utm_campaign=designshare&utm_medium=link2&utm_source=uniquelinks&utlId=h28de4c3af2)

***
# 07/11/2025

## Desenvolvimento do SystemService
**Presentes:** Kid, Matheus O., Rivanildo

**Atividades:**
- Implementação do SystemService
- Build do SystemService.

**Problemas encontrados:**

Problemas na criação do serviço.

**Evidências:**

**Próximos passos:**
- Continuação do SystemService.

***
# 10/11/2025

## Continuação do desenvolvimento do SystemService
**Presentes:** Matheus O.

**Atividades:**
- Fix de permissão e declaração do serviço no AndroidManifest;
- Adição da action no SystemService;
- Build do SystemService.

**Problemas encontrados:**
Não foi possível disparar uma notificação através do serviço.

**Evidências:**

[Wiki](https://github.com/kidkmon/Hands-On-Bluetooth-01/wiki/6-%E2%80%90-Criar-um-novo-SystemService)

**Próximos passos:**
- Continuação da implementação da notificação no SystemService.

***
# 12/11/2025

## Continuação do desenvolvimento do SystemService
**Presentes:** Kid, Matheus A., Matheus O., Rivanildo

**Atividades:**
- Fix de notificação no SystemService;
- Build do SystemService.

**Problemas encontrados:**
O método de notificação quando ocorre uma desconexão de um dispositivo conectado não está sendo chamada, necessário investigação.

**Evidências:**

[Wiki](https://github.com/kidkmon/Hands-On-Bluetooth-01/wiki/6-%E2%80%90-Criar-um-novo-SystemService)

**Próximos passos:**
- Investigar método de notificação de desconexão.

***
# 17/11/2025

## Desenvolvimento da Zona Segura, implementação da feature para ativar/desativar no app e alteração da UI
**Presentes:** Kid, Matheus A., Matheus O.

**Atividades:**
- Implementação da feature para ativar/desativar no app;
- Desenvolvimento da zona segura para salvar os nomes do wifi que não serão monitorados;
- Implementação da UI da Zona Segura.

**Problemas encontrados:**

**Evidências:**

[Wiki](https://github.com/kidkmon/Hands-On-Bluetooth-01/wiki/7-%E2%80%90-Cria%C3%A7%C3%A3o-do-App-para-controlar-a-feature)

<img width="398" height="642" alt="Screenshot_20251117_201036" src="https://github.com/user-attachments/assets/5442fdaa-8f65-46a4-a3a2-efe1e89085b8" />


**Próximos passos:**
- Integrar lógica da Zona Segura com a nova UI.

# 19/11/2025

## Desenvolvimento da Zona Segura e UI
**Presentes:** Kid, Matheus A.

**Atividades:**
- Desenvolvimento da zona segura para salvar os nomes do wifi que não serão monitorados;
- Implementação da UI da Zona Segura.

**Problemas encontrados:**

**Evidências:**

[Commit](https://github.com/kidkmon/Hands-On-Bluetooth-01/commit/ea80d227cb98c95baca66011e60f0eb3bbe06401)

[Commit](https://github.com/kidkmon/Hands-On-Bluetooth-01/commit/40efb859491907f59e0895c09567ca4a1c05e59e)


**Próximos passos:**
- Integrar Zona Segura no priv-app.

# 21/11/2025

## Integrar feature de Zona Segura no priv-app
**Presentes:** Matheus O.

**Atividades:**
- Integrar feature da Zona Segura no app privilegiado.

**Problemas encontrados:**

**Evidências:**

[Commit](https://github.com/kidkmon/Hands-On-Bluetooth-01/commit/37429789da2da4cc1e811feca3e330eafa8a7c16)

[Commit](https://github.com/kidkmon/Hands-On-Bluetooth-01/commit/740f136a317464b0b20dd461f61ae75f19bc0461)

[Commit](https://github.com/kidkmon/Hands-On-Bluetooth-01/commit/fa83fb614932e11625d822dbe519f5b76cf82af3)


**Próximos passos:**
- Criar slides para apresentação final.

# 24/11/2025

## Criação dos slides para apresentação final do Hands-On
**Presentes:** Kid, Matheus A., Matheus O., Rivanildo

**Atividades:**
- Criar slides atualizados com os desenvolvimentos recentes do Hands-On;
- Treinamento de apresentação

**Problemas encontrados:**

**Evidências:**

[Apresentação](https://www.canva.com/design/DAG5oGh1YUc/m0GUGGJlGw6CyvPzgpiReQ/view?utm_content=DAG5oGh1YUc&utm_campaign=designshare&utm_medium=link2&utm_source=uniquelinks&utlId=h9108b8c17a)


**Próximos passos:**
- Finalização da Wiki de Referência do Hands-On Final;
- Apresentação do Hands-On Final.


# 24/11/2025

## Apresentação final do Hands-On
**Presentes:** Kid, Matheus A., Matheus O., Rivanildo, Tarcísio

**Atividades:**
- Apresentação final Hands-On

**Problemas encontrados:**

**Evidências:**

[Apresentação](https://www.canva.com/design/DAG5oGh1YUc/m0GUGGJlGw6CyvPzgpiReQ/view?utm_content=DAG5oGh1YUc&utm_campaign=designshare&utm_medium=link2&utm_source=uniquelinks&utlId=h9108b8c17a)

[Wiki](https://github.com/kidkmon/Hands-On-Bluetooth-01/wiki/HandsOn-%E2%80%90-Final)


**Próximos passos:**
- Hands-On finalizado 😃 .


