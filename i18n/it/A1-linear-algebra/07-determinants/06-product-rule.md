---
title: La regola del prodotto
source: content/A1-linear-algebra/07-determinants/06-product-rule.md
source_hash: "3d7193d8"
translator: agent
reviewed_by: ""
---

Il determinante non rispetta le somme (@pit:det-sum), ma rispetta i prodotti. Prima di dimostrarlo, rispondiamo alla prima domanda del capitolo: quali matrici hanno determinante non nullo?

## Matrici invertibili

::: theorem thm:det-invertible (Il determinante decide l'invertibilità)
Una matrice quadrata $A$ è invertibile esattamente quando $\det A \neq 0$.
:::

::: proof
La riduzione di Gauss-Jordan trasforma $A$ nella sua forma a scala ridotta $R$ e, per il @thm:det-elimination, $\det A$ è un numero non nullo moltiplicato per $\det R$. Se $A$ è invertibile, allora $R = I$ per il @thm:invertible-elementary, e $\det A \neq 0$. Se $A$ non è invertibile, allora $R \neq I$, quindi $R$ ha una riga nulla e $\det R = 0$, e $\det A = 0$.
:::

Questo aggiunge un ottavo enunciato all'elenco del @thm:invertible-matrix: $A$ è invertibile esattamente quando $\det A \neq 0$. Una matrice con $\det A = 0$ è detta [singolare]{.idx}.

Le righe di $A$ danno una seconda lettura. Se $\det A = 0$, il parallelepipedo sulle righe è appiattito, e l'applicazione $\mathbf{x} \mapsto A\mathbf{x}$ schiaccia tutto lo spazio in uno più piccolo, come mostra la @fig:singular-flat. Questo è il criterio promesso nel Capitolo 1 per $n$ vettori $\mathbf{v}_1, \dots, \mathbf{v}_n$ in $\mathbb{R}^n$: generano $\mathbb{R}^n$ esattamente quando la matrice $A$ che ha questi vettori come colonne soddisfa $\det A \neq 0$. Infatti, generano $\mathbb{R}^n$ esattamente quando $A\mathbf{x} = \mathbf{b}$ ha una soluzione per ogni $\mathbf{b}$, e questo per una matrice quadrata succede esattamente quando la sua forma a scala ha $n$ pivot, cioè quando $A$ è invertibile. Per la @prop:det-transpose il criterio funziona anche con i vettori come righe.

::: figure fig:singular-flat {fig=a1-singular-flat width=0.95}
Una matrice singolare appiattisce lo spazio. (a) Il cubo unitario. (b) La sua immagine tramite $A = \begin{bmatrix} 1 & 0 & 1 \\ 0 & 1 & 1 \\ 0 & 1 & 1 \end{bmatrix}$, la cui terza colonna è la somma delle prime due, per cui $\det A = 0$. L'immagine del cubo è un esagono piatto nel piano generato dalle colonne, con volume 0.
:::

## La regola del prodotto

::: theorem thm:det-product (La regola del prodotto)
Per due matrici $n \times n$, $A$ e $B$,
$$ \det(AB) = \det A \, \det B . $$
Se $A$ è invertibile, allora $\det(A^{-1}) = 1 / \det A$.
:::

::: proof
Sia prima $A = E$ una matrice elementare. Per la @prop:row-operation-product, $EB$ si ottiene da $B$ tramite l'operazione per righe di $E$. Questa operazione moltiplica il determinante per $-1$, per $c$ o per $1$, che per l'@eq:det-elementary è $\det E$. Quindi $\det(EB) = \det E \det B$.

Ora sia $A$ invertibile. Per il @thm:invertible-elementary, $A = E_1 E_2 \cdots E_k$ con matrici elementari $E_i$. Applichiamo il primo caso $k$ volte:
$$ \det(AB) = \det E_1 \det(E_2 \cdots E_k B) = \dots = \det E_1 \cdots \det E_k \det B . $$
Gli stessi passi con $B = I$ danno $\det A = \det E_1 \cdots \det E_k$. Quindi $\det(AB) = \det A \det B$.

Infine, sia $A$ singolare. Allora $AB$ è anch'essa singolare: se $AB$ avesse un'inversa $C$, allora $A(BC) = I$, e $A$ sarebbe invertibile per il @thm:one-sided-inverse. Per il @thm:det-invertible entrambi i membri della regola sono 0.

Per l'inversa, $\det A \det A^{-1} = \det(AA^{-1}) = \det I = 1$.
:::

::: lean thm:det-product
:::

In termini di disegni, la regola dice che i fattori di scala si moltiplicano. L'applicazione $B$ moltiplica ogni area per $|\det B|$, e poi $A$ moltiplica ogni area per $|\det A|$. Quindi «prima $B$, poi $A$», che è $AB$ per il @thm:product-composition, moltiplica ogni area per $|\det A| \, |\det B|$. La @fig:product-rule mostra questo per due applicazioni del piano. La @sec:volume-scaling dimostra che una matrice moltiplica ogni area per lo stesso fattore $|\det A|$, e questo rende esatta la lettura. Anche i segni si moltiplicano: due applicazioni che invertono l'orientamento del piano danno un'applicazione che non lo fa.

::: figure fig:product-rule {fig=a1-product-rule width=1.0}
I fattori di scala si moltiplicano. (a) Il quadrato unitario, area 1. (b) La sua immagine tramite $B = \begin{bmatrix} 1 & 0.5 \\ 0 & 2 \end{bmatrix}$, area $\det B = 2$. (c) L'immagine del parallelogramma tramite $A = \begin{bmatrix} 1.5 & 0 \\ 0.5 & 1 \end{bmatrix}$, area $\det A \det B = 1.5 \cdot 2 = 3$, che è $\det(AB)$.
:::

## Conseguenze

Dalla regola seguono subito diversi fatti.

1. $\det(A^k) = (\det A)^k$ per ogni $k \ge 1$, e per $k$ negativi quando $A$ è invertibile.
2. $\det(AB) = \det(BA)$, anche se in generale $AB \neq BA$.
3. $\det(S^{-1}AS) = \det A$ per ogni $S$ invertibile. Per il @thm:change-of-basis, $S^{-1}AS$ è la matrice della stessa applicazione in un'altra base, quindi il determinante appartiene all'applicazione, non alla base.
4. Se $PA = LU$, allora $\det P \det A = \det L \det U$. Qui $\det L = 1$, poiché $L$ è triangolare con uni sulla diagonale, e $\det P = \pm 1$. Questo è di nuovo il metodo della @sec:by-elimination.
5. Se $Q^{\mathsf T}Q = I$, allora $(\det Q)^2 = \det Q^{\mathsf T} \det Q = 1$, quindi $\det Q = \pm 1$. Le rotazioni hanno $\det = 1$ e le riflessioni $\det = -1$.

Ad esempio, una matrice con $A^2 = 0$ ha $(\det A)^2 = 0$, quindi è singolare. Una matrice con $A^2 = A$ ha $\det A = 0$ o $1$.

::: pitfall pit:product-square
La regola del prodotto vale per matrici quadrate della stessa dimensione. Se $A$ è $2 \times 3$ e $B$ è $3 \times 2$, allora $AB$ è $2 \times 2$ e $BA$ è $3 \times 3$, e i due determinanti possono essere diversi. La matrice $BA$ ha rango al massimo 2, quindi $\det(BA) = 0$, mentre $\det(AB)$ può essere qualsiasi numero. Né $A$ né $B$ hanno un determinante.
:::

::: check chk:product-rule
1. $\det A = 3$ e $\det B = -2$ per due matrici $4 \times 4$. Calcola $\det(AB)$, $\det(A^{-1}B)$, $\det(A^{\mathsf T}B^2)$ e $\det(2A)$.
2. Dimostra che $\det(A^{\mathsf T}A) \ge 0$ per ogni matrice quadrata $A$.
3. Esiste una matrice reale $3 \times 3$ con $A^2 = -I$? Usa il determinante.
:::
