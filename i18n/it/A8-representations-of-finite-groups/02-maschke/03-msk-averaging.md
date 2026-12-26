---
title: L'operatore di media
source: content/A8-representations-of-finite-groups/02-maschke/03-msk-averaging.md
source_hash: "8d22de62"
translator: agent
reviewed_by: ""
---

La dimostrazione del teorema di Maschke fa la media di un'applicazione lineare su $G$. La media più semplice è la media degli elementi del gruppo stessi, un elemento di $k[G]$.

::: definition def:msk-averaging (Elemento di media e operatore di media)
Supponiamo che $\operatorname{char} k$ non divida $|G|$. L'**elemento di media** di $k[G]$ è
$$ e = \frac{1}{|G|} \sum_{g \in G} g . $$
Su una rappresentazione $V$ agisce tramite l'**operatore di media** $\rho(e) = \frac{1}{|G|}\sum_g \rho(g)$, chiamato anche operatore di Reynolds.
:::

::: lean def:msk-averaging
:::

L'elemento $e$ è $N/|G|$, dove $N$ è come nella @prop:msk-converse. Ha tre proprietà.

1. $he = e = eh$ per ogni $h \in G$, poiché $hg$ e $gh$ percorrono $G$ quando $g$ lo percorre. Quindi $e$ commuta con ogni elemento di $k[G]$ ed è centrale.
2. $e^2 = e$, quindi $e$ è idempotente (@def:rng-idempotent): $e^2 = \frac{1}{|G|}\sum_h he = \frac{1}{|G|} \cdot |G|e = e$.
3. $\rho(e)$ è una proiezione di $V$ sui vettori invarianti $V^G$ (@def:rgal-invariants), ed è un'applicazione equivariante. Infatti $\rho(h)\rho(e)v = \rho(he)v = \rho(e)v$, quindi $\rho(e)$ manda $V$ in $V^G$. Per $v \in V^G$, ogni termine $\rho(g)v$ è $v$, quindi $\rho(e)v = v$. Inoltre $\rho(e)$ commuta con ogni $\rho(h)$ poiché $e$ è centrale.

Quindi $V = V^G \oplus \ker\rho(e)$, ed entrambe le parti sono sottorappresentazioni. Questo è il teorema di Maschke per la sottorappresentazione $V^G$, con $\bar{\pi} = \rho(e)$.

::: example ex:msk-permutation-average (Somme sulle orbite)
Supponiamo che $G$ agisca su un insieme finito $X$, e sia $V = k^X$ la rappresentazione di permutazione. Per $x \in X$ con orbita $Gx$ e stabilizzatore $G_x$, ogni $y \in Gx$ è $gx$ per esattamente $|G_x|$ elementi $g$. Quindi
$$ \rho(e)e_x = \frac{1}{|G|}\sum_{g} e_{gx} = \frac{|G_x|}{|G|}\sum_{y \in Gx} e_y = \frac{1}{|Gx|}\sum_{y \in Gx} e_y . $$
Le somme sulle orbite $\sum_{y \in O} e_y$, una per ogni orbita $O$, hanno supporti disgiunti, quindi sono linearmente indipendenti, e generano l'immagine di $\rho(e)$. Così $\dim V^G$ è il numero delle orbite.
:::

## Contare gli invarianti con le tracce

La traccia di una proiezione è il suo rango. Prendendo la traccia di $\rho(e)$ si ottiene una formula per $\dim V^G$ in termini dei numeri $\operatorname{tr}\rho(g)$.

::: proposition prop:msk-invariants-dim (Dimensione degli invarianti)
Sia $k$ di caratteristica $0$, e sia $V$ una rappresentazione di $G$ su $k$. Allora
$$ \dim V^G = \frac{1}{|G|}\sum_{g \in G} \operatorname{tr}\rho(g) . $$ {#eq:msk-invariants-dim}
:::

::: proof
Per la terza proprietà, $\rho(e)$ è una proiezione con immagine $V^G$. In una base formata da una base di $V^G$ seguita da una base di $\ker\rho(e)$, la sua matrice è diagonale con $\dim V^G$ elementi $1$ seguiti da zeri. Quindi $\operatorname{tr}\rho(e) = \dim V^G$, come elemento di $k$. La traccia è lineare, quindi $\operatorname{tr}\rho(e) = \frac{1}{|G|}\sum_g \operatorname{tr}\rho(g)$. In caratteristica $0$ l'intero $\dim V^G$ è determinato dalla sua immagine in $k$.
:::

::: lean prop:msk-invariants-dim
:::

In caratteristica $p \nmid |G|$ la stessa dimostrazione dà la formula come equazione in $k$, quindi dà $\dim V^G$ solo modulo $p$. La funzione $g \mapsto \operatorname{tr}\rho(g)$ è il carattere di $\rho$, ed è la sua prima apparizione nel libro. Il Capitolo 3 mostra che esso determina $V$ a meno di equivalenza su $\mathbb{C}$.

Per una rappresentazione di permutazione, $\operatorname{tr}\rho(g)$ è il numero $|X^g|$ di punti fissati da $g$, e $\dim V^G$ è il numero delle orbite per l'@ex:msk-permutation-average. Quindi l'@eq:msk-invariants-dim diventa
$$ |X/G| = \frac{1}{|G|}\sum_{g \in G} |X^g| , $$
che è il lemma di Burnside, il @thm:act-burnside.

::: example ex:msk-count-invariants (Invarianti del triangolo)
Il piano $V$ del triangolo ha le tracce $2, -1, -1, 0, 0, 0$ in $1, r, r^2, s_1, s_2, s_3$. La traccia di un prodotto di Kronecker è il prodotto delle tracce, quindi $V \otimes V$ ha le tracce $4, 1, 1, 0, 0, 0$, e $V \otimes V \otimes V$ ha $8, -1, -1, 0, 0, 0$. Per l'@eq:msk-invariants-dim,
$$ \dim V^G = \frac{2 - 1 - 1}{6} = 0, \qquad \dim(V \otimes V)^G = \frac{4 + 1 + 1}{6} = 1, \qquad \dim(V^{\otimes 3})^G = \frac{8 - 1 - 1}{6} = 1 . $$
L'invariante in $V \otimes V$ deriva dal prodotto scalare del piano, che ogni simmetria conserva.
:::

Lo stesso conteggio funziona per le applicazioni equivarianti. Per il @thm:rgal-hom-invariants, $\operatorname{Hom}_G(V, W) = \operatorname{Hom}(V, W)^G$, e per l'@exr:rgal-dual-tensor-hom la traccia di $g$ su $\operatorname{Hom}(V, W)$ è $\operatorname{tr}\sigma(g) \operatorname{tr}\rho(g^{-1})$. Quindi in caratteristica $0$,
$$ \dim\operatorname{Hom}_G(V, W) = \frac{1}{|G|}\sum_{g \in G} \operatorname{tr}\sigma(g)\operatorname{tr}\rho(g^{-1}) . $$ {#eq:msk-hom-dim}
Per il piano del triangolo, $\dim\operatorname{End}_G(V) = (4 + 1 + 1)/6 = 1$, come prevede il lemma di Schur per una rappresentazione irriducibile su $\mathbb{C}$.

## Calcolare gli invarianti

::: algorithm alg:msk-average (L'operatore di media)
Ingressi: le matrici $\rho(g)$ per ogni $g \in G$, su $\mathbb{Q}$ o su $\mathbb{F}_p$ con $p \nmid |G|$. Output: la matrice di $\rho(e)$.

1. Somma le matrici $\rho(g)$.
2. Moltiplica la somma per $1/|G|$.
3. Restituisci il risultato. Le sue colonne generano $V^G$, e `Rank` dà poi $\dim V^G$ riducendo per righe.
:::

L'output è corretto grazie alle tre proprietà di $e$. Il costo è $|G|n^2$ addizioni e una riduzione per righe.

```go file=examples/A8/maschke/maschke.go region=average
e := zeros(n, n)
for _, M := range mats {
    for i := 0; i < n; i++ {
        for j := 0; j < n; j++ {
            e[i][j].Add(e[i][j], big.NewRat(int64(M[i][j]), 1))
        }
    }
}
for i := range e {
    for j := range e[i] {
        e[i][j] = norm(e[i][j].Mul(e[i][j], c), p)
    }
}
```

I test costruiscono le matrici di $V$, $V \otimes V$ e $V^{\otimes 3}$ per il piano del triangolo con prodotti di Kronecker e trovano i ranghi $0, 1, 1$. Su $\mathbb{F}_5$ e $\mathbb{F}_7$ la matrice di media del piano ha rango $0$ anch'essa. Per i $6$ spigoli del tetraedro il rango è $1$. I test fanno la media anche delle matrici $g \mapsto \rho(g) \otimes \rho(g^{-1})^{\mathsf{T}}$ su $\operatorname{Hom}(V, V)$ per gli spigoli, e trovano $\dim\operatorname{End}_G(V) = 3$, come spiega la @sec:msk-isotypic.

::: check chk:msk-averaging
1. Trova $\rho(e)$ per la rappresentazione segno di $S_3$, con $\operatorname{char} k = 0$.
2. Il gruppo $S_4$ agisce sulle $12$ coppie $(i, P)$, dove $i \in \{1, 2, 3, 4\}$ e $P$ è uno dei $3$ modi di dividere $\{1, 2, 3, 4\}$ in due coppie. In $1$, $(1\ 2)$, $(1\ 2)(3\ 4)$, $(1\ 2\ 3)$ e $(1\ 2\ 3\ 4)$ i numeri di coppie fissate sono $12$, $2$, $0$, $0$ e $0$. Quante orbite ci sono?
3. Perché $\rho(e) = 0$ per ogni rappresentazione irriducibile non banale su $\mathbb{C}$?
:::
