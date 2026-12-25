---
title: La formula con le permutazioni
source: content/A1-linear-algebra/07-determinants/04-permutations.md
source_hash: "6d411fc5"
translator: agent
reviewed_by: ""
---

L'eliminazione calcola un determinante, ma dipende da scelte: quali righe scambiare, quali pivot usare. Per dimostrare che una funzione con le tre regole esiste, abbiamo bisogno di una formula senza scelte. La troviamo scrivendo ogni riga con i vettori della base standard, come nel caso $2 \times 2$ dell'@eq:det-two. Lo sviluppo passa in rassegna tutti i modi di mettere in ordine $n$ numeri.

## Le permutazioni e il loro segno

Una [permutazione]{.idx} $\sigma$ di $\{1, 2, \dots, n\}$ è un elenco $\sigma(1), \sigma(2), \dots, \sigma(n)$ che contiene ciascuno dei numeri $1, \dots, n$ esattamente una volta. Ci sono $n!$ permutazioni: $n$ scelte per $\sigma(1)$, poi $n - 1$ per $\sigma(2)$, e così via. L'elenco $1, 2, \dots, n$ è la [permutazione identità]{.idx}. Una permutazione è anche una funzione da $\{1, \dots, n\}$ a sé stessa che prende ogni valore una volta, e la [[permutation-matrix|matrice di permutazione]] del Capitolo 3 con le righe $\mathbf{e}_{\sigma(1)}, \dots, \mathbf{e}_{\sigma(n)}$ è quella che le corrisponde.

Un'[inversione]{.idx} di $\sigma$ è una coppia di posizioni $i < j$ con $\sigma(i) > \sigma(j)$: un numero più grande sta davanti a uno più piccolo. L'elenco $3, 1, 2$ ha le due inversioni $3 > 1$ e $3 > 2$. L'elenco $3, 2, 1$ ne ha tre.

::: definition def:permutation-sign (Segno di una permutazione)
Sia $N(\sigma)$ il numero di inversioni della permutazione $\sigma$. Il **segno** di $\sigma$ è
$$ \operatorname{sgn} \sigma = (-1)^{N(\sigma)} . $$
La permutazione è [pari]{.idx} se il suo segno è $1$ e [dispari]{.idx} se il suo segno è $-1$.
:::

L'identità non ha inversioni ed è pari. Disegna la permutazione come $n$ archi dai numeri $1, \dots, n$ in una riga superiore alle posizioni $\sigma(1), \dots, \sigma(n)$ in una riga inferiore. Due archi si incrociano esattamente quando la loro coppia è un'inversione. Quindi il segno ci dice se il numero di incroci è pari o dispari, come mostra la @fig:permutation-sign per $n = 3$.

::: figure fig:permutation-sign {fig=a1-permutation-sign width=1.0}
Le sei permutazioni di $1, 2, 3$ come archi. L'arco da $i$ in alto termina in $\sigma(i)$ in basso, e ogni incrocio è un'inversione. Le tre permutazioni con 0 o 2 incroci sono pari, con segno $+1$; le tre con 1 o 3 incroci sono dispari, con segno $-1$.
:::

::: lemma lem:sign-exchange (Uno scambio cambia il segno)
Se due elementi dell'elenco $\sigma(1), \dots, \sigma(n)$ cambiano posto, il segno della permutazione cambia.
:::

::: proof
Supponiamo prima che i due elementi siano adiacenti, nelle posizioni $i$ e $i + 1$. La coppia di queste due posizioni è un'inversione prima dello scambio esattamente quando non lo è dopo. Ogni altra coppia di elementi mantiene il suo ordine. Quindi $N(\sigma)$ cambia di 1, e il segno cambia.

Supponiamo ora che gli elementi siano nelle posizioni $i < j$, e sia $k = j - i$. Spostiamo l'elemento della posizione $i$ verso destra, oltre i suoi vicini, con $k$ scambi di vicini. Arriva nella posizione $j$, e l'elemento della posizione $j$ ora è nella posizione $j - 1$. Spostiamo quell'elemento verso sinistra con $k - 1$ scambi di vicini, nella posizione $i$. Gli altri elementi tornano nelle loro posizioni. Ci sono stati $2k - 1$ scambi di vicini, un numero dispari, quindi il segno è cambiato un numero dispari di volte.
:::

Quindi ogni modo di riordinare l'elenco $\sigma(1), \dots, \sigma(n)$ in $1, \dots, n$ con degli scambi richiede un numero pari di scambi quando $\sigma$ è pari, e un numero dispari quando $\sigma$ è dispari.

## La formula

::: theorem thm:det-formula (La formula con le permutazioni)
Il determinante di una matrice $A$ di tipo $n \times n$ è
$$ \det A = \sum_{\sigma} \operatorname{sgn} \sigma \; a_{1\sigma(1)} a_{2\sigma(2)} \cdots a_{n\sigma(n)} , $$ {#eq:det-formula}
dove la somma è su tutte le $n!$ permutazioni $\sigma$ di $\{1, \dots, n\}$. Questa funzione soddisfa le tre regole della @def:determinant.
:::

::: proof
Sia $D$ una qualsiasi funzione determinante. La riga $i$ di $A$ è $a_{i1}\mathbf{e}_1 + \dots + a_{in}\mathbf{e}_n$. Sviluppiamo $D(A)$ con la regola 1 in ogni riga, una riga alla volta. Ogni termine sceglie una colonna $f(i)$ in ogni riga $i$:
$$ D(A) = \sum_{f} a_{1f(1)} \cdots a_{nf(n)}\, D(\mathbf{e}_{f(1)}, \dots, \mathbf{e}_{f(n)}) , $$
dove $f$ percorre tutti gli $n^n$ elenchi di indici di colonna. Se due valori di $f$ sono uguali, la matrice ha due righe uguali, e il suo valore è 0 per la regola 2. Quindi restano solo le permutazioni $\sigma$. La matrice con le righe $\mathbf{e}_{\sigma(1)}, \dots, \mathbf{e}_{\sigma(n)}$ diventa $I$ per scambi di righe che riordinano l'elenco $\sigma$. Ogni scambio cambia il segno di $D$ (@prop:axiom-consequences), e per il @lem:sign-exchange il numero di scambi è pari esattamente quando $\sigma$ è pari. Quindi $D(\mathbf{e}_{\sigma(1)}, \dots, \mathbf{e}_{\sigma(n)}) = \operatorname{sgn} \sigma \cdot D(I) = \operatorname{sgn} \sigma$. Questo dà l'@eq:det-formula per $D$, e dimostra di nuovo che esiste al massimo una funzione determinante.

Ora verifichiamo le tre regole per il secondo membro dell'@eq:det-formula. Regola 1: ogni termine ha esattamente un fattore dalla riga $i$, così ogni termine, e la somma, è lineare nella riga $i$. Regola 3: per $A = I$ un termine è non nullo solo se $\sigma(i) = i$ per ogni $i$, e l'identità dà $1$. Regola 2: siano le righe $i$ e $k$ di $A$ uguali, con $i \neq k$. Accoppiamo ogni permutazione $\sigma$ con la permutazione $\sigma'$ in cui $\sigma(i)$ e $\sigma(k)$ sono scambiati. Per il @lem:sign-exchange, $\operatorname{sgn} \sigma' = -\operatorname{sgn} \sigma$. I due prodotti sono uguali, perché $a_{i\sigma(k)} a_{k\sigma(i)} = a_{k\sigma(k)} a_{i\sigma(i)}$ quando le righe $i$ e $k$ coincidono. Quindi i termini si annullano a coppie, e la somma è 0.
:::

::: lean thm:det-formula
:::

I libri chiamano l'@eq:det-formula la [formula di Leibniz]{.idx}, e le note ne raccontano la storia. Ogni termine prende un elemento da ogni riga e uno da ogni colonna, come torri su una scacchiera che non si minacciano a vicenda. Per $n = 2$ le permutazioni sono $1, 2$ (pari) e $2, 1$ (dispari), e questo dà $a_{11}a_{22} - a_{12}a_{21}$. Per $n = 3$ le sei permutazioni danno sei termini:
$$ \det A = a_{11}a_{22}a_{33} + a_{12}a_{23}a_{31} + a_{13}a_{21}a_{32} - a_{11}a_{23}a_{32} - a_{12}a_{21}a_{33} - a_{13}a_{22}a_{31} . $$ {#eq:det-three}
I tre termini con segno più appartengono a $1,2,3$ e $2,3,1$ e $3,1,2$; i tre con segno meno appartengono a $1,3,2$ e $2,1,3$ e $3,2,1$. Con le righe $\mathbf{u}$, $\mathbf{v}$, $\mathbf{w}$ questa è la formula a sei termini della @prop:triple-product. Così
$$ \det \begin{bmatrix} \mathbf{u} \\ \mathbf{v} \\ \mathbf{w} \end{bmatrix} = \mathbf{u} \cdot (\mathbf{v} \times \mathbf{w}) , $$ {#eq:det-triple}
come annunciato nel Capitolo 1.

Per $n = 4$ ci sono 24 termini, e per $n = 10$ ce ne sono $3\,628\,800$. La formula serve per le dimostrazioni, non per il calcolo.

## Righe e colonne

::: proposition prop:det-transpose (La trasposta)
Per ogni matrice quadrata $A$, $\det A^{\mathsf T} = \det A$.
:::

::: proof
Il termine di $\sigma$ nell'@eq:det-formula per $A^{\mathsf T}$ è $\operatorname{sgn} \sigma \; a_{\sigma(1)1} \cdots a_{\sigma(n)n}$. Mettiamo i suoi fattori nell'ordine delle loro righe. Il fattore dalla riga $i$ è $a_{i\tau(i)}$, dove $\tau$ è la [permutazione inversa]{.idx}: $\tau(i) = j$ quando $\sigma(j) = i$. Quindi il termine è $\operatorname{sgn} \sigma \; a_{1\tau(1)} \cdots a_{n\tau(n)}$. Una coppia di posizioni $j < l$ è un'inversione di $\sigma$ esattamente quando la coppia di valori $\sigma(l) < \sigma(j)$ è un'inversione di $\tau$. Quindi $\sigma$ e $\tau$ hanno lo stesso numero di inversioni e lo stesso segno. Quando $\sigma$ scorre su tutte le permutazioni, lo stesso fa $\tau$. La somma per $A^{\mathsf T}$ è la somma per $A$.
:::

Quindi ogni enunciato sulle righe vale anche per le colonne. Il determinante è lineare in ogni colonna, ed è 0 quando due colonne sono uguali o una colonna è nulla. Uno scambio di due colonne cambia il suo segno, e aggiungere un multiplo di una colonna a un'altra non cambia nulla. L'area della @sec:volume non distingue se gli spigoli sono le righe o le colonne.

::: pitfall pit:sarrus
Per le matrici $3 \times 3$ esiste uno schema per l'@eq:det-three. È la regola di Sarrus: copia le prime due colonne a destra, somma i prodotti lungo le tre diagonali che scendono verso destra, e sottrai quelli lungo le tre che salgono. Questo schema non si estende. Per $n = 4$ dà 8 prodotti, non i 24 della formula.
:::

::: check chk:permutations
1. Trova il segno della permutazione $2, 4, 1, 3$ contando le sue inversioni.
2. Quale termine dell'@eq:det-formula ha gli elementi $a_{13}$, $a_{21}$ e $a_{32}$, e qual è il suo segno?
3. Usa l'@eq:det-three per calcolare $\det \begin{bmatrix} 1 & 0 & 2 \\ 3 & 1 & 0 \\ 0 & 2 & 1 \end{bmatrix}$.
:::
