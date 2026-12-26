---
title: Quante equazioni
source: content/A7-commutative-algebra/07-principal-ideal-theorem/01-kpit-opening.md
source_hash: "84fcffbc"
translator: agent
reviewed_by: ""
---

Nello spazio una sola equazione polinomiale $f(x, y, z) = 0$ definisce una superficie, e due equazioni di solito definiscono una curva. Di quante equazioni ha bisogno una curva assegnata? Per una retta ne servono due. In questo capitolo mostriamo che su un campo algebricamente chiuso una curva non è mai definita da meno di due equazioni, e che per alcune curve ne servono più di due per generare l'ideale. Su $\mathbb{R}$ non è così: la sola equazione $x^2 + y^2 = 0$ definisce una retta nello spazio. Il teorema riguarda i primi, e il primo $(x^2 + y^2)$ ha comunque altezza $1$.

## La cubica gobba

Sia $k$ un campo. La **cubica gobba** è la curva $C$ nello spazio proiettivo $\mathbb{P}^3$ formata dai punti
$$ (x : y : z : w) = (s^3 : s^2 t : s t^2 : t^3) . $$ {#eq:kpit-cubic}
I suoi punti soddisfano tre equazioni di secondo grado, i minori $2 \times 2$ di una matrice:
$$ \begin{pmatrix} x & y & z \\ y & z & w \end{pmatrix} , \qquad xz - y^2 = 0 , \quad xw - yz = 0 , \quad yw - z^2 = 0 . $$ {#eq:kpit-minors}
La @sec:kpit-examples dimostra che queste tre quadriche generano un ideale primo $\mathfrak{P}$. Quando $k$ è infinito, $\mathfrak{P}$ è l'ideale di tutti i polinomi che si annullano sul cono su $C$. Due di esse non bastano. Le superficie $xz = y^2$ e $yw = z^2$ si intersecano in $C$ insieme alla retta $L$ dove $y = z = 0$ (@fig:kpit-opening). Infatti, nella carta $w = 1$ la seconda equazione dà $y = z^2$, e allora la prima diventa $z(x - z^3) = 0$. Per $z \neq 0$ si ha il punto $(z^3 : z^2 : z : 1)$ di $C$, e per $z = 0$ è un punto di $L$. Per $w = 0$ la seconda equazione dà $z = 0$ e la prima dà $y = 0$. Si ha il punto $(1 : 0 : 0 : 0)$, che appartiene sia a $C$ sia a $L$.

## Due numeri

A un ideale sono associati due numeri. Il primo è il numero minimo di generatori. Il secondo è la sua altezza, l'altezza minima di un primo che lo contiene. Geometricamente l'altezza è la codimensione dell'insieme degli zeri. Per $\mathfrak{P}$ il cono su $C$ in $k^4$ è una superficie, quindi la codimensione è $4 - 2 = 2$. Però per $\mathfrak{P}$ servono tre generatori.

Il teorema dell'altezza di Krull confronta i due numeri. Un primo minimale sopra un ideale con $n$ generatori ha altezza al più $n$. Quindi su un campo algebricamente chiuso, $n$ equazioni non definiscono mai un insieme non vuoto di codimensione maggiore di $n$. La cubica gobba mostra che il viceversa non vale per l'ideale stesso. Un viceversa più debole vale: per il @thm:kpit-converse, $\mathfrak{P}$ è minimale sopra un ideale con due generatori. Su un campo algebricamente chiuso, due equazioni bastano comunque a definire $C$ come insieme, come dimostra la @sec:kpit-examples.

La @sec:kpit-avoidance dimostra il lemma di scansamento dei primi e definisce l'altezza di un ideale. La @sec:kpit-principal dimostra il teorema dell'ideale principale, e la @sec:kpit-height lo estende a $n$ generatori. La @sec:kpit-converse dimostra il viceversa per i primi, e la @sec:kpit-consequences deduce due conseguenze, un criterio per la fattorizzazione unica e $\dim A[x] = \dim A + 1$. La @sec:kpit-examples tratta la cubica gobba e l'anello di Nagata di dimensione infinita, e la @sec:kpit-fibres dà una limitazione per la dimensione di un anello tramite le fibre.

::: check chk:kpit-opening
1. Verifica che i punti dell'@eq:kpit-cubic soddisfano le tre equazioni dell'@eq:kpit-minors.
2. Dimostra che la retta $y = z = 0$ è contenuta nelle quadriche $xz = y^2$ e $yw = z^2$, e che interseca la quadrica $xw = yz$ in due punti.
:::
