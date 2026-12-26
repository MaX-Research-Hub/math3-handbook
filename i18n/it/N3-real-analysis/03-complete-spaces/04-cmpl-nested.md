---
title: Insiemi chiusi incapsulati
source: content/N3-real-analysis/03-complete-spaces/04-cmpl-nested.md
source_hash: "d568e59e"
translator: agent
reviewed_by: ""
---

In N1, una successione di intervalli chiusi limitati, ciascuno contenuto nel precedente, ha un punto in comune (@prop:reals-nested-intervals). Il punto comune si trova come estremo superiore, il che richiede l'ordine della retta. In uno spazio metrico non c'è ordine, ma una successione incapsulata di insiemi chiusi i cui diametri tendono a $0$ ha comunque un punto in comune quando lo spazio è completo.

::: theorem thm:cmpl-cantor-intersection (Teorema dell'intersezione di Cantor)
Sia $X$ uno spazio metrico completo e siano $F_1 \supseteq F_2 \supseteq F_3 \supseteq \cdots$ insiemi non vuoti e chiusi di $X$ con $\operatorname{diam} F_n \to 0$. Allora l'intersezione $\bigcap_{n} F_n$ è formata da esattamente un punto.
:::

::: proof
Per ogni $n$ scegliamo un punto $x_n \in F_n$. Per $m \ge n$ sia $x_m$ che $x_n$ appartengono a $F_n$, poiché $F_m \subseteq F_n$. Dunque $d(x_m, x_n) \le \operatorname{diam} F_n$. Dato $\varepsilon > 0$, scegliamo $N$ tale che $\operatorname{diam} F_N < \varepsilon$. Per $m, n \ge N$ si ha $d(x_m, x_n) \le \operatorname{diam} F_{\min(m, n)} \le \operatorname{diam} F_N < \varepsilon$. Quindi $(x_n)$ è una successione di Cauchy e ammette un limite $x$ poiché $X$ è completo.

Fissiamo $n$. I termini $x_m$ con $m \ge n$ appartengono a $F_n$ e convergono a $x$. Poiché $F_n$ è chiuso, $x \in F_n$ per il @thm:mtop-closed-sequential. Ciò vale per ogni $n$, quindi $x$ appartiene all'intersezione. Se $y$ fosse un secondo punto dell'intersezione, allora $d(x, y) \le \operatorname{diam} F_n$ per ogni $n$, dunque $d(x, y) = 0$ e $y = x$.
:::

::: lean thm:cmpl-cantor-intersection
:::

Le palle chiuse della @fig:cmpl-nested-balls sono un caso tipico. Ogni palla è contenuta nella precedente e ne ha metà del raggio, e i centri formano una successione di Cauchy che converge al punto comune.

::: figure fig:cmpl-nested-balls {fig=n3-cmpl-nested-balls width=0.5}
Palle chiuse $B_1 \supseteq B_2 \supseteq B_3 \supseteq \cdots$ del piano, ciascuna con metà del raggio della precedente. Per il teorema dell'intersezione di Cantor hanno esattamente un punto comune $x$.
:::

Per una successione incapsulata di intervalli chiusi limitati $[a_n, b_n]$ con lunghezze $b_n - a_n \to 0$, il teorema dà il caso della @prop:reals-nested-intervals con un punto comune. La proposizione di N1 vale anche senza la condizione sulle lunghezze. Questa forza aggiuntiva deriva dalla compattezza degli intervalli chiusi limitati, e il Capitolo 4 dimostra una versione per gli insiemi compatti in ogni spazio metrico.

## Le condizioni sono necessarie

Ciascuna delle tre condizioni del teorema è necessaria: completezza, insiemi chiusi e diametri che tendono a $0$.

::: example ex:cmpl-nested-empty (Insiemi chiusi incapsulati senza punto comune)
1. In $\mathbb{R}$, gli insiemi $F_n = [n, \infty)$ sono non vuoti, chiusi e incapsulati. La loro intersezione è vuota, poiché un numero reale $x$ non appartiene a $F_n$ per ogni $n > x$ (@fig:cmpl-nested-empty). Qui $\operatorname{diam} F_n = \infty$.
2. Su $\mathbb{N}$ prendiamo la metrica discreta, così lo spazio è completo e ogni insieme è chiuso. Gli insiemi $F_n = \{ n, n + 1, n + 2, \dots \}$ sono non vuoti e incapsulati con intersezione vuota. Ognuno ha diametro $1$, quindi i diametri non tendono a $0$.
3. Nello spazio incompleto $\mathbb{Q}$, gli insiemi $F_n = \{ q \in \mathbb{Q} : |q - \sqrt 2| \le \tfrac1n \}$ sono chiusi in $\mathbb{Q}$, non vuoti per la densità di $\mathbb{Q}$, incapsulati e di diametro al più $\tfrac2n$. La loro intersezione è vuota, poiché l'unico candidato $\sqrt 2$ non è razionale.
4. In $\mathbb{R}$, gli intervalli $(0, \tfrac1n)$ sono incapsulati e le loro lunghezze tendono a $0$, ma non sono chiusi e la loro intersezione è vuota.
:::

::: figure fig:cmpl-nested-empty {fig=n3-cmpl-nested-empty width=0.7}
Gli insiemi chiusi $F_n = [n, \infty)$ della retta, disegnati come semirette sopra di essa. Ciascuno è contenuto nel precedente, e il punto $x$ non appartiene alle semirette che iniziano alla sua destra. Quindi nessun punto appartiene a tutte.
:::

Vale anche il viceversa. Se ogni successione incapsulata di insiemi chiusi non vuoti con diametri tendenti a $0$ ha un punto comune, allora lo spazio è completo (@exr:cmpl-nested-converse). Quindi il teorema dell'intersezione di Cantor è un'altra forma di completezza, che parla di insiemi anziché di successioni. Questa è la forma che il Capitolo 9 usa per dimostrare il teorema di Baire: in uno spazio completo, un'intersezione numerabile di aperti densi è densa.

## Un'applicazione: punti che evitano una successione

Ecco un'applicazione del teorema, nello stile del Capitolo 9. Sia $X$ uno spazio metrico completo in cui nessun punto è un punto isolato di $X$. Dimostriamo che nessuna successione $(a_n)$ elenca tutti i punti di $X$. Sia $B_0$ una qualsiasi palla chiusa di raggio positivo. Data una palla chiusa $B_{n-1} = \overline{B}(c, r)$ con $r > 0$, la palla aperta $B(c, r)$ contiene un punto diverso da $c$, poiché $c$ non è isolato. Quindi contiene almeno due punti, e uno di essi, $c'$, è diverso da $a_n$. Scegliamo un raggio $r'$ con $0 < r' \le r/2$, con $r' < d(c', a_n)$ e con $r' < r - d(c, c')$. Allora $B_n = \overline{B}(c', r')$ è contenuta in $B_{n-1}$ e non contiene $a_n$. Le palle $B_n$ sono incapsulate e chiuse con raggi tendenti a $0$, quindi hanno un punto comune. Quel punto è diverso da ogni $a_n$, poiché appartiene a $B_n$.

Con $X = \mathbb{R}$ questa è una nuova dimostrazione che $\mathbb{R}$ è non numerabile (@thm:reals-uncountable). Il ragionamento mostra anche che i sottoinsiemi chiusi non vuoti di $\mathbb{R}$ privi di punti isolati, come l'insieme di Cantor dell'@exr:mtop-cantor-set, sono non numerabili.

::: check chk:cmpl-nested
1. Trova insiemi chiusi non vuoti $F_1 \supseteq F_2 \supseteq \cdots$ di $(0, 1)$, con la sua metrica usuale, i cui diametri tendano a $0$ e la cui intersezione sia vuota.
2. In $\ell^\infty$, sia $F_n$ l'insieme delle successioni $x$ con $|x_k| \le 1$ per ogni $k$ e $x_k = 1$ per $k \le n$. Gli $F_n$ sono chiusi e incapsulati? Qual è la loro intersezione e quali sono i loro diametri?
3. Perché la dimostrazione del teorema richiede che gli insiemi $F_n$ siano incapsulati?
:::
