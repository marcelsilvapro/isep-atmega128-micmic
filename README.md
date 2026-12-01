# Sistemas Embebidos em ATmega128 (Assembly AVR & C)

Conjunto de projetos *bare-metal* desenvolvidos para o microcontrolador **ATmega128** (16 MHz) em **Assembly AVR** e **Linguagem C**, abrangendo manipulação direta de registos, temporizadores/interrupções, multiplexagem de displays de 7 segmentos, PWM, comunicação série RS232 (USART), conversão A/D, controlo de motores DC e passo-a-passo, e leitura de encoder por *Input Capture*.

Projetos académicos realizados no âmbito da unidade curricular **MICMIC (Microprocessadores e Microcontroladores)** da **Licenciatura em Engenharia Eletrotécnica e de Computadores (LEEC)** no **ISEP** (2.º ano, 1.º semestre, 2025/2026).

---

## Trabalho 1 — Programação em Assembly AVR (`trabalho1-assembly/`)

Desenvolvimento de 5 aplicações progressivas em **Assembly AVR**, explorando portos de I/O, temporizadores em modo CTC, *debounce* por software, máquinas de estados e multiplexagem de displays de 7 segmentos:

| Funcionamento | Pasta | Descrição |
| :--- | :--- | :--- |
| **Func 1** | [`trabalho1-assembly/Func1`](trabalho1-assembly/Func1) | Controlo direto dos 8 LEDs (`D1`–`D8` em `PORTC`) através dos *switches* (`SW1`–`SW4`, `SW6` em `PORTA`). |
| **Func 2** | [`trabalho1-assembly/Func2`](trabalho1-assembly/Func2) | Sequenciador de LEDs temporizado: ativação sequencial `D1 → D8` a **1 s** (`SW1`), desativação inversa `D8 → D1` a **0,5 s** (`SW2`) e pausa/retoma (`SW6`). |
| **Func 3** | [`trabalho1-assembly/Func3`](trabalho1-assembly/Func3) | Controlo de sistema de furação de placas (motor de transporte `M`, sensor de presença `SP`, motor de furação `MF` 500 ms + pausa 500 ms), seleção de 1 a 9 placas no display de 7 segmentos e *debounce* de 2 ms nos botões `S`, `NI` e `ND`. |
| **Func 4** | [`trabalho1-assembly/Func4`](trabalho1-assembly/Func4) | Roleta de números (`0` a `5` a 2 Hz) num display de 7 segmentos com base de tempo de 2 ms via **TC0 (CTC)**, paragem com intermitência a 1 Hz durante 3 s. |
| **Func 5** | [`trabalho1-assembly/Func5`](trabalho1-assembly/Func5) | Jogo **Mastermind** nos 4 displays de 7 segmentos multiplexados: definição de código secreto de 4 dígitos, até 8 tentativas indicadas nos LEDs `D1`–`D8`, validação de acertos e sinalização de vitória a 1 Hz. |

---

## Trabalho 2 — Programação em C & Assembly AVR (`trabalho2-c/`)

Sistema embebido incremental em **Linguagem C** (com sub-rotina de leitura ADC em **Assembly AVR**, `adc_read.S`) para controlo de atuadores, comunicação série e medição de velocidade:

| Funcionamento | Pasta | Descrição |
| :--- | :--- | :--- |
| **Func 1** | [`trabalho2-c/Func1`](trabalho2-c/Func1) | Controlo de velocidade de motor DC por **PWM** (**TC2**, ~500 Hz em `PB7`), inversão de sentido (`PB5`/`PB6`) com paragem de segurança de **250 ms**, base de tempo de 5 ms (**TC0 CTC**) e apresentação percentual + sinal negativo no display de 7 segmentos. |
| **Func 2** | [`trabalho2-c/Func2`](trabalho2-c/Func2) | Comunicação série assíncrona **USART1 (RS232 — 9600 bps, 8N2)** para controlo remoto via PC (`P`, `1`, `2`, `+`, `-`, `I`, pedido de *duty cycle* `B`) e seleção entre **Modo Switches (`S`)** e **Modo Digital (`D`)**. |
| **Func 3** | [`trabalho2-c/Func3`](trabalho2-c/Func3) | **Modo Analógico (`A`)**: controlo de velocidade por potenciómetro (0–99%) através da média de 4 leituras consecutivas de 8 bits do **ADC0**, com rotina de aquisição implementada em **Assembly** (`adc_read.S`). |
| **Func 4** | [`trabalho2-c/Func4`](trabalho2-c/Func4) | **Modo Motor Passo-a-Passo (`M`)**: posicionamento em passo completo (`PE0`–`PE3`, 25 ms/passo) via comandos USART1 (`Valor\r\n`, referência `R`, `+`, `-`) e apresentação da posição relativa no display. |
| **Func 5** | [`trabalho2-c/Func5`](trabalho2-c/Func5) | **Modo Velocidade (`V`)**: medição da velocidade de rotação do motor DC em **RPM** a partir do sensor ótico/encoder ligado ao **Input Capture do Timer1 (`ICP1` / `PD4`)**, com apresentação nos 4 displays de 7 segmentos. |

---

## Estrutura do Repositório

```text
isep-atmega128-micmic/
├── trabalho1-assembly/
│   ├── Func1/ … Func5/         # Projetos Microchip Studio (Assembly AVR)
├── trabalho2-c/
│   ├── Func1/ … Func5/         # Projetos Microchip Studio (C + adc_read.S)
├── docs/
│   ├── Trabalho_1.pdf          # Enunciado do Trabalho 1 (Assembly)
│   └── Trabalho_2.pdf          # Enunciado do Trabalho 2 (C + Assembly)
├── .gitignore
└── README.md
```

---

## Hardware e Ferramentas

- **Microcontrolador:** Microchip/Atmel **ATmega128** (placa ET-BASE AVR ATmega128, clock de 16 MHz)
- **Periféricos:** Placa de I/O DEE-KIO-010 (4 displays 7 segmentos multiplexados, 8 LEDs, 6 *switches*), placa de motor DC com encoder ótico, potenciómetro (ADC0), motor passo-a-passo e interface RS232
- **Linguagens:** Assembly AVR e C (`avr-gcc`)
- **IDE / Ferramentas:** Microchip Studio (Atmel Studio 7) e terminal série (ex.: PuTTY a 9600 bps, 8N2)

---

## Como Abrir e Compilar

1. Abrir o ficheiro `.atsln` correspondente ao funcionamento pretendido no **Microchip Studio** (ou **Atmel Studio 7**).
2. Selecionar o alvo **ATmega128** e compilar (`Build Solution` / `F7`).
3. Gravar o ficheiro `.hex` gerado no microcontrolador através do programador ISP (ou testar em simulação no Proteus).

---

## Documentação

- [docs/Trabalho_1.pdf](docs/Trabalho_1.pdf) — Especificação técnica do Trabalho 1 (Assembly AVR).
- [docs/Trabalho_2.pdf](docs/Trabalho_2.pdf) — Especificação técnica do Trabalho 2 (Linguagem C + Assembly AVR).

---

## Contexto Académico

- **Instituição:** Instituto Superior de Engenharia do Porto (ISEP)
- **Curso:** Licenciatura em Engenharia Eletrotécnica e de Computadores (LEEC)
- **Unidade Curricular:** Microprocessadores e Microcontroladores (MICMIC) — 2025/2026
