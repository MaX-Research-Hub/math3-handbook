---
title: Matrici su F[x] e la forma di Smith
source: content/A2-advanced-linear-algebra/07-rational-form/03-rcf-smith.md
source_hash: "bf3610a5"
translator: agent
reviewed_by: ""
---

Gli invarianti di $A$ provengono dalla matrice $xI - A$, i cui elementi sono polinomi. Questa sezione riduce queste matrici mediante operazioni per righe e per colonne, come A1 riduceva matrici di numeri. La differenza è che possiamo dividere solo per le costanti non nulle, cioè i polinomi di grado $0$. Perciò l'obiettivo non è la matrice identità ma una matrice diagonale a polinomi.

## Operazioni elementari su F[x]

Sia $M$ una matrice $m \times k$ a elementi in $F[x]$. Le operazioni elementari sulle sue righe sono:

1. scambiare due righe;
2. moltiplicare una riga per una costante non nulla $c$ in $F$;
3. aggiungere $q$ volte una riga a un'altra riga, dove $q$ è un polinomio in $F[x]$.

Le operazioni sulle colonne sono le stesse con le colonne. Ogni operazione ha un'inversa dello stesso tipo: la terza si annulla con $-q$. Ogni operazione è il prodotto per una matrice elementare su $F[x]$, a sinistra per le righe e a destra per le colonne. Due matrici sono [equivalenti su F[x]]{.idx} (e si scrive $M \approx N$) quando una successione finita di operazioni elementari trasforma $M$ in $N$. Allora $N = PMQ$ con $P$ e $Q$ prodotti di matrici elementari, e $\det P$ e $\det Q$ sono costanti non nulle.

Moltiplicare una riga per $x$ non è permesso. La sua inversa moltiplicherebbe per $1/x$, che non è un polinomio.

::: definition def:rcf-smith-form (Forma di Smith)
Una matrice $m \times k$ su $F[x]$ è in **forma di Smith** se è diagonale,
$$ \operatorname{diag}(d_1, d_2, \dots, d_r, 0, \dots, 0), $$
con ogni $d_i$ monico e $d_1 \mid d_2 \mid \dots \mid d_r$. Gli zeri finali possono essere assenti.
:::

::: lean def:rcf-smith-form
:::

Per dimostrare che la forma di Smith esiste ed è unica, serve un invariante delle operazioni. Per $1 \leq j \leq \min(m, k)$, sia $D_j(M)$ il massimo comun divisore monico di tutti i minori $j \times j$ di $M$, oppure $0$ se tutti sono $0$.

::: lemma lem:rcf-minors (I MCD dei minori) {lean="none: Mathlib has no gcd of the minors of a matrix over a polynomial ring, the determinantal divisors"}
Se $M \approx N$, allora $D_j(M) = D_j(N)$ per ogni $j$.
:::

::: proof
Basta verificare un'operazione di riga, perché per le colonne il ragionamento è lo stesso. Uno scambio o un fattore costante cambia i minori $j \times j$ solo per un fattore costante. Sia $N$ ottenuta da $M$ aggiungendo $q$ volte la riga $s$ alla riga $t$. Un minore $j \times j$ di $N$ che non usa la riga $t$, o che usa entrambe le righe $s$ e $t$, è uguale allo stesso minore di $M$. Un minore che usa la riga $t$ ma non la riga $s$ è uguale al minore di $M$ più $q$ volte un minore di $M$, per la regola della somma in una riga (A1, il @thm:det-unique). In ogni caso il minore di $N$ è una combinazione di minori di $M$ su $F[x]$, quindi $D_j(M)$ divide $D_j(N)$. L'operazione inversa dà il viceversa, ed entrambi sono monici.
:::

::: theorem thm:rcf-smith-form (La forma di Smith) {lean="none: Mathlib has the Smith normal form of a submodule over a principal ideal domain, but not the Smith form of a matrix over F[x] with its entries from the minors"}
Ogni matrice $M$ su $F[x]$ è equivalente a una sola matrice in forma di Smith. I suoi elementi diagonali sono
$$ d_1 = D_1(M), \qquad d_j = \frac{D_j(M)}{D_{j-1}(M)} \quad (j = 2, \dots, r), $$
dove $r$ è il più grande $j$ tale che $D_j(M) \neq 0$.
:::

::: proof
Esistenza. Se $M = 0$, non c'è nulla da fare. Altrimenti portiamo un elemento di grado minimo nella posizione $(1, 1)$ e chiamiamolo pivot $a$. Dividiamo ogni altro elemento $b$ della colonna $1$ per $a$, come $b = qa + r$ con $\deg r < \deg a$ (@prop:minp-division). Sottraiamo $q$ volte la riga $1$ dalla riga di $b$, il che lascia $r$ al suo posto. Facciamo lo stesso per la riga $1$ con le operazioni di colonna. Se un resto non è $0$, ha grado minore di $a$ e si ricomincia con esso come pivot. Se tutti i resti sono $0$, la prima riga e la prima colonna sono $0$ tranne per $a$. Se $a$ divide ogni altro elemento, abbiamo finito con questo pivot. Altrimenti aggiungiamo alla riga $1$ la riga di un elemento che $a$ non divide, e ricominciamo: la divisione lascia un resto di grado minore. Il grado del pivot cala ogni volta che si ricomincia, quindi il processo termina. Rendiamo $a$ monico e ripetiamo sulla matrice privata della riga $1$ e della colonna $1$. I suoi elementi sono multipli di $a$, quindi ogni pivot successivo è un multiplo di $a$.

Unicità. Per una matrice $\operatorname{diag}(d_1, \dots, d_r, 0, \dots)$ in forma di Smith, un minore $j \times j$ non nullo è un prodotto di $j$ tra i $d_i$. Poiché $d_1 \mid d_2 \mid \dots$, ogni prodotto di questo tipo è un multiplo di $d_1 d_2 \cdots d_j$, che è uno di essi. Quindi $D_j = d_1 \cdots d_j$ per $j \leq r$, e $D_j = 0$ per $j > r$. Per il @lem:rcf-minors questi MCD sono gli stessi per $M$, e determinano i $d_j$ come nell'enunciato.
:::

La dimostrazione dell'esistenza è un algoritmo. Usa solo la divisione con resto, quindi funziona su ogni campo in cui si può calcolare esattamente. La funzione `Smith` di `examples/A2/smith` lo esegue su $\mathbb{Q}$.

::: algorithm alg:rcf-smith (Forma di Smith)
1. per $k = 1, 2, \dots$ fintanto che le righe e le colonne da $k$ in poi hanno un elemento non nullo
2. | porta un elemento non nullo di grado minimo in $(k, k)$
3. | dividi per esso il resto della colonna $k$ e della riga $k$, e sottrai i multipli
4. | se un resto non è $0$, torna al passo 2
5. | se $(k, k)$ non divide un elemento $(i, j)$ con $i, j > k$, aggiungi la riga $i$ alla riga $k$ e torna al passo 2
6. | rendi monico l'elemento $(k, k)$
7. restituisci la diagonale
:::

::: example ex:rcf-smith-two (Una forma di Smith 2 per 2)
Sia $M = \begin{bmatrix} x^2 & x + 1 \\ x - 1 & x^2 \end{bmatrix}$ su $\mathbb{Q}[x]$. Il pivot è $x + 1$, di grado $1$. Scambiamo le colonne. Poiché $x^2 = (x - 1)(x + 1) + 1$, sottraiamo $x - 1$ volte la riga $1$ dalla riga $2$, e $x - 1$ volte la colonna $1$ dalla colonna $2$:
$$ \begin{bmatrix} x + 1 & x^2 \\ x^2 & x - 1 \end{bmatrix} \approx \begin{bmatrix} x + 1 & 1 \\ 1 & x^2 - x^3 \end{bmatrix}. $$
I resti sono $1$, di grado $0$, quindi $1$ è il nuovo pivot. Scambiamo le righe, sottraiamo $x + 1$ volte la riga $1$ dalla riga $2$, e azzeriamo il resto della riga $1$:
$$ \begin{bmatrix} 1 & x^2 - x^3 \\ x + 1 & 1 \end{bmatrix} \approx \begin{bmatrix} 1 & 0 \\ 0 & x^4 - x^2 + 1 \end{bmatrix}. $$
Come verifica, $D_1 = 1$ e $D_2 = \det M = x^4 - x^2 + 1$. La @fig:rcf-smith-steps segue i gradi.
:::

::: figure fig:rcf-smith-steps {fig=a2-rcf-smith-steps width=1.0}
I gradi degli elementi di $M$ nell'@ex:rcf-smith-two attraverso l'algoritmo. Un trattino indica un elemento nullo. Il pivot, incorniciato, ha grado $1$, poi $0$. L'elemento in $(2, 2)$ assume il grado $4 = \deg \det M$.
:::

Per matrici più grandi la formula $d_j = D_j / D_{j-1}$ è una buona verifica, e per quelle piccole è spesso il metodo più rapido. La @fig:rcf-smith-diagonal mostra la struttura di una forma di Smith con i suoi MCD.

::: example ex:rcf-smith-jordan (La forma di Smith di xI - J)
Sia $J = J_2(2) \oplus J_1(2)$ e
$$ xI - J = \begin{bmatrix} x - 2 & -1 & 0 \\ 0 & x - 2 & 0 \\ 0 & 0 & x - 2 \end{bmatrix}. $$
L'elemento $-1$ dà $D_1 = 1$. Ogni minore $2 \times 2$ è un multiplo di $x - 2$, e il minore delle righe $1, 3$ e delle colonne $2, 3$ è $-(x - 2)$. Quindi $D_2 = x - 2$. Infine, $D_3 = (x - 2)^3$. La forma di Smith è $\operatorname{diag}(1, x - 2, (x - 2)^2)$.
:::

::: figure fig:rcf-smith-diagonal {fig=a2-rcf-smith-diagonal width=0.8}
Una matrice $3 \times 4$ in forma di Smith, con $d_1 = 1$, $d_2 = x$ e $d_3 = x^2 (x + 1)$. Ogni freccia indica una divisibilità. A destra ci sono i MCD dei minori, $D_j = d_1 \cdots d_j$.
:::

::: pitfall pit:rcf-row-only (Le operazioni di riga richiedono quelle di colonna)
Con le sole operazioni di riga, $M$ raggiunge una forma triangolare (la forma di Hermite), ma non in generale una forma diagonale. Prendiamo $M = \begin{bmatrix} x & 1 \\ 0 & x \end{bmatrix}$. Ogni riga che le operazioni di riga producono è $f \cdot (x, 1) + g \cdot (0, x)$. Una riga di questo tipo ha la forma $(a, 0)$ solo quando $f = -gx$, e allora $a = -gx^2$. Una riga $(0, b)$ richiede $f = 0$, quindi $b$ è un multiplo di $x$. Una forma diagonale $\operatorname{diag}(a, b)$ avrebbe come determinante un multiplo di $x^3$, non $x^2$. Se si usano anche le operazioni di colonna, la forma di Smith è $\operatorname{diag}(1, x^2)$.
:::

::: check chk:rcf-smith
Trova la forma di Smith di $\begin{bmatrix} x & 0 \\ 0 & x + 1 \end{bmatrix}$ e di $\begin{bmatrix} x - 1 & 0 \\ 0 & x - 1 \end{bmatrix}$ su $\mathbb{Q}[x]$, a partire dai MCD dei minori.
:::
