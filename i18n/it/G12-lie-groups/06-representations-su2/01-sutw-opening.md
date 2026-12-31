---
title: Sei numeri che si scompongono in uno e cinque
source: content/G12-lie-groups/06-representations-su2/01-sutw-opening.md
source_hash: "3265fac9"
translator: agent
reviewed_by: ""
---

Scrivi una forma quadratica su $\mathbb{R}^3$ come $Q(v) = v^{\mathsf{T}}Sv$ con una matrice reale simmetrica $S$ di tipo $3 \times 3$. Una rotazione $R \in SO(3)$ trasforma la forma con il corpo: la nuova forma è $v \mapsto Q(R^{-1}v)$, con matrice
$$ R S R^{\mathsf{T}} . $$ {#eq:sutw-turn-form}
Le matrici simmetriche formano uno spazio di dimensione $6$. Contiene due sottospazi invarianti rispetto a tutte le rotazioni: la retta delle matrici $cI$ e lo spazio $S_0$ delle matrici simmetriche con traccia $0$, di dimensione $5$. Ogni $S$ si scrive in un solo modo come somma di due matrici di questi due tipi, $\frac13(\operatorname{tr} S)I$ e $S - \frac13(\operatorname{tr} S)I$.

::: proposition prop:sutw-five (I cinque numeri non si scompongono) {lean="none: the proof is long and is left to a later pass"}
Gli unici sottospazi di $S_0$ invarianti per tutte le rotazioni sono $0$ e $S_0$.
:::

::: proof
Sia $W \ne 0$ un sottospazio così, e sia $S \ne 0$ un elemento di $W$. Esiste una base ortonormale di autovettori di $S$ e possiamo cambiare il segno di uno di essi. Quindi per una rotazione $R$ la matrice $RSR^{\mathsf{T}} = \operatorname{diag}(a, b, c)$ sta in $W$. Poiché $a + b + c = 0$ e $S \ne 0$, i tre numeri non sono tutti uguali.

Una rotazione di $90^\circ$ attorno a un asse coordinato scambia due elementi diagonali di una matrice diagonale. Possiamo quindi supporre che $a \ne b$. Allora $W$ contiene $\operatorname{diag}(a, b, c) - \operatorname{diag}(b, a, c) = (a - b)\operatorname{diag}(1, -1, 0)$, cioè contiene la forma $x^2 - y^2$. Con rotazioni di $90^\circ$ ottieni anche $y^2 - z^2$. La rotazione di $45^\circ$ attorno all'asse $z$ trasforma $x^2 - y^2$ in $2xy$ oppure in $-2xy$. Allo stesso modo $W$ contiene $yz$ e $zx$. Le forme $x^2 - y^2$, $y^2 - z^2$, $xy$, $yz$, $zx$ sono linearmente indipendenti, quindi $\dim W \ge 5$.
:::

Questa dimostrazione è un trucco per uno spazio. Vogliamo un metodo per tutti gli spazi su cui agiscono le rotazioni.

::: example ex:sutw-elastic (La legge elastica)
In un corpo elastico l'energia di una piccola deformazione è una forma quadratica sullo spazio delle matrici simmetriche, che ha dimensione $6$. Una forma quadratica in $6$ variabili ha $6 \cdot 7/2 = 21$ coefficienti. Quindi per un cristallo possono servire $21$ numeri. Un materiale senza direzione preferita ha una legge invariante per tutte le rotazioni. Quanti numeri servono? I $21$ coefficienti si scompongono rispetto a $SO(3)$ in pezzi di dimensioni $1, 1, 5, 5, 9$ (@exr:sutw-elastic-law). Le rotazioni fissano solo i pezzi di dimensione $1$. Quindi due numeri bastano.
:::

Le dimensioni $1, 5, 9$ sono dispari. Vediamo più avanti che $SO(3)$ ha una rappresentazione complessa irriducibile in ogni dimensione dispari, e nessun'altra di dimensione finita.

::: check chk:sutw-opening
1. Scomponi la forma $3x^2 + 2xy$ in un multiplo di $x^2 + y^2 + z^2$ e una forma con traccia $0$.
2. Quali rotazioni lasciano invariata la forma $x^2 + y^2 - 2z^2$?
3. Lo spazio $S_0$ si scompone rispetto a un gruppo più piccolo, le rotazioni attorno all'asse $z$?
:::
