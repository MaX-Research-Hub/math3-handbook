---
title: Isometrie e isomorfismi
source: content/N7-functional-analysis/03-bounded-operators/07-bop-isometry.md
source_hash: "2d246b16"
translator: agent
reviewed_by: ""
---

I duali della Sezione 3.4 sono stati determinati a meno di una biiezione lineare che conserva le norme. Un'applicazione di questo tipo rende due spazi normati identici per ogni questione relativa alle norme.

::: definition def:bop-isometric-iso (Isomorfismo isometrico)
Siano $X$ e $Y$ spazi normati. Un **isomorfismo isometrico** è una biiezione lineare $U \colon X \to Y$ tale che $\lVert U x \rVert = \lVert x \rVert$ per ogni $x \in X$. Se ne esiste uno, $X$ e $Y$ sono isomorfi isometricamente, e scriviamo $X \cong Y$.
:::

::: lean def:bop-isometric-iso
:::

Un isomorfismo isometrico è un isomorfismo di spazi normati con le costanti $a = b = 1$ (@def:bsp-isomorphism). È anche un'isometria di spazi metrici (@def:ms-isometry), poiché $\lVert U x - U x' \rVert = \lVert x - x' \rVert$. Sia $U$ che $U^{-1}$ hanno norma $1$ quando $X \ne \{0\}$. Finora abbiamo ottenuto
$$ c_0^* \cong \ell^1 , \qquad (\ell^1)^* \cong \ell^\infty , \qquad (\ell^p)^* \cong \ell^q \ \ (1 < p < \infty) , $$
e $C(K)^*$ è isometricamente isomorfo allo spazio delle misure di Radon con segno su $K$.

## $\ell^2$ e $L^2[0, 1]$

Uno spazio di successioni e uno spazio di funzioni possono essere lo stesso spazio di Hilbert. Le funzioni
$$ u_1 = 1 , \qquad u_{2k} = \sqrt2 \cos(2\pi k x) , \qquad u_{2k+1} = \sqrt2 \sin(2\pi k x) \qquad (k \ge 1) $$
formano un sistema ortonormale completo in $L^2[0, 1]$. È completo per la completezza del sistema trigonometrico (@thm:hilb-trig-complete) dopo il cambio di variabile $t = 2\pi x - \pi$, poiché $\cos nt$ e $\sin nt$ sono combinazioni lineari di $e^{int}$ e $e^{-int}$.

::: example ex:bop-ell2-l2 (Un isomorfismo isometrico di $\ell^2$ su $L^2[0, 1]$)
Per $a \in \ell^2$ sia $U a = \sum_{n \ge 1} a_n u_n$. Per l'identità di Parseval (@thm:hilb-parseval), la serie converge in $L^2[0, 1]$ e $\lVert U a \rVert = \lVert a \rVert_2$. Ogni $f \in L^2[0, 1]$ è $f = \sum_n \langle f, u_n \rangle u_n$, quindi $f = U a$ con $a_n = \langle f, u_n \rangle$, e $U$ è suriettiva. Dunque $U$ è un isomorfismo isometrico, e $\ell^2 \cong L^2[0, 1]$. Per $f(x) = x$, si ha $\langle f, u_1 \rangle = \frac12$, $\langle f, u_{2k} \rangle = 0$ e $\langle f, u_{2k+1} \rangle = -\sqrt2/(2\pi k)$. Allora $\lVert a \rVert_2^2 = \frac14 + \sum_k 1/(2\pi^2 k^2) = \frac14 + \frac1{12} = \frac13 = \lVert f \rVert^2$.
:::

La stessa dimostrazione vale per ogni spazio di Hilbert separabile di dimensione infinita, con qualsiasi successione ortonormale completa (@thm:hilb-separable). Tramite $U$, ogni operatore $T$ su $L^2[0, 1]$ diventa l'operatore $U^{-1} T U$ su $\ell^2$, una matrice infinita con elementi $\langle T u_j, u_i \rangle$. Un'altra base dà un'altra matrice. Il Capitolo 10 mostra che le funzioni $\sqrt2 \sin(n\pi x)$ formano anch'esse un sistema ortonormale completo, e in quella base $K$ è la matrice diagonale con elementi $1/(n^2 \pi^2)$.

Lo spazio $L^2[0, 1]$ non è isometricamente isomorfo a $L^1[0, 1]$ né a $C[0, 1]$. Un isomorfismo isometrico conserva la convessità stretta, che $L^2$ possiede e gli altri due no (@prop:bsp-not-strictly-convex).

## Applicazioni che conservano le norme ma non sono suriettive

Un'applicazione lineare che conserva le norme è iniettiva, ma può non essere suriettiva. N3 chiama un'applicazione di questo tipo immersione isometrica (@def:ms-isometry).

::: proposition prop:bop-shift-isometry (Lo shift non è suriettivo)
1. Sia $X$ uno spazio normato di dimensione finita. Ogni applicazione lineare $T \colon X \to X$ che conserva le norme è un isomorfismo isometrico.
2. Lo shift a destra $S$ su $\ell^2$ conserva le norme e non è suriettivo. Inoltre $S^* S = I$, e $S S^*$ è la proiezione ortogonale sul sottospazio chiuso $\{ x : x_1 = 0 \}$.
:::

::: proof
1. Se $T x = 0$, allora $\lVert x \rVert = 0$, quindi $T$ è iniettiva. Per il teorema del rango $T$ è suriettiva.
2. La Sezione 3.1 ha mostrato che $S$ conserva le norme, e $e_1$ non appartiene alla sua immagine. Inoltre $S^* S x = x$. L'applicazione $P = S S^*$ sostituisce $x_1$ con $0$, quindi $P^2 = P$, la sua immagine è $\{ x : x_1 = 0 \}$, e $x - P x = x_1 e_1$ è ortogonale a tale immagine.
:::

::: lean prop:bop-shift-isometry
:::

Quindi, passando da dimensione finita a dimensione infinita, non vale più la regola per cui iniettiva implica suriettiva, anche per applicazioni che conservano le norme. Lo stesso accade in $L^2[0, 1]$. L'applicazione $(W f)(x) = \sqrt2 f(2x)$ per $x \le \frac12$, e $(W f)(x) = 0$ per $x > \frac12$, conserva le norme, poiché $\int_0^{1/2} 2 f(2x)^2 \, dx = \int_0^1 f(t)^2 \, dt$. La sua immagine è il sottospazio delle funzioni nulle su $(\frac12, 1]$.

## Operatori unitari

A2 chiama un operatore $U$ su uno spazio con prodotto scalare complesso di dimensione finita **unitario** quando conserva il prodotto scalare (@def:cip-unitary). Su uno spazio di Hilbert $H$ la stessa parola è usata per un operatore $U \in B(H)$ suriettivo che conserva il prodotto scalare, come nel Capitolo 2. Con scalari reali, un $U$ di questo tipo si dice anche ortogonale. Per l'identità di polarizzazione (@prop:cip-polarization), e la sua forma reale $\langle x, y \rangle = \frac14 (\lVert x + y \rVert^2 - \lVert x - y \rVert^2)$, un'applicazione lineare conserva il prodotto scalare esattamente quando conserva le norme. Dunque un operatore unitario è un isomorfismo isometrico di $H$ in sé.

::: example ex:bop-unitary (Operatori unitari su $L^2[0, 1]$)
La riflessione $(R f)(x) = f(1 - x)$ è unitaria, e $R^2 = I$. L'operatore $M_g$ è unitario quando $|g| = 1$ quasi ovunque, per esempio $g = 1$ su $[0, \frac12)$ e $g = -1$ su $[\frac12, 1]$. Lo shift a destra $S$ su $\ell^2$ e l'applicazione $W$ qui sopra non sono unitari, poiché non sono suriettivi.
:::

## Dalle matrici agli operatori

In questo capitolo abbiamo incontrato tre fatti sulle matrici che non valgono per gli operatori. Un operatore iniettivo può non essere suriettivo. L'immagine di un operatore può non essere chiusa. Un funzionale può non essere limitato, e il duale di uno spazio può essere più grande dello spazio stesso, come per $C[0, 1]$. Altri fatti restano veri, con una nuova dimostrazione. La norma di $V$ è ancora raggiunta da una funzione di prova, e l'inverso di $I - \lambda V$ è ancora una serie geometrica.

I Capitoli da 8 a 10 proseguono questo confronto. Il Capitolo 8 definisce l'aggiunto e lo spettro, e mostra che $V$ non ha autovalori. Il Capitolo 9 studia gli operatori compatti come $V$ e $K$, per i quali gran parte della teoria delle matrici sopravvive. Il Capitolo 10 dimostra il teorema spettrale per gli operatori compatti autoaggiunti, che diagonalizza $K$.

::: check chk:bop-isometry
1. Dimostra che $(x_1, x_2, \ldots) \mapsto (x_2, x_1, x_4, x_3, \ldots)$ è un operatore unitario su $\ell^2$.
2. Lo shift a sinistra $S^*$ è un'immersione isometrica di $\ell^2$?
3. Calcola $\langle f, u_n \rangle$ per $f = \mathbb{1}_{[0, 1/2]}$ e $n = 1, 2, 3$, con il sistema $u_n$ dell'@ex:bop-ell2-l2.
:::
