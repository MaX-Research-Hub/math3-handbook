---
title: "Due tipi di errore"
source: content/S22-statistics/10-significance-tests/05-tst-errors.md
source_hash: "4bbfd1cc"
translator: agent
reviewed_by: ""
---

Un test termina con una decisione: rifiutare $H_0$ oppure non respingerla. La decisione può essere sbagliata in due modi. Jerzy Neyman ed Egon Pearson diedero un nome a questi due errori nel 1933.

## Errore di tipo I e di tipo II

::: definition def:tst-errors (I due tipi di errore)
Un **errore di tipo I** consiste nel rifiutare $H_0$ quando $H_0$ è vera. Un **errore di tipo II** consiste nel mantenere $H_0$ quando $H_0$ è falsa.
:::

I quattro casi si dispongono in una tabella.

| | $H_0$ è vera | $H_0$ è falsa |
|---|---|---|
| rifiutiamo $H_0$ | errore di tipo I | corretto |
| manteniamo $H_0$ | corretto | errore di tipo II |

In un tribunale, $H_0$ è «l'imputato è innocente». Un errore di tipo I manda in prigione una persona innocente. Un errore di tipo II lascia libero un colpevole. Il tribunale esige una prova oltre ogni ragionevole dubbio perché teme di più l'errore di tipo I.

::: proposition prop:tst-type-one (La probabilità di un errore di tipo I)
Supponiamo che $H_0$ sia vera, che il test rifiuti $H_0$ quando il valore p è inferiore a $\alpha$, e che il valore p derivi dalla curva normale, come nella @prop:tst-two-sided. Allora la probabilità di un errore di tipo I è vicina a $\alpha$ per $n$ grande.
:::

::: proof
Prendiamo il test unilaterale con $H_a\colon p > p_0$; gli altri casi sono analoghi. Sia $c$ il numero tale che $\Phi(c) = 1 - \alpha$. Il valore p $1 - \Phi(z)$ è inferiore ad $\alpha$ esattamente quando $\Phi(z) > \Phi(c)$, cioè quando $z > c$, perché $\Phi$ è crescente. Per il @thm:tst-z-normal la probabilità che $z > c$ sotto $H_0$ è vicina a $1 - \Phi(c) = \alpha$.
:::

Quindi il livello $\alpha$ è la probabilità di un errore di tipo I, fissata in anticipo. Per $\alpha = 0.05$ e il test unilaterale, $c = 1.645$; per il test bilaterale, la soglia è $|z| > 1.96$.

## La potenza di un test

La probabilità di un errore di tipo II non è fissata da $\alpha$. Dipende da quanto $H_0$ è lontana dal vero: una moneta con $p = 0.9$ è facile da individuare, una moneta con $p = 0.51$ è difficile.

::: definition def:tst-power (Potenza)
La **potenza di un test** in un dato valore del parametro è la probabilità che il test rifiuti $H_0$ quando il parametro assume quel valore. Per un valore in cui $H_0$ è falsa, la potenza è 1 meno la probabilità di un errore di tipo II.
:::

::: example ex:tst-power-coin (La potenza per una moneta)
Verifica $H_0\colon p = 0.5$ contro $H_a\colon p > 0.5$ con 100 lanci a $\alpha = 0.05$. Il test rifiuta quando $z > 1.645$, cioè quando
$$ \hat{p} > 0.5 + 1.645 \cdot 0.05 \approx 0.582 . $$
Supponiamo che la moneta abbia $p = 0.6$. Allora $\hat{p}$ ha centro 0.6 ed errore standard $\sqrt{0.6 \cdot 0.4/100} \approx 0.049$. La probabilità che $\hat{p} > 0.582$ è circa
$$ 1 - \Phi\left(\frac{0.582 - 0.6}{0.049}\right) = 1 - \Phi(-0.36) \approx 0.64 . $$
Quindi la potenza per $p = 0.6$ è circa 0.64. La probabilità di un errore di tipo II è circa 0.36: più di una volta su tre, il test non individuerebbe una moneta che dà testa nel 60% dei casi.
:::

La @fig:tst-power mostra le due probabilità come aree. La soglia 0.582 è fissata da $H_0$ e $\alpha$. La potenza è l'area oltre la soglia sotto la curva per $p = 0.6$.

::: figure fig:tst-power {fig=s22-tst-power width=1}
Le distribuzioni campionarie di $\hat{p}$ per 100 lanci: per $p = 0.5$ (nero) e per $p = 0.6$ (colore). Il test rifiuta a destra di 0.582. Sotto $p = 0.5$ l'area grigia oltre la soglia è 0.05, la probabilità di un errore di tipo I. Sotto $p = 0.6$ l'area colorata oltre la soglia è 0.64, la potenza.
:::

## Più dati, più potenza

Quando $n$ cresce, entrambe le curve nella @fig:tst-power si restringono, per il @thm:sdi-proportion. La soglia si avvicina a 0.5, e la curva per 0.6 si allontana dalla soglia. Quindi la potenza cresce. Per $n = 400$ la soglia è $0.5 + 1.645 \cdot 0.025 \approx 0.541$, l'errore standard per $p = 0.6$ è $\sqrt{0.24/400} \approx 0.0245$, e la potenza è
$$ 1 - \Phi\left(\frac{0.541 - 0.6}{0.0245}\right) \approx 1 - \Phi(-2.40) \approx 0.99 . $$
La @fig:tst-power-n mostra la potenza in funzione di $n$.

::: figure fig:tst-power-n {fig=s22-tst-power-n width=1}
La potenza del test unilaterale per $p = 0.5$ al livello 0.05, quando la vera probabilità di testa è 0.6, per $n$ da 10 a 400 lanci. La potenza è 0.64 per 100 lanci, 0.89 per 200 e 0.99 per 400.
:::

Prima di uno studio, chi lo progetta con cura sceglie il più piccolo effetto rilevante e trova il valore di $n$ che dà una potenza elevata, spesso 0.8 o 0.9. Uno studio con potenza bassa spesso non riesce a trovare un effetto che invece esiste. Il suo «non significativo» dice allora poco.

::: pitfall
Non abbassare $\alpha$ senza riflettere. Un $\alpha$ più piccolo sposta la soglia più lontano, quindi riduce la probabilità di un errore di tipo I ma aumenta quella di un errore di tipo II. A $n$ fissato, se un errore diminuisce, l'altro aumenta. Solo più dati riducono entrambi.
:::

::: check chk:tst-errors
1. Un nuovo medicinale viene testato con $H_0$: «il medicinale non ha effetto». Descrivi a parole un errore di tipo I e un errore di tipo II.
2. Nell'@ex:tst-power-coin, calcola la potenza per $p = 0.65$.
3. Quale variazione aumenta la potenza: un $n$ più grande, un $\alpha$ più piccolo o un $p$ vero più vicino a 0.5?
:::
