---
title: Esercizi
source: content/S18-exponentials-and-logarithms/05-compound-interest/exercises.md
source_hash: "8ada4db3"
translator: agent
reviewed_by: ""
---

::: exercise exr:cmpd-amounts {level=1}
Trova il montante di 3000 dopo 6 anni al 4% annuo, con interesse accreditato (a) una volta l'anno, (b) ogni trimestre, (c) ogni mese.
:::

::: exercise exr:cmpd-present-values {level=1}
Trova il valore attuale di 15 000 tra 10 anni, al 3% annuo e al 6% annuo. Perché il valore attuale è minore con il tasso più alto?
:::

::: exercise exr:cmpd-effective-rates {level=1}
Trova il tasso annuo effettivo di ciascuna offerta: (a) 9% annuo accreditato mensilmente, (b) 9% annuo accreditato ogni semestre, (c) 2.5% al trimestre.
:::

::: exercise exr:cmpd-sums {level=1}
Usa la @prop:cmpd-sum per calcolare (a) $1 + 1.1 + 1.1^2 + 1.1^3 + 1.1^4$, (b) $1 + \frac12 + \frac14 + \dots + \frac{1}{2^9}$.
:::

::: exercise exr:cmpd-laptop {level=1}
Un computer portatile costa 1500 e perde il 30% del suo valore ogni anno. Trova il suo valore dopo 4 anni. Dopo quanti anni interi varrà meno di 300 per la prima volta?
:::

::: exercise exr:cmpd-simple-compound {level=1}
Trova il montante di 5000 dopo 10 anni al 7% annuo con interesse semplice e con interesse composto accreditato una volta l'anno. A quanto ammonta l'interesse sugli interessi?
:::

::: exercise exr:cmpd-double-rate {level=2}
Quale tasso annuo raddoppia una somma in 8 anni? Quale tasso annuo la triplica in 20 anni? Indica i tassi in percentuale con due cifre decimali.
:::

::: exercise exr:cmpd-not-multiple {level=2}
(a) Calcola il montante di 1000 dopo un anno al 12%, accreditato mensilmente e accreditato giornalmente, con $n = 365$.

(b) Spiega perché la @prop:cmpd-split non dice quale dei due montanti è maggiore.

(c) Usa la @prop:cmpd-split per dimostrare che $n = 24$ rende più di $n = 12$, e che $n = 730$ rende più di $n = 365$.
:::

::: exercise exr:cmpd-three-offers {level=2}
L'offerta A rende il 7% annuo, accreditato una volta l'anno. L'offerta B rende il 6.8% annuo, accreditato mensilmente. L'offerta C rende il 6.85% annuo, accreditato giornalmente, con $n = 365$. Ordina le offerte.
:::

::: exercise exr:cmpd-monthly-plan {level=2}
Ben versa 100 su un conto alla fine di ogni mese per 5 anni. Il conto rende il 6% annuo, accreditato mensilmente. Quanto ha dopo l'ultimo versamento? Quanto di questo è interesse?
:::

::: exercise exr:cmpd-car-loan {level=2}
Un prestito di 15 000 per un'auto dura 3 anni al 6% annuo, accreditato mensilmente. Viene rimborsato con 36 rate uguali alla fine di ogni mese. Trova l'importo della rata e l'interesse totale.
:::

::: exercise exr:cmpd-real-growth {level=2}
Un conto di risparmio rende il 4% annuo e i prezzi aumentano del 2.5% annuo. Per quale fattore si moltiplica il valore reale del risparmio ogni anno? Quanto valgono 10 000 risparmiati oggi dopo 10 anni, in soldi di oggi?
:::

::: exercise exr:cmpd-half-value {level=2}
Un'auto perde il 15% del suo valore ogni anno. Dopo quanti anni interi varrà meno di metà del suo valore iniziale per la prima volta? Quale tasso di svalutazione dimezza il valore in esattamente 4 anni?
:::

::: exercise exr:cmpd-start-of-year {level=2}
Lan versa $D$ su un conto all'inizio di ogni anno per $n$ anni, al tasso $r$. Dimostra che alla fine dell'anno $n$ ha $D(1 + r) \cdot \frac{(1 + r)^n - 1}{r}$. Confronta con la @prop:cmpd-savings.
:::

::: exercise exr:cmpd-two-accounts {level=2}
Il conto A parte con 10 000 al 3% annuo e il conto B parte con 6000 al 6% annuo. Entrambi accreditano l'interesse una volta l'anno. Spiega perché B deve superare A a un certo momento, e trova il primo anno intero in cui B contiene di più.
:::

::: exercise exr:cmpd-loan-present {level=3}
Un prestito $L$ al tasso $r$ viene rimborsato con $n$ rate $R$ alla fine di ogni anno, come nella @prop:cmpd-loan. Dimostra che i valori attuali delle rate hanno somma $L$:
$$ \frac{R}{1 + r} + \frac{R}{(1 + r)^2} + \dots + \frac{R}{(1 + r)^n} = L. $$
:::

::: exercise exr:cmpd-forever {level=3}
Un fondo contiene $L$ al tasso $r$ annuo e paga $R$ alla fine di ogni anno. Usa la @prop:cmpd-loan per dimostrare: se $R = rL$, il fondo resta uguale a $L$ per sempre; se $R < rL$, cresce; se $R > rL$, si svuota dopo alcuni anni. Quanto deve contenere un fondo al 4% per pagare un premio di 5000 ogni anno per sempre?
:::

::: exercise exr:cmpd-ceiling {level=3}
Sia $0 < r < 1$. Dimostra che per ogni numero intero $n \ge 1$,
$$ \left(1 + \frac{r}{n}\right)^n < \frac{1}{1 - r}. $$
Quindi 1000 al 12% annuo non può mai crescere oltre circa 1136.36 in un anno, per quante volte si accrediti l'interesse.
:::

## Parliamone

1. Una banca pubblicizza «il tasso più alto in città» con il suo tasso nominale. Un'altra banca pubblicizza il suo tasso effettivo. Quale numero dovrebbe imporre la legge alle banche di indicare, e perché?
2. Conviene rimborsare un prestito in anticipo, se la banca lo consente? Rifletti sull'interesse che risparmi e sul denaro di cui non disporrai più.
3. Progetto: trova i tassi di due conti di risparmio reali e di un prestito, con i rispettivi periodi di capitalizzazione. Calcola i tassi effettivi e confrontali con i tassi che le banche pubblicano.
4. Un nonno aveva depositato 100 al 5% annuo nel 1950 e se n'era dimenticato. Quanto varrebbe nel 2050? Perché storie come questa sono rare nella vita reale?
