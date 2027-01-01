---
title: Esercizi
source: content/C1-numerical-analysis/07-direct-methods/exercises.md
source_hash: "5cd1c136"
translator: agent
reviewed_by: ""
---

::: exercise exr:dls-lu-3x3 {level=1}
Sia $A = \begin{pmatrix} 2 & 1 & 1 \\ 4 & 3 & 3 \\ 8 & 7 & 9 \end{pmatrix}$.

1. Calcola $PA = LU$ con pivoting parziale. Scrivi $P$, $L$ e $U$.
2. Verifica che ogni elemento di $L$ ha modulo al più 1.
3. Usa i fattori per risolvere $Ax = (4, 10, 24)^{\mathsf T}$.
:::

::: exercise exr:dls-forward-cost {level=1}
1. Conta i flop della sostituzione in avanti per una $L$ triangolare inferiore di ordine $n$. Dimostra che il conteggio è $n^{2}$.
2. Come cambia il conteggio quando $L$ ha uni sulla diagonale, come nel fattore di eliminazione?
:::

::: exercise exr:dls-thomas-4 {level=1}
Risolvi il sistema con la matrice tridiagonale di ordine 4 con righe $(-1, 2, -1)$ e secondo membro $d = (1, 0, 0, 1)^{\mathsf T}$ con l'algoritmo di Thomas. Scrivi tutti gli $m_i$, $u_i$ e $y_i$, e verifica la soluzione.
:::

::: exercise exr:dls-growth-given {level=1}
1. Calcola il fattore di crescita dell'eliminazione senza pivoting e con pivoting parziale per $\begin{pmatrix} 0.1 & 1 \\ 1 & 1 \end{pmatrix}$.
2. Calcola il fattore di crescita del pivoting parziale per $\begin{pmatrix} 1 & 2 \\ 1 & -2 \end{pmatrix}$.
:::

::: exercise exr:dls-no-pivot-fails {level=2}
1. Dimostra che la matrice invertibile $\begin{pmatrix} 0 & 1 \\ 1 & 1 \end{pmatrix}$ non ha fattorizzazione $A = LU$ con $L$ triangolare inferiore unitaria e $U$ triangolare superiore.
2. Per $A_\epsilon = \begin{pmatrix} \epsilon & 1 \\ 1 & 1 \end{pmatrix}$ e $b = (1, 2)^{\mathsf T}$, segui l'eliminazione senza pivoting in virgola mobile e dimostra che il valore calcolato di $x_1$ è 0 ogni volta che $\epsilon \le u/4$ è una potenza di 2. Cosa calcola il programma per $\epsilon = u/2$?
3. Calcola $\kappa_\infty(A_\epsilon)$ e spiega perché il fallimento è dell'algoritmo, non del problema.
:::

::: exercise exr:dls-wilkinson-growth {level=2}
1. Scrivi $W_4$ ed esegui l'eliminazione con pivoting parziale a mano. Verifica che nessuna riga viene scambiata e che l'ultima colonna di $U$ è $(1, 2, 4, 8)^{\mathsf T}$.
2. Dimostra che per $W_n$ il fattore $L$ ha $-1$ ovunque sotto la diagonale.
:::

::: exercise exr:dls-dominance-columns {level=2}
Sia $A$ strettamente diagonalmente dominante per colonne.

1. Dimostra che il pivoting parziale non effettua alcuno scambio al primo passo.
2. Dimostra che il blocco restante è di nuovo strettamente diagonalmente dominante per colonne. Usa il @thm:dls-diagonal-dominance per $A^{\mathsf T}$ e il fatto che il blocco restante di $A^{\mathsf T}$ è la trasposta del blocco restante di $A$.
3. Concludi che il pivoting parziale non effettua alcuno scambio.
:::

::: exercise exr:dls-band-pivot {level=2}
1. Dimostra la parte 2 della @prop:dls-band-lu per induzione: con il pivoting parziale, la riga $i$ di ogni blocco restante ha elementi non nulli solo nelle colonne fino a $i + p + q$.
2. Fattorizza $A = \begin{pmatrix} 1 & 1 & 0 \\ 2 & 1 & 1 \\ 0 & 1 & 1 \end{pmatrix}$ con pivoting parziale e verifica che $U$ ha ampiezza di banda superiore $2 = p + q$.
:::

::: exercise exr:dls-triangular-2 {level=2}
Per $L = \begin{pmatrix} l_{11} & 0 \\ l_{21} & l_{22} \end{pmatrix}$, scrivi i valori calcolati $\hat{y}_1$ e $\hat{y}_2$ della sostituzione in avanti con gli errori di arrotondamento $\delta_i$ del modello standard. Trova $\Delta L$ esplicitamente con $(L + \Delta L) \hat{y} = b$ e verifica che $\lvert \Delta L \rvert \le \gamma_2 \lvert L \rvert$.
:::

::: exercise exr:dls-inverse-cost {level=2}
Per calcolare $A^{-1}$, fattorizza $PA = LU$ e risolvi $LUx_j = Pe_j$ per $j = 1, \dots, n$.

1. Dimostra che la sostituzione in avanti con $Pe_j$ richiede solo le righe sotto la posizione dell'uno, e che tutte le $n$ sostituzioni in avanti costano in totale circa $\frac{1}{3} n^{3}$ flop.
2. Dimostra che il costo totale è circa $2n^{3}$ flop, tre volte il costo della fattorizzazione.
3. Confronta il costo di risolvere $Ax = b$ per $k$ secondi membri usando i fattori e usando $A^{-1}$.
:::

::: exercise exr:dls-cholesky-solve {level=3}
Sia $\hat{L}$ il fattore di Cholesky calcolato di una $A$ definita positiva, e sia $\hat{x}$ il valore calcolato mediante sostituzione in avanti con $\hat{L}$ e sostituzione all'indietro con $\hat{L}^{\mathsf T}$.

1. Dimostra che $\gamma_a + \gamma_b + \gamma_a \gamma_b \le \gamma_{a + b}$ e $\gamma_a + \gamma_b \le \gamma_{a + b}$.
2. Dimostra che $(A + \Delta A) \hat{x} = b$ con $\lvert \Delta A \rvert \le \gamma_{3n + 1} \lvert \hat{L} \rvert \lvert \hat{L} \rvert^{\mathsf T}$.
3. Deduci un limite per $\lvert \Delta a_{ij} \rvert$ in termini di $\sqrt{a_{ii} a_{jj}}$, come nel @thm:dls-cholesky-stable.
:::

::: exercise exr:dls-cholesky-positive {level=3}
Sia $A$ simmetrica definita positiva.

1. Dimostra che $a_{11} > 0$ e che il blocco restante $a'_{ij} = a_{ij} - a_{i1} a_{1j} / a_{11}$ è di nuovo simmetrico definito positivo.
2. Dimostra che $a'_{ii} \le a_{ii}$, e che $\lvert a_{ij} \rvert \le \sqrt{a_{ii} a_{jj}}$ per ogni matrice definita positiva.
3. Concludi che l'eliminazione senza pivoting procede fino alla fine in aritmetica esatta con pivot positivi, e che $\rho_n \le 1$.
:::

::: exercise exr:dls-arrow-fill {level=3}
Sia $A$ la matrice a freccia di ordine $n$ con elementi non nulli sulla diagonale e nella prima riga e colonna, e supponi che non si verifichi alcuna cancellazione.

1. Dimostra che l'eliminazione senza pivoting riempie ogni zero di $A$, quindi il riempimento ha $(n - 1)(n - 2)$ elementi.
2. Dimostra che invertendo l'ordine delle incognite e delle equazioni non c'è riempimento.
3. Confronta i costi delle due fattorizzazioni.
4. Usa la @prop:dls-graph-elimination per spiegare entrambi i risultati sul grafo di $A$, che è una stella.
:::

::: exercise exr:dls-lauchli {level=3}
Sia $A$ la matrice di Läuchli della @sec:dls-least-squares con $\epsilon > 0$.

1. Trova gli autovalori di $A^{\mathsf T} A$ e dimostra che $\kappa_2(A) = \sqrt{2 + \epsilon^{2}}/\epsilon$.
2. Dimostra che $Ax = b$ con $b = (2, \epsilon, \epsilon)^{\mathsf T}$ ha soluzione esatta $x = (1, 1)^{\mathsf T}$ con residuo nullo.
3. Dimostra che la $A^{\mathsf T} A$ calcolata è singolare per $\epsilon \le 2^{-27}$, e che per $\epsilon = 10^{-6}$ ci si può aspettare che le equazioni normali diano solo circa 4 cifre esatte.
:::

::: exercise exr:dls-complete-growth {level=4 source=wilkinson1961}
Leggi la derivazione di Wilkinson del limite di crescita per il pivoting completo. Wilkinson esprime i pivot $p_k$ in termini dei determinanti dei blocchi restanti e applica la disuguaglianza di Hadamard a ogni blocco. Riproduci il ragionamento, ricava il limite della @sec:dls-pivoting e calcolalo per $n = 10$, $100$ e $1{,}000$. Spiega perché questo limite cresce più lentamente di $2^{cn}$ per ogni $c > 0$.
:::

::: exercise exr:dls-mixed-refinement {level=4 source=higham2002}
Leggi l'analisi del raffinamento iterativo in precisione mista nel Capitolo 12 di Higham. Scrivi un programma Go che fattorizza $A$ in precisione singola (`float32`), calcola i residui in doppia precisione e trova le correzioni con i fattori in precisione singola. Testalo su matrici di ordine 100 con $\kappa_2(A) = 10^{2}, 10^{4}, 10^{6}$ e $10^{8}$, e confronta il limite e la velocità di convergenza osservati con il @thm:dls-refinement.
:::

::: exercise exr:dls-compute-growth {level=2 compute=true}
Usa la funzione `Growth` del pacchetto `linsys` per misurare il fattore di crescita del pivoting parziale per matrici casuali con elementi normali standard indipendenti.

1. Prendi 20 matrici per ciascun ordine $n = 10, 50, 100, 200$ e $500$, e stampa la media e il fattore di crescita massimo per ogni $n$.
2. Trova $c$ e $\alpha$ in modo che $\rho_n \approx c n^{\alpha}$, con i minimi quadrati sui logaritmi delle medie, e confronta $\alpha$ con la @fig:dls-growth.
3. Confronta il fattore di crescita massimo osservato per $n = 500$ con il limite $2^{499}$.
:::

## Approfondimenti

- Un amico dice: «Il mio programma controlla $\lVert b - A\hat{x} \rVert$ dopo ogni risoluzione, ed è sempre piccolissimo, quindi le soluzioni sono corrette.» Che cosa risponderesti e che cosa aggiungeresti al programma?
- Il pivoting parziale ha il limite di crescita $2^{n - 1}$, che è inutile per $n = 100$, eppure ogni libreria lo usa. È buona ingegneria o fortuna? Che cosa ti convincerebbe in un senso o nell'altro?
- Quando sceglieresti le equazioni normali anziché la fattorizzazione QR di Householder per un problema ai minimi quadrati, e che cosa controlleresti per primo?
- Piccolo progetto: scrivi un programma di Cholesky per matrici sparse per il laplaciano a cinque punti su una griglia $m \times m$. Dovrebbe memorizzare solo il triangolo inferiore, determinare lo schema di $L$ mediante eliminazione sul grafo, e poi calcolare $L$ numericamente. Confronta il riempimento e il tempo per l'ordine naturale, l'ordine a grado minimo e un ordine che numera per ultimo una riga centrale della griglia, per $m = 20, 40$ e $80$.
