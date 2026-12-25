---
title: Forme quadratiche e assi principali
source: content/A1-linear-algebra/12-symmetric/03-principal-axes.md
source_hash: "fd445519"
translator: agent
reviewed_by: ""
---

Un'espressione come $5x^2 + 4xy + 2y^2$ contiene solo termini di grado 2. È il prodotto $\mathbf{x}^{\mathsf T}A\mathbf{x}$ per una matrice simmetrica:
$$ \begin{bmatrix} x & y \end{bmatrix} \begin{bmatrix} 5 & 2 \\ 2 & 2 \end{bmatrix} \begin{bmatrix} x \\ y \end{bmatrix} = 5x^2 + 2xy + 2yx + 2y^2 = 5x^2 + 4xy + 2y^2 . $$
Il coefficiente 4 di $xy$ si divide in due metà, una in posizione $(1, 2)$ e una in posizione $(2, 1)$.

::: definition def:quadratic-form (Forma quadratica)
Una **forma quadratica** su $\mathbb{R}^n$ è una funzione
$$ q(\mathbf{x}) = \mathbf{x}^{\mathsf T}A\mathbf{x} = \sum_{i=1}^n \sum_{j=1}^n a_{ij}x_ix_j $$
con $A$ matrice simmetrica $n \times n$, la matrice della forma.
:::

Ogni polinomio in $x_1, \dots, x_n$ con soli termini di grado 2 è una forma quadratica in un solo modo. Il coefficiente di $x_i^2$ va in $a_{ii}$, e il coefficiente di $x_ix_j$ per $i \neq j$ si divide in parti uguali tra $a_{ij}$ e $a_{ji}$. Anche una matrice non simmetrica dà una forma quadratica, ma $\mathbf{x}^{\mathsf T}B\mathbf{x} = \mathbf{x}^{\mathsf T}\tfrac12(B + B^{\mathsf T})\mathbf{x}$, quindi conta solo la parte simmetrica di $B$. Ecco perché la definizione richiede una matrice simmetrica.

In fisica, $\tfrac12\mathbf{x}^{\mathsf T}A\mathbf{x}$ è spesso un'energia, per esempio l'energia immagazzinata nelle molle quando le masse si spostano di $\mathbf{x}$. In questo libro chiamiamo $\mathbf{x}^{\mathsf T}A\mathbf{x}$ l'[energia]{.idx} di $\mathbf{x}$ anche al di fuori della fisica. La @fig:quadratic-surfaces disegna il grafico di tre forme quadratiche nel piano, e la @fig:level-sets disegna le curve su cui hanno un valore fissato.

::: figure fig:quadratic-surfaces {fig=a1-quadratic-surfaces width=0.95}
I grafici $z = \mathbf{x}^{\mathsf T}A\mathbf{x}$ sul quadrato $-1 \le x, y \le 1$. (a) $2x^2 + 2xy + 2y^2$, con autovalori 3 e 1: una conca. (b) $x^2 - y^2$, con autovalori 1 e $-1$: una sella. (c) $(x + y)^2$, con autovalori 2 e 0: una grondaia, piatta lungo la retta $y = -x$.
:::

::: figure fig:level-sets {fig=a1-level-sets width=0.95}
Curve di livello $\mathbf{x}^{\mathsf T}A\mathbf{x} = c$ delle tre forme della @fig:quadratic-surfaces. (a) Ellissi per $c = 1, 2, 4, 8$. (b) Iperboli per $c = 1, 4$ (piene) e $c = -1, -4$ (tratteggiate), attorno alle due rette su cui la forma è 0. (c) Coppie di rette parallele per $c = 1, 4$, attorno alla retta su cui la forma è 0.
:::

## Assi principali

Il termine misto $4xy$ nasconde la forma della curva $5x^2 + 4xy + 2y^2 = 6$. Il teorema spettrale lo elimina ruotando le coordinate.

::: corollary cor:principal-axes (Assi principali)
Sia $A = Q\Lambda Q^{\mathsf T}$ una decomposizione spettrale della matrice simmetrica $A$, e assegna a ogni $\mathbf{x}$ le nuove coordinate $\mathbf{y} = Q^{\mathsf T}\mathbf{x}$, cioè $y_k = \mathbf{q}_k \cdot \mathbf{x}$. Allora
$$ \mathbf{x}^{\mathsf T}A\mathbf{x} = \lambda_1y_1^2 + \lambda_2y_2^2 + \dots + \lambda_ny_n^2 . $$ {#eq:principal-axes}
Le rette generate da $\mathbf{q}_1, \dots, \mathbf{q}_n$ sono gli **assi principali** della forma.
:::

::: proof
Poiché $QQ^{\mathsf T} = I$, si ha $\mathbf{x} = Q\mathbf{y}$. Allora $\mathbf{x}^{\mathsf T}A\mathbf{x} = \mathbf{y}^{\mathsf T}Q^{\mathsf T}Q\Lambda Q^{\mathsf T}Q\mathbf{y} = \mathbf{y}^{\mathsf T}\Lambda\mathbf{y} = \sum_k \lambda_ky_k^2$.
:::

::: lean cor:principal-axes
:::

I numeri $y_1, \dots, y_n$ sono le coordinate di $\mathbf{x}$ nella base ortonormale $\mathbf{q}_1, \dots, \mathbf{q}_n$. Il passo da $\mathbf{x}$ a $\mathbf{y}$ conserva lunghezze e angoli, quindi una curva mantiene la sua forma e la sua dimensione nelle nuove coordinate.

::: example ex:sym-ellipse (Un'ellisse)
La matrice di $5x^2 + 4xy + 2y^2$ è $A = \begin{bmatrix} 5 & 2 \\ 2 & 2 \end{bmatrix}$. Il suo polinomio caratteristico è $\lambda^2 - 7\lambda + 6 = (\lambda - 6)(\lambda - 1)$. Per $\lambda = 6$, $A - 6I = \begin{bmatrix} -1 & 2 \\ 2 & -4 \end{bmatrix}$ dà $\mathbf{q}_1 = (2, 1)/\sqrt5$. Per $\lambda = 1$, $\mathbf{q}_2 = (-1, 2)/\sqrt5$. Con $u = (2x + y)/\sqrt5$ e $v = (-x + 2y)/\sqrt5$,
$$ 5x^2 + 4xy + 2y^2 = 6u^2 + v^2 . $$
Quindi la curva $5x^2 + 4xy + 2y^2 = 6$ è l'ellisse $u^2 + v^2/6 = 1$: i suoi semiassi sono 1 lungo $\mathbf{q}_1$ e $\sqrt6$ lungo $\mathbf{q}_2$. La @fig:principal-axes la mostra in entrambi i sistemi di coordinate. Per verificare un punto: $u = 1$, $v = 0$ è il punto $\mathbf{x} = \mathbf{q}_1 = (2, 1)/\sqrt5$, e $5 \cdot \tfrac45 + 4 \cdot \tfrac25 + 2 \cdot \tfrac15 = \tfrac{30}{5} = 6$.
:::

::: figure fig:principal-axes {fig=a1-principal-axes width=0.95}
La curva $5x^2 + 4xy + 2y^2 = 6$. (a) Nel piano $x, y$ è un'ellisse inclinata, e i suoi assi sono le rette degli autovettori $\mathbf{q}_1$ e $\mathbf{q}_2$, gli assi $u$ e $v$. (b) Nelle coordinate $u$, $v$ l'equazione è $6u^2 + v^2 = 6$, e gli assi dell'ellisse coincidono con gli assi coordinati.
:::

L'autovalore grande dà l'asse corto. In generale la curva $\lambda_1u^2 + \lambda_2v^2 = 1$ con $\lambda_1$, $\lambda_2$ positivi ha semiassi $1/\sqrt{\lambda_1}$ e $1/\sqrt{\lambda_2}$. Confronta la @fig:symmetric-opening, dove l'ellisse era l'immagine $S\mathbf{x}$ della circonferenza goniometrica e l'autovalore grande dava l'asse lungo. Le due ellissi sono legate tra loro: $\mathbf{y} = S\mathbf{x}$ con $\|\mathbf{x}\| = 1$ significa $\mathbf{y}^{\mathsf T}S^{-2}\mathbf{y} = 1$, una curva di livello della forma di $S^{-2}$, i cui autovalori sono $1/\lambda_k^2$.

## Le coniche

Nel piano, i segni dei due autovalori decidono la curva $\mathbf{x}^{\mathsf T}A\mathbf{x} = 1$:

- entrambi positivi: un'ellisse, una circonferenza se $\lambda_1 = \lambda_2$;
- uno positivo e uno negativo: un'iperbole;
- uno positivo e uno nullo: due rette parallele;
- nessuno positivo: nessun punto.

Il prodotto degli autovalori è $\det A$ (per la regola del prodotto, $\det A = \det Q \det\Lambda \det Q^{\mathsf T} = \det\Lambda$, poiché $\det Q \det Q^{\mathsf T} = \det(QQ^{\mathsf T}) = 1$), e la loro somma è la traccia $a_{11} + a_{22}$, il coefficiente nel polinomio caratteristico $\lambda^2 - (a_{11} + a_{22})\lambda + \det A$. Quindi per $A = \begin{bmatrix} a & b \\ b & c \end{bmatrix}$ i segni si possono leggere senza calcolare gli autovalori: $ac - b^2 > 0$ e $a > 0$ danno un'ellisse, e $ac - b^2 < 0$ dà un'iperbole.

::: example ex:sym-hyperbola (Un'iperbole)
La curva $x^2 + 4xy + y^2 = 1$ ha matrice $\begin{bmatrix} 1 & 2 \\ 2 & 1 \end{bmatrix}$ con $\det = -3 < 0$. I suoi autovalori sono 3 e $-1$, con autovettori $(1, 1)/\sqrt2$ e $(-1, 1)/\sqrt2$. In queste coordinate la curva è $3u^2 - v^2 = 1$, un'iperbole che interseca l'asse $u$ in $u = \pm 1/\sqrt3$ e non incontra mai l'asse $v$. I suoi asintoti sono le rette $v = \pm\sqrt3\, u$.
:::

La @fig:conic-classification fissa $b = 1$ e mostra in una volta sola tutte le forme $ax^2 + 2xy + cy^2$, una per ogni punto $(a, c)$ di un piano. L'iperbole $ac = 1$ divide quel piano nelle regioni dell'elenco qui sopra.

::: figure fig:conic-classification {fig=a1-conic-classification width=0.75}
La curva $ax^2 + 2xy + cy^2 = 1$ per ogni punto $(a, c)$. Al di sopra del ramo destro di $ac = 1$ la forma ha due autovalori positivi, e la curva è un'ellisse. Tra i rami gli autovalori hanno segni opposti, e la curva è un'iperbole. Al di sotto del ramo sinistro entrambi sono negativi, e nessun punto soddisfa l'equazione. Sui rami un autovalore è 0. Il punto $(2, 2)$ è la conca della @fig:quadratic-surfaces, e $(1, 1)$ è la sua grondaia.
:::

Nello spazio lo stesso ragionamento classifica le superfici $\mathbf{x}^{\mathsf T}A\mathbf{x} = 1$. Tre autovalori positivi danno un [ellissoide]{.idx}, con semiassi $1/\sqrt{\lambda_k}$ lungo gli autovettori. Due positivi e uno negativo danno un iperboloide a una falda, e uno positivo e due negativi danno un iperboloide a due falde. In meccanica, l'inerzia di un corpo rigido è una matrice simmetrica $3 \times 3$, e i suoi assi principali sono gli assi attorno ai quali il corpo ruota senza oscillare.

::: check chk:sym-principal
1. Scrivi $3x^2 - 2xy + 3y^2$ come $\mathbf{x}^{\mathsf T}A\mathbf{x}$, trova i suoi assi principali e identifica la curva $3x^2 - 2xy + 3y^2 = 1$.
2. Senza calcolare gli autovalori, identifica le curve $x^2 + 6xy + 2y^2 = 1$ e $2x^2 + 2xy + 2y^2 = 1$.
3. Scrivi la forma quadratica $x_1^2 + 2x_2^2 - x_3^2 + 4x_1x_3 - 2x_2x_3$ come $\mathbf{x}^{\mathsf T}A\mathbf{x}$.
:::
