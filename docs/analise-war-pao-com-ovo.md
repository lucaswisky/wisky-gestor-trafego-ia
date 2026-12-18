# Análise WAR + Pão com Ovo — métricas, benchmarks, rotação e relatórios

> **Para a IA que vai executar:** este documento é a regra de **análise** dos funis de conteúdo de 2 fases — **WAR** (negócio local, `docs/war.md`) e **Funil Pão com Ovo** (perfil pequeno, `docs/funil-pao-com-ovo.md`). A estrutura, a verba e a nomenclatura continuam nos docs de cada funil; aqui está **como ler, julgar e reportar**. Não simplifique, não adapte por conta própria e não invente nenhum número, nome ou texto. Se um dado estiver faltando, pergunte. As regras de ouro do `SKILL.md` continuam valendo, com as exceções escritas aqui. Conteúdo definido pelo Lucas em 18/12/2026.

## 1. Quando usar

- Vale para os dois funis de conteúdo de 2 fases: **WAR e Pão com Ovo**. A análise é a mesma nos dois — o que muda entre eles é a estrutura (raio de geolocalização no WAR), não a leitura.
- A leitura usa o preset de colunas **"WAR / Pão com Ovo"** no Gerenciador de Anúncios (detalhe em `docs/colunas-war-pao-com-ovo.md`). **A ordem das colunas é também a ordem de análise**: ela segue a ordem lógica do funil de cada anúncio.
- **Objetivo da análise:** que **mais pessoas visualizem o máximo possível dos vídeos**. O trabalho é constante: analisar os vídeos que estão rodando e trabalhar para **aumentar cada vez mais a retenção**. Como essas visualizações são pagas, acompanhar de perto é o que permite otimizar o funil de conteúdo.
- **CPM fora da análise** de atração/qualificação: são campanhas baratas. As caras são conversão (a mais cara) e lead; tráfego fica no meio.

## 2. Volume mínimo para julgar um criativo

- **Pelo menos 5.000 impressões** para julgar um criativo — e 5.000 é o **mínimo do mínimo do mínimo**; o ideal é mais.
- Abaixo de 5.000 impressões, **não tirar conclusão**: os números podem estar enviesados pelo volume baixo. No relatório, entra só uma **nota curta de uma linha** ("ainda sem volume para concluir"), sem concluir gargalo e sem recomendar troca de criativo.
- Contagem sempre com **janela/corte explícitos**: toda leitura diz de que período são os números (ex.: "00:01 às 23:59 de 18/12").

## 3. Fase 1 — atração: métricas na ordem do funil

As métricas principais são organizadas **na ordem lógica do funil de cada anúncio** — é nessa ordem que se lê, do gancho até o seguidor:

| # | Métrica | O que é | Benchmark |
|---|---|---|---|
| 1 | **Hook rate** | Reproduções de no mínimo 3 segundos ÷ impressões — quantos pararam para assistir | **Pelo menos 30%** — meio que universal para qualquer estratégia |
| 2 | **Retenção** | Quantidade de pessoas que assistiram **pelo menos 75% do vídeo** | Volume e controle (a taxa é o hold rate, abaixo) |
| 3 | **Hold rate** | Taxa de pessoas que assistiram **75% do vídeo** (retenção ÷ impressões) | **Entre 5% e 10% é o mínimo aceitável** |
| 4 | **CTR** | Taxa de cliques do anúncio | **Abaixo de 3–4% = criativo ruim** |
| 5 | **Quantidade de visitas no perfil** | Quantas pessoas visitaram o perfil | Volume e controle |
| 6 | **Custo por visita no perfil** | Valor gasto ÷ visitas no perfil | **R$ 0,50** |
| 7 | **Quantidade de seguidores** | Seguidores ganhos | Volume e controle |
| 8 | **Custo por seguidor** | Valor gasto ÷ seguidores | **R$ 1,00 bom; no máximo R$ 1,50 — passou de R$ 1,50, já troca o criativo** |
| 9 | **Conversão de seguidores** | Taxa de conversão de seguidor em relação às visitas (seguidores ÷ visitas no perfil) | **Ideal 50%; 30–50% ok; abaixo de 30% ruim** |

- **Retenção e hold rate vêm antes do CTR** na ordem de leitura: primeiro se olha se o vídeo segura a pessoa, depois se ela clica.
- **Conversão de seguidores fecha a ordem** — é a última métrica da leitura da fase 1.
- **Custo por seguidor:** R$ 1,00 é o bom (melhor cenário; abaixo de R$ 1, perfeito). O teto é **R$ 1,50**: passou disso, já troca o criativo/conteúdos — não espera chegar a R$ 2.
- **Diagnósticos:**
  - Hook rate abaixo de 30% → **gancho do vídeo ruim** — melhorar o gancho.
  - Hold rate abaixo de 5% → o conteúdo **não segura** quem parou para assistir — trabalhar a retenção do vídeo.
  - CTR abaixo de 3–4% → **criativo ruim**. É assim que se sabe que o problema é o conteúdo, e não um público restrito.
  - Se o CTR está bom e mesmo assim o custo por seguidor está alto, o problema é a **conversão de seguidor**.
  - Conversão de seguidor abaixo de 30% → correção é **alinhamento da mensagem** entre o criativo de atração e o perfil (bio e demais conteúdos mostrando a mesma coisa) — "vestido na vitrine e vestido no balcão".

## 4. Fase 2 — qualificação: só métricas de visualização de vídeo

A fase 2 é **pura e exclusivamente métricas relacionadas à visualização de vídeo**. Engajamento é bom, mas fica **de fora da análise**: com engajamento perde-se um pouco do controle de que tipo de engajamento é melhor, porque cada perfil muda de acordo com o tipo de conteúdo e o tipo do expert. **A base é sempre o video view.**

**Ordem de leitura da fase 2:**

1. **Hook rate**
2. **Reprodução de no mínimo 3 segundos**
3. **Reprodução de 25% do vídeo**
4. **Reprodução de 50% do vídeo**
5. **Reprodução de 75% do vídeo**
6. **Reprodução de 95% do vídeo**

- **Para cada uma dessas métricas entra o custo dela**: quanto custa para visualizar 3 segundos, quanto custa para visualizar 25%, quanto custa para visualizar 50% e assim sucessivamente (valor gasto ÷ reproduções daquele ponto).
- **Sem benchmark fixo de custo na fase 2.** A leitura é **comparar um criativo com outro** e, a partir disso, **atingir uma métrica interna do projeto** para analisar qual está sendo o melhor resultado. O importante é o **montante de público que se acumula** de quem visualiza os conteúdos — porque a fase 2 é **qualificação de audiência**.
- O trabalho é constante: analisar os vídeos rodando e **aumentar cada vez mais a retenção**, para mais pessoas visualizarem o máximo possível dos vídeos. Como as visualizações são pagas, é esse acompanhamento que otimiza o funil de conteúdo.
- **A fase 2 também olha** (acompanhamento, depois das métricas de vídeo): **quantidade de seguidores, custo por seguidor, visita no perfil, custo por visita no perfil e taxa de conversão de seguidor em relação às visitas**.

## 5. Rotação semanal de criativos

A rotação semanal entra na análise — é ela que mantém o funil vivo sem matar o que está funcionando:

- Trocar os criativos **toda semana** quando possível.
- **Atração: 2 conteúdos novos por semana** (quando achar um bom, ele fica). **Qualificação: 3 conteúdos novos por semana** (12 a 20 no mês).
- Exceção: o **"garanhão"** da atração — conteúdo trazendo seguidor **abaixo de R$ 1** (ex.: R$ 0,50) fica ligado direto até parar de entregar abaixo de R$ 1. **Não pausar o garanhão para testar criativo novo** enquanto ele entrega.
- Lógica: sequência de conteúdos que a pessoa é "obrigada" a ver; marketing de repetição cria memória.
- A troca por desempenho respeita o volume mínimo da seção 2 (5.000 impressões) e o teto da seção 3 (custo por seguidor acima de R$ 1,50 troca o criativo).
- **Manutenção semanal do público de fase um:** são **três públicos de visualização** — **25%**, **50%** e **75%** — criados **a primeira vez** sobre **todos os vídeos de fase 1 ou atração, orgânicos e pagos**; juntos com o público que virou seguidor, são o **"público de fase um"** — nas palavras do Lucas (18/12/2026): **o público que visualizou os vídeos de fase 1 e o público que virou seguidor; esse público criado lá vai receber anúncio de fase 2** —, que existe **pura e exclusivamente para deixar a fase 2 pronta, com público suficiente para receber o anúncio da fase 2**. No conjunto da fase 2 entram **os três públicos juntos (25%, 50% e 75%), junto dos seguidores**. **Duas vezes por semana**, nutrir os três públicos **dentro do Gerenciador de Anúncios** com os novos vídeos que rodaram no anúncio e os postados no orgânico, incluindo os conteúdos novos da rotação.
- **Manutenção semanal dos públicos de engajamento:** criar e **atualizar semanalmente** os cinco públicos de **envolvimento todos** — **7 dias**, **15 dias**, **30 dias**, **60 dias** e **90 dias** — e pronto (Lucas, 18/12/2026; não foi ponto da aula, mas entra na skill, válido para WAR e Pão com Ovo). É criar e manter atualizados; o Lucas não definiu uso deles no conjunto da fase 2, e isso não muda a análise da fase 2, que continua pura e exclusivamente por video view (seção 4).

## 6. Relatórios que a IA envia — diário e semanal

> **Layout enxuto no padrão do Arsenal de Escala, com cadência própria deste funil** (definido pelo Lucas em 18/12/2026).

A IA que opera o WAR / Pão com Ovo **envia relatórios** ao dono da conta no chat do projeto: um **diário**, curto e direto, e um **semanal** consolidado. O diário é **só o essencial** — janela de análise, as métricas na ordem do funil e o criativo campeão. Nada além disso no corpo principal: sem tabela por campanha/conjunto/anúncio, sem análise longa de gargalo, sem bloco de ações recomendadas. A análise completa (seções 3 e 4) continua existindo por trás; o relatório é a leitura rápida.

**Organização por projeto — um canal/chat por projeto:** cada projeto roda em um **canal/chat diferente**. Se a pessoa tiver 4 projetos rodando, são 4 chats: em cada chat ela conversa sobre aquele projeto e é naquele chat que recebe os **relatórios daquele projeto**. Relatório de um projeto **nunca** vai para o chat de outro, e projetos **não se misturam** no mesmo chat. Por isso o relatório **não traz o nome do projeto** — o chat já identifica de qual projeto é.

**Cadência — diferente do Arsenal:** neste funil **não precisa de cadência frequente**. O relatório é **uma vez por dia**: **fecha o dia à meia-noite** (janela 00:01 às 23:59) e **entrega às 6h da manhã do dia seguinte**. O **semanal** é enviado **toda segunda-feira**, em **PDF**, referente à semana anterior até domingo às 23:59.

**Regras que valem para os relatórios:**

- **Janela de análise sempre explícita** no topo — é ela que dá o corte da contagem.
- **Menos de 5.000 impressões no criativo = ainda sem volume para concluir** (5.000 é o mínimo do mínimo do mínimo; o ideal é mais). Nesse caso, uma nota curta de uma linha no fim do relatório, sem poluir o layout e sem concluir gargalo.
- **Zero de gasto ou de resultado se recheca antes de reportar** — pode ser atraso de relatório, não falta de entrega. Conta sem entrega com campanha ativa: verificar cobrança/pagamento antes de mexer em criativo.
- **A IA recomenda, não executa:** nada é criado, editado, pausado ou trocado em conta de anúncios sem aprovação explícita do dono — **única exceção já registrada** (no Arsenal): pausar sozinha, no teste CBO de venda direta, o criativo que gastou 1 ticket desde o início do teste sem vender (venda real conferida antes). Isso é regra da operação, não bloco do relatório.

### Relatório diário — layout

Mensagem de chat, amigável e simples, com **dois blocos** — fase 1 (atração) e fase 2 (qualificação) — fechando com o criativo campeão. Cada bloco traz as métricas **na ordem do funil** e só isso:

**Fase 1 — atração, nesta ordem:** janela de análise (no topo, sem nome do projeto — o chat já identifica); valor gasto; hook rate; retenção (quantidade que assistiu pelo menos 75%); hold rate; CTR; quantidade de visitas no perfil; custo por visita no perfil; quantidade de seguidores; custo por seguidor; conversão de seguidores.

**Fase 2 — qualificação, nesta ordem:** valor gasto; hook rate; reprodução de 3 segundos e custo dela; reprodução de 25% e custo; reprodução de 50% e custo; reprodução de 75% e custo; reprodução de 95% e custo; quantidade de seguidores; custo por seguidor; visitas no perfil; custo por visita no perfil; taxa de conversão de seguidor em relação às visitas.

**Fecha com o criativo campeão:** na atração, o criativo com **mais seguidores** no dia; na qualificação, o conteúdo com **maior retenção** (maior montante de pessoas que assistiram pelo menos 75% do vídeo) — nome e quantidade de cada um.

#### Exemplo de relatório diário (exemplo — números fictícios, não copiar os dados)

Relatório do dia 18/12/26, entregue às 6h de 19/12/26 (exemplo em conta de real, verba R$ 1.000/mês: R$ 700 atração / R$ 300 qualificação).

> 📊 **Relatório do dia — 00:01 às 23:59 de 18/12/26**
>
> **Fase 1 — atração**
> 💰 Valor gasto: R$ 23,33
> 🪝 Hook rate: 31%
> 👀 Retenção (assistiu 75%+): 455 pessoas
> ⏱️ Hold rate: 7%
> 👆 CTR: 3,6%
> 🏠 Visitas no perfil: 48
> 🧮 Custo por visita no perfil: R$ 0,49
> ➕ Seguidores: 24
> 🧮 Custo por seguidor: R$ 0,97
> 🔁 Conversão de seguidores: 50%
>
> **Fase 2 — qualificação**
> 💰 Valor gasto: R$ 10,00
> 🪝 Hook rate: 34%
> ▶️ Reprodução 3s: 1.360 (custo R$ 0,01)
> ▶️ Reprodução 25%: 800 (custo R$ 0,01)
> ▶️ Reprodução 50%: 520 (custo R$ 0,02)
> ▶️ Reprodução 75%: 320 (custo R$ 0,03)
> ▶️ Reprodução 95%: 180 (custo R$ 0,06)
> ➕ Seguidores: 7 (custo por seguidor R$ 1,43)
> 🏠 Visitas no perfil: 14 (custo por visita R$ 0,71)
> 🔁 Conversão de seguidores: 50%
>
> 🏆 Criativo campeão da atração: **VD-02** (18 seguidores)
> 🏆 Conteúdo campeão da qualificação: **VD-04** (140 pessoas assistiram 75%+)

*(Se um criativo tiver menos de 5.000 impressões na janela, fechar com uma nota curta: "ainda sem volume para concluir".)*

### Relatório semanal — modelo

Modelo parecido com o relatório da **Ageplan** (o mesmo do Arsenal): um **resumo geral da semana**, enviado **toda segunda-feira**, referente a tudo que aconteceu na **semana anterior, até domingo às 23:59**. Formato: **PDF**, entregue no chat do projeto (um chat por projeto — o período da semana identifica o relatório).

**Parte geral da semana** — as métricas da semana inteira, nas duas fases e na ordem do funil:

- **Fase 1 — atração:** valor gasto geral; hook rate geral; retenção geral (quantidade que assistiu pelo menos 75%); hold rate geral; CTR geral; quantidade de visitas no perfil geral; custo por visita no perfil geral; quantidade de seguidores geral; custo por seguidor geral; conversão de seguidores geral.
- **Fase 2 — qualificação:** valor gasto geral; hook rate geral; reproduções de 3 segundos, 25%, 50%, 75% e 95% gerais, cada uma com o custo dela; quantidade de seguidores, custo por seguidor, visitas no perfil, custo por visita no perfil e taxa de conversão de seguidor em relação às visitas gerais.

**Abaixo, no PDF, em formatinho de planilha:** as **mesmas métricas por dia** — segunda, terça, quarta, quinta, sexta, sábado e domingo, um dia em cada linha.

**Ocorrências fora do comum:** se aconteceu alguma coisa muito diferente do comum na semana — conta caiu, conta foi restrita, qualquer coisa do tipo — isso entra no relatório semanal em **uma frase**: no dia tal, tal ocorrido, em tal conta de anúncios e em tal BM.

#### Exemplo de relatório semanal (exemplo — números fictícios, não copiar os dados)

> **Relatório semanal — semana de 07/12 a 13/12/26** (enviado na segunda-feira, 14/12)
>
> **Geral da semana — fase 1 (atração)**
>
> 💰 Valor gasto geral: R$ 163,31
> 🪝 Hook rate geral: 31%
> 👀 Retenção geral (assistiu 75%+): 3.185 pessoas
> ⏱️ Hold rate geral: 7%
> 👆 CTR geral: 3,6%
> 🏠 Visitas no perfil geral: 336
> 🧮 Custo por visita no perfil geral: R$ 0,49
> ➕ Seguidores geral: 168
> 🧮 Custo por seguidor geral: R$ 0,97
> 🔁 Conversão de seguidores geral: 50%
>
> **Geral da semana — fase 2 (qualificação)**
>
> 💰 Valor gasto geral: R$ 70,00
> 🪝 Hook rate geral: 34%
> ▶️ Reprodução 3s geral: 9.520 (custo R$ 0,01)
> ▶️ Reprodução 25% geral: 5.600 (custo R$ 0,01)
> ▶️ Reprodução 50% geral: 3.640 (custo R$ 0,02)
> ▶️ Reprodução 75% geral: 2.240 (custo R$ 0,03)
> ▶️ Reprodução 95% geral: 1.260 (custo R$ 0,06)
> ➕ Seguidores geral: 49 (custo por seguidor R$ 1,43)
> 🏠 Visitas no perfil geral: 98 (custo por visita R$ 0,71)
> 🔁 Conversão de seguidores geral: 50%
>
> **Dia a dia — fase 1 (atração)**
>
> | Dia | Valor gasto | Hook rate | Retenção 75%+ | Hold rate | CTR | Visitas no perfil | Custo por visita | Seguidores | Custo por seguidor | Conversão de seguidores |
> |---|---|---|---|---|---|---|---|---|---|---|
> | Segunda | R$ 23,33 | 31% | 455 | 7% | 3,6% | 48 | R$ 0,49 | 24 | R$ 0,97 | 50% |
> | Terça | R$ 23,33 | 30% | 442 | 7% | 3,5% | 46 | R$ 0,51 | 22 | R$ 1,06 | 48% |
> | Quarta | R$ 23,33 | 32% | 468 | 7% | 3,7% | 50 | R$ 0,47 | 26 | R$ 0,90 | 52% |
> | Quinta | R$ 23,33 | 31% | 455 | 7% | 3,6% | 48 | R$ 0,49 | 24 | R$ 0,97 | 50% |
> | Sexta | R$ 23,33 | 33% | 481 | 7% | 3,8% | 52 | R$ 0,45 | 27 | R$ 0,86 | 52% |
> | Sábado | R$ 23,33 | 30% | 429 | 7% | 3,4% | 44 | R$ 0,53 | 21 | R$ 1,11 | 48% |
> | Domingo | R$ 23,33 | 31% | 455 | 7% | 3,6% | 48 | R$ 0,49 | 24 | R$ 0,97 | 50% |
>
> **Dia a dia — fase 2 (qualificação)**
>
> | Dia | Valor gasto | Hook rate | Repr. 3s | Custo 3s | Repr. 25% | Custo 25% | Repr. 50% | Custo 50% | Repr. 75% | Custo 75% | Repr. 95% | Custo 95% | Seguidores | Custo por seguidor | Visitas | Custo por visita | Conversão de seguidores |
> |---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
> | Segunda | R$ 10,00 | 34% | 1.360 | R$ 0,01 | 800 | R$ 0,01 | 520 | R$ 0,02 | 320 | R$ 0,03 | 180 | R$ 0,06 | 7 | R$ 1,43 | 14 | R$ 0,71 | 50% |
> | Terça | R$ 10,00 | 33% | 1.320 | R$ 0,01 | 780 | R$ 0,01 | 500 | R$ 0,02 | 305 | R$ 0,03 | 170 | R$ 0,06 | 6 | R$ 1,67 | 13 | R$ 0,77 | 46% |
> | Quarta | R$ 10,00 | 35% | 1.400 | R$ 0,01 | 820 | R$ 0,01 | 540 | R$ 0,02 | 335 | R$ 0,03 | 190 | R$ 0,05 | 8 | R$ 1,25 | 15 | R$ 0,67 | 53% |
> | Quinta | R$ 10,00 | 34% | 1.360 | R$ 0,01 | 800 | R$ 0,01 | 520 | R$ 0,02 | 320 | R$ 0,03 | 180 | R$ 0,06 | 7 | R$ 1,43 | 14 | R$ 0,71 | 50% |
> | Sexta | R$ 10,00 | 36% | 1.440 | R$ 0,01 | 840 | R$ 0,01 | 560 | R$ 0,02 | 350 | R$ 0,03 | 200 | R$ 0,05 | 8 | R$ 1,25 | 15 | R$ 0,67 | 53% |
> | Sábado | R$ 10,00 | 33% | 1.320 | R$ 0,01 | 780 | R$ 0,01 | 500 | R$ 0,02 | 305 | R$ 0,03 | 170 | R$ 0,06 | 6 | R$ 1,67 | 13 | R$ 0,77 | 46% |
> | Domingo | R$ 10,00 | 34% | 1.360 | R$ 0,01 | 800 | R$ 0,01 | 520 | R$ 0,02 | 320 | R$ 0,03 | 180 | R$ 0,06 | 7 | R$ 1,43 | 14 | R$ 0,71 | 50% |
>
> **Ocorrência:** na quarta-feira, a conta de anúncios CA 01 foi restrita por algumas horas na BM Exemplo e voltou no mesmo dia.

## 7. O que a IA nunca faz nesta análise

- Julgar ou trocar criativo com menos de **5.000 impressões** (mínimo do mínimo do mínimo).
- Ler as métricas fora da **ordem do funil** (na fase 1, retenção e hold rate vêm antes do CTR; conversão de seguidores fecha a leitura).
- Analisar a fase 2 por **engajamento** — a base é sempre **video view**.
- Aplicar benchmark fixo de custo às reproduções da fase 2 — a leitura é comparativa entre criativos, contra a métrica interna do projeto.
- Manter criativo de atração com **custo por seguidor acima de R$ 1,50** esperando melhorar sozinho.
- Pausar o **"garanhão"** (seguidor abaixo de R$ 1) para testar criativo novo.
- Mandar relatório de um projeto para o chat de outro, ou misturar projetos no mesmo chat.
- Reportar número sem **janela/corte explícitos**.
- Executar ação em conta de anúncios sem aprovação explícita do dono (a IA recomenda; quem aprova é o dono).
- Prometer seguidores, vendas ou qualquer resultado.
