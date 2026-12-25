---
title: Soluzioni
source: content/A1-linear-algebra/05-dimension/solutions.md
source_hash: "27e67241"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:independence
1. Sono dipendenti: $(1, 2, 3) - 2(2, 3, 4) + (3, 4, 5) = \mathbf{0}$.
2. La matrice con colonne $(1, t)$ e $(t, 4)$ si riduce ai pivot $1$ e $4 - t^2$. Quindi i vettori sono indipendenti esattamente quando $t^2 \neq 4$, cioè $t \neq 2$ e $t \neq -2$.
3. No. $x(x - 1) = x^2 - x$, quindi $x - x^2 + x(x - 1) = 0$ è una dipendenza.
:::

::: answer chk:exchange
1. No: $\mathbf{e}_1, \mathbf{e}_2, \mathbf{e}_3$ generano $\mathbb{R}^3$, quindi una lista indipendente ha al massimo 3 vettori. No: $\mathbf{e}_1, \mathbf{e}_2, \mathbf{e}_3$ sono indipendenti, quindi una lista generatrice ha almeno 3 vettori.
2. Tre vettori nel sottospazio generato da due vettori sono dipendenti, poiché $3 > 2$.
3. Sì: in $\mathbf{u}_2 = 0\mathbf{u}_1 + \mathbf{e}_2 + \mathbf{e}_3$ il coefficiente di $\mathbf{e}_3$ è 1, e $\mathbf{u}_1, \mathbf{e}_2, \mathbf{u}_2$ generano $\mathbb{R}^3$. No: il coefficiente di $\mathbf{u}_1$ è 0, e $\mathbf{u}_2, \mathbf{e}_2, \mathbf{e}_3$ generano solo il piano di $\mathbf{e}_2$ e $\mathbf{e}_3$.
:::

::: answer chk:bases
1. No: $(2, 4) = 2(1, 2)$, quindi la coppia è dipendente. No: tre vettori di $\mathbb{R}^2$ sono dipendenti.
2. L'equazione dà $x = 2y - z$, con variabili libere $y$ e $z$. Le soluzioni speciali $(2, 1, 0)$ e $(-1, 0, 1)$ formano una base.
3. No. Sia $\mathbf{e}_k$ la successione con 1 in posizione $k$ e 0 nelle altre posizioni. Per ogni $n$ le successioni $\mathbf{e}_1, \dots, \mathbf{e}_{n+1}$ sono indipendenti, quindi per il lemma di scambio nessuna lista di $n$ successioni genera lo spazio.
:::

::: answer chk:dimension
1. Sei: le matrici $E_{ij}$ con $i \le j$ formano una base.
2. No. Lo spazio $\mathbb{R}^4$ ha dimensione 4, e meno di 4 vettori non lo generano.
3. $W$ contiene $x^3 = (x^3 + x) - x$, quindi contiene la base $1, x, x^2, x^3$, e $W = \mathcal{P}_3$.
:::

::: answer chk:coordinates
1. $(3, 3) = (2, 1) + (1, 2)$, quindi le coordinate sono $(1, 1)$.
2. $x^2 = 1 - 2(1 + x) + (1 + x)^2$, quindi le coordinate sono $(1, -2, 1)$.
3. $L_1 = -x(x - 2) = 2x - x^2$, quindi le coordinate sono $(0, 2, -1)$.
:::

::: answer chk:four-subspaces
1. Spazio delle righe 3 e spazio nullo $7 - 3 = 4$, entrambi in $\mathbb{R}^7$. Spazio delle colonne 3 e spazio nullo sinistro $5 - 3 = 2$, entrambi in $\mathbb{R}^5$.
2. Qui $R = \begin{bmatrix} 1 & 1 \\ 0 & 0 \end{bmatrix}$ e $r = 1$. Spazio delle righe: $(1, 1)$. Spazio nullo: $(-1, 1)$. Spazio delle colonne: $(1, 1)$. Spazio nullo sinistro: $(-1, 1)$.
3. No. Lo spazio delle righe ha dimensione $r$ e lo spazio nullo ha dimensione $3 - r$. Entrambi valgono 1 solo se $r = 1$ e $r = 2$.
:::

::: answer chk:dimension-of-sum
1. La somma ha dimensione compresa tra 3 e 5, quindi $\dim (U \cap W) = 6 - \dim (U + W)$ vale 1, 2 o 3.
2. No: per l'@eq:intersection-bound l'intersezione ha dimensione almeno $4 + 4 - 6 = 2$.
3. No: la somma avrebbe dimensione $2 + 3 - 0 = 5$, più di $\dim \mathbb{R}^4$.
:::

## Esercizi

::: solution exr:independent-test
1. Indipendenti. La matrice con queste colonne si riduce a tre pivot; il suo determinante, definito nel Capitolo 7, è $-2$.
2. Dipendenti: $(1, 2, 3, 4) - 2(2, 3, 4, 5) + (3, 4, 5, 6) = \mathbf{0}$.
3. Indipendenti. $a(1 + x) + b(1 - x) + cx^2 = 0$ dà $a + b = 0$, $a - b = 0$ e $c = 0$.
4. Dipendenti: la prima matrice meno la seconda è la terza.
:::

::: solution exr:bases-of-subspaces
1. $x = y - 2z$. Base $(1, 1, 0)$, $(-2, 0, 1)$; dimensione 2.
2. $x_1 = -x_2$ e $x_3 = x_4$. Base $(-1, 1, 0, 0)$, $(0, 0, 1, 1)$; dimensione 2.
3. La condizione è $a_0 + a_1 + a_2 + a_3 = 0$ sui coefficienti, un'equazione in quattro incognite. Base $x - 1$, $x^2 - 1$, $x^3 - 1$; dimensione 3.
4. La matrice con i quattro vettori come colonne ha le colonne con pivot 1 e 3. Base $(1, 2, 1)$, $(1, 0, 1)$; dimensione 2.
:::

::: solution exr:dimension-count
1. Falso: più di 3 vettori di $\mathbb{R}^3$ sono dipendenti, per il @thm:exchange.
2. Falso: una lista generatrice di $\mathbb{R}^4$ ha almeno 4 vettori.
3. Vero, per il punto 2 del @cor:n-vectors-basis.
4. Vero, per la @prop:subspace-dimension.
5. Falso: $(1, 0)$ e $(2, 0)$ sono non nulli e dipendenti.
:::

::: solution exr:coordinates-r2
1. $(1, 0)$ ha coordinate $(\tfrac12, \tfrac12)$, $(0, 1)$ ha coordinate $(\tfrac12, -\tfrac12)$ e $(5, 1)$ ha coordinate $(3, 2)$.
2. $(1, 0)$ ha coordinate $(\tfrac23, -\tfrac13)$, $(0, 1)$ ha coordinate $(-\tfrac13, \tfrac23)$ e $(5, 1)$ ha coordinate $(3, -1)$.
3. $\mathbf{x} = 3(2, 1) - (1, 2) = (5, 1)$, in accordo con il punto 2.
:::

::: solution exr:four-small
$R = \begin{bmatrix} 1 & 2 & 3 \\ 0 & 0 & 0 \end{bmatrix}$ e $r = 1$. Spazio delle righe: $(1, 2, 3)$, dimensione 1. Spazio nullo: $(-2, 1, 0)$ e $(-3, 0, 1)$, dimensione 2. Spazio delle colonne: $(1, 2)$, dimensione 1. Spazio nullo sinistro: $(-2, 1)$, dimensione 1. I prodotti scalari $(-2, 1, 0) \cdot (1, 2, 3)$ e $(-3, 0, 1) \cdot (1, 2, 3)$ sono 0. Le colonne di $A$ sono $(1, 2)$, $(2, 4)$, $(3, 6)$, e ciascuna ha prodotto scalare 0 con $(-2, 1)$.
:::

::: solution exr:extend-small
La matrice con colonne $(1, 2, 0, 0)$, $(0, 1, 1, 0)$, $\mathbf{e}_1, \mathbf{e}_2, \mathbf{e}_3, \mathbf{e}_4$ ha le colonne con pivot 1, 2, 3 e 6. Quindi la base è $(1, 2, 0, 0)$, $(0, 1, 1, 0)$, $\mathbf{e}_1$, $\mathbf{e}_4$.
:::

::: solution exr:matrices-conditions
1. $n(n + 1)/2$. Per $n = 3$: $E_{11}$, $E_{22}$, $E_{33}$, $E_{12} + E_{21}$, $E_{13} + E_{31}$, $E_{23} + E_{32}$.
2. $n(n - 1)/2$, poiché la diagonale è 0. Per $n = 3$: $E_{12} - E_{21}$, $E_{13} - E_{31}$, $E_{23} - E_{32}$.
3. $n(n + 1)/2$. Per $n = 3$: le sei $E_{ij}$ con $i \le j$.
4. $n^2 - 1$, un'equazione su $n^2$ elementi. Per $n = 3$: le sei $E_{ij}$ con $i \neq j$, e $E_{11} - E_{22}$, $E_{22} - E_{33}$.
5. Con $A = \begin{bmatrix} a & b \\ c & d \end{bmatrix}$, $AJ = JA$ dà $c = 0$ e $a = d$. Quindi $A = aI + bE_{12}$, e la dimensione è 2.
:::

::: solution exr:polynomials-conditions
$\mathcal{P}_4$ ha dimensione 5, e ogni condizione lineare indipendente abbassa la dimensione di 1.

1. Dimensione 4: $x$, $x^2$, $x^3$, $x^4$.
2. La condizione è $a_1 + a_3 = 0$. Dimensione 4: $1$, $x^2$, $x^4$, $x^3 - x$.
3. Dimensione 3: $1$, $x^2$, $x^4$.
4. Dimensione 3: $x^2$, $x^3$, $x^4$.
5. La condizione è $2a_0 + \tfrac23 a_2 + \tfrac25 a_4 = 0$. Dimensione 4: $x$, $x^3$, $3x^2 - 1$, $5x^4 - 1$.
:::

::: solution exr:coordinates-lagrange
1. $L_{-1} = \tfrac12 x(x - 1)$, $L_0 = 1 - x^2$, $L_1 = \tfrac12 x(x + 1)$.
2. Le coordinate sono i valori in $-1$, $0$, $1$: $[1]_{\mathcal{L}} = (1, 1, 1)$, $[x]_{\mathcal{L}} = (-1, 0, 1)$, $[x^2]_{\mathcal{L}} = (1, 0, 1)$.
3. $M = \begin{bmatrix} 0 & 1 & 0 \\ -\tfrac12 & 0 & \tfrac12 \\ \tfrac12 & -1 & \tfrac12 \end{bmatrix}$ e $V = \begin{bmatrix} 1 & -1 & 1 \\ 1 & 0 & 0 \\ 1 & 1 & 1 \end{bmatrix}$, e il prodotto è $I$. Il motivo: $M$ trasforma le coordinate di Lagrange in coordinate monomiali, e $V$ fa l'opposto, quindi $MV$ trasforma le coordinate monomiali in sé stesse.
:::

::: solution exr:four-subspaces-3x4
1. $[\,A \mid I\,]$ si riduce a $\left[\begin{array}{cccc|ccc} 1 & 0 & -2 & 1 & 0 & -3 & 1 \\ 0 & 1 & 1 & 0 & 0 & 1 & 0 \\ 0 & 0 & 0 & 0 & 1 & 1 & -1 \end{array}\right]$, e il rango è 2.
2. Spazio delle righe: $(1, 0, -2, 1)$, $(0, 1, 1, 0)$. Spazio nullo: $(2, -1, 1, 0)$, $(-1, 0, 0, 1)$. Spazio delle colonne: $(1, 0, 1)$, $(2, 1, 3)$. Spazio nullo sinistro: $(1, 1, -1)$. Le dimensioni sono $2 = r$, $2 = n - r$, $2 = r$ e $1 = m - r$.
3. $b_1 + b_2 - b_3 = 0$, cioè $\mathbf{b}$ è ortogonale alla base $(1, 1, -1)$ di $N(A^{\mathsf T})$. La riga 3 di $A$ è la riga 1 più la riga 2.
:::

::: solution exr:sum-dimension-r4
I quattro vettori come colonne hanno rango 3, e lo spazio nullo è generato da $(-1, -1, 1, 0)$: $(1, 1, 0, 0) + (0, 1, 1, 0) = (1, 2, 1, 0)$. Quindi $\dim (U + W) = 3$, e $U \cap W$ ha base $(1, 2, 1, 0)$. Verifica: $3 + 1 = 2 + 2$.
:::

::: solution exr:independent-functions
1. Indipendenti. Con $t = e^x$, $ae^x + be^{2x} + ce^{3x} = at + bt^2 + ct^3$ è 0 per ogni $t > 0$. Un polinomio con infinite radici è 0, quindi $a = b = c = 0$.
2. Indipendenti. Se $a + bx + c\lvert x \rvert = 0$ per ogni $x$, allora $x = 0$ dà $a = 0$, e $x = \pm 1$ danno $b + c = 0$ e $-b + c = 0$.
3. Dipendenti. $\sin(x + k) = \cos k \sin x + \sin k \cos x$, quindi le tre funzioni appartengono al sottospazio generato da $\sin x$ e $\cos x$, e tre vettori nel sottospazio generato da due sono dipendenti.
4. Dipendenti: $\cos 2x = 2\cos^2 x - 1$.
:::

::: solution exr:three-lines
Siano $U$, $W$, $X$ tre rette distinte per $\mathbf{0}$ in $\mathbb{R}^2$. Due qualsiasi di esse si incontrano solo in $\mathbf{0}$, e $U + W + X = \mathbb{R}^2$. Il membro di sinistra della formula è $\dim \mathbb{R}^2 = 2$. Il membro di destra è $1 + 1 + 1 - 0 - 0 - 0 + 0 = 3$.
:::

::: hint exr:dimension-of-sum-proof
Per il punto 2: $[\,A \ B\,](\mathbf{x}, \mathbf{z}) = \mathbf{0}$ significa $A\mathbf{x} = -B\mathbf{z}$, un vettore sia di $U$ sia di $W$. Se due vettori dello spazio nullo danno lo stesso $A\mathbf{x}$, allora la differenza ha $A\mathbf{x} = \mathbf{0}$, quindi $\mathbf{x} = \mathbf{0}$ perché le colonne di $A$ sono indipendenti, e allora $B\mathbf{z} = \mathbf{0}$ dà $\mathbf{z} = \mathbf{0}$. Per il punto 3 usa la @prop:coordinates-linear nello stesso modo. La libreria Lean dimostra il teorema da `Submodule.finrank_sup_add_finrank_inf_eq` di Mathlib.
:::

::: hint exr:rank-of-sum
$(A + B)\mathbf{x} = A\mathbf{x} + B\mathbf{x}$. Poi usa la @prop:subspace-dimension e il @thm:dimension-of-sum: $\dim (C(A) + C(B)) \le \dim C(A) + \dim C(B)$. Per il punto 3 prova con $A = E_{11}$, $B = E_{22}$, e $B = -A$.
:::

::: hint exr:sines-independent
Per numeri interi $j, k \ge 1$, $\int_0^{\pi} \sin jx \sin kx \, dx$ è 0 quando $j \neq k$ e $\pi/2$ quando $j = k$. Moltiplica una dipendenza $\sum c_j \sin jx = 0$ per $\sin kx$ e integra.
:::

::: hint exr:hyperplanes
Per il punto 1, una riga non nulla ha rango 1. Per il viceversa, prendi una base dell'iperpiano come righe di una matrice $(n - 1) \times n$ e scegli un $\mathbf{a}$ non nullo nel suo spazio nullo. Per il punto 2 usa l'@eq:intersection-bound e l'induzione: un sottospazio $X$ interseca un iperpiano in dimensione almeno $\dim X - 1$.
:::

::: hint exr:oddtown
Su $\mathbb{F}_2$, $\mathbf{v}_i \cdot \mathbf{v}_i$ è il numero di membri del club $i$ e $\mathbf{v}_i \cdot \mathbf{v}_j$ è il numero di membri in comune, entrambi calcolati in $\mathbb{F}_2$. Quindi $\mathbf{v}_i \cdot \mathbf{v}_i = 1$ e $\mathbf{v}_i \cdot \mathbf{v}_j = 0$ per $i \neq j$. Prendi il prodotto scalare di una dipendenza con $\mathbf{v}_j$. Gli $n$ club di una sola persona raggiungono il limite. Per club con un numero pari di membri, dividi le persone in coppie e prendi tutte le unioni di coppie.
:::

::: hint exr:equal-sum-squares
Le condizioni sono 8 equazioni in 10 incognite, di rango 7, quindi $\dim \mathcal{M} = 3$. Una base: la matrice di tutti 1, $\begin{bmatrix} 1 & -1 & 0 \\ -1 & 0 & 1 \\ 0 & 1 & -1 \end{bmatrix}$ e $\begin{bmatrix} 0 & 1 & -1 \\ -1 & 0 & 1 \\ 1 & -1 & 0 \end{bmatrix}$. Per il punto 4, somma la riga centrale, la colonna centrale e le due diagonali. Le matrici con somme di riga e di colonna uguali formano uno spazio di dimensione 5.
:::
