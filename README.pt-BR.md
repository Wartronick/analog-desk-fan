[🇺🇸 English](README.md) | 🇧🇷 Português

# Analog Desk Fan — Ventilador de Mesa 120 mm Multipropósito (18650 + Controle Analógico)

Ventilador portátil de mesa de **120 mm / 12V**, alimentado por uma única bateria **18650** e controlado por um regulador de velocidade puramente **linear analógico** (potenciômetro + transistor NPN BD139).

Projetado como uma ferramenta versátil para bancada e hobby — ideal para **auxiliar na extração de fumaça de estanho/solda**, **resfriar automodelos RC** após corridas ou testes, e servir como **ventilação portátil silenciosa de mesa**, com **zero ruído agudo de PWM** em qualquer rotação.

### Arquitetura de Energia
`Bateria 18650 (3.7V–4.2V)` → `Carregador TP4056 c/ Proteção` → `Step-Up MT3608 (12.0V)` → `BD139 + Potenciômetro` → `Fan 120 mm 12V`

> [!NOTE]
> **Compatibilidade com Fan 5V:** Caso utilize uma ventoinha de **5V**, basta remover o módulo MT3608 e ligar exatamente o mesmo circuito regulador (BD139 + potenciômetro) direto nos terminais `OUT+` e `OUT-` do TP4056.

---

## Estrutura do Projeto

| Arquivo / Pasta | Descrição |
| :--- | :--- |
| [`README.md`](README.md) | Versão em Inglês deste README |
| [`docs/Esquematico_Fan_18650.md`](docs/Esquematico_Fan_18650.md) | Guia técnico completo e passo a passo de montagem |
| [`docs/Esquematico_Fan_18650.pdf`](docs/Esquematico_Fan_18650.pdf) | Versão em PDF pronta para impressão ou uso na bancada |
| [`3d-models/`](3d-models/) | Conjunto de 8 peças `.3MF` para suporte da fan 120 mm e caixa |
| [`LICENSE`](LICENSE) | Licença Creative Commons Atribuição 4.0 Internacional (CC-BY-4.0) |

---

## Lista de Materiais (BOM)

* **1×** Ventoinha 120 mm 12V DC (ex.: 300 mA / 0.30 A — 2, 3 ou 4 fios)
* **1×** Bateria Li-Ion 18650 (ex.: 2500 mAh)
* **1×** Módulo carregador **TP4056 com proteção** (versão de 6 terminais: `IN+/IN-`, `B+/B-`, `OUT+/OUT-`)
* **1×** Módulo **Step-Up (Boost) MT3608** (calibrado para `12.0V`)
* **1×** Transistor NPN **BD139**
* **1×** Potenciômetro linear (`10 kΩ` a `50 kΩ`)
* *(Opcional)* **1×** Diodo **1N4007** ou **1N4148** (proteção flyback em paralelo com a fan) e **1×** resistor de `100 Ω` a `330 Ω` em série com a Base do BD139
* Peças impressas em 3D da pasta [`3d-models/`](3d-models/)

---

## Esquemático Elétrico (Versão 12V com Step-Up MT3608)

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
    VOUT_P ==>|"12V Positivo"| FAN
    VOUT_P ==>|"Extremo 1 - 12V"| POT
    VOUT_N ==>|"GND"| POT
    VOUT_N ==>|"GND - Emissor Pino 1"| BD

    %% Conexões Internas do Regulador
    POT --->|"Pino Central - Cursor"| BD
    FAN ==>|"Retorno - Fio Preto"| BD
```

> [!IMPORTANT]
> **Calibração obrigatória antes de ligar o regulador:**  
> Com a bateria 18650 conectada ao TP4056 e **antes** de soldar o BD139 ou a ventoinha, meça os terminais `VOUT+` e `VOUT-` do módulo **MT3608** com um multímetro e gire o trimpot até marcar **exatamente 12.0V**.

---

## Pinagem do Transistor BD139

Com a face escrita do **BD139** voltada para você e os terminais apontando para baixo:

| Pino | Nome | Conexão no Circuito |
| :--- | :--- | :--- |
| **1 (Esquerda)** | **Emissor (E)** | `VOUT-` (GND) do MT3608 |
| **2 (Meio)** | **Coletor (C)** | Fio Preto (`-`) da Fan 12V |
| **3 (Direita)** | **Base (B)** | Pino Central (Cursor) do Potenciômetro |

*Os terminais das extremidades do potenciômetro vão em `VOUT+` (12V) e `VOUT-` (GND). Se ao girar no sentido horário a rotação diminuir em vez de aumentar, basta inverter os dois fios das extremidades do potenciômetro.*

---

## Ligação dos Fios da Fan (2, 3 ou 4 fios)

* **Fio Vermelho (`+`):** ligar direto em `VOUT+` (12V).
* **Fio Preto (`-`):** ligar no **Coletor (Pino 2)** do BD139.
* **Fio do Sensor RPM / TACH (geralmente Amarelo, Branco ou Verde):** deixar **desconectado e isolado**.
* **Fio PWM em fans de 4 fios (geralmente Azul):** deixar **desconectado e isolado** (ou ligar junto com o Vermelho em `VOUT+` caso a fan exija sinal alto para partir).

---

## Consumo, Autonomia e Térmica (Fan 12V / 300 mA)

* **Consumo na bateria:** Em potência máxima (`12V × 0.30A = 3.6W`), considerando ~85% de eficiência do MT3608, a corrente puxada da célula 18650 a 3.7V é de cerca de **1.14 A** — segura para células 18650 comuns e bem abaixo do corte de proteção do TP4056 (2.5 A a 3.0 A).
* **Autonomia estimada (18650 de 2500 mAh):**
  * **Velocidade máxima (12V):** cerca de **2h 10min** contínuas.
  * **Velocidade média (~7V a 8V):** cerca de **4 a 5 horas** contínuas.
* **Comportamento térmico do BD139:** Em rotações intermediárias (~7V na fan), o transistor dissipa a diferença de tensão em calor e pode aquecer levemente (~50 °C a 60 °C). Posicione o BD139 próximo ao fluxo de ar da própria ventoinha ou fixe um pequeno dissipador de alumínio opcional.

---

## Peças 3D (`3d-models/`)

| Arquivo | Função | Dimensões aproximadas (mm) |
| :--- | :--- | :--- |
| `fan  Mount.3MF` | Corpo principal / suporte da fan 120 mm | 161.0 × 127.0 × 27.5 |
| `Fan Guard.3MF` | Grade frontal / duto defletor 120 mm | 127.0 × 127.0 × 27.0 |
| `Box.3MF` | Caixa / base da eletrônica | 129.0 × 50.0 × 25.0 |
| `Box Cover.3MF` | Tampa inferior da caixa | 125.0 × 46.0 × 1.5 |
| `Arm 1.3MF` | Braço de suporte direito | 50.0 × 114.9 × 6.0 |
| `Arm 2.3MF` | Braço de suporte esquerdo | 50.0 × 114.9 × 6.0 |
| `Nut.3MF` | Porca / botão de aperto | 16.0 × 39.9 × 39.9 |
| `arm.3MF` | Suporte / anteparo do módulo step-up | 43.7 × 7.2 × 2.0 |

> [!NOTE]
> **Aviso sobre Modelos 3D de Terceiros:**  
> Os arquivos `.3MF` em [`3d-models/`](3d-models/) são modelos 3D da comunidade para suporte de ventoinha 120 mm (autor e link original pendentes de confirmação). Eles **não** estão cobertos pela licença `CC-BY-4.0` deste repositório e permanecem sujeitos aos termos do autor original. Os créditos serão atualizados assim que a fonte original for confirmada, ou os arquivos podem ser removidos mediante solicitação.

---

## Fotos da Montagem

*Fotos da montagem física serão adicionadas em breve.*

---

## Licença

Toda a documentação original, esquemáticos e guias de ligação deste repositório estão licenciados sob a licença **Creative Commons Atribuição 4.0 Internacional (CC-BY-4.0)** — consulte o arquivo [`LICENSE`](LICENSE) para o texto completo.

Os arquivos `.3MF` de terceiros na pasta [`3d-models/`](3d-models/) mantêm a licença de seu respectivo autor original e estão excluídos da licença `CC-BY-4.0` deste repositório.
