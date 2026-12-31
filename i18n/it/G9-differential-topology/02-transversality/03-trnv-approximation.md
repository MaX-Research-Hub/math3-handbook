---
title: Le applicazioni continue diventano lisce
source: content/G9-differential-topology/02-transversality/03-trnv-approximation.md
source_hash: "666c13e4"
translator: agent
reviewed_by: ""
---

Una funzione continua sulla retta si può sostituire con una liscia vicina: basta fare delle medie. In una varietà curva $N$ non ci sono medie, poiché la somma di due punti di $N$ non significa nulla. La via d'uscita è mettere $N$ in uno spazio euclideo, fare lì le medie e riportare il risultato in $N$. La proiezione è una retrazione, e questa sezione la costruisce per prima.

## Funzioni piccole

La dimostrazione del @thm:pou-partition-exists funziona anche per una varietà $X$ con bordo: in una carta verso il semispazio, usa le restrizioni delle funzioni a gobba su $\mathbb{R}^m$. Quindi $X$ ammette partizioni dell'unità lisce, e funzioni di taglio per gli insiemi chiusi come nella @prop:pou-cutoff. Il lemma successivo trasforma stime locali in un'unica stima liscia.

::: lemma lem:trnv-small-function (Una stima da stime locali) {lean="none: Mathlib has the partitions of unity that the proof uses, and no statement in this form"}
Sia $(V_i)$ un ricoprimento aperto di $X$ e sia $c_i > 0$ un numero per ogni $i$. Esiste una funzione liscia $\eta \colon X \to (0, \infty)$ tale che ogni $x \in X$ ha un indice $i$ con $x \in V_i$ e $\eta(x) \leq c_i$.
:::

::: proof
Sia $(\psi_i)$ una partizione dell'unità liscia subordinata a $(V_i)$ e sia $\eta = \sum_i c_i \psi_i$. In ogni $x$ solo un numero finito di $\psi_i(x)$ è diverso da $0$, e $\eta(x)$ è una media dei rispettivi numeri $c_i$. Quindi $\eta(x)$ è al più il massimo di questi $c_i$, e $x \in V_i$ per quell'$i$.
:::

## Un intorno con retrazione

Per il @thm:msrd-whitney possiamo assumere che $N$ sia una sottovarietà di un certo $\mathbb{R}^K$ che è un insieme chiuso. In questo capitolo $|y - y'|$ è la distanza in $\mathbb{R}^K$. La @fig:trnv-retraction mostra l'intorno che vogliamo.

::: figure fig:trnv-retraction {fig=g9-trnv-retraction width=0.95}
La sottovarietà $N$ del piano con due componenti, l'asse $x$ e la curva $y = 2/x$ per $x > 0$, vicino all'origine e a destra. L'intorno ombreggiato $U$ è fatto di brevi segmenti normali. La retrazione $\rho$ manda ogni segmento nel suo punto di $N$, qui il punto $u$ in $\rho(u)$. Le due componenti si avvicinano all'infinito, quindi lì i segmenti devono diventare più corti.
:::

::: lemma lem:trnv-retraction (Una retrazione liscia) {lean="none: Mathlib has no tubular neighbourhoods"}
Sia $N \subseteq \mathbb{R}^K$ una sottovarietà regolare senza bordo. Esistono un aperto $U \subseteq \mathbb{R}^K$ con $N \subseteq U$ e un'applicazione liscia $\rho \colon U \to N$ con $\rho(y) = y$ per ogni $y \in N$, e $\rho$ è una submersione.
:::

::: proof
*Piano.* L'applicazione $E(y, v) = y + v$ sul fibrato normale $NN$ è un diffeomorfismo locale lungo la sezione nulla. Troviamo un raggio che varia con $y$ e che rende $E$ iniettiva. Allora $\rho$ è l'inversa di $E$, seguita dalla proiezione su $N$. Per $N$ compatto questo è il @thm:vbd-tubular.

Il fibrato normale $NN = \{ (y, v) : y \in N, \ v \perp T_yN \}$ è una varietà di dimensione $K$ (@prop:vbd-normal-subbundle). In $(y, \mathbf{0})$ il differenziale di $E$ è l'identità su $T_yN$ e sullo spazio normale, quindi è un isomorfismo. Per $y \in N$ e $c > 0$ sia $V_c(y)$ l'insieme delle coppie $(y', v') \in NN$ con $|y' - y| < c$ e $|v'| < c$. Per il @thm:tgt-inverse-function, $E$ manda $V_c(y)$ in modo diffeomorfo su un insieme aperto per $c$ abbastanza piccolo. Sia $R(y)$ l'estremo superiore di tutti questi $c \leq 1$. Allora $E$ è un diffeomorfismo anche su $V_{R(y)}(y)$, poiché quest'insieme è l'unione dei precedenti.

Se $|y - y'| < R(y)$, allora $V_c(y') \subseteq V_{R(y)}(y)$ per $c = R(y) - |y - y'|$. Quindi $R(y') \geq R(y) - |y - y'|$. Questo vale anche se $|y - y'| \geq R(y)$. Quindi $|R(y) - R(y')| \leq |y - y'|$, e $R$ è continua.

Sia $D = \{ (y, v) \in NN : |v| < R(y)/2 \}$, un aperto che contiene la sezione nulla. Mostriamo che $E$ è iniettiva su $D$. Sia $y + v = y' + v'$ con tutte e due le coppie in $D$, e sia $R(y') \leq R(y)$. Allora $|y - y'| = |v' - v| < R(y)$, quindi tutte e due le coppie stanno in $V_{R(y)}(y)$, dove $E$ è iniettiva. Quindi $(y, v) = (y', v')$. Quindi $E$ manda $D$ in modo diffeomorfo su un aperto $U \supseteq N$. Poni $\rho = \pi \circ (E|_D)^{-1}$ con $\pi(y, v) = y$. Questa applicazione è liscia, è una submersione poiché $\pi$ lo è, e $\rho(y) = \pi(y, \mathbf{0}) = y$.
:::

Se $N$ è compatta, un solo raggio vale per tutti i punti. In generale nessun raggio costante funziona, come mostra la @fig:trnv-retraction.

## Il teorema di approssimazione

::: lemma lem:trnv-euclidean (Approssimazione in uno spazio euclideo) {lean="none: Mathlib has it as Continuous.exists_contMDiff_approx_and_eqOn"}
Sia $A \subseteq X$ chiuso, sia $f \colon X \to \mathbb{R}^K$ continua e liscia su un aperto $O \supseteq A$. Sia $\delta \colon X \to (0, \infty)$ continua. Esiste un'applicazione liscia $g \colon X \to \mathbb{R}^K$ con $|g(x) - f(x)| < \delta(x)$ per ogni $x$, e $g = f$ su un intorno di $A$.
:::

::: proof
Scegli un aperto $O'$ con $A \subseteq O' \subseteq \overline{O'} \subseteq O$. Ogni punto $x_0 \in X \setminus \overline{O'}$ ha un intorno aperto $V_{x_0} \subseteq X \setminus \overline{O'}$ su cui $|f(x_0) - f(x)| < \delta(x)$, poiché tutti e due i membri sono continui in $x$. Gli insiemi $O$ e $V_{x_0}$ coprono $X$. Sia $\psi_O$ e $\psi_{x_0}$ una partizione dell'unità liscia subordinata e
$$ g = \psi_O \, f + \sum_{x_0} \psi_{x_0} \, f(x_0) . $$
Questa applicazione è liscia, poiché il supporto di $\psi_O$ è contenuto in $O$, dove $f$ è liscia. Su $O'$ tutte le $\psi_{x_0}$ valgono $0$, quindi lì $g = f$. In ogni $x$ si ha $|g(x) - f(x)| \leq \sum \psi_{x_0}(x) \, |f(x_0) - f(x)|$. Questa è minore di $\delta(x)$, poiché ogni termine con $\psi_{x_0}(x) \neq 0$ ha $x \in V_{x_0}$.
:::

Con la retrazione questo dà il **teorema di approssimazione di Whitney** per applicazioni in una varietà.

::: theorem thm:trnv-whitney-approximation (Teorema di approssimazione di Whitney) {lean="none: Mathlib has the theorem for maps into a vector space, which is the lemma above, and not for a manifold as the target"}
Sia $X$ una varietà con o senza bordo, sia $N \subseteq \mathbb{R}^K$ una sottovarietà senza bordo, chiusa come sottoinsieme, e sia $A \subseteq X$ un insieme chiuso, anche vuoto. Sia $f \colon X \to N$ continua, e liscia su un intorno di $A$, e sia $\delta \colon X \to (0, \infty)$ continua. Allora esistono un'applicazione liscia $g \colon X \to N$ e un'omotopia $H \colon X \times [0, 1] \to N$ da $f$ a $g$ tali che

1. $|H(x, t) - f(x)| < \delta(x)$ per ogni $x$ e $t$;
2. $H(x, t) = f(x)$ per ogni $t$ e ogni $x$ in un intorno di $A$, quindi lì anche $g = f$.
:::

::: proof
Sia $\rho \colon U \to N$ la retrazione del @lem:trnv-retraction. L'insieme
$$ O = \{ (x, u) \in X \times U : |\rho(u) - f(x)| < \delta(x) \} $$ {#eq:trnv-good-pairs}
è aperto in $X \times \mathbb{R}^K$ e contiene $(x, f(x))$ per ogni $x$. Quindi ogni $x_0$ ha un intorno aperto $V$ e un $c > 0$ tali che $(x, u) \in O$ ogni volta che $x \in V$ e $|u - f(x)| \leq c$. Per il @lem:trnv-small-function esiste una funzione liscia $\eta \colon X \to (0, \infty)$ tale che
$$ (x, u) \in O \qquad \text{ogni volta che } |u - f(x)| \leq \eta(x) . $$ {#eq:trnv-eta}
Per il @lem:trnv-euclidean esiste una funzione liscia $g_0 \colon X \to \mathbb{R}^K$ con $|g_0 - f| < \eta$ e $g_0 = f$ vicino ad $A$. Il punto $(1 - t) f(x) + t g_0(x)$ dista meno di $\eta(x)$ da $f(x)$, quindi possiamo definire
$$ H(x, t) = \rho\bigl( (1 - t) f(x) + t \, g_0(x) \bigr) , \qquad g = \rho \circ g_0 . $$ {#eq:trnv-straight-homotopy}
Questa $H$ è continua, $H(x, 0) = \rho(f(x)) = f(x)$, e $g$ è liscia. L'enunciato 1 è la definizione di $O$. Vicino ad $A$ si ha $g_0 = f$, quindi $H(x, t) = \rho(f(x)) = f(x)$.
:::

L'insieme $A$ è la parte di $X$ in cui non si vuole cambiare niente. Non basta che $f$ sia liscia come applicazione su $A$: la funzione $f(x) = |x|$ su $\mathbb{R}$ è costante su $A = \{0\}$, e nessuna $g$ liscia coincide con $f$ vicino a $0$.

Per le varietà con bordo, un'omotopia liscia di applicazioni $X \to N$ è un'applicazione liscia $H \colon X \times \mathbb{R} \to N$, come nella @def:pou-smooth-homotopy. Il prodotto $X \times [0, 1]$ ha angoli su $\partial X \times \{0, 1\}$, mentre $X \times \mathbb{R}$ non ne ha: è una varietà con bordo $\partial X \times \mathbb{R}$.

::: corollary cor:trnv-smooth-homotopy (Applicazioni lisce omotope hanno un'omotopia liscia) {lean="none: Mathlib has no smooth homotopies between maps of manifolds"}
Siano $f_0, f_1 \colon X \to N$ lisce e omotope. Esiste allora un'applicazione liscia $G \colon X \times \mathbb{R} \to N$ con $G(x, t) = f_0(x)$ per $t \leq 0$ e $G(x, t) = f_1(x)$ per $t \geq 1$. Se l'omotopia è costante in $t$ in ogni punto di un intorno di un insieme chiuso $A \subseteq X$, allora $G$ può essere scelta costante in $t$ vicino ad $A$.
:::

::: proof
Sia $H \colon X \times [0, 1] \to N$ un'omotopia da $f_0$ a $f_1$, e sia $h$ il gradino liscio del @lem:pou-step. L'applicazione $H'(x, t) = H(x, h(3t - 1))$ su $X \times \mathbb{R}$ è continua. Coincide con $f_0(x)$ per $t \leq 1/3$ e con $f_1(x)$ per $t \geq 2/3$. Quindi è liscia su un aperto che contiene l'insieme chiuso $X \times \bigl( (-\infty, 0] \cup [1, \infty) \bigr)$. Se $H$ è costante in $t$ su un aperto $V \supseteq A$, scegli un intorno chiuso $A'$ di $A$ con $A' \subseteq V$. Allora $H'(x, t) = f_0(x)$ su $V \times \mathbb{R}$, quindi $H'$ è liscia anche vicino ad $A' \times \mathbb{R}$. Applica il @thm:trnv-whitney-approximation alla varietà $X \times \mathbb{R}$, all'applicazione $H'$ e all'unione degli insiemi chiusi. La nuova applicazione è $G$. Coincide con $H'$ su $A' \times \mathbb{R}$, quindi lì è costante in $t$.
:::

Quindi le classi di omotopia liscia delle applicazioni lisce $X \to N$ coincidono con le classi di omotopia delle applicazioni continue. Questo e il @thm:trnv-homotopy qui sotto dimostrano quello che G4 ha enunciato nella @prop:pou-approximation.

## Un tubo attorno a una sottovarietà compatta

Una retrazione dà anche intorni dentro una varietà. Sia $Z$ una sottovarietà di $M \subseteq \mathbb{R}^K$. Il suo fibrato normale in $M$ è
$$ \nu_Z = \{ (z, v) : z \in Z, \ v \in T_zM, \ v \perp T_zZ \} . $$ {#eq:trnv-normal}
Questo è un fibrato vettoriale su $Z$ di rango pari alla codimensione di $Z$ in $M$, ed è isomorfo al quoziente di $TM|_Z$ per $TZ$. Per $c > 0$ sia $D_c\nu_Z$ l'insieme delle coppie con $|v| < c$.

::: lemma lem:trnv-injective-near (Iniettiva vicino a un insieme compatto) {lean="none: a combination of compactness facts of Mathlib, not a single statement"}
Sia $E \colon P \to M$ un'applicazione continua tra varietà che è iniettiva su un insieme compatto $C \subseteq P$. Se ogni punto di $C$ ha un intorno su cui $E$ è iniettiva, allora $E$ è iniettiva su un intorno di $C$.
:::

::: proof
Siano $C_1 \supseteq C_2 \supseteq \dots$ intorni compatti di $C$ la cui intersezione è $C$. Se l'affermazione fosse falsa, per ogni $j$ esisterebbero $p_j \neq q_j$ in $C_j$ con $E(p_j) = E(q_j)$. Estraendo una sottosuccessione, $p_j \to p$ e $q_j \to q$, e tutti e due i limiti stanno in $C$. Per continuità $E(p) = E(q)$, quindi $p = q$. Per $j$ abbastanza grande i punti $p_j$ e $q_j$ stanno nell'intorno di $p$ su cui $E$ è iniettiva, una contraddizione.
:::

::: lemma lem:trnv-compact-tube (Il tubo di una sottovarietà compatta) {lean="none: Mathlib has no tubular neighbourhoods"}
Sia $Z$ una sottovarietà compatta di $M$, tutte e due senza bordo. Per $c > 0$ abbastanza piccolo esiste un diffeomorfismo $e$ da $D_c\nu_Z$ su un intorno aperto di $Z$ in $M$ con $e(z, \mathbf{0}) = z$ per ogni $z \in Z$. Per $v \in \nu_Z$ sopra $z$, la derivata di $t \mapsto e(z, tv)$ in $t = 0$ è $v$.
:::

::: proof
Sia $M \subseteq \mathbb{R}^K$ chiuso come sottoinsieme, con la retrazione $\rho \colon U \to M$ del @lem:trnv-retraction. Poiché $Z$ è compatta, $z + v \in U$ per ogni $(z, v) \in \nu_Z$ con $|v|$ piccolo. Poni $e(z, v) = \rho(z + v)$. Poiché $\rho$ è l'identità su $M$, l'applicazione $d\rho_z$ è l'identità su $T_zM$. Quindi $de$ in $(z, \mathbf{0})$ è l'identità su $T_zZ$ e sui vettori normali. Generano $T_zM$, e le dimensioni coincidono, quindi lì $de$ è un isomorfismo. Per il teorema della funzione inversa $e$ è un diffeomorfismo locale in ogni punto della sezione nulla, che è compatta, e lì $e$ è iniettiva. Per il @lem:trnv-injective-near $e$ è iniettiva su un intorno della sezione nulla, e su un intorno più piccolo è anche un diffeomorfismo locale. Per compattezza, questo intorno contiene $D_c\nu_Z$ per un certo $c > 0$. Un diffeomorfismo locale iniettivo è un diffeomorfismo su un insieme aperto.
:::

Il Capitolo 5 dimostra questo per ogni sottovarietà che è un insieme chiuso, e dimostra che il tubo è unico a meno di isotopia.

::: check chk:trnv-approximation
1. Per $N = S^{n-1} \subset \mathbb{R}^n$, quali sono i segmenti normali, il più grande $U$ possibile e l'applicazione $\rho$?
2. Dove la dimostrazione del @cor:trnv-smooth-homotopy usa il gradino $h$?
3. L'applicazione $E \colon \mathbb{R} \to S^1$, $E(t) = (\cos t, \sin t)$, è iniettiva vicino a ogni punto. Su quali intervalli compatti $C$ si applica il @lem:trnv-injective-near?
:::
