---
title: Il funzionale di Minkowski
source: content/N7-functional-analysis/04-hahn-banach/05-hahn-minkowski.md
source_hash: "5b4f746e"
translator: agent
reviewed_by: ""
---

La forma geometrica del teorema di Hahn-Banach separa gli insiemi convessi con iperpiani. Per arrivarci dalla forma analitica serve un funzionale sublineare costruito a partire da un insieme convesso. Lo trovò Minkowski: misura ogni vettore con il fattore di cui bisogna ingrandire l'insieme perché contenga il vettore.

## Insiemi assorbenti e bilanciati

::: definition def:hahn-absorbing (Insiemi assorbenti e bilanciati)
Sia $C$ un sottoinsieme di uno spazio vettoriale reale $X$. L'insieme $C$ è **assorbente** se per ogni $x \in X$ esiste $t > 0$ tale che $x \in t C$. L'insieme $C$ è **bilanciato** se $\lambda C \subseteq C$ per ogni $\lambda$ reale con $|\lambda| \le 1$.
:::

::: lean def:hahn-absorbing
:::

Un insieme assorbente contiene $0$, nel caso $x = 0$. Sia $C$ convesso e assorbente. Se $x \in t C$ e $s \ge t$, allora $x/s = (t/s)(x/t) + (1 - t/s) \, 0$ è una combinazione convessa di due punti di $C$, quindi $x \in s C$. Dunque l'insieme dei $t > 0$ con $x \in t C$ è un intervallo che arriva fino a $\infty$. Un insieme convesso con $0 \in C$ è bilanciato esattamente quando $C = -C$.

In uno spazio normato, ogni insieme $C$ che contiene una palla $B(0, r)$ è assorbente, poiché $x \in t C$ per $t > \lVert x \rVert/r$. La palla unitaria di una norma è convessa, assorbente e bilanciata. Un triangolo in $\mathbb{R}^2$ con $0$ interno è convesso e assorbente, ma non bilanciato. Un segmento con punto medio $0$ in $\mathbb{R}^2$ è convesso e bilanciato, ma non assorbente.

## Il funzionale di Minkowski

::: definition def:hahn-gauge (Funzionale di Minkowski)
Sia $C$ un sottoinsieme convesso e assorbente di uno spazio vettoriale reale $X$. Il **funzionale di Minkowski** di $C$ è
$$ p_C(x) = \inf \{ t > 0 : x \in t C \} . $$
In inglese si chiama anche *gauge* di $C$.
:::

::: lean def:hahn-gauge
:::

::: proposition prop:hahn-gauge (Proprietà del funzionale di Minkowski)
Sia $C$ un sottoinsieme convesso e assorbente di uno spazio vettoriale reale $X$.

1. Il funzionale $p_C$ è sublineare, e $p_C \ge 0$.
2. $\{ x : p_C(x) < 1 \} \subseteq C \subseteq \{ x : p_C(x) \le 1 \}$.
3. Sia $X$ uno spazio normato e sia $C$ aperto con $B(0, r) \subseteq C$. Allora $p_C(x) \le \lVert x \rVert/r$, $|p_C(x) - p_C(y)| \le \lVert x - y \rVert/r$ e $C = \{ x : p_C(x) < 1 \}$.
4. Se $C$ è bilanciato, allora $p_C$ è una seminorma.
5. Se $C$ è la palla unitaria aperta o chiusa di una norma, allora $p_C$ è quella norma.
:::

::: proof
1. Ogni $x$ appartiene a $t C$ per ogni $t$ abbastanza grande, quindi $p_C(x)$ è un numero reale $\ge 0$. Per $s > 0$, $x \in t C$ esattamente quando $s x \in s t C$, quindi $p_C(s x) = s \, p_C(x)$. Inoltre $p_C(0) = 0$, poiché $0 \in t C$ per ogni $t > 0$. Siano $x, y \in X$ e $\varepsilon > 0$. Per l'osservazione dopo la @def:hahn-absorbing, $x \in s C$ con $s = p_C(x) + \varepsilon$ e $y \in t C$ con $t = p_C(y) + \varepsilon$. Allora
$$ x + y = (s + t) \Big( \frac{s}{s + t} \cdot \frac{x}{s} + \frac{t}{s + t} \cdot \frac{y}{t} \Big) \in (s + t) C , $$
poiché $C$ è convesso. Quindi $p_C(x + y) \le p_C(x) + p_C(y) + 2 \varepsilon$ per ogni $\varepsilon > 0$.
2. Se $p_C(x) < 1$, allora $x \in t C$ per qualche $t < 1$, e quindi $x \in 1 \cdot C$. Se $x \in C$, allora $t = 1$ appartiene all'insieme della definizione, quindi $p_C(x) \le 1$.
3. Per $s > \lVert x \rVert/r$ il vettore $x/s$ appartiene a $B(0, r) \subseteq C$, quindi $p_C(x) \le s$. Dunque $p_C(x) \le \lVert x \rVert/r$. Per la parte 1, $p_C(x) \le p_C(y) + p_C(x - y) \le p_C(y) + \lVert x - y \rVert/r$, e lo stesso con $x$ e $y$ scambiati. Sia $x \in C$. Poiché $C$ è aperto, $(1 + \varepsilon) x \in C$ per qualche $\varepsilon > 0$. Allora $p_C(x) \le 1/(1 + \varepsilon) < 1$. Con la parte 2, $C = \{ p_C < 1 \}$.
4. Se $C$ è bilanciato, allora $-C = C$, quindi $p_C(-x) = p_C(x)$. Con la parte 1, $p_C(t x) = |t| \, p_C(x)$ per ogni $t$ reale, e $p_C$ è una seminorma.
5. Per la palla aperta, $x \in t C$ esattamente quando $\lVert x \rVert < t$. Per la palla chiusa, $x \in t C$ esattamente quando $\lVert x \rVert \le t$. In entrambi i casi l'estremo inferiore di questi $t > 0$ è $\lVert x \rVert$.
:::

::: lean prop:hahn-gauge
:::

La parte 3 dice che il bordo di un $C$ convesso aperto è l'insieme di livello $p_C = 1$. Per un vettore $x$ con $p_C(x) > 0$, la semiretta da $0$ per $x$ lascia $C$ nel punto $x/p_C(x)$. Quindi $p_C(x)$ è la lunghezza di $x$ quando si prende come unità il tratto della semiretta da $0$ al bordo.

::: example ex:hahn-gauge-triangle (Il funzionale di Minkowski di un triangolo)
Sia $C$ il triangolo in $\mathbb{R}^2$ con vertici $(-1, -1)$, $(2, -1)$ e $(-1, 2)$. È l'insieme dei $(x, y)$ con $x \ge -1$, $y \ge -1$ e $x + y \le 1$. Allora $t C$ è dato da $x \ge -t$, $y \ge -t$ e $x + y \le t$, quindi
$$ p_C(x, y) = \max(-x, -y, x + y) . $$
Questo massimo non è mai negativo. Per $v = (1, \frac12)$ si ottiene $p_C(v) = \frac32$, e la semiretta da $0$ per $v$ lascia $C$ in $v/p_C(v) = (\frac23, \frac13)$, sul lato $x + y = 1$. Per $-v$ si ottiene $p_C(-v) = 1$, quindi $p_C$ non è pari e non è una seminorma. La @fig:hahn-gauge mostra tre insiemi di livello.
:::

::: figure fig:hahn-gauge {fig=n7-hahn-gauge width=0.5}
Il triangolo $C$ con vertici $(-1, -1)$, $(2, -1)$ e $(-1, 2)$ è l'insieme di sublivello $p_C \le 1$. Gli insiemi di livello $p_C = \frac12$ e $p_C = \frac32$ sono i bordi dei triangoli $\frac12 C$ e $\frac32 C$. Il punto $v = (1, \frac12)$ appartiene a $p_C = \frac32$, e la semiretta da $0$ per $v$ incontra il bordo di $C$ in $(\frac23, \frac13)$.
:::

## Calcolo del funzionale di un poligono

Il metodo dell'@ex:hahn-gauge-triangle va bene per ogni poligono convesso con $0$ interno. Ogni lato da un vertice $v$ al vertice successivo $w$, in ordine antiorario, appartiene a una retta $\langle a, x \rangle = b$. Qui $a = (w_2 - v_2, v_1 - w_1)$ è una normale uscente da $C$, e $b = \langle a, v \rangle > 0$, poiché $0$ è interno. Il poligono è l'insieme dei punti dove $\langle a_i, x \rangle \le b_i$ per ogni lato $i$, e $t C$ è l'insieme dei punti dove $\langle a_i, x \rangle \le t b_i$. Quindi $p_C(x) = \max_i \langle a_i, x \rangle / b_i$, e questo numero è $\ge 0$.

::: algorithm alg:hahn-gauge (Il funzionale di Minkowski di un poligono convesso)
1. dati i vertici $v_1, \dots, v_N$ di un poligono convesso $C$, in ordine antiorario attorno a un punto $0$ interno a $C$, e un punto $x$
2. per ogni $i$, sia $w$ il vertice successivo a $v = v_i$, sia $a_i = (w_2 - v_2, v_1 - w_1)$ e $b_i = \langle a_i, v \rangle$
3. restituisci il massimo tra $0$ e i numeri $\langle a_i, x \rangle / b_i$
:::

```go file=examples/N7/hahnbanach/hahnbanach.go region=gauge
g := 0.0
n := len(corners)
for i := range corners {
    v, w := corners[i], corners[(i+1)%n]
    a := Vec{w[1] - v[1], v[0] - w[0]} // the outer normal of the edge
    b := dot(a, v)                     // b > 0 since 0 is inside
    g = math.Max(g, dot(a, x)/b)
}
return g
```

Per il triangolo dell'@ex:hahn-gauge-triangle i tre lati danno $(a_i, b_i) = ((0, -3), 3)$, $((3, 3), 3)$ e $((-3, 0), 3)$. Quindi il programma calcola $\max(-y, x + y, -x)$, come nell'esempio. Il numero $0$ nel passo 3 non cambia nulla quando $0$ è interno a $C$. Serve solo a proteggere il programma da un elenco di vertici che non circonda $0$.

::: check chk:hahn-minkowski
1. Trova il funzionale di Minkowski del disco di raggio $2$ centrato in $0$ in $\mathbb{R}^2$, e del semipiano $\{ (x, y) : x < 1 \}$.
2. Per il triangolo dell'@ex:hahn-gauge-triangle, trova $p_C(-2, 3)$, e il punto in cui la semiretta da $0$ per $(-2, 3)$ lascia $C$.
3. Il disco aperto di raggio $1$ centrato in $(\frac12, 0)$ è assorbente in $\mathbb{R}^2$? È bilanciato?
:::
