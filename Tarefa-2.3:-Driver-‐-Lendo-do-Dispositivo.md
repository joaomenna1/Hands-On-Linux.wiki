# 2.3 Leitura com ESP32

## 1. Implementação da Escrita (usb_write_serial)

**O quê:** A função usb_write_serial foi implementada para formatar um comando e seus parâmetros em uma string (ex: "SET_LED 100\n") e enviá-la ao dispositivo.
**Como:** Utiliza sprintf para a formatação e usb_bulk_msg com o pipe usb_sndbulkpipe para realizar a transmissão dos dados via USB.
**Ativação:** A chamada para usb_write_serial("SET_LED", 100) foi adicionada à função usb_probe para garantir que o comando seja enviado no momento em que o dispositivo é reconhecido pelo kernel. Isso serve como um teste imediato da funcionalidade de escrita.
**Configuração:** O baudrate na função de configuração serial foi ajustado para 9600 para corresponder à velocidade definida no firmware do ESP32, corrigindo um ponto de incompatibilidade.

## 2. Implementação da Leitura (usb_read_serial)

**O quê: **A função usb_read_serial foi implementada para ler e processar uma linha completa de dados (terminada em \n) enviada pelo dispositivo.
**Como:** A função lida com a fragmentação de dados através de um loop que acumula bytes recebidos de usb_bulk_msg (usando usb_rcvbulkpipe) em um buffer (recv_line). O loop só termina quando o caractere \n é detectado.
**Processamento:** Após receber a linha completa, a string é finalizada com \0, impressa no log do kernel (dmesg) para depuração, e a função kstrtol (ou sscanf) é usada para extrair o valor numérico da resposta.
**Ativação:** A função usb_read_serial é chamada no final do usb_probe para aguardar a primeira mensagem periódica do firmware, validando que o driver consegue receber e interpretar dados de forma passiva.

<img width="866" height="202" alt="image" src="https://github.com/user-attachments/assets/e4335b91-3aa4-497a-ba77-6397d20d7bb1" />
