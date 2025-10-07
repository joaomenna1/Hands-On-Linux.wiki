# Tarefa 2.1: Driver - Conexão, Configuração e Carregamento
- Adicionar descrição e evidencias aqui

Foi realizado o passo a passo para configurar o ambiente para que o driver mínimo consiga ser compilado, carregado e conectado ao dispositivo USB corretamente, utilizando as ferramentas:

* probe_2025.c (código-fonte inicial do driver)

* Makefile (para compilação)

* /etc/modprobe.d/blacklist.conf

Objetivo final foi alcançado no qual se esperava:
O driver probe_2025.ko carrega sem erros, e as mensagens "SmartLamp: Dispositivo conectado", "SmartLamp: Configurando a porta serial..." e "SmartLamp: Baud rate configurado para 9600" aparecem no dmesg.

Como pode-se observar na figura abaixo:

<img width="1920" height="1080" alt="Screenshot_20251002_194613" src="https://github.com/user-attachments/assets/0078b396-8260-4448-8201-e6abb1adf78a" />
