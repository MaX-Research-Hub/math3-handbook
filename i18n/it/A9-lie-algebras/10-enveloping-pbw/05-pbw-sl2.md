---
title: Calcoli in U(sl2)
source: content/A9-lie-algebras/10-enveloping-pbw/05-pbw-sl2.md
source_hash: "2fb35f30"
translator: agent
reviewed_by: ""
---

## Riscrittura

Ordiniamo la base di $\mathfrak{sl}_2$ con $f < h < e$. La base PBW di $U(\mathfrak{sl}_2)$ è formata dai monomi $f^ah^be^c$. Per scrivere una parola in questa base, sistemiamo una coppia di vicini in ordine sbagliato alla volta con le regole
$$ hf = fh - 2f, \qquad ef = fe + h, \qquad eh = he - 2e . $$ {#eq:pbw-sl2-rules}

::: example ex:pbw-reorder (Due parole)
La parola $ef^2$ richiede tre scambi:
$$ ef^2 = (fe + h)f = f(ef) + hf = f(fe + h) + fh - 2f = f^2e + 2fh - 2f . $$ {#eq:pbw-eff}
Questo è il caso $k = 2$ di $[e, f^k] = kf^{k-1}(h - k + 1)$. La @fig:pbw-reordering mostra i passaggi come un albero. Per la parola $e^2f$,
$$ e^2f = e(fe + h) = (fe + h)e + he - 2e = fe^2 + 2he - 2e . $$ {#eq:pbw-eef}
:::

::: figure fig:pbw-reordering {fig=a9-pbw-reordering width=0.9}
La parola $ef^2$ viene riscritta con le regole @eq:pbw-sl2-rules. Ogni parola con una coppia sbagliata, sottolineata, ha due figli: la parola scambiata e la parola con la parentesi al posto della coppia. Le foglie colorate sono ordinate e la loro somma è $f^2e + 2fh - 2f$.
:::

::: algorithm alg:pbw-rewrite (Riscrittura in una base PBW)
Ingressi: un'algebra di Lie con una base ordinata $x_1, \dots, x_d$ e le sue costanti di struttura, e una combinazione $u$ di parole. Uscita: i coefficienti di $u$ nella base PBW.

1. Prendi una parola $w$ di $u$ con coefficiente $a$ e toglila da $u$. Se non ci sono più parole, fermati.
2. Se $w$ è ordinata, aggiungi $a$ al coefficiente di $w$ nel risultato, e passa al passo 1.
3. Altrimenti $w = vx_ix_jv'$ con $i > j$. Aggiungi $a \cdot vx_jx_iv'$ e $a \cdot v[x_i, x_j]v'$ a $u$, e passa al passo 1.
:::

L'algoritmo termina: al passo 3 una nuova parola ha la stessa lunghezza e un'inversione in meno, e le altre sono più corte. Ogni passo sostituisce una parola con un elemento uguale in $U(L)$. Per il @thm:pbw-theorem il risultato non dipende dalla scelta di $w$ né della coppia sbagliata.

```go file=examples/A9/pbw/pbw.go region=rewrite
for len(u) > 0 {
    for w, a := range u {
        delete(u, w)
        i := descent(w) // the first i with w[i] > w[i+1], or -1
        if i < 0 {
            out.add(w, a)
            continue
        }
        x, y := w[i], w[i+1]
        u.add(w[:i]+string([]byte{y, x})+w[i+2:], a) // the swap
        for l, b := range c[x][y] {                  // the bracket
            if b.Sign() != 0 {
                v := w[:i] + string([]byte{byte(l)}) + w[i+2:]
                u.add(v, new(big.Rat).Mul(a, b))
            }
        }
    }
}
return out
```

## Pesi

L'applicazione $\operatorname{ad} h$, $u \mapsto hu - uh$, è definita su tutto $U(\mathfrak{sl}_2)$. Soddisfa la regola del prodotto $[h, uv] = [h, u]v + u[h, v]$. Da $[h, f] = -2f$, $[h, h] = 0$ e $[h, e] = 2e$ si ottiene
$$ [h, f^ah^be^c] = 2(c - a)\, f^ah^be^c . $$ {#eq:pbw-weight}
Quindi la base PBW è formata da autovettori di $\operatorname{ad} h$. Chiamiamo $2(c - a)$ il peso del monomio (@fig:pbw-weights). Un elemento di $U(\mathfrak{sl}_2)$ su $\mathbb{C}$ commuta con $h$ esattamente quando è una combinazione dei monomi con $a = c$.

::: figure fig:pbw-weights {fig=a9-pbw-weights width=0.9}
I $20$ monomi di grado al più $3$ secondo il loro peso rispetto ad $\operatorname{ad} h$. La colonna di peso $0$ è colorata. Gli elementi centrali sono combinazioni di monomi di questo tipo.
:::

## Il centro

In questa parte $k = \mathbb{C}$. Sia
$$ c = ef + fe + \tfrac12 h^2 = 2fe + h + \tfrac12 h^2 \in U(\mathfrak{sl}_2) . $$ {#eq:pbw-c}

::: proposition prop:pbw-center-sl2 (Il centro di $U(\mathfrak{sl}_2)$) {lean="none: needs the PBW theorem and the Casimir element, which Mathlib does not have"}
Su $\mathbb{C}$ il centro di $U(\mathfrak{sl}_2)$ è $\mathbb{C}[c]$, e le potenze $1, c, c^2, \dots$ sono linearmente indipendenti.
:::

La lettera $c$ resta un esponente in $f^ah^be^c$; l'elemento $c$ non compare mai come esponente. Usiamo tre fatti del Capitolo 2. Il modulo $V(m)$ ha una base $v_0, \dots, v_m$ su cui $e$, $h$, $f$ agiscono secondo l'@eq:sltw-action con $\lambda = m$. Per ogni $\lambda \in \mathbb{C}$ le stesse formule definiscono un modulo sullo spazio con base $v_0, v_1, v_2, \dots$ (@prop:sltw-infinite). Qui lo chiamiamo $M(\lambda)$. Inoltre $c$ agisce su $V(m)$ come lo scalare $\tfrac12m(m + 2)$ (@prop:sltw-c-scalar).

::: proof
*Le potenze di $c$ sono centrali.* Il modulo $V = U(\mathfrak{sl}_2)$ con moltiplicazione a sinistra e la @prop:sltw-c-central danno $c(xu) = x(cu)$ per $x \in \mathfrak{sl}_2$ e $u \in U(\mathfrak{sl}_2)$. Per $u = 1$ si ha $cx = xc$. Quindi $c$ commuta con i generatori ed è centrale. Allora $\mathbb{C}[c]$ è contenuto nel centro.

*Un elemento centrale dà un polinomio.* Sia $z$ centrale. Commuta con $h$, quindi per l'@eq:pbw-weight
$$ z = \sum_{a \ge 0} f^a g_a(h) e^a $$ {#eq:pbw-weight-zero}
con polinomi $g_a$, di cui solo un numero finito è diverso da $0$. In $M(\lambda)$ si ha $ev_0 = 0$ e $hv_0 = \lambda v_0$, quindi $zv_0 = g_0(\lambda)v_0$. Poiché $z$ commuta con $f$ e $v_i = f^iv_0/i!$, $z$ agisce su tutto $M(\lambda)$ come lo scalare $g_0(\lambda)$. Lo stesso vale su $V(m)$ con $\lambda = m$.

*La simmetria di $g_0$.* Sia $m \ge 0$ un intero. In $M(m)$ il vettore $w = v_{m+1}$ soddisfa $ew = (m - (m + 1) + 1)v_m = 0$ e $hw = (m - 2(m + 1))w = (-m - 2)w$. Quindi $zw = g_0(-m - 2)w$. Ma $z$ agisce su $M(m)$ come $g_0(m)$, e $w \neq 0$. Quindi $g_0(m) = g_0(-m - 2)$. Poniamo $q(t) = g_0(t - 1)$. Allora $q(t) = q(-t)$ per $t = 1, 2, 3, \dots$ Un polinomio con infiniti zeri è il polinomio nullo, quindi $q(t) = q(-t)$ per ogni $t$, e $q$ è un polinomio in $t^2$. Dunque $g_0(\lambda)$ è un polinomio in $(\lambda + 1)^2 = 2 \cdot \tfrac12\lambda(\lambda + 2) + 1$. Quindi $g_0(\lambda) = P(\tfrac12\lambda(\lambda + 2))$ per un polinomio $P$.

*La differenza è $0$.* Sia $y = z - P(c)$. È centrale e agisce su ogni $V(m)$ come $g_0(m) - P(\tfrac12m(m + 2)) = 0$. Supponiamo $y \neq 0$ e scriviamo $y = \sum_a f^ag_a(h)e^a$ con nuovi polinomi $g_a$. Sia $a$ l'indice più piccolo con $g_a \neq 0$. Per $m \ge a$ applichiamo $y$ a $v_a \in V(m)$. I termini con $e^{a'}$, $a' > a$, danno $0$. Per l'@eq:sltw-action, $e^av_a = m(m - 1) \cdots (m - a + 1)v_0$, che non è $0$. Inoltre $f^av_0 = a!\,v_a$. Quindi $0 = yv_a$ è un multiplo non nullo di $g_a(m)v_a$, e dunque $g_a(m) = 0$ per ogni intero $m \ge a$. Allora $g_a = 0$, una contraddizione. Perciò $z = P(c)$.

*Indipendenza.* Se $P(c) = 0$ per un polinomio $P$, allora $P(\tfrac12m(m + 2)) = 0$ per ogni $m \ge 0$. Quindi $P = 0$.
:::

L'@exr:pbw-center-sl2 ritrova il centro usando i termini direttori.

## Moduli di dimensione finita

Un'algebra di dimensione infinita potrebbe non avere moduli di dimensione finita eccetto $0$. L'algebra di Weyl $A_1(k)$ in caratteristica $0$ è un esempio (@prop:lmod-weyl-no-finite). La sua relazione $\partial x - x\partial = 1$ ricorda le regole @eq:pbw-sl2-rules, e per l'@ex:pbw-weyl-graded anche la sua algebra graduata è un anello di polinomi. Ma la traccia di un commutatore è $0$, e la traccia di $1$ è la dimensione. In $U(\mathfrak{sl}_2)$ nessun commutatore è uno scalare non nullo: l'omomorfismo $\varepsilon$ dell'@ex:pbw-counit manda ogni commutatore in $0$. Su $\mathbb{C}$ esiste un unico modulo irriducibile $V(m)$ per ogni dimensione $m + 1 \ge 1$ (@thm:sltw-classification). L'algebra graduata non vede questa differenza (@fig:pbw-weyl-compare).

::: figure fig:pbw-weyl-compare {fig=a9-pbw-weyl-compare width=0.9}
Due algebre in caratteristica $0$, con un anello di polinomi come algebra graduata. $U(\mathfrak{sl}_2)$ su $\mathbb{C}$ ha un modulo irriducibile di ogni dimensione $1, 2, 3, \dots$ L'algebra di Weyl non ha moduli non nulli di dimensione finita.
:::

::: check chk:pbw-sl2
1. Scrivi $h^2f$ ed $eh^2$ nella base PBW per $f < h < e$.
2. Come quale scalare agisce $c^2 - 4c$ su $V(2)$? Vale $c^2 - 4c = 0$ in $U(\mathfrak{sl}_2)$?
3. Trova un elemento di $U(\mathfrak{sl}_2)$ che commuta con $h$ e non è centrale.
:::
