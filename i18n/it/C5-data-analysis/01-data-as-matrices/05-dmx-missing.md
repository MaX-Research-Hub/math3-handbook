---
title: Valori mancanti
source: content/C5-data-analysis/01-data-as-matrices/05-dmx-missing.md
source_hash: "67ddf9af"
translator: agent
reviewed_by: ""
---

Le tabelle reali hanno buchi. Delle 398 auto di Auto MPG, 6 non hanno la potenza nel file. Due pinguini non hanno nessuna delle quattro misure, e altri 9 dei restanti 342 non hanno il sesso. Un metodo matriciale richiede ogni elemento, quindi dobbiamo decidere cosa fare con i buchi, e la scelta giusta dipende dal motivo per cui i valori mancano.

## Perché i valori mancano

La matrice $R \in \{0, 1\}^{n \times p}$ registri i buchi, con $r_{ij} = 1$ quando $x_{ij}$ è osservato. Considera le righe di $X$ e di $R$ come casuali. Dividi $X$ nella parte osservata $X_{\mathrm{obs}}$ e la parte mancante $X_{\mathrm{mis}}$.

::: definition def:dmx-missing-mechanisms (Meccanismi dei dati mancanti) {lean="none: MAR asks for the law of R given the part X_obs of the data that R itself selects, and Mathlib has no conditional law given such a random part of a vector"}
Una tabella con **dati mancanti** ha elementi che non sono stati osservati, registrati da $R$. I valori sono

1. mancanti in modo completamente casuale (MCAR) se la legge di $R$ non dipende da $X$;
2. mancanti in modo casuale (MAR) se la legge di $R$ dato $X$ dipende solo da $X_{\mathrm{obs}}$;
3. mancanti in modo non casuale (MNAR) negli altri casi.
:::

Nel caso MCAR le righe complete sono un campione casuale di tutte le righe. Nel caso MAR la probabilità che un valore manchi può dipendere da altri valori che osserviamo, per esempio il peso dell'auto. Nel caso MNAR dipende dal valore mancante stesso, come quando i bevitori pesanti saltano la domanda sull'alcol. I dati non possono distinguere MAR da MNAR, perché il test richiederebbe i valori che mancano.

## Casi completi

La scelta più semplice è l'analisi dei casi completi: cancella ogni riga con un buco. Auto MPG ha allora 392 auto. Questo non introduce distorsione nel caso MCAR, ma spreca gli altri elementi delle righe cancellate.

Le 6 auto senza potenza non sono un campione casuale. Il loro peso medio è 2503 lb, contro 2970 lb per tutte le 398 auto, e la loro percorrenza media è 28.0 miglia per gallone, contro 23.5. La percorrenza media delle 392 auto complete è 23.45, un po' più basso di quella di tutte le auto. La differenza è piccola qui perché sono scomparse solo 6 righe, ma la direzione mostra che i buchi non sono MCAR. Dato che le auto leggere sono quelle che mancano, i buchi potrebbero essere MAR, dato il peso.

## Imputazione della media

Una seconda scelta riempie ogni buco di una colonna con la media dei valori osservati della colonna. Questo mantiene tutte le righe, ma cambia la dispersione.

::: proposition prop:dmx-mean-imputation (L'imputazione della media riduce la varianza)
Siano $x_1, \ldots, x_m$ i valori osservati di una colonna, con media $\bar{x}_m$ e varianza campionaria $s_m^2$, e siano mancanti gli altri $n - m$ valori, con $2 \le m < n$. Riempi ogni elemento mancante con $\bar{x}_m$. La colonna riempita ha media $\bar{x}_m$ e varianza campionaria
$$ s_n^2 = \frac{m - 1}{n - 1} \, s_m^2 . $$
Se $s_m^2 > 0$, allora $s_n^2 < s_m^2$.
:::

::: proof
La colonna riempita ha $m$ valori con somma $m \bar{x}_m$ e $n - m$ valori uguali a $\bar{x}_m$, quindi la sua somma è $n \bar{x}_m$ e la sua media è $\bar{x}_m$. gli elementi riempiti hanno scostamento 0 da questa media, quindi la somma dei quadrati degli scostamenti è $\sum_{i \le m} (x_i - \bar{x}_m)^2 = (m - 1) s_m^2$. Dividendo per $n - 1$ ottieni la formula, e $m - 1 < n - 1$ dà la disuguaglianza quando $s_m^2 > 0$.
:::

::: lean prop:dmx-mean-imputation
:::

Per la potenza di Auto MPG, $m = 392$ e $n = 398$. La varianza osservata è 1481.57, e dopo che i sei buchi sono riempiti con la media 104.47 diventa $1481.57 \cdot 391/397 = 1459.18$. La @fig:dmx-missing mostra dove finiscono le auto riempite.

::: figure fig:dmx-missing {fig=c5-dmx-missing width=0.85}
Potenza in funzione del peso per le 398 auto di Auto MPG. Le sei auto senza potenza sono riempite con la media 104.47 e si trovano sulla linea tratteggiata. Le tre più leggere di esse, a 1835, 2046 e 2320 lb, si collocano sopra quasi tutte le auto di peso simile, quindi questi punti riempiti sono fuori dalla nuvola.
:::

La correlazione tra potenza e peso scende da 0.8645 a 0.8606. Con 6 buchi su 398 righe il danno è piccolo. Con molti buchi, l'imputazione della media rende gli intervalli di confidenza troppo stretti e le correlazioni troppo deboli, e l'@exr:dmx-mean-imputation mostra che la media è la costante di riempimento che riduce di più la varianza.

Un riempimento migliore usa le altre colonne. Una retta ai minimi quadrati di potenza su peso, adattata alle 392 auto complete, è $\widehat{\mathrm{hp}} = -12.18 + 0.03918 \cdot \mathrm{weight}$. Riempie i sei buchi con 68.0, 100.5, 59.7, 101.6, 78.7 e 106.7, quindi le leggere Renault ricevono una potenza bassa. Questa imputazione per regressione è corretta in media nel caso MAR dato il peso. Però colloca i punti riempiti su una retta, quindi riduce anche la dispersione. Il Capitolo 8 riempie i buchi con EM, che tiene conto di questo, e il Capitolo 12 riempie un'intera matrice con molti buchi a partire dall'ipotesi che abbia rango basso.

::: check chk:dmx-missing
1. Un sondaggio chiede il reddito, e le persone con redditi elevati rifiutano più spesso. Quale meccanismo è questo?
2. Una colonna ha i valori osservati 2, 4, 6 e due buchi. Riempili con la media. Quali sono le varianze prima e dopo?
3. Perché l'analisi dei casi completi può essere distorta nel caso MAR?
:::
