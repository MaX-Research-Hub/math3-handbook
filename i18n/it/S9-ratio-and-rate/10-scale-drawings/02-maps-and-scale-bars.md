---
title: Mappe e scale grafiche
source: content/S9-ratio-and-rate/10-scale-drawings/02-maps-and-scale-bars.md
source_hash: "edc9fb43"
translator: agent
reviewed_by: ""
---

Una mappa è un disegno in scala di un territorio. La scala di una mappa è piccola: la mappa di una città può essere in scala $1 : 10{,}000$, una mappa per escursionisti $1 : 25{,}000$ e una mappa stradale $1 : 250{,}000$. Più grande è il numero $n$, più territorio entra in un solo foglio, e meno dettagli può mostrare la mappa.

## Distanze su una mappa

La @fig:scl-map mostra una parte di una mappa per escursionisti in scala $1 : 25{,}000$. Sulla mappa il sentiero dal villaggio al lago è lungo 6.4 cm.

::: figure fig:scl-map {fig=s9-scl-map width=1}
Una parte di una mappa in scala $1 : 25{,}000$, con un villaggio, un lago e un sentiero rettilineo che li unisce. Il sentiero è lungo 6.4 cm sulla mappa. In basso una scala grafica indica 0, 250 m, 500 m, 1 km e 1.5 km.
:::

Per la @prop:scl-lengths, il sentiero vero è lungo $25{,}000 \times 6.4 = 160{,}000$ cm. Cambia unità: $160{,}000$ cm sono 1600 m, cioè 1.6 km. Si fa prima ragionando su 1 cm della mappa. 1 cm vale $25{,}000$ cm, cioè 250 m. Quindi 6.4 cm valgono $6.4 \times 250 = 1600$ m.

::: example ex:scl-road-map (Una mappa stradale)
Su una mappa stradale in scala $1 : 250{,}000$, due città distano 9 cm. Quanto distano nella realtà?

1 cm sulla mappa corrisponde a $250{,}000$ cm, cioè 2500 m, oppure 2.5 km. Quindi 9 cm corrispondono a $9 \times 2.5 = 22.5$ km. Questa è la distanza in linea d'aria. Una strada piena di curve è più lunga.
:::

::: example ex:scl-back-to-map (Dal terreno alla mappa)
Un lago è lungo 1.2 km. Quanto è lungo sulla mappa in scala $1 : 20{,}000$?

1.2 km sono $120{,}000$ cm. Sulla mappa è $120{,}000 \div 20{,}000 = 6$ cm.
:::

## La scala grafica

Quasi tutte le mappe mostrano la scala anche con una linea graduata.

::: definition def:scl-bar (Scala grafica) {lean="none: the name of a picture; the propositions of this chapter state the facts"}
Una **scala grafica** è una linea su una mappa o su una pianta, su cui sono segnate le lunghezze reali che le sue parti rappresentano.
:::

Una scala grafica è una doppia retta dei numeri disegnata sulla mappa. Le tacche indicano le lunghezze reali, e le parti della linea sono le lunghezze sulla mappa. Per usarla, riporta una lunghezza della mappa su una striscia di carta, e appoggiala lungo la scala grafica. La @fig:scl-bar mostra come si fa.

::: figure fig:scl-bar {fig=s9-scl-bar width=1}
Una scala grafica per la scala $1 : 25{,}000$. Ogni 2 cm della scala vale 500 m. Una striscia di carta con la lunghezza del sentiero, 6.4 cm, supera la tacca di 1.5 km e arriva a 1.6 km.
:::

::: proposition prop:scl-bar-copy (La scala grafica resta giusta nelle copie)
Una mappa con una scala grafica viene copiata più grande o più piccola, con tutte le lunghezze moltiplicate per lo stesso numero. Allora la scala grafica della copia dà ancora le lunghezze reali giuste, mentre la scala scritta $1 : n$ no.
:::

::: proof
Supponiamo che la copia moltiplichi tutte le lunghezze per $c$, con $c$ maggiore di 0. Un sentiero lungo $d$ sulla mappa ha lunghezza $c \times d$ sulla copia. Anche la scala grafica è disegnata sulla mappa, quindi una sua parte lunga $b$ diventa lunga $c \times b$. Il rapporto tra il sentiero e la parte della scala è $c \times d : c \times b$, che per la @prop:eqr-same-mix è equivalente a $d : b$. Quindi il sentiero copre le stesse tacche della scala come prima, e la scala dà la stessa lunghezza reale. Ma il sentiero sulla copia è lungo $c \times d$, e $n \times (c \times d)$ non è $n \times d$ quando $c$ non è 1. Quindi la scala scritta dà una lunghezza sbagliata.
:::

La @fig:scl-copy mostra una mappa e la sua copia a dimensioni doppie.

::: figure fig:scl-copy {fig=s9-scl-copy width=1}
Una mappa e una sua copia a dimensioni doppie. Sulla copia il sentiero è lungo il doppio, 6 cm invece di 3 cm, ma anche la scala grafica è lunga il doppio. In tutti e due i casi il sentiero arriva alla stessa tacca, 750 m.
:::

::: pitfall pit:scl-old-scale (La scala di una mappa copiata)
Leo copia una mappa in scala $1 : 25{,}000$ a dimensioni doppie. Sulla copia misura un sentiero di 4 cm e dice che è lungo $4 \times 250 = 1000$ m. Ma sulla copia 1 cm vale solo 125 m, e la scala della copia è $1 : 12{,}500$. Il sentiero è lungo 500 m. La scala grafica gli avrebbe dato la risposta giusta.
:::

::: check chk:scl-map
1. Una mappa ha la scala $1 : 50{,}000$. Quanti metri sul terreno corrispondono a 1 cm sulla mappa? A quale distanza corrispondono 7 cm sulla mappa?
2. Due colline distano 3 km. Quanto distano su una mappa in scala $1 : 25{,}000$?
3. In una scala grafica 4 cm indicano 1 km. Scrivi la scala come rapporto $1 : n$.
:::
