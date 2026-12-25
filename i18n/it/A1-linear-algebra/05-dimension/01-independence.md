---
title: Indipendenza lineare
source: content/A1-linear-algebra/05-dimension/01-independence.md
source_hash: "2e0e1454"
translator: agent
reviewed_by: ""
---

Nell'@ex:three-vectors del Capitolo 1 il vettore $\mathbf{w}_3$ era una combinazione di $\mathbf{w}_1$ e $\mathbf{w}_2$, quindi non aggiungeva nessuna direzione nuova al loro sottospazio generato. Ci sono due modi per dire che questo non accade. Il primo: nessun vettore della lista è una combinazione degli altri. Il secondo considera tutti i vettori insieme: l'unica combinazione che dà $\mathbf{0}$ è quella con tutti i pesi uguali a 0. La seconda forma è la definizione, perché è simmetrica rispetto ai vettori e porta a un sistema lineare.

::: definition def:linearly-independent (Indipendenza lineare)
Siano $\mathbf{v}_1, \dots, \mathbf{v}_k$ vettori di uno spazio vettoriale $V$. Sono **linearmente indipendenti** quando
$$ c_1\mathbf{v}_1 + \dots + c_k\mathbf{v}_k = \mathbf{0} \quad\text{solo per}\quad c_1 = \dots = c_k = 0 . $$
Altrimenti essi sono linearmente dipendenti: qualche combinazione con almeno un peso $c_i \neq 0$ dà $\mathbf{0}$.
:::

La combinazione con tutti i pesi uguali a 0 dà sempre $\mathbf{0}$, e noi la chiamiamo combinazione banale. Quindi i vettori sono indipendenti quando la combinazione banale è l'unica che dà $\mathbf{0}$. Una relazione $c_1\mathbf{v}_1 + \dots + c_k\mathbf{v}_k = \mathbf{0}$ con qualche $c_i \neq 0$ è una dipendenza tra i vettori. La lista vuota, con $k = 0$, è indipendente. Un singolo vettore $\mathbf{v}$ è indipendente esattamente quando $\mathbf{v} \neq \mathbf{0}$, poiché $c\mathbf{v} = \mathbf{0}$ con $c \neq 0$ dà $\mathbf{v} = \mathbf{0}$ (@prop:scalar-rules). Una lista che contiene $\mathbf{0}$, o che contiene un vettore due volte, è dipendente: $1 \cdot \mathbf{0} = \mathbf{0}$, e $1\mathbf{v} - 1\mathbf{v} = \mathbf{0}$.

::: proposition prop:independence-criterion (Indipendenza e gli altri vettori)
I vettori $\mathbf{v}_1, \dots, \mathbf{v}_k$ sono linearmente dipendenti esattamente quando uno di essi è una combinazione lineare degli altri.
:::

::: proof
Supponiamo che $c_1\mathbf{v}_1 + \dots + c_k\mathbf{v}_k = \mathbf{0}$ con $c_i \neq 0$. Portiamo gli altri termini al secondo membro e dividiamo per $c_i$:
$$ \mathbf{v}_i = -\frac{c_1}{c_i}\mathbf{v}_1 - \dots - \frac{c_k}{c_i}\mathbf{v}_k , $$
dove nella somma manca il termine con $\mathbf{v}_i$. Viceversa, se $\mathbf{v}_i = \sum_{j \neq i} d_j\mathbf{v}_j$, allora $\sum_{j \neq i} d_j\mathbf{v}_j - \mathbf{v}_i = \mathbf{0}$ è una dipendenza, con il peso $-1 \neq 0$ su $\mathbf{v}_i$.
:::

La proposizione non dice che ogni vettore di una lista dipendente sia una combinazione degli altri. Nella lista $(1, 0)$, $(2, 0)$, $(0, 1)$ di $\mathbb{R}^2$, i primi due vettori sono multipli l'uno dell'altro, ma $(0, 1)$ non è una combinazione di $(1, 0)$ e $(2, 0)$. La @fig:dependent-planar mostra tre vettori dipendenti del piano, dove ciascuno è una combinazione degli altri due.

::: figure fig:dependent-planar {fig=a1-dependent-planar width=0.6}
Tre vettori dipendenti di $\mathbb{R}^2$: $\mathbf{w} = 2\mathbf{u} - \mathbf{v}$, quindi $2\mathbf{u} - \mathbf{v} - \mathbf{w} = \mathbf{0}$. Le linee tratteggiate costruiscono $\mathbf{w}$ a partire da $2\mathbf{u}$ e $-\mathbf{v}$.
:::

Il fatto successivo è lo strumento per costruire liste indipendenti un vettore alla volta.

::: proposition prop:add-vector (Aggiungere un vettore fuori dal sottospazio generato)
Siano $\mathbf{v}_1, \dots, \mathbf{v}_k$ linearmente indipendenti, e sia $\mathbf{w}$ un vettore che non appartiene a $\operatorname{span}(\mathbf{v}_1, \dots, \mathbf{v}_k)$. Allora $\mathbf{v}_1, \dots, \mathbf{v}_k, \mathbf{w}$ sono linearmente indipendenti.
:::

::: proof
Sia $c_1\mathbf{v}_1 + \dots + c_k\mathbf{v}_k + d\mathbf{w} = \mathbf{0}$. Se $d \neq 0$, allora $\mathbf{w} = -(c_1/d)\mathbf{v}_1 - \dots - (c_k/d)\mathbf{v}_k$ appartiene al sottospazio generato, il che è falso. Quindi $d = 0$. Allora $c_1\mathbf{v}_1 + \dots + c_k\mathbf{v}_k = \mathbf{0}$, e l'indipendenza dei $\mathbf{v}_i$ dà $c_1 = \dots = c_k = 0$.
:::

## La verifica per eliminazione

Per i vettori di $\mathbb{R}^m$ la definizione si riduce a una questione su un sistema omogeneo. Mettiamo $\mathbf{v}_1, \dots, \mathbf{v}_k$ come colonne di una matrice $A$ di dimensioni $m \times k$. Allora $c_1\mathbf{v}_1 + \dots + c_k\mathbf{v}_k = A\mathbf{c}$, quindi una dipendenza è una soluzione non nulla di $A\mathbf{c} = \mathbf{0}$.

::: proposition prop:independence-test (Verifica per eliminazione)
Le colonne di una matrice $A$ di dimensioni $m \times k$ sono linearmente indipendenti esattamente quando $N(A) = \{\mathbf{0}\}$, cioè quando $\operatorname{rank} A = k$ e ogni colonna di $A$ è una colonna con pivot.
:::

::: proof
La prima parte è l'osservazione che precede la proposizione. Per il @thm:rank-nullity, $A\mathbf{c} = \mathbf{0}$ ha $k - \operatorname{rank} A$ soluzioni speciali, e ogni soluzione è una combinazione di queste. Quindi $N(A) = \{\mathbf{0}\}$ esattamente quando non ci sono soluzioni speciali, cioè quando $\operatorname{rank} A = k$.
:::

Due conseguenze seguono subito. Più di $m$ vettori di $\mathbb{R}^m$ sono sempre dipendenti, poiché allora $A$ ha più colonne che righe, e il @cor:more-unknowns dà una soluzione non nulla. Inoltre $n$ vettori di $\mathbb{R}^n$ sono indipendenti esattamente quando la matrice quadrata $A$ è invertibile, per il @thm:invertible-elementary.

::: example ex:four-columns-independence (La matrice del Capitolo 2)
Le colonne $\mathbf{a}_1 = (1, 2, 1)$, $\mathbf{a}_2 = (3, 6, 3)$, $\mathbf{a}_3 = (0, 1, 2)$, $\mathbf{a}_4 = (2, 7, 8)$ dell'@eq:free-example sono dipendenti: ci sono quattro vettori in $\mathbb{R}^3$. Le soluzioni speciali danno due dipendenze, $-3\mathbf{a}_1 + \mathbf{a}_2 = \mathbf{0}$ e $-2\mathbf{a}_1 - 3\mathbf{a}_3 + \mathbf{a}_4 = \mathbf{0}$. Le colonne con pivot $\mathbf{a}_1$ e $\mathbf{a}_3$ sono indipendenti: la matrice con queste due colonne si riduce a due pivot, perché le sue righe $(1, 0)$ e $(2, 1)$ li contengono già.
:::

La verifica funziona anche in altri spazi, quando si confrontano i coefficienti, come la @sec:span ha fatto per i sottospazi generati.

::: example ex:independent-polynomials (Polinomi e funzioni)
1. I polinomi $1 + x$, $x + x^2$ e $1 + x^2$ di $\mathcal{P}_2$ sono indipendenti. La combinazione $a(1 + x) + b(x + x^2) + c(1 + x^2)$ ha coefficienti $a + c$, $a + b$ e $b + c$. Tutti e tre sono uguali a 0 solo per $a = b = c = 0$: somma il primo e il terzo e sottrai il secondo per ottenere $2c = 0$.
2. I monomi $1, x, \dots, x^n$ sono indipendenti in $\mathcal{P}_n$, perché un polinomio è il polinomio nullo solo quando tutti i suoi coefficienti sono uguali a 0.
3. Le funzioni $\sin x$ e $\cos x$ sono indipendenti in $\mathcal{F}(\mathbb{R})$. Se $a\sin x + b\cos x = 0$ per ogni $x$, allora $x = 0$ dà $b = 0$, e $x = \pi/2$ dà $a = 0$.
4. Le funzioni $1$, $\cos^2 x$ e $\sin^2 x$ sono dipendenti, poiché $\cos^2 x + \sin^2 x - 1 = 0$ per ogni $x$.
:::

::: pitfall pit:pairwise
Tre vettori possono essere dipendenti anche se nessuna coppia di essi è parallela. I vettori $(1, 0)$, $(0, 1)$ e $(1, 1)$ puntano in tre direzioni diverse, e $(1, 0) + (0, 1) - (1, 1) = \mathbf{0}$. L'indipendenza è una proprietà dell'intera lista, non delle sue coppie.
:::

La libreria Lean di questo libro definisce l'indipendenza per una lista `v 0, ..., v (n-1)` come nel testo, con la combinazione `∑ i, c i • v i`, e dimostra che questa coincide con `LinearIndependent` di Mathlib. Dimostra la @prop:independence-criterion, la @prop:add-vector e la @prop:independence-test, quest'ultima nella forma «le colonne di $A$ sono indipendenti esattamente quando $A\mathbf{x} = \mathbf{0}$ implica $\mathbf{x} = \mathbf{0}$».

::: lean def:linearly-independent
:::

::: check chk:independence
1. I vettori $(1, 2, 3)$, $(2, 3, 4)$ e $(3, 4, 5)$ sono indipendenti? Se no, trova una dipendenza.
2. Per quali valori di $t$ i vettori $(1, t)$ e $(t, 4)$ sono indipendenti in $\mathbb{R}^2$?
3. I polinomi $x$, $x^2$ e $x(x - 1)$ sono indipendenti in $\mathcal{P}_2$?
:::
