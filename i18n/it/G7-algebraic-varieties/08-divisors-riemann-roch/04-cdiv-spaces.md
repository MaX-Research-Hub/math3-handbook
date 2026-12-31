---
title: Gli spazi L(D)
source: content/G7-algebraic-varieties/08-divisors-riemann-roch/04-cdiv-spaces.md
source_hash: "f59404a5"
translator: agent
reviewed_by: ""
---

## Funzioni con poli limitati

::: definition def:cdiv-space (Lo spazio $L(D)$)
Sia $D$ un divisore su una curva $C$. Lo **spazio di Riemann-Roch di una curva** $C$ per $D$ è
$$ L(D) = \{ f \in k(C) : f = 0 \ \text{o} \ \operatorname{div} f + D \ge 0 \} , $$ {#eq:cdiv-space}
e $l(D) = \dim_k L(D)$.
:::

::: lean def:cdiv-space
:::

Quindi $f \in L(D)$ significa $\operatorname{ord}_p f \ge -n_p(D)$ per ogni $p$. Un coefficiente positivo di $D$ ammette un polo fino a quest'ordine. Un coefficiente negativo richiede uno zero. Per l'@eq:cdiv-order-rules $L(D)$ è uno spazio vettoriale su $k$.

Su $\mathbb{P}^1$ lo spazio $L(n[\infty])$ è formato dai polinomi di grado al più $n$, quindi $l(n[\infty]) = n + 1$ per $n \ge 0$. Su ogni curva $L(0) = k$, poiché una funzione senza poli è costante. Se $\deg D < 0$, allora $L(D) = 0$: una funzione non nulla $f \in L(D)$ darebbe $0 = \deg \operatorname{div} f \ge -\deg D > 0$.

::: lemma lem:cdiv-one-step (Un punto in più)
Per ogni divisore $D$ e ogni punto $p$ si ha $L(D) \subseteq L(D + p)$ e $l(D) \le l(D + p) \le l(D) + 1$.
:::

::: proof
Sia $n = n_p(D)$ e sia $t$ un uniformizzante in $p$. Per $f \in L(D + p)$ la funzione $t^{n + 1}f$ è regolare in $p$. L'applicazione $f \mapsto (t^{n + 1}f)(p)$ da $L(D + p)$ a $k$ è lineare. Il suo nucleo è formato dalle $f$ con $\operatorname{ord}_p f \ge -n$, quindi è $L(D)$.
:::

::: lean lem:cdiv-one-step
:::

::: proposition prop:cdiv-bound (Un limite superiore) {lean="none: the Lean files state the step from D to D + p for L(D), but the bound by deg D + 1 needs the dimension of L(D + p)/L(D) at most 1, which needs the residue field at p equal to k"}
Se $\deg D \ge -1$, allora $l(D) \le \deg D + 1$. In particolare $l(D)$ è finito per ogni divisore $D$.
:::

La dimostrazione è nell'@exr:cdiv-bound. Per la retta vale l'uguaglianza per tutti questi $D$. Ogni altra curva ha un $l(D)$ più piccolo per qualche $D$, per esempio $l(p) = 1$ per ogni punto (@cor:cdiv-one-pole).

Se $D - E = \operatorname{div} h$, allora $f \mapsto fh$ è un isomorfismo $L(D) \to L(E)$, poiché $\operatorname{div}(fh) + E = \operatorname{div} f + D$. Quindi $l(D)$ dipende solo dalla classe di $D$.

## Una tabella per la cubica

::: example ex:cdiv-cubic-table (Basi di $L(nO)$)
Sia $C$ la curva $y^2 = x^3 - x$, con $\operatorname{char} k \ne 2$. Per la Sezione 8.1 una funzione senza poli fuori da $O$ è $A(x) + B(x)y$, e il suo ordine di polo in $O$ è il maggiore tra $2 \deg A$ e $2\deg B + 3$. Quindi $L(nO)$ ha una base di monomi $x^i$ e $x^iy$.

| $n$ | Base di $L(nO)$ | $l(nO)$ |
| --- | --- | --- |
| $0$ | $1$ | $1$ |
| $1$ | $1$ | $1$ |
| $2$ | $1, x$ | $2$ |
| $3$ | $1, x, y$ | $3$ |
| $4$ | $1, x, y, x^2$ | $4$ |
| $5$ | $1, x, y, x^2, xy$ | $5$ |
| $6$ | $1, x, y, x^2, xy, x^3$ | $6$ |

I sette monomi $1, x, y, x^2, xy, x^3, y^2$ appartengono tutti a $L(6O)$. Questo spazio ha dimensione $6$, quindi esiste una relazione lineare tra loro. È l'equazione $y^2 = x^3 - x$ della curva.
:::

Nell'@exr:cdiv-genus-one-cubic invertiamo il ragionamento: dalle dimensioni $l(nO) = n$ troviamo l'equazione di una cubica. Lo stesso conteggio funziona per tutte le curve $y^2 = h(x)$ dell'@ex:cdiv-hyperelliptic-model con $\deg h = 2m + 1$.

::: algorithm alg:cdiv-rr-basis (Base di $L(nO)$ per $y^2 = h(x)$)
Input: il grado dispari $e = 2m + 1$ di un polinomio $h$ con sole radici semplici, e $n \ge 0$. Output: una base di $L(nO)$, ordinata per ordine di polo in $O$.

1. Elenca le funzioni $x^i$ con $i \ge 0$ e $2i \le n$.
2. Elenca le funzioni $x^iy$ con $i \ge 0$ e $2i + e \le n$.
3. Ordina insieme i due elenchi secondo gli ordini di polo $2i$ e $2i + e$.
:::

```go file=examples/G7/divisors/divisors.go region=basis
// Monomial is the function x^I y^J, with J = 0 or 1.
type Monomial struct{ I, J, Pole int }

// Basis returns a basis of L(nO) for y^2 = h(x) with deg h = e odd. The
// functions are ordered by the order of their pole at O.
func Basis(e, n int) []Monomial {
    var r []Monomial
    for j := 0; j <= 1; j++ {
        for i := 0; 2*i+e*j <= n; i++ {
            r = append(r, Monomial{i, j, 2*i + e*j})
        }
    }
    sort.Slice(r, func(a, b int) bool { return r[a].Pole < r[b].Pole })
    return r
}
```

Le funzioni senza poli fuori da $O$ sono le $A(x) + B(x)y$, poiché $k[x, y]/(y^2 - h)$ è l'anello delle coordinate del pezzo affine. Le funzioni elencate hanno ordini di polo diversi, quindi sono linearmente indipendenti, e i termini dominanti di $A$ e $B$ non possono annullarsi. Questo dimostra che l'output è una base. Gli ordini di polo che compaiono sono tutti i numeri pari e tutti i numeri dispari da $2m + 1$ in poi. Mancano gli $m$ numeri dispari $1, 3, \dots, 2m - 1$, e
$$ l(nO) = n + 1 - m \qquad \text{per } n \ge 2m . $$ {#eq:cdiv-hyperelliptic-count}
Per $m = 2$ le dimensioni sono $1, 1, 2, 2, 3, 4, 5$ per $n = 0, \dots, 6$. I test del programma verificano questi numeri in un secondo modo. Calcolano il rango della matrice dei valori di tutte le $x^iy^j$ con $2i + ej \le n$ e $j \le 3$ in più di $n$ punti su $\mathbb{F}_{101}$. Una funzione in $L(nO)$ con più di $n$ zeri è $0$, quindi questo rango è $l(nO)$.

## Sistemi lineari e applicazioni

Sia $l(D) \ge 1$. Ogni $f \in L(D)$ non nulla dà il divisore effettivo $\operatorname{div} f + D$, e dà tutti i divisori effettivi nella classe di $D$. Due funzioni danno lo stesso divisore se e solo se differiscono per un fattore costante. Quindi l'insieme
$$ |D| = \{ E \ge 0 : E \sim D \} $$ {#eq:cdiv-linear-system}
è uno spazio proiettivo di dimensione $l(D) - 1$. È il *sistema lineare completo* di $D$. Un punto $p$ che appartiene a ogni divisore di $|D|$ è un *punto base* di $|D|$. Per la definizione di $L(D - p)$ questo significa $L(D - p) = L(D)$. Quindi $|D|$ non ha punti base se e solo se $l(D - p) = l(D) - 1$ per ogni $p \in C$.

Una base $f_0, \dots, f_r$ di $L(D)$ dà l'applicazione razionale
$$ \varphi_D : C \to \mathbb{P}^r , \qquad p \mapsto [f_0(p) : \dots : f_r(p)] , $$ {#eq:cdiv-map}
che è un morfismo per la @prop:cdiv-extend. Un'altra base la cambia per una trasformazione proiettiva. La sua immagine non sta in un iperpiano, poiché le $f_i$ sono linearmente indipendenti.

Supponi che $|D|$ non abbia punti base. Sia $p \in C$, $n = n_p(D)$ e sia $t$ un uniformizzante in $p$. Le funzioni $g_i = t^nf_i$ sono regolari in $p$, e non sono tutte nulle in $p$. Quindi $\varphi_D = [g_0 : \dots : g_r]$ vicino a $p$. Per una forma lineare $\sum a_iX_i \ne 0$ e $f = \sum a_if_i$ si ha $\operatorname{ord}_p \sum a_ig_i = \operatorname{ord}_p f + n$. Quindi
$$ \text{l'iperpiano } \sum a_iX_i = 0 \text{ taglia il divisore } \operatorname{div} f + D \text{ di } |D| . $$ {#eq:cdiv-hyperplanes}

::: example ex:cdiv-maps (Tre applicazioni)
Per $D = d[\infty]$ su $\mathbb{P}^1$ e $d \ge 1$ l'applicazione è $t \mapsto [1 : t : \dots : t^d]$, e l'immagine è la curva razionale normale di grado $d$. Su $y^2 = x^3 - x$ il divisore $2O$ dà $[1 : x]$, un'applicazione di grado $2$ in $\mathbb{P}^1$. Il divisore $3O$ dà $[1 : x : y]$. Questa è la cubica piana stessa, e i divisori di $|3O|$ sono le sue sezioni con rette.
:::

Quando $\varphi_D$ è un isomorfismo sulla sua immagine? Due cose possono andare storte. Due punti distinti possono avere la stessa immagine, e l'applicazione può avere derivata $0$ in un punto, come $t \mapsto (t^2, t^3)$ in $0$.

::: lemma lem:cdiv-closed-embedding (Criterio per un embedding) {lean="none: Mathlib has no morphisms from a smooth projective curve to P^r and no criterion for isomorphisms of curves, so this test has no statement there"}
Sia $\varphi : C \to \mathbb{P}^r$ un morfismo iniettivo. Supponi che per ogni $p \in C$ esista una funzione razionale $g$ su $\mathbb{P}^r$ che è regolare in $\varphi(p)$ e ha $\operatorname{ord}_p(\varphi^*g) = 1$. Allora $C' = \varphi(C)$ è una curva proiettiva liscia, e $\varphi : C \to C'$ è un isomorfismo.
:::

::: proof
L'immagine $C'$ è chiusa (@cor:mrat-image) e irriducibile. Tutte le fibre di $\varphi : C \to C'$ sono punti singoli, quindi $\varphi$ è un morfismo finito (@prop:vdim-finite-fibres). Ogni punto di $C'$ ha un intorno aperto affine $V \subseteq C'$ tale che $\varphi^{-1}(V)$ è affine e $B = k[\varphi^{-1}(V)]$ è un modulo finitamente generato su $A = k[V]$. Poiché $\varphi$ è suriettiva, $A \to B$ è iniettiva, e consideriamo $A$ come un sottoanello di $B$. Mostriamo che $A = B$.

Sia $q \in V$, sia $\mathfrak{m}$ il suo ideale massimale in $A$ e sia $p$ il punto sopra $q$. Come nella dimostrazione del @thm:cdiv-degree, gli ideali massimali di $B_{\mathfrak{m}}$ corrispondono ai punti sopra $q$. Ce n'è solo uno, quindi $B_{\mathfrak{m}} = \mathcal{O}_{C,p}$. La funzione $\varphi^*g$ dell'ipotesi è un uniformizzante in $p$, quindi $g(q) = 0$ e $\varphi^*g \in \mathfrak{m}A_{\mathfrak{m}}$. Perciò $\mathfrak{m}B_{\mathfrak{m}}$ è l'ideale massimale di $\mathcal{O}_{C,p}$, e $B_{\mathfrak{m}}/\mathfrak{m}B_{\mathfrak{m}} = k$. Questo dà $B_{\mathfrak{m}} = A_{\mathfrak{m}} + \mathfrak{m}B_{\mathfrak{m}}$. Per il lemma di Nakayama (A6, @thm:jrad-nakayama) $B_{\mathfrak{m}} = A_{\mathfrak{m}}$.

Quindi il modulo $B/A$ è $0$ dopo la localizzazione in ogni ideale massimale di $A$, ed è $0$ (A7, @prop:lclz-exact-local). Allora $\varphi : \varphi^{-1}(V) \to V$ è un isomorfismo. Questi insiemi $V$ ricoprono $C'$, e $\varphi$ è biiettiva, quindi $\varphi^{-1}$ è un morfismo. La curva $C'$ è liscia e di dimensione $1$, poiché è isomorfa a $C$.
:::

::: proposition prop:cdiv-embedding (Embedding dati da $|D|$) {lean="none: Mathlib has no maps phi_D of a curve to projective space given by L(D), so the embedding by a linear system has no statement there"}
Sia $D$ un divisore su $C$ con
$$ l(D - p - q) = l(D) - 2 \qquad \text{per ogni } p, q \in C , \text{ anche per } p = q . $$ {#eq:cdiv-embedding}
Allora $|D|$ non ha punti base e $\varphi_D$ è un isomorfismo da $C$ a una curva proiettiva liscia di $\mathbb{P}^r$ con $r = l(D) - 1$. Le sue sezioni iperpiane hanno grado $\deg D$.
:::

La dimostrazione è nell'@exr:cdiv-embedding. La condizione per $p \ne q$ separa i punti, e la condizione per $p = q$ separa le direzioni. Sulla cubica, $2O$ non la soddisfa: se $p = (a, b)$ e $q = (a, -b)$, allora $2O - p - q \sim 0$, e $l(2O - p - q) = 1 = l(2O) - 1$. Per $3O$ la condizione è $l(E) = 1$ per ogni divisore $E$ di grado $1$. La Sezione 8.7 lo dà subito.

::: check chk:cdiv-spaces
1. Su $\mathbb{P}^1$ trova una base di $L(2[0] - [1] + [\infty])$.
2. Su $y^2 = x^3 - x$ trova $L(3O - (0, 0))$ e una base di $L(4O - 2 \, (0, 0))$.
3. Quali punti sono punti base di $|O|$ e di $|3O|$ su questa cubica?
:::
