---
title: Grafici a dispersione
source: content/S14-linear-functions/09-trend-lines/01-trd-scatter.md
source_hash: "94b7e5c1"
translator: agent
reviewed_by: ""
---

Un medico misura l'età e l'altezza di molti bambini. Un negozio annota la temperatura e il numero di bibite fredde che vende ogni giorno. In ogni caso i dati sono coppie di numeri. Per vedere come i due numeri di una coppia variano insieme, rappresentiamo ogni coppia come un punto.

## Punti per le coppie

::: definition def:trd-scatter (Grafico a dispersione) {lean="none: a drawing of a data set, with one point in a coordinate plane for each pair of values"}
Un **grafico a dispersione** di un insieme di dati formato da coppie $(x, y)$ è un piano cartesiano con un punto per ogni coppia. I punti non sono collegati tra loro.
:::

In S6 un grafico a linee collega i suoi punti nell'ordine cronologico, come la temperatura di ogni ora. In un grafico a dispersione i punti non hanno un ordine, quindi non li colleghiamo. Gli assi di un grafico a dispersione spesso partono da un numero diverso da 0, così i punti riempiono il disegno.

I punti di un grafico a dispersione possono mostrare uno schema. La @fig:trd-patterns mostra tre schemi. I punti possono salire da sinistra a destra: un $x$ più grande corrisponde a un $y$ più grande. Possono scendere: un $x$ più grande corrisponde a un $y$ più piccolo. Oppure possono non mostrare alcuna tendenza.

::: figure fig:trd-patterns {fig=s14-trd-patterns width=0.95}
Tre grafici a dispersione. A sinistra: i punti salgono, come l'altezza con l'apertura delle braccia. Al centro: i punti scendono, come il prezzo di un'auto usata con la sua età. A destra: i punti non mostrano alcuna tendenza, come l'altezza di uno studente con il giorno del mese della sua nascita.
:::

::: example ex:trd-arm (Apertura delle braccia e altezza)
Gli otto studenti dell'introduzione danno un grafico a dispersione crescente: un'apertura delle braccia maggiore corrisponde a un'altezza maggiore. Lo schema è netto, poiché i punti sono vicini a una retta. Ma non è una regola. Lo studente con apertura delle braccia 162 cm è più basso di quello con apertura 158 cm.
:::

::: example ex:trd-line-graph (Un controesempio: collegare i punti)
Bao collega gli otto punti della @fig:trd-opening da sinistra a destra e ottiene una spezzata. Questo disegno suggerisce che l'altezza diminuisca tra le aperture 158 e 162. Ma nessuno studente ha un'apertura delle braccia compresa tra questi valori, e la spezzata non dice nulla di nuovo. Un grafico a dispersione mantiene i punti separati, e noi guardiamo l'insieme dei punti.
:::

## Il punto delle medie

La media di una lista di numeri è la loro somma divisa per quanti sono, come in S13. Per un insieme di dati formato da coppie, calcoliamo la media dei primi numeri e la media dei secondi numeri.

Per gli otto studenti, le aperture delle braccia danno in tutto 1296 e anche le altezze danno in tutto 1296. Entrambe le medie sono $1296 \div 8 = 162$. Quindi il punto delle medie è $(162, 162)$. Si trova in mezzo ai punti. La prossima proposizione dice che il punto delle medie sta sempre dentro la zona dei dati.

::: proposition prop:trd-middle (La media è al centro)
Siano $x_1, x_2, \dots, x_n$ numeri, con valore minimo $s$ e valore massimo $t$, e sia $p$ la loro media. Allora $s \le p \le t$.
:::

::: proof
Ogni numero è almeno $s$, quindi la loro somma è almeno $n \times s$. Dividi per $n$: $p \ge s$. Ogni numero è al più $t$, quindi la loro somma è al più $n \times t$, e $p \le t$.
:::

Quindi il punto delle medie $(p, q)$ sta nel rettangolo che contiene tutti i punti del grafico a dispersione. Può comunque essere un punto che non compare nei dati, come $(162, 162)$.

::: pitfall pit:trd-mean-point (La media delle coppie)
Lan vuole il punto delle medie di $(1, 5)$, $(2, 3)$ e $(6, 4)$. Somma tutti e sei i numeri, $1 + 5 + 2 + 3 + 6 + 4 = 21$, e divide per 6. Ma i primi numeri e i secondi numeri hanno significati diversi. Separa le due medie: $(1 + 2 + 6) \div 3 = 3$ e $(5 + 3 + 4) \div 3 = 4$. Il punto delle medie è $(3, 4)$.
:::

::: check chk:trd-scatter
1. I punti $(1, 3)$, $(2, 5)$, $(4, 6)$ e $(5, 10)$ salgono o scendono? Trova il loro punto delle medie.
2. Cinque studenti indicano le ore che guardano la televisione in un giorno di scuola e il loro punteggio in una verifica su 10: $(0, 9)$, $(1, 9)$, $(2, 7)$, $(3, 6)$, $(4, 4)$. Descrivi lo schema e trova il punto delle medie.
3. I primi numeri di un insieme di dati sono 3, 5, 6 e 10. La loro media può essere 11? Spiega perché.
4. Perché non colleghiamo i punti di un grafico a dispersione?
:::
