---
title: Teorema di Schur
source: content/A2-advanced-linear-algebra/09-spectral/01-spec-schur.md
source_hash: "62b7ed23"
translator: agent
reviewed_by: ""
---

Il Capitolo 4 ha messo ogni operatore complesso in forma triangolare superiore (@thm:inv-triangularization), ma la base che ha fornito può essere lontana dall'essere ortonormale. In uno spazio con prodotto scalare vogliamo la forma triangolare in una base ortonormale. Quindi il cambio di base è una matrice unitaria, che conserva lunghezze e angoli. Issai Schur dimostrò nel 1909 che si possono sempre avere entrambe le cose [@schur1909].

## Il teorema

::: definition def:spec-schur-form (Forma di Schur)
Sia $A$ una matrice complessa $n \times n$. Una **forma di Schur** di $A$ è una matrice triangolare superiore $T$ tale che $A = QTQ^*$ per una matrice unitaria $Q$. La scomposizione $A = QTQ^*$ è una [scomposizione di Schur]{.idx} di $A$.
:::

::: lean def:spec-schur-form
:::

La diagonale di una forma di Schur contiene gli autovalori di $A$, ciascuno tante volte quanta è la sua molteplicità algebrica, perché $T$ è simile ad $A$.

::: theorem thm:spec-schur (Teorema di Schur)
Sia $T$ un operatore su uno spazio con prodotto scalare complesso $V$ di dimensione finita. Allora $V$ ammette una base ortonormale in cui la matrice di $T$ è triangolare superiore. Ogni matrice quadrata complessa ha una forma di Schur.
:::

::: proof
Per il @thm:inv-triangularization, $V$ ha una base $v_1, \dots, v_n$ in cui la matrice di $T$ è triangolare superiore. Ciò significa che ogni sottospazio $V_j = \operatorname{span}(v_1, \dots, v_j)$ è invariante per $T$. Applichiamo il processo di Gram-Schmidt (@alg:cip-gram-schmidt) a $v_1, \dots, v_n$. Otteniamo una base ortonormale $e_1, \dots, e_n$ con $\operatorname{span}(e_1, \dots, e_j) = V_j$ per ogni $j$. Allora $Te_j$ appartiene a $TV_j \subseteq V_j$, quindi $Te_j$ è una combinazione di $e_1, \dots, e_j$. Quindi la matrice di $T$ nella base $e$ è triangolare superiore. Per una matrice $A$, prendiamo come $T$ l'applicazione $x \mapsto Ax$ di $\mathbb{C}^n$ e chiamiamo $Q$ la matrice con colonne $e_1, \dots, e_n$. Allora $Q$ è unitaria e $Q^*AQ$ è triangolare superiore.
:::

::: lean thm:spec-schur
:::

La dimostrazione usa solo la bandiera $V_1 \subset \dots \subset V_n$ della @def:inv-flag. Gram-Schmidt conserva ogni sottospazio della bandiera, e una bandiera invariante fornisce una matrice triangolare in qualsiasi base che la rispetti.

::: example ex:spec-schur-2 (Una forma di Schur di ordine 2)
Sia $A = \begin{pmatrix} 1 & 1 \\ -1 & 3 \end{pmatrix}$. Il suo polinomio caratteristico è $\lambda^2 - 4\lambda + 4 = (\lambda - 2)^2$, e $A - 2I = \begin{pmatrix} -1 & 1 \\ -1 & 1 \end{pmatrix}$ ha l'autovettore $(1, 1)$. Poniamo $q_1 = (1, 1)/\sqrt2$ e completiamo la base con $q_2 = (-1, 1)/\sqrt2$. Allora $Aq_1 = 2q_1$, $Aq_2 = (0, 4)/\sqrt2$, e
$$ Q^*AQ = \begin{pmatrix} \langle q_1, Aq_1 \rangle & \langle q_1, Aq_2 \rangle \\ \langle q_2, Aq_1 \rangle & \langle q_2, Aq_2 \rangle \end{pmatrix} = \begin{pmatrix} 2 & 2 \\ 0 & 2 \end{pmatrix} . $$
La matrice $A$ non è diagonalizzabile, ma ha comunque una forma di Schur.
:::

Per una matrice di ordine 2 questo è tutto il metodo: si prende un autovettore unitario e lo si completa a una base ortonormale. Per matrici più grandi, la dimostrazione ripete il passo. Si prende un autovettore unitario $q_1$, lo si completa a una matrice unitaria $Q_1$ e si ottiene $Q_1^*AQ_1 = \begin{pmatrix} \lambda_1 & * \\ 0 & A_1 \end{pmatrix}$. Poi si continua con il blocco $A_1$ di ordine $n - 1$.

## Che cosa conserva la forma di Schur

Un cambio di base unitario conserva la norma di Frobenius. Poiché $\lVert A \rVert_F^2 = \operatorname{tr}(A^*A)$ e $(QTQ^*)^*(QTQ^*) = QT^*TQ^*$, le matrici $A^*A$ e $T^*T$ hanno la stessa traccia. Quindi
$$ \lVert A \rVert_F^2 = \sum_{j} |\lambda_j|^2 + \sum_{j < k} |t_{jk}|^2 . $$ {#eq:spec-schur-norm}
La diagonale contiene gli autovalori, e la parte sopra la diagonale misura quanto $A$ è lontana dall'essere diagonale in una base ortonormale. La @fig:spec-schur mostra una matrice casuale e la sua forma di Schur.

::: figure fig:spec-schur {fig=a2-spec-schur width=0.9}
Una matrice complessa casuale $A$ di ordine 6 e la sua forma di Schur $T$. L'intensità di una cella mostra il modulo dell'elemento, su una scala comune per entrambe. Le celle sotto la diagonale di $T$ sono nulle, e la diagonale (evidenziata) contiene gli autovalori, dal modulo maggiore al minore. La somma dei quadrati dei moduli è la stessa in entrambe le griglie.
:::

L'algoritmo QR dell'algebra lineare numerica calcola forme di Schur, e i programmi che trovano autovalori lo usano. C1 lo studia. Una matrice reale con autovalori reali ha una forma di Schur reale con $Q$ ortogonale, con la stessa dimostrazione su $\mathbb{R}$. Una matrice reale con autovalori fuori dall'asse reale non ha affatto una forma triangolare reale. La @sec:spec-real-normal tratta questo caso per le matrici normali.

::: check chk:spec-schur
Trova una forma di Schur di $A = \begin{pmatrix} 0 & 0 \\ 1 & 0 \end{pmatrix}$.
:::
