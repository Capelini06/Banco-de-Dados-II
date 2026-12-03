# Relatório do Dashboard — Agro Analytics

**Disciplina:** Banco de Dados II — Data Analytics Challenge
**Ferramenta:** Power BI Desktop
**Base de dados:** `agro_analytics` (MySQL 8.0, dados fictícios)
**Período analisado:** janeiro a outubro de 2026

---

## 1. Objetivo

O dashboard avalia o desempenho produtivo e financeiro de 12 fazendas da região dos Campos Gerais e Centro-Sul do Paraná (Castro, Guarapuava, Palmeira e Ponta Grossa). Ele responde a cinco perguntas:

1. Quais culturas dão a melhor margem de lucro?
2. As fazendas estão atingindo a produtividade esperada para cada cultura?
3. Quais fazendas geram mais lucro por hectare?
4. A venda está sendo feita acima ou abaixo do preço de referência?
5. Qual é a qualidade das colheitas em cada município?

---

## 2. Base de dados

| Tabela | Registros | Conteúdo |
|---|---|---|
| `fazendas` | 12 | Nome, município e área total (ha) |
| `culturas` | 5 | Soja, Milho, Trigo, Feijão e Aveia, com produtividade e preço de referência |
| `colheitas` | 360 | Data, fazenda, cultura, área colhida, quantidade (kg), preço de venda, custo total e qualidade |

### Modelo de dados

O modelo segue um esquema estrela: `colheitas` é a tabela fato e `fazendas` e `culturas` são as dimensões.

```
fazendas (1) ──── (*) colheitas (*) ──── (1) culturas
   id                fazenda_id   cultura_id          id
```

### Tratamento dos dados

- Os dados foram exportados do MySQL para CSV no padrão brasileiro (separador `;` e vírgula decimal) e importados no Power BI.
- Na primeira importação, o Power BI leu o ponto decimal como separador de milhar e todos os valores decimais ficaram **100 vezes maiores** (receita de 216 Bi em vez de 21,6 Mi). O erro foi corrigido com o ajuste da localidade dos dados.
- A receita não existe como coluna no banco. Ela é calculada linha a linha: `quantidade_kg × preco_venda_kg`.

---

## 3. Medidas DAX

```dax
Receita       = SUMX(colheitas, colheitas[quantidade_kg] * colheitas[preco_venda_kg])
Custo         = SUM(colheitas[custo_total])
Lucro         = [Receita] - [Custo]
Área Colhida  = SUM(colheitas[area_colhida_ha])

Margem % = DIVIDE([Lucro], [Receita])

Atingimento Produtividade % =
DIVIDE(
    SUM(colheitas[quantidade_kg]),
    SUMX(colheitas, colheitas[area_colhida_ha] * RELATED(culturas[produtividade_referencia_kg_ha]))
)

Lucro por ha   = DIVIDE([Lucro], [Área Colhida])
Preço Médio kg = DIVIDE([Receita], SUM(colheitas[quantidade_kg]))

Variação Preço % =
DIVIDE(
    [Receita],
    SUMX(colheitas, colheitas[quantidade_kg] * RELATED(culturas[preco_referencia_kg]))
) - 1

% Qualidade Boa  = DIVIDE(CALCULATE(COUNTROWS(colheitas), colheitas[qualidade] = "Boa"),  COUNTROWS(colheitas))
% Qualidade Ruim = DIVIDE(CALCULATE(COUNTROWS(colheitas), colheitas[qualidade] = "Ruim"), COUNTROWS(colheitas))
```

As medidas de atingimento e de variação de preço usam `RELATED` para comparar cada colheita com a referência da sua própria cultura. Assim, o resultado é ponderado e continua correto em qualquer filtro (por fazenda, município, mês ou no total geral).

---

## 4. Estrutura do dashboard

| Visual | Tipo | Conteúdo |
|---|---|---|
| Indicadores principais | Cartões | Receita, Lucro, Custo, Margem %, Atingimento de Produtividade %, % Qualidade Boa |
| Margem de lucro por cultura | Barras horizontais | Margem % por cultura |
| Lucro por hectare por fazenda | Barras horizontais (decrescente) | Lucro por ha das 12 fazendas |
| Qualidade das colheitas por município | Barras 100% empilhadas | Contagem de colheitas Boa / Regular / Ruim |
| Indicadores por cultura | Tabela | Preço médio, preço de referência, variação de preço e atingimento |
| Lucro por mês | Linha | Evolução mensal do lucro |

---

## 5. Resultados

### 5.1 Indicadores gerais

| Indicador | Valor |
|---|---|
| Receita | R$ 21.633.711,38 |
| Custo | R$ 15.480.486,85 |
| Lucro | R$ 6.153.224,53 |
| Margem de lucro | 28,44% |
| Área colhida | 3.519,26 ha |
| Lucro por hectare | R$ 1.748,44 |
| Atingimento de produtividade | 94,87% |
| Variação de preço vs. referência | +1,01% |
| Colheitas com qualidade Boa | 64,17% (231 de 360) |
| Colheitas com qualidade Ruim | 8,61% (31 de 360) |

### 5.2 KPI 1 — Margem de lucro por cultura

| Cultura | Receita | Lucro | Margem |
|---|---|---|---|
| Trigo | R$ 3,02 Mi | R$ 0,89 Mi | 29,56% |
| Soja | R$ 4,88 Mi | R$ 1,43 Mi | 29,28% |
| Milho | R$ 5,25 Mi | R$ 1,52 Mi | 28,90% |
| Aveia | R$ 1,39 Mi | R$ 0,40 Mi | 28,57% |
| Feijão | R$ 7,10 Mi | R$ 1,92 Mi | 27,02% |

As margens ficam todas entre 27% e 30%. O **Trigo** tem a maior margem. O **Feijão** tem a menor margem, mas, por causa do preço alto por kg, é a cultura que mais gera receita (33% do total) e mais lucro em reais.

### 5.3 KPI 2 — Atingimento da produtividade de referência

| Cultura | Produtividade real (kg/ha) | Referência (kg/ha) | Atingimento |
|---|---|---|---|
| Soja | 3.347 | 3.500 | 95,63% |
| Trigo | 2.865 | 3.000 | 95,51% |
| Milho | 7.132 | 7.500 | 95,10% |
| Feijão | 1.880 | 2.000 | 94,00% |
| Aveia | 2.418 | 2.600 | 93,01% |

**Nenhuma cultura atinge a produtividade de referência.** A diferença fica entre 4% e 7%. A Aveia é a que fica mais distante da meta.

### 5.4 KPI 3 — Lucro por hectare por fazenda

| Posição | Fazenda | Município | Lucro por ha |
|---|---|---|---|
| 1º | Fazenda 11 | Guarapuava | R$ 2.359,18 |
| 2º | Fazenda 03 | Ponta Grossa | R$ 2.309,00 |
| 3º | Fazenda 12 | Castro | R$ 1.922,94 |
| 4º | Fazenda 01 | Guarapuava | R$ 1.915,74 |
| 5º | Fazenda 05 | Castro | R$ 1.875,63 |
| 6º | Fazenda 10 | Palmeira | R$ 1.856,32 |
| 7º | Fazenda 07 | Castro | R$ 1.720,07 |
| 8º | Fazenda 04 | Ponta Grossa | R$ 1.684,88 |
| 9º | Fazenda 08 | Castro | R$ 1.575,49 |
| 10º | Fazenda 09 | Palmeira | R$ 1.316,17 |
| 11º | Fazenda 06 | Palmeira | R$ 1.297,92 |
| 12º | Fazenda 02 | Guarapuava | R$ 1.096,75 |

A Fazenda 11 lucra **mais que o dobro por hectare** do que a Fazenda 02, e as duas ficam no mesmo município. Isso indica que a diferença vem da gestão de cada fazenda, e não da região. Duas das três últimas posições são de Palmeira.

### 5.5 KPI 4 — Preço de venda vs. preço de referência

| Cultura | Preço médio (R$/kg) | Referência (R$/kg) | Variação |
|---|---|---|---|
| Trigo | 1,44 | 1,40 | +2,70% |
| Feijão | 4,56 | 4,50 | +1,25% |
| Aveia | 0,96 | 0,95 | +0,96% |
| Soja | 2,21 | 2,20 | +0,39% |
| Milho | 1,05 | 1,05 | +0,34% |

Todas as culturas foram vendidas **acima do preço de referência**, com ganho médio de 1,01%. O Trigo teve a melhor negociação. O preço médio é ponderado pela quantidade vendida.

### 5.6 KPI 5 — Qualidade das colheitas por município

| Município | Colheitas | Boa | Regular | Ruim |
|---|---|---|---|---|
| Guarapuava | 82 | 69,5% | 19,5% | 11,0% |
| Castro | 130 | 65,4% | 27,7% | 6,9% |
| Ponta Grossa | 64 | 62,5% | 32,8% | 4,7% |
| Palmeira | 84 | 58,3% | 29,8% | 11,9% |

**Palmeira** tem a pior qualidade: a menor taxa de "Boa" e a maior de "Ruim". **Guarapuava** tem a maior taxa de "Boa", mas também uma taxa alta de "Ruim". **Ponta Grossa** é a mais regular, com a menor taxa de colheitas ruins.

### 5.7 Lucro por mês

| Mês | Lucro | Colheitas |
|---|---|---|
| Janeiro | R$ 665.340,36 | 38 |
| Fevereiro | R$ 638.839,68 | 37 |
| Março | R$ 512.964,91 | 30 |
| Abril | R$ 502.739,08 | 29 |
| Maio | R$ 863.348,48 | 44 |
| Junho | R$ 420.814,90 | 34 |
| Julho | R$ 830.943,66 | 51 |
| Agosto | R$ 672.709,85 | 34 |
| Setembro | R$ 339.028,06 | 23 |
| Outubro | R$ 706.495,53 | 40 |

**Maio** teve o maior lucro e **setembro** o menor. O lucro acompanha principalmente o número de colheitas do mês. Não há registros em novembro e dezembro.

---

## 6. Análises complementares

Estas análises não estão no dashboard, mas foram feitas com os mesmos dados.

**A qualidade afeta o resultado.** As colheitas de qualidade "Ruim" têm margem e produtividade bem menores:

| Qualidade | Margem | Atingimento de produtividade |
|---|---|---|
| Boa | 29,43% | 95,73% |
| Regular | 27,79% | 94,47% |
| Ruim | 23,29% | 89,88% |

**Colheitas com prejuízo.** 57 das 360 colheitas (15,8%) tiveram custo maior que a receita, com prejuízo somado de R$ 308 mil. O Trigo tem o maior número de casos (15), seguido do Feijão (13) e do Milho (12).

---

## 7. Conclusões

1. **A operação é lucrativa**, com margem de 28,44%. A margem é parecida em todas as culturas, então o mix de culturas não é o principal ponto de atenção.
2. **A produtividade é o maior ponto de melhoria.** Todas as culturas ficaram de 4% a 7% abaixo da referência. Levar as colheitas à produtividade esperada teria mais impacto do que buscar preços melhores, que já estão acima da referência.
3. **Há muita diferença entre fazendas.** A diferença de mais de 2 vezes no lucro por hectare entre fazendas do mesmo município sugere que as práticas das fazendas mais rentáveis (11 e 03) podem servir de modelo para as menos rentáveis (02, 06 e 09).
4. **Palmeira merece atenção:** tem a pior qualidade e duas das três fazendas com menor lucro por hectare.
5. **A qualidade tem impacto financeiro direto.** Colheitas ruins perdem cerca de 6 pontos de margem e 6 pontos de produtividade em relação às boas.

---

## 8. Limitações

- Os dados são fictícios e cobrem só 10 meses de um único ano, então não dá para comparar safras nem identificar sazonalidade real.
- O custo vem como um valor total por colheita, sem separar insumos, mão de obra e frete. Por isso não é possível saber de onde vêm os custos mais altos.
- A classificação de qualidade (Boa, Regular, Ruim) não tem um critério definido na base.
- A área colhida por registro é pequena (até 18 ha) em relação à área total das fazendas (130 a 413 ha), então os resultados representam apenas parte da área de cada propriedade.
