# Documentation

## Pontos importantes de projeto

- **Capacitâncias parasitas:** afetam o desempenho do circuito, limitando a velocidade de operação e causando distorções em altas frequências. Essas capacitâncias ocorrem entre dois condutores de sinal separados por um dielétrico, como trilhas ou junções internas dos transistores.

- **Tensão e potência:** quanto maior a tensão suportada por um transistor, maior sua potência e, consequentemente, maior sua necessidade de dissipação térmica. O controle térmico é essencial para evitar degradação do desempenho e falhas.

- **Efeito de canal curto:** fenômeno associado à miniaturização dos transistores, levando à perda do comportamento ideal do canal. Não é aplicável aos dispositivos usados aqui, mas deve ser considerado na escolha de modelos MOSFETs modernos.

- **Uso de MOSFETs:** optou-se pelo uso de transistores MOSFET devido ao menor encapsulamento, maior velocidade de comutação e menor potência requerida em relação a dispositivos bipolares.

- **Tipo de operação (enriquecimento):** os MOSFETs utilizados são do tipo *enhancement mode* (enriquecimento), ou seja, permanecem desligados na ausência de sinal de porta. São, portanto, dispositivos de acionamento ativo baixo — só conduzem quando recebem uma tensão de gate adequada.

---

## Diretrizes de simulação e escolha de transistores

Durante as simulações no LTspice, foram selecionados transistores **NMOS** e **PMOS** que maximizam o desempenho segundo a expressão da corrente de dreno:

\[
I_D = \frac{1}{2} \, \mu_n \, C_{ox} \, \frac{W}{L} \, (V_{GS} - V_T)^2
\]

onde:
- \( \mu_n \) é a mobilidade (portabilidade) dos portadores de carga,
- \( C_{ox} \) é a capacitância por unidade de área do óxido de porta,
- \( W/L \) é a razão geométrica entre largura e comprimento do canal,
- \( V_{GS} \) é a tensão entre o gate e a fonte,
- \( V_T \) é a tensão de limiar.

A escolha dos modelos seguiu os seguintes critérios:

- **Alta mobilidade dos portadores:** para garantir baixa resistência de canal e maior corrente de dreno (melhor resposta dinâmica);
- **Baixa tensão de limiar \( V_T \):** reduz o esforço de acionamento e, portanto, o consumo de potência total;
- **Capacitância do óxido:** não foi fator de prioridade neste projeto, já que as portas lógicas visam análise de comportamento de tensão, e não de potência reativa;
- **Compatibilidade com operação a 1.3 V:** todos os componentes foram selecionados de modo a garantir operação lógica estável nessa faixa de tensão.

---

## Caracterização inicial dos transistores

Os transistores utilizados nas simulações foram selecionados do fabricante **Fairchild Semiconductor**, priorizando modelos de baixa tensão de limiar, compatíveis com operação em **1.3 V**.

- **NMOS:** FDC637AN — \( V_T = 1.1\,\text{V} \)  
- **PMOS:** FDS6375 — \( V_T = -1.05\,\text{V} \)

Esses dispositivos foram escolhidos pela boa relação entre resistência de canal, mobilidade de portadores e baixo valor de \( V_T \), o que permite acionamento eficiente mesmo em tensões reduzidas.

As curvas características \( I_D \times V_{DS} \) foram obtidas por simulação no LTspice, com os parâmetros típicos de operação das portas lógicas projetadas:

- **Figura 1 –** Curva \( I_D \times V_{DS} \) do transistor **NMOS** utilizado  
  ![Curva Id vs Vds NMOS](LTSpice/Simulations/Id_Vds_NMOS.png)

- **Figura 2 –** Curva \( I_D \times V_{DS} \) do transistor **PMOS** utilizado  
  ![Curva Id vs Vds PMOS](LTSpice/Simulations/Id_Vds_PMOS.png)

As curvas mostram o comportamento típico de saturação em ambos os dispositivos, confirmando que a região ativa está plenamente acessível dentro da faixa de **1.3 V** adotada no projeto. Essa característica garante operação lógica estável e baixas perdas de potência, mantendo boa margem de ruído e rápida comutação entre estados.

---

## Observações futuras

- Avaliar o impacto das capacitâncias parasitas totais no atraso de propagação das portas.
- Verificar a estabilidade térmica e as variações de \( V_T \) em função da temperatura ambiente.
- Futuramente incluir análise de *rise time* e *fall time* para comparar diferentes topologias de portas lógicas implementadas manualmente.
