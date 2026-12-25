---
title: Insiemi definibili
source: content/F2-logic/09-definability-theories/01-dfn-definable.md
source_hash: "a24a08ad"
translator: agent
reviewed_by: ""
---

Una formula con variabili libere dice qualcosa sugli elementi. In una struttura fissata individua le ennuple per cui è vera. Questa sezione studia gli insiemi che nascono in questo modo. In questo capitolo $\mathcal{L}$ è un linguaggio del primo ordine e una formula scritta $\varphi(x_1, \dots, x_n)$ ha variabili libere tra $x_1, \dots, x_n$.

## La definizione

::: definition def:dfn-definable (Insieme definibile)
Sia $\mathfrak{A}$ una $\mathcal{L}$-struttura, $n \geq 1$ e $B \subseteq A$. Un insieme $X \subseteq A^n$ è **definibile** in $\mathfrak{A}$ con parametri in $B$ quando esistono una formula $\varphi(x_1, \dots, x_n, y_1, \dots, y_m)$ ed elementi $b_1, \dots, b_m \in B$ tali che
$$
X = \{ (a_1, \dots, a_n) \in A^n : \mathfrak{A} \models \varphi[a_1, \dots, a_n, b_1, \dots, b_m] \} .
$$
I $b_j$ sono i *parametri*. L'insieme $X$ è definibile *senza parametri* quando ciò vale con $m = 0$. Allora scriviamo $\varphi(\mathfrak{A})$ per $X$. Un elemento $a$ è definibile quando lo è l'insieme $\{a\}$.
:::

::: lean def:dfn-definable
:::

Con parametri in $A$ stesso, ogni insieme finito è definibile: la formula $x = y_1 \vee \dots \vee x = y_k$ con i parametri $b_1, \dots, b_k$ definisce $\{b_1, \dots, b_k\}$. Quindi la domanda interessante è quali insiemi siano definibili senza parametri, o con pochi parametri.

Gli insiemi definibili sono chiusi rispetto alle operazioni sugli insiemi che i connettivi e i quantificatori esprimono. Se $\varphi$ definisce $X$ e $\psi$ definisce $Y$, allora $\neg \varphi$ definisce $A^n \setminus X$, $(\varphi \wedge \psi)$ definisce $X \cap Y$ e $(\varphi \vee \psi)$ definisce $X \cup Y$. Se $\varphi(x_1, \dots, x_{n + 1})$ definisce $X \subseteq A^{n + 1}$, allora $\exists x_{n + 1} \, \varphi$ definisce la proiezione di $X$ sulle prime $n$ coordinate.

## Esempi

::: example ex:dfn-n-order (Insiemi definibili dei naturali con il loro ordine)
Sia $\mathfrak{A} = (\mathbb{N}, <)$. La formula $\delta_0(x) = \neg \exists y \, (y < x)$ definisce $\{0\}$. La formula
$$
\operatorname{succ}(x, y) = (x < y \wedge \neg \exists z \, (x < z \wedge z < y))
$$
definisce l'insieme delle coppie $(n, n + 1)$. Sia $\delta_{k + 1}(x) = \exists y \, (\delta_k(y) \wedge \operatorname{succ}(y, x))$. Per induzione su $k$, la formula $\delta_k$ definisce $\{k\}$. Quindi ogni numero è definibile senza parametri, e così anche ogni sottoinsieme finito di $\mathbb{N}$ e il suo complementare.

Ma la maggior parte dei sottoinsiemi di $\mathbb{N}$ non è definibile. Il linguaggio $\{<\}$ è numerabile, quindi c'è solo un'infinità numerabile di formule, come nel @lem:henk-formulas-countable. Quindi i sottoinsiemi definibili di $\mathbb{N}$ sono solo un'infinità numerabile, anche con parametri, dato che anche le scelte dei parametri sono un'infinità numerabile. L'insieme $\mathcal{P}(\mathbb{N})$ è più che numerabile (@cor:card-power-nat-uncountable).
:::

::: example ex:dfn-z-plus (Gli interi con l'addizione)
Sia $\mathfrak{A} = (\mathbb{Z}, +)$. La formula $x + x = x$ definisce $\{0\}$. La formula $\exists y \, (x = y + y)$ definisce l'insieme dei numeri pari. La formula $\exists y \, (x = y + y + y)$, con la somma letta come $(y + y) + y$, definisce i multipli di $3$.
:::

::: example ex:dfn-reals (Il campo dei reali)
Sia $\mathfrak{A} = (\mathbb{R}, +, \cdot, 0, 1)$. L'ordine è definibile senza parametri:
$$
x \leq y \quad \text{se e solo se} \quad \mathfrak{A} \models \exists z \, (y = x + z \cdot z) [x, y] ,
$$
dato che i numeri $y - x \geq 0$ sono esattamente i quadrati. Quindi possiamo usare $\leq$ e $<$ nelle formule sul campo dei reali, come abbreviazioni. Nel piano, il disco unitario chiuso è definito da $\exists z \, (x \cdot x + y \cdot y + z \cdot z = 1)$, la parabola da $y = x \cdot x$ e il semipiano sotto la diagonale da $y \leq x$. La @fig:dfn-definable-sets mostra i tre insiemi.
:::

::: figure fig:dfn-definable-sets {fig=f2-dfn-definable-sets width=0.95}
Tre sottoinsiemi di $\mathbb{R}^2$ definibili nel campo dei reali senza parametri. A sinistra: il disco unitario chiuso, definito da $\exists z \, (x \cdot x + y \cdot y + z \cdot z = 1)$. Al centro: la parabola $y = x \cdot x$. A destra: il semipiano $y \leq x$, definito da $\exists z \, (x = y + z \cdot z)$. Ogni formula usa solo i simboli $+$, $\cdot$, $0$ e $1$.
:::

## Automorfismi

Come si dimostra che un insieme non è definibile? Le formule sono infinite e non possiamo provarle tutte. Le simmetrie di una struttura danno uno strumento. Un *automorfismo* di $\mathfrak{A}$ è un isomorfismo da $\mathfrak{A}$ a $\mathfrak{A}$, nel senso della @def:fol-isomorphism.

::: theorem thm:dfn-automorphism (Gli automorfismi conservano gli insiemi definibili)
Sia $\pi$ un automorfismo di $\mathfrak{A}$ e sia $X \subseteq A^n$ definibile con parametri in $B$, dove $\pi(b) = b$ per ogni $b \in B$. Allora per tutti gli $a_1, \dots, a_n \in A$,
$$
(a_1, \dots, a_n) \in X \quad \text{se e solo se} \quad (\pi(a_1), \dots, \pi(a_n)) \in X .
$$
Quindi $\pi$ manda $X$ su $X$.
:::

::: proof
Supponiamo che $\varphi(x_1, \dots, x_n, y_1, \dots, y_m)$ e $b_1, \dots, b_m \in B$ definiscano $X$. Sia $s$ un'assegnazione con $s(x_i) = a_i$ e $s(y_j) = b_j$. Per il @thm:fol-isomorphism-invariance vale $\mathfrak{A} \models \varphi[s]$ se e solo se $\mathfrak{A} \models \varphi[\pi \circ s]$. L'assegnazione $\pi \circ s$ manda $x_i$ in $\pi(a_i)$ e $y_j$ in $\pi(b_j) = b_j$. Quindi $(a_1, \dots, a_n) \in X$ esattamente quando $(\pi(a_1), \dots, \pi(a_n)) \in X$. Allora $\pi(X) \subseteq X$, e ogni $c \in X$ è $\pi(a)$ per $a = \pi^{-1}(c)$, che sta in $X$ per la stessa equivalenza. Quindi $\pi(X) = X$.
:::

::: lean thm:dfn-automorphism
:::

::: example ex:dfn-n-in-z (I naturali negli interi)
In $(\mathbb{Z}, +)$ l'applicazione $\pi(x) = -x$ è una biiezione, e $\pi(x + y) = -x - y = \pi(x) + \pi(y)$. Quindi $\pi$ è un automorfismo. Manda $1 \in \mathbb{N}$ in $-1 \notin \mathbb{N}$. Per il @thm:dfn-automorphism, $\mathbb{N}$ non è definibile in $(\mathbb{Z}, +)$ senza parametri. La @fig:dfn-automorphism mostra l'applicazione. Allo stesso modo, nessun elemento diverso da $0$ è definibile in $(\mathbb{Z}, +)$.
:::

::: figure fig:dfn-automorphism {fig=f2-dfn-automorphism width=0.9}
L'automorfismo $x \mapsto -x$ di $(\mathbb{Z}, +)$. Lascia fisso $0$ e scambia $n$ con $-n$. L'insieme $\mathbb{N}$, disegnato con punti pieni, non viene mandato su sé stesso, quindi nessuna formula senza parametri lo definisce. L'insieme dei numeri pari viene mandato su sé stesso, come deve essere, dato che $\exists y \, (x = y + y)$ lo definisce.
:::

::: example ex:dfn-q-order (I razionali con il loro ordine)
In $(\mathbb{Q}, <)$, per ogni $a, b \in \mathbb{Q}$ l'applicazione $x \mapsto x + (b - a)$ è un automorfismo che manda $a$ in $b$. Un insieme $X \subseteq \mathbb{Q}$ definibile senza parametri appena contiene $a$ contiene anche $b$. Quindi $X = \emptyset$ oppure $X = \mathbb{Q}$. Con un parametro $c$ in più compaiono altri insiemi, come $\{c\}$ e l'intervallo degli $x$ con $x < c$. La @sec:dfn-quantifier-elimination trova tutti i sottoinsiemi definibili di $\mathbb{Q}$.
:::

Il metodo ha dei limiti. Una struttura può non avere automorfismi diversi dall'identità, come $(\mathbb{N}, <)$, e allora il teorema non dice nulla. In $(\mathbb{N}, <)$ abbiamo trovato che ogni numero è definibile, ma questo non rende definibile ogni sottoinsieme. Per queste strutture servono altri strumenti: i giochi nella @sec:dfn-ef-games e l'eliminazione dei quantificatori nella @sec:dfn-quantifier-elimination.

::: check chk:dfn-definable
1. Dai una formula che definisca $\{1\}$ in $(\mathbb{N}, <)$, senza parametri.
2. $\{0\}$ è definibile in $(\mathbb{Z}, +)$ senza parametri? E $\{1\}$?
3. Sia $\mathfrak{A}$ una struttura per un linguaggio numerabile con universo $A$ più che numerabile. Dimostra che qualche elemento di $A$ non è definibile senza parametri.
:::
