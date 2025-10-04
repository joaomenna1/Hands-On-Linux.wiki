# Equipe 04
* Diego Furtado
* Elian Pinheiro
* Joao Roberto
* Lucas Viana 
* Davi da Silva
* Adriano Brandao

## Atividade 1.1 Validação do Ambiente e Conexão da Placa

Foi necessário tirar do blacklist a esp32;
Foram necessários os comandos abaixo:
```- lsmod | grep cp210
- sudo modprobe cp210x
- sudo usermod -a -G dialout $USER
- reiniciar o pc
- sudo udevadm control --reload-rules
- sudo udevadm trigger
- ls /dev/ttyUSB*
```

após os comandos acima a opção "porta" apareceu no arduino IDE, tanto segurando o botão boot quando simplesmente plugando o cabo sem apertar o botão boot;

Foi necessário alterar o valor do bauldrate no código de teste para 921600

<img width="1920" height="1080" alt="Screenshot_20250930_200531" src="https://github.com/user-attachments/assets/50b5a991-3fa7-45fb-99dd-6384f3cdf086" />

Contrbiuidores:
- Diego Furtado, Joao Roberto;

========================================

## Atividade 1.2 Prototipação e Teste do LED

- Realizada prototipação;
- Escrita do código para blinkar o led;
- código: https://github.com/joaomenna1/Hands-On-Linux/blob/main/blink.ino

- Protoboard:  
![protoboard](https://github.com/user-attachments/assets/64a67d36-9093-43e3-ab8a-8e72035be7a4)

- Vídeo:

https://github.com/user-attachments/assets/526c937d-00b2-4911-a5e4-af9ea123fbb6



Contribuidores:
- Diego Furtado - Prototipação. escrita do código de blinkar, fotografia da protoboard e testes.

=========================================

## Atividade 1.3 Prototipação e Teste do Sensor LDR

O LDR precisa de um resistor pois:

1. Variação de Tensão:

    O LDR, ao ser iluminado, apresenta uma resistência baixa, levando a uma maior corrente elétrica. No escuro, sua resistência aumenta, resultando em menor corrente.
    Usar um resistor em série com o LDR cria um divisor de tensão, que ajuda a converter essas variações de resistência em variações de tensão, que são lidas pelo pino ADC.

2. Limitar a Tensão na Entrada:

    O pino ADC do microcontrolador (como o ESP32) tem um limite de tensão (geralmente 0 a 3.3V). Sem um resistor, pode ocorrer uma tensão excessiva, potencialmente danificando o pino ADC.
    Com um resistor, a tensão na entrada do ADC fica dentro do intervalo seguro, garantindo o funcionamento adequado do circuito.

- Código: https://github.com/joaomenna1/Hands-On-Linux/blob/main/LDR_read.ino

- Protoboard:
![5113856820656147251](https://github.com/user-attachments/assets/62970cad-7e92-4be6-89e1-8c3a4218909d)

- Screenshot teste LDR:
<img width="1920" height="1080" alt="LDRteste" src="https://github.com/user-attachments/assets/8dd74556-16fd-424b-9b5e-3f4d8dbd1d6c" />

Contribuidores:
- Diego Furtado - Prototipação. escrita do código do LDR, fotografia da protoboard e testes.

## Atividade 1.4 Firmware - Implementação do Protocolo de Comunicação Serial
Esta tarefa envolve a criação do firmware completo para o dispositivo SmartLamp, que gerencia a intensidade do LED e a leitura do sensor de luz (LDR). O foco principal é a implementação do protocolo de comunicação serial via USB.

Nesta atividade foram implementados os seguintes items:
* Definição dos Pinos e Variáveis. Foi finalizado as definições de pinos (ledPin, ldrPin) e variáveis (ledValue inicial, ldrMax baseado em testes, thresholdValue).
* Na função loop(), foi implementado a leitura de comandos da Serial. Use Serial.available() e Serial.readStringUntil('\n') para ler comandos completos.
* Foi implementado a função processCommand(). Processe cada comando recebido, compare com os comandos válidos e execute a ação correspondente, enviando a resposta adequada via Serial.println().
* Foi implementado a função ledUpdate(). Converta o valor do LED (0-100) para PWM (0-255) e envie para o pino usando analogWrite().
* Foi implementado a função ldrGetValue(). Leia o valor analógico do LDR com analogRead(), normalize para 0-100 usando ldrMax, e retorne o valor.
* Foi implementado o envio periódico. Usando millis() para controlar o tempo e enviar RES GET_LDR Z a cada 2 segundos automaticamente, independente de comandos recebidos.
* Foi testado com Monitor Serial. Use o Monitor Serial da Arduino IDE para enviar comandos e verificar as respostas.

https://github.com/user-attachments/assets/f7991dfc-2970-4b32-9d42-45f346be0bcd

Contribuintes: Elian Pinheiro, Lucas Viana Torres, Diego Furtado

## 2.1 Tarefa - Driver: Conexão, Configuração e Carregamento
Nesta atividade foram implementados os seguintes items:
* Passo 1: Identificar o Dispositivo. Conecte o SmartLamp e use lsusb para encontrar o VendorID e ProductID.
* Passo 2: Atualizar o Código-Fonte. Em probe_2025.c, substitua os placeholders SUBSTITUA_PELO_VENDORID e SUBSTITUA_PELO_PRODUCTID pelos valores * encontrados (em formato hexadecimal, ex: 0x10C4).
* Passo 3: Configurar o Blacklist. Edite /etc/modprobe.d/blacklist.conf como sudo e adicione a linha blacklist cp210x para impedir que o driver padrão cp210x seja carregado automaticamente.
* Passo 4: Compilar o Driver. Execute make para gerar o arquivo probe_2025.ko.
* Passo 5: Carregar e Verificar. Com o SmartLamp conectado, carregue o driver com sudo insmod probe_2025.ko e verifique os logs com dmesg.

**NESTA ATIVIDADE SEM QUERER SUBI UM COMMIT USANDO UMA CONTA QUE ESTAVA LOGADA EM MINHA MÁQUINA. A conta: PedroAbensur, mas era para ser O-orion(Lucas Viana Torres)**

Contribuientes: Lucas Viana Torres, Elian Pinheiro, Davi da Silva

## 2.2 Tarefa - Driver - Escrevendo para o Dispositivo
Nesta atividade foram implementados os seguintes itens:
 Passo 1: Entender o Código Base. Abra o arquivo serial_write_2025.c e analise a estrutura. Observe que a função usb_write_serial está declarada mas não implementada completamente.

* Passo 2: Implementar usb_write_serial. Na função usb_write_serial (aproximadamente linha 116):
  a) Formate o comando no buffer usb_out_buffer no formato "COMANDO PARAMETRO\n" usando sprintf.
  b) Envie o buffer pela USB usando usb_bulk_msg. Você precisará descobrir os parâmetros corretos consultando a documentação do kernel ou exemplos    similares.
  c) Verifique o valor de retorno. Se diferente de 0, imprima uma mensagem de erro e retorne -1.
  d) Se sucesso, retorne 0.
* Passo 3: Ativar o Envio no usb_probe. Na função usb_probe (aproximadamente linha 103), descomente a linha que chama usb_write_serial("SET_LED", 100).
* Passo 4: Compilar e Testar. Execute make para compilar o driver. Com o SmartLamp conectado e firmware rodando, carregue o driver com sudo insmod serial_write_2025.ko.

**NESTA ATIVIDADE SEM QUERER SUBI UM COMMIT USANDO UMA CONTA QUE ESTAVA LOGADA EM MINHA MÁQUINA. A conta: PedroAbensur, mas era para ser O-orion(Lucas Viana Torres)**

Contribuintes: Adriano Brandao, Lucas Viana Torres, Elian Pinheiro
