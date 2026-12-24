---
title: "Somme lungo una diagonale"
source: content/S21-counting-and-probability/04-pascals-triangle/04-pas-patterns.md
source_hash: "7a06276f"
translator: agent
reviewed_by: ""
---

Nella @fig:pas-opening somma i numeri $1, 3, 6, 10$, che partono dall'estremo della riga 2 e scendono verso sinistra. La somma è 20, e 20 si trova nella riga 6, sotto il 10, a destra. Lo stesso accade sulle altre diagonali: $1 + 4 + 10 = 15$, e 15 si trova nella riga 6. Questa regolarità è l'**identità della mazza da hockey**.

::: theorem thm:pas-hockey (Identità della mazza da hockey)
Siano $k$ e $n$ numeri interi con $0 \le k \le n$. Allora
$$ \binom{k}{k} + \binom{k + 1}{k} + \binom{k + 2}{k} + \dots + \binom{n}{k} = \binom{n + 1}{k + 1}. $$
:::

La @fig:pas-hockey mostra l'identità per $k = 2$ e $n = 5$. I numeri a primo membro formano una linea lunga, il manico della mazza. Il numero a secondo membro è la paletta.

::: figure fig:pas-hockey {fig=s21-pas-hockey width=0.6}
La mazza da hockey per $k = 2$ e $n = 5$: $\binom{2}{2} + \binom{3}{2} + \binom{4}{2} + \binom{5}{2} = 1 + 3 + 6 + 10 = 20 = \binom{6}{3}$.
:::

::: proof
Cominciamo con una dimostrazione per conteggio. Contiamo i sottoinsiemi di $k + 1$ elementi di $\{1, 2, \dots, n + 1\}$. Ce ne sono $\binom{n + 1}{k + 1}$. Dividiamoli secondo il loro elemento massimo $m$. Il valore di $m$ va da $k + 1$ a $n + 1$. Se l'elemento massimo è $m$, allora gli altri $k$ elementi formano un sottoinsieme di $\{1, \dots, m - 1\}$, quindi ci sono $\binom{m - 1}{k}$ sottoinsiemi di questo tipo. Per $m = k + 1, k + 2, \dots, n + 1$ questi numeri sono $\binom{k}{k}, \binom{k + 1}{k}, \dots, \binom{n}{k}$. Per il principio di addizione la loro somma è $\binom{n + 1}{k + 1}$.

La seconda dimostrazione usa la regola di Tartaglia. Usiamo l'induzione su $n$, con $k$ fissato. Per $n = k$ entrambi i membri valgono 1. Sia $n > k$ e supponiamo che l'identità sia vera per $n - 1$. Allora la somma dei primi termini fino a $\binom{n - 1}{k}$ è $\binom{n}{k + 1}$, quindi
$$ \binom{k}{k} + \dots + \binom{n - 1}{k} + \binom{n}{k} = \binom{n}{k + 1} + \binom{n}{k} = \binom{n + 1}{k + 1}, $$
per il @thm:pas-rule applicato alla riga $n + 1$ e alla posizione $k + 1$.
:::

La dimostrazione con la regola di Tartaglia fa vedere la mazza nel triangolo. La paletta $\binom{n + 1}{k + 1}$ è la somma di $\binom{n}{k}$ e del numero alla sua destra nella riga $n$. Quel numero è a sua volta una somma, e così via lungo il manico.

::: example ex:pas-gauss (La somma $1 + 2 + \dots + n$)
Per $k = 1$ il manico è $\binom{1}{1} + \binom{2}{1} + \dots + \binom{n}{1} = 1 + 2 + \dots + n$. Quindi
$$ 1 + 2 + \dots + n = \binom{n + 1}{2} = \frac{(n + 1) n}{2}. $$
Questa è la somma di Gauss di S20, Capitolo 3. Per $n = 100$ dà $\binom{101}{2} = 5050$.
:::

::: example ex:pas-pyramid (Una piramide di palline)
Delle palline sono impilate in una piramide con base triangolare. Il livello superiore ha 1 pallina, e i livelli sottostanti hanno $3, 6, 10, \dots$ palline, i numeri triangolari. Il livello $m$ dall'alto ha $\binom{m + 1}{2}$ palline. Una piramide di 4 livelli ha
$$ \binom{2}{2} + \binom{3}{2} + \binom{4}{2} + \binom{5}{2} = \binom{6}{3} = 20 $$
palline, come nella @fig:pas-hockey. I numeri $\binom{m + 2}{3} = 1, 4, 10, 20, 35, \dots$ di palline in queste piramidi sono i [[tetrahedral-number>|numeri tetraedrici]].
:::

::: pitfall pit:pas-hockey-start (Il manico inizia sul bordo)
L'identità richiede che la somma inizi da $\binom{k}{k} = 1$, sul bordo del triangolo. Se la somma inizia più in basso, sottrai la parte mancante. Per esempio,
$$ \binom{4}{2} + \binom{5}{2} + \binom{6}{2} = \binom{7}{3} - \Bigl(\binom{2}{2} + \binom{3}{2}\Bigr) = 35 - \binom{4}{3} = 35 - 4 = 31, $$
e infatti $6 + 10 + 15 = 31$.
:::

::: check chk:pas-patterns
1. Calcola $1 + 4 + 10 + 20 + 35$ con l'identità della mazza da hockey.
2. Calcola $1 + 2 + 3 + \dots + 30$ con l'identità della mazza da hockey.
3. Calcola $\binom{5}{2} + \binom{6}{2} + \binom{7}{2} + \binom{8}{2} + \binom{9}{2}$.
4. Per simmetria, ogni mazza da hockey ha un'immagine simmetrica. Scrivi l'immagine simmetrica della @fig:pas-hockey come somma di $\binom{n}{0}$, $\binom{n + 1}{1}$, e così via.
:::
