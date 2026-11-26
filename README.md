# Sistema de Controle para Elevador de Carga Assistivo

### Automação Eletromecânica com Comando Multiponto, Intertravamento por Fim de Curso e Simulação em Proteus

![Plataforma](https://img.shields.io/badge/Plataforma-Arduino%20Nano%20(ATmega328P)-1F3A5F?style=flat-square)
![Driver](https://img.shields.io/badge/Acionamento-Ponte%20H%20L298N%20%7C%20L293D-2B4C7E?style=flat-square)
![Segurança](https://img.shields.io/badge/Seguran%C3%A7a-Fim%20de%20Curso%20%2B%20Parada-334E68?style=flat-square)
![Simulação](https://img.shields.io/badge/Simula%C3%A7%C3%A3o-Proteus%208%20Professional-1B6B52?style=flat-square)

---

Sistema embarcado de automação assistiva desenvolvido em **C++ (Arduino Nano / ATmega328P)** para controle bidirecional de um elevador de cesto destinado ao transporte vertical de cargas para **pessoas com mobilidade reduzida**.

A solução consolida comando multiponto (estações de acionamento inferior e superior ligadas em paralelo), intertravamento mecânico/lógico por chaves fim de curso, parada imediata, controle de motor DC via Ponte H e validação completa em ambiente de simulação elétrica (**Proteus 8 Professional**).

<p align="center">
  <img src="./Simula%C3%A7%C3%A3o_Eleva_Cesto.png" alt="Circuito completo simulado no Proteus 8 Professional" width="820">
  <br>
  <em>Esquemático e simulação funcional no Proteus 8: Arduino Nano, duas estações de comando (SUBIR, DESCER e PARADA), chaves fim de curso (CIMA e BAIXO), ponte H L298N, motor DC e terminal serial de diagnóstico.</em>
</p>

---

## Sumário

1. [Objetivo](#objetivo)
2. [Justificativa Técnica](#justificativa-técnica)
3. [Cenários de Uso](#cenários-de-uso)
4. [Especificações Técnicas](#especificações-técnicas)
5. [Arquitetura do Sistema e Máquina de Estados](#arquitetura-do-sistema-e-máquina-de-estados)
6. [Circuito Simulado e Mapeamento de Pinos](#circuito-simulado-e-mapeamento-de-pinos)
7. [Lista de Materiais](#lista-de-materiais)
8. [Lógica de Controle e Segurança](#lógica-de-controle-e-segurança)
9. [Simulação no Proteus e Execução](#simulação-no-proteus-e-execução)
10. [Considerações para Implementação Física](#considerações-para-implementação-física)
11. [Estrutura do Repositório](#estrutura-do-repositório)
12. [Contato](#contato)
13. [Stack Técnica e Tecnologias Utilizadas](#stack-técnica-e-tecnologias-utilizadas)

---

## Objetivo

O objetivo deste projeto é desenvolver um **sistema de controle embarcado seguro e acessível** para acionar um mecanismo de elevação vertical de cargas (cesto motorizado), oferecendo autonomia e ergonomia no transporte de objetos entre dois níveis para **pessoas com mobilidade reduzida**.

O projeto cobre o desenvolvimento completo da lógica de intertravamento e parada em **Arduino Nano**, a arquitetura de botoeiras multiponto em paralelo e a validação funcional do circuito em ambiente de simulação (**Proteus 8 Professional**) antes da montagem física.

---

## Justificativa Técnica

Soluções comerciais de elevadores residenciais ou monta-cargas costumam ter custo proibitivo para adaptações domésticas de acessibilidade. Por outro lado, acionamentos improvisados apenas com chaves reversoras manuais sem controle lógico expõem o mecanismo a sobrecurso nos batentes, inversão brusca de motor e ausência de parada acessível em ambos os pavimentos.

As escolhas técnicas adotadas buscam equilibrar simplicidade construtiva e segurança operacional:

- **Intertravamento Lógico e Detecção de Transição:** o controlador impede a partida contra um fim de curso já acionado e desliga imediatamente o motor diante de qualquer alteração inesperada nas chaves `CIMA` ou `BAIXO` durante o deslocamento.
- **Comando Multiponto em Paralelo com `INPUT_PULLUP`:** utilizar entradas ativas em nível baixo (`LOW`) simplifica a instalação das estações superior e inferior em paralelo e reduz a contagem de componentes externos no circuito lógico.
- **Separação entre Lógica (`5 V`) e Potência do Motor (`12 V+`):** alimentações dedicadas com referência `GND` comum evitam resets do microcontrolador provocados por picos de corrente na partida do motor DC.
- **Validação Prévia em Simulador (Proteus 8):** testar toda a máquina de estados e o monitoramento serial no ambiente `ElevaCesto.pdsprj` reduz drasticamente o risco de falhas mecânicas ou elétricas na fase de bancada.

---

## Cenários de Uso

| Cenário de Aplicação | Como o Sistema Atua | Benefício Direto |
| :--- | :--- | :--- |
| **Residências Adaptadas (Tecnologia Assistiva)** | Transporte vertical de compras, utensílios ou roupas entre térreo e pavimento superior acionado por qualquer uma das duas estações. | Maior autonomia e redução de esforço físico ou risco de queda em escadas para pessoas com mobilidade reduzida. |
| **Pequenos Monta-Cargas Comerciais ou Domésticos** | Elevação controlada de cestos entre bancadas, cozinhas, estoques ou mezaninos com parada precisa nos limites mecânicos. | Operação simples por botões dedicados (`SUBIR`, `DESCER`, `PARADA`) e proteção contra fim de curso. |
| **Prototipagem e Ensino de Automação Eletromecânica** | Base simulável em Proteus 8 demonstrando Ponte H, lógica ativa baixa, intertravamento de fins de curso e máquina de estados. | Referência didática e prática pronta para evolução com drivers de maior potência ou controle remoto. |

---

## Especificações Técnicas

O projeto resolve o acionamento seguro de um mecanismo vertical de cesto com foco em simplicidade construtiva, baixo custo de reprodução e previsibilidade operacional. A separação entre alimentação lógica (`5 V`) e barramento de potência do motor (`12 V+`), associada ao uso de entradas em lógica ativa baixa (`INPUT_PULLUP`), simplifica a fiação das botoeiras remotas e aumenta a estabilidade do controlador.

| Parâmetro | Especificação |
| :--- | :--- |
| **Controlador** | Arduino Nano (`ATmega328P`) |
| **Estágio de Potência** | Driver Ponte H com interface `ENA / IN1 / IN2` (`L298N` na simulação; compatível com `L293D` ou drivers de maior corrente) |
| **Comando Multiponto** | 2 estações em paralelo (superior e inferior), cada uma com `SUBIR`, `DESCER` e `PARADA` |
| **Intertravamento** | 2 chaves fim de curso (`CIMA` e `BAIXO`) monitoradas por nível e transição de estado |
| **Condicionamento de Entradas** | Pull-ups internos habilitados (`INPUT_PULLUP`) com acionamento por fechamento ao `GND` (ativo em `LOW`) |
| **Controle de Motor** | Reversão de sentido via `IN1`/`IN2` e habilitação/velocidade por PWM em `ENA` (`D9`) |
| **Alimentação** | Fontes separadas para lógica (`5 V`) e estágio de potência do motor (`12 V` na simulação, com referência `GND` comum) |
| **Diagnóstico** | Telemetria de estados e eventos via UART (`9600 bps`) no Monitor Serial / Virtual Terminal |
| **Ambiente de Validação** | Projeto completo em Proteus 8 Professional (`ElevaCesto.pdsprj`) |

---

## Arquitetura do Sistema e Máquina de Estados

### Arquitetura Eletromecânica

```mermaid
flowchart TB
    subgraph CMD["Comando Multiponto (Paralelo)"]
        EST1["Estação Superior (SUBIR / DESCER / PARADA)"]
        EST2["Estação Inferior (SUBIR / DESCER / PARADA)"]
    end

    subgraph SENS["Intertravamento de Curso"]
        FC_UP["Fim de Curso CIMA (D5)"]
        FC_DN["Fim de Curso BAIXO (D6)"]
    end

    MCU["Arduino Nano — ATmega328P (Entradas INPUT_PULLUP + Lógica de Segurança)"]
    DRV["Driver Ponte H L298N / L293D (ENA, IN1, IN2)"]
    PWR["Alimentação Separada (5 V Lógica / 12 V+ Motor)"]
    MOT["Motor DC do Mecanismo de Elevação"]
    SER["Monitor Serial / Virtual Terminal (9600 bps)"]

    EST1 --> MCU
    EST2 --> MCU
    FC_UP --> MCU
    FC_DN --> MCU
    MCU --> DRV
    PWR --> DRV
    DRV --> MOT
    MCU --> SER
```

### Máquina de Estados Operacional

```mermaid
stateDiagram-v2
    [*] --> PARADO: Inicialização (desligarMotor)

    PARADO --> SUBINDO: SUBIR == LOW e Fim de Curso CIMA == HIGH
    PARADO --> DESCENDO: DESCER == LOW e Fim de Curso BAIXO == HIGH

    SUBINDO --> PARADO: PARADA == LOW
    SUBINDO --> PARADO: Transição de estado em CIMA ou BAIXO

    DESCENDO --> PARADO: PARADA == LOW
    DESCENDO --> PARADO: Transição de estado em CIMA ou BAIXO
```

---

## Circuito Simulado e Mapeamento de Pinos

### Pinout do Arduino Nano (`ElevaCesto.ino` e `ElevaCesto.pdsprj`)

| Pino | Constante no Firmware | Modo | Sinal / Função | Lógica |
| :--- | :--- | :--- | :--- | :--- |
| **`D2`** | `botaoSubirPin` | `INPUT_PULLUP` | Botão `SUBIR` (estações superior e inferior em paralelo) | Ativo em `LOW` |
| **`D3`** | `botaoDescerPin` | `INPUT_PULLUP` | Botão `DESCER` (estações superior e inferior em paralelo) | Ativo em `LOW` |
| **`D4`** | `botaoParadaPin` | `INPUT_PULLUP` | Botão `PARADA` (parada imediata em ambas as estações) | Ativo em `LOW` |
| **`D5`** | `chaveCimaPin` | `INPUT_PULLUP` | Chave fim de curso superior (`CIMA`) | Livre = `HIGH` / Acionada = `LOW` |
| **`D6`** | `chaveBaixoPin` | `INPUT_PULLUP` | Chave fim de curso inferior (`BAIXO`) | Livre = `HIGH` / Acionada = `LOW` |
| **`D9`** | `motorENA` | `OUTPUT` (PWM) | Habilitação e controle PWM da Ponte H (`ENA`) | `0` = Desligado / `255` = Ligado |
| **`D10`** | `motorIN1` | `OUTPUT` | Entrada de sentido `IN1` da Ponte H | Ver tabela-verdade abaixo |
| **`D11`** | `motorIN2` | `OUTPUT` | Entrada de sentido `IN2` da Ponte H | Ver tabela-verdade abaixo |
| **`D1 (TX)`** | UART (`Serial`) | `9600 bps` | Logs de operação e depuração no Terminal Serial | Saída ASCII |

### Tabela-Verdade de Acionamento da Ponte H

| Operação | Função | `IN1 (D10)` | `IN2 (D11)` | `ENA (D9)` | Estado `motorLigado` |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Subir Cesto** | `ligarMotorSentidoCima()` | `HIGH` | `LOW` | `255` | `true` |
| **Descer Cesto** | `ligarMotorSentidoBaixo()` | `LOW` | `HIGH` | `255` | `true` |
| **Parado / Interrompido** | `desligarMotor()` | `LOW` | `LOW` | `0` | `false` |

---

## Lista de Materiais

| Quantidade | Componente | Observação Técnica |
| :---: | :--- | :--- |
| 1 | Arduino Nano (`ATmega328P`) | Controlador lógico principal |
| 6 | Push-buttons NA (3 por estação) | 3 botões (`SUBIR`, `DESCER`, `PARADA`) para a estação inferior e 3 em paralelo para a superior |
| 2 | Chaves fim de curso mecânicas | Posicionamento nas extremidades superior (`CIMA`) e inferior (`BAIXO`) do curso |
| 1 | Módulo Ponte H (`L298N` / `L293D` ou equivalente) | Dimensionar corrente nominal e dissipação conforme o motor DC utilizado |
| 1 | Motor DC com redução mecânica | Torque e rotação compatíveis com a carga e relação de polias/fuso |
| 1 | Fonte estabilizada `5 V` | Alimentação dedicada do Arduino Nano e lógica do driver |
| 1 | Fonte DC de potência (`12 V` ou tensão nominal do motor) | Alimentação exclusiva do estágio de potência com referência `GND` comum à lógica |

---

## Lógica de Controle e Segurança

O firmware `ElevaCesto.ino` implementa rotinas de proteção e diagnóstico projetadas para evitar sobrecarga mecânica nos batentes de fim de curso:

- **Estado Inicial Seguro (*Fail-Safe*):** `desligarMotor()` é executado no `setup()`, garantindo que o motor permaneça desenergizado ao ligar ou reiniciar o controlador.
- **Intertravamento de Partida:** o movimento ascendente só é autorizado se `chaveCimaPin == HIGH` (batente superior livre), e o descendente apenas se `chaveBaixoPin == HIGH` (batente inferior livre).
- **Janela de Desacople na Partida (`intervaloObstrucaoFimCurso`):** após iniciar o deslocamento a partir de uma extremidade, o controlador aguarda o tempo parametrizado (`5000 ms` por padrão, ajustável conforme a velocidade linear do cesto) para liberação mecânica da chave de origem antes de reassumir o monitoramento de borda.
- **Interrupção por Mudança de Estado nos Fins de Curso:** com o motor em operação (`motorLigado == true`), qualquer transição em `chaveCimaPin` ou `chaveBaixoPin` em relação ao estado anterior (`chaveCimaAnterior` / `chaveBaixoAnterior`) interrompe imediatamente o motor e registra o evento na serial.
- **Parada Manual Prioritária:** o acionamento de qualquer botão `PARADA` interrompe o motor imediatamente, retornando o sistema ao estado `PARADO`.

---

## Simulação no Proteus e Execução

### 1. Simulação Elétrica no Proteus 8

1. Abra o arquivo [`ElevaCesto.pdsprj`](./ElevaCesto.pdsprj) no **Proteus 8 Professional**.
2. Compile o sketch [`ElevaCesto.ino`](./ElevaCesto.ino) na Arduino IDE (placa **Arduino Nano**) para gerar o arquivo `.hex`.
3. Associe o binário `.hex` ao componente `ARD1` (Arduino Nano) no Proteus e inicie a simulação.
4. Acione as botoeiras das estações superior/inferior e as chaves fim de curso, acompanhando as mensagens de diagnóstico em tempo real no **Virtual Terminal (`9600 bps`)**.

### 2. Gravação em Bancada

1. Abra [`ElevaCesto.ino`](./ElevaCesto.ino) na Arduino IDE.
2. Ajuste `intervaloObstrucaoFimCurso` caso o tempo necessário para o cesto desacoplar do fim de curso físico seja diferente de `5000 ms`.
3. Selecione **Arduino Nano** (`ATmega328P`), realize o upload e monitore os eventos pelo Monitor Serial em `9600 baud`.

---

## Considerações para Implementação Física

Para transição do protótipo simulado para instalação mecânica real de transporte de cargas, recomenda-se observar os seguintes critérios de engenharia:

- **Dimensionamento do Estágio de Potência:** drivers como `L293D` (~600 mA/canal) e `L298N` (~2 A/canal) atendem protótipos e testes em bancada; para cargas reais com motores de maior torque, substituir por ponte H MOSFET de alta corrente (ex.: `BTS7960`) ou reversão por relés/contatores com diodos de flyback e proteção por fusível.
- **Parada de Emergência em Hardware:** em instalações físicas, complementar o botão lógico `PARADA` com um botão cogumelo de emergência **NF (Normalmente Fechado)** interrompendo fisicamente o barramento de alimentação do motor (independente do microcontrolador).
- **Fins de Curso em Lógica NF:** em campo, chaves fim de curso ligadas em modo **NF** aumentam a segurança contra rompimento acidental de cabo (*fail-safe* por quebra de fio).
- **Evolução de Temporização:** para resposta imediata do botão `PARADA` mesmo durante a janela inicial de desacople, recomenda-se evoluir `delay(intervaloObstrucaoFimCurso)` para controle não-bloqueante via `millis()`.

---

## Estrutura do Repositório

| Arquivo | Descrição |
| :--- | :--- |
| [`ElevaCesto.ino`](./ElevaCesto.ino) | Firmware de controle bidirecional, intertravamento de fins de curso e parada de segurança |
| [`ElevaCesto.pdsprj`](./ElevaCesto.pdsprj) | Projeto de simulação elétrica completo no Proteus 8 Professional |
| [`Simulação_Eleva_Cesto.png`](./Simula%C3%A7%C3%A3o_Eleva_Cesto.png) | Diagrama esquemático do circuito simulado |
| [`README.md`](./README.md) | Documentação técnica do projeto |

---

## Contato

- **Autor:** Aislan Silva Costa — Sistemas Embarcados e Automação Eletrônica
- **E-mail:** [comprasaislan@gmail.com](mailto:comprasaislan@gmail.com)
- **LinkedIn:** [linkedin.com/in/aislan-silva-costa-660814341](https://www.linkedin.com/in/aislan-silva-costa-660814341/)

---

## Stack Técnica e Tecnologias Utilizadas

| Categoria | Itens |
| :--- | :--- |
| **Hardware** | `Arduino Nano (ATmega328P)` `Ponte H L298N` `Ponte H L293D` `Motor DC` `Chaves Fim de Curso` `Push-Buttons Multiponto` `Fonte 5 V / 12 V` |
| **Protocolos** | `PWM` `UART (Serial 9600 bps)` `Entradas Digitais (INPUT_PULLUP)` |
| **Tecnologias** | `C++` `Arduino Framework` `Proteus 8 Professional` `Automação Eletromecânica` `Tecnologia Assistiva` `Máquina de Estados` `Intertravamento de Segurança` |
