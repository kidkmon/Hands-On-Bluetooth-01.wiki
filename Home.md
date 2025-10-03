## B-Remeber Home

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
* Criação e configuração do repositório no GitHub do projeto;
* Elaboração e desenvolvimento das tasks iniciais.

2° Ciclo – 06/10 – 17/10
* Implementar a lógica para obter o motivo da desconexão bluetooth e histórico de sinal RSSI do dispositivo pareado;
* Implementar a lógica para salvar e carregar as preferências do usuário quanto a qual dispositivo pareado monitorar e quais são as “Zonas Seguras”;
* Implementar a interface do usuário e integrá-la à lógica de persistência.

3° Ciclo – 20/10 – 14/11
* Implementar o algoritmo de Heurística para decidir, à partir da análise de dados reais (dispositivo desconectado, motivo da desconexão, histórico de RSSI e dispositivo não conectado a uma zona segura), quando emitir uma notificação para o usuário;
* Integrar a UI e lógica heurística ao serviço;
* Implementar o serviço de sistema, com a lógica da máquina de estados (modos ativo e passivo) para gerenciar o consumo de energia.

4° Ciclo – 17/11 – 28/11
* Correção dos principais bugs reportados;
* Medição do consumo de bateria e otimização;
* Calibrar lógica do algoritmo de heurística para garantir alertas corretos e evitar falsos positivos ou falsos negativos.


