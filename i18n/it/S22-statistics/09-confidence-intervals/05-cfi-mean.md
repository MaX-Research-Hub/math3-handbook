---
title: "Un intervallo per una media"
source: content/S22-statistics/09-confidence-intervals/05-cfi-mean.md
source_hash: "fb813c9f"
translator: agent
reviewed_by: ""
---

La stessa idea dà un intervallo per la media della popolazione $\mu$. Come nel Capitolo 8, la media campionaria $\bar{x}$ ha come centro $\mu$ e come errore standard $\frac{\sigma}{\sqrt{n}}$, e per $n$ grande la sua distribuzione campionaria è vicina a una normale.

## Campioni grandi

Per la @prop:cfi-level con $T = \bar{x}$ e $\operatorname{SE} = \frac{\sigma}{\sqrt{n}}$, l'intervallo $\bar{x} \pm z^{*}\frac{\sigma}{\sqrt{n}}$ contiene $\mu$ con probabilità $C$, quando la distribuzione campionaria di $\bar{x}$ è normale. Non conosciamo $\sigma$, quindi usiamo al suo posto la deviazione standard campionaria $s$.

::: definition def:cfi-mean-interval (L'intervallo per una media, campioni grandi)
Per un campione casuale di dimensione $n$ con media $\bar{x}$ e deviazione standard campionaria $s$, l'intervallo di confidenza per $\mu$ al livello $C$ è
$$ \bar{x} - z^{*}\frac{s}{\sqrt{n}} \quad \text{a} \quad \bar{x} + z^{*}\frac{s}{\sqrt{n}} . $$
:::

Il livello è vicino a $C$ quando il campione è grande, perché allora $s$ è vicina a $\sigma$ e il teorema del limite centrale si applica. Una regola comune è $n \ge 30$, con un $n$ più grande per una popolazione asimmetrica.

::: example ex:cfi-sleep (Ore di sonno)
Nell'@ex:cfi-mean-margin, 64 studenti avevano $\bar{x} = 7.1$ ore e $s = 1.2$ ore. L'errore standard è 0.15 ore. L'intervallo al 95% per la media di tutti gli studenti è $7.1 \pm 0.294$, da 6.81 a 7.39 ore.
:::

::: pitfall
L'intervallo riguarda la media $\mu$, non i singoli studenti. Non dice che il 95% degli studenti dorme tra 6.81 e 7.39 ore. Con $s = 1.2$, molti studenti dormono meno di 6 ore o più di 8 ore.
:::

## Campioni piccoli e la $t$ di Student

Per un campione piccolo, $s$ può essere lontana da $\sigma$. Allora l'intervallo con $z^{*}$ è troppo corto e contiene $\mu$ meno spesso di quanto dichiarato. Nel 1908 William Gosset, che scriveva con lo pseudonimo di Student, trovò la correzione per campioni da una popolazione normale.

::: remark rem:cfi-t (Distribuzione t di Student)
Siano $\bar{x}$ e $s$ calcolate da un campione casuale di dimensione $n$ da una popolazione con distribuzione normale e media $\mu$. Allora $t = \frac{\bar{x} - \mu}{s/\sqrt{n}}$ ha una distribuzione che dipende solo da $n$. È la **distribuzione t** con $n - 1$ **gradi di libertà**. La sua curva è una campana centrata in 0, più bassa al centro rispetto alla curva normale e con code più spesse. Al crescere di $n$ si avvicina alla curva normale standard. Usiamo questi fatti senza dimostrazione.
:::

La @fig:cfi-t confronta le curve $t$ con la curva normale. Il valore critico $t^{*}$ per il livello $C$ è il numero tale che l'area sotto la curva $t$ tra $-t^{*}$ e $t^{*}$ sia $C$. La tabella è stata calcolata dalla formula della curva $t$, con l'integrazione numerica e la bisezione.

::: figure fig:cfi-t {fig=s22-cfi-t width=1}
La curva $t$ con 2 gradi di libertà (continua, a colori), con 9 gradi di libertà (tratteggiata) e la curva normale standard (nera). Meno sono i gradi di libertà, più spesse sono le code.
:::

| Gradi di libertà | 4 | 9 | 19 | 29 | normale |
| --- | --- | --- | --- | --- | --- |
| $t^{*}$ per il 90% | 2.132 | 1.833 | 1.729 | 1.699 | 1.645 |
| $t^{*}$ per il 95% | 2.776 | 2.262 | 2.093 | 2.045 | 1.960 |
| $t^{*}$ per il 99% | 4.604 | 3.250 | 2.861 | 2.756 | 2.576 |

Per un campione piccolo da una popolazione vicina alla normale, l'intervallo è $\bar{x} \pm t^{*}\frac{s}{\sqrt{n}}$ con $n - 1$ gradi di libertà. Per $n = 30$ il valore 2.045 è vicino a 1.960: per questo con i campioni grandi si può usare $z^{*}$.

::: example ex:cfi-bread (Dieci pagnotte)
Un panettiere pesa 10 pagnotte di un giorno, in grammi: 498, 503, 495, 507, 501, 492, 499, 505, 496, 504. Questi dati sono inventati. La media è $\bar{x} = 500.0$ g e la deviazione standard campionaria è $s \approx 4.83$ g. L'errore standard è $\frac{4.83}{\sqrt{10}} \approx 1.53$ g. Con 9 gradi di libertà, $t^{*} = 2.262$, e l'intervallo al 95% è $500.0 \pm 3.46$, da 496.5 a 503.5 g. Il valore $z^{*} = 1.96$ darebbe l'intervallo più corto $500.0 \pm 2.99$, che promette più di quanto i dati permettano.
:::

::: check chk:cfi-mean
1. Un campione di 100 valori ha $\bar{x} = 40$ e $s = 5$. Trova l'intervallo di confidenza al 95% per $\mu$.
2. Un campione di 5 valori da una popolazione normale ha $\bar{x} = 12$ e $s = 2$. Trova l'intervallo al 95% con $t^{*}$.
3. Perché $t^{*}$ è più grande di $z^{*}$ a parità di livello?
:::
