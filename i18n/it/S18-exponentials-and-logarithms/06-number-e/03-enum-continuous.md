---
title: Interesse a ogni istante
source: content/S18-exponentials-and-logarithms/06-number-e/03-enum-continuous.md
source_hash: "d34c8ea0"
translator: agent
reviewed_by: ""
---

Una banca che aggiunge interessi ogni secondo li aggiunge comunque a scalini. Possiamo pensare al caso estremo: interessi che vengono aggiunti a ogni istante, così che il capitale cresca senza scalini. In questa sezione troviamo il capitale con interessi di questo tipo.

## Dal 100% a qualsiasi tasso

Al tasso $r$ annuo con $n$ parti, una moneta diventa in un anno $\left(1 + \frac{r}{n}\right)^n$. Prendi $r = 0.05$ e poni $m = 20n$. Allora $\frac{r}{n} = \frac{0.05}{n} = \frac{1}{20n} = \frac1m$, e $n = 0.05m$. Per la proprietà della potenza di potenza,
$$ \left(1 + \frac{0.05}{n}\right)^n = \left(1 + \frac1m\right)^{0.05m} = \left(\left(1 + \frac1m\right)^m\right)^{0.05} = a_m^{0.05}. $$
Quindi il capitale al 5% con $n$ parti è il capitale al 100% con $m = 20n$ parti, elevato alla potenza $0.05$. Al crescere di $n$, $a_m$ si avvicina a $e$, e il capitale si avvicina a $e^{0.05}$.

::: proposition prop:enum-any-rate (Il capitale a un tasso r)
Sia $r > 0$ e sia $m \ge 1$ un numero intero. Allora
$$ a_m^r < e^r < b_m^r, \qquad \text{e} \qquad \frac{b_m^r}{a_m^r} = \left(1 + \frac1m\right)^r. $$
:::

::: proof
Per la @def:enum-e, $a_m < e < b_m$. Tutti e tre i numeri sono positivi e $r > 0$, quindi la regola «base maggiore, potenza maggiore» (@prop:rexp-base-order) dà $a_m^r < e^r < b_m^r$. Per il rapporto, $b_m = a_m \left(1 + \frac1m\right)$, e la proprietà della potenza di un prodotto dà $b_m^r = a_m^r \left(1 + \frac1m\right)^r$.
:::

Il rapporto $\left(1 + \frac1m\right)^r$ si avvicina a 1 al crescere di $m$ (@exr:enum-ratio-one). Quindi $e^r$ è catturato tra due numeri che si avvicinano, proprio come $e$. Per $r = 0.05$:

| $m$ | 10 | 100 | 1000 |
|---|---|---|---|
| $a_m^{0.05}$ | 1.048 81 | 1.051 01 | 1.051 24 |
| $b_m^{0.05}$ | 1.053 82 | 1.051 53 | 1.051 30 |

e $e^{0.05} = 1.051\,27\ldots$ Quando $r = \frac1k$ per un numero intero $k$, gli stessi passi con $m = kn$ valgono per ogni $n$. Per altri tassi la dimostrazione richiede gli strumenti di N1, *Analisi*, e diamo per buono il risultato.

## Capitalizzazione continua

::: definition def:enum-continuous (Capitalizzazione continua)
Gli interessi al tasso $r$ annuo sono **capitalizzati continuamente** quando vengono aggiunti a ogni istante. Una moneta diventa allora $e^r$ in un anno, il numero a cui tendono i capitali $\left(1 + \frac{r}{n}\right)^n$ al crescere di $n$.
:::

Dopo $t$ anni la moneta viene moltiplicata per $e^r$ ogni anno, quindi per la proprietà della potenza di potenza diventa $\left(e^r\right)^t = e^{rt}$. Un capitale $P$ diventa
$$ A = P e^{rt}. $$

::: example ex:enum-ten-years (Dieci anni al 5%)
Una somma di 1000 rende il 5% annuo per 10 anni. Confronta capitalizzazione annuale, mensile e continua.

Annuale: $1000 \cdot 1.05^{10} \approx 1628.89$. Mensile: $1000 \cdot \left(1 + \frac{0.05}{12}\right)^{120} \approx 1647.01$. Continua: $1000 \cdot e^{0.5} \approx 1648.72$. Gli interessi mensili sono già vicini a quelli continui, e gli interessi continui sono il massimo a cui si può arrivare con accrediti più frequenti (@fig:enum-continuous).
:::

::: figure fig:enum-continuous {fig=s18-enum-continuous width=0.85}
Una somma di 1000 al 5% annuo per 10 anni. La capitalizzazione annuale dà i punti; la capitalizzazione continua dà la curva $y = 1000 e^{0.05t}$, che sta sopra i punti. Dopo 10 anni la differenza è di circa 20.
:::

In un anno, l'interesse continuo al 5% moltiplica il capitale per $e^{0.05} \approx 1.051\,27$. Quindi ha lo stesso effetto del 5.127% aggiunto una volta all'anno. La @fig:enum-rates confronta la crescita annuale per il tasso del 5% con diversi numeri di parti.

::: figure fig:enum-rates {fig=s18-enum-rates width=0.85}
La crescita in un anno, in percentuale, di una somma al 5% annuo, quando gli interessi vengono aggiunti una volta, due volte, 4 volte, 12 volte, 365 volte e continuamente. Le barre salgono dal 5% verso il 5.127% e non lo superano mai.
:::

::: example ex:enum-backwards (Quanto depositare ora?)
Quanto deve depositare ora Mai, al 4% annuo capitalizzato continuamente, per avere 10 000 dopo 5 anni?

Serve $P e^{0.04 \cdot 5} = 10\,000$, quindi $P = 10\,000 \cdot e^{-0.2} \approx 8187.31$. L'esponente negativo inverte la crescita, come nel Capitolo 1.
:::

::: check chk:enum-continuous
1. Calcola $2000 e^{0.03 \cdot 4}$, il capitale dopo 4 anni al 3% capitalizzato continuamente.
2. A quale tasso, aggiunto una volta all'anno, una somma cresce quanto al 10% capitalizzato continuamente?
3. Scrivi $\left(1 + \frac{0.5}{n}\right)^n$ come potenza di $a_m$, con $m = 2n$.
4. Qual è maggiore: il 6% capitalizzato mensilmente, o il 5.9% capitalizzato continuamente?
:::
