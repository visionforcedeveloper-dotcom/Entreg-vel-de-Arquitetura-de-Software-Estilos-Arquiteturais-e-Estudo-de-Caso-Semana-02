# Parte 1 — Análise dos Sistemas

Antes de escolher qualquer arquitetura, a gente discutiu bastante o que cada sistema realmente precisa. A conclusão que chegamos é que o mais importante dessa etapa foi entender **qual requisito não-funcional é o mais crítico em cada caso**, porque no fim é ele que manda na decisão. Um sistema "rápido" e um sistema "correto" querem dizer coisas completamente diferentes dependendo do contexto.

## 1. E-commerce (Varejo Online)

### Contexto

Pensamos numa plataforma de varejo online de médio porte: catálogo grande, carrinho, checkout, pagamento e integração com transportadoras. O detalhe que mais pesa na hora de arquitetar é o padrão de tráfego: a maioria dos dias é tranquilo, mas na Black Friday e no Natal o acesso explode de uma hora pra outra, sem muito aviso. E o time é organizado por domínio (um grupo cuida do catálogo, outro de pagamento, outro de logística).

### Requisitos não-funcionais críticos

O que discutimos como essencial:

- **Escalabilidade pra picos.** Na Black Friday o tráfego pode multiplicar de 10 a 50 vezes em poucas horas. Não faz sentido pagar por essa capacidade o ano inteiro, então a arquitetura precisa escalar e desescalar rápido.
- **Tolerância a falhas com degradação "aceitável".** Se o módulo de recomendação cair no meio da campanha, é ruim, mas a venda continua. Agora, se o checkout cai, a empresa para de faturar. Precisamos de falhas contidas, não de falhas em cascata.
- **Consistência eventual em quase tudo.** A vitrine mostrar o estoque levemente defasado por alguns segundos? Ninguém morre. O catálogo convergir depois? Ok. Só o pagamento em si precisa de consistência forte.
- **Deploys independentes.** O time do catálogo quer lançar uma feature sem esperar o time de pagamentos terminar a dele.

No fim, o atributo dominante é **escala com disponibilidade**, e a consistência forte só importa num ponto bem específico (a autorização do pagamento).

## 2. App Bancário (Core + Mobile)

### Contexto

Um banco digital: conta, PIX, cartões, investimentos, extrato. Aqui a conversa mudou de figura. O volume de transações até que é alto, mas é previsível (não existe "Black Friday do PIX"). O que existe é uma regulação pesada por trás: Banco Central, LGPD, auditoria, sigilo bancário. E qualquer erro de saldo vira notícia e processo.

### Requisitos não-funcionais críticos

- **Segurança extrema.** Um ataque aqui não é "a página saiu do ar", é dinheiro indo embora e problema com o regulador. Autenticação forte, criptografia, mínimo privilégio possível.
- **Consistência forte, sem discussão.** Uma transferência é débito na conta A e crédito na conta B, ou não é nada. Se cair no meio, volta tudo. Não existe versão "eventualmente consistente" de dinheiro sumindo.
- **Auditoria de tudo.** Cada operação precisa deixar rastro: quem fez, quando, o quê, de onde. E esse rastro não pode ser editável depois.
- **Idempotência.** Se o cliente apertar duas vezes no botão do PIX por causa de lentidão, ele não pode pagar duas vezes.
- **Disponibilidade alta, mas com uma ordem de prioridade.** Um minuto fora do ar é incômodo. Um centavo errado é desastre. Ou seja: integridade vem antes de disponibilidade.

O atributo dominante é **integridade**. A escala existe, mas como é previsível, ela é administrável de formas mais simples.

## 3. Jogo Multiplayer Online (competitivo, tempo real)

### Contexto

Um jogo online competitivo (pensamos numa arena estilo shooter) com partidas de 5 a 20 jogadores, matchmaking, ranking e chat. A diferença crucial pros outros dois sistemas: aqui a experiência degrada de forma **irreversível**. Se o e-commerce fica lento, o cliente espera. Se o jogo laga, o jogador sai e não volta, porque morreu por causa do lag.

### Requisitos não-funcionais críticos

- **Latência ultrabaixa.** O tempo entre o jogador apertar o botão e ver o resultado na tela tem que ficar em dezenas de milissegundos. Passando de ~100ms, o jogo começa a ficar injusto e a sensação vira "joguei e morri sem ver".
- **Sincronização de estado.** Todos os jogadores precisam ver o mesmo mundo, e alguém tem que ser o juiz. Se cada cliente decidir por conta própria o que aconteceu, abre a porta pra trapaça.
- **Muitos eventos pequenos e frequentes.** Posição, tiro, dano, coleta — dezenas de mensagens por segundo por jogador. São eventos minúsculos, mas constantes.
- **Tolerância a perda de pacote.** Se um pacote some, o jogo interpola e segue. Não pode travar a partida por causa de um pacote perdido.
- **Escalabilidade por partida.** Milhares de partidas simultâneas — mas cada uma é uma "ilha" de estado isolada, que nasce e morre junto com a partida.

O atributo dominante é **latência**. Tudo na arquitetura desse sistema se subordina a encurtar o caminho entre a ação do jogador e a resposta na tela.
