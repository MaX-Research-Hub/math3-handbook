---
title: Riepilogo
source: content/P1-probability/08-conditional-expectation/summary.md
source_hash: "f426c85d"
translator: agent
reviewed_by: ""
---

- Per una variabile aleatoria discreta $X$ con $p_X(x) > 0$, la funzione di massa condizionata è $p_{Y \mid X}(y \mid x) = p_{X,Y}(x, y) / p_X(x)$, una riga della tabella congiunta divisa per la sua somma (@def:conditional-pmf). È una funzione di massa in $y$ (@prop:ce-conditional-pmf).
- Per una coppia con densità congiunta e $f_X(x) > 0$, la densità condizionata è $f_{Y \mid X}(y \mid x) = f_{X,Y}(x, y) / f_X(x)$, una sezione della densità congiunta riscalata in modo che l'area sia 1 (@def:conditional-density).
- La media della legge condizionata è $\mathbb{E}[Y \mid X = x]$ (@def:conditional-expectation-value, @def:ce-value-density). Come funzione di $x$ è la funzione di regressione, e le medie calcolate su gruppi di dati la stimano.
- Il valore atteso condizionato $\mathbb{E}[Y \mid X] = g(X)$ è una variabile aleatoria, una funzione di $X$ (@def:conditional-expectation). La regola della torre afferma che $\mathbb{E}[\mathbb{E}[Y \mid X]] = \mathbb{E}[Y]$ e, più in generale, che $\mathbb{E}[h(X) Y] = \mathbb{E}[h(X) \, \mathbb{E}[Y \mid X]]$ (@thm:tower-rule).
- La varianza condizionata è $\operatorname{Var}(Y \mid X) = \mathbb{E}[Y^2 \mid X] - \mathbb{E}[Y \mid X]^2$ (@def:conditional-variance), e $\operatorname{Var}(Y) = \mathbb{E}[\operatorname{Var}(Y \mid X)] + \operatorname{Var}(\mathbb{E}[Y \mid X])$: la dispersione all'interno dei gruppi più la dispersione tra i gruppi (@thm:total-variance).
- Tra tutte le funzioni $h(X)$, il valore atteso condizionato ha l'errore quadratico medio minimo $\mathbb{E}[(Y - h(X))^2]$ (@thm:best-predictor). È la proiezione ortogonale di $Y$ sulle funzioni di $X$. Per la legge normale bivariata, $\mathbb{E}[Y \mid X = x] = \rho x$ in unità standard: è la regressione verso la media.
- In generale, $\mathbb{E}[Y \mid X]$ è la funzione $g(X)$ tale che $\mathbb{E}[Y \mathbf{1}_{\{X \in B\}}] = \mathbb{E}[g(X) \mathbf{1}_{\{X \in B\}}]$ per ogni boreliano $B$ (@def:ce-general). Esiste ed è unico a meno di un evento di probabilità 0 (@thm:conditional-expectation-exists). Il paradosso di Borel e Kolmogorov mostra che condizionare a un evento di probabilità 0 dipende dalla variabile che osserviamo.
- Per un numero casuale $N$ di termini indipendenti con media $\mu$ e varianza $\sigma^2$, indipendenti da $N$, la somma $S$ soddisfa $\mathbb{E}[S] = \mathbb{E}[N] \mu$ e $\operatorname{Var}(S) = \mathbb{E}[N] \sigma^2 + \mu^2 \operatorname{Var}(N)$ (@thm:wald-identity). La formula della media vale anche quando $N$ è un tempo d'arresto con media finita.

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $p_{Y \mid X}(y \mid x)$ | la funzione di massa condizionata di $Y$ dato $X = x$ | @sec:ce-discrete |
| $f_{Y \mid X}(y \mid x)$ | la densità condizionata di $Y$ dato $X = x$ | @sec:ce-densities |
| $\mathbb{E}[Y \mid X]$ | il valore atteso condizionato di $Y$ dato $X$ | @sec:ce-tower |
| $\operatorname{Var}(Y \mid X)$ | la varianza condizionata di $Y$ dato $X$ | @sec:ce-variance |
