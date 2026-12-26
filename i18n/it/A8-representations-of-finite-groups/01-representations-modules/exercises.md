---
title: Esercizi
source: content/A8-representations-of-finite-groups/01-representations-modules/exercises.md
source_hash: "f46e0b12"
translator: agent
reviewed_by: ""
---

::: exercise exr:rgal-cyclic-shift {level=1}
Il gruppo $C_4 = \langle g \rangle$ agisce su $\mathbb{C}^4$ tramite lo spostamento ciclico $ge_i = e_{i+1}$, con indici $0, 1, 2, 3$ letti modulo $4$.

1. Scrivi le matrici di $g$, $g^2$ e $g^3$, e le loro tracce.
2. Per $\lambda$ con $\lambda^4 = 1$, dimostra che $u_\lambda = \sum_i \lambda^{-i}e_i$ soddisfa $gu_\lambda = \lambda u_\lambda$.
3. Deduci che $\mathbb{C}^4$ è una somma diretta di quattro sottorappresentazioni di grado $1$.
:::

::: exercise exr:rgal-determinant {level=1}
Sia $\rho$ una rappresentazione di $G$. Dimostra che $g \mapsto \det\rho(g)$ è un carattere lineare. Trovalo per il piano del triangolo e per la rappresentazione di permutazione di $S_n$ su $k^n$.
:::

::: exercise exr:rgal-regular-c3 {level=1}
Scrivi le tre matrici della rappresentazione regolare di $C_3 = \{1, g, g^2\}$ nella base $1, g, g^2$. Dimostra che è equivalente alla rappresentazione di permutazione di $C_3$ su $\{1, 2, 3\}$ con $g \mapsto (1\ 2\ 3)$.
:::

::: exercise exr:rgal-q8-check {level=1}
Siano $I_i$, $J$ e $K$ le matrici di $i$, $j$ e $k$ nella @sec:rgal-examples.

1. Verifica che $I_i^2 = J^2 = K^2 = -I$, $I_iJ = K$ e $JI_i = -K$.
2. Dimostra che $\pm I, \pm I_i, \pm J, \pm K$ sono otto matrici distinte, e che l'applicazione da $Q_8$ è una rappresentazione fedele.
3. Dimostra che è irriducibile su $\mathbb{C}$.
:::

::: exercise exr:rgal-kernel-image {level=2}
Sia $f: V \to W$ un'applicazione equivariante e $U$ una sottorappresentazione di $V$.

1. Dimostra che $g(v + U) = \rho(g)v + U$ è una rappresentazione ben definita su $V/U$.
2. Dimostra che $f$ induce un'equivalenza $V/\ker f \cong \operatorname{im} f$.
3. Se $V$ e $W$ sono irriducibili, dimostra che $f$ è $0$ oppure un'equivalenza, senza usare il linguaggio dei moduli.
:::

::: exercise exr:rgal-dual-tensor-hom {level=2}
Siano $V$ e $W$ di gradi $n$ e $m$.

1. Dimostra che la traccia di $g$ su $\operatorname{Hom}(V, W)$ è $\operatorname{tr}\sigma(g) \cdot \operatorname{tr}\rho(g^{-1})$. Suggerimento: usa la base $E_{ij}$ delle matrici.
2. Trova l'elemento di $V^{*} \otimes V$ che $\Phi$ della @prop:rgal-dual-tensor-hom manda nell'applicazione identità, e dimostra che è invariante.
:::

::: exercise exr:rgal-linear-d4-q8 {level=2}
Usa la @prop:rgal-linear-abelianization per trovare tutti i caratteri lineari di $D_4$ e di $Q_8$ su $\mathbb{C}$. Dimostra che $D_4' = \{1, r^2\}$ e $Q_8' = \{\pm 1\}$, e che ogni gruppo ha quattro caratteri lineari.
:::

::: exercise exr:rgal-standard-s4 {level=2}
Dimostra che la rappresentazione standard $V_0$ di $S_4$ su $\mathbb{C}$ è irriducibile. Suggerimento: per $w \in V_0$ con $w_i \ne w_j$, calcola $w - (i\ j)w$. Il ragionamento funziona per $S_n$?
:::

::: exercise exr:rgal-tensor-square {level=2}
Sia $V$ una rappresentazione su un campo con $1 + 1 \ne 0$.

1. Dimostra che $V \otimes V = \mathrm{Sym} \oplus \mathrm{Alt}$ come rappresentazioni.
2. Dimostra che la traccia di $g$ su $\mathrm{Sym}$ è $\tfrac{1}{2}(\operatorname{tr}\rho(g)^2 + \operatorname{tr}\rho(g^2))$, e trova la traccia su $\mathrm{Alt}$.
3. Verifica le tracce della @sec:rgal-constructions per il piano del triangolo.
:::

::: exercise exr:rgal-lift-s4 {level=2}
Sia $N$ un sottogruppo normale di $G$.

1. Dimostra che il sollevamento è una biiezione dalle rappresentazioni di $G/N$ alle rappresentazioni di $G$ con $N$ nel nucleo, e che conserva l'irriducibilità.
2. Sia $V$ il sollevamento a $S_4$ del piano del triangolo tramite $S_4 \to S_3$. Trova la traccia di $V$ in $(1\ 2)$, $(1\ 2\ 3)$, $(1\ 2)(3\ 4)$ e $(1\ 2\ 3\ 4)$. $V$ è fedele?
:::

::: exercise exr:rgal-cube-diagonals {level=2 compute=true}
Scrivi un programma che costruisca le $24$ rotazioni del cubo a partire dal quarto di giro $(x, y, z) \mapsto (-y, x, z)$ e dal terzo di giro $(x, y, z) \mapsto (z, x, y)$. Per ogni rotazione scrivi la matrice di permutazione $4 \times 4$ della sua azione sulle diagonali $d_1, \dots, d_4$. Verifica con l'@alg:rgal-check-rep che queste matrici formano una rappresentazione, verifica che sono distinte, e conta quante volte compare ogni traccia.
:::

::: exercise exr:rgal-lean-inverse {level=2 lean=true}
Mathlib scrive `Representation k G V` per una rappresentazione, un omomorfismo di monoidi da `G` alle applicazioni lineari di `V`. Dimostra $\rho(g^{-1})\rho(g) = 1$ con `map_mul`, `inv_mul_cancel` e `map_one`.

```lean
import Mathlib

example {k G V : Type*} [CommRing k] [Group G] [AddCommGroup V] [Module k V]
    (ρ : Representation k G V) (g : G) : ρ g⁻¹ * ρ g = 1 := by
  sorry
```
:::

::: lean exr:rgal-lean-inverse
:::

::: exercise exr:rgal-abelian-closed {level=3}
Sia $k$ un campo algebricamente chiuso di qualsiasi caratteristica.

1. Dimostra per induzione su $\dim V$ che applicazioni lineari di uno spazio $V \ne 0$ di dimensione finita che commutano tra loro hanno un autovettore comune.
2. Deduci che ogni rappresentazione irriducibile di un gruppo abeliano finito su $k$ ha grado $1$.
3. Dimostra che $g \mapsto \begin{pmatrix} 0 & 1 \\ 1 & 1 \end{pmatrix}$ è una rappresentazione irriducibile di $C_3$ su $\mathbb{F}_2$ di grado $2$.
:::

::: exercise exr:rgal-p-group {level=3}
Sia $G$ un $p$-gruppo e $k$ un campo di caratteristica $p$. Sia $V \ne 0$ una rappresentazione di $G$ su $k$.

1. Sia $v \ne 0$ e sia $W$ il sottospazio generato su $\mathbb{F}_p$ dai vettori $gv$. Dimostra che $W$ è un insieme finito che $G$ permuta.
2. Usa la @prop:act-fixed-points-mod-p, per dimostrare che $V^G \ne 0$.
3. Deduci che l'unica rappresentazione irriducibile di $G$ su $k$ è quella banale.
:::

::: exercise exr:rgal-faithful-cyclic {level=3}
Dimostra che un gruppo abeliano finito con una rappresentazione irriducibile fedele su $\mathbb{C}$ è ciclico. Quali gruppi ciclici ne hanno una?
:::

::: exercise exr:rgal-klein-f2 {level=3}
Sia $C_2 \times C_2 = \langle a, b \rangle$ e considera le sue rappresentazioni di grado $2$ su $\mathbb{F}_2$.

1. Dimostra che gli elementi $t \ne I$ di $\mathrm{GL}_2(\mathbb{F}_2)$ con $t^2 = I$ sono le tre matrici $\begin{pmatrix} 1 & 1 \\ 0 & 1 \end{pmatrix}$, $\begin{pmatrix} 1 & 0 \\ 1 & 1 \end{pmatrix}$ e $\begin{pmatrix} 0 & 1 \\ 1 & 0 \end{pmatrix}$, e che nessuna coppia di loro commuta.
2. Deduci che ci sono $10$ omomorfismi $C_2 \times C_2 \to \mathrm{GL}_2(\mathbb{F}_2)$.
3. Dimostra che ciascuna delle $9$ non banali conserva esattamente una retta, che non ha un complemento invariante, e che si dividono in $3$ classi a meno di equivalenza.
:::

::: exercise exr:rgal-schur1905 {level=4 source=schur1905}
Schur enunciò il suo lemma per matrici. Siano $\rho$ e $\sigma$ rappresentazioni matriciali irriducibili di $G$ su $\mathbb{C}$, di gradi $m$ e $n$.

1. Sia $P$ una matrice $n \times m$ con $\sigma(g)P = P\rho(g)$ per ogni $g$. Dimostra che $P = 0$ oppure $m = n$ e $P$ è invertibile, e che $P = cI$ quando $\sigma = \rho$.
2. Per ogni matrice $X$ di tipo $n \times m$, dimostra che $P = \sum_g \sigma(g)X\rho(g^{-1})$ soddisfa la condizione del punto 1.
3. Deduci che $\sum_g \sigma(g)_{ij}\rho(g^{-1})_{kl} = 0$ per ogni $i, j, k, l$ quando $\rho$ e $\sigma$ non sono equivalenti, e che $\sum_g \rho(g)_{ij}\rho(g^{-1})_{kl} = \tfrac{|G|}{m}\delta_{il}\delta_{jk}$.
:::

::: exercise exr:rgal-q8-real {level=4 source=serre1977}
Il gruppo $Q_8$ agisce sui quaternioni $\mathbb{H} = \mathbb{R}^4$ per moltiplicazione a sinistra.

1. Dimostra che questa rappresentazione reale di grado $4$ è irriducibile su $\mathbb{R}$.
2. Dimostra che le applicazioni equivarianti $\mathbb{H} \to \mathbb{H}$ sono le moltiplicazioni a destra $x \mapsto xq$, così che esse formano un anello a divisione che non è $\mathbb{R}$.
3. Usa la @prop:artw-rq8, per elencare le rappresentazioni irriducibili di $Q_8$ su $\mathbb{R}$.
:::
