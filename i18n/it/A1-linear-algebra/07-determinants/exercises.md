---
title: Esercizi
source: content/A1-linear-algebra/07-determinants/exercises.md
source_hash: "ea854831"
translator: agent
reviewed_by: ""
---

::: exercise exr:det-two-by-two {level=1}
Calcola ciascun determinante.

1. $\begin{vmatrix} 3 & 5 \\ 1 & 2 \end{vmatrix}$
2. $\begin{vmatrix} 4 & 6 \\ 6 & 9 \end{vmatrix}$
3. $\begin{vmatrix} \cos t & -\sin t \\ \sin t & \cos t \end{vmatrix}$
4. $\begin{vmatrix} a & b \\ ka & kb \end{vmatrix}$

Quali delle quattro matrici sono invertibili? Che cosa fa la terza al piano, e perché il suo determinante è il numero che hai trovato?
:::

::: exercise exr:det-three-by-three {level=1}
Calcola i determinanti di $A = \begin{bmatrix} 1 & 2 & 0 \\ 3 & 1 & 4 \\ 0 & 2 & 1 \end{bmatrix}$ e $B = \begin{bmatrix} 2 & 0 & 1 \\ 1 & 3 & 2 \\ 1 & 1 & 1 \end{bmatrix}$ in due modi: con l'@eq:det-three e per eliminazione. Trova una combinazione delle righe di $B$ che dia il vettore nullo.
:::

::: exercise exr:triangle-area {level=1}
1. Trova l'area del triangolo con vertici $(0, 0)$, $(4, 1)$ e $(1, 3)$.
2. Trova l'area del triangolo con vertici $(1, 2)$, $(3, 5)$ e $(5, 8)$. Che cosa dice la risposta sui tre punti?
3. Trova il volume del tetraedro con vertici $(0, 0, 0)$, $(1, 0, 0)$, $(0, 2, 0)$ e $(1, 1, 3)$. Usa il @pit:triangle-half.
:::

::: exercise exr:row-operations-effect {level=1}
Una matrice $A$ di tipo $3 \times 3$ ha righe $\mathbf{r}_1$, $\mathbf{r}_2$, $\mathbf{r}_3$ e $\det A = 4$. Trova il determinante della matrice con righe

1. $\mathbf{r}_2$, $\mathbf{r}_1$, $\mathbf{r}_3$;
2. $\mathbf{r}_1$, $3\mathbf{r}_2$, $\mathbf{r}_3$;
3. $\mathbf{r}_1$, $\mathbf{r}_2 + 5\mathbf{r}_1$, $\mathbf{r}_3$;
4. $2\mathbf{r}_3$, $\mathbf{r}_1$, $\mathbf{r}_2$.
:::

::: exercise exr:det-from-pivots {level=1}
Calcola per eliminazione, e indica i pivot e gli scambi di riga.

1. $\begin{bmatrix} 1 & 1 & 1 & 1 \\ 1 & 2 & 2 & 2 \\ 1 & 2 & 3 & 3 \\ 1 & 2 & 3 & 4 \end{bmatrix}$
2. $\begin{bmatrix} 0 & 1 & 2 \\ 3 & 4 & 5 \\ 6 & 7 & 9 \end{bmatrix}$
:::

::: exercise exr:singular-parameter {level=1}
Per quali valori di $t$ la matrice $\begin{bmatrix} 1 & t & 0 \\ t & 1 & t \\ 0 & t & 1 \end{bmatrix}$ è singolare?
:::

::: exercise exr:block-triangular {level=2 lean=true}
Sia $A$ una matrice $p \times p$, $D$ una matrice $q \times q$ e $B$ una matrice $p \times q$. Dimostra che
$$ \det \begin{bmatrix} A & B \\ 0 & D \end{bmatrix} = \det A \det D . $$
Scrivi la matrice a blocchi come $\begin{bmatrix} I & 0 \\ 0 & D \end{bmatrix} \begin{bmatrix} A & B \\ 0 & I \end{bmatrix}$, e trova il determinante di ciascun fattore.
:::

::: exercise exr:tridiagonal {level=2}
1. Sviluppa $\det K_n$ lungo la sua prima riga due volte per mostrare che $\det K_n = 2\det K_{n-1} - \det K_{n-2}$. Con $\det K_1 = 2$ e $\det K_2 = 3$, ritrova $\det K_n$.
2. Sia $F_n$ la matrice $n \times n$ con 1 sulla diagonale, 1 immediatamente sopra la diagonale e $-1$ immediatamente sotto, e 0 altrove. Mostra che $\det F_n = \det F_{n-1} + \det F_{n-2}$, e trova $\det F_1, \dots, \det F_7$. Che numeri sono?
:::

::: exercise exr:cramer-two {level=2}
1. Risolvi $3x - 2y = 1$, $4x + y = 6$ con la regola di Cramer.
2. Risolvi $ax + by = e$, $cx + dy = f$ con la regola di Cramer, quando $ad - bc \neq 0$.
3. Risolvi $x + y + z = 6$, $x - y + 2z = 5$, $2x + y - z = 1$ con la regola di Cramer.
:::

::: exercise exr:scalar-multiple {level=2 lean=true}
Dimostra dalle tre regole che $\det(cA) = c^n \det A$ per una matrice $A$ di tipo $n \times n$. Deduci che $\det(-A) = -\det A$ quando $n$ è dispari. Per $n = 2$, trova una matrice con $\det(-A) = \det A \neq 0$.
:::

::: exercise exr:inverse-adjugate {level=2}
1. Trova $\operatorname{adj} A$ e $A^{-1}$ per $A = \begin{bmatrix} 2 & 1 & 0 \\ 1 & 2 & 1 \\ 0 & 1 & 2 \end{bmatrix}$, e verifica che $A A^{-1} = I$.
2. Mostra che $\det(\operatorname{adj} A) = (\det A)^{n-1}$ per una matrice invertibile $n \times n$.
:::

::: exercise exr:sign-of-permutation {level=2}
1. Trova i segni di $3, 1, 4, 2$ e di $2, 3, 4, 5, 1$.
2. Conta le inversioni di $n, n - 1, \dots, 2, 1$. Per quali $n$ è pari?
3. Sia $P_\sigma$ la matrice di permutazione con righe $\mathbf{e}_{\sigma(1)}^{\mathsf T}, \dots, \mathbf{e}_{\sigma(n)}^{\mathsf T}$. Spiega perché $\det P_\sigma = \operatorname{sgn} \sigma$. Mostra che $P_\sigma P_\tau = P_\rho$ con $\rho(i) = \tau(\sigma(i))$, e deduci $\operatorname{sgn} \rho = \operatorname{sgn} \sigma \operatorname{sgn} \tau$.
:::

::: exercise exr:vandermonde {level=3 lean=true}
La [matrice di Vandermonde]{.idx} dei numeri $x_1, \dots, x_n$ ha righe $(1, x_i, x_i^2, \dots, x_i^{n-1})$. Dimostra che il suo determinante è
$$ \prod_{1 \le i < j \le n} (x_j - x_i) . $$
Deduci che per $n$ numeri $x_i$ distinti e valori $y_i$ qualsiasi esiste esattamente un polinomio di grado al massimo $n - 1$ tale che $p(x_i) = y_i$ per ogni $i$.
:::

::: exercise exr:skew-symmetric-odd {level=3 lean=true}
Una matrice quadrata reale è antisimmetrica se $A^{\mathsf T} = -A$. Dimostra che una matrice antisimmetrica di dimensione dispari ha $\det A = 0$. Mostra con un esempio che questo non vale per la dimensione 2.
:::

::: exercise exr:det-not-linear {level=3}
1. Mostra che per matrici $2 \times 2$
$$ \det(A + B) = \det A + \det B + a_{11}b_{22} + a_{22}b_{11} - a_{12}b_{21} - a_{21}b_{12} . $$
2. Trova due matrici singolari $2 \times 2$ la cui somma sia invertibile. Quindi le matrici singolari non sono chiuse rispetto alla somma, benché ogni multiplo di una matrice singolare sia singolare.
3. Mostra che nessuna regola $f$ su matrici $2 \times 2$ con $f(A + B) = f(A) + f(B)$ per ogni $A$ e $B$ può coincidere con $\det$ su tutte le matrici.
:::

::: exercise exr:integer-inverse {level=3}
Sia $A$ una matrice quadrata a elementi interi. Dimostra che $A^{-1}$ esiste ed è a elementi interi esattamente quando $\det A = 1$ oppure $\det A = -1$.
:::

::: exercise exr:dodgson-condensation {level=4 compute=true source=dodgson1867}
Nel 1866 Charles Dodgson propose un metodo per calcolare un determinante usando solo determinanti $2 \times 2$. Dalla matrice $A$ di tipo $n \times n$, forma la matrice $(n - 1) \times (n - 1)$ dei determinanti $2 \times 2$ di elementi contigui, $a_{ij}a_{i+1,j+1} - a_{i,j+1}a_{i+1,j}$. Da lì in poi, ogni passo forma i determinanti $2 \times 2$ di elementi contigui della matrice precedente e divide ciascuno per l'elemento centrale del rispettivo blocco nella matrice di due passi prima. Dopo $n - 1$ passi resta un solo numero, ed è $\det A$.

1. Applica il metodo a mano a $\begin{bmatrix} 1 & 2 & 3 \\ 4 & 5 & 6 \\ 7 & 8 & 10 \end{bmatrix}$, e verifica il risultato per eliminazione.
2. Scrivi un programma per il metodo, e confronta i suoi risultati con l'eliminazione su matrici casuali $n \times n$ a elementi interi per $n \le 8$.
3. Il metodo fallisce quando divide per 0. Trova una matrice invertibile $3 \times 3$ per cui ciò accade, e mostra come lo si evita cambiando l'ordine delle righe.

Il metodo si basa sull'identità $\det A \cdot \det A_{\mathrm{c}} = \det A_{11} \det A_{nn} - \det A_{1n} \det A_{n1}$, dove $A_{\mathrm{c}}$ è $A$ priva della prima e dell'ultima riga e colonna, e $A_{ij}$ è $A$ priva della riga $i$ e della colonna $j$.
:::

::: exercise exr:lindstrom-gessel-viennot {level=4 source=gessel1985}
Un cammino sulla griglia parte da un punto a coordinate intere e arriva a un altro con passi $(1, 0)$ e $(0, 1)$. Sia $e(P, Q)$ il numero di cammini sulla griglia da $P$ a $Q$.

1. Mostra che $e(P, Q) = \binom{a + b}{a}$ quando $Q - P = (a, b)$ con $a, b \ge 0$.
2. Sia $P_1 = (0, 1)$, $P_2 = (1, 0)$, $Q_1 = (2, 3)$ e $Q_2 = (3, 2)$. Calcola $\det \begin{bmatrix} e(P_1, Q_1) & e(P_1, Q_2) \\ e(P_2, Q_1) & e(P_2, Q_2) \end{bmatrix}$.
3. Dimostra che questo determinante conta le coppie di cammini, uno da $P_1$ a $Q_1$ e uno da $P_2$ a $Q_2$, che non hanno alcun punto in comune. Scambia le parti di due cammini dopo il loro primo punto comune. Questo mette in corrispondenza le coppie che si incontrano, da $P_1$ a $Q_1$ e da $P_2$ a $Q_2$, con tutte le coppie da $P_1$ a $Q_2$ e da $P_2$ a $Q_1$.

Lo stesso vale per $n$ punti di partenza e $n$ punti di arrivo con un determinante $n \times n$, sotto una condizione sulla loro posizione. Lindström lo trovò nel 1973 [@lindstrom1973], e Gessel e Viennot lo usarono per contare famiglie di cammini.
:::

## Parliamone

- Spiega a un amico perché un'applicazione del piano moltiplica tutte le aree per lo stesso fattore. Disegna una griglia, una matrice a tua scelta, e l'immagine della griglia, e conta i quadrati dentro un cerchio prima e dopo.
- Discuti con un compagno o una compagna i tre modi di calcolare un determinante $3 \times 3$: l'eliminazione, i sei termini e lo sviluppo per cofattori. Di quale ti fidi di più quando calcoli a mano, e quale programmeresti?
- Spiega con uno specchio perché il segno di un determinante è utile. Che cosa fa uno specchio a un orologio, e che cosa fa un'applicazione con determinante negativo all'ordine dei lati di un triangolo?
- Un piccolo progetto: misura il tempo del metodo dei cofattori della @sec:cofactors sul tuo computer per $n = 5, 6, \dots, 11$, e prevedi dai tuoi tempi quanto servirebbe per $n = 20$.
