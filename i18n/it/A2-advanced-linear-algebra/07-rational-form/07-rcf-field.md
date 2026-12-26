---
title: La similitudine non dipende dal campo
source: content/A2-advanced-linear-algebra/07-rational-form/07-rcf-field.md
source_hash: "2d1843e7"
translator: agent
reviewed_by: ""
---

Una matrice reale è anche una matrice complessa. Due matrici reali possono essere simili su $\mathbb{C}$, con una matrice complessa $S$. Sono simili su $\mathbb{R}$, con una $S$ reale? La forma di Jordan non può rispondere direttamente a questa domanda, poiché vive su $\mathbb{C}$. I fattori invarianti rispondono subito.

::: theorem thm:rcf-field-independent (La similitudine non dipende dal campo)
Siano $F \subseteq K$ campi, e siano $A$ e $B$ matrici $n \times n$ su $F$.

1. I fattori invarianti di $A$ su $K$ sono i suoi fattori invarianti su $F$.
2. Se $A$ e $B$ sono simili su $K$, allora sono simili su $F$.
3. Il polinomio minimo di $A$ è lo stesso su $F$ e su $K$.
:::

::: proof
1. Eseguiamo l'@alg:rcf-smith su $xI - A$ in $F[x]$. Ogni operazione è anche un'operazione elementare su $K[x]$, poiché $F[x] \subseteq K[x]$. Il risultato è una matrice in forma di Smith, con elementi in $F[x]$, che è equivalente a $xI - A$ su $K[x]$. Per l'unicità nel @thm:rcf-smith-form su $K$, è la forma di Smith su $K$.
2. Se $A$ e $B$ sono simili su $K$, hanno gli stessi fattori invarianti su $K$ per il @thm:rcf-similarity su $K$. Per la parte 1, hanno gli stessi fattori invarianti su $F$. Per il @thm:rcf-similarity su $F$, sono simili su $F$.
3. $m_A$ è l'ultimo fattore invariante, per il @thm:rcf-rational-form.
:::

::: lean thm:rcf-field-independent
:::

La dimostrazione non costruisce mai una matrice $S$ su $F$ a partire dalla matrice su $K$. Confronta invarianti che entrambi i campi calcolano nello stesso modo. Una dimostrazione diretta per $F = \mathbb{R}$ e $K = \mathbb{C}$ è comunque possibile: si scrive $S = S_1 + i S_2$ con $S_1, S_2$ reali, e si trova un numero reale $t$ tale che $S_1 + t S_2$ sia invertibile.

::: example ex:rcf-field-rotation (Due rotazioni di un quarto di giro)
Sia $A = \begin{bmatrix} 0 & -1 \\ 1 & 0 \end{bmatrix}$ e $B = \begin{bmatrix} 1 & -2 \\ 1 & -1 \end{bmatrix}$. Su $\mathbb{C}$, entrambe hanno autovalori $i$ e $-i$, quindi entrambe sono simili a $\operatorname{diag}(i, -i)$, e sono simili tra loro. Su $\mathbb{Q}$, entrambe hanno $\chi = x^2 + 1$ e nessun autovalore. Poiché $\chi$ ha grado $2$ e nessuna radice, $m = \chi$, quindi ciascuna ha l'unico fattore invariante $x^2 + 1$. Quindi $A$ e $B$ sono simili su $\mathbb{Q}$. Il vettore ciclico $e_1$ di $B$ dà $S = [e_1 \; Be_1] = \begin{bmatrix} 1 & 1 \\ 0 & 1 \end{bmatrix}$ con $S^{-1} B S = C(x^2 + 1) = A$.
:::

Quindi la domanda «$A$ e $B$ sono simili?» ha una sola risposta, nel campo più piccolo che contiene i loro elementi. Per matrici a elementi interi questo campo è $\mathbb{Q}$, dove l'aritmetica è esatta. È per questo che il pacchetto `examples/A2/smith` lavora su $\mathbb{Q}$ e non sui numeri in virgola mobile. La Sezione 6.6 ha mostrato che i numeri in virgola mobile non danno la forma di Jordan in modo affidabile. La forma canonica razionale può essere calcolata esattamente su $\mathbb{Q}$, a partire dagli elementi di $A$.

Il @thm:rcf-field-independent spiega anche un fatto del Capitolo 6. Una matrice reale e la sua forma di Jordan reale (@def:jor-real-form) sono simili su $\mathbb{C}$, poiché hanno la stessa forma di Jordan complessa. Quindi sono simili su $\mathbb{R}$.

::: example ex:rcf-field-finite (Una matrice su $\mathbb{F}_2$)
Su $\mathbb{F}_2$, sia $A = \begin{bmatrix} 1 & 1 \\ 1 & 0 \end{bmatrix}$. Allora $\chi_A = x^2 + x + 1$, che non ha radici in $\mathbb{F}_2$: $0 + 0 + 1 = 1$ e $1 + 1 + 1 = 1$. Quindi $x^2 + x + 1$ è irriducibile, $m_A = \chi_A$, e la forma canonica razionale è $C(x^2 + x + 1) = \begin{bmatrix} 0 & 1 \\ 1 & 1 \end{bmatrix}$, poiché $-1 = 1$ in $\mathbb{F}_2$. La forma di Jordan di $A$ richiede il campo $\mathbb{F}_4$, dove $x^2 + x + 1$ ha due radici. La forma canonica razionale resta in $\mathbb{F}_2$.
:::

Quello che cambia con il campo è la fattorizzazione dei fattori invarianti. Quindi i divisori elementari dipendono dal campo (@pit:rcf-elementary-field), e la forma di Jordan esiste solo su un campo in cui $\chi_A$ si spezza. I fattori invarianti sono la parte della struttura che ogni campo vede.

::: check chk:rcf-field
1. Due matrici su $\mathbb{Q}$ hanno la stessa forma di Jordan su $\mathbb{C}$. Sono simili su $\mathbb{Q}$?
2. La matrice $\begin{bmatrix} 0 & 2 \\ 1 & 0 \end{bmatrix}$ è simile su $\mathbb{R}$ a $\operatorname{diag}(\sqrt{2}, -\sqrt{2})$? È simile su $\mathbb{Q}$ a una matrice diagonale su $\mathbb{Q}$?
:::
