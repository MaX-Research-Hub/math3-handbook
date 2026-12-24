---
title: "Interesse una volta all'anno"
source: content/S18-exponentials-and-logarithms/05-compound-interest/01-cmpd-yearly.md
source_hash: "75a8c9e5"
translator: agent
reviewed_by: ""
---

In S9 hai depositato 10 000 al 10% annuo e la banca aggiungeva l'[[interest|interesse]] al [[principal|capitale]] alla fine di ogni anno. Dopo tre anni avevi $10\,000 \cdot 1.1^3 = 13\,310$. Nel linguaggio del Capitolo 1, il denaro cresce con un fattore fisso. In questa sezione usiamo questo punto di vista per rispondere a nuove domande: quanto depositare adesso e quale tasso trasforma un importo in un altro.

## L'interesse composto è una crescita con fattore fisso

D'ora in poi scriviamo un [[interest-rate|tasso d'interesse]] come decimale: il 5% è $r = 0.05$. In un anno l'importo aumenta di $r$ volte sé stesso, quindi viene moltiplicato per $1 + r$.

::: proposition prop:cmpd-yearly (Interesse una volta all'anno)
Un capitale $P$ matura interesse composto al tasso $r$ annuo, accreditato alla fine di ogni anno. Dopo $t$ anni interi l'importo è
$$ A = P (1 + r)^t. $$
:::

::: proof
Ogni anno moltiplica l'importo per $1 + r$. Quindi l'importo cresce con il fattore fisso $1 + r$, con valore iniziale $P$, e la @prop:dbl-formula dà $A = P(1 + r)^t$ dopo $t$ passi.
:::

Quindi il capitale è il [[initial-value|valore iniziale]] e $1 + r$ è il [[growth-factor|fattore di crescita]]. L'interesse composto è [[exponential-growth|crescita esponenziale]] con un passo all'anno. La @fig:cmpd-ladder mostra i passi per 1000 al 5%.

::: figure fig:cmpd-ladder {fig=s18-cmpd-ladder width=0.95}
1000 al 5% annuo. (a) In avanti nel tempo: ogni anno moltiplica l'importo per 1.05. (b) Indietro nel tempo: ogni anno indietro divide per 1.05. L'importo 1000 di oggi ha valore 952.38 un anno prima e 907.03 due anni prima.
:::

## Interesse semplice e interesse composto a lungo termine

Con l'interesse semplice al tasso $r$, il capitale produce $Pr$ ogni anno e l'importo dopo $t$ anni è $P(1 + rt)$. È una regola lineare. Con l'interesse composto l'importo è $P(1 + r)^t$. Nel Capitolo 1 hai dimostrato la disuguaglianza di Bernoulli, $(1 + r)^t \ge 1 + rt$. Dice che l'interesse composto non paga mai meno dell'interesse semplice. La sua dimostrazione porta a qualcosa di più.

::: proposition prop:cmpd-beats-simple (L'interesse composto paga di più)
Sia $P > 0$ e $r > 0$. Per ogni numero intero $t \ge 2$,
$$ P(1 + r)^t > P(1 + rt). $$
Per $t = 0$ e $t = 1$ i due importi sono uguali.
:::

::: proof
Per $t = 0$ entrambi i membri valgono $P$, e per $t = 1$ valgono entrambi $P(1 + r)$. Per $t = 2$, $(1 + r)^2 = 1 + 2r + r^2 > 1 + 2r$, poiché $r^2 > 0$. Supponiamo che $(1 + r)^t > 1 + rt$ per un certo $t \ge 2$. Moltiplichiamo per il numero positivo $1 + r$:
$$ (1 + r)^{t+1} > (1 + rt)(1 + r) = 1 + r(t + 1) + r^2 t > 1 + r(t + 1). $$
Quindi la disuguaglianza passa da ogni $t$ a $t + 1$, e vale per ogni $t \ge 2$. Moltiplichiamo per $P > 0$.
:::

Il divario è piccolo all'inizio e grande più avanti. La @fig:cmpd-race mostra 1000 al 6% per 30 anni. Con l'interesse semplice l'importo raggiunge 2800. Con l'interesse composto raggiunge $1000 \cdot 1.06^{30} \approx 5743.49$, più del doppio.

::: figure fig:cmpd-race {fig=s18-cmpd-race width=0.85}
1000 al 6% annuo per 30 anni. L'interesse semplice dà la retta $1000(1 + 0.06t)$, e l'interesse composto dà i punti $1000 \cdot 1.06^t$. Il divario tratteggiato è l'interesse sugli interessi. Dopo 30 anni è 2943.49.
:::

## Valore attuale

Quanto devi depositare oggi per avere 10 000 tra 5 anni, al 5% annuo? Ci serve $P$ con $P \cdot 1.05^5 = 10\,000$. Dividiamo:
$$ P = \frac{10\,000}{1.05^5} = 10\,000 \cdot 1.05^{-5} \approx 7835.26. $$
Il numero $P$ è il valore attuale di 10 000 tra 5 anni. In generale il valore attuale di un importo $A$ tra $t$ anni è $P = A(1 + r)^{-t}$. L'esponente negativo porta indietro l'orologio, come nella @sec:dbl-back-in-time.

::: example ex:cmpd-present (Quale regalo vale di più?)
Lan può ricevere 5000 subito oppure 6000 tra 4 anni. La banca paga il 4% annuo. Quale regalo vale di più?

Il valore attuale di 6000 tra 4 anni è $6000 \cdot 1.04^{-4} \approx 5128.83$. Questo è più di 5000, quindi vale di più il regalo più lontano. In altre parole, 5000 depositati subito crescono solo fino a $5000 \cdot 1.04^4 \approx 5849.29$ in 4 anni.
:::

## Quale tasso?

Quale tasso annuo raddoppia una somma in 10 anni? Ci serve $(1 + r)^{10} = 2$. Il numero $1 + r$ è positivo, quindi è la decima radice positiva di 2, che il Capitolo 2 scrive come potenza:
$$ 1 + r = 2^{1/10} \approx 1.0718, \qquad r \approx 0.0718. $$
Un tasso di circa il 7.18% raddoppia il denaro in 10 anni. Allo stesso modo, se $P$ cresce fino ad $A$ in $t$ anni, allora $1 + r = \left(\frac{A}{P}\right)^{1/t}$.

::: example ex:cmpd-house (La crescita di un prezzo)
Un appartamento costava 80 000 nel 2010 e 125 000 nel 2022. Supponiamo che il prezzo sia cresciuto della stessa percentuale ogni anno. Trova questa percentuale.

Sono passati 12 anni, quindi $(1 + r)^{12} = \frac{125\,000}{80\,000} = 1.5625$. Allora $1 + r = 1.5625^{1/12} \approx 1.0379$. Il prezzo è cresciuto di circa il 3.8% all'anno.
:::

::: pitfall pit:cmpd-divide-growth (Non dividere la crescita per gli anni)
«Il prezzo è cresciuto del 56.25% in 12 anni, quindi è cresciuto di $\frac{56.25}{12} \approx 4.69$ % ogni anno.» Questa è la regola dell'interesse semplice. Verifica: $1.0469^{12} \approx 1.73$, non $1.5625$. I fattori annuali si moltiplicano, quindi si estrae una radice, non si divide.
:::

La domanda «dopo quanti anni il denaro raddoppia?» è più difficile. Ci serve $t$ in $1.05^t = 2$, e l'incognita è nell'esponente. Per ora possiamo solo provare dei valori: $1.05^{14} \approx 1.98$ e $1.05^{15} \approx 2.08$, quindi il denaro raddoppia nel quindicesimo anno. Il Capitolo 9 risolve queste equazioni con i logaritmi.

::: check chk:cmpd-yearly
1. Trova il montante di 2500 dopo 8 anni al 3% annuo.
2. Trova il valore attuale di 20 000 tra 6 anni al 5% annuo.
3. Una somma cresce da 4000 a 5000 in 5 anni. Trova il tasso annuo in percentuale con due cifre decimali.
4. Usa la @prop:cmpd-beats-simple per spiegare perché il divario nella @fig:cmpd-race cresce ogni anno.
:::
