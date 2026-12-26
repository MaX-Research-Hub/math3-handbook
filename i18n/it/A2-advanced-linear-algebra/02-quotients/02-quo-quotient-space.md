---
title: Lo spazio quoziente
source: content/A2-advanced-linear-algebra/02-quotients/02-quo-quotient-space.md
source_hash: "8c65133b"
translator: agent
reviewed_by: ""
---

Le classi laterali di $W$ possono essere sommate e moltiplicate per scalari. Questa sezione mostra che le operazioni non dipendono dai rappresentanti, così che le classi laterali formano uno spazio vettoriale, e fornisce un modo per calcolare al suo interno.

## Le operazioni sulle classi laterali

Definisci
$$ (u + W) + (v + W) = (u + v) + W , \qquad c(v + W) = cv + W . $$ {#eq:quo-operations}
I membri destri usano i rappresentanti $u$ e $v$. Una classe laterale ha molti rappresentanti, quindi dobbiamo verificare che un'altra scelta dia lo stesso risultato.

::: proposition prop:quo-well-defined (Le operazioni sono ben definite)
Se $u + W = u' + W$ e $v + W = v' + W$, allora $(u + v) + W = (u' + v') + W$ e $cu + W = cu' + W$ per ogni scalare $c$.
:::

::: proof
Per la @prop:quo-coset-equal, $u - u'$ e $v - v'$ appartengono a $W$. Allora $(u + v) - (u' + v') = (u - u') + (v - v')$ appartiene a $W$, poiché $W$ è chiuso rispetto alle somme, e $cu - cu' = c(u - u')$ appartiene a $W$, poiché $W$ è chiuso rispetto ai multipli. Di nuovo per la @prop:quo-coset-equal, le classi laterali sono uguali.
:::

::: lean prop:quo-well-defined
:::

La @fig:quo-coset-sum mostra la dimostrazione per una retta $W$ nel piano. Due scelte di rappresentanti danno due vettori diversi $u + v$ e $u' + v'$, ma entrambi stanno sulla stessa retta parallela.

::: figure fig:quo-coset-sum {fig=a2-quo-coset-sum width=0.8}
Somma delle classi laterali $u + W$ e $v + W$ della retta $W$ generata da $(1, 1)$. I rappresentanti $u$, $v$ e $u'$, $v'$ danno somme diverse, ma $u + v$ e $u' + v'$ appartengono alla stessa classe laterale $(u + v) + W$.
:::

::: definition def:quo-quotient-space (Spazio quoziente)
L'insieme delle classi laterali di $W$ in $V$, con le operazioni @eq:quo-operations, è lo **spazio quoziente** $V/W$, che si legge «$V$ modulo $W$».
:::

::: lean def:quo-quotient-space
:::

Le otto regole di uno spazio vettoriale (@def:vector-space) valgono in $V/W$ perché valgono in $V$: ogni regola per le classi laterali è la stessa regola per i rappresentanti. Lo zero di $V/W$ è la classe laterale $0 + W = W$, e l'opposto di $v + W$ è $-v + W$. Osserva che $v + W$ è lo zero di $V/W$ esattamente quando $v$ appartiene a $W$.

::: definition def:quo-quotient-map (Applicazione quoziente)
L'**applicazione quoziente** $q \colon V \to V/W$ manda $v$ in $v + W$.
:::

::: lean def:quo-quotient-map
:::

Per l'@eq:quo-operations, $q(u + v) = q(u) + q(v)$ e $q(cv) = c\,q(v)$, quindi $q$ è lineare. È suriettiva, poiché ogni classe laterale $v + W$ è $q(v)$, e il suo nucleo è $W$. È l'applicazione quoziente di F1 (@def:quotient-set) per la relazione $u - v \in W$, ora un'applicazione lineare.

## Una base del quoziente

::: theorem thm:quo-dimension (La dimensione di un quoziente)
Sia $(w_j)_{j \in J}$ una base di $W$, ed estendila a una base $(w_j)_{j \in J} \cup (v_k)_{k \in K}$ di $V$. Allora le classi laterali $(v_k + W)_{k \in K}$ formano una base di $V/W$. In particolare, se $V$ ha dimensione finita,
$$ \dim V/W = \dim V - \dim W . $$ {#eq:quo-dimension}
:::

::: proof
L'estensione esiste per il @thm:fld-basis-exists. Le classi laterali generano: ogni $v$ è $\sum a_j w_j + \sum b_k v_k$, e $q$ è lineare e vale zero su ogni $w_j$, quindi $v + W = \sum b_k (v_k + W)$. Sono linearmente indipendenti: se $\sum b_k (v_k + W) = 0$, allora $\sum b_k v_k$ appartiene a $W$, quindi è uguale a qualche $\sum a_j w_j$. Allora $\sum b_k v_k - \sum a_j w_j = 0$ è una combinazione della base di $V$, e tutti i $b_k$ sono nulli. Indici $k$ diversi danno classi laterali diverse, poiché $v_k - v_l$ non appartiene a $W$ per $k \neq l$.
:::

::: lean thm:quo-dimension
:::

Per un piano $W$ in $\mathbb{R}^3$, estendi una base $w_1$, $w_2$ di $W$ con un vettore $v_1$ fuori dal piano. Allora $\mathbb{R}^3/W$ è una retta con base $v_1 + W$, e ogni piano parallelo è $t v_1 + W$ per un unico valore di $t$.

## Calcolare in $F^n / W$

Per calcolare in $F^n/W$ abbiamo bisogno di un nome per ogni classe laterale. Sia $W$ lo spazio delle righe di una matrice, e porta la matrice alla sua forma a scala ridotta (@alg:fld-rref). Le sue righe non nulle $r_1, \dots, r_k$ formano una base di $W$, la riga $r_i$ ha l'elemento 1 nella sua colonna pivot $p_i$, e le altre righe hanno 0 in quella colonna. Sottraendo $v_{p_i} r_i$ da $v$ si annulla l'elemento $p_i$ e gli altri elementi pivot restano invariati.

::: algorithm alg:quo-normal-form (Forma normale modulo un sottospazio)
1. Porta un insieme di generatori di $W$ alla forma a scala ridotta, con righe non nulle $r_1, \dots, r_k$ e colonne pivot $p_1, \dots, p_k$
2. Poni $u = v$
3. per $i = 1, \dots, k$
4. | sostituisci $u$ con $u - u_{p_i} r_i$
5. restituisci $u$, la forma normale di $v$
:::

```go file=examples/A2/quotient/quotient.go region=normal
for i, col := range w.Pivots {
    if f.IsZero(u[col]) {
        continue
    }
    c := f.Neg(u[col]) // subtract u[col] times basis row i
    for j := range u {
        u[j] = f.Add(u[j], f.Mul(c, w.Basis[i][j]))
    }
}
```

::: proposition prop:quo-normal-form (La forma normale) {lean="none: the normal form uses the pivot columns of a basis of W in reduced row echelon form, which Mathlib does not have"}
La forma normale di $v$ appartiene a $v + W$ ed è nulla in ogni colonna pivot. Due vettori $u$ e $v$ appartengono alla stessa classe laterale esattamente quando le loro forme normali sono uguali.
:::

::: proof
L'algoritmo sottrae vettori di $W$, quindi il risultato appartiene a $v + W$. Se $u$ e $v$ stanno nella stessa classe laterale, anche le loro forme normali $n_u$ e $n_v$ ci stanno, e $n_u - n_v$ è un vettore $\sum c_i r_i$ di $W$ che è nullo in ogni colonna pivot. Il suo elemento nella colonna $p_i$ è $c_i$, quindi tutti i $c_i$ sono nulli e $n_u = n_v$. Viceversa, forme normali uguali danno $u + W = n_u + W = n_v + W = v + W$.
:::

Gli elementi non pivot della forma normale sono le coordinate di $v + W$ nella base delle classi laterali $e_j + W$, con $j$ non colonna pivot. Questa è la base del @thm:quo-dimension per l'estensione di $r_1, \dots, r_k$ con questi $e_j$. Il costo è di $O(nk)$ operazioni per ogni vettore, una volta nota la forma a scala.

::: example ex:quo-normal-form-f5 (Classi laterali di una retta sul campo con cinque elementi)
In $\mathbb{F}_5^2$ sia $W$ il sottospazio generato da $(1, 2)$, con il pivot nella colonna 1. La forma normale di $(x, y)$ è $(x, y) - x(1, 2) = (0, y - 2x)$. I vettori $(1, 4)$ e $(3, 3)$ hanno forme normali $(0, 4 - 2) = (0, 2)$ e $(0, 3 - 6) = (0, 2)$, quindi appartengono alla stessa classe laterale. Infatti la loro differenza $(-2, 1) = (3, 1)$ è $3 \cdot (1, 2)$ in $\mathbb{F}_5$. I 25 vettori del piano si suddividono in 5 classi laterali di 5 vettori ciascuna, una per ogni valore di $y - 2x$, come mostra la @fig:quo-normal-form. Il quoziente $\mathbb{F}_5^2 / W$ ha $5 = 5^{2 - 1}$ elementi, come prevede il @thm:quo-dimension.
:::

::: figure fig:quo-normal-form {fig=a2-quo-normal-form width=0.7}
I 25 vettori di $\mathbb{F}_5^2$, colorati per classe laterale modulo la retta $W$ generata da $(1, 2)$. I punti neri formano $W$. Ogni classe laterale incontra la colonna $x = 0$ in esattamente un vettore, la sua forma normale (cerchiata).
:::

::: check chk:quo-quotient-space
1. In $\mathbb{R}^3$ sia $W$ il sottospazio generato da $(1, 1, 1)$. Trova la forma normale di $(2, 3, 5)$ e la dimensione di $\mathbb{R}^3/W$.
2. Perché la classe laterale $v + W$ è lo zero di $V/W$ quando $v$ appartiene a $W$?
:::
