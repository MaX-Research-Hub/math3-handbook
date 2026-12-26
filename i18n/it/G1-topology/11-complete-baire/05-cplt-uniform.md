---
title: Spazi uniformi
source: content/G1-topology/11-complete-baire/05-cplt-uniform.md
source_hash: "57330efe"
translator: agent
reviewed_by: ""
---

Una topologia dice quando i punti sono vicini a un punto. Non dice quando due coppie di punti sono vicine allo stesso modo, e le successioni di Cauchy, la continuità uniforme e la completezza hanno bisogno di questo. Una metrica lo dice con gli insiemi $\{ (x, y) : d(x, y) < \varepsilon \}$. Uno spazio uniforme conserva questi insiemi e lascia perdere i numeri.

Per relazioni $U, V \subseteq X \times X$, scrivi $U^{-1} = \{ (y, x) : (x, y) \in U \}$, $V \circ V = \{ (x, z) : (x, y), (y, z) \in V \text{ per qualche } y \}$, e $\Delta_X = \{ (x, x) : x \in X \}$ per la diagonale.

::: definition def:cplt-uniform-space (Spazio uniforme)
Una **struttura uniforme** su un insieme $X$ è un [[set-filter|filtro]] $\mathcal{U}$ su $X \times X$ con queste proprietà.

1. Ogni $U \in \mathcal{U}$ contiene $\Delta_X$.
2. Se $U \in \mathcal{U}$, allora $U^{-1} \in \mathcal{U}$.
3. Per ogni $U \in \mathcal{U}$ esiste un $V \in \mathcal{U}$ con $V \circ V \subseteq U$.

Un insieme $X$ con una struttura uniforme è uno **spazio uniforme**.
:::

::: lean def:cplt-uniform-space
:::

::: definition def:cplt-entourage (Intorno uniforme)
Gli elementi di una struttura uniforme $\mathcal{U}$ sono i suoi **intorni uniformi**. Per un intorno uniforme $U$ e $x \in X$, poni $U[x] = \{ y : (x, y) \in U \}$.
:::

::: lean def:cplt-entourage
:::

Leggi $(x, y) \in U$ come «$x$ e $y$ sono $U$-vicini». La condizione 3 è la disuguaglianza triangolare: due passi di ampiezza $V$ fanno al più un passo di ampiezza $U$ (@fig:cplt-entourage). Uno spazio uniforme ha una topologia: un insieme $N$ è un intorno di $x$ quando $U[x] \subseteq N$ per qualche intorno uniforme $U$. L'@exr:cplt-uniform-topology verifica gli assiomi. Una funzione $f \colon X \to Y$ tra spazi uniformi è *uniformemente continua* quando per ogni intorno uniforme $V$ di $Y$ l'insieme $\{ (x, x') : (f(x), f(x')) \in V \}$ è un intorno uniforme di $X$.

::: figure fig:cplt-entourage {fig=g1-cplt-entourage width=0.85}
Intorni uniformi di $\mathbb{R}$ disegnati nel quadrato $X \times X$. (a) La striscia $U_\varepsilon$ delle coppie a distanza minore di $\varepsilon$ attorno alla diagonale $\Delta_X$; la sezione verticale per $x$ è $U_\varepsilon[x] = (x - \varepsilon, x + \varepsilon)$. (b) Un intorno uniforme $V$ con $V \circ V \subseteq U$: la striscia di metà larghezza.
:::

::: proposition prop:cplt-metric-uniform (La struttura uniforme di una metrica)
Sia $(X, d)$ uno spazio metrico e sia $U_\varepsilon = \{ (x, y) : d(x, y) < \varepsilon \}$. Gli insiemi che contengono qualche $U_\varepsilon$ con $\varepsilon > 0$ formano una struttura uniforme. La sua topologia è quella metrica, e le sue funzioni uniformemente continue tra spazi metrici sono quelle della Sezione 3.
:::

::: proof
Gli insiemi $U_\varepsilon$ formano una base di filtro, poiché $U_\varepsilon \cap U_\delta = U_{\min(\varepsilon, \delta)}$. Ognuno contiene $\Delta_X$, è simmetrico, e $U_{\varepsilon/2} \circ U_{\varepsilon/2} \subseteq U_\varepsilon$ per la disuguaglianza triangolare. L'insieme $U_\varepsilon[x]$ è la palla $B(x, \varepsilon)$, quindi gli intorni sono quelli della metrica. La condizione su $f$ dice: per ogni $\varepsilon > 0$ esiste un $\delta > 0$ tale che $d(f(x), f(x')) < \varepsilon$ quando $d(x, x') < \delta$. Questa è la [[uniformly-continuous-map|continuità uniforme]].
:::

::: lean prop:cplt-metric-uniform
:::

Metriche con la stessa topologia possono dare strutture uniformi diverse. Su $(0, 1)$ la funzione $h$ è uniformemente continua con la metrica $\rho$ della Sezione 1, e non lo è con la metrica usuale. Quindi la struttura uniforme contiene più della topologia e meno della metrica.

::: proposition prop:cplt-group-uniform (La struttura uniforme di un gruppo topologico)
Sia $G$ un [[topological-group|gruppo topologico]] con elemento neutro $e$. Per un intorno $V$ di $e$, poni $U_V = \{ (x, y) : x^{-1} y \in V \}$. Gli insiemi che contengono qualche $U_V$ formano una struttura uniforme su $G$, e la sua topologia è quella di $G$.
:::

::: proof
Gli insiemi $U_V$ formano una base di filtro, poiché $U_V \cap U_W = U_{V \cap W}$. Ognuno contiene $\Delta_G$, poiché $e \in V$. Vale $U_V^{-1} = U_{V^{-1}}$, poiché $y^{-1} x = (x^{-1} y)^{-1}$, e $V^{-1}$ è un intorno di $e$ perché l'inversione è continua. La moltiplicazione è continua in $(e, e)$, quindi esiste un intorno $W$ di $e$ con $W W \subseteq V$. Se $x^{-1} y \in W$ e $y^{-1} z \in W$, allora $x^{-1} z = (x^{-1} y)(y^{-1} z) \in V$, quindi $U_W \circ U_W \subseteq U_V$. Infine $U_V[x] = xV$, e la traslazione a sinistra di $x$ è un omeomorfismo, quindi gli insiemi $x V$ sono gli intorni di $x$.
:::

## Filtri di Cauchy e completezza

Una successione $(x_n)$ in uno spazio metrico è una successione di Cauchy quando per ogni $\varepsilon$ una coda $\{ x_n : n \ge N \}$ ha tutte le sue coppie in $U_\varepsilon$. Un filtro sostituisce le code.

::: definition def:cplt-cauchy-filter (Filtro di Cauchy)
Un filtro $\mathcal{F}$ su uno spazio uniforme $X$ è un **filtro di Cauchy** quando per ogni intorno uniforme $U$ esiste un $A \in \mathcal{F}$ con $A \times A \subseteq U$. Lo spazio $X$ è **completo** quando ogni filtro di Cauchy converge.
:::

::: lean def:cplt-cauchy-filter
:::

Un filtro convergente è un filtro di Cauchy. Sia $\mathcal{F} \to x$ (@def:fil-filter-limit) e sia $U$ un intorno uniforme. Prendi un intorno uniforme simmetrico $V$ con $V \circ V \subseteq U$, per esempio $W \cap W^{-1}$ per un $W$ con $W \circ W \subseteq U$. Allora $A = V[x]$ è un intorno di $x$, quindi $A \in \mathcal{F}$, e due punti di $A$ sono $V \circ V$-vicini.

::: proposition prop:cplt-metric-complete (Due significati di «completo»)
Uno spazio metrico è completo come spazio uniforme se e solo se ogni successione di Cauchy converge.
:::

::: proof
Supponi che lo spazio sia completo come spazio uniforme e sia $(x_n)$ una successione di Cauchy. Le code della successione formano una base di filtro, e il suo filtro è un filtro di Cauchy. Converge a un certo $x$, quindi ogni palla di centro $x$ contiene una coda, e $x_n \to x$. Viceversa, supponi che ogni successione di Cauchy converga e sia $\mathcal{F}$ un filtro di Cauchy. Scegli $A_n \in \mathcal{F}$ con $A_n \times A_n \subseteq U_{1/n}$, e $x_n \in A_1 \cap \dots \cap A_n$. Per $m \ge n$ i punti $x_m$ e $x_n$ appartengono ad $A_n$, quindi $d(x_m, x_n) < 1/n$, e $x_n \to x$ per un certo $x$. Ogni punto di $A_n$ dista da $x_n$ al massimo $1/n$, quindi $A_n \subseteq B(x, 1/n + d(x_n, x))$, e questa palla appartiene a $\mathcal{F}$. Il suo raggio tende a $0$, quindi ogni palla di centro $x$ appartiene a $\mathcal{F}$, e $\mathcal{F} \to x$.
:::

::: lean prop:cplt-metric-complete
:::

Quindi un gruppo topologico ha i suoi filtri di Cauchy e la sua completezza, senza metrica. Il gruppo $\mathbb{Q}$ con l'addizione non è completo, e il suo completamento è $\mathbb{R}$. La topologia di uno spazio uniforme ha la proprietà di separazione della @def:ury-completely-regular, ed è una topologia $T_1$ esattamente quando gli intorni uniformi hanno intersezione $\Delta_X$. Viceversa, per ogni spazio completamente regolare c'è una struttura uniforme che dà la sua topologia [@engelking1989]. La @fig:cplt-classes mostra i tre tipi di struttura.

::: figure fig:cplt-classes {fig=g1-cplt-classes width=0.8}
Dalle metriche alle topologie. Una metrica dà una struttura uniforme, e una struttura uniforme con topologia $T_1$ dà una topologia completamente regolare. Ogni freccia dimentica qualcosa: due metriche su $(0, 1)$ con la stessa topologia possono dare strutture uniformi diverse. Ogni topologia completamente regolare viene da una struttura uniforme, ma solo una topologia metrizzabile viene da una metrica. Il gruppo $\{ 0, 1 \}^{\mathbb{R}}$ ha una struttura uniforme e nessuna metrica compatibile.
:::

::: check chk:cplt-uniform
1. Dimostra che $\{ (x, y) \in \mathbb{R}^2 : |x - y| < 1 + |x| \}$ è un intorno uniforme della struttura uniforme metrica di $\mathbb{R}$.
2. Nel gruppo $(\mathbb{R}, +)$, qual è l'intorno uniforme $U_V$ per $V = (-1, 1)$?
3. Su un insieme $X$, la famiglia di tutti gli insiemi che contengono $\Delta_X$ è una struttura uniforme? Qual è la sua topologia?
:::
