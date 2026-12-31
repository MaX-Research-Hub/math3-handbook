---
title: Fattori e fattorizzazioni
source: content/D3-graph-theory/03-factors/01-fctr-factors.md
source_hash: "e580a516"
translator: agent
reviewed_by: ""
---

Un accoppiamento perfetto è un sottografo ricoprente in cui ogni vertice ha grado 1. Questa sezione dà un nome ai sottografi ricoprenti con grado fissato e ai modi di dividere un grafo in questi sottografi.

## Fattori

::: definition def:fctr-factor (Fattore)
Un **fattore** di un grafo $G$ è un sottografo ricoprente di $G$, cioè un sottografo $H$ con $V(H) = V(G)$.
:::

::: lean def:fctr-factor
:::

Un fattore è determinato dal suo insieme di archi, e spesso identifichiamo il fattore con questo insieme.

::: definition def:fctr-k-factor ($k$-fattore)
Sia $k \ge 0$. Un **k-fattore** di $G$ è un fattore di $G$ in cui ogni vertice ha grado $k$.
:::

::: lean def:fctr-k-factor
:::

Gli archi di un 1-fattore formano un accoppiamento perfetto, e ogni accoppiamento perfetto è l'insieme degli archi di un 1-fattore. Un 2-fattore è un insieme di cicli disgiunti che insieme passano per tutti i vertici del grafo. Un ciclo hamiltoniano è un 2-fattore con un solo ciclo. Un $k$-fattore di un grafo con $n$ vertici ha $kn/2$ archi, quindi $kn$ è pari. In particolare un grafo con un numero dispari di vertici non ha 1-fattori.

::: definition def:fctr-factorization (Fattorizzazione)
Una *fattorizzazione* di $G$ è un insieme di fattori di $G$ i cui insiemi di archi formano una partizione di $E(G)$. Una **1-fattorizzazione** è una fattorizzazione in 1-fattori, e una **2-fattorizzazione** è una fattorizzazione in 2-fattori. Un grafo è *1-fattorizzabile* oppure *2-fattorizzabile* quando ha una fattorizzazione di questo tipo.
:::

::: lean def:fctr-factorization
:::

Un grafo che ha una $k$-fattorizzazione è regolare e il suo grado è un multiplo di $k$. Una 1-fattorizzazione di un grafo $r$-regolare equivale a una colorazione degli archi con $r$ colori: ogni classe di colore è un accoppiamento perfetto. Quindi un grafo $r$-regolare $G$ è 1-fattorizzabile se e solo se $\chi'(G) = r$. Il Capitolo 6 studia le colorazioni degli archi da questo punto di vista.

## Grafi completi e grafi bipartiti

Il torneo della @fig:fctr-opening è una 1-fattorizzazione di $K_6$. La stessa costruzione funziona per tutti i grafi completi di ordine pari.

::: theorem thm:fctr-complete-one-factorization (Grafi completi di ordine pari) {lean="none: Mathlib has no 1-factorizations; the explicit construction is long"}
Per ogni $n \ge 1$ il grafo completo $K_{2n}$ ha una 1-fattorizzazione.
:::

::: proof
La @prop:col-round-robin dà una colorazione degli archi di $K_{2n}$ con $2n - 1$ colori. Ogni classe di colore è un accoppiamento, quindi ha al più $n$ archi. Ci sono $n(2n - 1)$ archi distribuiti in $2n - 1$ classi, quindi ogni classe ha esattamente $n$ archi ed è un accoppiamento perfetto.

Ecco la colorazione in forma esplicita. Prendi i vertici $\infty$ e $0, 1, \dots, 2n - 2$, e conta modulo $2n - 1$. Il fattore $F_i$ per $i = 0, \dots, 2n - 2$ ha l'arco $\infty i$ e gli archi $\{i - j, i + j\}$ per $j = 1, \dots, n - 1$. Un arco $ab$ con $a, b \ne \infty$ appartiene a $F_i$ quando $a + b \equiv 2i$. Poiché $2n - 1$ è dispari, 2 ha un inverso modulo $2n - 1$, quindi esiste esattamente un $i$ di questo tipo. L'arco $\infty a$ appartiene solo a $F_a$.
:::

La dimostrazione del prossimo teorema toglie un accoppiamento perfetto alla volta.

::: theorem thm:fctr-regular-bipartite (Kőnig) {lean="none: Mathlib has Hall's theorem, but the induction on k that removes one perfect matching at a time is long"}
Sia $k \ge 1$. Ogni grafo bipartito $k$-regolare ha una 1-fattorizzazione.
:::

::: proof
Per induzione su $k$. Per il @cor:match-regular il grafo $G$ ha un accoppiamento perfetto $M$. Allora $G - M$ è un grafo bipartito $(k - 1)$-regolare. Per $k = 1$ non ha archi, e $\{M\}$ è la fattorizzazione. Per $k \ge 2$ ha una 1-fattorizzazione per induzione, e $M$ la completa.
:::

La dimostrazione del @cor:match-regular conta gli archi e non usa l'ipotesi che il grafo sia semplice. Quindi il teorema vale anche per i multigrafi bipartiti.

Un grafo regolare non bipartito può non essere 1-fattorizzabile, anche quando ha un 1-fattore. Il grafo di Petersen della @fig:fctr-every-edge è cubico e ha un accoppiamento perfetto, ma non ha 1-fattorizzazioni. Il Capitolo 6 lo dimostra con le colorazioni degli archi. Nella @sec:fctr-petersen un ponte dà un ostacolo più semplice.

::: check chk:fctr-factors
1. Scrivi il turno della @fig:fctr-opening che contiene l'arco $5\,2$.
2. Sia $G$ un grafo bipartito $k$-regolare con parti $X$ e $Y$ e con $k \ge 1$. Dimostra che $\lvert X \rvert = \lvert Y \rvert$.
3. Per quali $n$ e $r$ un grafo $r$-regolare con $n$ vertici può avere un 1-fattore?
:::
