---
title: Separazione di insiemi convessi
source: content/N7-functional-analysis/04-hahn-banach/06-hahn-separation.md
source_hash: "42435267"
translator: agent
reviewed_by: ""
---

Sia $X$ uno spazio normato. Per $f \in X^*$ con $f \ne 0$ e un numero reale $c$, l'insieme $H = \{ x : f(x) = c \}$ è un iperpiano chiuso. Divide $X$ nei due semispazi $f \le c$ e $f \ge c$. L'iperpiano separa due insiemi $A$ e $B$ se $f \le c$ su $A$ e $f \ge c$ su $B$. Li separa strettamente se $\sup_A f < c < \inf_B f$. Questa sezione mostra che due insiemi convessi disgiunti si possono separare, se uno è aperto oppure con un'ipotesi di compattezza. Lo strumento è il funzionale di Minkowski.

## Un punto e un insieme convesso aperto

::: lemma lem:hahn-point-open (Un punto esterno a un insieme convesso aperto)
Sia $C$ un sottoinsieme convesso aperto e non vuoto di uno spazio normato $X$, e sia $x_0 \in X$ con $x_0 \notin C$. Allora esiste $f \in X^*$ tale che $f(x) < f(x_0)$ per ogni $x \in C$.
:::

::: proof
Scegli $c_0 \in C$. L'enunciato per $C - c_0$ e $x_0 - c_0$ dà quello per $C$ e $x_0$, poiché $f(x - c_0) < f(x_0 - c_0)$ significa $f(x) < f(x_0)$. Dunque possiamo supporre $0 \in C$. Poiché $C$ è aperto, $B(0, r) \subseteq C$ per qualche $r > 0$. Sia $p = p_C$ il funzionale di Minkowski di $C$. Per la @prop:hahn-gauge, $p$ è sublineare, $p(x) \le \lVert x \rVert / r$ e $C = \{ p < 1 \}$.

Ora $x_0 \ne 0$, poiché $0 \in C$. Sia $M = \mathbb{R} x_0$ e $g(t x_0) = t$. Poiché $x_0 \notin C$, si ha $p(x_0) \ge 1$. Per $t > 0$ questo dà $g(t x_0) = t \le t \, p(x_0) = p(t x_0)$. Per $t \le 0$ si ha $g(t x_0) = t \le 0 \le p(t x_0)$. Dunque $g \le p$ su $M$. Per il @thm:hahn-dominated esiste un funzionale lineare $f$ su $X$ con $f = g$ su $M$ e $f \le p$. Allora $f(x) \le \lVert x \rVert/r$ e $-f(x) = f(-x) \le \lVert x \rVert/r$, quindi $f \in X^*$. Per $x \in C$ si ottiene $f(x) \le p(x) < 1 = f(x_0)$.
:::

::: lean lem:hahn-point-open
:::

## Due insiemi convessi

::: theorem thm:hahn-separation-open (Separazione, un insieme aperto)
Siano $A$ e $B$ sottoinsiemi convessi non vuoti e disgiunti di uno spazio normato $X$, con $A$ aperto. Allora esistono $f \in X^*$ e un numero reale $c$ tali che
$$ f(a) < c \le f(b) \qquad \text{per ogni } a \in A , \ b \in B . $$
:::

::: proof
Sia $C = A - B = \{ a - b : a \in A, \ b \in B \}$. È convesso, poiché $A$ e $B$ sono convessi. È aperto, poiché è l'unione degli insiemi aperti $A - b$ al variare di $b \in B$. È non vuoto, e $0 \notin C$, poiché $A \cap B = \emptyset$. Per il @lem:hahn-point-open con $x_0 = 0$ esiste $f \in X^*$ tale che $f(a - b) < 0$, cioè $f(a) < f(b)$, per ogni $a \in A$ e $b \in B$.

Sia $c = \sup_A f$. Allora $c$ è finito, e $f(a) \le c \le f(b)$. Inoltre $f \ne 0$, quindi $f(z) = 1$ per un certo $z$. Per $a \in A$ il punto $a + s z$ appartiene ad $A$ per un certo $s > 0$, poiché $A$ è aperto. Dunque $f(a) < f(a) + s = f(a + s z) \le c$.
:::

::: lean thm:hahn-separation-open
:::

Il @thm:hahn-separation-open è il **teorema di separazione di Hahn-Banach**. La @fig:hahn-separation lo mostra nel piano.

::: figure fig:hahn-separation {fig=n7-hahn-separation width=0.55}
Un disco aperto $A$, disegnato con bordo tratteggiato, e un triangolo chiuso $B$. La retta $f = c$ con $f(x, y) = x + 0.3 y$ e $c = 0.25$ li separa: $f < c$ su $A$ e $f > c$ su $B$.
:::

Nel teorema non serve la compattezza, e gli insiemi possono avere distanza $0$. Per esempio, il semipiano aperto $y < 0$ e il semipiano chiuso $y \ge 0$ sono separati da $f(x, y) = y$ e $c = 0$, ma non strettamente.

## Separazione stretta

::: theorem thm:hahn-separation-strict (Separazione stretta)
Siano $A$ e $B$ sottoinsiemi convessi non vuoti e disgiunti di uno spazio normato $X$, sia $A$ chiuso e sia $B$ compatto. Allora esiste $f \in X^*$ tale che $\sup_A f < \inf_B f$.
:::

::: proof
La funzione $d(x) = \operatorname{dist}(x, A)$ soddisfa $|d(x) - d(y)| \le \lVert x - y \rVert$, quindi è continua. È positiva su $B$, poiché $A$ è chiuso e $A \cap B = \emptyset$. Per il teorema del valor massimo (@thm:mcont-extreme-value), $d$ ha un minimo $2 \delta > 0$ sull'insieme compatto $B$.

Sia $U = A + B(0, \delta)$ l'insieme dei punti $a + u$ con $a \in A$ e $\lVert u \rVert < \delta$. È aperto, come unione di palle aperte. È convesso, come somma di due insiemi convessi. È disgiunto da $B$, poiché ogni punto di $U$ ha distanza $< \delta$ da $A$. Per il @thm:hahn-separation-open esistono $f \in X^*$ e $c$ tali che $f(a) + f(u) < c \le f(b)$ per ogni $a \in A$, $\lVert u \rVert < \delta$ e $b \in B$. Come in quella dimostrazione, $f \ne 0$. L'estremo superiore di $f(u)$ al variare di $\lVert u \rVert < \delta$ è $\delta \lVert f \rVert$. Dunque $\sup_A f \le c - \delta \lVert f \rVert < c \le \inf_B f$.
:::

::: lean thm:hahn-separation-strict
:::

Entrambe le condizioni del teorema sono necessarie. La @fig:hahn-strict mostra un caso in cui valgono, e un caso con due insiemi chiusi che nessuna retta separa strettamente.

::: figure fig:hahn-strict {fig=n7-hahn-strict width=0.95}
A sinistra: l'insieme chiuso e convesso $y \ge \frac12 (x + 0.4)^2 + 0.8$ e un disco compatto. Una striscia di larghezza positiva sta tra i due insiemi, compresa tra i due punti più vicini. A destra: gli insiemi chiusi e convessi $x y \ge 1$ con $x > 0$, e $y \le 0$. Sono disgiunti, ma la loro distanza è $0$, e solo la retta $y = 0$ li separa.
:::

Nel riquadro destro della @fig:hahn-strict, sia $f(x, y) = \alpha x + \beta y$ limitato superiormente sul semipiano $y \le 0$. Allora $\alpha = 0$ e $\beta \ge 0$. Dunque $\sup f = 0$ sul semipiano, e $\inf f = 0$ sull'altro insieme, lungo i punti $(x, 1/x)$ per $x \to \infty$. Perciò nessun funzionale separa strettamente i due insiemi.

::: corollary cor:hahn-closed-convex (Insiemi convessi chiusi)
Sia $A$ un sottoinsieme convesso chiuso e non vuoto di uno spazio normato $X$, e sia $x_0 \in X$ con $x_0 \notin A$. Allora esiste $f \in X^*$ tale che $\sup_A f < f(x_0)$. Dunque $A$ è l'intersezione dei semispazi chiusi $\{ f \le c \}$ che lo contengono.
:::

::: proof
Applica il @thm:hahn-separation-strict a $A$ e all'insieme compatto $B = \{ x_0 \}$. L'insieme $A$ è contenuto nell'intersezione dei semispazi. Viceversa, un punto $x_0 \notin A$ sta fuori dal semispazio $\{ f \le \sup_A f \}$, che contiene $A$.
:::

::: lean cor:hahn-closed-convex
:::

## Quando la separazione non funziona

L'ipotesi che un insieme sia aperto o chiuso non si può togliere, nemmeno per un sottospazio.

::: example ex:hahn-dense-subspace (Un sottospazio denso)
In $\ell^2$, il sottospazio $c_{00}$ è convesso e denso, e $x_0 = (1, \frac12, \frac13, \ldots)$ non appartiene a $c_{00}$. Supponi $f \in (\ell^2)^*$ e $f \le c$ su $c_{00}$. Allora $f = 0$ su $c_{00}$, altrimenti $f(t y)$ non è limitato in $t$ per un certo $y \in c_{00}$. Per densità $f = 0$ su $\ell^2$. Dunque nessun iperpiano chiuso separa $c_{00}$ da $x_0$. L'insieme $c_{00}$ non è né aperto né chiuso.
:::

Nemmeno la convessità si può togliere. La @fig:hahn-not-convex mostra due coppie di insiemi disgiunti nel piano che nessuna retta separa. Nella coppia di sinistra, un disco sta nel foro di una corona circolare. Nella coppia di destra, i denti di due pettini si incastrano.

::: figure fig:hahn-not-convex {fig=n7-hahn-not-convex width=0.95}
A sinistra: una corona circolare e un disco nel suo foro. A destra: due pettini con i denti incastrati. In ogni coppia i due insiemi sono disgiunti e chiusi, ma nessuna retta ha un insieme su ogni lato. In ogni coppia almeno uno dei due insiemi non è convesso.
:::

## Calcolo di una retta separante

Nel piano, siano $P$ e $Q$ insiemi finiti. I loro inviluppi convessi sono poligoni compatti. Gli inviluppi sono disgiunti esattamente quando $0$ non appartiene all'insieme $K$ delle differenze $x - y$, con $x$ nell'inviluppo convesso di $P$ e $y$ nell'inviluppo convesso di $Q$. L'insieme $K$ è l'inviluppo convesso dell'insieme finito $D = P - Q$. Sia $z$ il punto di $K$ più vicino a $0$.

Se $0 \notin K$, allora $z$ appartiene al bordo di $K$, quindi a un segmento tra due punti di $D$. Per ogni $k \in K$ il segmento da $z$ a $k$ è contenuto in $K$, quindi $\lvert z + \lambda (k - z) \rvert^2 \ge \lvert z \rvert^2$ per $0 \le \lambda \le 1$. La derivata in $\lambda = 0$ dà $\langle z, k \rangle \ge \lvert z \rvert^2$. Viceversa, se $\langle z, s \rangle \ge \lvert z \rvert^2 > 0$ per ogni $s \in D$, allora la stessa disuguaglianza vale su $K$, e $0 \notin K$. In questo caso $f(x) = \langle z, x \rangle$ soddisfa $f(p) - f(q) \ge \lvert z \rvert^2$ per $p \in P$ e $q \in Q$. Questa è la dimostrazione del @thm:hahn-separation-strict resa concreta: $\lvert z \rvert$ è la distanza tra i due inviluppi.

::: algorithm alg:hahn-separate (Una retta tra due insiemi finiti del piano)
1. dati due insiemi finiti $P$ e $Q$ in $\mathbb{R}^2$
2. sia $D$ l'insieme delle differenze $p - q$ con $p \in P$ e $q \in Q$
3. sia $z$ il punto più vicino a $0$ su tutti i segmenti $[s, t]$ con $s, t \in D$
4. se $z = 0$, oppure $\langle z, s \rangle < \lvert z \rvert^2$ per un certo $s \in D$, rispondi che gli inviluppi si intersecano
5. sia $c$ il punto medio tra $\min_P \langle z, p \rangle$ e $\max_Q \langle z, q \rangle$, e restituisci $f(x) = \langle z, x \rangle$ e $c$
:::

```go file=examples/N7/hahnbanach/hahnbanach.go region=separate
var diff []Vec
for _, pi := range p {
    for _, qj := range q {
        diff = append(diff, sub(pi, qj))
    }
}
z = diff[0]
for _, s := range diff {
    for _, t := range diff {
        if w := nearestOnSegment(s, t); dot(w, w) < dot(z, z) {
            z = w
        }
    }
}
zz := dot(z, z)
for _, s := range diff {
    if dot(z, s) < zz*(1-1e-12) {
        return z, 0, false // z is not the nearest point: 0 is in the hull
    }
}
if zz == 0 {
    return z, 0, false
}
minP, maxQ := math.Inf(1), math.Inf(-1)
for _, pi := range p {
    minP = math.Min(minP, dot(z, pi))
}
for _, qj := range q {
    maxQ = math.Max(maxQ, dot(z, qj))
}
return z, (minP + maxQ) / 2, true
```

Il controllo nel passo 4 usa una tolleranza relativa di $10^{-12}$, poiché $z$ è calcolato in virgola mobile. Per $P = \{ (0, 0), (1, 0) \}$ e $Q = \{ (0, 2), (1, 2) \}$ il programma restituisce $z = (0, -2)$ e $c = -2$. Dunque $f(x, y) = -2 y$, e la retta $f = c$ è $y = 1$, a metà strada tra i due segmenti. Per i segmenti incrociati $P = \{ (0, 0), (2, 2) \}$ e $Q = \{ (0, 2), (2, 0) \}$ segnala che gli inviluppi si intersecano. Con $m$ punti in $D$ il programma esamina circa $m^2$ segmenti.

::: check chk:hahn-separation
1. Trova tutti i valori di $c$ per cui la retta $2 x + y = c$ separa il disco unitario aperto dal punto $(2, 1)$.
2. Dimostra che due sottoinsiemi convessi chiusi, non vuoti e disgiunti di $\mathbb{R}$ si possono sempre separare strettamente. Perché questo non vale in $\mathbb{R}^2$?
3. Nella dimostrazione del @thm:hahn-separation-strict, dove si usa che $B$ è compatto?
:::
