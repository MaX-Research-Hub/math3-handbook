---
title: "Popolazione, parametro e statistica"
source: content/S22-statistics/01-studies-experiments/01-sty-population.md
source_hash: "9d6719c7"
translator: agent
reviewed_by: ""
---

Una città ha 40 000 adulti. Il consiglio comunale vuole sapere quale frazione di loro va al lavoro in bicicletta. Non può interrogare tutti i 40 000, quindi una società di sondaggi ne interroga 500 e 85 di loro dichiarano di andare in bicicletta. La società riporta che circa il 17% degli adulti della città va al lavoro in bicicletta. In questa frase si nascondono due numeri: la frazione sconosciuta tra i 40 000 adulti e la frazione 85 su 500. La statistica le tiene distinte.

## Due tipi di numero

In S13 la [[population|popolazione]] di una domanda era l'intero gruppo a cui la domanda si riferisce, e un campione era la sua parte di cui raccogliamo i dati (@def:smp-population). Un'indagine che coinvolge ogni membro è un censimento. Ora diamo un nome ai numeri che descrivono ciascun gruppo.

::: definition def:sty-parameter (Parametro e statistica)
Un **parametro** è un numero che descrive l'intera popolazione, come la media di una variabile su tutti i membri oppure la frazione di membri che possiedono una data caratteristica. Una **statistica** è un numero calcolato dai dati di un campione.
:::

Nell'esempio della città, la frazione di tutti i 40 000 adulti che vanno in bicicletta è un parametro. La frazione $\frac{85}{500} = 0.17$ nel campione è una statistica. Un parametro è fisso, ma noi non lo conosciamo. Una statistica è nota appena si hanno i dati, ma cambia quando si prende un altro campione. In S13 questa variazione era la [[sampling-variation|variazione campionaria]] (@def:smp-variation).

::: example ex:sty-names (Dare un nome alle parti di uno studio)
(a) Una fabbrica produce 20 000 lampadine al giorno. Un ispettore prova 50 lampadine di un giorno e trova che la loro durata media è di 1180 ore. La popolazione è formata dalle 20 000 lampadine di quel giorno. Il parametro è la durata media di tutte le 20 000 lampadine. Il campione è formato dalle 50 lampadine provate, e la statistica è 1180 ore. Un censimento qui è impossibile, perché la prova brucia le lampadine.

(b) Una scuola interroga 60 dei suoi 900 studenti su quanto dormono nelle notti prima di un giorno di scuola. Il parametro è la mediana dei 900 tempi di sonno, e la statistica è la mediana delle 60 risposte.
:::

Lo scopo di uno studio è conoscere il parametro. Usiamo la statistica come sua stima. Il Capitolo 9 dice di quanto la stima può allontanarsi dal parametro quando il campione è scelto a caso. Questo capitolo pone una domanda che viene prima: il campione è scelto in modo che la statistica sia una stima affidabile?

## Le proporzioni sono medie

Molti studi contano una caratteristica, per esempio se una persona va in bicicletta. Il parametro è allora la proporzione di membri che possiedono quella caratteristica. Assegna a ogni membro il valore 1 se la possiede e 0 se non la possiede.

::: proposition prop:sty-proportion-mean (Una proporzione è una media di zeri e uni)
Un gruppo ha $n$ membri. Sia $x_i = 1$ se il membro $i$ possiede una data caratteristica e $x_i = 0$ se non la possiede. Allora la proporzione di membri che possiedono la caratteristica è la media $\frac{1}{n}\sum_{i=1}^{n} x_i$.
:::

::: proof
Nella somma $\sum_{i=1}^{n} x_i$, ogni membro che possiede la caratteristica contribuisce con 1 e ogni membro che non la possiede contribuisce con 0. Quindi la somma è il numero $a$ di membri che possiedono la caratteristica. La media è $\frac{a}{n}$, cioè la proporzione.
:::

La proposizione vale per l'intera popolazione e per un campione. Quindi la proporzione in una popolazione è un parametro dello stesso tipo della media di una popolazione, e la proporzione in un campione è una statistica dello stesso tipo della media di un campione. Per la città, le 500 risposte sono 85 uni e 415 zeri, e la loro media è $\frac{85}{500} = 0.17$. Quindi ogni fatto sulle medie dà anche un fatto sulle proporzioni.

::: pitfall pit:sty-statistic-is-parameter (Una statistica non è il parametro)
La frase «il 17% degli adulti va in bicicletta» sembra un fatto sulla città. È un fatto su 500 persone. Un altro campione di 500 darebbe un numero diverso, forse il 15% o il 19%. Leggi ogni statistica come una stima di un parametro e chiediti come è stato scelto il campione.
:::

## Un censimento o un campione

Perché non fare sempre un censimento? Un censimento di una popolazione numerosa costa molto tempo e molto denaro, e alcune misure distruggono ciò che misurano, come mostrano le lampadine. Un censimento può persino essere meno accurato di un buon campione, perché richiede molti operatori e alcuni commettono errori o lasciano fuori delle persone. Il resto del capitolo riguarda come scegliere un buon campione.

::: check chk:sty-population
1. Un ospedale pesa tutti i 312 neonati nati lì in un anno e trova un peso medio di 3.4 kg. 3.4 kg è un parametro o una statistica, se la domanda riguarda i neonati nati in quell'ospedale in quell'anno?
2. Un'indagine interroga 1200 dei 7 milioni di adulti di un paese per sapere se si fidano delle notizie, e 492 rispondono di sì. Identifica la popolazione, il parametro, il campione e la statistica, e calcola la statistica.
3. Scrivi le risposte di cinque persone alla domanda «Possiedi una bicicletta?» come uni e zeri, in modo che la loro media sia 0.6.
:::
