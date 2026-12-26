---
title: Moduli
source: content/A7-commutative-algebra/04-primary-decomposition/06-pdec-modules.md
source_hash: "b084f493"
translator: agent
reviewed_by: ""
---

La dimostrazione di Noether del @thm:noeth-lasker-noether scompone un ideale in pezzi irriducibili e mostra che ogni pezzo è primario. Non serve mai che l'ideale sia contenuto in $A$. Questa sezione ripete la stessa dimostrazione per un sottomodulo $N$ di un modulo noetheriano $M$, e individua i radicali come primi associati di $M/N$.

## Sottomoduli primari e irriducibili

::: definition def:pdec-primary-submodule (Sottomodulo primario)
Sia $M$ un $A$-modulo. Un sottomodulo $N \neq M$ è un **sottomodulo primario** se ogni divisore dello zero su $M/N$ è nilpotente su $M/N$. Cioè, se $ax \in N$ per un certo $x \in M \setminus N$, allora $a^n M \subseteq N$ per un certo $n \ge 1$.
:::

::: lean def:pdec-primary-submodule
:::

Per $M = A$ questo è un ideale primario. In generale l'ideale $\operatorname{Ann}(M/N)$ è primario. Sia $ab \in \operatorname{Ann}(M/N)$ con $b \notin \operatorname{Ann}(M/N)$. Allora $bx \notin N$ per un certo $x \in M$, e $a(bx) \in N$, quindi $a^n M \subseteq N$ e $a^n \in \operatorname{Ann}(M/N)$. Così $\mathfrak{p} = \operatorname{rad}(\operatorname{Ann}(M/N))$ è primo, e chiamiamo $N$ un sottomodulo $\mathfrak{p}$-primario. Il primo $\mathfrak{p}$ è l'insieme degli $a$ tali che $a^n M \subseteq N$ per un certo $n$. Un'intersezione finita $N = N_1 \cap \dots \cap N_r$ di sottomoduli $\mathfrak{p}$-primari è $\mathfrak{p}$-primario. L'ideale $\operatorname{Ann}(M/N)$ è l'intersezione degli $\operatorname{Ann}(M/N_i)$, quindi il suo radicale è $\mathfrak{p}$. Se $ax \in N$ e $x \notin N$, allora $x \notin N_j$ per un certo $j$, quindi $a \in \mathfrak{p}$, e $a^n M \subseteq N$ per un certo $n$.

::: definition def:pdec-irreducible (Sottomodulo irriducibile)
Un sottomodulo $N \neq M$ è un **sottomodulo irriducibile** di $M$ se $N = N_1 \cap N_2$ per sottomoduli $N_1$ e $N_2$ implica $N = N_1$ oppure $N = N_2$. Per $M = A$ è un **ideale irriducibile**.
:::

::: lean def:pdec-irreducible
:::

In $\mathbb{Z}$ gli ideali irriducibili sono $(0)$ e gli $(p^n)$ con $p$ primo e $n \ge 1$. Un ideale irriducibile è primario per la @prop:pdec-irreducible-primary qui sotto, quindi compare in questo elenco. Viceversa, gli ideali che contengono $(p^n)$ formano una catena, e $(0)$ non è l'intersezione di due ideali non nulli. In $k[x, y]$ gli ideali $(x^2, y)$ e $(x, y^3)$ sono irriducibili (@exr:pdec-staircase), ma $(x, y)^2 = (x^2, y) \cap (x, y^2)$ non lo è.

::: proposition prop:pdec-irreducible-primary (I sottomoduli irriducibili sono primari)
Sia $M$ un $A$-modulo noetheriano.

1. Ogni sottomodulo $N \neq M$ è un'intersezione di un numero finito di sottomoduli irriducibili.
2. Ogni sottomodulo irriducibile di $M$ è primario.
:::

::: proof
Per il punto 1, supponiamo che l'insieme dei sottomoduli $N \neq M$ privi di una tale espressione non sia vuoto. Poiché $M$ è noetheriano, esso ha un elemento massimale $N$. Allora $N$ non è irriducibile, quindi $N = N_1 \cap N_2$ con $N_1 \neq N$ e $N_2 \neq N$. Nessuno dei due è $M$, poiché $N = M \cap N_2$ darebbe $N = N_2$. Per massimalità entrambi sono intersezioni finite di sottomoduli irriducibili, e lo è anche $N$, una contraddizione.

Per il punto 2, sia $N$ irriducibile e $\bar M = M/N$. I sottomoduli di $\bar M$ corrispondono ai sottomoduli di $M$ che contengono $N$, e la corrispondenza rispetta le intersezioni, quindi $0$ è irriducibile in $\bar M$. Supponiamo che $a \in A$ annulli un $\bar x \neq 0$ in $\bar M$. I nuclei $K_n$ della moltiplicazione per $a^n$ su $\bar M$ formano una catena crescente, quindi $K_n = K_{n + 1}$ per un certo $n$. Affermiamo che $a^n \bar M \cap K_1 = 0$. Se $y = a^n z$ e $ay = 0$, allora $z \in K_{n + 1} = K_n$, quindi $y = 0$. Ora $K_1 \neq 0$, poiché contiene $\bar x$. Essendo $0$ irriducibile, $a^n \bar M = 0$, cioè $a^n M \subseteq N$.
:::

::: lean prop:pdec-irreducible-primary
:::

Per $M = A$ questa è la dimostrazione del @thm:noeth-lasker-noether, con i nuclei di $a^n$ al posto degli annullatori $\operatorname{Ann}(b^n)$. Un ideale primario può non essere irriducibile: $(x, y)^2$ è primario per la @prop:pdec-maximal-radical.

## Decomposizioni di sottomoduli

::: corollary cor:pdec-modules (Decomposizione primaria dei moduli)
Sia $A$ noetheriano, $M$ un $A$-modulo finitamente generato, e $N \neq M$ un sottomodulo.

1. Esiste una decomposizione $N = N_1 \cap \dots \cap N_r$ con $N_i$ sottomodulo $\mathfrak{p}_i$-primario, i $\mathfrak{p}_i$ distinti, e nessun $N_i$ contenente l'intersezione degli altri.
2. Per ogni decomposizione di questo tipo, $\{\mathfrak{p}_1, \dots, \mathfrak{p}_r\} = \operatorname{Ass}(M/N)$.
:::

::: proof
Il modulo $M$ è noetheriano per la @prop:noeth-fg-module. Il punto 1 della @prop:pdec-irreducible-primary scrive $N$ come intersezione finita di sottomoduli irriducibili, che sono primari per il punto 2. Si intersecano i pezzi con lo stesso radicale, poi si eliminano quelli superflui, come per gli ideali.

Per il punto 2, mostriamo prima che $\operatorname{Ass}(M/N_i) = \{\mathfrak{p}_i\}$. Sia $\bar x \neq 0$ in $M/N_i$ e $a \bar x = 0$. Allora $a^n M \subseteq N_i$ per un certo $n$, quindi $a \in \mathfrak{p}_i$. Dunque $\operatorname{Ann}(\bar x) \subseteq \mathfrak{p}_i$. Se $\operatorname{Ann}(\bar x) = \mathfrak{p}$ è primo, allora contiene $\operatorname{Ann}(M/N_i)$, quindi contiene il radicale $\mathfrak{p}_i$, e $\mathfrak{p} = \mathfrak{p}_i$. L'insieme $\operatorname{Ass}(M/N_i)$ non è vuoto per la @prop:pdec-ass-nonempty, quindi è $\{\mathfrak{p}_i\}$.

L'applicazione $M/N \to \bigoplus_i M/N_i$ è iniettiva, poiché il suo nucleo è $\bigcap_i N_i / N = 0$. Il punto 1 della @prop:pdec-ass-exact dà $\operatorname{Ass}(M/N) \subseteq \operatorname{Ass}(\bigoplus_i M/N_i)$, e per induzione su $r$ mostra che quest'ultimo è contenuto in $\bigcup_i \operatorname{Ass}(M/N_i) = \{\mathfrak{p}_1, \dots, \mathfrak{p}_r\}$. Viceversa, fissiamo $i$ e poniamo $N'_i = \bigcap_{j \neq i} N_j$. Allora $N'_i \cap N_i = N$, quindi $N'_i / N$ ha un'immersione in $M/N_i$. Non è $0$, poiché la decomposizione è minimale. Dunque $\operatorname{Ass}(N'_i/N)$ non è vuoto, ed è contenuto in $\operatorname{Ass}(M/N_i) = \{\mathfrak{p}_i\}$. Poiché $N'_i/N \subseteq M/N$, si ottiene $\mathfrak{p}_i \in \operatorname{Ass}(M/N)$.
:::

::: lean cor:pdec-modules
:::

Per $M = A$ e $N = I$ questo dà di nuovo la @prop:pdec-ass-decomposition, per un'altra via. Anche il secondo teorema di unicità vale per i moduli. Chiamiamo $\mathfrak{p}_i$ isolato se non contiene nessun altro $\mathfrak{p}_j$. Allora $N_i$ è l'insieme degli $x \in M$ tali che $sx \in N$ per un certo $s \notin \mathfrak{p}_i$. Se $sx \in N \subseteq N_i$ con $s \notin \mathfrak{p}_i$, allora $x \in N_i$, poiché $N_i$ è $\mathfrak{p}_i$-primario. Viceversa, per ogni $j \neq i$ qualche $s_j \in \mathfrak{p}_j \setminus \mathfrak{p}_i$ ha una potenza che manda $M$ in $N_j$. Il prodotto $s$ di queste potenze è esterno a $\mathfrak{p}_i$, e $sx \in N$ per ogni $x \in N_i$.

::: example ex:pdec-module-z (Un modulo con un primo immerso)
Sia $M = \mathbb{Z} \oplus \mathbb{Z}/2$ e $N = 0$. L'elemento $(1, 0)$ ha annullatore $(0)$, e $(0, 1)$ ha $(2)$, quindi entrambi i primi appartengono a $\operatorname{Ass} M$. I punti 1 e 2 della @prop:pdec-ass-exact, per $0 \to \mathbb{Z} \to M \to \mathbb{Z}/2 \to 0$, mostrano che non ce ne sono altri. Dunque $\operatorname{Ass} M = \{(0), (2)\}$, e $(2)$ è immerso. Due decomposizioni sono
$$ 0 = (0 \oplus \mathbb{Z}/2) \cap (\mathbb{Z} \oplus 0) = (0 \oplus \mathbb{Z}/2) \cap \mathbb{Z}(1, 1) . $$
Il quoziente per $0 \oplus \mathbb{Z}/2$ è $\mathbb{Z}$, quindi quel pezzo è $(0)$-primario. I quozienti per $\mathbb{Z} \oplus 0$ e per $\mathbb{Z}(1, 1)$ hanno ciascuno due elementi, quindi questi pezzi sono $(2)$-primari. Il pezzo isolato $0 \oplus \mathbb{Z}/2$ è il sottomodulo di torsione in tutte e due, mentre il pezzo immerso si sposta.
:::

::: check chk:pdec-modules
1. Dimostra che $2\mathbb{Z} \oplus 3\mathbb{Z} = (2\mathbb{Z} \oplus \mathbb{Z}) \cap (\mathbb{Z} \oplus 3\mathbb{Z})$ è una decomposizione primaria in $\mathbb{Z}^2$, e trova $\operatorname{Ass}(\mathbb{Z}^2 / (2\mathbb{Z} \oplus 3\mathbb{Z}))$.
2. $0$ è irriducibile in $\mathbb{Z}/4$? In $\mathbb{Z}/6$?
3. Per quali $a \ge 1$ è $0 = (0 \oplus \mathbb{Z}/2) \cap \mathbb{Z}(a, 1)$ una decomposizione primaria in $\mathbb{Z} \oplus \mathbb{Z}/2$?
:::
