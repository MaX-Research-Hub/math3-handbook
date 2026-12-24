---
title: "Valore che diminuisce di una percentuale"
source: content/S18-exponentials-and-logarithms/05-compound-interest/05-cmpd-depreciation.md
source_hash: "63a496b2"
translator: agent
reviewed_by: ""
---

Un'auto nuova costa 20 000. Dopo un anno vale meno, perché è usata. Una regola comune dice che un'auto perde ogni anno la stessa percentuale del suo valore. Questo è interesse composto con un tasso negativo, e il fattore di crescita diventa un [[decay-factor|fattore di decadimento]].

## Svalutazione

::: definition def:cmpd-depreciation (Svalutazione)
La perdita di valore di un oggetto con il passare del tempo è la sua **svalutazione**. Con un tasso annuo di svalutazione $d$, $0 < d < 1$, l'oggetto perde ogni anno $d$ volte il suo valore. Il suo valore dopo $t$ anni è
$$ V = V_0 (1 - d)^t, $$
dove $V_0$ è il valore da nuovo.
:::

La formula è la @prop:dbl-formula con il fattore di decadimento $1 - d$: ogni anno resta $1 - d$ volte il valore. Quindi la svalutazione di questo tipo è [[exponential-decay|decadimento esponenziale]]. Per l'auto con $d = 15$ %, i valori dopo 1, 2 e 5 anni sono 17 000, 14 450 e circa 8874.

Un'altra regola toglie ogni anno lo stesso importo: l'auto perde 2000 all'anno e non vale nulla dopo 10 anni. Questa è la svalutazione lineare. La @fig:cmpd-car confronta le due regole. La regola delle percentuali toglie importi grandi all'inizio, quando il valore è alto, e sempre meno in seguito.

::: figure fig:cmpd-car {fig=s18-cmpd-car width=0.9}
Un'auto da 20 000 per 12 anni. I punti $20\,000 \cdot 0.85^t$ diminuiscono del 15% del valore ogni anno e non raggiungono mai 0. La retta scende di 2000 ogni anno e arriva a 0 dopo 10 anni. Le due regole danno valori uguali a $t = 0$ e di nuovo tra gli anni 6 e 7.
:::

::: proposition prop:cmpd-loss (La perdita in ogni anno)
Con la svalutazione al tasso $d$, la perdita nell'anno $t + 1$ è $d V_0 (1 - d)^t$. Queste perdite diminuiscono di anno in anno, e la loro somma nei primi $n$ anni è $V_0 - V_0(1 - d)^n$.
:::

::: proof
Il valore passa da $V_0(1 - d)^t$ a $V_0(1 - d)^{t+1}$, quindi la perdita è $V_0(1 - d)^t\big(1 - (1 - d)\big) = d V_0 (1 - d)^t$. Ogni perdita è $1 - d < 1$ volte la perdita precedente, quindi le perdite diminuiscono. Le perdite dei primi $n$ anni insieme sono la diminuzione da $V_0$ a $V_0(1 - d)^n$.
:::

::: example ex:cmpd-find-rate (Trova il tasso)
Un'auto costa 20 000 e vale 11 000 dopo 3 anni. Trova il tasso di svalutazione, se l'auto perde ogni anno la stessa percentuale.

Serve $(1 - d)^3 = \frac{11\,000}{20\,000} = 0.55$. Quindi $1 - d = 0.55^{1/3} \approx 0.8193$, e $d \approx 0.181$. L'auto perde circa l'18.1% del suo valore ogni anno.
:::

::: pitfall pit:cmpd-up-down (Giù e di nuovo su)
Un'azione scende del 20% in un anno e sale del 20% l'anno successivo. Non torna al suo valore iniziale: i fattori danno $0.8 \cdot 1.2 = 0.96$, una perdita del 4%. Per annullare un calo del 20%, l'azione deve salire del 25%, poiché $0.8 \cdot 1.25 = 1$.
:::

## Inflazione

Anche i prezzi cambiano in percentuale. Se i prezzi salgono del 3% all'anno, un paniere di beni che costa 100 ora costa $100 \cdot 1.03^t$ dopo $t$ anni. Questo aumento dei prezzi è l'inflazione. Rovesciamo la domanda: che cosa si compra con 100 in futuro? Gli stessi soldi comprano $\frac{1}{1.03^t} = \left(\frac{1}{1.03}\right)^t$ del paniere, quindi il valore del denaro decade con il fattore $\frac{1}{1.03} \approx 0.971$ ogni anno (@fig:cmpd-inflation).

::: figure fig:cmpd-inflation {fig=s18-cmpd-inflation width=0.85}
Il valore di 100 in beni di oggi, con prezzi che salgono del 3% all'anno. I punti $100 \cdot 1.03^{-t}$ scendono a 74.4 dopo 10 anni, 55.4 dopo 20 anni e 41.2 dopo 30 anni.
:::

Quindi un risparmio al 2% all'anno perde valore quando i prezzi salgono del 3% all'anno. Dopo un anno, 100 è diventato 102, ma il paniere costa 103. Il fattore di crescita reale è $\frac{1.02}{1.03} \approx 0.990$, una perdita di circa l'1% all'anno.

## Una domanda per il prossimo capitolo

Torna alla @fig:cmpd-often. Prendi i numeri più semplici: 1 al 100% all'anno, quindi $r = 1$. Con l'interesse aggiunto una volta all'anno si ottiene 2. Con l'interesse aggiunto $n$ volte all'anno si ottiene $\left(1 + \frac{1}{n}\right)^n$.

| $n$ | 1 | 2 | 4 | 12 | 365 | 1000 |
|---|---|---|---|---|---|---|
| $\left(1 + \frac1n\right)^n$ | 2 | 2.25 | 2.4414 | 2.6130 | 2.7146 | 2.7169 |

Per la @prop:cmpd-split i numeri crescono quando $n$ viene moltiplicato per un numero intero. Crescono senza fine, e allora una banca che aggiunge interessi ogni secondo paga una somma grande quanto vuoi? Oppure restano sotto un certo limite? La @fig:cmpd-question mostra i primi valori. Jakob Bernoulli pose questa domanda nel 1683 [@maor1994], e il Capitolo 6 vi risponde.

::: figure fig:cmpd-question {fig=s18-cmpd-question width=0.85}
I punti $\left(n, \left(1 + \frac1n\right)^n\right)$ per $n = 1, 2, \dots, 40$. Cominciano a 2 e 2.25, crescono sempre più lentamente, e restano sotto 2.72.
:::

::: check chk:cmpd-depreciation
1. Un telefono costa 600 e perde il 25% del suo valore ogni anno. Trova il suo valore dopo 3 anni.
2. Un'auto perde il 12% del suo valore ogni anno. Quale percentuale del suo valore iniziale resta dopo 5 anni?
3. I prezzi salgono del 2% all'anno. Quanto valgono 1000 tra 10 anni, in soldi di oggi?
4. Calcola $\left(1 + \frac{1}{10}\right)^{10}$ con quattro cifre decimali. Si trova tra i valori per $n = 4$ e $n = 12$ nella tabella?
:::
