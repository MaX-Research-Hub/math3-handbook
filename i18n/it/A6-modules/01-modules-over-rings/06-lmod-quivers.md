---
title: Rappresentazioni di quiver
source: content/A6-modules/01-modules-over-rings/06-lmod-quivers.md
source_hash: "c154087d"
translator: agent
reviewed_by: ""
---

Un $k[x]$-modulo è uno spazio vettoriale con una matrice. E se ci sono più matrici, senza alcuna condizione, che collegano più spazi? Un quiver registra la forma di questi dati, e la sua algebra dei cammini è l'anello i cui moduli sono esattamente tali dati.

## Quiver e loro rappresentazioni

Un **quiver** $Q$ è un grafo orientato: un insieme finito di vertici, un insieme finito di frecce e, per ogni freccia $a$, un vertice sorgente $s(a)$ e un vertice codominio $t(a)$. Sono ammesse cappi e più frecce tra gli stessi due vertici. Tre quiver ricorrono spesso:

- $A_2$: due vertici $1$ e $2$ e una freccia $1 \to 2$.
- Il quiver con cappio: un vertice e una freccia da esso a se stesso.
- Il quiver di Kronecker: due vertici e due frecce $1 \to 2$.

::: definition def:lmod-quiver-representation (Rappresentazione di un quiver)
Sia $Q$ un quiver e $k$ un campo. Una **rappresentazione di un quiver** $Q$ su $k$ è una scelta di uno spazio vettoriale $V_i$ per ogni vertice $i$ e di un'applicazione lineare $V_a : V_{s(a)} \to V_{t(a)}$ per ogni freccia $a$. Un morfismo $f : V \to W$ di rappresentazioni è una scelta di applicazioni lineari $f_i : V_i \to W_i$ tali che $f_{t(a)} V_a = W_a f_{s(a)}$ per ogni freccia $a$. Il vettore di dimensione di $V$ elenca i numeri $\dim V_i$.
:::

::: lean def:lmod-quiver-representation
:::

Quando tutti i $V_i$ hanno dimensione finita, una rappresentazione è un elenco di matrici, una per ogni freccia, delle dimensioni opportune. Una rappresentazione del quiver con cappio è uno spazio $V$ con una matrice $A : V \to V$, cioè un $k[x]$-modulo. Un morfismo è una matrice $f$ con $fA = Bf$, un omomorfismo di $k[x]$-moduli. Una rappresentazione del quiver di Kronecker è una coppia di matrici $A, B : V_1 \to V_2$, senza alcuna condizione.

Le somme dirette si formano vertice per vertice: $(V \oplus W)_i = V_i \oplus W_i$, con matrici a blocchi diagonali sulle frecce. Una rappresentazione è indecomponibile se non è nulla e non è la somma diretta di due rappresentazioni non nulle.

## Il quiver con una freccia

Le rappresentazioni di $A_2$ sono le matrici $A : V_1 \to V_2$. Qui possiamo elencarle tutte (@fig:lmod-quiver).

::: proposition prop:lmod-two-vertex (Rappresentazioni di una freccia) {lean="none: this library has not stated the direct sum yet"}
Ogni rappresentazione $A : V_1 \to V_2$ di $A_2$ di dimensione finita è una somma diretta di copie di tre rappresentazioni indecomponibili:
$$
S_1 = (k \to 0), \qquad S_2 = (0 \to k), \qquad P_1 = (k \xrightarrow{1} k).
$$
Se $A$ ha rango $r$, ci sono $r$ copie di $P_1$, $\dim V_1 - r$ copie di $S_1$ e $\dim V_2 - r$ copie di $S_2$.
:::

::: proof
Un isomorfismo di rappresentazioni $(f_1, f_2)$ trasforma $A$ in $f_2 A f_1^{-1}$, un cambio di base in ogni spazio. Per la forma normale per rango di A1, esistono basi in cui $A = \begin{pmatrix} I_r & 0 \\ 0 & 0 \end{pmatrix}$. I primi $r$ vettori di base di $V_1$, ciascuno con la sua immagine, danno $r$ copie di $P_1$. Gli altri vettori di base di $V_1$ vanno in $0$ e danno le copie di $S_1$. Gli altri vettori di base di $V_2$ non sono nell'immagine e danno le copie di $S_2$. Le rappresentazioni $S_1$ e $S_2$ hanno dimensione totale $1$, quindi sono indecomponibili. Una scomposizione di $P_1$ in due addendi non nulli dovrebbe essere $(k \to 0) \oplus (0 \to k)$, con l'applicazione $0$, ma l'applicazione di $P_1$ non è $0$.
:::

::: figure fig:lmod-quiver {fig=a6-lmod-quiver width=0.9}
Il quiver $A_2$ e le sue tre rappresentazioni indecomponibili $S_1 = (k \to 0)$, $P_1 = (k \to k)$ e $S_2 = (0 \to k)$. In basso, la matrice $\begin{pmatrix} 1 & 0 & 0 \\ 0 & 1 & 0 \end{pmatrix} : k^3 \to k^2$ di rango $2$, scomposta come $P_1 \oplus P_1 \oplus S_1$.
:::

Il numero di copie dipende solo da $r$ e dalle dimensioni, quindi la scomposizione è unica a meno dell'ordine; il Capitolo 9 dimostra un'analoga univocità per ogni modulo di lunghezza finita.

Per il quiver con cappio ci sono infinite rappresentazioni indecomponibili: su un campo algebricamente chiuso sono i blocchi di Jordan $J_n(\lambda)$, come nel Capitolo 4. Per il quiver di Kronecker l'elenco è ancora più lungo, e Kronecker lo trovò nel 1890 per coppie di matrici; l'@exr:lmod-kronecker tratta il vettore di dimensione $(1, 1)$. Gabriel dimostrò nel 1972 che un quiver connesso ha solo un numero finito di rappresentazioni indecomponibili esattamente quando il suo grafo sottostante è un diagramma di Dynkin di tipo A, D o E [@gabriel1972].

## L'algebra dei cammini

Un cammino in $Q$ è una successione di frecce $a_1, \dots, a_m$ con $t(a_j) = s(a_{j+1})$, scritta $a_m \cdots a_2 a_1$ come una composizione di applicazioni. Per ogni vertice $i$ esiste anche un cammino $e_i$ di lunghezza $0$.

::: definition def:lmod-path-algebra (Algebra dei cammini) {lean="none: Mathlib has paths in a quiver but no path algebra, the ring with the paths as a basis and concatenation as the product"}
L'**algebra dei cammini** $kQ$ è lo spazio vettoriale con base i cammini di $Q$. Il prodotto di due cammini $q$ e $p$ è il cammino $qp$ ($p$ prima, poi $q$) se $p$ termina dove $q$ inizia, e $0$ altrimenti. La somma $e_1 + \dots + e_n$ dei cammini di lunghezza $0$ è l'unità.
:::

::: example ex:lmod-path-algebras (Tre algebre dei cammini)
1. Per $A_2$ i cammini sono $e_1$, $e_2$ e $a$. I prodotti sono $e_i^2 = e_i$, $e_1e_2 = e_2e_1 = 0$, $ae_1 = e_2a = a$, e tutti gli altri prodotti sono $0$. L'applicazione $e_1 \mapsto E_{11}$, $e_2 \mapsto E_{22}$ e $a \mapsto E_{21}$ dà un isomorfismo di $kA_2$ con le matrici $2 \times 2$ triangolari inferiori, una copia di $T_2(k)$.
2. Per il quiver con cappio i cammini sono $e, x, x^2, \dots$, e $kQ = k[x]$.
3. Per il quiver con un vertice e due cappi $x$ e $y$, i cammini sono le parole in $x$ e $y$, e $kQ$ è l'algebra libera $k\langle x, y\rangle$. I suoi moduli sono spazi vettoriali con due matrici che non necessariamente commutano. I $k[x, y]$-moduli della @sec:lmod-concrete sono i moduli sul suo quoziente per l'ideale bilatero generato da $xy - yx$.
:::

::: proposition prop:lmod-quiver-modules (Le rappresentazioni sono moduli) {lean="none: the proof rests on the path algebra, which is not in Lean yet"}
Le rappresentazioni di $Q$ e i $kQ$-moduli sinistri sono gli stessi dati. A una rappresentazione $V$ si associa $M = \bigoplus_i V_i$, con $e_i$ che agisce come la proiezione su $V_i$ e una freccia $a$ che agisce come $V_a$ su $V_{s(a)}$ e come $0$ sugli altri $V_j$. A un modulo $M$ si associano gli spazi $V_i = e_iM$, e come $V_a$ si prende l'azione di $a$ su $e_{s(a)}M$. I morfismi di rappresentazioni sono gli omomorfismi di $kQ$-moduli.
:::

::: proof
Gli elementi $e_i$ sono idempotenti con $e_ie_j = 0$ per $i \neq j$ e somma $1$, quindi $M = \bigoplus e_iM$ per ogni modulo $M$, per il ragionamento del @thm:lmod-summands-idempotents applicato $n$ volte. Poiché $a = e_{t(a)}ae_{s(a)}$, la freccia $a$ manda $e_{s(a)}M$ in $e_{t(a)}M$ e annulla gli altri $e_jM$. Quindi un modulo dà una rappresentazione, e l'azione di ogni cammino è determinata dalle azioni delle frecce, per cui le due costruzioni sono inverse. Un'applicazione lineare $f : M \to N$ commuta con tutti gli $e_i$ esattamente quando è un elenco di applicazioni $f_i : e_iM \to e_iN$, e commuta con una freccia $a$ esattamente quando $f_{t(a)}V_a = W_af_{s(a)}$.
:::

Quindi lo studio dei moduli sull'anello triangolare $T_2(k)$ è lo studio di singole matrici tra due spazi, e la @prop:lmod-two-vertex elenca tutti i suoi moduli di dimensione finita. Le rappresentazioni di quiver forniscono molti anelli i cui moduli si possono disegnare, e serviranno come esempi lungo tutto il libro: moduli proiettivi nel Capitolo 3, lunghezza nel Capitolo 9 e il radicale nel Capitolo 12.

::: check chk:lmod-quivers
1. Scomponi in indecomponibili la rappresentazione $\begin{pmatrix} 1 & 2 \\ 2 & 4 \end{pmatrix} : k^2 \to k^2$ di $A_2$.
2. Qual è la dimensione di $kQ$ per il quiver $1 \to 2 \to 3$?
3. Quale $kA_2$-modulo è l'ideale sinistro $kA_2 e_1$?
:::
