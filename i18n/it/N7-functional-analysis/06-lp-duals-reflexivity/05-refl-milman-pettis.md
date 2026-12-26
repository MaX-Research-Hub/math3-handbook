---
title: La convessità uniforme implica la riflessività
source: content/N7-functional-analysis/06-lp-duals-reflexivity/05-refl-milman-pettis.md
source_hash: "6941c816"
translator: agent
reviewed_by: ""
---

La Sezione 6.4 ha dimostrato che $L^p$ è riflessivo calcolandone il duale e il biduale. Questa sezione dà una seconda strada, senza calcolare niente. Uno spazio uniformemente convesso è riflessivo. Nella dimostrazione serve un vettore di $X$ che coincida con un dato $\Phi \in X^{**}$ su un numero finito di funzionali.

## Lemma di Helly

::: lemma lem:refl-helly (Lemma di Helly)
Sia $X$ uno spazio normato, siano $f_1, \dots, f_n \in X^*$, siano $c_1, \dots, c_n$ numeri reali e sia $M \ge 0$. Le seguenti condizioni sono equivalenti.

1. Per ogni $\eta > 0$ esiste $x \in X$ con $\lVert x \rVert \le M + \eta$ e $f_i(x) = c_i$ per $i = 1, \dots, n$.
2. Per ogni scelta dei numeri reali $a_1, \dots, a_n$,
$$ \Big| \sum_{i=1}^n a_i c_i \Big| \le M \, \Big\lVert \sum_{i=1}^n a_i f_i \Big\rVert . $$
:::

::: lean lem:refl-helly
:::

L'@exr:refl-helly dimostra il lemma.

Sia $\Phi \in X^{**}$, siano $f_1, \dots, f_n \in X^*$ e sia $c_i = \Phi(f_i)$. Allora la condizione 2 vale con $M = \lVert \Phi \rVert$, poiché $\big| \sum_i a_i \Phi(f_i) \big| = \big| \Phi \big( \sum_i a_i f_i \big) \big| \le \lVert \Phi \rVert \, \big\lVert \sum_i a_i f_i \big\rVert$. Perciò per ogni $\eta > 0$ esiste $x \in X$ tale che
$$ \lVert x \rVert \le \lVert \Phi \rVert + \eta \quad \text{e} \quad f_i(x) = \Phi(f_i) \ \text{ per } i = 1, \dots, n . $$ {#eq:refl-helly-bidual}
Un vettore del biduale coincide con un vettore di $X$ di norma quasi uguale su ogni insieme finito di funzionali. Il Capitolo 7 ne ricava un enunciato su una topologia di $X^{**}$. In uno spazio riflessivo possiamo prendere $x$ con $\Phi = J x$ e $\eta = 0$.

## Il modulo di convessità

La convessità uniforme (@def:bsp-uniformly-convex) richiede un numero $\delta > 0$ per ogni $\varepsilon \in (0, 2]$. Il più grande di questi numeri misura quanto è «tonda» la palla unitaria.

::: definition def:refl-modulus (Modulo di convessità)
Sia $X$ uno spazio normato con $X \ne \{ 0 \}$. Il **modulo di convessità** di $X$ è la funzione
$$ \delta_X(\varepsilon) = \inf \Big\{ 1 - \Big\lVert \frac{x + y}{2} \Big\rVert : \lVert x \rVert \le 1, \ \lVert y \rVert \le 1, \ \lVert x - y \rVert \ge \varepsilon \Big\} \qquad (0 < \varepsilon \le 2) . $$
:::

::: lean def:refl-modulus
:::

Quindi $X$ è uniformemente convesso esattamente quando $\delta_X(\varepsilon) > 0$ per ogni $\varepsilon \in (0, 2]$. Per uno spazio di Hilbert, l'@ex:bsp-l2-uniformly-convex dà $\delta_X(\varepsilon) \ge 1 - \sqrt{1 - \varepsilon^2/4}$. Se la dimensione è almeno $2$, per ogni coppia di vettori unitari con $\lVert x - y \rVert = \varepsilon$ vale l'uguaglianza, per la legge del parallelogramma. Per $\mathbb{R}^2$ con $\lVert \cdot \rVert_\infty$ i punti $(1, 1)$ e $(1, -1)$ hanno punto medio $(1, 0)$ sulla sfera unitaria, quindi $\delta_X(\varepsilon) = 0$ per ogni $\varepsilon \le 2$. La @fig:refl-uniform-convex mostra i due casi per $\varepsilon = 1$.

::: figure fig:refl-uniform-convex {fig=n7-refl-uniform-convex width=0.9}
Due vettori unitari $x$ e $y$ alla distanza $1$, e il loro punto medio $m$. A sinistra: nel disco, $m$ sta alla profondità $\delta_X(1)$ sotto la sfera, sulla circonferenza tratteggiata. Il punto medio di ogni coppia di vettori unitari alla distanza $1$ sta su questa circonferenza. A destra: nel quadrato, $x = (1, \frac12)$ e $y = (1, -\frac12)$ hanno punto medio $(1, 0)$ sulla sfera.
:::

Per $\ell^p$ nel piano il modulo non ha una formula semplice quando $p < 2$, ma un programma può trovarlo. In uno spazio di dimensione almeno $2$ l'estremo inferiore non cambia se ci limitiamo alle coppie di vettori unitari con $\lVert x - y \rVert = \varepsilon$ [@goebelkirk1990]. Nel piano, per avere una coppia di questo tipo parti da un vettore $x$ della sfera unitaria e percorri la sfera fino al vettore $y$ a distanza $\varepsilon$.

::: algorithm alg:refl-modulus (Il modulo di convessità di $\ell^p$ nel piano)
1. dati $1 < p < \infty$, $0 < \varepsilon < 2$ e un numero $K$ di angoli
2. per $k = 0, \dots, K - 1$, sia $x$ il vettore unitario di $\lVert \cdot \rVert_p$ nella direzione dell'angolo $\theta_k = 2 \pi k / K$
3. trova per bisezione l'angolo $u \in (0, \pi)$ per cui il vettore unitario $y$ nella direzione $\theta_k + u$ soddisfa $\lVert x - y \rVert_p = \varepsilon$
4. restituisci il minimo dei numeri $1 - \lVert (x + y)/2 \rVert_p$
:::

```go file=examples/N7/lpdual/lpdual.go region=modulus
best := 1.0
for k := 0; k < K; k++ {
    t := 2 * math.Pi * float64(k) / float64(K)
    x := unit(p, t)
    lo, hi := 0.0, math.Pi // the distance from x grows with the turn u
    for range 60 {
        mid := (lo + hi) / 2
        if norm(p, sub(x, unit(p, t+mid))) < eps {
            lo = mid
        } else {
            hi = mid
        }
    }
    y := unit(p, t+hi)
    best = math.Min(best, 1-norm(p, mid2(x, y)))
}
return best
```

Per $p = 2$ e $\varepsilon = 1$ il programma restituisce $0.13397$, il valore $1 - \sqrt3/2$ della formula per gli spazi di Hilbert, come nell'@ex:bsp-delta-numbers. La @fig:refl-modulus mostra il modulo per quattro valori di $p$. La palla di $\ell^2$ è la più tonda, e i moduli per $p = 3$ e $p = 4$ sono minori.

::: figure fig:refl-modulus {fig=n7-refl-modulus width=0.8}
Il modulo di convessità $\delta_X(\varepsilon)$ di $\ell^p$ nel piano, calcolato con l'@alg:refl-modulus, per $p = 1.5$, $2$, $3$ e $4$. Ogni curva vale $0$ per $\varepsilon = 0$ e $1$ per $\varepsilon = 2$.
:::

## Teorema di Milman-Pettis

In uno spazio uniformemente convesso, due vettori della palla unitaria su cui un funzionale di norma $1$ è vicino a $1$ sono vicini tra loro. Il loro punto medio ha norma vicina a $1$, quindi non è lontano dalla sfera, e la @def:refl-modulus dà una stima della loro distanza.

::: theorem thm:refl-milman-pettis (Gli spazi uniformemente convessi sono riflessivi)
Ogni spazio di Banach uniformemente convesso è riflessivo.
:::

::: lean thm:refl-milman-pettis
:::

Questo è il **teorema di Milman-Pettis** [@milman1938; @pettis1939]. La dimostrazione che segue è quella di [@brezis2011, Sezione 3.7].

::: proof
Sia $X$ uniformemente convesso e sia $\Phi \in X^{**}$ con $\lVert \Phi \rVert = 1$. Poiché $J(X)$ è chiuso in $X^{**}$ (@prop:hahn-bidual-isometry), basta trovare, per ogni $\varepsilon \in (0, 2]$, un $x_0 \in X$ tale che $\lVert \Phi - J x_0 \rVert \le 2 \varepsilon$.

Sia $\delta = \delta_X(\varepsilon) > 0$. Scegli $f_0 \in X^*$ con $\lVert f_0 \rVert = 1$ e $\Phi(f_0) > 1 - \delta$, e poi $\eta \in (0, 1)$ con $\Phi(f_0) > (1 + \eta)(1 - \delta)$. Siano $x, y \in X$ con $\lVert x \rVert, \lVert y \rVert \le 1 + \eta$ e $f_0(x) = f_0(y) = \Phi(f_0)$. Allora $f_0 \big( (x + y)/2 \big) > (1 + \eta)(1 - \delta)$, quindi
$$ \Big\lVert \frac{x + y}{2(1 + \eta)} \Big\rVert > 1 - \delta . $$
Per la definizione di $\delta$, i vettori $x/(1 + \eta)$ e $y/(1 + \eta)$ della palla unitaria hanno distanza $< \varepsilon$. Quindi $\lVert x - y \rVert < (1 + \eta) \varepsilon \le 2 \varepsilon$.

Per l'@eq:refl-helly-bidual con $f_0$ esiste $x_0$ con $\lVert x_0 \rVert \le 1 + \eta$ e $f_0(x_0) = \Phi(f_0)$. Ora sia $f \in X^*$. Per l'@eq:refl-helly-bidual con $f_0$ e $f$ esiste $x_f$ con $\lVert x_f \rVert \le 1 + \eta$, $f_0(x_f) = \Phi(f_0)$ e $f(x_f) = \Phi(f)$. Allora $\lVert x_f - x_0 \rVert < 2 \varepsilon$ e
$$ |\Phi(f) - f(x_0)| = |f(x_f - x_0)| \le 2 \varepsilon \lVert f \rVert . $$
Quindi $\lVert \Phi - J x_0 \rVert \le 2 \varepsilon$.
:::

Il vettore $x_0$ non dipende da $f$. Qui serve la convessità uniforme: tutti i vettori che coincidono con $\Phi$ in $f_0$ sono vicini tra loro.

Per il teorema di Clarkson (@prop:bsp-clarkson), $L^p(\mu)$ è uniformemente convesso per $1 < p < \infty$. Quindi il teorema di Milman-Pettis dimostra di nuovo che $L^p(\mu)$ è riflessivo, senza il @thm:refl-lp-dual. Ogni spazio di Hilbert è uniformemente convesso, quindi anch'esso è riflessivo. Il viceversa non vale. Il piano con $\lVert \cdot \rVert_\infty$ è riflessivo, ma non è uniformemente convesso.

::: check chk:refl-milman-pettis
1. Sia $X = c_0$, sia $\Phi \in c_0^{**}$ dato da $\mathbf{1} \in \ell^\infty$ come nella @prop:refl-c0-bidual, e siano $f_i = \varphi_{e_i}$ per $i = 1, \dots, n$. Trova un vettore $x$ come nell'@eq:refl-helly-bidual con $\eta = 0$.
2. Trova $\delta_X(1)$ per il piano con $\lVert \cdot \rVert_1$.
3. Dove si usa, nella dimostrazione del @thm:refl-milman-pettis, che $X$ è completo?
:::
