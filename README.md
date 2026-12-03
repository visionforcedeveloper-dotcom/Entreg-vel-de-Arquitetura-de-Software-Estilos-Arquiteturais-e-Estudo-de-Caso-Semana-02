# Estudo de Caso — Escolha de Estilos Arquiteturais

Trabalho em grupo da disciplina de Arquitetura de Software. A proposta era analisar três sistemas fictícios (um e-commerce, um app bancário e um jogo multiplayer), decidir o estilo arquitetural de cada um e defender a escolha.

A conclusão curta do grupo: **cada sistema pediu uma arquitetura diferente, porque em cada um deles um requisito não-funcional diferente era o mais crítico.** E-commerce precisa escalar, banco precisa ser consistente, jogo precisa ser rápido. Moda não decide isso, contexto decide.

## O que tem no repositório

- `docs/analise-sistemas.md` — Parte 1: contexto e requisitos não-funcionais críticos dos três sistemas
- `docs/justificativas.md` — Parte 2: a decisão de cada estilo, com justificativa técnica e de negócio, trade-offs assumidos e alternativas descartadas
- `slides/` — Parte 3: conteúdo da apresentação oral (a versão final em PDF fica em `slides/`)
- `diagramas/` — Bônus: diagrama de comunicação do jogo multiplayer (C4 nível de contexto, com o caminho de tempo real destacado)

## Resumo das decisões

**E-commerce → Microsserviços.** O tráfego explode na Black Friday e só some em janeiro, então escala seletiva por domínio faz sentido. Falhas ficam contidas (cai a recomendação, a venda continua), e o time do catálogo faz deploy sem esperar o time de pagamentos. Assumimos como custo que a equipe precisa ter maturidade DevOps pra operar isso — rede, observabilidade, contratos de API.

**App Bancário → Monolito Modular.** Uma transferência é débito e crédito ou não é nada: consistência ACID é o requisito número um, e no monolito com banco relacional isso é trivial. Auditoria centralizada, superfície de ataque menor, custo operacional bem mais baixo. Microsserviço aqui seria trocar o que mais importa (integridade) pelo que menos falta (escala que o domínio não precisa).

**Jogo Multiplayer → Cliente-Servidor com WebSockets, orientado a eventos.** O servidor empurra o estado no instante em que muda, sem HTTP por ação (que mataria a latência). Servidor autoritativo por partida dá consistência e anti-cheat de uma vez só, e cada partida é uma instância efêmera, o que faz a escala horizontal sair quase de graça. O custo é rodar em várias regiões perto dos jogadores.

## Parte 4 — Reflexão: por que não existe "bala de prata"?

A gente começou esse trabalho achando que ia responder "microsserviços" três vezes. Não respondemos, e a explicação disso é o coração da reflexão.

Fred Brooks escreveu em 1986 ("No Silver Bullet") que nenhum avanço isolado resolve a essência da complexidade do software. A gente entende isso assim: cada estilo arquitetural é resposta a um conjunto específico de restrições, e quando ele otimiza um atributo, piora outro. Como os requisitos não-funcionais de sistemas reais são contraditórios entre si (velocidade versus consistência, simplicidade versus escala), uma arquitetura "perfeita pra tudo" é impossível por construção — ela teria que ser ótima em atributos que brigam entre si.

Os trade-offs que vimos de perto:

- **Microsserviços** resolvem escala e autonomia de times, mas o preço é rede, latência entre chamadas, consistência eventual distribuída e uma operação cara (Kubernetes, tracing, service mesh). Um time pequeno sem maturidade de DevOps afunda nessa complexidade antes de colher qualquer benefício.
- **Monolito** é fácil de começar: um deploy, um banco, transação ACID local, debugging direto. Mas sem disciplina modular vira big ball of mud — deploy arriscado, ninguém mexe em nada, todos os times competindo pelo mesmo lançamento. A versão madura dele é o monolito modular: a simplicidade operacional mantida, mas com fronteiras internas levadas a sério.
- **Cliente-servidor tempo real** minimiza latência, mas concentra estado no servidor e exige protocolo de sincronização decente.
- **Peer-to-peer** distribui carga, mas torna consistência e anti-cheat muito mais difíceis — no jogo, isso foi eliminação direta.

### Como o contexto de negócio influencia a escolha

A decisão arquitetural é, no fundo, decisão de negócio sob restrições:

1. **Orçamento.** Microsserviço exige infraestrutura e gente cara (SRE, automação, observabilidade). Uma startup bootstrapped entrega muito mais valor com um monolito modular bem organizado do que quebrada tentando manter vinte serviços.
2. **Equipe.** A Lei de Conway é real: a arquitetura tende a espelhar a estrutura dos times. Cinco pessoas não mantêm vinte microsserviços; equipes grandes e independentes é que se beneficiam de serviços desacoplados, justamente pra parar de competir pelo mesmo deploy.
3. **Tempo de mercado.** MVP em monolito sai em semanas. Decompor tudo em microsserviços no dia um atrasa a validação do produto sem trazer benefício nenhum enquanto não existe escala real pra justificar.
4. **Domínio e regulação.** O banco não pode trocar consistência por velocidade de entrega — a regulação e a auditoria mandam. Uma rede social aguenta consistência eventual porque o negócio sobrevive a ela. A mesma escolha técnica é ótima num caso e ilegal no outro.
5. **Momento da empresa.** A mesma empresa muda de estilo conforme amadurece. O caminho saudável que a gente concluiu: começar modular, extrair serviços quando a dor organizacional ou de escala aparecer de verdade, e usar tempo real onde a latência for o driver.

A frase que resume a reflexão do grupo: **escolher estilo arquitetural é escolher quais problemas você aceita ter.** A arquitetura certa é a que atende os requisitos críticos do sistema, dentro do orçamento, da maturidade da equipe e do prazo — não a que está na manchete.
