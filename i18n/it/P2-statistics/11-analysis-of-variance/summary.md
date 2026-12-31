---
title: Riepilogo
source: content/P2-statistics/11-analysis-of-variance/summary.md
source_hash: "57ec7ff2"
translator: agent
reviewed_by: ""
---

- Il modello a una via scrive la risposta dell'unità $j$ nel gruppo $i$ come $\mu + \alpha_i + \varepsilon_{ij}$ con errori normali di una stessa varianza. Molti test $t$ sulle coppie di gruppi gonfiano l'errore complessivo (@def:anova-one-way-model, @pit:anova-many-t-tests).
- La somma totale dei quadrati si scompone nelle parti tra i gruppi ed entro i gruppi, per ortogonalità (@thm:anova-decomposition).
- Sotto $H_0$ il rapporto $F = \frac{\operatorname{MSB}}{\operatorname{MSW}}$ ha legge $F(k - 1, N - k)$, per due proiezioni ortogonali. Con due gruppi $F = t^2$ (@thm:anova-f-null, @prop:anova-f-two-groups).
- $\mathbb{E}[\operatorname{MSB}] = \sigma^2 + \frac{1}{k - 1}\sum_i n_i\alpha_i^2$, e questo spiega la potenza del test. Un test che non rifiuta non dimostra che le medie siano uguali (@thm:anova-expected-mean-squares, @pit:anova-no-difference).
- Un contrasto ha un intervallo $t$. I contrasti ortogonali scompongono $\operatorname{SSB}$ in parti indipendenti. Bonferroni, Tukey e Scheffé danno intervalli simultanei, e solo quelli di Scheffé ammettono contrasti scelti dai dati (@prop:anova-contrast-interval, @prop:anova-orthogonal-contrasts, @prop:anova-tukey, @thm:anova-scheffe).
- Un disegno a due vie bilanciato si scompone in effetti principali, interazione ed errore, ognuno con il proprio test $F$ (@thm:anova-two-way-decomposition). I disegni sbilanciati richiedono confronti tra modelli (@pit:anova-unbalanced).
- I blocchi tolgono dalla varianza dell'errore le differenze tra un blocco e l'altro. Il test $t$ per dati accoppiati è un'analisi a blocchi con due trattamenti (@def:anova-block-design, @prop:anova-paired-as-block).
- Varianze disuguali con gruppi di dimensioni diverse alterano il livello del test $F$. Il test di Kruskal-Wallis e il test $F$ di permutazione richiedono meno ipotesi (@sec:anova-assumptions).
- Ogni test $F$ del capitolo confronta due modelli lineari annidati (@prop:anova-nested-models).

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $\overline{Y}_{i\cdot}$ | la media delle risposte nel gruppo $i$ | @sec:anova-one-way |
| $\alpha_i$ | l'effetto del trattamento nel gruppo $i$ | @sec:anova-one-way |
| $\operatorname{SST}$ | la somma totale dei quadrati rispetto alla media generale | @sec:anova-sums-of-squares |
| $\operatorname{SSB}$ | la somma dei quadrati tra i gruppi | @sec:anova-sums-of-squares |
| $\operatorname{SSW}$ | la somma dei quadrati entro i gruppi | @sec:anova-sums-of-squares |
| $\operatorname{MSB}$ | il quadrato medio tra i gruppi, $\operatorname{SSB}/(k - 1)$ | @sec:anova-sums-of-squares |
| $\operatorname{MSW}$ | il quadrato medio entro i gruppi, $\operatorname{SSW}/(N - k)$ | @sec:anova-sums-of-squares |
| $\psi$ | un contrasto delle medie dei gruppi, una combinazione $\sum_i c_i\mu_i$ con $\sum_i c_i = 0$ | @sec:anova-contrasts |
| $q_{k,\nu,\alpha}$ | il quantile superiore di ordine $\alpha$ della legge del campo di variazione studentizzato | @sec:anova-contrasts |
| $\gamma_{ij}$ | l'interazione della cella $(i, j)$ di un disegno a due vie | @sec:anova-two-way |
