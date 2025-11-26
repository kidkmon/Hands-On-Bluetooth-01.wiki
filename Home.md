###  Objetivo Geral:
Monitorar a conexão de dispositivos Bluetooth e notificar quando um dispositivo for esquecido;

### Integrantes:
* Juan Mendes: Engenheiro de UI e Persistëncia e Engenheiro de Lógica e Heurísticas
* Kid Mendes: Engenheiro de Serviço de Sistema, Engenheiro de QA e Desempenho, Escritor da Documentação e Mantenedor do Projeto
* Matheus Andrade: Engenheiro de UI e Persistência e Engenheiro de Conectividade
* Matheus Oliveira: Engenheiro de Serviço de Sistema, Engenheiro de Lógica e Heurísticas e Engenheiro de Conectividade
* Rivanildo Almeida: Engenheiro de Lógica e Heurísticas e Engenheiro de Conectividade
* Tarcísio Marinho: Engenheiro de Conectividade e Engenheiro de QA e Desempenho

### Cronograma: 

1° Ciclo – 22/09 – 03/10
* Estudo da captura de dados RSSI via Bluetooth;
* Estudo da customização da UI da seção Bluetooth no app de Configurações;
* Criação e configuração do repositório no GitHub do projeto;
* Planejar funcionalidades e parte visual do monitoramento.

2° Ciclo – 06/10 – 05/11
* Build do LineageOS no Moto G100;
* Desenvolver método para captura do motivo de desconexão e sinal RSSI do dispositivo conectado no AOSP;
* Desenvolver método para expor reason e RSSI através do JNI;
* Customizar UI da seção Bluetooth no app de Configurações.

3° Ciclo – 06/11 – 26/11
* Criar sistema de notificação para dispositivos esquecidos;
* Desenvolver SystemService para obter dados do RSSI na camada de aplicação;
* Customização da UI;
* Correção dos principais bugs reportados;
* Medição do consumo de bateria e otimização;
* Calibrar lógica do algoritmo de monitoramento para garantir alertas corretos e evitar falsos positivos ou falsos negativos.



