---
title: Esercizi
source: content/A1-linear-algebra/13-svd/exercises.md
source_hash: "6ba8e09e"
translator: agent
reviewed_by: ""
---

::: exercise exr:svd-two-by-two {level=1}
Trova la decomposizione ai valori singolari di $A = \begin{bmatrix} 2 & 2 \\ -1 & 1 \end{bmatrix}$. Disegna la circonferenza goniometrica, i vettori $\mathbf{v}_1$, $\mathbf{v}_2$, e l'ellisse con i vettori $\sigma_1\mathbf{u}_1$, $\sigma_2\mathbf{u}_2$.
:::

::: exercise exr:svd-rank-one {level=1}
Sia $A = \mathbf{a}\mathbf{b}^{\mathsf T}$ con $\mathbf{a} = (1, 2, 2)$ e $\mathbf{b} = (1, 2)$.

1. Scrivi esplicitamente $A$ e trova il suo rango.
2. Trova la SVD ridotta di $A$. Esprimi $\sigma_1$ in termini di $\mathbf{a}$ e $\mathbf{b}$.
3. Completala a una SVD completa: trova $\mathbf{v}_2$ e due vettori $\mathbf{u}_2$, $\mathbf{u}_3$.
:::

::: exercise exr:svd-diagonal {level=1}
Trova una SVD di ciascuna matrice. Fai attenzione all'ordine e ai segni.

1. $\begin{bmatrix} 3 & 0 \\ 0 & -5 \end{bmatrix}$
2. $\begin{bmatrix} 0 & -2 \\ 1 & 0 \end{bmatrix}$
:::

::: exercise exr:svd-read {level=1}
Una matrice $4 \times 3$ ha una SVD $A = U\Sigma V^{\mathsf T}$ con valori singolari $6$, $2$, $0$, le colonne $\mathbf{u}_1, \dots, \mathbf{u}_4$ di $U$ e $\mathbf{v}_1, \mathbf{v}_2, \mathbf{v}_3$ di $V$. Rispondi in termini di questi vettori.

1. Qual è il rango di $A$? Dai una base di ciascuno dei suoi quattro sottospazi.
2. Trova $\lVert A \rVert$ e $\lVert A \rVert_F$.
3. Trova tutte le soluzioni di $A\mathbf{x} = \mathbf{0}$ e di $A\mathbf{x} = \mathbf{u}_1$. L'equazione $A\mathbf{x} = \mathbf{u}_3$ ha una soluzione?
:::

::: exercise exr:svd-norm-condition {level=2}
Sia $A = \begin{bmatrix} 1 & 1 \\ 0 & 1 \end{bmatrix}$, lo scorrimento del Capitolo 3.

1. Trova i valori singolari di $A$. Dimostra che sono $\varphi$ e $1/\varphi$, dove $\varphi = (1 + \sqrt5)/2$.
2. Trova $\lVert A \rVert$, $\lVert A \rVert_F$ e $\kappa(A)$, e verifica il @thm:norm-sigma per la norma di Frobenius.
3. Gli autovalori di $A$ sono entrambi pari a 1. Perché non dicono nulla su quanto $A$ dilata?
:::

::: exercise exr:svd-pinv-small {level=2}
Trova la pseudoinversa di ciascuna matrice dalla sua SVD, e verifica $AA^{+}A = A$.

1. $\begin{bmatrix} 1 & 0 \\ 0 & 0 \end{bmatrix}$
2. la colonna $\begin{bmatrix} 1 \\ 1 \end{bmatrix}$
3. la riga $\begin{bmatrix} 1 & 2 & 2 \end{bmatrix}$
4. $\begin{bmatrix} 1 & 1 \\ 1 & 1 \end{bmatrix}$
:::

::: exercise exr:svd-symmetric {level=2}
Sia $A$ simmetrica con la decomposizione spettrale $A = Q\Lambda Q^{\mathsf T}$.

1. Dimostra che i valori singolari di $A$ sono i numeri $|\lambda_i|$, in ordine decrescente.
2. Trova una SVD di $A$ a partire da $Q$ e $\Lambda$. Quando si può prendere $U = V = Q$?
3. Fallo per $A = \begin{bmatrix} 1 & 2 \\ 2 & 1 \end{bmatrix}$.
:::

::: exercise exr:svd-orthogonal {level=2}
1. Trova i valori singolari di una matrice ortogonale $Q$, e una SVD di $Q$.
2. Dimostra che una matrice quadrata i cui valori singolari sono tutti pari a 1 è ortogonale.
3. Quali sono i valori singolari di $cQ$, per un numero $c$?
:::

::: exercise exr:svd-tall-full {level=2}
Trova la SVD completa di $A = \begin{bmatrix} 1 & 0 \\ 0 & 1 \\ 1 & 1 \end{bmatrix}$, con $U$ di ordine 3. Quale colonna di $U$ genera lo spazio nullo sinistro? Verifica la tua risposta con $A^{\mathsf T}\mathbf{y} = \mathbf{0}$.
:::

::: exercise exr:svd-ellipse {level=2}
Sia $A$ una matrice invertibile $2 \times 2$.

1. Dimostra che $\mathbf{y} = A\mathbf{x}$ ha $\lVert \mathbf{x} \rVert = 1$ esattamente quando $\mathbf{y}^{\mathsf T}(AA^{\mathsf T})^{-1}\mathbf{y} = 1$.
2. Scrivi questa equazione per $A = \begin{bmatrix} 3 & 0 \\ 4 & 5 \end{bmatrix}$, e verifica che $\sigma_1\mathbf{u}_1$ la soddisfa.
3. Usa il @cor:principal-axes per leggere i semiassi dell'ellisse dall'equazione. Confronta con la @prop:ellipse.
:::

::: exercise exr:svd-condition-sensitivity {level=2 compute=true}
Sia $A = \begin{bmatrix} 1 & 1 \\ 1 & 1.001 \end{bmatrix}$.

1. Risolvi $A\mathbf{x} = (2, 2.001)$ e $A\mathbf{x} = (2, 2.002)$. Confronta la variazione relativa di $\mathbf{b}$ con la variazione relativa di $\mathbf{x}$.
2. Calcola i valori singolari e $\kappa(A)$, a mano o con il pacchetto Go. Qui la disuguaglianza dell'@eq:condition-bound è quasi un'uguaglianza?
3. Spiega il risultato con la figura dell'ellisse.
:::

::: exercise exr:svd-jacobi-step {level=2}
Applica una rotazione dell'@alg:svd-jacobi alle colonne di $A = \begin{bmatrix} 3 & 0 \\ 4 & 5 \end{bmatrix}$. Trova $\alpha$, $\beta$, $\gamma$, $\zeta$, $t$, $c$, $s$ e le nuove colonne. Dimostra che una sola rotazione dà la SVD completa, e confronta con l'@ex:svd-square.
:::

::: exercise exr:svd-best-rank-one {level=2}
Per $A = \begin{bmatrix} 3 & 0 \\ 4 & 5 \end{bmatrix}$:

1. Trova $A_1$ e gli errori $\lVert A - A_1 \rVert$ e $\lVert A - A_1 \rVert_F$.
2. La matrice $B = \begin{bmatrix} 0 & 0 \\ 4 & 5 \end{bmatrix}$ ha anch'essa rango uno. Trova $\lVert A - B \rVert$, e verifica che è maggiore di $\lVert A - A_1 \rVert$.
:::

::: exercise exr:svd-transpose {level=3 lean=true}
Dimostra che $A$ e $A^{\mathsf T}$ hanno gli stessi valori singolari positivi, con i ruoli dei vettori singolari sinistri e destri scambiati. Concludi che $\lVert A^{\mathsf T} \rVert = \lVert A \rVert$, e che $\kappa(A^{\mathsf T}) = \kappa(A)$ per $A$ quadrata invertibile.
:::

::: exercise exr:svd-norm-sigma {level=3 lean=true}
Dimostra la parte di Frobenius del @thm:norm-sigma: $\lVert A \rVert_F^2 = \sigma_1^2 + \dots + \sigma_p^2$.
:::

::: exercise exr:svd-polar {level=3}
1. Dimostra che ogni matrice quadrata è un prodotto $A = QS$ di una matrice ortogonale $Q$ e di una matrice simmetrica semidefinita positiva $S$. Questa è la decomposizione polare. Usa $Q = UV^{\mathsf T}$ e $S = V\Sigma V^{\mathsf T}$.
2. Trova $Q$ e $S$ per $A = \begin{bmatrix} 3 & 0 \\ 4 & 5 \end{bmatrix}$.
3. Dimostra che $S^2 = A^{\mathsf T}A$. Usa l'@exr:sym-square-root per mostrare che $S$ è unica, e che $Q$ è unica quando $A$ è invertibile.
:::

::: exercise exr:svd-penrose {level=3}
Verifica che $X = A^{+}$ soddisfa le quattro equazioni dell'@rem:penrose. Poi mostra che una matrice $X$ con queste quattro proprietà è unica: se $X$ e $Y$ le hanno entrambe, dimostra che $X = XAX = \dots = Y$.
:::

::: exercise exr:svd-eigen-bound {level=3}
Sia $A$ quadrata con un autovalore reale $\lambda$.

1. Dimostra che $\sigma_n \le |\lambda| \le \sigma_1$.
2. Dimostra che $|\det A| = \sigma_1\cdots\sigma_n$ è uguale al prodotto dei $|\lambda_i|$ quando tutti gli autovalori sono reali.
3. Per $A = \begin{bmatrix} 1 & 10 \\ 0 & 1 \end{bmatrix}$, confronta gli autovalori con i valori singolari. Che cosa si può dire su $A^k$ in confronto a $\sigma_1^k$?
:::

::: exercise exr:svd-randomized {level=4 compute=true source=halko2011}
La funzione `Randomized(a, k, p, q, rng)` del pacchetto Go stima i $k$ valori singolari più grandi. Moltiplica $A$ per una matrice $n \times (k + p)$ di numeri casuali $\Omega$, ortogonalizza le colonne di $Y = A\Omega$, e restituisce i valori singolari della piccola matrice $Q^{\mathsf T}A$.

1. Esegui la funzione sull'immagine di prova con $k = 20$, $p = 10$ e $q = 0, 1, 2$ passi di potenza, e confronta con `SVD`. Il test `TestRandomized` stampa l'errore relativo peggiore.
2. I $q$ passi di potenza sostituiscono $A$ con $(AA^{\mathsf T})^qA$. Quali sono i valori singolari di questa matrice? Spiega con essi perché l'errore diminuisce al crescere di $q$.
3. Confronta il numero di moltiplicazioni di un'esecuzione con quello di una passata dell'@alg:svd-jacobi per una matrice $m \times n$.
:::

::: exercise exr:svd-interlacing {level=4 source=hornjohnson2013}
Sia $A$ una matrice $m \times n$ con $m \ge n$, e sia $B$ la matrice $A$ con l'ultima colonna rimossa. Dimostra che i valori singolari si alternano:
$$ \sigma_1(A) \ge \sigma_1(B) \ge \sigma_2(A) \ge \sigma_2(B) \ge \dots \ge \sigma_{n-1}(B) \ge \sigma_n(A) . $$
Verifica per $A = \begin{bmatrix} 1 & 1 & 0 \\ 0 & 1 & 1 \\ 1 & 0 & 1 \\ 1 & 1 & 1 \end{bmatrix}$.
:::

## Parliamone

- Spiega a un compagno, con un disegno, i tre passi della @fig:svd-opening per una matrice a tua scelta. Poi lascia che il tuo compagno scelga una matrice e indovini quale dei tre passi cambia di più.
- Discuti perché i valori singolari di una matrice sono spesso più utili dei suoi autovalori. Trova una matrice in cui i due sono molto diversi, e una classe di matrici in cui coincidono.
- Parla con un amico di ciò che si perde quando un'immagine di rango 128 viene ridotta a rango 20. Quali parti di un'immagine sopravvivono a un basso rango, e quali no? Prova a disegnare un'immagine che si comprima male.
- Un piccolo progetto: scrivi un programma Go che legge un'immagine in scala di grigi in formato PGM, conserva $k$ valori singolari, e scrive il risultato. Provalo su una fotografia convertita in PGM, e confronta gli errori con la @fig:eckart-young-error.
