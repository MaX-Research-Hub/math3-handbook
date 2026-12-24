---
title: Grafici semilogaritmici
source: content/S18-exponentials-and-logarithms/10-half-lives/05-hlf-semi-log.md
source_hash: "e9f922b7"
translator: agent
reviewed_by: ""
---

Alcune misure seguono un modello esponenziale? Su un grafico ordinario i punti stanno su una curva, e molte curve si somigliano. Il logaritmo trasforma la curva di un modello esponenziale in una retta, facile da riconoscere e da misurare.

## Dati esponenziali su una retta

::: proposition prop:hlf-straight (Il logaritmo di un modello esponenziale)
Sia $Q(t) = a \cdot b^t$ con $a > 0$ e $b > 0$. Allora per ogni $t$,
$$ \log Q(t) = \log a + t \log b, $$
quindi i punti $(t, \log Q(t))$ stanno sulla retta con pendenza $m = \log b$ e intercetta $c = \log a$. Viceversa, se $\log Q(t) = m t + c$ per ogni $t$, allora $Q(t) = 10^c \cdot \left(10^m\right)^t$.
:::

::: proof
Per la proprietà del prodotto e la proprietà della potenza (@thm:logl-product, @thm:logl-power), $\log\left(a \, b^t\right) = \log a + \log b^t = \log a + t \log b$. Viceversa, se $\log Q(t) = mt + c$, allora per la definizione di [[common-logarithm|logaritmo decimale]], $Q(t) = 10^{mt + c} = 10^c \cdot 10^{mt} = 10^c \cdot \left(10^m\right)^t$, per le proprietà delle potenze (@thm:rexp-laws).
:::

La @fig:hlf-semilog-pair mostra il modello $Q(t) = 50 \cdot 1.5^t$ due volte. A sinistra l'asse verticale porta $Q$ e il grafico è una curva. A destra porta $\log Q$ e il grafico è una retta con pendenza $\log 1.5 \approx 0.176$.

::: figure fig:hlf-semilog-pair {fig=s18-hlf-semilog-pair width=0.9}
(a) I punti di $Q(t) = 50 \cdot 1.5^t$ per $t = 0, 1, \ldots, 8$ su un grafico ordinario. (b) Gli stessi punti con l'altezza $\log Q$. Stanno sulla retta $y = 1.699 + 0.176\,t$.
:::

## Carta semilogaritmica

Una carta con una scala verticale speciale ci evita di calcolare ogni $\log Q$.

::: definition def:hlf-semi-log-graph (Grafico semilogaritmico)
Un **grafico semilogaritmico** colloca il punto di valore $Q$ all'altezza $\log Q$, ma segna l'asse con i valori di $Q$. L'asse orizzontale ha la scala usuale. La carta con questa griglia si chiama carta semilogaritmica.
:::

Su un grafico semilogaritmico le tacche 1, 10, 100 e 1000 sono a distanze uguali, perché i loro logaritmi sono 0, 1, 2 e 3 (@fig:hlf-semilog-paper). Ogni passo della stessa lunghezza moltiplica per 10, e ogni passo di lunghezza $\log 2 \approx 0.301$ moltiplica per 2.

::: figure fig:hlf-semilog-paper {fig=s18-hlf-semilog-paper width=0.65}
Carta semilogaritmica per i valori da 1 a 1000. Le linee della griglia sono a $1, 2, \ldots, 9, 10, 20, \ldots$, e le linee numerate 1, 10, 100 e 1000 sono a distanze uguali. I punti rappresentano una coltura che raddoppia ogni ora, da 3 cellule a 768 cellule. Stanno su una retta che sale di $\log 2$ ogni ora.
:::

Per la @prop:hlf-straight, la pendenza della retta su un grafico semilogaritmico dà il fattore di crescita $b = 10^m$. Un incremento di $\log 2$ è un raddoppio, quindi leggiamo il tempo di raddoppio e il tempo di dimezzamento dalla pendenza:
$$ T = \frac{\log 2}{m} \ \text{ se } m > 0, \qquad H = \frac{\log 2}{-m} \ \text{ se } m < 0. $$

::: pitfall pit:hlf-no-zero (Su un asse semilogaritmico non c'è 0)
Un asse semilogaritmico non ha una tacca per lo 0 né per i numeri negativi, perché non hanno logaritmo. Se una misura è 0, non possiamo disegnarla su carta semilogaritmica, e nessun modello esponenziale la descrive.
:::

## Adattare un modello ai dati

I dati reali non stanno esattamente su una retta. Tracciamo una [[trend-line|retta di tendenza]] tra i punti sul grafico semilogaritmico, e poi leggiamo il modello dalla retta.

::: example ex:hlf-dice (Un tempo di dimezzamento con i dadi)
Una classe lancia 200 dadi. Dopo ogni lancio toglie i dadi che mostrano un 6, e rilancia gli altri. I conteggi dopo i lanci $n = 0, 1, \ldots, 12$ sono 200, 166, 141, 118, 99, 80, 69, 57, 45, 38, 33, 26 e 21. Trova un modello e il tempo di dimezzamento.

La @fig:hlf-dice mostra i conteggi su un grafico semilogaritmico. I punti stanno vicino a una retta, quindi un modello esponenziale va bene. Due punti della retta tracciata a occhio sono $(0, \log 200) = (0, 2.30)$ e $(12, 1.33)$. La pendenza è $m = \frac{1.33 - 2.30}{12} \approx -0.081$, quindi $b = 10^{-0.081} \approx 0.830$ e $N(n) \approx 200 \cdot 0.830^n$. Il tempo di dimezzamento è $H = \frac{0.301}{0.081} \approx 3.7$ lanci.
:::

::: figure fig:hlf-dice {fig=s18-hlf-dice width=0.7}
I conteggi dei dadi nell'@ex:hlf-dice su un grafico semilogaritmico, con la retta di tendenza tracciata a occhio. La retta scende di $\log 2$ in circa 3.7 lanci, quindi il numero di dadi si dimezza ogni 3.7 lanci.
:::

Ogni dado mostra un 6 con probabilità $\frac16$, quindi ci aspettiamo che $\frac56$ dei dadi resti dopo ogni lancio. La teoria dà $b = \frac56 \approx 0.833$ e $H = \frac{\log 2}{\log 1.2} \approx 3.80$ lanci, vicino ai valori misurati.

::: remark rem:hlf-not-straight (Quando i punti si curvano)
Se i punti su un grafico semilogaritmico si curvano, il modello non è esponenziale. La crescita lineare $Q = 10 + 5t$ dà una curva che si piega verso il basso su un grafico semilogaritmico, perché ogni passo di 5 moltiplica per un fattore sempre più piccolo. Il Capitolo 11 usa una scala logaritmica anche sull'asse orizzontale.
:::

::: check chk:hlf-semi-log
1. Sulla carta semilogaritmica, di quanti passi di fattore 10 la linea 3 sta sopra la linea 1? E la linea 30?
2. Una retta su un grafico semilogaritmico passa per $(0, 40)$ e $(5, 640)$, nei valori di $Q$. Trova il modello e il tempo di raddoppio.
3. I punti $(t, \log Q)$ di un insieme di dati stanno sulla retta $y = 3 - 0.15\,t$. Trova il modello e il tempo di dimezzamento.
4. Perché la curva $Q = 2^t + 100$ non dà una retta su un grafico semilogaritmico?
:::
