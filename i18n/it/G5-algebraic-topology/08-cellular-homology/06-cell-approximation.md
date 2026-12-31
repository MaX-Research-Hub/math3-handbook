---
title: Approssimazione cellulare
source: content/G5-algebraic-topology/08-cellular-homology/06-cell-approximation.md
source_hash: "57e197b7"
translator: agent
reviewed_by: ""
---

Un'applicazione tra complessi CW può attraversare le celle in qualsiasi modo. Una curva che riempie il quadrato manda l'intervallo $[0, 1]$, un complesso di dimensione $1$, su un quadrato, che è una $2$-cella. Le applicazioni che rispettano gli scheletri sono più facili da trattare, e ogni applicazione è omotopa a una di queste.

::: definition def:cell-cellular-map (Applicazione cellulare)
Siano $X$ e $Y$ complessi CW. Un'applicazione $f \colon X \to Y$ è un'**applicazione cellulare** se $f(X^n) \subseteq Y^n$ per ogni $n \ge 0$.
:::

L'inclusione $\mathbb{R}P^k \to \mathbb{R}P^n$ è cellulare, e lo è anche l'applicazione di contrazione $M_g \to M_h$ della @sec:cell-computations. Un'applicazione costante con valore in un vertice è cellulare. La rotazione di $S^1$ di un angolo diverso da $0$ non è cellulare rispetto alla struttura con un vertice, poiché sposta il vertice nella $1$-cella aperta.

Un'applicazione cellulare $f$ manda ogni coppia $(X^n, X^{n-1})$ in $(Y^n, Y^{n-1})$. Induce quindi omomorfismi $f_n \colon C^{\mathrm{CW}}_n(X) \to C^{\mathrm{CW}}_n(Y)$. Commutano con i bordi cellulari, poiché $\partial_n$ e $j_{n-1}$ sono naturali rispetto alle applicazioni di coppie. Quindi $(f_n)$ è un'applicazione di catene, e induce applicazioni $H^{\mathrm{CW}}_n(X) \to H^{\mathrm{CW}}_n(Y)$. Ogni isomorfismo nella dimostrazione del @thm:cell-cellular-singular viene da un'applicazione di coppie o da un'applicazione di bordo. Queste applicazioni corrispondono quindi a $f_* \colon H_n(X) \to H_n(Y)$.

Per esempio, sia $f \colon S^n \to S^n$ un'applicazione cellulare rispetto alla struttura con un vertice $v$ e una $n$-cella. Allora $f_n \colon \mathbb{Z} \to \mathbb{Z}$ è la moltiplicazione per $\deg f$. Se $f(x) = v$ per ogni $x$ vicino al bordo della cella, allora $f_n$ si può leggere con i gradi locali all'interno della cella aperta.

::: theorem thm:cell-approximation (Approssimazione cellulare) {lean="none: the proof is long and is left to a later pass"}
Sia $f \colon X \to Y$ un'applicazione tra complessi CW. Allora $f$ è omotopa a un'applicazione cellulare. Se $f$ è già cellulare su un sottocomplesso $A$ di $X$, puoi scegliere l'omotopia costante su $A$.
:::

Chiamiamo questo il **teorema di approssimazione cellulare**, e non ne diamo qui la dimostrazione [@hatcher2002, Teorema 4.8]. La dimostrazione percorre uno alla volta gli scheletri di $X$. Supponi che $f$ sia cellulare su $X^{n-1}$ e sia $e$ una $n$-cella di $X$. L'immagine della sua cella chiusa è compatta, quindi incontra un numero finito di celle di $Y$ (@thm:cw-compact-finite). Prendi una di quelle di dimensione massima $k$, e supponi $k > n$. Una palla di dimensione $n$ non può riempire in modo controllato una cella di dimensione $k$. Dopo un'omotopia di $f$ sulla cella, fissa sulla sfera di bordo, un punto $y$ di $e^k$ non sta nell'immagine. La dimostrazione di questo passaggio usa l'approssimazione simpliciale, argomento del Capitolo 12. La deformazione radiale di $e^k \setminus y$ sul suo bordo spinge l'immagine fuori da $e^k$. Dopo un numero finito di passi, $f$ manda la cella chiusa in $Y^n$. La proprietà di estensione dell'omotopia per coppie CW (@thm:cw-hep) estende ogni omotopia a tutto $X$.

::: corollary cor:cell-spheres-homotopy (Applicazioni di una sfera in una sfera più grande) {lean="none: the proof needs cellular approximation, which this library has not stated yet"}
Sia $0 \le k < n$. Ogni applicazione $f \colon S^k \to S^n$ è omotopa a un'applicazione costante.
:::

::: proof
Dai a $S^k$ e $S^n$ la struttura con un vertice e una cella di dimensione massima. Per il @thm:cell-approximation, $f$ è omotopa a un'applicazione cellulare $g$. Allora $g(S^k) = g(X^k)$ è contenuta nel $k$-scheletro di $S^n$, che è il vertice. Quindi $g$ è costante.
:::

Questo si basa sul @thm:cell-approximation, che abbiamo solo enunciato. La Sezione 12.3 dimostra il @cor:cell-spheres-homotopy direttamente, con l'approssimazione simpliciale. Per $k \ge 1$ una dimostrazione diretta sarebbe facile se $f$ evitasse un punto, poiché $S^n$ meno un punto è contraibile. La difficoltà è che $f$ può essere suriettiva, come per le curve che riempiono il quadrato. In termini di gradi, il corollario non dice niente di nuovo per $k < n$, poiché comunque $H_k(S^n) = 0$. Per $k = 1$ dice che $S^n$ è semplicemente connessa per $n \ge 2$, fatto dimostrato nel Capitolo 2 nella @prop:fgrp-sphere.

L'approssimazione cellulare ridà anche il @thm:cw-two-skeleton. Sia $X$ un complesso CW connesso con un vertice $x_0$. Un laccio in $x_0$ è un'applicazione $S^1 \to X$ che è cellulare sul vertice di $S^1$. Quindi è omotopa, fissa sul vertice, a un laccio in $X^1$, e $\pi_1(X^2, x_0) \to \pi_1(X, x_0)$ è suriettiva. Per l'iniettività, siano $\gamma_0$ e $\gamma_1$ lacci in $X^2$ omotopi in $X$. Lo stesso passaggio, applicato all'interno del complesso $X^2$, deforma ogni $\gamma_i$ in $X^2$, tenendo fermo il vertice, in un laccio in $X^1$. Quindi possiamo prendere $\gamma_0$ e $\gamma_1$ in $X^1$. Dai al quadrato quattro vertici, quattro lati e una $2$-cella. Un'omotopia da $\gamma_0$ a $\gamma_1$ in $X$ è allora un'applicazione del quadrato che è cellulare sul bordo. Per la seconda parte del @thm:cell-approximation, è omotopa, fissa sul bordo, a un'applicazione cellulare la cui immagine è contenuta in $X^2$. Quindi $\gamma_0$ e $\gamma_1$ sono omotopi in $X^2$, e l'applicazione su $\pi_1$ è iniettiva. Allo stesso modo, un'applicazione $S^k \to X$ è omotopa a un'applicazione in $X^k$. Un'applicazione $S^k \to X^k$ che manda un punto base in un vertice ed è nullomotopa in $X$ è nullomotopa in $X^{k+1}$.

::: check chk:cell-approximation
1. Dai a $S^1$ la struttura con un vertice. Per quali angoli $\theta$ la rotazione di $\theta$ è cellulare? Per quali interi $k$ l'applicazione $z \mapsto z^k$ è cellulare?
2. Sia $f \colon \mathbb{R}P^2 \to \mathbb{R}P^2$ un'applicazione cellulare. Dimostra che l'applicazione di catene $f_1$ su $C^{\mathrm{CW}}_1 = \mathbb{Z}$ determina $f_*$ su $H_1$.
3. Usa il @thm:cell-approximation per dimostrare che ogni applicazione $S^1 \to S^2$ è omotopa a un'applicazione costante.
:::
