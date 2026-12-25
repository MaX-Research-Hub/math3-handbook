---
title: La scala di un disegno
source: content/S9-ratio-and-rate/10-scale-drawings/01-scale-of-a-drawing.md
source_hash: "4b21f9e7"
translator: agent
reviewed_by: ""
---

Una foto di un gatto sul telefono è piccola, ma il gatto nella foto ha la stessa forma del gatto vero. Ogni lunghezza nella foto è la lunghezza reale divisa per lo stesso numero. Un disegno così ha un nome.

## Disegni in scala e scale

::: definition def:scl-drawing (Disegno in scala) {lean="none: the name of a kind of picture; the propositions of this chapter state the facts about the lengths"}
Un **disegno in scala** è un disegno di un oggetto in cui ogni lunghezza è la lunghezza reale moltiplicata per lo stesso numero. Sono in scala le mappe, le piante delle stanze e anche i modelli di navi.
:::

::: definition def:scl-scale (Scala) {lean="none: school name for the ratio of two lengths; the propositions state the facts"}
La **scala** di un disegno in scala è il rapporto tra una lunghezza sul disegno e la lunghezza reale, con le due lunghezze nella stessa unità. Spesso si scrive $1 : n$: 1 unità sul disegno per $n$ unità nella realtà.
:::

La pianta di Mai è in scala $1 : 50$. Poiché le due lunghezze hanno la stessa unità, la scala non ha unità. 1 cm sulla pianta corrisponde a 50 cm nella stanza, 1 mm sulla pianta corrisponde a 50 mm nella stanza, e 1 m sulla pianta corrisponderebbe a 50 m. Una scala si può esprimere anche a parole con due unità: «1 cm per 50 cm», oppure «2 cm per 1 m». Per scriverla come rapporto, prima si portano le due lunghezze alla stessa unità.

::: example ex:scl-words-to-ratio (Dalle parole al rapporto)
Una pianta dice «1 cm per 2 m». Scrivi la scala come rapporto.

2 m sono 200 cm. Quindi 1 cm sulla pianta corrisponde a 200 cm nella realtà, e la scala è $1 : 200$.
:::

::: example ex:scl-ratio-to-words (Dal rapporto alle parole)
Una mappa ha la scala $1 : 25{,}000$. Quale lunghezza sul terreno corrisponde a 1 cm sulla mappa?

1 cm sulla mappa corrisponde a $25{,}000$ cm sul terreno. $25{,}000$ cm sono 250 m. Quindi 1 cm sulla mappa corrisponde a 250 m sul terreno.
:::

## Dal disegno alla realtà

Ogni lunghezza del disegno sta nello stesso rapporto $1 : n$ con la lunghezza reale. Quindi le lunghezze reali sono proporzionali alle lunghezze sul disegno, con la costante $n$. La @fig:scl-lines mostra la pianta di Mai su una doppia retta dei numeri.

::: figure fig:scl-lines {fig=s9-scl-lines width=1}
La scala $1 : 50$ su una doppia retta dei numeri. Sulla retta superiore c'è la lunghezza sulla pianta in centimetri, su quella inferiore la lunghezza reale in centimetri. 1 cm sta sopra 50 cm, 4 cm sta sopra 200 cm, e 8 cm sta sopra 400 cm.
:::

::: proposition prop:scl-lengths (Lunghezze in scala)
Un disegno in scala ha la scala $1 : n$. Una lunghezza $d$ sul disegno e la lunghezza reale corrispondente $r$, nella stessa unità, soddisfano $r = n \times d$ e $d = r \div n$.
:::

::: proof
Per la definizione di scala, $d : r$ è equivalente a $1 : n$. Per la @prop:eqr-values, i loro valori sono uguali: $\tfrac{r}{d} = \tfrac{n}{1} = n$. Moltiplichiamo entrambi i membri per $d$: $r = n \times d$. Dividiamo entrambi i membri per $n$: $d = r \div n$.
:::

Quindi moltiplicando per $n$ si va dal disegno alla realtà, e dividendo per $n$ si torna indietro. Il risultato ha la stessa unità della lunghezza di partenza. Alla fine passa a un'unità adatta: una stanza in metri, una strada in chilometri.

::: example ex:scl-table (Un tavolo sulla pianta)
Sulla pianta di Mai, in scala $1 : 50$, il tavolo è lungo 2.4 cm. Quanto è lungo nella realtà? La sua scrivania è lunga 90 cm. Quanto è lunga sulla pianta?

Il tavolo vero è lungo $50 \times 2.4 = 120$ cm, cioè 1.2 m. Sulla pianta la scrivania è lunga $90 \div 50 = 1.8$ cm.
:::

::: example ex:scl-find-scale (Trova la scala)
Un muro è lungo 6 m. Su una pianta è lungo 12 cm. Qual è la scala della pianta?

6 m sono 600 cm. La scala è $12 : 600$. Dividi entrambi i termini per 12: $1 : 50$.
:::

::: pitfall pit:scl-mixed-units (Per la scala serve la stessa unità)
Un muro di 6 m è lungo 12 cm su una pianta. Leo scrive la scala come $12 : 6$, cioè $2 : 1$. Vorrebbe dire che la pianta è grande il doppio del muro. Leo ha usato i centimetri per una lunghezza e i metri per l'altra. Prima di tutto porta le due lunghezze in centimetri: $12 : 600$, cioè $1 : 50$.
:::

::: check chk:scl-scale
1. Una pianta ha la scala «1 cm per 5 m». Scrivila come rapporto $1 : n$.
2. Una pianta ha la scala $1 : 200$. Una stanza è lunga 3.5 cm sulla pianta. Quanto è lunga la stanza nella realtà, in metri?
3. Un giardino lungo 15 m è lungo 30 cm su un disegno. Qual è la scala del disegno?
:::
