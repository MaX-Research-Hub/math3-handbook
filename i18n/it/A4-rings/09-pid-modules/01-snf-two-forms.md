---
title: Due forme di Smith, un teorema
source: content/A4-rings/09-pid-modules/01-snf-two-forms.md
source_hash: "a81993e5"
translator: agent
reviewed_by: ""
---

Cominciamo con due riduzioni dei volumi precedenti, affiancate. La prima è su $\mathbb{Q}[x]$, la seconda su $\mathbb{Z}$.

::: example ex:snf-two-reductions (Due riduzioni)
1. Sia $A = \begin{pmatrix} 2 & 1 \\ 0 & 2 \end{pmatrix}$, così che $xI - A = \begin{pmatrix} x - 2 & -1 \\ 0 & x - 2 \end{pmatrix}$ su $\mathbb{Q}[x]$. L'elemento di grado minimo è $-1$. Scambiamo le colonne, aggiungiamo $x - 2$ volte la riga $1$ alla riga $2$, aggiungiamo $x - 2$ volte la colonna $1$ alla colonna $2$ e cambiamo il segno della riga $1$:
$$ \begin{pmatrix} -1 & x - 2 \\ x - 2 & 0 \end{pmatrix} \to \begin{pmatrix} -1 & x - 2 \\ 0 & (x - 2)^2 \end{pmatrix} \to \begin{pmatrix} -1 & 0 \\ 0 & (x - 2)^2 \end{pmatrix} \to \begin{pmatrix} 1 & 0 \\ 0 & (x - 2)^2 \end{pmatrix} . $$
2. Sia $B = \begin{pmatrix} 4 & 6 \\ 6 & 4 \end{pmatrix}$ su $\mathbb{Z}$. L'elemento di valore assoluto minimo è $4$. La divisione dà $6 = 1 \cdot 4 + 2$, quindi sottraiamo la riga $1$ dalla riga $2$. Il resto $2$ è più piccolo di $4$, quindi scambiamo le righe. Poi sottraiamo $2$ volte la riga $1$ dalla riga $2$ e aggiungiamo la colonna $1$ alla colonna $2$:
$$ \begin{pmatrix} 4 & 6 \\ 2 & -2 \end{pmatrix} \to \begin{pmatrix} 2 & -2 \\ 4 & 6 \end{pmatrix} \to \begin{pmatrix} 2 & -2 \\ 0 & 10 \end{pmatrix} \to \begin{pmatrix} 2 & 0 \\ 0 & 10 \end{pmatrix} . $$
:::

La @fig:snf-two-forms mette i due risultati uno accanto all'altro. Nel primo caso $\mathbb{Q}[x]^2 / (xI - A)\mathbb{Q}[x]^2 \cong \mathbb{Q}[x]/((x - 2)^2)$, quindi il modulo $V_A$ del Capitolo 8 è ciclico, e $A$ è simile alla matrice compagna di $(x - 2)^2$. Nel secondo caso $\mathbb{Z}^2 / B\mathbb{Z}^2 \cong \mathbb{Z}/2 \oplus \mathbb{Z}/10$, un gruppo di ordine $20 = |\det B|$, come il Capitolo 8 ha trovato con l'@alg:modh-quotient-order.

::: figure fig:snf-two-forms {fig=a4-snf-two-forms width=0.9}
Una riduzione in due anelli. A sinistra: la matrice $xI - A$ su $\mathbb{Q}[x]$ e la sua forma normale di Smith $\operatorname{diag}(1, (x - 2)^2)$. A destra: la matrice intera $B$ e la sua forma normale di Smith $\operatorname{diag}(2, 10)$. Sotto ogni matrice c'è il modulo che la matrice presenta.
:::

Le due procedure usano gli stessi tre fatti sull'anello. Ogni elemento non nullo ha una dimensione: il grado di un polinomio, il valore assoluto di un intero. La divisione lascia un resto di dimensione minore. E un elemento invertibile, una costante non nulla o $\pm 1$, si può eliminare con una divisione, per rendere gli elementi diagonali monici o positivi. Queste sono le proprietà di un dominio euclideo (@def:ufd-euclidean). La tabella raccoglie le corrispondenze.

| | $\mathbb{Z}$ | $F[x]$ |
| --- | --- | --- |
| dimensione di $a \neq 0$ | $\lvert a \rvert$ | $\deg a$ |
| elementi invertibili | $\pm 1$ | costanti non nulle |
| associato scelto | $a > 0$ | $a$ monico |
| elementi irriducibili | primi $p$ | polinomi irriducibili |
| un modulo | un gruppo abeliano | uno spazio $V$ con un operatore $T$ |
| un modulo ciclico | $\mathbb{Z}/(d)$ | $F[x]/(d)$, una matrice compagna |
| presentazione | relazioni tra generatori | $xI - A$ |

Il capitolo dimostra il teorema una volta per ogni dominio a ideali principali. Un dominio a ideali principali non ha necessariamente la divisione con resto: per il Capitolo 4, $\mathbb{Z}[\tfrac{1 + \sqrt{-19}}{2}]$ è un dominio a ideali principali che non è euclideo. Al suo posto usiamo l'identità di Bézout, che vale in ogni dominio a ideali principali (@prop:ufd-pid-bezout). Per i domini euclidei $\mathbb{Z}$ e $F[x]$ l'algoritmo con la divisione resta il modo più veloce di calcolare.

## Matrici equivalenti

In questo capitolo $R$ è un dominio a ideali principali, salvo diversa indicazione. La definizione seguente funziona su ogni anello commutativo.

::: definition def:snf-equivalent (Matrici equivalenti)
Sia $R$ un anello commutativo. Due matrici $A$ e $B$ su $R$, entrambe $n \times k$, sono *equivalenti* quando $B = PAQ$ con $P$ e $Q$ matrici invertibili su $R$, di dimensioni $n \times n$ e $k \times k$.
:::

::: lean def:snf-equivalent
:::

L'equivalenza è una relazione di equivalenza, poiché le matrici invertibili di ogni dimensione formano un gruppo. Per la @prop:modh-free-matrices una matrice quadrata su $R$ è invertibile esattamente quando il suo determinante è un elemento invertibile di $R$. Per la @prop:modh-change-presentation matrici equivalenti presentano moduli isomorfi. Il viceversa è falso: la matrice $(2)$, di tipo $1 \times 1$, e la matrice $\operatorname{diag}(1, 2)$, di tipo $2 \times 2$, presentano entrambe $\mathbb{Z}/2$, e matrici di dimensioni diverse non sono mai equivalenti. La @sec:snf-uniqueness trova l'invariante corretto del modulo.

Le *operazioni elementari* sulle righe di una matrice su $R$ sono queste:

1. scambia due righe;
2. moltiplica una riga per un elemento invertibile di $R$;
3. aggiungi $c$ volte una riga a un'altra riga, per un certo $c \in R$.

Ciascuna di esse è un prodotto $EA$ con una matrice invertibile $E$, e le operazioni elementari sulle colonne sono prodotti $AE$. Quindi una sequenza di operazioni elementari trasforma $A$ in una matrice equivalente. Su un dominio a ideali principali serve un passo in più, che agisce su due righe alla volta. È il passo di Bézout della @sec:snf-smith.

::: check chk:snf-two-forms
1. Trova la forma normale di Smith di $xI - A$ su $\mathbb{Q}[x]$ per $A = \begin{pmatrix} 2 & 0 \\ 0 & 2 \end{pmatrix}$. Quale modulo presenta?
2. Trova la forma normale di Smith di $\begin{pmatrix} 6 & 4 \\ 4 & 6 \end{pmatrix}$ su $\mathbb{Z}$, e l'ordine del gruppo che la matrice presenta.
3. Dimostra che $\begin{pmatrix} 1 & 2 \\ 3 & 4 \end{pmatrix}$ e $\begin{pmatrix} 1 & 0 \\ 0 & 2 \end{pmatrix}$ sono equivalenti su $\mathbb{Z}$. Dimostra che su $\mathbb{Q}$ entrambe sono equivalenti alla matrice identità, e che su $\mathbb{Z}$ nessuna delle due lo è.
:::
