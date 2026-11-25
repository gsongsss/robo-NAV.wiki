
<img width="547" height="479" alt="image" src="https://github.com/user-attachments/assets/b016b491-8ad3-4e7d-820d-fbe21cbd65f6" />


Markdown

este circuito representa um sistema de locomoção diferencial controlado por **Arduino Uno**, composto por:

Controle: arduino Uno
Sensoriamento: sensor ultrassônico HC-SR04 (detecção de obstáculos por tempo de voo de pulso ultrassônico)
Acionamento de potência: Ponte H L293D montada em protoboard
Tração: 2x motores DC com redução
Energia: Bateria de 9v dedicada ao estágio de potência (com referenciamento de gnd comum)

 operação
-HC-SR04 mede a distância até objetos à frente.
-Arduino Uno processa a leitura e seleciona o padrão de movimento.
-L293D recebe os sinais lógicos do Arduino e controla o sentido/acionamento dos dois motores DC.