---
title: Calcoli in K(α)
source: content/A5-galois-theory/01-field-extensions/05-fext-compute.md
source_hash: "367c476c"
translator: agent
reviewed_by: ""
---

Per il @thm:fext-simple-structure, ogni elemento di $K(\alpha)$ è $f(\alpha)$ per un polinomio $f$ di grado minore di $n = \deg m_\alpha$. Quindi un computer può memorizzare un elemento come elenco degli $n$ coefficienti di $f$. Questa sezione dà i metodi per i prodotti e gli inversi, e associa a ogni elemento due numeri, la sua norma e la sua traccia.

## Prodotti

Per moltiplicare $f(\alpha)$ e $g(\alpha)$, moltiplica i polinomi e dividi per $m = m_\alpha$: se $fg = qm + r$ con $\deg r < n$, allora $f(\alpha)g(\alpha) = r(\alpha)$, poiché $m(\alpha) = 0$.

::: algorithm alg:fext-arith (Aritmetica in K[x]/(m))
1. somma $f$ e $g$ coefficiente per coefficiente, per ottenere la somma
2. moltiplica $f$ e $g$ come polinomi
3. dividi $fg$ per $m$ con resto, per ottenere $fg = qm + r$ con $\deg r < n$
4. restituisci $r$ come prodotto
:::

In $\mathbb{Q}(\sqrt[3]{2})$, con $m = x^3 - 2$, il prodotto di $1 + \theta$ e $1 - \theta + \theta^2$ è $1 + \theta^3 = 3$. Il pacchetto `numfield` memorizza un elemento di un'estensione con più generatori nello stesso modo, come sue coordinate nella base dei prodotti di potenze $x_1^{e_1} \cdots x_r^{e_r}$. Per moltiplicare due monomi della base somma gli esponenti, e sostituisce ogni potenza $x_k^{e}$ con il suo resto modulo il polinomio $m_k$ del generatore $x_k$, un generatore alla volta.

```go file=examples/A5/numfield/numfield.go region=arith
// the coefficients of x^(e_i + e_j), one variable at a time
terms := map[int]*big.Rat{0: c}
stride := 1
for k, d := range a.deg {
    r := a.red[k][ei[k]+ej[k]]
    next := map[int]*big.Rat{}
    for pos, w := range terms {
        for s := 0; s <= r.Degree(); s++ {
            if r[s].Sign() == 0 {
                continue
            }
            q := pos + s*stride
            if next[q] == nil {
                next[q] = new(big.Rat)
            }
            next[q].Add(next[q], t.Mul(w, r[s]))
        }
    }
    terms = next
    stride *= d
}
```

## Inversi

La dimostrazione della @prop:rquo-irreducible-maximal, è anche un metodo, e in A4 l'abbiamo applicato su $\mathbb{F}_p$ come l'@alg:rquo-quotient-field. Funziona su qualsiasi campo. Sia $f(\alpha) \neq 0$. Allora $m$ non divide $f$, e poiché $m$ è irriducibile, $\gcd(m, f) = 1$. L'[[extended-euclidean-algorithm|algoritmo di Euclide esteso]] dà $s$ e $t$ con $sm + tf = 1$. Valutando in $\alpha$ si ha $t(\alpha)f(\alpha) = 1$.

::: algorithm alg:fext-inverse (L'inverso in K[x]/(m))
1. esegui l'algoritmo di Euclide esteso su $m$ e $f$, per ottenere $d$, $s$ e $t$ con $sm + tf = d$ e $d$ monico
2. se $\deg d \geq 1$
3. | restituisci «nessun inverso»: $f(\alpha) = 0$, oppure $m$ non è irriducibile
4. restituisci il resto della divisione di $t$ per $m$
:::

::: example ex:fext-inverse-cbrt2 (Due inversi in Q(∛2))
Sia $\theta = \sqrt[3]{2}$. Per invertire $1 + \theta + \theta^2$, dividi $x^3 - 2$ per $x^2 + x + 1$:
$$ x^3 - 2 = (x - 1)(x^2 + x + 1) - 1 . $$
Quindi $(x - 1)(x^2 + x + 1) - (x^3 - 2) = 1$, e $t = x - 1$. Questo dà $(1 + \theta + \theta^2)^{-1} = \theta - 1$, cioè l'@eq:fext-cbrt-inverse. Per invertire $1 + \theta$, dividi $x^3 - 2$ per $x + 1$:
$$ x^3 - 2 = (x^2 - x + 1)(x + 1) - 3 . $$
Quindi $(x^2 - x + 1)(x + 1) - (x^3 - 2) = 3$, e
$$ \frac{1}{1 + \sqrt[3]{2}} = \frac{1 - \sqrt[3]{2} + \sqrt[3]{4}}{3} . $$
:::

La funzione `InvEuclid` del pacchetto esegue questi passi con i polinomi di A2 e i loro coefficienti razionali esatti.

```go file=examples/A5/numfield/numfield.go region=inverse
g := poly.FromRats(u)
d, _, t := poly.ExtGCD(a.mods[0], g)
if d.Degree() != 0 {
    return nil, ErrNotInvertible
}
return a.FromPoly(t), nil
```

## La moltiplicazione per α è un'applicazione lineare

Per $\beta \in L$, la moltiplicazione per $\beta$ è un'applicazione $K$-lineare
$$ \mu_\beta \colon L \to L, \qquad x \mapsto \beta x . $$
È lineare perché $\beta(x + y) = \beta x + \beta y$ e $\beta(cx) = c(\beta x)$ per $c \in K$. In A2 abbiamo associato un polinomio minimo a ogni operatore su uno spazio di dimensione finita (@def:minp-minimal-polynomial). Per $\mu_\alpha$ è il polinomio minimo dell'elemento $\alpha$.

::: proposition prop:fext-operator-minpoly (Il polinomio minimo di un elemento come polinomio minimo di un operatore)
Sia $L/K$ un'estensione finita e $\alpha \in L$. Allora $\alpha$ è algebrico su $K$, e il polinomio minimo $m_{\mu_\alpha}$ dell'operatore $\mu_\alpha$ è $m_\alpha$. Su $K(\alpha)$, con la base $1, \alpha, \dots, \alpha^{n-1}$, la matrice di $\mu_\alpha$ è la [[companion-matrix|matrice compagna]] $C(m_\alpha)$, e il suo polinomio caratteristico è $m_\alpha$.
:::

::: proof
Per $f \in K[x]$, l'operatore $f(\mu_\alpha)$ è $\mu_{f(\alpha)}$, poiché $\mu_\alpha^k = \mu_{\alpha^k}$ e l'applicazione $\beta \mapsto \mu_\beta$ è $K$-lineare. Ora $\mu_{f(\alpha)}$ manda $1$ in $f(\alpha)$, quindi è nullo esattamente quando $f(\alpha) = 0$. Quindi i polinomi che annullano l'operatore sono quelli che hanno $\alpha$ come radice. L'operatore ha un polinomio minimo non nullo perché $L$ ha dimensione finita, quindi $\alpha$ è algebrico e i due generatori monici coincidono. Su $K(\alpha)$, applicando più volte $\mu_\alpha$ al vettore $1$ si ottengono $\alpha, \alpha^2, \dots$, quindi $1$ genera $K(\alpha)$ come sottospazio ciclico, e la matrice nella base $1, \alpha, \dots, \alpha^{n-1}$ è $C(m_\alpha)$ per il @thm:rcf-cyclic-companion.
:::

::: lean prop:fext-operator-minpoly
:::

Per $\theta = \sqrt[3]{2}$, le immagini di $1, \theta, \theta^2$ sono $\theta, \theta^2, 2$ (@fig:fext-companion), quindi
$$ \mu_\theta = \begin{pmatrix} 0 & 0 & 2 \\ 1 & 0 & 0 \\ 0 & 1 & 0 \end{pmatrix}, \qquad \det(xI - \mu_\theta) = x^3 - 2 . $$

::: figure fig:fext-companion {fig=a5-fext-companion width=0.85}
Moltiplicazione per $\theta = \sqrt[3]{2}$ sulla base $1, \theta, \theta^2$ di $\mathbb{Q}(\theta)$. A sinistra: i vettori della base come punti, con una freccia da ciascuno alla sua immagine: $1 \mapsto \theta$, $\theta \mapsto \theta^2$, e $\theta^2 \mapsto 2$, che è il doppio del primo vettore. A destra: la matrice, le cui colonne sono le immagini. È la matrice compagna di $x^3 - 2$.
:::

## Norma e traccia

::: definition def:fext-norm-trace (Norma e traccia di un'estensione)
Sia $L/K$ un'estensione finita e $\beta \in L$. La **norma** di $\beta$ è $N_{L/K}(\beta) = \det \mu_\beta$, e la **traccia** di $\beta$ è $\operatorname{Tr}_{L/K}(\beta) = \operatorname{tr} \mu_\beta$. Diciamo anche che $N_{L/K}$ è la norma da $L$ a $K$.
:::

::: lean def:fext-norm-trace
:::

Il determinante e la traccia non dipendono dalla base, quindi la norma e la traccia sono ben definite, e appartengono a $K$. Quando i campi sono chiari scriviamo $N$ e $\operatorname{Tr}$.

::: proposition prop:fext-norm-multiplicative (Regole per la norma e la traccia)
Sia $L/K$ un'estensione finita di grado $n$, siano $\beta, \gamma \in L$ e $c \in K$.

1. $N(\beta\gamma) = N(\beta)N(\gamma)$ e $\operatorname{Tr}(\beta + \gamma) = \operatorname{Tr}(\beta) + \operatorname{Tr}(\gamma)$.
2. $N(c) = c^n$ e $\operatorname{Tr}(c) = nc$.
3. $N(\beta) \neq 0$ esattamente quando $\beta \neq 0$.
4. Se $L = K(\alpha)$ e $m_\alpha = x^n + a_{n-1}x^{n-1} + \dots + a_0$, allora $N(\alpha) = (-1)^n a_0$ e $\operatorname{Tr}(\alpha) = -a_{n-1}$.
:::

::: proof
1. $\mu_{\beta\gamma} = \mu_\beta \circ \mu_\gamma$ e $\mu_{\beta + \gamma} = \mu_\beta + \mu_\gamma$. Il determinante è moltiplicativo e la traccia è additiva.
2. $\mu_c$ è $c$ volte l'identità di uno spazio di dimensione $n$.
3. Se $\beta \neq 0$, allora $\mu_{\beta^{-1}}$ è un inverso di $\mu_\beta$, quindi $\det \mu_\beta \neq 0$. E $\mu_0 = 0$.
4. Per la @prop:fext-operator-minpoly, il polinomio caratteristico $\det(xI - \mu_\alpha)$ è $m_\alpha$. Il suo termine noto è $\det(-\mu_\alpha) = (-1)^n N(\alpha)$, e il suo coefficiente di $x^{n-1}$ è $-\operatorname{tr} \mu_\alpha$.
:::

::: lean prop:fext-norm-multiplicative
:::

::: example ex:fext-norms (Norme e tracce)
1. In $\mathbb{Q}(\sqrt d)$ con $d$ non quadrato, la matrice di $\mu_{a + b\sqrt d}$ nella base $1, \sqrt d$ ha colonne $(a, b)$ e $(bd, a)$. Quindi $N(a + b\sqrt d) = a^2 - db^2$, la [[ring-norm|norma]] di A4, e $\operatorname{Tr}(a + b\sqrt d) = 2a$.
2. In $\mathbb{Q}(\sqrt[3]{2})$, $m_\theta = x^3 - 2$ dà $N(\theta) = 2$ e $\operatorname{Tr}(\theta) = 0$. L'elemento $1 + \theta$ ha polinomio minimo $(x - 1)^3 - 2 = x^3 - 3x^2 + 3x - 3$, quindi $N(1 + \theta) = 3$ e $\operatorname{Tr}(1 + \theta) = 3$. Il 3 al denominatore nell'@ex:fext-inverse-cbrt2 è questa norma.
3. In $\mathbb{Q}(\sqrt 2, \sqrt 3)$, la norma di $1 + \sqrt 2 + \sqrt 3$ è $-8$, il prodotto dei quattro numeri $1 \pm \sqrt 2 \pm \sqrt 3$. L'@exr:fext-norm-conjugates mostra perché la norma è un prodotto di questo tipo.
4. In $\mathbb{F}_4/\mathbb{F}_2$, $m_\alpha = x^2 + x + 1$ dà $N(\alpha) = 1$ e $\operatorname{Tr}(\alpha) = 1$.
:::

La norma spiega i denominatori degli inversi. Per il teorema di Cayley-Hamilton, il polinomio caratteristico $\chi$ di $\mu_\beta$ lo annulla, e $\chi(0) = (-1)^n N(\beta)$. Quindi $\beta^{-1}$ è un polinomio in $\beta$ diviso per $N(\beta)$. La funzione `Inv` del pacchetto usa il polinomio minimo di $\beta$ nello stesso modo. Le funzioni `Norm` e `Trace` costruiscono la matrice come segue, e poi calcolano il suo determinante e la sua traccia con numeri razionali esatti.

::: algorithm alg:fext-norm-trace (Norma e traccia tramite la matrice della moltiplicazione)
1. per ogni vettore $b_j$ della base di $L$ su $K$
2. | calcola $\beta b_j$, e scrivi le sue coordinate come $j$-esima colonna di una matrice $M$
3. restituisci $\det M$, con l'eliminazione di Gauss, e $\operatorname{tr} M$
:::

```go file=examples/A5/numfield/numfield.go region=matrix
for j := 0; j < a.dim; j++ {
    b := a.Zero()
    b[j].SetInt64(1)
    c := a.Mul(u, b)
    for i := range m {
        m[i][j] = c[i]
    }
}
```

I test del pacchetto verificano $N(1 + \sqrt[3]{2}) = 3$, $\operatorname{Tr}(\sqrt[3]{2}) = 0$ e $N(1 + \sqrt 2 + \sqrt 3) = -8$, e verificano la regola 1 della @prop:fext-norm-multiplicative su due elementi campione di $\mathbb{Q}(\sqrt 2, \sqrt 3)$. Verificano anche che $N(a + b\sqrt d) = a^2 - db^2$ per cinque valori di $d$.

::: pitfall pit:fext-norm-depends (La norma dipende da entrambi i campi)
La norma di $\sqrt 2$ da $\mathbb{Q}(\sqrt 2)$ a $\mathbb{Q}$ è $-2$, ma da $\mathbb{Q}(\sqrt 2, \sqrt 3)$ a $\mathbb{Q}$ è $4$, e da $\mathbb{Q}(\sqrt 2)$ a sé stesso è $\sqrt 2$. Scrivi sempre i due campi della norma quando sono in gioco più di due campi.
:::

::: check chk:fext-compute
1. In $\mathbb{Q}(\sqrt[3]{2})$, scrivi $(1 + \theta)^2$ e $\theta^4$ nella base $1, \theta, \theta^2$.
2. Calcola $N(\theta^2)$ e $\operatorname{Tr}(\theta^2)$ per $\theta = \sqrt[3]{2}$.
3. In $\mathbb{Q}(i)$, calcola $N(3 + 4i)$. Trova un elemento $\beta$ con $\beta^2 = 3 + 4i$, e verifica che $N(\beta)^2 = N(3 + 4i)$.
:::
