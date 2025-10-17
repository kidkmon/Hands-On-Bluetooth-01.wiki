## **Objetivo Geral**

* Alterar o código do arquivo `connected_devices.xml` para implementar a tag `SwitchPreference` do botão que será responsável por ligar/desligar o recurso de monitoramento inteligente.

* Alterar o código da classe `ConnectedDeviceDashboardFragment.java` para implementar um método que irá confirmar que o botão switch está sendo reconhecido pela classe `.java`.

## **Metodologia**

A pesquisa para descobrir quais arquivos deveriam ser modificados foi realizada através da análise do código-fonte do LineageOS no GitHub.

Após o estudo, foi constatado que o arquivo responsável por renderizar a UI de dispositivos bluetooth conectados, é: `connected_devices.xml`, e o caminho para acessá-lo é: “~/aosp/packages/apps/Settings/res/xml/connected_devices.xml”.

Foi constatado também que o arquivo responsável pela interatividade da UI é:  `ConnectedDeviceDashboardFragment.java`, disponível pelo caminho: “~/aosp/packages/apps/Settings/src/com/android/settings/connecteddevice/ConnectedDeviceDashboardFragment.java”.

Com o conhecimento desses arquivos, foi iniciado o processo de implementação das alterações.

## **Resultados**

A alteração da UI connected_devices.xml consistiu em adicionar o seguinte código na estrutura do arquivo:

Imagem

A tag `SwitchPreference` implementa uma linha em uma lista de configurações, esta linha contém um título, fornecido no atributo `android:title`, um texto descritivo, fornecido no atributo `android:summary`, e um botão switch à direita, que o usuário pode interagir para alterar os estados entre ligado ou desligado (true/false). O atributo `android:key` serve para armazenar um valor que identificará unicamente este `SwitchPreference`, este identificador será utilizado pela classe Java responsável pela interatividade desse arquivo `.xml`.

Com isso, a UI passou a contar com um botão switch, que futuramente será responsável por ligar ou desligar a funcionalidade de monitoramento inteligente de dispositivos bluetooth. Abaixo é possível ver uma comparação da UI sem (à esquerda) e com (à direita) a alteração implementada.

Imagem

A alteração da classe ConfirmarNomeDaClasse.java consistiu em adicionar o seguinte método na estrutura do arquivo:

Imagem

No momento, as funções que o método “setupLeftBehindGlobalSwitch()” está exercendo são:

* Conectar o botão switch à classe Java, através do comando findPreference(), com o identificador único do switch no arquivo .xml sendo passado como parâmetro para o comando.

* Informar ao usuário, através de logs, quando ocorre uma mudança no valor do estado (“true” ou “false”) do botão switch. Essa operação é realizada pelo método “globalSwitch.setOnPreferenceChangeListener()”.

Assim, a classe passou a reconhecer as mudanças de estado do botão switch na UI e, futuramente, a partir dessas mudanças de estado, irá disparar funções que serão responsáveis por ligar ou desligar o monitoramento inteligente. Abaixo é possível ver os logs informando a mudança do estado do botão.

![Logs informando estado do botão](https://raw.githubusercontent.com/kidkmon/Hands-On-Bluetooth-01/refs/heads/main/wiki_imagens/WhatsApp%20Image%202025-10-10%20at%2019.44.34.jpeg)

## **Alunos Responsáveis e Contribuições**

| Aluno(a) | Principais Contribuições |
| :--- | :--- |
| **[Matheus Andrade]** | Pesquisa, implementação das alterações e documentação |
| **[Rivanildo Almeida]** | Pesquisa |
