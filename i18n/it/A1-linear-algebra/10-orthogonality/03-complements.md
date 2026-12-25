---
title: Complementi ortogonali
source: content/A1-linear-algebra/10-orthogonality/03-complements.md
source_hash: "859f7ac2"
translator: agent
reviewed_by: ""
---

Un piano passante per l'origine in $\mathbb{R}^3$ ha un [[normal-vector|vettore normale]] $\mathbf{n}$, e il piano è l'insieme dei vettori ortogonali a $\mathbf{n}$. Ora guardiamo la cosa dall'altra parte. L'insieme di tutti i vettori ortogonali a ogni vettore del piano è la retta per $\mathbf{n}$. La retta e il piano si incontrano solo in $\mathbf{0}$, e insieme danno tutto lo spazio: ogni vettore è un vettore della retta più un vettore del piano. Questa sezione trasforma la coppia «retta e piano normale» in una coppia di sottospazi che esiste per ogni sottospazio di ogni spazio con prodotto interno di dimensione finita. Per una matrice, la coppia dà l'ortogonalità dei quattro sottospazi che il Capitolo 5 ha disegnato nella @fig:four-subspaces.

## La definizione

::: definition def:orthogonal-complement (Complemento ortogonale)
Sia $W$ un sottospazio di uno spazio con prodotto interno $V$. Il **complemento ortogonale** di $W$ è l'insieme
$$ W^{\perp} = \{ \mathbf{v} \in V : \langle \mathbf{v}, \mathbf{w} \rangle = 0 \text{ per ogni }  \mathbf{w} \in W \} . $$
:::

Il simbolo $W^{\perp}$ si legge «W perp». Un vettore $\mathbf{v}$ è ortogonale a $W$ quando è ortogonale a ogni vettore di $W$, quindi $W^{\perp}$ è l'insieme dei vettori ortogonali a $W$.

::: proposition prop:orth-complement-subspace (Il complemento è un sottospazio)
Sia $W$ un sottospazio di uno spazio con prodotto interno $V$.

1. $W^{\perp}$ è un [[subspace|sottospazio]] di $V$, e $W \cap W^{\perp} = \{\mathbf{0}\}$.
2. Se $W = \operatorname{span}(\mathbf{w}_1, \dots, \mathbf{w}_k)$, allora un vettore $\mathbf{v}$ appartiene a $W^{\perp}$ esattamente quando $\langle \mathbf{v}, \mathbf{w}_i \rangle = 0$ per $i = 1, \dots, k$.
3. Se $U \subseteq W$, allora $W^{\perp} \subseteq U^{\perp}$. Inoltre $\{\mathbf{0}\}^{\perp} = V$ e $V^{\perp} = \{\mathbf{0}\}$.
:::

::: proof
1. $\langle \mathbf{0}, \mathbf{w} \rangle = 0$ per ogni $\mathbf{w}$, quindi $\mathbf{0} \in W^{\perp}$. Se $\mathbf{u}$ e $\mathbf{v}$ appartengono a $W^{\perp}$ e $c$ è un numero, allora $\langle \mathbf{u} + c\mathbf{v}, \mathbf{w} \rangle = \langle \mathbf{u}, \mathbf{w} \rangle + c\langle \mathbf{v}, \mathbf{w} \rangle = 0$ per ogni $\mathbf{w}$ in $W$. Se $\mathbf{v}$ appartiene a $W$ e a $W^{\perp}$, è ortogonale a sé stesso, quindi $\langle \mathbf{v}, \mathbf{v} \rangle = 0$ e per la positività $\mathbf{v} = \mathbf{0}$.
2. Se $\mathbf{v}$ è ortogonale a ogni $\mathbf{w}_i$ e $\mathbf{w} = c_1\mathbf{w}_1 + \dots + c_k\mathbf{w}_k$, allora $\langle \mathbf{v}, \mathbf{w} \rangle = c_1\langle \mathbf{v}, \mathbf{w}_1 \rangle + \dots + c_k\langle \mathbf{v}, \mathbf{w}_k \rangle = 0$. Il viceversa vale perché ogni $\mathbf{w}_i$ appartiene a $W$.
3. Un vettore ortogonale a ogni vettore di $W$ è ortogonale a ogni vettore dell'insieme più piccolo $U$. Ogni vettore è ortogonale a $\mathbf{0}$. Un vettore di $V^{\perp}$ appartiene a $V$ e a $V^{\perp}$, quindi per il punto 1 è $\mathbf{0}$.
:::

Il punto 2 trasforma il calcolo di $W^{\perp}$ in una lista finita di equazioni: basta controllare una lista generatrice, non gli infiniti vettori di $W$.

::: example ex:orth-complements (Complementi)
1. In $\mathbb{R}^3$ sia $L$ la retta per $\mathbf{n} = (1, 2, 2)$. Allora $L^{\perp}$ è il piano $x + 2y + 2z = 0$, per il punto 2. La @fig:complement-line-plane mostra la coppia.
2. In $\mathbb{R}^2$ il complemento dell'asse $x$ è l'asse $y$.
3. Sia $V$ lo spazio dei polinomi di grado al massimo 1 con $\langle p, q \rangle = \int_0^1 p q \, dx$, e sia $W$ lo spazio delle costanti. Un polinomio $a + bx$ appartiene a $W^{\perp}$ esattamente quando $\langle a + bx, 1 \rangle = a + b/2 = 0$. Quindi $W^{\perp}$ è la retta generata da $x - \tfrac12$, la funzione del pannello (b) della @fig:function-angle.
:::

::: figure fig:complement-line-plane {fig=a1-complement-line-plane width=0.6}
La retta $L$ per $\mathbf{n} = (1, 2, 2)$ e il suo complemento $L^{\perp}$, il piano $x + 2y + 2z = 0$. Il vettore $(3, 3, 0)$ si spezza come $(1, 2, 2) + (2, 1, -2)$, una parte su ciascuna.
:::

## I quattro sottospazi, ancora

Un vettore $\mathbf{x}$ appartiene allo [[null-space|spazio nullo]] $N(A)$ quando $A\mathbf{x} = \mathbf{0}$. Riga per riga, questo dice che $\mathbf{x}$ è ortogonale a ogni riga di $A$. Le righe generano lo [[row-space|spazio delle righe]] $C(A^{\mathsf T})$, quindi il punto 2 della @prop:orth-complement-subspace dà la prima metà dell'enunciato seguente.

::: proposition prop:fundamental-orthogonality (Ortogonalità dei quattro sottospazi)
Per ogni matrice $A$ di dimensioni $m \times n$,
$$ N(A) = C(A^{\mathsf T})^{\perp} \quad\text{in } \mathbb{R}^n, \qquad N(A^{\mathsf T}) = C(A)^{\perp} \quad\text{in } \mathbb{R}^m . $$ {#eq:orth-four-subspaces}
:::

::: proof
L'elemento $i$ di $A\mathbf{x}$ è il prodotto scalare della riga $i$ di $A$ con $\mathbf{x}$. Quindi $A\mathbf{x} = \mathbf{0}$ esattamente quando $\mathbf{x}$ è ortogonale a ogni riga, e per il punto 2 della @prop:orth-complement-subspace esattamente quando $\mathbf{x}$ appartiene a $C(A^{\mathsf T})^{\perp}$. Applichiamo lo stesso ragionamento ad $A^{\mathsf T}$ al posto di $A$: le righe di $A^{\mathsf T}$ sono le colonne di $A$, e quindi $N(A^{\mathsf T}) = C(A)^{\perp}$.
:::

La @fig:row-null-orthogonal mostra la prima metà per una matrice $2 \times 3$. La seconda metà è il motivo del nome [[left-null-space|spazio nullo sinistro]]: un vettore $\mathbf{y}$ con $\mathbf{y}^{\mathsf T}A = \mathbf{0}^{\mathsf T}$ è ortogonale a ogni colonna. Per la matrice della figura, $\operatorname{rank} A = 2$, quindi $\dim N(A) = 3 - 2 = 1$ per l'@eq:dim-column-null, e $1 + 2 = 3$. Che i numeri tornino non è un caso.

::: figure fig:row-null-orthogonal {fig=a1-row-null-orthogonal width=0.6}
Per $A$ con righe $(1, 0, -1)$ e $(1, 1, 1)$, lo spazio delle righe $C(A^{\mathsf T})$ è un piano in $\mathbb{R}^3$ e lo spazio nullo $N(A)$ è la retta per $(1, -2, 1)$. La retta è perpendicolare al piano.
:::

## Complementi in $\mathbb{R}^n$

::: theorem thm:complement (Complemento ortogonale)
Sia $W$ un sottospazio di $\mathbb{R}^n$ con il prodotto scalare. Allora
$$ \mathbb{R}^n = W \oplus W^{\perp}, \qquad \dim W + \dim W^{\perp} = n, \qquad (W^{\perp})^{\perp} = W . $$ {#eq:orth-complement}
:::

::: proof
Sia $k = \dim W$, e sia $\mathbf{w}_1, \dots, \mathbf{w}_k$ una base di $W$; se $k = 0$, allora $W^{\perp} = \mathbb{R}^n$ e tutte e tre le affermazioni valgono. Sia $A$ la matrice $k \times n$ con righe $\mathbf{w}_1^{\mathsf T}, \dots, \mathbf{w}_k^{\mathsf T}$. Allora $C(A^{\mathsf T}) = W$, e $W^{\perp} = N(A)$ per la @prop:fundamental-orthogonality. Le righe sono indipendenti, quindi $\operatorname{rank} A = \dim C(A^{\mathsf T}) = k$ per il @thm:row-rank-column-rank. Per l'@eq:dim-column-null,
$$ \dim W^{\perp} = \dim N(A) = n - \operatorname{rank} A = n - k . $$
La somma $W + W^{\perp}$ è diretta per il @thm:direct-sum-criterion, poiché $W \cap W^{\perp} = \{\mathbf{0}\}$. Per il @thm:dimension-of-sum, $\dim(W + W^{\perp}) = \dim W + \dim W^{\perp} - \dim(W \cap W^{\perp}) = k + (n - k) - 0 = n$, e $W + W^{\perp} = \mathbb{R}^n$ per la @prop:subspace-dimension.

Per l'ultima affermazione, ogni $\mathbf{w}$ in $W$ è ortogonale a ogni vettore di $W^{\perp}$, quindi $W \subseteq (W^{\perp})^{\perp}$. La seconda affermazione applicata a $W^{\perp}$ dà $\dim (W^{\perp})^{\perp} = n - (n - k) = k = \dim W$. Un sottospazio di $(W^{\perp})^{\perp}$ con la stessa dimensione è tutto lo spazio, per la @prop:subspace-dimension.
:::

::: lean thm:complement
:::

La dimostrazione usa il prodotto scalare su $\mathbb{R}^n$ per trasformare $W^{\perp}$ in uno spazio nullo. Il @cor:orth-complement-any della @sec:gram-schmidt dimostra le stesse tre affermazioni in ogni spazio con prodotto interno di dimensione finita, con una base ortonormale al posto della matrice. In uno spazio di dimensione infinita la terza affermazione può non valere; A2 affronta questo problema.

Con $W = C(A^{\mathsf T})$, il teorema dice che $N(A)$ e $C(A^{\mathsf T})$ scompongono $\mathbb{R}^n$, e che lo spazio delle righe è il complemento dello spazio nullo: $C(A^{\mathsf T}) = N(A)^{\perp}$. Ogni $\mathbf{x}$ in $\mathbb{R}^n$ è $\mathbf{x}_r + \mathbf{x}_n$ con $\mathbf{x}_r$ nello spazio delle righe e $\mathbf{x}_n$ nello spazio nullo, e $A\mathbf{x} = A\mathbf{x}_r$. Allo stesso modo $\mathbb{R}^m = C(A) \oplus N(A^{\mathsf T})$. Questa è la promessa del Capitolo 5, e la @fig:four-subspaces ora contiene angoli retti.

::: example ex:orth-complement-r4 (Un complemento in $\mathbb{R}^4$)
Sia $W$ lo spazio generato da $\mathbf{w}_1 = (1, 1, 0, 0)$ e $\mathbf{w}_2 = (0, 1, 1, 1)$ in $\mathbb{R}^4$. Troviamo una base di $W^{\perp}$.

Il vettore $\mathbf{x}$ appartiene a $W^{\perp}$ quando $x_1 + x_2 = 0$ e $x_2 + x_3 + x_4 = 0$. Questa è l'equazione $A\mathbf{x} = \mathbf{0}$ con righe $\mathbf{w}_1$ e $\mathbf{w}_2$. La matrice è già in forma a scala, con pivot nelle colonne 1 e 2 e variabili libere $x_3$ e $x_4$. Le soluzioni speciali sono
$$ \mathbf{s}_1 = (1, -1, 1, 0) \quad (x_3 = 1, x_4 = 0), \qquad \mathbf{s}_2 = (1, -1, 0, 1) \quad (x_3 = 0, x_4 = 1) . $$
Quindi $\dim W^{\perp} = 2 = 4 - \dim W$, come dice il @thm:complement. Verifica: $\mathbf{s}_1 \cdot \mathbf{w}_1 = 0$, $\mathbf{s}_1 \cdot \mathbf{w}_2 = -1 + 1 = 0$, $\mathbf{s}_2 \cdot \mathbf{w}_1 = 0$ e $\mathbf{s}_2 \cdot \mathbf{w}_2 = -1 + 1 = 0$. La base $\mathbf{s}_1, \mathbf{s}_2$ non è ortogonale, poiché $\mathbf{s}_1 \cdot \mathbf{s}_2 = 2$. La base $\mathbf{s}_1$, $\mathbf{s}_2 - \mathbf{s}_1 = (0, 0, -1, 1)$ è ortogonale; la @sec:gram-schmidt trasforma questo passo in un metodo.
:::

::: pitfall pit:orth-perpendicular-planes
Due sottospazi possono essere «perpendicolari» nel senso comune senza essere complementi ortogonali, o nemmeno ortogonali. Il piano $z = 0$ e il piano $x = 0$ di $\mathbb{R}^3$ si incontrano ad angolo retto, ma contengono entrambi $\mathbf{e}_2 = (0, 1, 0)$, che non è ortogonale a sé stesso. Il complemento del piano $z = 0$ è la retta dell'asse $z$, e $2 + 1 = 3$. Due sottospazi $U$ e $W$ di $\mathbb{R}^n$ con $U \subseteq W^{\perp}$ soddisfano $\dim U + \dim W \le n$, quindi due piani in $\mathbb{R}^3$ non sono mai ortogonali tra loro.
:::

::: check chk:complements
1. Trova $W^{\perp}$ per il piano $W$ generato da $(1, 0, 1)$ e $(0, 1, 1)$ in $\mathbb{R}^3$.
2. Una matrice $A$ di dimensioni $3 \times 5$ ha rango 2. Quali sono le dimensioni di $C(A^{\mathsf T})^{\perp}$ e $C(A)^{\perp}$?
3. La retta per $(1, 1, 1)$ è il complemento ortogonale della retta per $(1, -1, 0)$ in $\mathbb{R}^3$?
:::
