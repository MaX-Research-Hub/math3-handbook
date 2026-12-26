---
title: I diagrammi A, D ed E altrove
source: content/A9-lie-algebras/09-dynkin-classification/09-dynk-ade.md
source_hash: "09b1fb65"
translator: agent
reviewed_by: ""
---

I diagrammi con archi semplici sono $A_n$, $D_n$, $E_6$, $E_7$ ed $E_8$. Compaiono in diverse altre classificazioni che iniziano senza alcuna algebra di Lie. Questa sezione ne mostra una e poi ricava da questi gli altri diagrammi.

## Quiver

Un quiver è un grafo orientato, e una sua rappresentazione assegna uno spazio vettoriale a ogni vertice e un'applicazione lineare a ogni freccia (@def:lmod-quiver-representation). Le rappresentazioni sono moduli sull'algebra dei cammini (@prop:lmod-quiver-modules). Hanno somme dirette, e una rappresentazione non nulla è indecomponibile se non è somma diretta di due rappresentazioni non nulle. Consideriamo spazi di dimensione finita su un campo algebricamente chiuso $k$. Il vettore delle dimensioni $d$ di una rappresentazione ha in posizione $i$ la dimensione dello spazio nel vertice $i$.

::: proposition prop:dynk-gabriel (Teorema di Gabriel, senza dimostrazione) {lean="none: Mathlib has no quiver representations of finite type, and the book gives no proof"}
Sia $\Omega$ un quiver connesso finito. Ha solo un numero finito di rappresentazioni indecomponibili a meno di isomorfismo se e solo se il suo grafo, tolte le orientazioni, è uno tra $A_n$, $D_n$, $E_6$, $E_7$ ed $E_8$. In tal caso, il vettore delle dimensioni stabilisce una biiezione tra le classi di isomorfismo delle rappresentazioni indecomponibili e le radici positive, scritte come vettori di coefficienti nelle radici semplici.
:::

La dimostrazione si trova in [@gabriel1972]. Il numero delle classi non dipende dalle orientazioni delle frecce, poiché le radici positive non ne dipendono.

::: example ex:dynk-quiver-a3 (Il quiver di tipo $A_3$)
Prendiamo il quiver $1 \to 2 \to 3$. Per la proposizione ci sono sei rappresentazioni indecomponibili, una per ogni radice positiva di $A_3$. Hanno lo spazio $k$ in alcuni vertici in fila, l'identità tra loro e $0$ altrove.

| Radice positiva | Vettore delle dimensioni | Rappresentazione |
| --- | --- | --- |
| $\alpha_1$ | $(1, 0, 0)$ | $k \to 0 \to 0$ |
| $\alpha_2$ | $(0, 1, 0)$ | $0 \to k \to 0$ |
| $\alpha_3$ | $(0, 0, 1)$ | $0 \to 0 \to k$ |
| $\alpha_1 + \alpha_2$ | $(1, 1, 0)$ | $k \to k \to 0$ |
| $\alpha_2 + \alpha_3$ | $(0, 1, 1)$ | $0 \to k \to k$ |
| $\alpha_1 + \alpha_2 + \alpha_3$ | $(1, 1, 1)$ | $k \to k \to k$ |

Quindi due applicazioni lineari $V_1 \to V_2 \to V_3$ sono descritte a meno di isomorfismo da sei numeri, le molteplicità di queste rappresentazioni. L'@exr:dynk-gabriel dimostra questo caso.
:::

Perché i diagrammi compaiono? Per un vettore delle dimensioni $d$ poniamo
$$ q(d) = \sum_i d_i^2 - \sum_{i \to j} d_id_j . $$ {#eq:dynk-quiver-form}
La prima somma è la dimensione del gruppo di tutti i cambi di base. La seconda è la dimensione dello spazio di tutte le rappresentazioni con vettore delle dimensioni $d$. Uno scalare comune in tutti gli spazi non cambia nulla. Quindi le classi possono essere in numero finito solo se $q(d) \geq 1$ per ogni $d \neq 0$ con componenti $\geq 0$. Ma $q(d) = \tfrac12(\beta, \beta)$ per $\beta = \sum d_i\alpha_i$, se tutte le $\alpha_i$ hanno quadrato della lunghezza $2$ e il grafo fornisce i prodotti scalari. Quindi la condizione sul quiver è la condizione della Sezione 9.4 su un insieme di vettori: le lunghezze devono essere positive. Per le radici positive $q(d) = 1$.

## Piegatura

I diagrammi con frecce si possono ottenere da quelli senza. Alcuni diagrammi dei tipi A, D ed E hanno una simmetria, una permutazione $\sigma$ dei vertici che conserva gli archi. Prendiamo la media di ogni orbita di radici semplici.

::: example ex:dynk-fold-d4 (Da $D_4$ a $G_2$)
Il diagramma $D_4$ ha il vertice $2$ al centro, e $\sigma$ permuta ciclicamente i vertici $1, 3, 4$. Poniamo
$$ \beta_1 = \tfrac13(\alpha_1 + \alpha_3 + \alpha_4), \qquad \beta_2 = \alpha_2 . $$
Le tre radici in $\beta_1$ sono ortogonali, quindi $(\beta_1, \beta_1) = \tfrac19 \cdot 6 = \tfrac23$. Inoltre $(\beta_2, \beta_2) = 2$ e $(\beta_1, \beta_2) = \tfrac13 \cdot (-3) = -1$. Dunque $\langle\beta_1, \beta_2\rangle = -1$ e $\langle\beta_2, \beta_1\rangle = -2 : \tfrac23 = -3$. Questa è la matrice di Cartan di $G_2$ con $\beta_1$ corta.
:::

Lo stesso calcolo funziona quando $\sigma$ ha ordine $2$ e nessun arco unisce due vertici della stessa orbita. Un vertice fissato da $\sigma$ dà una radice lunga con quadrato della lunghezza $2$. Un'orbita con due vertici dà una radice corta con quadrato della lunghezza $1$. Una radice lunga e una radice corta unite hanno prodotto scalare $-1$, e due corte hanno $-\tfrac12$.

| Diagramma | Orbite | Risultato |
| --- | --- | --- |
| $A_{2n-1}$, $n \geq 2$ | $\{i, 2n - i\}$ per $i < n$, e $\{n\}$ | $C_n$ |
| $D_{n+1}$, $n \geq 3$ | $\{i\}$ per $i < n$, e $\{n, n + 1\}$ | $B_n$ |
| $E_6$ | $\{2\}, \{4\}, \{3, 5\}, \{1, 6\}$ | $F_4$ |
| $D_4$ | $\{2\}, \{1, 3, 4\}$ | $G_2$ |

In $E_6$ le orbite formano la catena $\{2\}, \{4\}, \{3, 5\}, \{1, 6\}$ con due radici lunghe e due corte, quindi è la catena $1, 2, 3, 4$ di $F_4$ (@fig:dynk-folding). In $A_{2n-1}$ l'unica radice lunga è l'ultima, come in $C_n$. In $D_{n+1}$ l'unica radice corta è l'ultima, come in $B_n$. Quindi i tipi A, D ed E contengono tutta la classificazione: gli altri quattro tipi si ottengono da essi con le simmetrie.

::: figure fig:dynk-folding {fig=a9-dynk-folding width=0.95}
Piegatura lungo una simmetria: $E_6$ dà $F_4$ (a sinistra) e $D_4$ dà $G_2$ (a destra). I vertici di un'orbita stanno l'uno sopra l'altro e hanno lo stesso colore. I numeri nei diagrammi inferiori sono quelli di $F_4$ e $G_2$.
:::

::: check chk:dynk-ade
1. Quante rappresentazioni indecomponibili ha un quiver con grafo $D_4$ a meno di isomorfismo?
2. Calcola $q(d)$ per il quiver con un vertice al centro, quattro frecce dagli altri vertici verso di esso, e $d = (2; 1, 1, 1, 1)$. Che cosa dice il risultato sul numero delle classi?
3. Piega $A_3$ lungo la sua simmetria e trova la matrice di Cartan delle due medie.
:::
