# Parte 2 — Decisão e Justificativa (Mini Projeto)

Essa foi a parte em que mais discutimos entre a gente. Começamos, aliás, com a resposta "fácil" (microsserviços nos três), fomos lendo mais sobre o assunto e percebemos que ela era exatamente o tipo de coisa que o estudo de caso pede pra gente evitar. Segue o que decidimos e por quê.

## 1. E-commerce → Microsserviços

### O que decidimos

Microsserviços por domínio (catálogo, carrinho, pagamento, estoque, logística), com comunicação síncrona (APIs) nas consultas e assíncrona por eventos no que acontece depois da compra: pedido confirmado gera evento, e aí quem quiser escuta — emitir nota, reservar estoque, avisar a transportadora.

### Por que faz sentido tecnicamente

A escala do e-commerce não é uniforme. Na Black Friday, o que sofre é catálogo e checkout, não o painel admin interno. Com microsserviços a gente escala só a parte que está sob carga, e em janeiro desmonta. Num monolito seria a aplicação inteira replicada, gastando infra do que não precisa.

Sobre falhas: se o serviço de recomendação cair, o fallback é mostrar "mais vendidos" e a venda continua. O checkout, que é o único fluxo realmente crítico, fica isolado das instabilidades das partes periféricas. Num monolito, um bug bobo na vitrine derruba o caixa junto.

E consistência: o e-commerce tolera eventual porque vitrine e estoque convergindo em segundos via eventos não quebram nada. A única parte que precisa de consistência forte — autorizar o pagamento — fica encapsulada num serviço só, com banco transacional dele.

### Por que faz sentido pro negócio

A parte que mais nos convenceu foi a autonomia dos times. O time do catálogo faz deploy sem esperar o time de pagamentos. Numa empresa que vende, velocidade pra lançar cupom, campanha e recomendação é literalmente receita. E a capacidade elástica na Black Friday significa não pagar o ano inteiro pelo pico de um dia.

### O que assumimos como custo (trade-off)

Aqui a gente foi honesto: microsserviço é caro de operar. Rede, tracing distribuído, logs correlacionados, contrato de APIs, CI/CD por serviço. Se o time não tiver maturidade DevOps, isso vira um peso morto. A nossa premissa é que o time tem essa maturidade — e se não tivesse, nossa recomendação seria outra (monolito modular primeiro, e extrair serviços conforme a dor aparece).

### Alternativas que descartamos

- **Monolito:** escalaria, mas engessaria os deploys multi-time e concentraria o risco (bug na vitrine derrubando pagamento).
- **SOA com ESB:** mesmo desacoplamento dos microsserviços, mas com aquele barramento central pesado que vira gargalo e ponto de acoplamento.

## 2. App Bancário → Monolito Modular

### O que decidimos

Monolito modular: um processo único com módulos internos bem separados (contas, pagamentos, cartões, investimentos), banco de dados relacional único com transações ACID, fronteiras entre módulos via APIs internas, e um componente transversal de auditoria. Coisas periféricas de baixo risco (notificação, geração de extrato em PDF) podem ser extraídas como serviços separados, porque não afetam o core.

Foi a decisão que mais nos fez pensar, porque "monolito" parece a escolha retrógrada. Mas quando a gente listou os requisitos, ela ganhou com folga.

### Por que faz sentido tecnicamente

Consistência forte é o requisito número um, e no monolito ela é trivial: uma transação BEGIN/COMMIT cobre o débito e o crédito. Se fosse distribuído, a mesma operação viraria transação distribuída, com saga, compensação, e um mundo de coisas que dão errado — mais lento, mais complexo e mais fácil de errar. Ninguém quer explicar pro regulador que o dinheiro ficou em estado intermediário porque um serviço caiu no meio da saga.

Auditoria centralizada também pesou: um ponto só por onde toda operação passa e deixa rastro. Distribuir isso multiplicaria a superfície de erro regulatório.

E tem a segurança: um perímetro, um mecanismo de autenticação, um controle de acesso pra auditar. Cada ponto de integração a mais é brecha a mais.

Sobre escala: a carga bancária é grande, mas previsível, e majoritariamente de leitura (saldo, extrato). Escala vertical mais réplicas de leitura resolvem sem precisar decompor o domínio.

### Por que faz sentido pro negócio

Custo. Operar um monolito bem modularizado custa uma fração do que custa operar trinta microsserviços com a mesma funcionalidade — menos equipe, menos infra, menos coisa que pode dar errado às 3h da manhã. E pro banco, incidente de consistência é multa e risco de licença, então simplificar a auditoria também é decisão de negócio, não só técnica.

### O que assumimos como custo (trade-off)

O monolito exige disciplina. As fronteiras entre módulos têm que ser respeitadas de verdade, senão vira big ball of mud e cada deploy é um risco. Nossa saída planejada: se o banco crescer a ponto de ter dezenas de times independentes, extrai os módulos críticos gradualmente. O monolito modular é justamente o melhor ponto de partida pra essa evolução, porque os módulos já nasceram separados.

### Alternativas que descartamos

- **Microsserviços:** seria a escolha da moda, mas trocaria o requisito mais importante (ACID) por escalabilidade que o domínio não precisa, adicionando risco regulatório. Foi a decisão mais clara das três.

## 3. Jogo Multiplayer → Cliente-Servidor com WebSockets, orientado a eventos

### O que decidimos

Cliente-servidor com servidor autoritativo por partida. A comunicação do gameplay é por WebSockets (ou UDP, no caso de engine nativa), trocando eventos pequenos e frequentes: posição, ação, dano. Os serviços de apoio — login, matchmaking, ranking, loja — ficam de fora, como serviços backend convencionais, porque não têm restrição de latência. Quando o matchmaking fecha uma partida, ele publica "partida pronta" e sobe uma instância nova de servidor de jogo.

### Por que faz sentido tecnicamente

WebSocket é uma conexão persistente e bidirecional: o servidor empurra o estado no instante em que ele muda, sem handshake HTTP nenhum. Agora, imagina a alternativa "da moda": a cada tiro que o jogador dá, uma chamada HTTP atravessa um gateway, um service mesh, talvez dois ou três microsserviços... cada hop adiciona dezenas de milissegundos. O jogo vira intragável. Essa foi a dica do enunciado batendo com o que a gente concluiu: o excesso de HTTP entre serviços mata a latência.

O servidor autoritativo resolve dois problemas de uma vez. Consistência da partida (ele valida cada evento e faz broadcast pros demais) e anti-cheat (o cliente não decide nada, só propõe; o servidor é o juiz). No P2P puro, cada cliente seria juiz do próprio estado — ou seja, o cheater é juiz do próprio julgamento.

E a escala sai de graça pela natureza do domínio: cada partida é uma ilha de estado com vida curta. Mais jogadores entrando? O matchmaking sobe mais instâncias. Acabou a partida? a instância morre. Auto-scaling natural.

### Por que faz sentido pro negócio

Latência no jogo competitivo é retenção. O jogador que morre por lag desinstala e fala mal. Como a monetização depende do jogador ficar, investir no caminho de tempo real é proteger a receita. E o modelo de instâncias efêmeras alinha custo com uso: a infra da partida é paga só enquanto a partida existe.

### O que assumimos como custo (trade-off)

Servidor autoritativo é gargalo e ponto único daquela partida (mitigado com predição de movimento e reconciliação no cliente, e pelo ciclo curto — se cai, perde-se uma partida, não o jogo inteiro). E baixa latência global exige instâncias em várias regiões perto dos jogadores, o que aumenta custo operacional.

### Alternativas que descartamos

- **Microsserviços no gameplay:** HTTP por ação mata a latência, e repartir o estado da partida entre serviços criaria corrida e inconsistência.
- **P2P total:** latência mínima entre vizinhos, mas sem auditoria, sem anti-cheat viável, e com NAT/segurança de rede residencial virando pesadelo.
- **Monolito:** uma simulação global única não escala partidas paralelas nem aproxima o servidor geograficamente dos jogadores.

## Fechamento: o quadro geral

| | E-commerce | Banco | Jogo |
|---|---|---|---|
| Estilo | Microsserviços | Monolito modular | Cliente-servidor tempo real |
| RNF que mandou | Escala e disponibilidade | Consistência e segurança | Latência |
| Consistência | Eventual (pagamento: forte) | Forte, ACID | Forte dentro da partida |
| Escala | Horizontal por serviço | Vertical + réplicas de leitura | Horizontal por partida |
| Custo operacional | Alto, aceito pela escala | Baixo/médio | Médio (multi-região) |

A leitura que fazemos da tabela: em cada sistema, um requisito diferente "mandou" na decisão, e por isso três estilos diferentes. Foi a conclusão que mais aprendemos com esse trabalho.
