---
title: Riepilogo
source: content/F5-computability/09-incompleteness-theorems/summary.md
source_hash: "be34aea0"
translator: agent
reviewed_by: ""
---

- Una formula $\Sigma_1$ è un blocco di $\exists$ davanti a una formula limitata. $\mathsf{Q}$ dimostra ogni enunciato $\Sigma_1$ vero, con un testimone e la @prop:pa-delta-zero-absolute (@def:ginc-sigma-one, @thm:ginc-sigma-one-complete, @fig:ginc-sigma-one).
- L'esecuzione di un programma a registri è una singola sequenza, codificata dalla funzione $\beta$, quindi il grafo di un programma è $\Sigma_1$, e un programma scrive la formula. Gli insiemi r.e. sono esattamente gli insiemi $\Sigma_1$ (@alg:ginc-sigma-one, @prop:ginc-graph, @thm:ginc-ce-sigma-one, @fig:ginc-beta, @fig:ginc-formula).
- Con il testimone minimo e la relazione di confronto $\preceq$, ogni funzione calcolabile totale è rappresentabile in $\mathsf{Q}$, che dimostra il risultato enunciato da F2 (@lem:ginc-order, @thm:ginc-representability).
- Il confronto di Rosser separa due insiemi r.e. disgiunti in $\mathsf{Q}$. Con insiemi ricorsivamente inseparabili mostra che nessuna $T \supseteq \mathsf{Q}$ coerente è decidibile, quindi una $T$ coerente con assiomi r.e. è incompleta. $\operatorname{Th}(\mathfrak{N})$ non è r.e. (@prop:ginc-rosser, @thm:ginc-undecidable, @alg:ginc-rosser, @prop:ginc-th-n-not-ce, @fig:ginc-rosser).
- $\mathsf{Q}$ è essenzialmente indecidibile, e le interpretazioni trasportano l'indecidibilità a $\mathbb{Z}$, agli anelli e, per il teorema di Robinson, a $\mathbb{Q}$. L'aritmetica di Presburger e il campo reale sono decidibili (@prop:ginc-q-essentially, @prop:ginc-interpretation, @prop:ginc-robinson-q, @fig:ginc-interpretations).
- Le condizioni di derivabilità danno il teorema di Löb: $T \vdash \Box \varphi \to \varphi$ implica $T \vdash \varphi$. Il secondo teorema di incompletezza è il caso $\varphi = \bot$ (@prop:ginc-derivability, @thm:ginc-lob, @fig:ginc-lob).
- Nessun modello non standard di $\mathsf{PA}$ ha un'addizione calcolabile: un elemento codifica un insieme che separa $A$ da $B$ (@thm:ginc-tennenbaum, @fig:ginc-tennenbaum).

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $\Sigma_1$, $\Pi_1$ | $\exists$ o $\forall$ davanti a una formula limitata | @sec:ginc-sigma-one |
| $\mathrm{Graph}_P$ | la formula $\Sigma_1$ del grafo di $P$ | @sec:ginc-definable |
| $\kappa(x)$ | la formula $\Sigma_1$ che definisce $K$ | @sec:ginc-definable |
| $x \preceq y$ | la formula $\exists v \, (v + x = y)$ | @sec:ginc-representability |
| $\Box \varphi$ | $\mathrm{Prov}_T(\overline{\ulcorner \varphi \urcorner})$ | @sec:ginc-second |
| $p_x$ | l'$x$-esimo primo, con $p_0 = 2$ | @sec:ginc-tennenbaum |
