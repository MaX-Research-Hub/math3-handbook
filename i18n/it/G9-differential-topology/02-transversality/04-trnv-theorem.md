---
title: Il teorema di trasversalità
source: content/G9-differential-topology/02-transversality/04-trnv-theorem.md
source_hash: "c785d9f8"
translator: agent
reviewed_by: ""
---

Per un'applicazione $f \colon M \to \mathbb{R}^K$ le traslate $f + \mathbf{s}$ formano una famiglia trasversale. In una varietà $N$ si trasla in $\mathbb{R}^K$ e si riporta il risultato in $N$. Il **teorema di omotopia per la trasversalità** sposta $f$ ovunque. Il **teorema di prolungamento per la trasversalità** lascia $f$ dov'è già buona.

## La famiglia

Sia $N \subseteq \mathbb{R}^K$ chiuso come sottoinsieme, con la retrazione $\rho \colon U \to N$ del @lem:trnv-retraction. Sia $f \colon X \to N$ liscia e sia $\delta \colon X \to (0, \infty)$ continua. Prendi la funzione liscia $\eta > 0$ dell'@eq:trnv-eta: se $|u - f(x)| \leq \eta(x)$, allora $u \in U$ e $|\rho(u) - f(x)| < \delta(x)$. Sia $B$ la palla unitaria aperta di $\mathbb{R}^K$ e
$$ F \colon X \times B \to N , \qquad F(x, \mathbf{s}) = \rho\bigl( f(x) + \eta(x) \mathbf{s} \bigr) . $$ {#eq:trnv-family}
Allora $F(x, \mathbf{0}) = f(x)$. Per $x$ fissato l'applicazione $\mathbf{s} \mapsto F(x, \mathbf{s})$ è una submersione, poiché è una similarità seguita da $\rho$. Quindi $F$ e $\partial F$ sono submersioni e sono trasversali a ogni sottovarietà di $N$.

::: theorem thm:trnv-homotopy (Teorema di omotopia per la trasversalità) {lean="none: Mathlib has no transversality of maps to a submanifold"}
Sia $f \colon X \to N$ liscia e siano $Z_1, Z_2, \dots$ un numero finito o numerabile di sottovarietà di $N$. Sia $\delta \colon X \to (0, \infty)$ continua. Esiste un'applicazione liscia $g \colon X \to N$, omotopa a $f$ con un'omotopia liscia $H$ con $|H(x, t) - f(x)| < \delta(x)$, tale che $g$ e $\partial g$ siano trasversali a ogni $Z_i$.
:::

::: proof
Per il @thm:trnv-parametric le applicazioni $F(\cdot, \mathbf{s})$ e $\partial F(\cdot, \mathbf{s})$ sono trasversali a ogni $Z_i$ per quasi ogni $\mathbf{s} \in B$. Scegli un $\mathbf{s}$ così e poni $g = F(\cdot, \mathbf{s})$ e $H(x, t) = F(x, h(t) \mathbf{s})$ con il gradino $h$ del @lem:pou-step.
:::

Un'applicazione continua $f$ prima diventa liscia per il @thm:trnv-whitney-approximation. Le sottovarietà $Z_i$ non devono essere chiuse e possono incontrarsi tra loro.

## Conservare ciò che è buono

In molte dimostrazioni un'applicazione è già buona su un insieme chiuso $C$, spesso il bordo, e lì non si deve cambiare. Prima bisogna sapere che è buona in un intorno di $C$.

::: lemma lem:trnv-open-points (I punti buoni formano un insieme aperto) {lean="none: Mathlib has no transversality of maps to a submanifold"}
Sia $Z \subseteq N$ una sottovarietà che è un sottoinsieme chiuso e sia $f \colon X \to N$ liscia. L'insieme dei punti di $X$ nei quali $f$ è trasversale a $Z$ è aperto in $X$. L'insieme dei punti di $\partial X$ nei quali $\partial f$ è trasversale a $Z$ è aperto in $\partial X$.
:::

::: proof
Sia $f$ trasversale a $Z$ in $x$. Se $f(x) \notin Z$, allora $f$ evita $Z$ in un intorno di $x$, poiché $Z$ è chiuso. Se $f(x) \in Z$, prendi una submersione $\Phi \colon V \to \mathbb{R}^k$ con $Z \cap V = \Phi^{-1}(\mathbf{0})$ come nella dimostrazione del @thm:trnv-preimage-boundary. Lì $f$ è trasversale a $Z$ in un punto $x'$ di $f^{-1}(Z \cap V)$ esattamente quando $d(\Phi \circ f)_{x'}$ ha rango $k$. Un'applicazione lineare suriettiva resta suriettiva dopo una piccola perturbazione, quindi questo vale per ogni $x'$ vicino a $x$. L'enunciato per $\partial f$ è lo stesso enunciato per la varietà $\partial X$.
:::

::: theorem thm:trnv-extension (Teorema di prolungamento per la trasversalità) {lean="none: Mathlib has no transversality of maps to a submanifold"}
Sia $Z \subseteq N$ una sottovarietà che è un insieme chiuso, sia $C \subseteq X$ chiuso e sia $f \colon X \to N$ liscia. Supponi che $f$ sia trasversale a $Z$ nei punti di $C$, e $\partial f$ nei punti di $C \cap \partial X$. Sia $\delta \colon X \to (0, \infty)$ continua. Esistono una funzione liscia $g \colon X \to N$ e un'omotopia liscia $H$ da $f$ a $g$ con $|H(x, t) - f(x)| < \delta(x)$, tali che

1. $g \pitchfork Z$ e $\partial g \pitchfork Z$;
2. $H(x, t) = f(x)$ per ogni $t$ e per ogni $x$ in un intorno di $C$, quindi lì $g = f$.
:::

La @fig:trnv-extension mostra il metodo su un intervallo: la spinta è annullata vicino a $C$.

::: figure fig:trnv-extension {fig=g9-trnv-extension width=1.0}
Una funzione $f$ su un intervallo $X$ con $Z = \{0\}$. (a) Su $C$ il grafico attraversa il livello $0$ con un angolo. Fuori da $C$ tocca il livello in un punto. (b) Il fattore $\gamma$ vale $0$ vicino a $C$ e $1$ a distanza da $C$. (c) La funzione $g = f + s\gamma^2$ coincide con $f$ vicino a $C$ ed è trasversale a $Z$ ovunque. La curva tratteggiata è il grafico di $f$.
:::

::: proof
Per il @lem:trnv-open-points l'insieme $T$ dei punti nei quali $f$ è trasversale a $Z$ è aperto. L'insieme $L$ dei punti di $\partial X$ nei quali $\partial f$ non è trasversale è chiuso in $\partial X$, quindi è chiuso in $X$. Perciò $O = T \setminus L$ è aperto e $C \subseteq O$. Scegli una funzione liscia $\gamma \colon X \to [0, 1]$ che vale $0$ su un intorno di $C$ e $1$ sull'insieme chiuso $X \setminus O$. Con $F$ dell'@eq:trnv-family poni
$$ G(x, \mathbf{s}) = F(x, \gamma(x)^2 \mathbf{s}) . $$ {#eq:trnv-family-fixed}
Mostriamo che $G$ e $\partial G$ sono trasversali a $Z$ su $X \times B$. Se $\gamma(x) \neq 0$, allora $\mathbf{s} \mapsto G(x, \mathbf{s})$ è una submersione, quindi $G$ e $\partial G$ sono trasversali in $(x, \mathbf{s})$ a ogni sottovarietà. Se $\gamma(x) = 0$, allora la derivata di $\gamma^2$ in $x$ è $0$, quindi $dG$ in $(x, \mathbf{s})$ manda $(v, \mathbf{w})$ in $df_x(v)$. Un tale $x$ sta in $O$. Quindi $f$ è trasversale a $Z$ in $x$, e lo è anche $\partial f$ se $x \in \partial X$. Perciò $G$, e $\partial G$ nel secondo caso, sono trasversali a $Z$ in $(x, \mathbf{s})$.

Per il @thm:trnv-parametric un certo $\mathbf{s} \in B$ dà $g = G(\cdot, \mathbf{s})$ con $g \pitchfork Z$ e $\partial g \pitchfork Z$. L'omotopia è $H(x, t) = G(x, h(t) \mathbf{s})$. Dove $\gamma = 0$ è costante.
:::

::: corollary cor:trnv-fixed-boundary (Il bordo resta fisso) {lean="none: Mathlib has no transversality of maps to a submanifold"}
Sia $Z \subseteq N$ una sottovarietà che è un sottoinsieme chiuso e sia $f \colon X \to N$ liscia con $\partial f \pitchfork Z$. Allora $f$ è omotopa a un'applicazione $g$ con $g \pitchfork Z$, con un'omotopia liscia e costante in un intorno di $\partial X$.
:::

::: proof
In un punto di $\partial X$ l'applicazione $f$ è trasversale a $Z$ poiché lo è $\partial f$. Quindi il @thm:trnv-extension si applica con $C = \partial X$.
:::

::: example ex:trnv-not-closed (Perché $Z$ deve essere chiuso)
La funzione $f(x) = e^{-1/x^2} \sin(1/x)$, con $f(0) = 0$, è liscia su $\mathbb{R}$. Ha massimi locali con valori positivi prossimi a $0$ quanto si vuole, e i loro valori tendono a $0$. Sia $Z \subset \mathbb{R}$ l'insieme di questi valori. Il suo unico punto di accumulazione $0$ non sta in $Z$, quindi $Z$ è una sottovarietà di dimensione $0$, ma non è chiusa. Sia $C = \{0\}$. Poiché $f(0) \notin Z$, l'applicazione $f$ è trasversale a $Z$ nei punti di $C$. Ma $f$ non è trasversale a $Z$ in punti prossimi a $0$ quanto si vuole. Quindi nessuna applicazione che coincide con $f$ vicino a $C$ è trasversale a $Z$. Il primo teorema di questa sezione si applica comunque: una certa applicazione vicina a $f$ è trasversale a $Z$, e differisce da $f$ in punti prossimi a $0$ quanto si vuole.
:::

::: pitfall pit:trnv-homotopy-members (Un'omotopia trasversale può passare per applicazioni non trasversali)
Un'omotopia $H$ può essere trasversale a $Z$ come applicazione su $X \times [0, 1]$ anche se qualche applicazione $H(\cdot, t)$ non lo è. Prendi $H(x, t) = x^2 - \tfrac12 + t$ su $\mathbb{R}$ e $Z = \{0\}$. La derivata rispetto a $t$ è $1$, quindi $H \pitchfork Z$. Ma $H(x, \tfrac12) = x^2$ non è trasversale a $Z$. È la retta della @fig:trnv-opening che passa per il vertice della parabola. Un conteggio di punti può cambiare lungo un'omotopia di questo tipo, qui da $2$ a $0$.
:::

::: check chk:trnv-theorem
1. Sia $f \colon S^1 \to N$ liscia e sia $Z \subset N$ con codimensione $2$. Che cosa dà il @thm:trnv-homotopy?
2. Perché la dimostrazione del @thm:trnv-extension usa $\gamma^2$ e non $\gamma$?
3. Siano $f, g \colon M \to N$ applicazioni lisce tutte e due trasversali a $Z$ e omotope, e sia $Z$ chiuso. Trova un'omotopia trasversale a $Z$ come applicazione su $M \times [0, 1]$.
:::
