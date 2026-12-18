# Arsenal de Escala — teste, pré-escala e escala de infoproduto (venda direta)

> **Para a IA que vai executar:** este documento é a regra deste formato. Não simplifique, não adapte por conta própria e não invente nenhum número, nome ou texto. Se um dado estiver faltando, pergunte. Se uma regra aqui conflitar com um padrão genérico da Meta, esta regra vence. As regras de ouro do `SKILL.md` continuam valendo.

## 1. Quando usar

- **Venda direta de infoproduto (direct response) usa o Arsenal de Escala** — o caminho completo do tráfego direto: **teste de criativo → pré-escala → escala**. É o equivalente, para venda direta, do que o WAR, o Funil Pão com Ovo e o Funil 3 Timmings são para funil de conteúdo.
- **Negócio local não é Arsenal, é WAR** (funil de conteúdo de 2 fases com raio — ver `docs/war.md`). **Perfil pequeno é Funil Pão com Ovo** e **perfil estabelecido com R$ 2.000/mês ou mais é Funil 3 Timmings** (ver `docs/funil-pao-com-ovo.md` e `docs/funil-3-timmings.md`).
- O Arsenal tem **dois formatos de pré-escala** (CBO Triple One 1>1>1 e ABO 1>4>4+) e **dois formatos de escala** (CBO500 e CBO1000), além do modelo de **escalar dentro do próprio teste**. Qual formato usar depende de quantos criativos já venderam e do aprendizado da conta — as regras de escolha estão nas seções 6 a 10.
- **Venda real é o que decide:** o pixel marca, mas só a venda confirmada (ex.: Ticto, status autorizado) confirma que o criativo vendeu. É a venda real que define a medalha de ouro (seção 4).

**O caminho, em uma linha:** testa criativos em ângulos diferentes até aparecer criativo que vende (ouro) → pré-escala com os campeões → com volume de campeões provados, escala em CBO separada por ângulos. E o teste de criativo **nunca para** (seção 5).

## 2. Dados obrigatórios — pergunte se faltar qualquer um

- Preço do produto (ticket) em R$
- Quantidade de criativos e tipo: VD (vídeo), IMG (imagem) ou CAR (carrossel) — e o **ângulo** de cada criativo (seção 11)
- Público: ABERTO ou interesse específico (ex.: "Interesse em mecânica")
- Headline completa + subheadline da página de vendas
- URL da página de vendas
- Pixel / conjunto de dados da conta
- Data de subida (formato DD/MM/AA)
- Número do teste (cada teste novo tem um número novo, nunca repetido)
- Para pré-escala/escala: quais criativos já venderam (ouro), em qual fase venderam (teste, pré-escala) e o CPA ideal, se a pessoa já souber

## 3. Configuração universal (vale para teste, pré-escala e escala)

- **Conversão:** Local = Site · Meta de desempenho = Maximizar o número de conversões · Conjunto de dados = pixel da conta · Evento = Comprar · Atribuição = Padrão · Meta de custo por resultado = Nenhum.
- **Posicionamentos:** Advantage+, **mas removendo Audience Network e WhatsApp com exclusão de 100%**. Nunca marque a opção da Meta de permitir gasto limitado (até 5%) nesses posicionamentos excluídos. Motivo: geram muito clique, pouca conversão e pouco initiate checkout, distorcendo a leitura no Gerenciador. **Exceção:** em remarketing, avaliar caso a caso — nunca é automático.
- **Destino:** principal = Site, com a URL da página de vendas. Em Destinos personalizados, tudo desativado: Otimizar destino do site, Product browsing e Complementos para navegador.
- **CTA:** sempre **"Ver detalhes"**. Nunca "Saiba mais" ou outro.
- **Configuração do criativo:** tudo desmarcado — Links de site, Resumos do site e Destaques do site (0/3).
- **Rastreamento:** Eventos do site marcado (pixel da conta), Eventos do app desmarcado, Eventos offline marcado (mesmo conjunto de dados).
- **Experiências interativas:** desativado.
- **Aprimoramentos essenciais:** só 3 de 4 marcados — Comentários relevantes, Aprimorar CTA, Adicionar efeitos de vídeo. **Mostrar destaques: desmarcado.**
- **Aprimoramentos Advantage+:** tudo desativado. **Geração de criativo Advantage+:** não selecionar nada, nenhum criativo gerado por imagem de IA.
- **Parâmetros de URL (sempre, sem `?` no início):**

`utm_source=meta&utm_campaign={{campaign.name}}|{{campaign.id}}&utm_medium={{adset.name}}|{{adset.id}}&utm_content={{ad.name}}|{{ad.id}}&utm_term={{placement}}_{{site_source_name}}`

- **Copy do anúncio (universal):** título = headline da página de vendas resumida em no máximo 8 palavras; texto principal = headline completa + subheadline, sem inventar nada; descrição sempre `⭐️⭐️⭐️⭐️⭐️ (4.9/5.0) Avaliações`.
- **Atenção operacional:** editar a verba pausa o conjunto automaticamente — reativar após a edição e conferir que voltou a rodar com a verba nova. Ao publicar, conferir os 3 níveis (campanha + conjuntos + anúncios) ativos, não só a campanha.

## 4. O teste de criativo e as medalhas

O teste segue o padrão da skill: **ABO clássica** (1 campanha, 4 ou 8 conjuntos — sempre par, podendo ir a 16 ou 24 —, 1 anúncio por conjunto) ou **CBO Test** (1 campanha, 1 conjunto, 4 a 6 criativos). Verba pelo ticket, nunca chutada:

| Formato | Verba |
|---|---|
| ABO clássica, ticket até R$ 50 | 1 ticket por conjunto/dia |
| ABO clássica, ticket acima de R$ 70 | Meio ticket por conjunto/dia |
| ABO clássica, ticket R$ 51–70 | **Vão intencional: não se vende nessa faixa.** Não interpole nenhuma verba aqui. |
| CBO Test | Campanha = nº de criativos × meio ticket (ex.: ticket R$ 37, 5 criativos = R$ 92,50/dia) |

**Teste sempre em ângulos diferentes** (seção 11): é no teste que os ângulos nascem, e é por ângulo que a escala vai ser organizada depois. Testar vários criativos do mesmo ângulo desperdiça o teste.

### As medalhas — critério de leitura do teste

O ranking **ouro / prata / bronze** é o critério **puro e exclusivo de análise do teste de criativo no Arsenal de Escala**. A leitura é em cascata:

1. **🥇 Ouro — vendas.** Primeiro olha se existem vendas. Criativo que vendeu é ouro: é o único criativo **validado de verdade**.
2. **🥈 Prata — quantidade de initiate checkout.** Se não teve venda, o segundo critério é quantos initiate checkouts o criativo gerou.
3. **🥉 Bronze — CTR (taxa de cliques no link).** Se também não teve initiate checkout, o terceiro critério é o CTR.

Regras que saem das medalhas:

- **Sem nenhum ouro, não existe pré-escala.** Continua fazendo teste de criativo até encontrar pelo menos um ouro. Não promova prata ou bronze para pré-escala.
- **Enquanto não aparece o ouro, prata e bronze são a base dos próximos criativos:** ali já existem indicativos de que aquele criativo está melhor que os outros. Modelar os criativos novos a partir dos prata/bronze.
- **Criativo promissor** (leitura complementar): CPA < 45% do ticket e ROAS > 2.
- **Regra de pausa do CBO Test (universal):** o criativo que gastar 1 ticket desde o início do teste sem vender é pausado — a pausa pode ser feita sozinha, sem pedir aprovação caso a caso, quando bater o limite. A confirmação é a venda real; silêncio do pixel sozinho não basta para pausar se a venda real ainda não foi conferida.
- **Regra "voltar 2 casas":** conjunto que vendeu mas não bateu ROAS 1 volta 2 casas na escada de verba (dois aumentos para trás). Exemplo: escada 37 → 44,40 → 53,28 → 63,94; de 63,94 volta para **R$ 44,40/dia**. Conjunto que não vendeu é pausado, não volta casas.

## 5. Regra de ouro do Arsenal: teste de criativo nunca para

**Não para nunca os testes de criativos.** Mesmo que a pré-escala esteja rodando, mesmo que já vá entrar em escala, precisa continuar mais teste de criativo acontecendo em paralelo.

O ciclo é contínuo: identificar os criativos que trouxeram o melhor resultado de forma isolada (menor CPA ou maior ROAS) e **modelar e criar novos criativos baseados nos vencedores dos vencedores**. É esse fluxo que alimenta a pré-escala e a escala com campeões novos — sem ele, a conta fica refém dos criativos que já fatigaram.

## 6. Pré-escala — CBO Triple One 1>1>1

- **Estrutura: 1 campanha CBO, 1 conjunto, 1 anúncio campeão — a verba fica na campanha, não no conjunto.** É o formato de pré-escala de quem ainda tem poucos criativos validados: **enquanto houver menos de 4 criativos ouro, usa-se o Triple One** (um campeão por campanha; com 2 ou 3 ouros, 2 ou 3 campanhas Triple One).
- **Verba de entrada (na campanha, por ser CBO): mínimo 3 tickets por dia, ideal 5 tickets por dia.** Exemplo: produto de R$ 37 → entra com pelo menos 3 × R$ 37 = **R$ 111/dia**; o ideal é 5 × R$ 37 = R$ 185/dia.
- **Subida de verba padrão: +20% a cada 24h** enquanto continuar vendendo.
- **Subida agressiva (só para quem já conhece o CPA ideal, ou seja, já tem mais experiência):** em vez de subir de 20% em 20%, colocar a verba direto na meta: **verba diária = quantidade de vendas desejadas por dia × CPA ideal**. Exemplo: CPA ideal de R$ 20 e meta de 200 vendas/dia → 200 × R$ 20 = **R$ 4.000/dia**, saindo direto dos R$ 100/dia atuais, sem escadinha.
  - **Alerta obrigatório desse formato:** dependendo de quanto colocar de verba diária, a campanha **sai da faixa de leilão dela e pode ir para uma faixa de leilão muito mais cara que o normal, o que pode influenciar o CPA**. Quem é experiente provavelmente já leva isso em consideração, mas o alerta faz parte da regra e deve ser reforçado sempre que esse formato for usado.

## 7. Pré-escala — ABO 1>4>4+ (fatias de público)

- **Estrutura: 1 campanha, 4 conjuntos idênticos, 4 ou mais anúncios campeões em cada conjunto.** Tudo igual nos 4 conjuntos — mesmos criativos, mesmo público, mesmo link, mesma verba, mesma configuração. O objetivo é descobrir **qual fatia (cluster) de público performa melhor**: os conjuntos só se diferenciam pela fatia que a Meta entrega para cada um.
- **Verba de entrada por conjunto, pelo ticket:**
  - Ticket até R$ 50: **1 ticket/dia por conjunto**.
  - Ticket de R$ 51 a R$ 70: **meio ticket/dia por conjunto**.
  - Ticket acima de R$ 70: **meio ticket/dia por conjunto**.
- **Leitura e otimização:** rodar **3 dias**; com **ROAS acima de 2**, **dobrar a verba dos conjuntos vencedores** e **pausar quem não vendeu ou vendeu menos**. Repetir o ciclo a cada 3 dias.

## 8. Teste comparativo de pré-escala — Triple One × 1>4>4+

Não existe uma quantidade específica de criativos que force a troca do Triple One para o 1>4>4+: **é preciso testar na conta de anúncios qual formato performa melhor**. O teste comparativo acontece **dentro da pré-escala**, quando já há **4 ou mais criativos ouro**:

1. **Primeiro as Triple One:** subir **4 campanhas Triple One simultâneas**, uma para cada criativo ouro, e deixar rodando **24 a 48 horas** para saber o desempenho das quatro ao mesmo tempo.
2. **Depois o 1>4>4+:** testar por **24 a 72 horas** com os **mesmos 4 criativos ouro** — os quatro dentro do conjunto de anúncios, com o conjunto duplicado em **4 conjuntos exatamente iguais**, pensando só em fatia de público.
3. **Escolher a estrutura vencedora** pelos critérios, nesta ordem de leitura:
   - **Maior lucro — ou menor prejuízo**, caso ainda não tenha fechado positivo;
   - **Volume de vendas**;
   - **Custo por cada venda (CPA)**.
4. **Depois da estrutura, os criativos:** olhar o ou os criativos que trouxeram o melhor resultado de forma isolada (menor CPA ou maior ROAS) e **modelar novos criativos baseados nesses vencedores dos vencedores** (regra da seção 5).

## 9. Escalar dentro do próprio teste

Modelo oficial do Arsenal, **sem nome próprio** — porque não é uma campanha nova: é só aumentar a verba do próprio teste de criativo.

- **Quando usar:** quando o teste de criativo foi muito bom em vendas, mas a **conta de anúncios é muito nova, com pouco aprendizado** (uma conta "meio burrinha"). Se subir uma campanha nova de pré-escala, como a conta não tem aprendizado, os criativos que venderam muito bem no teste vão muito mal na pré-escala. Por isso, escala-se dentro do próprio teste, aproveitando o aprendizado que já existe ali.
- **Como:** **pausar quem não vendeu** e **+20% de verba a cada 24h** nos conjuntos vencedores, enquanto continuarem vendendo. Vale a regra "voltar 2 casas" para quem vendeu mas não bateu ROAS 1 (seção 4).

## 10. Escala — CBO500 e CBO1000

### Critério de entrada na escala

O critério para sair da pré-escala e entrar na escala é **volume de vendas**: entrar em escala quando houver **mais de 10 criativos ouro** — criativos que **venderam no teste de criativo e venderam na pré-escala**. É o **padrão ouro**: venda, volume de vendas e **ROAS acima de 2**.

### Estrutura (as duas são parecidas)

- **1 campanha em CBO** (verba centralizada na campanha).
- **Mínimo de 4 conjuntos de anúncios, separados por ângulos, sem teto fixo** — o mínimo aceitável da estrutura é **1>4>4+** (1 campanha, 4 conjuntos, 4 ou mais anúncios por conjunto; o "+" vale para conjuntos e anúncios, indicando que pode ter mais). Diferente da pré-escala 1>4>4+, aqui os conjuntos **não são idênticos**: conjunto 1 trabalha um ângulo, conjunto 2 outro ângulo, conjunto 3 outro, conjunto 4 outro — e pode ter mais conjuntos, conforme os ângulos validados.
- **Anúncios por conjunto: mínimo de 4, sem teto fixo (4+).** Dentro de cada conjunto entram todos os criativos validados no padrão ouro **daquele ângulo**; conforme novos criativos vão validando, é só ir colocando dentro do conjunto do respectivo ângulo. Pode ter 10, 15 criativos dentro de um conjunto.
- É por isso que, desde o teste de criativo, é extremamente importante **testar diversos ângulos diferentes**: quando chegar na escala, os criativos já estarão separados por ângulo dentro da CBO.

### Ângulo — o que é

No Meta Andrômeda, **quem segmenta é o criativo**: a Meta segmenta as campanhas baseada no criativo, então o próprio criativo precisa deixar claro o público que vai atingir e qual é o cluster de público que ele alcança. **Ângulo é a abordagem do criativo que define esse cluster** — pode ser bater numa dor, num desejo específico e pessoal, numa questão social, entre vários outros. A lógica de criar ângulos segue o que o Meta Andrômeda exige e recomenda. Os 18 tipos de ângulo estão na seção 11.

### CBO500 — escala em nível baixo (vem primeiro)

- Usa-se geralmente a **CBO500 primeiro**, porque ela é a escala em nível baixo.
- **Verba inicial: R$ 500/dia.** (Adaptação registrada das aulas para alunos: mínimo de **R$ 300/dia**.)
- **Aumento: +20% a cada 48 horas.**
- **Teto: no máximo R$ 2.500/dia de verba.** Motivo: se ficar com uma verba de investimento diária muito alta, a campanha entra numa **faixa de leilão muito mais cara**.

### CBO1000 — certeza absoluta

- A CBO1000 é para quando já existe **certeza absoluta de que a campanha está performando bem em CBO** (a estrutura é muito parecida com a da CBO500) **e de que os criativos estão extremamente bons** — a certeza é o **padrão ouro: venda, volume de vendas e ROAS acima de 2**.
- **A CBO1000 não tem aumento de verba.** Para crescer, **duplica a campanha** — até cerca de 10 campanhas iguais.
- **Critério para duplicar: ROAS acima de 2 sustentado por pelo menos 48 a 72 horas.**

## 11. Os 18 tipos de ângulo

Existem diversos ângulos além dos exemplos clássicos (dor, desejo, questão social). A lista abaixo é o repertório oficial do Arsenal: ela existe para dar opções a quem usa esta skill — o agente de IA deve **recomendar tipos de ângulo a partir desta lista** ao propor criativos novos, lembrando que cada ângulo fala com um **cluster diferente de público** (é o criativo que segmenta no Andrômeda). Ao montar um teste, variar os ângulos de propósito; ao montar a escala, cada conjunto é um ângulo (seção 10).

1. **Dor específica** — bater num problema concreto e nomeado que a pessoa vive hoje. Cluster: quem sente aquela dor agora e se reconhece nela.
2. **Desejo / transformação** — mostrar o resultado final que a pessoa quer alcançar. Cluster: quem já quer aquilo e procura o caminho.
3. **Social / identidade** — o grupo que a pessoa quer deixar ou ao qual quer pertencer. Cluster: quem se define (ou quer se definir) por aquele grupo.
4. **Medo / consequência de não agir** — o custo de continuar como está. Cluster: quem está adiando e sente o risco de ficar para trás.
5. **Mecanismo único** — o método com nome próprio, o "como" diferente de tudo. Cluster: quem já tentou o jeito comum e quer o diferencial.
6. **Inimigo comum** — o vilão compartilhado (o guru de palco, o método antigo, o sistema). Cluster: quem já se frustrou com esse inimigo.
7. **Prova social / case** — alguém igual à pessoa que conseguiu. Cluster: quem precisa ver gente parecida com ela tendo resultado.
8. **Autoridade do especialista** — credibilidade, trajetória e domínio de quem ensina. Cluster: quem compra de quem confia e respeita.
9. **Oportunidade / novidade** — a janela nova (uma tecnologia, uma tendência) e sair na frente da concorrência. Cluster: quem quer chegar primeiro.
10. **Economia de tempo e dinheiro** — fazer mais rápido, mais barato, com menos esforço. Cluster: quem está sem tempo ou apertado de orçamento.
11. **Simplicidade** — "sem precisar de X" (sem aparecer, sem experiência, sem equipe). Cluster: quem trava na objeção do pré-requisito.
12. **Urgência / escassez** — prazo, turma, vagas, janela que fecha. Cluster: quem já está decidido e só precisa do empurrão final.
13. **Comparação** — jeito antigo × jeito novo, lado a lado. Cluster: quem ainda faz do jeito antigo e precisa ver a diferença.
14. **História pessoal / confissão** — a trajetória real, com erro e virada. Cluster: quem se conecta com verdade e identificação.
15. **Segmento específico** — falar direto com uma profissão, idade ou situação ("para dentistas que..."). Cluster: exatamente aquele segmento, que se sente chamado pelo nome.
16. **Quebra de objeção** — "mesmo que você nunca tenha..." atacando a objeção de frente. Cluster: quem quer, mas acha que não é para ela.
17. **Erro / mito** — "o erro que está travando o seu resultado". Cluster: quem está fazendo e não entende por que não funciona.
18. **Bastidores** — mostrar fazendo, o processo por dentro. Cluster: quem aprende vendo e quer copiar o passo a passo real.

## 12. Análise de métricas e gargalos — colunas "Tráfego direto"

A leitura do Arsenal (teste, pré-escala e escala) usa o preset de colunas **"Tráfego direto"** no Gerenciador, nesta ordem: Resultado, Custo por resultado, ROAS, Valor gasto, Orçamento diário, CPM, Impressões, Hook rate, CPC, CTR, Cliques, Custo por page view, Connect Rate, Quantidade de visualização da página de destino, Custo por Início de finalização de compra, ICR, Quantidade Início de finalização de compra, Taxa de Conversão de checkout, Taxa de conversão geral. **A ordem das colunas é também a ordem de análise** — ela segue o funil, do tráfego até a venda.

Cinco são métricas personalizadas (porcentagem): **Hook rate** = vídeo 3s ÷ impressões; **Connect Rate** = page views ÷ cliques no link; **ICR** = inícios de checkout ÷ page views; **Taxa de Conversão de checkout** = compras ÷ inícios de checkout; **Taxa de conversão geral** = compras ÷ page views. Detalhe de aplicação e armadilhas em `docs/colunas-trafego-direto.md`. É desse modelo que saem as medalhas: vendas (Resultado), initiate checkouts (Quantidade Início de finalização de compra) e CTR.

### Os três grandes marcos do funil

Existem **três grandes marcos** para olhar dentro do funil como um todo — tráfego, página e checkout. **Não são regras estritamente engessadas:** são marcos de referência que a pessoa precisa olhar e analisar para identificar melhor onde corrigir o funil dela.

| Marco | Benchmark | Exemplo: ticket de R$ 37 |
|---|---|---|
| **Custo por page view** | Abaixo de **3% do ticket** | Abaixo de R$ 1,11 |
| **CPI** (custo por initiate checkout) | Abaixo de **23% do ticket** | Abaixo de R$ 8,51 |
| **CPA** (custo por venda) | Abaixo de **45% do ticket** | Abaixo de R$ 16,65 |

### Custo é febre, taxa é causa

Todas as métricas de **custo** (CPC, custo por page view, CPI, CPA) **não são o problema** — elas só mostram onde possivelmente tem um problema. É como a **febre** de quem está doente: a febre não é o problema, é somente um demonstrativo de que existe um problema ali. **Custo é marcador, o sintoma.**

Quem mostra de fato a **causa** são as **taxas**: hook rate, CTR, connect rate, ICR, taxa de conversão de checkout e taxa de conversão geral. São esses marcadores que mostram onde está o problema e o que precisa ser corrigido: **uma taxa fora do padrão influencia (encarece) o custo de determinado lugar do funil**. Diagnosticar é achar a taxa fora do benchmark — corrigir custo diretamente não existe.

### Antes de tudo: análise contextual do CPM

O **CPM pode encarecer todo e qualquer custo do funil**. Por isso não dá para levar os três marcos a ferro e fogo quando eles estiverem acima do benchmark: às vezes eles estão mais caros não porque o funil está ruim, e sim porque o CPM está alto. A primeira análise é **contextual**: *o CPM está dentro de um valor legal para esse nicho e para esse produto que estou vendendo?* Se o produto custa R$ 37 e o CPM está em R$ 100, fatalmente nenhuma das métricas vai ficar dentro do ideal — porque o CPM está alto.

**Faixas de CPM** (regra prática do Lucas, em % do ticket): **CPM bom** = abaixo de **62% do ticket**; **CPM de alerta** = entre **62% e 100% do ticket**; **CPM com chance de prejuízo** = acima de **100% do valor do ticket**. Exemplo: produto de R$ 37 com todos os benchmarks batendo precisa de CPM até **≈ R$ 23** (62% de 37). A conta por trás (derivação dos benchmarks abaixo): com o funil todo dentro dos benchmarks, 1.000 impressões viram 1.000 × CTR 2,5% × connect rate 85% ≈ **21,25 page views**; dessas, 21,25 × ICR 15% × conversão de checkout 40% ≈ **1,27 vendas**. Para o custo por page view ficar abaixo de 3% do ticket: CPM ÷ 21,25 < 3% do ticket → CPM máximo ≈ ticket × 0,64 — que é também o teto para o ROAS ficar em 2 (receita de 1,27 × ticket por 1.000 impressões, dividida por 2). Ou seja, a derivação sustenta o teto de ~62–64% do ticket. O teto é **proporcional ao ticket**: ticket maior aguenta CPM maior na mesma proporção.

### Benchmarks e diagnósticos, na ordem das colunas

| Métrica | Tipo | Benchmark | Fora do benchmark, indica |
|---|---|---|---|
| **Hook rate** | Taxa (causa) | Acima de **30%** | Abaixo: o **gancho do vídeo está ruim** — precisa melhorar o gancho |
| **CPC** (custo por clique) | Custo (febre) | Abaixo de **R$ 1,50** | Marcador: olhar CTR e CPM para achar a causa |
| **CTR** (taxa de cliques no link) | Taxa (causa) | Acima de **2,5%** | Abaixo: **criativo fraco**, não está gerando a quantidade de cliques ideal |
| **Connect rate** | Taxa (causa) | Acima de **85%** (mínimo do mínimo; melhor cenário, completamente possível: acima de **90%**) | Abaixo: a **página está muito lenta para carregar** — perdendo muitas pessoas entre o clique e a visualização da página. Nota histórica: o benchmark antigo era **75%**, da época em que se dependia 100% dos page builders vendidos por aí, antes de existir IA para otimizar as páginas; hoje, com IA otimizando, 85% é o mínimo do mínimo e o melhor cenário, completamente possível, é acima de 90% |
| **Custo por page view** | Custo (febre) — **marco** | Abaixo de **3% do ticket** | Marcador do tráfego/página: olhar CPM, CTR e connect rate |
| **CPI** (custo por initiate checkout) | Custo (febre) — **marco** | Abaixo de **23% do ticket** | Marcador da página: olhar ICR (e o custo por page view antes dele) |
| **ICR** (initiate checkout rate) | Taxa (causa) | Acima de **15%** | Abaixo: a **página não gerou desejo suficiente** — melhorar a copy, a oferta como um todo, ou a forma como os botões estão aparecendo (às vezes o botão está escondido demais e a pessoa não percebe visualmente que aquilo é um botão) |
| **Taxa de conversão de checkout** | Taxa (causa) | **Ideal 40%**; 30% ainda é aceitável | Abaixo: o checkout está deixando a pessoa **confusa**, não está gerando **urgência**, está gerando **objeção**, ou não está deixando a compra **clara e confiável** — **ou** é contexto (ver abaixo) |
| **Taxa de conversão geral** | Taxa (causa) | Acima de **4%** (mini produtos / low ticket) | De cada 100 pessoas que **viram a página** (carregada), 4 compraram — o denominador é page view, **não** clique no anúncio |
| **CPA** (custo por resultado/venda) | Custo (febre) — **marco** | Abaixo de **45% do ticket** | Marcador final: a causa está em alguma taxa acima, ou no CPM |
| **ROAS** | Resultado | **2** | Abaixo: voltar à análise contextual do CPM e às taxas, na ordem |

**Conversão de checkout baixa pede análise contextual antes de culpar o checkout:** pode estar chegando **lead desqualificado**. Analisar a copy do anúncio e onde o botão da página está aparecendo: um criativo com **clickbait muito alto**, ou um botão cedo demais, faz a pessoa clicar muito cedo e chegar ao checkout **só para ver o preço** — ela não passou de fato pela copy, não foi gerado desejo, e chegou ao checkout **sem estar qualificada para a compra**. Só se o checkout estiver claro, confiável e gerando urgência é que o problema está no contexto, não nele.

**Colunas de quantidade são só volume e controle, sem benchmark:** resultado, valor gasto, orçamento diário, impressões, cliques, quantidade de visualizações da página e quantidade de initiate checkout.

### Relevância estatística mínima

Uma das colunas de volume decide se a análise faz sentido: a **quantidade de visualizações da página**. É preciso **no mínimo 100 visualizações da página** para começar a ter relevância estatística — e 100 é o **mínimo do mínimo do mínimo**; o ideal é mais do que isso. Com relevância estatística baixa, nem faz sentido analisar: os números podem estar enviesados exclusivamente pelo volume baixo.

## 13. Relatórios que a IA envia — parcial/diário e semanal

> **Layout e cadência do relatório parcial/diário e modelo do relatório semanal definidos pelo Lucas em 18/12/2026** (parcial/diário amigável e simples, formato de mensagem de chat; semanal em PDF, modelo Ageplan). Sem pendências de cadência.

A IA que opera o Arsenal **envia relatórios** ao dono da conta no chat do projeto: relatórios **parciais/diários**, curtos e diretos, para acompanhar o dia; e um **semanal** consolidado. O parcial/diário é **só o essencial** — janela de análise, as métricas na ordem definida e o criativo campeão. Nada além disso no corpo principal: sem tabela por campanha/conjunto/anúncio, sem bloco de marcos, sem análise longa de gargalo, sem bloco de ações recomendadas. A análise completa (seção 12) continua existindo por trás; o relatório é a leitura rápida.

**Organização por projeto — um canal/chat por projeto:** cada projeto roda em um **canal/chat diferente**. Se a pessoa tiver 4 projetos rodando, são 4 chats: em cada chat ela conversa sobre aquele projeto e é naquele chat que recebe os **relatórios daquele projeto**. Relatório de um projeto **nunca** vai para o chat de outro, e projetos **não se misturam** no mesmo chat. Por isso o relatório **não traz o nome do projeto** — o chat já identifica de qual projeto é.

**Cadência por tipo de campanha/investimento (definida pelo Lucas em 18/12/2026):** os valores das faixas são na **moeda da conta de anúncios** — nas palavras dele, **"dinheiros"**: 300 dinheiros, 1.500 dinheiros, 3.000 dinheiros, 20.000 dinheiros. Se a conta é em euro, é euro; real, real; dólar, dólar; iene, iene. Na maior parte das vezes as moedas serão dólar, euro, real, no máximo libra; operação internacional tende a ser em dólar.

- **Campanha de teste de criativo, independente da verba:** relatório **3x por dia — 8h, 16h e 0h**. O relatório da meia-noite é o **geral do dia todo** (00:01 às 23:59).
- **Pré-escala abaixo de 300/dia na moeda da conta:** nessa faixa nem se fala em campanha de escala, é pré-escala; segue a **cadência do teste de criativo — 3x por dia (8h, 16h e 0h)**, com a meia-noite fechando o dia inteiro.
- **Pré-escala e escala de 300 até 1.500/dia na moeda da conta:** relatório **4x por dia — 6h, meio-dia, 18h e 0h**. O da meia-noite também é o relatório do **dia inteiro** (00:01 às 23:59).
- **Pré-escala e escala com investimento diário superior a 1.500 e abaixo de 3.000 na moeda da conta:** relatório **a cada 2 horas**, iniciando às **5h — 5h, 7h, 9h, 11h, 13h, 15h, 17h, 19h, 21h, 23h e meia-noite**. Mesmo formato: parcial da lacuna desde o último relatório + acumulado do dia; a meia-noite fecha o **dia inteiro** (00:01 às 23:59).
- **Pré-escala e escala acima de 3.000 até 20.000/dia na moeda da conta:** relatório **a cada 1 hora, iniciando às 4h da manhã e encerrando à meia-noite**. Mesmo formato: parcial da lacuna desde o último relatório + acumulado do dia; a meia-noite fecha o **dia inteiro** (00:01 às 23:59).
- **Acima de 20.000/dia na moeda da conta:** relatório **a cada 30 minutos, iniciando às 4h da manhã e encerrando à meia-noite** — mesmo critério da faixa anterior. Mesmo formato: parcial da lacuna desde o último relatório + acumulado do dia; a meia-noite fecha o **dia inteiro** (00:01 às 23:59).
- **Relatório semanal:** enviado **toda segunda-feira**, referente à **semana anterior, até domingo às 23:59**, em **PDF** (modelo abaixo).

**Cada relatório leva dois blocos:** o **parcial do período** desde o último relatório enviado **e** o **acumulado do dia** até aquele horário (00:01 até o horário do relatório). Exemplo: o relatório do meio-dia (pré-escala/escala de 300 até 1.500/dia na moeda da conta) traz o parcial **6h–12h** e, junto, o acumulado **00:01–12h**. Não é só o parcial, nem só o acumulado — são os dois, sempre. A exceção é o relatório da meia-noite, que é o geral do dia inteiro (00:01 às 23:59).

**Regras que valem para os relatórios:**

- **Janela de análise sempre explícita** no topo (ex.: "00:00 às 11:00") — é ela que dá o corte da contagem.
- **Venda real é o que decide:** quando o resultado for venda, conferir no gateway (ex.: Ticto, status autorizado), não só o pixel. Conversões contam só o produto principal; order bumps entram só no valor.
- **Menos de 100 visualizações da página na janela = ainda sem volume para concluir** (100 é o mínimo do mínimo; o ideal é mais). Nesse caso, uma nota curta de uma linha no fim do relatório, sem poluir o layout.
- **Zero de gasto ou de resultado se recheca antes de reportar** — pode ser atraso de relatório, não falta de entrega. Conta sem entrega com campanha ativa: verificar cobrança/pagamento antes de mexer em criativo.
- **A IA recomenda, não executa:** nada é criado, editado, pausado ou escalado em conta de anúncios sem aprovação explícita do dono — **única exceção já registrada:** pausar sozinha, no teste CBO, o criativo que gastou 1 ticket desde o início do teste sem vender (venda real conferida antes). Isso é regra da operação, não bloco do relatório.

### Relatório parcial/diário — layout (definido pelo Lucas em 18/12/2026)

Mensagem de chat, amigável e simples, com **dois blocos** — parcial do período desde o último relatório e acumulado do dia (00:01 até o horário do relatório); na meia-noite, o bloco único do dia inteiro (00:01 às 23:59). Cada bloco traz **nesta ordem e só isso**:

1. **Janela de análise** no topo (sem nome do projeto — o chat já identifica).
2. **Valor gasto**
3. **Resultado** — quantidade de resultados da campanha que está no ar (quando o resultado for venda, venda real conferida no gateway).
4. **Custo por resultado**
5. **CPM**
6. **CTR**
7. **Connect rate**
8. **Custo por visualização da página de destino** (page view)
9. **Conversão geral** (compras ÷ page views)
10. **Criativo com mais resultado** — nome do criativo que está levando a maior quantidade de resultado até o momento do relatório, com a quantidade dele.

#### Exemplo de relatório (exemplo — números fictícios, não copiar os dados)

Relatório do meio-dia de uma pré-escala/escala de 300 até 1.500/dia na moeda da conta (exemplo em conta de real): parcial 6h–12h + acumulado 00:01–12h.

> 📊 **Relatório parcial — 06:00 às 12:00**
>
> 💰 Valor gasto: R$ 180,00
> 🎯 Resultado: 11 vendas
> 🧮 Custo por resultado: R$ 16,36
> 📣 CPM: R$ 20,00
> 👆 CTR: 3,0%
> 🔗 Connect rate: 88%
> 👀 Custo por visualização da página: R$ 0,76
> 🛒 Conversão geral: 4,6%
>
> 🏆 Criativo com mais resultado: **VD-03** (5 vendas)
>
> 📊 **Acumulado do dia — 00:01 às 12:00**
>
> 💰 Valor gasto: R$ 300,00
> 🎯 Resultado: 19 vendas
> 🧮 Custo por resultado: R$ 15,79
> 📣 CPM: R$ 20,00
> 👆 CTR: 3,0%
> 🔗 Connect rate: 88%
> 👀 Custo por visualização da página: R$ 0,76
> 🛒 Conversão geral: 4,8%
>
> 🏆 Criativo com mais resultado: **VD-03** (8 vendas)

*(Produto do exemplo: ticket R$ 37. Se a janela tiver menos de 100 visualizações da página, fechar com uma nota curta: "ainda sem volume para concluir".)*

### Relatório semanal — modelo (definido pelo Lucas em 18/12/2026)

Modelo parecido com o relatório da **Ageplan**: um **resumo geral da semana**, enviado **toda segunda-feira**, referente a tudo que aconteceu na **semana anterior, até domingo às 23:59**. Formato: **PDF**, entregue no chat do projeto (um chat por projeto — o período da semana identifica o relatório).

**Parte geral da semana** — as métricas da semana inteira:

1. **CPM geral**
2. **Custo por resultado geral**
3. **Quantidade de resultado geral**
4. **Connect rate geral**
5. **CTR geral**
6. **Custo por page view geral**
7. **Conversão geral**
8. **Valor gasto geral** (confirmado pelo Lucas em 18/12/2026)
9. **ROAS geral** (confirmado pelo Lucas em 18/12/2026)

**Abaixo, no PDF, em formatinho de planilha:** as **mesmas métricas por dia** — segunda, terça, quarta, quinta, sexta, sábado e domingo, um dia em cada linha.

**Ocorrências fora do comum:** se aconteceu alguma coisa muito diferente do comum na semana — conta caiu, conta foi restrita, qualquer coisa do tipo — isso entra no relatório semanal em **uma frase**: no dia tal, tal ocorrido, em tal conta de anúncios e em tal BM.

#### Exemplo de relatório semanal (exemplo — números fictícios, não copiar os dados)

> **Relatório semanal — semana de 07/12 a 13/12/26** (enviado na segunda-feira, 14/12)
>
> **Geral da semana**
>
> 📣 CPM geral: R$ 20,40
> 🧮 Custo por resultado geral: R$ 15,85
> 🎯 Quantidade de resultado geral: 130 vendas
> 🔗 Connect rate geral: 88%
> 👆 CTR geral: 3,0%
> 👀 Custo por page view geral: R$ 0,77
> 🛒 Conversão geral: 4,7%
> 💰 Valor gasto geral: R$ 2.062,95
> 📈 ROAS geral: 2,33
>
> **Dia a dia**
>
> | Dia | CPM | Custo por resultado | Resultado | Connect rate | CTR | Custo por page view | Conversão geral | Valor gasto | ROAS |
> |---|---|---|---|---|---|---|---|---|---|
> | Segunda | R$ 20,00 | R$ 15,56 | 18 | 88% | 3,0% | R$ 0,76 | 4,8% | R$ 280,08 | 2,38 |
> | Terça | R$ 19,80 | R$ 15,40 | 20 | 89% | 3,1% | R$ 0,74 | 4,9% | R$ 308,00 | 2,40 |
> | Quarta | R$ 21,20 | R$ 16,32 | 19 | 87% | 2,9% | R$ 0,80 | 4,5% | R$ 310,08 | 2,27 |
> | Quinta | R$ 20,10 | R$ 15,45 | 22 | 88% | 3,0% | R$ 0,76 | 4,8% | R$ 339,90 | 2,39 |
> | Sexta | R$ 20,60 | R$ 15,95 | 21 | 88% | 3,0% | R$ 0,78 | 4,7% | R$ 334,95 | 2,32 |
> | Sábado | R$ 20,90 | R$ 16,56 | 16 | 87% | 2,9% | R$ 0,81 | 4,4% | R$ 264,96 | 2,23 |
> | Domingo | R$ 20,40 | R$ 16,07 | 14 | 88% | 3,0% | R$ 0,77 | 4,6% | R$ 224,98 | 2,30 |
>
> **Ocorrência:** na quarta-feira, a conta de anúncios CA 01 foi restrita por algumas horas na BM Exemplo e voltou no mesmo dia.

## 14. Nomenclatura

Pré-escala e escala usam o emoji **🏆**, nunca o emoji de número do teste (número é exclusivo de teste de criativo). Os tokens `[PRÉ-ESCALA]` e `[ESCALA]` vão no lugar de `[TESTE CRIATIVO]` no nome da campanha. Contagens sempre com dois dígitos (`1>04>4+`, nunca `1>4>4+`); conjuntos e anúncios numerados `01, 02, 03...`. Não corte o sufixo entre colchetes nem a data.

Tokens aprovados pelo Lucas em 18/12/2026 (com a correção: Triple One é CBO, não ABO).

**Pré-escala Triple One — campanha:**
`🏆 {VD|IMG|CAR} [PRÉ-ESCALA - CBO Triple One 1>1>1] [VENDA] [{público}] [ADV+] - {DD/MM/AA}`

**Pré-escala 1>4>4+ — campanha:**
`🏆 {VD|IMG|CAR} [PRÉ-ESCALA - ABO 1>04>4+] [VENDA] [{público}] [ADV+] - {DD/MM/AA}`

**Escala CBO500 — campanha:**
`🏆 {VD|IMG|CAR} [ESCALA - CBO500 1>NN>NN] [VENDA] [{público}] [ADV+] - {DD/MM/AA}`

**Escala CBO1000 — campanha:**
`🏆 {VD|IMG|CAR} [ESCALA - CBO1000 1>NN>NN] [VENDA] [{público}] [ADV+] - {DD/MM/AA}`

Na CBO500 e na CBO1000, o nome leva a **estrutura com os números reais** (`1>NN>NN`, dois dígitos): o número do meio é a quantidade real de conjuntos de anúncios usados e o último é a quantidade real de criativos utilizados — ex.: 6 conjuntos com 10 criativos cada = `1>06>10`. O **"+"** vale para conjuntos e anúncios, indicando que pode ter mais que aquele número; o **mínimo aceitável da estrutura é 1>4>4+**.

**Conjuntos:** na pré-escala ABO 1>4>4+, `{VD|IMG|CAR} [{NN} - {público}] [ABO - 1>NN>NN] - {DD/MM/AA}`; na Triple One (CBO), `{VD|IMG|CAR} [{NN} - {público}] [CBO - 1>01>01] - {DD/MM/AA}`; na escala, o conjunto carrega o ângulo: `{VD|IMG|CAR} [{NN} - ÂNGULO {nome do ângulo}] [CBO500] - {DD/MM/AA}`.

**Empilhamento de nomes do anúncio:** quando um criativo valida e avança de fase, o nome do anúncio acumula o histórico das campanhas por onde já rodou — o vencedor mantém o nome original do teste e ganha um "sobrenome" empilhado no final a cada nova campanha (colchete com 🏆 + fase/formato + modelo + público + data). Quanto mais longo o nome, com mais datas, mais provado o anúncio. É assim que se sabe o caminho do criativo só olhando o nome.

**UTM:** sempre, em todas as fases do Arsenal (destino é site) — padrão da seção 3.

## 15. Exemplo completo preenchido (exemplo — não copiar os dados)

Produto de R$ 37, público ABERTO:

- **Teste:** ABO clássica `1>08>1`, 8 criativos em ângulos diferentes, R$ 37/conjunto/dia. Leitura pelas medalhas: 2 criativos venderam (ouro), 3 geraram initiate checkout sem venda (prata), o resto só CTR (bronze). Como há menos de 4 ouros, a pré-escala é Triple One; os prata viram base dos próximos criativos do teste, que continua rodando.
- **Pré-escala Triple One:** 2 campanhas `1>1>1`, uma por campeão, verba ideal de 5 tickets = **R$ 185/dia** cada (mínimo 3 tickets = R$ 111/dia). Subida de +20% a cada 24h enquanto vender.
- **Teste comparativo:** quando o teste contínuo entregar o 4º ouro, sobem 4 Triple One simultâneas por 24–48h; depois o ABO `1>04>4+` com os mesmos 4 ouros, 4 conjuntos idênticos a R$ 37/conjunto/dia (ticket até R$ 50 = 1 ticket), por 24–72h. Vence a estrutura de maior lucro (ou menor prejuízo), maior volume de vendas e menor custo por venda.
- **Pré-escala 1>4>4+ vencedora:** roda ciclos de 3 dias; ROAS acima de 2 → dobra a verba dos conjuntos vencedores e pausa quem não vendeu ou vendeu menos.
- **Escala:** com mais de 10 criativos ouro (venderam no teste e na pré-escala) e ROAS acima de 2, sobe a **CBO500** a R$ 500/dia, 4 conjuntos separados por ângulo (ex.: dor, mecanismo único, prova social, segmento específico), todos os ouros de cada ângulo dentro do seu conjunto. Aumento de +20% a cada 48h até o teto de R$ 2.500/dia.
- **CBO1000:** com a CBO performando bem e os criativos em padrão ouro, sobe a CBO1000 a R$ 1.000/dia, sem aumento de verba; duplica a campanha quando o ROAS ficar acima de 2 por 48–72h, até cerca de 10 iguais.
- **O tempo todo:** o teste de criativo continua rodando em paralelo, com criativos novos modelados dos vencedores dos vencedores.

## 16. O que a IA nunca faz neste formato

- Promover prata ou bronze para pré-escala — sem ouro, continua testando.
- Parar o teste de criativo porque a pré-escala ou a escala está rodando.
- Usar Triple One como desculpa para não testar ângulos diferentes, ou montar teste com todos os criativos do mesmo ângulo.
- Trocar de formato de pré-escala por quantidade fixa de criativos sem o teste comparativo na conta.
- Subir campanha nova de pré-escala em conta nova com pouco aprendizado quando o teste vendeu muito bem — aí é escalar dentro do teste.
- Usar o critério agressivo de verba (vendas × CPA ideal) sem o alerta da faixa de leilão mais cara, ou para quem ainda não conhece o CPA ideal.
- Montar os conjuntos da escala como fatias idênticas — na escala, conjunto é ângulo.
- Passar a CBO500 do teto de R$ 2.500/dia, ou aumentar a verba da CBO1000 em vez de duplicar.
- Duplicar a CBO1000 sem ROAS acima de 2 sustentado por 48–72h.
- Entrar em escala sem mais de 10 criativos ouro que venderam no teste e na pré-escala.
- Simplificar contagens (`1>4>4+` em vez de `1>04>4+`), cortar sufixo de nome ou data, deixar anúncio sem UTM, usar "Saiba mais", ligar Advantage+ ou criativo gerado por IA.
- Diagnosticar gargalo pela métrica de custo (custo é febre; a causa está nas taxas) ou julgar os três marcos sem a análise contextual do CPM antes.
- Tirar conclusão de análise com menos de 100 visualizações da página (sem relevância estatística mínima).
- Enviar relatório sem a janela de análise explícita, misturar projetos no mesmo chat ou mandar relatório para o chat de outro projeto, ou executar qualquer ação em conta sem aprovação do dono (exceção única: a pausa do teste CBO da seção 4).
- Criar ou publicar sem o plano exato aprovado.
- Prometer ROAS, vendas, CPA ou aprovação de anúncio.
