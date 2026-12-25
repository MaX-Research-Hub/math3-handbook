---
title: Diagonalizzazione
source: content/A1-linear-algebra/08-eigenvalues/04-diagonalization.md
source_hash: "361faa14"
translator: agent
reviewed_by: ""
---

Torniamo ad $A = \begin{bmatrix} 4 & 1 \\ 2 & 3 \end{bmatrix}$ e ai suoi autovettori $\mathbf{v}_1 = (1, 1)$ e $\mathbf{v}_2 = (1, -2)$. Scriviamo un vettore $\mathbf{x}$ in questa base, $\mathbf{x} = c_1\mathbf{v}_1 + c_2\mathbf{v}_2$. Allora $A\mathbf{x} = 5c_1\mathbf{v}_1 + 2c_2\mathbf{v}_2$. Nelle coordinate $(c_1, c_2)$, la matrice non fa altro che moltiplicare la prima coordinata per 5 e la seconda per 2. Questa è l'azione della matrice diagonale $\begin{bmatrix} 5 & 0 \\ 0 & 2 \end{bmatrix}$. La @fig:eigenbasis-grid disegna la griglia di queste coordinate prima e dopo $A$.

::: figure fig:eigenbasis-grid {fig=a1-eigenbasis-grid}
(a) La griglia delle coordinate degli autovettori di $A$, costruita su $\mathbf{v}_1 = (1, 1)$ e $\mathbf{v}_2 = (1, -2)$, disegnata a metà dimensione. (b) La sua immagine tramite $A$. Ogni quadretto si dilata del fattore 5 lungo $\mathbf{v}_1$ e del fattore 2 lungo $\mathbf{v}_2$, e le linee della griglia conservano le loro direzioni. In queste coordinate $A$ agisce come una matrice diagonale.
:::

## La scomposizione

Mettiamo gli autovettori nelle colonne di una matrice $P = [\mathbf{v}_1 \; \mathbf{v}_2]$. Per la regola delle colonne per i prodotti, $AP = [A\mathbf{v}_1 \; A\mathbf{v}_2] = [5\mathbf{v}_1 \; 2\mathbf{v}_2]$. Moltiplicare le colonne di $P$ per 5 e 2 equivale a moltiplicare $P$ per la matrice diagonale $D = \begin{bmatrix} 5 & 0 \\ 0 & 2 \end{bmatrix}$ a destra. Quindi $AP = PD$. Le colonne di $P$ sono indipendenti, quindi $P$ è invertibile, e
$$ A = PDP^{-1} , \qquad \begin{bmatrix} 4 & 1 \\ 2 & 3 \end{bmatrix} = \begin{bmatrix} 1 & 1 \\ 1 & -2 \end{bmatrix} \begin{bmatrix} 5 & 0 \\ 0 & 2 \end{bmatrix} \frac{1}{3}\begin{bmatrix} 2 & 1 \\ 1 & -1 \end{bmatrix} . $$ {#eq:eig-factor-a}

::: definition def:diagonalizable (Matrice diagonalizzabile)
Una matrice $A$ di dimensioni $n \times n$ è **diagonalizzabile** se esiste una matrice invertibile $n \times n$ $P$ e una matrice diagonale $D$ tali che
$$ A = PDP^{-1} . $$ {#eq:eig-diagonalization}
Diagonalizzare $A$ significa trovare $P$ e $D$.
:::

Leggiamo l'@eq:eig-diagonalization da destra a sinistra, come tre passi applicati a un vettore $\mathbf{x}$. Prima $P^{-1}\mathbf{x}$ dà le coordinate di $\mathbf{x}$ nella base delle colonne di $P$. Poi $D$ moltiplica ogni coordinata per un numero. Poi $P$ trasforma le coordinate di nuovo in un vettore. Con le parole del Capitolo 6, $D$ è la matrice della stessa applicazione in un'altra base.

::: theorem thm:diagonalizable-criterion (Quando una matrice è diagonalizzabile)
Sia $A$ una matrice $n \times n$. Le seguenti condizioni sono equivalenti.

1. $A$ è diagonalizzabile.
2. $\mathbb{R}^n$ ha una base di autovettori di $A$.
3. Le dimensioni degli autospazi di $A$ hanno somma $n$.

Quando valgono, $A = PDP^{-1}$, dove le colonne di $P$ sono una base di autovettori, e gli elementi diagonali di $D$ sono gli autovalori corrispondenti a queste colonne, nello stesso ordine.
:::

::: proof
(1 implica 2.) Sia $A = PDP^{-1}$, con le colonne $\mathbf{p}_1, \dots, \mathbf{p}_n$ di $P$ e gli elementi diagonali $d_1, \dots, d_n$ di $D$. Allora $AP = PD$. La colonna $j$ di $AP$ è $A\mathbf{p}_j$, e la colonna $j$ di $PD$ è $d_j\mathbf{p}_j$. Quindi $A\mathbf{p}_j = d_j\mathbf{p}_j$. Poiché $P$ è invertibile, le sue colonne sono indipendenti e non nulle per il @thm:invertible-elementary. Quindi ogni $\mathbf{p}_j$ è un autovettore associato a $d_j$, e le $n$ colonne formano una base di $\mathbb{R}^n$.

(2 implica 1.) Sia $\mathbf{p}_1, \dots, \mathbf{p}_n$ una base di autovettori con $A\mathbf{p}_j = d_j\mathbf{p}_j$. Sia $P$ la matrice che ha queste colonne e $D$ quella con la diagonale $d_1, \dots, d_n$. Lo stesso calcolo a colonne dà $AP = PD$. Le colonne di $P$ sono indipendenti, quindi $P$ è invertibile, e $A = PDP^{-1}$.

(2 implica 3.) Raggruppiamo i vettori della base secondo i loro autovalori $\lambda_1, \dots, \lambda_k$. Gli $m_i$ vettori per $\lambda_i$ sono vettori indipendenti in $E_{\lambda_i}$, quindi $m_i \le \dim E_{\lambda_i}$. Allora $n = m_1 + \dots + m_k \le \sum \dim E_{\lambda_i}$, e la @prop:eig-union-independent dà $\sum \dim E_{\lambda_i} \le n$. Quindi la somma è $n$.

(3 implica 2.) Mettiamo insieme le basi di tutti gli autospazi. Per la @prop:eig-union-independent la lista è indipendente, e ha $n$ vettori. Quindi è una base di $\mathbb{R}^n$, formata da autovettori.
:::

::: lean thm:diagonalizable-criterion
:::

Un caso particolare è quello che incontri più spesso.

::: corollary cor:distinct-eigenvalues (Autovalori distinti)
Una matrice $n \times n$ con $n$ autovalori reali distinti è diagonalizzabile.
:::

::: proof
Scegliamo un autovettore per ciascuno degli $n$ autovalori. Per il @thm:eigenvectors-independent sono $n$ vettori indipendenti in $\mathbb{R}^n$, quindi formano una base. Applichiamo il @thm:diagonalizable-criterion.
:::

Il viceversa è falso. L'identità $I$ ha solo l'autovalore 1, ed è già diagonale. La matrice $B$ dell'@ex:eig-eigenspaces-b ha l'autovalore ripetuto 1, e i suoi autospazi hanno dimensioni 2 e 1, con somma 3. Quindi $B$ è diagonalizzabile, con $P$ costruita da $(-1, 1, 0)$, $(-1, 0, 1)$, $(1, 1, 1)$ e $D = \operatorname{diag}(1, 1, 4)$.

::: example ex:eig-not-diagonalizable (Un controesempio)
Lo scorrimento $S = \begin{bmatrix} 1 & 1 \\ 0 & 1 \end{bmatrix}$ non è diagonalizzabile. Per l'@ex:eig-eigenspaces-shear il suo unico autospazio è l'asse $x$, di dimensione 1, e $1 < 2$. La rotazione $Q = \begin{bmatrix} 0 & -1 \\ 1 & 0 \end{bmatrix}$ non è diagonalizzabile nemmeno essa, con matrici reali, poiché non ha affatto autovettori reali. La @sec:complex-eigenvalues mostra che $Q$ diventa diagonalizzabile quando si ammettono numeri complessi, ma $S$ no.
:::

## Potenze

La scomposizione trasforma le potenze in potenze di numeri. In $A^2 = PDP^{-1}PDP^{-1}$ i fattori centrali danno $I$, quindi $A^2 = PD^2P^{-1}$. Allo stesso modo, per induzione su $k$,
$$ A^k = PD^kP^{-1} , \qquad D^k = \operatorname{diag}(d_1^k, \dots, d_n^k) . $$ {#eq:eig-powers}
Per $A = \begin{bmatrix} 4 & 1 \\ 2 & 3 \end{bmatrix}$ e @eq:eig-factor-a,
$$ A^k = \begin{bmatrix} 1 & 1 \\ 1 & -2 \end{bmatrix} \begin{bmatrix} 5^k & 0 \\ 0 & 2^k \end{bmatrix} \frac{1}{3}\begin{bmatrix} 2 & 1 \\ 1 & -1 \end{bmatrix} = \frac{1}{3}\begin{bmatrix} 2 \cdot 5^k + 2^k & 5^k - 2^k \\ 2 \cdot 5^k - 2 \cdot 2^k & 5^k + 2 \cdot 2^k \end{bmatrix} . $$ {#eq:eig-powers-a}
Per $k = 1$ questo dà $\frac{1}{3}\begin{bmatrix} 12 & 3 \\ 6 & 9 \end{bmatrix} = A$, come deve essere. Per $k = 10$ dà gli elementi di $A^{10}$ con quattro potenze e nessun prodotto tra matrici.

La formula mostra anche la forma di $A^k\mathbf{x}$ per $k$ grande. Scriviamo $\mathbf{x} = c_1\mathbf{v}_1 + c_2\mathbf{v}_2$. Allora
$$ A^k\mathbf{x} = c_1 5^k\mathbf{v}_1 + c_2 2^k\mathbf{v}_2 = 5^k\Big(c_1\mathbf{v}_1 + c_2 (2/5)^k\mathbf{v}_2\Big) . $$
Poiché $(2/5)^k \to 0$, la direzione di $A^k\mathbf{x}$ si avvicina alla direzione di $\mathbf{v}_1$ quando $c_1 \neq 0$. L'autovalore di modulo maggiore vince. La @fig:diagonal-powers lo mostra per la matrice $A/4$, con gli autovalori $5/4$ e $1/2$, così che i punti restino sulla pagina.

::: figure fig:diagonal-powers {fig=a1-diagonal-powers width=0.85}
I punti $\mathbf{x}_k = (A/4)^k\mathbf{x}_0$ per $\mathbf{x}_0 = (0, 1.5) = 0.5\,\mathbf{v}_1 - 0.5\,\mathbf{v}_2$ e $k = 0, \dots, 8$. (a) Nelle coordinate abituali il percorso si piega verso la retta di $\mathbf{v}_1$. (b) Nelle coordinate degli autovettori $(c_1, c_2)$ la prima coordinata è moltiplicata per $5/4$ e la seconda per $1/2$ a ogni passo, senza mescolamenti.
:::

::: example ex:eig-diagonalize-three (Diagonalizzazione di una matrice $3 \times 3$)
La matrice $C = \begin{bmatrix} 3 & 0 & 0 \\ 1 & 2 & 0 \\ 0 & 0 & 2 \end{bmatrix}$ dell'@ex:eig-method ha gli autospazi $E_3$ di dimensione 1 e $E_2$ di dimensione 2. La somma è 3, quindi
$$ C = PDP^{-1} , \qquad P = \begin{bmatrix} 1 & 0 & 0 \\ 1 & 1 & 0 \\ 0 & 0 & 1 \end{bmatrix} , \quad D = \begin{bmatrix} 3 & 0 & 0 \\ 0 & 2 & 0 \\ 0 & 0 & 2 \end{bmatrix} . $$
Puoi verificare $CP = PD$ colonna per colonna: $C(1, 1, 0) = (3, 3, 0)$, $C(0, 1, 0) = (0, 2, 0)$ e $C(0, 0, 1) = (0, 0, 2)$. Allora $C^k = PD^kP^{-1}$, con $P^{-1} = \begin{bmatrix} 1 & 0 & 0 \\ -1 & 1 & 0 \\ 0 & 0 & 1 \end{bmatrix}$, dà
$$ C^k = \begin{bmatrix} 3^k & 0 & 0 \\ 3^k - 2^k & 2^k & 0 \\ 0 & 0 & 2^k \end{bmatrix} . $$
:::

## Metodo

Per diagonalizzare una matrice $A$ di dimensioni $n \times n$:

1. Trova gli autovalori e una base di ciascun autospazio, come nella @sec:eigenspaces.
2. Somma le dimensioni. Se la somma è minore di $n$, fermati: $A$ non è diagonalizzabile.
3. Metti i vettori della base nelle colonne di $P$, e metti l'autovalore di ogni colonna nella stessa posizione sulla diagonale di $D$.
4. Verifica $AP = PD$. Questa verifica non richiede l'inversa.

::: pitfall pit:eig-order
L'ordine delle colonne di $P$ e l'ordine della diagonale di $D$ devono corrispondere. Con $P = [\mathbf{v}_2 \; \mathbf{v}_1]$ devi prendere $D = \operatorname{diag}(2, 5)$. Con $P = [\mathbf{v}_1 \; \mathbf{v}_2]$ e $D = \operatorname{diag}(2, 5)$, il prodotto $PDP^{-1}$ è un'altra matrice, non $A$.
:::

::: pitfall pit:eig-diag-invertible
Diagonalizzabile e invertibile sono proprietà diverse. La proiezione $\frac{1}{5}\begin{bmatrix} 4 & 2 \\ 2 & 1 \end{bmatrix}$ dell'@ex:eig-gallery è diagonalizzabile, con $D = \operatorname{diag}(1, 0)$, ma non è invertibile. Lo scorrimento $S$ è invertibile, con $\det S = 1$, ma non è diagonalizzabile. Un autovalore nullo decide l'invertibilità (@prop:eig-zero-singular). Le dimensioni degli autospazi decidono la diagonalizzabilità.
:::

::: pitfall pit:eig-a-not-d
Le matrici $A$ e $D$ non sono uguali, e $A^k$ non è $D^k$. Le potenze di $D$ sono facili, ma devi moltiplicare per $P$ e $P^{-1}$ per tornare ad $A^k$.
:::

::: check chk:eig-diagonalization
1. Diagonalizza $\begin{bmatrix} 1 & 2 \\ 0 & 3 \end{bmatrix}$.
2. Una matrice $3 \times 3$ ha gli autovalori 1, 2 e 3. È diagonalizzabile? Spiega perché.
3. Sia $A = PDP^{-1}$ con $D = \operatorname{diag}(1, -1)$. Trova $A^{2}$ senza $P$.
:::
