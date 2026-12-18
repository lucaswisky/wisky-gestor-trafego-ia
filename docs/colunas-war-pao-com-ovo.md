# Colunas padrão — Análise WAR / Pão com Ovo

Modelo de colunas do Lucas no Gerenciador de Anúncios para os **funis de conteúdo de 2 fases** (WAR e Funil Pão com Ovo). Preset nomeado: **"WAR / Pão com Ovo"**. Vale para leitura/análise — não muda estrutura, verba nem otimização. **A ordem das colunas é também a ordem de análise** das métricas: ela segue a ordem lógica do funil de cada anúncio, do gancho até o seguidor, e serve como controle para saber a ordem de leitura — não só para montar a coluna no Gerenciador. Análise completa em `docs/analise-war-pao-com-ovo.md`.

Um preset só serve às duas fases: na **fase 1 (atração)** lê-se hook rate → retenção → hold rate → CTR → visitas no perfil → custo por visita → seguidores → custo por seguidor → conversão de seguidores; na **fase 2 (qualificação)** lê-se hook rate → reproduções (3 segundos, 25%, 50%, 75%, 95%), cada uma com o custo dela, e depois seguidores/visitas/conversão. As colunas de reprodução e custo ficam no meio do preset porque é onde elas entram na ordem do funil.

## Ordem exata das colunas

| # | Coluna (padrão Lucas) | Nome na Meta | Tipo |
|---|---|---|---|
| 1 | Valor gasto | Valor gasto | Nativa |
| 2 | Orçamento diário | Orçamento | Nativa |
| 3 | Impressões | Impressões | Nativa |
| 4 | Hook rate | Hook rate | **Personalizada** |
| 5 | Reprodução de no mínimo 3 segundos | Reproduções do vídeo por no mínimo 3 segundos | Nativa |
| 6 | Custo por reprodução de 3 segundos | Custo por reprodução de 3 segundos | **Personalizada** |
| 7 | Reprodução de 25% do vídeo | Reproduções do vídeo em 25% | Nativa |
| 8 | Custo por reprodução de 25% | Custo por reprodução de 25% | **Personalizada** |
| 9 | Reprodução de 50% do vídeo | Reproduções do vídeo em 50% | Nativa |
| 10 | Custo por reprodução de 50% | Custo por reprodução de 50% | **Personalizada** |
| 11 | Retenção (assistiu pelo menos 75%) | Reproduções do vídeo em 75% | Nativa |
| 12 | Custo por reprodução de 75% | Custo por reprodução de 75% | **Personalizada** |
| 13 | Hold rate | Hold rate | **Personalizada** |
| 14 | Reprodução de 95% do vídeo | Reproduções do vídeo em 95% | Nativa |
| 15 | Custo por reprodução de 95% | Custo por reprodução de 95% | **Personalizada** |
| 16 | CTR | CTR (taxa de cliques no link) | Nativa |
| 17 | Quantidade de visitas no perfil | Visitas ao perfil do Instagram | Nativa |
| 18 | Custo por visita no perfil | Custo por visita no perfil | **Personalizada** |
| 19 | Quantidade de seguidores | Seguidores do Instagram | Nativa |
| 20 | Custo por seguidor | Custo por seguidor | **Personalizada** |
| 21 | Conversão de seguidores | Conversão de seguidores | **Personalizada** |

## Métricas personalizadas — fórmulas

Taxas em formato **Porcentagem**; custos em formato **Moeda**:

- **Hook rate** = Reproduções do vídeo por no mínimo 3 segundos ÷ Impressões
- **Custo por reprodução de 3 segundos** = Valor gasto ÷ Reproduções do vídeo por no mínimo 3 segundos
- **Custo por reprodução de 25%** = Valor gasto ÷ Reproduções do vídeo em 25%
- **Custo por reprodução de 50%** = Valor gasto ÷ Reproduções do vídeo em 50%
- **Custo por reprodução de 75%** = Valor gasto ÷ Reproduções do vídeo em 75%
- **Hold rate** = Reproduções do vídeo em 75% ÷ Impressões
- **Custo por reprodução de 95%** = Valor gasto ÷ Reproduções do vídeo em 95%
- **Custo por visita no perfil** = Valor gasto ÷ Visitas ao perfil do Instagram
- **Custo por seguidor** = Valor gasto ÷ Seguidores do Instagram
- **Conversão de seguidores** = Seguidores do Instagram ÷ Visitas ao perfil do Instagram
  (taxa de conversão de seguidor em relação às visitas)

## Benchmarks e diagnósticos — como analisar

### Volume mínimo primeiro

**Pelo menos 5.000 impressões** para julgar um criativo — 5.000 é o **mínimo do mínimo do mínimo**, o ideal é mais. Abaixo disso, os números podem estar enviesados pelo volume baixo e nem faz sentido concluir: nota curta, sem diagnóstico e sem troca de criativo.

### Fase 1 — atração, na ordem das colunas

| Métrica | Benchmark | Fora do benchmark, indica |
|---|---|---|
| **Hook rate** | Pelo menos **30%** (meio que universal para qualquer estratégia) | Abaixo: **gancho do vídeo ruim** — melhorar o gancho |
| **Retenção** (quantidade que assistiu pelo menos 75%) | Sem benchmark — volume e controle | A taxa dela é o hold rate, logo abaixo |
| **Hold rate** (taxa que assistiu 75%) | **Entre 5% e 10% é o mínimo aceitável** | Abaixo de 5%: o conteúdo **não segura** quem parou para assistir — trabalhar a retenção |
| **CTR** | **Abaixo de 3–4% = criativo ruim** | É assim que se sabe que o problema é o conteúdo, e não um público restrito |
| **Quantidade de visitas no perfil** | Sem benchmark — volume e controle | — |
| **Custo por visita no perfil** | **R$ 0,50** | Acima: olhar hook rate, hold rate e CTR antes — a causa está acima no funil |
| **Quantidade de seguidores** | Sem benchmark — volume e controle | — |
| **Custo por seguidor** | **R$ 1,00 bom; no máximo R$ 1,50** | **Passou de R$ 1,50: já troca o criativo** — não espera chegar a R$ 2. Abaixo de R$ 1: perfeito (é o "garanhão", não pausar) |
| **Conversão de seguidores** (seguidores ÷ visitas) | **Ideal 50%; 30–50% ok** | Abaixo de 30%: **ruim** — desalinhamento da mensagem entre o criativo de atração e o perfil (bio e demais conteúdos mostrando a mesma coisa), "vestido na vitrine e vestido no balcão". CTR bom com custo por seguidor alto = o problema está aqui |

**Retenção e hold rate vêm antes do CTR** na leitura: primeiro se o vídeo segura a pessoa, depois se ela clica. **Conversão de seguidores fecha a ordem.**

### Fase 2 — qualificação, só visualização de vídeo

A fase 2 é **pura e exclusivamente métricas de visualização de vídeo** — engajamento fica de fora (perde-se o controle de que tipo de engajamento é melhor, porque cada perfil muda conforme o conteúdo e o expert; a base é sempre **video view**). Ordem de leitura: **hook rate; reprodução de no mínimo 3 segundos; 25%; 50%; 75%; 95%** — **cada uma com o custo dela** (quanto custa visualizar 3 segundos, 25%, 50% e assim sucessivamente).

**Sem benchmark fixo de custo:** a leitura é **comparar criativo com criativo** e atingir uma **métrica interna do projeto** para analisar qual está sendo o melhor resultado. O importante é o **montante de público acumulado** de quem visualiza os conteúdos (qualificação de audiência), com trabalho constante de **aumentar cada vez mais a retenção** — mais pessoas visualizando o máximo possível dos vídeos.

Depois das métricas de vídeo, a fase 2 **também olha**: quantidade de seguidores, custo por seguidor, visita no perfil, custo por visita no perfil e taxa de conversão de seguidor em relação às visitas.

**CPM fora da análise** de atração/qualificação: são campanhas baratas. As caras são conversão (a mais cara) e lead; tráfego fica no meio.

## Como aplicar numa conta nova

1. Gerenciador de Anúncios → **Colunas → Personalizar colunas**.
2. Criar primeiro as 10 métricas personalizadas (aba **Personalizado → Criar métrica personalizada**) com as fórmulas acima.
3. Marcar as 21 colunas na ordem da tabela (arrastar para ordenar).
4. Salvar como predefinição **"WAR / Pão com Ovo"** e deixar selecionada.

## Armadilhas conhecidas

- **Preset e métricas personalizadas NÃO são compartilhados entre contas de anúncios.** Cada conta precisa das suas 10 métricas criadas e do preset montado do zero (mesma armadilha do preset "Tráfego direto").
- **Contexto de BM importa:** a mesma conta aberta em contextos de BM diferentes pode mostrar o preset ativo mas sem as métricas personalizadas marcadas (a tabela "para" antes das últimas colunas). Se faltar coluna, abrir Colunas → Personalizar colunas naquela aba, remarcar as personalizadas nas posições certas e salvar atualizando a predefinição existente.
- **"Orçamento diário" não existe como coluna separada** — a coluna é **Orçamento** (valor médio diário ou da duração da campanha/conjunto).
- Nomes da Meta divergem do padrão do Lucas em alguns itens (ver tabela) — selecionar pelo nome da Meta, manter a ordem do padrão.
- **Um perfil por conta de anúncios** (regra de ouro do `SKILL.md`): o preset é da conta do perfil; não misturar perfis na mesma conta.
