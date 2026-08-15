# Interação Dinâmica entre Conversores GFM e GFL em Redes Elétricas

Este repositório reúne os códigos, simulações e documentações da pesquisa de Iniciação Científica (IC) desenvolvida sob a orientação do **Prof. Dr. Cleiton Magalhães Freitas (UERJ / LEPAT)** [239, 292]. O projeto foca no modelamento, análise e amortecimento de ressonâncias harmônicas em redes dominadas por eletrônica de potência.

---

## 🎯 Objetivos
Investigar a **interação dinâmica entre conversores eletrônicos** em sistemas elétricos para prever, caracterizar e mitigar fenômenos ressonantes e desestabilizantes.
*   **Modelagem de Pequenos Sinais:** Desenvolver modelos dinâmicos lineares de conversores e redes.
*   **Análise de Ressonâncias:** Identificar e quantificar pontos críticos e frequências ressonantes.
*   **Estratégias de Controle:** Propor controladores ativos para amortecer instabilidades harmônicas.

---

## ⚙️ Metodologia
O plano de trabalho está dividido em **seis etapas integradas**:

### 1. Modelagem Analítica dos Conversores
Modelagem em pequenos sinais no domínio da frequência por meio de modelagem de impedâncias:
*   **Formadores de Rede (GFM):** Agem como fontes de tensão e são modelados por circuitos equivalentes **Thévenin**.
*   **Seguidores de Rede (GFL):** Controlados por corrente e modelados por equivalentes **Norton**.
*   **Implementação:** Desenvolvimento em **Python** com a biblioteca **SymPy** para cálculos algébricos de forma simbólica, mitigando erros matemáticos e de inversão matricial.

### 2. Modelo de Rede de Impedância
*   Integração das admitâncias equivalentes dos conversores às impedâncias físicas das linhas da rede elétrica.
*   Construção de uma **matriz de admitância/impedância da rede** particionada sob uma estrutura de **realimentação (feedback loop)**, isolando as interações eletromagnéticas mútuas entre os conversores.

### 3. Modelos Detalhados de Simulação
*   Simulações de modelos não-lineares modulares em **PSIM** e **MATLAB/Simulink**.
*   **Objetivos:** Obtenção do ponto de operação em regime permanente (parâmetros da linearização) e validação dos modelos lineares por meio da técnica de perturbação de pequenos sinais.

### 4. Análise Modal do Sistema
*   Cálculo de **autovalores e autovetores** da matriz de rede de impedância em Python via biblioteca **NumPy**.
*   Análise de varredura de frequência para identificar ressonâncias (autovalores próximos a zero) e localizar os centros críticos de oscilação através de fatores de participação.

### 5. Sistemas de Controle de Amortecimento
*   Desenvolvimento de malhas de amortecimento ativo projetadas no domínio analítico.
*   Emprego de técnicas de **impedâncias virtuais** e **controladores ressonantes** para estabilizar o sistema dinâmico e evitar oscilações.

### 6. Validação Experimental em Bancada
*   Ensaios físicos com protótipos em escala reduzida realizados no **LEPAT (UERJ)** para comprovar as malhas de controle.
*   **Hardware:** Microcontroladores operando em tempo real, circuitos de acionamento (drivers de gate), sensores de tensão/corrente e módulos de potência.

---

## 📈 Resultados Esperados
*   **Modelos e Programas:** Ferramentas e scripts Python para modelagem de pequenos sinais e análise modal.
*   **Base de Dados:** Curvas de resposta em frequência e impedâncias de redes populadas por inversores.
*   **Mitigação Prática:** Técnicas de controle ativas validadas experimentalmente e publicações de relevância acadêmica.
