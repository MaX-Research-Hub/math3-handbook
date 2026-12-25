---
title: Atomi e algebre di Boole finite
source: content/F2-logic/02-boolean-algebras-sat/04-bool-atoms.md
source_hash: "9aa30ebe"
translator: agent
reviewed_by: ""
---

In $\mathcal{P}(X)$ ogni insieme è l'unione degli insiemi con un solo elemento contenuti in esso. Questa sezione trova gli stessi mattoni in ogni algebra di Boole finita e dimostra che un'algebra di Boole finita è un insieme delle parti travestito.

## Atomi

::: definition def:bool-atom (Atomo)
Un **atomo** di un'algebra di Boole $B$ è un elemento $a \neq 0$ tale che $b \leq a$ implica $b = 0$ oppure $b = a$. Scriviamo $\operatorname{At}(B)$ per l'insieme degli atomi.
:::

::: lean def:bool-atom
:::

Gli atomi di $\mathcal{P}(X)$ sono gli insiemi $\{x\}$ con $x \in X$, e l'atomo di $\mathbf{2}$ è 1. In $\mathcal{L}_V$ con $V = \{p_1, \dots, p_n\}$, gli atomi sono le $2^n$ classi $[\mu_v]$ delle congiunzioni della dimostrazione del @thm:bool-normal-form. Ognuna è soddisfatta da un'unica assegnazione su $V$, e una formula al di sotto di essa è soddisfatta da quell'assegnazione oppure da nessuna. La @fig:bool-cube mostra $\mathcal{P}(\{a, b, c\})$ con i suoi tre atomi.

::: figure fig:bool-cube {fig=f2-bool-cube width=0.55}
L'algebra di Boole $\mathcal{P}(\{a, b, c\})$ disegnata come un cubo, con $\varnothing$ in basso e $\{a, b, c\}$ in alto. Uno spigolo sale da $A$ a $A \cup \{x\}$. I tre atomi $\{a\}$, $\{b\}$ e $\{c\}$ sono al primo livello, e ogni elemento è l'unione degli atomi al di sotto di esso.
:::

::: lemma lem:bool-atom-split (Atomi e complementi)
Sia $a$ un atomo e $b$ un elemento di $B$. Allora vale esattamente una tra $a \leq b$ e $a \leq b'$. Due atomi diversi $a$ e $c$ soddisfano $a \wedge c = 0$.
:::

::: proof
Poiché $a \wedge b \leq a$, si ha o $a \wedge b = a$, e allora $a \leq b$, oppure $a \wedge b = 0$. Nel secondo caso $a = a \wedge (b \vee b') = (a \wedge b) \vee (a \wedge b') = a \wedge b'$, quindi $a \leq b'$. Entrambe non possono valere, perché allora $a \leq b \wedge b' = 0$. Per due atomi, $a \wedge c \leq a$, quindi $a \wedge c$ è $0$ oppure $a$; se è $a$, allora $0 \neq a \leq c$ e dunque $a = c$.
:::

::: lean lem:bool-atom-split
:::

Se $B$ è finita e $b \neq 0$, qualche atomo sta sotto $b$: tra gli elementi non nulli sotto $b$, che sono in numero finito, prendine uno che non abbia altri elementi non nulli al di sotto.

## La rappresentazione delle algebre finite

::: definition def:bool-homomorphism (Omomorfismo di algebre di Boole)
Un **omomorfismo di algebre di Boole** è una funzione $h \colon B \to C$ con $h(a \vee b) = h(a) \vee h(b)$, $h(a \wedge b) = h(a) \wedge h(b)$, $h(a') = h(a)'$, $h(0) = 0$ e $h(1) = 1$. Un isomorfismo è un omomorfismo che è una biiezione.
:::

::: lean def:bool-homomorphism
:::

Per le leggi di De Morgan, una funzione che conserva $\wedge$ e il complementare conserva anche $\vee$, poiché $a \vee b = (a' \wedge b')'$. Conserva anche 0 e 1, poiché $0 = a \wedge a'$ e $1 = 0'$.

::: theorem thm:bool-finite-representation (Algebre di Boole finite)
Sia $B$ un'algebra di Boole finita e $A = \operatorname{At}(B)$. La funzione $h(b) = \{a \in A : a \leq b\}$ è un isomorfismo da $B$ su $\mathcal{P}(A)$. Quindi $B$ ha $2^n$ elementi, dove $n$ è il numero degli atomi.
:::

::: proof
Per ogni atomo $a$, $a \leq b \wedge c$ esattamente quando $a \leq b$ e $a \leq c$, quindi $h(b \wedge c) = h(b) \cap h(c)$. Per il @lem:bool-atom-split, $h(b') = A \setminus h(b)$. Quindi $h$ è un omomorfismo.

Mostriamo che ogni $b$ è l'unione $c$ degli atomi in $h(b)$. Ogni atomo di $h(b)$ sta sotto $b$, quindi $c \leq b$. Se $b \wedge c' \neq 0$, qualche atomo $a$ sta sotto $b \wedge c'$. Allora $a \leq b$, quindi $a \in h(b)$ e $a \leq c$; e $a \leq c'$. Questo contraddice il @lem:bool-atom-split. Quindi $b \wedge c' = 0$, e $b = b \wedge (c \vee c') = b \wedge c$, cioè $b \leq c$. Quindi $b = c$, e $h(b) = h(b_1)$ dà $b = b_1$: $h$ è iniettiva.

Per ogni $S \subseteq A$, sia $b$ l'unione degli elementi di $S$. Ogni atomo di $S$ sta sotto $b$. Se un atomo $a \notin S$ stesse sotto $b$, per distributività $a = a \wedge b$ sarebbe l'unione degli elementi $a \wedge s$ con $s \in S$, e ciascuno di essi è 0 per il @lem:bool-atom-split, una contraddizione. Quindi $h(b) = S$, e $h$ è suriettiva.
:::

::: lean thm:bool-finite-representation
:::

Il caso infinito è diverso. L'algebra di Boole dei sottoinsiemi finiti e cofiniti di $\mathbb{N}$ ha come atomi gli insiemi $\{n\}$. La stessa $h$ la manda in $\mathcal{P}(\mathbb{N})$, ma non è suriettiva, poiché l'insieme dei numeri pari non è un valore (@exr:bool-finite-cofinite). E $\mathcal{L}_V$ per un $V$ infinito numerabile non ha affatto atomi (@exr:bool-atomless).

## Algebre di Boole libere

Per $V = \{p_1, \dots, p_n\}$, l'algebra $\mathcal{L}_V$ ha $2^n$ atomi, quindi per il @thm:bool-finite-representation ha $2^{2^n}$ elementi. Essi corrispondono alle $2^{2^n}$ funzioni booleane della @prop:plf-truth-function-count, e ogni elemento è l'unione degli atomi al di sotto di esso, che è la DNF del @thm:bool-normal-form. Quindi il teorema della forma normale è il teorema di rappresentazione finita per $\mathcal{L}_V$.

Ogni assegnazione di verità $v$ dà un omomorfismo $\mathcal{L}_V \to \mathbf{2}$, cioè $[\varphi] \mapsto \overline{v}(\varphi)$. È ben definito, poiché le formule equivalenti hanno lo stesso valore, e conserva le operazioni per le tavole di verità. Nella direzione opposta, un omomorfismo $g \colon \mathcal{L}_V \to \mathbf{2}$ dà l'assegnazione $v(p) = g([p])$, e per induzione sulle formule $g([\varphi]) = \overline{v}(\varphi)$ per ogni $\varphi$. Quindi gli omomorfismi in $\mathbf{2}$ sono le assegnazioni di verità. In generale, ogni funzione da $V$ a un'algebra di Boole $C$ si estende a un unico omomorfismo $\mathcal{L}_V \to C$, e per questa ragione $\mathcal{L}_V$ si chiama algebra di Boole libera su $V$.

::: check chk:bool-atoms
1. Quali numeri di elementi può avere un'algebra di Boole finita: 6, 8, 16, 24?
2. Scrivi $\{a, c\}$ come unione di atomi di $\mathcal{P}(\{a, b, c\})$.
3. L'applicazione $h \colon \mathcal{P}(\{a, b\}) \to \mathbf{2}$ con $h(A) = 1$ esattamente quando $a \in A$ è un omomorfismo?
:::
