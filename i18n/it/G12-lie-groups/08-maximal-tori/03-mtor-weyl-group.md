---
title: Il gruppo di Weyl
source: content/G12-lie-groups/08-maximal-tori/03-mtor-weyl-group.md
source_hash: "0ece155e"
translator: agent
reviewed_by: ""
---

Il coniugio per un elemento $g$ di $G$ manda un toro $T$ nel toro $gTg^{-1}$. Per alcuni $g$ si ottiene di nuovo $T$. Questi $g$ formano il [[normalizer|normalizzatore]] $N(T) = \{ g \in G : gTg^{-1} = T \}$. Gli elementi di $T$ stanno in $N(T)$, e il coniugio per essi non fa nulla su $T$. Il resto è un gruppo finito, e contiene le simmetrie di $T$ che $G$ può vedere.

::: definition def:mtor-weyl-group (Gruppo di Weyl)
Sia $T$ un toro massimale di un gruppo di Lie compatto $G$. Il **gruppo di Weyl di un toro massimale** $T$ è il quoziente $W = N(T)/T$.
:::

::: lean def:mtor-weyl-group
:::

Sia $w = nT \in W$. Poiché $T$ è abeliano, $ntn^{-1}$ dipende solo da $w$ e non dalla scelta di $n$. Quindi $W$ agisce su $T$ con $wt = ntn^{-1}$, su $\mathfrak{t}$ e $i\mathfrak{t}$ con $wH = \operatorname{Ad}(n)H$, e sui pesi con $(w\lambda)(H) = \lambda(w^{-1}H)$. Queste azioni sono compatibili:
$$ w\exp H = \exp(wH) , \qquad wX_*(T) = X_*(T) , \qquad wX^*(T) = X^*(T) , \qquad e^{w\lambda}(wt) = e^\lambda(t) . $$ {#eq:mtor-weyl-action}

::: proposition prop:mtor-weyl-finite (Il gruppo di Weyl è finito) {lean="none: the proof needs the closed subgroup theorem, which this library has not stated yet"}
Sia $T$ un toro massimale di un gruppo di Lie compatto $G$. Allora l'algebra di Lie di $N(T)$ è $\mathfrak{t}$, e $W$ è un gruppo finito.
:::

::: proof
Per il @cor:gsub-centralizer il gruppo $N(T)$ è chiuso, e la sua algebra di Lie è composta dagli $X \in \mathfrak{g}$ tali che $[X, \mathfrak{t}] \subseteq \mathfrak{t}$. Sia $X$ un tale elemento. Per il @thm:lhaa-averaging esiste un prodotto scalare su $\mathfrak{g}$ che $\operatorname{Ad}(G)$ lascia invariante, e che soddisfa l'@eq:lhaa-invariant. Per $H, H' \in \mathfrak{t}$
$$ \langle [X, H], H' \rangle = -\langle [H, X], H' \rangle = \langle X, [H, H'] \rangle = 0 . $$
Possiamo prendere $H' = [X, H]$, che sta in $\mathfrak{t}$. Quindi $[X, H] = 0$ per ogni $H \in \mathfrak{t}$, e $\mathfrak{t} + \mathbb{R}X$ è una sottoalgebra abeliana. Per la @prop:mtor-maximal $\mathfrak{t}$ è abeliana massimale, quindi $X \in \mathfrak{t}$.

Quindi $T$ è un sottogruppo connesso di $N(T)$ della stessa dimensione, quindi $T$ è aperto in $N(T)$. Le sue classi laterali sono aperte, disgiunte e coprono il gruppo compatto $N(T)$. Quindi sono in numero finito.
:::

C'è una seconda ragione. Per l'@eq:mtor-weyl-action ogni $w$ lascia invariante il reticolo $X_*(T)$. In una base del reticolo è una matrice a enteri, e una matrice di questo tipo non può cambiare in modo piccolo. Quindi un gruppo connesso non può spostare gli elementi di un toro con automorfismi.

::: example ex:mtor-weyl-unitary (Permutazioni)
Sia $G = U(n)$ e sia $T$ il toro diagonale. Prendi $t \in T$ con $n$ elementi distinti. Le rette $\mathbb{C}\mathbf{e}_j$ sono gli autospazi di $t$. Per $n_0 \in N(T)$ gli autospazi di $n_0tn_0^{-1}$ sono le rette $n_0\mathbb{C}\mathbf{e}_j$. Questa matrice è diagonale con elementi distinti, quindi i suoi autospazi sono le stesse $n$ rette in qualche ordine. Quindi $n_0$ permuta le rette $\mathbb{C}\mathbf{e}_j$. Viceversa ogni tale matrice unitaria sta in $N(T)$. Ha un elemento di valore assoluto $1$ in ogni riga e in ogni colonna. Quindi $W$ è isomorfo al gruppo simmetrico $S_n$. Permuta gli elementi diagonali degli elementi di $T$. Per $SU(n)$ il risultato è lo stesso: se una matrice di permutazione ha determinante $-1$, cambia il segno di una colonna.
:::

::: example ex:mtor-weyl-su2 (La circonferenza in $SU(2)$ e in $SO(3)$)
Sia $T$ il gruppo delle $d(t) = \operatorname{diag}(e^{it}, e^{-it})$ in $SU(2)$, e sia
$$ J = \begin{pmatrix} 0 & 1 \\ -1 & 0 \end{pmatrix} , \qquad J\,d(t)\,J^{-1} = d(-t) , \qquad J^2 = -I . $$ {#eq:mtor-j}
Con il ragionamento dell'esempio precedente $N(T) = T \cup TJ$. Quindi $W$ ha due elementi, e quello non banale è $t \mapsto t^{-1}$ su $T$.

In $SO(3)$ sia $T$ il gruppo delle rotazioni attorno all'asse $z$. Una rotazione in $N(T)$ manda l'asse di $T$ in se stesso. Se lascia fisso il vettore $(0, 0, 1)$, allora sta in $T$. Se cambia il segno di questo vettore, essa agisce sul piano $z = 0$ con determinante $-1$, quindi è una riflessione. Allora è la rotazione di $180^\circ$ attorno a un asse orizzontale. Quindi $N(T)$ è composto da $T$ e da un'altra circonferenza (@fig:mtor-normalizer). È isomorfo a $O(2)$, con l'azione sul piano $z = 0$.
:::

::: figure fig:mtor-normalizer {fig=g12-mtor-normalizer width=0.7}
Il normalizzatore del toro $T$ delle rotazioni attorno all'asse $z$, nella palla dei vettori di rotazione di $SO(3)$. Una circonferenza è $T$, il diametro verticale con i suoi estremi incollati. L'altra è l'insieme delle rotazioni di $180^\circ$ attorno ad assi orizzontali. È l'equatore, dove i punti opposti sono la stessa rotazione. Le circonferenze non si incontrano. I punti sono le rotazioni di $180^\circ$ attorno ai tre assi coordinati, e il centro della palla è $e$.
:::

::: pitfall pit:mtor-weyl-subgroup (Il gruppo di Weyl è un quoziente)
$W$ in generale non è un sottogruppo di $G$. In $SU(2)$ ogni elemento di $TJ$ ha quadrato $d(t)Jd(t)J = d(t)d(-t)J^2 = -I$. Quindi nessun elemento di $N(T)$ esterno a $T$ ha ordine $2$, e $W$ non ha una copia in $N(T)$. In $SO(3)$ e in $U(n)$ queste copie esistono: le rotazioni di $180^\circ$ e le matrici di permutazione. Quindi «l'elemento $w$ di $G$» è un'espressione errata. Scegli un $n \in N(T)$ con $w = nT$.
:::

::: check chk:mtor-weyl-group
1. Cos'è $W$ se $G$ è un toro?
2. Trova un toro massimale di $O(2)$ e il suo gruppo di Weyl.
3. Dai una matrice in $N(T) \subset SU(3)$ che scambia le prime due elementi degli elementi di $T$.
:::
