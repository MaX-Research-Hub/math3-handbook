---
title: Parti diagonale e nilpotente
source: content/A9-lie-algebras/05-semisimple-weyl/01-ssla-opening.md
source_hash: "68519b1c"
translator: agent
reviewed_by: ""
---

Due osservazioni su moduli piccoli conducono ai due teoremi di questo capitolo.

## I due tipi di elementi in $\mathfrak{sl}_2$

Per l'@eq:ssla-vm, $h$ ha autovalori $m, m - 2, \dots, -m$ su $V(m)$, e $e$ manda ogni $v_i$ in un multiplo di $v_{i-1}$. Quindi $h$ è diagonale e $e^{m+1} = 0$ su ogni $V(m)$. Gli altri elementi si comportano allo stesso modo.

::: example ex:ssla-sl2-types (Ogni elemento di $\mathfrak{sl}_2$ è di un tipo)
Sia $x \in \mathfrak{sl}_2(\mathbb{C})$. Il suo polinomio caratteristico è $t^2 + \det x$, quindi $x^2 = -(\det x) I$.

1. Se $\det x \neq 0$, allora $x$ ha due autovalori distinti $\pm\lambda$. Quindi $x = g(\lambda h)g^{-1}$ per una matrice invertibile $g$, e $x$ è diagonalizzabile. Per esempio, $e + f$ ha autovalori $\pm 1$.
2. Se $\det x = 0$, allora $x^2 = 0$, e $x$ è nilpotente.

Quindi un elemento di $\mathfrak{sl}_2$ è diagonalizzabile o nilpotente, e solo $0$ è entrambi. Ora prendiamo $x = e + h$ su $V(2)$. Per l'@eq:ssla-vm la sua matrice è
$$ \begin{bmatrix} 2 & 2 & 0 \\ 0 & 0 & 1 \\ 0 & 0 & -2 \end{bmatrix} . $$
Ha tre autovalori distinti $2, 0, -2$, quindi è anch'essa diagonalizzabile. Il tipo non è cambiato da $V(1)$ a $V(2)$.
:::

In $\mathfrak{sl}_3$ un elemento può non essere di nessuno dei due tipi. Allora ha due parti.

::: example ex:ssla-sl3-parts (Due parti di una matrice in $\mathfrak{sl}_3$)
Sia
$$ x = \begin{bmatrix} 1 & 1 & 1 \\ 0 & 1 & 0 \\ 0 & 0 & -2 \end{bmatrix} \in \mathfrak{sl}_3(\mathbb{C}) . $$
Il suo polinomio caratteristico è $(t - 1)^2(t + 2)$. La [[jordan-chevalley-decomposition|scomposizione di Jordan-Chevalley]] (@thm:minp-jordan-chevalley) scrive $x = s + n$ con $s$ diagonalizzabile, $n$ nilpotente e $sn = ns$. La parte $s$ è un polinomio in $x$. Serve un polinomio $p$ tale che $p(t) - 1$ sia divisibile per $(t - 1)^2$ e $p(-2) = -2$. La scelta $p(t) = 1 - \tfrac13(t - 1)^2$ funziona, poiché $1 - \tfrac13 \cdot 9 = -2$. Quindi
$$ s = I - \tfrac13(x - I)^2 = \begin{bmatrix} 1 & 0 & 1 \\ 0 & 1 & 0 \\ 0 & 0 & -2 \end{bmatrix}, \qquad n = x - s = \begin{bmatrix} 0 & 1 & 0 \\ 0 & 0 & 0 \\ 0 & 0 & 0 \end{bmatrix} . $$
Verifichiamo le affermazioni. Il prodotto $(s - I)(s + 2I)$ è $0$, quindi $s$ è diagonalizzabile con autovalori $1, 1, -2$. Inoltre $n^2 = 0$ e $sn = E_{12} = ns$. La matrice $s$ non è la diagonale di $x$: prenderla per la diagonale è l'errore descritto nel @pit:minp-diagonal-part.
:::

Entrambe le parti hanno traccia $0$, quindi entrambe appartengono a $\mathfrak{sl}_3$ (@fig:ssla-jordan). Ciò vale per ogni $x \in \mathfrak{sl}_n(\mathbb{C})$: $n$ è nilpotente, quindi $\operatorname{tr} n = 0$, e allora $\operatorname{tr} s = \operatorname{tr} x = 0$.

::: figure fig:ssla-jordan {fig=a9-ssla-jordan width=0.9}
La matrice $x$ dell'@ex:ssla-sl3-parts come somma della sua parte diagonalizzabile $s$ e della sua parte nilpotente $n$. Gli elementi non nulli sono evidenziati. Tutte e tre le matrici hanno traccia $0$, quindi la somma resta dentro $\mathfrak{sl}_3$.
:::

## Le parti possono dipendere dal modulo

Per un'algebra di Lie non semisemplice, il tipo di un elemento è una proprietà del modulo e non dell'elemento.

::: example ex:ssla-line-types (Una retta e tre moduli)
Sia $L = \mathbb{C}x$ l'algebra di Lie di dimensione $1$. Ogni operatore su uno spazio $V$ rende $V$ un $L$-modulo: basta che $x$ agisca tramite quell'operatore. Su $V = \mathbb{C}^2$ prendiamo uno alla volta
$$ \begin{bmatrix} 1 & 0 \\ 0 & -1 \end{bmatrix}, \qquad \begin{bmatrix} 0 & 1 \\ 0 & 0 \end{bmatrix}, \qquad \begin{bmatrix} 1 & 1 \\ 0 & 1 \end{bmatrix} . $$
Lo stesso $x$ agisce tramite un operatore diagonalizzabile, poi tramite uno nilpotente. Nel terzo modulo le parti dell'operatore sono $I$ ed $E_{12}$. Nessuna delle due è un multiplo dell'operatore, quindi l'immagine di $L$ non le contiene.
:::

Questo porta alla prima domanda del capitolo. Sia $L$ semisemplice e $x \in L$. L'elemento $x$ ha due parti dentro $L$, definite senza fare riferimento a un modulo, che diventano le due parti di $x$ su ogni modulo?

## Ogni modulo si spezza?

La seconda domanda riguarda i sottomoduli.

::: example ex:ssla-v1-v1 (Un prodotto tensoriale che si spezza)
Sia $V = V(1) \otimes V(1)$ su $\mathbb{C}$, con azione $x(v \otimes w) = xv \otimes w + v \otimes xw$. poni
$$ w = v_0 \otimes v_1 - v_1 \otimes v_0 . $$
Da $ev_0 = 0$ e $ev_1 = v_0$ si ottiene $ew = v_0 \otimes v_0 - v_0 \otimes v_0 = 0$, e $fw = v_1 \otimes v_1 - v_1 \otimes v_1 = 0$. Quindi anche $hw = [e, f]w = 0$, e la retta $\mathbb{C}w$ è un sottomodulo isomorfo a $V(0)$.

Il sottospazio $U$ generato da $v_0 \otimes v_0$, $v_0 \otimes v_1 + v_1 \otimes v_0$ e $v_1 \otimes v_1$ è anch'esso un sottomodulo. L'operatore $f$ manda il primo vettore nel secondo, e il secondo in $2 v_1 \otimes v_1$. Con le notazioni $v_0, v_1, v_2$ per i tre vettori, questa è l'@eq:ssla-vm per $m = 2$. Quindi $U \cong V(2)$, e
$$ V(1) \otimes V(1) \cong V(0) \oplus V(2) . $$
:::

La retta $\mathbb{C}w$ ha un complemento qui. Nel secondo modulo dell'@ex:ssla-line-types, la retta $\mathbb{C}e_1$ è un sottomodulo senza complemento, poiché è l'unica retta di autovettori di $E_{12}$. La seconda domanda è questa: ogni sottomodulo di un modulo di un'algebra semisemplice ha un complemento?

La risposta a entrambe le domande è sì, su $\mathbb{C}$ e in dimensione finita. Rispondiamo alla prima nella Sezione 5.2 per $L$ stessa e nella Sezione 5.6 per i suoi moduli. La Sezione 5.5 risponde alla seconda.

::: check chk:ssla-opening
1. Trova la parte diagonalizzabile e la parte nilpotente di $\begin{bmatrix} 2 & 0 & 0 \\ 0 & -1 & 5 \\ 0 & 0 & -1 \end{bmatrix}$.
2. $e - f$ è diagonalizzabile su $\mathbb{C}$? È nilpotente?
3. Trova una matrice $x \in \mathfrak{b}_2$ le cui due parti appartengano entrambe a $\mathfrak{b}_2$ e siano entrambe non nulle.
:::
