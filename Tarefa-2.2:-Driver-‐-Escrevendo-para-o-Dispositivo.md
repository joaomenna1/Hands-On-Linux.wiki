# Tarefa 2.2: Driver - Escrevendo para o Dispositivo

Esta atividade documenta o processo de implementação da funcionalidade de escrita (write) no driver de kernel smartlamp. O objetivo principal é fazer com que o driver, ao ser carregado no sistema operacional, envie ativamente um comando para o dispositivo ESP32 via USB, alterando o estado do hardware (neste caso, acendendo um LED).

## Objetivo

Ao carregar o módulo do kernel com sudo insmod serial_write_2025.ko, o driver deve:
Identificar e conectar-se ao dispositivo SmartLamp (ESP32 com chip CP2102).
Configurar a comunicação serial com o baud rate correto (115200 bps).
Enviar o comando SET_LED 100\n para o dispositivo.
Como resultado, o LED embutido no ESP32 deve acender com intensidade máxima.

## Contexto Técnico

A comunicação entre um driver de kernel e um dispositivo USB serial, como o CP2102, envolve mais do que apenas enviar dados. É preciso primeiro configurar a interface serial usando mensagens de controle (control messages) específicas do fabricante do chip. Somente após a configuração correta (principalmente o baud rate), as mensagens de dados (bulk messages) podem ser trocadas de forma confiável.
Esta tarefa foca na implementação da função que envia os dados (usb_bulk_msg) e sua integração no fluxo de inicialização do driver (probe).
Implementação Passo a Passo
O código base fornecido já continha a estrutura do driver, incluindo as funções usb_probe e usb_disconnect, além de um esqueleto da função usb_write_serial. A implementação seguiu três passos principais:

## Passo 1: Ajuste do Baud Rate

O firmware do ESP32 foi programado para operar a 9600 bps. O código original do driver estava configurado para 9600 bps. O primeiro passo foi alinhar essa configuração na função smartlamp_config_serial para garantir que o dispositivo e o driver "falem a mesma língua".

Arquivo: serial_write_2025.c

`
u32 baudrate = 9600;
`

## Passo 2: Implementação da Função usb_write_serial

Esta foi a parte central da tarefa. A função foi preenchida para formatar e enviar um comando para o dispositivo.
Formatação do Comando: A função sprintf foi utilizada para montar a string de comando no formato esperado pelo firmware (COMANDO PARAMETRO\n) dentro do buffer de saída (usb_out_buffer).
Envio de Dados: A função usb_bulk_msg foi chamada para transmitir o conteúdo do buffer através do endpoint de saída USB. Esta função gerencia a transferência de dados em massa para o dispositivo.
Verificação de Erro: O valor de retorno de usb_bulk_msg foi verificado. Um retorno diferente de zero indica uma falha na comunicação, que é então registrada no log do kernel (dmesg).

Arquivo: serial_write_2025.c

`static int usb_write_serial(char *cmd, int param) {
    int ret, actual_len;

    printk(KERN_INFO "SmartLamp: Enviando comando: %s %d\n", cmd, param);

    // Formata o comando no buffer de saída
    sprintf(usb_out_buffer, "%s %d\n", cmd, param);

    // Envia o buffer pela USB usando usb_bulk_msg
    ret = usb_bulk_msg(smartlamp_device, usb_sndbulkpipe(smartlamp_device, usb_out),
                       usb_out_buffer, strlen(usb_out_buffer), &actual_len, 1000);

    // Verifica o valor de retorno
    if (ret) {
        printk(KERN_ERR "SmartLamp: Erro ao enviar comando via bulk message (código: %d)\n", ret);
        return ret;
    }

    printk(KERN_INFO "SmartLamp: Comando enviado com sucesso (%d bytes).\n", actual_len);
    return 0;
}
`

## Passo 3: Ativação do Envio no usb_probe

Finalmente, para que o comando fosse enviado no momento da inicialização, a chamada para usb_write_serial foi descomentada dentro da função usb_probe. Esta função é executada pelo kernel assim que o dispositivo correspondente ao VendorID e ProductID é conectado.
Arquivo: serial_write_2025.c

`// ... na função usb_probe ...
// A linha foi descomentada para chamar a função de escrita.
ret = usb_write_serial("SET_LED", 100);
if (ret) {
    printk(KERN_ERR "SmartLamp: Falha ao enviar o comando inicial.\n");
}
// ...
`


Segue abaixo a imagem que evidencia as trocas de mensagens entre os equipamentos:

<img width="796" height="129" alt="image" src="https://github.com/user-attachments/assets/2f5a2dfe-98f2-4cd0-a41e-988a28f1ff5e" />
