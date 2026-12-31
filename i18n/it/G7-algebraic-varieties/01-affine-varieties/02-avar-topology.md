---
title: Insiemi chiusi
source: content/G7-algebraic-varieties/01-affine-varieties/02-avar-topology.md
source_hash: "045af898"
translator: agent
reviewed_by: ""
---

Su $\mathbb{R}^2$ e $\mathbb{C}^2$ esiste una distanza. Sulla chiusura algebrica di $\mathbb{F}_p$ non ce n'è una utile, ma esistono comunque curve, e le loro equazioni. Una topologia che usa le equazioni e nient'altro funziona su ogni campo.

## Spazio affine e sua topologia

::: definition def:avar-affine-space (Spazio affine)
Per $n \geq 0$, lo **spazio affine $n$-dimensionale** su $k$ è l'insieme $\mathbb{A}^n = k^n$ dei punti $a = (a_1, \dots, a_n)$ con $a_i \in k$. I polinomi $f \in k[x_1, \dots, x_n]$ sono le sue funzioni, con il valore $f(a)$ nel punto $a$. Chiamiamo $\mathbb{A}^1$ la retta affine e $\mathbb{A}^2$ il piano affine.
:::

::: lean def:avar-affine-space
:::

Richiamiamo da A4, @def:noeth-variety, l'insieme degli zeri $V(S)$ di un insieme $S$ di polinomi e l'ideale $I(X)$ di un insieme $X$ di punti. Una varietà affine è un insieme $V(S)$, e può essere vuota o avere più componenti. In questo capitolo «varietà» significa «varietà affine».

::: definition def:avar-topology (Topologia di Zariski di una varietà)
La topologia di Zariski di $\mathbb{A}^n$ è la topologia i cui insiemi chiusi sono le varietà affini in $\mathbb{A}^n$. La **topologia di Zariski di una varietà** $X \subseteq \mathbb{A}^n$ è la sua topologia come sottospazio. Un sottoinsieme chiuso di $X$ si dice sottovarietà chiusa di $X$, o sottovarietà.
:::

::: lean def:avar-topology
:::

Questa è una topologia. Gli insiemi $\emptyset = V(1)$ e $\mathbb{A}^n = V(0)$ sono chiusi. L'unione di due insiemi chiusi è chiusa, poiché $V(J) \cup V(J') = V(JJ')$ (A4, @prop:noeth-variety-operations). L'intersezione di qualsiasi famiglia è chiusa: un punto appartiene a ogni $V(J_i)$ esattamente quando è uno zero di tutti i polinomi di tutti i $J_i$. Poiché $X$ stessa è chiusa, i suoi sottoinsiemi chiusi sono le varietà contenute in $X$.

La chiusura di un insieme $E \subseteq \mathbb{A}^n$ si può scrivere esplicitamente. È
$$ \overline{E} = V(I(E)) . $$ {#eq:avar-closure}
Infatti $V(I(E))$ è chiuso e contiene $E$. Se un insieme chiuso $V(J)$ contiene $E$, allora ogni $f \in J$ si annulla su $E$, quindi $J \subseteq I(E)$ e $V(I(E)) \subseteq V(J)$.

::: example ex:avar-line-closed (La retta affine)
Sia $V(J) \subseteq \mathbb{A}^1$. L'ideale $J$ di $k[x]$ è generato da un polinomio $f$. Se $f = 0$, allora $V(J) = \mathbb{A}^1$. Altrimenti $V(J)$ è l'insieme delle radici di $f$, un insieme finito. Ogni insieme finito $\{a_1, \dots, a_r\}$ si realizza, prendendo $f = (x - a_1) \cdots (x - a_r)$. Quindi gli insiemi chiusi della retta sono gli insiemi finiti e la retta stessa, e la topologia di Zariski su $\mathbb{A}^1$ è la topologia cofinita.
:::

Nel piano ci sono curve oltre agli insiemi finiti, e nient'altro (@fig:avar-closed-sets).

::: proposition prop:avar-plane-closed (Insiemi chiusi del piano) {lean="none: Mathlib has no finiteness of V(f, g) for coprime f, g in k[x, y], which needs resultants or Bezout for plane curves"}
1. Siano $f, g \in k[x, y]$ senza fattore comune a parte le costanti. Allora $V(f, g)$ è un insieme finito.
2. Ogni insieme chiuso in $\mathbb{A}^2$ diverso da $\mathbb{A}^2$ è l'unione di un insieme finito e di un insieme $V(d)$ con $d \in k[x, y]$, $d \neq 0$.
:::

::: proof
Dimostriamo tutte e due le parti insieme. Sia $Z = V(f_1, \dots, f_m)$ con polinomi $f_i$ non tutti nulli (A4, @prop:noeth-varieties-stop). Sia $d$ un massimo comune divisore di essi in $k[x, y]$, un dominio a fattorizzazione unica, e sia $f_i = dg_i$. Tutti i $dg_i$ sono nulli in un punto esattamente quando $d$ è nullo oppure tutti i $g_i$ lo sono in quel punto. Quindi $Z = V(d) \cup V(g_1, \dots, g_m)$, e i $g_i$ non hanno fattore comune a parte le costanti. Basta mostrare che $V(g_1, \dots, g_m)$ è finito.

Lavoriamo in $K[y]$ con $K = k(x)$, un dominio a ideali principali. Supponi che i $g_i$ abbiano un fattore comune $h \in K[y]$ di grado almeno $1$ in $y$. Moltiplicando per un elemento di $K$, possiamo supporre che $h \in k[x][y]$ sia primitivo. Sia $g_i \neq 0$. Allora $g_i = (r/s)\,hh_i$ con $r, s \in k[x]$ coprimi e $h_i \in k[x][y]$ primitivo. Il prodotto $hh_i$ è primitivo per il lemma di Gauss (A4, @thm:pring-gauss-lemma), quindi $s\,g_i = r\,hh_i$ mostra che $s$ divide $r$. Quindi $s$ è una costante, e $h$ divide ogni $g_i$ in $k[x, y]$, una contraddizione. Quindi i $g_i$ generano l'ideale unità di $K[y]$, e $1 = \sum_i c_ig_i$ con $c_i \in K[y]$. Moltiplica per un denominatore comune $s(x) \neq 0$ dei coefficienti. Allora $s(x) = \sum_i b_ig_i$ con $b_i \in k[x, y]$. In uno zero comune $(a, b)$ dei $g_i$ ottieni $s(a) = 0$, quindi ci sono un numero finito di valori di $a$. Allo stesso modo, scambiando $x$ e $y$, ci sono un numero finito di valori di $b$. Quindi $V(g_1, \dots, g_m)$ è finito.
:::

::: figure fig:avar-closed-sets {fig=g7-avar-closed-sets width=0.95}
Tre insiemi, disegnati con punti reali. A sinistra: un insieme chiuso della retta è finito, oppure è la retta intera. Al centro: un insieme chiuso del piano, l'unione di una parabola, una retta e due punti. A destra: un disco di punti reali non è chiuso. La sua chiusura nella topologia di Zariski è il piano intero.
:::

Considera il disco della @fig:avar-closed-sets, e sia $f \in \mathbb{C}[x, y]$ che si annulla in ogni punto reale $(a, b)$ con $a^2 + b^2 < 1$. Per un $a$ reale fissato con $|a| < 1$ il polinomio $f(a, y)$ ha infinite radici, quindi è nullo. Ogni coefficiente di $f$, come polinomio in $y$, ha quindi infinite radici $a$, e $f = 0$. Per l'@eq:avar-closure la chiusura del disco è $\mathbb{A}^2$.

Gli insiemi chiusi sono quindi piccoli, e gli insiemi aperti sono grandi. Sulla retta due complementari di insiemi finiti si incontrano, poiché $k$ è infinito. Quindi la topologia di Zariski su $\mathbb{A}^1$ non è di Hausdorff, benché i punti siano chiusi.

## Varietà irriducibili

::: definition def:avar-irreducible (Varietà irriducibile)
Una varietà affine $X$ è una **varietà irriducibile** se è uno spazio topologico irriducibile: $X \neq \emptyset$ e $X$ non è l'unione di due sottoinsiemi chiusi diversi da $X$.
:::

::: lean def:avar-irreducible
:::

È la definizione di A7, @def:prsp-irreducible, per la topologia di Zariski. Una retta è irriducibile, e i due assi $V(xy) = V(x) \cup V(y)$ non lo sono.

::: proposition prop:avar-dense (Gli insiemi aperti sono densi) {lean="none: the Lean files state the Zariski topology, but Mathlib has no irreducibility of k^n in it as a set of points, nor the density of open sets in an irreducible variety in this form"}
1. $\mathbb{A}^n$ è irriducibile per ogni $n \geq 0$.
2. Sia $X$ una varietà irriducibile e $U \subseteq X$ aperto e non vuoto. Allora $U$ è denso in $X$, e $U$ è irriducibile. Due sottoinsiemi aperti non vuoti qualsiasi di $X$ si incontrano.
3. Siano $X$ e $U$ come nella parte 2. Un polinomio che si annulla su $U$ si annulla su $X$.
4. Una varietà irriducibile con più di un punto non è di Hausdorff.
:::

::: proof
1. Un polinomio $f \in k[x_1, \dots, x_n]$ con $f(a) = 0$ per ogni $a \in k^n$ è il polinomio $0$. Per $n = 1$ questo vale poiché $k$ è infinito, e il passo induttivo è il ragionamento fatto sopra per il disco. Supponi che $\mathbb{A}^n = Z_1 \cup Z_2$ con insiemi chiusi $Z_i \neq \mathbb{A}^n$. Scegli $f_i \neq 0$ in $I(Z_i)$. Allora $f_1f_2$ si annulla su tutto $\mathbb{A}^n$, quindi $f_1f_2 = 0$. Questo è impossibile in un dominio.
2. $X = \overline{U} \cup (X \setminus U)$ è unione di due insiemi chiusi, e $X \setminus U \neq X$. Quindi $\overline{U} = X$. Se $U'$ è un altro insieme aperto non vuoto con $U \cap U' = \emptyset$, allora $U \subseteq X \setminus U'$, un insieme chiuso più piccolo di $X$, e $U$ non è denso. Infine, sia $U = (U \cap Z_1) \cup (U \cap Z_2)$ con $Z_1, Z_2$ chiusi in $X$. Allora $U \subseteq Z_1 \cup Z_2$, quindi $X = \overline{U} \subseteq Z_1 \cup Z_2$. Quindi uno dei $Z_i$ è $X$, e $U \cap Z_i = U$.
3. Gli zeri del polinomio in $X$ formano un insieme chiuso che contiene $U$, quindi contengono $\overline{U} = X$.
4. Due punti distinti in uno spazio di Hausdorff hanno intorni aperti disgiunti, cosa che la parte 2 esclude.
:::

La parte 3 è un metodo di dimostrazione: dimostra un'identità polinomiale su un insieme aperto non vuoto, dove aiutano altre condizioni.

::: example ex:avar-cayley-hamilton (Cayley-Hamilton per densità)
Le matrici $n \times n$ su $k$ formano lo spazio affine $\mathbb{A}^{n^2}$, con gli elementi come coordinate. Sia $\chi_A$ il polinomio caratteristico di $A$. Gli elementi della matrice $\chi_A(A)$ sono polinomi negli elementi di $A$, e affermiamo che sono tutte nulle.

Siano $\lambda_1, \dots, \lambda_n$ gli autovalori di $A$, con le loro molteplicità. Il prodotto $\prod_{i < j}(\lambda_i - \lambda_j)^2$ è un polinomio simmetrico nei $\lambda_i$. Quindi è un polinomio nei coefficienti di $\chi_A$ (A5, @thm:splf-symmetric-fundamental), e quindi negli elementi di $A$. L'insieme $U$ dove non è nullo, l'insieme delle matrici con $n$ autovalori distinti, è aperto. Non è vuoto, poiché contiene una matrice diagonale con $n$ elementi diverse. Per $A \in U$ esiste una base di autovettori $v_i$ con autovalori $\lambda_i$, e $\chi_A(A)v_i = \chi_A(\lambda_i)v_i = 0$. Quindi $\chi_A(A) = 0$ su $U$, e per la parte 3 della @prop:avar-dense per ogni matrice $A$. Questo è il teorema di Cayley e Hamilton (A2, @thm:minp-cayley-hamilton).
:::

Una catena discendente di insiemi chiusi in $\mathbb{A}^n$ si arresta (A4, @prop:noeth-varieties-stop), quindi ogni varietà è uno spazio topologico noetheriano (A7, @def:prsp-noetherian-space).

::: check chk:avar-topology
1. Trova la chiusura in $\mathbb{A}^2$ su $\mathbb{C}$ dell'insieme dei punti $(0, 1/n)$ con $n = 1, 2, 3, \dots$.
2. Trova tutti i sottoinsiemi chiusi della parabola $X = V(y - x^2)$.
3. L'insieme dei punti $(a, b) \in \mathbb{A}^2$ con $ab \neq 0$ è aperto? È denso?
:::
