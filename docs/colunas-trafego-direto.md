# Colunas padrão — Análise de tráfego direto

Modelo de colunas do Lucas no Gerenciador de Anúncios para **tráfego direto** (teste de criativo, pré-escala e escala). Preset nomeado: **"Tráfego direto"**. Vale para leitura/análise — não muda estrutura, verba nem otimização. **A ordem das colunas é também a ordem de análise** das métricas: ela segue o funil, do tráfego até a venda, e serve como controle para saber a ordem de leitura — não só para montar a coluna no Gerenciador.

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

## Benchmarks e diagnósticos — como analisar gargalos

### Os três grandes marcos do funil

Três grandes marcos para olhar no funil como um todo — tráfego, página e checkout. **Não são regras estritamente engessadas:** são marcos de referência para analisar e identificar onde corrigir o funil.

| Marco | Benchmark | Exemplo: ticket de R$ 37 |
|---|---|---|
| **Custo por page view** | Abaixo de **3% do ticket** | Abaixo de R$ 1,11 |
| **CPI** (custo por initiate checkout) | Abaixo de **23% do ticket** | Abaixo de R$ 8,51 |
| **CPA** (custo por resultado/venda) | Abaixo de **45% do ticket** | Abaixo de R$ 16,65 |

### Custo é febre, taxa é causa

Métrica de **custo** (CPC, custo por page view, CPI, CPA) não é o problema: é **marcador, o sintoma** — como a **febre** de quem está doente, que só demonstra que existe um problema ali. Quem mostra a **causa** são as **taxas** (hook rate, CTR, connect rate, ICR, taxa de conversão de checkout, taxa de conversão geral): são elas que mostram onde está o problema e o que precisa ser corrigido. **Uma taxa fora do padrão encarece o custo naquele ponto do funil.**

### Primeiro, a análise contextual do CPM

O **CPM pode encarecer todo e qualquer custo do funil** — os três marcos podem estar acima do benchmark não porque o funil está ruim, e sim porque o CPM está alto. Antes de julgar qualquer métrica: *o CPM está dentro de um valor legal para esse nicho e esse produto?* (Produto de R$ 37 pagando CPM de R$ 100: fatalmente nada fica dentro do ideal.)

**Faixas de CPM** (regra prática do Lucas, em % do ticket): **CPM bom** abaixo de **62% do ticket**; **CPM de alerta** entre **62% e 100% do ticket**; **CPM com chance de prejuízo** acima de **100% do valor do ticket**. Exemplo: produto de R$ 37 com todos os benchmarks batendo precisa de CPM até **≈ R$ 23** (62% de 37). A conta por trás (derivação dos benchmarks): com o funil todo nos benchmarks, 1.000 impressões × CTR 2,5% × connect rate 85% ≈ **21,25 page views**, e 21,25 × ICR 15% × conversão de checkout 40% ≈ **1,27 vendas**. Custo por page view abaixo de 3% do ticket → CPM ÷ 21,25 < 3% do ticket → CPM máximo ≈ ticket × 0,64 (o mesmo teto que mantém o ROAS em 2), o que sustenta o teto de ~62–64% do ticket. O teto é proporcional ao ticket.

### Benchmark de cada métrica, na ordem das colunas

| Métrica | Tipo | Benchmark | Fora do benchmark, indica |
|---|---|---|---|
| **Hook rate** | Taxa (causa) | Acima de **30%** | Abaixo: **gancho do vídeo ruim** — melhorar o gancho |
| **CPC** | Custo (febre) | Abaixo de **R$ 1,50** | Marcador: a causa está no CTR e/ou no CPM |
| **CTR** | Taxa (causa) | Acima de **2,5%** | Abaixo: **criativo fraco**, não gera a quantidade de cliques ideal |
| **Connect Rate** | Taxa (causa) | Acima de **85%** (mínimo do mínimo; melhor cenário, completamente possível: acima de **90%**) | Abaixo: **página lenta para carregar**, perdendo pessoas entre o clique e a visualização da página. Nota histórica: o benchmark antigo era **75%**, da época em que se dependia 100% dos page builders vendidos por aí, antes de existir IA para otimizar as páginas; hoje, com IA otimizando, 85% é o mínimo do mínimo e o melhor cenário, completamente possível, é acima de 90% |
| **Custo por page view** | Custo (febre) — **marco** | Abaixo de **3% do ticket** | Marcador: olhar CPM, CTR e connect rate |
| **CPI** (custo por início de checkout) | Custo (febre) — **marco** | Abaixo de **23% do ticket** | Marcador: olhar o ICR (e o custo por page view antes dele) |
| **ICR** | Taxa (causa) | Acima de **15%** | Abaixo: **página não gerou desejo suficiente** — melhorar copy, oferta como um todo, ou os botões (botão escondido demais, a pessoa não percebe que é um botão) |
| **Taxa de Conversão de checkout** | Taxa (causa) | **Ideal 40%**; 30% ainda aceitável | Abaixo: checkout **confuso**, sem **urgência**, gerando **objeção**, sem **clareza/confiança** — ou contexto: lead desqualificado (criativo clickbait, botão cedo demais, clique só para ver o preço sem passar pela copy e sem desejo gerado). Analisar copy do anúncio e onde o botão aparece antes de culpar o checkout |
| **Taxa de conversão geral** | Taxa (causa) | Acima de **4%** (mini produtos / low ticket) | De cada 100 que **viram a página** (carregada), 4 compraram — denominador é page view, não clique |
| **CPA** (custo por resultado) | Custo (febre) — **marco** | Abaixo de **45% do ticket** | Marcador final: a causa está numa taxa acima, ou no CPM |
| **ROAS** | Resultado | **2** | Abaixo: voltar ao CPM contextual e às taxas, na ordem |

**Sem benchmark (só volume e controle):** resultado, valor gasto, orçamento diário, impressões, cliques, quantidade de visualizações da página, quantidade de initiate checkout.

**Relevância estatística:** mínimo de **100 visualizações da página** para começar a analisar — 100 é o mínimo do mínimo do mínimo, o ideal é mais. Abaixo disso, os números podem estar enviesados pelo volume baixo e nem faz sentido analisar.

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
- 18/12/2026: CA 02 UG Club Japan (`1344146007764496`), BM Olivia — preset criado do zero (conta estava em "Desempenho e cliques", sem nenhuma personalizada; faltavam 8 das 19), 5 personalizadas criadas, salvo e ativo, verificação visual até a última coluna.
