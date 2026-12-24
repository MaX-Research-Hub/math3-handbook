---
title: "Risparmiare con versamenti uguali"
source: content/S20-sequences-and-series/05-geometric-sums/03-gsm-savings.md
source_hash: "47c6a791"
translator: agent
reviewed_by: ""
---

Il piano di Sara nella domanda iniziale prevede lo stesso versamento alla fine di ogni mese. In S18 hai trovato il valore di un piano con un versamento all'anno (@prop:cmpd-savings). Qui diamo un nome a questi piani, prendiamo periodi di durata qualsiasi e studiamo versamenti che iniziano subito o che crescono.

## Rendite

::: definition def:gsm-annuity (Rendita)
Una **rendita** è una successione di versamenti uguali, fatti a intervalli di tempo uguali. Il tempo da un versamento al successivo è il periodo, e l'interesse viene accreditato una volta per ogni periodo, al tasso $i$ per un periodo. Salvo diversa indicazione, ogni versamento avviene alla fine del proprio periodo.
:::

Un piano che mette da parte 100 al mese è una rendita, e lo sono anche le rate di un prestito, un affitto e una pensione. Il periodo può essere un mese, un trimestre, un anno o qualsiasi altra durata. Il tasso $i$ deve essere il tasso per un periodo: 0.4% al mese per Sara.

::: theorem thm:gsm-annuity (Il valore di una rendita)
Una rendita ha $n$ versamenti $P$, al tasso $i > 0$ per un periodo. Subito dopo l'ultimo versamento, i versamenti e i loro interessi danno
$$ A = P \cdot \frac{(1 + i)^n - 1}{i}. $$
:::

::: proof
La dimostrazione della @prop:cmpd-savings vale per qualsiasi periodo. Il versamento $k$ matura interessi per $n - k$ periodi, quindi cresce fino a $P(1 + i)^{n-k}$. Questi valori formano una serie geometrica con $n$ termini, primo termine $P$ e ragione $1 + i$. Per il @thm:gsm-sum la somma è $P \cdot \frac{(1 + i)^n - 1}{(1 + i) - 1}$, e $(1 + i) - 1 = i$.
:::

Per Sara, $P = 100$, $i = 0.004$ e $n = 120$. Quindi il piano dà
$$ A = 100 \cdot \frac{1.004^{120} - 1}{0.004} \approx 100 \cdot 153.632 = 15\,363.20. $$
Ha versato 12 000, quindi 3363.20 è interesse. La frazione $\frac{(1 + i)^n - 1}{i}$ è il valore di una rendita di 1. Un tempo le banche la stampavano in apposite tavole; oggi la dà una calcolatrice.

::: example ex:gsm-goal (Risparmiare per un obiettivo)
Minh vuole 8000 in 3 anni per un'automobile. La sua banca dà lo 0.3% al mese. Quanto deve mettere da parte alla fine di ogni mese?

Fa $n = 36$ versamenti con $i = 0.003$. Per il @thm:gsm-annuity, $P \cdot \frac{1.003^{36} - 1}{0.003} = 8000$. La frazione vale circa 37.9559, quindi $P \approx \frac{8000}{37.9559} \approx 210.77$. In tutto versa $36 \cdot 210.77 = 7587.72$, e l'interesse dà il resto.
:::

Alcuni piani prevedono ogni versamento all'inizio del periodo. Allora ogni versamento cresce per un periodo in più, quindi il valore alla fine dell'ultimo periodo è $(1 + i)$ volte il valore del @thm:gsm-annuity. Hai trovato questo risultato nell'@exr:cmpd-start-of-year di S18. Se Sara versa all'inizio di ogni mese, alla fine del mese 120 ha $1.004 \cdot 15\,363.20 \approx 15\,424.65$.

## Versamenti crescenti

Molte persone aumentano i propri risparmi quando aumenta lo stipendio. Allora i versamenti non sono più uguali, ma formano comunque una progressione geometrica.

::: theorem thm:gsm-growing (Versamenti che crescono a un tasso fisso)
Alla fine di ogni periodo, per $n$ periodi, si effettua un versamento. Il primo versamento è $D$, e ogni versamento è $1 + g$ volte il versamento precedente. Il tasso è $i > 0$ per un periodo, e $g \ne i$. Subito dopo l'ultimo versamento il piano dà
$$ A = D \cdot \frac{(1 + i)^n - (1 + g)^n}{i - g}. $$
:::

::: proof
Il versamento $k$ è $D(1 + g)^{k-1}$ e cresce per $n - k$ periodi fino a $D(1 + g)^{k-1}(1 + i)^{n-k}$. Raccogliamo $D(1 + i)^{n-1}$ e poniamo $q = \frac{1 + g}{1 + i}$. Allora
$$ A = D(1 + i)^{n-1}\left(1 + q + q^2 + \dots + q^{n-1}\right). $$
Poiché $g \ne i$, si ha $q \ne 1$, e il @thm:gsm-sum dà $A = D(1 + i)^{n-1} \cdot \frac{q^n - 1}{q - 1}$. Ora $(1 + i)^{n-1}\left(q^n - 1\right) = \frac{(1 + g)^n - (1 + i)^n}{1 + i}$ e $q - 1 = \frac{g - i}{1 + i}$. Dividendo, i fattori $1 + i$ si semplificano.
:::

::: example ex:gsm-growing (Un piano che cresce del 3% all'anno)
Lan risparmia 1200 alla fine del primo anno, e ogni anno risparmia il 3% in più dell'anno precedente. Il suo conto rende il 5% all'anno. Dopo 20 anni ha
$$ 1200 \cdot \frac{1.05^{20} - 1.03^{20}}{0.05 - 0.03} \approx 50\,831.19. $$
Ha versato $1200 \cdot \frac{1.03^{20} - 1}{0.03} \approx 32\,244.45$, per il @thm:gsm-sum. Con 1200 ogni anno e senza aumenti avrebbe solo 39 679.14.
:::

## Inizia presto

Il tempo conta più dei versamenti. Ana risparmia 2000 alla fine di ogni anno dai 25 ai 34 anni, poi smette e lascia i soldi nel conto. Tom inizia ai 35 anni e risparmia 2000 alla fine di ogni anno fino ai 64. I due conti rendono il 6% all'anno. Chi ha di più a 65 anni?

Ana fa 10 versamenti che, per il @thm:gsm-annuity, valgono $2000 \cdot \frac{1.06^{10} - 1}{0.06} \approx 26\,361.59$ ai 35 anni. Questa somma poi cresce per altri 30 anni, fino a $26\,361.59 \cdot 1.06^{30} \approx 151\,407.56$. Tom fa 30 versamenti, che valgono $2000 \cdot \frac{1.06^{30} - 1}{0.06} \approx 158\,116.37$ ai 65 anni. Ana ha versato 20 000 e Tom 60 000, ma alla fine hanno quasi lo stesso importo, come mostra la @fig:gsm-early.

::: figure fig:gsm-early {fig=s20-gsm-early width=0.9}
I conti di Ana e Tom dai 25 ai 65 anni, un punto per ogni anno, al 6% annuo. Ana versa 2000 all'anno per 10 anni e poi smette. Tom versa 2000 all'anno per 30 anni. A 65 anni Ana ha 151 407.56 e Tom ha 158 116.37.
:::

::: check chk:gsm-savings
1. Trova il valore di una rendita di 250 al trimestre per 5 anni, all'1% al trimestre, subito dopo l'ultimo versamento.
2. Quanto devi risparmiare alla fine di ogni anno per 10 anni, al 4% annuo, per avere 30 000?
3. Nel @thm:gsm-growing, perché deve valere $g \ne i$? Trova il valore del piano quando $g = i$.
:::
