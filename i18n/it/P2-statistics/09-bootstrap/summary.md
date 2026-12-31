---
title: Riepilogo
source: content/P2-statistics/09-bootstrap/summary.md
source_hash: "71f0d25e"
translator: agent
reviewed_by: ""
---

- Un funzionale statistico associa a una legge $F$ un numero (@def:boot-functional). Il principio di sostituzione stima $T(F)$ con $T(F_n)$, lo stesso funzionale applicato alla legge empirica (@def:boot-plug-in). La varianza per sostituzione ha distorsione $-\frac{\sigma^2}{n}$ (@prop:boot-plug-in-variance).
- Il bootstrap sostituisce $F$ con $F_n$ nella distribuzione campionaria di una statistica. Un campione bootstrap è formato da $n$ estrazioni con reinserimento dai dati, e la legge bootstrap è la legge di $\hat\theta^*$ dati i dati (@def:boot-bootstrap-law). Ci sono $\binom{2n-1}{n}$ ricampionamenti distinti (@thm:boot-distinct-resamples).
- $B$ ricampionamenti approssimano la legge bootstrap. La risposta contiene un errore statistico, dovuto al fatto che $F_n \ne F$, e un errore Monte Carlo, che decresce come $\frac{1}{\sqrt B}$ (@prop:boot-mc-error).
- L'errore standard bootstrap è la deviazione standard delle repliche (@def:boot-standard-error). Funziona per la mediana e per la correlazione (@ex:boot-sleep-median, @ex:boot-correlation). Circa 200 ricampionamenti bastano per questo, mentre per un intervallo ne servono da 1000 a 2000.
- L'intervallo percentile legge i quantili delle repliche (@def:boot-percentile, @alg:boot-percentile). L'intervallo base li riflette rispetto a $\hat\theta$, mentre l'intervallo bootstrap-t applica il bootstrap a un errore studentizzato (@def:boot-bootstrap-t, @alg:boot-t). Gli intervalli percentile rispettano le applicazioni monotone (@prop:boot-percentile-invariance). Tutti possono sbagliare con campioni piccoli (@pit:boot-small-n).
- Il bootstrap della media è consistente: la sua legge si avvicina uniformemente alla vera distribuzione campionaria (@thm:boot-mean-consistent). Per il massimo di un campione uniforme non funziona per nessun $n$, poiché il ricampionamento conserva il valore massimo con probabilità vicina a 0.632 (@thm:boot-max-fails).
- Il bootstrap parametrico estrae da un modello adattato (@def:boot-parametric). Eredita tutte le ipotesi del modello (@pit:boot-parametric-model).
- Il jackknife usa le $n$ stime leave-one-out (@def:boot-jackknife, @alg:boot-jackknife). Elimina una distorsione dell'ordine di $\frac1n$ (@thm:boot-jackknife-bias), dà $\frac{s^2}{n}$ per la media (@prop:boot-jackknife-mean) e non funziona per la mediana (@prop:boot-jackknife-median).
- Un test bootstrap ricampiona da una legge che soddisfa l'ipotesi (@pit:boot-null-resampling). Con repliche interscambiabili, il valore p di Monte Carlo $\frac{1 + \#\{b : T_b^* \ge t\}}{B + 1}$ dà un test di livello esatto (@prop:boot-test-level).

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $P^{*}$ | la probabilità relativa al ricampionamento dai dati, dati i dati; $E^{*}$ e $\operatorname{Var}^{*}$ sono la sua media e la sua varianza | @sec:boot-idea |
| $\hat{\theta}^{*}$ | la statistica calcolata da un campione bootstrap; $\hat\theta_b^*$ è la replica dal ricampionamento $b$ | @sec:boot-idea |
| $\operatorname{se}_{\mathrm{boot}}$ | l'errore standard bootstrap ideale, la deviazione standard della legge bootstrap | @sec:boot-standard-error |
| $\hat{\theta}_{(i)}$ | la stima calcolata senza il valore $x_i$; $\hat\theta_{(\cdot)}$ è la media delle $n$ stime leave-one-out | @sec:boot-jackknife |
