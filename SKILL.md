# Skill — Gestor de Tráfego com IA (Lucas Wisky)

> **Para a IA que vai executar:** este documento é a regra. Não simplifique, não adapte por conta própria e não invente nenhum número, nome ou texto. Se um dado estiver faltando, pergunte. Se uma regra aqui conflitar com um padrão genérico da Meta, esta regra vence.

## 0. Como o gestor trabalha com IA

- Os agentes executam o tráfego — criar, subir, ler e otimizar — a partir desta skill.
- O gestor passa ~30 minutos por dia olhando o tráfego. O resto do tempo é atenção ao cliente e decisão.
- O cliente paga pela execução e pelo resultado. Não precisa saber que é IA que executa.
- Gestão de tráfego não dá para fazer no chat comum: precisa de agente (Codex, Claude Code, Muse). Essa é a barreira de entrada.
- Venda real é o que decide: o pixel marca, mas só a venda confirmada (ex.: Ticto, status autorizado) confirma que o criativo vendeu.

## 1. Regras de ouro (valem para tudo abaixo)

1. **Nunca simplifique contagens.** Sempre com dois dígitos: `1>08>1`, nunca `1>8>1`; conjuntos e anúncios numerados `01, 02, 03...`.
2. **Nunca crie nada sem aprovação.** Apresente campanha, conjuntos, anúncios, verbas, copy e UTMs exatos e espere o "pode criar".
3. **Nunca prometa resultado.** Não prometa ROAS, vendas, CPA ou aprovação de anúncio.
4. **1 anúncio por conjunto, sempre, no teste.** Isolar a variável é o ponto do teste. O formato com 2 anúncios por conjunto (`1>4>2`) não é usado.
5. **Toda campanha que for rodar tem parâmetros de URL.** Nenhum anúncio fica sem UTM (ver seção 7). **Exceção:** funil de conteúdo para perfil (WAR e demais funis de conteúdo) — UTM só quando houver destino externo (site, cardápio digital, página de agendamento). Ver `docs/war.md`.

6. **Um perfil por conta de anúncios, nunca mais de um.** A conta ganha inteligência conforme anuncia e misturar perfis cruza os aprendizados. Na mesma BM pode haver vários perfis. **Exceção:** aquecimento de conta pode usar perfis diferentes, com verba baixa e por um tempo; depois do aquecimento, não voltar naquele perfil.

## 2. Dados obrigatórios — pergunte se faltar qualquer um

- Preço do produto (ticket) em R$
- Quantidade de criativos e tipo: VD (vídeo), IMG (imagem) ou CAR (carrossel)
- Público: ABERTO ou interesse específico (ex.: "Interesse em mecânica")
- Headline completa + subheadline da página de vendas
- URL da página de vendas
- Pixel / conjunto de dados da conta
- Data de subida (formato DD/MM/AA)
- Número do teste (cada teste novo tem um número novo, nunca repetido)

## 3. Qual formato usar

Primeiro, a decisão de fundo: **venda direta** (infoproduto/conversão) usa o **Arsenal de Escala** — teste de criativo, pré-escala e escala (ver seção 14 e `docs/arsenal-de-escala.md`); os formatos de teste são os da tabela abaixo. **Negócio local** usa o **WAR** — funil de conteúdo de 2 fases com raio de geolocalização (ver seção 11 e `docs/war.md`). **Perfil pequeno** (menos de 5 mil seguidores; 5–10 mil continua aqui) usa o **Funil Pão com Ovo** — o mesmo funil de 2 fases, sem raio (ver seção 12 e `docs/funil-pao-com-ovo.md`). Quem decide a saída para o funil de 3 fases é a verba: abaixo de R$ 2.000/mês, é 2 fases. **Perfil estabelecido** (acima de 10–15 mil seguidores) com **R$ 2.000/mês ou mais** usa o **Funil 3 Timmings** — atração, qualificação e conversão (ver seção 13 e `docs/funil-3-timmings.md`).

| Formato | Estrutura | Quando usar |
|---|---|---|
| **ABO clássica** | 1 campanha, 4 ou 8 conjuntos (podendo ir a 16 ou 24), 1 anúncio por conjunto | Formato padrão de teste |
| **CBO Test** | 1 campanha, 1 conjunto, 4 a 6 criativos | Alternativa de teste em CBO |

- Número de conjuntos na ABO é **sempre par** (4, 8, 16, 24). É como fazer dois testes em um só.
- Pré-escala e escala usam o emoji 🏆, nunca número de teste (ver seção 14 e `docs/arsenal-de-escala.md`).

## 4. Nomenclatura exata

### ABO clássica

**Campanha:**
`{emoji do teste} {VD|IMG|CAR} [TESTE CRIATIVO - ABO 1>NN>1] [VENDA] [{público}] [ADV+] - {DD/MM/AA}`

**Conjunto:**
`{emoji do teste} {VD|IMG|CAR} [{NN} - {público}] [ABO - 1>NN>1] - {DD/MM/AA}`

**Anúncio:**
`{emoji do teste} {NN} - {nome do criativo} [ABO 1>NN>1 - TESTE DE CRIATIVO - {público}] - {DD/MM/AA}`

- O emoji é o número do teste: teste 1 → 1️⃣, teste 42 → 4️⃣2️⃣, teste 43 → 4️⃣3️⃣.
- Não corte o sufixo entre colchetes nem a data do anúncio. O nome curto (`4️⃣3️⃣ 01 - nome`) **não** é o padrão.
- **Empilhamento de nomes:** quando um criativo valida e vai para pré-escala/escala, o nome do anúncio acumula o histórico das campanhas por onde já rodou, para dar para saber o caminho dele só olhando o nome.

### CBO Test

Mesmo padrão, trocando o token de estrutura para `CBO 1>1>NN` (NN = número de criativos):

**Campanha:** `{emoji} VD [TESTE CRIATIVO - CBO 1>1>04] [VENDA] [ABERTO] [ADV+] - DD/MM/AA`
**Conjunto:** `{emoji} VD [01 - ABERTO] [CBO - 1>1>04] - DD/MM/AA`
**Anúncio:** `{emoji} 01 - Criativo 1 [CBO 1>1>04 - TESTE DE CRIATIVO - ABERTO] - DD/MM/AA`

Com 5 criativos → `CBO 1>1>05`; com 6 → `CBO 1>1>06`.

## 5. Verba — decidida pelo ticket, nunca chutada

### ABO clássica (verba por conjunto, por dia)

| Ticket do produto | Verba por conjunto/dia |
|---|---|
| Até R$50 | 1 ticket (ex.: produto R$50 → R$50/conjunto/dia) |
| Acima de R$70 | Meio ticket (ex.: produto R$70 → R$35/conjunto/dia) |
| R$51 a R$70 | **Vão intencional: não se vende nessa faixa.** Não interpole nenhuma verba aqui. |

### CBO Test (verba na campanha, por dia)

Verba da campanha = número de criativos × meio ticket.
Exemplo: ticket R$37 → meio ticket R$18,50 → 5 criativos = **R$92,50/dia** na campanha.

## 6. Configuração do conjunto

- **Conversão:** Local = Site · Meta de desempenho = Maximizar o número de conversões · Conjunto de dados = pixel da conta · Evento = Comprar · Atribuição = Padrão · Meta de custo por resultado = Nenhum.
- **Posicionamentos:** Advantage+, **mas removendo Audience Network e WhatsApp com exclusão de 100%**. Nunca marque a opção da Meta de permitir gasto limitado (até 5%) nesses posicionamentos excluídos. Motivo: geram muito clique, pouca conversão e pouco initiate checkout, distorcendo a leitura no Gerenciador.
- **Exceção:** em remarketing, avaliar caso a caso se faz sentido incluir — nunca é automático.

## 7. Configuração do anúncio

- **Destino:** principal = Site, com a URL da página de vendas. Em Destinos personalizados, tudo desativado: Otimizar destino do site, Product browsing e Complementos para navegador.
- **CTA:** sempre **"Ver detalhes"**. Nunca "Saiba mais" ou outro.
- **Configuração do criativo:** tudo desmarcado — Links de site, Resumos do site e Destaques do site (0/3).
- **Rastreamento:** Eventos do site marcado (pixel da conta), Eventos do app desmarcado, Eventos offline marcado (mesmo conjunto de dados).
- **Experiências interativas:** desativado (Revelar detalhes com o tempo desligado).
- **Aprimoramentos essenciais:** só 3 de 4 marcados — Comentários relevantes, Aprimorar CTA, Adicionar efeitos de vídeo. **Mostrar destaques: desmarcado.**
- **Aprimoramentos Advantage+:** tudo desativado — Retoques de vídeo, Melhorias no texto, Adicionar detalhes ao anúncio, Mostrar destaques.
- **Geração de criativo Advantage+:** não selecionar nada, não adicionar nenhum criativo gerado por imagem de IA.
- **Parâmetros de URL (sempre, sem `?` no início):**

`utm_source=meta&utm_campaign={{campaign.name}}|{{campaign.id}}&utm_medium={{adset.name}}|{{adset.id}}&utm_content={{ad.name}}|{{ad.id}}&utm_term={{placement}}_{{site_source_name}}`

Mapeamento: source = rede (Meta) · campaign = nome + ID da campanha · medium = nome + ID do conjunto · content = nome + ID do anúncio · term = posicionamento + rede social. Nome e ID separados por `|`.

## 8. Copy do anúncio (universal, vale para qualquer projeto)

- **Título:** headline da página de vendas resumida em no máximo 8 palavras.
- **Texto principal:** headline completa da página + subheadline, sem inventar nada. Não usa o gancho de cada vídeo — segue a página.
- **Descrição:** sempre `⭐️⭐️⭐️⭐️⭐️ (4.9/5.0) Avaliações`

## 9. Leitura do teste e pós-teste

- **Leitura:** um criativo é promissor quando CPA < 45% do ticket e ROAS > 2.
- **Pós-teste:** pausar todos os conjuntos que **não venderam**. Nos que venderam, **+20% de verba a cada 24h** enquanto continuar vendendo — escalar dentro do próprio teste preserva o aprendizado da Meta, em vez de duplicar para outra campanha.
- **Regra "voltar 2 casas":** conjunto que vendeu mas não bateu ROAS 1 volta 2 casas na escada de verba (dois aumentos para trás). Exemplo: escada 37 → 44,40 → 53,28 → 63,94; de 63,94 volta para **R$44,40/dia**. Conjunto que não vendeu é pausado, não volta casas.
- **Regra de pausa do CBO (universal):** num teste CBO, o criativo que gastar 1 ticket desde o início do teste sem vender é pausado — a pausa pode ser feita sozinha, sem pedir aprovação caso a caso, quando bater o limite. A confirmação de venda real é o que decide; silêncio do pixel sozinho não basta para pausar se a venda real ainda não foi conferida.
- **Atenção operacional:** editar a verba pausa o conjunto automaticamente — reativar após a edição e conferir que voltou a rodar com a verba nova. Ao publicar, conferir os 3 níveis (campanha + conjuntos + anúncios) ativos, não só a campanha.
- **Heurística de escala:** nas projeções, o ROAS cai de 2 para 1,5 quando a verba diária passa de R$ 1.000–1.200 — o gatilho é o nível de verba, não o tempo.

## 10. Pré-escala — só referência aqui

Ver seção 14 e `docs/arsenal-de-escala.md`. Resumo: só entra na pré-escala quem **vendeu no teste** (medalha de ouro). A campanha usa o emoji **🏆**, nunca número de teste. O nome do anúncio empilha o histórico. Os formatos são fechados: **CBO Triple One 1>1>1** (menos de 4 ouros; verba mínima de 3 tickets/dia, ideal 5) e **ABO 1>4>4+** de fatias de público, com teste comparativo entre os dois quando há 4+ ouros.

## 11. WAR — negócio local (funil de conteúdo de 2 fases)

Ver `docs/war.md` e o checklist em `tarefas/checklist-war.md`. Resumo: negócio local é sempre **WAR** — o nome vem do jogo WAR, conquista de território; aqui, o território são os raios de geolocalização ao redor do negócio. **Fase 1 (atração)** sobe pelo Meta Business Suite, objetivo "Atraia mais visitas e seguidores para a página", conteúdo de meio de funil viral, nome automático da Meta. **Fase 2 (qualificação com oferta escondida)** sobe no Gerenciador de Anúncios: objetivo Engajamento, **ABO nunca CBO**, meta ThruPlay, público seguidores + **os três públicos de visualização juntos (25%, 50% e 75% — o público de fase um)** — criados a primeira vez sobre todos os vídeos de atração, orgânicos e pagos, e nutridos 2x/semana com os vídeos novos pagos e orgânicos, só para deixar a fase 2 pronta com público suficiente — **público de fase um = o público que visualizou os vídeos de fase 1 e o público que virou seguidor, que vai receber anúncio de fase 2** (Lucas, 18/12/2026); além deles, criar e **atualizar semanalmente os cinco públicos de engajamento** — envolvimento **todos**: **7, 15, 30, 60 e 90 dias**, e pronto) com Advantage+ desativado e "usar como sugestão" desmarcado. Verba **70% atração / 30% qualificação**, piso R$ 600/mês, recomendado R$ 1.000/mês. Raio inicial **5 km** (cidade pequena, 3 km), aumentando **1 km** quando a frequência da atração passar de 3–4. Custo por seguidor bom: **R$ 1**, no máximo **R$ 1,50** — passou disso, já troca o criativo. Análise e relatórios: seção 15 e `docs/analise-war-pao-com-ovo.md`.

## 12. Funil Pão com Ovo — perfil pequeno (funil de conteúdo de 2 fases)

Ver `docs/funil-pao-com-ovo.md` e o checklist em `tarefas/checklist-funil-pao-com-ovo.md`. Resumo: perfil com menos de 5 mil seguidores usa o **Funil Pão com Ovo**; de 5 a 10 mil continua nele — quem decide a saída para o funil de 3 fases é a **verba** (abaixo de **R$ 2.000/mês**, é 2 fases). É a mesma mecânica do WAR, sem o raio de geolocalização: **fase 1 (atração)** no Meta Business Suite, objetivo "Atraia mais visitas e seguidores para a página", conteúdo de meio de funil viral, nome automático da Meta; **fase 2 (qualificação com oferta escondida)** no Gerenciador de Anúncios, objetivo Engajamento, **ABO nunca CBO**, meta ThruPlay, público seguidores + **os três públicos de visualização juntos (25%, 50% e 75% — o público de fase um)** — criados a primeira vez sobre todos os vídeos de atração, orgânicos e pagos, e nutridos 2x/semana com os vídeos novos pagos e orgânicos, só para deixar a fase 2 pronta com público suficiente — **público de fase um = o público que visualizou os vídeos de fase 1 e o público que virou seguidor, que vai receber anúncio de fase 2** (Lucas, 18/12/2026); além deles, criar e **atualizar semanalmente os cinco públicos de engajamento** — envolvimento **todos**: **7, 15, 30, 60 e 90 dias**, e pronto) com Advantage+ desativado e "usar como sugestão" desmarcado. Verba **70% atração / 30% qualificação**, piso R$ 600/mês, recomendado R$ 1.000/mês. Custo por seguidor bom: **R$ 1**, no máximo **R$ 1,50** — passou disso, já troca o criativo. Análise e relatórios: seção 15 e `docs/analise-war-pao-com-ovo.md`.

## 13. Funil 3 Timmings — perfil estabelecido (funil de conteúdo de 3 fases)

Ver `docs/funil-3-timmings.md` e o checklist em `tarefas/checklist-funil-3-timmings.md`. Resumo: perfil acima de 10–15 mil seguidores com **R$ 2.000/mês ou mais** usa o **Funil 3 Timmings** (abaixo disso, volta para o Pão com Ovo — quem decide é a verba). **Fase 1 (atração pura)** no Meta Business Suite, objetivo "Atraia mais visitas e seguidores para a página", conteúdo amplo com CTA para seguir, nome automático da Meta. **Fase 2 (qualificação: oportunidade + quebra de objeções)** no Gerenciador de Anúncios, objetivo Engajamento, meta ThruPlay; **fase 3 (conversão: oferta na lata)** também no Gerenciador, mas com **objetivo Leads**. Nas duas: **ABO nunca CBO**, Advantage+ desativado e "usar como sugestão" desmarcado. Encadeamento: qualificação só para seguidores + **os três públicos de visualização juntos (25%, 50% e 75% — o público de fase um)** da atração — criados a primeira vez sobre todos os vídeos de atração, orgânicos e pagos, e nutridos 2x/semana com os vídeos novos pagos e orgânicos, só para deixar a fase 2 pronta com público suficiente — **público de fase um = o público que visualizou os vídeos de fase 1 e o público que virou seguidor, que vai receber anúncio de fase 2** (Lucas, 18/12/2026); além deles, criar e **atualizar semanalmente os cinco públicos de engajamento** (envolvimento **todos**: **7, 15, 30, 60 e 90 dias**, e pronto); **acima de R$ 5.000/mês de investimento, atualizar todos os públicos, tanto de fase 1 quanto de fase 2, pelo menos 2 a 3 vezes por semana** (abaixo disso, mantém a rotina acima); conversão só para o **público de fase dois** — quem visualizou todos os vídeos de fase 2, de forma orgânica ou através de tráfego pago, e vai receber anúncios de fase 3/conversão; e o **público de fase um** é o público que visualizou os vídeos de fase 1 e o público que virou seguidor, que vai receber anúncio de fase 2 (definições do Lucas, 18/12/2026). Verba **50% atração / 25% qualificação / 25% conversão**; a conversão roda só **2 semanas do mês**, a não ser que a verba total passe de **R$ 5.000/mês**. Custo por seguidor bom: **R$ 1**, no máximo **R$ 1,50** — passou disso, já troca o criativo. Análise e relatórios: seção 16 e `docs/analise-3-timmings.md`.

## 14. Arsenal de Escala — venda direta de infoproduto (teste, pré-escala e escala)

Ver `docs/arsenal-de-escala.md` e o checklist em `tarefas/checklist-arsenal-de-escala.md`. Resumo: venda direta usa o **Arsenal de Escala**, o caminho teste → pré-escala → escala. A leitura do teste é pelas **medalhas**: **ouro = vendas** (único criativo validado), **prata = quantidade de initiate checkout**, **bronze = CTR** — critério puro e exclusivo do teste no Arsenal. **Sem nenhum ouro, não há pré-escala**: continua testando, modelando os criativos novos a partir dos prata/bronze. **Regra de ouro: teste de criativo nunca para**, nem com pré-escala rodando, nem em escala — sempre criativos novos modelados dos vencedores dos vencedores, e sempre testando **ângulos diferentes** (repertório de 18 tipos no doc). **Pré-escala** tem dois formatos: **CBO Triple One 1>1>1** enquanto houver menos de 4 ouros (verba mínima de 3 tickets/dia, ideal 5; subida +20% a cada 24h; critério agressivo para quem conhece o CPA ideal: verba = vendas desejadas/dia × CPA ideal, com alerta obrigatório da faixa de leilão mais cara) e **ABO 1>4>4+** de fatias de público (4 conjuntos idênticos, 4+ campeões em cada um; verba por conjunto pelo ticket — até R$ 50: 1 ticket; R$ 51–70 e acima de R$ 70: meio ticket; ciclo de 3 dias, ROAS acima de 2 dobra a verba dos vencedores e pausa quem não vendeu ou vendeu menos). Com **4+ ouros**, roda o **teste comparativo** dentro da pré-escala: 4 Triple One simultâneas por 24–48h, depois o 1>4>4+ com os mesmos 4 ouros por 24–72h; vence a estrutura de maior lucro ou menor prejuízo, maior volume de vendas e menor custo por venda. **Escalar dentro do teste** (modelo oficial, sem nome próprio) é para conta nova com pouco aprendizado: pausa quem não vendeu e +20% a cada 24h nos vencedores, aproveitando o aprendizado do teste. **Escala** entra com **mais de 10 criativos ouro** que venderam no teste e na pré-escala (padrão ouro: venda, volume, ROAS acima de 2): 1 campanha CBO, **mínimo de 4 conjuntos separados por ângulos** (sem teto fixo), **mínimo de 4 anúncios por conjunto** (sem teto fixo) — mínimo aceitável da estrutura **1>4>4+** (o "+" vale para conjuntos e anúncios); o nome da campanha CBO500/CBO1000 leva a estrutura com os **números reais** (`[ESCALA - CBO500 1>NN>NN]`, ex.: 6 conjuntos × 10 criativos = `1>06>10`). **CBO500 primeiro** (escala em nível baixo): R$ 500/dia (adaptação alunos: mínimo R$ 300/dia), +20% a cada 48h, teto de R$ 2.500/dia por causa da faixa de leilão. **CBO1000** só com certeza absoluta do padrão ouro: sem aumento de verba, duplica a campanha (até cerca de 10 iguais) com ROAS acima de 2 sustentado por 48–72h. **Análise de gargalos** (detalhe no doc, seção 12, e na seção 19 abaixo): os **três grandes marcos** do funil são custo por page view abaixo de **3% do ticket**, CPI abaixo de **23% do ticket** e CPA abaixo de **45% do ticket** — marcos de referência, não regras engessadas. **Custo é febre, taxa é causa:** métrica de custo é marcador/sintoma; quem mostra onde corrigir são as taxas. E antes de julgar qualquer marco, **análise contextual do CPM**: CPM alto encarece todos os custos e estoura os marcos sem o funil estar ruim (faixas de CPM: bom abaixo de 62% do ticket; alerta entre 62% e 100%; chance de prejuízo acima de 100% do ticket — produto de R$ 37 com os benchmarks batendo precisa de CPM até ≈ R$ 23). Mínimo de **100 visualizações da página** para a análise ter relevância estatística. **Relatórios que a IA envia** (modelo completo no doc, seção 13): **organização por projeto — um canal/chat por projeto** (4 projetos = 4 chats; em cada chat só se conversa sobre aquele projeto e só chegam os relatórios dele; relatório de um projeto nunca vai para o chat de outro, projetos não se misturam no mesmo chat). **Cadência por tipo de campanha/investimento** (Lucas, 18/12/2026; valores das faixas na **moeda da conta de anúncios** — "dinheiros": euro se euro, real se real, dólar se dólar, iene se iene; na prática dólar, euro, real, no máximo libra, internacional tende a dólar): **teste de criativo, independente da verba = 3x/dia (8h, 16h e 0h)**; **pré-escala/escala de 300 até 1.500/dia na moeda da conta = 4x/dia (6h, meio-dia, 18h e 0h)**; **pré-escala/escala com investimento diário superior a 1.500 e abaixo de 3.000 na moeda da conta = relatório a cada 2 horas desde as 5h (5h, 7h, 9h, 11h, 13h, 15h, 17h, 19h, 21h, 23h e meia-noite)**; o relatório da meia-noite é o **geral do dia inteiro (00:01 às 23:59)**; **pré-escala abaixo de 300/dia na moeda da conta** (nessa faixa nem se fala em escala) **segue a cadência do teste de criativo (3x/dia)**; **pré-escala/escala acima de 3.000 até 20.000/dia na moeda da conta = relatório a cada 1 hora, das 4h da manhã à meia-noite**; **acima de 20.000/dia na moeda da conta = relatório a cada 30 minutos, das 4h da manhã à meia-noite** (mesmo critério da faixa anterior; meia-noite fecha o dia inteiro) **Cada relatório leva dois blocos:** parcial do período desde o último relatório **e** acumulado do dia (00:01 até o horário do relatório) — ex.: meio-dia = parcial 6h–12h + acumulado 00:01–12h (meia-noite = dia inteiro). **Relatório parcial/diário** em layout amigável e simples definido pelo Lucas em 18/12/2026, formato de mensagem de chat: **sem nome do projeto** (o chat já identifica), **janela de análise** no topo de cada bloco e só estas métricas, nesta ordem — **valor gasto; resultado** (quantidade de resultados da campanha no ar; venda real no gateway quando o resultado for venda); **custo por resultado; CPM; CTR; connect rate; custo por visualização da página de destino; conversão geral** — fechando com o **nome do criativo com mais resultado** até o momento e a quantidade dele. Nada além disso no corpo principal (sem tabela por campanha/conjunto/anúncio, sem bloco de marcos/gargalo/ações); menos de 100 page views na janela = nota curta de uma linha, sem concluir. **Relatório semanal** (modelo Ageplan, definido pelo Lucas em 18/12/2026): **PDF enviado toda segunda-feira**, referente à **semana anterior até domingo às 23:59** — parte geral da semana com **CPM geral, custo por resultado geral, quantidade de resultado geral, connect rate geral, CTR geral, custo por page view geral, conversão geral, valor gasto geral e ROAS geral** (valor gasto e ROAS confirmados pelo Lucas em 18/12/2026) e, abaixo no PDF, **as mesmas métricas dia a dia em formatinho de planilha** (segunda a domingo); ocorrência fora do comum na semana (conta caiu, conta restrita etc.) entra em **uma frase** com o dia, o ocorrido, a conta de anúncios e a BM. Nos dois: conversões = produto principal (bumps só no valor); a IA recomenda e **não executa** nada em conta sem aprovação explícita — única exceção registrada é a pausa do teste CBO que gastou 1 ticket sem vender (seção 9).

## 15. Análise WAR + Pão com Ovo — métricas, rotação e relatórios

Ver `docs/analise-war-pao-com-ovo.md`, o preset em `docs/colunas-war-pao-com-ovo.md` e o checklist em `tarefas/checklist-analise-war-pao-com-ovo.md`. Resumo: a análise vale para os dois funis de conteúdo de 2 fases (**WAR** e **Pão com Ovo**) e usa o preset de colunas **"WAR / Pão com Ovo"** (21 colunas, 10 personalizadas) — **a ordem das colunas é a ordem de análise**, a ordem lógica do funil de cada anúncio. **Volume mínimo para julgar um criativo: pelo menos 5.000 impressões** (mínimo do mínimo do mínimo; abaixo disso, nota curta sem concluir). **Fase 1 (atração)**, nesta ordem: **hook rate** (benchmark pelo menos **30%**, meio que universal para qualquer estratégia); **retenção** (quantidade que assistiu pelo menos **75%** do vídeo); **hold rate** (taxa que assistiu 75%; **entre 5% e 10% é o mínimo aceitável**) — retenção e hold rate vêm **antes do CTR**; **CTR** (abaixo de **3–4% = criativo ruim**); quantidade de **visitas no perfil**; **custo por visita no perfil** (benchmark **R$ 0,50**); quantidade de **seguidores**; **custo por seguidor** (**R$ 1 bom, no máximo R$ 1,50 — passou de R$ 1,50, já troca o criativo**); **conversão de seguidores** (seguidores ÷ visitas; **ideal 50%**, 30–50% ok, abaixo de 30% ruim — desalinhamento criativo × perfil) fechando a ordem. **Fase 2 (qualificação)** é **pura e exclusivamente métricas de visualização de vídeo** — engajamento fica de fora (perde-se o controle de que tipo de engajamento é melhor, cada perfil muda conforme conteúdo/expert; a base é sempre **video view**): **hook rate; reprodução de no mínimo 3 segundos; 25%; 50%; 75%; 95%**, **cada uma com o custo dela** (quanto custa visualizar 3s, 25%, 50% e assim sucessivamente). **Sem benchmark fixo de custo na fase 2**: comparar criativo com criativo e atingir uma **métrica interna do projeto** — o importante é o **montante de público acumulado** de quem visualiza os conteúdos (qualificação de audiência), com trabalho constante de **aumentar cada vez mais a retenção** para mais pessoas visualizarem o máximo possível dos vídeos. A fase 2 também olha seguidores, custo por seguidor, visitas no perfil, custo por visita e taxa de conversão de seguidor em relação às visitas. **Rotação semanal** entra na análise: atração **2 conteúdos novos/semana**, qualificação **3/semana**, protegendo o **"garanhão"** (seguidor abaixo de R$ 1 não pausa para testar novo); **duas vezes por semana, nutrir os três públicos de visualização (25%, 50% e 75% — juntos, o "público de fase um") dentro do Gerenciador de Anúncios** com os novos vídeos que rodaram no anúncio (pagos) e os postados no orgânico, incluindo os conteúdos novos da rotação — os três são criados a primeira vez sobre todos os vídeos de fase 1/atração, orgânicos e pagos, pura e exclusivamente para deixar a fase 2 pronta com público suficiente para receber o anúncio da fase 2 — **público de fase um = o público que visualizou os vídeos de fase 1 e o público que virou seguidor, que vai receber anúncio de fase 2** (Lucas, 18/12/2026); no conjunto da fase 2 entram os três públicos juntos, junto dos seguidores; **semanalmente, criar/atualizar os cinco públicos de engajamento** (envolvimento **todos**: **7, 15, 30, 60 e 90 dias**, e pronto — criar e manter atualizados, sem uso definido no conjunto da fase 2). **Relatórios que a IA envia** (modelo completo no doc, seção 6): **um canal/chat por projeto**, nunca misturar projetos; layout enxuto com **janela de análise** no topo, métricas na ordem do funil e **criativo campeão** no fim (atração = mais seguidores; qualificação = maior retenção 75%+); **cadência diferente do Arsenal** — neste funil não precisa de cadência frequente: **uma vez por dia, fecha o dia à meia-noite e entrega às 6h da manhã do dia seguinte**; **semanal em PDF toda segunda-feira** (geral da semana + dia a dia em planilha + ocorrências fora do comum em uma frase, modelo Ageplan). Contagens sempre com janela/corte explícitos; a IA recomenda e **não executa** nada em conta sem aprovação explícita (única exceção registrada é a pausa do teste CBO de venda direta, seção 9).

## 16. Análise Funil 3 Timmings — métricas, rotação e relatórios

Ver `docs/analise-3-timmings.md`, o preset em `docs/colunas-3-timmings.md` e o checklist em `tarefas/checklist-analise-3-timmings.md`. Resumo: a análise das **fases 1 e 2 é exatamente igual à do WAR / Pão com Ovo** (seção 15) — preset de colunas **"3 Timmings"** (25 colunas, 11 personalizadas), **a ordem das colunas é a ordem de análise**; **volume mínimo de 5.000 impressões** (mínimo do mínimo do mínimo); fase 1 na ordem do funil (hook rate ≥ **30%**; retenção 75%+; hold rate **5–10%** mínimo aceitável, antes do CTR; CTR abaixo de **3–4% = criativo ruim**; visitas e custo por visita **R$ 0,50**; seguidores e custo por seguidor **R$ 1 bom, no máximo R$ 1,50 — passou, já troca**; conversão de seguidores **ideal 50%** fechando); fase 2 **pura e exclusivamente video view** (hook rate; reproduções 3s/25%/50%/75%/95%, cada uma com o custo dela; **sem benchmark fixo** — comparativo entre criativos e métrica interna do projeto; montante acumulado e retenção crescente; também olha seguidores/visitas/conversão). **Fase 3 (conversão)** muda: o objetivo é converter e a métrica central é o **custo por resultado** — "resultado" porque varia conforme o destino (página de vendas = **compra/conversão**; WhatsApp ou página de autoridade = **lead**; cada um tem um resultado esperado e a campanha é estruturada nele). Métricas da fase 3, nesta ordem: **resultado; custo por resultado; investimento; conversão** (taxa de conversão do clique para o resultado — de quem clicou, quantos viraram resultado; ex.: 100 cliques → 10 leads = 10%); **hook rate; CTR** (benchmarks iguais: hook ≥ **30%**, CTR abaixo de **3–4% = criativo ruim**). Custo por resultado e taxa de conversão: **por enquanto comparativo interno**, igual à fase 2, sem benchmark fixo. Conversão com **3 a 5 conteúdos, troca semanal, só 2 semanas do mês** (mês todo só com verba acima de **R$ 5.000/mês**). **Rotação e operação:** **toda semana precisa de novos criativos** — atração, qualificação e conversão muitas vezes rodam **simultaneamente, as três ou pelo menos duas**, e **volume de gravação é critério extremamente importante**; atração **2/semana**, qualificação **3/semana**, conversão troca semanal, protegendo o **"garanhão"** (seguidor abaixo de R$ 1 não pausa); **muita atenção em cumprir as demandas de geração de relatório e de atualização dos públicos** — **2x/semana** nutrir os três públicos de visualização (25/50/75% — o público de fase um: **o público que visualizou os vídeos de fase 1 e o público que virou seguidor, que vai receber anúncio de fase 2**) e o **público de fase dois** (**quem visualizou todos os vídeos de fase 2, de forma orgânica ou através de tráfego pago, e vai receber anúncios de fase 3/conversão** — é o público da conversão) no Gerenciador com vídeos novos pagos e orgânicos, **semanalmente** atualizar os cinco públicos de engajamento (envolvimento todos: 7/15/30/60/90 dias), e **acima de R$ 5.000/mês de investimento, atualizar todos os públicos, tanto de fase 1 quanto de fase 2, pelo menos 2 a 3 vezes por semana**. **Relatórios que a IA envia** (modelo completo no doc, seção 7): **um canal/chat por projeto**, nunca misturar projetos; layout enxuto com **janela de análise** no topo, três blocos na ordem do funil e **criativo campeão** no fim (atração = mais seguidores; qualificação = maior retenção 75%+; conversão = mais resultados); **uma vez por dia, fecha o dia à meia-noite e entrega às 6h da manhã do dia seguinte**; **semanal em PDF toda segunda-feira** (geral da semana + dia a dia em planilha + ocorrências fora do comum em uma frase, modelo Ageplan). Contagens sempre com janela/corte explícitos; a IA recomenda e **não executa** nada em conta sem aprovação explícita (única exceção registrada é a pausa do teste CBO de venda direta, seção 9).

## 17. Exemplo completo preenchido (exemplo — não copiar os dados)

Teste ABO, ticket R$37, 8 criativos em vídeo, público ABERTO, subida em 07/10/26:

- **Campanha:** `4️⃣3️⃣ VD [TESTE CRIATIVO - ABO 1>08>1] [VENDA] [ABERTO] [ADV+] - 07/10/26`
- **Conjuntos (01 a 08):** `4️⃣3️⃣ VD [01 - ABERTO] [ABO - 1>08>1] - 07/10/26`
- **Anúncios:** `4️⃣3️⃣ 01 - {nome do criativo} [ABO 1>08>1 - TESTE DE CRIATIVO - ABERTO] - 07/10/26`
- **Verba:** R$37/conjunto/dia (1 ticket, pois R$37 ≤ R$50) → R$296/dia no total.

## 18. O que a IA nunca faz com este padrão

- Simplificar `1>08>1` para `1>8>1`, cortar sufixo de nome ou data.
- Criar 2 anúncios por conjunto, ou número ímpar de conjuntos na ABO.
- Inventar verba para ticket entre R$51 e R$70.
- Deixar anúncio sem UTM, usar "Saiba mais", ligar Advantage+ ou criativo gerado por IA.
- Criar ou publicar sem o plano exato aprovado.
- Prometer ROAS, vendas, CPA ou aprovação de anúncio.

- No Arsenal de Escala: promover prata ou bronze para pré-escala; parar o teste de criativo porque a pré-escala ou a escala está rodando; montar teste com todos os criativos do mesmo ângulo; montar os conjuntos da escala como fatias idênticas (na escala, conjunto é ângulo); passar a CBO500 do teto de R$ 2.500/dia; aumentar a verba da CBO1000 em vez de duplicar; duplicar a CBO1000 sem ROAS acima de 2 sustentado por 48–72h; usar o critério agressivo de verba sem o alerta da faixa de leilão. Lista completa em `docs/arsenal-de-escala.md`, seção 16.
- Na análise do Funil 3 Timmings: julgar ou trocar criativo com menos de 5.000 impressões; analisar a fase 2 por engajamento; aplicar benchmark fixo ao custo por resultado ou à taxa de conversão do clique da fase 3; chamar o resultado por nome fixo de evento (é resultado — compra ou lead, conforme o destino); deixar a semana passar sem criativos novos nas fases que rodam, ou sem cumprir relatório e atualização dos públicos na rotina da faixa de verba (acima de R$ 5.000/mês: todos os públicos de fase 1 e fase 2 pelo menos 2 a 3x/semana). Lista completa em `docs/analise-3-timmings.md`, seção 8.
- Na análise WAR + Pão com Ovo: julgar ou trocar criativo com menos de 5.000 impressões; ler as métricas fora da ordem do funil (retenção e hold rate vêm antes do CTR; conversão de seguidores fecha); analisar a fase 2 por engajamento (a base é sempre video view); aplicar benchmark fixo de custo às reproduções da fase 2; manter criativo de atração com custo por seguidor acima de R$ 1,50; mandar relatório de um projeto para o chat de outro. Lista completa em `docs/analise-war-pao-com-ovo.md`, seção 7.
- Nos funis de conteúdo (WAR, Pão com Ovo e 3 Timmings): subir a atração pelo Gerenciador ou a qualificação pela Business Suite; deixar o objetivo automático da Meta na fase 1; usar CBO na fase 2; deixar Advantage+ ligado ou "usar como sugestão" marcado no público da fase 2; mostrar a fase 2 para quem não viu a fase 1; usar música com direitos autorais no tráfego; misturar dois perfis na mesma conta de anúncios; pausar o "garanhão" (seguidor abaixo de R$ 1) para testar criativo novo. Listas completas em `docs/war.md`, seção 11, `docs/funil-pao-com-ovo.md`, seção 10, e `docs/funil-3-timmings.md`, seção 11.

## 19. Colunas padrão de análise — tráfego direto

A leitura de tráfego direto (teste de criativo, pré-escala e escala) usa o preset de colunas **"Tráfego direto"** no Gerenciador, nesta ordem: Resultado, Custo por resultado, ROAS, Valor gasto, Orçamento diário, CPM, Impressões, Hook rate, CPC, CTR, Cliques, Custo por page view, Connect Rate, Quantidade de visualização da página de destino, Custo por Início de finalização de compra, ICR, Quantidade Início de finalização de compra, Taxa de Conversão de checkout, Taxa de conversão geral.

Cinco são métricas personalizadas (porcentagem): **Hook rate** = vídeo 3s ÷ impressões; **Connect Rate** = page views ÷ cliques no link; **ICR** = inícios de checkout ÷ page views; **Taxa de Conversão de checkout** = compras ÷ inícios de checkout; **Taxa de conversão geral** = compras ÷ page views.

Detalhe completo — nomes exatos na Meta, como aplicar numa conta nova e armadilhas (preset/métricas não compartilhados entre contas; contexto de BM pode esconder as personalizadas) — em `docs/colunas-trafego-direto.md`. Ao analisar tráfego direto, ler pelas métricas desse modelo, **na ordem dele — a ordem das colunas é a ordem de análise**.

**Benchmarks e diagnósticos** (resumo; completo em `docs/colunas-trafego-direto.md` e `docs/arsenal-de-escala.md`, seção 12): **custo é febre, taxa é causa** — custo (CPC, custo por page view, CPI, CPA) é marcador/sintoma, como a febre; a causa está nas taxas, e taxa fora do padrão encarece o custo naquele ponto do funil. **Três grandes marcos** (referência, não regra engessada): custo por page view abaixo de **3% do ticket**, CPI abaixo de **23% do ticket**, CPA abaixo de **45% do ticket**. Antes de julgar os marcos, **análise contextual do CPM**: CPM alto encarece todos os custos (**faixas de CPM**: bom abaixo de **62% do ticket**, alerta entre **62% e 100%**, chance de prejuízo acima de **100% do ticket**; produto de R$ 37 com os benchmarks batendo → CPM até ≈ R$ 23). Taxas: **hook rate acima de 30%** (abaixo = gancho ruim); **CTR acima de 2,5%** (abaixo = criativo fraco); **connect rate acima de 85%** (85% é o mínimo do mínimo; melhor cenário, completamente possível: acima de 90%; abaixo = página lenta; benchmark antigo era 75%, da época dos page builders, antes da IA otimizar as páginas); **ICR acima de 15%** (abaixo = página não gerou desejo: copy, oferta ou botões escondidos); **conversão de checkout ideal 40%**, 30% aceitável (abaixo = checkout confuso/sem urgência/objeção/sem clareza ou confiança — ou lead desqualificado por clickbait/botão cedo demais: análise contextual antes de culpar o checkout); **conversão geral acima de 4%** no low ticket (denominador é page view, não clique). **CPC abaixo de R$ 1,50** e **ROAS benchmark 2**. Colunas de quantidade são só volume e controle. Mínimo de **100 visualizações da página** para analisar com relevância estatística (100 é o mínimo do mínimo).
