---
title: Curve proiettive piane lisce
source: content/G6-riemann-surfaces/01-riemann-surfaces/07-rsurf-projective-curves.md
source_hash: "b50d6786"
translator: agent
reviewed_by: ""
---

Una curva affine non è mai compatta, perché si estende all'infinito. Il piano proiettivo aggiunge una retta all'infinito a $\mathbb{C}^2$, e la chiusura di una curva in esso aggiunge un numero finito di punti. Questa sezione mostra che il risultato è compatto quando non ha punti singolari, e che le sue componenti sono superfici di Riemann compatte. Il Capitolo 2 mostra che è connessa. Troviamo così due delle superfici guida, e completiamo $y^2 = x^5 - 1$ con una seconda carta.

## Il piano proiettivo

Il piano proiettivo $\mathbb{P}^2$ è lo [[complex-projective-space|spazio proiettivo complesso]] $\mathbb{C}P^2$ di G5, lo spazio delle rette complesse per $0$ in $\mathbb{C}^3$. La retta per $(x, y, z) \neq 0$ si scrive $(x : y : z)$, dove $(x : y : z) = (\lambda x : \lambda y : \lambda z)$ per $\lambda \neq 0$. Queste sono le [[homogeneous-coordinates|coordinate omogenee]] del punto. È uno spazio compatto di Hausdorff con base numerabile, quoziente della sfera unitaria $S^5$. È coperto dai tre insiemi aperti $U_x$, $U_y$ e $U_z$ dove una coordinata non è $0$. Su $U_z$ l'applicazione $(x : y : z) \mapsto (x/z, y/z)$ è un omeomorfismo su $\mathbb{C}^2$, la parte affine, e la retta $z = 0$ è la retta all'infinito. Allo stesso modo $\mathbb{P}^1$ è lo spazio delle rette in $\mathbb{C}^2$. Il suo punto $(t : 1)$ è il numero $t$ dell'@ex:rsurf-sphere, e $(1 : 0)$ è $\infty$.

Un polinomio omogeneo $F(x, y, z)$ di grado $d$ soddisfa $F(\lambda x, \lambda y, \lambda z) = \lambda^d F(x, y, z)$. Quindi l'insieme degli zeri $C = \{ F = 0 \}$ in $\mathbb{P}^2$ è ben definito. Derivando questa identità rispetto a $\lambda$ in $\lambda = 1$ si ottiene l'identità di Eulero [@euler1755],
$$ x F_x + y F_y + z F_z = d \, F . $$ {#eq:rsurf-euler}

::: definition def:rsurf-projective-curve (Curva proiettiva liscia del piano)
Sia $F(x, y, z)$ un polinomio omogeneo di grado $d \ge 1$, e sia $C$ il suo insieme degli zeri in $\mathbb{P}^2$. L'insieme $C$ è una **curva proiettiva piana liscia** se $F_x$, $F_y$ e $F_z$ non hanno uno zero comune in $\mathbb{C}^3 \setminus \{ 0 \}$.
:::

::: lean def:rsurf-projective-curve
:::

Per l'@eq:rsurf-euler, uno zero comune delle tre derivate parziali è uno zero di $F$. Quindi la condizione dice che $C$ non ha punti singolari.

::: theorem thm:rsurf-projective-curve (Le componenti delle curve proiettive lisce sono superfici di Riemann compatte) {lean="none: Mathlib has no complex manifold structure on projective space or on a smooth curve in it"}
Sia $C$ una curva proiettiva piana liscia data da $F$ di grado $d$.

1. Nelle coordinate affine $(x, y)$ di $U_z$, l'insieme $C \cap U_z$ è l'insieme degli zeri di $f(x, y) = F(x, y, 1)$. È una curva affine piana liscia, oppure è vuoto se $f$ è costante. Lo stesso vale per $U_x$ e $U_y$.
2. Le carte di queste tre curve affine formano un atlante olomorfo su $C$, e $C$ è compatto. Con esso ogni componente connessa di $C$ è una superficie di Riemann compatta.
:::

::: proof
Parte 1. Vale $f_x(a, b) = F_x(a, b, 1)$ e $f_y(a, b) = F_y(a, b, 1)$. Se $(a, b)$ fosse uno zero comune di $f$, $f_x$ e $f_y$, allora l'@eq:rsurf-euler in $(a, b, 1)$ darebbe $F_z(a, b, 1) = d F(a, b, 1) - a F_x - b F_y = 0$. Quindi $(a : b : 1)$ sarebbe uno zero comune delle tre derivate parziali, il che è escluso. Quindi $f$ definisce una curva affine piana liscia, a meno che non sia costante.

Parte 2. Per il @thm:rsurf-affine-curve, ogni carta dell'atlante è la restrizione di uno dei sei rapporti $x/z$, $y/z$, $y/x$, $z/x$, $x/y$ e $z/y$ a un insieme aperto di $C$. Ogni rapporto $u/v$ è olomorfo su $C \cap \{ v \neq 0 \}$. Per esempio, in una carta di $C \cap U_z$ il rapporto $y/x$ è il quoziente delle funzioni olomorfe $y/z$ e $x/z$, quest'ultima diversa da $0$. Lo stesso vale nelle carte delle altre due parti affini. Quindi le applicazioni di transizione, ognuna delle quali esprime un rapporto in termini di un altro, sono olomorfe. L'insieme $C$ è chiuso in $\mathbb{P}^2$, poiché la sua controimmagine in $\mathbb{C}^3 \setminus \{ 0 \}$ è chiusa. È quindi compatto, di Hausdorff e ammette una base numerabile, e le sue componenti sono superfici di Riemann compatte.
:::

Una curva proiettiva piana liscia è in effetti connessa, quindi è una superficie di Riemann compatta. La dimostrazione richiede molto più di quanto abbiamo a disposizione. L'@exr:rsurf-irreducible mostra che $F$ è irriducibile, e il Capitolo 2 costruisce la superficie di un polinomio irriducibile e mostra che è connessa. Per le curve di Fermat l'@exr:rsurf-fermat dà una dimostrazione diretta.

## Le curve di Fermat e la quartica di Klein

La **curva di Fermat** di grado $d \ge 1$ è $x^d + y^d = z^d$, e la **quartica di Klein** è $x^3 y + y^3 z + z^3 x = 0$, che Klein studiò nel 1879 per il suo grande gruppo di simmetrie [@klein1879].

::: proposition prop:rsurf-fermat-klein-smooth (Le curve di Fermat e la quartica di Klein sono lisce)
Le curve di Fermat e la quartica di Klein sono curve proiettive piane lisce.
:::

::: proof
Per la curva di Fermat le derivate parziali sono $d x^{d-1}$, $d y^{d-1}$ e $-d z^{d-1}$, il cui unico zero comune è $0$. Per la quartica di Klein $F$ sono
$$ F_x = 3 x^2 y + z^3 , \qquad F_y = x^3 + 3 y^2 z , \qquad F_z = y^3 + 3 z^2 x . $$
Sia $(x, y, z)$ uno zero comune. Se $x = 0$, allora $F_x = z^3$ dà $z = 0$, e poi $F_z = y^3$ dà $y = 0$. Le equazioni sono invariate per la permutazione ciclica $x \mapsto y \mapsto z \mapsto x$, quindi anche $y = 0$ oppure $z = 0$ conduce a $0$ nello stesso modo. Se $xyz \neq 0$, allora $z^3 = -3 x^2 y$, $x^3 = -3 y^2 z$ e $y^3 = -3 z^2 x$. Moltiplicando ottieni $(xyz)^3 = -27 (xyz)^3$, quindi $28 (xyz)^3 = 0$: contraddizione.
:::

::: lean prop:rsurf-fermat-klein-smooth
:::

Sul campo $\mathbb{F}_p$ con $p$ elementi la stessa dimostrazione funziona quando $28 \neq 0$, cioè per $p \neq 2, 7$. Per $p = 7$ non funziona, e la quartica di Klein ha il punto singolare $(1 : 2 : 4)$ su $\mathbb{F}_7$: lì $F = 98$, $F_x = 70$, $F_y = 49$ e $F_z = 56$, tutti divisibili per $7$. Poiché $\mathbb{P}^2(\mathbb{F}_p)$ ha $p^2 + p + 1$ punti, un calcolatore trova questi punti per ricerca.

::: algorithm alg:rsurf-singular (Punti e punti singolari su un campo finito)
1. In ingresso: un polinomio omogeneo $F(x, y, z)$ a coefficienti interi e un primo $p$.
2. Elenca i punti di $\mathbb{P}^2(\mathbb{F}_p)$ una volta sola, come $(a : b : 1)$, $(a : 1 : 0)$ e $(1 : 0 : 0)$ con $a, b \in \mathbb{F}_p$.
3. Per ogni punto calcola $F$, $F_x$, $F_y$ e $F_z$ modulo $p$.
4. Tieni i punti con $F = 0$, e tra questi quelli in cui le tre derivate parziali si annullano.
5. Restituisci il numero di punti di $C$ su $\mathbb{F}_p$ e l'elenco dei punti singolari.
:::

::: lean alg:rsurf-singular
:::

Il pacchetto Go `continuation` esegue l'@alg:rsurf-singular. Per la quartica di Klein trova $3$, $4$, $6$ e $8$ punti su $\mathbb{F}_2$, $\mathbb{F}_3$, $\mathbb{F}_5$ e $\mathbb{F}_7$. Non trova punti singolari su $\mathbb{F}_2$, $\mathbb{F}_3$ e $\mathbb{F}_5$, e trova l'unico punto singolare $(1 : 2 : 4)$ su $\mathbb{F}_7$. La @fig:rsurf-fermat e la @fig:rsurf-klein mostrano i punti reali delle curve nella carta $z = 1$.

::: figure fig:rsurf-fermat {fig=g6-rsurf-fermat width=0.95}
I punti reali delle curve di Fermat nella carta $z = 1$. (a) La cubica $x^3 + y^3 = 1$, che si avvicina alla retta $x + y = 0$ a tutte e due le estremità, nella direzione del suo unico punto reale $(1 : -1 : 0)$ all'infinito. (b) La quartica $x^4 + y^4 = 1$, un ovale chiuso senza punti reali all'infinito.
:::

::: figure fig:rsurf-klein {fig=g6-rsurf-klein width=0.6}
I punti reali della quartica di Klein nella carta $z = 1$, la curva $x^3 y + y^3 + x = 0$. Ha due rami, uno dei quali passa per $(0, 0)$. I rami con $y \to 0$ tendono al suo punto $(1 : 0 : 0)$ all'infinito, e i rami con $|y| \to \infty$ tendono a $(0 : 1 : 0)$.
:::

## Completamento di y² = x⁵ − 1

La chiusura di $y^2 = x^5 - 1$ in $\mathbb{P}^2$ è $y^2 z^3 = x^5 - z^5$, con il punto $(0 : 1 : 0)$ all'infinito. Nella carta $y = 1$ vicino a quel punto l'equazione è $z^3 = x^5 - z^5$, le cui derivate parziali si annullano tutte in $(0, 0)$. Quindi la chiusura è singolare lì, e il Capitolo 8 misura quanto è singolare. Una seconda carta evita il problema. Poni
$$ u = \frac{1}{x} , \qquad v = \frac{y}{x^3} , \qquad v^2 = \frac{x^5 - 1}{x^6} = u - u^6 . $$ {#eq:rsurf-second-chart}
La curva $v^2 = u - u^6$ è di nuovo della forma della @prop:rsurf-hyperelliptic-chart, poiché $u - u^6$ ha le sei radici distinte $0$ e le radici quinte dell'unità. Incolla $y^2 = x^5 - 1$ privato dei punti con $x = 0$ a $v^2 = u - u^6$ privato dei punti con $u = 0$, mediante l'applicazione biolomorfa $(x, y) \mapsto (1/x, y/x^3)$. La sua inversa è $(u, v) \mapsto (1/u, v/u^3)$. Il risultato è $y^2 = x^5 - 1$ con il punto $(u, v) = (0, 0)$ aggiunto sopra $x = \infty$, e questo corrisponde allo scambio dei due valori di $y$ lungo un grande laccio nella Sezione 1.6. È compatta, come unione delle parti $|x| \le 1$ e $|u| \le 1$, che sono chiuse e limitate. È di Hausdorff per l'@exr:rsurf-infinity. Tutte e due le curve sono connesse per la @prop:rsurf-hyperelliptic-chart, e una superficie connessa resta connessa togliendo un numero finito di punti. I due pezzi si sovrappongono, quindi il risultato è connesso. Ha una base numerabile, come unione di due insiemi aperti che ne hanno una. Quindi è una superficie di Riemann compatta, che continuiamo a chiamare $y^2 = x^5 - 1$.

::: check chk:rsurf-projective-curves
1. Trova i punti all'infinito della curva di Fermat di grado $d$, e della quartica di Klein.
2. Dimostra che la conica $xy = z^2$ è liscia, e che $t \mapsto (t^2 : 1 : t)$, con $\infty \mapsto (1 : 0 : 0)$, è una biiezione da $\mathbb{P}^1$ su di essa.
3. Conta i punti della cubica di Fermat $x^3 + y^3 = z^3$ su $\mathbb{F}_2$.
:::
