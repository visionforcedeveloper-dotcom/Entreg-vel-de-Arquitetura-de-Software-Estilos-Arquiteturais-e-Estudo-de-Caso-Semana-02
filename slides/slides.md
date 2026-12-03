# Apresentação Oral — Conteúdo dos Slides

> Cada bloco abaixo é um slide. Copiar pro Google Slides (ou PowerPoint) e exportar em PDF. Tempo alvo: 10–12 minutos.
> Lembrete do grupo: não ler o slide, usar ele só de apoio. A fala deve defender a escolha.

---

## Slide 1
**Arquitetura Não É Moda**
Escolhendo estilos arquiteturais para três sistemas reais
E-commerce • App Bancário • Jogo Multiplayer

[Integrantes] — [Disciplina] — [Data]

## Slide 2
Começamos achando que a resposta era "microsserviços" nos três.

Não era.

**A pergunta que guiou o trabalho:** qual requisito não-funcional é o mais crítico em cada sistema?

## Slide 3
Como decidimos

- Contexto de cada sistema
- Requisito não-funcional crítico
- Escolha do estilo + trade-off assumido
- Alternativas descartadas (e por quê)

## Slide 4
**E-commerce — o que ele precisa**

- Tráfego multiplica 10–50x na Black Friday (e desce em janeiro)
- Vitrine pode falhar, checkout não
- Consistência eventual ok... exceto no pagamento
- Times por domínio, deploy independente

## Slide 5
**E-commerce → Microsserviços**

- Escala só o domínio sob carga, desmonta depois
- Falha contida: cai a recomendação, fallback mostra "mais vendidos"
- Catálogo faz deploy sem esperar pagamentos
- Custo assumido: rede, observabilidade, maturidade DevOps

## Slide 6
Por que não monolito no e-commerce?

- Bug na vitrine derruba o caixa junto
- Todos os times competem pelo mesmo deploy
- SOA/ESB: mesmo desacoplamento, mais peso

## Slide 7
**App Bancário — o que ele precisa**

- Uma transferência é débito + crédito, ou não é nada
- Auditoria imutável de cada operação
- Segurança: um ataque aqui é dinheiro indo embora
- Integridade vem antes de disponibilidade

## Slide 8
**App Bancário → Monolito Modular**

- ACID no monolito é trivial (uma transação)
- Distribuído viraria saga/compensação: mais lento, mais arriscado
- Auditoria centralizada = superfície regulatória menor
- Escala previsível: réplicas de leitura bastam

## Slide 9
Contra o hype: por que NÃO microsserviços no banco?

O banco não precisa de escala — precisa de integridade.

Microsserviço otimiza escala e autonomia, e **paga em consistência distribuída**.

Trocamos o requisito nº 1 por um requisito que não falta? Não faz sentido.

## Slide 10
**Jogo Multiplayer — o que ele precisa**

- Dezenas de ms entre ação e resposta na tela
- ~100ms de latência = jogador morre por lag e desinstala
- Todos veem o mesmo mundo, com um juiz
- Milhares de partidas simultâneas (ilhas de estado)

## Slide 11
**Jogo Multiplayer → Cliente-Servidor com WebSockets**

- Conexão persistente: servidor empurra o estado na hora
- Sem HTTP por ação (cada hop = dezenas de ms)
- Servidor autoritativo: consistência + anti-cheat de graça
- Partida = instância efêmera → escala horizontal natural
- Custo assumido: multi-região, perto dos jogadores

## Slide 12
Por que não as alternativas no jogo?

- **Microsserviços no gameplay:** HTTP por tiro mata a latência
- **P2P:** o cheater vira juiz do próprio julgamento
- **Monolito:** não escala partidas nem aproxima regiões

## Slide 13
O que descobrimos

| | E-commerce | Banco | Jogo |
|---|---|---|---|
| Estilo | Microsserviços | Monolito modular | C-S tempo real |
| RNF que mandou | Escala | Consistência | Latência |
| Consistência | Eventual* | Forte (ACID) | Forte na partida |

*exceto pagamento

Três sistemas, três estilos — cada um pelo motivo certo.

## Slide 14
Não existe bala de prata

- Cada estilo otimiza um atributo e piora outro
- Brooks (1986): nenhum avanço único resolve a complexidade essencial
- Requisitos não-funcionais reais **brigam entre si**
- Escolher arquitetura = escolher quais problemas aceitar ter

## Slide 15
O contexto de negócio manda

- **Orçamento:** microsserviço exige SRE e observabilidade — caro
- **Equipe (Lei de Conway):** 5 pessoas não mantêm 20 serviços
- **Tempo de mercado:** monólito modular valida o produto em semanas
- **Regulação:** banco não troca consistência por velocidade

## Slide 16
Conclusão

- E-commerce: microsserviços — escala por domínio
- Banco: monolito modular — ACID, auditoria, custo
- Jogo: cliente-servidor tempo real — latência e sincronização

Caminho saudável: começar modular, extrair serviços quando a dor aparecer,
tempo real onde a latência manda.

**Arquitetura boa alinha tecnologia ao momento do negócio.**

## Slide 17
Perguntas

Obrigado!
[Link do repositório]
