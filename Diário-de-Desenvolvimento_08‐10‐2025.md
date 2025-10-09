## Estudo, exploração e coleta de dados de cenários de testes específicos.
**Presentes:** Kid, Matheus A., Matheus O., Rivanildo, Tarcísio

**Atividades:**
- Estudo de como alterar a UI de Settings na parte do Bluetooth;
- Início da implementação para adicionar reason de desconexão no Bluetooth;
- Capturar dados de RSSI Bluetooth no AOSP.

**Problemas encontrados:**

Em um dos emuladores do Android o botão switch não foi renderizado na tela de Settings do bluetooth, provavelmente porque o layout padrão que a tag `Preference` utiliza não contém o contêiner para o widget do switch. A solução será especificar o layout que deverá ser usado para o widget, através do código:
`settings:widgetLayout="@layout/preference_widget_switch_compat"`

**Evidências:**

[Logs]()

[Wiki]()

[Screenshot da tela de Settings do Bluetooth com xml alterado](https://raw.githubusercontent.com/kidkmon/Hands-On-Bluetooth-01/refs/heads/main/wiki_imagens/5132018210126367558.jpg)


**Próximos passos:**
- Alterar o código xml da `Preference` do botão switch, para especificar qual layout deverá ser utilizado.

- Editar o arquivo `.java` referente ao xml `bluetooth_settings.xml` para adicionar a lógica de persistência das preferências do usuário.