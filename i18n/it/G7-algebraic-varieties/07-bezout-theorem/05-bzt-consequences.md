---
title: Prime conseguenze
source: content/G7-algebraic-varieties/07-bezout-theorem/05-bzt-consequences.md
source_hash: "6c73455f"
translator: agent
reviewed_by: ""
---

## Le curve lisce sono irriducibili

Il Capitolo 6 dimostra il risultato successivo con la dimensione (@exr:pcrv-product).

::: corollary cor:bzt-smooth-irreducible (Le curve lisce sono irriducibili) {lean="none: Mathlib has no Bezout's theorem for plane curves, which shows that two components meet in a singular point"}
Sia $F$ una forma di grado almeno $1$ con $m_p(F) = 1$ in ogni punto $p$ di $V(F)$. Allora la forma $F$ è irriducibile, e lo è anche la varietà $V(F)$. La caratteristica è qualsiasi.
:::

::: proof
Supponi che $F = GH$ con forme di grado almeno $1$. Le curve $G$ e $H$ hanno un punto comune $p$: per il @thm:bzt-bezout se non hanno un fattore comune, e altrimenti ogni punto di una componente comune lo è. Allora $m_p(F) = m_p(G) + m_p(H) \ge 2$ (@exr:pcrv-product), e questo contraddice l'ipotesi. Quindi $F$ è irriducibile, e $V(F)$ è irriducibile per l'@eq:pcrv-ideal.
:::

Nel piano affine questo è falso: la curva $y(y - 1) = 0$ è liscia, e le sue due rette si incontrano all'infinito.

## Il numero di punti singolari

Un punto $p$ vale $\frac{1}{2}m_p(m_p - 1)$: questo è $1$ per un punto doppio e $3$ per un punto triplo.

::: proposition prop:bzt-singular-bound (Il limite per i punti singolari) {lean="none: Mathlib has no Bezout's theorem and no count of the conditions of multiple points, which this bound needs"}
Sia $F$ una curva irriducibile di grado $d$, in qualsiasi caratteristica, e poni $m_p = m_p(F)$. Allora
$$ \sum_{p \in V(F)} \tfrac{1}{2}m_p(m_p - 1) \;\le\; \tfrac{1}{2}(d - 1)(d - 2) . $$
:::

::: proof
Per $d = 1$ tutti e due i membri sono $0$. Sia $d \ge 2$ e sia $N$ il primo membro, una somma finita per la @prop:pcrv-finite-singular. Tagliamo $F$ con due curve di grado $d - 1$. La prima dà una stima grossolana di $N$, e questa stima ci permette di scegliere la seconda.

*Una derivata.* Almeno una delle tre derivate prime di $F$ non è $0$. Altrimenti la caratteristica $c$ di $k$ è positiva, e tutti gli esponenti in $F$ sono divisibili per $c$. Allora $F$ è una $c$-esima potenza, perché ogni coefficiente ha una radice $c$-esima in $k$. Quindi $F$ non è irriducibile. Sia $F' \ne 0$ una derivata prima. Ha grado $d - 1$, quindi l'irriducibile $F$ non la divide, e non hanno un fattore comune. In ogni punto $p$ si ha $m_p(F') \ge m_p - 1$. Per $p = [a : b : 1]$ questo vale per $\partial F/\partial x$ e $\partial F/\partial y$ per lo sviluppo di Taylor di $f$ in $p$. Per $\partial F/\partial z$ segue dall'identità di Eulero in $z = 1$. Per il @thm:bzt-bezout e la @prop:bzt-multiplicities
$$ d(d - 1) = \sum_p i_p(F, F') \ge \sum_p m_p(m_p - 1) = 2N . $$

*Una curva migliore.* Poni $n = \frac{1}{2}(d - 1)(d + 2) - N$. Allora $n \ge \frac{1}{2}(d - 1)(d + 2) - \frac{1}{2}d(d - 1) = d - 1 \ge 1$. Scegli $n$ punti lisci $q_1, \dots, q_n$ di $F$. Questo è possibile perché $V(F)$ è infinita e ha solo un numero finito di punti singolari. Considera le forme $G$ di grado $d - 1$ con
$$ m_p(G) \ge m_p - 1 \ \text{ nei punti singolari } p \text{ di } F , \qquad G(q_1) = \dots = G(q_n) = 0 . $$
Per la @prop:pcrv-conditions queste sono al più $N + n = \frac{1}{2}(d - 1)(d + 2)$ condizioni lineari, e $\dim S_{d - 1} = \frac{1}{2}d(d + 1) = N + n + 1$. Quindi esiste una forma così $G \ne 0$. Il suo grado è minore di $d$, quindi anche questa non ha un fattore comune con $F$. Ora
$$ d(d - 1) = \sum_p i_p(F, G) \ge \sum_p m_p(m_p - 1) + n = 2N + n = N + \tfrac{1}{2}(d - 1)(d + 2) . $$
Da questo segue $N \le d(d - 1) - \frac{1}{2}(d - 1)(d + 2) = \frac{1}{2}(d - 1)(d - 2)$.
:::

La dimostrazione usa due volte che $F$ è irriducibile: una curva di grado minore non può contenere una parte di $F$. In generale il limite è falso. Tre rette che si incontrano a coppie in tre punti diversi hanno $N = 3$ e $\frac{1}{2}(d - 1)(d - 2) = 1$. L'@exr:bzt-reducible-bound trova il limite corretto per queste curve. Per le curve irriducibili si ha l'uguaglianza, per esempio in un punto di molteplicità $d - 1$ (@prop:pcrv-monoid). Nel Capitolo 9 la differenza tra i due membri sarà il genere di una curva con punti multipli ordinari.

## Conteggio dei flessi

Per il Capitolo 6 i flessi sono punti comuni di una curva e della sua hessiana. Quindi possiamo contarli.

::: corollary cor:bzt-flexes (Il numero di flessi) {lean="none: Mathlib has no Bezout's theorem and no intersection numbers of a curve with its Hessian, so the count of flexes has no statement there"}
Sia $\operatorname{char} k = 0$, e sia $F$ una curva liscia di grado $d \ge 2$. Per $p \in V(F)$ sia $T_p$ la retta tangente. Allora $i_p(F, h_F) = i_p(F, T_p) - 2$ per ogni $p \in V(F)$, e
$$ \sum_{p \in V(F)} \bigl(i_p(F, T_p) - 2\bigr) = 3d(d - 2) . $$
Quindi $F$ ha $3d(d - 2)$ flessi, se un flesso $p$ conta $i_p(F, T_p) - 2$ volte.
:::

Per $d = 1$ la formula darebbe $-3$, e ogni punto di una retta è un flesso per definizione.

::: proof
Per il @cor:bzt-smooth-irreducible $F$ è irriducibile, quindi $T_p$ non è una componente e $n = i_p(F, T_p)$ è finito. Per l'@eq:pcrv-hessian-change possiamo scegliere coordinate con $p = [0 : 0 : 1]$ e $T_p : y = 0$. Poni $f = F(x, y, 1)$, e scrivi $f_x$, $f_{xy}$ e così via per le sue derivate.

*L'hessiana sulla curva.* Prendi $H(F)$ in $z = 1$. Aggiungi $x$ volte la prima riga e $y$ volte la seconda riga alla terza riga, e poi fai lo stesso con le colonne. Per le identità di Eulero per $F$ e le sue derivate prime questo dà
$$ h_F(x, y, 1) = \det \begin{pmatrix} f_{xx} & f_{xy} & (d - 1)f_x \\ f_{xy} & f_{yy} & (d - 1)f_y \\ (d - 1)f_x & (d - 1)f_y & d(d - 1)f \end{pmatrix} . $$
Quindi sulla curva, dove $f = 0$,
$$ h_F(x, y, 1) = -(d - 1)^2\bigl(f_{xx}f_y^2 - 2f_{xy}f_xf_y + f_{yy}f_x^2\bigr) . $$ {#eq:bzt-hessian-affine}

*L'ordine.* La retta $x = 0$ non è la tangente, quindi $x$ è un uniformizzante in $p$. Per la @prop:tspc-power-series l'anello locale $\mathcal{O}_{V(F), p}$ si immerge in $k[[x]]$. Sia $\varphi \in k[[x]]$ l'immagine di $y$. L'immersione conserva gli ordini, quindi $\varphi$ ha ordine $n$. Ora deriva due volte $f(x, \varphi(x)) = 0$:
$$ f_x + f_y\varphi' = 0 , \qquad f_{xx} + 2f_{xy}\varphi' + f_{yy}\varphi'^2 + f_y\varphi'' = 0 . $$
Moltiplica la seconda equazione per $f_y^2$ e usa la prima. La parentesi nell'@eq:bzt-hessian-affine diventa $-f_y^3\varphi''$, quindi $h_F(x, \varphi, 1) = (d - 1)^2f_y^3\varphi''$. Qui $f_y(0, 0) \ne 0$ perché $p$ è liscio con tangente $y = 0$. In caratteristica $0$ l'ordine di $\varphi''$ è $n - 2$. Quindi $\operatorname{ord}_p(h_F) = n - 2$, e questo è $i_p(F, h_F)$ per la @prop:bzt-order.

*La somma.* In particolare $h_F$ non è $0$ su $V(F)$. Per $d = 2$ è una costante non nulla, e tutti e due i membri della formula sono $0$. Per $d \ge 3$ è una forma di grado $3(d - 2)$ che $F$ non divide, e per il @thm:bzt-bezout la somma è $3d(d - 2)$.
:::

Una cubica incontra la sua tangente con $i_p(F, T_p) \le 3$. Quindi una cubica liscia in caratteristica $0$ ha esattamente nove flessi distinti, come la curva dell'@ex:pcrv-fermat. Una quartica liscia ha $24$ flessi con molteplicità. Per $x^4 + y^4 + z^4$ l'hessiana è una costante per $x^2y^2z^2$. Interseca la quartica in $12$ punti, e ognuno conta due volte. La quartica della @fig:bzt-flexes ha $24$ flessi distinti.

::: figure fig:bzt-flexes {fig=g7-bzt-flexes width=0.95}
A sinistra i punti reali della quartica $(x^2 + 4y^2 - 4z^2)(4x^2 + y^2 - 4z^2) = -\frac{1}{2}z^4$ nella parte $z = 1$, con i suoi $8$ flessi reali. A destra i sei valori di $x^2$ nei $24$ flessi, ognuno per quattro flessi $[\pm x : \pm y : 1]$. I quattro valori segnati con un cerchietto vuoto non sono reali, quindi il disegno a sinistra nasconde $16$ flessi.
:::

::: check chk:bzt-consequences
1. Una quintica irriducibile ha un punto triplo. Quanti punti doppi può avere al massimo?
2. Dove la dimostrazione del @cor:bzt-flexes usa la caratteristica $0$? Considera $yz^3 = x^2z^2 + x^4$ in caratteristica $3$.
3. Quanti flessi con molteplicità ha una quintica liscia su $\mathbb{C}$?
:::
