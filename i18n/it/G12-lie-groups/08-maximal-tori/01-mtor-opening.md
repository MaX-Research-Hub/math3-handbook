---
title: Gli angoli di una rotazione
source: content/G12-lie-groups/08-maximal-tori/01-mtor-opening.md
source_hash: "5cb93a24"
translator: agent
reviewed_by: ""
---

Sia $R(\theta) = \begin{pmatrix} \cos\theta & -\sin\theta \\ \sin\theta & \cos\theta \end{pmatrix}$. Per angoli $\theta_1, \dots, \theta_n$ sia $R(\theta_1, \dots, \theta_n)$ la matrice con i blocchi $R(\theta_1), \dots, R(\theta_n)$ lungo la diagonale. Se la dimensione è dispari c'è un blocco in più, il numero $1$, in fondo. Quindi $R(\theta_1, \dots, \theta_n)$ sta in $SO(2n)$ oppure in $SO(2n + 1)$. Il contesto ci dice quale.

::: proposition prop:mtor-angles (Gli angoli di una rotazione) {lean="none: the proof is long and is left to a later pass"}
1. Sia $m = 2n$ oppure $m = 2n + 1$. Per ogni $Q \in SO(m)$ esistono $P \in SO(m)$ e angoli tali che $P^{-1}QP = R(\theta_1, \dots, \theta_n)$.
2. Sia $m = 2n + 1$. Allora $R(\theta_1, \dots, \theta_n)$ e $R(\theta'_1, \dots, \theta'_n)$ sono coniugate in $SO(m)$ esattamente quando gli angoli coincidono, a meno del loro ordine, dei loro segni e di multipli di $2\pi$.
:::

::: proof
*Parte 1.* Una matrice ortogonale è normale. Per il @cor:spec-real-normal-form esiste una base ortonormale in cui $Q$ ha blocchi di ordine $1$ e $2$. I blocchi di ordine $1$ sono $\pm 1$, e i blocchi di ordine $2$ sono ortogonali con due autovalori non reali, quindi sono della forma $R(\theta)$. Poiché $\det Q = 1$, il numero di elementi uguali a $-1$ è pari. Due di essi formano un blocco $R(\pi)$. Due elementi uguali a $1$ formano un blocco $R(0)$. Se $m$ è dispari, resta un elemento $1$, che si mette in fondo. I vettori della base sono le colonne di una matrice ortogonale $P$. Se $\det P = -1$, si cambia il segno della prima colonna. Questo sostituisce $\theta_1$ con $-\theta_1$. Per $m = 1$ non c'è nulla da dimostrare.

*Parte 2.* Gli autovalori di $R(\theta_1, \dots, \theta_n)$ sono $1$ e le coppie $e^{\pm i\theta_1}, \dots, e^{\pm i\theta_n}$. Matrici coniugate hanno gli stessi autovalori con le stesse molteplicità. Se si toglie un autovalore $1$, il resto determina le coppie, e le coppie determinano gli angoli a meno dell'ordine e del segno. Viceversa, la matrice che scambia due dei piani coordinati permuta quattro vettori della base con due scambi, quindi il suo determinante è $1$. Sia $D$ diagonale con un elemento $-1$ in seconda posizione in un piano, un altro $-1$ nell'ultima posizione, e $1$ dappertutto altrimenti. Allora $\det D = 1$, e il coniugio per $D$ cambia il segno di un angolo.
:::

::: example ex:mtor-shift (La permutazione ciclica)
Sia $Q\mathbf{e}_j = \mathbf{e}_{j+1}$ con indici $0, \dots, 4$ modulo $5$. Quindi $(Qv)_j = v_{j-1}$. Per $k = 1, 2$ siano $c_k$ e $s_k$ i vettori con coordinate $\cos(2\pi jk/5)$ e $\sin(2\pi jk/5)$. Le formule di addizione danno, con $\varphi = 72^\circ \cdot k$,
$$ Qc_k = \cos\varphi \; c_k + \sin\varphi \; s_k , \qquad Qs_k = -\sin\varphi \; c_k + \cos\varphi \; s_k . $$ {#eq:mtor-shift}
I vettori $c_1, s_1, c_2, s_2$ e $(1, 1, 1, 1, 1)$ sono ortogonali. Quindi $Q$ è coniugata a $R(72^\circ, 144^\circ)$. Il quadrato $Q^2$ ha angoli $144^\circ$ e $288^\circ$, che è $-72^\circ$ modulo $360^\circ$. Per la @prop:mtor-angles $Q$ e $Q^2$ sono coniugate. Infatti la permutazione $j \mapsto 2j$ delle coordinate trasforma una permutazione ciclica nell'altra.
:::

Per $\mathbb{R}^5$ i cambi della coppia $(\theta_1, \theta_2)$ formano un gruppo: due ordini e quattro scelte di segni, quindi otto cambi. Sono le simmetrie del quadrato $|\theta_1| \le \pi$, $|\theta_2| \le \pi$. Questo è il primo gruppo di Weyl del capitolo. Una classe di coniugio di $SO(5)$ è un punto del triangolo $\pi \ge \theta_1 \ge \theta_2 \ge 0$.

::: pitfall pit:mtor-even (Dimensione pari)
La Parte 2 è falsa per $m$ pari. In $\mathbb{R}^4$ sia $A = R(90^\circ, 90^\circ)$ e $B = R(90^\circ, -90^\circ)$. Per $D = \operatorname{diag}(1, 1, 1, -1)$ si ha $DAD^{-1} = B$. Supponi che anche $gAg^{-1} = B$ con $g \in SO(4)$. Allora $D^{-1}g$ commuta con $A$. Poiché $A^2 = -I$, l'applicazione $D^{-1}g$ è lineare complessa rispetto alla struttura complessa $A$ su $\mathbb{R}^4$. Quindi il suo determinante reale è il quadrato del valore assoluto di quello complesso, ed è positivo. Ma $\det(D^{-1}g) = -1$. In dimensione pari non esiste un ultimo vettore che possa portare il secondo segno, quindi i segni cambiano a coppie.
:::

Si sono usati gli autovalori delle matrici. Il resto del capitolo trova gli stessi oggetti in ogni gruppo compatto connesso $G$. Sono un toro $T$ che incontra ogni classe di coniugio, un gruppo finito $W$ che agisce su $T$, e l'insieme $T/W$ delle classi.

::: check chk:mtor-opening
1. Una rotazione di $\mathbb{R}^3$ ruota di $\theta$ attorno all'asse $u$. Un'altra ruota di $-\theta$ attorno allo stesso asse. Sono coniugate in $SO(3)$?
2. Quali angoli ha l'applicazione $-I$ su $\mathbb{R}^4$?
3. Quali cambi dei due angoli permette la coniugazione in $SO(4)$, e quanti sono?
:::
