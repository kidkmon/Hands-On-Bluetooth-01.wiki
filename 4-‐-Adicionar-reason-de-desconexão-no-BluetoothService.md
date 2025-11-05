## **Objetivo Geral**

Localizar onde ocorre a chamada do método de Disconnect de um dispositivo bluetooth e adicionar um parâmetro extra com o motivo da desconexão na intent.

## **Metodologia**

A pesquisa para descobrir a chamada do método de desconexão de um dispositivo bluetooth desconectado foi realizada através do ACS (Android Code Search).

## **Resultados**

1. BluetoothStatusCode - Classe responsável por criar os status code de cada reason do Bluetooth.

ERROR_DISCONNECT_REASON_TIMEOUT - código que será utilizado para localizar a reason.

<img width="841" height="209" alt="Screenshot_20251008_192721" src="https://github.com/user-attachments/assets/082cd520-274a-4230-9e2f-e1b9fd2b04bf" />

    packages/modules/Bluetooth/framework/java/android/bluetooth/BluetoothStatusCodes.java

2. AdapterService.DisconnectReason - Método responsável por fazer a conversão do código de desconexão HCI para código de desconexão Android. 

<img width="823" height="566" alt="Screenshot_20251010_194413" src="https://github.com/user-attachments/assets/e0b660db-d599-4eee-8505-b21ba9135d98" />


    packages/modules/Bluetooth/android/app/src/com/android/bluetooth/btservice/AdapterService.java

3. RemoteDevices.aclStateChangeCallback - callback responsável por tratar qualquer mudança de estado do ACL

<img width="690" height="214" alt="Screenshot_20251010_195248" src="https://github.com/user-attachments/assets/6cb130c9-2d44-44ed-9639-d1a911d23b6e" />

   packages/modules/Bluetooth/android/app/src/com/android/bluetooth/btservice/RemoteDevices.java

4. Adicionar reason de desconexão quando é do tipo timeout dentro do aclStateChangeCallback

<img width="794" height="149" alt="Screenshot_20251010_195423" src="https://github.com/user-attachments/assets/0b9a633d-9720-42f1-998c-2fc558a1fb01" />

   packages/modules/Bluetooth/android/app/src/com/android/bluetooth/btservice/RemoteDevices.java

## Desafios e Problemas

Ao realizar os testes para pegar o motivo de desconexão Bluetooth, não conseguimos pegar os logs relacionados à nossa função, então decidimos abandonar essa abordagem no arquivo RemoteDevices.java e seguimos a abordagem mexendo no arquivo btm_acl.cc, segue a wiki: [5 ‐ Expor o RSSI e Reason para a camada Java para FW acessar](https://github.com/kidkmon/Hands-On-Bluetooth-01/wiki/5-%E2%80%90-Expor-o-RSSI-e-Reason-para-a-camada-Java-para-FW-acessar)

## **Alunos Responsáveis e Contribuições**

| Aluno(a) | Principais Contribuições |
| :--- | :--- |
| **Kid Mendes** | Pesquisa, implementação, testes e documentação |
| **Matheus Oliveira** | Pesquisa, testes e documentação |