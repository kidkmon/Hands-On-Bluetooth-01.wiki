## Objetivo
O objetivo principal foi validar um método para capturar o RSSI de um dispositivo Bluetooth específico (um fone de ouvido) usando ferramentas de linha de comando no Linux, e verificar a correlação entre o valor do RSSI e a distância física entre o dispositivo e o receptor.

***

## Conceitos Chave
* **RSSI (Received Signal Strength Indicator):** Medida da potência do sinal de rádio recebido, expressa em decibéis-miliwatts (dBm). Os valores são negativos, e quanto mais próximo de 0, mais forte é o sinal.

* **Bluetooth Classic (BR/EDR):** Padrão de Bluetooth usado para streaming de áudio e dados contínuos (ex: fones de ouvido, caixas de som). O processo de descoberta (`discovery`) é menos frequente que no BLE.

* **Bluetooth Low Energy (BLE):** Padrão otimizado para baixo consumo, ideal para sensores e dispositivos que enviam pequenos pacotes de dados periodicamente (ex: iBeacons, smart bands). Ele anuncia (`advertises`) sua presença constantemente, facilitando a detecção contínua.

***

## Metodologia e Ferramentas
O estudo foi conduzido em um ambiente Linux utilizando as ferramentas do pacote bluez.

* Ferramenta Principal: `btmgmt`

* Comando de Descoberta: O comando abaixo foi utilizado para encontrar todos os dispositivos próximos e filtrar as informações relevantes.
```Bash
sudo btmgmt find
```

* Comando Final para Captura: Após identificar o MAC Address do dispositivo-alvo, o seguinte comando foi usado para isolar e capturar seu RSSI:

```Bash
# Onde <enderecomac> deve ser substituído pelo endereço do seu dispositivo
sudo btmgmt find | grep rssi | grep "<enderecomac>"
```

***

## Experimento Prático e Resultados

Um fone de ouvido Bluetooth foi usado como dispositivo-alvo. O receptor era um notebook rodando Linux. Foram realizados testes em diferentes cenários de proximidade.

* Dispositivo-Alvo Identificado: 41:42:FF:73:76:02, tipo BR/EDR (Bluetooth Classic).

Os resultados obtidos foram os seguintes:

![photo_5109383874210368338_x](https://github.com/user-attachments/assets/e7211d58-5468-4ffa-9cc2-636a399f4315)

> Dispositivo sobre o notebook	-37	Sinal muito forte, indicando proximidade imediata.
>
>  Afastando o dispositivo	-61 a -83	O sinal enfraqueceu consistentemente com o aumento da distância.
>
>  Dispositivo desligado	N/A	Nenhum sinal foi detectado, como esperado

> **Observação sobre os Comandos `sort` e `uniq`**
>
> Na pipeline de comando, `sort -n` foi usado para ordenar as leituras de sinal numericamente e `uniq -w 33` para filtrar leituras repetidas do mesmo dispositivo.
>
> No contexto do teste manual (mostrado na imagem), onde cada comando é executado individualmente, o efeito prático deles é mínimo. No entanto, ambos são cruciais em um script de monitoramento contínuo para processar e limpar um grande volume de dados de forma eficaz.

## Observações Importantes

A detecção de dispositivos Bluetooth Classic (BR/EDR) pode ser menos consistente que a de dispositivos BLE, pois eles não anunciam sua presença de forma contínua. O comando btmgmt find pode precisar ser executado múltiplas vezes para obter uma leitura.


## Alunos Responsáveis e Contribuições
|Aluno |Principais Contribuições | 
| -------- | -------- | 
|Tarcísio Marinho |Pesquisa, teste inical e documentação  |  