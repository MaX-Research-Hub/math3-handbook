---
title: Trasformazioni affini
source: content/G2-classical-geometry/05-affine-geometry/03-afg-maps.md
source_hash: "c32be2f2"
translator: agent
reviewed_by: ""
---

Una [[linear-map|applicazione lineare]] conserva le somme di vettori, e una trasformazione affine conserva le combinazioni affini di punti. In questa sezione $\mathcal{A}$ e $\mathcal{B}$ sono spazi affini sugli spazi vettoriali $V$ e $V'$ sullo stesso campo $F$.

::: definition def:afg-affine-map (Trasformazione affine)
Un'applicazione $f \colon \mathcal{A} \to \mathcal{B}$ è una **trasformazione affine** se esiste un'applicazione lineare $L \colon V \to V'$ tale che
$$ f(P + v) = f(P) + L(v) $$
per ogni punto $P$ e ogni $v \in V$. L'applicazione $L$ è la [parte lineare]{.idx} di $f$.
:::

::: lean def:afg-affine-map
:::

La condizione dice $f(Q) - f(P) = L(Q - P)$. Le trasformazioni affini $F^n \to F^m$ sono le applicazioni $x \mapsto Mx + t$ con una matrice $M$ di formato $m \times n$ e $t = f(0)$, le matrici della @prop:affine-matrix in coordinate omogenee. Una traslazione $\tau_v(P) = P + v$ è affine con parte lineare $I$.

::: proposition prop:afg-map-combinations (Le trasformazioni affini conservano le combinazioni affini)
Un'applicazione $f \colon \mathcal{A} \to \mathcal{B}$ è affine esattamente quando
$$ f(\lambda_1 P_1 + \dots + \lambda_k P_k) = \lambda_1 f(P_1) + \dots + \lambda_k f(P_k) $$
per tutti i punti $P_i$ e tutti i pesi con $\lambda_1 + \dots + \lambda_k = 1$.
:::

::: proof
Sia $f$ affine. Con l'origine $P_1$, il punto $\sum_i \lambda_i P_i$ è $P_1 + \sum_i \lambda_i (P_i - P_1)$, e $f$ lo manda in $f(P_1) + \sum_i \lambda_i L(P_i - P_1) = f(P_1) + \sum_i \lambda_i \bigl(f(P_i) - f(P_1)\bigr)$, che è $\sum_i \lambda_i f(P_i)$.

Viceversa, $f$ conservi le combinazioni affini. Fissiamo un punto $O$ e poniamo $L(v) = f(O + v) - f(O)$. Il punto $O + tv$ è $(1 - t) O + t (O + v)$, quindi $f(O + tv) = (1 - t) f(O) + t f(O + v)$, e $L(tv) = t L(v)$. Il punto $O + u + v$ è $(O + u) + (O + v) - O$, con pesi $1$, $1$, $-1$, quindi $L(u + v) = L(u) + L(v)$. Quindi $L$ è lineare. Infine, $f(P + v) = f(O + (P - O) + v) = f(O) + L(P - O) + L(v) = f(P) + L(v)$.
:::

::: lean prop:afg-map-combinations
:::

Quindi una trasformazione affine manda una retta in una retta o in un punto, conserva i punti medi e le coordinate baricentriche, e manda $P + W$ in $f(P) + L(W)$, quindi conserva il parallelismo tra sottospazi.

::: theorem thm:afg-maps-basis (Trasformazioni affini e basi) {lean="none: this library has not stated it yet"}
Sia $P_0, \dots, P_n$ una base affine di $\mathcal{A}$, e siano $Q_0, \dots, Q_n$ punti di $\mathcal{B}$. Esiste esattamente una trasformazione affine $f$ tale che $f(P_i) = Q_i$ per ogni $i$. Manda il punto con coordinate baricentriche $(\lambda_0, \dots, \lambda_n)$ in $\lambda_0 Q_0 + \dots + \lambda_n Q_n$. Se $\mathcal{B}$ ha dimensione $n$, allora $f$ è una biiezione esattamente quando $Q_0, \dots, Q_n$ è una base affine di $\mathcal{B}$.
:::

::: proof
I vettori $P_i - P_0$ per $i \ge 1$ formano una base di $V$, quindi esiste esattamente un'applicazione lineare $L$ con $L(P_i - P_0) = Q_i - Q_0$, per A1. L'applicazione $f(P_0 + v) = Q_0 + L(v)$ è affine e manda $P_i$ in $Q_i$. Se $g$ è una seconda applicazione con questa proprietà, la @prop:afg-map-combinations dà $g(\sum_i \lambda_i P_i) = \sum_i \lambda_i Q_i$, e per il @thm:afg-barycentric-unique ogni punto ha questa forma, quindi $g = f$. Infine, $f$ è una biiezione esattamente quando lo è $L$, e $L$ è una biiezione esattamente quando i vettori $Q_i - Q_0$ formano una base.
:::

::: example ex:afg-map-triangle (Un triangolo in un triangolo)
Siano $P_0 = (0, 0)$, $P_1 = (1, 0)$, $P_2 = (0, 1)$ e $Q_0 = (1, 1)$, $Q_1 = (3, 2)$, $Q_2 = (2, 4)$. La parte lineare ha colonne $Q_1 - Q_0 = (2, 1)$ e $Q_2 - Q_0 = (1, 3)$, quindi
$$ f(x, y) = \begin{bmatrix} 2 & 1 \\ 1 & 3 \end{bmatrix} \begin{bmatrix} x \\ y \end{bmatrix} + \begin{bmatrix} 1 \\ 1 \end{bmatrix} . $$
Il punto $(1, 1) = -P_0 + P_1 + P_2$ va in $-Q_0 + Q_1 + Q_2 = (4, 5)$. La @fig:afg-map mostra $f$.
:::

::: figure fig:afg-map {fig=g2-afg-map}
La trasformazione affine dell'@ex:afg-map-triangle manda una griglia di quadrati in una griglia di parallelogrammi uguali. Rette, parallele e punti medi si conservano, ma lunghezze e angoli no.
:::

## Il gruppo affine

L'inversa di una biiezione affine conserva le combinazioni affini, quindi è affine.

::: definition def:afg-affine-group (Gruppo affine)
Il **gruppo affine** di $\mathcal{A}$ è il gruppo delle biiezioni affini $\mathcal{A} \to \mathcal{A}$. Per $\mathcal{A} = F^n$ è $\mathrm{AGL}_n(F)$. Scriviamoamo il suo elemento $x \mapsto Mx + t$ come $(M, t)$, con $M \in \mathrm{GL}_n(F)$ e $t \in F^n$.
:::

::: lean def:afg-affine-group
:::

La regola $M(Nx + s) + t = MNx + (Ms + t)$ dà il prodotto
$$ (M, t)(N, s) = (MN, \ Ms + t) . $$ {#eq:afg-agl-product}
Questo è il prodotto delle matrici a blocchi della @prop:affine-matrix.

::: proposition prop:afg-semidirect (Il gruppo affine è un prodotto semidiretto) {lean="none: this library has not stated it yet"}
Le traslazioni $T = \{ (I, t) \}$ formano un sottogruppo normale di $\mathrm{AGL}_n(F)$, isomorfo al gruppo additivo $F^n$. Le applicazioni $H = \{ (M, 0) \}$ che fissano $0$ formano un sottogruppo isomorfo a $\mathrm{GL}_n(F)$. Quindi
$$ \mathrm{AGL}_n(F) \cong F^n \rtimes \mathrm{GL}_n(F) , $$
dove $M \in \mathrm{GL}_n(F)$ agisce su $F^n$ tramite $t \mapsto Mt$.
:::

::: proof
Per l'@eq:afg-agl-product, l'applicazione $(M, t) \mapsto M$ è un omomorfismo su $\mathrm{GL}_n(F)$, e il suo nucleo è $T$, quindi $T$ è normale. Abbiamo $T \cap H = \{ (I, 0) \}$ e $(M, t) = (I, t)(M, 0)$, quindi $H$ è un complemento di $T$. Il coniugato $(M, 0)(I, t)(M, 0)^{-1} = (I, Mt)$ è la traslazione di $Mt$. Ora il @thm:sdp-internal-semidirect dà l'isomorfismo.
:::

Per $n = 1$ e $F = \mathbb{F}_p$ questo è il gruppo delle applicazioni $x \mapsto ax + b$ della @sec:sdp-semidirect.

## Rapporti tra segmenti paralleli

Lo scorrimento $(x, y) \mapsto (x + y, y)$ cambia lunghezze e angoli retti. Ciò che sopravvive è il rapporto tra due segmenti con la stessa direzione.

::: definition def:afg-ratio (Rapporto tra segmenti paralleli)
Siano $A \ne B$ e siano $C$, $D$ punti con $D - C = \lambda (B - A)$ per un $\lambda \in F$. Il numero $\lambda$ è il rapporto di $CD$ rispetto ad $AB$, un **rapporto tra segmenti paralleli**, e scriviamo $\lambda = \overline{CD} / \overline{AB}$.
:::

::: lean def:afg-ratio
:::

::: proposition prop:afg-ratio-kept (Le trasformazioni affini conservano i rapporti)
Sia $f$ una trasformazione affine con $f(A) \ne f(B)$. Se $\overline{CD} / \overline{AB} = \lambda$, allora $\overline{f(C) f(D)} / \overline{f(A) f(B)} = \lambda$.
:::

::: proof
Con la parte lineare $L$, $f(D) - f(C) = L(D - C) = \lambda L(B - A) = \lambda \bigl( f(B) - f(A) \bigr)$.
:::

::: lean prop:afg-ratio-kept
:::

::: check chk:afg-maps
1. Trova la trasformazione affine di $\mathbb{R}^2$ che fissa $(0, 0)$ e $(1, 0)$ e manda $(0, 1)$ in $(2, 1)$. È una biiezione?
2. Calcola $(M, t)(N, s)$ e $(N, s)(M, t)$ con $M = 2I$, $t = (1, 0)$, $N = I$, $s = (0, 1)$. Commutano?
3. I punti $A$, $B$, $C$ sono su una retta con $\overline{AC} / \overline{AB} = 3$. Quanto vale $\overline{BC} / \overline{AB}$?
:::
