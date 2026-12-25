---
title: Frecce ed elenchi
source: content/A1-linear-algebra/01-vectors/01-arrows-and-lists.md
source_hash: "61a322f3"
translator: agent
reviewed_by: ""
---

Una nave lascia il porto e naviga 3 chilometri a est e 2 chilometri a nord. Disegna il porto nell'origine di una griglia con un quadretto per ogni chilometro. Il viaggio è la freccia da $(0, 0)$ a $(3, 2)$ nella @fig:vectors-opening. Un'altra nave parte da un punto 4 chilometri a est del porto e compie lo stesso viaggio. La sua freccia parte da $(4, 0)$ e arriva a $(7, 2)$. Ha un punto di partenza diverso, ma la stessa lunghezza e la stessa direzione, e gli stessi due numeri la descrivono: 3 a est, 2 a nord.

Quindi un viaggio è determinato da due numeri, e una freccia è il disegno di quei numeri. Li scriviamo in colonna:

$$ \mathbf{v} = \begin{bmatrix} 3 \\ 2 \end{bmatrix}. $$

La colonna è l'oggetto con cui calcoliamo. La freccia è l'oggetto che osserviamo. Il resto di questo capitolo passa di continuo dall'una all'altra.

::: definition def:vector (Vettore)
Sia $n$ un intero positivo. Un **vettore** con $n$ componenti è un elenco di $n$ numeri reali $v_1, \dots, v_n$, scritto in colonna. Il numero $v_i$ è la componente $i$ del vettore. Due vettori con $n$ componenti sono uguali quando le loro componenti coincidono in ogni posizione. L'insieme di tutti i vettori con $n$ componenti è $\mathbb{R}^n$.
:::

Nella libreria Lean di questo libro un vettore con $n$ componenti è una funzione dalle $n$ posizioni $0, 1, \dots, n - 1$ ai numeri reali. Lean conta le posizioni da 0, il libro le conta da 1.

::: lean def:vector
:::

In questo capitolo i vettori sono lettere in grassetto, $\mathbf{u}$, $\mathbf{v}$, $\mathbf{w}$, e i numeri sono lettere normali. Nel testo risparmiamo spazio e scriviamo la colonna $\mathbf{v}$ qui sopra come $\mathbf{v} = (3, 2)$. Anche con le parentesi tonde si tratta di una colonna.

## I due punti di vista

Per $n = 2$ il vettore $\mathbf{v} = (v_1, v_2)$ ha un disegno: la freccia dall'origine al punto di coordinate $(v_1, v_2)$. La prima componente dice di quanto si sposta la freccia lungo l'asse $x$, e la seconda di quanto lungo l'asse $y$. Ogni punto del piano è la punta di esattamente una di queste frecce, quindi i vettori di $\mathbb{R}^2$ e i punti del piano sono in corrispondenza biunivoca. Per $n = 3$ vale lo stesso nello spazio con tre assi, e la @fig:arrow-in-space nella @sec:dot-length-angle mostra la freccia di $(1, 2, 2)$.

Una freccia può anche partire da un punto diverso dall'origine. La freccia da $P = (p_1, p_2)$ a $Q = (q_1, q_2)$ si sposta di $q_1 - p_1$ lungo l'asse $x$ e di $q_2 - p_2$ lungo l'asse $y$, quindi è il disegno del vettore $(q_1 - p_1, q_2 - p_2)$. Due frecce con la stessa lunghezza e la stessa direzione danno le stesse due differenze, quindi sono disegni dello stesso vettore. È per questo che le frecce grigie della @fig:vectors-opening mostrano tutte $\mathbf{v}$.

::: example ex:arrow-between-points (Una freccia tra due punti)
La freccia da $P = (1, 2)$ a $Q = (4, 4)$ si sposta di $4 - 1 = 3$ a est e di $4 - 2 = 2$ a nord. Mostra il vettore $(3, 2)$, lo stesso vettore della freccia dall'origine a $(3, 2)$. La freccia da $Q$ a $P$ mostra $(-3, -2)$, un vettore diverso: ha la stessa lunghezza ma il verso opposto.
:::

::: example ex:vectors-in-space (Vettori con tre componenti)
Il vettore $\mathbf{a} = (1, 2, 2)$ in $\mathbb{R}^3$ è la freccia dall'origine al punto che si raggiunge con 1 unità lungo l'asse $x$, 2 lungo l'asse $y$ e 2 verso l'alto. I vettori $(1, 2, 2)$ e $(2, 1, 2)$ hanno le stesse componenti in ordine diverso, e non sono uguali: le loro frecce arrivano a punti diversi.
:::

Anche i vettori $(3, 2)$ e $(3, 2, 0)$ non sono uguali, e non si confrontano affatto: il primo sta in $\mathbb{R}^2$ e il secondo in $\mathbb{R}^3$. Un vettore porta sempre con sé il suo numero di componenti. Allo stesso modo la riga di una tabella «mele 4, pane 1» non è un vettore finché non stabiliamo quale componente è quale. L'elenco $(4, 1)$ con la regola «la componente 1 conta le mele, la componente 2 conta il pane» è un vettore. La @sec:r-n usa questi vettori per i dati.

::: pitfall
Un punto e un vettore non sono la stessa cosa, anche se ogni vettore di $\mathbb{R}^2$ corrisponde a un punto. Il punto $(3, 2)$ è un luogo; il vettore $(3, 2)$ è uno spostamento, e può partire da qualsiasi punto. Quando disegni un vettore che non parte dall'origine, controlla che le coordinate della punta meno quelle della coda diano le sue componenti.
:::

::: pitfall
L'ordine delle componenti conta. $(2, 1)$ è 2 a est e 1 a nord; $(1, 2)$ è 1 a est e 2 a nord. Leggi le componenti di una colonna dall'alto in basso, e abbinale agli assi nell'ordine $x$, $y$, $z$.
:::

::: check chk:arrows-and-lists
1. Quale vettore mostra la freccia da $(2, -1)$ a $(5, 3)$?
2. Una freccia mostra il vettore $(4, -2)$ e parte da $(1, 1)$. Dove arriva?
3. I vettori $(0, 0)$ e $(0, 0, 0)$ sono uguali?
:::
