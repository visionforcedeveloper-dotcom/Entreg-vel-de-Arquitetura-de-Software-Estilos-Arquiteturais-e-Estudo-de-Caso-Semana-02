# Bônus — Como o Jogo Multiplayer se comunica

Escolhemos o jogo pro bônus porque é o caso em que a decisão arquitetural mais "aparece": dá pra ver no desenho por que WebSockets e instâncias por partida fazem sentido, e por que microsserviços no gameplay não.

O diagrama abaixo (nível de contexto do C4, com um zoom na zona de tempo real) renderiza direto no GitHub:

```mermaid
flowchart TB
    subgraph CLIENTES["Jogadores (clientes)"]
        C1["Cliente A<br/>(render + predição)"]
        C2["Cliente B"]
        C3["Cliente C"]
    end

    subgraph APOIO["Serviços de apoio (sem restrição de latência)"]
        AUTH["Login / Conta<br/>(REST + token)"]
        MM["Matchmaking<br/>(fila por skill e região)"]
        RANK["Ranking"]
        STORE["Loja"]
    end

    subgraph REALTIME["Zona de tempo real — caminho crítico"]
        GS1["Servidor de Jogo #1<br/>Partida A (autoritativo)"]
        GS2["Servidor de Jogo #2<br/>Partida B (autoritativo)"]
    end

    PROV["Provisionador de partidas"]
    BUS["Message Broker<br/>(eventos: fim de partida, resultado, XP)"]

    C1 -->|login| AUTH
    C2 -->|login| AUTH
    C3 -->|login| AUTH

    C1 -->|entra na fila| MM
    C2 -->|entra na fila| MM
    C3 -->|entra na fila| MM

    MM -->|"evento: partida pronta"| PROV
    PROV --> GS1

    C1 <==>|eventos posição / ação / dano| GS1
    C2 <==>|eventos posição / ação / dano| GS1
    C3 <==>|eventos posição / ação / dano| GS2

    GS1 -->|"evento: partida encerrada"| BUS
    GS2 -->|"evento: partida encerrada"| BUS
    BUS --> RANK
    BUS --> STORE
```

Setas tracejadas (`<==>`) são o canal persistente (WebSocket/UDP). Setas comuns são chamadas e eventos convencionais, sem restrição de latência.

## Lendo o fluxo

1. Login e conta é HTTP normal. Ninguém está com pressa aí, então fica fora do caminho crítico.
2. Os jogadores entram na fila do matchmaking. Quando a partida fecha, o serviço publica "partida pronta".
3. O provisionador sobe (ou reaproveita) uma instância de servidor de jogo. Repare que **cada partida é uma ilha**: nasce, roda, morre. É isso que faz a escala horizontal sair quase de graça — mais jogadores só significa mais instâncias.
4. No gameplay, os clientes ficam conectados por WebSocket ao servidor autoritativo daquela partida. Cada ação (posição, tiro, dano) é um evento; o servidor valida, simula e faz broadcast pros demais. **Nenhuma chamada HTTP por ação** — é exatamente o que mataria a latência.
5. Quando a partida acaba, o servidor publica um evento no broker. Ranking e loja reagem quando quiserem, sem participar do caminho de tempo real.

## Por que o desenho confirma a decisão

- A zona de tempo real está isolada: só o servidor de jogo e os WebSockets dele estão no caminho da latência.
- Os serviços de apoio são serviços convencionais, desacoplados por eventos — dão conta do recado sem contaminar o gameplay.
- A escala vem do padrão "uma instância por partida", não de fatiar o gameplay em microsserviços (que só adicionaria hops de rede e latência entre eles).
