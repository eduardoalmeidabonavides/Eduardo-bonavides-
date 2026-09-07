---
name: analise-de-metas
description: Compara o desempenho de vendas das lojas (faturamento, ticket médio/TKM e número de vendas) contra as metas estabelecidas, usando os dados lançados em references/vendas-diarias.md. Use quando o usuário pedir análise de vendas, comparação entre lojas, acompanhamento de metas, ranking de lojas ou fechamento diário/semanal/mensal do negócio de moda íntima e sex shop.
---

# Análise de Metas - Lojas

## Objetivo

Comparar o desempenho das lojas do grupo (moda íntima e sex shop, varejo de rua,
público C/D) frente às metas definidas, apontando quem está performando bem,
quem está abaixo e por quê — sempre com dados, sem enrolação.

## Lojas monitoradas

Atualmente 5 lojas ativas, com espaço para uma 6ª (nova unidade / expansão):

| Código | Praça         | Status  |
|--------|---------------|---------|
| PET-1  | Petrolina-PE  | Ativa   |
| PET-2  | Petrolina-PE  | Ativa   |
| JZ-1   | Juazeiro-BA   | Ativa   |
| JZ-2   | Juazeiro-BA   | Ativa   |
| JZ-3   | Juazeiro-BA   | Ativa   |
| LOJA-6 | a definir     | Reserva |

Ajuste os códigos/nomes acima e em `references/vendas-diarias.md` conforme as
lojas reais forem cadastradas ou uma 6ª loja for aberta.

## Métricas acompanhadas

- **Faturamento (R$)** — total vendido no período, por loja.
- **Nº de vendas** — quantidade de cupons/transações no período.
- **TKM (Ticket Médio)** — Faturamento ÷ Nº de vendas.
- **Meta (R$)** — meta de faturamento definida para a loja no período.
- **% Atingido** — Faturamento ÷ Meta.

## Fonte de dados

Todos os lançamentos diários ficam em `references/vendas-diarias.md`, em
formato de tabela (uma linha por loja/dia). O usuário (ou o próprio agente,
quando solicitado) lança os números do dia nessa tabela.

Antes de qualquer análise, leia `references/vendas-diarias.md` por completo.
Se o usuário disser "lança os dados de hoje" ou similar, adicione a(s)
linha(s) correspondente(s) à tabela em vez de recriar o arquivo.

## Processo de análise

1. Ler `references/vendas-diarias.md` e identificar o período pedido (dia,
   semana ou mês). Se não for especificado, usar o mês corrente até a data
   mais recente lançada.
2. Para cada loja, somar Faturamento e Nº de vendas no período e calcular:
   - TKM = Faturamento ÷ Nº de vendas
   - % Atingido = Faturamento ÷ Meta do período
3. Ordenar as lojas por % Atingido (ranking do melhor para o pior).
4. Destacar:
   - Loja(s) acima da meta (o que estão fazendo certo, se identificável pelos
     dados — ex.: TKM alto puxando faturamento mesmo com menos vendas).
   - Loja(s) abaixo da meta e a causa aparente: poucas vendas (problema de
     fluxo/tráfego) ou TKM baixo (problema de mix/abordagem/upsell).
   - Variação relevante frente ao mesmo período anterior, se houver dado
     histórico suficiente.
5. Fechar com uma recomendação objetiva e acionável por loja abaixo da meta
   (ex.: ação de TKM, campanha, ajuste de processo de venda).

## Formato de saída

Sempre entregar:

1. **Tabela** com as lojas, Faturamento, Vendas, TKM, Meta e % Atingido.
2. **Ranking** curto (lista) das lojas da melhor para a pior.
3. **Texto direto** (3-5 linhas) com o diagnóstico e a recomendação — sem
   rodeios, focado no número que explica o resultado.

Não usar linguagem motivacional genérica nem parágrafos longos — o usuário
prefere dado, tabela e ação.

## Alertas automáticos

Sinalizar sempre que:

- Alguma loja estiver com % Atingido abaixo de 80% no período.
- O TKM de uma loja cair mais de 10% frente à média das outras lojas.
- Faltar lançamento de alguma loja no período pedido (dado incompleto) —
  avisar em vez de assumir zero.
