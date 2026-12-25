---
title: Matrici definite positive
source: content/A1-linear-algebra/12-symmetric/04-positive-definite.md
source_hash: "9c9b3879"
translator: agent
reviewed_by: ""
---

La conca della @fig:quadratic-surfaces sale in ogni direzione dal suo punto più basso, in $\mathbf{0}$. La sua energia è positiva in ogni punto diverso da $\mathbf{0}$. Matrici di questo tipo compaiono ogni volta che un problema chiede un minimo.

::: definition def:positive-definite (Matrice definita positiva)
Una matrice simmetrica $A$ è **definita positiva** quando $\mathbf{x}^{\mathsf T}A\mathbf{x} > 0$ per ogni vettore $\mathbf{x} \neq \mathbf{0}$.
:::

::: definition def:positive-semidefinite (Matrice semidefinita positiva)
Una matrice simmetrica $A$ è **semidefinita positiva** quando $\mathbf{x}^{\mathsf T}A\mathbf{x} \ge 0$ per ogni vettore $\mathbf{x}$.
:::

Le espressioni definita negativa e semidefinita negativa hanno lo stesso significato con le disuguaglianze invertite, cioè $-A$ è definita positiva o semidefinita positiva. Una matrice simmetrica la cui energia assume entrambi i segni è [indefinita]{.idx}. Per esempio, $\begin{bmatrix} 2 & 1 \\ 1 & 2 \end{bmatrix}$ è definita positiva: $2x^2 + 2xy + 2y^2 = x^2 + y^2 + (x + y)^2$ è positiva tranne che per $x = y = 0$. La matrice $\begin{bmatrix} 1 & 1 \\ 1 & 1 \end{bmatrix}$ è semidefinita positiva ma non definita positiva, poiché $(x + y)^2$ è 0 in $(1, -1)$. La matrice $\begin{bmatrix} 1 & 2 \\ 2 & 1 \end{bmatrix}$ è indefinita: la sua energia è 6 in $(1, 1)$ e $-2$ in $(1, -1)$. Avere gli elementi positivi non basta per essere definita positiva.

## Cinque test

La definizione riguarda infiniti vettori $\mathbf{x}$. Il teorema seguente la sostituisce con test che si fanno in un numero finito di passi. Per una matrice $A$ di dimensione $n$, sia $A_k$ il blocco $k \times k$ in alto a sinistra, cioè la matrice delle prime $k$ righe e colonne. I determinanti $\det A_1, \dots, \det A_n$ sono i [minori principali di guida]{.idx} di $A$.

::: theorem thm:positive-definite-tests (Test per una matrice definita positiva)
Per una matrice simmetrica reale $A$, $n \times n$, le seguenti condizioni sono equivalenti.

1. Energia: $\mathbf{x}^{\mathsf T}A\mathbf{x} > 0$ per ogni $\mathbf{x} \neq \mathbf{0}$.
2. Autovalori: tutti gli autovalori di $A$ sono positivi.
3. Fattori: $A = R^{\mathsf T}R$ per qualche matrice $R$, eventualmente rettangolare, con colonne indipendenti.
4. Minori: $\det A_k > 0$ per $k = 1, \dots, n$.
5. Pivot: l'eliminazione senza scambi di righe trova $n$ pivot, tutti positivi.
:::

::: proof
Dimostriamo $1 \Rightarrow 2 \Rightarrow 3 \Rightarrow 1$, e poi $1 \Rightarrow 4 \Rightarrow 5 \Rightarrow 1$.

$1 \Rightarrow 2$. Sia $A\mathbf{q} = \lambda\mathbf{q}$ con $\mathbf{q}$ versore reale (@thm:symmetric-real-eigenvalues). Allora $0 < \mathbf{q}^{\mathsf T}A\mathbf{q} = \lambda\, \mathbf{q}^{\mathsf T}\mathbf{q} = \lambda$.

$2 \Rightarrow 3$. Sia $A = Q\Lambda Q^{\mathsf T}$, e sia $\sqrt\Lambda$ la matrice diagonale con elementi $\sqrt{\lambda_k}$, che esistono poiché $\lambda_k > 0$. Poniamo $R = \sqrt\Lambda\, Q^{\mathsf T}$. Allora $R^{\mathsf T}R = Q\sqrt\Lambda\sqrt\Lambda Q^{\mathsf T} = A$. La matrice $R$ è prodotto di due matrici invertibili, quindi le sue colonne sono indipendenti.

$3 \Rightarrow 1$. Per l'@eq:transpose-dot, $\mathbf{x}^{\mathsf T}R^{\mathsf T}R\mathbf{x} = (R\mathbf{x}) \cdot (R\mathbf{x}) = \|R\mathbf{x}\|^2$. Per $\mathbf{x} \neq \mathbf{0}$ il vettore $R\mathbf{x}$ è una combinazione delle colonne indipendenti di $R$ con coefficienti non tutti nulli, quindi $R\mathbf{x} \neq \mathbf{0}$ e $\|R\mathbf{x}\|^2 > 0$.

$1 \Rightarrow 4$. Sia $\mathbf{z} \in \mathbb{R}^k$ non nullo, e sia $\mathbf{x} \in \mathbb{R}^n$ il vettore $\mathbf{z}$ seguito da $n - k$ zeri. Allora $\mathbf{z}^{\mathsf T}A_k\mathbf{z} = \mathbf{x}^{\mathsf T}A\mathbf{x} > 0$. Quindi $A_k$ supera il test 1, e quindi il test 2: i suoi autovalori sono positivi. Con la sua decomposizione spettrale $A_k = Q\Lambda Q^{\mathsf T}$, la regola del prodotto dà $\det A_k = \det\Lambda$, il prodotto degli autovalori di $A_k$, che è positivo.

$4 \Rightarrow 5$. Supponiamo che l'eliminazione senza scambi abbia trovato i pivot $d_1, \dots, d_{k-1}$, tutti non nulli. Questi passi hanno usato solo multipli delle righe $1, \dots, k - 1$ aggiunti alle righe inferiori, quindi le prime $k$ righe e colonne della matrice corrente sono proprio quello che gli stessi passi producono a partire da $A_k$. Quel blocco $k \times k$ è triangolare superiore, con diagonale $d_1, \dots, d_k$, e aggiungere multipli di righe non cambia i determinanti (@thm:det-elimination). Quindi $\det A_k = d_1d_2\cdots d_k$, e
$$ d_k = \frac{\det A_k}{\det A_{k-1}} , $$ {#eq:pivot-minors}
con $\det A_0 = 1$. Se tutti i minori soddisfano $\det A_k > 0$, ogni $d_k$ è positivo, e per induzione su $k$ l'eliminazione non ha mai bisogno di uno scambio.

$5 \Rightarrow 1$. L'eliminazione senza scambi dà $A = LU$ con $L$ triangolare inferiore con tutti 1 sulla diagonale e $U$ triangolare superiore con i pivot $d_k$ sulla diagonale (@thm:lu). Sia $D$ la matrice diagonale dei pivot e $U = DM$, dove $M$ è triangolare superiore con tutti 1 sulla diagonale. Allora $A = LDM$ e, poiché $A = A^{\mathsf T}$, anche $A = M^{\mathsf T}DL^{\mathsf T}$. Da $LDM = M^{\mathsf T}DL^{\mathsf T}$ si ottiene $(M^{\mathsf T})^{-1}LD = DL^{\mathsf T}M^{-1}$. Il membro di sinistra è triangolare inferiore e quello di destra è triangolare superiore, quindi entrambi sono diagonali. La diagonale del membro di sinistra è $D$, quindi $(M^{\mathsf T})^{-1}LD = D$, da cui $L = M^{\mathsf T}$ poiché $D$ è invertibile. Quindi
$$ A = LDL^{\mathsf T} , \qquad \mathbf{x}^{\mathsf T}A\mathbf{x} = (L^{\mathsf T}\mathbf{x})^{\mathsf T}D(L^{\mathsf T}\mathbf{x}) = \sum_{k=1}^n d_k\, (L^{\mathsf T}\mathbf{x})_k^2 . $$ {#eq:ldlt}
Per $\mathbf{x} \neq \mathbf{0}$ il vettore $L^{\mathsf T}\mathbf{x}$ non è nullo, poiché $L^{\mathsf T}$ è invertibile, e ogni $d_k > 0$. Quindi la somma è positiva.
:::

::: lean thm:positive-definite-tests
:::

La scomposizione dell'@eq:ldlt merita di essere ricordata. Per una matrice simmetrica che non richiede scambi di righe, i moltiplicatori dell'eliminazione danno già il fattore superiore: $U = DL^{\mathsf T}$. L'@eq:ldlt scrive anche l'energia come somma di quadrati con i pivot come coefficienti, che è quello che il [completamento del quadrato]{.idx} fa a mano. Per esempio, $2x^2 + 2xy + 2y^2 = 2(x + \tfrac12 y)^2 + \tfrac32 y^2$ ha i pivot 2 e $\tfrac32$ e il moltiplicatore $\tfrac12$.

::: example ex:sym-second-difference (La matrice delle differenze seconde)
La matrice $K = \begin{bmatrix} 2 & -1 & 0 \\ -1 & 2 & -1 \\ 0 & -1 & 2 \end{bmatrix}$ dell'@eq:det-second-difference supera tutti e cinque i test.

1. Energia: $\mathbf{x}^{\mathsf T}K\mathbf{x} = 2x_1^2 + 2x_2^2 + 2x_3^2 - 2x_1x_2 - 2x_2x_3 = x_1^2 + (x_2 - x_1)^2 + (x_3 - x_2)^2 + x_3^2$. È 0 solo quando $x_1 = 0$, $x_2 = x_1$, $x_3 = x_2$, cioè per $\mathbf{x} = \mathbf{0}$.
2. Autovalori: $2 - \sqrt2$, $2$ e $2 + \sqrt2$, con autovettori $(1, \sqrt2, 1)$, $(1, 0, -1)$ e $(1, -\sqrt2, 1)$.
3. Fattori: la somma di quadrati nel test 1 è $\|R\mathbf{x}\|^2$ per la matrice delle differenze $4 \times 3$ $R$ con righe $(1, 0, 0)$, $(-1, 1, 0)$, $(0, -1, 1)$ e $(0, 0, -1)$. Le sue colonne sono indipendenti, e $R^{\mathsf T}R = K$.
4. Minori: $\det K_1 = 2$, $\det K_2 = 3$, $\det K_3 = 4$.
5. Pivot: $2$, $\tfrac32$, $\tfrac43$, cioè i rapporti $\tfrac21$, $\tfrac32$, $\tfrac43$ dell'@eq:pivot-minors.
:::

Quale test conviene usare? Per una matrice $2 \times 2$ $\begin{bmatrix} a & b \\ b & c \end{bmatrix}$ il test dei minori è il più rapido: $a > 0$ e $ac - b^2 > 0$. Per una matrice grande, il test 5 nella forma della fattorizzazione di Cholesky della @sec:cholesky è il metodo che usano i programmi, con un costo di circa $n^3/3$ operazioni. Il test 3 è quello per le dimostrazioni: una matrice della forma $R^{\mathsf T}R$, come la matrice $A^{\mathsf T}A$ dell'@ex:gram, è semidefinita positiva, e definita positiva quando le colonne di $R$ sono indipendenti (@exr:sym-ata). Il test 1 è la definizione, ed è utile per dimostrare che una somma di matrici definite positive è definita positiva (@exr:sym-sum-pd).

Per una matrice semidefinita positiva, i test 1, 2 e 3 valgono con «$\ge 0$» al posto di «$> 0$» e con una $R$ qualsiasi nel test 3, con le stesse dimostrazioni. Il test 4 non si estende: la matrice $\begin{bmatrix} 0 & 0 \\ 0 & -1 \end{bmatrix}$ ha i minori principali di guida 0 e 0, e la sua energia $-y^2$ è negativa. L'@exr:sym-sylvester-semidefinite dà il criterio corretto.

::: pitfall pit:sym-minors-negative
Per una matrice definita negativa i minori principali di guida non sono tutti negativi. I segni si alternano: $\det A_k$ ha il segno di $(-1)^k$, poiché $\det(-B_k) = (-1)^k\det B_k$ per la matrice definita positiva $B = -A$. Per esempio $-I$ di dimensione 2 ha i minori $-1$ e $1$.
:::

## La conca

Una matrice definita positiva dà un problema di minimo con esattamente una soluzione. Sia $A$ definita positiva, e sia
$$ f(\mathbf{x}) = \tfrac12\mathbf{x}^{\mathsf T}A\mathbf{x} - \mathbf{b}^{\mathsf T}\mathbf{x} . $$
Allora $A$ è invertibile (i suoi autovalori non sono nulli), e con $\mathbf{x}^* = A^{-1}\mathbf{b}$ un breve calcolo con $A^{\mathsf T} = A$ dà
$$ f(\mathbf{x}) - f(\mathbf{x}^*) = \tfrac12(\mathbf{x} - \mathbf{x}^*)^{\mathsf T}A(\mathbf{x} - \mathbf{x}^*) . $$
Il membro di destra è positivo tranne che per $\mathbf{x} = \mathbf{x}^*$. Quindi la soluzione di $A\mathbf{x} = \mathbf{b}$ è il punto più basso di una conca, e le curve di livello di $f$ sono le ellissi del @cor:principal-axes traslate con centro in $\mathbf{x}^*$. Per una funzione di più variabili, la matrice delle derivate seconde in un punto dove le derivate prime si annullano svolge il ruolo di $A$. Quando è definita positiva, il punto è un minimo locale. È il criterio della derivata seconda per le funzioni di più variabili.

La forma della conca conta quando un programma cerca il suo punto più basso passo dopo passo. Il metodo della [discesa più ripida]{.idx} si muove da $\mathbf{x}$ nella direzione in cui $f$ decresce più rapidamente, quella di $\mathbf{b} - A\mathbf{x}$, finché $f$ continua a decrescere. Ogni passo termina dove la retta tocca una curva di livello, quindi il passo successivo è ortogonale ad essa. La @fig:energy-bowl mostra il risultato. Quando $\lambda_{\max}/\lambda_{\min}$ è vicino a 1, le curve di livello sono quasi circonferenze e bastano pochi passi per arrivare al fondo. Quando il rapporto è grande, la conca è una lunga valle e i passi la attraversano a zigzag. Il Capitolo 13 dà un nome a questo rapporto: il numero di condizionamento.

::: figure fig:energy-bowl {fig=a1-energy-bowl width=0.95}
Discesa più ripida su $f(\mathbf{x}) = \tfrac12\mathbf{x}^{\mathsf T}A\mathbf{x}$ da $(10, 1)$, con le curve di livello per i primi punti. (a) $A = \operatorname{diag}(1, 2)$: $f$ scende sotto $10^{-6}$ del suo valore iniziale dopo 4 passi. (b) $A = \operatorname{diag}(1, 10)$: i passi vanno a zigzag lungo una valle stretta, e ne servono 35.
:::

::: check chk:sym-tests
1. Per quali numeri $b$ la matrice $\begin{bmatrix} 4 & b \\ b & 9 \end{bmatrix}$ è definita positiva?
2. Trova i pivot di $\begin{bmatrix} 1 & 2 & 0 \\ 2 & 5 & 3 \\ 0 & 3 & 10 \end{bmatrix}$ e stabilisci se è definita positiva. Scrivi la sua energia come somma di quadrati.
3. La matrice $\begin{bmatrix} 1 & 2 \\ 2 & 4 \end{bmatrix}$ è definita positiva, semidefinita positiva o indefinita? Dai un vettore con energia 0.
:::
