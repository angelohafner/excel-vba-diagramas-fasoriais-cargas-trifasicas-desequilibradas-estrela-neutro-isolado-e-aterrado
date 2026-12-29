# Diagramas fasoriais de cargas trifásicas desequilibradas em estrela

[**Baixar Fasores_Neutro.xlsm**](https://github.com/angelohafner/excel-vba-diagramas-fasoriais-cargas-trifasicas-desequilibradas-estrela-neutro-isolado-e-aterrado/raw/refs/heads/main/Fasores_Neutro.xlsm)

A planilha compara dois modos de conexão da mesma carga em estrela. Com o neutro isolado, o desequilíbrio desloca o ponto **O** da carga em relação ao neutro **N** da fonte. Com o neutro solidamente aterrado, os dois pontos ficam no mesmo potencial e a corrente de desequilíbrio retorna à fonte pelo neutro.

## Como usar

Abra a planilha no Excel para computador. Preencha os dados na aba **Neutro isolado**. A aba **Neutro aterrado** usa as mesmas entradas.

| Célula ou intervalo | Grandeza | Exemplo |
| --- | --- | --- |
| `C8` | Tensão eficaz da fase A em relação a N | 220 V |
| `D8` | Ângulo da tensão da fase A | 0° |
| `C15:D15` | Resistência e reatância da fase A | 10 Ω e 5 Ω |
| `C16:D16` | Resistência e reatância da fase B | 20 Ω e 10 Ω |
| `C17:D17` | Resistência e reatância da fase C | 30 Ω e −10 Ω |

A fonte é equilibrada, com sequência ABC. Para cada impedância $Z = R + jX$, preencha as duas componentes. Use $X > 0$ para uma carga indutiva e $X < 0$ para uma carga capacitiva. Cada impedância deve ter módulo diferente de zero.

Em cada aba, selecione **Sim** ou **Não** em `F29` para exibir ou ocultar as grandezas de linha. As fórmulas funcionam com as macros desativadas. Os botões de atualização, rotação de 15° e exibição das grandezas de linha usam VBA.

## Leitura dos diagramas

### Neutro isolado

[![Aba Neutro isolado com tensões de fase e de linha e o deslocamento de 66,26 V entre N e O, indicado em roxo.](docs/imagens/neutro-isolado.png)](docs/imagens/neutro-isolado.png)

O fasor $V_{ON}$ parte de **N** e termina em **O**. As tensões nos ramos da carga partem de **O**. O triângulo dourado representa as tensões de linha, que permanecem iguais às da fonte mesmo com o deslocamento de **O**.

$$
V_{ON} = \frac{V_{AN}/Z_A + V_{BN}/Z_B + V_{CN}/Z_C}{1/Z_A + 1/Z_B + 1/Z_C}
$$

Por exemplo, $V_{AO} = V_{AN} - V_{ON}$ e $V_{AB} = V_{AO} - V_{BO}$.

### Neutro solidamente aterrado

[![Aba Neutro aterrado com as correntes de linha em dourado sobrepostas às correntes de fase e a corrente de neutro de 10,48 A em roxo.](docs/imagens/neutro-aterrado.png)](docs/imagens/neutro-aterrado.png)

Na ligação em estrela, cada corrente de linha coincide em módulo e ângulo com a corrente do respectivo ramo. O contorno dourado destaca essa coincidência. A corrente de neutro, em roxo, tem sentido de referência de **O** para **N**.

$$
I_{LA} = I_{AO} = \frac{V_{AN}}{Z_A}
\qquad
I_N = I_{AO} + I_{BO} + I_{CO}
$$

## Resultados do exemplo

| Aba | Fasor | Módulo | Ângulo |
| --- | --- | ---: | ---: |
| Neutro isolado | Deslocamento $V_{ON}$ | 66,26 V | −48,03° |
| Neutro isolado | Tensão de linha $V_{AB}$ | 381,05 V | 30,00° |
| Neutro aterrado | Corrente de neutro $I_N$ | 10,48 A | −66,46° |

Para observar o caso equilibrado, repita os valores da fase A nas fases B e C. O deslocamento do neutro na primeira aba e a corrente de neutro na segunda serão nulos.
