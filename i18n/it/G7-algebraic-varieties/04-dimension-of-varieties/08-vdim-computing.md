---
title: Intersezioni complete e conteggio
source: content/G7-algebraic-varieties/04-dimension-of-varieties/08-vdim-computing.md
source_hash: "63f5aeb8"
translator: agent
reviewed_by: ""
---

## Il numero delle equazioni

Una varietà di dimensione $r$ in $\mathbb{P}^n$ richiede almeno $n - r$ equazioni (@cor:vdim-many-equations). Quando questo numero basta? Ci sono due risposte, poiché una varietà e il suo ideale sono cose diverse.

::: definition def:vdim-complete-intersection (Intersezione completa)
Sia $X \subseteq \mathbb{P}^n$ una varietà proiettiva non vuota di dimensione $r$.

1. $X$ è un'**intersezione completa** se il suo ideale $I(X)$ è generato da $n - r$ forme.
2. $X$ è un'*intersezione completa insiemistica* se $X = V(F_1, \dots, F_{n - r})$ per opportune forme $F_1, \dots, F_{n - r}$.
:::

::: lean def:vdim-complete-intersection
:::

La prima proprietà implica la seconda. Un'intersezione completa insiemistica ha dimensione pura $r$, per il @cor:vdim-many-equations. La cubica sghemba mostra che le due nozioni sono diverse (@fig:vdim-twisted).

::: figure fig:vdim-twisted {fig=g7-vdim-twisted width=0.62}
Il cono $xz = y^2$ e la superficie cubica $xw^2 - 2yzw + z^3 = 0$ nel pezzo $x = 1$. La superficie cubica tocca il cono lungo la cubica sghemba e non hanno altri punti in comune. Di ogni superficie si vede una striscia lungo la curva.
:::

::: proposition prop:vdim-twisted-cubic (Due equazioni per la cubica sghemba) {lean="none: the zero set of the two equations is a computation with points of P^3, and that the twisted cubic is not a complete intersection needs the minimal number of generators of its ideal, which Mathlib does not give"}
Sia $C = \{ [s^3 : s^2t : st^2 : t^3] \} \subseteq \mathbb{P}^3$ la cubica sghemba, su un campo $k$ di qualsiasi caratteristica.

1. $C = V(xz - y^2, \ xw^2 - 2yzw + z^3)$. Quindi $C$ è un'intersezione completa insiemistica.
2. $C$ non è un'intersezione completa.
:::

::: proof
1. Con $(x, y, z, w) = (s^3, s^2t, st^2, t^3)$ tutti e due i polinomi sono $0$: il secondo è $s^3t^6(1 - 2 + 1)$. Ora sia $p = [x : y : z : w]$ un punto in cui tutti e due si annullano. Se $x = 0$, allora $y^2 = 0$, quindi $y = 0$, e poi $z^3 = 0$. Quindi $p = [0 : 0 : 0 : 1]$, che sta su $C$ con $s = 0$. Se $x \ne 0$, possiamo supporre $x = 1$. Allora $z = y^2$, e il secondo polinomio diventa $w^2 - 2y^3w + y^6 = (w - y^3)^2$. Quindi $w = y^3$ e $p = [1 : y : y^2 : y^3] \in C$.
2. L'ideale $I(C)$ è generato dalle tre quadriche $xz - y^2$, $xw - yz$ e $yw - z^2$ dell'@eq:vdim-three-quadrics (@prop:pvar-twisted-cubic). Non può essere generato da due elementi (A7, @prop:kpit-twisted-cubic).
:::

Il quadrato nella dimostrazione è il motivo della differenza. La superficie cubica è tangente al cono $xz = y^2$ in ogni punto di $C$ tranne $[1 : 0 : 0 : 0]$ e $[0 : 0 : 0 : 1]$. Nel primo di questi la cubica è singolare, e il secondo è il vertice del cono. Quindi la cubica taglia $C$ due volte. Due quadriche non bastano (@exr:vdim-two-quadrics). Nel 2021 non si sapeva se ogni curva irriducibile in $\mathbb{P}^3$ sia un'intersezione completa insiemistica [@hartshornepolini2021]. In caratteristica $0$ la risposta era aperta anche per la curva dei punti $[s^4 : s^3t : st^3 : t^4]$ [@hartshornepolini2021].

## Insiemi di monomi

Se tutte le equazioni sono monomi, allora la dimensione si calcola esaminando un numero finito di casi. Un insieme di monomi si annulla sul sottospazio delle coordinate dove le variabili in $S$ sono libere e le altre sono $0$ esattamente quando nessun monomio ha tutte le sue variabili in $S$. L'insieme degli zeri è l'unione di questi sottospazi, come mostrano i primi esempi della @sec:vdim-opening.

::: algorithm alg:vdim-monomial (Dimensione dell'insieme degli zeri di monomi)
*Input:* monomi $f_1, \dots, f_m$ in $x_1, \dots, x_n$. *Output:* $\dim V(f_1, \dots, f_m) \subseteq \mathbb{A}^n$, e $-1$ per l'insieme vuoto.

1. Esamina tutti i sottoinsiemi $S$ dell'insieme delle variabili.
2. Chiama $S$ buono se ogni $f_i$ contiene una variabile che non è in $S$.
3. Restituisci il numero massimo di elementi di un $S$ buono, e $-1$ se non ce ne sono.
:::

Un insieme di variabili è memorizzato nei bit di un intero. I numeri `mons` contengono le variabili dei monomi.

```go file=examples/G7/dimension/dimension.go region=monomial
best := -1
for s := uint(0); s < 1<<n; s++ { // s is the set of the variables that are free
    ok := true
    for _, m := range mons {
        if m&^s == 0 { // all variables of m are free, so m is not 0 on the subspace
            ok = false
        }
    }
    if ok {
        best = max(best, bits.OnesCount(s))
    }
}
return best
```

## Conteggio dei punti

Su un campo finito $\mathbb{F}_q$ con $q$ elementi possiamo contare. Lo spazio $\mathbb{A}^r$ ha $q^r$ punti con coordinate in $\mathbb{F}_q$. Quindi una varietà di dimensione $r$ dovrebbe avere circa $q^r$ punti. Verifichiamo questo con le varietà determinantali.

::: example ex:vdim-rank-count (Conteggio delle matrici di rango piccolo)
Conta le coppie $(B, C)$ di una matrice $m \times s$ e una matrice $s \times n$ su $\mathbb{F}_q$, tutte e due di rango $s$. Le colonne di $B$ vengono scelte una dopo l'altra, ognuna fuori dal sottospazio generato dalle precedenti. Quindi ci sono $\prod_{i < s} (q^m - q^i)$ matrici $B$, e nello stesso modo $\prod_{i < s}(q^n - q^i)$ matrici $C$. Per la biiezione @eq:vdim-rank-fibre, su $\mathbb{F}_q$, ogni matrice di rango $s$ viene da esattamente $\lvert \mathrm{GL}_s(\mathbb{F}_q) \rvert$ coppie. Quindi il numero di matrici $m \times n$ di rango al più $r$ è
$$ \sum_{s = 0}^{r} \ \prod_{i = 0}^{s - 1} \frac{(q^m - q^i)(q^n - q^i)}{q^s - q^i} . $$ {#eq:vdim-rank-count}
Per le matrici $2 \times 3$ di rango al più $1$ otteniamo
$$ 1 + \frac{(q^2 - 1)(q^3 - 1)}{q - 1} = q^4 + q^3 - q . $$
Questo vale $22$ per $q = 2$ e $105$ per $q = 3$. Il termine principale $q^4$ è coerente con $\dim M_1 = 4$ della @prop:vdim-determinantal.
:::

::: algorithm alg:vdim-rank-count (Numero di matrici di rango al più r)
*Input:* $m$, $n$, $r$ e $q$ con $0 \le r \le \min(m, n)$. *Output:* il numero di matrici $m \times n$ su $\mathbb{F}_q$ di rango al più $r$.

1. Per $s = 0, \dots, r$ moltiplica i fattori $(q^m - q^i)(q^n - q^i)$ e i fattori $q^s - q^i$ per $i < s$.
2. Dividi il primo prodotto per il secondo e somma i quozienti.
:::

```go file=examples/G7/dimension/dimension.go region=rank
total := 0
for s := 0; s <= r; s++ {
    pairs, group := 1, 1 // the pairs (B, C) of rank s, and the group GL_s
    for i := range s {
        pairs *= (pow(q, m) - pow(q, i)) * (pow(q, n) - pow(q, i))
        group *= pow(q, s) - pow(q, i)
    }
    total += pairs / group
}
return total
```

Il test di questo programma elenca tutte le matrici $2 \times 3$ per $q = 2, 3, 5$ e trova il rango di ognuna per eliminazione. Ottiene $22$, $105$ e $745$ matrici di rango al più $1$, gli stessi valori della formula. I numeri per i monomi $xy$, $yz$, $zx$ si trovano nello stesso modo: $4$, $7$ e $13$ punti in $\mathbb{A}^3$. Questo è $3q - 2$, quindi la dimensione è $1$, come trova l'algoritmo. La @fig:vdim-count confronta la crescita.

::: figure fig:vdim-count {fig=g7-vdim-count width=0.72}
Numeri di punti su $\mathbb{F}_q$ con scale logaritmiche su tutti e due gli assi. Dal basso: $V(xy, yz, zx)$, il cono $xz = y^2$, e le matrici di rango al più $1$ di dimensioni $2 \times 2$ e $2 \times 3$. La pendenza di ogni fila di punti tende alla dimensione.
:::

La regola è un teorema di Lang e Weil [@langweil1954]. Sia $k$ una chiusura algebrica di $\mathbb{F}_q$. Sia $X \subseteq \mathbb{A}^n$ oppure $X \subseteq \mathbb{P}^n$ una varietà di dimensione $r$ che è l'insieme degli zeri di polinomi con coefficienti in $\mathbb{F}_q$. Supponi che $X$ sia irriducibile *su $k$*. Scrivi $X(\mathbb{F}_{q^m})$ per l'insieme dei punti di $X$ con coordinate in $\mathbb{F}_{q^m}$. Allora esiste una costante $c$ tale che
$$ \bigl\lvert \, \lvert X(\mathbb{F}_{q^m}) \rvert - q^{mr} \, \bigr\rvert \le c\, q^{m(r - 1/2)} \qquad \text{per ogni } m \ge 1 . $$ {#eq:vdim-lang-weil}
La costante dipende solo da $n$, da $r$ e dal grado di $X$, un numero che il Capitolo 7 definisce. Non dimostriamo questo qui. L'@exr:vdim-lang-weil dà una stima elementare, e mostra perché $X$ deve essere irriducibile su $k$ e non solo su $\mathbb{F}_q$.

::: pitfall pit:vdim-counting (Un campo non basta)
I punti su un solo campo finito dicono poco sulla dimensione. La curva $x^2 + y^2 = 0$ su $\mathbb{F}_3$ ha il punto $(0, 0)$ e nessun altro punto con coordinate in $\mathbb{F}_3$. Su $\mathbb{F}_9$, che contiene $i$ con $i^2 = -1$, ha $17$ punti.
:::

::: check chk:vdim-computing
1. Ogni ipersuperficie in $\mathbb{P}^n$ è un'intersezione completa? L'unione di un piano e di una retta che non ci sta dentro, in $\mathbb{P}^3$, è un'intersezione completa insiemistica?
2. Usa l'@alg:vdim-monomial a mano per $xy$, $yz$, $zw$ in $\mathbb{A}^4$.
3. Una varietà che soddisfa le ipotesi del teorema di Lang e Weil ha $q^{3m} + q^{2m}$ punti su $\mathbb{F}_{q^m}$ per ogni $m$. Qual è la sua dimensione?
:::
