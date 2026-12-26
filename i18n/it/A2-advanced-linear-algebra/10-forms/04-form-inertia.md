---
title: Legge d'inerzia di Sylvester
source: content/A2-advanced-linear-algebra/10-forms/04-form-inertia.md
source_hash: "02477c71"
translator: agent
reviewed_by: ""
---

## La segnatura

Su $\mathbb{R}$, il @thm:form-orthogonal-basis assegna a ogni forma simmetrica una matrice diagonale $\operatorname{diag}(d_1, \dots, d_n)$. Dividendo $v_k$ per $\sqrt{|d_k|}$ per ogni $d_k \neq 0$ si ottengono tutti elementi uguali a $1$, $-1$ o $0$. Basi ortogonali diverse danno numeri $d_k$ diversi, come ha mostrato la @fig:form-congruence. La legge di Sylvester afferma che il numero di elementi di ciascun segno è lo stesso in ogni base ortogonale.

::: definition def:form-signature (Segnatura)
Sia $B$ una forma bilineare simmetrica su uno spazio reale di dimensione $n$, con matrice diagonale $\operatorname{diag}(d_1, \dots, d_n)$ in una qualche base ortogonale. Siano $n_+$, $n_-$ e $n_0$ il numero di elementi positivi, negativi e nulli tra i $d_k$. La coppia $(n_+, n_-)$ è la **segnatura** di $B$, , della sua forma quadratica e della sua matrice.
:::

::: lean def:form-signature
:::

La definizione ha senso solo dopo il teorema seguente.

::: theorem thm:form-sylvester (Legge d'inerzia di Sylvester)
Sia $Q$ una forma quadratica su uno spazio reale $V$ di dimensione $n$, e siano $v_1, \dots, v_n$ una base ortogonale con $Q(v_k) = d_k$. Allora $n_+$ è la massima dimensione di un sottospazio $U$ con $Q(u) > 0$ per ogni $u \neq 0$ in $U$. Analogamente $n_-$ è la massima dimensione di un sottospazio su cui $Q$ è definita negativa, e $n_0 = \dim \operatorname{rad} B$. Quindi i tre numeri non dipendono dalla base ortogonale.
:::

::: proof
Ordiniamo la base in modo che $d_1, \dots, d_p > 0$ e $d_{p+1}, \dots, d_n \le 0$. Per $u = \sum_k x_kv_k$ si ha $Q(u) = \sum_k d_kx_k^2$. Su $U = \operatorname{span}(v_1, \dots, v_p)$ questa quantità è positiva per $u \neq 0$, quindi la massima dimensione è almeno $p$. Ora sia $W$ un sottospazio su cui $Q$ è definita positiva, e sia $N = \operatorname{span}(v_{p+1}, \dots, v_n)$. Ogni $u$ in $N$ ha $Q(u) = \sum_{k > p} d_kx_k^2 \le 0$. Quindi $W \cap N = 0$, e
$$ \dim W \le n - \dim N = p . $$
Questo dimostra l'affermazione per $n_+$. Applicata a $-Q$, dà quella per $n_-$. In una base ortogonale il radicale è generato dai $v_k$ con $d_k = 0$, quindi $n_0 = \dim \operatorname{rad} B$.
:::

::: lean thm:form-sylvester
:::

La @fig:form-sylvester mostra due basi ortogonali per $x^2 - y^2$. Ognuna ha un vettore con $Q > 0$ e uno con $Q < 0$.

::: figure fig:form-sylvester {fig=a2-form-sylvester width=0.6}
Le regioni $Q > 0$ (a colori) e $Q < 0$ (in grigio) di $Q(x, y) = x^2 - y^2$, separate dalle rette isotrope $y = \pm x$. In nero: la base canonica. A colori: la base $w_1 = (2, 1)$, $w_2 = (1, 2)$, che è ortogonale rispetto a $B$, con $Q(w_1) = 3$ e $Q(w_2) = -3$. I due vettori sono immagini simmetriche rispetto alla retta $y = x$. Ogni base ortogonale ha un vettore in ciascuna regione.
:::

::: theorem thm:form-real-classification (Matrici simmetriche reali a meno di congruenza) {lean="none: Mathlib has the equivalence of a real quadratic form with a sum of squares with weights 1, minus 1 and 0, but not the matrix form up to congruence"}
Ogni matrice simmetrica reale $A$ è congruente a una e una sola matrice della forma
$$ \begin{pmatrix} I_{n_+} & & \\ & -I_{n_-} & \\ & & 0 \end{pmatrix} . $$
Quindi due matrici simmetriche reali $n \times n$ sono congruenti esattamente quando hanno la stessa segnatura. Il rango è $n_+ + n_-$.
:::

::: proof
Il @thm:form-orthogonal-basis e il riscalamento visto sopra danno una matrice di questo tipo. Due matrici di questo tipo con segnature diverse non sono congruenti per il @thm:form-sylvester. La congruenza è una relazione di equivalenza, quindi due matrici con la stessa segnatura sono congruenti alla stessa forma normale, e quindi tra loro.
:::

Quindi le matrici simmetriche reali $n \times n$ si suddividono in $(n + 1)(n + 2)/2$ classi, una per ogni coppia $(n_+, n_-)$ con $n_+ + n_- \le n$. La @fig:form-signature-table mostra le 10 classi per $n = 3$.

::: figure fig:form-signature-table {fig=a2-form-signature-table width=0.7}
Le classi delle forme quadratiche reali in tre variabili, un punto nel piano $(n_+, n_-)$ per ogni segnatura. I punti su una stessa diagonale hanno lo stesso rango $n_+ + n_-$. A colori: le quattro classi non degeneri, di rango 3. L'etichetta di ogni punto è una forma di quella classe, come $x^2 + y^2 - z^2$ per $(2, 1)$.
:::

## Tre modi per calcolare la segnatura

Il teorema spettrale fornisce il primo modo. Una matrice simmetrica reale $A$ si scrive come $A = ODO^{\mathsf T}$ con $O$ ortogonale e $D$ diagonale degli autovalori (@thm:spectral-real). Poiché $O^{\mathsf T} = O^{-1}$, questa è anche una congruenza. Quindi $n_+$ e $n_-$ contano gli autovalori positivi e negativi, ciascuno tante volte quanto la sua molteplicità. La matrice dell'@ex:form-elimination ha autovalori $-0.516$, $0.171$ e $11.34$, quindi la sua segnatura è $(2, 1)$. I pivot $1$, $-3$ e $\frac13$ danno la stessa risposta, con molto meno lavoro. Questo è il secondo modo, e non richiede radici quadrate né iterazioni. L'aritmetica esatta su $\mathbb{Q}$ dà la segnatura esatta di una matrice a coefficienti razionali.

La funzione Go `Inertia` esegue l'@alg:form-inertia su $\mathbb{Q}$ e conta i segni dei pivot. I test confrontano i conteggi con i segni degli autovalori dal metodo di Jacobi del Capitolo 9, per matrici a coefficienti interi casuali di ordine fino a 12.

Il terzo modo usa i minori principali di guida $D_k = \det A_k$ dei blocchi $k \times k$ in alto a sinistra. Se ogni $D_k \neq 0$, non è necessaria alcuna correzione, i pivot sono $d_k = D_k/D_{k-1}$ con $D_0 = 1$, e $n_-$ è il numero di cambi di segno nella successione $1, D_1, \dots, D_n$ (@exr:form-jacobi-minors). Quando tutti i $D_k$ sono positivi, questo è il criterio per le matrici definite positive di A1 (@thm:positive-definite-tests). Per $A = \begin{pmatrix} a & 1 \\ 1 & c \end{pmatrix}$ i minori sono $a$ e $ac - 1$, e la @fig:form-signature-regions mostra le tre regioni che essi determinano.

::: figure fig:form-signature-regions {fig=a2-form-signature-regions width=0.6}
La segnatura di $ax^2 + 2xy + cy^2$, con matrice $\begin{pmatrix} a & 1 \\ 1 & c \end{pmatrix}$, in funzione di $a$ e $c$. A colori: $(2, 0)$, definita positiva. In grigio scuro: $(0, 2)$, definita negativa. In bianco: $(1, 1)$. Sull'iperbole $ac = 1$ (in nero) la forma è degenere, con segnatura $(1, 0)$ sul ramo destro e $(0, 1)$ sul ramo sinistro.
:::

La @fig:form-signature-regions mostra che la segnatura è costante su regioni di matrici e cambia solo dove il determinante è nullo. Piccole variazioni negli elementi di una forma non degenere non ne cambiano la segnatura (@exr:form-signature-stable).

::: check chk:form-inertia
Trova la segnatura di $Q(x) = x_1^2 + 4x_1x_2 + x_2^2 + 2x_3^2$ mediante eliminazione simmetrica, e verificala con gli autovalori.
:::
