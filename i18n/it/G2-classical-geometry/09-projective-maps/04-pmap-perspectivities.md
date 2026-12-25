---
title: Prospettività e proiettività
source: content/G2-classical-geometry/09-projective-maps/04-pmap-perspectivities.md
source_hash: "42b48c69"
translator: agent
reviewed_by: ""
---

Un pittore che dipinge i pali di uno steccato li proietta dall'occhio sulla tela. La stessa operazione nel piano porta i punti di una retta a un'altra retta attraverso un centro fisso.

::: definition def:pmap-perspectivity (Prospettività)
Siano $\ell$ e $m$ rette distinte di un piano proiettivo e $O$ un punto che non appartiene a nessuna delle due. La **prospettività** da $\ell$ a $m$ con centro $O$ manda ogni punto $X$ di $\ell$ nel punto $OX \cap m$.
:::

::: lean def:pmap-perspectivity
:::

La prospettività è una biiezione, e la sua inversa è la prospettività da $m$ a $\ell$ con lo stesso centro. Fissa il punto $\ell \cap m$.

::: proposition prop:pmap-perspectivity-projective (Le prospettività sono proiettività) {lean="none: the proof is long and is left to a later pass"}
In $\mathbf{P}^2(F)$ ogni prospettività è una trasformazione proiettiva di rette. Quindi conserva il birapporto.
:::

::: proof
Siano $\ell = \mathbf{P}(U)$, $m = \mathbf{P}(W)$ e $O = [o]$. Poiché $O$ non appartiene a nessuna delle due rette, $F^3 = U \oplus Fo = W \oplus Fo$. Sia $\pi \colon F^3 \to W$ la proiezione lungo $Fo$. La sua restrizione a $U$ è lineare e iniettiva, perché il suo nucleo $Fo$ incontra $U$ solo in $0$. Quindi è una biiezione lineare $T \colon U \to W$. Per $u \in U$, il vettore $Tu = u - so$ appartiene al sottospazio generato da $o$ e $u$, e a $W$. Quindi $[Tu] = OX \cap m$ per $X = [u]$. Il birapporto è conservato per il @thm:pmap-cross-ratio-invariant.
:::

Quindi il birapporto dei quattro punti della @fig:pmap-cross-ratio dipende solo dalle quattro rette per $O$. È il birapporto delle quattro rette, come punti del piano duale.

::: figure fig:pmap-cross-ratio {fig=g2-pmap-cross-ratio width=0.65}
Quattro rette per $O$ incontrano la retta $\ell$ in $A$, $B$, $C$, $D$ e la retta $m$ in $A'$, $B'$, $C'$, $D'$. La prospettività con centro $O$ manda una serie di punti nell'altra, quindi $(A, B; C, D) = (A', B'; C', D')$.
:::

::: definition def:pmap-projectivity (proiettività)
Una **proiettività** da una retta $\ell$ a una retta $m$ è un prodotto di un numero finito di prospettività $\ell = \ell_0 \to \ell_1 \to \dots \to \ell_k = m$.
:::

::: lean def:pmap-projectivity
:::

Per la @prop:pmap-perspectivity-projective ogni proiettività è una trasformazione proiettiva di rette. Il viceversa segue dal teorema successivo, che è il @thm:pmap-frame per una retta.

::: theorem thm:pmap-three-points (Tre punti fissano un'applicazione di rette) {lean="none: the proof needs the theorem that frames fix projective maps, which this library has not stated yet"}
Siano $A$, $B$, $C$ punti distinti di una retta $\ell$ e $A'$, $B'$, $C'$ punti distinti di una retta $m$. Esiste esattamente una trasformazione proiettiva $\varphi \colon \ell \to m$ tale che $\varphi(A) = A'$, $\varphi(B) = B'$ e $\varphi(C) = C'$. Per ogni $X$ su $\ell$, $\varphi(X)$ è il punto $X'$ con $(A', B'; C', X') = (A, B; C, X)$.
:::

::: proof
Tre punti distinti di una retta formano un riferimento della retta. La dimostrazione del @thm:pmap-frame con $n = 1$ dà una biiezione lineare $T$ che li manda in $A'$, $B'$, $C'$, e mostra che $T$ è unica a meno di un fattore. Il secondo enunciato segue dal @thm:pmap-cross-ratio-invariant, poiché il birapporto determina il quarto punto.
:::

In particolare, una trasformazione proiettiva di una retta in sé che fissa tre punti è l'identità.

::: theorem thm:pmap-perspectivity-product (Trasformazioni proiettive come prodotti di prospettività) {lean="none: the proof is long and is left to a later pass"}
Sia $F$ un campo con almeno quattro elementi. Una trasformazione proiettiva $\varphi \colon \ell \to m$ tra rette distinte di $\mathbf{P}^2(F)$ è un prodotto di due prospettività. Una trasformazione proiettiva di una retta in sé è un prodotto di tre.
:::

::: proof
Sia $X_0 = \ell \cap m$. Una retta ha almeno cinque punti, quindi possiamo scegliere punti distinti $A$, $B$, $C$ su $\ell$ con $A, B, C \ne X_0$ e con immagini $A' = \varphi(A)$, $B'$, $C'$ diverse da $X_0$.

Siano $P = A'B \cap AB'$ e $Q = A'C \cap AC'$, e sia $n$ la retta $PQ$, come nella @fig:pmap-perspectivity. Il punto $P$ non è $A$, poiché la retta $A'B$ incontra $\ell$ solo in $B$. Le rette $AP = AB'$ e $AQ = AC'$ sono distinte, quindi $A$ non appartiene a $n$. Allo stesso modo $A'$ non appartiene a $n$. Sia $\pi_1$ la prospettività da $\ell$ a $n$ con centro $A'$ e $\pi_2$ quella da $n$ a $m$ con centro $A$.

Allora $\pi_1(B) = A'B \cap n = P$, e $\pi_2(P) = AP \cap m = AB' \cap m = B'$. Allo stesso modo $C$ va in $Q$ e poi in $C'$. Il punto $A$ va in $A'A \cap n$, e poi nel punto di $m$ sulla retta $AA'$, che è $A'$. Quindi $\pi_2 \circ \pi_1$ coincide con $\varphi$ in $A$, $B$, $C$, e per il @thm:pmap-three-points si ha $\pi_2 \circ \pi_1 = \varphi$.

Per $\varphi \colon \ell \to \ell$, prendiamo una prospettività $\pi \colon \ell \to m$ verso un'altra retta. Allora $\varphi \circ \pi^{-1} \colon m \to \ell$ è un prodotto di due prospettività, e $\varphi = (\varphi \circ \pi^{-1}) \circ \pi$.
:::

::: figure fig:pmap-perspectivity {fig=g2-pmap-perspectivity width=0.8}
La dimostrazione del @thm:pmap-perspectivity-product. La prospettività da $A'$ manda $B$ e $C$ su $\ell$ in $P$ e $Q$ su $n$. La prospettività da $A$ manda $P$ e $Q$ in $B'$ e $C'$ su $m$.
:::

Quindi le proiettività tra rette sono esattamente le trasformazioni proiettive di rette. Von Staudt le definì in un terzo modo, come biiezioni tra rette che conservano le quaterne armoniche, e dimostrò che per rette reali le tre definizioni coincidono [@staudt1847].

::: check chk:pmap-perspectivities
1. Una prospettività da $\ell$ a $m$ fissa il punto $\ell \cap m$. Ogni trasformazione proiettiva da $\ell$ a $m$ che fissa $\ell \cap m$ è una prospettività? Prova l'@exr:pmap-perspectivity-fixed.
2. Sulla retta reale, trova la trasformazione proiettiva che manda $0, 1, \infty$ in $1, \infty, 0$.
3. Sia $(A, B; C, D) = -1$. Quante trasformazioni proiettive della retta fissano $A$ e $B$ e scambiano $C$ e $D$?
:::
