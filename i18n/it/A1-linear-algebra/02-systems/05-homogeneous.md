---
title: Sistemi omogenei
source: content/A1-linear-algebra/02-systems/05-homogeneous.md
source_hash: "75764458"
translator: agent
reviewed_by: ""
---

Un sistema omogeneo $A\mathbf{x} = \mathbf{0}$ ha sempre una soluzione: $\mathbf{x} = \mathbf{0}$, poiché $A\mathbf{0} = \mathbf{0}$. Questa è la **soluzione banale**. Quindi per un sistema omogeneo non ci si chiede mai se sia compatibile. Ci si chiede se abbia una soluzione diversa da $\mathbf{0}$, e i Capitoli 4 e 5 partono da questa domanda. Una soluzione non nulla di $A\mathbf{x} = \mathbf{0}$ è una combinazione delle colonne di $A$, con pesi non tutti nulli, che dà zero; dice che una delle colonne si può costruire dalle altre. I chimici incontrano la domanda quando bilanciano una reazione (@sec:networks), e il Capitolo 5 ci costruisce sopra l'idea di dimensione.

Guardiamo prima una sola equazione in tre incognite, $x + 2y - z = 0$. Le sue soluzioni formano un piano per l'origine. Non c'è niente da ridurre: la matrice $[1 \;\; 2 \;\; {-1}]$ è già in forma a scala ridotta, $x$ è la variabile pivot, e $y$ e $z$ sono libere. Le soluzioni speciali sono

$$ \mathbf{s}_1 = \begin{bmatrix} -2 \\ 1 \\ 0 \end{bmatrix} \ (y = 1, z = 0), \qquad \mathbf{s}_2 = \begin{bmatrix} 1 \\ 0 \\ 1 \end{bmatrix} \ (y = 0, z = 1), $$

e per il @thm:rank-nullity le soluzioni sono le combinazioni $c_1\mathbf{s}_1 + c_2\mathbf{s}_2$. La @fig:null-plane disegna il piano con le due soluzioni speciali. La loro somma $(-1, 1, 1)$ appartiene allo stesso piano, come ogni multiplo di ciascuna: puoi verificare che $-1 + 2 - 1 = 0$.

::: figure fig:null-plane {fig=a1-null-plane width=0.5}
Le soluzioni di $x + 2y - z = 0$ formano un piano per l'origine. Le soluzioni speciali $\mathbf{s}_1 = (-2, 1, 0)$ e $\mathbf{s}_2 = (1, 0, 1)$ vi appartengono, come la loro somma: il piano è chiuso rispetto a somme e multipli.
:::

## Somme e multipli di soluzioni

Ciò che la figura mostra per un piano vale per ogni sistema omogeneo.

::: proposition prop:homogeneous-closed (Soluzioni di un sistema omogeneo)
Se $\mathbf{x}$ e $\mathbf{y}$ risolvono $A\mathbf{x} = \mathbf{0}$, allora lo risolvono anche $\mathbf{x} + \mathbf{y}$ e $c\mathbf{x}$, per ogni numero $c$.
:::

::: proof
Per la @prop:mulvec-linear, $A(\mathbf{x} + \mathbf{y}) = A\mathbf{x} + A\mathbf{y} = \mathbf{0} + \mathbf{0} = \mathbf{0}$ e $A(c\mathbf{x}) = c(A\mathbf{x}) = c\mathbf{0} = \mathbf{0}$.
:::

Quindi le soluzioni di un sistema omogeneo formano un insieme che contiene $\mathbf{0}$ ed è chiuso rispetto a somme e multipli. Il Capitolo 4 chiama sottospazio un insieme di questo tipo, e chiama questo in particolare lo spazio nullo di $A$. Un sistema con secondo membro non nullo non ha questa proprietà. Le soluzioni di $x + 2y = 4$ nella @fig:particular-plus-null non contengono $\mathbf{0}$, e la somma delle soluzioni $(4, 0)$ e $(0, 2)$ è $(4, 2)$, che non è una soluzione.

## Più incognite che equazioni

Quando un sistema omogeneo ha una soluzione non nulla? Esattamente quando ha una variabile libera. Se c'è una variabile libera, la sua soluzione speciale ha un elemento uguale a 1 e non è $\mathbf{0}$. Se non ce n'è nessuna, il @thm:rank-nullity dice che l'unica soluzione è la combinazione vuota, $\mathbf{0}$. Quindi $A\mathbf{x} = \mathbf{0}$ ha solo la soluzione banale se e solo se $\operatorname{rank} A = n$, il numero delle incognite. Poiché il rango è al massimo pari al numero di righe, una matrice corta e larga non può raggiungerlo.

::: corollary cor:more-unknowns (Più incognite che equazioni)
Un sistema omogeneo con più incognite che equazioni ha una soluzione diversa da $\mathbf{0}$.
:::

::: proof
Sia il sistema $A\mathbf{x} = \mathbf{0}$ con $m$ equazioni e $n > m$ incognite. Ogni pivot di $\operatorname{rref}(A)$ sta in una riga sua, quindi $\operatorname{rank} A \le m < n$. Almeno una colonna non ha pivot, quindi c'è una variabile libera, e la sua soluzione speciale è una soluzione con un elemento uguale a 1.
:::

Il corollario conta, non calcola: ci dice che esiste una soluzione non nulla senza trovarla. È il motivo per cui tre vettori in $\mathbb{R}^2$, o cinque vettori in $\mathbb{R}^4$, non possono mai essere linearmente indipendenti. Il Capitolo 5 lo usa per dimostrare che ogni base di uno spazio ha lo stesso numero di vettori.

## Che cosa dicono le soluzioni speciali sulle colonne

Torniamo alla matrice dell'@eq:free-example, con colonne $\mathbf{a}_1 = (1, 2, 1)$, $\mathbf{a}_2 = (3, 6, 3)$, $\mathbf{a}_3 = (0, 1, 2)$ e $\mathbf{a}_4 = (2, 7, 8)$. Ha 3 righe e 4 colonne, quindi il @cor:more-unknowns promette una soluzione non nulla di $A\mathbf{x} = \mathbf{0}$, e la @sec:row-reduction ne ha trovate due, le soluzioni speciali $\mathbf{s}_1 = (-3, 1, 0, 0)$ e $\mathbf{s}_2 = (-2, 0, -3, 1)$. Verificale nell'immagine per colonne. $A\mathbf{s}_1 = -3\mathbf{a}_1 + \mathbf{a}_2$, e

$$ -3 \begin{bmatrix} 1 \\ 2 \\ 1 \end{bmatrix} + \begin{bmatrix} 3 \\ 6 \\ 3 \end{bmatrix} = \begin{bmatrix} 0 \\ 0 \\ 0 \end{bmatrix}, \qquad -2 \begin{bmatrix} 1 \\ 2 \\ 1 \end{bmatrix} - 3 \begin{bmatrix} 0 \\ 1 \\ 2 \end{bmatrix} + \begin{bmatrix} 2 \\ 7 \\ 8 \end{bmatrix} = \begin{bmatrix} 0 \\ 0 \\ 0 \end{bmatrix}. $$

Lette come enunciati sulle colonne, le due soluzioni speciali dicono $\mathbf{a}_2 = 3\mathbf{a}_1$ e $\mathbf{a}_4 = 2\mathbf{a}_1 + 3\mathbf{a}_3$. Ogni colonna libera è una combinazione delle colonne pivot che la precedono, e la soluzione speciale registra i pesi. Le colonne pivot $\mathbf{a}_1$ e $\mathbf{a}_3$ sono quelle che non si possono costruire dalle colonne precedenti. Ogni combinazione delle quattro colonne è già una combinazione di $\mathbf{a}_1$ e $\mathbf{a}_3$. Quindi nell'immagine per colonne di questo sistema le quattro colonne generano solo un piano in $\mathbb{R}^3$, ed è per questo che $\mathbf{b} = (1, 4, 6)$ nella @sec:general-solution può non starci.

Il Capitolo 5 ne fa un teorema: le colonne pivot di $A$ sono una base del sottospazio generato dalle colonne, e il rango è la sua dimensione.

Una matrice quadrata è il caso che si presenta più spesso. Per una matrice $A$ di tipo $n \times n$ le quattro affermazioni seguenti dicono la stessa cosa. Prima, $A\mathbf{x} = \mathbf{0}$ ha solo la soluzione banale. Seconda, $\operatorname{rank} A = n$. Terza, $\operatorname{rref}(A)$ è la matrice con 1 sulla diagonale e 0 altrove. Quarta, $A\mathbf{x} = \mathbf{b}$ ha esattamente una soluzione per ogni $\mathbf{b}$. Le prime tre sono equivalenti per quanto abbiamo dimostrato, e la quarta segue dal @cor:consistency, poiché $[A \mid \mathbf{b}]$ ha solo $n$ righe e quindi non può avere più di $n$ pivot. Il Capitolo 3 chiama invertibile una matrice di questo tipo.

::: lean cor:more-unknowns
:::

::: pitfall pit:homogeneous-only
Il @cor:more-unknowns riguarda i sistemi omogenei. Un sistema con più incognite che equazioni e secondo membro non nullo può non avere alcuna soluzione: $x + y + z = 1$, $x + y + z = 2$. Ciò che il corollario garantisce è che, se un sistema così ha una soluzione, ne ha infinite.
:::

::: pitfall pit:more-equations
Più equazioni che incognite non bastano perché la soluzione banale sia l'unica. Le tre equazioni $x + y = 0$, $2x + 2y = 0$, $3x + 3y = 0$ hanno la soluzione $(1, -1)$. Conta solo il rango.
:::

::: check chk:homogeneous
1. Trova le soluzioni speciali di $x_1 - x_2 + 2x_3 - x_4 = 0$.
2. $\left[\begin{smallmatrix} 1 & 2 & 3 \\ 4 & 5 & 6 \end{smallmatrix}\right]\mathbf{x} = \mathbf{0}$ ha una soluzione non nulla? Rispondi senza calcolare, poi trovane una.
3. Se $\mathbf{x}$ risolve $A\mathbf{x} = \mathbf{0}$ e $\mathbf{y}$ risolve $A\mathbf{y} = \mathbf{b}$, che cosa risolve $\mathbf{x} + \mathbf{y}$?
4. Per quali valori di $k$ il sistema $x + ky = 0$, $kx + 4y = 0$ ha una soluzione non nulla?
:::
