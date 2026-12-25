---
title: Soluzioni
source: content/F3-set-theory/02-relations-naturals/solutions.md
source_hash: "9dc7cb41"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:zrel-pairs
1. $(1, 1) = \{\{1\}\} = \{\{\{\emptyset\}\}\}$ e $(0, \{1\}) = \{\{0\}, \{0, \{1\}\}\} = \{\{\emptyset\}, \{\emptyset, \{\{\emptyset\}\}\}\}$.
2. Se $a = b$, entrambi gli insiemi sono $\{\{a\}\}$. Viceversa, sia $\{\{b\}, \{a, b\}\} = \{\{a\}, \{a, b\}\}$. Allora $\{b\}$ è $\{a\}$ oppure $\{a, b\}$. Nel primo caso $b = a$. Nel secondo caso $a \in \{b\}$, quindi $a = b$.
3. No. Per una coppia $p = (a, b)$, l'insieme $\bigcap p = \{a\}$ non è vuoto. Qui invece $\bigcap \{\{0\}, \{1\}\} = \{0\} \cap \{1\} = \emptyset$.
:::

::: answer chk:zrel-relations
1. $\{0, 1\} \times \{1\} = \{(0, 1), (1, 1)\} = \{\{\{0\}, \{0, 1\}\}, \{\{1\}\}\}$.
2. $R = \{\{\{0\}, \{0, 1\}\}, \{\{1\}\}\}$, quindi $\bigcup R = \{\{0\}, \{0, 1\}, \{1\}\}$ e $\bigcup \bigcup R = \{0, 1\}$. Inoltre $\operatorname{dom} R = \{0, 1\}$ e $R^{-1} = \{(1, 0), (1, 1)\}$.
3. In $\operatorname{dom} R \times \operatorname{ran} R$. Questo è un insieme per la @prop:zrel-product-set, poiché $\operatorname{dom} R$ e $\operatorname{ran} R$ si estraggono da $\bigcup \bigcup R$ per separazione.
:::

::: answer chk:zrel-functions
1. Il primo insieme non è una funzione, poiché $0$ ha i due valori $1$ e $0$. Il secondo insieme è una funzione da $\{0, 1\}$ a qualsiasi insieme che contiene $1$. È la funzione costante di valore $1$.
2. Ci sono $3^2 = 9$ funzioni. Due di esse sono $\{(0, 0), (1, 0)\}$ e $\{(0, 2), (1, 1)\}$.
3. Il prodotto è l'insieme delle funzioni $f$ su $\{0, 1\}$ con $f(0) = 0$ e $f(1) \in \{0, 1\}$. È $\{\{(0, 0), (1, 0)\}, \{(0, 0), (1, 1)\}\}$.
:::

::: answer chk:zrel-von-neumann
1. $3 = \{\emptyset, \{\emptyset\}, \{\emptyset, \{\emptyset\}\}\}$. I tre elementi sono distinti, poiché hanno rispettivamente $0$, $1$ e $2$ elementi.
2. È transitivo. L'elemento $\{\emptyset\}$ ha l'elemento $\emptyset$, e $\{\{\emptyset\}\}$ ha l'elemento $\{\emptyset\}$, ed entrambi sono nell'insieme. Non è un naturale. Il suo elemento $\{\{\emptyset\}\} = \{1\}$ non è $0$ e non contiene $0$. Per la prima domanda del @chk:zrel-recursion, $\{1\}$ non è un naturale. Ma ogni elemento di un naturale è un naturale (@exr:zrel-transitive-subsets).
3. $\bigcup S(n) = \bigcup (n \cup \{n\}) = \bigcup n \cup n$. Poiché $n$ è transitivo, $\bigcup n \subseteq n$, quindi $\bigcup S(n) = n$.
:::

::: answer chk:zrel-recursion
1. Sia $A = \{n \in \omega : n = 0 \text{ oppure } 0 \in n\}$. Allora $0 \in A$. Sia $n \in A$. Se $n = 0$, allora $0 \in \{n\} \subseteq S(n)$. Se $0 \in n$, allora $0 \in n \subseteq S(n)$. Quindi $S(n) \in A$, e $A = \omega$ per il @thm:zrel-omega-induction.
2. I valori sono $f(0) = 0$, $f(1) = 2$ e $f(2) = 4$. Quindi $f_0 = \{(0, 0)\}$, $f_1 = \{(0, 0), (1, 2)\}$ e $f_2 = \{(0, 0), (1, 2), (2, 4)\}$.
3. Nella dimostrazione che $s$ è iniettiva. Da $m \in n$ e $n \in m$ si ottiene $m \in m$: poiché $m$ è transitivo, $n \in m$ dà $n \subseteq m$, e quindi $m \in n \subseteq m$.
:::

::: answer chk:zrel-arithmetic
1. Prima $0 + 2 = 0 + S(1) = S(0 + 1) = S(S(0 + 0)) = S(S(0)) = 2$. Poi
$$ 2 \cdot 2 = 2 \cdot S(1) = 2 \cdot 1 + 2 = 2 \cdot S(0) + 2 = (2 \cdot 0 + 2) + 2 = (0 + 2) + 2 = 2 + 2 = 4 , $$
con $2 + 2 = 4$ dall'@ex:zrel-two-plus-two.
2. $2 < 4$, quindi $2 \in 4$. Poiché $4 < 2$ è falso, $4 \notin 2$.
3. La fondazione dà un elemento $y \in X$ con $y \cap X = \emptyset$. Qui $2 \cap X = \emptyset$, mentre $3 \cap X = \{2\}$ e $5 \cap X = \{2, 3\}$. Quindi $y = 2$, l'elemento minimo di $X$.
:::

::: answer chk:zrel-number-sets
1. L'intero $0$ è la classe $[(0, 0)] = \{(a, a) : a \in \omega\}$. Tre dei suoi elementi sono $(0, 0)$, $(1, 1)$ e $(2, 2)$.
2. L'insieme delle parti, per $\mathcal{P}(\mathbb{Q})$, e la separazione, per i tagli in esso.
3. Sia $C = \{q \in \mathbb{Q} : q < 1\}$. Allora $0 \in C$ e $1 \notin C$, quindi $C \ne \emptyset$ e $C \ne \mathbb{Q}$. Se $q < 1$ e $r < q$, allora $r < 1$. Se $q \in C$, allora $q < \frac{q + 1}{2} < 1$, quindi $C$ non ha elemento massimo.
:::

::: answer chk:zrel-lean
1. `example (A B a b : ZFSet) : ZFSet.pair a b ∈ ZFSet.prod A B ↔ a ∈ A ∧ b ∈ B := ZFSet.pair_mem_prod`.
2. Separazione. `ZFSet.sep` estrae le funzioni da $\mathcal{P}(A \times B)$.
3. `Ordinal.toZFSet 2` è `{∅, {∅}}`, l'insieme $2 = \{0, 1\}$.
:::

## Esercizi

::: solution exr:zrel-pairs-small
1. $(0, 0) = \{\{0\}\} = \{1\}$, con un elemento. $(0, 1) = \{\{0\}, \{0, 1\}\} = \{1, 2\}$, con due elementi. $(1, 0) = \{\{1\}, \{1, 0\}\} = \{\{1\}, 2\}$, con due elementi.
2. $(1, 2) = \{\{1\}, \{1, 2\}\}$ e $(2, 1) = \{\{2\}, \{1, 2\}\}$. Ciascuna ha due elementi.
3. Poiché $\{0\} = 1$, la coppia $(\{0\}, 0)$ è $(1, 0) = \{\{1\}, 2\}$.
:::

::: solution exr:zrel-three-four
$3 = \{\emptyset, \{\emptyset\}, \{\emptyset, \{\emptyset\}\}\}$ e $4 = \{\emptyset, \{\emptyset\}, \{\emptyset, \{\emptyset\}\}, \{\emptyset, \{\emptyset\}, \{\emptyset, \{\emptyset\}\}\}\}$.

$\bigcup 4 = 0 \cup 1 \cup 2 \cup 3 = 3$, $3 \cap 4 = 3$ e $4 \setminus 3 = \{3\}$. Inoltre $3 \in 4$ e $3 \subseteq 4$. Ma $4 \not\subseteq 3$, poiché $3 \in 4$ e $3 \notin 3$.
:::

::: solution exr:zrel-which-transitive
1. Non transitivo: $\emptyset \in \{\emptyset\}$, e $\{\emptyset\}$ è un elemento, ma $\emptyset$ non lo è.
2. Transitivo, come nel @chk:zrel-von-neumann.
3. Non transitivo: $\{\emptyset\} \in \{\{\emptyset\}\}$, ma $\{\emptyset\}$ non è un elemento.
4. Non transitivo: $1 \in 2$, ma $1 \notin \{0, 2\}$.
5. $\mathcal{P}(2) = \{0, 1, \{1\}, 2\}$. Gli elementi dei suoi elementi sono $0$ e $1$, ed entrambi sono in $\mathcal{P}(2)$. Quindi è transitivo. L'@exr:zrel-transitive-union dà questo risultato in generale.
:::

::: solution exr:zrel-small-relation
$\operatorname{dom} R = \{0, 1, 2\}$, $\operatorname{ran} R = \{1, 2\}$ e $R^{-1} = \{(1, 0), (2, 1), (2, 2)\}$.

Per $R \circ R$, segui due passi di $R$: $0 \to 1 \to 2$, $1 \to 2 \to 2$ e $2 \to 2 \to 2$. Quindi $R \circ R = \{(0, 2), (1, 2), (2, 2)\}$. Inoltre $R[\{0, 1\}] = \{1, 2\}$ e $R \restriction \{0\} = \{(0, 1)\}$.

$R$ è una funzione da $A$ ad $A$, poiché ciascuno di $0$, $1$, $2$ è la prima coordinata di esattamente una coppia. $R^{-1}$ non lo è: $0$ non è nel suo dominio, e $2$ ha i due valori $1$ e $2$.
:::

::: solution exr:zrel-pair-coordinates
1. Se $a = b$, allora $p = \{\{a\}\}$ e $\bigcap p = \{a\}$. Se $a \ne b$, allora $\bigcap p = \{a\} \cap \{a, b\} = \{a\}$.
2. $\bigcup p = \{a\} \cup \{a, b\} = \{a, b\}$. Ha un elemento esattamente quando $a = b$. Se ha due elementi, allora $\bigcup p \setminus \bigcap p = \{a, b\} \setminus \{a\} = \{b\}$.

Ora sia $p = (a, b) = (c, d)$. Per il punto 1, $\{a\} = \bigcap p = \{c\}$, quindi $a = c$. Se $\bigcup p$ ha un elemento, allora $b = a$ e $d = c$ per il punto 2, quindi $b = d$. Se ne ha due, allora $b$ e $d$ sono entrambi l'elemento di $\bigcup p \setminus \bigcap p$, quindi $b = d$.
:::

::: solution exr:zrel-other-pair
Sia $\{a, \{a, b\}\} = \{c, \{c, d\}\}$.

Prima mostriamo che $a = c$. Se $a \ne c$, allora $a \in \{c, \{c, d\}\}$ dà $a = \{c, d\}$, e $c \in \{a, \{a, b\}\}$ dà $c = \{a, b\}$. Allora $c \in a$ e $a \in c$. Questo ciclo è vietato dal @thm:zfc-no-self-member.

Quindi $a = c$, e $\{a, \{a, b\}\} = \{a, \{a, d\}\}$. L'elemento $\{a, b\}$ del membro di sinistra è $a$ oppure $\{a, d\}$. Se $\{a, b\} = a$, allora $a \in a$, il che è vietato. Quindi $\{a, b\} = \{a, d\}$. Se $b = a$, allora $\{a\} = \{a, d\}$ e $d = a = b$. Se $b \ne a$, allora $b \in \{a, d\}$ dà $b = d$.
:::

::: solution exr:zrel-union-pair
1. $\bigcup p = \{a, b\}$ e $\bigcup \bigcup p = a \cup b$. Per l'@exr:zrel-pair-coordinates, $\bigcap p = \{a\}$, quindi $\bigcap \bigcap p = a$.
2. $\bigcup \bigcap p = \bigcup \{a\} = a$. Se $a \ne b$, allora $\bigcup p \setminus \bigcap p = \{b\}$, quindi $b = \bigcup (\bigcup p \setminus \bigcap p)$.
3. Sia $(x, y) \in R$. Allora $\{x, y\} \in (x, y) \in R$, quindi $\{x, y\} \in \bigcup R$, e $x, y \in \bigcup \bigcup R$. Viceversa, sia $z \in w \in p \in R$. Allora $p = (x, y)$ per certi $x$ e $y$, e $w$ è $\{x\}$ oppure $\{x, y\}$. Quindi $z = x \in \operatorname{dom} R$ oppure $z = y \in \operatorname{ran} R$.
:::

::: solution exr:zrel-transitive-union
L'insieme $x$ è transitivo quando $z \in y \in x$ implica $z \in x$. Questo afferma che ogni elemento di $\bigcup x$ è in $x$, quindi è la condizione $\bigcup x \subseteq x$. Afferma anche che ogni $y \in x$ è un sottoinsieme di $x$, quindi è la condizione $x \subseteq \mathcal{P}(x)$.

Sia $x$ transitivo. Un elemento $y$ di $S(x) = x \cup \{x\}$ è in $x$ oppure è uguale a $x$. Nel primo caso $y \subseteq x \subseteq S(x)$, e nel secondo caso $y = x \subseteq S(x)$. Quindi $S(x)$ è transitivo. Inoltre sia $y \in \mathcal{P}(x)$ e $z \in y$. Allora $z \in x$, quindi $z \subseteq x$ poiché $x$ è transitivo, e $z \in \mathcal{P}(x)$. Quindi $\mathcal{P}(x)$ è transitivo.

L'insieme $T = \{n \in \omega : n \text{ è transitivo}\}$ contiene $0 = \emptyset$ e contiene $S(n)$ quando contiene $n$. Quindi $T = \omega$ per il @thm:zrel-omega-induction.
:::

::: solution exr:zrel-no-self-member-nat
Sia $A = \{n \in \omega : n \notin n\}$. Allora $0 \in A$, poiché $0 = \emptyset$ non ha elementi. Sia $n \in A$ e supponi che $S(n) \in S(n) = n \cup \{n\}$. Allora $S(n) = n$ oppure $S(n) \in n$. Se $S(n) = n$, allora $n \in S(n) = n$. Se $S(n) \in n$, allora $S(n) \subseteq n$, poiché $n$ è transitivo, e $n \in S(n)$ dà $n \in n$. Entrambi i casi contraddicono $n \in A$. Quindi $S(n) \in A$, e $A = \omega$.

La dimostrazione che ogni naturale è transitivo è un'induzione con il passo dell'@exr:zrel-transitive-union. Non usa la fondazione.
:::

::: solution exr:zrel-codes
1. I codici da $0$ a $4$ sono $0$, $1$, $3$, $11$ e $2059$. Il codice di $5$ è $2059 + 2^{2059}$. Poiché $2059 \log_{10} 2 \approx 619.8$, ha $620$ cifre decimali.
2. Se $a \ne b$, il codice di $(a, b)$ è $2^{2^{c(a)}} + 2^{2^{c(a)} + 2^{c(b)}}$, e il codice di $(a, a)$ è $2^{2^{c(a)}}$. Quindi i codici sono: $(0, 0)$: $2^1 = 2$; $(0, 1)$: $2^1 + 2^3 = 10$; $(1, 0)$: $2^2 + 2^3 = 12$; $(1, 1)$: $2^2 = 4$; $(0, 2)$: $2^1 + 2^9 = 514$.
3. $c(2) = 3$ e $c(3) = 11$. Quindi $\{2\}$ ha codice $2^3 = 8$, e $\{2, 3\}$ ha codice $2^3 + 2^{11} = 2056$. La coppia ha codice $2^8 + 2^{2056}$. Poiché $2056 \log_{10} 2 \approx 618.9$, ha $619$ cifre decimali.
:::

::: solution exr:zrel-recursion-proof
1. Per $k = 0$ il dominio è $S(0) = \{0\}$, e l'unica approssimazione è $f_0 = \{(0, a)\}$. Ora sia $f_k$ l'unica approssimazione con dominio $S(k)$, e sia $h = f_k \cup \{(S(k), g(f_k(k)))\}$. Poiché $S(k) \notin S(k)$, $h$ è una funzione con dominio $S(S(k))$. Soddisfa la regola in $j \in k$, dove coincide con $f_k$, e in $j = k$ per definizione. Quindi $h$ è un'approssimazione. Se $h'$ è un'altra approssimazione con dominio $S(S(k))$, allora $h' \restriction S(k)$ è un'approssimazione con dominio $S(k)$. Quindi $h' \restriction S(k) = f_k$, e $h'(S(k)) = g(h'(k)) = g(f_k(k))$. Quindi $h' = h$.
2. Siano $h$ e $h'$ con domini $S(j)$ e $S(k)$ con $j \le k$. Allora $S(j) \subseteq S(k)$ per la @prop:zrel-order-membership. La restrizione $h' \restriction S(j)$ è un'approssimazione con dominio $S(j)$, quindi è $h$ per il punto 1. Quindi $h \subseteq h'$.
3. Ogni approssimazione è un sottoinsieme di $\omega \times X$, quindi la separazione dà $H = \{h \in \mathcal{P}(\omega \times X) : h \text{ è un'approssimazione}\}$. Sia $f = \bigcup H$. Se $(n, y)$ e $(n, y')$ sono in $f$, provengono da due approssimazioni, e queste coincidono in $n$ per il punto 2. Quindi $f$ è una funzione. Il suo dominio è $\omega$, poiché $n$ è nel dominio di $f_n$. Le regole valgono: $f(0) = f_0(0) = a$, e $f(S(n)) = f_{S(n)}(S(n)) = g(f_{S(n)}(n)) = g(f(n))$. Se $f'$ soddisfa anch'essa le due regole, l'insieme $\{n \in \omega : f(n) = f'(n)\}$ è induttivo, quindi $f' = f$.
:::

::: solution exr:zrel-subset-member
Sia $m \subsetneq n$. L'ordine è totale, quindi $m < n$, $m = n$ oppure $n < m$. Il caso $m = n$ è escluso. Se $n < m$, allora $n \in m$ per la @prop:zrel-order-membership, quindi $n \in m \subseteq n$ e $n \in n$. Questo contraddice il @thm:zfc-no-self-member. Quindi $m < n$, e $m \in n$ per la @prop:zrel-order-membership.
:::

::: solution exr:zrel-transitive-subsets
1. Sia $m \in n \in \omega$. Poiché $\omega$ è transitivo (@prop:zrel-nat-transitive), $m \in \omega$.
2. Sia $X \ne \omega$. Allora $\omega \setminus X$ non è vuoto, e ha un elemento minimo $n$ per la @prop:zrel-omega-well-ordered. Se $m \in n$, allora $m < n$, quindi $m \in X$ per la scelta di $n$. Quindi $n \subseteq X$. Ora sia $m \in X$. Allora $m \ne n$, poiché $n \notin X$. Se $n < m$, allora $n \in m \subseteq X$, poiché $X$ è transitivo, e $n \in X$ è falso. Quindi $m < n$ e $m \in n$. Quindi $X \subseteq n$, e $X = n$.
3. Ogni naturale $n$ è transitivo, e $n \subseteq \omega$ poiché $\omega$ è transitivo. Inoltre $n \ne \omega$, poiché $n \in \omega$ e $n \notin n$. Viceversa, il punto 2 mostra che un insieme transitivo $x \subseteq \omega$ con $x \ne \omega$ è in $\omega$.
:::

::: solution exr:zrel-finite-sequences
1. Sia $f \colon n \to \omega$ con $n \in \omega$. Allora $n \subseteq \omega$, quindi $f \subseteq n \times \omega \subseteq \omega \times \omega$. «$f$ è una funzione da qualche $n \in \omega$ a $\omega$» è una formula con il parametro $\omega$. Quindi la separazione dà $\omega^{<\omega} = \{f \in \mathcal{P}(\omega \times \omega) : \exists n \in \omega \; f \text{ è una funzione da } n \text{ a } \omega\}$.
2. Per ogni $n \in \omega$ esiste esattamente un insieme $y = \omega^n$, per la @prop:zrel-functions-set. Il rimpiazzamento dà l'insieme $\{\omega^n : n \in \omega\}$, e l'unione dà $\omega^{<\omega} = \bigcup \{\omega^n : n \in \omega\}$.
3. Il dominio $n$ è un sottoinsieme di $2$, quindi $n$ è $0$, $1$ oppure $2$, e i valori sono in $2$. Ci sono sette successioni: $\emptyset$; $\{(0, 0)\}$ e $\{(0, 1)\}$; e $\{(0, i), (1, j)\}$ per le quattro scelte di $i, j \in 2$.
:::

::: solution exr:zrel-kuratowski-order
1. Nessun elemento di $\mathcal{M}$ contiene $x$ e non contiene $x$, quindi $x < x$ è falso. $x$ e $y$ distinti sono confrontabili per (b). Per la transitività, sia $x < y$ per un elemento $Y$ di $\mathcal{M}$ con $y \in Y$ e $x \notin Y$, e $y < z$ per un elemento $Z$ di $\mathcal{M}$ con $z \in Z$ e $y \notin Z$. Per (a), $Y \subseteq Z$ oppure $Z \subseteq Y$. Il primo caso è impossibile, poiché $y \in Y \setminus Z$. Quindi $Z \subseteq Y$. Allora $x \notin Z$ e $z \in Z$, quindi $x < z$.
2. Sia $F_x = \{y \in M : x \le y\}$. Se $x \le x'$, allora $F_{x'} \subseteq F_x$, quindi due segmenti finali qualsiasi sono confrontabili, il che è (a). Se $x < y$, allora $F_y$ contiene $y$ e non contiene $x$, il che dà (b) e mostra che $x < y$ nel nuovo ordine. Viceversa, supponiamo che $F_z$ contenga $y$ e non $x$. Allora $z \le y$, e $z \le x$ è falso, quindi $x < z$ poiché l'ordine è totale. Quindi $x < z \le y$.
3. $\{\{a, b\}, \{a\}\} = \{\{a\}, \{a, b\}\} = (a, b)$. Con $a < b$ i segmenti iniziali sono $\{y : y \le a\} = \{a\}$ e $\{y : y \le b\} = \{a, b\}$.
:::

::: solution exr:zrel-dedekind-chains
1. L'applicazione $s$ è iniettiva e $0 \notin s[\omega]$, per il @thm:zrel-omega-peano. Una catena che contiene $0$ è un insieme $K \subseteq \omega$ con $0 \in K$ e $s[K] \subseteq K$, cioè un sottoinsieme induttivo di $\omega$. Per la @def:zrel-omega ogni insieme induttivo contiene $\omega$, quindi $K = \omega$. Quindi la catena di $\{0\}$ è $\omega$. La definizione di $\omega$ prende l'intersezione di tutti gli insiemi induttivi, mentre Dedekind interseca le catene dentro un insieme dato.
2. Sia $\varphi \colon S \to S$ un'applicazione iniettiva e sia $e \in S \setminus \varphi[S]$. Sia $N$ la catena di $\{e\}$ in $S$. L'intersezione di catene è una catena, quindi $\varphi[N] \subseteq N$ e $\varphi$ ristretta a $N$ è iniettiva con $e \notin \varphi[N]$. Una catena $K \subseteq N$ con $e \in K$ è una catena in $S$, quindi $N \subseteq K$. Quindi $N$ è anche la catena di $\{e\}$ in $N$ e $N$ è un sistema di Dedekind. Viceversa, sia $N \subseteq S$ un sistema di Dedekind con $\varphi$ ed $e$. Sia $\psi$ l'applicazione che coincide con $\varphi$ su $N$ e con l'identità su $S \setminus N$. Allora $\psi$ è iniettiva e $e \notin \psi[S]$. Quindi $S$ è infinito in senso di Dedekind.
3. In ZF non esiste l'insieme di tutti gli insiemi (@thm:zfc-no-universal-set) e «può essere oggetto di pensiero» non è una formula in $\in$ e $=$. L'assioma dell'infinito prende il posto di quel ragionamento. Afferma che esiste un insieme induttivo.
:::
