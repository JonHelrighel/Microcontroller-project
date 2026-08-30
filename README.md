# Microcontroller-project — Trabalho_PWM

Trabalho da disciplina de Microcontroladores, feito em C no Atmel Studio pra um ATmega328P (o mesmo chip do Arduino Uno, só que direto no registrador, sem framework Arduino).

A ideia é controlar a velocidade de um motor via PWM e, ao mesmo tempo, medir o RPM real dele com um sensor de pulso, tudo interagindo por UART (serial). Dá pra digitar um número de 0 a 100 (percentual do duty cycle) ou usar as letras de A a K como atalho pra passos de 10 em 10%.

Como funciona, por baixo dos panos:

- O PWM sai no pino PD6 (Fast PWM, Timer0), com duty cycle controlado por software.
- Um sensor de pulso entra no PD2 e gera uma interrupção (INT0) a cada pulso — uso isso pra contar quantos pulsos chegam por segundo (via Timer1 configurado pra interromper a cada 1s) e calcular o RPM.
- O RPM lido passa por um filtro de média móvel (últimas 5 leituras) pra não ficar oscilando feito doido na tela.
- E o duty cycle não pula direto pro valor pedido — ele sobe/desce 1% a cada 200ms, então tem uma rampa suave em vez de um salto brusco quando você muda o setpoint.

Só tem o `main.c` mesmo, é um projeto pequeno e direto — a solução do Atmel Studio (`.atsln`/`.cproj`) já está configurada pra ATmega328P, é só abrir e compilar.
