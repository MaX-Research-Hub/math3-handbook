---
title: Esercizi
source: content/A1-linear-algebra/08-eigenvalues/exercises.md
source_hash: "e307f2e5"
translator: agent
reviewed_by: ""
---

::: exercise exr:eig-find-two {level=1}
Trova gli autovalori e un autovettore per ogni autovalore.

1. $\begin{bmatrix} 2 & 1 \\ 1 & 2 \end{bmatrix}$
2. $\begin{bmatrix} 5 & -2 \\ 6 & -2 \end{bmatrix}$
3. $\begin{bmatrix} 0 & 1 \\ -2 & 3 \end{bmatrix}$

Verifica ogni risposta con $A\mathbf{v} = \lambda\mathbf{v}$, e controlla che la somma e il prodotto degli autovalori coincidano con la traccia e il determinante.
:::

::: exercise exr:eig-test-vectors {level=1}
Sia $A = \begin{bmatrix} 1 & 2 & 0 \\ 2 & 1 & 0 \\ 0 & 0 & 3 \end{bmatrix}$. Quali tra i vettori $(1, 1, 0)$, $(1, -1, 0)$, $(0, 0, 1)$ e $(1, 0, 0)$ sono autovettori di $A$, e per quali autovalori? Trova una base dell'autospazio $E_3$ e la sua dimensione.
:::

::: exercise exr:eig-charpoly-three {level=1}
Trova il polinomio caratteristico e gli autovalori di ogni matrice. Usa l'@eq:eig-charpoly-small per la seconda.

1. $\begin{bmatrix} 1 & 2 & 3 \\ 0 & 4 & 5 \\ 0 & 0 & 6 \end{bmatrix}$
2. $\begin{bmatrix} 0 & 0 & 6 \\ 1 & 0 & -11 \\ 0 & 1 & 6 \end{bmatrix}$
:::

::: exercise exr:eig-from-trace-det {level=1}
1. Una matrice $2 \times 2$ ha traccia 5 e determinante 6. Trova i suoi autovalori.
2. Trova una matrice $2 \times 2$ con autovalori 3 e $-1$ che non sia triangolare.
3. Una matrice $3 \times 3$ ha autovalori 2, 2 e $-1$. Trova $\operatorname{tr} A$ e $\det A$. $A$ è invertibile?
:::

::: exercise exr:eig-diagonalize-two {level=1}
Diagonalizza $A = \begin{bmatrix} 1 & 4 \\ 1 & 1 \end{bmatrix}$. Usa la scomposizione per trovare una formula per $A^k$, e verificala con $A^3$ calcolata con due prodotti.
:::

::: exercise exr:eig-complex-two {level=1}
Trova gli autovalori complessi di $A = \begin{bmatrix} 1 & -2 \\ 1 & 3 \end{bmatrix}$ e il loro modulo. Trova un autovettore per l'autovalore $2 - i$, e scrivi $A = PCP^{-1}$ come nella @prop:eig-real-form. Verifica che $AP = PC$.
:::

::: exercise exr:eig-polynomial {level=2}
Sia $A\mathbf{v} = \lambda\mathbf{v}$, e sia $q(t) = c_0 + c_1 t + \dots + c_m t^m$ un polinomio. Scrivi $q(A) = c_0 I + c_1 A + \dots + c_m A^m$.

1. Dimostra che $q(A)\mathbf{v} = q(\lambda)\mathbf{v}$.
2. Trova gli autovalori di $A^3 - 2A + I$ per $A = \begin{bmatrix} 4 & 1 \\ 2 & 3 \end{bmatrix}$.
3. Dimostra che se $A^2 = A$, allora ogni autovalore di $A$ è 0 oppure 1.
:::

::: exercise exr:eig-transpose {level=2}
1. Dimostra che $A$ e $A^{\mathsf T}$ hanno lo stesso polinomio caratteristico.
2. Trova gli autovettori di $A^{\mathsf T}$ per $A = \begin{bmatrix} 4 & 1 \\ 2 & 3 \end{bmatrix}$, e confrontali con quelli di $A$.
3. Dimostra che ogni autovettore di $A^{\mathsf T}$ relativo a 5 è perpendicolare a ogni autovettore di $A$ relativo a 2.
:::

::: exercise exr:eig-nilpotent {level=2}
Una matrice quadrata $N$ è nilpotente se $N^k = 0$ per un certo $k \ge 1$.

1. Dimostra che 0 è l'unico autovalore di una matrice nilpotente.
2. Dimostra che una matrice nilpotente non nulla non è diagonalizzabile.
3. Trova $p_N$ per $N = \begin{bmatrix} 0 & 1 & 2 \\ 0 & 0 & 3 \\ 0 & 0 & 0 \end{bmatrix}$, e verifica che $N^3 = 0$.
:::

::: exercise exr:eig-projection {level=2}
Sia $P$ una matrice $n \times n$ con $P^2 = P$.

1. Dimostra che ogni vettore $\mathbf{x}$ è la somma di $P\mathbf{x}$ e $\mathbf{x} - P\mathbf{x}$, che $P\mathbf{x}$ appartiene a $E_1$ quando non è nullo, e che $\mathbf{x} - P\mathbf{x}$ appartiene a $E_0$ quando non è nullo.
2. Concludi che $P$ è diagonalizzabile, e che $\operatorname{tr} P = \operatorname{rank} P$.
3. Verifica il punto 2 per la proiezione $\frac{1}{5}\begin{bmatrix} 4 & 2 \\ 2 & 1 \end{bmatrix}$ dell'@ex:eig-gallery.
:::

::: exercise exr:eig-double-root {level=2}
L'equazione $\lambda^2 - p\lambda - q = 0$ abbia una radice doppia $r \neq 0$, così che $p = 2r$ e $q = -r^2$.

1. Dimostra che sia $a_k = r^k$ sia $a_k = k\,r^k$ soddisfano $a_{k+2} = p\,a_{k+1} + q\,a_k$.
2. Dimostra che ogni soluzione ha la forma $a_k = (c_1 + c_2 k)\,r^k$.
3. Risolvi $a_{k+2} = 4a_{k+1} - 4a_k$ con $a_0 = 0$ e $a_1 = 1$, e confronta con l'@ex:eig-repeated-root.
:::

::: exercise exr:eig-two-state {level=2}
Sia $0 < a, b < 1$ e $M = \begin{bmatrix} 1 - a & b \\ a & 1 - b \end{bmatrix}$. Le colonne di $M$ hanno somma 1.

1. Dimostra che gli autovalori di $M$ sono 1 e $1 - a - b$, e trova un autovettore per ciascuno.
2. Dimostra che $|1 - a - b| < 1$ e trova il limite di $M^k\mathbf{x}$ per $k \to \infty$ per $\mathbf{x} = (1, 0)$.
3. Per $a = 0.1$ e $b = 0.3$, calcola il limite. Il Capitolo 9 chiama matrice di Markov una matrice di questo tipo.
:::

::: exercise exr:eig-defective-family {level=3}
Per quali valori di $a$, $b$, $c$ la matrice $A = \begin{bmatrix} 1 & a & b \\ 0 & 1 & c \\ 0 & 0 & 2 \end{bmatrix}$ è diagonalizzabile? Indica le due molteplicità di ogni autovalore in ciascun caso.
:::

::: exercise exr:eig-commuting {level=3 lean=true}
Siano $A$ e $B$ matrici $n \times n$ tali che $AB = BA$, e supponiamo che $A$ abbia $n$ autovalori reali distinti.

1. Dimostra che $B$ manda ogni autospazio di $A$ in sé stesso.
2. Dimostra che ogni autovettore di $A$ è un autovettore di $B$.
3. Concludi che esiste una matrice $P$ che diagonalizza sia $A$ sia $B$.
:::

::: exercise exr:eig-shifted-power {level=3 compute=true}
Sia $G = \begin{bmatrix} 0.95 & 0.05 \\ 0.05 & 0.95 \end{bmatrix}$, con autovalori 1 e 0.9.

1. Scrivi un programma per il metodo delle potenze, oppure usa quello della @sec:power-method. Conta i passi da $\mathbf{x}_0 = (1, 0)$ fino a quando la seconda componente di $\mathbf{x}_k$ è entro $10^{-8}$ da 1.
2. Applica invece il metodo a $G - 0.85I$. Spiega perché servono meno passi, e prevedi il numero dal rapporto tra gli autovalori.
3. Che cosa succede per $G - 0.95I$? Spiega con gli autovalori.
:::

::: exercise exr:eig-cayley-hamilton {level=3 lean=true}
1. Dimostra che ogni matrice $2 \times 2$ soddisfa $A^2 - (\operatorname{tr} A)A + (\det A)I = 0$.
2. Usa il punto 1 per scrivere $A^{-1}$ come combinazione di $A$ e $I$ quando $\det A \neq 0$, e verifica per $A = \begin{bmatrix} 4 & 1 \\ 2 & 3 \end{bmatrix}$.
3. Sia $A$ una matrice $n \times n$ diagonalizzabile. Dimostra che $p_A(A) = 0$, con la notazione dell'@exr:eig-polynomial.
:::

::: exercise exr:eig-gershgorin {level=4 source=gershgorin1931}
Nel 1931 Semyon Gershgorin diede una regione in cui devono stare gli autovalori di una matrice. Per una matrice $A$ di dimensioni $n \times n$, sia $R_i = \sum_{j \neq i} |a_{ij}|$ la somma dei valori assoluti degli elementi della riga $i$ fuori dalla diagonale. Sia $D_i$ il disco di $\mathbb{C}$ con centro $a_{ii}$ e raggio $R_i$.

1. Sia $A\mathbf{v} = \lambda\mathbf{v}$ con $\mathbf{v} \neq \mathbf{0}$, e sia $v_i$ un elemento di $\mathbf{v}$ di valore assoluto massimo. Usa la riga $i$ di $A\mathbf{v} = \lambda\mathbf{v}$ per dimostrare che $|\lambda - a_{ii}| \le R_i$. Quindi ogni autovalore appartiene a uno dei dischi $D_1, \dots, D_n$.
2. Disegna i dischi per $\begin{bmatrix} 10 & 1 & 0 \\ 1 & 5 & 1 \\ 0 & 1 & 1 \end{bmatrix}$. Che cosa dicono sugli autovalori? Confronta con un calcolo tramite il metodo delle potenze e tramite l'iterazione inversa.
3. Una matrice è strettamente dominata diagonalmente se $|a_{ii}| > R_i$ per ogni $i$. Dimostra che una matrice di questo tipo è invertibile.
:::

::: exercise exr:eig-ab-ba {level=4 source=hornjohnson2013}
Sia $A$ una matrice $m \times n$ e $B$ una matrice $n \times m$, con $m \le n$.

1. Verifica l'identità tra matrici a blocchi
$$ \begin{bmatrix} AB & 0 \\ B & 0 \end{bmatrix}\begin{bmatrix} I_m & A \\ 0 & I_n \end{bmatrix} = \begin{bmatrix} I_m & A \\ 0 & I_n \end{bmatrix}\begin{bmatrix} 0 & 0 \\ B & BA \end{bmatrix} . $$
2. Concludi con la @prop:similar-charpoly e @exr:block-triangular che $p_{BA}(t) = t^{n-m}\,p_{AB}(t)$. Quindi $AB$ e $BA$ hanno gli stessi autovalori non nulli, con le stesse molteplicità algebriche.
3. Siano $\mathbf{u}$ e $\mathbf{w}$ vettori in $\mathbb{R}^n$. Trova gli autovalori della matrice $n \times n$ $\mathbf{u}\mathbf{w}^{\mathsf T}$, e dimostra che $\det(I + \mathbf{u}\mathbf{w}^{\mathsf T}) = 1 + \mathbf{w} \cdot \mathbf{u}$.

L'identità si trova in [@hornjohnson2013, Sezione 1.3], dove viene usata per gli autovalori di prodotti di matrici.
:::

## Parliamone

- Spiega a un amico che cos'è un autovettore, con un disegno e senza formule. Usa un elastico teso in una direzione, oppure una foto stirata su uno schermo, e trova le direzioni che non ruotano.
- Discuti con un compagno: una matrice $2 \times 2$ «tipica» è diagonalizzabile? Usa la @fig:trace-det-plane e @ex:eig-family, e stabilisci che cosa dovrebbe significare «tipica».
- Le matrici $I$ e $\begin{bmatrix} 1 & 1 \\ 0 & 1 \end{bmatrix}$ hanno gli stessi autovalori, la stessa traccia e lo stesso determinante. Discuti quali numeri o proprietà potresti calcolare per distinguerle.
- Un piccolo progetto: prendi una popolazione di animali giovani e adulti. Ogni adulto produce in media $f$ giovani all'anno, una frazione $s$ dei giovani sopravvive fino all'età adulta, e una frazione $a$ degli adulti sopravvive l'anno. Scrivi il modello come $\mathbf{u}_{k+1} = A\mathbf{u}_k$, trova il tasso di crescita come autovalore più grande, e trova i valori di $f$ per cui la popolazione cresce.
