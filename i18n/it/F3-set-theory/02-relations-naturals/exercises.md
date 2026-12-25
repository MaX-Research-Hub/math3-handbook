---
title: Esercizi
source: content/F3-set-theory/02-relations-naturals/exercises.md
source_hash: "d95da339"
translator: agent
reviewed_by: ""
---

::: exercise exr:zrel-pairs-small {level=1}
Sia $0 = \emptyset$, $1 = \{0\}$ e $2 = \{0, 1\}$. Scrivi ogni coppia come insieme con graffe e i nomi $0$, $1$, $2$, e indica il numero dei suoi elementi.

1. $(0, 0)$, $(0, 1)$ e $(1, 0)$.
2. $(1, 2)$ e $(2, 1)$.
3. $(\{0\}, 0)$. È uguale a una delle coppie del punto 1 o del punto 2?
:::

::: exercise exr:zrel-three-four {level=1}
Scrivi i naturali $3$ e $4$ usando solo $\emptyset$ e graffe. Poi calcola $\bigcup 4$, $3 \cap 4$ e $4 \setminus 3$, e di' se $3 \in 4$, $3 \subseteq 4$ e $4 \subseteq 3$.
:::

::: exercise exr:zrel-which-transitive {level=1}
Quali di questi insiemi sono transitivi (@def:zrel-transitive)? Per ogni insieme che non è transitivo, dai un elemento di un elemento che non è un elemento dell'insieme.

1. $\{\{\emptyset\}\}$.
2. $\{\emptyset, \{\emptyset\}, \{\{\emptyset\}\}\}$.
3. $\{\emptyset, \{\{\emptyset\}\}\}$.
4. $\{0, 2\}$, con i naturali di von Neumann.
5. $\mathcal{P}(2)$.
:::

::: exercise exr:zrel-small-relation {level=1}
Sia $A = \{0, 1, 2\}$ e $R = \{(0, 1), (1, 2), (2, 2)\}$. Calcola $\operatorname{dom} R$, $\operatorname{ran} R$, $R^{-1}$, $R \circ R$, $R[\{0, 1\}]$ e $R \restriction \{0\}$. $R$ è una funzione da $A$ a $A$? E $R^{-1}$?
:::

::: exercise exr:zrel-pair-coordinates {level=2}
Dai una seconda dimostrazione del @thm:zrel-pair con le coordinate. Per una coppia $p = (a, b)$, dimostra questi fatti.

1. $\bigcap p = \{a\}$, quindi $a$ è l'unico elemento di $\bigcap p$.
2. Se $\bigcup p$ ha un solo elemento, allora $b = a$. Se $\bigcup p$ ha due elementi, allora $b$ è l'elemento di $\bigcup p$ che non sta in $\bigcap p$.

Poi spiega perché i punti 1 e 2 danno $a = c$ e $b = d$ quando $(a, b) = (c, d)$.
:::

::: exercise exr:zrel-other-pair {level=2}
Sia $\langle a, b \rangle = \{a, \{a, b\}\}$. Usa l'assioma di fondazione per dimostrare che $\langle a, b \rangle = \langle c, d \rangle$ implica $a = c$ e $b = d$. (Suggerimento: se $a \ne c$, allora $a = \{c, d\}$ e $c = \{a, b\}$. Usa il @thm:zfc-no-self-member.)
:::

::: exercise exr:zrel-union-pair {level=2}
Sia $p = (a, b)$.

1. Calcola $\bigcup p$, $\bigcup \bigcup p$ e $\bigcap \bigcap p$.
2. Dimostra che $a = \bigcup \bigcap p$. Trova una formula per $b$ nello stesso stile, con $\bigcup$, $\bigcap$ e $\setminus$, che valga quando $a \ne b$.
3. Sia $R$ una relazione. Dimostra che $\operatorname{dom} R \cup \operatorname{ran} R = \bigcup \bigcup R$.
:::

::: exercise exr:zrel-transitive-union {level=2}
Dimostra che queste tre condizioni su un insieme $x$ sono equivalenti: $x$ è transitivo; $\bigcup x \subseteq x$; $x \subseteq \mathcal{P}(x)$. Poi dimostra che se $x$ è transitivo, allora $S(x)$ e $\mathcal{P}(x)$ sono transitivi. Usa questo fatto per dare una dimostrazione per induzione che ogni naturale è transitivo.
:::

::: exercise exr:zrel-no-self-member-nat {level=2}
Non usare l'assioma di fondazione in questo esercizio. Dimostra per induzione su $n$ che $n \notin n$ per ogni $n \in \omega$. (Suggerimento: se $S(n) \in S(n)$, allora $S(n) \in n$ oppure $S(n) = n$. Usa il fatto che $n$ è transitivo, come mostra la dimostrazione della @prop:zrel-nat-transitive senza fondazione.)
:::

::: exercise exr:zrel-codes {level=2 compute=true}
Usa i codici di Ackermann della @sec:zfc-hereditarily-finite e dell'@alg:zrel-nat e dell'@alg:zrel-pair.

1. Calcola i codici dei naturali da $0$ a $4$, e il numero di cifre decimali nel codice di $5$.
2. Calcola i codici delle coppie $(0, 0)$, $(0, 1)$, $(1, 0)$, $(1, 1)$ e $(0, 2)$.
3. Dimostra che il codice di $(2, 3)$ è $2^8 + 2^{2056}$, e trova il suo numero di cifre decimali.
:::

::: exercise exr:zrel-recursion-proof {level=3}
Scrivi in dettaglio la seconda dimostrazione del @thm:zrel-recursion nei tre passi della @sec:zrel-recursion. Chiama «approssimazione» una funzione $h$ tale che il suo dominio è $S(k)$ per un certo $k \in \omega$, $h(0) = a$, e $h(S(j)) = g(h(j))$ per ogni $j \in k$.

1. Dimostra per induzione su $k$ che per ogni $k$ esiste esattamente un'approssimazione con dominio $S(k)$.
2. Dimostra che due approssimazioni coincidono sull'intersezione dei loro domini.
3. Sia $H$ l'insieme delle approssimazioni. Dimostra che $H$ è un insieme, che $f = \bigcup H$ è una funzione da $\omega$ a $X$, che soddisfa le due regole, e che è l'unica tale funzione.
:::

::: exercise exr:zrel-subset-member {level=3}
Dimostra che per $m, n \in \omega$, $m \subsetneq n$ implica $m \in n$. (Suggerimento: l'ordine su $\omega$ è totale (@prop:nq-nat-order). Usa la @prop:zrel-order-membership.)
:::

::: exercise exr:zrel-transitive-subsets {level=3}
1. Dimostra che ogni elemento di un naturale è un naturale.
2. Sia $X \subseteq \omega$ un insieme transitivo. Dimostra che $X = \omega$ oppure $X \in \omega$. (Suggerimento: se $X \ne \omega$, sia $n$ l'elemento minimo di $\omega \setminus X$, e dimostra che $X = n$.)
3. Deduci che i naturali sono esattamente gli insiemi transitivi $x \subseteq \omega$ con $x \ne \omega$.
:::

::: exercise exr:zrel-finite-sequences {level=3}
Una successione finita di naturali è una funzione $f \colon n \to \omega$ per un certo $n \in \omega$. Sia $\omega^{<\omega}$ la classe delle successioni finite di naturali.

1. Dimostra che $\omega^{<\omega}$ è un insieme per separazione da $\mathcal{P}(\omega \times \omega)$.
2. Dai una seconda dimostrazione con rimpiazzamento e unione, a partire dagli insiemi $\omega^n$.
3. Scrivi le successioni finite $f$ con $f \subseteq 2 \times 2$ come insiemi di coppie. Quante sono?
:::

::: exercise exr:zrel-kuratowski-order {level=4 source=kuratowski1921}
L'articolo di Kuratowski del 1921 [@kuratowski1921] descrive un ordine su un insieme $M$ mediante una famiglia $\mathcal{M}$ di sottoinsiemi di $M$. Tra le sue condizioni: (a) due elementi qualsiasi di $\mathcal{M}$ sono confrontabili per $\subseteq$; (b) per $x, y \in M$ distinti, qualche elemento di $\mathcal{M}$ contiene uno di essi e non l'altro. Pone allora $x < y$ quando qualche elemento di $\mathcal{M}$ contiene $y$ e non $x$.

1. Sia $\mathcal{M}$ una famiglia che soddisfa (a) e (b). Dimostra che $<$ è un ordine totale stretto su $M$: è irreflessivo, transitivo, e due elementi distinti qualsiasi sono confrontabili.
2. Sia $<$ un ordine totale stretto su un insieme finito $M$, e sia $\mathcal{M}$ la famiglia dei segmenti finali $\{y \in M : x \le y\}$ per $x \in M$. Dimostra che $\mathcal{M}$ soddisfa (a) e (b) e restituisce l'ordine $<$.
3. Più avanti nell'articolo, Kuratowski prende la coppia ordinata con $a$ al primo posto come la famiglia $\{\{a, b\}, \{a\}\}$. Dimostra che questa è la coppia di Kuratowski $(a, b)$, e che è la famiglia dei segmenti iniziali $\{y : y \le x\}$ dell'ordine con $a < b$.
:::

::: exercise exr:zrel-dedekind-chains {level=4 source=dedekind1888}
Dedekind [@dedekind1888] lavora con un'applicazione $\varphi \colon S \to S$. Una parte $K \subseteq S$ è una *catena* se $\varphi[K] \subseteq K$, e la *catena* $A_0$ di una parte $A$ è l'intersezione di tutte le catene che contengono $A$. Chiamiamo un insieme $N$ un *sistema di Dedekind* se esiste un'applicazione iniettiva $\varphi \colon N \to N$ e un elemento $e \in N \setminus \varphi[N]$ tali che $N$ è la catena di $\{e\}$. Il termine di Dedekind è *einfach unendlich*.

1. Dimostra che $\omega$ è un sistema di Dedekind, con l'applicazione $s$ e $e = 0$. Confronta la catena di $\{0\}$ con la @def:zrel-omega.
2. Chiama $S$ *infinito in senso di Dedekind* se esiste un'applicazione iniettiva $\varphi \colon S \to S$ con $\varphi[S] \ne S$. Dimostra che $S$ è infinito in senso di Dedekind se e solo se $S$ ha un sottoinsieme che è un sistema di Dedekind.
3. Per dimostrare che esiste un insieme infinito, Dedekind usa la totalità di tutte le cose che possono essere oggetto del suo pensiero. Perché ZF non può usare questo ragionamento? Quale assioma lo sostituisce?
:::
