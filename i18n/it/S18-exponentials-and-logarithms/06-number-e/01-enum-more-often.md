---
title: Interessi sempre più spesso
source: content/S18-exponentials-and-logarithms/06-number-e/01-enum-more-often.md
source_hash: "bdb39f16"
translator: agent
reviewed_by: ""
---

Una banca paga interessi al tasso $r$ annuo, scritto come decimale, quindi $r = 0.06$ per il 6%. Molte banche non aspettano un anno intero. Suddividono l'anno in $n$ parti uguali, i [[compounding-period|periodi di capitalizzazione]], e aggiungono gli interessi alla fine di ciascuna parte.

## Il montante per $n$ parti

In ogni parte dell'anno la banca paga il tasso $\frac{r}{n}$. Quindi ogni parte moltiplica il montante per il fattore di crescita $1 + \frac{r}{n}$, e dopo $n$ parti il montante è $P\left(1 + \frac{r}{n}\right)^n$.

::: example ex:enum-six-percent (6% l'anno, più spesso)
Un capitale di 1000 rende il 6% l'anno. Trova il montante dopo un anno quando gli interessi sono accreditati una volta, due volte, 12 volte e 365 volte.

Una volta: $1000 \cdot 1.06 = 1060$. Due volte: $1000 \cdot 1.03^2 = 1060.90$. 12 volte: $1000 \cdot 1.005^{12} \approx 1061.68$. 365 volte: $1000 \cdot \left(1 + \frac{0.06}{365}\right)^{365} \approx 1061.83$. Ogni accredito in più aiuta, ma il guadagno da 12 a 365 parti è di soli 15 centesimi.
:::

L'effetto maggiore si ha con il tasso più alto, quindi prendiamo $r = 1$, cioè il 100%, e $P = 1$. Allora il montante dopo un anno è
$$ a_n = \left(1 + \frac1n\right)^n. $$

| $n$ | 1 | 2 | 4 | 12 | 100 | 365 | 10 000 |
|---|---|---|---|---|---|---|---|
| $a_n$ | 2 | 2.25 | 2.441 | 2.613 | 2.705 | 2.715 | 2.718 |

La @fig:enum-steps mostra come cresce il montante durante l'anno. Con più parti, i gradini sono più piccoli ma arrivano più spesso, e il montante alla fine dell'anno è maggiore.

::: figure fig:enum-steps {fig=s18-enum-steps width=0.85}
Una moneta al 100% l'anno. Il montante durante l'anno quando gli interessi sono accreditati una volta (alla fine), due volte, quattro volte e 12 volte. Ogni gradino moltiplica il montante per $1 + \frac1n$. I montanti finali sono 2, 2.25, 2.441 e 2.613.
:::

## I montanti crescono

La tabella suggerisce che $a_n$ cresce con $n$. Una tabella non lo dimostra, ma la disuguaglianza di Bernoulli sì. Nella dimostrazione della @prop:dbl-bernoulli, il passo da $n$ a $n + 1$ elimina il termine $nr^2$. Per $n \ge 1$ e $r \ne 0$ questo termine è positivo, quindi per $n \ge 2$ la disuguaglianza è stretta:
$$ (1 + r)^n > 1 + nr \quad \text{per } r \ge -1, \ r \ne 0, \ n \ge 2. $$

::: proposition prop:enum-rise (Più parti, più denaro)
Per ogni numero intero $n \ge 2$, $a_{n-1} < a_n$. Quindi $a_1 < a_2 < a_3 < \dots$
:::

::: proof
Dimostriamo che $\frac{a_n}{a_{n-1}} > 1$. Scriviamo $1 + \frac1n = \frac{n+1}{n}$ e $1 + \frac{1}{n-1} = \frac{n}{n-1}$. Allora
$$ \frac{a_n}{a_{n-1}} = \frac{\left(\frac{n+1}{n}\right)^n}{\left(\frac{n}{n-1}\right)^{n-1}} = \frac{n}{n-1} \cdot \left(\frac{n+1}{n} \cdot \frac{n-1}{n}\right)^n = \frac{n}{n-1} \cdot \left(1 - \frac{1}{n^2}\right)^n. $$
Nel passo intermedio abbiamo moltiplicato numeratore e denominatore per $\frac{n}{n-1}$. Ora usiamo la disuguaglianza stretta di Bernoulli con $r = -\frac{1}{n^2}$, che è almeno $-1$ e diverso da 0:
$$ \left(1 - \frac{1}{n^2}\right)^n > 1 - \frac{n}{n^2} = 1 - \frac1n = \frac{n-1}{n}. $$
Quindi $\frac{a_n}{a_{n-1}} > \frac{n}{n-1} \cdot \frac{n-1}{n} = 1$.
:::

La stessa dimostrazione funziona per ogni tasso $r > 0$: il montante $\left(1 + \frac{r}{n}\right)^n$ cresce con $n$ (@exr:enum-any-rate). Quindi più accrediti danno sempre più denaro, ma la tabella mostra che il guadagno diventa piccolo.

## Una base vicina a 1, un esponente che cresce

::: pitfall pit:enum-one
«La base $1 + \frac1n$ si avvicina sempre di più a 1, e ogni potenza di 1 è 1. Quindi $a_n$ si avvicina a 1.» Questo è falso: $a_n$ cresce a partire da 2. La base si avvicina a 1, ma l'esponente $n$ cresce allo stesso tempo, e i due effetti spingono in direzioni opposte.
:::

Quale effetto prevale dipende dalla velocità di ciascuno dei due. La @fig:enum-balance confronta tre successioni con la stessa base $1 + \frac1n$ e tre esponenti diversi. Con l'esponente $\sqrt{n}$ vince la base e i valori decrescono verso 1. Con l'esponente $n^2$ vince l'esponente e i valori crescono oltre ogni limite. Con l'esponente $n$ i due sono in equilibrio e i valori si stabiliscono vicino a $2.718$.

::: figure fig:enum-balance {fig=s18-enum-balance width=0.85}
Tre successioni con la base $1 + \frac1n$, per $n = 1, \dots, 30$. Con l'esponente $\sqrt n$ i valori calano verso 1. Con l'esponente $n$ crescono e si stabilizzano sotto 3. Con l'esponente $n^2$ crescono rapidamente: a $n = 10$ il valore è già $1.1^{100} \approx 13\,781$, ben fuori dal grafico.
:::

::: check chk:enum-more-often
1. Calcola $a_3 = \left(\frac43\right)^3$ come frazione e come decimale.
2. Un capitale di 5000 rende il 4% l'anno, accreditato ogni tre mesi. Trova il montante dopo un anno.
3. Verifica la disuguaglianza stretta di Bernoulli per $r = -\frac14$ e $n = 2$.
4. $\left(1 + \frac{1}{100}\right)^{100}$ è maggiore o minore di $\left(1 + \frac{1}{99}\right)^{99}$? Indica un motivo senza calcolatrice.
:::
