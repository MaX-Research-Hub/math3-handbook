---
title: Esercizi
source: content/A1-linear-algebra/10-orthogonality/exercises.md
source_hash: "8015269f"
translator: agent
reviewed_by: ""
---

::: exercise exr:orth-check-inner {level=1}
Quali di queste sono prodotti interni su $\mathbb{R}^2$? Per ciascuna che non lo è, indica una proprietà che non vale e dai dei vettori che lo mostrano.

1. $\langle \mathbf{x}, \mathbf{y} \rangle = 2x_1y_1 + x_2y_2$
2. $\langle \mathbf{x}, \mathbf{y} \rangle = x_1y_1 + x_2y_2 + 1$
3. $\langle \mathbf{x}, \mathbf{y} \rangle = x_1y_2 + x_2y_1$
4. $\langle \mathbf{x}, \mathbf{y} \rangle = x_1y_1 + x_1y_2 + x_2y_1 + 2x_2y_2$
:::

::: exercise exr:orth-project-lines {level=1}
Proietta $\mathbf{b}$ sulla retta per $\mathbf{a}$, trova l'errore $\mathbf{e}$ e verifica che $\mathbf{e} \cdot \mathbf{a} = 0$.

1. $\mathbf{b} = (1, 1)$ e $\mathbf{a} = (3, 4)$.
2. $\mathbf{b} = (1, 2, 2)$ e $\mathbf{a} = (1, 0, 1)$.
3. $\mathbf{b} = (1, 0, 0, 0)$ e $\mathbf{a} = (1, 1, 1, 1)$.
:::

::: exercise exr:orth-check-orthonormal {level=1}
Siano $\mathbf{q}_1 = \tfrac12(1, 1, 1, 1)$, $\mathbf{q}_2 = \tfrac12(1, 1, -1, -1)$, $\mathbf{q}_3 = \tfrac12(1, -1, 1, -1)$ e $\mathbf{q}_4 = \tfrac12(1, -1, -1, 1)$.

1. Dimostra che formano una base ortonormale di $\mathbb{R}^4$.
2. Trova le coordinate di $\mathbf{v} = (1, 2, 3, 4)$ in questa base con quattro prodotti scalari e verifica l'@eq:orth-parseval.
:::

::: exercise exr:orth-gs-hand {level=1}
Applica il processo di Gram-Schmidt a $\mathbf{a}_1 = (1, 1, 1, 1)$ e $\mathbf{a}_2 = (1, 2, 3, 4)$. Scrivi il risultato come $A = QR$, dove $A$ è la matrice $4 \times 2$ con colonne $\mathbf{a}_1$ e $\mathbf{a}_2$.
:::

::: exercise exr:orth-angle-functions {level=1}
Usa il prodotto interno $\langle f, g \rangle = \int_0^1 f g \, dx$.

1. Trova le lunghezze di $x$ e $x^2$ e l'angolo tra loro.
2. Trova il numero $c$ per cui $x^2 - cx$ è ortogonale a $x$.
:::

::: exercise exr:orth-complement-compute {level=1}
Troviamo una base di $W^{\perp}$.

1. $W$ è la retta per $(1, 2, 3)$ in $\mathbb{R}^3$.
2. $W$ è il sottospazio generato da $(1, 0, 1, 0)$ e $(0, 1, 0, 1)$ in $\mathbb{R}^4$.
3. $W$ è il piano $x + y + z = 0$ in $\mathbb{R}^3$.
:::

::: exercise exr:orth-projection-matrix {level=2}
Sia $W$ il piano in $\mathbb{R}^3$ generato da $(1, 0, 1)$ e $(1, 1, 0)$.

1. Trova la matrice di proiezione $P$ su $W$ con l'@eq:orth-projection-matrix e verifica che $P^2 = P = P^{\mathsf T}$.
2. Trova un vettore normale $\mathbf{n}$ a $W$ e verifica che $I - P = \mathbf{n}\mathbf{n}^{\mathsf T}/(\mathbf{n}^{\mathsf T}\mathbf{n})$.
3. Dimostra che ogni matrice $P$ con $P^2 = P = P^{\mathsf T}$ è la matrice di proiezione sul proprio spazio delle colonne $C(P)$: per ogni $\mathbf{b}$, $P\mathbf{b}$ appartiene a $C(P)$ e $\mathbf{b} - P\mathbf{b}$ è ortogonale a $C(P)$.
:::

::: exercise exr:orth-qr-small {level=2}
Trova la fattorizzazione $A = QR$ del @thm:qr per $A = \begin{bmatrix} 1 & 3 \\ 1 & 1 \\ 1 & 1 \\ 1 & 3 \end{bmatrix}$. Poi usa $R\hat{\mathbf{x}} = Q^{\mathsf T}\mathbf{b}$ per trovare la proiezione di $\mathbf{b} = (1, 2, 3, 4)$ su $C(A)$.
:::

::: exercise exr:orth-four-subspaces {level=2}
Sia $A = \begin{bmatrix} 1 & 2 & 0 \\ 2 & 4 & 1 \end{bmatrix}$. Trova una base di ciascuno dei quattro sottospazi di $A$ e verifica che $N(A) = C(A^{\mathsf T})^{\perp}$ e $N(A^{\mathsf T}) = C(A)^{\perp}$. Scomponi $\mathbf{x} = (1, 1, 1)$ come $\mathbf{x}_r + \mathbf{x}_n$ con $\mathbf{x}_r$ nello spazio delle righe e $\mathbf{x}_n$ nello spazio nullo, e verifica che $A\mathbf{x} = A\mathbf{x}_r$.
:::

::: exercise exr:orth-parallelogram {level=2}
1. Dimostra la legge del parallelogramma $\lVert \mathbf{u} + \mathbf{v} \rVert^2 + \lVert \mathbf{u} - \mathbf{v} \rVert^2 = 2\lVert \mathbf{u} \rVert^2 + 2\lVert \mathbf{v} \rVert^2$ in ogni spazio con prodotto interno. Che cosa dice sulle diagonali di un parallelogramma?
2. Su $\mathbb{R}^2$ sia $\lVert \mathbf{x} \rVert_{\max} = \max(|x_1|, |x_2|)$. Dimostra che nessun prodotto interno soddisfa $\langle \mathbf{x}, \mathbf{x} \rangle = \lVert \mathbf{x} \rVert_{\max}^2$ per ogni $\mathbf{x}$.
:::

::: exercise exr:orth-reflector-three {level=2}
Sia $\mathbf{x} = (1, 2, 2)$.

1. Trova il vettore $\mathbf{v}$ e il numero $\alpha$ che `Reflector` restituisce, e la matrice $H$ dell'@eq:orth-householder.
2. Verifica che $H\mathbf{x} = \alpha\mathbf{e}_1$, che $H$ è simmetrica e che $H^2 = I$.
3. Calcola $H(0, 3, 0)$ e verifica che la sua lunghezza è 3.
:::

::: exercise exr:orth-nearest-line {level=2}
Usa $\langle f, g \rangle = \int_0^1 f g \, dx$. Trova il polinomio $a + bx$ più vicino a $x^2$ mediante le equazioni normali per la base $1, x$. Verifica che l'errore è ortogonale a $1$ e a $x$, e calcola la distanza.
:::

::: exercise exr:orth-complement-proof {level=3 lean=true}
Sia $W$ un sottospazio di uno spazio con prodotto interno $V$ di dimensione finita, e siano $k$ e $n$ le loro dimensioni.

1. Sia $\mathbf{q}_1, \dots, \mathbf{q}_k$ una base ortonormale di $W$, estesa a una base ortonormale $\mathbf{q}_1, \dots, \mathbf{q}_n$ di $V$ mediante il @cor:orth-basis-exists. Dimostra che $W^{\perp} = \operatorname{span}(\mathbf{q}_{k+1}, \dots, \mathbf{q}_n)$. Deduci le tre affermazioni del @thm:complement per $V$ al posto di $\mathbb{R}^n$.
2. Sia $U$ un secondo sottospazio. Dimostra che $(U + W)^{\perp} = U^{\perp} \cap W^{\perp}$ e $(U \cap W)^{\perp} = U^{\perp} + W^{\perp}$.
:::

::: exercise exr:orth-group {level=3 lean=true}
1. Dimostra di nuovo che il prodotto di due matrici ortogonali $n \times n$ è ortogonale e che $\det Q = \pm 1$ per ogni $Q$ ortogonale.
2. Dimostra che una matrice ortogonale triangolare superiore è diagonale, con ogni elemento diagonale uguale a $1$ o $-1$.
3. Usa il punto 2 per dare una seconda dimostrazione dell'unicità nel @thm:qr per una matrice quadrata $A$: da $Q_1R_1 = Q_2R_2$, considera $Q_2^{\mathsf T}Q_1 = R_2R_1^{-1}$.
:::

::: exercise exr:orth-legendre {level=3}
Sui polinomi di grado al massimo 3, usa $\langle p, q \rangle = \int_{-1}^{1} p q \, dx$.

1. Applica il processo di Gram-Schmidt a $1, x, x^2, x^3$, ma ometti la normalizzazione a lunghezza 1. Dimostra che si ottengono $1$, $x$, $x^2 - \tfrac13$ e $x^3 - \tfrac35 x$.
2. Moltiplica ogni polinomio per un numero in modo che il suo valore in $x = 1$ sia 1. Questi sono i polinomi di Legendre $P_0, \dots, P_3$.
3. Spiega perché ogni potenza dispari di $x$ è ortogonale a ogni potenza pari per questo prodotto interno, e come questo dimezza il lavoro nel punto 1.
:::

::: exercise exr:orth-reorthogonalize {level=3 compute=true}
Scrivi una funzione che esegue il Gram-Schmidt classico con un secondo passo: dopo che $\mathbf{v}_j$ è stato calcolato come nell'@alg:gram-schmidt, sottrai di nuovo la sua proiezione su $\mathbf{q}_1, \dots, \mathbf{q}_{j-1}$ prima di normalizzarlo. Misura $\lVert Q^{\mathsf T}Q - I \rVert$ per le matrici di Hilbert di ordine 6, 8, 10 e 12 con il Gram-Schmidt classico, il Gram-Schmidt modificato e la tua funzione. Spiega il risultato con il ragionamento della @sec:householder.
:::

::: exercise exr:orth-householder-count {level=4 compute=true source=householder1958}
1. Conta le moltiplicazioni e le addizioni nei passi da 3 a 5 dell'@alg:householder-qr per una matrice $m \times n$, e dimostra che il totale è circa $2mn^2 - \tfrac23 n^3$.
2. Conta le operazioni dell'@alg:gram-schmidt nello stesso modo e confronta.
3. Aggiungi un contatore alle funzioni Go `Householder` e `Modified`, eseguile su matrici casuali con $m = 2n$ e $m = n$ per alcune dimensioni, e confronta i conteggi con le tue formule. L'articolo di Householder confronta il suo metodo con l'eliminazione nello stesso modo.
:::

::: exercise exr:orth-cartan-dieudonne {level=4 source=gallier2011}
Dimostra che ogni matrice ortogonale $n \times n$ $Q$ è un prodotto di al massimo $n$ riflessioni di Householder, dove il prodotto di nessuna riflessione è $I$. Deduci che $\det Q = 1$ esattamente quando il numero di riflessioni è pari. Questo è il teorema di Cartan e Dieudonné per $\mathbb{R}^n$.
:::

## Parliamone

- Spiega a un amico perché il punto più vicino di un piano a un punto sopra il piano è il piede della perpendicolare. Usa un foglio di carta come piano, una penna come errore, e il teorema di Pitagora.
- Discuti con un compagno che cosa significa che due funzioni sono ortogonali. Disegna $1$ e $x - \tfrac12$ su $[0, 1]$ e mostra dove le aree si compensano, poi prova con $\sin x$ e $\cos x$ su $[-\pi, \pi]$.
- Spiega perché un computer che può calcolare esattamente $A = QR$ non distinguerebbe tra Gram-Schmidt e riflessioni, e perché un computer reale invece sì.
- Un piccolo progetto: scrivi un programma che esegue il Gram-Schmidt sulle colonne di una matrice scelta da te, e stampa $Q$, $R$ e $\lVert Q^{\mathsf T}Q - I \rVert$. Provalo sulle matrici di Hilbert della @sec:cost e su una matrice con elementi casuali, e mostra le differenze ai compagni.
