[English](discussion-log.md) | Português (Portugal)

# Registo de discussão das normas

Criação: 2026-11-30.
Estado: Aberto — registo de trabalho, não normativo.
Âmbito: Game Development Standards; discussão iniciada em 2026-11-30.
Base: v1.0.0; base de development dd635f2a5ff21a0f7af534eeaff3fe46dbdc68d7.

## Objetivo

Registar questões, ideias, alternativas, esclarecimentos, decisões, evidências de aprovação, propostas rejeitadas ou adiadas e trabalho pendente relevantes desta discussão. Preservar o significado, a fundamentação, o âmbito e o histórico nos dois idiomas.

Este registo não substitui as [normas oficiais](../standards/README.pt-PT.md) nem a [política de decisões](README.pt-PT.md). Aplicar DOC-005, DOC-006, DOC-010, DOC-011, DOC-012, CHK-008 e CHK-014 conforme aplicável. As regras já aprovadas permanecem em vigor. Referenciar identificadores existentes em vez de duplicar definições oficiais.

## Procedimento de registo

- Atualizar as duas versões linguísticas em conjunto à medida que a discussão relevante evolui.
- Utilizar entradas datadas com identificador estável comum, tema, estado, contexto, proposta ou decisão, fundamentação, âmbito, referências, evidência de aprovação e próximo passo, conforme aplicável.
- Distinguir propostas, assuntos em discussão, pendentes de aprovação, decisões aprovadas, rejeitadas, adiadas e substituídas. Não presumir aprovação.
- Preservar alternativas rejeitadas e o histórico de decisões substituídas quando relevante.
- Registar imediatamente alterações normativas aprovadas na respetiva fonte oficial, com rastreabilidade e autorização; este registo, por si só, não altera as normas.
- Separar os estados de implementação e validação da aprovação. Registar evidências e limitações reais.
- Trabalhar fora da main; utilizar PRs revistas e autorização explícita para integração na main e autorização separada para publicação.

## Entradas

### LOG-20261130-001 — Registo bilingue da discussão

- Data: 2026-11-30
- Estado: Aprovado (apenas pedido de documentação).
- Decisão: Criar um registo de trabalho em inglês e português de Portugal para os conteúdos relevantes discutidos a partir deste momento, respeitando as normas existentes.
- Evidência: Pedido do proprietário do repositório na conversa de 2026-11-30.
- Fundamentação: Manter a continuidade e evitar perder discussões ou decisões.
- Âmbito: Documentação desta discussão; esta entrada não aprova qualquer nova norma ou implementação de jogo.
- Referências: DOC-001, DOC-012, DOC-013, CHK-008, CHK-014.
- Próximo passo: Registar o primeiro tema substantivo quando for apresentado.

### LOG-20261130-002 — Exploração de um jogo original

- Data: 2026-11-30
- Estado: Em discussão; nenhum design de jogo aprovado.
- Objetivo do utilizador: Discutir um jogo verdadeiramente único que ainda não exista. Explorar independentemente dos projetos existentes; género, motor, plataforma e âmbito de produção ainda não escolhidos.
- Abordagem de design proposta: Procurar originalidade na interação fundamental do jogador, em vez da quantidade de conteúdo, combinação de géneros ou dependência de IA. Não é possível garantir novidade absoluta a nível mundial; comparar jogos existentes à medida que o design evolui.
- Candidato A — Economia de consequências (descrição de trabalho): As ações mantêm o resultado principal normal, mas geram consequências secundárias transferíveis (por exemplo, ruído, calor, fadiga ou tensão estrutural). O jogador pode capturar, encaminhar ou libertar essas consequências em alvos compatíveis, dentro de uma capacidade limitada. A ação original permanece irreversível; a transferência não elimina as consequências. Exemplo: partir uma porta gera ruído que pode ser capturado e libertado posteriormente noutro local para distrair inimigos; a tensão gerada pelo movimento ou construção pode ser encaminhada para um objeto compatível, com riscos. Ciclo potencial: explorar, agir, recolher consequências, redistribuí-las, gerir riscos e descobrir combinações. Todas as mecânicas e exemplos são propostas, não requisitos aprovados.
- Verificação preliminar de originalidade: A pesquisa de mecânicas semelhantes de transferência de consequências encontrou jogos de manipulação temporal e causalidade, incluindo Causality (https://store.steampowered.com/app/559930); não é exaustiva nem comprova originalidade.
- Próximo passo: Discutir se o candidato é interessante ou explorar candidatos fundamentalmente diferentes antes de escolher género, âmbito ou título.

### LOG-20261130-003 — Direção centrada no multijogador

- Data: 2026-11-30
- Estado: Multijogador confirmado pelo utilizador; restantes detalhes de design em discussão.
- Decisão: Conceber o jogo em torno da interação multijogador para que o utilizador possa jogar com amigos. O multijogador é um requisito fundamental, não um acrescento opcional a um design para um jogador.
- Evidência: Pedido do utilizador nesta conversa em 2026-11-30.
- Pilares propostos: Cooperação significativa, funções flexíveis, criatividade coletiva, situações emergentes, rejogabilidade e identidade própria. Número de jogadores, género, equilíbrio entre competição e cooperação, plataforma, perspetiva e motor não aprovados.
- Candidato B — Ações interligadas (descrição de trabalho): Os jogadores podem realizar ações normais de forma independente. Podem opcionalmente interligar uma ação iniciada por um jogador com um alvo compatível selecionado por outro; o efeito transferível da ação manifesta-se nesse alvo em vez do local original, dentro de limites de recursos e alcance. Exemplo: um jogador gera impulso cinético ao correr ou acionar um mecanismo; um segundo encaminha esse impulso para uma plataforma móvel; um terceiro viaja nela ou coordena o momento. Um jogador pode gerar calor e outro encaminhá-lo para um mecanismo congelado. Os efeitos são conservados, não duplicados. As funções podem alternar. Dimensão de grupo proposta para exploração: 2–6, não aprovada. O candidato B distingue-se do candidato A, que mantém a ação original e transfere consequências secundárias. Nenhum está aprovado.
- Correção a LOG-20261130-002: A afirmação de pesquisa preliminar de originalidade não é sustentada por um resultado de pesquisa verificado no registo disponível; tratá-la como não verificada. Nenhum candidato tem novidade mundial comprovada.
- Próximo passo: Discutir a experiência multijogador preferida e avaliar se as ações interligadas proporcionam um ciclo de jogo divertido antes de aprofundar o design ou implementar.

### LOG-20261130-004 — Mundos interligados

- Data: 2026-11-30
- Estado: Direção de design confirmada pelo utilizador; mecânicas específicas propostas.
- Confirmado: Explorar um género completamente novo. Cada jogador entra num mundo separado, ligado aos restantes. A progressão deve incluir jogabilidade variada, incluindo puzzles, combates e corridas; o jogo não deve ser uma simples experiência exclusivamente de puzzles.
- Evidência: O utilizador selecionou um novo género e descreveu explicitamente mundos separados interligados e desafios variados.
- Candidato exploratório anterior C — Reality Weaving (Tecelagem da Realidade): descobrir e combinar regras da realidade (atração, combustão, repetição, crescimento, gravidade, ressonância); proposto, não selecionado.
- Conceito de trabalho atual — Mundos Interligados: as ações de cada jogador podem afetar outros mundos, desbloqueando caminhos, criando ameaças ou permitindo avançar. Um núcleo comum é uma proposta ilustrativa, não um requisito. O exemplo de quatro jogadores é apenas ilustrativo; o número de jogadores não está aprovado.
- Atividades propostas: puzzles interdimensionais com pistas e mecanismos em vários mundos; combate contra manifestações diferentes de um boss comum; corridas simultâneas em pistas diferentes com mecanismos que alteram as outras pistas; exploração individual com descobertas entre mundos; eventos coletivos que combinam atividades.
- Progressão proposta: desenvolvimento individual do mundo e marcos coletivos. Um desafio pode exigir que um jogador resolva um puzzle, outro combata, outro termine uma corrida e que os resultados desbloqueiem a próxima região do grupo. Alternar funções; evitar atribuições permanentes e esperas excessivas. Persistência, progressão offline, regras de falha e encontros diretos permanecem em aberto.
- Comparação preliminar: The Past Within (https://store.steampowered.com/app/1515210/The_Past_Within/) e We Were Here (https://en.wikipedia.org/wiki/We_Were_Here_%28series%29) já exploram puzzles cooperativos com separação. It Takes Two (https://en.wikipedia.org/wiki/It_Takes_Two_%28video_game%29) combina vários tipos de jogabilidade. Mundos separados e variedade, por si só, não comprovam novidade. A diferenciação proposta são efeitos sistémicos entre mundos e entre atividades simultâneas distintas ao longo da progressão; novidade mundial por verificar.
- Próximo passo: Decidir se os mundos permanecem separados permanentemente ou permitem encontros diretos ocasionais; depois definir a interação fundamental entre mundos e a progressão.

### LOG-20261130-005 — Reunificação dos mundos e convergência

- Data: 2026-11-30
- Estado: B, C e D aprovadas como direções de design; narrativa e objetivo final propostos pelo utilizador; regras detalhadas em discussão.
- Decisão: Os jogadores habitam inicialmente mundos separados e interligados. Podem encontrar-se ocasionalmente em zonas de convergência (B), desbloquear progressivamente visitas aos mundos dos amigos (C) e fundir temporariamente mundos para criar regiões e desafios (D).
- Proposta do utilizador: Originalmente existia um mundo, que se fragmentou em X mundos, sendo X o número de amigos a jogar. O objetivo final do jogo poderá ser reunir os fragmentos no mundo original.
- Evidência: O utilizador concordou explicitamente com B, C e D e sugeriu a história de origem, o número variável de mundos e o objetivo de reunificação.
- Narrativa de trabalho proposta: Um acontecimento catastrófico, provisoriamente denominado A Fragmentação, dividiu a realidade; os jogadores despertam em dimensões separadas, descobrem vestígios do mundo original e restauram ligações. Nome, causa, ambientação e detalhes narrativos não aprovados.
- Progressão proposta: Separação e descoberta; interação indireta entre mundos através de atividades variadas; encontros de convergência; visitas desbloqueadas progressivamente; fusões parciais temporárias; reunificação final. Manter puzzles, combates, corridas e outras atividades. A ordem e as regras concretas permanecem propostas.

### LOG-20261130-006 — Número máximo de jogadores

- Data: 2026-11-30
- Estado: Máximo de quatro jogadores aprovado pelo utilizador; mínimo e regras detalhadas de adaptação em discussão.
- Decisão: Limitar cada campanha/grupo a um máximo de quatro jogadores. O número de fragmentos iniciais corresponde ao número de jogadores no grupo, não sendo obrigatórios quatro mundos.
- Evidência: O utilizador pediu explicitamente um máximo de quatro.
- Configurações propostas: 2, 3 ou 4 jogadores, originando respetivamente 2, 3 ou 4 mundos interligados. O modo individual não está definido nem aprovado.
- Considerações de design propostas: Adaptar a estrutura da campanha e os desafios à dimensão do grupo, não apenas os atributos dos inimigos. Considerar fixar o número inicial de fragmentos na criação da campanha para preservar a continuidade narrativa. Reconexão, ausência, entrada/saída durante a campanha, adaptação e jogabilidade após a reunificação requerem decisões separadas.
- Próximo passo: Definir se os fragmentos são partes distintas da geografia original ou versões paralelas da mesma geografia.

### LOG-20261130-007 — Estrutura híbrida dos mundos

- Data: 2026-11-30
- Estado: Aprovado pelo utilizador (opção C); exemplos e mecânicas específicas permanecem propostas.
- Decisão: Cada mundo fragmentado contém regiões exclusivas e versões alternativas de determinados locais comuns. O modelo selecionado não é uma divisão puramente geográfica nem um conjunto de réplicas inteiramente paralelas.
- Evidência: O utilizador selecionou a opção C em resposta à comparação explícita entre fragmentos geográficos, realidades paralelas e mundos híbridos.
- Fundamentação: Preservar a exploração individual e permitir puzzles entre mundos, combates, corridas, convergência, visitas e fusões temporárias.
- Proposta ilustrativa: Uma cidade antiga poderá existir em versões coberta de vegetação, destruída, submersa ou afetada por anomalias gravitacionais em quatro mundos. Os jogadores poderão combinar descobertas e versões para restaurar partes inacessíveis; as regiões exclusivas contêm descobertas distintas. Estes exemplos não estabelecem biomas obrigatórios, identidades fixas dos mundos ou mecânicas exatas de restauro.
- Questão de design em aberto: Os mundos devem ter identidades e regras próprias persistentes ou diferenças que variam consoante as regiões e campanhas? Definir também como os locais comuns e as regiões exclusivas se fundem sem perder progresso.
- Próximo passo: Discutir a natureza das identidades dos mundos e a sua influência na jogabilidade.

### LOG-20261130-008 — Jogabilidade após a reunificação

- Data: 2026-11-30
- Estado: Direção confirmada pelo utilizador; sistemas detalhados após a reunificação propostos.
- Decisão: A reunificação não é o fim do jogo. Após a unificação dos mundos, o grupo pode continuar a explorar o mundo partilhado resultante, com desafios, monstros, corridas e bosses.
- Evidência: O utilizador declarou explicitamente que a unificação não deveria terminar o jogo e propôs a continuação da exploração e das atividades.
- Fundamentação: Tornar a reunificação uma grande transição de jogabilidade em vez do fim da experiência jogável. Preservar a importância da campanha fragmentada inicial e permitir posteriormente a cooperação direta.
- Estrutura proposta: Era I — A Fragmentação (mundos separados e interligados, ligações progressivas, convergência, visitas e fusões); Era II — A Reunificação (exploração e desafios num mundo partilhado). Os nomes das eras são descrições de trabalho, não títulos definitivos.
- Conteúdo adicional proposto: regiões que passam a estar acessíveis, criaturas híbridas, bosses cooperativos, corridas e competição amigável, puzzles de cooperação física, dungeons, eventos mundiais dinâmicos, segredos e progressão adicional da personagem. São propostas exploratórias, exceto exploração, desafios, monstros, corridas e bosses, explicitamente solicitados pelo utilizador.
- Continuidade proposta: preservar o progresso e as descobertas obtidos durante a transição e fazer com que o mundo unificado reflita os fragmentos e a jornada do grupo. Regras exatas de persistência, rejogabilidade, narrativa após a reunificação, progressão, composição do grupo e identidades dos mundos permanecem em aberto.
- Esclarecimento: O objetivo de reunificação final anteriormente proposto refere-se à fase fragmentada, não ao fim de todo o jogo. Não foi aprovada nenhuma opção de identidade fixa, dinâmica ou evolutiva dos mundos.
- Próximo passo: Determinar se o mundo reunificado é um mundo aberto persistente e como a sua estrutura e progressão se relacionam com a fase fragmentada.

### LOG-20261130-009 — Avaliação preliminar de originalidade

- Data: 2026-11-30
- Estado: Investigação e avaliação subjetiva de design; nenhuma nova mecânica aprovada.
- Referências públicas verificadas: BOKURA (https://store.steampowered.com/app/1801110/BOKURA/) — dois jogadores em realidades diferentes e puzzles; The Past Within (https://store.steampowered.com/app/1515210/) — puzzles cooperativos e perspetivas distintas; Split Fiction (https://www.ea.com/en/games/split-fiction/split-fiction) — jogabilidade cooperativa variada em mundos distintos; Get Together (https://store.steampowered.com/app/1505540/Get_Together/) — jogadores separados e reunião através de puzzles; Multiworlds (https://store.steampowered.com/app/3706320) — jogo de puzzles 2D para um jogador anunciado, com mundos paralelos fragmentados e reunificação.
- Resultado: Existem precedentes de elementos individuais. A pesquisa limitada não identificou uma correspondência exata para toda a estrutura proposta: até quatro mundos híbridos separados e interligados, encontros e visitas progressivos, fusões temporárias, jogabilidade variada entre mundos, seguida de exploração e desafios continuados no mundo partilhado unificado. Isto não comprova novidade mundial nem a criação de um género.
- Diferenciação proposta: Tornar a causalidade entre mundos num sistema reutilizável de jogabilidade, não apenas puzzles predefinidos. Preservar consequências das ações do grupo no mundo unificado e manter uma jogabilidade cooperativa distinta após a reunificação.
- Riscos: Complexidade de conteúdo e rede, adaptação à dimensão do grupo, esperas ou ausência de jogadores e perda da mecânica distintiva após a reunificação. Mitigar através de uma pequena demonstração jogável representativa antes de expandir; nenhuma implementação autorizada.
- Próximo passo: Definir regras de interação entre mundos e a sua evolução após a reunificação. Nenhuma nova decisão de design aprovada por esta avaliação.

### LOG-20261130-010 — Mundo reunificado moldado pelas decisões dos jogadores

- Data: 2026-11-30
- Estado: Aprovado pelo utilizador.
- Decisão: O mundo reunificado deve refletir decisões significativas tomadas pelos jogadores durante a Fragmentação, com consequências duradouras após a reunificação. Grupos ou campanhas diferentes poderão originar mundos reunificados diferentes.
- Evidência: O utilizador respondeu «Aprovo» à avaliação que propunha esta regra fundamental.
- Fundamentação: Ligar as duas eras de jogabilidade, dar importância duradoura às escolhas e favorecer a rejogabilidade sem perder a identidade do jogo após a reunificação.
- Exemplos ilustrativos: Salvar uma civilização, destruir uma fortaleza ou restaurar uma floresta poderá alterar os habitantes, locais ou desafios disponíveis no mundo resultante. Estes exemplos não constituem especificações de conteúdo aprovadas individualmente.
- Esclarecimento de âmbito: A aprovação é interpretada como aceitação da proposta fundamental de design e da direção da avaliação anterior. «Dimensional Convergence Adventure» (Aventura de Convergência Dimensional) permanece uma descrição provisória do género; nenhum título definitivo, motor, implementação ou mecânica exata de consequências foi aprovado.
- Próximo passo: Definir quais as ações com consequências persistentes, como resolver resultados contraditórios entre mundos e como os jogadores percebem essas consequências.

### LOG-20261130-011 — Origem da Fragmentação

- Data: 2026-11-30
- Estado: Direção narrativa apoiada pelo utilizador; detalhes narrativos e mecânicas do tutorial em discussão.
- Premissa narrativa: Um grupo de amigos descobre algo vindo do céu que lhes concede poder. Através da utilização excessiva desse poder, provocam eles próprios a Fragmentação.
- Evidência: O utilizador concordou com a combinação das direções amigos/sobreviventes e criadores involuntários, propondo a descoberta celestial, os poderes e a sua utilização excessiva como causa.
- Âmbito: O exemplo de quatro amigos respeita o máximo aprovado de quatro jogadores. Propõe-se adaptar a história à dimensão efetiva do grupo, preservando um fragmento inicial por participante. O mínimo de jogadores permanece por definir.
- Desenvolvimento proposto: Um objeto misterioso cai do céu; os amigos investigam o impacto, descobrem uma fonte de energia desconhecida, experimentam os poderes por diversão, destabilizam a realidade e ultrapassam um limite desconhecido. Despertam separados, conservando parte do poder. A descoberta e experimentação poderão formar um prólogo jogável partilhado e tutorial. Tipo e origem do objeto, habilidades exatas, limite e encenação não aprovados.
- Fundamentação: Ligar a responsabilidade narrativa, a progressão cooperativa e a reunificação; os amigos reparam as consequências das suas próprias ações.
- Próximo passo: Definir a natureza da descoberta celestial e como os poderes são adquiridos, partilhados e desenvolvidos.

### LOG-20261130-012 — Perda e recuperação gradual de memórias

- Data: 2026-11-30
- Estado: Direção narrativa confirmada pelo utilizador; mecânicas específicas de memória propostas.
- Decisão: Após a Fragmentação, cada jogador perde a memória, desconhece o que aconteceu e recupera gradualmente as memórias durante a progressão.
- Evidência: O utilizador declarou explicitamente que cada um perderia a memória, não saberia o que aconteceu e recuperaria a memória aos poucos.
- Desenvolvimento proposto: A perda de memória abrange a amizade, a aquisição dos poderes e a responsabilidade pela catástrofe; cada jogador desperta sozinho. A extensão exata da amnésia ainda não está aprovada.
- Jogabilidade proposta: Os jogadores descobrem fragmentos complementares de memória através de desafios variados, exploração e descobertas; a partilha dos fragmentos permite reconstruir a história comum. Exemplos ilustrativos incluem a chegada do objeto celestial, os amigos junto ao local de impacto, a utilização dos poderes e o início da Fragmentação. Adaptar a distribuição à dimensão efetiva do grupo; evitar a perda permanente de pistas narrativas essenciais e esperas desnecessárias. Condições de recuperação, ordem, interface e mecânicas específicas em aberto.
- Progressão narrativa proposta: O Despertar, Os Ecos, O Reconhecimento, A Verdade, A Reparação, O Mistério Celestial. Os jogadores reconhecem gradualmente a sua amizade e responsabilidade, explorando depois a origem do objeto mesmo após a reunificação. Nomes e sequência provisórios.
- Consideração de design: Revelar toda a catástrofe num prólogo jogável poderá prejudicar o mistério pretendido para os jogadores, mesmo que as personagens esqueçam. Considerar começar após a Fragmentação e revelar acontecimentos anteriores através de memórias, ou preservar a ambiguidade num eventual prólogo. Estrutura inicial por decidir.
- Próximo passo: Definir o que cada jogador recorda inicialmente, como as memórias são descobertas/partilhadas e se o jogo começa com o despertar em vez de um prólogo explicativo completo.

### LOG-20261130-013 — Início centrado no mistério e investigação coletiva das memórias

- Data: 2026-11-30
- Estado: Direção de design aprovada pelo utilizador.
- Decisão: Começar a história jogável após a Fragmentação, com os jogadores a despertar separadamente e sem um prólogo explicativo que revele a catástrofe. As personagens e os jogadores descobrem gradualmente a verdade em conjunto. A recuperação das memórias constitui também uma investigação coletiva sobre o passado comum.
- Evidência: O utilizador respondeu «Concordo» à proposta de início centrado no mistério e investigação coletiva das memórias.
- Direção aprovada: Poderão ser descobertas e partilhadas memórias complementares durante a progressão do grupo, incluindo recordações de perspetivas distintas e incompletas cujo significado se torna mais claro com o contexto.
- Métodos ilustrativos: Cinemáticas curtas e incompletas, vozes familiares, locais, objetos pessoais e memórias partilhadas desbloqueadas durante a convergência. Condições, sequência, interface e conteúdos exatos não foram finalizados individualmente.
- Fundamentação: Preservar o mistério narrativo e tornar a recuperação das memórias numa progressão cooperativa significativa, em vez de revelar a história no início.
- Próximo passo: Definir a experiência inicial, o primeiro contacto entre mundos e o papel dos poderes conservados ou redescobertos. A natureza do objeto celestial permanece em aberto.

### LOG-20261130-014 — Recipiente celestial e artefactos individuais

- Data: 2026-11-30
- Estado: Direção narrativa e de jogabilidade proposta pelo utilizador; detalhes em discussão.
- Proposta do utilizador: Algo semelhante a uma caixa cai do céu, contendo um item para cada amigo, potencialmente a sua própria arma ou habilidade.
- Desenvolvimento proposto: Um recipiente/cápsula celestial de origem desconhecida contém artefactos individuais, cada um estabelecendo uma ligação com um jogador e concedendo poderes distintos. A utilização combinada excessiva destabiliza a realidade e provoca a Fragmentação. Cada artefacto poderá servir como arma, ferramenta de exploração e fonte de habilidades, com aplicações em puzzles, combate, corridas e interação entre mundos.
- Domínios ilustrativos dos artefactos: Matéria (transformação/estruturas), Espaço (posições/distâncias/passagens), Tempo (alterações locais de velocidade), Energia (absorção/armazenamento/transferência). Lista exata de artefactos, formas das armas, habilidades, regras de propriedade e mecânicas de combinação não aprovadas.
- Continuidade proposta: Os jogadores despertam após a Fragmentação com o artefacto associado, mas sem memórias da origem ou das suas capacidades completas; redescobrem funções durante a progressão. Considerar adaptar a quantidade de artefactos ativos ao número inicial de jogadores, garantindo que os desafios necessários continuam a ser resolúveis. Permanece em aberto se o recipiente contém exatamente um item por participante ou também itens inativos adicionais.
- Questões em aberto: Formas fixas ou transformáveis das armas, seleção ou atribuição, poderes exclusivos ou partilhados, origem dos artefactos e comportamento do recipiente para diferentes dimensões de grupo.
- Próximo passo: Discutir a natureza e aquisição dos artefactos individuais sem revelar a história anterior à Fragmentação no início.

### LOG-20261130-015 — Relevância dos artefactos nas duas eras de jogabilidade

- Data: 2026-11-30
- Estado: Restrição de design confirmada pelo utilizador; poderes e sistemas específicos propostos.
- Decisão: Os artefactos e as habilidades devem ser concebidos para uma utilização significativa tanto durante a Fragmentação como após a reunificação, não exclusivamente para mundos separados.
- Evidência: O utilizador solicitou explicitamente conceitos que funcionem no mundo unificado e também no fragmentado.
- Abordagem proposta: Os artefactos manipulam propriedades reutilizáveis da realidade em vez de apenas a separação dimensional. Domínios ilustrativos: gravidade, matéria, energia e tempo; não constituem uma lista definitiva nem substituem as propostas anteriores relativas ao espaço.
- Evolução proposta: Cooperação à distância através das ligações entre mundos antes da reunificação; combinações físicas diretas de poderes após a reunificação. Manter aplicações significativas em combate, exploração, puzzles, corridas e bosses nas duas eras.
- Exemplos propostos: A gravidade pode alterar a deslocação ou o movimento dos inimigos; a matéria pode transformar estruturas; a energia pode alimentar mecanismos ou ataques; o tempo pode afetar objetos e obstáculos locais. A combinação de poderes poderá criar caminhos temporários, controlar perigos no campo de batalha ou permitir atalhos cooperativos em corridas. Todos os exemplos permanecem exploratórios.
- Restrição de design a investigar: Evitar transformar a segunda era num jogo cooperativo convencional ou tornar obsoletas as habilidades anteriores. Preservar a utilidade individual e adaptar as combinações e soluções essenciais dos desafios à dimensão do grupo (máximo de quatro).
- Próximo passo: Definir um sistema fundamental de interação e combinação de artefactos que seja divertido nas duas eras antes de escolher artefactos individuais, habilidades ou formas de armas.

### LOG-20261130-016 — Domínios de poderes candidatos e aplicações na jogabilidade

- Data: 2026-11-30
- Estado: Proposta exploratória solicitada pelo utilizador; nenhum domínio, habilidade ou regra de equilíbrio aprovado.
- Pedido do utilizador: Mostrar como cada poder proposto pode ser utilizado em puzzles, combate, corridas e outras atividades.
- Gravidade: manipular peso, atração, repulsão e direção gravitacional. Puzzles: contrapesos, inversão e objetos pesados. Combate: atrair/repelir inimigos ou ataques e alterar peso. Corridas/deslocação: correr pelas paredes, saltos longos e peso reduzido. Exploração: tetos, ilhas flutuantes e precipícios. Bosses/defesa: desestabilizar alvos elegíveis e desviar projéteis. Cooperação: projetar ou amparar aliados. Entre mundos: movimentar objetos elegíveis através de ligações estabelecidas. Candidato avançado: singularidade gravitacional temporária e limitada.
- Matéria: manipular forma, estrutura, composição e resistência. Puzzles: reparar mecanismos e remodelar materiais. Combate: armas temporárias, espinhos e projéteis. Corridas: rampas, pontes e atalhos. Exploração: restaurar escadas e plataformas, abrir caminhos. Bosses/defesa: reforçar estruturas, danificar partes vulneráveis de armaduras, barreiras e armaduras temporárias. Cooperação: construir caminhos e proteger aliados. Entre mundos: restaurar estruturas compatíveis em locais comuns através de ligações estabelecidas. Candidato avançado: reconstrução ou remodelação temporária limitada.
- Energia: absorver, armazenar, converter e transferir energia. Puzzles: alimentar máquinas e circuitos. Combate: rajadas, absorção de ataques compatíveis e sobrecargas. Corridas: alimentar propulsores e impulsos de velocidade. Exploração: ativar máquinas antigas e iluminação. Bosses/defesa: absorver ataques compatíveis, sobrecarregar pontos vulneráveis e escudos energéticos. Cooperação: transferir energia e potenciar habilidades dos aliados. Entre mundos: transmitir energia para mecanismos compatíveis através de ligações estabelecidas. Candidato avançado: libertação ou distribuição limitada da energia armazenada.
- Tempo: manipular ritmos locais, durações e estados de objetos elegíveis. Puzzles: sincronizar mecanismos e alterar processos locais. Combate: abrandar inimigos, acelerar ataques e suspender projéteis elegíveis. Corridas: acelerar movimentos e prolongar janelas temporais de obstáculos. Exploração: atrasar desmoronamentos e alterar o ritmo de plataformas/armadilhas. Bosses/defesa: prolongar oportunidades de ataque, abrandar habilidades elegíveis e campos locais de desaceleração. Cooperação: acelerar aliados e prolongar efeitos. Entre mundos: sincronizar acontecimentos através de ligações estabelecidas. Candidato avançado: restaurar um objeto elegível a um estado recente; não se propõe recuo temporal de todo o servidor, preservando decisões significativas e evitando duplicação de estados.
- Combinações propostas: Gravidade + Matéria: plataformas suspensas/projéteis redirecionados; Gravidade + Energia: impulsos energéticos redirecionados ou objetos propulsionados (apenas mediante regras de jogo explicitamente compatíveis); Gravidade + Tempo: controlo temporário de objetos em queda; Matéria + Energia: construções energizadas; Matéria + Tempo: reparar/remodelar objetos elegíveis; Energia + Tempo: alterar duração de carga/libertação dentro de limites de recursos. Os exemplos não são regras de simulação definitivas.
- Salvaguardas propostas: alcance, duração, alvos elegíveis, custos de recursos e tempos de recarga limitados; proteção do estado narrativo; regras justas nas corridas competitivas; efeitos sincronizados e autoritativos; nunca exigir um artefacto indisponível para concluir a progressão essencial de grupos menores. Ligações entre mundos antes da reunificação e interações locais depois; manter utilidade independente. Restrições e combinações exatas por definir.
- Próximo passo: Avaliar se mantemos estes quatro domínios ou substituímos alternativas (incluindo Espaço, anteriormente proposto), depois definir identidade dos artefactos, evolução das habilidades e regras de interação. Nenhuma implementação autorizada.

### LOG-20261130-017 — Viabilidade de combate independente

- Data: 2026-11-30
- Estado: Preocupação de design identificada pelo utilizador; propostas corretivas pendentes de aprovação.
- Preocupação: O domínio proposto da Gravidade parece demasiado orientado para suporte/controlo e poderá não conseguir derrotar monstros de forma independente. Isto é especialmente importante porque os jogadores habitam inicialmente mundos separados.
- Requisito fundamental proposto: Cada artefacto deve permitir combate independente contra monstros e bosses individuais sem depender do poder de outro jogador, de inimigos deslocáveis ou de munições ambientais. A cooperação deve expandir possibilidades táticas em vez de compensar a ausência de funcionalidades essenciais.
- Habilidades ofensivas propostas para Gravidade: onda gravitacional com dano direto, pressão esmagadora continuada, dano por colisão, implosão em área, bombardeamento com objetos ambientais, lâmina gravitacional de curto alcance, campo repulsivo com dano e singularidade com dano. O dano direto deve continuar disponível contra bosses imunes à deslocação e em arenas vazias. Habilidades, valores, nomes e imunidades exatos não aprovados.
- Base de combate proposta para cada domínio: ataque básico fiável, dano individual, dano em área, opções defensivas/de sobrevivência e mobilidade; equilibrar a viabilidade independente em vez de exigir mecânicas ou dano idênticos. Distinguir bosses individuais de encontros cooperativos que exigem participação do grupo.
- Próximo passo: Confirmar o combate independente como requisito comum dos artefactos e avaliar todos os domínios face a esse requisito antes de aprovar a lista.

### LOG-20261130-018 — Combate independente e progressão por descoberta

- Data: 2026-11-30
- Estado: Base de combate independente aprovada; desbloqueio progressivo distintivo solicitado. Sistema detalhado proposto.
- Decisão: Cada artefacto deve permitir ataque, defesa, mobilidade e sobrevivência independentes, incluindo derrotar monstros e bosses individuais sem depender dos amigos. Bosses cooperativos poderão exigir o grupo. A cooperação amplia possibilidades em vez de compensar carências essenciais. Habilidades exatas e lista de domínios não aprovadas.
- Evidência: O utilizador respondeu «Acho bom e indo desbloqueando de forma unica algo Sistema que não seja tradicional».
- Sistema de Despertar dos Artefactos proposto: Descobrir princípios fundamentais através de experimentação significativa, memórias, exploração, combate, puzzles, corridas, ressonância com amigos e interações após a reunificação. Evitar XP/árvores de pontos de habilidade tradicionais como mecanismo principal e repetição por contagem de utilizações. Exemplo: combinar atração e repulsão da Gravidade numa interação adequada revela Órbita, com possíveis aplicações ofensivas, defensivas, em puzzles e corridas. Exemplos não constituem habilidades definitivas.
- Ciclo proposto: Observar uma pista/fenómeno, experimentar, demonstrar compreensão, registar o princípio e desbloquear aplicações elegíveis. Disponibilizar pistas progressivas e vias alternativas de descoberta de habilidades essenciais; evitar experiências obrigatórias obscuras, sorte e artefactos indisponíveis.

### LOG-20261130-019 — Limites de progressão e despertar por estados

- Data: 2026-11-30
- Estado: Restrição confirmada pelo utilizador; implementação e mecânicas propostas.
- Decisão: A descoberta e o desbloqueio de habilidades devem ser limitados para impedir que os jogadores desbloqueiem tudo no início e comprometam a progressão.
- Evidência: O utilizador solicitou explicitamente limites para evitar desbloqueios prematuros.
- Modelo proposto: Separar o conhecimento de um princípio da capacidade do artefacto para o executar e do domínio demonstrado pelo jogador. As três condições são necessárias para a ativação permanente quando aplicável. Uma descoberta antecipada poderá ser registada sem conceder um poder avançado utilizável.
- Estados propostos do artefacto (nomes provisórios): Latente (poderes fundamentais e combate independente), Desperto (primeiras combinações), Estabilizado (maior controlo), Ressonante (interações avançadas com artefactos dos amigos), Convergente (interações complexas entre mundos), Transcendente (novas possibilidades após a reunificação). Evolução através de marcos significativos do mundo, história, progresso individual ou coletivo, em vez de acumulação de XP. Número, nomes, condições e atribuição a habilidades não aprovados.
- Proteções propostas: Requisitos de capacidade verificados pelo estado autoritativo do jogo, não apenas pela interface; combinações avançadas não podem contornar deslocações bloqueadas ou progressão essencial; evitar bloqueios temporais, repetição e poderes obrigatórios específicos de uma dimensão de grupo; distinguir descoberta, ativação e limites de utilização como custos, duração e recargas. Habilidades essenciais com alternativas acessíveis para grupos menores. Manter combate independente no início e descobertas significativas após a reunificação.
- Exemplo: Um jogador descobre Órbita enquanto o artefacto está Latente. Uma reação observável limitada revela e regista o princípio, mas as habilidades orbitais reutilizáveis permanecem indisponíveis até satisfazer o marco de capacidade e demonstrar domínio. Nenhum estado ou habilidade exata aprovado.
- Próximo passo: Decidir se os requisitos de capacidade por estados e domínio são adequados, depois especificar os marcos e as descobertas antecipadas sem transformar o sistema num sistema de níveis tradicional disfarçado.

### LOG-20261130-020 — Exploração, domínio e conhecimento recuperado

- Data: 2026-11-30
- Estado: Direção proposta pelo utilizador; detalhes em discussão.
- Propostas do utilizador: A exploração concede conhecimento e aumenta a capacidade do artefacto; as habilidades evoluem consoante a utilização, representando domínio pessoal. O conhecimento poderá vir da recuperação de memórias.
- Proposta integrada: Recuperar memórias revela princípios e habilidades anteriormente conhecidos; a exploração permite descobrir memórias e fontes que aumentam a capacidade do artefacto; a utilização efetiva das habilidades desenvolve precisão, controlo, eficiência e estabilidade; a simbiose descreve a ligação pessoal entre o artefacto e o portador. Não foi aprovado um medidor separado de simbiose.
- Exemplo proposto: Recordar uma singularidade estabelece o conhecimento; explorar uma anomalia aumenta a capacidade; a habilidade torna-se utilizável após satisfazer as condições; a utilização significativa repetida desenvolve o domínio dentro dos limites da progressão.
- Salvaguardas: Evitar desbloqueios prematuros ou evolução através de repetição vazia. Separar requisitos de desbloqueio do domínio de habilidades desbloqueadas. Preservar a progressão após a reunificação. Permitir descobertas inteiramente novas para além das memórias, sobretudo após a reunificação, como proposta a discutir.
- Próximo passo: Definir como se encontram memórias, se todas as habilidades exigem uma memória, como se obtêm marcos de capacidade e como se limita o domínio pela utilização.

### LOG-20261130-021 — Desbloqueio por fragmentos de memória e invenção após a unificação

- Data: 2026-11-30
- Estado: Direção de progressão confirmada pelo utilizador; regras detalhadas e mecânicas de criação em discussão.
- Decisão: Durante a Fragmentação, as habilidades esquecidas só são desbloqueadas ao completar a memória correspondente através dos seus fragmentos. A conclusão de atividades de exploração concede fragmentos de memória; a sua distribuição acompanha a progressão da campanha, permitindo recuperar progressivamente as habilidades esquecidas à medida que a unificação se aproxima. A utilização das habilidades continua a desenvolver o domínio, em vez de substituir o desbloqueio por memórias.
- Evidência: O utilizador especificou que as habilidades apenas são desbloqueadas através dos fragmentos de memória obtidos ao concluir explorações, recuperando os poderes esquecidos perto da unificação, e sugeriu criar habilidades inteiramente novas após a unificação, além de evoluir as existentes.
- Esclarecimento: Esta decisão substitui a experimentação ou contagem de utilizações como vias alternativas de desbloqueio das habilidades esquecidas em LOG-20261130-018–020. Mantém-se o requisito de combate inicial independente. A capacidade obtida pela exploração e as salvaguardas de progressão continuam relevantes; não está finalizado se a capacidade é um requisito separado de desbloqueio ou um limite de execução e domínio. Quantidade exata de fragmentos, distribuição por atividades, memórias obrigatórias ou opcionais e recuperação de todas as habilidades esquecidas antes da unificação permanecem em aberto.
- Exemplo proposto: Quatro fragmentos de uma memória revelam a Singularidade da Gravidade; enquanto a memória estiver incompleta, a habilidade esquecida não pode ser desbloqueada. Quatro é ilustrativo, não uma regra. A habilidade recuperada pode depois evoluir pela utilização significativa, dentro dos limites da progressão.
- Proposta após a unificação: Continuar a evoluir as habilidades recuperadas e permitir aos jogadores criar habilidades genuinamente novas que não existiam antes da Fragmentação. Considerar composição limitada de princípios dominados, formas de aplicação e modificadores, com orçamento de capacidade, efeitos compatíveis, experimentação prática e alternativas independentes da dimensão do grupo. Permitir invenções individuais e técnicas cooperativas opcionais entre artefactos; impedir efeitos arbitrários ilimitados ou contorno da progressão. Interface de criação, custos, componentes e receitas específicos não aprovados.
- Próximo passo: Definir como criar e equilibrar novas habilidades após a unificação, preservando a progressão narrativa por memórias e a exploração significativa.

### LOG-20261130-022 — Protótipo de progressão e criação de habilidades dentro do jogo

- Data: 2026-11-30
- Estado: Proposta ilustrativa de interface/jogabilidade solicitada pelo utilizador; nenhuma implementação ou regra exata aprovada.
- Pedido do utilizador: Mostrar como funcionariam dentro do jogo o sistema de recuperação de fragmentos de memória e a criação de habilidades após a unificação.
- Interface proposta do artefacto: Dois modos, Memórias Perdidas durante a Fragmentação e Forja de Habilidades após a reunificação. A forja está indisponível na campanha fragmentada. O domínio e a capacidade continuam relevantes nas duas eras.
- Exemplo de recuperação: Artefacto da Gravidade, memória da Singularidade com três fragmentos ilustrativos atribuídos ao concluir desafios de exploração distintos. A interface mostra fragmentos recuperados/em falta, pistas e a habilidade bloqueada. Completar a memória correspondente desbloqueia a habilidade esquecida; a capacidade regula a sua intensidade/complexidade e a utilização significativa bem-sucedida desenvolve o domínio individual dentro dos limites da progressão. Este exemplo não resolve eventuais requisitos adicionais de capacidade para desbloqueio, que permanecem em aberto desde LOG-20261130-021. Sem árvore de XP ou desbloqueio por repetição. Quantidades de fragmentos e desafios ilustrativos não definitivos.
- Exemplo de criação: Após a reunificação, combinar princípios dominados (atração, repulsão, órbita), uma forma de aplicação (esfera, onda, campo) e um modificador opcional (nenhum, impacto final, duração prolongada). Pré-visualizar a habilidade resultante e validar a compatibilidade e um orçamento de capacidade finito antes da criação. Custos em pontos e orçamento ilustrativos apenas para o protótipo; não são pontos de habilidade tradicionais, não representam gasto permanente e não constituem equilíbrio aprovado. As habilidades criadas poderão desenvolver domínio através da utilização. Invenções individuais e técnicas opcionais entre artefactos permanecem propostas.
- Simulação de interação: Simular a conclusão de objetivos de exploração, recuperação de uma memória e prática da respetiva habilidade; alternar para um estado simulado após a reunificação para compor e criar uma habilidade válida. Demonstração conceptual de interface, não código, armazenamento ou implementação de rede do jogo.
- Próximo passo: Discutir as regras de criação, incluindo domínio dos princípios, limites de capacidade, efeitos permitidos, experimentação e personalização. Nenhuma implementação autorizada.

### LOG-20261130-023 — Invenção coletiva de habilidades

- Data: 2026-11-30
- Estado: Proposta exploratória esclarecida a pedido do utilizador; não aprovada.
- Conceito: Após a reunificação, dois a quatro jogadores poderão criar em conjunto uma habilidade distinta, combinando princípios dominados e compatíveis dos seus artefactos. Distingue-se da mera utilização simultânea de habilidades individuais. Cada artefacto participante contribui com um efeito necessário.
- Combinações ilustrativas: Gravidade + Energia cria uma singularidade energizada; Gravidade + Matéria cria uma fortaleza flutuante; Gravidade + Tempo cria suspensão temporária; Matéria + Energia cria uma construção energizada; Matéria + Tempo reconstrói estruturas elegíveis; Energia + Tempo altera o comportamento de carga/libertação. Uma convergência de quatro artefactos é uma possibilidade exploratória. Nomes, efeitos e lista de domínios não finalizados.
- Funcionamento proposto: Os jogadores compõem conjuntamente uma técnica, validam a compatibilidade e a capacidade individual, testam-na e guardam-na como técnica partilhada. A execução exige que os participantes correspondentes consintam e contribuam com poder segundo condições de alcance e sincronização. As habilidades individuais continuam disponíveis de forma independente. O domínio coletivo poderá evoluir através da utilização significativa bem-sucedida; propriedade, persistência, sincronização e comportamento perante ausências continuam em aberto.
- Salvaguardas propostas: Sem dependência permanente de quatro jogadores, sem técnicas obrigatórias de quatro artefactos para grupos menores, sem efeitos arbitrários, sem duplicação de recursos e com custos/recargas adequados. As técnicas coletivas complementam a cooperação normal, em vez de a substituir. Nenhuma implementação autorizada.
- Próximo passo: Decidir se as técnicas coletivas são interessantes e se a execução deve ser sincronizada, sequencial ou iniciada por um jogador com confirmação dos restantes.

### LOG-20261130-024 — Convergência suprema coletiva e desgaste

- Data: 2026-11-30
- Estado: Direção de design proposta pelo utilizador; mecânicas detalhadas em discussão.
- Proposta do utilizador: Os quatro jogadores poderão combinar os seus artefactos numa habilidade suprema de dano que também provoca desgaste nos participantes.
- Categoria proposta: Convergência Suprema, técnica coletiva avançada após a unificação, exigindo contribuições compatíveis dos artefactos participantes, consentimento e execução sincronizada. Uma técnica de quatro artefactos é opcional e não é necessária para grupos menores concluírem a progressão essencial; técnicas supremas de dois e três jogadores são alternativas propostas.
- Técnica ilustrativa: Ruptura da Realidade — Gravidade comprime a área do alvo, Matéria contém/concentra o impacto, Energia fornece a potência destrutiva e Tempo sincroniza a libertação. Domínios dos artefactos e nomes das técnicas são provisórios.
- Contrapartida proposta: Dano coletivo elevado em troca de consumo significativo de recursos, instabilidade temporária do artefacto, redução da eficácia das habilidades ou indisponibilidade temporária de habilidades avançadas, seguida de recuperação. Preservar combate básico, mobilidade e sobrevivência para que o desgaste não obrigue à inatividade. Cada participante contribui e sofre consequências. Nenhum multiplicador de dano, percentagem de desgaste, duração, recarga ou sistema de recursos aprovado.
- Salvaguardas propostas: Apresentar o custo antes da confirmação; exigir participação voluntária; impedir utilizações supremas repetidas através da recuperação/instabilidade e regras adequadas de recursos/recarga; evitar mortes instantâneas garantidas de bosses, requisitos obrigatórios de quatro jogadores e penalizações permanentes. Definir regras justas de falha/interrupção; não cobrar por defeito o custo integral de técnicas não executadas sem decisão separada.
- Próximo passo: Definir o sistema de desgaste, as contribuições individuais e se grupos menores podem criar as suas próprias técnicas supremas. Nenhuma implementação autorizada.

### LOG-20261130-025 — Técnica catastrófica original e convergência controlada

- Data: 2026-11-30
- Estado: Direção narrativa e de jogabilidade proposta pelo utilizador; mecânicas exatas pendentes.
- Proposta do utilizador: Uma habilidade suprema coletiva poderá ter causado a Fragmentação original. Posteriormente, os jogadores aprendem a controlar o poder, conseguindo utilizá-lo no máximo sem destruir o mundo.
- Integração proposta: Antes da Fragmentação, os amigos combinaram os poderes dos artefactos sem conhecimento, controlo ou capacidade suficientes, causando instabilidade catastrófica e perda de memória. Durante a campanha, as memórias recuperadas revelam a técnica e o que correu mal; o domínio individual e coletivo permite progressivamente uma execução controlada e segura. O acontecimento original não é revelado no início.
- Progressão de trabalho proposta: Poder Descontrolado, Recuperação, Domínio Individual, Domínio Coletivo, Convergência Perfeita. Nomes e sequência ilustrativos. Adaptar a técnica original à dimensão efetiva do grupo da campanha, em vez de exigir quatro participantes em todas as campanhas.
- Distinção de design proposta: A potência máxima segura não significa poder ilimitado nem ausência de custos pessoais. O domínio impede danos catastróficos no mundo, enquanto o consumo de energia e o desgaste temporário permanecem contrapartidas significativas, conforme proposto em LOG-20261130-024. Não foi aprovada nova fragmentação forçada do mundo, perda permanente de progresso, condições numéricas nem marco exato de desbloqueio. As técnicas supremas controladas poderão continuar relevantes após a unificação.
- Próximo passo: Definir como evoluem o domínio coletivo e a estabilidade, a relação entre o marco da unificação e a execução suprema controlada, e as regras de desgaste restantes.

### LOG-20261130-026 — Aprovação da convergência suprema controlada e reunificação

- Data: 2026-11-30
- Estado: Aprovado pelo utilizador.
- Decisão: Uma técnica suprema coletiva provocou originalmente a Fragmentação quando os amigos utilizaram os poderes combinados dos artefactos sem controlo suficiente. Durante a campanha fragmentada, recuperam gradualmente as memórias do acontecimento, desenvolvem o domínio individual dos artefactos e aprendem a sincronização e estabilização coletivas. A mesma técnica original, agora controlada, é utilizada para reunificar o mundo. Após a reunificação, os jogadores podem utilizar versões controladas do poder supremo na sua potência máxima segura sem provocar outra Fragmentação, mantendo o desgaste temporário dos participantes/artefactos como contrapartida significativa.
- Evidência: O utilizador respondeu «Aprovo» à proposta de LOG-20261130-025 e à proposta explícita de utilizar a técnica original para reunificar o mundo.
- Âmbito: A técnica deve adaptar-se à dimensão efetiva do grupo da campanha, respeitando o máximo de quatro jogadores. A reunificação não é o fim do jogo. Mantêm-se os requisitos de combate independente e recuperação de habilidades através de memórias. Os nomes de trabalho (Convergência Proibida, Convergência Perfeita), domínios exatos dos artefactos, condições de domínio, sincronização da execução, dano, custos de recursos e durações de recuperação permanecem por decidir.
- Fundamentação: Ligar a catástrofe original, responsabilidade coletiva, recuperação de memórias, progressão dos artefactos, cooperação e reunificação num único arco narrativo e de jogabilidade. Dominar o poder significa controlá-lo de forma segura, não obter potência ilimitada ou eliminar custos.
- Próximo passo: Definir como se recupera e domina a técnica coletiva durante a Fragmentação, distinguindo a sua função narrativa de reunificação da criação de novas habilidades coletivas após a reunificação. Nenhuma implementação autorizada.

### LOG-20261130-027 — Escolha de artefacto ou atribuição por afinidade

- Data: 2026-11-30
- Estado: Aprovado pelo utilizador.
- Decisão: Na criação da campanha, cada jogador pode escolher diretamente um artefacto ou optar pela atribuição por afinidade, determinada pelas suas decisões e comportamento iniciais. O método de atribuição é opcional para cada participante.
- Evidência: O utilizador selecionou a opção D (escolha ou afinidade) após LOG-20261130-026.
- Apresentação proposta: Uma pequena sequência jogável de desafios e decisões em vez de um questionário convencional. Preservar o início aprovado após a Fragmentação e evitar revelar a catástrofe original. A sequência e o algoritmo de afinidade exatos não foram aprovados.
- Questões em aberto: Se os domínios dos artefactos têm de ser exclusivos dentro de uma campanha, como resolver conflitos de escolhas/resultados de afinidade, se os artefactos poderão ser trocados após a atribuição e a lista definitiva de domínios.
- Próximo passo: Decidir se são permitidos domínios de artefactos repetidos na mesma campanha. Nenhuma implementação autorizada.

### LOG-20261130-028 — Exclusividade dos artefactos dentro da campanha

- Data: 2026-11-30
- Estado: Aprovado pelo utilizador.
- Decisão: Cada domínio de artefacto é único dentro de uma campanha. Dois jogadores não podem possuir o mesmo domínio de artefacto.
- Evidência: O utilizador selecionou a opção A após LOG-20261130-027.
- Consequências: Os artefactos atribuídos ficam indisponíveis para os restantes jogadores da campanha; a atribuição por afinidade considera os artefactos disponíveis. Os jogadores podem experimentar outros artefactos em campanhas distintas.
- Questões em aberto: Resolução de conflitos de seleção simultânea, permanência da atribuição, lista definitiva de artefactos e possibilidade de existirem mais de quatro domínios apesar do máximo de quatro jogadores por campanha.
- Próximo passo: Decidir a quantidade de domínios de artefactos disponíveis. Nenhuma implementação autorizada.

### LOG-20261130-029 — Tutorial inicial sem poderes e seleção do artefacto

- Data: 2026-11-30
- Estado: Direção de tutorial proposta pelo utilizador; fluxo detalhado pendente de aprovação.
- Proposta do utilizador: Começar com um tutorial sem habilidades dos artefactos; escolher o artefacto posteriormente e só então ensinar as suas habilidades básicas.
- Fluxo proposto: Despertar após a Fragmentação, controlos básicos, movimentação, sobrevivência, interação, exploração e pequenos puzzles sem poderes sobrenaturais; avaliação opcional de afinidade pelo comportamento; escolha direta ou atribuição por afinidade entre os domínios exclusivos ainda disponíveis; ensinar combate, defesa, deslocação e interação básicos do artefacto antes da exploração principal.
- Explicação narrativa proposta: O artefacto anteriormente associado ao jogador está adormecido ou inacessível até reagir ao portador durante o tutorial. Preserva a ligação anterior à Fragmentação e a amnésia sem revelar a catástrofe. Explicação exata em aberto.
- Salvaguardas propostas: Sem utilização de poderes antes da seleção, sem resultado de afinidade obrigatório, sem domínios duplicados e sem revelações narrativas prematuras. Os desafios básicos não devem depender de um artefacto específico. Resolução de conflitos de seleção e realização do tutorial nos mundos isolados ou num local introdutório separado permanecem em aberto. Domínios exemplificativos.
- Próximo passo: Determinar o local do tutorial e como o artefacto é redescoberto. A quantidade de artefactos disponíveis continua por decidir. Nenhuma implementação autorizada.

### LOG-20261130-030 — Posse do artefacto antes da revelação da identidade

- Data: 2026-11-30
- Estado: Esclarecimento narrativo confirmado pelo utilizador; detalhes de apresentação propostos.
- Decisão: Os jogadores despertam já na posse dos seus artefactos originais, mas, devido à amnésia, desconhecem qual é o artefacto e como o utilizar. O tutorial inicial é concluído sem habilidades do artefacto. A escolha ou atribuição opcional por afinidade revela a identidade original do artefacto, em vez de conceder um novo; o tutorial subsequente ensina as habilidades básicas.
- Evidência: O utilizador esclareceu que já teriam o artefacto, sem saber como o utilizar nem qual seria.
- Apresentação proposta: Artefacto inicialmente adormecido ou visualmente não identificado, reagindo progressivamente ao jogador durante o tutorial sem poderes, revelando a verdadeira aparência e domínio no momento da escolha. A história da personagem e as memórias recuperadas devem ser coerentes com o domínio escolhido; mantém-se a exclusividade dos artefactos dentro de cada campanha. Aparência exata, condição de revelação, interface de escolha e local do tutorial não aprovados.
- Próximo passo: Determinar a manifestação do artefacto adormecido e o local do tutorial sem revelar prematuramente a catástrofe original. Nenhuma implementação autorizada.

### LOG-20261130-031 — Primeira memória do mundo intacto

- Data: 2026-11-30
- Estado: Direção narrativa introdutória proposta pelo utilizador; apresentação pendente de aprovação.
- Proposta do utilizador: Mostrar uma memória antiga do mundo durante o tutorial inicial.
- Integração proposta: Durante o tutorial sem poderes, o artefacto original adormecido reage junto de um local ou estrutura reconhecível, desencadeando uma breve memória do mundo intacto anterior à Fragmentação. Contrastar a paisagem ou povoação recordada com o presente fragmentado. Possíveis imagens da vida quotidiana, amigos indistintos e artefacto original são ilustrativas. Não revelar nesta fase a causa da Fragmentação nem a técnica suprema original.
- Distinção proposta: Esta memória introdutória poderá fornecer contexto narrativo e conduzir à revelação da identidade do artefacto e ao tutorial dos poderes básicos. Não precisa de desbloquear uma habilidade avançada; as habilidades avançadas esquecidas mantêm os requisitos aprovados de desbloqueio pelos fragmentos da memória correspondente. Condição, conteúdo, interatividade e momento relativamente à seleção não finalizados.
- Próximo passo: Decidir se esta memória é cinematográfica ou jogável e como se relaciona com a seleção do artefacto. Nenhuma implementação autorizada.

### LOG-20261130-032 — Apresentação híbrida das memórias

- Data: 2026-11-30
- Estado: Aprovado pelo utilizador.
- Decisão: A apresentação das memórias utiliza uma abordagem híbrida: sequências cinematográficas, recordações jogáveis e sobreposições temporárias do passado sobre o mundo presente, escolhidas conforme a importância narrativa e o contexto de jogabilidade.
- Evidência: O utilizador selecionou a opção D após LOG-20261130-031.
- Aplicações propostas: Cinemáticas para revelações narrativas importantes, recordações jogáveis para experiências pessoais significativas e sobreposições para narrativa ambiental e exploração. A memória introdutória poderá contrastar o mundo intacto com o presente fragmentado sem revelar a catástrofe. Conteúdo específico, duração e condições de ativação por decidir.
- Continuidade: Os fragmentos de memória recuperados pela exploração continuam a ser a via exclusiva de desbloqueio das habilidades avançadas esquecidas. As recordações jogáveis não devem revelar prematuramente nem disponibilizar permanentemente poderes avançados antes da progressão prevista.
- Questão em aberto: Se os jogadores recuperam perspetivas complementares dos acontecimentos partilhados e como partilham essas memórias. Esta mecânica é proposta e não faz parte da aprovação dos formatos de apresentação.
- Próximo passo: Definir a recuperação individual e coletiva das memórias, incluindo se a conclusão de uma memória coletiva exige todos os participantes ativos da campanha. Nenhuma implementação autorizada.

### LOG-20261130-033 — Memórias cinematográficas para recuperação de habilidades e narrativa

- Data: 2026-11-30
- Estado: Refinamento proposto pelo utilizador do sistema híbrido aprovado; detalhes de apresentação pendentes.
- Proposta do utilizador: As memórias cinematográficas poderão ser utilizadas para desbloquear habilidades e contar a história.
- Integração proposta: Completar todos os fragmentos da memória correspondente desencadeia uma pequena cinemática que mostra a personagem a utilizar a habilidade esquecida antes da Fragmentação; a personagem recupera o conhecimento e desbloqueia a habilidade, seguindo-se uma oportunidade de a experimentar. As cinemáticas narrativas revelam progressivamente acontecimentos relevantes do passado sem revelar prematuramente a catástrofe original.
- Restantes formatos mantêm-se aprovados: Memórias jogáveis permitem participar em experiências passadas; sobreposições revelam temporariamente ambientes antigos para exploração, pistas e puzzles. Estas aplicações específicas são propostas, não restrições exclusivas dos formatos.
- Continuidade: As cinemáticas não contornam os requisitos aprovados de desbloqueio por fragmentos de memória. Capacidade e domínio permanecem distintos. Duração, possibilidade de saltar/rever e apresentação individual/coletiva permanecem em aberto. As quatro categorias de memórias e perspetivas complementares propostas ainda não foram aprovadas.

### LOG-20261130-034 — Fragmentos cinematográficos e recordação jogável de habilidades

- Data: 2026-11-30
- Estado: Aprovado pelo utilizador.
- Decisão: Cada fragmento de memória recuperado possui a sua própria cinemática. Completar o conjunto de fragmentos correspondente disponibiliza uma recordação jogável que ensina a habilidade esquecida. O jogador desenvolve posteriormente o domínio pela utilização.
- Evidência: O utilizador propôs fragmentos cinematográficos e memória completa jogável, confirmando depois «Acho que é muito melhor».
- Direção aprovada: Exploração, recuperação do fragmento, cinemática, memória completa, tutorial jogável da habilidade, habilidade recuperada, domínio pela utilização.
- Detalhes em aberto: Obrigatoriedade do tutorial jogável para ativação ou possibilidade de o saltar/repetir, quantidade exata de fragmentos, duração, requisitos de capacidade e regras de repetição de recompensas. Mantêm-se os formatos híbridos de memórias aprovados. Nenhuma implementação autorizada.

### LOG-20261130-036 — Distribuição e quantidades iniciais de fragmentos de memória

- Data: 2026-11-30
- Estado: Aprovado pelo utilizador; intervalos numéricos mantêm-se referências iniciais de equilíbrio.
- Decisão: Os requisitos de fragmentos variam com a complexidade e importância da habilidade. Habilidades básicas são ensinadas no tutorial inicial; intermédias exigem 2–3 fragmentos, avançadas 4–5, supremas individuais 6–8; a técnica suprema coletiva original requer memórias dos participantes da campanha. Os intervalos são referências provisórias de equilíbrio, não quantidades finais imutáveis.
- Evidência: O utilizador respondeu «Concordo» à proposta de distribuição de fragmentos e diversidade de atividades de obtenção.
- Obtenção: Os fragmentos podem ser atribuídos pela conclusão de explorações, puzzles, corridas, bosses, desafios individuais e cooperativos. Cada fragmento tem a sua cinemática; completar uma memória de habilidade conduz a uma recordação jogável que ensina a habilidade, seguindo-se o domínio pela utilização. Preservar limites de progressão, combate inicial independente e acessibilidade para grupos menores.
- Questões em aberto: Se fragmentos específicos estão associados a objetivos fixos ou podem ser obtidos através de atividades alternativas, conteúdos obrigatórios e opcionais, quantidades exatas e ordem de recolha. Nenhuma implementação autorizada.

### LOG-20261130-037 — Avaliação atualizada da originalidade

- Data: 2026-11-30
- Estado: Avaliação comparativa fundamentada em pesquisa; não constitui aprovação nem prova de novidade mundial.
- Pedido do utilizador: Avaliar o grau de originalidade do conceito atual.
- Referências públicas consultadas: BOKURA (https://store.steampowered.com/app/1801110/), The Past Within (https://store.steampowered.com/app/1515210/), Come with Me (https://store.steampowered.com/app/1482840/), Split Fiction (https://www.ea.com/games/split-fiction/split-fiction/features), Mages of Mystralia (https://news.xbox.com/en-us/2017/08/25/mages-mystralia-available-now-xbox-one/), Echoes of Mystralia (https://store.steampowered.com/app/974480/), Magicka 2 (https://www.paradoxinteractive.com/games/magicka-2/about).
- Resultados: Perspetivas separadas, poderes cooperativos assimétricos, recolha de memórias, criação personalizada de feitiços e combinações mágicas para quatro jogadores têm precedentes. Echoes of Mystralia, roguelite individual lançado em acesso antecipado em 2026-08-11, aproxima-se particularmente da personalização de feitiços através de memórias. Nenhuma referência consultada demonstra a mesma estrutura completa de campanha.
- Diferenciação principal: Cada participante começa num mundo distinto e interligado; as suas decisões moldam permanentemente o mundo reunificado; fragmentos de memória cinematográficos culminam em recordações jogáveis que ensinam habilidades esquecidas; a técnica suprema que causou a catástrofe é dominada e utilizada na reunificação; o mundo partilhado continua posteriormente, com invenção individual e coletiva proposta. A relação entre os sistemas, não a sua existência isolada, constitui a proposta mais distintiva.
- Riscos: Efeitos entre mundos reduzidos a bloqueios predefinidos; reunificação meramente visual; criação de habilidades limitada a predefinições; complexidade de produção cinematográfica e dos estados de mundo multijogador. Validação proposta: prototipar dois mundos interligados e exploráveis independentemente, com uma consequência entre mundos, uma memória completa de habilidade e uma região reunificada persistente e jogável. Não afirmar um género estabelecido nem novidade mundial antes da validação. Nenhuma mecânica nova aprovada ou implementação autorizada.

### LOG-20261130-038 — Esclarecimento da comparação com Echoes of Mystralia

- Data: 2026-11-30
- Estado: Esclarecimento comparativo; nenhuma nova mecânica aprovada.
- Observação do utilizador: A imagem fornecida do Watcher's Heart parece mais próxima do sistema de gemas de suporte ligadas de Path of Exile do que da recuperação narrativa de memórias.
- Evidência: A imagem mostra Exae Igni, nós ligados e o modificador Loose Cannon. As descrições públicas distinguem Memories como componentes/modificadores de feitiços na interface de criação do tema narrativo das memórias. Fontes: https://steamcommunity.com/app/974480/allnews/ ; https://echoesofmystralia.wiki/spellcraft/memories/ ; https://echoesofmystralia.wiki/spellcraft/ .
- Esclarecimento de LOG-20261130-037: A referência é relevante para criação modular de feitiços e narrativa centrada em memórias, mas não demonstra um ciclo equivalente de fragmentos cinematográficos de memórias pessoais, recordações completas jogáveis que ensinam habilidades esquecidas e domínio pela utilização. A imagem isolada não permite excluir outras mecânicas narrativas desse jogo. A comparação do utilizador com gemas de suporte ligadas é uma analogia funcional, não uma afirmação de sistemas idênticos.
- O nosso design permanece inalterado. Distinguir recuperação de habilidades do passado durante a Fragmentação da criação de habilidades inéditas após a unificação. Não tratar a palavra «memória» em comum como evidência de equivalência mecânica. A novidade mundial permanece por demonstrar.

### LOG-20261130-039 — Proposta de estrutura e domínio das habilidades

- Data: 2026-11-30
- Estado: Proposta exploratória de design solicitada pelo utilizador; nenhuma nova mecânica aprovada.
- Pedido do utilizador: Aprofundar o sistema de habilidades.
- Modelo de habilidade proposto: Princípio (poder fundamental), manifestação (forma de execução), comportamento (interação com alvos/ambiente), intensidade (potência e custo energético), domínio (controlo desenvolvido pelo portador). Uma habilidade deverá suportar vários contextos de jogabilidade quando adequado.
- Categorias propostas: Fundamentais, intermédias, avançadas, supremas individuais, supremas coletivas e originais/inventadas. Complexidade e origem de aquisição são distintas do dano; habilidades originais podem apresentar diferentes graus de complexidade. Mantêm-se as referências aprovadas de quantidades de fragmentos e requisitos de combate inicial.
- Domínio proposto: A utilização significativa desenvolve o controlo e eficiência de uma habilidade específica, não os seus requisitos de desbloqueio. Estados exemplificativos: Desconhecida, Familiar, Controlada, Dominada, Integrada; nomes e quantidade provisórios, não níveis tradicionais de personagem. Possíveis melhorias incluem precisão, eficiência energética, estabilidade, velocidade de transição e intensidade controlada. A capacidade do artefacto obtida pela exploração continua a ser o limite superior; o domínio nunca contorna bloqueios narrativos ou de deslocação. A utilização significativa repetida conta, enquanto a repetição vazia ou abusos triviais não deverão acelerar a progressão. Ganhos e limites exatos de domínio requerem equilíbrio.
- Distinção proposta: O domínio de uma habilidade existente melhora a execução, enquanto inventar comportamentos ou habilidades novas continua a pertencer ao sistema pós-unificação. Evitar transformar automaticamente todas as habilidades em substitutos de maior dano ou exigir que todos dominem todas as habilidades. Preservar combate independente, utilidade em puzzles/corridas/exploração e desgaste da técnica suprema controlada.
- Próxima decisão: Se o domínio segue um percurso linear ou se adapta às formas de utilização da habilidade (por exemplo, precisão, intensidade e eficiência), potencialmente com uma base comum e especializações pela utilização. Nenhuma implementação autorizada.

### LOG-20261130-040 — Habilidades multifuncionais e especializadas

- Data: 2026-11-30
- Estado: Proposta posteriormente aprovada em LOG-20261130-042.
- Questão: Uma habilidade para várias atividades ou habilidades distintas por atividade?
- Proposta: Privilegiar habilidades multifuncionais com efeitos fundamentais coerentes em combate, puzzles, corridas e exploração; admitir habilidades especializadas quando justificadas. Preservar combate independente e limites de progressão. Nenhuma proporção numérica definida.

### LOG-20261130-041 — Atração como habilidade multifuncional

- Data: 2026-11-30
- Estado: Exemplo conceptual.
- Proposta do utilizador: Uma habilidade que puxa inimigos poderá servir também para puzzles e corridas.
- Desenvolvimento: Atração Gravitacional como princípio único; puxar inimigos elegíveis, deslocar objetos de puzzles e atrair o jogador a pontos de ancoragem fixos em corridas/exploração. Identidade e domínio comuns às aplicações. Alcance, intensidade, massa elegível, ancoragens, resistência a controlo e regras de competição por definir. O domínio Gravidade e a habilidade concreta continuam exemplificativos.

### LOG-20261130-042 — Aprovação das habilidades multifuncionais

- Data: 2026-11-30
- Estado: Aprovado pelo utilizador.
- Evidência: O utilizador respondeu «Concordo» à explicação da Atração Gravitacional como habilidade reutilizável em diferentes atividades, na sequência da discussão do modelo híbrido.
- Decisão: Priorizar habilidades multifuncionais baseadas num poder coerente, com aplicações determinadas pelo alvo e ambiente; manter habilidades especializadas quando justificadas. O domínio é partilhado entre aplicações da mesma habilidade. Preservar combate e progressão individuais, desbloqueio por memórias, limites de progressão e utilidade após a unificação.
- Em aberto: Proporção de habilidades, regras específicas de alvos, ativação, controlos, limites, equilíbrio e lista definitiva de artefactos. Evolução adaptativa de LOG-20261130-039 ainda por aprovar. Nenhuma implementação autorizada.

### LOG-20261130-043 — Evolução de uma habilidade aprendida

- Data: 2026-11-30
- Estado: Aprofundamento solicitado pelo utilizador; mecânicas detalhadas propostas, não aprovadas.
- Questão do utilizador: Como deve evoluir uma habilidade aprendida?
- Modelo proposto: O domínio geral cresce através da utilização significativa da habilidade, independentemente do contexto de jogabilidade. O aperfeiçoamento adaptativo melhora propriedades efetivamente exercitadas (por exemplo, precisão, intensidade, velocidade de ativação, eficiência, estabilidade e alcance), sem prender o jogador a especializações permanentes. A capacidade do artefacto obtida pela exploração determina o limite máximo de aperfeiçoamento efetivo em cada fase da campanha.
- Estados ilustrativos: Iniciado, Familiarizado, Controlado, Dominado, Integrado. Nomes, condições e quantidade provisórios. Exemplo: A Atração Gravitacional melhora progressivamente a execução, o controlo e a eficiência, podendo manipular alvos elegíveis mais pesados dentro dos limites de capacidade e progressão.
- Regras de prática propostas: Recompensar aplicações úteis, bem-sucedidas ou significativas no contexto em vez da mera pressão de botões. Evitar obrigar o jogador a repetir categorias específicas de atividades; avaliar os efeitos reais da utilização. Mantém-se aprovado o domínio partilhado por todas as aplicações da mesma habilidade. Prevenir repetição vazia, abusos triviais e potência de combate ou deslocação prematuras. Considerar preservar o domínio adquirido ao atingir o limite de capacidade, sem permitir que progressão acumulada comprometa imediatamente os marcos posteriores; regras exatas de retenção em aberto.
- Distinção: Fragmentos de memória desbloqueiam habilidades esquecidas; utilização melhora capacidades existentes; exploração aumenta capacidade do artefacto; invenção de habilidades genuinamente novas permanece reservada para depois da unificação. O domínio não desbloqueia independentemente habilidades esquecidas.
- Em aberto: Progressão numérica, visibilidade dos estados, limites de aperfeiçoamento e capacidade, ritmo de progressão e aprovação do domínio adaptativo. Nenhuma implementação autorizada.

### LOG-20261130-044 — Aprovação do domínio e aperfeiçoamento adaptativo das habilidades

- Data: 2026-11-30
- Estado: Aprovado pelo utilizador.
- Evidência: O utilizador respondeu «Concordo» a LOG-20261130-043 e ao modelo de evolução proposto.
- Decisão: As habilidades aprendidas evoluem através da utilização significativa, com domínio geral partilhado entre contextos de jogabilidade e aperfeiçoamento adaptativo das propriedades exercitadas. Os jogadores podem desenvolver todas as propriedades aplicáveis, sem ficarem permanentemente presos a uma especialização. A exploração expande a capacidade do artefacto, que limita o domínio/aperfeiçoamento efetivo em cada fase. A repetição vazia e utilizações triviais sem efeitos significativos não devem permitir evolução abusiva.
- Continuidade: Os fragmentos de memória desbloqueiam habilidades esquecidas; a prática aperfeiçoa-as; a exploração expande a capacidade; a invenção de habilidades novas permanece reservada para depois da unificação. Preservar combate independente e design multifuncional.
- Em aberto: Progressão numérica, nomes/quantidade de estados de domínio, ganhos por propriedade, limites exatos de capacidade, retenção de domínio excedente e equilíbrio. Os valores da demonstração não constituem regras numéricas aprovadas.
- Próximo passo: Definir como a capacidade do artefacto aumenta através da exploração e como prevenir a recolha repetitiva abusiva de recursos. Nenhuma implementação autorizada.

### LOG-20261130-045 — Progressão híbrida da capacidade do artefacto além da unificação

- Data: 2026-11-30
- Estado: Aprovado pelo utilizador; mecânicas detalhadas de recursos em proposta.
- Evidência: O utilizador selecionou D, concordou com fontes únicas e não repetíveis de capacidade e esclareceu que a unificação deve representar a recuperação do conhecimento do artefacto, não o fim da progressão da capacidade. A capacidade do artefacto determina também a possibilidade de utilizar habilidades.
- Decisão: A capacidade do artefacto aumenta através de um sistema híbrido de núcleos celestiais, anomalias e conclusão de desafios importantes. Cada fonte de recompensa de capacidade concede o aumento uma única vez, prevenindo farming repetitivo. A progressão da capacidade continua após a unificação; a recuperação do conhecimento original é distinta do potencial do artefacto. A capacidade regula a execução das habilidades e os limites efetivos de domínio/aperfeiçoamento.
- Continuidade: Os fragmentos de memória desbloqueiam habilidades esquecidas, a utilização significativa desenvolve domínio e aperfeiçoamento adaptativo e a criação pós-unificação permite habilidades inéditas. A recuperação do conhecimento original aproxima-se da conclusão na unificação, sem excluir novos conhecimentos posteriores.
- Distinção proposta para discussão: Capacidade máxima permanente do artefacto versus energia atual consumível, e requisitos de capacidade por habilidade versus consumo energético. As habilidades supremas mantêm as contrapartidas de desgaste. Modelo exato de recursos, regeneração, limites e requisitos ainda não aprovados; continuar a progredir não implica escalamento infinito.
- Nenhuma implementação autorizada.

### LOG-20261130-046 — Simplificação da capacidade e acesso às habilidades

- Data: 2026-11-30
- Estado: Objeção do utilizador à divisão proposta; modelo simplificado proposto para confirmação.
- Evidência: O utilizador questionou a lógica de separar capacidade/energia ou requisitos de capacidade, uma vez que as habilidades já possuem requisitos de fragmentos de memória.
- Refinamento proposto: A conclusão da memória e a aprendizagem jogável regulam o desbloqueio das habilidades esquecidas; uma única reserva de poder do artefacto tem um máximo permanente aumentado por recompensas únicas de exploração e uma quantidade disponível consumida pela utilização das habilidades. Não introduzir um requisito mínimo independente de capacidade por habilidade como bloqueio adicional. Uma habilidade aprendida pode ser executada quando a reserva disponível suporta o seu consumo efetivo. Coordenar a distribuição das memórias e os custos para que as habilidades recuperadas possam ser efetivamente utilizadas ao concluir o tutorial.
- Preservar o domínio pela utilização e aperfeiçoamento adaptativo aprovados, os limites de domínio associados à capacidade, a evolução da capacidade após a unificação e o desgaste supremo. O máximo e a reserva atual são dois valores do mesmo recurso, não recursos independentes. A recuperação e as fórmulas exatas de limites de domínio permanecem em aberto. Nenhum exemplo numérico aprovado.
- Trata-se de uma interpretação proposta da objeção do utilizador, não de uma aprovação definitiva de todas as mecânicas de recursos. Nenhuma implementação autorizada.

### LOG-20261130-047 — Habilidades aprendidas com reserva de poder insuficiente

- Data: 2026-11-30
- Estado: Distinção confirmada pelo utilizador entre aprender uma habilidade e conseguir suportar o seu consumo.
- Evidência: O utilizador esclareceu que o jogador pode possuir uma habilidade aprendida sem ter poder suficiente para a utilizar.
- Decisão: A recuperação da memória determina se a habilidade é aprendida; a execução efetiva exige poder disponível suficiente no artefacto para suportar o consumo. Uma habilidade pode permanecer aprendida mesmo quando o seu consumo ultrapassa a capacidade máxima atual do artefacto. Não é necessário um requisito mínimo separado de capacidade para desbloqueio além do consumo efetivo. A exploração aumenta a capacidade máxima antes e depois da unificação; a recuperação repõe o poder disponível. Insuficiência temporária da reserva e insuficiência da capacidade máxima são estados distintos de execução, não perda de conhecimento.
- Exemplo proposto: Capacidade máxima 100, reserva atual 60, consumo 150: habilidade aprendida mas não executável até a capacidade ou o consumo efetivo o permitir. Valores ilustrativos. O domínio pode melhorar a eficiência, mas deve ser obtido pela utilização válida; a prática com intensidade reduzida é uma proposta separada, não aprovada. Não exigir executar uma habilidade incomportável para tornar possível a sua primeira utilização. O tutorial de memória jogável poderá requerer um estado histórico temporário de poder ou outra solução de aprendizagem; funcionamento exato em aberto.
- Em aberto: Recuperação, intensidade ajustável, desgaste, custos e execução no tutorial quando a reserva normal é insuficiente. Nenhuma implementação autorizada.

### LOG-20261130-048 — Progressão independente do conhecimento e da capacidade

- Data: 2026-11-30
- Estado: Aprovado pelo utilizador, incluindo confirmação «Ai está».
- Decisão: As habilidades esquecidas são aprendidas através das memórias distribuídas pelos diferentes níveis/fases da campanha, independentemente da capacidade máxima do artefacto. Um jogador que avance rapidamente sem explorar ou derrotar determinados bosses poderá aprender uma habilidade avançada cujo consumo excede a sua capacidade máxima. A habilidade permanece aprendida, mas só é utilizável quando a reserva suporta o consumo.
- A capacidade aumenta através das fontes híbridas únicas já aprovadas, antes e depois da unificação. O domínio evolui pela utilização significativa.
- Exemplo ilustrativo: Dois jogadores na mesma fase conhecem as mesmas habilidades, mas possuem capacidade máxima de 100 e 350; uma habilidade com consumo de 150 só é utilizável pelo segundo se tiver reserva disponível suficiente.
- Proposta de segurança de progressão: permitir recuperar fontes de capacidade ignoradas ou alternativas acessíveis; evitar bloqueios permanentes e garantir requisitos alcançáveis para os desafios obrigatórios e a reunificação. Custos, valores, estrutura exata dos níveis e condições de revisita permanecem por definir. Nenhuma implementação autorizada.

### LOG-20261130-049 — Consolidação do sistema de habilidades

- Data: 2026-11-30
- Estado: Resumo de decisões existentes solicitado pelo utilizador; nenhuma nova aprovação.
- Confirmado: Exclusividade de artefactos por campanha; tutorial inicial sem poderes, seguido de aprendizagem dos poderes básicos; combate independente; prioridade a habilidades multifuncionais com especializadas quando justificadas; recuperação de habilidades esquecidas por fragmentos cinematográficos e memória completa jogável; referências iniciais de 2–3 fragmentos intermédios, 4–5 avançados e 6–8 supremos individuais; domínio através de utilização significativa e aperfeiçoamento adaptativo sem especialização permanente; capacidade de reserva aumentada por fontes únicas de exploração, incluindo após a unificação; conhecimento e possibilidade de execução independentes; técnica suprema original dominada e utilizada na reunificação, mantendo desgaste nas versões controladas.
- Direções em discussão: criação de habilidades inéditas individuais e coletivas após a unificação, mecânicas concretas de composição, execução e domínio coletivo.
- Por definir: lista e quantidade de artefactos, catálogo e número de habilidades, custos, recuperação de reserva, recargas, desgaste, valores e limites de domínio, controlos, distribuição por fases e regras detalhadas de criação. Os exemplos de Gravidade, Matéria, Energia e Tempo não são uma lista aprovada. Não foi iniciada implementação.

### LOG-20261130-050 — Interface e feedback de evolução do domínio dentro do jogo

- Data: 2026-11-30
- Estado: Protótipo conceptual interativo solicitado pelo utilizador; apresentação detalhada e regras numéricas propostas, não aprovadas.
- Pedido do utilizador: Mostrar como a evolução das habilidades é apresentada e obtida, como se já estivesse dentro do jogo.
- Interface proposta: Página de detalhe da habilidade no artefacto com habilidade aprendida, domínio geral e limite atual, propriedades de aperfeiçoamento adaptativo, estatísticas efetivas e feedback recente de utilização significativa. Progressão automática, sem distribuição manual de pontos de habilidade. Notificações discretas e opcionais durante a jogabilidade indicam ganhos de domínio e aperfeiçoamento relevante sem interromper a ação.
- Protótipo: A Atração Gravitacional ganha domínio geral através de aplicações significativas bem-sucedidas em combate, puzzles, corridas e exploração. Exemplos: deslocar um inimigo elegível treina força; posicionar um objeto de puzzle treina precisão; utilizar uma ancoragem válida numa corrida treina ativação/eficiência; atravessar uma distância treina alcance/estabilidade. Utilização vazia inválida não concede progressão. Na implementação futura, recompensar propriedades conforme a ação efetiva e não categorias rígidas de atividades. Todas as propriedades continuam desenvolvíveis.
- Progressão ilustrativa: Domínio geral começa em 12/100, com limite atual de 40; valores de aperfeiçoamento começam baixos e estão limitados pelo teto de domínio atual na demonstração. Ações exemplificativas concedem 2–3 de domínio geral e 1–3 de aperfeiçoamento relevante; uma exploração única simulada aumenta a reserva máxima e o teto de domínio demonstrativo. Sem acumulação de excedente assumida na demonstração; regra de retenção final em aberto. Valores, limites, conversões de estatísticas, designações e apresentação são ilustrativos, não regras de equilíbrio.
- Continuidade: Habilidades esquecidas são desbloqueadas por fragmentos cinematográficos e recordação jogável; capacidade/reserva disponível determina se é possível suportar o consumo; exploração expande capacidade antes e depois da unificação; utilização significativa desenvolve domínio e aperfeiçoamento adaptativo; invenção de habilidades inéditas reservada para depois da unificação. A demonstração interativa simula utilizações bem-sucedidas, não combate real, regeneração de recursos ou jogabilidade persistente.
- Em aberto: Curvas de progressão, validação de ações significativas, prevenção de farming, notificações, limites de domínio, fórmulas de estatísticas e apresentação numérica ou qualitativa do domínio. Nenhuma implementação do jogo autorizada.

### LOG-20261130-051 — Domínio ponderado de cinco propriedades

- Data: 2026-11-30
- Estado: Proposta em discussão.
- O utilizador propôs quatro ou cinco propriedades que evoluem todas por utilização válida, com ganhos diferenciados. Proposta: Potência, Controlo, Alcance, Eficiência e Fluidez. Exemplo de pesos de combate 5/2/1/1/1, puzzle 1/5/2/1/1, corrida 1/1/1/3/4, exploração 1/2/5/1/1, cooperação 2/3/1/2/2. Valores ilustrativos, não aprovados. Todas as propriedades aplicáveis recebem progresso, sujeito aos limites de capacidade. Domínio geral poderá ser agregado das propriedades.

### LOG-20261130-052 — Domínio de habilidades especializadas sem atividades obrigatórias

- Data: 2026-11-30
- Estado: Preocupação do utilizador e refinamento proposto; detalhes pendentes de aprovação.
- O utilizador questionou se o sistema obrigaria a utilizar habilidades em todas as atividades, considerando habilidades exclusivas de combate ou puzzles.
- Proposta: Cada habilidade deve poder atingir o domínio máximo de todas as suas propriedades aplicáveis utilizando-a apenas numa finalidade válida, sem requisitos de atividades distintas. Todas as utilizações significativas concedem progresso positivo às propriedades aplicáveis ainda abaixo do limite. Ponderar ganhos pela ação efetiva e natureza da habilidade, não exigir categorias de atividades. Quando uma propriedade não tem significado para uma habilidade, não criar uma estatística artificial nem penalizar o domínio geral pela sua ausência.
- Exemplo: Esmagamento Gravitacional pode desenvolver todas as propriedades pelo combate; Reconstrução de Matéria pode fazê-lo pelos puzzles. Ganhos exemplificativos, não regras numéricas. Proposta de redistribuir ganhos de propriedades já no limite pelas restantes propriedades aplicáveis, sem exceder os limites atuais. Preservar prevenção de abuso, capacidade e progressão narrativa.
- Em aberto: Cinco nomes definitivos, ponderações, redistribuição, agregação e fórmulas. Nenhuma implementação autorizada.

### LOG-20261130-053 — Proposta de três pilares de domínio

- Data: 2026-11-30
- Estado: Preocupação do utilizador e simplificação proposta; não aprovada.
- O utilizador compreende Potência, Controlo e Eficiência, mas questiona Alcance e Fluidez como propriedades independentes de domínio.
- Refinamento proposto: Três pilares comuns de domínio: Potência (dano, força, intensidade e resistência dos efeitos); Controlo (precisão, estabilidade, alcance controlável e execução quando aplicável); Eficiência (consumo de poder e aproveitamento dos recursos). Alcance e velocidade de ativação permanecem estatísticas específicas das habilidades, em vez de pilares universais independentes. Associar melhorias à natureza de cada habilidade, sem inventar estatísticas irrelevantes nem melhorar automaticamente todas as estatísticas.
- Todas as utilizações significativas deverão desenvolver todos os pilares aplicáveis com ganhos positivos e potencialmente ponderados de forma diferente; sem atividades obrigatórias, incluindo para habilidades especializadas. Preservar limites de capacidade e prevenção de abuso. Ponderações, redistribuição, associação de estatísticas e cálculo do domínio geral permanecem em aberto. Nenhuma implementação autorizada.

### LOG-20261130-054 — Visualização triangular do domínio

- Data: 2026-11-30
- Estado: Direção visual proposta pelo utilizador; demonstração interativa, sem aprovação definitiva da interface ou regras numéricas.
- Proposta do utilizador: Representar os três pilares de domínio das habilidades através de um triângulo.
- Interface proposta: Triângulo radar de três eixos com progresso independente em direção aos vértices Potência, Controlo e Eficiência; o polígono preenchido expande-se com o domínio. Não é uma distribuição de soma fixa: os três pilares podem atingir os respetivos máximos. Mostrar opcionalmente domínio geral agregado (média aritmética apenas na demonstração).
- Exemplo interativo: Atração Gravitacional começa com valores ilustrativos 25/15/20 de 100. Combate acrescenta 5/3/2, puzzle 2/5/3, corrida 2/3/5 e exploração 3/4/3. Cada aplicação válida desenvolve os três pilares, privilegiando propriedades diferentes. A demonstração limita a 100; limites efetivos relacionados com capacidade, ponderações, redistribuição, associação de estatísticas e fórmulas permanecem por definir. Sem categorias de atividades obrigatórias, incluindo habilidades especializadas. A demonstração não simula consumo de poder nem jogabilidade real.
- Feedback visual proposto: O triângulo expande-se na direção do pilar mais desenvolvido e fica totalmente preenchido quando todos são dominados. Considerar mostrar separadamente o limite atual relacionado com a capacidade na interface final.
- Nenhuma implementação autorizada.

### LOG-20261130-055 — Designações abrangentes dos pilares e apresentação de efeitos

- Data: 2026-11-30
- Estado: Esclarecimento do utilizador e proposta revista; nenhum novo pilar ou interface aprovado.
- O utilizador esclareceu que não pretendia eliminar Alcance e Fluidez; os nomes não tinham a abrangência de Potência, Controlo e Eficiência. Não está convencido pelo triângulo e questiona como apresentar efeitos e recargas.
- Cinco pilares abrangentes propostos: Potência (dano, força, intensidade, resistência, cura); Controlo (precisão, estabilidade, seleção de alvos, direção); Eficiência (consumo inicial e contínuo); Projeção (alcance, área de efeito, quantidade de alvos); Ritmo (recarga, ativação, duração, frequência dos efeitos). Associar apenas estatísticas aplicáveis; um efeito instantâneo não precisa de ganhar duração. Designações e associações exatas em aberto.
- Interface alternativa proposta: Cinco indicadores de domínio e painel de estatísticas reais e efeitos individuais, mostrando valores base/atuais e o pilar que influencia cada um. Apresentar parâmetros específicos dos efeitos, como magnitude, raio, duração e recarga quando aplicáveis; efeitos são comportamentos, não necessariamente pilares de domínio separados. Todas as utilizações válidas desenvolvem todos os pilares aplicáveis com ganhos ponderados, sem categorias de atividades obrigatórias. Preservar limites aprovados de capacidade e independência entre conhecimento e execução. Valores e apresentação ilustrativos. Nenhuma implementação autorizada.

### LOG-20261130-056 — Refinamento dos nomes dos pilares de domínio

- Data: 2026-11-30
- Estado: Recomendação solicitada pelo utilizador; não aprovada.
- Nomes propostos: Potência, Controlo, Eficiência, Amplitude e Cadência.
- Amplitude substitui Projeção para abranger alcance, área e quantidade de alvos sem implicar projéteis ou deslocação. Cadência substitui Ritmo para representar recarga, velocidade de ativação e frequência dos efeitos.
- A duração dos efeitos poderá pertencer ao Controlo quando representa a manutenção de um efeito estável. A associação exata das estatísticas depende da habilidade; evitar contabilização dupla ou estatísticas artificiais.
- Mantêm-se os princípios de domínio já aprovados. Os cinco nomes e a interface continuam pendentes de aprovação. Nenhuma implementação autorizada.

### LOG-20261130-057 — Aprovação dos cinco pilares de domínio

- Data: 2026-11-30
- Estado: Aprovado pelo utilizador.
- Evidência: O utilizador respondeu «Concordo» à recomendação de LOG-20261130-056.
- Decisão: Potência, Controlo, Eficiência, Amplitude e Cadência são os cinco pilares. Potência regula magnitude; Controlo regula precisão, estabilidade, direção, seleção e potencialmente duração; Eficiência regula consumo; Amplitude regula alcance, área e quantidade de alvos; Cadência regula recarga, ativação e frequência.
- Manter evolução significativa e adaptativa de todos os pilares aplicáveis, sem atividades obrigatórias. Associações específicas, fórmulas, ponderações, redistribuição, tetos e interface por definir. Valores demonstrativos não definitivos.

### LOG-20261130-058 — Consolidação da base de aprendizagem e evolução

- Data: 2026-11-30
- Estado: Utilizador considera a base de obtenção e evolução das habilidades suficientemente desenvolvida.
- Mantêm-se as decisões aprovadas: fragmentos cinematográficos, aprendizagem jogável, domínio pela utilização, cinco pilares, aperfeiçoamento adaptativo, capacidade pela exploração e independência entre conhecimento e execução.
- Recomendação: Adiar fórmulas, valores e ritmo de evolução para a fase de equilíbrio das habilidades concretas. Próxima discussão proposta: funcionamento da utilização, consumo, recarga e recuperação da reserva. Nenhuma nova regra numérica aprovada nem implementação autorizada.

### LOG-20261130-059 — Génese do Poder: criação experimental de habilidades

- Data: 2026-11-30
- Estado: Proposta exploratória solicitada pelo utilizador; não aprovada.
- Objetivo: Criar um sistema distintivo de invenção de habilidades após a unificação, evitando reduzir a criação a gemas, modificadores ou receitas de menu. Não constitui prova de originalidade mundial.
- Proposta: O jogador experimenta poderes já aprendidos e dominados no mundo; o artefacto regista uma interação causal válida e permite reproduzi-la, aperfeiçoá-la e estabilizá-la como habilidade nova. A criação requer demonstração prática, não mera sequência de botões ou gravação de uma macro. Comportamentos compostos devem resultar de regras de interação compatíveis e limitadas.
- Exemplo ilustrativo: Atração concentra objetos, Esmagamento comprime-os, Repulsão liberta-os; o artefacto deteta uma interação candidata, denominada Colapso Balístico. O jogador testa condições, alvo, direção e intensidade; a técnica estabilizada reproduz o comportamento, sujeita à existência de matéria compatível, custo, recarga e limites de potência. O catálogo de poderes continua por aprovar.
- Ciclo proposto: Experimentar, reconhecer interação, reproduzir, estabilizar e nomear, usar e desenvolver os cinco pilares. Não transferir automaticamente todo o domínio das habilidades de origem; definir domínio inicial e relação com pré-requisitos. A nova técnica não precisa de fragmentos de memória, pois não existia no passado.
- Limites propostos: Execução depende do consumo efetivo e reserva disponível, sem novo requisito separado de capacidade de desbloqueio; criação pode revelar técnica ainda incomportável. Compatibilidade, complexidade finita, custos, recargas e regras autoritativas impedem efeitos arbitrários, duplicação, ciclos infinitos e macros. Disponibilizar experimentação segura e pistas sem obrigar a repetição cega.
- Extensão coletiva: Jogadores poderão experimentar interações entre artefactos, estabilizar uma técnica partilhada e executá-la com contribuições reais e sincronização dos participantes; técnicas supremas mantêm desgaste. Não substituir independência individual nem tornar quatro jogadores obrigatórios.
- Em aberto: Reconhecimento, interface, grau de liberdade, processo de estabilização, condições, equilíbrio, persistência e criação coletiva. Nenhuma implementação autorizada.

### LOG-20261130-060 — Combinação e fusão de habilidades

- Data: 2026-11-30
- Estado: Questão do utilizador e distinção exploratória; nenhuma nova mecânica aprovada.
- O utilizador pergunta se criar habilidades significa juntar habilidades existentes numa só, como um combo.
- Distinção proposta: Um combo sequencial executa habilidades existentes consecutivamente através de uma ativação; uma fusão cria um novo comportamento composto através de efeitos compatíveis que interagem. Ambos são candidatos à criação pós-unificação, recomendando-se a fusão como direção mais distintiva.
- Fusão ilustrativa: Atração + Esmagamento cria uma prisão gravitacional que atrai e comprime continuamente alvos suscetíveis, em vez de executar duas ativações separadas. A adição de um efeito compatível de repulsão poderá produzir uma libertação subsequente. Exemplos não constituem habilidades aprovadas.
- Limites propostos: Comportamento emergente significativo, sem acumulação automática de todas as estatísticas de origem; custos, recargas e domínio compostos sujeitos a equilíbrio. Preservar cinco pilares, requisitos de reserva, combate independente e desgaste supremo. Uma técnica criada poderá ter domínio próprio; transferência do domínio de origem em aberto.
- Em aberto: Se serão suportados combos, fusão simultânea e outras formas de invenção; se a composição será sequencial, simultânea, condicional ou configurável; como evitar reduzir o sistema a macros ou receitas predefinidas. Nenhuma implementação autorizada.

### LOG-20261130-061 — Características fundamentais do poder desbloqueadas após a unificação

- Data: 2026-11-30
- Estado: Proposta de design originada pelo utilizador; mecânicas detalhadas pendentes de aprovação.
- O utilizador propõe desbloquear características do poder do artefacto após a unificação e recuperação do conhecimento original completo, permitindo criar habilidades através dessas características.
- Distinção proposta: Antes da unificação, as memórias ensinam habilidades esquecidas completas; depois, a compreensão do artefacto permite aceder aos princípios fundamentais do poder para invenção, sem exigir combinar habilidades completas existentes. Continua a ser possível adquirir novo conhecimento. A capacidade continua a evoluir independentemente e o consumo efetivo regula a execução.
- Princípios ilustrativos da Gravidade: Atração, Repulsão, Compressão, Inversão, Intensificação e Anulação. São princípios candidatos, não uma lista aprovada de artefactos ou habilidades.
- Estrutura de criação proposta: Selecionar características de poder compatíveis, manifestação (p. ex., ponto, campo, projétil, próprio), seleção de alvos e comportamento (p. ex., instantâneo, sustentado, condicionado), configurando parâmetros aplicáveis dentro de regras limitadas. Exemplo: inversão + campo + efeito sustentado produz um campo de gravidade invertida conforme direção e intensidade; atração + intensificação + ponto + ativação condicionada produz uma armadilha gravitacional. São exemplos, não receitas obrigatórias. Sem efeitos arbitrários fora do domínio do artefacto.
- Teste e estabilização propostos: Prototipar e testar comportamento efetivo, determinar consumo/recarga e equilíbrio, guardar e nomear uma habilidade inédita com domínio independente segundo os cinco pilares aprovados. Evitar variantes redundantes, complexidade ilimitada e mera automatização por macros. Não recuperar memórias para habilidades que nunca existiram. Interface, características exatas, compatibilidade, liberdade de parâmetros, custos, requisitos de criação e extensão coletiva em aberto.
- Nenhuma implementação do jogo autorizada; originalidade mundial não estabelecida.

### LOG-20261130-062 — Génese: criação demonstrativa de leis de poder localizadas

- Data: 2026-11-30
- Estado: Proposta exploratória em resposta ao pedido de um sistema distintivo; não aprovada.
- Pesquisa: Mages of Mystralia já oferece criação de feitiços por runas (https://blog.playstation.com/?p=185848); o seu diretor refere CodeSpells como referência de comportamentos programáveis (https://www.gamedeveloper.com/design/creative-process-of-a-procedural-spell-crafting-system). Magyk Physik descreve interações físicas emergentes e criação de feitiços (https://dliz.itch.io/magyk-physik). Comparação limitada, sem estabelecer originalidade mundial.
- Proposta: Após a unificação, utilizar características fundamentais desbloqueadas do artefacto num espaço experimental jogável e controlado para demonstrar regras causais localizadas. Capturar uma condição, um comportamento do poder e a relação pretendida com o mundo, não gravar macros de botões nem selecionar receitas de habilidades completas. O artefacto propõe uma regra executável limitada; o jogador confirma ou corrige a generalização e testa-a em cenários diferentes. Sem inferência arbitrária automática ou exigência de IA; utilizar primitivas suportadas de eventos, alvos, relações e efeitos.
- Exemplo ilustrativo Arsenal Orbital: objetos elegíveis que entram numa região são atraídos; objetos próximos entram em órbita; reativação liberta os objetos efetivamente capturados na direção escolhida. Depende de matéria compatível real, limites de alvos, poder, recarga e restrições. Alterar direção, raio ou condição altera comportamento, não apenas dano. Órbita é comportamento candidato da Gravidade, não catálogo aprovado.
- Direção de interface: Demonstrar, pré-visualizar a relação causal interpretada em linguagem simples, modificar ou rejeitar, validar num cenário alternativo, estabilizar e nomear. Sem receitas rígidas obrigatórias, repetição excessiva ou conhecimentos de programação. Preservar cinco pilares, independência da reserva e conhecimento, progressão pós-unificação, complexidade limitada e extensão coletiva.
- Em aberto: Prioridade entre criação demonstrativa e editor visual, vocabulário de primitivas e interpretação, experiência de captura/teste, equilíbrio e sincronização multijogador. Originalidade é objetivo de design, não afirmação universal verificada. Nenhuma implementação autorizada.

### LOG-20261130-063 — Proposta acessível de escultura de poder

- Data: 2026-11-30
- Estado: Preocupação do utilizador com complexidade; conceito alternativo proposto, não aprovado.
- O utilizador afirma que a criação deve integrar-se num jogo didático e simples, sem complexidade excessiva. A demonstração anterior de leis causais não é uma decisão fechada.
- Proposta: Escultura de Poder (Power Shaping), manipulação visual direta de uma característica fundamental desbloqueada num espaço de pré-visualização jogável, com três passos: escolher a característica, moldar a forma/direção/movimento, testar e guardar. Sem lógica condicional escrita pelo jogador, programação, demonstrações repetitivas obrigatórias ou árvores extensas de modificadores.
- Interação ilustrativa: escolher atração gravitacional, posicionar um campo e ajustar o raio ou mover o centro ao longo de uma trajetória curta, visualizando a reação de objetos elegíveis. Diferentes formas/movimentos produzem comportamentos diferentes através da mesma característica, em vez de combinar automaticamente habilidades completas existentes. Limitar formas, parâmetros, interações e complexidade suportados. Apresentar imediatamente consumo e recarga de forma legível e disponibilizar controlos acessíveis; mecânicas exatas por definir.
- Preservar a direção proposta pelo utilizador de acesso às características fundamentais após a unificação, os cinco pilares aprovados, independência da capacidade e conhecimento e progressão pela utilização significativa. Criação coletiva em aberto. A originalidade não está comprovada; manipulação direta e modelação de feitiços têm precedentes. Nenhuma implementação autorizada.

### LOG-20261130-064 — Desenho e descrição como meios de criação

- Data: 2026-11-30
- Estado: Alternativas propostas pelo utilizador, em discussão.
- O utilizador sugere criar habilidades por desenho ou por descrição da intenção. A resposta anterior propôs desenho guiado de forma e comportamento, mas não houve aprovação. Evitar exigir perícia artística, programação ou interpretação arbitrária de texto. O exemplo posterior do utilizador revela que uma única forma e comportamento não chegam para técnicas com várias fases.

### LOG-20261130-065 — Coreografia visual de poderes e descrição opcional

- Data: 2026-11-30
- Estado: Proposta exploratória; não aprovada.
- Exemplo fornecido pelo utilizador: juntar os inimigos no ar, lançá-los contra o chão para causar dano e repelir os inimigos circundantes.
- Proposta: representar uma habilidade como uma sequência curta de movimentos dos alvos num cenário visual (coreografia), em vez de desenhar apenas uma forma estática. Desenhar setas de convergência e elevação, depois descida/impacto e expansão radial. O artefacto interpreta gestos suportados em primitivas compatíveis, apresenta uma pré-visualização e permite corrigir a interpretação. A descrição em linguagem natural poderá ser uma entrada alternativa opcional para produzir a mesma representação visual editável; não executar texto livre nem exigir IA generativa. Se adotada, a interpretação de texto precisa de confirmação e validação por regras.
- Preservar liberdade para combinar características fundamentais desbloqueadas após a unificação, sem exigir habilidades completas preexistentes ou receitas fixas. A representação visual esconde a lógica técnica; limitar complexidade, duração, alvos e efeitos segundo regras autoritativas. Dano de impacto e repulsão de alvos circundantes são efeitos ilustrativos sujeitos a suscetibilidade e equilíbrio; não garantir controlo sobre todos os inimigos.
- Exemplo de nome: Cataclismo Gravitacional (provisório). Consumo, recarga e cinco pilares continuam a aplicar-se; conhecimento independente da capacidade. Interface, reconhecimento de gestos, descrição opcional, número de fases e regras de composição por definir. Originalidade mundial não estabelecida. Nenhuma implementação autorizada.

### LOG-20261130-066 — Estúdio de Poder e implementação viável de criação visual

- Data: 2026-11-30
- Estado: O utilizador questiona viabilidade prática e facilidade de criação dentro do jogo; abordagem proposta, não aprovada nem implementada.
- Proposta: Estúdio de Poder dentro do jogo, desbloqueado após unificação e recuperação do conhecimento original. Um cenário 3D controlado com alvos de treino permite selecionar alvos/área, manipular o movimento pretendido por gestos limitados ou controlos de arrasto, pré-visualizar uma sequência curta, desfazer/editar, testar e guardar. Para acessibilidade, oferecer controlos guiados equivalentes, sem exigir desenhos livres precisos. Usar vistas superior/lateral ou controlos explícitos de altura para evitar ambiguidades de profundidade 3D.
- Exemplo do utilizador: Selecionar uma área, desenhar/arrastar alvos para um ponto elevado, arrastar o grupo capturado para baixo e desenhar expansão radial no impacto. Interpretar como primitivas gravitacionais compatíveis e limitadas: juntar/elevar, impacto descendente com dano e repulsão a partir do local de impacto. A execução real corresponde a uma habilidade criada, com alvos elegíveis e posições reais; imunidades/resistências e outras regras do mundo mantêm-se.
- Viabilidade técnica: Converter gestos suportados em descritores tipados de ações/efeitos, âmbitos explícitos de alvos, fases ordenadas e parâmetros limitados. Validar características desbloqueadas e compatibilidade, calcular consumos/recargas propostos por regras determinísticas de equilíbrio, pré-visualizar através da mesma lógica de execução e guardar uma definição versionada da habilidade, não scripts arbitrários. Em multijogador, validar definições e executar de forma autoritativa. Descrição opcional em linguagem natural poderá traduzir para a mesma representação limitada, sujeita a confirmação/validação; o protótipo principal não exige IA externa nem linguagem ilimitada.
- Experiência de utilização: Fluxo simples criar/testar/guardar, consumo e recarga automáticos, erros claros e edição limitada; habilidades criadas recebem os cinco pilares. Capacidade determina possibilidade de execução, não conhecimento; o estúdio pode usar contexto de teste separado sem conceder progressão real de recursos. Não prometer comportamentos ilimitados nem física arbitrária. Demonstração conceptual, não jogo 3D funcional.
- Protótipo mínimo sugerido: Um artefacto candidato, seleção de área, três gestos de movimento suportados e efeitos de impacto/radiais, uma habilidade gerada deterministicamente, pré-visualização e gravação; avaliar facilidade, robustez, multijogador e extensibilidade antes de expandir. Esforço real, reconhecimento de gestos, controlos de plataforma, efeitos visuais e equilíbrio exigem prototipagem. Originalidade não verificada. Nenhuma implementação autorizada.

### LOG-20261130-067 — Criação de habilidades por linguagem natural

- Data: 2026-11-30
- Estado: O utilizador considera a descrição potencialmente mais fácil; proposta em discussão.
- Proposta: Após a unificação, descrever por texto ou opcionalmente voz a habilidade pretendida; interpretar em dados estruturados limitados às características desbloqueadas, apresentar fases e pré-visualização, calcular consumo e recarga deterministicamente, permitir refinamento e guardar após confirmação. IA opcional nunca executa código arbitrário nem decide o equilíbrio; validação autoritativa multijogador. Custos, latência, privacidade, interpretação, localização e alternativa offline por definir. Nenhuma implementação autorizada.

### LOG-20261130-068 — Comunicação com o artefacto e mistério da sua origem

- Data: 2026-11-30
- Estado: Proposta narrativa originada pelo utilizador, em discussão; detalhes não aprovados.
- O utilizador propõe começar a comunicar com o artefacto e utilizar essa comunicação para contar a história da sua origem. Liga a descrição de habilidades à narrativa pós-unificação, em vez de um editor descontextualizado.
- Proposta: Durante a Fragmentação, recuperar conhecimento original e perceber sinais graduais de comunicação; após a unificação, estabelecer diálogo consciente com o artefacto. Conversar para explorar a sua origem e intenções de criação, testar e aperfeiçoar habilidades. A identidade, personalidade e natureza da consciência (entidade, memória ou outra) não estão decididas.
- Proposta narrativa: A origem dos artefactos celestiais e a razão da cápsula conjunta constituem mistério da segunda era; cada artefacto poderá conhecer partes complementares da história, reveladas por exploração e acontecimentos, incentivando cooperação sem exigir quatro jogadores. Não substituir o mistério por exposição imediata nem fixar origem, criadores ou finalidade ainda.
- Separar diálogo de criação (tradução de intenções para definições validadas) e diálogo narrativo (factos e revelações controlados pelo estado da campanha, sem invenção de cânone ou antecipação de spoilers). Texto como opção básica; voz opcional, não exigida. IA, implementação, custos, acesso offline e regras de diálogo por definir. Nenhuma implementação autorizada.

### LOG-20261130-069 — Origem desconhecida dos artefactos sem repetição da campanha de memórias

- Data: 2026-11-30
- Estado: O utilizador favorece a opção E, incluindo a possibilidade de os próprios artefactos desconhecerem a sua origem; manifesta preocupação com a repetição da primeira era. Mecânicas de descoberta diferenciadas propostas, pendentes de aprovação.
- Direção do utilizador: Manter inicialmente desconhecida a natureza e origem dos artefactos, potencialmente até para os próprios artefactos, que poderão recuperar conhecimento progressivamente.
- Solução proposta: Diferenciar as duas eras mecanicamente e narrativamente. A Fragmentação centra-se na recuperação das memórias pessoais e habilidades esquecidas dos jogadores. A Unificação centra-se na invenção, investigação com os artefactos conscientes e descoberta através de evidências presentes, em vez de um segundo ciclo obrigatório de recolha de fragmentos de memória.
- Evidências ilustrativas: Estruturas antigas, tecnologia desconhecida, inscrições, comunicação entre artefactos e encontros com entidades ou outros artefactos desconhecidos. As reações e hipóteses dos artefactos poderão evoluir com as descobertas. Estes exemplos não estabelecem a origem, os criadores, a existência de uma civilização específica nem o cânone final.
- Recordações ocasionais dos artefactos poderão continuar como recurso narrativo, sem constituir um segundo sistema principal de progressão por fragmentos. Mecânicas exatas de descoberta, diálogo e narrativa em aberto. Nenhuma implementação autorizada.

### LOG-20261130-070 — Regresso ao local da cápsula celestial

- Data: 2026-11-30
- Estado: Proposta narrativa originada pelo utilizador; revelações específicas em aberto.
- O utilizador propõe regressar ao local onde os artefactos foram originalmente encontrados para investigar a sua origem.
- Direção narrativa proposta: Após a unificação e o estabelecimento da comunicação consciente, os amigos regressam ao local original da queda/descoberta da cápsula celestial. Os artefactos conseguem agora reagir ou interagir com a cápsula ou os seus vestígios, originando uma investigação nova em vez de repetir o ciclo de fragmentos de memória da primeira era.
- Possibilidades ilustrativas: Registos incompletos da viagem, indícios de outros artefactos, possível local de partida, tecnologia sensível à combinação dos poderes ou indícios de que a chegada não foi acidental. Nenhuma destas possibilidades estabelece cânone definitivo, existência de outros artefactos, criadores, finalidade da cápsula ou intencionalidade da chegada.
- Preservar o mistério da natureza dos artefactos e o seu conhecimento potencialmente incompleto. O estado e acesso ao local após a unificação, as descobertas concretas e a narrativa subsequente permanecem em aberto. Nenhuma implementação autorizada.

### LOG-20261130-071 — Expansão para além do mundo original

- Data: 2026-11-30
- Estado: Possibilidade originada pelo utilizador; âmbito e implementação não aprovados.
- O utilizador propõe criar outros mundos após a história existente.
- Direção proposta: A investigação da cápsula celestial e da origem dos artefactos após a unificação poderá eventualmente permitir viajar para mundos verdadeiramente distintos das dimensões fragmentadas do mundo original. Poderá sustentar uma terceira era narrativa ou expansões futuras, sem terminar a progressão na unificação.
- Possibilidades ilustrativas: regras ambientais, ecossistemas, criaturas, bosses, puzzles, corridas, civilizações, fontes únicas de capacidade e novas aplicações dos poderes existentes e inventados. Preservar a utilidade dos artefactos e habilidades existentes; não exigir reiniciar a progressão nem fragmentar novamente o mundo original.
- Âmbito proposto: Manter o mundo unificado original relevante e revisitável, introduzir novos mundos progressivamente sem os tornar requisito de lançamento. Mecanismo de viagem, quantidade de mundos, história, compatibilidade, progressão e modelo de expansão em aberto. Nenhuma implementação autorizada.

### LOG-20261130-072 — Expansão multijogador futura para além do cooperativo de quatro jogadores

- Data: 2026-11-30
- Estado: O utilizador concorda com a expansão para outros mundos e propõe ultrapassar o cooperativo nessa expansão. Modelo multijogador específico não aprovado.
- Preservar a campanha original e a unificação como experiências cooperativas para até quatro jogadores. Os mundos futuros poderão permitir encontros entre grupos de campanhas distintas, mantendo os artefactos, habilidades inventadas e progressão. Mundo partilhado ou multijogador persistente é uma possibilidade, não um compromisso aprovado de MMO.
- Abordagem proposta: Campanhas originais instanciadas e estados de mundo individuais/de grupo, centros sociais partilhados opcionais e expedições entre grupos nos mundos da expansão, com encontros e eventos maiores quando apropriado. Possibilidade narrativa: encontrar outros portadores de artefactos; não constitui cânone definitivo. A exclusividade de artefactos dentro de uma campanha não deverá implicar automaticamente exclusividade entre grupos independentes.
- Em aberto: Limites de jogadores, persistência, matchmaking, sistemas sociais, economia, PvP, duplicação de artefactos entre grupos, gestão de mundos reunificados divergentes, compatibilidade da progressão e infraestrutura. Preparar arquitetura extensível sem exigir infraestrutura integral de MMO nem aumentar o âmbito do lançamento. Nenhuma implementação autorizada.

### LOG-20261130-073 — Um a quatro jogadores inicialmente; multijogador maior no futuro

- Data: 2026-11-30
- Estado: O utilizador propõe alargar a campanha original a 1–4 jogadores e aumentar significativamente a participação posteriormente; mecânicas individuais e de expansão em aberto.
- Direção: Suportar jogo individual e campanhas cooperativas de dois, três ou quatro jogadores durante a Fragmentação e Unificação. Expansões futuras para outros mundos poderão suportar números substancialmente superiores e encontros entre grupos; sem limite exato ou compromisso de MMO.
- Preservar a identidade de mundos separados e convergência. O jogo individual necessita de solução própria, como atravessar progressivamente dimensões fragmentadas adicionais, em vez de eliminar a Fragmentação. Quantidade de dimensões, posse de artefactos, narrativa individual, adaptação da técnica suprema, puzzles, corridas, combate e alterações de tamanho do grupo exigem aprofundamento. A tabela ilustrativa de um mundo atribuído e um artefacto por participante não estabelece a quantidade total de dimensões no modo individual.
- Adaptar dificuldade e mecânicas à participação, não apenas a vida dos inimigos. Preparar extensibilidade sem exigir multijogador de grande escala no lançamento. Nenhuma implementação autorizada.

### LOG-20261130-074 — Reavaliação do número mínimo de participantes na campanha

- Data: 2026-11-30
- Estado: O utilizador reabre a proposta de campanha individual, principalmente devido às habilidades coletivas; mínimo definitivo não aprovado.
- Recomendação: Manter 2–4 jogadores na campanha original de Fragmentação e Unificação, preservando mundos interdependentes, criação coletiva de habilidades, técnica suprema original e puzzles cooperativos. Uma adaptação individual integral exigiria soluções narrativas e mecânicas distintas e poderia diluir a identidade cooperativa.
- Proposta alternativa: Permitir exploração, treino, domínio e atividades pessoais individuais numa campanha cooperativa existente quando as dependências do mundo e progressão o permitirem; exigir os participantes relevantes para marcos partilhados e técnicas coletivas. Regras de participantes offline, progressão partilhada, alterações de grupo e reconexão em aberto. Nenhum companheiro IA ou substituto individual de poderes coletivos aprovado.
- Mantém-se a direção aceite de expansão multijogador futura de maior dimensão, com limites e modelo em aberto. Modo individual autónomo ou acesso individual à expansão continuam por decidir. Nenhuma implementação autorizada.

### LOG-20261130-075 — Aprovação da campanha cooperativa de dois a quatro jogadores

- Data: 2026-11-30
- Estado: Aprovado pelo utilizador («Concordo») em resposta a LOG-20261130-074 e à distinção proposta entre campanha e atividades individuais.
- Decisão: Campanha original de Fragmentação e Unificação para 2–4 jogadores, sem campanha individual autónoma. Substitui a proposta de campanha de 1–4 participantes de LOG-20261130-073. Os jogadores podem realizar atividades individuais dentro de uma campanha cooperativa existente quando os amigos estão offline, conforme a disponibilidade de atividades pessoais e as dependências do mundo. Preservar marcos narrativos cooperativos, puzzles interdimensionais, criação coletiva e técnicas supremas, incluindo a unificação. Exploração, treino, domínio, obtenção de capacidade, puzzles adequados, combate, bosses e criação individual poderão estar disponíveis quando as dependências o permitirem.
- Expansões futuras para outros mundos poderão suportar mais de quatro jogadores; limites exatos e modelo multijogador por definir.
- Em aberto: Progressão offline, marcos partilhados, sincronização de recompensas, alojamento da campanha, composição do grupo e reconexão. Nenhuma implementação autorizada.

### LOG-20261130-076 — Progressão narrativa individual após a unificação

- Data: 2026-11-30
- Estado: Alteração indicada pelo utilizador a LOG-20261130-075.
- Decisão: A Fragmentação e o marco original de unificação exigem uma campanha cooperativa de 2–4 jogadores. Após a unificação, um participante pode continuar a história sozinho ou em cooperativo até quatro jogadores. Substitui a restrição de cooperativo obrigatório na segunda era, mantendo o requisito da campanha inicial.
- Preservar exploração individual, evolução da capacidade, domínio, invenção de habilidades e investigação da origem dos artefactos após a unificação. Habilidades coletivas e atividades especificamente cooperativas continuam a exigir os participantes relevantes; conceber a história principal da segunda era para que essas atividades não impeçam permanentemente a progressão individual.
- Expansões futuras mantêm a direção aceite de maior participação multijogador; acesso individual como continuidade proposta, com limites exatos e requisitos das atividades em aberto.
- Em aberto: Estado narrativo individual versus partilhado, gestão de participantes ausentes e descobertas divergentes, recompensas, alojamento e sincronização. Nenhuma implementação autorizada.

### LOG-20261130-077 — Confirmação da cooperação opcional após a unificação

- Data: 2026-11-30
- Estado: O utilizador confirma a justificação de LOG-20261130-076.
- Decisão: A cooperação obrigatória durante a Fragmentação justifica-se pela interdependência dos mundos separados e pela técnica original de unificação. Após a unificação, a cooperação é opcional para a progressão da história principal; os jogadores podem continuar sozinhos ou em conjunto.
- Habilidades coletivas e atividades explicitamente cooperativas mantêm os respetivos requisitos de participantes. Exploração individual, progressão do artefacto e invenção individual de habilidades continuam disponíveis após a unificação.
- Direção de equilíbrio proposta: Os encontros da história principal após a unificação adaptam-se ao número de participantes sem exigir habilidades coletivas. Encontros cooperativos opcionais poderão manter mecânicas próprias. Design exato dos encontros e sincronização da progressão narrativa independente em aberto. Nenhuma implementação autorizada.

### LOG-20261130-078 — Progressão narrativa individual após a unificação

- Data: 2026-11-30
- Estado: O utilizador confirma a progressão individual após a unificação.
- Decisão: Após a unificação, a progressão narrativa pertence individualmente a cada jogador, mesmo quando joga em cooperativo. Os jogadores podem avançar a ritmos diferentes sem esperar pelos amigos. Preservar conhecimento e capacidade do artefacto, domínio e invenção individual de habilidades. As habilidades coletivas mantêm os requisitos de participantes.
- Consequência proposta: Jogadores em fases narrativas diferentes poderão voltar a reunir-se sem reiniciar o progresso pessoal. Preservar a origem comum do mundo reunificado da campanha; seleção do estado do mundo, repetição, prevenção de spoilers, crédito de missões, progressão das habilidades coletivas e sincronização continuam por definir.
- Não altera a campanha cooperativa obrigatória de 2–4 jogadores durante a Fragmentação. Nenhuma implementação autorizada.

### LOG-20261130-079 — Proteção contra transporte de jogadores e elegibilidade individual de recompensas

- Data: 2026-11-30
- Estado: Requisito do utilizador de impedir amigos mais avançados de transportarem jogadores menos avançados para recompensas superiores; solução detalhada proposta, não aprovada.
- Solução proposta: Separar participação de elegibilidade para recompensas. Avaliar marcos narrativos pessoais, conteúdos desbloqueados e pré-requisitos relevantes, não a progressão do anfitrião, poder do grupo ou nível do inimigo. Não conceder fontes únicas avançadas de capacidade, memórias, recompensas exclusivas de bosses ou desbloqueios narrativos antes da elegibilidade pessoal. Uma conclusão inelegível não consome a recompensa única nem conta como conclusão do pré-requisito; o jogador pode obtê-la posteriormente quando elegível.
- Direção cooperativa recomendada: Permitir que amigos avançados entrem em conteúdo menos avançado com sincronização descendente temporária do poder efetivo, efeitos e habilidades disponíveis quando necessário, mantendo domínio e capacidade permanentes. Conteúdo avançado pode ser restringido quando necessário para prevenir spoilers ou contornar progressão. Quando acessível, participantes inelegíveis recebem apenas recompensas de participação adequadas e limitadas ou nenhuma, sem permitir farming acelerado de conteúdo superior. Regras de contribuição e prevenção de AFK propostas, sem exigir dano de funções de suporte.
- As regras individuais de recompensas deverão aplicar-se também a futuras transferências, trocas ou recompensas partilhadas caso tais sistemas existam. Não introduzir níveis tradicionais de personagem como decisão aprovada; os exemplos numéricos são escalões ilustrativos de progressão.
- Preservar progressão narrativa individual após a unificação, cooperativo opcional, fontes únicas de capacidade, cinco pilares de domínio e execução de habilidades dependente do consumo efetivo. Requisitos exatos, fórmulas de sincronização, recompensas de mentoria e categorias de recompensas em aberto. Nenhuma implementação autorizada.

### LOG-20261130-080 — Aprovação da proteção da progressão individual

- Data: 2026-11-30
- Estado: Aprovado pelo utilizador («Concordo») em resposta a LOG-20261130-079.
- Decisão: Elegibilidade individual de recompensas, sincronização descendente temporária do poder, prevenção de desbloqueios prematuros e recompensas superiores por transporte de amigos, participação significativa e proteção contra AFK, preservação das recompensas únicas até existir elegibilidade e proteção contra abuso de trocas caso exista comércio.
- Avaliar a elegibilidade pelo progresso e pré-requisitos próprios de cada jogador. Amigos avançados podem ajudar em conteúdo menos avançado com poder efetivo temporariamente ajustado; preservar a progressão permanente. A conclusão inelegível não consome recompensas únicas.
- Recompensas opcionais de mentoria/cosméticas continuam como possibilidade, não como sistema de recompensas definitivo. Fórmulas de sincronização, requisitos de elegibilidade, regras de contribuição e categorias de recompensas por definir. Nenhuma escala tradicional de níveis aprovada. Nenhuma implementação autorizada.

### LOG-20261130-081 — Estados de desafio do mundo por Ressonância Dimensional

- Data: 2026-11-30
- Estado: O utilizador solicita um sistema distintivo de diferenciação dos níveis de mundo; proposta exploratória, não aprovada.
- Nome proposto: Ressonância Dimensional. Substituir designações puramente numéricas de dificuldade por estados qualitativos que alteram a interação entre ambiente, encontros e poderes dos artefactos, não apenas vida e dano dos inimigos. Estados ilustrativos: Estável, Oscilante, Ressonante, Dissonante e Transcendente. Designações e quantidade provisórias.
- Separar identidade nativa de desafio e estado de ressonância de uma região da elegibilidade individual, progresso narrativo e capacidade do artefacto. Exemplo: uma floresta no estado Estável comporta-se normalmente; no Ressonante reage à utilização dos artefactos; no Dissonante apresenta condições físicas locais variáveis e novas mecânicas de encontros. Evitar desativar universalmente um artefacto ou exigir a sua utilização; preservar soluções alternativas e regras legíveis.
- Progressão proposta: Desbloquear estados superiores cumprindo pré-requisitos pessoais de história/conteúdo e demonstrando preparação em desafios relevantes; sem desbloqueio automático por entrar com amigos avançados. Capacidade permanece independente e pode ser adquirida de fontes únicas elegíveis. Elegibilidade de recompensas e sincronização descendente temporária seguem LOG-20261130-080. Não implica sistema tradicional de níveis de personagem ou requisitos numéricos.
- Diferenciação proposta: Cada região/mundo poderá possuir assinatura e comportamento de ressonância próprios no mesmo estado, com regras locais, perigos, comportamentos de criaturas e recompensas elegíveis. Estados superiores não substituem simplesmente os inferiores; permitir revisitar conteúdo desbloqueado adequado. Expansões de mundo partilhado deverão preservar elegibilidade pessoal e regras compatíveis de sessão/estado do mundo.
- Em aberto: Ressonância global, regional, selecionável ou dinâmica; designações/quantidade, regras das assinaturas, requisitos de desbloqueio, recompensas, equilíbrio de encontros, sincronização multijogador e integração narrativa. Originalidade mundial não comprovada; nenhuma implementação autorizada.

### LOG-20261130-082 — Grandeza do mundo, hostilidade regional e ameaça das criaturas sem níveis de personagem

- Data: 2026-11-30
- Estado: O utilizador solicita um sistema distintivo de dificuldade dos monstros/mundos e manifesta preferência por não ter níveis tradicionais de personagem; proposta híbrida, não aprovada.
- Exemplo do utilizador: Terra e Marte possuem dificuldades base diferentes, ambos com regiões em escalões locais semelhantes; dificuldade local equivalente em Marte poderá ser superior à da Terra. O utilizador pondera progressão gradual ou sobreposta.
- Proposta: Separar dificuldade base do mundo (Grandeza / Grandeur, designação provisória), Hostilidade relativa da região, Ameaça individual da criatura e capacidade/conhecimento/domínio pessoal do artefacto. Evitar níveis tradicionais de personagem como modelo de progressão proposto. Designações do mundo e região são distintas da raridade do monstro, função do encontro e raridade do loot.
- Designações regionais ilustrativas: Serena, Selvagem, Hostil, Severa, Devastadora, Catastrófica. Utilizar intervalos de desafio absoluto sobrepostos entre mundos adjacentes, sem reiniciar a dificuldade global nem tornar todas as regiões de um novo mundo mais difíceis do que todas as anteriores. A mesma classificação local poderá ter dificuldade absoluta diferente consoante o mundo.
- Intervalos internos ilustrativos por região: Terra 1–10, 10–20, 20–35, 35–50, 50–65, 65–80; Marte 40–50, 50–60, 60–75, 75–90, 90–105, 105–120. Números são índices de equilíbrio exemplificativos, não níveis dos jogadores nem intervalos finais. Apresentar contexto local e mundial e indicador de ameaça absoluta comparável para evitar confusão. Ameaças de criaturas propostas (provisórias): Menor, Perigosa, Formidável, Letal, Cataclísmica; avaliar desafio efetivo, distinto da categoria da criatura (normal, elite, boss) e não apenas vida/dano.
- Desbloquear viagens e recompensas por pré-requisitos de progressão pessoal, não níveis numéricos de personagem. Preservar prevenção de transporte abusivo, elegibilidade individual, sincronização descendente e independência da capacidade/conhecimento aprovadas. Evitar escalamento automático de todas as regiões ao jogador; preservar identidade da dificuldade e possibilidade de regressar. Designações, intervalos, cálculo da ameaça, escalamento, interface do mapa, requisitos de viagem e relação com a proposta de Ressonância Dimensional em aberto. Nenhuma implementação autorizada.

### LOG-20261130-083 — Classificação dinâmica de ameaça pessoal

- Data: 2026-11-30
- Estado: Refinamento originado pelo utilizador; detalhes de implementação propostos em aberto.
- O utilizador propõe que um monstro inicialmente classificado como Cataclísmico passe a Menor à medida que o poder da personagem aumenta.
- Direção: Distinguir desafio intrínseco da criatura de ameaça pessoal. Apresentar classificação relativa calculada face às capacidades efetivas de combate do jogador (capacidade do artefacto, habilidades aprendidas utilizáveis, domínio, eficácia ofensiva e defensiva e mecânicas relevantes), sem exigir níveis tradicionais de personagem. A mesma criatura pode passar de Cataclísmica por Letal, Formidável e Perigosa até Menor para um jogador mais poderoso, sem alterar o seu poder intrínseco. Designações e limites provisórios.
- Dois jogadores podem ver classificações de ameaça pessoal diferentes para a mesma criatura. Considerar sincronização descendente temporária quando aplicável; a classificação é informativa e não determina elegibilidade permanente de recompensas nem contorna a proteção contra transporte abusivo aprovada. Preservar desafio intrínseco regional/mundial e pré-requisitos de recompensas independentemente da ameaça pessoal.
- Refinamento proposto: A ameaça pode aumentar novamente quando o poder efetivo diminui ou condições ambientais/do encontro mudam; evitar estimativas enganadoras para inimigos imunes ou mecanicamente complexos. Cálculo, limites, ameaça de grupo, interface e classificação mundial/regional continuam em aberto. Nenhuma implementação autorizada.

### LOG-20261130-084 — Limites de poder expansíveis e ameaça relativa persistente

- Data: 2026-11-30
- Estado: O utilizador questiona como prolongar a representação dos monstros e os limites de poder da personagem com novas histórias; proposta, não aprovada.
- Arquitetura proposta: Separar dificuldade intrínseca dos encontros/mundos, ameaça pessoal relativa e progressão do artefacto. Novos mundos introduzem intervalos absolutos de desafio superiores e sobrepostos; criaturas existentes mantêm o poder intrínseco e o mesmo vocabulário de ameaça relativa continua a funcionar nas expansões. Intervalos internos ilustrativos: Terra 1–80, Marte 40–120, Mundo III 90–190, IV 150–280, V 230–400. Não implica níveis numéricos de personagem nem fórmula definitiva.
- Limite de progressão proposto: Não estabelecer um limite universal permanente de nível da personagem. Cada história lançada pode ter um teto de capacidade do artefacto alcançável e finito através de fontes únicas elegíveis; uma expansão posterior pode elevar esse teto sem eliminar progresso anterior. Distinguir teto disponível, capacidade efetivamente adquirida e reserva consumível. O lançamento da expansão não aumenta automaticamente a capacidade adquirida.
- Preservar os cinco pilares e a aprovação anterior de que a capacidade condiciona o domínio efetivo; relação exata em aberto. Recomenda-se preservar a conquista de domínio de uma habilidade já dominada, sem reiniciar a percentagem ou acrescentar automaticamente escalões obrigatórios de domínio em cada expansão. Novas características, interações e habilidades inventadas podem oferecer progressão horizontal juntamente com crescimento controlado de capacidade; tratamento dos limites anteriores de domínio e evolução adicional por decidir.
- A ameaça relativa considera capacidades efetivas, incluindo mecânicas e sincronização aplicável, não apenas dimensão da reserva ou nível universal. Rácios e valores do protótipo meramente demonstrativos. Elegibilidade, prevenção de transporte abusivo e fontes únicas independentes da ameaça relativa apresentada. Evitar farming repetitivo ilimitado, escalamento automático generalizado dos inimigos e inflação descontrolada de poder. Tetos, curvas, acesso entre mundos e equilíbrio de expansões em aberto. Nenhuma implementação autorizada.

### LOG-20261130-085 — Representação da personagem através da sintonia com o artefacto

- Data: 2026-11-30
- Estado: O utilizador solicita uma alternativa compreensível aos níveis de personagem; proposta exploratória, não aprovada.
- Nome proposto: Sintonia (Attunement), representando a ligação entre a personagem e o artefacto através do conhecimento, capacidade e domínio. Estados ilustrativos: Latente, Desperto, Sintonizado, Harmonizado, Convergente, Ascendido e Transcendente. Designações e quantidade provisórias.
- Apresentação proposta: Mostrar identidade do artefacto e estado de sintonia alcançado, juntamente com capacidade efetiva adquirida, conhecimento original, domínio e quantidade de habilidades recuperadas/criadas. O perfil conceptual apresenta valores ilustrativos e progresso para o estado seguinte; sem requisitos numéricos ou fórmula de agregação aprovados.
- Distinção recomendada: Tratar os estados de sintonia como conquistas significativas ligadas a mudanças qualitativas, não níveis de XP renomeados nem uma pontuação linear única de poder. Preservar capacidade e eficácia das habilidades como indicadores comparáveis separados; um título superior não garante superioridade em combate. Preservar títulos conquistados quando expansões aumentam o potencial; poderão ser adicionados títulos ou distinções com justificação narrativa sem reiniciar progresso. Ameaça relativa pessoal e elegibilidade de recompensas permanecem independentes.
- Em aberto: Utilizar marcos permanentes, indicador continuamente atualizado, ambos ou designações alternativas; requisitos, interface, visibilidade pública, representação nas expansões e comparação de artefactos diferentes. Nenhuma implementação autorizada.

### LOG-20261130-086 — Representação da personagem e designações preparadas para expansões

- Data: 2026-11-30
- Estado: Preocupação do utilizador com a lógica das designações entre expansões; proposta revista, não aprovada.
- O utilizador observa que os nomes da progressão da personagem precisam de uma hierarquia lógica ao expandir o jogo, caso contrário poderá ser necessário alterar todos os nomes com novos conteúdos.
- Recomendação: Evitar renomear repetidamente conquistas e evitar superlativos terminais como Absoluto ou Transcendente como escalões numéricos de poder. Separar marcos qualitativos de vínculo ao artefacto de uma medida quantitativa extensível de capacidade adquirida ou poder efetivo. Estados de vínculo ilustrativos: Latência, Despertar, Afinidade, Sintonia, Convergência, Comunhão e Simbiose. Representam mudanças narrativas/relacionais, não escalões de poder igualmente espaçados. Associação proposta à unificação e comunicação meramente ilustrativa; estados exatos por decidir.
- Após atingir um vínculo maduro, expansões poderão aprofundar a capacidade e disponibilizar descobertas sem exigir títulos progressivamente mais grandiosos. Apresentar o marco de vínculo junto da capacidade efetivamente adquirida e, potencialmente, de um indicador separado de poder/preparação; não presumir força de combate igual a partir do mesmo vínculo nem criar por defeito um nível tradicional de personagem. A capacidade isolada não determina poder de combate. Preservar ameaça pessoal e elegibilidade independentes.
- Em aberto: Indicador extensível numérico ou simbólico, nome da representação principal, apresentação pública, critérios e novos marcos narrativos de vínculo. Nenhuma implementação autorizada.

### LOG-20261130-087 — Recuperação das designações de sintonia com poder expansível

- Data: 2026-11-30
- Estado: O utilizador favorece as designações anteriores combinadas com o modelo preparado para expansões e considera Simbiose estranho; proposta revista pendente de confirmação.
- Recuperação proposta: Latente, Desperto, Sintonizado, Harmonizado, Convergente, Ascendido e Transcendente, sem Simbiose. Títulos como marcos conquistados de vínculo, acompanhados de uma representação expansível de poder. Não renomear conquistas nem reiniciar progressão. Condições e apresentação em aberto.

### LOG-20261130-088 — Indicador expansível de Ressonância da personagem

- Data: 2026-11-30
- Estado: Proposta em resposta à pergunta do utilizador sobre como continuar a representação após os títulos de Sintonia; não aprovada.
- Proposta: Manter títulos permanentes de Sintonia e apresentar Ressonância, um indicador quantitativo extensível calculado a partir das capacidades reais do jogador, sem XP nem progressão numérica independente. Considerar capacidade, habilidades utilizáveis, domínio dos cinco pilares, eficácia ofensiva/defensiva e características desbloqueadas na medida em que contribuam para o poder; evitar contabilização dupla, incentivo a criar habilidades redundantes ou confundir conhecimento narrativo com força.
- Exemplo ilustrativo: Transcendente com Ressonância 2500 versus Transcendente com 8750. Novos conteúdos podem elevar o potencial alcançável sem renomear títulos, reiniciar conquistas ou atribuir aumentos automaticamente. Ressonância é estimativa comparável, não garantia de vitória; a ameaça pessoal também considera compatibilidade e mecânicas do encontro. Preservar elegibilidade individual e sincronização descendente. Nome poderá entrar em conflito com a anterior proposta de Ressonância Dimensional para mundos, que não foi aprovada; resolver antes de fechar nomenclatura.
- Fórmula, escala, limites, representação e requisitos dos títulos permanecem por definir. Nenhuma implementação autorizada.

### LOG-20261130-089 — Compatibilidade entre personagem e artefacto

- Data: 2026-11-30
- Estado: Proposta em discussão.
- O utilizador sugere representar a compatibilidade com o artefacto. Proposta: distinguir Sintonia como estado qualitativo da ligação, Ressonância como intensidade extensível da ligação e aproveitamento efetivo do poder, e capacidade como reserva do artefacto. Evitar percentagem absoluta limitada a 100% e progressão independente por XP. A Ressonância não deve ser confundida com eficácia de combate garantida; separar prontidão para encontros e elegibilidade de recompensas. Exemplos de valores meramente ilustrativos. Nome, fórmula, critérios e eventual conflito com Ressonância Dimensional permanecem em discussão. Nenhuma implementação autorizada.

### LOG-20261130-090 — Marco de Sintonia na unificação

- Data: 2026-11-30
- Estado: Recomendação solicitada pelo utilizador; não aprovada.
- Marco proposto: Convergente representa a recuperação do conhecimento original e a preparação para a técnica cooperativa de unificação. Obter o título não substitui o domínio efetivo, a capacidade disponível nem a execução coletiva necessária.
- Sequência narrativa ilustrativa: Latente (adormecido), Desperto (primeiras habilidades), Sintonizado (poderes intermédios), Harmonizado (poderes avançados), Convergente (conhecimento original e preparação para unificar), Ascendido (comunicação consciente e acesso à invenção de habilidades após a unificação), Transcendente (ligação aprofundada além do potencial anteriormente conhecido).
- Manter títulos como marcos significativos, não níveis de XP; Ressonância expansível permanece proposta separada. Requisitos exatos, momento de obtenção de Ascendido e preparação individual/coletiva em aberto. Nenhuma implementação autorizada.

### LOG-20261130-091 — Harmonizado como marco de unificação

- Data: 2026-11-30
- Estado: Preferência do utilizador por Harmonizado em vez de Convergente como marco de preparação para a unificação.
- Distribuição proposta: Latente, Desperto, Sintonizado e Harmonizado na Fragmentação; Convergente, Ascendido e Transcendente após a unificação. Requisitos dos restantes estados por aprovar.

### LOG-20261130-092 — Harmonizado e compreensão original completa

- Data: 2026-11-30
- Estado: Definição expressa pelo utilizador.
- Decisão: Harmonizado representa estar em harmonia com o artefacto, com 100% de compreensão do conhecimento original recuperado. É o marco escolhido para a preparação da unificação, não um limite de capacidade, domínio, ressonância ou potencial futuro.
- Distinguir conhecimento original completo de compreensão de todas as possibilidades futuras do artefacto. As habilidades esquecidas foram recuperadas; a capacidade e o domínio podem continuar a evoluir. A execução da técnica suprema coletiva mantém as condições de domínio, participação e capacidade aplicáveis.
- Após a unificação, novos conhecimentos, comunicação e invenção de habilidades podem aprofundar a ligação. Os requisitos dos estados posteriores e a fórmula de Ressonância continuam em discussão. Nenhuma implementação autorizada.

### LOG-20261130-093 — Harmonizado como controlo seguro do poder original

- Data: 2026-11-30
- Estado: Esclarecimento do utilizador sobre o marco Harmonizado.
- Decisão: Harmonizado significa compreender e controlar suficientemente os poderes originais do artefacto para evitar uma nova Fragmentação destrutiva e executar de forma controlada a técnica coletiva original para reunificar o mundo. O indicador de 100% de conhecimento refere-se ao conhecimento original recuperado, não ao conhecimento exaustivo da natureza, origem ou potencial futuro do artefacto.
- Preservar a distinção entre conhecimento, capacidade e domínio. Harmonizado não implica domínio máximo, poder ilimitado, imunidade ao desgaste normal nem conclusão automática da unificação; mantêm-se as condições aplicáveis de participação e execução coletiva. A criação e descoberta continuam após a unificação.
- Os requisitos dos restantes estados de Sintonia e as verificações mecânicas exatas de preparação permanecem em aberto. Nenhuma implementação autorizada.

### LOG-20261130-094 — Recomendação de sete estados de Sintonia

- Data: 2026-11-30
- Estado: O utilizador pergunta se sete estados são suficientes; recomendação, não aprovação.
- Recomenda-se manter sete marcos qualitativos significativos de Sintonia, em vez de acrescentar numerosos níveis renomeados: Latente, Desperto, Sintonizado e Harmonizado antes da unificação; Convergente, Ascendido e Transcendente depois.
- Harmonizado mantém o significado confirmado de compreensão original recuperada e controlo seguro; definições dos estados posteriores continuam propostas. Cada estado deverá corresponder a uma mudança substancial na relação com o artefacto.
- Expansões futuras poderão aprofundar capacidade, domínio, conhecimento e o indicador extensível de Ressonância proposto, sem exigir novos títulos nem renomear marcos existentes. Acrescentar estados apenas se justificados por um marco genuinamente novo da relação. Requisitos exatos, ritmo de progressão e aprovação definitiva dos sete estados continuam em aberto. Nenhuma implementação autorizada.

### LOG-20261130-095 — Transcendente como marco opcional de passagem entre mundos

- Data: 2026-11-30
- Estado: O utilizador propõe alargar a Sintonia além de sete estados e associar Transcendente à possibilidade de viajar para outros mundos, sem obrigar à viagem.
- Direção: Preservar Harmonizado como marco de controlo seguro do poder original para a unificação. Transcendente poderá significar preparação para ultrapassar as fronteiras do mundo original, não a confirmação de uma viagem realizada nem um teto absoluto de poder. Preservar a liberdade de permanecer no mundo original.
- Recomendação exploratória: Planear dez estados, com os sete anteriores seguidos de três designações provisórias, Expandido, Evoluído e Cósmico. Os novos nomes, significados e quantidade total não estão aprovados; evitar superlativos terminais e garantir progressão qualitativa lógica. Não tornar a viagem opcional entre mundos um requisito obrigatório de evolução da personagem sem aprovação adicional.
- Distinguir marcos de Sintonia de Ressonância expansível, capacidade, domínio e elegibilidade individual de recompensas. Condições exatas de acesso, percursos alternativos e definições dos estados futuros em aberto. Nenhuma implementação autorizada.

### LOG-20261130-096 — Designações candidatas de Sintonia além de Transcendente

- Data: 2026-11-30
- Estado: Recomendação de designações solicitada pelo utilizador; não aprovada.
- Sequência proposta: Transcendente, Astral, Cósmico, Universal, reservando Multiversal como possibilidade futura apenas se a história explorar efetivamente vários universos. Definir a sequência pela expansão da compreensão do artefacto entre mundos e princípios cósmicos, em vez de superlativos terminais.
- Transcendente mantém o significado proposto de preparação para ultrapassar as fronteiras do mundo original. Astral refere-se à adaptação do poder entre mundos; Cósmico à compreensão de forças cósmicas; Universal aos princípios comuns a diferentes mundos. Significados ilustrativos, não requisitos obrigatórios de viagem nem cânone estabelecido. Nenhum cenário de múltiplos universos aprovado.
- Designações, quantidade de estados, critérios de evolução e âmbito narrativo exato em aberto. Preservar Harmonizado como marco de unificação, capacidade expansível e domínio independente. Nenhuma implementação autorizada.

### LOG-20261130-097 — Aprovação dos dez estados de Sintonia

- Data: 2026-11-30
- Estado: O utilizador aprovou a sequência proposta de dez estados.
- Designações e ordem aprovadas: Latente, Desperto, Sintonizado, Harmonizado, Convergente, Ascendido, Transcendente, Astral, Cósmico e Universal.
- Representam marcos qualitativos da ligação entre personagem e artefacto, em vez de níveis tradicionais de personagem baseados em XP. Harmonizado preserva o significado confirmado de compreensão original recuperada e controlo seguro do poder para a unificação. Transcendente representa a preparação para viajar além do mundo original, sem obrigar o jogador a viajar.
- Astral, Cósmico e Universal prolongam a progressão além de Transcendente. Requisitos precisos, momento de obtenção, implicações de poder e significados narrativos detalhados permanecem por definir; não se estabelece obrigatoriedade de visitar outros mundos. Multiversal não integra a lista aprovada, permanecendo apenas uma possibilidade futura caso a história o justifique.
- Indicador expansível de Ressonância, tetos de capacidade, fórmulas e requisitos dos marcos continuam questões de design distintas. Nenhuma implementação autorizada.

### LOG-20261130-098 — Geração procedural de mundos orientada ao gameplay

- Data: 2026-11-30
- Estado: Pedido de avaliação de viabilidade, proposta não aprovada.
- Gerar identidade, regras físicas, grafo de progressão, terreno, biomas, regiões, criaturas, puzzles, corridas, bosses, dungeons, descobertas, recompensas e eventos narrativos a partir de bibliotecas de regras, mecânicas e assets compatíveis. Preservar cânone e decisões narrativas principais.
- Seed, versões de conteúdo/gerador e estado persistido devem permitir reprodução e persistência de mundos partilhados sem regeneração silenciosa.
- Validar acessibilidade, dependências, soluções de puzzles, conclusão de corridas, mecânicas de bosses e requisitos de capacidade. Rejeitar configurações inválidas ou utilizar alternativas validadas. Testes humanos continuam necessários.
- Na Fragmentação, respeitar 2–4 participantes e dependências entre mundos; depois da unificação, assegurar progressão narrativa solo e cooperação opcional. Preservar elegibilidade individual, fontes únicas de capacidade e ameaça relativa.

### LOG-20261130-099 — Viabilidade e desenvolvimento incremental do gerador

- Data: 2026-11-30
- Estado: Esclarecimento de viabilidade solicitado pelo utilizador, não autorização de implementação.
- É tecnicamente viável gerar mundos com gameplay completo através de composição procedural condicionada, não geração arbitrária de quaisquer mecânicas ou garantia de qualidade automática. Desenvolver bibliotecas reutilizáveis de módulos de puzzles, percursos, criaturas, bosses, dungeons, missões e recompensas; construir grafo de progressão antes da distribuição; validar desafios face aos poderes efetivamente disponíveis.
- Recomenda-se história principal e momentos narrativos essenciais controlados, geração híbrida no mundo inicial e mundos adicionais procedurais opcionais. Começar por uma região demonstrativa com puzzle, corrida, boss, recompensas e validação solo/cooperativa; expandir progressivamente. IA opcional para conteúdo auxiliar, não indispensável nem autoridade de regras.
- Preservar persistência, seed e versões, decisões da campanha, diversidade e testes manuais. Motor de jogo, âmbito de geração, infraestrutura, orçamento, algoritmo e calendário não definidos. Nenhum sistema foi implementado nesta conversa.

### LOG-20261130-100 — Rejogabilidade através de campanhas procedurais

- Data: 2026-11-30
- Estado: O utilizador explora um jogo que possa ser diferente em cada aventura; proposta de design, não aprovação definitiva.
- Rejogabilidade proposta: Novas campanhas poderão variar seeds, geografia, composição de biomas, puzzles, corridas, criaturas, bosses, exploração, encontros opcionais, combinações de artefactos e consequências permanentes. Preservar os marcos narrativos e o cânone estabelecidos, variando o percurso. O mundo reunificado deriva dos mundos fragmentados gerados e das decisões significativas dos jogadores, conforme aprovado anteriormente.
- Cada campanha permanece persistente e coerente; não regenerar silenciosamente conteúdos descobertos ao iniciar sessão. Campanhas diferentes poderão utilizar seeds diferentes; a mesma seed e versão do gerador podem reproduzir a geração inicial. Decisões e restrições narrativas mantêm estado separado. Mundos adicionais opcionais podem prolongar o jogo sem reiniciar a campanha.
- Procurar variação significativa de gameplay, não apenas permutações cosméticas. Validar conteúdos gerados face aos artefactos efetivamente disponíveis, dimensão do grupo, progressão, acessibilidade solo após unificação, elegibilidade de recompensas e fontes únicas de capacidade. Bibliotecas reutilizáveis, regras de diversidade e testes humanos continuam necessários. Não garantir que todas as experiências sejam integralmente únicas ou igualmente divertidas.
- Âmbito exato da geração, regras de repetição de campanhas/persistência de personagens, seeds, bibliotecas e estrutura de expansões permanecem em aberto. Nenhuma implementação autorizada.

### LOG-20261130-101 — Integração procedural dos fragmentos de memória

- Data: 2026-11-30
- Estado: O utilizador pergunta pela viabilidade procedural dos fragmentos; proposta, não aprovada.
- Separar acontecimentos canónicos das memórias, cinemáticas e identidade das habilidades recuperadas, desenvolvidos manualmente, das localizações, desafios de aquisição e ordem de descoberta permitida, gerados proceduralmente. Uma memória de habilidade completa continua a desencadear uma memória jogável de aprendizagem antes da recuperação, preservando a progressão aprovada.
- Variação proposta da memória jogável: factos históricos e objetivos pedagógicos fixos; poderão ser geradas variantes validadas do cenário sem contradizer o cânone nem ensinar mecânicas indisponíveis. Não confundir descoberta procedural com invenção aleatória da história original.
- Exemplo ilustrativo de habilidade avançada com quatro fragmentos recuperados através de combinações diferentes de exploração, puzzles, corridas, bosses e desafios cooperativos entre campanhas. Preservar orientação aprovada de quantidade por complexidade, titularidade individual e dependências. Gerar primeiro o grafo de progressão; garantir fragmentos obrigatórios alcançáveis e disponibilidade das habilidades/fontes de capacidade necessárias, evitar recolhas duplicadas e bloqueios circulares. Persistir identidade, localização e conclusão dos fragmentos por campanha e jogador elegível.
- Preservar Fragmentação cooperativa obrigatória (2–4), memórias coletivas complementares e requisitos da técnica suprema original; respeitar progressão narrativa solo após unificação. Localização, ordem, objetivos alternativos, modularidade das cinemáticas e regras de validação continuam em aberto. Nenhuma implementação autorizada.

### LOG-20261130-102 — Descoberta específica da campanha e resistência a atalhos por guias

- Data: 2026-11-30
- Estado: O utilizador identifica a vantagem da descoberta procedural tornar guias externos menos diretamente aplicáveis; requisito de design proposto, implementação exata em aberto.
- Variar localizações dos fragmentos, desafios de aquisição, configurações e soluções de puzzles, percursos de corridas, mecânicas dos encontros e distribuição de fontes de capacidade entre campanhas, preservando a história canónica, identidade das habilidades originais e orientação estabelecida de quantidade de fragmentos por complexidade.
- Os guias deverão continuar úteis para aprender mecânicas e estratégias, mas não revelar de forma fiável localizações ou soluções exatas de outra campanha. Não garantir impossibilidade de speedruns, guias de seeds partilhadas, extração de dados ou percursos otimizados.
- Recomenda-se impor restrições de progressão equivalentes entre campanhas geradas, incluindo marcos, orçamentos de dificuldade e grafos de pré-requisitos, evitando desbloqueios avançados prematuros por geração favorável. Preservar eficiência legítima através da perícia, exploração e conhecimento, sem impor artificialmente tempos iguais de jogo.
- Persistir conteúdo gerado dentro da campanha, sem regenerar silenciosamente desafios descobertos. Preservar elegibilidade individual, recompensas únicas, requisitos cooperativos antes da unificação e progressão solo posterior. Políticas de partilha de seeds e regeneração por definir. Nenhuma implementação autorizada.

### LOG-20261130-103 — Geração procedural avançada e sequência de desenvolvimento

- Data: 2026-11-30
- Estado: O utilizador indica a necessidade de uma fase avançada; interpretado como maturidade da geração procedural e do seu desenvolvimento, sujeito a esclarecimento caso pretenda outro significado.
- Recomenda-se prever a geração procedural orientada ao gameplay na arquitetura desde o início, implementando e validando combinações progressivamente mais complexas após os sistemas fundamentais de poderes, combate, puzzles, corridas, bosses e progressão estarem funcionais.
- O gerador deve compreender pré-requisitos, habilidades efetivamente disponíveis, dimensão do grupo cooperativo, restrições narrativas e consequências específicas da campanha; diversidade significativa e possibilidade de conclusão exigem componentes validados, testes de integração e testes humanos. Evitar depender apenas de distribuição aleatória.
- Trata-se de uma sequência de desenvolvimento recomendada, não autorização de implementação nem roteiro definitivo. Preservar os requisitos de progressão estabelecidos e a viagem opcional para outros mundos.

### LOG-20261130-104 — Distribuição procedural dos fragmentos por fase de progressão do mundo

- Data: 2026-11-30
- Estado: Esclarecimento explícito do utilizador que corrige a interpretação de LOG-20261130-103.
- Decisão: Os fragmentos de memória das habilidades avançadas devem encontrar-se nas zonas avançadas do mundo, ou do mundo fragmentado de cada jogador durante a Era I. A distribuição procedural deve respeitar a complexidade das habilidades e a progressão do mundo; não pode permitir recuperar habilidades avançadas nas zonas introdutórias por sorte na geração.
- Implementação proposta: definir intervalos de regiões elegíveis e marcos de pré-requisitos para cada memória/habilidade; gerar localizações e desafios de aquisição dentro das regiões elegíveis, validar acessibilidade e dependências, e preservar descoberta específica por campanha. Correspondência ilustrativa: introdutória/fundamentais, inicial/básicas, intermédia/intermédias, avançada/avançadas, extrema/supremas individuais, convergência final/conhecimento da técnica suprema coletiva. Designações, fronteiras e distribuição exata permanecem propostas.
- Manter a conclusão das memórias como mecanismo de desbloqueio e a capacidade como recurso de execução, não como requisito independente de desbloqueio. Preservar eficiência legítima de exploração e prevenir desbloqueios prematuros. Manter progressão cooperativa durante a Fragmentação e Harmonizado como marco de controlo seguro do poder original para unificação.
- A recomendação anterior de sequência de desenvolvimento é separada e não correspondia ao significado pretendido pelo utilizador. Nenhuma implementação autorizada.

### LOG-20261130-105 — Requisitos obrigatórios de distribuição e progressão dos fragmentos

- Data: 2026-11-30
- Estado: O utilizador exige requisitos explícitos de geração para colocar os fragmentos apenas na zona adequada do mundo, nunca mais cedo.
- Decisão: Cada fragmento de memória/habilidade associada deverá definir restrições obrigatórias de regiões elegíveis e progressão, incluindo o respetivo mundo fragmentado na Era I. O gerador procedural deve impor estas restrições, sem depender apenas de distribuição aleatória ou dificuldade dos encontros.
- Dados propostos: identidade da habilidade, domínio do artefacto, complexidade, era, intervalos de regiões elegíveis, quantidade de fragmentos necessária, marcos de pré-requisitos e tipos de desafios de aquisição permitidos. Escalões e designações ilustrativas ainda não definitivos.
- Recomendam-se duas proteções independentes: validação da colocação, acessibilidade e dependências durante a geração, e validação da elegibilidade da progressão individual durante o gameplay, inclusive perante chegada antecipada a uma zona avançada. Esta última constitui proteção proposta; requisitos exatos e restrições de acesso por definir.
- Preservar a conclusão das memórias como mecanismo de desbloqueio; a capacidade do artefacto é recurso de execução das habilidades aprendidas, não requisito separado de desbloqueio. Permitir regressar a fragmentos elegíveis não recolhidos. Manter localizações persistentes, aquisição única e requisitos solo/cooperativos válidos. Nenhuma implementação autorizada.

### LOG-20261130-106 — Dificuldade natural em vez de bloqueios generalizados durante o gameplay

- Data: 2026-11-30
- Estado: O utilizador questiona a restrição durante o gameplay proposta em LOG-20261130-105; recomendação revista pendente de confirmação.
- Manter restrições obrigatórias de colocação por região e fase durante a geração. Não impor automaticamente um bloqueio artificial adicional à obtenção de um fragmento apenas porque o jogador chega cedo a uma região avançada. Recomenda-se recompensar quem supera legitimamente o desafio pela sua perícia, preservando dependências narrativas explícitas, conclusão das memórias, requisitos de capacidade para execução e proteção contra transporte abusivo/elegibilidade individual anteriormente aprovadas.
- Distinguir colocação procedural favorável (proibida fora das zonas elegíveis) de progressão legítima por perícia. Regras exatas de elegibilidade e eventuais bloqueios narrativos necessários permanecem em aberto. Nenhuma implementação autorizada.

### LOG-20261130-107 — Aprovação da progressão natural pela dificuldade

- Data: 2026-11-30
- Estado: O utilizador aprovou o princípio revisto em LOG-20261130-106.
- Restrições obrigatórias de geração procedural determinam regiões elegíveis e escalões de progressão; não impor bloqueios artificiais durante o gameplay apenas porque o jogador chega cedo a uma região avançada. Superar legitimamente os desafios permite obter fragmentos. A perícia pode acelerar a progressão; a sorte na distribuição procedural não pode contornar as restrições regionais.
- Preservar dependências narrativas explícitas, conclusão das memórias associadas para aprender habilidades, requisitos de capacidade para execução e não aprendizagem, e proteções de elegibilidade individual e contra transporte abusivo anteriormente aprovadas. Implementação exata da elegibilidade em aberto. Nenhuma implementação autorizada.

### LOG-20261130-108 — Ressonância como requisito de execução

- Data: 2026-11-30
- O utilizador sugere Ressonância como requisito adicional, preservando aquisição legítima por perícia, colocação regional condicionada e conclusão de memórias para aprender habilidades. Capacidade paga a execução; Ressonância representa preparação para controlar o poder.

### LOG-20261130-109 — Requisitos comuns às habilidades recuperadas e inventadas

- Data: 2026-11-30
- O utilizador especifica que ambas exigem capacidade e Ressonância suficientes para execução. Habilidades recuperadas são aprendidas pela memória completa; inventadas utilizam características conhecidas, sem exigir novos fragmentos por habilidade.

### LOG-20261130-110 — Requisitos universais, incluindo habilidades coletivas

- Data: 2026-11-30
- O utilizador define que todas as habilidades, incluindo as de grupo, estão sujeitas a capacidade e Ressonância. Proposta de verificação individual por contribuição, sem compensação automática por aliados.

### LOG-20261130-111 — Aprovação dos requisitos individuais das habilidades coletivas

- Data: 2026-11-30
- O utilizador aprova que cada participante cumpra os requisitos de Ressonância e capacidade disponível associados à própria contribuição, sem compensação automática por jogadores mais poderosos. Aplicável a todas as habilidades coletivas, incluindo supremas e inventadas. A Ressonância é um limiar de controlo, não um recurso consumível; a reserva de capacidade paga a execução. Preservar exaustão temporária das supremas coletivas, unificação cooperativa de 2–4 e cooperação opcional posterior. Fórmulas, valores, custos por contribuição e sincronização por definir. Nenhuma implementação autorizada.

### LOG-20261130-112 — Distinção entre capacidade e requisitos independentes das habilidades

- Data: 2026-11-30
- Estado: O utilizador questiona se a capacidade precisa de constituir um requisito separado; recomendação pendente de aprovação.
- Recomenda-se não estabelecer um requisito independente de capacidade máxima mínima para qualquer habilidade. A Ressonância continua a ser o limiar de controlo/compatibilidade; a reserva atual de energia tem de cobrir o custo de execução. Se a capacidade máxima for inferior ao custo, a execução é naturalmente impossível, sem necessidade de um bloqueio explícito redundante.
- Aplicar a mesma distinção às habilidades recuperadas, inventadas, individuais e coletivas. Cada participante cumpre o próprio limiar de Ressonância e paga o custo da sua contribuição; preservar a proibição aprovada de compensação automática por aliados mais poderosos.
- Domínio, aquisição de conhecimento e exaustão temporária das supremas permanecem distintos. Valores e recarga exemplificativos. Clarifica a terminologia sem eliminar a necessidade de suportar o custo de execução. Nenhuma implementação autorizada.

### LOG-20261130-113 — Disponibilidade das habilidades coletivas

- Data: 2026-11-30
- Estado: O utilizador determina que, se um participante não cumprir o requisito necessário, a habilidade coletiva fica bloqueada.
- Decisão: A ativação de uma habilidade coletiva exige que todos os participantes necessários cumpram os requisitos da própria contribuição. Se um falhar, a habilidade fica indisponível para o grupo; participantes mais poderosos não podem compensar automaticamente. Preservar as habilidades individuais.
- Recomenda-se identificar claramente na interface o participante e a condição em falta: conhecimento da habilidade coletiva/contribuição, Ressonância suficiente, reserva atual que cubra o custo individual e condições de participação. Não consumir energia pela mera indisponibilidade da habilidade (proposta). Distinguir insuficiência temporária de reserva de falta de aprendizagem ou Ressonância.
- A clarificação de LOG-20261130-112 relativa à ausência de requisito independente redundante de capacidade máxima continua recomendada; custos, verificações de preparação, interface e sincronização da execução em aberto. Nenhuma implementação autorizada.

### LOG-20261130-114 — Avaliação de originalidade da transição narrativa de cooperação para jogo individual

- Data: 2026-11-30
- Estado: Avaliação comparativa solicitada pelo utilizador; nenhuma alteração de design aprovada.
- Estrutura distintiva estabelecida: campanha de Fragmentação obrigatoriamente cooperativa de 2–4 jogadores, mundos separados e interligados e artefactos complementares; técnica coletiva de unificação; continuação da história principal com a mesma personagem e progressão adquirida, individual ou cooperativamente após a unificação; progressão individual posterior; possibilidade de experiências multijogador maiores em expansões futuras. Atividades individuais antes da unificação continuam possíveis sem substituir marcos cooperativos obrigatórios.
- Comparação pública verificada em 2026-11-30: It Takes Two (https://www.ea.com/games/it-takes-two/it-takes-two/features), BOKURA (https://store.steampowered.com/app/1801110/BOKURA/) e The Past Within (https://store.steampowered.com/app/1515210/The_Past_Within/) exclusivamente cooperativos; Portal 2 (https://store.steampowered.com/app/620/Portal_2/) oferece campanhas separadas; Halo Infinite (https://www.halowaypoint.com/news/halo-infinite-campaign-network-co-op-preview) mantém progressão entre modos individual/cooperativo opcionais; Echo Point Nova (https://store.steampowered.com/app/1836730/Echo_Point_Nova/) suporta ambos desde o início na mesma gravação. Nenhum equivalente direto identificado nesta pesquisa limitada, sem prova de originalidade mundial.
- A diferenciação resulta da integração entre transição de formato determinada pela narrativa, unificação persistente influenciada pelos jogadores, descoberta procedural de memórias, criação de habilidades e progressão relativa, sem alegar que cada mecânica individual seja inédita.
- Riscos: cooperação obrigatória pode limitar acessibilidade inicial e criar dificuldades de horários/abandono; preservar estado coerente do mundo e equilíbrio individual/cooperativo após unificação exige design e testes. Substituição/reconexão e titularidade do estado do mundo permanecem em aberto. Nenhuma implementação autorizada.

### LOG-20261130-115 — Procura integrada de companheiros de campanha

- Data: 2026-11-30
- Estado: O utilizador identifica a facilidade de encontrar companheiros como resposta à cooperação inicial obrigatória; proposta de funcionalidade, sem aprovação definitiva.
- Procura proposta orientada a campanhas: procura rápida, descoberta de campanhas públicas, convites privados, grupos de 2–4, preferências opcionais de idioma, disponibilidade e ritmo de jogo. Facilitar a formação de grupos duradouros para jogadores sem amigos que já joguem, em vez de procurar apenas participantes para missões isoladas.
- Apoio proposto à procura de substitutos em campanhas em andamento; elegibilidade, identidade do artefacto, continuidade da personagem e do mundo, consentimento, desconexões e proteção contra abusos permanecem por definir. A procura não elimina dificuldades de horários nem garante jogadores suficientes, sobretudo com populações reduzidas.
- Preservar unificação cooperativa obrigatória e continuação individual/cooperativa opcional posterior. Nenhuma implementação autorizada.

### LOG-20261130-116 — Aprovação conceptual da procura de companheiros

- Data: 2026-11-30
- Estado: O utilizador considera resolvida a questão da acessibilidade à cooperação inicial através da procura integrada de companheiros.
- Aprovado ao nível conceptual: procura automática, campanhas públicas e privadas, grupos de 2–4, preferências opcionais de idioma, disponibilidade e ritmo de jogo, convites, lista de amigos e possibilidade de encontrar substitutos.
- Preservar cooperação obrigatória na Fragmentação e continuação individual ou cooperativa após a unificação. Regras concretas de substituição, persistência, consentimento e implementação permanecem por definir; disponibilidade de companheiros não é garantida. Nenhuma implementação autorizada.

### LOG-20261130-117 — Catálogo alargado de artefactos e restrições de artefactos ativos

- Data: 2026-11-30
- Estado: O utilizador pergunta sobre existir mais de quatro artefactos, limitar a disponibilidade simultânea e permitir utilizar os restantes com restrições em equipas e encontros coletivos; proposta exploratória, não aprovada.
- Separar dimensão do catálogo de composição ativa da campanha/grupo. Interpretação proposta: mais de quatro domínios originais selecionáveis, um artefacto original exclusivo por participante durante a Fragmentação cooperativa obrigatória de 2–4 jogadores, no máximo quatro domínios ativos distintos num grupo de quatro. Continua em aberto se apenas quatro são apresentados por campanha ou se todos os domínios do catálogo são oferecidos para seleção.
- Catálogo ilustrativo de oito domínios: Gravidade, Tempo, Espaço, Matéria, Energia, Vida, Luz e Entropia; designações, mecânicas e quantidade não aprovadas.
- Aquisição e estabelecimento de ligação a artefactos adicionais após a unificação, com apenas um artefacto ativo por personagem, como proposta. Preservar identidade narrativa do artefacto original e recomendar conhecimento/capacidade/domínio/Ressonância separados por artefacto (progressão partilhada exata em aberto). Sem utilização instantânea de habilidades ou efeitos passivos de artefactos inativos.
- Troca proposta permitida fora de combate/desafios a solo ou antes de formar grupo, mas bloqueada em equipas cooperativas ativas, combate, bosses, dungeons e corridas. Impedir domínios ativos duplicados no mesmo grupo da dimensão original; validação da composição e restrições de troca não podem ser contornadas por sair/reentrar ou trocar durante encontros. Regras de multijogador alargado futuro em aberto. Habilidades coletivas exigem artefacto efetivamente ativo e requisitos individuais de cada participante, sem substituição por artefactos inativos.
- Aquisição narrativa dos artefactos adicionais, fase de desbloqueio, disponibilidade de catálogo, locais de troca, titularidade da progressão, alterações de grupo, duplicados em multijogador alargado e equilíbrio permanecem por definir. Nenhuma implementação autorizada.

### LOG-20261130-118 — Seleção do conjunto de artefactos antes da geração dos mundos

- Data: 2026-11-30
- Estado: O utilizador escolhe a opção B (conjunto limitado de artefactos por campanha) e pergunta se os quatro são fixos, aleatórios ou selecionados antes da criação do mundo. Método de seleção pendente de aprovação.
- Recomenda-se oferecer um conjunto personalizável de quatro domínios selecionados antes da geração dos mundos, com seleção aleatória opcional a partir do catálogo completo. Evitar quatro domínios globalmente fixos para preservar diversidade. O catálogo ilustrativo de oito domínios continua provisório.
- Distinguir os quatro domínios disponibilizados dos 2–4 participantes efetivos e respetivos artefactos originais exclusivos. Recomenda-se gerar gameplay obrigatório com base nos domínios ativos efetivamente escolhidos e quantidade de participantes, sem presumir que os quatro artefactos disponibilizados estão presentes. Os domínios não escolhidos não precisam de estar ativos durante a Fragmentação; descoberta posterior permanece proposta.
- Preservar um artefacto ativo por participante, exclusividade dos domínios originais durante a Fragmentação e validação da geração face aos poderes disponíveis. Sequência de seleção, regras de consentimento/anfitrião, aleatoriedade opcional e aquisição posterior em aberto. Nenhuma implementação autorizada.

### LOG-20261130-119 — Três modos aprovados de seleção de artefactos por campanha

- Data: 2026-11-30
- Estado: O utilizador determina que as três opções de seleção devem estar disponíveis.
- Decisão: Disponibilizar um conjunto fixo predefinido de quatro artefactos, um conjunto personalizável de quatro artefactos escolhido pelo grupo e um conjunto aleatório de quatro artefactos selecionado do catálogo. Designações de apresentação propostas: Clássico, Personalizado e Aleatório. Composição fixa exata, algoritmo de seleção aleatória, designações e regras de consentimento do grupo em aberto.
- Preservar a opção B aprovada: apenas quatro domínios disponibilizados inicialmente por campanha, com 2–4 participantes a escolher artefactos originais distintos. Gerar gameplay obrigatório com base nos domínios ativos efetivamente escolhidos e na quantidade de participantes, não nos domínios disponibilizados mas não escolhidos. Nenhum desafio obrigatório poderá exigir um artefacto ausente. Mesmo o modo de conjunto fixo preserva a geração procedural de mundos e a diversidade de gameplay.
- A descoberta posterior de artefactos adicionais, restrições de troca e progressão independente por artefacto continuam propostas que exigem aprovação detalhada. Nenhuma implementação autorizada.

### LOG-20261130-120 — Domínios de poder expansíveis e oito artefactos no lançamento

- Data: 2026-11-30
- Estado: O utilizador confirma os modos de seleção anteriores e solicita uma forma de definir muitos artefactos, disponibilizando inicialmente apenas oito. Oito é o âmbito de lançamento pretendido; catálogo efetivo e detalhes da arquitetura permanecem propostas.
- Arquitetura proposta: definir domínios dos artefactos pelo que conseguem manipular, características fundamentais delimitadas (primitivas de poder combináveis), limitações explícitas e interfaces comuns de gameplay, em vez de sistemas isolados por artefacto. Candidatos ilustrativos: Gravidade, Tempo, Espaço, Matéria, Energia, Vida, Luz e Entropia; catálogo não aprovado. Características gravitacionais como atração, repulsão, intensificação, inversão, compressão e neutralização são exemplos.
- Cada definição de artefacto deverá incluir identidade, limites do domínio, efeitos aplicáveis, custos e requisitos de Ressonância, cinco pilares de domínio, habilidades recuperadas/dependências de memórias, regras de criação e capacidades utilizáveis em combate, exploração, puzzles, corridas e habilidades coletivas. Etiquetas semânticas de capacidades e contratos de efeitos compatíveis permitem validar geração procedural face aos artefactos ativos reais, preservando identidades específicas. Evitar domínios duplicados e poderes universais que eliminem o papel dos restantes.
- Separar definições registadas, disponibilidade por lançamento e conjuntos de campanha: oito jogáveis no lançamento, quatro disponibilizados inicialmente por campanha nos modos fixo/personalizado/aleatório aprovados, um artefacto original ativo distinto por participante na Fragmentação. Artefactos futuros poderão ser introduzidos através de conteúdos versionados e integração testada; campanhas existentes preservam conjunto e progressão estabelecidos. Novos artefactos podem exigir capacidades adicionais do motor ou conteúdos desenvolvidos manualmente, não apenas configuração.
- Oito domínios definitivos, quatro clássicos, aquisição/troca futura, catálogo de primitivas, origem narrativa e implementação em aberto. Nenhuma implementação autorizada.

### LOG-20261130-121 — Domínios de artefactos lógicos e distintos

- Data: 2026-11-30
- Estado: O utilizador exige designações lógicas e domínios de poder distintos; catálogo candidato e implementação não aprovados.
- Direção de design: Designar cada domínio por um princípio coerente da realidade e distinguir domínios pelas capacidades de manipulação direta, operações permitidas e limitações explícitas. Os fenómenos físicos podem sobrepor-se cientificamente; as fronteiras de gameplay devem ser compreensíveis, sem alegar independência científica absoluta.
- Oito candidatos ilustrativos revistos: Gravidade (atração/repulsão gravitacional), Espaço (posição/distância/geometria), Tempo (ritmo/duração dos acontecimentos), Matéria (forma/estrutura/propriedades dos materiais), Eletromagnetismo (campos elétricos/magnéticos e radiação eletromagnética), Vida (crescimento/regeneração/processos biológicos), Mente (perceção/consciência/cognição), Entropia (degradação/dissipação/desorganização). Eletromagnetismo substitui Energia abrangente como candidato para reduzir sobreposição com Luz e outras formas de energia; Mente substitui Luz autónoma. Não implica seleção definitiva.
- Distinguir mecanismos diretos de resultados coincidentes: uma criatura poderá ser deslocada, imobilizada ou ferida por domínios diferentes através de regras, custos, vantagens e limitações diferentes. Cada domínio deverá suportar combate independente e interações relevantes de exploração, puzzles, corridas e cooperação. Domínios futuros deverão introduzir um mecanismo de manipulação genuinamente distinto, não uma primitiva renomeada ou subconjunto de domínio existente; novas capacidades poderão pertencer a um artefacto existente.
- Oito artefactos no lançamento mantêm-se como âmbito pretendido; catálogo definitivo, quatro clássicos, fronteiras das primitivas, equilíbrio e regras de admissão de futuros domínios em aberto. Nenhuma implementação autorizada.

### LOG-20261130-122 — Doze domínios candidatos

- Data: 2026-11-30
- Estado: Proposta exploratória em resposta ao pedido de quatro domínios adicionais.
- Acrescentam-se aos oito candidatos anteriores Acústica (ondas mecânicas), Probabilidade (influência delimitada sobre resultados possíveis), Vínculo (relações sobrenaturais) e Espírito (essência espiritual e manifestações imateriais). Nenhum catálogo definitivo aprovado. Vínculo e Espírito dependem de leis ficcionais próprias; Probabilidade não deverá contornar elegibilidade ou progressão.

### LOG-20261130-123 — Quinze domínios candidatos de artefactos

- Data: 2026-11-30
- Estado: O utilizador solicita os nomes de quinze domínios; catálogo candidato, não aprovado.
- Proposta: Gravidade, Espaço, Tempo, Matéria, Eletromagnetismo, Vida, Mente, Entropia, Acústica, Probabilidade, Vínculo, Espírito, Cinética, Calor e Informação. Oito serão selecionados para o lançamento; os outros sete são candidatos futuros, não compromisso de lançamento.
- Cinética manipula diretamente o movimento e a quantidade de movimento, sem controlar campos gravitacionais ou ondas mecânicas como mecanismo primário. Calor manipula temperatura e transferência térmica; limitar Entropia à degradação/desorganização estrutural como domínio ficcional, sem controlo térmico direto. Informação manipula padrões, sinais e informação codificada não mental, sem reescrever arbitrariamente a realidade, conhecimento narrativo ou estado de progressão.
- As fronteiras são regras de gameplay ficcionais, não uma classificação de princípios físicos independentes. Validar a distinção mecânica, combate autónomo e utilidade em exploração, puzzles, corridas e cooperação antes de aprovar cada domínio. Catálogo definitivo, oito iniciais, quatro clássicos e características fundamentais continuam por decidir. Nenhuma implementação autorizada.

### LOG-20261130-124 — Avaliação dos domínios candidatos orientada ao gameplay

- Data: 2026-11-30
- Estado: O utilizador questiona a diferenciação e aplicabilidade prática em combate dos quinze domínios propostos. Catálogo não aprovado.
- Recomenda-se avaliar domínios pelas ações do jogador, ciclos de decisão distintos, dano direto, defesa, mobilidade, exploração, puzzles, corridas e interações cooperativas, não apenas pelas designações conceptuais. Resultados semelhantes são aceitáveis apenas quando os mecanismos e estilos de jogo forem significativamente distintos.
- Gravidade, Espaço, Tempo e Matéria aparentam identidades mecânicas distintas; Eletromagnetismo, Vida, Mente e Entropia são promissores mas exigem protótipos concretos. Acústica, Probabilidade, Vínculo, Espírito, Cinética, Calor e Informação exigem reconsideração, identidade mecânica mais forte ou eventual integração como características de outros domínios. Avaliação preliminar de design, não rejeição ou seleção aprovada pelo utilizador.
- Cada artefacto deve suportar combate autónomo contra bosses mesmo perante resistência aos seus efeitos de controlo, e utilização significativa nas atividades não relacionadas com combate. Validar as mesmas mecânicas fundamentais em múltiplos contextos antes de fechar os oito do lançamento ou o catálogo futuro. Nenhuma implementação autorizada.

### LOG-20261130-125 — Designação e representação antes do design das habilidades dos artefactos

- Data: 2026-11-30
- Estado: O utilizador solicita definir as designações e aquilo que cada domínio representa antes de desenvolver as habilidades concretas.
- Abordagem proposta: definir primeiro nome, princípio conceptual, limites de manipulação direta e identidade de gameplay; posteriormente validar combate autónomo e utilidade nas restantes atividades antes de selecionar os oito artefactos do lançamento.
- Lista exploratória revista de quinze: Gravidade (força), Espaço (distância), Tempo (continuidade), Matéria (forma), Energia (poder energético), Vida (existência biológica), Mente (consciência), Entropia (decadência), Espírito (essência), Probabilidade (acaso), Vínculo (conexão), Reflexão (reprodução), Mutação (adaptação), Invocação (manifestação), Selamento (contenção). Conceitos ficcionais de design, não princípios científicos independentes nem catálogo aprovado. Energia substitui Eletromagnetismo nesta lista candidata; Reflexão, Mutação, Invocação e Selamento substituem Acústica, Cinética, Calor e Informação.
- Sobreposições importantes por resolver: Gravidade perante força genérica, Energia abrangente perante outros efeitos físicos, Mutação perante Vida/Matéria, Reflexão perante Mente/Espaço, Invocação perante Espírito/Matéria e Selamento perante Espaço/Vínculo. Os últimos conceitos poderão ser técnicas em vez de domínios; não considerar independentes sem demonstrar limites e gameplay autónomo.
- Mantêm-se oito artefactos no lançamento, quatro inicialmente disponibilizados por campanha conforme modo de seleção e exclusividade dos artefactos originais. Nenhuma implementação autorizada.

## Estado atual

Confirmado: multijogador com amigos, exploração de um novo género, mundos individuais separados e interligados, puzzles, combates, corridas e outras atividades; zonas de convergência, visitas desbloqueadas progressivamente, fusões temporárias máximo de quatro jogadores e estrutura híbrida (regiões exclusivas e versões alternativas de locais comuns). Narrativa e objetivo propostos pelo utilizador: um mundo fragmentado consoante a dimensão do grupo, com reunificação como objetivo da fase fragmentada. Confirmada a continuação após a reunificação num mundo partilhado, com exploração, desafios, monstros, corridas e bosses. Mínimo de jogadores, mecânicas detalhadas, identidades e regras detalhadas dos mundos, nome, motor e âmbito de produção permanecem em aberto. Nenhuma implementação ou alteração normativa autorizada.

Confirmado adicionalmente: decisões significativas durante a Fragmentação moldam o mundo reunificado de forma duradoura. Mecânicas concretas de consequências por definir.

Premissa narrativa apoiada: amigos descobrem algo vindo do céu, adquirem poderes e provocam a Fragmentação através da utilização excessiva. Detalhes em discussão.

Confirmado: perda de memória individual após a Fragmentação e recuperação gradual durante a progressão. Mecânicas e estrutura narrativa inicial por definir.

Confirmado: início jogável após a Fragmentação, sem revelar previamente a catástrofe, e investigação coletiva do passado através das memórias. Implementação e conteúdos específicos por definir.

Proposta em discussão: recipiente celestial com artefactos individuais, potencialmente armas ou fontes de habilidades.

Confirmado: os artefactos e poderes devem manter utilidade significativa antes e após a reunificação. Domínios, formas e combinações por definir.

Em discussão: aplicações dos quatro domínios candidatos (Gravidade, Matéria, Energia e Tempo), combinações e salvaguardas. Nenhum poder aprovado.

Preocupação identificada: capacidade ofensiva independente da Gravidade. Proposta de viabilidade de combate independente para todos os artefactos pendente de aprovação.

Confirmado: combate independente de todos os artefactos, desbloqueio distintivo e limites contra desbloqueios prematuros. Sistema de descoberta e estados de despertar propostos; detalhes por aprovar.

Em discussão: exploração para aumentar capacidade, conhecimento através de memórias recuperadas e domínio individual das habilidades pela utilização.

Confirmado: desbloqueio das habilidades esquecidas exclusivamente pela conclusão das memórias correspondentes, com fragmentos obtidos ao concluir explorações. Criação de habilidades inéditas após a unificação proposta pelo utilizador; regras detalhadas em discussão.

Proposta: protótipo conceptual dos painéis Memórias Perdidas e Forja de Habilidades; parâmetros e regras de criação ilustrativos.

Em discussão: criação e execução de habilidades coletivas após a reunificação; nenhuma técnica ou regra exata aprovada.

Proposta do utilizador: técnica suprema de quatro artefactos com dano elevado e desgaste dos participantes. Regras detalhadas pendentes.

Proposta do utilizador: uma técnica coletiva suprema causa a Fragmentação original; posteriormente os jogadores dominam a sua potência máxima sem destruir o mundo. Regras concretas de controlo e desgaste pendentes.

Aprovado: a técnica suprema coletiva que causou a Fragmentação é dominada e utilizada para reunificar o mundo; após a reunificação, o poder supremo controlado não volta a fragmentar o mundo e mantém desgaste temporário. Mecânicas detalhadas por definir.

Aprovado: escolha livre de artefacto ou atribuição opcional por afinidade. Exclusividade, conflitos, troca e lista de domínios por decidir.

Aprovado: exclusividade dos domínios dos artefactos dentro de cada campanha. Quantidade, lista e permanência da atribuição por definir.

Proposta do utilizador: tutorial inicial sem poderes, seguido da escolha/afinidade e aprendizagem das habilidades básicas. Fluxo e contexto narrativo detalhados por aprovar.

Confirmado: os jogadores já possuem os artefactos originais ao despertar, desconhecendo a sua identidade e utilização. A escolha revela o artefacto; apresentação e local do tutorial por definir.

Proposta do utilizador: memória introdutória do mundo anterior à Fragmentação. Apresentação e ligação à seleção do artefacto por definir.

Aprovado: apresentação híbrida das memórias (cinemática, jogável e sobreposição). Conteúdo, condições e partilha de memórias por definir.

Proposta: memórias cinematográficas para desbloqueio de habilidades esquecidas e narrativa; apresentação detalhada pendente.

Aprovado: cada fragmento de memória tem uma cinemática; a memória completa de habilidade torna-se jogável para ensinar a sua utilização. Detalhes de obrigatoriedade e repetição por definir.

Aprovado: requisitos de fragmentos por complexidade das habilidades e diversidade de atividades de obtenção. Intervalos numéricos iniciais ajustáveis; distribuição específica por definir.

Avaliação: combinação de sistemas distintiva face às referências consultadas; novidade absoluta não demonstrada.

Em discussão: estrutura das habilidades, categorias e evolução do domínio pela utilização. Nenhuma nova regra aprovada.

Aprovado: prioridade a habilidades multifuncionais com domínio partilhado, complementadas por habilidades especializadas quando justificadas.

Em discussão: evolução pelo domínio geral, aperfeiçoamento adaptativo e limites de capacidade do artefacto.

Aprovado: domínio geral pela utilização significativa, aperfeiçoamento adaptativo sem especialização permanente e limites definidos pela capacidade do artefacto. Valores e regras detalhadas por definir.

Aprovado: fontes híbridas de capacidade únicas e não repetíveis, evolução da capacidade após a unificação e capacidade como condição de execução das habilidades. Modelo de recursos e limites exatos por definir.

Em discussão: reserva única de poder e remoção do requisito independente de capacidade por habilidade; memórias continuam a regular o desbloqueio.

Confirmado: uma habilidade aprendida pode ter consumo superior à reserva disponível ou à capacidade máxima do artefacto; conhecimento e possibilidade de execução são distintos.

Consolidado: sistema de habilidades e progressão independente de conhecimento/capacidade. Catálogo, recuperação de reserva, valores e regras de criação por definir.

Proposta: interface e feedback de domínio dentro do jogo, com simulação de utilização significativa e limites de capacidade. Valores ilustrativos.

Em discussão: evolução ponderada de todas as propriedades aplicáveis sem obrigar a atividades distintas, incluindo habilidades especializadas.

Proposta em discussão: três pilares de domínio — Potência, Controlo e Eficiência; alcance e fluidez como estatísticas específicas quando aplicáveis.

Proposta visual: triângulo de domínio com três eixos independentes. Interface e valores demonstrativos por aprovar.

Em discussão: cinco pilares abrangentes (Potência, Controlo, Eficiência, Projeção e Ritmo) e painel alternativo ao triângulo com efeitos e estatísticas reais.

Proposta de nomes: Potência, Controlo, Eficiência, Amplitude e Cadência; pendente de aprovação.

Aprovados os cinco pilares de domínio; base de aprendizagem e evolução considerada suficientemente definida pelo utilizador. Valores e execução por aprofundar.

Proposta em discussão: Génese do Poder, criação experimental de habilidades individuais e coletivas após a unificação.

Em discussão: distinção entre combos sequenciais e fusão de efeitos para criar novas habilidades após a unificação.

Proposta do utilizador: desbloquear características fundamentais do poder após a unificação e recuperação do conhecimento original para criar habilidades inéditas. Mecânicas detalhadas em discussão.

Proposta em discussão: criação demonstrativa de leis localizadas através das características fundamentais do artefacto, com validação em cenários diferentes.

Em discussão: simplificar a criação de habilidades por escultura visual direta do poder, sem programação de regras.

Em discussão: coreografia visual de movimentos de poder em várias fases, com descrição opcional e pré-visualização, exemplificada pelo Cataclismo Gravitacional.

Proposta em discussão: Estúdio de Poder 3D com manipulação guiada, pré-visualização e geração determinística de habilidades; viabilidade a validar por protótipo.

Proposta do utilizador: comunicação com o artefacto, integrada na criação de habilidades e descoberta da sua origem na segunda era. Natureza e diálogo por definir.

Direção favorecida: origem desconhecida até para os artefactos. Proposta de descoberta através de investigação e evidências presentes, evitando repetir a progressão por fragmentos.

Proposta do utilizador: regressar ao local original da cápsula celestial após a unificação para investigar a origem dos artefactos. Revelações por definir.

Possibilidade proposta pelo utilizador: explorar outros mundos após a unificação e investigação da origem dos artefactos, como expansão narrativa futura.

Expansão para outros mundos aceite; proposta do utilizador de ultrapassar o cooperativo na expansão. Modelo e limites multijogador por definir.

Direção proposta pelo utilizador: campanha inicial de 1–4 jogadores e expansão futura para participação significativamente maior. Adaptação individual e limites futuros em aberto.

Mínimo da campanha reaberto: recomendação de 2–4 participantes, com atividades individuais opcionais dentro da campanha. Decisão final pendente.

Aprovado: campanha original de 2–4 jogadores, com atividades individuais dentro de campanhas existentes; expansões futuras poderão ultrapassar quatro participantes. Regras offline por definir.

Aprovada a alteração: Fragmentação e unificação com 2–4 jogadores; após a unificação, história jogável individualmente ou em cooperativo de 1–4. Regras de sincronização por definir.

Confirmado: cooperação obrigatória na Fragmentação e opcional para a história principal após a unificação; atividades coletivas mantêm requisitos próprios.

Confirmado: progressão narrativa individual após a unificação, mesmo em cooperativo. Sincronização dos estados narrativos e do mundo por definir.

Requisito: prevenir obtenção prematura de recompensas por transporte de amigos. Proposta de elegibilidade individual e sincronização descendente temporária; regras detalhadas por aprovar.

Aprovado: proteção da progressão individual por elegibilidade de recompensas e sincronização descendente temporária, com prevenção de abusos. Fórmulas e requisitos específicos em aberto.

Proposta em discussão: Ressonância Dimensional como diferenciação qualitativa dos níveis de mundo, com assinaturas locais e elegibilidade individual.

Proposta em discussão: grandeza mundial, hostilidade regional, ameaça das criaturas e progressão gradual sobreposta, sem níveis tradicionais de personagem.

Direção proposta pelo utilizador: ameaça pessoal dinâmica, diminuindo com o poder do jogador sem alterar o poder intrínseco dos monstros. Cálculo e designações por definir.

Proposta: tetos de capacidade expansíveis por história, preservando domínio adquirido e ameaça relativa consistente entre mundos. Limites e fórmulas por aprovar.

Proposta em discussão: Sintonia como representação da ligação ao artefacto, distinta de níveis tradicionais e dos indicadores efetivos de poder.

Proposta: separar estados qualitativos de vínculo e medida extensível de poder/capacidade, evitando renomear conquistas nas expansões.

Proposta: títulos permanentes de Sintonia acompanhados de um indicador de Ressonância calculado a partir do poder efetivo, extensível entre expansões. Nome e fórmula por aprovar.

Proposta: representar compatibilidade entre personagem e artefacto através de Sintonia e Ressonância expansível, distinta da reserva de capacidade.

Proposta: Convergente como marco de preparação para a unificação, seguido de Ascendido na segunda era. Requisitos exatos por aprovar.

Definido: Harmonizado corresponde a 100% de compreensão do conhecimento original do artefacto, sem limitar a capacidade ou o potencial futuro.

Clarificado: Harmonizado representa compreensão e controlo seguros do poder original para evitar outra Fragmentação e possibilitar a unificação; não representa conhecimento absoluto.

Recomendação em discussão: manter sete estados de Sintonia, reservando novos estados para mudanças narrativas genuínas.

Proposta do utilizador: Transcendente como marco de acesso opcional a outros mundos, com estados posteriores de Sintonia por definir.

Proposta de designações posteriores a Transcendente: Astral, Cósmico e Universal; Multiversal apenas como possibilidade condicionada à história futura.

Aprovados os dez estados de Sintonia, de Latente a Universal, com Harmonizado como marco de preparação para a unificação e Transcendente como marco de acesso opcional a outros mundos. Requisitos detalhados por definir.

Proposta em discussão: gerador procedural orientado ao gameplay, com bibliotecas reutilizáveis, validação automática e desenvolvimento incremental. Viabilidade conceptual, sem implementação.

Proposta: campanhas procedurais persistentes com variação significativa do gameplay, preservando cânone, decisões e regras de progressão.

Proposta: descoberta procedural de fragmentos com memórias canónicas, cinemáticas e aprendizagem preservadas, sujeita a validação de dependências.

Proposta: descoberta específica por campanha, reduzindo atalhos por guias sem impedir aprendizagem legítima e respeitando requisitos equivalentes de progressão.

Recomendação: prever geração procedural avançada desde a arquitetura e desenvolver a composição completa sobre sistemas fundamentais validados.

Clarificado: fragmentos de habilidades avançadas pertencem às zonas avançadas dos mundos, incluindo os mundos fragmentados da Era I; geração procedural condicionada pela progressão.

Definidos requisitos obrigatórios de geração por região e fase de progressão dos fragmentos; validação adicional de elegibilidade durante o gameplay proposta.

Proposta revista: restrições de geração obrigatórias, sem bloqueio artificial generalizado à progressão individual legítima por perícia; preservar dependências narrativas e proteção contra abusos.

Aprovada a progressão natural pela dificuldade: colocação procedural condicionada e aquisição legítima por perícia, sem bloqueios artificiais generalizados.

Aprovado: requisitos universais de Ressonância e capacidade, verificados individualmente por contribuição nas habilidades coletivas, sem compensação automática por aliados.

Proposta de clarificação: Ressonância como requisito de controlo e reserva de capacidade como recurso para pagar o custo, sem requisito redundante de capacidade máxima.

Definido: a habilidade coletiva fica bloqueada se qualquer participante necessário não cumprir os requisitos da sua contribuição.

Avaliação: transição narrativa de cooperação obrigatória para continuação individual/cooperativa distintiva entre os exemplos pesquisados; originalidade mundial não comprovada.

Proposta: procura integrada de companheiros orientada a campanhas, com preferências opcionais e substituição ainda por definir.

Aprovada conceptualmente a procura de companheiros de campanha; regras técnicas de substituição por definir.

Proposta: catálogo superior a quatro artefactos, um ativo por personagem, aquisição adicional posterior e bloqueio de troca em grupos/desafios. Seleção inicial e regras de progressão por aprovar.

Opção B selecionada: quatro artefactos disponibilizados por campanha; seleção personalizada antes da geração com opção aleatória recomendada, ainda por aprovar.

Aprovadas as três opções de seleção do conjunto inicial de quatro artefactos: fixa, personalizada e aleatória. Composição fixa e detalhes por definir.

Proposta: domínios de poder modulares e expansíveis, com oito artefactos previstos para o lançamento. Catálogo e arquitetura detalhada por aprovar.

Direção: domínios com designações lógicas e mecanismos de manipulação distintos; oito candidatos revistos, não aprovados.

Proposta: quinze domínios candidatos, incluindo Cinética, Calor e Informação; oito para selecionar para o lançamento.

Em revisão: avaliar domínios pelo gameplay concreto e autonomia em combate; nenhum catálogo definitivo aprovado.

Proposta em revisão: definir nomes e representação fundamental de cada domínio antes das habilidades; lista de quinze ainda sujeita a análise de sobreposições.
