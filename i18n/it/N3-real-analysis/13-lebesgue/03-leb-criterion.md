---
title: Criterio di Lebesgue
source: content/N3-real-analysis/13-lebesgue/03-leb-criterion.md
source_hash: "bc93e8d3"
translator: agent
reviewed_by: ""
---

Il criterio di Riemann richiede una partizione con una piccola differenza $U(f, P) - L(f, P)$ (@thm:riemann-criterion). La differenza è una somma di oscillazioni moltiplicate per lunghezze. I pezzi dove $f$ oscilla poco contribuiscono poco. I pezzi dove $f$ oscilla molto devono avere una lunghezza totale piccola. Il criterio di Lebesgue dice quando ciò è possibile.

## Il criterio

::: theorem thm:leb-criterion (Criterio di Lebesgue)
Una funzione limitata $f \colon [a, b] \to \mathbb{R}$ è integrabile secondo Riemann se e solo se l'insieme $D$ dei punti in cui $f$ non è continua ha misura nulla.
:::

Per una partizione $P$ con punti $a = x_0 < \dots < x_m = b$ e pezzi $J_i = [x_{i-1}, x_i]$ di lunghezze $\Delta x_i$, la differenza è
$$ U(f, P) - L(f, P) = \sum_{i = 1}^{m} \operatorname{osc}(f, J_i) \, \Delta x_i . $$ {#eq:leb-gap}

::: proof
Supponiamo dapprima che $f$ sia integrabile. Per la @prop:leb-oscillation-closed e la @prop:leb-countable-union basta mostrare che ogni insieme $D_{1/n}$ ha misura nulla. Fissiamo $n$ e $\varepsilon > 0$, e scegliamo una partizione $P$ con $U(f, P) - L(f, P) < \varepsilon / n$. Chiamiamo un pezzo $J_i$ cattivo se il suo interno $(x_{i-1}, x_i)$ contiene un punto $x$ di $D_{1/n}$. Allora $J_i$ contiene un $J_\delta$ attorno a $x$ per $\delta$ abbastanza piccolo, quindi $\operatorname{osc}(f, J_i) \ge \omega_f(x) \ge 1/n$. Per l'@eq:leb-gap,
$$ \frac1n \sum_{\text{cattivi } i} \Delta x_i \le U(f, P) - L(f, P) < \frac{\varepsilon}{n} , $$
quindi i pezzi cattivi hanno lunghezza totale minore di $\varepsilon$. Gli altri punti di $D_{1/n}$ sono tra gli $m + 1$ punti $x_i$. Sostituiamo ogni pezzo cattivo con un intervallo aperto che lo contiene e ha lunghezza $\Delta x_i + \varepsilon / m$. Copriamo ogni $x_i$ con un intervallo aperto di lunghezza $\varepsilon / (m + 1)$. Questi intervalli aperti coprono $D_{1/n}$ e la loro lunghezza totale è minore di $3 \varepsilon$. Dunque $D_{1/n}$ ha misura nulla.

Viceversa, supponiamo che $D$ abbia misura nulla e sia $|f| \le B$ su $[a, b]$. Sia $\eta > 0$. L'insieme $D_\eta$ è un sottoinsieme di $D$, quindi ha misura nulla, ed è chiuso e limitato, dunque compatto. Copriamolo con intervalli aperti di lunghezza totale minore di $\eta$, e teniamone un numero finito che lo copra ancora. La loro unione $G$ è unione di un numero finito di intervalli aperti disgiunti, di lunghezza totale minore di $\eta$. L'insieme $K = [a, b] \setminus G$ è unione di un numero finito di intervalli chiusi, e $\omega_f(x) < \eta$ in ogni $x \in K$.

Per ogni $x \in K$ scegliamo $\delta_x > 0$ con $\operatorname{osc}(f, J_{\delta_x}) < \eta$. Gli intervalli aperti $(x - \delta_x, x + \delta_x)$ coprono il compatto $K$. Sia $\delta$ un numero di Lebesgue di questo ricoprimento (@thm:cpt-lebesgue-number). Scegliamo una partizione $P$ che contenga gli estremi degli intervalli di $G$ che stanno in $[a, b]$, e che divida $K$ in pezzi di lunghezza minore di $\delta$. Ogni pezzo di $P$ sta nella chiusura di $G$ oppure in $K$.

I pezzi nella chiusura di $G$ hanno lunghezza totale al più $\eta$, e $\operatorname{osc}(f, J_i) \le 2 B$ su ciascuno. Un pezzo $J_i$ in $K$ ha diametro minore di $\delta$, quindi sta in qualche $(x - \delta_x, x + \delta_x)$, e $\operatorname{osc}(f, J_i) \le \eta$. Per l'@eq:leb-gap,
$$ U(f, P) - L(f, P) \le 2 B \eta + \eta (b - a) . $$
Questo è minore di ogni $\varepsilon > 0$ dato per $\eta$ abbastanza piccolo. Dunque $f$ è integrabile per il criterio di Riemann.
:::

La @fig:leb-criterion-proof mostra la partizione nella seconda metà della dimostrazione.

::: figure fig:leb-criterion-proof {fig=n3-leb-criterion-proof width=0.85}
La partizione nella dimostrazione del @thm:leb-criterion per una funzione con due salti. I due intervalli brevi attorno ai salti hanno lunghezza totale piccola, e su di essi l'oscillazione è grande. Altrove i pezzi sono brevi, e la fascia tra l'estremo inferiore e l'estremo superiore su ogni pezzo è sottile. La differenza $U(f, P) - L(f, P)$ è l'area totale delle fasce.
:::

## Celle cattive

La dimostrazione suggerisce un test. Dividi $[a, b]$ in $n$ celle di lunghezza $h = (b - a)/n$, e somma le lunghezze delle celle in cui l'oscillazione è almeno $\varepsilon$.

::: algorithm alg:leb-bad-intervals (Le celle cattive di una partizione)
1. dati $a < b$, $n$, $\varepsilon > 0$ e le oscillazioni $\operatorname{osc}(f, J_i)$ di $f$ sulle celle $J_i$
2. poni $h = (b - a)/n$ e $\beta = 0$
3. per $i = 1, \dots, n$
4. | se $\operatorname{osc}(f, J_i) \ge \varepsilon$, poni $\beta = \beta + h$
5. restituisci $\beta$
:::

Il programma `oscillation` segue l'algoritmo, con le celle numerate a partire da $0$. I passi da 2 a 5 corrispondono a queste righe.

```go file=examples/N3/oscillation/oscillation.go region=bad
h := (b - a) / float64(n)
bad := 0.0
for i := 0; i < n; i++ {
    if osc(i) >= eps {
        bad += h
    }
}
return bad
```

::: proposition prop:leb-bad-length (Celle cattive e integrabilità)
Sia $f$ limitata su $[a, b]$ e sia $\beta_n(\varepsilon)$ il valore prodotto dall'@alg:leb-bad-intervals. Allora $f$ è integrabile se e solo se $\beta_n(\varepsilon) \to 0$ per $n \to \infty$, per ogni $\varepsilon > 0$.
:::

::: proof
Sia $P_n$ la partizione nelle $n$ celle e sia $|f| \le B$. Per l'@eq:leb-gap, le celle cattive danno $\varepsilon \beta_n(\varepsilon) \le U(f, P_n) - L(f, P_n)$, e tutte le celle insieme danno $U(f, P_n) - L(f, P_n) \le 2 B \beta_n(\varepsilon) + \varepsilon (b - a)$. Se $f$ è integrabile, la differenza tende a $0$ quando la maglia tende a $0$, poiché le somme superiore e inferiore sono l'estremo superiore e l'estremo inferiore delle somme di Riemann di $P_n$ (@thm:riemann-sums-converge). Quindi $\beta_n(\varepsilon) \to 0$. Viceversa, la seconda disuguaglianza e il criterio di Riemann danno l'integrabilità.
:::

Il programma calcola esattamente l'oscillazione della funzione di Thomae su una cella: è $1/q$ per il più piccolo $q$ tale che la cella contiene una frazione $p/q$. Per $\varepsilon = 0.1$ ottiene $\beta_n = 0.44$, $0.048$ e $0.0048$ per $n = 100$, $1000$ e $10\,000$. Le celle cattive sono quelle che contengono una delle $33$ frazioni di $[0, 1]$ con $q \le 10$, quindi $\beta_n$ decresce come $1/n$. La sezione successiva spiega perché una funzione di questo tipo è integrabile.

::: check chk:leb-criterion
1. Usa il criterio per dimostrare che la funzione indicatrice di $\{1, \frac12, \frac13, \dots\}$ è integrabile su $[0, 1]$.
2. Usa il @thm:leb-criterion per dimostrare che la funzione indicatrice dell'insieme di Cantor è integrabile su $[0, 1]$. Qual è il suo integrale?
3. Nella prima metà della dimostrazione, perché i punti $x_i$ della partizione hanno bisogno di un ricoprimento a parte?
:::
