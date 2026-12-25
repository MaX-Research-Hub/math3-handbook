---
title: Lo scarto interquartile
source: content/S13-data-and-chance/04-range-quartiles/03-spr-iqr.md
source_hash: "6e506b4e"
translator: agent
reviewed_by: ""
---

Il campo di variazione dei tempi di studio è $44 - 20 = 24$ minuti. Dipende solo da due alunni: il più veloce e il più lento. I quartili descrivono la metà centrale della classe, e la distanza tra loro è una seconda misura della dispersione. La @fig:spr-iqr mostra entrambi.

::: figure fig:spr-iqr {fig=s13-spr-iqr width=1}
I tempi di studio di 12 alunni. Il campo di variazione, 24 minuti, copre tutti i dati. Lo scarto interquartile, 10 minuti, copre la metà centrale in ombra, da $Q_1 = 26$ a $Q_3 = 36$.
:::

## La dispersione della metà centrale

::: definition def:spr-iqr (Scarto interquartile) {lean="none: the school name for the upper quartile minus the lower quartile of data"}
Lo **scarto interquartile** di dati quantitativi è il quartile superiore meno il quartile inferiore: $Q_3 - Q_1$.
:::

Per i tempi di studio, lo scarto interquartile è $36 - 26 = 10$ minuti. Per la @prop:spr-order, non è mai negativo e non è mai maggiore del campo di variazione.

Che cosa succede se un alunno ha studiato molto più a lungo? La @fig:spr-outlier cambia il tempo più lungo da 44 a 80 minuti. Il campo di variazione passa da 24 a 60, ma lo scarto interquartile resta 10.

::: figure fig:spr-outlier {fig=s13-spr-outlier width=1}
In alto: i 12 tempi di studio, con campo di variazione 24 e scarto interquartile 10. In basso: il tempo più lungo è 80 invece di 44. Il campo di variazione cresce a 60, e lo scarto interquartile resta 10.
:::

::: proposition prop:spr-iqr-resists (Lo scarto interquartile resiste a un valore anomalo)
I dati hanno $n \geq 6$ valori. Quando il valore massimo aumenta di $d$, il campo di variazione aumenta di $d$, e i quartili, la mediana e lo scarto interquartile non cambiano.
:::

::: proof
Il valore minimo resta lo stesso, e il valore massimo cresce di $d$, quindi il campo di variazione cresce di $d$. Il valore massimo resta il più grande, quindi tutti i valori mantengono il loro posto nell'ordine. La metà inferiore e la mediana non usano l'ultimo posto, quindi $Q_1$ e la mediana non cambiano. La metà superiore ha almeno 3 valori, poiché $n \geq 6$. Il suo valore massimo cresce di $d$, e la mediana della metà superiore usa solo i posti centrali. Con 3 o più valori, l'ultimo posto non è uno di quelli centrali. Quindi $Q_3$ non cambia, e nemmeno $Q_3 - Q_1$.
:::

Lo stesso ragionamento vale quando il valore minimo diventa più piccolo. Quindi lo scarto interquartile, come la mediana, è resistente ai valori anomali. Per questo la mediana e lo scarto interquartile vanno bene insieme: descrivono il centro dei dati e la dispersione della metà centrale, e pochi valori strani non li spostano.

::: example ex:spr-compare (Confrontare due classi)
In un test di salto lungo, la classe A ha i quartili 142 cm e 168 cm, e il campo di variazione 70 cm. La classe B ha i quartili 150 cm e 162 cm, e il campo di variazione 80 cm. Quale classe salta in modo più uniforme?

Passo 1. Lo scarto interquartile della classe A è $168 - 142 = 26$ cm. Per la classe B è $162 - 150 = 12$ cm.

Passo 2. La metà centrale della classe B è concentrata in 12 cm, meno della metà dei 26 cm della classe A.

Passo 3. La classe B ha il campo di variazione maggiore, ma questo può dipendere da uno o due alunni. Le metà centrali mostrano che la classe B salta in modo più uniforme.
:::

::: example ex:spr-not-half-range (Un controesempio: metà del campo di variazione)
Kim dice che lo scarto interquartile è la metà del campo di variazione, perché copre metà dei dati. Per i tempi di studio, metà del campo di variazione è 12, ma lo scarto interquartile è 10. Quando il tempo più lungo diventa 80 minuti, metà del campo di variazione è 30, e lo scarto interquartile è ancora 10. La metà centrale dei valori non è la metà centrale della retta dei numeri.
:::

::: pitfall pit:spr-iqr-two-numbers (Lo scarto interquartile è un numero)
Leo scrive: «Lo scarto interquartile è da 26 a 36». Questi sono i due quartili. Lo scarto interquartile è la loro differenza, 10 minuti. Come per il campo di variazione, indica un solo numero con la sua unità.
:::

::: check chk:spr-iqr
1. Calcola lo scarto interquartile di 4, 7, 8, 10, 12, 15, 16, 19.
2. I dati hanno $Q_1 = 35$ e uno scarto interquartile di 18. Calcola $Q_3$.
3. Nei dati 2, 3, 5, 6, 7, 9, 10, il valore 10 diventa 50. Quale tra il campo di variazione e lo scarto interquartile cambia?
4. Perché lo scarto interquartile non è mai maggiore del campo di variazione?
:::
