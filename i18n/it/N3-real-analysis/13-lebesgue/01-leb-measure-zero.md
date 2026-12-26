---
title: Insiemi di misura nulla
source: content/N3-real-analysis/13-lebesgue/01-leb-measure-zero.md
source_hash: "3067cd14"
translator: agent
reviewed_by: ""
---

Un insieme finito di punti può essere coperto da intervalli di lunghezza totale piccola quanto si vuole. Lo stesso vale per alcuni insiemi infiniti, se gli intervalli si accorciano abbastanza in fretta. Questa sezione dà un nome a questi insiemi e mostra che un intervallo di lunghezza positiva non è tra questi.

## Ricoprimenti di lunghezza totale piccola

Scriviamo $|I| = d - c$ per la lunghezza di un intervallo $I$ con estremi $c < d$.

::: definition def:leb-measure-zero (Misura nulla)
Un insieme $A \subseteq \mathbb{R}$ ha **misura nulla** se per ogni $\varepsilon > 0$ esistono intervalli aperti $I_1, I_2, \dots$ tali che
$$ A \subseteq \bigcup_{k \ge 1} I_k \qquad \text{e} \qquad \sum_{k \ge 1} |I_k| < \varepsilon . $$
:::

::: lean def:leb-measure-zero
:::

L'elenco di intervalli può essere finito o infinito. Un sottoinsieme di un insieme di misura nulla ha misura nulla, poiché gli stessi intervalli lo coprono. Un singolo punto $c$ ha misura nulla: l'intervallo $(c - \varepsilon/3, c + \varepsilon/3)$ lo copre. Intervalli chiusi o semiaperti darebbero la stessa nozione (@exr:leb-interval-kinds).

::: proposition prop:leb-countable-union (Unioni numerabili)
Se ciascuno degli insiemi $A_1, A_2, \dots$ ha misura nulla, allora la loro unione $A = \bigcup_n A_n$ ha misura nulla. In particolare ogni insieme numerabile ha misura nulla.
:::

::: proof
Sia $\varepsilon > 0$. Per ogni $n$ scegliamo intervalli aperti $I_{n, 1}, I_{n, 2}, \dots$ che coprono $A_n$ con lunghezza totale minore di $\varepsilon / 2^{n}$. Tutti insieme questi intervalli formano una famiglia numerabile, poiché $\mathbb{N} \times \mathbb{N}$ è numerabile. Coprono $A$, e la somma di tutte le loro lunghezze è minore di $\sum_n \varepsilon / 2^n = \varepsilon$. Un insieme numerabile è un'unione numerabile di punti, e ogni punto ha misura nulla.
:::

::: lean prop:leb-countable-union
:::

Quindi i razionali hanno misura nulla, benché siano densi in $\mathbb{R}$. Questo è il ricoprimento della @fig:leb-opening. Anche gli insiemi non numerabili possono avere misura nulla.

::: example ex:leb-cantor-null (L'insieme di Cantor)
L'insieme di Cantor $C$ è l'intersezione degli insiemi $C_n$, dove $C_n$ è l'unione di $2^n$ intervalli chiusi di lunghezza $3^{-n}$ (@def:cpt-cantor-set). Dunque $C \subseteq C_n$, e $C_n$ ha lunghezza totale $(2/3)^n$. Ingrandiamo ciascuno dei $2^n$ intervalli in un intervallo aperto di lunghezza doppia. Questi intervalli coprono $C$ con lunghezza totale $2 (2/3)^n$, che è minore di $\varepsilon$ per $n$ abbastanza grande. Quindi $C$ ha misura nulla, ma non è numerabile (@thm:cpt-cantor-set).
:::

## Gli intervalli non hanno misura nulla

I ricoprimenti qui sopra usano una quantità numerabile di intervalli. Per un intervallo $[a, b]$ la compattezza riduce ogni ricoprimento con intervalli aperti a un ricoprimento finito, e i ricoprimenti finiti non possono essere corti.

::: theorem thm:leb-interval-not-null (Ricoprimenti di un intervallo)
Sia $a < b$. Se gli intervalli aperti $I_1, I_2, \dots$ coprono $[a, b]$, allora $\sum_k |I_k| \ge b - a$. In particolare $[a, b]$ non ha misura nulla.
:::

::: proof
Per il teorema di Heine-Borel (@thm:cpt-heine-borel) l'intervallo $[a, b]$ è compatto, quindi un numero finito degli $I_k$ lo copre. Basta dimostrare la disuguaglianza per questi. Dimostriamo per induzione su $m$ che $m$ intervalli aperti che coprono $[a, b]$ hanno lunghezza totale almeno $b - a$. Per $m = 1$ l'intervallo $(c, d)$ contiene $[a, b]$, quindi $d - c > b - a$.

Sia $m \ge 2$. Un intervallo $(c, d)$ del ricoprimento contiene $a$, quindi $c < a < d$. Se $d > b$, questo intervallo ha lunghezza maggiore di $b - a$. Altrimenti $a < d \le b$, e i punti di $[d, b]$ non appartengono a $(c, d)$. Quindi gli altri $m - 1$ intervalli coprono $[d, b]$, e per induzione la somma delle loro lunghezze è almeno $b - d$. Il totale è almeno $(d - c) + (b - d) > b - a$.

Se $[a, b]$ avesse misura nulla, esisterebbe un ricoprimento di lunghezza totale minore di $b - a$. La disuguaglianza lo esclude.
:::

::: lean thm:leb-interval-not-null
:::

Un insieme di misura nulla non contiene alcun intervallo di lunghezza positiva, quindi non ha punti interni. Il viceversa è falso: l'insieme degli irrazionali in $[0, 1]$ non ha punti interni, ma non ha misura nulla. Se l'avesse, la sua unione con i razionali di $[0, 1]$ avrebbe misura nulla, e questa unione è $[0, 1]$.

La dimostrazione richiede la compattezza. I razionali di $[0, 1]$ hanno ricoprimenti di lunghezza totale piccola con una quantità numerabile di intervalli. Non ne hanno con un numero finito di intervalli: l'unione di un numero finito di intervalli chiusi è chiusa, quindi se contiene i razionali di $[0, 1]$, contiene $[0, 1]$.

::: check chk:leb-measure-zero
1. Copri l'insieme $\{1, \frac12, \frac13, \dots\}$ con intervalli di lunghezza totale minore di $\varepsilon$, usando un numero finito di intervalli.
2. Dimostra che $\mathbb{Z}$ e l'insieme dei numeri $\sqrt{q}$ con $q > 0$ razionale hanno misura nulla.
3. Dimostra che un insieme $A$ ha misura nulla esattamente quando $A \cap [-n, n]$ ha misura nulla per ogni $n$.
:::
