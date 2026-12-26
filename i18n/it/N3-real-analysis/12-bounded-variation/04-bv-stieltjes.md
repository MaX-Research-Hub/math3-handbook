---
title: L'integrale di Riemann-Stieltjes
source: content/N3-real-analysis/12-bounded-variation/04-bv-stieltjes.md
source_hash: "66e1c8a5"
translator: agent
reviewed_by: ""
---

Una somma di Riemann pesa il valore $f(t_i)$ con la lunghezza $x_i - x_{i-1}$ del suo pezzo. Thomas Stieltjes lo pesò con la massa $\alpha(x_i) - \alpha(x_{i-1})$ che una distribuzione di massa sulla retta colloca nel pezzo, dove $\alpha(x)$ è la massa a sinistra di $x$. La stessa idea copre somme, integrali ordinari e misture dei due.

## Somme e integrali

::: definition def:bv-rs-sum (Somma di Riemann-Stieltjes)
Siano $f, \alpha \colon [a, b] \to \mathbb{R}$ e sia $P = \{x_0, \dots, x_m\}$ una partizione di $[a, b]$ con punti scelti $t_i \in [x_{i-1}, x_i]$, come nella @def:riemann-sum. La **somma di Riemann-Stieltjes** di $f$ rispetto a $\alpha$ è
$$ S(f, \alpha, P, t) = \sum_{i = 1}^{m} f(t_i) \, \big( \alpha(x_i) - \alpha(x_{i-1}) \big) . $$
La funzione $\alpha$ è l'**integratore**. Scriviamo $\Delta \alpha_i = \alpha(x_i) - \alpha(x_{i-1})$.
:::

::: lean def:bv-rs-sum
:::

::: definition def:bv-rs-integral (Integrale di Riemann-Stieltjes)
La funzione $f$ è integrabile secondo Riemann-Stieltjes rispetto ad $\alpha$ su $[a, b]$ quando esiste un numero $I$ con la seguente proprietà: per ogni $\varepsilon > 0$ esiste $\delta > 0$ tale che
$$ |S(f, \alpha, P, t) - I| < \varepsilon $$
per ogni partizione $P$ con $\operatorname{mesh}(P) < \delta$ (@def:mesh) e per ogni scelta dei punti $t_i$. Il numero $I$ è l'**integrale di Riemann-Stieltjes** $\int_a^b f \, d\alpha$.
:::

::: lean def:bv-rs-integral
:::

Il limite è unico, come per le successioni. Per $\alpha(x) = x$ le somme sono le somme di Riemann e, per il @thm:riemann-sums-converge, l'integrale è l'integrale di Riemann di N1. Le somme sono lineari sia in $f$ sia in $\alpha$. Quindi, se esistono $\int f \, d\alpha$ e $\int g \, d\alpha$, allora esiste $\int (f + g) \, d\alpha$ e coincide con la loro somma; lo stesso vale per multipli costanti e per somme di integratori. Un integratore costante dà l'integrale $0$.

Alcuni testi, tra cui [@rudin1976, Capitolo 6], definiscono il limite con i raffinamenti delle partizioni anziché con la maglia. Le due definizioni danno lo stesso integrale quando $f$ è continua, che è il caso principale di questo capitolo. Differiscono quando $f$ e $\alpha$ hanno un salto nello stesso punto (@exr:bv-common-discontinuity).

## Integratori a gradini

Se $\alpha$ è costante su un intervallo, i pezzi interni a quell'intervallo non contribuiscono nulla. Contano solo i punti in cui $\alpha$ cambia. Per una funzione a gradini $\alpha$ questi sono i suoi salti, e l'integrale diventa una somma finita (@fig:bv-rs-sum).

::: figure fig:bv-rs-sum {fig=n3-bv-rs-sum width=0.9}
Una somma di Riemann-Stieltjes di $f(x) = 1 + x^2/4$ con integratore $\alpha(x) = \lfloor x \rfloor$ su $[0, 3.5]$, per una partizione di maglia $0.25$ con punti scelti nei punti medi. (a) Il grafico di $f$ e i punti scelti; solo i tre pezzi che terminano in un salto di $\alpha$ hanno $\Delta\alpha_i \ne 0$. (b) L'integratore, con salti di $1$ in $1$, $2$ e $3$. La somma è $f(0.875) + f(1.875) + f(2.875) = 6.14$, vicino all'integrale $f(1) + f(2) + f(3) = 6.5$.
:::

::: proposition prop:bv-step-integrator (Integratori a gradino)
Sia $a = c_0 < c_1 < \dots < c_k = b$ e sia $\alpha$ costante su ogni intervallo aperto $(c_{j-1}, c_j)$. Sia $f$ limitata su $[a, b]$ e continua in ogni $c_j$. Allora
$$ \int_a^b f \, d\alpha = \sum_{j = 0}^{k} f(c_j) \, \big( \alpha(c_j^+) - \alpha(c_j^-) \big) , $$ {#eq:bv-step-integrator}
con le convenzioni $\alpha(a^-) = \alpha(a)$ e $\alpha(b^+) = \alpha(b)$.
:::

::: proof
Scriviamo $J_j = \alpha(c_j^+) - \alpha(c_j^-)$ e $V = \sum_j \big( |\alpha(c_j) - \alpha(c_j^-)| + |\alpha(c_j^+) - \alpha(c_j)| \big)$. Sia $\varepsilon > 0$ e scegliamo $\delta > 0$ minore della metà di ogni distanza $c_j - c_{j-1}$, con $|f(t) - f(c_j)| < \varepsilon$ per $|t - c_j| < 2\delta$ e per ogni $j$. Sia $P$ una partizione di maglia minore di $\delta$. Un pezzo $[x_{i-1}, x_i]$ che non contiene alcun $c_j$ è contenuto in qualche $(c_{j-1}, c_j)$, quindi $\Delta \alpha_i = 0$. Ciascun altro pezzo contiene esattamente un $c_j$, poiché le distanze tra i $c_j$ superano $2\delta$. I pezzi che contengono $c_j$ sono uno o due pezzi contigui, e la loro unione è un intervallo $[u, w]$ con $u < c_j < w$, salvo che $u = a$ per $c_0$ e $w = b$ per $c_k$. Poiché $\alpha$ è costante su $(c_{j-1}, c_j)$ e su $(c_j, c_{j+1})$, la somma dei loro $\Delta \alpha_i$ è $\alpha(w) - \alpha(u) = J_j$. I loro punti scelti distano al più $\delta$ da $c_j$. Quindi
$$ \Big| S(f, \alpha, P, t) - \sum_{j} f(c_j) J_j \Big| \le \sum_j \sum_{[x_{i-1}, x_i] \ni c_j} |f(t_i) - f(c_j)| \, |\Delta \alpha_i| \le \varepsilon V . $$
Qui $\sum |\Delta \alpha_i|$ sui pezzi in $c_j$ è al più il termine di $V$ corrispondente a $c_j$, poiché su questi pezzi $\alpha$ varia solo in $c_j$.
:::

Ad esempio, $\lfloor x \rfloor$ salta di $1$ in ogni intero, quindi per ogni $f$ continua
$$ \int_0^N f(x) \, d\lfloor x \rfloor = \sum_{n = 1}^{N} f(n) . $$ {#eq:bv-floor-sum}
Una somma è quindi un integrale di Riemann-Stieltjes, e la @sec:bv-uses usa questo fatto per trasformare somme in integrali.

## Integratori regolari

::: proposition prop:bv-smooth-integrator (Integratori regolari)
Sia $\alpha$ con derivata continua su $[a, b]$ e sia $f$ integrabile secondo Riemann su $[a, b]$. Allora esiste $\int_a^b f \, d\alpha$ e
$$ \int_a^b f \, d\alpha = \int_a^b f(x) \, \alpha'(x) \, dx . $$ {#eq:bv-smooth-integrator}
:::

::: proof
Sia $|f| \le B$. Per il teorema di Lagrange, $\Delta \alpha_i = \alpha'(s_i) \Delta x_i$ per qualche $s_i \in (x_{i-1}, x_i)$. Quindi
$$ \Big| S(f, \alpha, P, t) - \sum_{i} f(t_i) \alpha'(t_i) \Delta x_i \Big| \le B \sum_i |\alpha'(s_i) - \alpha'(t_i)| \, \Delta x_i \le B \, \omega(\operatorname{mesh}(P)) (b - a) , $$
dove $\omega(\delta)$ è l'estremo superiore di $|\alpha'(u) - \alpha'(v)|$ al variare di $|u - v| \le \delta$. Questa quantità tende a $0$ con $\delta$, poiché $\alpha'$ è uniformemente continua. Il prodotto $f \alpha'$ è integrabile (@exr:ri-product), e la seconda somma è la sua somma di Riemann, che tende a $\int_a^b f \alpha'$ per il @thm:riemann-sums-converge.
:::

Ad esempio, $\int_0^1 x \, d(x^2) = \int_0^1 2 x^2 \, dx = \frac23$. Un integratore che è la somma di una funzione a gradini e di una funzione regolare dà la somma dei due risultati, per la linearità in $\alpha$.

## Somme superiori e inferiori

Per un integratore crescente i pesi $\Delta \alpha_i$ sono non negativi, e il metodo di Darboux di N1 funziona. Sia $f$ limitata e siano $M_i$ e $m_i$ l'estremo superiore e l'estremo inferiore di $f$ su $[x_{i-1}, x_i]$. Le somme superiore e inferiore sono
$$ U(f, \alpha, P) = \sum_i M_i \, \Delta \alpha_i , \qquad L(f, \alpha, P) = \sum_i m_i \, \Delta \alpha_i . $$
Per ogni scelta dei punti $t_i$, $L(f, \alpha, P) \le S(f, \alpha, P, t) \le U(f, \alpha, P)$.

::: lemma lem:bv-darboux (Raffinamento per un integratore crescente)
Sia $\alpha$ crescente e sia $Q$ un raffinamento di $P$. Allora
$$ L(f, \alpha, P) \le L(f, \alpha, Q) \le U(f, \alpha, Q) \le U(f, \alpha, P) . $$
Quindi $L(f, \alpha, P_1) \le U(f, \alpha, P_2)$ per due partizioni qualsiasi $P_1$ e $P_2$.
:::

::: proof
La dimostrazione del @lem:ri-refinement si applica con $\Delta \alpha_i \ge 0$ al posto di $\Delta x_i$. Se un punto $y$ spezza $[x_{i-1}, x_i]$, allora $M_i \Delta \alpha_i = M_i (\alpha(y) - \alpha(x_{i-1})) + M_i (\alpha(x_i) - \alpha(y))$, e gli estremi superiori sulle due metà sono al più $M_i$. Per l'ultima affermazione, confrontiamo entrambe le somme con quelle di $P_1 \cup P_2$.
:::

::: proposition prop:bv-darboux-criterion (Un criterio di esistenza)
Sia $\alpha$ crescente e sia $f$ limitata su $[a, b]$. Se $U(f, \alpha, P) - L(f, \alpha, P) \to 0$ per $\operatorname{mesh}(P) \to 0$, allora esiste $\int_a^b f \, d\alpha$ e
$$ |S(f, \alpha, P, t) - \textstyle\int_a^b f \, d\alpha| \le U(f, \alpha, P) - L(f, \alpha, P) $$
per ogni partizione puntata.
:::

::: proof
Per il @lem:bv-darboux, l'estremo superiore $I$ delle somme inferiori è al più di ogni somma superiore. Quindi sia $I$ sia $S(f, \alpha, P, t)$ appartengono a $[L(f, \alpha, P), U(f, \alpha, P)]$ e la loro distanza è al più la lunghezza di questo intervallo, che tende a $0$ con la maglia.
:::

## Calcolo delle somme

::: algorithm alg:bv-rs-sum (Una somma di Riemann-Stieltjes)
1. dati $f$, $\alpha$, una partizione $x_0 < \dots < x_m$ e punti scelti $t_1, \dots, t_m$
2. poni $S = 0$ e $A = \alpha(x_0)$
3. per $i = 1, \dots, m$
4. | poni $A' = \alpha(x_i)$
5. | poni $S = S + f(t_i)(A' - A)$ e $A = A'$
6. restituisci $S$
:::

Il programma `stieltjes` segue l'algoritmo, e controlla anche che ogni punto scelto appartenga al proprio pezzo. I passi da 2 a 5 corrispondono a queste righe.

```go file=examples/N3/stieltjes/stieltjes.go region=rs-sum
s := 0.0
prev := alpha(x[0])
for i, ti := range t {
    if ti < x[i] || ti > x[i+1] {
        return 0, ErrTags
    }
    cur := alpha(x[i+1])
    s += f(ti) * (cur - prev)
    prev = cur
}
```

Con $f(x) = x^2$ e $\alpha(x) = \lfloor x \rfloor$ su $[0, 3]$, l'@eq:bv-floor-sum dà $1 + 4 + 9 = 14$. Il programma, con $n$ pezzi uguali e punti scelti nei punti medi, dà $13.94$ per $n = 300$ e $13.994$ per $n = 3000$. I punti scelti mancano ogni salto di metà di un pezzo, che ha lunghezza $h = 3/n$, quindi l'errore è circa $(1 + 2 + 3) h = 18/n$.

::: check chk:bv-stieltjes
1. Calcola $\int_0^2 x \, d\alpha$ con $\alpha = 0$ su $[0, 1)$ e $\alpha = 1$ su $[1, 2]$.
2. Calcola $\int_0^{\pi/2} \cos x \, d(\sin x)$.
3. Sia $\alpha$ crescente. Dimostra che $\int_a^b 1 \, d\alpha = \alpha(b) - \alpha(a)$.
:::
