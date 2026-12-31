---
title: Riepilogo
source: content/P1-probability/10-laws-of-large-numbers/summary.md
source_hash: "ccb328ed"
translator: agent
reviewed_by: ""
---

- Una successione $X_n$ converge in probabilità a $X$ quando $\mathbb{P}(|X_n - X| > \varepsilon) \to 0$ per ogni $\varepsilon > 0$. Converge quasi certamente quando $X_n(\omega) \to X(\omega)$ tranne su un evento di probabilità 0, e converge in distribuzione quando $F_{X_n}(x) \to F_X(x)$ in ogni punto di continuità di $F_X$ (@def:convergence-in-probability, @def:almost-sure-convergence, @def:convergence-in-distribution).
- La convergenza quasi certa implica la convergenza in probabilità, che a sua volta implica la convergenza in distribuzione (@prop:as-implies-probability, @prop:lln-probability-implies-distribution). La macchina da scrivere e il lancio di moneta mostrano che le implicazioni inverse non valgono. Se $\sum_n \mathbb{P}(|X_n - X| > \varepsilon) < \infty$ per ogni $\varepsilon$, la convergenza è quasi certa (@lem:lln-fast-convergence).
- La legge debole: per variabili i.i.d. con media $\mu$ e varianza $\sigma^2$, $\mathbb{P}(|\overline{X}_n - \mu| \ge \varepsilon) \le \frac{\sigma^2}{n\varepsilon^2}$, quindi la media campionaria converge in probabilità a $\mu$ (@thm:weak-law).
- La maggiorazione di Chernoff $\mathbb{P}(X \ge a) \le e^{-ta} \, \mathbb{E}[e^{tX}]$ per $t \ge 0$ dà code che decrescono esponenzialmente in $n$ (@thm:chernoff-bound). Per variabili indipendenti a valori in $[a, b]$, la disuguaglianza di Hoeffding dà $\mathbb{P}(|\overline{X}_n - \mu| \ge \varepsilon) \le 2e^{-2n\varepsilon^2/(b - a)^2}$ (@thm:hoeffding), e barre d'errore di semilarghezza $(b - a)\sqrt{\ln(2/\delta)/(2n)}$.
- La legge forte: per variabili i.i.d. con media finita, $\overline{X}_n \to \mu$ quasi certamente (@thm:strong-law). Con un quarto momento finito, la dimostrazione usa la disuguaglianza di Markov applicata a $(S_n - n\mu)^4$ e il lemma di Borel e Cantelli (@thm:strong-law-fourth-moment). Le frequenze convergono alle probabilità (@cor:lln-frequency).
- L'integrazione di Monte Carlo stima $\int_a^b g$ come $(b - a)$ volte la media di $g$ in $n$ punti uniformi, con un errore dell'ordine di $\frac{1}{\sqrt n}$ in ogni dimensione (@alg:monte-carlo).
- Il polinomio di Bernstein è una media: $B_n f(x) = \mathbb{E}[f(\frac{S_n}{n})]$ con $S_n$ binomiale. La legge debole, uniformemente in $x$, dimostra che $B_n f \to f$ uniformemente (@prop:bernstein-polynomials).

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $\xrightarrow{\mathbb{P}}$ | $X_n \xrightarrow{\mathbb{P}} X$: la successione $X_n$ converge in probabilità a $X$ | @sec:lln-modes |
| $\xrightarrow{\text{q.c.}}$ | $X_n \xrightarrow{\text{q.c.}} X$: la successione $X_n$ converge quasi certamente a $X$ | @sec:lln-modes |
| $\xrightarrow{d}$ | $X_n \xrightarrow{d} X$: la successione $X_n$ converge in distribuzione a $X$ | @sec:lln-modes |
| $\overline{X}_n$ | la media campionaria $\frac1n (X_1 + \cdots + X_n)$ delle prime $n$ variabili | @sec:lln-weak-law |
