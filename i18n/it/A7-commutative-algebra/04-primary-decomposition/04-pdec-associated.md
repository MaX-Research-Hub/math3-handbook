---
title: Primi associati
source: content/A7-commutative-algebra/04-primary-decomposition/04-pdec-associated.md
source_hash: "84c12818"
translator: agent
reviewed_by: ""
---

Il primo teorema di unicità trova i radicali attraverso gli ideali $\operatorname{rad}(I : x)$. Su un anello noetheriano possiamo eliminare il radicale: i primi sono annulatori di singoli elementi di $A/I$. Questo punto di vista funziona per ogni modulo.

## Annulatori di elementi

Per un elemento $x$ di un $A$-modulo $M$, il suo annulatore $\operatorname{Ann}(x) = \{a \in A : ax = 0\}$ è un ideale. È l'annulatore del sottomodulo $Ax$, e $Ax \cong A/\operatorname{Ann}(x)$.

::: definition def:pdec-associated-prime (Primo associato)
Sia $M$ un $A$-modulo. Un primo $\mathfrak{p}$ di $A$ è un **primo associato** di $M$ se $\mathfrak{p} = \operatorname{Ann}(x)$ per un certo $x \in M$. L'insieme dei primi associati è $\operatorname{Ass} M$, oppure $\operatorname{Ass}_A M$ quando bisogna indicare l'anello.
:::

::: lean def:pdec-associated-prime
:::

Quindi $\mathfrak{p} \in \operatorname{Ass} M$ esattamente quando $M$ ha un sottomodulo isomorfo ad $A/\mathfrak{p}$. Per $M = A/I$ e $x \in A$, l'annulatore della classe $\bar x$ è $(I : x)$. Quindi i primi associati di $A/I$ sono i primi tra gli ideali $(I : x)$. Alcuni autori li chiamano i primi associati di $I$.

::: example ex:pdec-ass-z12 (I primi associati di $\mathbb{Z}/12$)
In $M = \mathbb{Z}/12$ l'annulatore della classe di $x$ è $(12 : x) = (12 / \gcd(12, x))$. È $(2)$ per $x = 6$ e $(3)$ per $x = 4$, mentre $x = 2$ e $x = 3$ danno gli ideali $(6)$ e $(4)$, che non sono primi. Quindi $\operatorname{Ass} \mathbb{Z}/12 = \{(2), (3)\}$, i radicali di $(12) = (4) \cap (3)$.
:::

::: example ex:pdec-ass-xy (I primi associati di $k[x, y]/(x^2, xy)$)
Sia $M = k[x, y]/I$ con $I = (x^2, xy)$. Per l'@ex:pdec-colon-xy, la classe di $y$ ha annulatore $(I : y) = (x)$, e la classe di $x$ ha $(I : x) = (x, y)$. Entrambi sono primi, quindi appartengono a $\operatorname{Ass} M$. La @prop:pdec-ass-decomposition qui sotto mostra che non ce ne sono altri.
:::

## Esistenza e divisori dello zero

::: proposition prop:pdec-ass-nonempty (Esistenza dei primi associati)
Sia $A$ noetheriano e $M$ un $A$-modulo. Ogni elemento massimale dell'insieme degli ideali $\operatorname{Ann}(x)$ con $x \neq 0$ è primo. Quindi se $M \neq 0$, allora $\operatorname{Ass} M$ non è vuoto, e ogni $\operatorname{Ann}(x)$ con $x \neq 0$ è contenuto in un primo associato.
:::

::: proof
Sia $\operatorname{Ann}(x)$ massimale nell'insieme. Non è $A$, poiché $x \neq 0$. Sia $ab \in \operatorname{Ann}(x)$ con $b \notin \operatorname{Ann}(x)$. Allora $bx \neq 0$, e $\operatorname{Ann}(bx)$ contiene $\operatorname{Ann}(x)$ e $a$. Per la massimalità $\operatorname{Ann}(bx) = \operatorname{Ann}(x)$, quindi $a \in \operatorname{Ann}(x)$. Per il resto, l'insieme non è vuoto quando $M \neq 0$. Poiché $A$ è noetheriano, ogni elemento dell'insieme è contenuto in uno massimale.
:::

::: lean prop:pdec-ass-nonempty
:::

Un elemento $a \in A$ è un divisore dello zero su $M$ se $ax = 0$ per un certo $x \neq 0$ in $M$. Per $M = A \neq 0$ questi sono $0$ e i divisori dello zero della @def:rng-zero-divisor.

::: theorem thm:pdec-zero-divisors (Divisori dello zero e primi associati)
Sia $A$ noetheriano e $M$ un $A$-modulo. L'insieme dei divisori dello zero su $M$ è l'unione dei primi associati di $M$.
:::

::: proof
Ogni elemento di $\mathfrak{p} = \operatorname{Ann}(x) \in \operatorname{Ass} M$ annulla $x \neq 0$, quindi è un divisore dello zero. Viceversa, se $ax = 0$ con $x \neq 0$, allora $a \in \operatorname{Ann}(x)$, che per la @prop:pdec-ass-nonempty è contenuto in un primo associato.
:::

::: lean thm:pdec-zero-divisors
:::

L'@exr:pdec-zero-divisors dà un esempio in cui la condizione della catena non vale. Per $\mathbb{Z}/12$ i divisori dello zero sono le classi in $(2) \cup (3)$ (@fig:pdec-zero-divisors). Con la @prop:pdec-ass-decomposition qui sotto, $a$ è un divisore dello zero modulo $I$ esattamente quando $a$ appartiene all'unione dei radicali di una decomposizione minimale.

::: figure fig:pdec-zero-divisors {fig=a7-pdec-zero-divisors width=0.6}
Le dodici classi di $\mathbb{Z}/12$ su una circonferenza. Le classi in $(2)$ sono $0, 2, 4, 6, 8, 10$, e quelle in $(3)$ sono $0, 3, 6, 9$. Insieme sono gli otto divisori dello zero di $\mathbb{Z}/12$, compreso $0$. Le altre quattro classi $1, 5, 7, 11$ sono gli elementi invertibili.
:::

## Successioni esatte e localizzazione

::: proposition prop:pdec-ass-exact (Primi associati, successioni esatte e localizzazioni)
Sia $M$ un $A$-modulo.

1. Per una successione esatta $0 \to M' \to M \to M'' \to 0$, si ha $\operatorname{Ass} M' \subseteq \operatorname{Ass} M \subseteq \operatorname{Ass} M' \cup \operatorname{Ass} M''$.
2. Per un primo $\mathfrak{p}$, $\operatorname{Ass}(A/\mathfrak{p}) = \{\mathfrak{p}\}$.
3. Sia $A$ noetheriano e $S$ un insieme moltiplicativo. Allora $\operatorname{Ass}_{S^{-1}A} S^{-1}M$ è formato dagli $S^{-1}\mathfrak{p}$ per i $\mathfrak{p} \in \operatorname{Ass} M$ che non incontrano $S$.
:::

::: proof
Per il punto 2, un elemento $\bar x \neq 0$ del dominio $A/\mathfrak{p}$ soddisfa $a \bar x = 0$ esattamente quando $a \in \mathfrak{p}$. Quindi ogni elemento non nullo ha annulatore $\mathfrak{p}$, e $0$ ha annulatore $A$.

Per il punto 1, consideriamo $M'$ come un sottomodulo di $M$. Un elemento di $M'$ ha lo stesso annulatore in $M$, e questo dà la prima inclusione. Sia $\mathfrak{p} = \operatorname{Ann}(x)$ con $x \in M$, quindi $Ax \cong A/\mathfrak{p}$. Se $Ax \cap M' \neq 0$, contiene un $y \neq 0$, e $\operatorname{Ann}(y) = \mathfrak{p}$ per il punto 2, quindi $\mathfrak{p} \in \operatorname{Ass} M'$. Se $Ax \cap M' = 0$, allora $Ax$ è isomorfo alla sua immagine in $M''$, quindi l'immagine di $x$ ha annulatore $\mathfrak{p}$, e $\mathfrak{p} \in \operatorname{Ass} M''$.

Per il punto 3, sia $\mathfrak{p} = \operatorname{Ann}(x)$ con $\mathfrak{p} \cap S = \emptyset$. Se $(a/s)(x/1) = 0$, allora $tax = 0$ per un certo $t \in S$, quindi $ta \in \mathfrak{p}$ e $a \in \mathfrak{p}$. Quindi $\operatorname{Ann}(x/1) = S^{-1}\mathfrak{p}$, un primo per il @thm:lclz-prime-correspondence. Viceversa, sia $\operatorname{Ann}(x/s)$ un primo di $S^{-1}A$. Per lo stesso teorema è $S^{-1}\mathfrak{p}$ per un primo $\mathfrak{p}$ che non incontra $S$, ovvero la sua contrazione. Poiché $A$ è noetheriano, $\mathfrak{p} = (a_1, \dots, a_n)$. Da $(a_i/1)(x/s) = 0$ si ottiene $t_i \in S$ con $t_i a_i x = 0$. Poniamo $t = t_1 \cdots t_n$. Allora $\mathfrak{p} \subseteq \operatorname{Ann}(tx)$. Se $b tx = 0$, allora $(b/1)(x/s) = 0$, quindi $b \in \mathfrak{p}$. Dunque $\operatorname{Ann}(tx) = \mathfrak{p}$, e $\mathfrak{p} \in \operatorname{Ass} M$.
:::

::: lean prop:pdec-ass-exact
:::

::: proposition prop:pdec-ass-finite (Un numero finito di primi associati)
Sia $A$ noetheriano e $M$ un $A$-modulo finitamente generato. Allora $M$ ha una catena di sottomoduli $0 = M_0 \subsetneq M_1 \subsetneq \dots \subsetneq M_n = M$ con $M_i / M_{i - 1} \cong A/\mathfrak{p}_i$ per primi $\mathfrak{p}_i$. Per ogni tale catena, $\operatorname{Ass} M \subseteq \{\mathfrak{p}_1, \dots, \mathfrak{p}_n\}$. In particolare $\operatorname{Ass} M$ è finito.
:::

::: proof
Il modulo $M$ è noetheriano per la @prop:noeth-fg-module. Se $M \neq 0$, la @prop:pdec-ass-nonempty dà $x_1$ con $\operatorname{Ann}(x_1) = \mathfrak{p}_1$ primo, e poniamo $M_1 = A x_1 \cong A/\mathfrak{p}_1$. Se $M_1 \neq M$, lo stesso passo in $M/M_1$ dà $M_2 \supsetneq M_1$ con $M_2/M_1 \cong A/\mathfrak{p}_2$, e così via. La catena cresce strettamente, quindi raggiunge $M$. Per l'inclusione, il punto 1 della @prop:pdec-ass-exact applicato a $0 \to M_{i - 1} \to M_i \to A/\mathfrak{p}_i \to 0$ dà $\operatorname{Ass} M_i \subseteq \operatorname{Ass} M_{i - 1} \cup \{\mathfrak{p}_i\}$, per il punto 2. L'induzione su $i$ completa la dimostrazione.
:::

::: lean prop:pdec-ass-finite
:::

L'inclusione può essere stretta. Per $M = \mathbb{Z}$ la catena $0 \subsetneq 2\mathbb{Z} \subsetneq \mathbb{Z}$ ha i fattori $\mathbb{Z}$ e $\mathbb{Z}/2$, quindi i primi $(0)$ e $(2)$. Ma $\operatorname{Ass} \mathbb{Z} = \{(0)\}$, poiché ogni intero non nullo ha annulatore $(0)$.

## Primi associati e supporti

::: theorem thm:pdec-ass-supp (Primi associati e supporto)
Sia $A$ noetheriano e $M$ un $A$-modulo finitamente generato. Allora $\operatorname{Ass} M \subseteq \operatorname{Supp} M$, e gli elementi minimali di $\operatorname{Ass} M$ e di $\operatorname{Supp} M$ sono gli stessi. Sono i primi minimali sopra $\operatorname{Ann}(M)$.
:::

::: proof
Sia $\mathfrak{p} = \operatorname{Ann}(x)$. Nessun $s \notin \mathfrak{p}$ annulla $x$, quindi $x/1 \neq 0$ in $M_{\mathfrak{p}}$, e $\mathfrak{p} \in \operatorname{Supp} M$.

Sia $\mathfrak{p}$ un elemento minimale di $\operatorname{Supp} M$. Allora $M_{\mathfrak{p}} \neq 0$, e $A_{\mathfrak{p}}$ è noetheriano per la @prop:nart-stability. Quindi $M_{\mathfrak{p}}$ ha un primo associato, per la @prop:pdec-ass-nonempty. Per il punto 3 della @prop:pdec-ass-exact, è $\mathfrak{p}' A_{\mathfrak{p}}$ per un certo $\mathfrak{p}' \in \operatorname{Ass} M$ con $\mathfrak{p}' \subseteq \mathfrak{p}$. Ora $\mathfrak{p}' \in \operatorname{Supp} M$ per la prima parte, quindi $\mathfrak{p}' = \mathfrak{p}$ per minimalità. Quindi gli elementi minimali di $\operatorname{Supp} M$ appartengono ad $\operatorname{Ass} M$. Sono anche minimali lì, poiché $\operatorname{Ass} M \subseteq \operatorname{Supp} M$.

Per il @thm:lclz-support, $\operatorname{Supp} M = V(\operatorname{Ann}(M))$, quindi i suoi elementi minimali sono i primi minimali sopra $\operatorname{Ann}(M)$. Per la @prop:prsp-minimal-exist ogni elemento di $\operatorname{Supp} M$ contiene uno di essi. Sia $\mathfrak{p}$ minimale in $\operatorname{Ass} M$. Contiene un elemento minimale $\mathfrak{p}_0$ di $\operatorname{Supp} M$, che appartiene ad $\operatorname{Ass} M$. Quindi $\mathfrak{p} = \mathfrak{p}_0$.
:::

::: lean thm:pdec-ass-supp
:::

Per $M = A/I$ il teorema dice che i primi minimali di $I$ sono primi associati di $A/I$, e che ogni primo associato contiene uno di essi. Con l'@eq:lclz-supp-cyclic, $\operatorname{Supp}(A/I) = V(I)$. La @fig:pdec-ass-supp rappresenta entrambi gli insiemi per $I = (x^2, xy)$.

::: figure fig:pdec-ass-supp {fig=a7-pdec-ass-supp width=0.85}
A sinistra, il supporto di $k[x, y]/(x^2, xy)$ in $\operatorname{Spec} k[x, y]$: tutti i primi che contengono $(x)$, cioè il punto generico della retta $x = 0$ e i suoi punti chiusi. A destra, i suoi due primi associati: il punto generico $(x)$ della retta, e l'origine $(x, y)$, che è immersa.
:::

## I primi di una decomposizione

::: proposition prop:pdec-ass-decomposition (I radicali sono i primi associati)
Sia $A$ noetheriano e $I = \mathfrak{q}_1 \cap \dots \cap \mathfrak{q}_r$ una decomposizione primaria minimale, con $\mathfrak{p}_i = \operatorname{rad}(\mathfrak{q}_i)$. Allora $\operatorname{Ass}(A/I) = \{\mathfrak{p}_1, \dots, \mathfrak{p}_r\}$.
:::

::: proof
Se $(I : x)$ è primo, allora coincide con il suo radicale, quindi è uno dei $\mathfrak{p}_i$ per il @thm:pdec-first-uniqueness. Viceversa, fissiamo $i$ e scegliamo $x_i \in \bigcap_{j \neq i} \mathfrak{q}_j$ con $x_i \notin \mathfrak{q}_i$. Allora $(I : x_i) = (\mathfrak{q}_i : x_i)$ è $\mathfrak{p}_i$-primario per il @lem:pdec-colon-primary. Per la @prop:nart-radical-power contiene $\mathfrak{p}_i^n$ per un certo $n \ge 1$, quindi $\mathfrak{p}_i^n x_i \subseteq I$. Prendiamo il più piccolo $n$ di questo tipo e un $y \in \mathfrak{p}_i^{n - 1} x_i$ con $y \notin I$, dove $\mathfrak{p}_i^0 = A$. Allora $\mathfrak{p}_i y \subseteq I$, e $y \notin \mathfrak{q}_i$, poiché $y$ appartiene a ogni altro $\mathfrak{q}_j$. Quindi $(I : y) = (\mathfrak{q}_i : y)$ è $\mathfrak{p}_i$-primario e contiene $\mathfrak{p}_i$. Dunque $(I : y) = \mathfrak{p}_i$.
:::

::: lean prop:pdec-ass-decomposition
:::

Quindi per $I = (x^2, xy)$, $\operatorname{Ass}(A/I) = \{(x), (x, y)\}$, come previsto dall'@ex:pdec-ass-xy. In $\mathbb{Z}/12$ la proposizione ritrova l'@ex:pdec-ass-z12.

::: check chk:pdec-associated
1. Trova $\operatorname{Ass} \mathbb{Z}/8$ e $\operatorname{Ass} (\mathbb{Z} \oplus \mathbb{Z}/6)$.
2. Quali classi in $k[x, y]/(x^2, xy)$ hanno annulatore $(x, y)$?
3. $1 + x$ è un divisore dello zero in $k[x, y]/(x^2, xy)$?
:::
