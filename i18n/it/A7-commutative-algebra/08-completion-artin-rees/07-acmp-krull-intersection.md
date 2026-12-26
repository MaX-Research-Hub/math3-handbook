---
title: Il teorema dell'intersezione di Krull
source: content/A7-commutative-algebra/08-completion-artin-rees/07-acmp-krull-intersection.md
source_hash: "6399a7cd"
translator: agent
reviewed_by: ""
---

L'applicazione $M \to \hat{M}$ ha nucleo $\bigcap_n I^nM$, cioè gli elementi vicini a $0$ a ogni ordine. Per gli anelli noetheriani il lemma di Artin-Rees determina questo nucleo.

::: theorem thm:acmp-krull-intersection (Teorema dell'intersezione di Krull)
Sia $A$ un anello noetheriano, $I$ un ideale, $M$ un $A$-modulo finitamente generato e $N = \bigcap_{n \ge 0} I^nM$.

1. $IN = N$. Esiste un $r \in I$ tale che $(1 - r)N = 0$, e
$$ N = \{ x \in M : (1 - a)x = 0 \text{ per un certo } a \in I \} . $$
2. Se $I$ è contenuto nel radicale di Jacobson di $A$, allora $N = 0$. In particolare questo vale quando $A$ è locale e $I \neq A$.
3. Se $A$ è un dominio e $I \neq A$, allora $\bigcap_{n \ge 0} I^n = 0$.
:::

::: proof
1. Sia $c$ come nel @thm:acmp-artin-rees per $N \subseteq M$. Poiché $N \subseteq I^{c+1}M$,
$$ N = N \cap I^{c+1}M = I(N \cap I^cM) = IN . $$
Il modulo $N$ è finitamente generato, per la @prop:noeth-fg-module. Applichiamo il trucco del determinante (@lem:intx-determinant-trick) all'applicazione identità di $N$. Si ottengono $a_1, \dots, a_m \in I$ con $(1 + a_1 + \dots + a_m)N = 0$, quindi $r = -(a_1 + \dots + a_m)$ soddisfa $(1 - r)N = 0$. Questo dimostra un'inclusione dell'ultima affermazione. Per l'altra, sia $x = ax$ con $a \in I$. Allora $x = a^nx \in I^nM$ per ogni $n$.
2. Abbiamo $IN = N$, e $I$ è contenuto nel radicale di Jacobson. Quindi $N = 0$ per il lemma di Nakayama (@thm:jrad-nakayama). In un anello locale il radicale di Jacobson è l'ideale massimale, che contiene ogni $I \neq A$.
3. Prendiamo $M = A$. Nel punto 1, $1 - r \neq 0$ poiché $1 \notin I$. In un dominio $(1 - r)N = 0$ dà allora $N = 0$.
:::

::: lean thm:acmp-krull-intersection
:::

Il punto 2 è l'enunciato che di solito si chiama **teorema dell'intersezione di Krull**. Il punto 3 ha la stessa dimostrazione per un modulo $M$ su un dominio in cui $ax = 0$ implica $a = 0$ oppure $x = 0$. Una condizione su $I$ è necessaria. In $\mathbb{Z}/6$ con $I = (3)$, l'intersezione è $N = (3)$, e $r = 3$ soddisfa $(1 - 3) \cdot 3 = -6 = 0$. Il completamento di $\mathbb{Z}/6$ rispetto a $(3)$ è $\mathbb{Z}/3$, che quindi dimentica $N$.

::: corollary cor:acmp-embeds (Un anello locale noetheriano si immerge nel suo completamento)
Sia $A$ un anello locale noetheriano con ideale massimale $\mathfrak{m}$, e sia $\hat{\ }$ il completamento $\mathfrak{m}$-adico.

1. Per un $A$-modulo $M$ finitamente generato l'applicazione $M \to \hat{M}$ è iniettiva. In particolare $A \to \hat{A}$ è iniettiva.
2. Ogni sottomodulo $N$ di $M$ è chiuso nella topologia $\mathfrak{m}$-adica: $N = \bigcap_{n \ge 0} (N + \mathfrak{m}^nM)$.
3. Per ogni ideale $J$ di $A$, $J\hat{A} \cap A = J$.
:::

::: proof
Il punto 1 è il punto 2 del teorema, poiché il nucleo è $\bigcap \mathfrak{m}^nM$. Per il punto 2 applichiamo il teorema a $M/N$, il cui sottomodulo $\mathfrak{m}^n(M/N)$ è $(N + \mathfrak{m}^nM)/N$. Per il punto 3 sia $a \in J\hat{A} \cap A$. L'applicazione $\hat{A} \to A/\mathfrak{m}^n$ manda $J\hat{A}$ in $(J + \mathfrak{m}^n)/\mathfrak{m}^n$. Quindi $a \in J + \mathfrak{m}^n$ per ogni $n$, e $a \in J$ per il punto 2.
:::

::: lean cor:acmp-embeds
:::

Grazie al punto 3 possiamo decidere se un elemento di $A$ appartiene a un ideale lavorando in $\hat{A}$, dove si può calcolare con le serie formali.

## Dove il teorema non vale

::: example ex:acmp-roots-of-x (Un dominio locale con $\mathfrak{m}^2 = \mathfrak{m}$)
Sia $B$ l'anello dei polinomi su $k$ in $x, x^{1/2}, x^{1/4}, x^{1/8}, \dots$. È l'unione degli anelli di polinomi $k[x^{1/2^j}]$, quindi è un dominio. Sia $\mathfrak{n}$ l'ideale degli elementi con termine noto $0$, un ideale massimale, e sia $A = B_{\mathfrak{n}}$. Ogni generatore $x^{1/2^j}$ è il quadrato di $x^{1/2^{j+1}}$, quindi $\mathfrak{n}^2 = \mathfrak{n}$, e l'ideale massimale $\mathfrak{m} = \mathfrak{n}A$ di $A$ soddisfa $\mathfrak{m}^2 = \mathfrak{m}$. Dunque $\bigcap \mathfrak{m}^n = \mathfrak{m} \neq 0$ in un dominio locale, e $\hat{A} = A/\mathfrak{m} = k$. Per il teorema $A$ non è noetheriano. La catena $(x) \subsetneq (x^{1/2}) \subsetneq (x^{1/4}) \subsetneq \cdots$ lo mostra direttamente. Anche il lemma di Artin-Rees non vale. Per $N = (x)$ si ha $N \cap \mathfrak{m}^n = N$ per ogni $n$. Una filtrazione stabile darebbe $\mathfrak{m}N = N$, quindi $x = bx$ con $b \in \mathfrak{m}$, il che è impossibile in un dominio.
:::

La @fig:acmp-krull confronta questo anello con $\mathbb{Z}$.

::: figure fig:acmp-krull {fig=a7-acmp-krull width=0.85}
A sinistra: le potenze di $(2)$ in $\mathbb{Z}$, disegnate come barre sempre più corte che hanno in comune solo $0$. A destra: le potenze di $\mathfrak{m}$ nell'anello dell'@ex:acmp-roots-of-x. Tutte le barre sono uguali, e $x$ appartiene a ogni potenza.
:::

La conclusione vale per alcuni anelli che non sono noetheriani e non vale per altri. Nell'anello dei germi in $0$ delle funzioni reali di classe $C^\infty$ sulla retta, l'ideale massimale è $(x)$, un ideale principale. La funzione $e^{-1/x^2}$, con valore $0$ in $0$, ha tutte le derivate nulle in $0$. Quindi appartiene a $(x^n)$ per ogni $n$, e l'intersezione non è nulla. La sua serie di Taylor è $0$, e nel completamento la funzione si perde.

::: pitfall
Il punto 3 del teorema non richiede un anello locale, ma il punto 2 richiede il radicale di Jacobson. Il $\mathbb{Z}$-modulo $M = \mathbb{Z}/3$ con $I = (2)$ ha $I^nM = M$ per ogni $n$, benché $\mathbb{Z}$ sia un dominio noetheriano e $I \neq \mathbb{Z}$. Qui $(1 - r)M = 0$ con $r = 4$.
:::

::: check chk:acmp-krull-intersection
1. Trova $\bigcap_n I^n$ e un $r$ come nel punto 1 per $A = \mathbb{Z}/12$ e $I = (2)$.
2. Sia $A = k[x]$ e $I = (x)$. Trova $\bigcap_n I^nM$ per $M = k[x]/(x^3(x - 1))$.
3. Sia $A$ un anello locale noetheriano e $J_1, J_2$ ideali con $J_1\hat{A} = J_2\hat{A}$. Dimostra che $J_1 = J_2$.
:::
