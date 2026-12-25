---
title: Il principio del buon ordinamento
source: content/F1-proofs/07-induction/04-well-ordering.md
source_hash: "6fc6ca26"
translator: agent
reviewed_by: ""
---

Prendi un qualsiasi insieme di numeri naturali che ha almeno un elemento, come l'insieme dei numeri pari maggiori di 1000. Ha un elemento minimo. Questo sembra troppo ovvio per richiedere una dimostrazione, ma non vale per altri sistemi numerici: i numeri razionali positivi non hanno un elemento minimo, poiché $q / 2$ è più piccolo di $q$. Questa sezione dimostra che ogni insieme non vuoto di numeri naturali ha un elemento minimo, e mostra che questo fatto è l'induzione in un'altra forma.

## Elementi minimi

::: definition def:least-element
Sia $S$ un sottoinsieme di $\mathbb{N}$. Un elemento $m \in S$ è un **elemento minimo** di $S$ se $m \leq s$ per ogni $s \in S$.
:::

Un insieme ha al più un elemento minimo: se $m$ e $m'$ sono entrambi elementi minimi, allora $m \leq m'$ e $m' \leq m$, quindi $m = m'$. Scriviamo $\min S$ per l'elemento minimo quando esiste.

::: example ex:ind-least-elements
1. L'insieme $\{14, 9, 3, 10, 6, 5\}$ ha elemento minimo 3.
2. L'insieme dei numeri primi ha elemento minimo 2.
3. L'insieme $\{n \in \mathbb{N} : n^2 > 50\}$ ha elemento minimo 8, poiché $7^2 = 49$ e $8^2 = 64$.
4. L'insieme vuoto non ha elemento minimo, poiché non ha nessun elemento.
:::

La @fig:least-element mostra un insieme con un elemento minimo e un insieme di numeri razionali privo di elemento minimo.

::: figure fig:least-element {fig=f1-least-element width=1.0}
(a) Un insieme non vuoto di numeri naturali ha un elemento minimo. (b) L'insieme $\{1, \tfrac12, \tfrac13, \dots\}$ dei numeri razionali non ha elemento minimo: i suoi elementi si addensano verso 0, che non appartiene all'insieme.
:::

Nell'insieme della @fig:least-element (b), per ogni elemento $1/n$ l'elemento $1/(n + 1)$ è più piccolo. Anche gli interi $\mathbb{Z}$ non hanno elemento minimo, poiché $z - 1 < z$.

::: theorem thm:well-ordering (Il principio del buon ordinamento)
Ogni sottoinsieme non vuoto di $\mathbb{N}$ ha un elemento minimo.
:::

::: proof
Sia $S \subseteq \mathbb{N}$ e supponiamo che $S$ non abbia elemento minimo. Dimostriamo che $S$ è vuoto. Sia $P(n)$ l'enunciato «$n \notin S$». Dimostriamo $P(n)$ per ogni $n$ per induzione forte (@thm:strong-induction).

Caso base. Se $0 \in S$, allora 0 è un elemento minimo di $S$, poiché $0 \leq s$ per ogni $s \in \mathbb{N}$. Quindi $0 \notin S$.

Passo induttivo. Sia $k \in \mathbb{N}$ e supponiamo che $0, 1, \dots, k$ non appartengano a $S$. Se $k + 1 \in S$, allora ogni elemento di $S$ è maggiore o uguale a $k + 1$, quindi $k + 1$ è un elemento minimo di $S$. Questo non è possibile, quindi $k + 1 \notin S$.

Nessun numero naturale appartiene a $S$, e quindi $S$ è vuoto. Questa è la contronominale del teorema.
:::

::: lean thm:well-ordering
:::

Il nome del teorema viene dalla teoria dell'ordine: un ordine è un buon ordinamento quando ogni sottoinsieme non vuoto ha un elemento minimo. Il **principio del buon ordinamento** afferma che l'ordine $\leq$ su $\mathbb{N}$ è un buon ordinamento.

## Il buon ordinamento dà l'induzione

Abbiamo dimostrato il buon ordinamento dall'induzione. La dimostrazione funziona anche nell'altro verso, quindi i due principi dicono la stessa cosa riguardo a $\mathbb{N}$.

::: proposition prop:well-ordering-gives-induction (Il buon ordinamento dà l'induzione)
Supponiamo che ogni sottoinsieme non vuoto di $\mathbb{N}$ abbia un elemento minimo. Sia $P(n)$ un enunciato tale che $P(0)$ sia vero e che $P(k) \Rightarrow P(k + 1)$ per ogni $k \in \mathbb{N}$. Allora $P(n)$ è vero per ogni $n \in \mathbb{N}$.
:::

::: proof
Sia $C = \{n \in \mathbb{N} : P(n) \text{ è falso}\}$, l'insieme dei controesempi. Supponiamo che $C$ non sia vuoto. Allora $C$ ha un elemento minimo $m$. Poiché $P(0)$ è vero, $m \neq 0$, quindi $m = k + 1$ per un certo $k \in \mathbb{N}$. Poiché $k < m$ e $m$ è il controesempio minimo, $k \notin C$, quindi $P(k)$ è vero. Allora $P(k + 1) = P(m)$ è vero, quindi $m \notin C$. Questa è una contraddizione, dunque $C$ è vuoto.
:::

## Il controesempio minimo

La dimostrazione della @prop:well-ordering-gives-induction fornisce un metodo di dimostrazione. Per dimostrare che $P(n)$ vale per ogni $n$, supponi che non sia così, prendi il più piccolo $n$ per cui non vale e trova un $n$ più piccolo per cui non vale nemmeno. La contraddizione mostra che non esiste alcun controesempio. Questo è il metodo del controesempio minimo. È l'induzione forte con un altro vestito, e alcune dimostrazioni sono più naturali così.

::: example ex:ind-sqrt-two (La radice quadrata di 2)
Dimostriamo che $\sqrt{2}$ non è un numero razionale. Supponiamo che lo sia. Allora l'insieme
$$ D = \{ b \in \mathbb{N} : b \geq 1 \text{ e } b\sqrt{2} \in \mathbb{N} \} $$
dei denominatori possibili non è vuoto. Sia $b$ il suo elemento minimo e sia $a = b\sqrt{2}$, quindi $\sqrt{2} = a / b$ con $a \in \mathbb{N}$.

Poiché $1 < \sqrt{2} < 2$, si ha $b < a < 2b$. Sia $b' = a - b$. Allora $0 < b' < b$. Calcoliamo
$$ b' \sqrt{2} = a\sqrt{2} - b\sqrt{2} = \frac{a^2}{b} - a = 2b - a , $$
poiché $a^2 = 2b^2$. Il numero $2b - a$ è un intero positivo, poiché $a < 2b$. Quindi $b' \in D$ e $b' < b$, il che contraddice la scelta di $b$ come elemento minimo di $D$. Quindi $\sqrt{2}$ non è razionale.
:::

La dimostrazione del @thm:no-rational-square-two nel Capitolo 3 usava i numeri pari e dispari. Scriveva anche $\sqrt{2} = p/q$ con $p$ e $q$ non entrambi pari, semplificando per 2 finché la semplificazione non si arresta; il principio del buon ordinamento è il motivo per cui si arresta. La dimostrazione qui prende una frazione per $\sqrt{2}$ e ne costruisce un'altra con denominatore più piccolo, e il principio del buon ordinamento impedisce che questo continui all'infinito. L'@exr:ind-sqrt-three usa la stessa idea per $\sqrt{3}$.

::: example ex:ind-prime-divisor (Un divisore primo)
Dimostriamo che ogni $n \geq 2$ ha un divisore primo. Supponiamo il contrario e sia $n$ il controesempio minimo. Allora $n$ non è primo, poiché un primo divide sé stesso. Quindi $n = ab$ con $2 \leq a < n$. Poiché $a < n$, il numero $a$ non è un controesempio, quindi $a$ ha un divisore primo $p$. Allora $p$ divide $a$, e $a$ divide $n$, quindi $p$ divide $n$. Ciò contraddice la scelta di $n$.
:::

::: pitfall pit:ind-not-well-ordered
Il principio del buon ordinamento è un fatto su $\mathbb{N}$ e sugli insiemi di interi limitati inferiormente, come $\{n \in \mathbb{Z} : n \geq -5\}$. È falso per $\mathbb{Z}$ e per i numeri razionali o reali positivi. In questi insiemi un ragionamento con il controesempio minimo non dimostra nulla, perché quel controesempio potrebbe non esistere. Prima di scrivere «sia $n$ il controesempio minimo», verifica che i controesempi formino un insieme non vuoto di numeri naturali, o di interi maggiori di un limite fissato.
:::

::: check chk:ind-well-ordering
1. Trova l'elemento minimo di $\{n \in \mathbb{N} : 2^n > 1000\}$.
2. L'insieme $\{x \in \mathbb{R} : x > 0\}$ ha un elemento minimo? E $\{x \in \mathbb{R} : x \geq 0\}$?
3. Nell'@ex:ind-sqrt-two, prendi $\sqrt{2} \approx 1.4 = 7/5$. Quanto valgono $b'$ e $2b - a$, e perché non contraddicono la dimostrazione?
:::
