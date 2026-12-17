# Colunas padrão — Análise de tráfego direto

Modelo de colunas do Lucas no Gerenciador de Anúncios para **tráfego direto** (teste de criativo, pré-escala e escala). Preset nomeado: **"Tráfego direto"**. Vale para leitura/análise — não muda estrutura, verba nem otimização.

## Ordem exata das colunas

| # | Coluna (padrão Lucas) | Nome na Meta | Tipo |
|---|---|---|---|
| 1 | Resultado | Resultados | Nativa |
| 2 | Custo por resultado | Custo por resultado | Nativa |
| 3 | ROAS | ROAS de compras | Nativa |
| 4 | Valor gasto | Valor gasto | Nativa |
| 5 | Orçamento diário | Orçamento | Nativa |
| 6 | CPM | CPM (custo por 1.000 impressões) | Nativa |
| 7 | Impressões | Impressões | Nativa |
| 8 | Hook rate | Hook rate | **Personalizada** |
| 9 | CPC | CPC (custo por clique no link) | Nativa |
| 10 | CTR | CTR (taxa de cliques no link) | Nativa |
| 11 | Cliques | Cliques no link | Nativa |
| 12 | Custo por page view | Custo por visualização da página de destino | Nativa |
| 13 | Connect Rate | Connect Rate | **Personalizada** |
| 14 | Quantidade de visualização da página de destino | Visualizações da página de destino | Nativa |
| 15 | Custo por Início de finalização de compra | Custo por finalização de compra iniciada | Nativa |
| 16 | ICR (taxa de Início de finalização de compra) | ICR | **Personalizada** |
| 17 | Quantidade Início de finalização de compra | Finalizações de compra iniciadas | Nativa |
| 18 | Taxa de Conversão de checkout | Taxa de Conversão de checkout | **Personalizada** |
| 19 | Taxa de conversão geral | Taxa de conversão geral | **Personalizada** |

## Métricas personalizadas — fórmulas

Todas em formato **Porcentagem**:

- **Hook rate** = Reproduções do vídeo por no mínimo 3 segundos ÷ Impressões
- **Connect Rate** = Visualizações da página de destino ÷ Cliques no link
- **ICR** = Finalizações de compra iniciadas ÷ Visualizações da página de destino
- **Taxa de Conversão de checkout** = Compras ÷ Finalizações de compra iniciadas
  (quantos iniciaram o checkout e compraram)
- **Taxa de conversão geral** = Compras ÷ Visualizações da página de destino
  (quantos viram a página e compraram)

## Como aplicar numa conta nova

1. Gerenciador de Anúncios → **Colunas → Personalizar colunas**.
2. Criar primeiro as 5 métricas personalizadas (aba **Personalizado → Criar métrica personalizada**) com as fórmulas acima.
3. Marcar as 19 colunas na ordem da tabela (arrastar para ordenar).
4. Salvar como predefinição **"Tráfego direto"** e deixar selecionada.

## Armadilhas conhecidas (verificadas em 17/12/2026)

- **Preset e métricas personalizadas NÃO são compartilhados entre contas de anúncios.** Cada conta precisa das suas 5 métricas criadas e do preset montado do zero.
- **Contexto de BM importa:** a mesma conta aberta em contextos de BM diferentes pode mostrar o preset ativo mas sem as métricas personalizadas marcadas (a tabela "para" antes das últimas colunas). Se faltar coluna, abrir Colunas → Personalizar colunas naquela aba, remarcar as personalizadas nas posições certas e salvar atualizando a predefinição existente.
- **"Orçamento diário" não existe como coluna separada** — a coluna é **Orçamento** (valor médio diário ou da duração da campanha/conjunto).
- Nomes da Meta divergem do padrão do Lucas em alguns itens (ver tabela) — selecionar pelo nome da Meta, manter a ordem do padrão.

## Onde já foi aplicado

- 17/12/2026: CA 06 Wisky UGClub Japan (`1724797752606636`) e CA 02 Wisky UGClub Japan (`2192761864949530`), BM Ether — preset "Tráfego direto" criado, salvo e ativo nas duas, com as 5 personalizadas criadas em cada conta.
