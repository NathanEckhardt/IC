# Análise de Ressonância Harmônica em Sistemas de Potência

Este repositório contém os modelos de simulação, códigos e documentação teórica do projeto de pesquisa voltado para a **Investigação da Interação entre Conversores Eletrônicos e Análise de Ressonâncias em Sistemas Elétricos**. Este trabalho está alinhado às atividades desenvolvidas na Faculdade de Engenharia da Universidade do Estado do Rio de Janeiro (UERJ).

---

## 📌 Visão Geral do Projeto

Com a transição para matrizes energéticas limpas e a proliferação de recursos energéticos distribuídos baseados em inversores (como solar fotovoltaica e eólica), as redes elétricas modernas estão deixando de ser dominadas por máquinas síncronas tradicionais para se tornarem redes dominadas por eletrônica de potência. 

Essa mudança introduz desafios complexos de qualidade de energia e estabilidade dinâmica. Os conversores eletrônicos (tanto seguidores de rede - *Grid-Following (GFL)* quanto formadores de rede - *Grid-Forming (GFM)*) possuem malhas de controle rápido (como PLLs, malhas de corrente e tensão) que podem interagir entre si e com as impedâncias passivas da rede elétrica, resultando em fenômenos de **instabilidade e ressonância harmônica**.

Este repositório visa fornecer:
1. **Modelos analíticos de impedância** para conversores estáticos de potência.
2. **Circuitos de simulação detalhados** no software **PSIM** para validação de fenômenos ressonantes.
3. **Scripts de análise modal de ressonância (RMA)** em Python para localização espacial e determinação de sensibilidade de parâmetros.

---

## 📖 Fundamentação Teórica

O estudo de ressonâncias em sistemas elétricos é tradicionalmente dividido em duas categorias principais:

### 1. Ressonância Paralela
* **Definição:** Ocorre quando elementos capacitivos e indutivos em paralelo se comportam de modo que a admitância equivalente do nó se aproxima de zero (a impedância vai ao infinito). 
* **Impacto:** Diante de uma injeção de corrente harmônica por cargas não lineares ou inversores (atuando como fontes de corrente), pequenas perturbações geram sobretensões severas nos nós ressonantes.
* **Identificação:** Graficamente observada por picos máximos na curva de impedância nodal obtida via varredura de frequência.

### 2. Ressonância Série
* **Definição:** Ocorre quando elementos reativos conectados em série apresentam reatâncias que se cancelam mútua e totalmente em uma determinada frequência, resultando em uma impedância equivalente mínima (limitada apenas pelas perdas resistivas).
* **Impacto:** Pequenas tensões harmônicas aplicadas provocam altíssimas correntes circulantes, sobrecarregando cabos, transformadores e gerando riscos de desligamento ou danos físicos.
* **Identificação:** Graficamente observada por vales (pontos mínimos) na curva de impedância equivalente.

### Métodos de Análise Utilizados

* **Varredura de Frequência (Frequency Scan - FS):** Técnica direta baseada no cálculo ou medição das impedâncias nodais autônomas $Z_{kk}(j\omega)$ ao longo de um espectro de frequências. Identifica os pontos de máximo (ressonância paralela) e mínimo (ressonância série), mas não revela a causa raiz ou a extensão espacial do fenômeno em sistemas complexos.
* **Análise Modal de Ressonância (Resonance Mode Analysis - RMA):** Baseada na decomposição em autovalores e autovetores da matriz de admitância nodal do sistema $\mathbf{Y}(j\omega)$. 
  * O menor autovalor ($\lambda_i$) indica a proximidade com a singularidade da matriz e define o **modo crítico de ressonância**.
  * Os **autovetores à direita e à esquerda** revelam a **excitabilidade** (em quais nós o modo pode ser provocado) e a **observabilidade** (em quais nós o fenômeno se manifestará com maior amplitude).
  * O **fator de participação (Participation Factor - PF)** combina esses índices para apontar com precisão o **centro de ressonância** do circuito.

---

## ⚡ Simulação Prática no PSIM: Circuito RLC Série

Para fins educacionais e de validação rápida, incluímos um modelo de simulação básico de ressonância série no PSIM. 

### Esquema do Circuito RLC Série
O circuito série consiste em conectar os seguintes elementos em malha fechada:
1. **Fonte de Tensão Senoidal (VSIN):** Representa a excitação de tensão harmônica.
2. **Resistor ($R$):** Define o amortecimento física do pico de corrente. Valores baixos (ex. $1\ \Omega$) geram picos ressonantes nítidos e agudos.
3. **Indutor ($L$)** e **Capacitor ($C$):** Elementos ressonantes.

### Dimensionamento para Ressonância em $1000\text{ Hz}$
A frequência de ressonância teórica é modelada pela relação clássica:
$$f_r = \frac{1}{2\pi\sqrt{L \cdot C}}$$

Adotando-se os parâmetros padronizados:
* **Capacitor ($C$):** $10\ \mu\text{F}$
* **Indutor ($L$):** $2,533\text{ mH}$
* **Resistor ($R$):** $1\ \Omega$
* **Fonte de Tensão (Amplitude):** $10\text{ V}$

No ponto exato de $1000\text{ Hz}$, as reatâncias $X_L \approx 15,9\ \Omega$ e $X_C \approx 15,9\ \Omega$ se anulam. A corrente de pico medida atinge seu limite máximo de $10\text{ A}$ ($I = V/R$).

### 🚀 Configurando a Varredura em Frequência (AC Sweep) no PSIM

Para plotar a curva de resposta em frequência e visualizar o pico ressonante:

1. **Localizar o Bloco AC Sweep:**
   * No menu superior do PSIM, vá em: **Elements $\rightarrow$ Other $\rightarrow$ AC Sweep** (ou *Analysis Blocks $\rightarrow$ AC Sweep* dependendo de sua versão).
   * Posicione o bloco de forma livre no esquemático (ele não requer conexões com fios).

2. **Configurar a Fonte Senoidal:**
   * Dê duplo clique na sua fonte senoidal (`VSIN`).
   * Clique no botão **"More"** na parte inferior da janela de propriedades para exibir os parâmetros de simulação avançados.
   * Localize a propriedade **AC Amplitude** (ou *Amplitude AC*) e defina o valor como **1** (este valor atua como a referência de perturbação unitária para o varredor de frequência).

3. **Parametrizar a Varredura:**
   * Dê duplo clique no bloco **AC Sweep**.
   * Configure a faixa de varredura (ex: frequência inicial de $10\text{ Hz}$, frequência final de $5000\text{ Hz}$ e $1000$ pontos de simulação).

4. **Rodar a Simulação:**
   * Vá em *Simulate $\rightarrow$ Run Simulation*.
   * No Simview, plote a corrente medida pelo sensor em série. Você obterá a clássica curva em forma de sino invertido com pico precisamente centralizado em $1000\text{ Hz}$.

---

## 🐍 Implementação Matemática em Python

Além das simulações de circuitos, o projeto utiliza modelagem matemática simbólica e numérica em Python para conduzir a decomposição de matrizes elétricas complexas:

* **SymPy:** Utilizado para manipulação algébrica das equações de pequenos sinais e obtenção dos modelos equivalentes de Thévenin/Norton de conversores sem erros numéricos de arredondamento.
* **NumPy / SciPy:** Responsável pelas tarefas de álgebra linear pesada, incluindo o cálculo de autovalores e autovetores da matriz $\mathbf{Y}_{eq}$ ao longo da faixa harmônica de interesse.

---

## 📂 Organização das Pastas

```
├── PSIM/                         # Modelos e esquemáticos de simulação (.psimsch)
│   ├── rlc_resonance_transient/  # Simulação de transitórios no tempo
│   └── rlc_resonance_ac_sweep/   # Configuração do AC Sweep para varredura
├── python/                       # Scripts e notebooks de análise de matrizes
│   ├── models/                   # Formulação algébrica dos inversores
│   └── rma_analysis.py           # Algoritmo de Resonance Mode Analysis
└── README.md                     # Documentação geral do repositório
```

---

## 👥 Contribuição e Contato

Trabalho desenvolvido sob a coordenação do **Prof. Cleiton Magalhães Freitas** no escopo das atividades da Faculdade de Engenharia (FEN) da **UERJ**.

Se tiver dúvidas, sugestões ou quiser colaborar com o projeto, sinta-se à vontade para abrir uma *Issue* ou enviar um *Pull Request*!
