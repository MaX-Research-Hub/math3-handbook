---
title: "Che cosa $r$ non vede"
source: content/S22-statistics/06-correlation/04-crr-limits.md
source_hash: "2e898559"
translator: agent
reviewed_by: ""
---

Il coefficiente di correlazione è un solo numero per un'intera nuvola di punti. Un numero non può descrivere ogni nuvola. In questa sezione esaminiamo quattro tipi di dati in cui $r$ da solo inganna: curve, nuvole di forme diverse con lo stesso $r$, punti lontani e medie di gruppi.

## Solo rette

La correlazione misura la vicinanza a una retta. Una forte relazione che segue una curva può avere un $r$ piccolo, o addirittura $r = 0$.

::: example ex:crr-parabola (Punti su una parabola)
Prendiamo i cinque punti $(x, x^2)$ per $x = -2, -1, 0, 1, 2$, come nella @fig:crr-parabola. Ogni $y$ è determinato dal rispettivo $x$. Ma $\bar{x} = 0$ e $\bar{y} = \frac{4 + 1 + 0 + 1 + 4}{5} = 2$, e la somma dei prodotti degli scarti è
$$ \sum_{i=1}^{5} (x_i - 0)(y_i - 2) = (-2)(2) + (-1)(-1) + 0 \cdot (-2) + 1 \cdot (-1) + 2 \cdot 2 = 0 . $$
Per la @prop:crr-formula, $r = 0$. I punti a sinistra scendono e quelli a destra salgono, e i loro prodotti si compensano.
:::

::: figure fig:crr-parabola {fig=s22-crr-parabola width=0.45}
Cinque punti sulla parabola $y = x^2$. Il valore di $y$ è determinato da $x$, ma $r = 0$.
:::

Quindi $r = 0$ significa «nessuna associazione lineare». Non significa «nessuna relazione». Prima di calcolare $r$, osserva il grafico e verifica che la nuvola segua una retta.

## Stesso r, nuvole diverse

Nel 1973 lo statistico Frank Anscombe inventò quattro piccoli insiemi di dati per mostrare perché un grafico deve venire prima [@anscombe1973]. Ogni insieme ha 11 coppie. Tutti e quattro hanno $\bar{x} = 9$, $\bar{y} = 7.50$, $\sigma_x = 3.16$, $\sigma_y = 1.94$ e $r = 0.816$, con tre cifre. Anche la retta di tendenza del Capitolo 7, $y = 3 + 0.5x$, è la stessa. La @fig:crr-anscombe mostra i quattro grafici.

::: figure fig:crr-anscombe {fig=s22-crr-anscombe width=1}
I quattro insiemi di dati di Anscombe [@anscombe1973], ciascuno con $r = 0.816$ e la stessa retta $y = 3 + 0.5x$. Solo l'insieme I sembra una nuvola attorno a una retta.
:::

L'insieme I è una nuvola attorno a una retta, e $r$ la descrive bene. L'insieme II si trova su una curva liscia, e una retta è la forma sbagliata. Nell'insieme III, dieci punti stanno su una retta con una correlazione vicina a 1, e un punto si trova molto più in alto. Nell'insieme IV, dieci punti hanno la stessa $x$, quindi non dicono nulla sul legame tra $x$ e $y$. Il valore $r = 0.816$ deriva da un singolo punto lontano. I quattro valori di $r$ coincidono, ma solo i grafici mostrano ciò che i dati dicono.

## Un punto lontano

In S13 un [[outlier|valore anomalo]] era un valore che si trova lontano dagli altri valori di una lista. In un grafico a dispersione, un punto può essere lontano dalla nuvola anche se ciascuno dei suoi due valori è ordinario.

::: example ex:crr-hot-day (Una giornata con poche vendite)
Aggiungiamo un 13° giorno ai dati sulle bibite: una giornata di 34 gradi in cui il negozio ha venduto solo 60 bibite, forse perché la strada era chiusa. La temperatura 34 rientra nell'intervallo degli altri giorni, e lo è quasi anche il numero 60. Ma il punto si trova ben sotto la nuvola. La correlazione scende da 0.966 a 0.469, come nella @fig:crr-outlier.
:::

::: figure fig:crr-outlier {fig=s22-crr-outlier width=1}
(a) I 12 giorni della @fig:crr-opening. (b) Gli stessi giorni e un 13° giorno di 34 gradi con 60 bibite. Un singolo punto abbassa $r$ da 0.97 a 0.47.
:::

::: definition def:crr-influential (Punto influente)
Un punto di un grafico a dispersione è un **punto influente** quando toglierlo cambia di molto la correlazione o la retta di tendenza.
:::

I punti lontani possono anche alzare $r$. Se il 13° giorno è una giornata di 45 gradi con 260 bibite, si trova ben a destra, ma sulla retta degli altri giorni. Allora $r$ sale da 0.966 a 0.986. Nell'insieme IV della @fig:crr-anscombe, un singolo punto lontano determina l'intera correlazione.

Un punto lontano da $\bar{x}$ e lontano da $\bar{y}$ dà un grande prodotto di punteggi z, quindi ha un grande effetto su $r$. Che cosa fare con un punto influente dipende dalla sua causa. Un dato scritto per errore si corregge. Una giornata reale ma insolita resta nei dati, e riportiamo $r$ con quel punto e senza.

::: pitfall pit:crr-remove (Eliminare punti per migliorare r)
Viene la tentazione di togliere i punti che rovinano una forte correlazione. Questo non è onesto. Se si toglie un punto, la relazione deve dirlo e spiegare perché. Una correlazione che dipende da uno o due punti è una prova debole.
:::

## Medie di gruppi

I dati si presentano spesso come medie: una media per ogni scuola, ogni città o ogni paese. La correlazione di queste medie può essere lontana dalla correlazione tra le persone dei gruppi.

::: definition def:crr-ecological (Correlazione ecologica)
Una **correlazione ecologica** è il coefficiente di correlazione di medie di gruppi, come una coppia di medie per ogni scuola o ogni regione, al posto di una coppia per ogni persona.
:::

::: example ex:crr-schools (Lettura e vocabolario)
In un'indagine inventata, 8 alunni in ciascuna di 4 scuole indicano le ore di lettura settimanali e il punteggio in un test di vocabolario. La @fig:crr-ecological (a) mostra i 32 alunni, con $r = 0.59$. Le quattro medie scolastiche sono $(2.6, 43.8)$, $(5.4, 57.0)$, $(7.8, 60.0)$ e $(9.1, 63.0)$, con una cifra decimale. Hanno $r = 0.96$, come nel pannello (b).
:::

::: figure fig:crr-ecological {fig=s22-crr-ecological width=1}
Ore di lettura e punteggi di vocabolario inventati. (a) 32 alunni di quattro scuole, con $r = 0.59$. (b) Le quattro medie scolastiche, con $r = 0.96$. Ogni scuola ha il suo simbolo.
:::

Le medie nascondono la dispersione all'interno di ogni scuola. Ogni media è vicina al centro del proprio gruppo, quindi i quattro punti stanno più vicini a una retta dei 32 alunni. Una correlazione ecologica è spesso più forte della correlazione tra le persone. Può persino avere il segno opposto.

::: example ex:crr-robinson (Nascere all'estero e saper leggere)
Nel 1950 il sociologo William Robinson utilizzò il censimento degli Stati Uniti del 1930 [@robinson1950]. Per ogni persona sapeva se era nata all'estero e se sapeva leggere. Per le persone, la correlazione tra «nato all'estero» e «non sa leggere» era 0.118: le persone nate all'estero erano un po' più spesso analfabete. Per i 48 stati, la correlazione tra la percentuale di nati all'estero e la percentuale di analfabeti era $-0.526$. Gli stati con molte persone nate all'estero avevano meno analfabeti.
:::

Il segno cambia perché le persone nate all'estero tendevano a vivere in stati con buone scuole, dove poche delle persone nate nel paese erano analfabete. Le medie degli stati dicono qualcosa sugli stati, non sulle persone. L'errore di leggere una correlazione di gruppi come correlazione di persone si chiama fallacia ecologica.

::: remark rem:crr-ecological-use
Le correlazioni ecologiche non sono sbagliate in sé. A un urbanista possono interessare i quartieri, non delle persone. L'errore sta solo nel salto dai gruppi alle persone.
:::

::: check chk:crr-limits
Per ogni gruppo di dati, di' se $r$ è un buon riassunto, e perché. (a) Le età e le altezze di 200 persone da 2 a 60 anni. (b) La temperatura e le bibite in 30 giorni estivi, con un giorno in cui il negozio era chiuso e non ha venduto nulla. (c) Il reddito medio e gli anni medi di scolarità in 20 paesi, usati per dire quanto un anno in più di scuola aggiunge al reddito di una persona.
:::
