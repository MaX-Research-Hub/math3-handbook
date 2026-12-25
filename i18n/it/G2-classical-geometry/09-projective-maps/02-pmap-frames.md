---
title: Riferimenti proiettivi e il teorema fondamentale
source: content/G2-classical-geometry/09-projective-maps/02-pmap-frames.md
source_hash: "5e76a91c"
translator: agent
reviewed_by: ""
---

Un'applicazione lineare di $F^{n+1}$ è determinata dalle immagini di $n + 1$ vettori di base. Una trasformazione proiettiva vede solo i punti $[v_i]$, non i vettori, quindi ha bisogno di un punto in più.

::: definition def:pmap-frame (Riferimento proiettivo)
Un **riferimento proiettivo** di $\mathbf{P}^n(F)$ è una lista di $n + 2$ punti tali che $n + 1$ qualsiasi di essi siano dati da vettori linearmente indipendenti. In $\mathbf{P}^2(F)$ un riferimento è una lista di quattro punti, a tre a tre non allineati. Il riferimento standard è $[e_1], \dots, [e_{n+1}], [e_1 + \dots + e_{n+1}]$.
:::

::: lean def:pmap-frame
:::

::: theorem thm:pmap-frame (I riferimenti determinano le trasformazioni proiettive) {lean="none: the proof is long and is left to a later pass"}
Siano $P_1, \dots, P_{n+2}$ e $Q_1, \dots, Q_{n+2}$ due riferimenti proiettivi di $\mathbf{P}^n(F)$. Esiste esattamente una trasformazione proiettiva $f$ tale che $f(P_i) = Q_i$ per ogni $i$.
:::

::: proof
Scegliamo i vettori $v_i$ con $P_i = [v_i]$. I vettori $v_1, \dots, v_{n+1}$ formano una base, quindi $v_{n+2} = a_1 v_1 + \dots + a_{n+1} v_{n+1}$. Ciascun $a_i$ è non nullo: se fosse $a_j = 0$, allora $v_{n+2}$ e i $v_i$ con $i \ne j, n + 2$ sarebbero $n + 1$ vettori dipendenti del riferimento. Sostituiamo $v_i$ con $a_i v_i$. Questo non cambia i punti, e ora
$$v_{n+2} = v_1 + \dots + v_{n+1}.$$
Allo stesso modo scegliamo i $w_i$ con $Q_i = [w_i]$ e $w_{n+2} = w_1 + \dots + w_{n+1}$. Sia $A$ l'applicazione lineare tale che $Av_i = w_i$ per $i \le n + 1$. Allora $Av_{n+2} = w_{n+2}$, quindi $f_A$ manda ogni $P_i$ in $Q_i$.

Sia $f_B$ un'altra applicazione di questo tipo. Allora $Bv_i = c_i w_i$ per $i \le n + 1$, e $Bv_{n+2} = c\, w_{n+2}$, con $c_i$ e $c$ non nulli. Applichiamo $B$ a $v_{n+2} = \sum v_i$:
$$c_1 w_1 + \dots + c_{n+1} w_{n+1} = c\, w_1 + \dots + c\, w_{n+1}.$$
 I $w_i$ sono indipendenti, quindi ogni $c_i = c$, e $B = cA$. Per la @prop:pmap-pgl-kernel, $f_B = f_A$.
:::

La dimostrazione è anche un algoritmo. Per mandare il riferimento standard di $\mathbf{P}^2(F)$ in $Q_1, \dots, Q_4$, risolvi $w_4 = a_1 w_1 + a_2 w_2 + a_3 w_3$ e prendi la matrice con colonne $a_1 w_1$, $a_2 w_2$, $a_3 w_3$. Per mandare un riferimento in un altro, torna al riferimento standard e poi va' avanti. Nella @sec:pmap-compute lo fa un programma.

::: example ex:pmap-frame-matrix (Un'applicazione dal riferimento standard)
Manda il riferimento standard in $Q_1 = [1 : 0 : 1]$, $Q_2 = [0 : 1 : 1]$, $Q_3 = [0 : 0 : 1]$, $Q_4 = [1 : 1 : 3]$. Risolvi $(1, 1, 3) = a_1(1, 0, 1) + a_2(0, 1, 1) + a_3(0, 0, 1)$: si ha $a_1 = 1$, $a_2 = 1$ e $a_3 = 1$. La matrice è
$$\begin{pmatrix} 1 & 0 & 0 \\ 0 & 1 & 0 \\ 1 & 1 & 1 \end{pmatrix}.$$
 Nella carta $z \ne 0$ manda $(x, y)$ in $(x, y) / (x + y + 1)$. Il quadrato unità va nel quadrilatero con vertici $(0, 0)$, $(1/2, 0)$, $(1/3, 1/3)$ e $(0, 1/2)$.
:::

Il gruppo $\mathrm{PGL}_3(F)$ agisce sui riferimenti ordinati di $\mathbf{P}^2(F)$, e il @thm:pmap-frame afferma che per ogni riferimento c'è esattamente un elemento del gruppo che gli manda sopra quello standard. Quindi i riferimenti ordinati sono tanti quanti gli elementi di $\mathrm{PGL}_3(F)$. Su $\mathbb{F}_q$, entrambi i numeri valgono $q^3(q^3 - 1)(q^2 - 1)$ (@exr:pmap-pgl-count).

## Il teorema fondamentale

Sui numeri reali, conservare le rette basta per essere proiettiva.

::: theorem thm:pmap-fundamental (Teorema fondamentale della geometria proiettiva reale) {lean="none: the proof is long and is left to a later pass"}
Ogni collineazione di $\mathbb{RP}^2$ è una trasformazione proiettiva.
:::

::: proof
Sia $f$ una collineazione e sia $\ell_\infty$ la retta $z = 0$. La retta $f(\ell_\infty)$ è l'immagine di $\ell_\infty$ mediante una qualche trasformazione proiettiva $g$, perché $\mathrm{PGL}_3(\mathbb{R})$ manda una retta qualsiasi in un'altra qualsiasi (scegliamo riferimenti che contengano due punti di ciascuna). Quindi $h = g^{-1} \circ f$ è una collineazione che manda $\ell_\infty$ in sé.

Allora $h$ manda il complemento di $\ell_\infty$, cioè la carta $\mathbb{R}^2$, in sé. Una retta di $\mathbb{R}^2$ è una retta proiettiva diversa da $\ell_\infty$ privata del suo punto all'infinito. Quindi $h$ manda le rette di $\mathbb{R}^2$ in rette di $\mathbb{R}^2$. Per il teorema fondamentale della geometria affine (@thm:afg-fundamental), $h$ coincide su $\mathbb{R}^2$ con una trasformazione affine $a$. Per la @prop:pmap-affine-maps, $a$ è una trasformazione proiettiva.

La collineazione $k = a^{-1} \circ h$ fissa ogni punto di $\mathbb{R}^2$ e manda $\ell_\infty$ in sé. Sia $P$ un punto di $\ell_\infty$ e sia $m$ una retta per $P$ diversa da $\ell_\infty$. La retta $m$ ha due punti $X$ e $Y$ in $\mathbb{R}^2$, che $k$ fissa, quindi $k(m) = m$. Allora $k(P) = k(m \cap \ell_\infty) = m \cap \ell_\infty = P$. Quindi $k$ è l'identità, e $f = g \circ a$ è proiettiva.
:::

Il teorema non vale su $\mathbb{C}$, come mostra l'applicazione di coniugio della @sec:pmap-transformations. L'enunciato generale richiede gli automorfismi del campo: le biiezioni $\sigma \colon F \to F$ tali che $\sigma(a + b) = \sigma(a) + \sigma(b)$ e $\sigma(ab) = \sigma(a)\sigma(b)$.

::: remark rem:pmap-semilinear (Collineazioni su altri campi)
Sia $F$ un campo. Ogni collineazione di $\mathbf{P}^2(F)$ ha la forma $[v] \mapsto [A\sigma(v)]$, dove $A$ è una matrice invertibile e $\sigma$ è un automorfismo di $F$ applicato a ogni coordinata [@artin1957]. Il campo $\mathbb{R}$ non ha automorfismi diversi dall'identità, e nemmeno $\mathbb{F}_p$ ne ha. Quindi su questi campi ogni collineazione è proiettiva. Il campo $\mathbb{C}$ ha il coniugio, e $\mathbb{F}_{p^k}$ con $k \ge 2$ ha l'applicazione $x \mapsto x^p$.
:::

::: check chk:pmap-frames
1. I punti $[1 : 0 : 0]$, $[0 : 1 : 0]$, $[1 : 1 : 0]$, $[0 : 0 : 1]$ formano un riferimento proiettivo?
2. Trova la matrice che manda il riferimento standard in $[1 : 0 : 0]$, $[0 : 1 : 0]$, $[0 : 0 : 1]$, $[1 : 2 : 3]$.
3. Nella dimostrazione del @thm:pmap-fundamental, perché la retta $f(\ell_\infty)$ non può essere un insieme di punti che non è una retta?
:::
