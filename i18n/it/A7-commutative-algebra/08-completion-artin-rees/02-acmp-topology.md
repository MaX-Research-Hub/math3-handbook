---
title: Filtrazioni e topologia adica
source: content/A7-commutative-algebra/08-completion-artin-rees/02-acmp-topology.md
source_hash: "402fe9b4"
translator: agent
reviewed_by: ""
---

In questo capitolo $A$ è un anello commutativo con $1$, $I$ è un ideale di $A$ e $M$ è un $A$-modulo. Poniamo $I^0 = A$. I sottomoduli $I^nM$ diventano sempre più piccoli al crescere di $n$. Diciamo che due elementi sono vicini quando la loro differenza appartiene a $I^nM$ per un $n$ grande.

::: definition def:acmp-filtration (Filtrazione)
Una **filtrazione** di un $A$-modulo $M$ è una catena $M = M_0 \supseteq M_1 \supseteq M_2 \supseteq \cdots$ di sottomoduli. È una $I$-filtrazione quando $I M_n \subseteq M_{n+1}$ per ogni $n \ge 0$.
:::

::: lean def:acmp-filtration
:::

Le potenze di $I$ danno la filtrazione $M_n = I^nM$. Un sottomodulo $N \subseteq M$ ha due filtrazioni di questo tipo: quella $I$-adica $I^nN$ e la filtrazione indotta $N \cap I^nM$. Entrambe sono $I$-filtrazioni, e $I^nN \subseteq N \cap I^nM$. Quanto possano essere distanti l'una dall'altra è l'oggetto della @sec:acmp-artin-rees.

## Una topologia da una filtrazione

Sia $(M_n)$ una filtrazione di $M$. Un sottoinsieme $U \subseteq M$ è aperto quando per ogni $x \in U$ esiste un $n$ tale che $x + M_n \subseteq U$. Questo definisce una topologia su $M$. Ogni classe laterale $x + M_n$ è aperta, poiché $y \in x + M_n$ implica $y + M_n = x + M_n$. Il suo complementare è un'unione di classi laterali di $M_n$, quindi la classe è anche chiusa. L'addizione è continua, poiché $(x + M_n) + (y + M_n) \subseteq x + y + M_n$.

::: definition def:acmp-adic-topology (Topologia $I$-adica)
La **topologia $I$-adica** su un $A$-modulo $M$ è la topologia data dalla filtrazione $M_n = I^nM$. Per $M = A$ è la topologia $I$-adica dell'anello $A$.
:::

::: lean def:acmp-adic-topology
:::

In $A$ anche la moltiplicazione è continua: $(x + I^n)(y + I^n) \subseteq xy + I^n$. L'applicazione $A \times M \to M$ è continua per lo stesso motivo. La @fig:acmp-filtration mostra gli intorni $I^nM$ di $0$.

::: figure fig:acmp-filtration {fig=a7-acmp-filtration width=0.6}
I sottomoduli $M \supseteq IM \supseteq I^2M \supseteq I^3M$ disegnati come cerchi che si stringono intorno a $0$. I punti sono interi, con $M = \mathbb{Z}$ e $I = (5)$. Il numero $125$ è più vicino a $0$ di $25$, e $25$ è più vicino di $5$.
:::

Con $A = \mathbb{Z}$ e $I = (10)$, i numeri $9, 99, 999, \dots$ convergono a $-1$, poiché $10^n - 1 - (-1) = 10^n \in I^n$. In $k[x]$ con $I = (x)$, le somme $1 + x + \dots + x^{n-1}$ soddisfano $(1 - x)(1 + x + \dots + x^{n-1}) = 1 - x^n$. Quindi si avvicinano a un inverso di $1 - x$, che $k[x]$ non contiene. La prossima sezione aggiunge i limiti mancanti.

Un limite è unico solo se nessun elemento non nullo è vicino a $0$ a ogni ordine. Poniamo $K = \bigcap_{n} M_n$. Se $x$ e $y$ sono diversi e $x - y \notin K$, allora $x - y \notin M_n$ per un certo $n$, e gli insiemi aperti $x + M_n$ e $y + M_n$ sono disgiunti. Se $x - y \in K$, allora ogni insieme aperto che contiene $x$ contiene anche $y$. Quindi la topologia è di Hausdorff esattamente quando
$$ \bigcap_{n \ge 0} M_n = 0 . $$ {#eq:acmp-hausdorff}
Per la topologia $I$-adica questa è la condizione $\bigcap_n I^nM = 0$, e la @sec:acmp-krull-intersection dice quando vale. Non vale in $\mathbb{Z}/6$ per $I = (3)$, dove $I^n = I$ per ogni $n \ge 1$. Non vale nemmeno per $I = A \ne 0$, dove i soli insiemi aperti sono $\emptyset$ e $A$.

## Filtrazioni stabili

::: definition def:acmp-stable ($I$-filtrazione stabile)
Una **$I$-filtrazione stabile** di $M$ è una $I$-filtrazione $(M_n)$ per cui esiste un $c \ge 0$ tale che $I M_n = M_{n+1}$ per ogni $n \ge c$.
:::

::: lean def:acmp-stable
:::

Allora $M_{n+c} = I^nM_c$ per ogni $n \ge 0$. La filtrazione $(I^nM)$ è stabile con $c = 0$. In $\mathbb{Z}$ con $I = (2)$, la catena $\mathbb{Z}, \mathbb{Z}, \mathbb{Z}, (2), (4), (8), \dots$ è stabile con $c = 2$. La catena costante $M_n = \mathbb{Z}$ è una $I$-filtrazione che non è stabile, e la sua topologia ha solo due insiemi aperti.

::: proposition prop:acmp-same-topology (Le filtrazioni stabili danno la stessa topologia)
Siano $(M_n)$ e $(M'_n)$ due filtrazioni $I$-stabili di un $A$-modulo $M$. Allora esiste un $c \ge 0$ tale che
$$ M_{n+c} \subseteq M'_n \qquad \text{e} \qquad M'_{n+c} \subseteq M_n \qquad \text{per ogni } n \ge 0 . $$ {#eq:acmp-bounded}
Quindi entrambe le filtrazioni definiscono la topologia $I$-adica di $M$.
:::

::: proof
Scegliamo $c$ in modo che $I M_n = M_{n+1}$ e $I M'_n = M'_{n+1}$ per ogni $n \ge c$. Poiché $I M'_n \subseteq M'_{n+1}$ per ogni $n$ e $M'_0 = M$, per induzione si ottiene $I^nM \subseteq M'_n$. Quindi $M_{n+c} = I^nM_c \subseteq I^nM \subseteq M'_n$. L'altra inclusione vale per simmetria. Per l'@eq:acmp-bounded, ogni $M'_n$ contiene un $M_m$ e viceversa, quindi gli insiemi aperti sono gli stessi. Una delle due filtrazioni può essere $(I^nM)$.
:::

::: lean prop:acmp-same-topology
:::

Le due filtrazioni differiscono per uno spostamento limitato dell'indice, e questa è una condizione più forte dell'uguaglianza delle topologie. In $\mathbb{Z}$ con $I = (2)$, la catena $M_n = (4^n)$ dà la topologia $I$-adica, ma nessun $c$ soddisfa $(2^{n+c}) \subseteq (4^n)$ per ogni $n$.

::: check chk:acmp-topology
1. In $\mathbb{Z}$ con $I = (3)$, quale tra $27$, $30$ e $80$ è più vicino a $-1$?
2. Dimostra che $(M_n)$ con $M_n = (4^n)$ in $\mathbb{Z}$ non è una $(2)$-filtrazione.
3. Sia $I^2 = 0$. Descrivi gli insiemi aperti della topologia $I$-adica di $A$.
:::
