# Análise de E-commerce Brasileiro — Olist

Dashboard em Power BI com dados reais da Olist, de setembro de 2016 a agosto de 2018, analisando vendas, entregas e satisfação do cliente.

**Dashboard:** https://app.powerbi.com/view?r=eyJrIjoiN2ZkNGNmMjMtMTM3ZC00YTkyLWIzOGEtMGUzYWMwYjRiOTkwIiwidCI6IjZkODAzMzIyLWM3MzMtNDBiMy1hY2Y0LTYyNTJkYWQ5MGFhYSJ9

## Principais números

- Faturamento: R$ 13,22 milhões
- Pedidos entregues: 96.478
- Ticket médio: R$ 137,04
- Tempo médio de entrega: 12,5 dias
- Pedidos atrasados: 6.535 (6,77%)
- Avaliação média: 4,09
- Avaliações ruins (notas 1 e 2): 14,69%

## O que eu analisei

### 1. SP fatura mais por volume ou por ticket?

SP possui o menor ticket médio entre os principais estados e também a maior quantidade de pedidos entregues. Ou seja, SP lidera o faturamento pelo volume de pedidos, não por vender mais caro. Também observei crescimento em 2018 comparado a 2017 no período de janeiro a agosto.

### 2. Atraso causa nota baixa?

Nem toda categoria com avaliação ruim atrasa muito. Telefonia Fixa atrasa 4,72%, abaixo da média de 6,77%, e mesmo assim tem 18,60% de avaliações ruins, o que sugere problema de produto ou expectativa. Já Audio atrasa 11,78% e tem 22,13% de notas ruins, então ali atraso e insatisfação aparecem juntos, mas isso sozinho não prova que o atraso causou a nota.

O dado mais forte é a avaliação por status de entrega: **4,3 quando entrega no prazo e 2,3 quando atrasa**.

### 3. Volume ou percentual de avaliações ruins?

Eu atacaria primeiro o volume, em Cama Mesa Banho, com 1.587 avaliações ruins. É onde está o maior número de clientes insatisfeitos, então a redução total tende a ser mais rápida. Melhorando essa categoria, o percentual dela, hoje 16,83%, também cai. Moveis Escritorio, com 22,71%, continua sendo a mais grave proporcionalmente e entraria na sequência.

### 4. 6,77% de atraso é muito ou pouco?

6,77% de atraso, sozinho, não diz se é muito ou pouco. Comparado aos estados críticos, como AL com 21,41%, ele parece baixo. Mas em volume são 6.535 pedidos atrasados, e quando o pedido atrasa a avaliação cai de 4,3 para 2,3. Então o impacto na satisfação é alto. Eu melhoraria primeiro a entrega nos estados com maior percentual de atraso e, em paralelo, a qualidade das categorias que recebem nota ruim mesmo sem atrasar, como Telefonia Fixa.

## Ferramentas e aprendizados

Power BI, Power Query, modelagem fato x dimensão e DAX. Neste projeto eu aprendi, na prática, que volume e percentual contam histórias diferentes, que associação não é causa e que um número sozinho, sem comparação, não diz se é muito ou pouco.

## Fonte dos dados

Dataset público Brazilian E-Commerce da Olist, no Kaggle.
