---
title: Riepilogo
source: content/S22-statistics/08-sampling-distributions/summary.md
source_hash: "98623b2e"
translator: agent
reviewed_by: ""
---

1. Un parametro è un numero che descrive una popolazione, come $p$, $\mu$ oppure $\sigma$. Una statistica è un numero calcolato da un campione, come $\hat{p}$, $\bar{x}$ oppure $s$. Usiamo le statistiche per stimare i parametri.
2. La proporzione campionaria è $\hat{p} = \frac{X}{n}$, dove $X$ è il numero di elementi del campione con la caratteristica considerata. Per un campione casuale con reinserimento, $X$ è binomiale con parametri $n$ e $p$.
3. La distribuzione campionaria di una statistica è la sua distribuzione di probabilità su tutti i possibili campioni casuali di dimensione $n$. Una simulazione con molti campioni la rappresenta come istogramma.
4. Due variabili casuali sono indipendenti quando la probabilità di ogni coppia di loro valori è il prodotto delle singole probabilità. Per $X$ e $Y$ indipendenti, $E(XY) = E(X)E(Y)$.
5. La varianza di una somma di variabili casuali indipendenti è la somma delle loro varianze. Le deviazioni standard non si sommano.
6. Una variabile binomiale ha $E(X) = np$ e $\operatorname{Var}(X) = np(1 - p)$.
7. $E(\hat{p}) = p$ e $\operatorname{SE}(\hat{p}) = \sqrt{\frac{p(1 - p)}{n}}$. L'errore standard di una statistica è la deviazione standard della sua distribuzione campionaria.
8. $E(\bar{x}) = \mu$ e $\operatorname{SE}(\bar{x}) = \frac{\sigma}{\sqrt{n}}$. Quando $\sigma$ non è noto, usiamo $\frac{s}{\sqrt{n}}$.
9. La legge della radice quadrata: un campione quattro volte più grande dimezza l'errore standard. La dimensione della popolazione non compare nelle formule.
10. Il teorema del limite centrale: per $n$ grande, la distribuzione campionaria di $\bar{x}$ è vicina alla normale, qualunque sia la forma della popolazione. Per $\hat{p}$, la regola pratica è $np \ge 10$ e $n(1 - p) \ge 10$.
11. Quando la distribuzione campionaria è normale, la statistica cade entro $1.96\operatorname{SE}$ dal suo centro nel 95% di tutti i campioni.

## Simboli

| Simbolo | Significato | Sezione |
|---|---|---|
| $\hat{p}$ | la proporzione campionaria, la frazione di un campione con una data caratteristica | @sec:sdi-parameter |
| $\operatorname{SE}(T)$ | l'errore standard di una statistica $T$, la deviazione standard della sua distribuzione campionaria | @sec:sdi-proportion |
