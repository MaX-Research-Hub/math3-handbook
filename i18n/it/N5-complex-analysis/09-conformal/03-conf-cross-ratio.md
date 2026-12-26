---
title: Il birapporto
source: content/N5-complex-analysis/09-conformal/03-conf-cross-ratio.md
source_hash: "bc5c8c0d"
translator: agent
reviewed_by: ""
---

Una trasformazione di Möbius ha quattro coefficienti complessi, e sono determinati a meno di un fattore comune. Ha quindi tre parametri complessi liberi, e possiamo aspettarci che sia determinata dalle immagini di tre punti. Questa sezione lo dimostra, e la dimostrazione porta a un numero che le trasformazioni di Möbius non cambiano.

## Tre punti

Siano $z_1, z_2, z_3 \in \hat{\mathbb{C}}$ distinti. L'applicazione
$$ S(z) = \frac{(z - z_1)(z_2 - z_3)}{(z - z_3)(z_2 - z_1)} $$ {#eq:conf-to-zero-one-inf}
è una trasformazione di Möbius con $S(z_1) = 0$, $S(z_2) = 1$ e $S(z_3) = \infty$. Il suo determinante è $(z_2 - z_3)(z_2 - z_1)(z_1 - z_3) \ne 0$. Se uno dei punti è $\infty$, si omettono i due fattori che lo contengono: per $z_3 = \infty$ l'applicazione è $S(z) = \frac{z - z_1}{z_2 - z_1}$, e per $z_1 = \infty$ è $S(z) = \frac{z_2 - z_3}{z - z_3}$.

::: proposition prop:conf-three-points (Tre punti determinano una trasformazione di Möbius) {lean="none: needs a matrix for each triple of points of the extended plane with several cases for infinity; the proof is long"}
Siano $z_1, z_2, z_3$ punti distinti di $\hat{\mathbb{C}}$, e siano $w_1, w_2, w_3$ punti distinti di $\hat{\mathbb{C}}$. Esiste esattamente una trasformazione di Möbius $T$ tale che $T(z_j) = w_j$ per $j = 1, 2, 3$.
:::

::: proof
Sia $S$ l'applicazione @eq:conf-to-zero-one-inf per $z_1, z_2, z_3$, e $R$ la stessa applicazione per $w_1, w_2, w_3$. Allora $T = R^{-1} \circ S$ manda $z_j$ in $w_j$. Per l'unicità, sia $T$ una trasformazione di Möbius che fissa $0$, $1$ e $\infty$. Poiché $T(\infty) = \infty$, si ha $c = 0$. Poiché $T(0) = 0$, si ha $b = 0$. Allora $T(z) = \frac{a}{d} z$, e $T(1) = 1$ dà $a = d$, quindi $T$ è l'identità. Se $T_1$ e $T_2$ mandano entrambe $z_j$ in $w_j$, allora $R \circ T_2^{-1} \circ T_1 \circ S^{-1}$ fissa $0$, $1$ e $\infty$, quindi $T_1 = T_2$.
:::

La dimostrazione è un algoritmo. Con le matrici del @thm:conf-mobius-group, richiede un'inversione e un prodotto di matrici $2 \times 2$.

::: algorithm alg:conf-three-points (La trasformazione di Möbius per tre coppie di punti)
1. dati $z_1, z_2, z_3$ distinti e $w_1, w_2, w_3$ distinti in $\hat{\mathbb{C}}$
2. poni $S$ uguale alla matrice dell'@eq:conf-to-zero-one-inf per $z_1, z_2, z_3$, omettendo i fattori che contengono $\infty$
3. poni $R$ uguale alla stessa matrice per $w_1, w_2, w_3$
4. restituisci la matrice $R^{-1} S$
:::

In Go i tre passi sono tre righe. Il programma verifica inoltre il risultato con il birapporto e con l'immagine di una circonferenza.

```go file=examples/N5/mobius/mobius.go region=three
s := ToZeroOneInf(z1, z2, z3)
t := ToZeroOneInf(w1, w2, w3)
return t.Inverse().Compose(s)
```

## Il birapporto

::: definition def:conf-cross-ratio (Birapporto)
Siano $z_1, z_2, z_3 \in \hat{\mathbb{C}}$ distinti, e sia $z \in \hat{\mathbb{C}}$. Il **birapporto** $(z, z_1, z_2, z_3)$ è $S(z)$, dove $S$ è la trasformazione di Möbius @eq:conf-to-zero-one-inf che manda $z_1, z_2, z_3$ in $0, 1, \infty$. Per $z, z_1, z_2, z_3 \in \mathbb{C}$,
$$ (z, z_1, z_2, z_3) = \frac{z - z_1}{z - z_3} : \frac{z_2 - z_1}{z_2 - z_3} . $$ {#eq:conf-cross-ratio}
:::

::: lean def:conf-cross-ratio
:::

I testi ordinano i quattro punti in modi diversi. Il valore della @def:conf-cross-ratio è l'immagine di $z$ tramite l'applicazione che manda $z_1, z_2, z_3$ in $0, 1, \infty$, e ogni altro ordine dà uno dei sei valori legati a questo.

::: theorem thm:conf-cross-ratio (Invarianza del birapporto)
Siano $z_1, z_2, z_3 \in \hat{\mathbb{C}}$ distinti, e sia $z \in \hat{\mathbb{C}}$.

1. Per ogni trasformazione di Möbius $T$, $(T z, T z_1, T z_2, T z_3) = (z, z_1, z_2, z_3)$.
2. Il punto $z$ appartiene alla circonferenza di $\hat{\mathbb{C}}$ per $z_1, z_2, z_3$ esattamente quando $(z, z_1, z_2, z_3)$ è reale o $\infty$.
:::

::: proof
1. Sia $S$ l'applicazione che manda $z_1, z_2, z_3$ in $0, 1, \infty$. Allora $S \circ T^{-1}$ manda $T z_1, T z_2, T z_3$ in $0, 1, \infty$, quindi è l'applicazione che definisce il birapporto dei punti $T z_j$, per l'unicità della @prop:conf-three-points. Il suo valore in $T z$ è $S(z)$.
2. Tre punti distinti appartengono a una sola circonferenza di $\hat{\mathbb{C}}$, e $S$ manda questa circonferenza $C$ su una circonferenza per $0$, $1$ e $\infty$ (@thm:conf-circles). Tale circonferenza è $\mathbb{R} \cup \{\infty\}$. Poiché $S$ è una biiezione, $z \in C$ esattamente quando $S(z) \in \mathbb{R} \cup \{\infty\}$.
:::

::: lean thm:conf-cross-ratio
:::

## Punti simmetrici

La riflessione rispetto all'asse reale manda $z$ in $\bar z$, e fissa l'asse reale. Il birapporto trasporta questa riflessione a ogni circonferenza di $\hat{\mathbb{C}}$.

::: definition def:conf-symmetric-points (Punti simmetrici)
Sia $C$ una circonferenza di $\hat{\mathbb{C}}$ per i punti distinti $z_1, z_2, z_3$. Due punti $z, z^*$ sono **simmetrici rispetto a** $C$ se
$$ (z^*, z_1, z_2, z_3) = \overline{(z, z_1, z_2, z_3)} . $$ {#eq:conf-symmetric}
:::

::: lean def:conf-symmetric-points
:::

Per $C = \mathbb{R} \cup \{\infty\}$ prendi $z_1, z_2, z_3 = 0, 1, \infty$. Il birapporto è allora l'identità e $z^* = \bar z$. In generale $S$ manda $C$ in $\mathbb{R} \cup \{\infty\}$, e $z, z^*$ sono simmetrici esattamente quando $S(z^*) = \overline{S(z)}$. La definizione non dipende dalla scelta dei tre punti, poiché un'altra scelta cambia $S$ di una trasformazione di Möbius che fissa $\mathbb{R} \cup \{\infty\}$, e una trasformazione di questo tipo ha matrice reale per la @prop:conf-three-points. Per una circonferenza di centro $c$ e raggio $R$, il punto simmetrico è
$$ z^* = c + \frac{R^2}{\overline{z - c}} , \qquad c^* = \infty . $$ {#eq:conf-symmetric-circle}
Quindi $z^*$ sta sulla semiretta da $c$ per $z$, alla distanza $|z^* - c| = R^2/|z - c|$. Questa è l'inversione rispetto alla circonferenza della geometria elementare. Per dimostrare l'@eq:conf-symmetric-circle, osserva che $\bar z_j = \bar c + \frac{R^2}{z_j - c} = V(z_j)$ per i punti di $C$, dove $V$ è la trasformazione di Möbius $V(w) = \bar c + \frac{R^2}{w - c}$. Per il @thm:conf-cross-ratio,
$$ \overline{(z, z_1, z_2, z_3)} = (\bar z, V z_1, V z_2, V z_3) = (V^{-1} \bar z, z_1, z_2, z_3) , $$
quindi $z^* = V^{-1}(\bar z)$, cioè $\bar c + \frac{R^2}{z^* - c} = \bar z$. Questa è l'@eq:conf-symmetric-circle.

::: theorem thm:conf-symmetry (Principio di simmetria)
Sia $T$ una trasformazione di Möbius, e siano $z$ e $z^*$ simmetrici rispetto a una circonferenza $C$ di $\hat{\mathbb{C}}$. Allora $T z$ e $T z^*$ sono simmetrici rispetto alla circonferenza $T(C)$.
:::

::: proof
La circonferenza $T(C)$ passa per $T z_1, T z_2, T z_3$. Per il @thm:conf-cross-ratio, $(T z^*, T z_1, T z_2, T z_3) = (z^*, z_1, z_2, z_3)$, che è il coniugato di $(z, z_1, z_2, z_3) = (T z, T z_1, T z_2, T z_3)$.
:::

::: lean thm:conf-symmetry
:::

I punti simmetrici hanno una caratterizzazione che non usa il birapporto. Due punti $z \ne z^*$ fuori da $C$ sono simmetrici rispetto a $C$ esattamente quando ogni circonferenza per $z$ e $z^*$ interseca $C$ ad angolo retto (@exr:conf-symmetry-orthogonal). La @fig:conf-symmetric mostra alcune di queste circonferenze per la circonferenza unitaria.

::: figure fig:conf-symmetric {fig=n5-conf-symmetric width=0.48}
La circonferenza unitaria, il punto $z = 0.5 + 0.25i$ e il suo punto simmetrico $z^* = z/|z|^2 = 1.6 + 0.8i$. Tre circonferenze per $z$ e $z^*$ e la retta per entrambi intersecano la circonferenza unitaria ad angolo retto. Una circonferenza di centro $m$ e raggio $\rho$ interseca la circonferenza unitaria ad angolo retto esattamente quando $|m|^2 = 1 + \rho^2$.
:::

Il principio di simmetria permette di trovare in fretta le trasformazioni di Möbius. Sia data un'applicazione del semipiano superiore sul disco unitario che manda $a$ in $0$. Manda allora $\bar a$, il punto simmetrico di $a$ rispetto all'asse reale, in $\infty$, il punto simmetrico di $0$ rispetto alla circonferenza unitaria. Quindi è $T(z) = k \frac{z - a}{z - \bar a}$, e $|T(0)| = 1$ dà $|k| = 1$.

::: check chk:conf-cross-ratio
1. Trova la trasformazione di Möbius che manda $1, 0, -1$ in $0, i, \infty$.
2. Calcola $(i, 1, -1, -i)$, e stabilisci se i quattro punti appartengono a una circonferenza.
3. Trova il punto simmetrico di $3$ rispetto alla circonferenza $|z - 1| = 1$.
:::
