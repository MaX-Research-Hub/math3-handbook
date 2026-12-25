---
title: Disegnare un grafico a torta
source: content/S8-patterns-rules-and-data/09-which-graph/02-wgr-draw.md
source_hash: "f911c798"
translator: agent
reviewed_by: ""
---

Per disegnare un grafico a torta, ti serve l'angolo di ogni fetta. Tutta la classe di 24 bambini riempie il giro completo di $360^\circ$ (@sec:prot-degrees). Quindi a ogni bambino toccano $360^\circ \div 24 = 15^\circ$.

| Modo | Bambini | Angolo |
| --- | --- | --- |
| a piedi | 12 | $12 \times 15^\circ = 180^\circ$ |
| in autobus | 6 | $6 \times 15^\circ = 90^\circ$ |
| in macchina | 4 | $4 \times 15^\circ = 60^\circ$ |
| in bicicletta | 2 | $2 \times 15^\circ = 30^\circ$ |
| tutti | 24 | $360^\circ$ |

Controlla che gli angoli facciano $360^\circ$, come dice la @prop:wgr-whole. Poi disegna le fette con un goniometro, una dopo l'altra, come nella @fig:wgr-draw.

::: figure fig:wgr-draw {fig=s8-wgr-draw width=1}
Disegnare un grafico a torta in tre passi. (a) Disegna un cerchio e una linea dal centro verso l'alto. (b) Misura $180^\circ$ da quella linea e disegna la fetta «a piedi». (c) Continua dall'ultima linea: $90^\circ$, poi $60^\circ$. L'ultima fetta, $30^\circ$, è quello che resta.
:::

1. Disegna un cerchio con un compasso e segna il centro.
2. Disegna una linea dal centro alla cima del cerchio.
3. Metti il goniometro su questa linea, misura il primo angolo e disegna la sua linea.
4. Misura ogni angolo successivo dall'ultima linea che hai disegnato.
5. Scrivi il nome di ogni fetta dentro, o accanto.

L'ultima fetta è quello che resta. Misura anche quella: se non è l'angolo che c'è nella tua tabella, uno degli angoli precedenti è sbagliato.

::: example ex:wgr-day (Una giornata di 24 ore)
Kim dorme 9 ore, è a scuola 6 ore, gioca 3 ore e mangia per 2 ore. Le altre 4 ore sono per il resto. Una giornata ha 24 ore, quindi ogni ora vale $360^\circ \div 24 = 15^\circ$. Il sonno è $9 \times 15^\circ = 135^\circ$, la scuola è $90^\circ$, il gioco è $45^\circ$, i pasti sono $30^\circ$ e il resto è $60^\circ$. La @fig:wgr-day mostra la sua giornata.
:::

::: figure fig:wgr-day {fig=s8-wgr-day width=0.5}
La giornata di 24 ore di Kim. Ogni ora è una fetta di $15^\circ$.
:::

::: pitfall pit:wgr-not-whole (Una torta che non arriva a 360)
Ben ha 20 bambini e dà a ogni bambino $10^\circ$. Le sue fette fanno solo $200^\circ$ e una parte del cerchio resta vuota. L'angolo per ciascuno è sempre $360^\circ$ diviso per il totale: qui $360^\circ \div 20 = 18^\circ$.
:::

::: check chk:wgr-draw
1. Un grafico a torta mostra 36 bambini. Che angolo tocca a un bambino?
2. In una classe di 30 bambini, 10 bambini preferiscono i gatti. Qual è l'angolo della loro fetta?
3. Gli angoli di tre fette sono $150^\circ$, $120^\circ$ e $70^\circ$. Possono formare un grafico a torta? Spiega.
:::
