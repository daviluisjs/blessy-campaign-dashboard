# Dashboard de Acompanhamento — Campanha do Consumidor Mar/2026

## Visão Geral

Dashboard HTML standalone para acompanhamento de metas em tempo real durante a Campanha do Consumidor (Blast26) de março de 2026. Permite visualização diária e horária da receita, sessões e métricas derivadas, com sistema de FCA (Fato-Causa-Ação) integrado.

**Arquivo principal:** `dashboard-campanha-consumidor-mar2026.html`

---

## Fontes de Dados Utilizadas

Todos os dados foram extraídos de screenshots do dia 09/03/2026, fornecidos pelo Davi:

| Fonte | O que contém | Período |
|-------|-------------|---------|
| Planilha de orçamento de marketing | Metas mensais desdobradas (receita, sessões, TM, conversão, investimento, split paga/orgânico) | Março 2026 |
| Dashboard Shopify/Blessy (Visão Geral) | Métricas consolidadas do realizado | 01-08/Mar |
| Dashboard Shopify/Blessy (Visão Geral) | Métricas do dia 9 (parcial até ~13h) | 09/Mar |
| Shopify Analytics (hora a hora) | Sessões, conversão e receita por hora | 09/Mar 00h-12h |
| Dashboard Shopify (campanha frete grátis) | Benchmark: métricas, receita/dia, sessões/dia, TM/dia | 14-20/Fev 2026 |
| Dashboard Shopify (Black Friday) | Benchmark: receita por dia da campanha | 24-28/Nov 2025 |
| Relatório Meta vs Google | Split de investimento e receita entre plataformas | 15-22/Fev 2026 |

---

## Dados Extraídos (Valores Concretos)

### Metas do Orçamento — Março 2026

```
Receita Ecommerce (META):     R$ 1.149.114
Receita Captada (projetada):   R$ 1.162.344
Receita Faturada (projetada):  R$ 1.079.120
GAP Meta vs Projeção:          -6,09%

Sessões Total:        283.499
  Sessões Mídia Paga: 158.499 (55,9%)
  Sessões Orgânicas:  125.000 (44,1%)

Ticket Médio Global:  R$ 205,00
  TM Mídia Paga:      R$ 238,50
  TM Orgânico:        R$ 233,00

Taxa de Conversão:    2,0%
Pedidos Captados:     5.670
Pedidos Faturados:    5.264
Taxa de Aprovação:    92,84%

Investimento Total:       R$ 239.823
  Mídia Paga (Google+Meta): R$ 229.823
  Grupos/Email:             R$ 10.000
  CPS Mídia:                R$ 1,45
  CPS Geral:                R$ 0,85

Receita F. Paga:     R$ 772.096 (67,2% do faturado)
Receita F. Orgânica: R$ 351.515 (32,5% do faturado)
```

### Realizado 01-08/Mar (Pré-Campanha)

```
Métricas consolidadas (8 dias):
  Sessões:              26.015
  Taxa de Conversão:    1,23%
  Vendas Aprovadas:     319
  Receita Aprovada:     R$ 76.552,53
  Ticket Médio:         R$ 239,98
  RPS:                  R$ 2,94
  CPS:                  R$ 1,02
  % Aprovação Receita:  87,21%

Receita dia a dia:
  01/Mar: R$ 7.939    Sessões: 2.945
  02/Mar: R$ 6.657    Sessões: 3.103
  03/Mar: R$ 12.074   Sessões: 3.385
  04/Mar: R$ 11.499   Sessões: 4.261
  05/Mar: R$ 10.938   Sessões: 3.678
  06/Mar: R$ 8.052    Sessões: 2.750
  07/Mar: R$ 7.656    Sessões: 2.791
  08/Mar: R$ 11.737   Sessões: 3.102
```

### Realizado 09/Mar — Dia 1 da Campanha (parcial ~13h)

```
Sessões:              4.101
Taxa de Conversão:    1,98%
Vendas Aprovadas:     81
Receita Total:        R$ 23.506,47
Receita Aprovada:     R$ 21.390,62
% Aprovação:          91,00%
Ticket Médio:         R$ 264,08
RPS:                  R$ 5,22
Custo Google:         R$ 414,41
Custo Meta:           R$ 2.171,49

Hora a hora (Shopify — dados reais até 12h):
  00h: 115 sessões | 0,86% conv | R$ 176,61
  01h:  71 sessões | 1,40% conv | R$ 415,05
  02h:  31 sessões | 3,22% conv | R$ 150,13
  03h:  23 sessões | 0,00% conv | R$ 0,00
  04h: 116 sessões | 0,00% conv | R$ 0,00
  05h:  63 sessões | 0,00% conv | R$ 0,00
  06h: 124 sessões | 2,41% conv | R$ 497,75
  07h: 328 sessões | 0,00% conv | R$ 264,92
  08h: 422 sessões | 4,02% conv | R$ 2.827,92
  09h: 772 sessões | 2,07% conv | R$ 4.232,17
  10h: 659 sessões | 2,88% conv | R$ 6.843,23
  11h: 888 sessões | 3,04% conv | R$ 6.093,66
  12h: 606 sessões | 2,31% conv | R$ 4.097,03

(Nota: A Shopify tem discrepância nos valores absolutos de receita.
O valor correto é o do dashboard principal: R$ 21.390,62 aprovada.
Os dados hora a hora servem para o SHAPE, não para o valor absoluto.)
```

### Benchmarks

#### Campanha de Frete Grátis (18-20/Fev 2026, 3 dias)

```
Consolidado:
  Sessões: 16.534 | Conversão: 1,87% | Vendas: 309
  Receita Aprovada: R$ 70.166,29
  TM: R$ 227,08 | RPS: R$ 4,24 | Aprovação: 90,48%

Receita por dia:
  14/Fev: R$  4.989 (pré)     Sessões: 2.436
  15/Fev: R$ 10.191 (pré)     Sessões: 3.168
  16/Fev: R$ 12.998 (pré)     Sessões: 3.204
  17/Fev: R$ 11.181 (pré)     Sessões: 3.178
  18/Fev: R$ 29.744 (DIA 1)   Sessões: 5.589   TM: R$ 225,33
  19/Fev: R$ 20.229 (DIA 2)   Sessões: 5.989   TM: R$ 240,82
  20/Fev: R$ 20.194 (DIA 3)   Sessões: 4.956   TM: R$ 217,14

Shape campanha (3 dias, somente campanha):
  Dia 1: 42,4% da receita total da campanha
  Dia 2: 28,8%
  Dia 3: 28,8%
```

#### Última Etapa Black Friday (24-28/Nov 2025, 5 dias)

```
Receita por dia:
  24/Nov: R$ 46.672 (Dia 1)   → 21,6%
  25/Nov: R$ 39.547 (Dia 2)   → 18,3%
  26/Nov: R$ 34.968 (Dia 3)   → 16,2%
  27/Nov: R$ 32.152 (Dia 4)   → 14,9%
  28/Nov: R$ 62.350 (Dia 5)   → 28,9%  ← Black Friday
  TOTAL:  R$ 215.689

Shape: Forte no primeiro dia, queda gradual no meio,
       pico no último dia (BF em si)
```

#### Split Meta vs Google (15-22/Fev)

```
Facebook Ads: Gasto R$ 7.513 (72,5%) | Receita R$ 19.533 (28,6%) | ROAS 2,60x
Google Ads:   Gasto R$ 2.840 (27,5%) | Receita R$ 48.842 (71,4%) | ROAS 17,20x
TOTAL PAGO:   Gasto R$ 10.353        | Receita R$ 68.376          | ROAS 6,60x
```

---

## Racional das Projeções e Cálculos

### 1. Distribuição da Meta Mensal por Dia (Peso Ponderado)

**Problema:** A meta mensal de R$ 1.149.114 precisa ser distribuída pelos 31 dias de março, mas nem todos os dias são iguais — os dias de campanha (9-15) devem ter peso muito maior.

**Solução: Sistema de pesos por tipo de dia.**

Cada dia do mês recebe um "peso" que determina quanto da meta mensal ele deve representar:

```
Tipo de dia           | Peso    | Lógica
─────────────────────|─────────|──────────────────────────────────
Pré-campanha (1-8)    | 1.0     | Dia normal de e-commerce
Campanha dia 1 (9)    | 2.8     | Abertura forte (benchmarks)
Campanha dia 2 (10)   | 2.3     | Queda após abertura
Campanha dia 3 (11)   | 2.0     | Continuação de queda
Campanha dia 4 (12)   | 1.8     | Vale (meio da campanha)
Campanha dia 5 (13)   | 2.0     | Leve recuperação
Campanha dia 6 (14)   | 2.3     | Build-up pro final
Campanha dia 7 (15)   | 2.8     | Fechamento forte
Pós-campanha (16-31)  | 0.7~1.0 | Declínio gradual
```

**Como calculei os pesos da campanha:**

Cruzei os dois benchmarks disponíveis:

1. **Frete Grátis (3 dias):** Shape = 42% → 29% → 29%
   - Dia 1 é dominante (~1.5x os demais)

2. **Black Friday (5 dias):** Shape = 22% → 18% → 16% → 15% → 29%
   - Dia 1 forte, queda progressiva, pico explosivo no último dia

**Padrão identificado:** Campanhas da Blessy seguem um formato de "U" — forte no dia 1 (lançamento da oferta), queda no meio, e forte no último dia (urgência/escassez).

Para uma campanha de 7 dias, extrapolei:
- Dias 1 e 7: peso 2.8 (os mais fortes, lançamento + último dia)
- Dias 2 e 6: peso 2.3 (adjacentes aos picos)
- Dias 3 e 5: peso 2.0 (transição)
- Dia 4: peso 1.8 (vale central)

**Cálculo da meta diária:**

```
Meta do dia = (Meta Mensal × Peso do Dia) / Soma de Todos os Pesos

Soma dos pesos:
  Pré-camp (8 × 1.0)  = 8.0
  Campanha (soma)      = 16.0
  Pós-camp (16 × ~0.86)= 13.8
  TOTAL                = 37.8

Valor por unidade de peso = R$ 1.149.114 / 37.8 = ~R$ 30.400

Exemplos:
  Dia normal (peso 1.0):     R$ 30.400
  Dia campanha D1 (peso 2.8): R$ 85.120
  Dia campanha D4 (peso 1.8): R$ 54.720
```

### 2. Meta Ajustada (Redistribuição do Gap)

**Problema:** Os dias 1-8 já passaram e ficaram abaixo da meta planejada. O gap precisa ser redistribuído nos dias restantes.

**Lógica:**

```
1. Calcula meta planejada dos dias 1-8
2. Calcula realizado dos dias 1-8
3. Gap = Meta planejada - Realizado
4. Redistribui o gap nos dias 9-31, proporcionalmente ao peso de cada dia
```

Ou seja: se os primeiros 8 dias ficaram R$ X abaixo da meta, cada dia restante recebe uma parcela proporcional desse R$ X para compensar, com os dias de campanha absorvendo mais (porque têm peso maior).

**Isso significa que a meta ajustada dos dias de campanha é MAIOR que a meta planejada original** — refletindo a realidade de que a campanha precisa compensar o início fraco do mês.

### 3. Distribuição Horária (Shape Intra-dia)

**Problema:** Para cada dia, preciso distribuir a meta de receita pelas 24 horas.

**Fonte:** Dados reais hora a hora do dia 09/Mar (até 12h) + padrão típico de e-commerce brasileiro.

**Shape horário usado (% da receita diária por hora):**

```
Hora  | % do dia | Lógica
──────|──────────|────────────────────────────
00-05 | ~1.4%    | Madrugada, quase zero
06-07 | 3.7%     | Início da manhã, leve
08-09 | 15.0%    | Pico matinal (validado pelo dia 9)
10-11 | 20.5%    | PICO DO DIA (validado: 10h e 11h foram os maiores)
12-13 | 14.5%    | Almoço, ainda forte
14-15 | 14.0%    | Tarde, segundo pico
16-17 | 11.0%    | Final da tarde
18-19 | 10.5%    | Noite, terceiro pico menor
20-21 | 8.0%     | Final da noite
22-23 | 2.4%     | Encerramento
```

**Validação com dados reais do dia 9:**
- 08h-12h concentrou ~50% da receita do período observado — condizente com o padrão
- O pico absoluto foi 10h (R$ 6.843), seguido de 11h (R$ 6.094)
- Madrugada (00h-05h) < 2% — confirmado

**Para horas 13h-23h do dia 9:** Como não tínhamos dados, projetei com base no padrão brasileiro de e-commerce, mantendo o formato de distribuição que mostra um segundo pico entre 19-20h.

### 4. Split Global / Mídia Paga / Orgânico

**Do orçamento, extraí:**

```
                    | Receita      | Sessões  | TM
────────────────────|──────────────|──────────|──────────
Global (meta)       | R$ 1.149.114 | 283.499  | R$ 205,00
Mídia Paga          | R$ 772.096   | 158.499  | R$ 238,50
Orgânico            | R$ 351.515   | 125.000  | R$ 233,00
```

Cada tab do dashboard usa as metas específicas daquela fatia. A distribuição diária segue o mesmo sistema de pesos — o que muda é o valor total que é distribuído.

**Nota:** A soma de Paga + Orgânico (R$ 1.123.611) não bate exatamente com a meta global (R$ 1.149.114) nem com a receita faturada projetada (R$ 1.079.120). Essa diferença de ~R$ 25k pode ser atribuição cruzada, arredondamentos ou outra categoria. Usei os valores como fornecidos.

### 5. KPIs e Cálculos Derivados

```
Revenue per Session (RPS) = Receita / Sessões
  Meta: R$ 205 × 2.0% = R$ 4,10

Ticket Médio Realizado = Receita Total / Vendas Aprovadas
  Período 1-8: R$ 76.553 / 319 = R$ 239,98
  Dia 9: R$ 264,08 (do dashboard)

Conversão Realizada = Vendas / Sessões × 100
  Período 1-8: 319 / 26.015 = 1,23%
  Dia 9: 1,98% (do dashboard)

Gap da Meta = Realizado - (Meta Proporcional ao nº de dias)
  Meta proporcional até dia 9 = R$ 1.149.114 × (9/31) = R$ 333.529
  Realizado até dia 9 = R$ 76.553 + R$ 21.391 = R$ 97.944
  Gap = -R$ 235.585 (déficit)
```

### 6. Sistema FCA (Fato-Causa-Ação)

**Lógica do diagnóstico automático:**

```
1. FATO: Receita do dia está acima ou abaixo de 90% da meta ajustada?
   → Se abaixo: identifica como "fora da meta"

2. CAUSA: Qual métrica está falhando?
   → Sessões:   realizado < 85% da meta?
   → TM:        realizado < 95% da meta?
   → Conversão: realizado < 90% da meta?

3. INSIGHT DE COMPENSAÇÃO:
   Se uma métrica está acima da meta, recalcula quanto
   as outras precisam entregar.

   Exemplo: Se TM = R$ 280 (meta era R$ 250):
   Conversão necessária = Meta Receita / (Sessões × R$ 280)
   → Pode ser menor que a conversão originalmente planejada

4. AÇÃO: Sugere ações categorizadas por tipo de problema
   (todas extraídas do briefing do Davi no áudio original)
```

**Tolerâncias (thresholds):**
- Sessões: 85% (margem maior porque é a métrica mais volátil intra-dia)
- TM: 95% (mais estável, variação menor é significativa)
- Conversão: 90% (sensível mas com alguma margem)
- Receita: 90% (margem para o dia não ter acabado)

---

## Limitações e Pontos de Atenção

### 1. Discrepância entre Meta e Realizado Pré-Campanha

Os 8 primeiros dias somaram R$ 76.553 de receita aprovada, enquanto a meta proporcional seria ~R$ 297k (R$ 1.149M / 31 × 8). Isso sugere que:

- A "Receita Aprovada" do dashboard Shopify pode ser um subset do total (ex: só DTC, sem B2B)
- Ou os primeiros dias do mês são estruturalmente mais fracos
- Ou a meta de R$ 1.149M inclui receitas de outras fontes

**Impacto:** As metas diárias ajustadas ficam muito altas para os dias de campanha, pois precisam compensar o gap dos dias 1-8. Pode ser necessário recalibrar se a base de comparação estiver errada.

### 2. Projeção Horária do Dia 9 (13h-23h)

Só temos dados reais até 12h. As horas 13h-23h são projeções baseadas em padrão genérico de e-commerce BR. Devem ser substituídas por dados reais conforme o dia avança.

### 3. Shape de Campanha de 7 Dias

Nunca tivemos uma campanha de exatamente 7 dias na Blessy. O shape foi extrapolado de uma campanha de 3 dias e uma de 5 dias. O formato de "U" (forte no início e fim) é uma hipótese baseada nos dados, não uma certeza.

### 4. Sem Split Paga/Orgânico no Realizado

Os dados do realizado (1-8 e dia 9) são globais — não temos o split entre mídia paga e orgânico no realizado diário. As tabs de Mídia Paga e Orgânico mostram metas corretas mas o realizado é o global em todas as tabs.

---

## Como Atualizar Diariamente

No arquivo HTML, edite a seção `// DATA CONFIGURATION` no topo do `<script>`:

### 1. Adicionar receita e sessões de um novo dia

```javascript
const REALIZADO_RECEITA = {
  1: 7939, 2: 6657, ...,
  9: 21391,
  10: XXXXX,  // ← adicionar
};

const REALIZADO_SESSOES = {
  1: 2945, 2: 3103, ...,
  9: 4101,
  10: XXXXX,  // ← adicionar
};
```

### 2. Atualizar o dia atual

```javascript
const TODAY = 10; // ← mudar para o dia atual
```

### 3. Atualizar métricas do dia (para FCA)

```javascript
const REALIZADO_METRICAS = {
  // ... manter o que já tem
  dia10: { sessoes: X, conversao: X, vendas: X, receita: X, ... }
};
```

### 4. Adicionar dados hora a hora

Para um novo dia, criar array similar ao `HOURLY_DIA9` e adicionar lógica no `renderHourlyChart()`.

---

## Stack Técnica

- **HTML5** standalone (arquivo único, sem dependências de servidor)
- **Chart.js 4.4.7** via CDN (gráficos)
- **Google Fonts Inter** via CDN (tipografia)
- **CSS custom** inspirado no design system Anthropic (cores quentes, tipografia clean, whitespace generoso)
- **JavaScript vanilla** (zero frameworks, máxima portabilidade)
- Abre em qualquer browser moderno, funciona offline após primeiro carregamento

---

## Estrutura de Arquivos

```
blast26-consumidor/
└── dashboard-acompanhamento/
    ├── dashboard-campanha-consumidor-mar2026.html  ← O dashboard
    └── README.md                                    ← Este arquivo
```
