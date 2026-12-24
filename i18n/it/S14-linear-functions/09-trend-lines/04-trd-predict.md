---
title: Stime con una retta di tendenza
source: content/S14-linear-functions/09-trend-lines/04-trd-predict.md
source_hash: "a179209a"
translator: agent
reviewed_by: ""
---

Ogni due giorni Mai misura la sua pianta di fagiolo. La tabella dà l'altezza della pianta in centimetri.

| giorno | 2 | 4 | 6 | 8 | 10 | 12 |
|---|---|---|---|---|---|---|
| altezza (cm) | 5 | 6 | 10 | 14 | 15 | 19 |

Quanto era alta la pianta il giorno 7, quando non l'ha misurata? Quanto sarà alta il giorno 14? Una retta di tendenza dà una stima per entrambe le domande. In questa sezione la usiamo e vediamo quali stime possiamo considerare affidabili.

## La retta di tendenza della pianta

Il gruppo di sinistra, giorni 2, 4 e 6, ha il punto delle medie $(4, 7)$, poiché $5 + 6 + 10 = 21$. Il gruppo di destra, giorni 8, 10 e 12, ha $(10, 16)$, poiché $14 + 15 + 19 = 48$. La pendenza è $\frac{16 - 7}{10 - 4} = \frac{9}{6} = \frac{3}{2}$, e la retta di tendenza è $y = 7 + \frac{3}{2}(x - 4)$, cioè $y = \frac{3}{2}x + 1$. La @fig:trd-plant mostra i dati e la retta.

::: figure fig:trd-plant {fig=s14-trd-plant width=0.65}
Le altezze della pianta di fagiolo e la retta di tendenza $y = \frac{3}{2}x + 1$. La stima per il giorno 7 cade tra i dati, mentre la stima per il giorno 14 cade a destra dei dati.
:::

La pendenza di una retta di tendenza è un [[rate|tasso]], come nel Capitolo 2. Qui dice che la pianta cresce circa $\frac{3}{2}$ cm al giorno.

::: proposition prop:trd-rate (La pendenza come tasso)
Sulla retta $y = mx + b$, se $x$ cresce di $h$, allora $y$ cresce di $mh$.
:::

::: proof
In $x$ la retta dà $mx + b$, e in $x + h$ dà $m(x + h) + b = mx + b + mh$. La differenza è $mh$.
:::

Quindi, secondo la retta di tendenza, la pianta cresce circa $\frac{3}{2} \times 4 = 6$ cm in 4 giorni. La proposizione vale per la retta, non per i dati: dal giorno 4 al giorno 8 la pianta è cresciuta di 8 cm.

## Tra i dati e fuori dai dati

::: example ex:trd-day7 (Una stima dentro i dati)
Stima l'altezza della pianta il giorno 7.

Passo 1. La retta di tendenza è $y = \frac{3}{2}x + 1$.

Passo 2. In $x = 7$ dà $\frac{3}{2} \times 7 + 1 = \frac{21}{2} + 1 = 11.5$.

Quindi la pianta era alta circa 11.5 cm il giorno 7. Il giorno 7 cade tra i giorni misurati 6 e 8, in cui la pianta era alta 10 cm e 14 cm. La stima cade tra queste altezze, quindi è credibile. Questa è un'[[linear-interpolation|interpolazione lineare]] lungo la retta di tendenza.
:::

::: example ex:trd-day14 (Una stima poco fuori dai dati)
In $x = 14$ la retta di tendenza dà $\frac{3}{2} \times 14 + 1 = 22$. Quindi la pianta potrebbe essere alta circa 22 cm il giorno 14. Il giorno 14 cade fuori dai giorni misurati, quindi questa stima è un'ipotesi: suppone che la pianta mantenga lo stesso tasso di crescita per altri due giorni. Per un breve periodo dopo i dati questo è spesso ragionevole.
:::

::: example ex:trd-day365 (Un controesempio: molto fuori dai dati)
In $x = 365$ la retta di tendenza dà $\frac{3}{2} \times 365 + 1 = 548.5$. Una pianta di fagiolo alta più di 5 m dopo un anno non è credibile. La pianta smette di crescere, e la retta non lo sa. Una retta di tendenza descrive i dati, e può trarre in inganno molto lontano dai dati.
:::

::: pitfall pit:trd-cause (Una tendenza non è una causa)
In estate, una città vende più gelati e più persone fanno il bagno. Il grafico a dispersione dei gelati venduti e dei bagnanti al giorno sale. Lan dice che il gelato fa fare il bagno alle persone. Ma entrambe le quantità crescono con il caldo del giorno. Una tendenza tra due quantità mostra che vanno insieme, non che una causa l'altra.
:::

::: check chk:trd-predict
1. Usa la retta di tendenza $y = \frac{3}{2}x + 1$ per stimare l'altezza della pianta il giorno 9.
2. Secondo la retta di tendenza, di quanto cresce la pianta in 10 giorni?
3. Una retta di tendenza per la massa di un cucciolo è $w = 2t + 3$, con $w$ in chilogrammi e $t$ in mesi, basata su dati dei mesi da 2 a 8. Stima la massa a 5 mesi. Ti fidi della stima per 120 mesi? Spiega.
4. Le città con più negozi hanno anche più scuole. Sono i negozi a causare le scuole? Spiega.
:::
