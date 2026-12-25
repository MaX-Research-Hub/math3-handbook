---
title: Filtri, ultrafiltri e teorema di Stone
source: content/F2-logic/02-boolean-algebras-sat/05-bool-ultrafilters.md
source_hash: "bb1df2ec"
translator: agent
reviewed_by: ""
---

Un'algebra di Boole infinita potrebbe non avere atomi, quindi la dimostrazione del @thm:bool-finite-representation non si estende. M. H. Stone dimostrò nel 1936 che ogni algebra di Boole è isomorfa a un'algebra di insiemi [@stone1936]. La sua dimostrazione sostituisce gli atomi con ideali massimali, e noi usiamo la nozione duale. Un atomo $a$ di un'algebra finita è determinato dall'insieme degli elementi sopra di esso, e questi insiemi hanno una descrizione che ha senso in ogni algebra di Boole. Sono gli ultrafiltri.

## Filtri

::: definition def:bool-filter (Filtro)
Un **filtro** di un'algebra di Boole $B$ è un sottoinsieme $F \subseteq B$ tale che $1 \in F$; se $a, b \in F$ allora $a \wedge b \in F$; e se $a \in F$ e $a \leq b$ allora $b \in F$. Il filtro è proprio se $0 \notin F$.
:::

::: lean def:bool-filter
:::

Un filtro è un insieme di elementi «grandi», ed è proprio quando non contiene tutto. Esempi:

1. Per ogni $a \in B$, l'insieme $\{b : a \leq b\}$ è un filtro, il filtro principale di $a$. È proprio quando $a \neq 0$.
2. In $\mathcal{P}(\mathbb{N})$, gli insiemi cofiniti formano un filtro proprio che non è principale.
3. In $\mathcal{L}_V$, per un insieme $\Gamma$ di formule, le classi $[\varphi]$ con $\Gamma \models \varphi$ formano un filtro. È proprio esattamente quando $\Gamma$ è soddisfacibile, per la @prop:plf-consequence-unsat.

La nozione duale, con $0$, $\vee$ e «sotto», è quella di ideale.

Se $F$ è un filtro e $b \in B$, allora l'insieme $\{c : u \wedge b \leq c \text{ per qualche } u \in F\}$ è un filtro. È il filtro più piccolo che contiene $F$ e $b$, il filtro generato da $F$ e $b$. È proprio esattamente quando $u \wedge b \neq 0$ per ogni $u \in F$.

## Ultrafiltri

::: definition def:bool-ultrafilter (Ultrafiltro)
Un **ultrafiltro** di $B$ è un filtro proprio $U$ che non è contenuto in alcun altro filtro proprio. Scriviamo $\operatorname{Ult}(B)$ per l'insieme degli ultrafiltri di $B$.
:::

::: lean def:bool-ultrafilter
:::

Quindi un ultrafiltro è un elemento massimale dell'insieme dei filtri propri, ordinato per $\subseteq$. In un'algebra di Boole finita, gli ultrafiltri sono i filtri principali degli atomi (@fig:bool-ultrafilter).

::: figure fig:bool-ultrafilter {fig=f2-bool-ultrafilter width=0.55}
Il cubo $\mathcal{P}(\{a, b, c\})$ con l'ultrafiltro degli insiemi che contengono $a$ contrassegnato. È l'insieme degli elementi sopra l'atomo $\{a\}$, e di ogni coppia formata da un insieme $A$ e dal suo complementare contiene esattamente uno.
:::

::: proposition prop:bool-ultrafilter-char (Ultrafiltri)
Per un filtro proprio $U$ di $B$, queste condizioni sono equivalenti:

1. $U$ è un ultrafiltro;
2. per ogni $a \in B$, $a \in U$ oppure $a' \in U$;
3. per ogni $a, b \in B$, se $a \vee b \in U$ allora $a \in U$ oppure $b \in U$.
:::

::: proof
Dimostriamo che 1 e 2 sono equivalenti; l'@exr:bool-ultrafilter-char aggiunge 3. Sia $U$ un ultrafiltro e $a \notin U$. Il filtro generato da $U$ e $a$ è più grande di $U$, quindi non è proprio, e $u \wedge a = 0$ per un certo $u \in U$. Allora $u = u \wedge (a \vee a') = u \wedge a'$, quindi $u \leq a'$ e $a' \in U$. Viceversa, supponiamo che $U$ soddisfi la 2, e sia $G \supseteq U$ un filtro con qualche $a \in G \setminus U$. Allora $a' \in U \subseteq G$, quindi $0 = a \wedge a' \in G$, e $G$ non è proprio.
:::

::: lean prop:bool-ultrafilter-char
:::

Gli ultrafiltri sono gli omomorfismi in $\mathbf{2}$ sotto altra forma. Se $g \colon B \to \mathbf{2}$ è un omomorfismo, allora $\{a : g(a) = 1\}$ è un ultrafiltro. Se $U$ è un ultrafiltro, la funzione $g_U(a) = 1$ per $a \in U$ e $g_U(a) = 0$ altrimenti è un omomorfismo: conserva $\wedge$ perché $U$ è un filtro, e i complementari per la @prop:bool-ultrafilter-char. Per $\mathcal{L}_V$ questo dice che gli ultrafiltri sono di nuovo le assegnazioni di verità: $v$ dà l'ultrafiltro delle classi delle formule che $v$ soddisfa.

## Lemma dell'ultrafiltro

::: lemma lem:bool-ultrafilter-exists (Lemma dell'ultrafiltro, caso numerabile)
Sia $B$ un'algebra di Boole numerabile. Ogni filtro proprio $F$ di $B$ è contenuto in un ultrafiltro.
:::

::: proof
Elenchiamo gli elementi di $B$ come $b_0, b_1, b_2, \dots$. Sia $F_0 = F$. Dato un filtro proprio $F_k$, sia $F_{k+1}$ il filtro generato da $F_k$ e $b_k$ se è proprio, e il filtro generato da $F_k$ e $b_k'$ altrimenti. Il secondo è proprio in quel caso: se $u \wedge b_k = 0$ e $w \wedge b_k' = 0$ con $u, w \in F_k$, allora $u \leq b_k'$ e $w \leq b_k$, quindi $u \wedge w \leq b_k' \wedge b_k = 0$ e $0 \in F_k$, il che è falso.

Sia $U$ l'unione della catena $F_0 \subseteq F_1 \subseteq \dots$. Ogni condizione nella definizione di filtro coinvolge al più due elementi, che stanno in un $F_k$, quindi $U$ è un filtro, e $0 \notin U$. Per ogni $k$, $b_k$ oppure $b_k'$ sta in $F_{k+1} \subseteq U$. Per la @prop:bool-ultrafilter-char, $U$ è un ultrafiltro.
:::

::: lean lem:bool-ultrafilter-exists
:::

La dimostrazione prende una decisione per ogni elemento, nell'ordine dell'elenco. Per un $B$ più che numerabile, come $\mathcal{P}(\mathbb{N})$, un elenco non esiste. Il lemma vale comunque, ma la sua dimostrazione richiede il lemma di Zorn, e la dà la sezione di collegamento di questo capitolo.

## Teorema di rappresentazione di Stone

::: theorem thm:bool-stone (Teorema di rappresentazione di Stone)
Sia $B$ un'algebra di Boole in cui ogni filtro proprio è contenuto in un ultrafiltro, per esempio una numerabile. Sia $X = \operatorname{Ult}(B)$ e $s(a) = \{U \in X : a \in U\}$. Allora $s$ è un omomorfismo iniettivo da $B$ a $\mathcal{P}(X)$. Quindi $B$ è isomorfa all'algebra di Boole $s(B)$ dei sottoinsiemi di $X$.
:::

::: proof
Per un ultrafiltro $U$, $a \wedge b \in U$ esattamente quando $a \in U$ e $b \in U$, poiché $U$ è un filtro, quindi $s(a \wedge b) = s(a) \cap s(b)$. Per la @prop:bool-ultrafilter-char, esattamente uno tra $a$ e $a'$ sta in $U$, quindi $s(a') = X \setminus s(a)$. Quindi $s$ è un omomorfismo.

Sia $a \neq b$. Allora $a \not\leq b$ oppure $b \not\leq a$; diciamo $a \not\leq b$. Allora $a \wedge b' \neq 0$, altrimenti $a = a \wedge (b \vee b') = a \wedge b$. Il filtro principale di $a \wedge b'$ è proprio, quindi è contenuto in un ultrafiltro $U$. Allora $a \in U$ e $b' \in U$, quindi $b \notin U$. Quindi $U \in s(a) \setminus s(b)$, e $s(a) \neq s(b)$.
:::

::: lean thm:bool-stone
:::

L'applicazione $s$ è la **rappresentazione di Stone** di $B$. Per una $B$ finita gli ultrafiltri sono i filtri principali degli atomi, e $s$ è l'applicazione $h$ del @thm:bool-finite-representation. Per $\mathcal{L}_V$, $X$ è l'insieme delle assegnazioni di verità su $V$ e $s([\varphi])$ è l'insieme delle assegnazioni che soddisfano $\varphi$. Quindi ogni formula è rappresentata dall'insieme delle assegnazioni che la soddisfano, e la relazione $\models$ diventa l'inclusione degli insiemi di assegnazioni, come nel Capitolo 1.

::: check chk:bool-ultrafilters
1. Elenca gli ultrafiltri di $\mathcal{P}(\{a, b, c\})$.
2. L'insieme $\{A \subseteq \{a, b, c\} : a \in A \text{ e } b \in A\}$ è un filtro? È un ultrafiltro?
3. In $\mathcal{L}_{\{p, q\}}$, quale ultrafiltro corrisponde all'assegnazione $p = 1$, $q = 0$? Indica l'atomo che contiene.
:::
