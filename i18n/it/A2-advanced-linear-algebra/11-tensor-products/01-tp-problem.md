---
title: Trasformare applicazioni bilineari in applicazioni lineari
source: content/A2-advanced-linear-algebra/11-tensor-products/01-tp-problem.md
source_hash: "22767790"
translator: agent
reviewed_by: ""
---

Prendi $v \in F^2$ e $w \in F^3$, e la matrice
$$ M = \begin{bmatrix} 1 & 0 & 2 \\ 0 & 1 & -1 \end{bmatrix}. $$
Il numero $\beta(v, w) = v^{\mathsf T} M w = v_1 w_1 + 2 v_1 w_3 + v_2 w_2 - v_2 w_3$ dipende da sei numeri, le coordinate di $v$ e $w$. Non è una funzione lineare di questi sei numeri: $\beta(2v, 2w) = 4\beta(v, w)$. Ma se fissi $w$, è una funzione lineare di $v$, e se fissi $v$, è una funzione lineare di $w$. Ogni termine è una coordinata di $v$ moltiplicata per una coordinata di $w$.

::: definition def:tp-bilinear (Applicazione bilineare)
Siano $V$, $W$ e $U$ spazi vettoriali su $F$. Un'applicazione $\beta : V \times W \to U$ è un'**applicazione bilineare** se è lineare in ciascun argomento quando l'altro è fissato:
$$ \beta(v + v', w) = \beta(v, w) + \beta(v', w), \qquad \beta(cv, w) = c\,\beta(v, w), $$
$$ \beta(v, w + w') = \beta(v, w) + \beta(v, w'), \qquad \beta(v, cw) = c\,\beta(v, w), $$
per ogni $v, v' \in V$, $w, w' \in W$ e $c \in F$.
:::

::: lean def:tp-bilinear
:::

Quando $U = F$ e $W = V$, si tratta di una forma bilineare, oggetto del Capitolo 10. Qui i due spazi possono essere diversi e i valori possono appartenere a uno spazio qualsiasi $U$.

::: example ex:tp-bilinear-maps (I prodotti sono bilineari)
Ciascuna di queste applicazioni è bilineare. Le verifiche si riducono alle proprietà distributive e alle regole sugli scalari di A1.

1. Il prodotto scalare $F^n \times F^n \to F$, $(v, w) \mapsto v^{\mathsf T} w$.
2. Il prodotto esterno $F^m \times F^n \to F^{m \times n}$, $(v, w) \mapsto v w^{\mathsf T}$, il cui valore è la matrice $m \times n$ con elementi $v_i w_j$.
3. Il prodotto tra matrici $F^{m \times n} \times F^{n \times p} \to F^{m \times p}$, $(A, B) \mapsto AB$.
4. Il prodotto tra polinomi $P_a \times P_b \to P_{a+b}$, dove $P_d$ è lo spazio dei polinomi di grado al massimo $d$.
5. Il prodotto vettoriale $\mathbb{R}^3 \times \mathbb{R}^3 \to \mathbb{R}^3$.
:::

Un'applicazione bilineare non è un'applicazione lineare sullo spazio $V \times W$ delle coppie. La coppia $(v, w)$ è la somma $(v, 0) + (0, w)$, e $\beta(v, 0) = \beta(0, w) = 0$, quindi un'applicazione lineare darebbe $\beta(v, w) = 0$. Le due nozioni coincidono solo per l'applicazione nulla. Ciononostante, un'applicazione bilineare ha una descrizione mediante una tabella finita di valori, come un'applicazione lineare.

::: proposition prop:tp-bilinear-basis (Un'applicazione bilineare è determinata dai suoi valori sulle coppie di base)
Siano $e_1, \dots, e_m$ una base di $V$ e $f_1, \dots, f_n$ una base di $W$. Per ogni scelta di $mn$ vettori $u_{ij}$ in $U$ esiste esattamente un'applicazione bilineare $\beta : V \times W \to U$ tale che $\beta(e_i, f_j) = u_{ij}$ per ogni $i$ e $j$. Tale applicazione è
$$ \beta(v, w) = \sum_{i=1}^{m} \sum_{j=1}^{n} v_i w_j\, u_{ij}, \qquad v = \sum_i v_i e_i, \quad w = \sum_j w_j f_j. $$ {#eq:tp-bilinear-coordinates}
:::

::: proof
Se $\beta$ è bilineare, sviluppiamo $v$ nel primo argomento e poi $w$ nel secondo: $\beta(v, w) = \sum_i v_i \beta(e_i, w) = \sum_i \sum_j v_i w_j \beta(e_i, f_j)$. Quindi i valori $\beta(e_i, f_j)$ determinano $\beta$. Viceversa, il membro di destra dell'@eq:tp-bilinear-coordinates è bilineare, poiché le coordinate $v_i$ sono lineari in $v$ e le $w_j$ sono lineari in $w$, e assume il valore $u_{ij}$ in $(e_i, f_j)$.
:::

::: lean prop:tp-bilinear-basis
:::

Quindi le applicazioni bilineari $V \times W \to U$ formano uno spazio vettoriale di dimensione $mn \dim U$, con la stessa dimensione delle applicazioni lineari da uno spazio di dimensione $mn$ a $U$. Le applicazioni bilineari $V \times W \to F$ sono le tabelle di $mn$ numeri: per l'applicazione $\beta$ qui sopra, $u_{ij}$ è l'elemento $M_{ij}$. Questo suggerisce il problema del capitolo.

*Il problema.* Trova uno spazio $T$ di dimensione $mn$ e un'applicazione bilineare $\otimes : V \times W \to T$ con la seguente proprietà: ogni applicazione bilineare $\beta : V \times W \to U$ è la composizione di un'applicazione lineare su $T$ con $\otimes$.

Per $V = F^m$ e $W = F^n$ il prodotto esterno dell'@ex:tp-bilinear-maps è un candidato, con $T$ lo spazio delle matrici $m \times n$. Un'applicazione bilineare $\beta$ che assume i valori $u_{ij}$ sulle coppie di base dà l'applicazione lineare $L(X) = \sum_{i, j} X_{ij} u_{ij}$ sulle matrici, e $L(v w^{\mathsf T}) = \sum v_i w_j u_{ij} = \beta(v, w)$. Quindi $\beta = L \circ \otimes$. La prossima sezione trasforma questo fatto in una definizione che non dipende da basi.

L'immagine del prodotto esterno non è un sottospazio. È l'insieme delle matrici $v w^{\mathsf T}$, che sono le matrici di rango al massimo 1, e la somma di due matrici di questo tipo può avere rango 2:
$$ e_1 e_1^{\mathsf T} + e_2 e_2^{\mathsf T} = \begin{bmatrix} 1 & 0 \\ 0 & 0 \end{bmatrix} + \begin{bmatrix} 0 & 0 \\ 0 & 1 \end{bmatrix} = I. $$
Quindi lo spazio $T$ è generato dai valori $v \otimes w$, ma la maggior parte dei suoi elementi non è di questa forma. La @fig:tp-rank-one-cone rappresenta questo per le matrici simmetriche $2 \times 2$. Le matrici di rango al massimo 1 formano un cono, e la somma di due punti del cono sta al suo interno.

::: figure fig:tp-rank-one-cone {fig=a2-tp-rank-one-cone width=0.5}
Le matrici simmetriche reali $\begin{bmatrix} a & b \\ b & c \end{bmatrix}$ come punti $\bigl(\tfrac{a - c}{2}, b, \tfrac{a + c}{2}\bigr)$ dello spazio. Quelle di rango al massimo 1 con $a, c \ge 0$, le matrici $v v^{\mathsf T}$, riempiono il cono $ac = b^2$. I punti $P = e_1 e_1^{\mathsf T}$ e $Q = e_2 e_2^{\mathsf T}$ stanno sul cono, ma $P + Q = I$ sta al suo interno e ha rango 2.
:::

::: check chk:tp-problem
1. L'applicazione $(v, w) \mapsto v_1 w_2 - v_2 w_1$ su $F^2 \times F^2$ è bilineare? E $(v, w) \mapsto v_1 v_2$?
2. Scrivi i valori $\beta(e_i, f_j)$ dell'applicazione $\beta(v, w) = v^{\mathsf T} M w$ definita all'inizio della sezione.
3. Qual è la dimensione dello spazio delle applicazioni bilineari $F^2 \times F^3 \to F^4$?
:::
