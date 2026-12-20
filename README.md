# Microcontroller project

Projeto com o microcontrolador ATmega328P: um programa em C que controla a velocidade de um motor por PWM e mede a rotação com um sensor de pulso. Os comandos e as leituras passam pela porta serial. Foi feito na disciplina de Microcontroladores, sem usar as bibliotecas do Arduino.

## Ligações

| Pino do ATmega328P | Pino no Arduino Uno | Função |
|---|---|---|
| PD6 (OC0A) | D6 | PWM para o driver do motor |
| PD2 (INT0) | D2 | Sensor de pulso, com pull-up interno |
| PD0 e PD1 | D0 e D1 | Serial, 9600 bps |

O clock é de 16 MHz.

## Comandos

Abra um terminal serial em 9600 bps, 8 bits, sem paridade.

| Entrada | Resultado |
|---|---|
| Número de 0 a 100 e Enter | Define o PWM em porcentagem |
| Letra de A a K | Define o PWM de 10 em 10%: A é 0%, B é 10%, K é 100% |

O programa responde com uma mensagem de erro se o valor passar de 100 ou se o caractere não for válido. A cada segundo ele envia a rotação e o PWM atual:

```
RPM: 1260
PWM: 50%
```

## Como funciona

O Timer 0 gera o PWM. O Timer 1 interrompe a cada segundo, guarda quantos pulsos chegaram e zera a contagem. A rotação é esse número vezes 60, dividido pelos pulsos por volta, e o valor enviado é a média das 5 últimas leituras.

O PWM muda 1% a cada 200 ms, para o motor não dar trancos. De 0 a 100%, a rampa leva 20 segundos.

O programa considera um pulso por volta. Se o seu sensor for diferente, mude `PPR` no começo do `main.c`.

## Como gravar

Abra o `Trabalho_PWM.atsln` no Atmel Studio 7 (hoje Microchip Studio), compile e grave. O código está em [`Trabalho_PWM/main.c`](Trabalho_PWM/main.c).

## Autores

João Emiliano Helrighel Freitas ([@JonHelrighel](https://github.com/JonHelrighel)) e [@Dawnieljs](https://github.com/Dawnieljs)
