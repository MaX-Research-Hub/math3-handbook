---
title: Calibro grande e numero cromatico grande
source: content/D3-graph-theory/05-vertex-coloring/04-vcol-erdos-girth.md
source_hash: "ffe45321"
translator: agent
reviewed_by: ""
---

Un grafo con calibro grande sembra un albero vicino a ogni vertice: la palla di raggio $r$ attorno a un vertice è un albero quando il calibro è maggiore di $2r + 1$. Gli alberi richiedono due colori. Nel 1959 P. Erdős dimostrò che un grafo può sembrare un albero vicino a ogni vertice e richiedere comunque molti colori [@erdos1959]. La sua dimostrazione mantiene una promessa fatta nelle note di D1, Capitolo 13. Usa un grafo casuale e solo la probabilità finita di D1, Capitolo 15.

::: theorem thm:vcol-erdos-girth (Teorema di Erdős su calibro e numero cromatico) {lean="none: Mathlib has the random graph G(V, p), but not the bounds on short cycles and independent sets in it"}
Per ogni intero $k \ge 1$ e $g \ge 3$, esiste un grafo con calibro maggiore di $g$ e numero cromatico maggiore di $k$.
:::

## Il grafo casuale

Fissa $n$ e un numero $p$ con $0 < p < 1$. Sia $N = \binom{n}{2}$. Lo spazio $\mathcal{G}(n, p)$ è formato da tutti i $2^N$ grafi sull'insieme dei vertici $\{1, \dots, n\}$, e un grafo con $m$ archi ha peso
$$ p^m (1 - p)^{N - m} . $$
Pensa di lanciare una moneta per ogni coppia di vertici: la coppia diventa un arco con probabilità $p$. Per il teorema binomiale la somma dei pesi è $(p + (1 - p))^N = 1$, quindi questo è uno spazio di probabilità finito come in D1.

::: lemma lem:vcol-random-pairs (Coppie fissate in un grafo casuale) {lean="none: Mathlib has the random graph G(V, p) and the probability of one graph, but not the probability that all pairs of a set are edges"}
Sia $F$ un insieme di $f$ coppie di vertici. In $\mathcal{G}(n, p)$, la probabilità che tutte le coppie di $F$ siano archi è $p^f$, e la probabilità che nessuna coppia di $F$ sia un arco è $(1 - p)^f$.
:::

::: proof
Un grafo che contiene tutte le coppie di $F$ è $F$ insieme a un insieme $E'$ delle altre $N - f$ coppie. Il suo peso è $p^f \cdot p^{\lvert E' \rvert} (1 - p)^{N - f - \lvert E' \rvert}$. La somma su tutti gli $E'$ è $p^f (p + 1 - p)^{N - f} = p^f$. La seconda affermazione segue nello stesso modo.
:::

## La dimostrazione

L'idea è in due passi. Primo, un grafo casuale con il giusto $p$ ha pochi cicli corti e nessun insieme indipendente grande, con probabilità positiva. Secondo, togliamo un vertice da ogni ciclo corto. Questo è il [metodo di eliminazione]{.idx}. La @fig:vcol-girth mostra il secondo passo in un piccolo esempio.

::: figure fig:vcol-girth {fig=d3-vcol-girth width=1.0}
Il metodo di eliminazione su un grafo casuale con 14 vertici e $p = 0.2$. (a) Gli archi spessi formano i cicli di lunghezza 3 e 4, e su ciascuno di essi si sceglie un vertice, il cerchietto vuoto. (b) Senza i cerchietti vuoti, il grafo ha calibro 5.
:::

::: proof
Fissa un numero $\theta$ con $0 < \theta < 1/g$, e sia $p = n^{\theta - 1}$. Prendi $n$ grande; a ogni passo diremo quanto.

*Cicli corti.* Sia $X$ il numero di cicli di lunghezza al più $g$ nel grafo casuale. Un ciclo di lunghezza $i$ in $K_n$ è determinato da una successione di $i$ vertici distinti, quindi $K_n$ ne ha al più $n^i$. Per il @lem:vcol-random-pairs ciascuno è presente nel grafo casuale con probabilità $p^i$. Per la linearità del valore atteso (@thm:linearity-expectation-finite, nella forma @eq:dp-count-mean),
$$ \mathbb{E}[X] \le \sum_{i=3}^{g} n^i p^i = \sum_{i=3}^{g} n^{\theta i} \le g \, n^{\theta g} . $$
Per la disuguaglianza di Markov (@prop:dp-markov),
$$ \mathbb{P}\left( X \ge \frac{n}{2} \right) \le \frac{2 \, \mathbb{E}[X]}{n} \le 2 g \, n^{\theta g - 1} . $$
Poiché $\theta g < 1$, il secondo membro tende a 0. Quindi è minore di $1/2$ per $n$ grande.

*Insiemi indipendenti.* Sia $a = \lceil 3 \ln n / p \rceil$, e sia $Y$ il numero di insiemi indipendenti di dimensione $a$. Un insieme di $a$ vertici è indipendente quando nessuna delle sue $\binom{a}{2}$ coppie è un arco. Con il @lem:vcol-random-pairs, $\binom{n}{a} \le n^a$ e $1 - p \le e^{-p}$,
$$ \mathbb{E}[Y] = \binom{n}{a} (1 - p)^{\binom{a}{2}} \le n^a e^{-p a (a - 1)/2} = \left( n \, e^{-p (a - 1)/2} \right)^a . $$
Qui $p(a - 1)/2 \ge (3 \ln n - p)/2 \ge \tfrac{3}{2} \ln n - \tfrac{1}{2}$, quindi la base è al più $e^{1/2} n^{-1/2}$. Per $n \ge 3$ la base è minore di 1, quindi $\mathbb{E}[Y] \le e^{1/2} n^{-1/2}$, e questo è minore di $1/2$ per $n$ grande. Per la disuguaglianza di Markov, $\mathbb{P}(\alpha \ge a) = \mathbb{P}(Y \ge 1) \le \mathbb{E}[Y] < 1/2$.

*L'eliminazione.* I due eventi sfavorevoli hanno ciascuno probabilità minore di $1/2$, quindi con probabilità positiva nessuno dei due si verifica. Fissa un grafo $G$ con $X < n/2$ e $\alpha(G) < a$. Togli un vertice da ogni ciclo di lunghezza al più $g$. Il grafo $G'$ che resta ha più di $n/2$ vertici e nessun ciclo di lunghezza al più $g$. Un insieme indipendente di $G'$ è indipendente in $G$, quindi $\alpha(G') < a$. Per l'@eq:vcol-bounds,
$$ \chi(G') \ge \frac{\lvert V(G') \rvert}{\alpha(G')} > \frac{n/2}{a} \ge \frac{n}{2 (3 n^{1 - \theta} \ln n + 1)} \ge \frac{n^\theta}{8 \ln n} , $$
dove l'ultimo passo vale per $n \ge 3$. Il secondo membro tende a infinito, quindi è maggiore di $k$ per $n$ grande. Allora $G'$ ha calibro maggiore di $g$ e $\chi(G') > k$.
:::

Per $n$ grande, la maggior parte dei grafi in $\mathcal{G}(n, p)$ dà un buon $G'$, ma la dimostrazione non dice come costruirne uno.

::: remark rem:vcol-local-global (La colorazione non è una proprietà locale)
In un grafo con calibro maggiore di $2r + 1$, ogni palla di raggio $r$ è un albero ed è 2-colorabile. Eppure per il @thm:vcol-erdos-girth l'intero grafo può richiedere più di $k$ colori. Quindi nessuna informazione locale determina il numero cromatico.
:::

::: check chk:vcol-erdos-girth
1. Dove la dimostrazione usa $\theta < 1/g$?
2. Perché la dimostrazione toglie vertici e non archi? Che cosa potrebbe andare storto con gli archi?
3. Perché i due eventi nella dimostrazione devono avere ciascuno probabilità minore di $1/2$, e non solo minore di 1?
:::
