---
title: Il radicale di un anello artiniano
source: content/A6-modules/12-jacobson-radical/04-jrad-artinian.md
source_hash: "635fef82"
translator: agent
reviewed_by: ""
---

## Il radicale è nilpotente

::: theorem thm:jrad-artinian-nilpotent (Il radicale di un anello artiniano è nilpotente)
Sia $R$ un anello artiniano a sinistra e $J = J(R)$. Allora $J^k = 0$ per un certo $k$. Quindi $J$ è il più grande ideale sinistro nilpotente di $R$, e anche il più grande ideale nil.
:::

::: proof
La catena $J \supseteq J^2 \supseteq J^3 \supseteq \cdots$ di ideali sinistri si arresta, quindi esiste un $k$ tale che $J^k = J^{k+1} = \cdots$. Sia $I = J^k$, così che $I^2 = I$, e supponiamo $I \neq 0$. L'insieme degli ideali sinistri $L$ con $IL \neq 0$ contiene $R$, quindi ha un elemento minimale $L$ (@def:flen-artinian-module). Poiché $IL \neq 0$, esiste $a \in L$ con $Ia \neq 0$. Ora $Ia$ è un ideale sinistro contenuto in $L$, e $I(Ia) = I^2 a = Ia \neq 0$. Per minimalità $Ia = L$, quindi $a = xa$ per un certo $x \in I \subseteq J$. Allora $(1 - x)a = 0$, e $1 - x$ è un elemento invertibile per il @thm:jrad-characterizations, quindi $a = 0$. Questo contraddice $Ia \neq 0$. Dunque $J^k = 0$.

Un ideale sinistro nilpotente è nil, e un ideale nil è contenuto in $J$ per la @prop:jrad-nil-in-radical. Poiché $J$ è nilpotente, è il più grande ideale di entrambi i tipi.
:::

::: lean thm:jrad-artinian-nilpotent
:::

Ogni modulo semplice è annullato da $J$, quindi gli $R$-moduli semplici sono gli $R/J$-moduli semplici. Il teorema successivo mostra che $R/J$ è semisemplice, e quindi il Capitolo 11 li elenca.

## Il quoziente è semisemplice

::: theorem thm:jrad-semisimple-quotient (Il quoziente per il radicale)
Sia $R$ un anello artiniano a sinistra e $J = J(R)$.

1. $R/J$ è un anello semisemplice.
2. $R$ è semisemplice esattamente quando $J = 0$.
:::

::: proof
1. L'anello $R/J$ è artiniano a sinistra, come quoziente di $R$ (@prop:flen-extension). Sia $L/J$ un ideale sinistro nilpotente di $R/J$, con $L^m \subseteq J$. Poiché $J^k = 0$ per il @thm:jrad-artinian-nilpotent, $L^{mk} \subseteq J^k = 0$, quindi $L$ è nilpotente e $L \subseteq J$. Dunque $L/J = 0$, e $R/J$ è semisemplice per il @thm:artw-no-nilpotent.

2. Se $J = 0$, allora $R \cong R/J$ è semisemplice per il punto 1. Se $R$ è semisemplice, allora $J$ è un ideale sinistro nilpotente per il @thm:jrad-artinian-nilpotent, quindi $J = 0$ per il @thm:artw-no-nilpotent.
:::

::: lean thm:jrad-semisimple-quotient
:::

Quindi un anello è semisemplice esattamente quando è artiniano a sinistra con $J(R) = 0$, poiché un anello semisemplice ha lunghezza finita (@cor:ssm-ring-finite). Entrambe le condizioni sono necessarie: $\mathbb{Z}$ ha $J = 0$ e non è artiniano, e $T_2(k)$ è artiniano con $J \neq 0$.

Per il @thm:artw-artin-wedderburn, $R/J \cong M_{n_1}(D_1) \times \dots \times M_{n_r}(D_r)$, e $R$ ha esattamente $r$ moduli semplici a meno di isomorfismo. Tre esempi:

- $T_n(k)/J \cong k^n$, quindi $T_n(k)$ ha $n$ moduli semplici $S_1, \dots, S_n$. Ciascuno è $k$, su cui $a$ agisce come suo elemento diagonale $a_{ii}$.
- $\mathbb{F}_p[C_p]/J \cong \mathbb{F}_p$, quindi l'unico modulo semplice è $\mathbb{F}_p$ con $g$ che agisce come $1$.
- $\mathbb{F}_2[C_6]/J \cong \mathbb{F}_2[t]/(t^3 - 1) \cong \mathbb{F}_2 \times \mathbb{F}_4$, poiché $t^3 - 1 = (t - 1)(t^2 + t + 1)$. Quindi ci sono due moduli semplici, di dimensioni $1$ e $2$.

## Algebre di dimensione finita

Sia $A$ un'algebra di dimensione finita su un campo $k$. Allora $A$ è artiniana a sinistra, poiché un ideale sinistro è un sottospazio.

::: proposition prop:jrad-finite-dimensional (Il radicale di un'algebra) {lean="none: the trace test in characteristic 0 needs the traces of powers of nilpotent left multiplications, a long argument that is not in Lean yet"}
Sia $A$ un'algebra di dimensione finita su un campo $k$.

1. $x \in J(A)$ esattamente quando $ax$ è nilpotente per ogni $a \in A$.
2. Se $\operatorname{char} k = 0$, allora $x \in J(A)$ esattamente quando $\operatorname{tr}(L_{ax}) = 0$ per ogni $a \in A$, dove $L_y : A \to A$ è l'applicazione $z \mapsto yz$.
:::

::: proof
1. Se $x \in J(A)$, allora $ax \in J(A)$ è nilpotente per il @thm:jrad-artinian-nilpotent. Viceversa, se ogni $ax$ è nilpotente, allora $Ax$ è un ideale nil. È contenuto in $J(A)$ per la @prop:jrad-nil-in-radical, e $x = 1 \cdot x \in J(A)$.

2. Se $x \in J(A)$, allora $ax$ è nilpotente, quindi $L_{ax}$ è nilpotente e ha traccia $0$. Viceversa, sia $I$ l'insieme degli $x$ con $\operatorname{tr}(L_{ax}) = 0$ per ogni $a$. È un sottospazio, e un ideale sinistro, poiché $\operatorname{tr}(L_{a(bx)}) = \operatorname{tr}(L_{(ab)x}) = 0$. Sia $y \in I$. Poiché $L_{y^j} = L_y^j$, ponendo $a = y^{j-1}$ si ottiene $\operatorname{tr}(L_y^j) = 0$ per ogni $j \geq 1$. Siano $\mu_1, \dots, \mu_s$ gli autovalori distinti non nulli di $L_y$ in una chiusura algebrica, con molteplicità $c_1, \dots, c_s$. Allora $\sum_i c_i \mu_i^j = 0$ per $j = 1, \dots, s$. La matrice $(\mu_i^j)$ è una matrice di Vandermonde moltiplicata per la diagonale dei $\mu_i$, quindi è invertibile, e ogni $c_i = 0$ in $k$. In caratteristica $0$ questo impone $s = 0$. Dunque $L_y$ è nilpotente, e $y^N = L_y^N(1) = 0$ per $N$ sufficientemente grande, quindi $y$ è nilpotente. Così $I$ è nil, e $I \subseteq J(A)$ per la @prop:jrad-nil-in-radical.
:::

Il punto 2 non vale in caratteristica $p$. In $\mathbb{F}_2[C_2]$ l'applicazione $L_1$ è l'identità di un piano, con traccia $2 = 0$, e $L_g$ scambia la base $1, g$, con traccia $0$. Quindi tutte le tracce si annullano, mentre $J = \mathbb{F}_2(1 + g)$ è una retta.

::: algorithm alg:jrad-radical (Il radicale di un'algebra piccola) {lean="none: the proof that the method is correct rests on the trace test for the radical, which is not in Lean yet"}
Ingressi: un'algebra $A$ su $\mathbb{Q}$ o su un campo piccolo $\mathbb{F}_p$, data con le sue costanti di struttura $e_i e_j = \sum_l c_{ijl} e_l$. Uscita: una base di $J(A)$.

1. su $\mathbb{Q}$: forma la matrice $T_{ij} = \operatorname{tr}(L_{e_i e_j})$ e restituisci una base del nucleo $\{ x : Tx = 0 \}$
2. su $\mathbb{F}_p$: elenca gli elementi $x$ di $A$ che sono nilpotenti; conserva quelli con $ax$ nilpotente per ogni $a \in A$, oppure tutti quando $A$ è commutativa; restituisci una base dell'insieme conservato
3. verifica che il risultato sia un sottospazio, un ideale bilatero e nilpotente
:::

Poiché $\operatorname{tr}(L_{ax})$ è lineare in $a$ e in $x$, il passo 1 richiede solo $a = e_i$, e $\operatorname{tr}(L_{e_i x}) = \sum_j T_{ij} x_j$. La funzione `RadicalQ` in `examples/A6/radical` esegue il passo 1:

```go file=examples/A6/radical/radical.go region=trace
// T[i][j] = tr(L_{e_i e_j}), the sum over k of the e_k-coefficient
// of (e_i e_j) e_k.
t := make([][]*big.Rat, a.N)
for i := range a.N {
    t[i] = zeroRat(a.N)
    for j := range a.N {
        for k := range a.N {
            prod := a.Mul(a.Table[i][j], unitRat(a.N, k))
            t[i][j].Add(t[i][j], prod[k])
        }
    }
}
basis := kernelQ(t) // the x with T x = 0
```

La funzione `RadicalFp` esegue il passo 2 su $\mathbb{F}_p$, con una ricerca su tutti i $p^{\dim A}$ elementi. In dimensione $N$ un elemento $y$ è nilpotente esattamente quando $y^{N+1} = 0$.

```go file=examples/A6/radical/radical.go region=search
all := a.Elements()
comm := a.Commutative()
var rad [][]int
for _, x := range all {
    if !a.IsNilpotent(x) {
        continue // each element of J(A) is nilpotent
    }
    in := true
    if !comm { // else r x is nilpotent with x
        for _, r := range all {
            if !a.IsNilpotent(a.Mul(r, x)) {
                in = false
                break
            }
        }
    }
    if in {
        rad = append(rad, x)
    }
}
```

Per $T_4(\mathbb{Q})$ il programma trova $\dim J = 6$. Per il gruppo simmetrico $S_3$ trova $\dim J(\mathbb{F}_3[S_3]) = 4$, e $J(\mathbb{F}_2[S_3])$ di dimensione $1$, generato dalla somma degli elementi del gruppo. Quindi il quoziente semisemplice $\mathbb{F}_2[S_3]/J$ ha dimensione $5$, e $\mathbb{F}_3[S_3]/J$ ha dimensione $2$.

::: check chk:jrad-artinian
1. Trova il più piccolo $k$ con $J^k = 0$ per $R = \mathbb{Z}/72$, e i moduli semplici di $R$.
2. Calcola $\operatorname{tr}(L_1)$, $\operatorname{tr}(L_g)$ e $\operatorname{tr}(L_{g^2})$ in $\mathbb{F}_3[C_3]$. Il punto 2 della @prop:jrad-finite-dimensional vale lì?
:::
