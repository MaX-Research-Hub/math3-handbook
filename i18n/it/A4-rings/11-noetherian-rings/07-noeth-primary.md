---
title: Scomposizione primaria
source: content/A4-rings/11-noetherian-rings/07-noeth-primary.md
source_hash: "eaf07880"
translator: agent
reviewed_by: ""
---

## Ideali primari

In $\mathbb{Z}$ la scomposizione $360 = 2^3 \cdot 3^2 \cdot 5$ dà l'ideale $(360)$ come intersezione
$$ (360) = (8) \cap (9) \cap (5) , $$
dato che un numero è multiplo di $360$ esattamente quando è multiplo di $8$, di $9$ e di $5$. Gli ideali a destra sono potenze di ideali primi. In un anello che non è un dominio a fattorizzazione unica, le scomposizioni degli elementi possono non esistere, ma l'intersezione sopravvive in una nuova forma. I pezzi sono ideali primari.

::: definition def:noeth-primary (Ideale primario)
Un ideale $Q \neq R$ di un anello $R$ è un **ideale primario** se $ab \in Q$ e $a \notin Q$ implicano $b^n \in Q$ per un certo $n \geq 1$.
:::

::: lean def:noeth-primary
:::

Un ideale primo è primario, con $n = 1$. In altre parole, $Q$ è primario esattamente quando $Q \neq R$ e ogni divisore dello zero di $R/Q$ è nilpotente. La classe di $b$ è un divisore dello zero di $R/Q$ quando $ab \in Q$ per un certo $a \notin Q$, ed è nilpotente quando $b^n \in Q$.

Il *radicale* di un ideale $I$ è l'insieme
$$ \sqrt{I} = \{ a \in R : a^n \in I \text{ per un certo } n \geq 1 \} . $$
Contiene $I$. Per esempio $\sqrt{(12)} = (6)$ in $\mathbb{Z}$, e $\sqrt{(x^2, y)} = (x, y)$ in $F[x, y]$.

::: proposition prop:noeth-primary-radical (Il radicale di un ideale primario)
Se $Q$ è un ideale primario, allora $\sqrt{Q}$ è un ideale primo, ed è l'ideale primo più piccolo che contiene $Q$.
:::

::: proof
Sia $P = \sqrt{Q}$. Se $a^m \in Q$ e $b^n \in Q$, allora ogni termine $\binom{m+n}{k} a^k b^{m+n-k}$ di $(a + b)^{m+n}$ ha $k \geq m$ oppure $m + n - k \geq n$, quindi appartiene a $Q$. Quindi $a + b \in P$, e $(ra)^m = r^m a^m \in Q$ dà $ra \in P$. Inoltre $-a \in P$, quindi $P$ è un ideale. Non è $R$, poiché $1 \notin Q$. Sia $ab \in P$ con $a \notin P$. Allora $a^n b^n \in Q$ per un certo $n$, e $a^n \notin Q$. Quindi $(b^n)^k \in Q$ per un certo $k$, poiché $Q$ è primario, e $b \in P$. Quindi $P$ è primo. Un ideale primo $P'$ che contiene $Q$ contiene $P$: se $a^n \in Q \subseteq P'$, allora $a \in P'$.
:::

::: lean prop:noeth-primary-radical
:::

Se $\sqrt{Q} = P$, diciamo che $Q$ è *primario rispetto a $P$*. In $\mathbb{Z}$ gli ideali primari sono quelli dell'esempio iniziale.

::: proposition prop:noeth-primary-z (Gli ideali primari degli interi)
Gli ideali primari di $\mathbb{Z}$ sono $(0)$ e gli ideali $(p^k)$ con $p$ primo e $k \geq 1$. Il radicale di $(p^k)$ è $(p)$.
:::

::: proof
L'ideale $(0)$ è primo. Sia $p$ primo e $k \geq 1$. Se $a \in \mathbb{Z}$ è primo rispetto a $p$, allora la classe di $a$ è un elemento invertibile di $\mathbb{Z}/p^k$. Quindi un divisore dello zero di $\mathbb{Z}/p^k$ è la classe di un multiplo di $p$, e la sua $k$-esima potenza è $0$. Quindi $(p^k)$ è primario, e il suo radicale è $(p)$. Se $n > 1$ ha due fattori primi distinti, scriviamo $n = p^k m$ con $p \nmid m$ e $m > 1$. Allora $p^k m \in (n)$, ma $p^k \notin (n)$, e nessuna potenza di $m$ appartiene a $(n)$, poiché $p$ non lo divide. Quindi $(n)$ non è primario. L'ideale $(1)$ non è primario per definizione.
:::

La @fig:noeth-primary-z mostra questi ideali come colonne, una per ogni primo, e trova $(360)$ prendendo un ideale da ciascuna di tre colonne.

::: figure fig:noeth-primary-z {fig=a4-noeth-primary-z width=0.75}
Gli ideali primari $(p^k)$ di $\mathbb{Z}$ per $p = 2, 3, 5, 7$. Ogni colonna è la catena $(p) \supsetneq (p^2) \supsetneq (p^3) \supsetneq \cdots$, e ogni ideale in essa ha il radicale $(p)$ in cima. Gli ideali $(8)$, $(9)$ e $(5)$ sono contrassegnati: la loro intersezione è $(360)$.
:::

## Primario non vuol dire potenza di un primo

In $F[x, y]$ l'ideale $Q = (x^2, y)$ è primario. Il quoziente $F[x, y]/Q$ è $F[x]/(x^2)$, e i suoi elementi sono $c + dx$ con $c, d \in F$. Se $c \neq 0$, allora $c + dx$ è un elemento invertibile con inverso $c^{-1} - c^{-2} d x$. Quindi ogni divisore dello zero ha $c = 0$, e $(dx)^2 = 0$. Il radicale di $Q$ è l'ideale massimale $(x, y)$. Ma $Q$ non è una potenza di un ideale primo. Una potenza $P^k$ con $\sqrt{P^k} = (x, y)$ ha $P = (x, y)$, e
$$ (x, y)^2 = (x^2, xy, y^2) \subsetneq (x^2, y) \subsetneq (x, y) , $$
quindi $Q$ si trova strettamente tra due potenze consecutive.

::: pitfall pit:noeth-prime-power (Una potenza di un primo non è necessariamente primaria)
Non vale nemmeno il viceversa. Sia $R = F[x, y, z]/(xy - z^2)$ e sia $P$ l'ideale primo generato dalle classi di $x$ e $z$, con $R/P \cong F[y]$. Allora $xy = z^2 \in P^2$. Ma $x \notin P^2$, e nessuna potenza di $y$ appartiene a $P$, quindi $P^2$ non è primario. Tuttavia una potenza di un ideale massimale è sempre primaria, e l'@exr:noeth-two-decompositions lo dimostra per $(x, y)^2$.
:::

## Il teorema di Lasker e Noether

::: theorem thm:noeth-lasker-noether (Scomposizione primaria)
Sia $R$ un anello noetheriano. Ogni ideale $I \neq R$ è un'intersezione di un numero finito di ideali primari:
$$ I = Q_1 \cap Q_2 \cap \cdots \cap Q_r . $$
:::

::: proof
Chiamiamo un ideale $J \neq R$ *irriducibile* se $J = K \cap L$ con ideali $K$ e $L$ implica $J = K$ oppure $J = L$. Dimostriamo due affermazioni.

Primo, ogni ideale $I \neq R$ è un'intersezione di un numero finito di ideali irriducibili. Sia $\mathcal{S}$ l'insieme degli ideali $I \neq R$ che non lo sono, e supponiamo che non sia vuoto. Per il @thm:noeth-equivalent esso ha un elemento massimale $I$. Allora $I$ non è irriducibile, quindi $I = K \cap L$ con $K \neq I$ e $L \neq I$. Entrambi contengono strettamente $I$, e nessuno dei due è $R$, poiché $I = K \cap R$ darebbe $I = K$. Per la massimalità di $I$, $K$ e $L$ non appartengono a $\mathcal{S}$. Ciascuno è quindi un'intersezione finita di ideali irriducibili, e così anche $I$: una contraddizione.

Secondo, ogni ideale irriducibile $Q$ è primario. Gli ideali di $\bar R = R/Q$ corrispondono agli ideali di $R$ che contengono $Q$, e la corrispondenza del @thm:rquo-correspondence conserva le inclusioni, quindi conserva le intersezioni. Quindi l'ideale nullo di $\bar R$ è irriducibile, e $\bar R$ è noetheriano per la @prop:noeth-quotient. Mostriamo che ogni divisore dello zero $b$ di $\bar R$ è nilpotente. Sia $ab = 0$ con $a \neq 0$. Gli annullatori $\operatorname{Ann}(b^k) = \{ r : r b^k = 0 \}$ sono ideali, e formano una catena ascendente. Si arresta, quindi $\operatorname{Ann}(b^n) = \operatorname{Ann}(b^{n+1})$ per un certo $n$. Sia $y \in (a) \cap (b^n)$, diciamo $y = ra = s b^n$. Allora $yb = rab = 0$, quindi $s b^{n+1} = 0$, e $s \in \operatorname{Ann}(b^{n+1}) = \operatorname{Ann}(b^n)$. Quindi $y = s b^n = 0$, e $(a) \cap (b^n) = 0$. Poiché $0$ è irriducibile e $(a) \neq 0$, si ottiene $(b^n) = 0$. Quindi $b$ è nilpotente, e $Q$ è primario.
:::

::: lean thm:noeth-lasker-noether
:::

Lasker dimostrò il teorema per gli anelli di polinomi nel 1905 [@lasker1905]. Noether trovò questa dimostrazione per ogni anello con la condizione della catena nel 1921 [@noether1921].

In $\mathbb{Z}$ è la scomposizione in fattori primi del generatore, come nell'esempio iniziale. In $F[x, y]$ può dire di più di una scomposizione di elementi. L'ideale $I = (x^2, xy)$ è
$$ (x^2, xy) = (x) \cap (x^2, y) , $$
e la @fig:noeth-primary-xy lo verifica con le scalinate. L'ideale $(x)$ è primo e $(x^2, y)$ è primario rispetto a $(x, y)$. Un monomio appartiene a entrambi gli ideali esattamente quando è multiplo di $x^2$ o di $xy$.

::: figure fig:noeth-primary-xy {fig=a4-noeth-primary-xy width=0.9}
La scomposizione $(x^2, xy) = (x) \cap (x^2, y)$ in $F[x, y]$, con il monomio $x^a y^b$ come punto $(a, b)$. A sinistra, i monomi di $(x)$. Al centro, i monomi di $(x^2, y)$. A destra, i monomi di $(x^2, xy)$, che sono i punti che appartengono a entrambe le regioni ombreggiate.
:::

La scomposizione non è unica. Lo stesso ideale è anche $(x) \cap (x^2, xy, y^2)$, come mostra l'@exr:noeth-two-decompositions. In entrambe, i radicali sono $(x)$ e $(x, y)$. A7 dimostra che in una scomposizione minima i radicali dipendono solo da $I$, mentre gli ideali primari possono variare.

Le varietà mostrano un'ombra di ciò. Per la @prop:noeth-variety-operations, $V(x^2, xy) = V(x) \cup V(x^2, y)$, l'asse $y$ insieme all'origine. L'origine appartiene all'asse $y$, quindi la varietà non può distinguere il secondo ideale. La scomposizione dell'ideale contiene più informazioni del suo insieme degli zeri.

::: check chk:noeth-primary
1. $(12)$ è un ideale primario di $\mathbb{Z}$? E $(49)$?
2. Scrivi $(72)$ come intersezione di ideali primari di $\mathbb{Z}$.
3. Trova il radicale di $(x^3, y^2)$ in $F[x, y]$, e stabilisci se l'ideale è primario.
:::
