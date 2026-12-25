---
title: L'esponenziale risolve il sistema
source: content/N4-ordinary-differential-equations/02-linear-systems/02-lsys-exponential.md
source_hash: "1e46143e"
translator: agent
reviewed_by: ""
---

A1 ha definito l'esponenziale di una matrice quadrata mediante la serie $e^A = \sum_{k \ge 0} A^k/k!$ (@def:matrix-exponential) e ha dimostrato nel @thm:linear-ode che $e^{tA}\mathbf{x}_0$ è l'unica soluzione di $\mathbf{x}' = A\mathbf{x}$ con $\mathbf{x}(0) = \mathbf{x}_0$. Quella dimostrazione usava la convergenza elemento per elemento e la derivata delle serie di potenze. Questa sezione riporta la dimostrazione con le norme. La norma rende brevi le stime, e le stesse stime tornano nei Capitoli 4 e 5.

## Convergenza nella norma operatore

Diamo a $\mathbb{R}^n$ la norma euclidea e alle matrici $n \times n$ la norma operatore $\lVert A \rVert$ della @def:operator-norm. Per la @prop:rn-operator-norm-rules, $\lVert AB \rVert \le \lVert A \rVert \lVert B \rVert$, quindi $\lVert A^k \rVert \le \lVert A \rVert^k$ per ogni $k$. Allora
$$ \sum_{k = 0}^{\infty} \Big\lVert \frac{A^k}{k!} \Big\rVert \le \sum_{k = 0}^{\infty} \frac{\lVert A \rVert^k}{k!} = e^{\lVert A \rVert} , $$
quindi la serie di $e^A$ converge assolutamente. Lo spazio delle matrici $n \times n$ ha dimensione finita, quindi è completo rispetto a ogni norma, e per il @thm:nsp-absolute-series la serie converge, con
$$ \lVert e^A \rVert \le e^{\lVert A \rVert} . $$ {#eq:lsys-exp-bound}
Una successione di matrici converge nella norma operatore esattamente quando converge elemento per elemento, quindi questa è la matrice di A1.

::: lemma lem:lsys-exp-commute (L'esponenziale di una somma)
Se $AB = BA$, allora $e^{A + B} = e^A e^B$.
:::

::: proof
Poiché $A$ e $B$ commutano, la formula binomiale vale: $(A + B)^k = \sum_{j = 0}^{k} \binom{k}{j} A^j B^{k - j}$. Quindi
$$ \frac{(A + B)^k}{k!} = \sum_{j = 0}^{k} \frac{A^j}{j!} \cdot \frac{B^{k - j}}{(k - j)!} , $$
e $\sum_k (A + B)^k/k!$ è il prodotto di Cauchy delle due serie $\sum_j A^j/j!$ e $\sum_m B^m/m!$. Entrambe convergono assolutamente. La dimostrazione del @thm:cauchy-product funziona senza modifiche per serie assolutamente convergenti di matrici, con la norma al posto del valore assoluto e $\lVert XY \rVert \le \lVert X \rVert \lVert Y \rVert$ al posto di $|xy| = |x||y|$. Quindi il prodotto di Cauchy converge al prodotto delle somme, $e^A e^B$.
:::

::: lean lem:lsys-exp-commute
:::

Per ogni $s$ e $t$ le matrici $sA$ e $tA$ commutano, quindi il lemma dà
$$ e^{(s + t)A} = e^{sA} e^{tA}, \qquad e^{tA} e^{-tA} = e^{0} = I . $$ {#eq:lsys-group}
Quindi ogni $e^{tA}$ è invertibile, con inversa $e^{-tA}$. La famiglia $t \mapsto e^{tA}$ trasforma somme di tempi in prodotti di matrici, come $e^{ta}$ fa per i numeri. Il @pit:dyn-exp-sum ha mostrato che il lemma non vale senza $AB = BA$.

## La derivata

::: proposition prop:lsys-exp-derivative (La derivata di $e^{tA}$)
Per ogni matrice reale $A$ di dimensione $n \times n$, la funzione $t \mapsto e^{tA}$ è derivabile su $\mathbb{R}$, e
$$ \frac{d}{dt} e^{tA} = A e^{tA} = e^{tA} A . $$
:::

::: proof
La serie di $e^{hA}$ dà
$$ \Big\lVert e^{hA} - I - hA \Big\rVert \le \sum_{k = 2}^{\infty} \frac{|h|^k \lVert A \rVert^k}{k!} \le \frac{(|h| \lVert A \rVert)^2}{2} e^{|h| \lVert A \rVert} , $$
poiché $1/k! \le 1/(2 \cdot (k - 2)!)$ per $k \ge 2$. Dividiamo per $|h|$: il rapporto $(e^{hA} - I)/h$ tende ad $A$ per $h \to 0$. Per l'@eq:lsys-group,
$$ \frac{e^{(t + h)A} - e^{tA}}{h} = e^{tA} \, \frac{e^{hA} - I}{h} = \frac{e^{hA} - I}{h} \, e^{tA} , $$
e i membri destri tendono a $e^{tA}A$ e $Ae^{tA}$. La moltiplicazione per la matrice fissa $e^{tA}$ è continua, quindi i limiti esistono e sono uguali.
:::

::: lean prop:lsys-exp-derivative
:::

## Esistenza e unicità

::: theorem thm:lsys-exp-solution (La soluzione di $\mathbf{x}' = A\mathbf{x}$)
Sia $A$ una matrice reale $n \times n$, $t_0 \in \mathbb{R}$ e $\mathbf{x}_0 \in \mathbb{R}^n$. La funzione
$$ \mathbf{x}(t) = e^{(t - t_0)A} \mathbf{x}_0 $$ {#eq:lsys-exp-solution}
risolve $\mathbf{x}' = A\mathbf{x}$ su $\mathbb{R}$ con $\mathbf{x}(t_0) = \mathbf{x}_0$. Su ogni intervallo $J$ che contiene $t_0$, è l'unica soluzione con questo dato iniziale.
:::

::: proof
Per la @prop:lsys-exp-derivative e la regola della catena, $\mathbf{x}'(t) = Ae^{(t - t_0)A}\mathbf{x}_0 = A\mathbf{x}(t)$, e $\mathbf{x}(t_0) = I\mathbf{x}_0 = \mathbf{x}_0$.

Sia $\mathbf{y}$ una soluzione su $J$ con $\mathbf{y}(t_0) = \mathbf{x}_0$, e poniamo $\mathbf{z}(t) = e^{-(t - t_0)A}\mathbf{y}(t)$. La regola del prodotto vale per una funzione matriciale per una funzione vettoriale, con i fattori nel loro ordine, poiché ogni elemento è una somma di prodotti di funzioni reali. Quindi
$$ \mathbf{z}'(t) = -Ae^{-(t - t_0)A}\mathbf{y}(t) + e^{-(t - t_0)A}A\mathbf{y}(t) = \mathbf{0} , $$
perché $A$ commuta con $e^{-(t - t_0)A}$. Ogni elemento di $\mathbf{z}$ ha derivata $0$ sull'intervallo $J$, quindi $\mathbf{z}$ è costante, $\mathbf{z}(t) = \mathbf{z}(t_0) = \mathbf{x}_0$. Moltiplichiamo per $e^{(t - t_0)A}$: $\mathbf{y}(t) = \mathbf{x}(t)$.
:::

::: lean thm:lsys-exp-solution
:::

La dimostrazione non richiede né il teorema di Picard e Lindelöf né una costante di Lipschitz, e dà qualcosa in più di quel teorema: la soluzione esiste per ogni $t$. Un sistema non lineare può perdere le soluzioni in tempo finito, come fa $y' = y^2$, e il Capitolo 3 studia quando ciò accade. Un sistema lineare no: per l'@eq:lsys-exp-bound, $\lVert \mathbf{x}(t) \rVert \le e^{|t - t_0| \lVert A \rVert} \lVert \mathbf{x}_0 \rVert$, quindi una soluzione cresce al massimo esponenzialmente.

::: corollary cor:lsys-solution-space (Lo spazio delle soluzioni)
Le soluzioni di $\mathbf{x}' = A\mathbf{x}$ su $\mathbb{R}$ formano uno spazio vettoriale di dimensione $n$. Per ogni $t_0$, l'applicazione che manda una soluzione $\mathbf{x}$ nel suo valore $\mathbf{x}(t_0)$ è un isomorfismo su $\mathbb{R}^n$.
:::

::: proof
L'applicazione è lineare. Per il @thm:lsys-exp-solution è suriettiva, poiché $e^{(t - t_0)A}\mathbf{x}_0$ ha valore $\mathbf{x}_0$, ed è iniettiva, poiché una soluzione con valore $\mathbf{0}$ in $t_0$ è la soluzione nulla.
:::

Le colonne di $e^{tA}$ sono le soluzioni con valori iniziali $\mathbf{e}_1, \dots, \mathbf{e}_n$ in $t = 0$. Formano una base dello spazio delle soluzioni, e $e^{tA}$ è la soluzione dell'equazione matriciale $X' = AX$ con $X(0) = I$. Qualunque altra matrice $X(t)$ le cui colonne siano $n$ soluzioni indipendenti è $X(t) = e^{tA}X(0)$, per il teorema applicato a ogni colonna. Il Capitolo 5 chiama una simile matrice una matrice fondamentale e la usa per i sistemi a coefficienti variabili.

Per la @prop:jor-det-exp, $\det e^{tA} = e^{t \operatorname{tr} A}$. L'applicazione $\mathbf{x}_0 \mapsto e^{tA}\mathbf{x}_0$ manda le soluzioni al tempo $0$ in quelle al tempo $t$, e moltiplica tutti i volumi per $e^{t \operatorname{tr} A}$. Un sistema con traccia $0$ conserva i volumi. Il Capitolo 4 dimostra la stessa cosa per i sistemi non lineari, con la divergenza del campo al posto della traccia.

::: pitfall pit:lsys-variable-coefficients
Per una sola equazione $x' = a(t)x$, la soluzione è $e^{\int_0^t a} x_0$. Per un sistema con matrice variabile, l'analoga formula $e^{B(t)}\mathbf{x}_0$ con $B(t) = \int_0^t A(s) \, ds$ in generale è falsa. Prendi $A(t) = \begin{bmatrix} 1 & t \\ 0 & 0 \end{bmatrix}$ e $\mathbf{x}_0 = (0, 1)$. Il sistema è $x_1' = x_1 + t x_2$, $x_2' = 0$, con soluzione $x_2 = 1$ e $x_1 = e^t - 1 - t$. Qui $B(t) = \begin{bmatrix} t & t^2/2 \\ 0 & 0 \end{bmatrix}$ soddisfa $B^2 = tB$, quindi $e^{B(t)} = I + \frac{e^t - 1}{t} B(t)$, e il suo valore in $\mathbf{x}_0$ ha prima componente $t(e^t - 1)/2$. In $t = 1$ le due prime componenti sono $0.718$ e $0.859$. La formula non funziona perché $A(t)$ e $B(t)$ non commutano. Il Capitolo 5 tratta i coefficienti variabili.
:::

::: check chk:lsys-exponential
1. Calcola $e^{tA}$ per $A = \begin{bmatrix} 0 & 1 \\ 0 & 0 \end{bmatrix}$ dalla serie, e verifica che $\frac{d}{dt}e^{tA} = Ae^{tA}$.
2. Dimostra che $\lVert e^{tA}\mathbf{x}_0 \rVert \ge e^{-|t| \lVert A \rVert} \lVert \mathbf{x}_0 \rVert$. Una soluzione non nulla di $\mathbf{x}' = A\mathbf{x}$ può mai raggiungere $\mathbf{0}$?
3. Se $\operatorname{tr} A = 0$, quanto vale $\det e^{tA}$?
:::
