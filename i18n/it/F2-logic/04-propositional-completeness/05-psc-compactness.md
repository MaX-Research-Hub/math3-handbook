---
title: Compattezza
source: content/F2-logic/04-propositional-completeness/05-psc-compactness.md
source_hash: "f5450dc4"
translator: agent
reviewed_by: ""
---

Il Capitolo 1 si chiedeva se un insieme infinito di formule possa essere insoddisfacibile mentre tutti i suoi sottoinsiemi finiti sono soddisfacibili (@sec:plf-consequence). La risposta è no, e segue dai due teoremi di questo capitolo e da una proprietà delle derivazioni: una derivazione è finita, quindi usa un numero finito di ipotesi.

## Il teorema di compattezza

::: definition def:psc-finitely-satisfiable (Finitamente soddisfacibile)
Un insieme $\Gamma$ di formule è **finitamente soddisfacibile** se ogni sottoinsieme finito di $\Gamma$ è soddisfacibile.
:::

::: lean def:psc-finitely-satisfiable
:::

Un insieme soddisfacibile è finitamente soddisfacibile, poiché un'assegnazione che soddisfa $\Gamma$ soddisfa ogni sottoinsieme di $\Gamma$. Il viceversa è il contenuto del teorema.

::: theorem thm:psc-compactness (Compattezza)
1. Un insieme di formule è soddisfacibile se e solo se è finitamente soddisfacibile.
2. Per ogni insieme $\Gamma$ di formule e ogni formula $\varphi$: $\Gamma \models \varphi$ se e solo se $\Gamma_0 \models \varphi$ per qualche sottoinsieme finito $\Gamma_0$ di $\Gamma$.
:::

::: proof
1. Supponiamo che $\Gamma$ è finitamente soddisfacibile. Ogni sottoinsieme finito di $\Gamma$ è soddisfacibile, quindi è coerente per il @cor:psc-satisfiable-consistent. Per il punto 4 della @prop:psc-consistent-iff, $\Gamma$ è coerente e per il @thm:psc-completeness è soddisfacibile.
2. Se $\Gamma_0 \models \varphi$ per un $\Gamma_0 \subseteq \Gamma$ finito, allora $\Gamma \models \varphi$, poiché ogni $v$ che soddisfa $\Gamma$ soddisfa $\Gamma_0$. Viceversa, supponiamo che $\Gamma \models \varphi$. Per completezza $\Gamma \vdash \varphi$, per la @prop:pnd-finite-assumptions $\Gamma_0 \vdash \varphi$ per un $\Gamma_0 \subseteq \Gamma$ finito, e per correttezza $\Gamma_0 \models \varphi$.
:::

::: lean thm:psc-compactness
:::

Il **teorema di compattezza** è un enunciato sulla verità. Non menziona derivazioni, ma la nostra dimostrazione le attraversa, ed è proprio la finitezza di una derivazione a far funzionare il tutto. La @sec:psc-konig fornisce una seconda dimostrazione che non usa derivazioni. Il punto 2 dice che una conseguenza di un insieme infinito ha sempre un motivo finito. Il punto 1 dice lo stesso per l'insoddisfacibilità: un insieme insoddisfacibile ha un sottoinsieme finito insoddisfacibile.

::: example ex:psc-chain (Una ragione finita)
Sia $\Gamma = \{p_0\} \cup \{p_n \to p_{n + 1} : n \in \mathbb{N}\}$. Allora $\Gamma \models p_5$, e il sottoinsieme finito $\{p_0, p_0 \to p_1, \dots, p_4 \to p_5\}$ dà già $p_5$. Aggiungi le formule $\neg p_n \vee \neg p_{n + 1}$ per ogni $n$. Il nuovo insieme è insoddisfacibile, e il sottoinsieme finito $\{p_0, p_0 \to p_1, \neg p_0 \vee \neg p_1\}$ è insoddisfacibile.
:::

Il teorema porta il nome di una proprietà degli spazi. Dai all'insieme di tutte le assegnazioni, cioè le funzioni dalle variabili a $\{0, 1\}$, una topologia: gli insiemi aperti sono le unioni degli insiemi di assegnazioni che soddisfano una formula. Con questa topologia, il punto 1 dice che lo spazio è compatto nel senso di N3. Il Capitolo 8 dimostra il teorema di compattezza per la logica del primo ordine, dove ha forti conseguenze sulla dimensione dei modelli.

## Usare la compattezza

La compattezza ci permette di passare da oggetti finiti a oggetti infiniti. Il metodo ha tre passi.

1. Scrivi il problema infinito come un insieme $\Gamma$ di formule, con una variabile per ogni domanda elementare con risposta sì o no sull'oggetto.
2. Dimostra che ogni sottoinsieme finito di $\Gamma$ è soddisfacibile. Un sottoinsieme finito menziona un numero finito di variabili, quindi descrive una parte finita del problema, che risolvi con il caso finito.
3. La compattezza fornisce un'assegnazione che soddisfa $\Gamma$, e da essa ricavi la soluzione infinita.

Le variabili del Capitolo 1 sono $p_0, p_1, \dots$. Un problema ha spesso variabili con due o più indici, come $p_{i, c}$ per un paese $i$ e un colore $c$. Una biiezione dall'insieme delle coppie di indici a $\mathbb{N}$, come in F1, Capitolo 10, le rinomina in $p_0, p_1, \dots$, così usiamo liberamente gli indici doppi.

::: example ex:psc-order (Estendere un ordine)
Sia $\leq$ un [[partial-order|ordine parziale]] (@def:partial-order) su un insieme numerabile $X$. Mostriamo che qualche [[total-order|ordine totale]] su $X$ lo contiene. Prendi una variabile $p_{x, y}$ per ogni coppia di elementi di $X$, con il significato «$x$ viene prima di $y$ o è uguale a $y$». Supponiamo che $\Gamma$ contenga, per ogni $x$, $y$, $z$ in $X$:
$$ p_{x, x}, \qquad p_{x, y} \wedge p_{y, x} \to \bot \ (x \neq y), \qquad p_{x, y} \wedge p_{y, z} \to p_{x, z}, \qquad p_{x, y} \vee p_{y, x}, $$
e $p_{x, y}$ per ogni coppia con $x \leq y$. Un'assegnazione che soddisfa $\Gamma$ definisce un ordine totale che contiene $\leq$. Un sottoinsieme finito di $\Gamma$ menziona un insieme finito $Y \subseteq X$. L'ordine $\leq$ ristretto a $Y$ si estende a un ordine totale su $Y$, mettendo per primo un elemento minimale di $Y$ e procedendo per induzione. Questo ordine totale su $Y$ soddisfa il sottoinsieme. Per compattezza $\Gamma$ è soddisfacibile. L'@exr:psc-order-extension chiede i dettagli.
:::

::: check chk:psc-compactness
1. L'insieme $\{p_0 \vee p_1, \neg p_0\} \cup \{p_n \to \neg p_{n + 1} : n \geq 1\}$ è soddisfacibile? È finitamente soddisfacibile?
2. Sia $\Gamma$ insoddisfacibile. Deve contenere una formula insoddisfacibile?
3. Dove la dimostrazione del @thm:psc-compactness ha usato che una derivazione è finita?
:::
