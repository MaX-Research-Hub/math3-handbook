---
title: Riepilogo
source: content/P2-statistics/06-hypothesis-tests/summary.md
source_hash: "58fdd2d6"
translator: agent
reviewed_by: ""
---

- Un test di $H_0 : \theta \in \Theta_0$ contro $H_1 : \theta \in \Theta_1$ rifiuta $H_0$ quando una statistica del test cade in una regione critica fissata in anticipo (@def:hyt-hypotheses, @def:hyt-test). Non rifiutare $H_0$ non ne dimostra la verità (@pit:hyt-accept).
- L'ampiezza è la massima probabilità di rifiutare un'ipotesi nulla vera, e la funzione di potenza $\beta(\theta)$ dà la probabilità di rifiuto in ogni $\theta$ (@def:hyt-size, @def:hyt-power-function). Per il test z, $\beta(\mu) = \Phi(\sqrt n\, d - z_\alpha)$ (@prop:hyt-power-normal).
- Il valore p è il più piccolo livello al quale i dati portano al rifiuto (@def:hyt-p-value). Sotto l'ipotesi nulla è uniforme, oppure più grande nel caso di dati discreti (@thm:hyt-p-uniform). Non è la probabilità che l'ipotesi nulla sia vera (@pit:hyt-p-not-probability).
- Per un'ipotesi nulla semplice contro un'alternativa semplice, il test che rifiuta quando $\frac{f_1}{f_0}$ è grande è il migliore (@def:hyt-randomized, @thm:hyt-neyman-pearson).
- In una famiglia con rapporto di verosimiglianza monotono, il test unilaterale che rifiuta per una statistica grande è un test UMP (@def:hyt-ump, @def:hyt-mlr, @thm:hyt-karlin-rubin). Contro un'alternativa bilaterale non esiste un test UMP (@prop:hyt-no-two-sided-ump).
- I test t, il test di Welch e il test F servono per dati normali (@prop:hyt-t-test, @prop:hyt-two-sample). Scegli il lato di un test prima di vedere i dati (@pit:hyt-one-sided-after).
- Il test del rapporto di verosimiglianza confronta il miglior adattamento sotto $H_0$ con il miglior adattamento su tutto $\Theta$ (@def:hyt-lrt, @prop:hyt-t-test-lrt). Per il teorema di Wilks, $-2 \ln \Lambda_n$ tende a $\chi^2(r)$, dove $r$ è il numero di parametri che $H_0$ fissa (@thm:hyt-wilks), ma non sul bordo di $\Theta$ (@pit:hyt-wilks-boundary).
- La statistica di Pearson approssima il rapporto di verosimiglianza per dati di conteggio (@prop:hyt-pearson-lr). Ogni parametro stimato riduce di uno i gradi di libertà, e una tabella $r$ per $c$ ha $(r - 1)(c - 1)$ (@prop:hyt-pearson-df, @prop:hyt-independence-test). Raggruppa le celle con conteggi attesi piccoli (@pit:hyt-small-counts).
- I valori che una famiglia di test accetta formano un insieme di confidenza, e un insieme di confidenza dà un test (@thm:hyt-duality).
- La correzione di Bonferroni e la procedura di Holm controllano il tasso di errore complessivo con qualsiasi dipendenza, e quella di Holm rifiuta almeno altrettanto (@def:hyt-fwer, @alg:hyt-holm, @prop:hyt-holm). Un effetto significativo può essere troppo piccolo per avere importanza (@pit:hyt-significant-not-important).

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $H_0$ | l'ipotesi nulla, l'enunciato $\theta \in \Theta_0$ | @sec:hyt-logic |
| $H_1$ | l'ipotesi alternativa, l'enunciato $\theta \in \Theta_1$ | @sec:hyt-logic |
| $\Theta_0$ | l'insieme dei valori del parametro dell'ipotesi nulla | @sec:hyt-logic |
| $\beta(\theta)$ | la funzione di potenza, la probabilità che il test rifiuti in $\theta$ | @sec:hyt-logic |
| $p(t)$ | il valore p di un test nella statistica osservata $t$ | @sec:hyt-p-values |
| $\phi(x)$ | una funzione di test, la probabilità che un test randomizzato rifiuti in $x$ | @sec:hyt-neyman-pearson |
| $\Lambda_n$ | la statistica del rapporto di verosimiglianza di un campione di dimensione $n$ | @sec:hyt-likelihood-ratio |
