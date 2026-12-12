# Guia e Esquemático: Controle de Fan 12V (e 5V) com 18650, TP4056, MT3608 e BD139

Este guia apresenta o circuito eletrônico completo para controle de velocidade analógico de ventoinhas de **12V** (e 5V) alimentadas por uma única bateria **18650**, utilizando o carregador **TP4056 com proteção**, o módulo elevador de tensão **Step-Up MT3608**, o transistor **BD139** e um **potenciômetro**.

---

## 1. Diagrama Elétrico Principal (Versão 12V com Step-Up MT3608)

O circuito abaixo mostra a cadeia completa para alimentar sua ventoinha de **12V (ex: 300mA)** com 100% da velocidade e regulagem linear suave:

```mermaid
graph LR
    subgraph BAT["1. Bateria 18650"]
        BAT_POS["+ (3.7V - 4.2V)"]
        BAT_NEG["- (GND)"]
    end

    subgraph TP["2. Módulo TP4056 (Proteção)"]
        B_PLUS["B+"]
        B_MIN["B-"]
        OUT_P["OUT+"]
        OUT_N["OUT- (GND)"]
    end

    subgraph MT["3. Módulo Step-Up MT3608"]
        VIN_P["VIN+"]
        VIN_N["VIN-"]
        VOUT_P["VOUT+ (12.0V)"]
        VOUT_N["VOUT- (GND)"]
    end

    subgraph REG["4. Regulador de Rotação Analógico"]
        POT["Potenciômetro (10kΩ a 50kΩ)"]
        BD["Transistor BD139 (NPN)"]
        FAN["Fan 12V (fios Vermelho e Preto)"]
    end

    %% Bateria para TP4056
    BAT_POS ==>|Soldar| B_PLUS
    BAT_NEG ==>|Soldar| B_MIN

    %% TP4056 para MT3608
    OUT_P ==>|3.7V Protegido| VIN_P
    OUT_N ==>|GND| VIN_N

    %% MT3608 para Regulador de Rotação
    VOUT_P ==>|12V Positivo| FAN
    VOUT_P ==>|Extremo 1 (12V)| POT
    VOUT_N ==>|GND| POT
    VOUT_N ==>|GND (Emissor Pino 1)| BD

    %% Conexões Internas do Regulador
    POT --->|Pino Central (Cursor)| BD
    FAN ==>|Retorno - Fio Preto| BD
```

> [!IMPORTANT]
> **Antes de conectar o BD139 e a Fan na saída do MT3608:**  
> Ligue a bateria 18650, meça a saída `VOUT+` / `VOUT-` do MT3608 com um multímetro e gire o parafuso do trimpot dourado até que a tensão seja **exatamente 12.0V**.

---

## 2. Identificação e Pinagem do Transistor BD139

Olhe o transistor **BD139** com a **face escrita (marcação) voltada para você** e os terminais apontando para baixo:

| Pino | Nome | Conexão no Circuito |
| :--- | :--- | :--- |
| **1 (Esquerda)** | **Emissor (E)** | Conectar diretamente ao **`VOUT-` (GND)** do módulo MT3608 |
| **2 (Meio)** | **Coletor (C)** | Conectar ao fio **Negativo (-) Preto** da ventoinha de 12V |
| **3 (Direita)** | **Base (B)** | Conectar ao **Pino Central (Cursor)** do potenciômetro |

```
       [   BD139   ]
       |  (FRENTE) |
       +-----------+
         |   |   |
         |   |   |-- 3. BASE (B)    ---> Vai no pino central do potenciômetro
         |   |------ 2. COLETOR (C) ---> Vai no fio PRETO (-) da Fan 12V
         |---------- 1. EMISSOR (E) ---> Vai no VOUT- (GND) do MT3608
```

---

## 3. Passo a Passo Completo da Montagem

1. **Bateria e Carregador:** Soldar os polos `+` e `-` da célula **18650** exclusivamente nas marcações **`B+`** e **`B-`** do módulo TP4056.
2. **Entrada do Step-Up:** Soldar fios da saída **`OUT+`** e **`OUT-`** do TP4056 para a entrada **`VIN+`** e **`VIN-`** do módulo **MT3608**.
3. **Ajuste dos 12V:** Com a bateria conectada, ajuste o trimpot do MT3608 até ler **12.0V** nos terminais **`VOUT+`** e **`VOUT-`**.
4. **Ventoinha 12V (+):** Conecte o fio **Vermelho (+)** da Fan diretamente no terminal **`VOUT+` (12V)** do MT3608.
5. **Transistor BD139:**
   * Ligue o **Emissor (Pino 1)** no **`VOUT-` (GND)** do MT3608.
   * Ligue o **Coletor (Pino 2)** no fio **Preto (-)** da Fan 12V.
6. **Potenciômetro (10kΩ a 50kΩ linear):**
   * **Extremo 1 (Esquerdo):** Ligue ao **`VOUT+` (12V)**.
   * **Centro (Pino 2):** Ligue à **Base (Pino 3)** do BD139.
   * **Extremo 2 (Direito):** Ligue ao **`VOUT-` (GND)**.
   *(Nota: Se ao girar no sentido horário a velocidade diminuir em vez de aumentar, basta inverter os fios dos extremos 1 e 2 do potenciômetro).*

---

## 4. O que fazer com os fios extras da Fan? (2, 3 ou 4 fios)

As ventoinhas 12V podem ter diferentes cores e quantidades de cabos:

* **Fan de 2 Fios:** Vermelho (+) no `VOUT+` (12V) e Preto (-) no Coletor do BD139.
* **Fan de 3 Fios:**
  * **Vermelho/Amarelo (+12V):** No `VOUT+` (12V).
  * **Preto (GND):** No Coletor (Pino 2) do BD139.
  * **Amarelo/Branco/Verde (Sensor RPM / TACH):** **Deixe totalmente desconectado e isolado** (com fita isolante ou termorretrátil).
* **Fan de 4 Fios (PWM):**
  * Vermelho e Preto ligados normalmente.
  * Fio RPM (Amarelo/Branco) e Fio PWM (Azul): **Deixar ambos desconectados e isolados** (ou ligue o fio Azul junto com o Vermelho no `VOUT+` se ela precisar do PWM alto para rodar).

---

## 5. Dicas Técnicas e Segurança (Calor e Autonomia)

> [!TIP]
> **Consumo e Autonomia com Fan 12V 300mA (0.3A):**  
> * Em rotação máxima (100% de vento - 3.6W), a bateria 18650 fornecerá cerca de **1.14A (1140mA)** em 3.7V. Isso é seguro e fica longe do limite de corte do TP4056 (2.5A a 3.0A).
> * Com uma bateria de **2500 mAh**, a autonomia será de **cerca de 2 horas e 10 minutos em velocidade máxima**, ou **cerca de 4 a 5 horas em velocidade média**.

> [!NOTE]
> **Dissipação de Calor no BD139:**  
> Quando operando na rotação intermediária (~7V), o transistor BD139 pode ficar levemente aquecido (~50°C a 60°C). Se desejar, prenda um pequeno pedaço de metal/alumínio ao parafuso do BD139 ou posicione o transístor em um local onde receba o fluxo de ar da própria ventoinha.

> [!NOTE]
> **Diodo de Proteção (Opcional):**  
> Para proteção extra do transistor contra picos indutivos gerados pela bobina do motor da fan ao desligar, conecte um diodo (ex: **1N4007** ou **1N4148**) em paralelo com os fios da fan, com a faixa branca (catodo) voltada para o fio Positivo (+).
