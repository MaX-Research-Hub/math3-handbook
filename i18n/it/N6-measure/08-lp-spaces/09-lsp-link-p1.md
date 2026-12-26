---
title: "Collegamento: momenti e modi di convergenza"
source: content/N6-measure/08-lp-spaces/09-lsp-link-p1.md
source_hash: "8a3b6fe5"
translator: agent
reviewed_by: ""
---

Uno spazio di probabilità è uno spazio di misura di massa totale $1$. Quindi ogni risultato di questo capitolo è anche un risultato sulle variabili casuali. Questa sezione li legge nel linguaggio di P1.

## Variabili casuali in $L^p$ {#sec:lsp-probability link=P1}

Una variabile casuale $X$ appartiene a $L^p(\mathbb{P})$ quando $\mathbb{E}[|X|^p] < \infty$, e allora $\lVert X \rVert_p = (\mathbb{E}[|X|^p])^{1/p}$. Poiché $\mathbb{P}(\Omega) = 1$, la parte 1 della @prop:lsp-inclusions dà $\lVert X \rVert_p \le \lVert X \rVert_r$ per $1 \le p \le r$. Quindi un momento finito di ordine $r$ dà momenti finiti di tutti gli ordini $p$ con $1 \le p \le r$. Questo generalizza la @prop:exp-lower-moments. Per $\mu = \mathbb{P}$, la @prop:lsp-jensen è la disuguaglianza di Jensen di P1 (@thm:jensen).

La [[variance|varianza]] è una distanza quadratica in $L^2$: $\operatorname{Var}(X) = \lVert X - \mathbb{E}[X] \rVert_2^2$. Le costanti formano un sottospazio chiuso di $L^2(\mathbb{P})$, e $\langle X - c, 1 \rangle = \mathbb{E}[X] - c$. Quindi per il @thm:lsp-projection la costante più vicina a $X$ è $\mathbb{E}[X]$. P1 ha trovato il miglior predittore $\mathbb{E}[Y \mid X]$ (@thm:best-predictor) e lo ha rappresentato come proiezione (@rem:ce-link-a1). In $L^2(\mathbb{P})$ quella figura diventa una dimostrazione per ogni $X$, una volta che si sa che le funzioni di $X$ formano un sottospazio chiuso.

I modi di convergenza di P1 sono i modi della @sec:lsp-modes. La convergenza quasi certa (@def:almost-sure-convergence) è la convergenza quasi ovunque rispetto a $\mathbb{P}$. La convergenza in probabilità (@def:convergence-in-probability) è la convergenza in misura rispetto a $\mathbb{P}$. La parte 2 della @prop:lsp-modes è la @prop:as-implies-probability, e la successione della @fig:lsp-typewriter è la macchina da scrivere dell'@ex:lln-typewriter. Per la @prop:lsp-riesz-subsequence, una successione che converge in probabilità ha una sottosuccessione che converge quasi certamente.

La legge debole dei grandi numeri è un enunciato in $L^2$. Siano $X_1, X_2, \dots$ indipendenti e con la stessa legge, di media $a$ e varianza $\sigma^2$, e sia $\overline{X}_n$ la loro media. Per il @thm:variance-of-sum, $\lVert \overline{X}_n - a \rVert_2 = \sigma / \sqrt{n} \to 0$. Quindi $\overline{X}_n \to a$ in $L^2$, e la parte 1 della @prop:lsp-modes dà la convergenza in probabilità. Questo è il @thm:weak-law. Per la sottosuccessione $n = k^2$, la disuguaglianza di Chebyshev (@thm:chebyshev-inequality) dà $\sum_k \mathbb{P}(|\overline{X}_{k^2} - a| > \varepsilon) \le \sum_k \frac{\sigma^2}{k^2 \varepsilon^2} < \infty$. Per $\varepsilon = \frac1j$, la @prop:mct-borel-cantelli dà un insieme di misura nulla $N_j$ fuori dal quale $|\overline{X}_{k^2} - a| \le \frac1j$ per ogni $k$ abbastanza grande. Fuori dall'insieme di misura nulla $N_1 \cup N_2 \cup \cdots$ questo vale per ogni $j$, quindi $\overline{X}_{k^2} \to a$ quasi certamente.

::: check chk:lsp-link-p1
1. Sia $X$ uniforme su $[0, 1]$. Trova $\lVert X \rVert_1$, $\lVert X \rVert_2$ e $\lVert X \rVert_\infty$, e verifica che sono crescenti.
2. Sia $X_n = \mathbf{1}_{A_n}$ con $\mathbb{P}(A_n) = \frac1n$. In quali modi vale $X_n \to 0$ per ogni scelta di questi eventi $A_n$?
3. Per lanci di una moneta equilibrata con valori $0$ e $1$, trova $\lVert \overline{X}_n - \frac12 \rVert_2$.
:::
