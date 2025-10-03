## **Objetivo Geral**

Realizar e analisar logs de Bluetooth em 2 casos de cenários diferentes:
1. Desconexão manual do dispositivo conectado;
2. Desconexão causada por perda de sinal devido à distância entre os dispositivos.

O propósito dessa etapa é identificar e diferenciar os logs para cada tipo de evento.

## **Metodologia**

A coleta de logs foi realizada utilizando ADB (_Android Debug Bridge_) logcat, com o Moto G100 servindo como _host_ e conectado a um computador. Um fone de ouvido sem fio foi utilizado como dispositivo periférico Bluetooth para os testes de conexão.

## **Cenários Propostos**
Os testes seguiram as seguintes abordagens para a coleta de dados:

1. Desconexão manual do dispositivo conectado:
> 1. **Iniciar coleta de logs:** O comando `adb logcat > logcat.txt` é executado;
> 2. **Conectar dispositivo:** O fone de ouvido Bluetooth é pareado e conectado ao smartphone;
> 3. **Desconectar manualmente:** A desconexão é iniciada ativamente pelo usuário através das configurações de Bluetooth do sistema Android;
> 4. **Finalizar coleta de logs:** A captura de logs é encerrada.

2. Desconexão por distância do dispositivo conectado:
> 1. **Iniciar coleta de logs:** O comando `adb logcat > logcat.txt` é executado;
> 2. **Conectar dispositivo:** O fone de ouvido Bluetooth é pareado e conectado ao smartphone;
> 3. **Distanciar dispositivo:** O fone de ouvido é fisicamente afastado do smartphone até que a conexão seja interrompida por perda de sinal;
> 4. **Finalizar coleta de logs:** A captura de logs é encerrada.


## **Resultados**

A investigação dos logs gerados via adb logcat iniciou-se com a busca pela expressão `bluetooth(.*)disconnected` no VSCode. Embora essa abordagem tenha confirmado os eventos de desconexão, as mensagens resultantes eram genéricas e não informavam a causa específica. A pesquisa foi então refinada, primeiro utilizando o nome do dispositivo bluetooth utilizado para o teste `edifier(.*)disconnected`, até se chegar à expressão `bluetooth(.*)reason`. A busca pela chave `bluetooth(.*)reason` se mostrou decisiva, pois revelou uma linha de log que continha explicitamente o código de motivo (_reason_) da desconexão. Esta informação foi crucial para diferenciar e compreender cada um dos cenários propostos.

A análise dos logs coletados revelou mensagens distintas para cada cenário, permitindo uma clara identificação da causa da desconexão. As mensagens de interesse foram geradas pelo componente bt_shim_hci do Android, que registra o motivo (_reason_) da desconexão de acordo com os códigos de erro do controlador HCI (Host Controller Interface) definidos na [especificação oficial do Bluetooth](https://www.bluetooth.com/wp-content/uploads/Files/Specification/HTML/Core-54/out/en/architecture,-mixing,-and-conventions/controller-error-codes.html).

O trecho de código no sistema operacional Android responsável por logar essa informação pode ser encontrado em [packages/modules/Bluetooth/system/main/shim/hci_layer.cc](https://cs.android.com/android/platform/superproject/main/+/main:packages/modules/Bluetooth/system/main/shim/hci_layer.cc;drc=61197364367c9e404c7da6900658f1b16c42d0da;l=299)

### Cenário 1: Desconexão Manual

No caso da desconexão realizada pelo usuário, o logcat registrou o seguinte evento:

```Java

09-29 11:51:45.415  2783  2963 I bt_shim_hci: packages/modules/Bluetooth/system/main/shim/hci_layer.cc:299 - operator(): ISO disconnection from GD, handle: 0x02, reason: 0x16      

```

Análise:

* `reason: 0x16` corresponde ao erro "Connection Terminated By Local Host" (Conexão Encerrada pelo Host Local).

* Conclusão: Este código confirma que a desconexão foi uma ação deliberada e iniciada pelo dispositivo local (o smartphone), o que corresponde exatamente ao procedimento realizado.

### Cenário 2: Desconexão por Distância

Quando a conexão foi perdida devido ao afastamento dos dispositivos, o log apresentou uma _reason_ diferente:

```Java

09-29 11:07:45.052  2783  2963 I bt_shim_hci: packages/modules/Bluetooth/system/main/shim/hci_layer.cc:299 - operator(): ISO disconnection from GD, handle: 0x03, reason: 0x08      

```

Análise:

* `reason: 0x08` corresponde ao erro "Connection Timeout" (Tempo Limite de Conexão Esgotado).

* Conclusão: Essa mensagem de log indica que a conexão foi encerrada porque o controlador não recebeu uma resposta do periférico dentro do intervalo de tempo esperado. Isso é característico de uma perda de comunicação por barreiras físicas ou distância excessiva.

### Evidências:

A linha de log encontrada no [_logcatManual_](https://github.com/kidkmon/Hands-On-Bluetooth-01/blob/main/logs/logcatManual.txt) procurando por `bluetooth(.*)reason`:

<img width="1544" height="40" alt="image" src="https://github.com/user-attachments/assets/83d1e825-5b60-463b-8342-6d600a981737" />

<br> </br>

A linha de log encontrada no [_logcatDistance.txt_](https://github.com/kidkmon/Hands-On-Bluetooth-01/blob/main/logs/logcatDistance.txt) procurando por `bluetooth(.*)reason`:

<img width="1552" height="37" alt="Screenshot_20250930_104733" src="https://github.com/user-attachments/assets/4ae79a0d-925c-43b4-ba88-bf442e082926" />

## **Alunos Responsáveis e Contribuições**

| Aluno(a) | Principais Contribuições |
| :--- | :--- |
| **[Kid Mendes]** | Pesquisa, coleta de logs e documentação |
| **[Matheus Fernandes]** | Pesquisa, coleta de logs e documentação |