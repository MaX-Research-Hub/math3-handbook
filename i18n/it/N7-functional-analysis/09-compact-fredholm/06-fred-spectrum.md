---
title: Lo spettro di un operatore compatto
source: content/N7-functional-analysis/09-compact-fredholm/06-fred-spectrum.md
source_hash: "a211ad8c"
translator: agent
reviewed_by: ""
---

In questa sezione gli scalari sono complessi e $X$ è uno spazio di Banach complesso. Il Capitolo 8 ha definito lo spettro $\sigma(T)$ (@def:sptr-spectrum) e lo spettro puntuale $\sigma_p(T)$, l'insieme degli autovalori (@def:sptr-parts). Per una matrice, $\sigma(T)$ è un insieme finito di autovalori. Per un operatore compatto, l'alternativa di Fredholm dà un quadro molto simile.

::: theorem thm:fred-spectrum (Spettro di un operatore compatto)
Sia $X$ uno spazio di Banach complesso e sia $T \in B(X)$ compatto.

1. Ogni $z \ne 0$ in $\sigma(T)$ è un autovalore di $T$, e il suo autospazio $\ker(z - T)$ ha dimensione finita.
2. Per ogni $\varepsilon > 0$, $T$ ha solo un numero finito di autovalori $z$ con $|z| \ge \varepsilon$. Quindi $\sigma(T)$ è numerabile e $0$ è il suo unico punto di accumulazione possibile.
3. Se $X$ ha dimensione infinita, allora $0 \in \sigma(T)$.
:::

::: proof
1. Se $z - T$ è iniettivo, allora è suriettivo con inverso limitato per il @thm:fred-alternative, e $z \notin \sigma(T)$. L'autospazio ha dimensione finita per il @thm:fred-riesz.
2. Supponi che esistano autovalori distinti $z_1, z_2, \ldots$ con $|z_n| \ge \varepsilon$, e autovettori $x_n$ con $T x_n = z_n x_n$. Gli $x_n$ sono linearmente indipendenti. In caso contrario, prendi il più piccolo $n$ tale che $x_n = \sum_{i<n} a_i x_i$. Applica $T - z_n$: allora $0 = \sum_{i<n} a_i (z_i - z_n) x_i$, quindi ogni $a_i = 0$ e $x_n = 0$, e questo è falso. Poni $E_n = \operatorname{span}(x_1, \dots, x_n)$. Ogni $E_n$ è chiuso, poiché ha dimensione finita, e $E_{n-1} \ne E_n$. Inoltre $(z_n - T) E_n \subseteq E_{n-1}$, poiché $(z_n - T) x_n = 0$. Per il @thm:nsp-riesz-lemma esistono $u_n \in E_n$ con $\lVert u_n \rVert = 1$ e $\operatorname{dist}(u_n, E_{n-1}) \ge \frac12$. Per $m < n$,
$$ T u_n - T u_m = z_n \Big( u_n - \frac{1}{z_n} \big( (z_n - T) u_n + T u_m \big) \Big) , $$
e il vettore tra le parentesi interne appartiene a $E_{n-1}$. Quindi $\lVert T u_n - T u_m \rVert \ge |z_n| / 2 \ge \varepsilon / 2$. Allora $(T u_n)$ non ha sottosuccessioni convergenti, in contraddizione con la compattezza di $T$. La parte non nulla di $\sigma(T)$ è l'unione per $k \ge 1$ degli insiemi finiti di autovalori con $|z| \ge 1/k$, quindi è numerabile.
3. Se $0 \notin \sigma(T)$, allora $I = T^{-1} T$ è compatto per la @prop:fred-ideal. Quindi la palla unitaria chiusa di $X$ è compatta e $X$ ha dimensione finita per il @cor:nsp-compact-ball.
:::

::: lean thm:fred-spectrum
:::

Quindi $\sigma(T)$ è un insieme finito, oppure una successione $z_n \to 0$ insieme a $0$. La @fig:fred-spectrum mostra esempi di questo tipo. Il punto $0$ può essere un autovalore con un autospazio di dimensione infinita, come per un operatore di rango finito, oppure non essere affatto un autovalore.

::: figure fig:fred-spectrum {fig=n7-fred-spectrum width=0.95}
Gli spettri di due operatori compatti nel piano complesso. A sinistra: gli autovalori $1/(n^2 \pi^2)$ dell'operatore $K$ della corda, sull'asse reale positivo. A destra: gli autovalori $d_n = 0.85^n e^{i n \pi / 4}$ dell'operatore diagonale con gli elementi $d_n$ su $\ell^2$, su una spirale. In entrambi i casi gli autovalori si accumulano solo in $0$.
:::

## Tre operatori integrali

::: proposition prop:fred-kernel-xy (Lo spettro del nucleo $x y$)
Su $L^2[0, 1]$, l'operatore $A$ con nucleo $x y$ ha $\sigma(A) = \{ 0, \frac13 \}$. L'autospazio di $\frac13$ è generato da $x$, e l'autospazio di $0$ è l'insieme delle $f$ con $\int_0^1 y f(y) \, dy = 0$.
:::

::: proof
Per $f \in L^2[0, 1]$, $A f = c x$ con $c = \int_0^1 y f(y) \, dy$. Sia $A f = z f$ con $z \ne 0$ e $f \ne 0$. Allora $f = (c/z) x$ con $c \ne 0$, e $A x = \frac13 x$ dà $z = \frac13$. Per il @thm:fred-spectrum, $\sigma(A) \setminus \{0\} = \{\frac13\}$, e $0 \in \sigma(A)$. L'autospazio di $0$ è l'insieme delle $f$ con $c = 0$.
:::

::: lean prop:fred-kernel-xy
:::

Il valore eccezionale $\lambda = 3$ della Sezione 9.1 è $1/z$ per l'autovalore $z = \frac13$. In generale, l'equazione $f - \lambda T f = g$ è $(z - T) f = z g$ con $z = 1/\lambda$. Quindi ha una e una sola soluzione per ogni $g$, a meno che $1/\lambda$ non sia un autovalore di $T$. Per il @thm:fred-spectrum questi valori eccezionali di $\lambda$ non hanno punti di accumulazione finiti.

Per l'operatore di Volterra $V$ su $L^2[0, 1]$, sia $V f = z f$ con $z \ne 0$. Allora $f = V f / z$ è continua, quindi $f$ è derivabile con continuità, con $f' = f / z$ e $f(0) = 0$. Quindi $f = f(0) e^{x/z} = 0$, e $V$ non ha autovalori $z \ne 0$. Per il @thm:fred-spectrum, $\sigma(V) = \{0\}$. Il Capitolo 8 ha trovato lo stesso spettro dalla formula del raggio spettrale (@prop:sptr-volterra).

Per l'operatore $K$ della corda, sia $K f = z f$ con $z \ne 0$ e $f \ne 0$. Il nucleo di $K$ è continuo, quindi $K f$ è continua per ogni $f \in L^2[0, 1]$, e lo è anche $f = K f / z$. Per il Capitolo 3 (@sec:bop-examples), $u = K f$ risolve $-u'' = f$ con $u(0) = u(1) = 0$. Quindi $f = u / z$ è due volte derivabile, $-z f'' = f$, e $f(0) = f(1) = 0$. Sia $w$ un numero complesso con $w^2 = -1/z$. Allora $f = a e^{w x} + b e^{-w x}$. La condizione $f(0) = 0$ dà $b = -a$, e $f(1) = 0$ dà $e^{2 w} = 1$, quindi $w = i n \pi$ con un intero $n \ne 0$. Così gli autovalori di $K$ sono $1/(n^2 \pi^2)$ per $n \ge 1$, ciascuno con l'autospazio generato da $\sin(n \pi x)$, e
$$ \sigma(K) = \Big\{ 0 \Big\} \cup \Big\{ \frac{1}{n^2 \pi^2} : n \ge 1 \Big\} . $$
L'equazione della corda, $f - \lambda K f = g$, ha una e una sola soluzione per ogni $g$, a meno che non sia $\lambda = n^2 \pi^2$.

## Autovalori numerici

Gli autovalori di un operatore integrale con un nucleo simmetrico continuo $k$ si possono calcolare con le formule di quadratura della Sezione 9.5. La matrice di Nyström $k(x_i, x_j) w_j$ ha gli stessi autovalori della matrice simmetrica con elementi $\sqrt{w_i} \, k(x_i, x_j) \sqrt{w_j}$, poiché le due sono simili tramite la matrice diagonale dei $\sqrt{w_i}$. Il metodo di Jacobi trova gli autovalori di una matrice simmetrica con rotazioni nei piani coordinati. Ogni rotazione porta a $0$ un elemento fuori dalla diagonale.

::: algorithm alg:fred-eigen (Autovalori di un operatore integrale discretizzato)
1. in ingresso un nucleo simmetrico continuo $k$ e una formula di quadratura con nodi $x_i$ e pesi positivi $w_i$
2. forma la matrice simmetrica $a_{ij} = \sqrt{w_i} \, k(x_i, x_j) \sqrt{w_j}$
3. ripeti le rotazioni di Jacobi su tutte le coppie $p < q$ finché gli elementi fuori dalla diagonale sono $0$ a precisione di macchina
4. restituisci gli elementi diagonali in ordine decrescente
:::

```go file=examples/N7/fredholm/fredholm.go region=eigen
n := len(r.X)
a := make([][]float64, n)
for i := range n {
    a[i] = make([]float64, n)
    for j := range n {
        a[i][j] = math.Sqrt(r.W[i]) * k(r.X[i], r.X[j]) * math.Sqrt(r.W[j])
    }
}
for sweep := 0; sweep < 100; sweep++ {
    off := 0.0
    for p := range n {
        for q := p + 1; q < n; q++ {
            off += a[p][q] * a[p][q]
        }
    }
    if off < 1e-30 {
        break
    }
    for p := range n {
        for q := p + 1; q < n; q++ {
            if a[p][q] == 0 {
                continue
            }
            theta := (a[q][q] - a[p][p]) / (2 * a[p][q])
            t := 1 / (math.Abs(theta) + math.Sqrt(theta*theta+1))
            if theta < 0 {
                t = -t
            }
            c := 1 / math.Sqrt(t*t+1)
            s := t * c
            for i := range n {
                aip, aiq := a[i][p], a[i][q]
                a[i][p], a[i][q] = c*aip-s*aiq, s*aip+c*aiq
            }
            for j := range n {
                apj, aqj := a[p][j], a[q][j]
                a[p][j], a[q][j] = c*apj-s*aqj, s*apj+c*aqj
            }
        }
    }
}
ev := make([]float64, n)
for i := range n {
    ev[i] = a[i][i]
}
slices.Sort(ev)
slices.Reverse(ev)
```

Con la formula dei trapezi su $n$ nodi, la matrice per il nucleo $x y$ ha rango $1$, e il suo autovalore non nullo è $\sum_j w_j x_j^2 = \frac13 + \frac{h^2}{6}$. Il programma dà $0.33539095$, $0.33335034$ e $0.33333350$ per $n = 10$, $100$ e $1000$. Per il nucleo di $K$ su $101$ nodi, i quattro autovalori più grandi sono $0.101330$, $0.025339$, $0.011266$ e $0.006341$. I valori esatti $1/(n^2 \pi^2)$ sono $0.101321$, $0.025330$, $0.011258$ e $0.006333$.

::: check chk:fred-spectrum
1. Lo spettro di un operatore compatto può essere $\{0\} \cup \{1/n : n \ge 1\}$? Può essere l'intervallo $[0, 1]$?
2. Sia $T$ compatto con $T^2 = T$. Che cosa può essere $\sigma(T)$, e qual è la dimensione dell'immagine di $T$?
3. Per quali $\lambda$ l'equazione $f - \lambda K f = \sin(\pi x)$ non ha soluzione?
:::
