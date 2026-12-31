---
title: Omomorfismi continui
source: content/G12-lie-groups/02-exponential-map/06-gexp-continuous.md
source_hash: "0cd85c6b"
translator: agent
reviewed_by: ""
---

Un'applicazione continua $f \colon \mathbb{R} \to \mathbb{R}$ non deve necessariamente avere una derivata in nessun punto. Se inoltre $f(s + t) = f(s) + f(t)$, allora $f(t) = f(1) t$: questo vale prima per $t$ razionale, e poi per ogni $t$ per continuità. Lo stesso accade per tutti i gruppi di Lie. Il prodotto trasforma la continuità in regolarità.

::: theorem thm:gexp-continuous-smooth (Gli omomorfismi continui sono regolari) {lean="none: the proof needs the exponential map of a Lie group, which Mathlib does not have"}
Sia $F \colon G \to H$ un omomorfismo continuo di gruppi di Lie. Allora $F$ è regolare.
:::

::: proof
*Passo 1: radici quadrate in $H$.* Scegli una norma sulla algebraia di Lie $\mathfrak{h}$ di $H$ e $\rho > 0$ tale che $\exp$ sia un omeomorfismo dalla palla aperta $B_{2\rho}$ su un insieme aperto. Sia $V = \exp B_\rho$. Affermazione: ogni $\exp X$ con $X \in B_\rho$ ha esattamente una radice quadrata in $V$, ed è $\exp \frac{1}{2} X$. Sia $\exp K$ con $K \in B_\rho$ una radice quadrata. Allora $\exp 2K = \exp X$, e sia $2K$ sia $X$ appartengono a $B_{2\rho}$. Quindi $2K = X$.

*Passo 2: il caso $G = \mathbb{R}$.* Sia $\gamma \colon \mathbb{R} \to H$ un omomorfismo continuo. Scegli $t_0 > 0$ con $\gamma(t) \in V$ per $|t| \le t_0$, e sia $\gamma(t_0) = \exp(t_0 X)$ con $t_0 X \in B_\rho$. L'elemento $\gamma(t_0/2)$ appartiene a $V$ ed è una radice quadrata di $\gamma(t_0)$, quindi è $\exp(t_0 X/2)$. Per induzione $\gamma(t_0/2^m) = \exp(t_0 X/2^m)$, e così $\gamma(t) = \exp(tX)$ per ogni $t = t_0 k/2^m$ con $k \in \mathbb{Z}$ e $m \ge 0$. Questi numeri sono densi in $\mathbb{R}$. Per continuità $\gamma(t) = \exp(tX)$ per ogni $t$.

*Passo 3: il caso generale.* Sia $E_1, \dots, E_n$ una base di $\mathfrak{g}$. Per il Passo 2 esistono $Y_i \in \mathfrak{h}$ tali che $F(\exp tE_i) = \exp(tY_i)$ per ogni $t$. Quindi
$$ F\big( \exp(x_1 E_1) \cdots \exp(x_n E_n) \big) = \exp(x_1 Y_1) \cdots \exp(x_n Y_n) . $$ {#eq:gexp-second-kind-hom}
Il secondo membro è regolare in $x$. Per la @prop:gexp-coordinates le $x_i$ sono coordinate in un intorno $U$ di $e$, quindi $F$ è regolare su $U$. Per $g \in G$ e $u \in U$, $F(gu) = F(g) F(u)$, quindi $F$ è regolare su $gU$.
:::

::: example ex:gexp-circle-homs (Omomorfismi della circonferenza)
Sia $F \colon S^1 \to S^1$ un omomorfismo continuo. Allora $t \mapsto F(e^{it})$ è un omomorfismo continuo $\mathbb{R} \to S^1$, quindi è $e^{ict}$ per un certo $c \in \mathbb{R}$. Il suo valore in $2\pi$ è $1$, quindi $c \in \mathbb{Z}$. Gli omomorfismi continui $S^1 \to S^1$ sono le potenze $z \mapsto z^c$ con $c \in \mathbb{Z}$.
:::

::: corollary cor:gexp-unique-smooth (Unica struttura liscia) {lean="none: the proof needs the exponential map of a Lie group, which Mathlib does not have"}
Un [[topological-group|gruppo topologico]] ha al più una struttura liscia che lo rende un gruppo di Lie con la topologia data.
:::

::: proof
Siano $G_1$ e $G_2$ i gruppi di Lie per due strutture di questo tipo. L'applicazione identità $G_1 \to G_2$ è un omomorfismo, ed è continua in tutte e due le direzioni. Per il teorema è un diffeomorfismo.
:::

Per le varietà senza una struttura di prodotto questo è falso: la retta ammette altre strutture lisce, per esempio con la carta $t^3$ (@prop:smf-cube-root). In quella struttura l'addizione non è regolare in $(0, 0)$, poiché diventa $(u^{1/3} + v^{1/3})^3$. La topologia deve essere data nel corollario. Come gruppi senza topologia, $\mathbb{R}$ e $\mathbb{R}^2$ sono isomorfi: per l'assioma di scelta tutti e due sono spazi vettoriali su $\mathbb{Q}$ con basi della stessa cardinalità.

::: pitfall pit:gexp-abstract-homs (Omomorfismi non continui)
Un omomorfismo dei gruppi sottostanti non deve essere continuo. Una base di $\mathbb{R}$ su $\mathbb{Q}$ dà applic additive $\mathbb{R} \to \mathbb{R}$ che non sono della forma $t \mapsto ct$. L'@exr:gexp-borel mostra che nessuna di queste applicazioni è misurabile di Borel.
:::

::: check chk:gexp-continuous
1. Trova tutti gli omomorfismi continui da $\mathbb{R}$ al gruppo $\mathbb{R}_{>0}$ dei numeri positivi con la moltiplicazione.
2. Dove il Passo 2 usa che $\gamma$ è continuo? Indica due punti.
3. Ogni omomorfismo continuo $\mathbb{R}^2 \to S^1$ è regolare? Elencali.
:::
