---
title: Basi e rango
source: content/A2-advanced-linear-algebra/11-tensor-products/03-tp-bases.md
source_hash: "3c4e5bcb"
translator: agent
reviewed_by: ""
---

La proprietà universale dice che cosa fa $V \otimes W$, ma non quanto è grande. Una base risponde a questa domanda.

::: theorem thm:tp-basis (La base di un prodotto tensoriale)
Siano $e_1, \dots, e_m$ una base di $V$ e $f_1, \dots, f_n$ una base di $W$. Allora gli $mn$ tensori $e_i \otimes f_j$ formano una base di $V \otimes W$. In particolare
$$ \dim (V \otimes W) = \dim V \cdot \dim W. $$ {#eq:tp-dimension}
:::

::: proof
*Generazione.* Sia $v = \sum_i v_i e_i$ e $w = \sum_j w_j f_j$. Poiché $\otimes$ è bilineare,
$$ v \otimes w = \sum_{i=1}^{m} \sum_{j=1}^{n} v_i w_j \, e_i \otimes f_j. $$ {#eq:tp-pure-coordinates}
Quindi ogni tensore puro è una combinazione degli $e_i \otimes f_j$, e per la @prop:tp-sum-of-pure lo è ogni tensore.

*Indipendenza.* Siano $\varepsilon_1, \dots, \varepsilon_m$ la base duale di $V^{*}$ e $\varphi_1, \dots, \varphi_n$ la base duale di $W^{*}$ (@thm:dual-basis): $\varepsilon_k(v) = v_k$ e $\varphi_l(w) = w_l$. Per ogni coppia $(k, l)$ l'applicazione $(v, w) \mapsto \varepsilon_k(v)\varphi_l(w)$ è bilineare, quindi esiste un'applicazione lineare $c_{kl} : V \otimes W \to F$ tale che $c_{kl}(v \otimes w) = v_k w_l$. In particolare $c_{kl}(e_i \otimes f_j)$ vale 1 quando $(i, j) = (k, l)$ e 0 altrimenti. Se $\sum_{i, j} t_{ij}\, e_i \otimes f_j = 0$, applicando $c_{kl}$ si ottiene $t_{kl} = 0$. Ciò vale per ogni $(k, l)$.
:::

::: lean thm:tp-basis
:::

Lo stesso ragionamento vale per spazi di dimensione infinita con basi $(e_i)_{i \in I}$ e $(f_j)_{j \in J}$: gli $e_i \otimes f_j$ formano una base di $V \otimes W$. In particolare $F[x] \otimes F[y]$ ha per base i tensori $x^a \otimes y^b$ ed è isomorfo allo spazio $F[x, y]$ dei polinomi in due variabili tramite $p \otimes q \mapsto p(x)q(y)$.

## Tensori come matrici

Per il @thm:tp-basis un tensore $t \in V \otimes W$ ha una sola espressione $t = \sum_{i, j} t_{ij}\, e_i \otimes f_j$. Chiamiamo matrice dei coefficienti di $t$ nelle due basi la matrice $[t_{ij}]$ di dimensione $m \times n$. L'applicazione $t \mapsto [t_{ij}]$ è un isomorfismo da $V \otimes W$ a $F^{m \times n}$ e, per l'@eq:tp-pure-coordinates, manda un tensore puro $v \otimes w$ nella matrice $[v_i w_j]$, cioè nel prodotto esterno dei vettori delle coordinate.

Per $V = F^m$ e $W = F^n$ con le loro basi canoniche si ottiene
$$ F^m \otimes F^n \cong F^{m \times n}, \qquad v \otimes w \mapsto v w^{\mathsf T}. $$ {#eq:tp-matrices}
Quindi il prodotto esterno della @sec:tp-problem è un prodotto tensoriale, come speravamo. Per $v = (1, 2, -1)$ e $w = (2, 0, 3)$ il tensore $v \otimes w$ ha la matrice dei coefficienti della @fig:tp-opening:
$$ v w^{\mathsf T} = \begin{bmatrix} 2 & 0 & 3 \\ 4 & 0 & 6 \\ -2 & 0 & -3 \end{bmatrix}. $$

Il tensore dipende solo da $v$ e $w$; la matrice dipende anche dalle basi. Se le nuove coordinate sono $P^{-1}v$ e $Q^{-1}w$ con $P$ e $Q$ invertibili, per linearità la matrice dei coefficienti $C$ di ogni tensore diventa $P^{-1} C Q^{-\mathsf T}$. Moltiplicare per matrici invertibili da sinistra e da destra non cambia il rango, e questo porta a una definizione di rango dei tensori che non ha bisogno di una base.

::: definition def:tp-tensor-rank (Rango di un tensore)
Il **rango tensoriale** di $t \in V \otimes W$ è il più piccolo numero $r$ tale che $t$ sia somma di $r$ tensori puri. Il tensore nullo ha rango 0.
:::

::: lean def:tp-tensor-rank
:::

I tensori puri non nulli sono i tensori di rango 1. Per un tensore in due fattori il rango è un numero familiare.

::: proposition prop:tp-rank-matrix (Il rango tensoriale è il rango della matrice) {lean="none: this library has the tensor rank, but not its link with the rank of the coefficient matrix; the proof is long"}
Il rango tensoriale di $t \in V \otimes W$ è il rango della sua matrice dei coefficienti in una qualsiasi coppia di basi.
:::

::: proof
Se $t = \sum_{k=1}^{r} v_k \otimes w_k$, la matrice dei coefficienti è $C = \sum_k a_k b_k^{\mathsf T}$ con i vettori delle coordinate $a_k$ di $v_k$ e $b_k$ di $w_k$, quindi le sue colonne appartengono al sottospazio generato da $a_1, \dots, a_r$ e $\operatorname{rank} C \le r$. Viceversa, con una base $a_1, \dots, a_r$ dello spazio delle colonne si scrive $C$ come somma $\sum_k a_k b_k^{\mathsf T}$ di $r$ prodotti esterni, e ciò dà $t$ come somma di $r$ tensori puri. L'@exr:tp-rank-matrix completa i dettagli.
:::

In particolare, un tensore non nullo è puro esattamente quando la sua matrice dei coefficienti ha rango 1, cioè quando tutti i suoi minori $2 \times 2$ $t_{ij} t_{kl} - t_{il} t_{kj}$ si annullano. Il tensore $e_1 \otimes e_1 + e_2 \otimes e_2$ del @pit:tp-not-pure ha matrice dei coefficienti $I$, di rango 2, quindi non è puro.

## Regole per i prodotti tensoriali di spazi

Il prodotto tensoriale si comporta come un prodotto tra numeri: è commutativo, associativo e distributivo rispetto alle somme dirette, e $F$ ne è l'unità. Ognuna di queste proprietà vale nel senso dell'esistenza di un isomorfismo naturale.

::: theorem thm:tp-isomorphisms (Commutatività, associatività, unità e distributività)
Siano $U$, $V$, $V_1$, $V_2$ e $W$ spazi vettoriali di dimensione finita su $F$. Esistono isomorfismi lineari unici
$$ V \otimes W \to W \otimes V, \qquad v \otimes w \mapsto w \otimes v, $$
$$ (U \otimes V) \otimes W \to U \otimes (V \otimes W), \qquad (u \otimes v) \otimes w \mapsto u \otimes (v \otimes w), $$
$$ F \otimes V \to V, \qquad c \otimes v \mapsto cv, $$
$$ (V_1 \oplus V_2) \otimes W \to (V_1 \otimes W) \oplus (V_2 \otimes W), \qquad (v_1 + v_2) \otimes w \mapsto (v_1 \otimes w, v_2 \otimes w). $$
:::

::: proof
Ogni applicazione nasce da un'applicazione bilineare per la proprietà universale, che ne garantisce anche l'unicità, e manda una base in una base per il @thm:tp-basis. Per la prima, $(v, w) \mapsto w \otimes v$ è bilineare e l'applicazione manda $e_i \otimes f_j$ in $f_j \otimes e_i$. La terza è stata fatta nell'@ex:tp-f-tensor-v. La seconda richiede un passo in più, perché $(U \otimes V) \otimes W$ è costruito a partire dallo spazio $U \otimes V$; l'@exr:tp-associative la fa, e l'@exr:tp-distributive fa la quarta.
:::

::: lean thm:tp-isomorphisms
:::

Gli isomorfismi valgono per spazi di qualsiasi dimensione, con le stesse dimostrazioni e con le applicazioni inverse al posto delle basi [@roman2008, Capitolo 14]. Grazie al secondo scriviamo $U \otimes V \otimes W$ e $u \otimes v \otimes w$ senza parentesi.

Quando $W = V$ il primo isomorfismo è un'applicazione $V \otimes V \to V \otimes V$ che non è l'identità: in termini di matrici dei coefficienti è la trasposizione. Il Capitolo 12 studia i tensori che essa fissa e quelli che essa cambia di segno.

## Tre fattori

Un tensore in $U \otimes V \otimes W$, con basi di $m$, $n$ e $p$ elementi, è una tabella $t_{ijk}$ di $mnp$ numeri, una scatola di numeri al posto di un rettangolo. Il suo rango si definisce allo stesso modo, come il minor numero di tensori puri $u \otimes v \otimes w$ la cui somma sia $t$. Per le scatole non esiste l'eliminazione, e il rango di una tabella a tre vie si comporta in modi diversi dal rango di una matrice.

In primo luogo è difficile da calcolare. Decidere se il rango di una scatola di numeri razionali è al massimo $r$ è un problema NP-difficile [@hastad1990]. In secondo luogo il rango può dipendere dal campo: l'@exr:tp-rank-r-vs-c dà una tabella reale $2 \times 2 \times 2$ di rango 3 su $\mathbb{R}$ e rango 2 su $\mathbb{C}$. In terzo luogo, un limite di tensori di rango 2 può avere rango 3. Sia
$$ t = e_1 \otimes e_1 \otimes e_2 + e_1 \otimes e_2 \otimes e_1 + e_2 \otimes e_1 \otimes e_1 \in F^2 \otimes F^2 \otimes F^2. $$ {#eq:tp-w-tensor}
Su $\mathbb{R}$ e su $\mathbb{C}$ questo tensore ha rango 3 [@landsberg2012, Capitolo 3]. Sviluppiamo il cubo di $e_1 + \varepsilon e_2$ per trilinearità:
$$ (e_1 + \varepsilon e_2)^{\otimes 3} = e_1^{\otimes 3} + \varepsilon\, t + \varepsilon^2 (e_1 \otimes e_2 \otimes e_2 + e_2 \otimes e_1 \otimes e_2 + e_2 \otimes e_2 \otimes e_1) + \varepsilon^3 e_2^{\otimes 3}, $$
dove $x^{\otimes 3} = x \otimes x \otimes x$. Quindi il tensore $\frac{1}{\varepsilon}\bigl((e_1 + \varepsilon e_2)^{\otimes 3} - e_1^{\otimes 3}\bigr)$ ha rango al massimo 2 e tende a $t$ quando $\varepsilon \to 0$. Per le matrici questo non può accadere: le matrici di rango al massimo $r$ sono gli zeri comuni dei minori di ordine $r + 1$, e un limite di zeri di polinomi è uno zero. La @sec:tp-rank mostra perché il rango delle tabelle a tre vie conta per il calcolo.

::: check chk:tp-bases
1. Qual è la dimensione di $F^2 \otimes F^3 \otimes F^4$? E di $F^{2 \times 2} \otimes F^3$?
2. Trova il rango del tensore $e_1 \otimes f_1 + e_1 \otimes f_2 + e_2 \otimes f_1 + e_2 \otimes f_2$ in $F^2 \otimes F^2$ e scrivilo come somma di tanti tensori puri quanti è il suo rango.
3. Per l'@eq:tp-matrices, quale matrice corrisponde a $e_1 \otimes (e_1 + e_2) - e_2 \otimes e_2$ in $F^2 \otimes F^2$?
:::
