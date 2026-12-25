---
title: Taglia il cerchio in settori
source: content/S7-shapes-area-and-volume/09-area-of-a-circle/02-disc-cut-and-move.md
source_hash: "49862bc4"
translator: agent
reviewed_by: ""
---

Contare i quadratini dà una stima, ma non una regola. Nel Capitolo 7 hai trovato delle regole tagliando una figura e spostando i pezzi. Ora fai lo stesso con un cerchio.

## Settori

Taglia una torta rotonda dal centro verso il bordo, tante volte, e ottieni delle fette. Un **settore** è una parte di cerchio compresa tra due segmenti che vanno dal centro al bordo. I suoi due lati diritti sono raggi del cerchio, e il terzo lato è un pezzo del bordo.

Nella @fig:disc-sectors (a), un cerchio è tagliato in 8 settori uguali. Uno è colorato. Ogni settore ha al centro un angolo di $360^\circ \div 8 = 45^\circ$. In (b) il cerchio è tagliato in 16 settori, ognuno con un angolo di $22.5^\circ$.

::: figure fig:disc-sectors {fig=s7-disc-sectors width=0.75}
(a) Un cerchio tagliato in 8 settori, con un settore colorato. (b) Lo stesso cerchio tagliato in 16 settori. La metà in alto è scura e la metà in basso è chiara.
:::

## Metti i settori uno accanto all'altro

Ora ritaglia gli 8 settori e mettili in fila. Metti un settore chiaro con la punta in alto e il lato curvo in basso. Accanto metti un settore scuro con la punta in basso e il lato curvo in alto. Continua così, uno chiaro e uno scuro. I lati diritti dei settori vicini combaciano, perché tutti i lati diritti sono raggi, e tutti i raggi di un cerchio hanno la stessa lunghezza. Guarda la prima fila nella @fig:disc-rearrange.

::: figure fig:disc-rearrange {fig=s7-disc-rearrange width=0.75}
I settori di un cerchio messi in fila, con le punte una in alto e una in basso. Fila in alto: 8 settori. Fila al centro: 16 settori. Fila in basso: 32 settori.
:::

La nuova figura ha la stessa area del cerchio, perché abbiamo solo tagliato e spostato i pezzi. Con 8 settori, i bordi sopra e sotto sono ondulati. Più settori tagli, più la figura si avvicina a un parallelogramma.

::: example ex:disc-paper (Fallo con la carta)
Disegna un cerchio di raggio 6 cm su carta spessa. Con un goniometro (Capitolo 2) disegna 8 rette che passano per il centro, a $22.5^\circ$ l'una dall'altra. Tagliano il cerchio in 16 settori. Colora la metà in alto, ritaglia i settori e incollali in fila su un foglio, con le punte una in alto e una in basso. Misura la fila. La sua base è un po' meno di 19 cm e la sua altezza è quasi 6 cm.
:::

## I lati della nuova figura

Quanto è lunga la base della nuova figura? Guarda il bordo in basso di una fila nella @fig:disc-rearrange. È fatto dei lati curvi dei settori chiari. Questi vengono dalla metà in basso del cerchio. Quindi la base è metà della circonferenza. Il bordo in alto è fatto dei lati curvi dei settori scuri, la metà in alto del cerchio, quindi è l'altra metà della circonferenza.

Quanto è alta la figura? Ogni settore va dalla punta al lato curvo, quindi l'altezza è quasi il raggio $r$. Con più settori i lati curvi diventano più piatti, e l'altezza si avvicina a $r$. La @fig:disc-limit mostra che cosa diventa la figura con sempre più settori: un rettangolo, che ha per altezza il raggio e per lunghezza metà della circonferenza.

::: figure fig:disc-limit {fig=s7-disc-limit width=0.85}
(a) Un cerchio di raggio $r$. La metà in alto del suo bordo è scura e la metà in basso è grigia. (b) Con sempre più settori la figura diventa un rettangolo di altezza $r$. Il lato in alto è la metà scura del bordo e il lato in basso è la metà grigia.
:::

Nel Capitolo 8 hai imparato che la circonferenza è $2 \times \pi \times r$. La metà è $\pi \times r$. Quindi il rettangolo è lungo $\pi \times r$ e alto $r$, e la sua area è $\pi \times r \times r$. Se usi 3.14 per $\pi$, è circa $3.14 \times r \times r$.

::: proposition prop:disc-area (L'area di un cerchio)
L'area di un cerchio di raggio $r$ è
$$\text{area} = \pi \times r \times r.$$
Se usi 3.14 per $\pi$, l'area è circa $3.14 \times r \times r$.
:::

::: proof (Perché funziona)
Taglia il cerchio in molti settori uguali e mettili in fila, con le punte una in alto e una in basso. I pezzi mantengono la loro area, quindi la nuova figura ha l'area del cerchio. La sua base è metà della circonferenza, cioè $\pi \times r$, e la sua altezza è quasi $r$. Più settori tagliamo, più la figura si avvicina a un parallelogramma con questa base e questa altezza. Quindi l'area del cerchio è vicina quanto vogliamo a base per altezza, $\pi \times r \times r$ (Capitolo 7). Non può essere né più grande né più piccola di così, quindi è proprio uguale.
:::

La regola dice che un cerchio copre circa 3.14 quadrati del raggio, come nella @fig:disc-radius-squares (b).

::: example ex:disc-check-count (Controlla il conteggio)
Il cerchio nella @fig:disc-grid ha un raggio di 5 cm. Per la regola, la sua area è $3.14 \times 5 \times 5 = 3.14 \times 25 = 78.5\ \text{cm}^2$. Contando i quadratini abbiamo trovato circa 80. La regola va d'accordo con il conteggio, ed è più precisa. Va d'accordo anche con la @prop:disc-trap, perché 78.5 è compreso tra 50 e 100.
:::

::: note {for=history}
Lo scienziato greco Archimede dimostrò una regola come questa circa 2200 anni fa. Mostrò che un cerchio ha la stessa area di un triangolo rettangolo in cui un lato dell'angolo retto è lungo quanto il raggio e l'altro quanto la circonferenza [@heath1897]. Quel triangolo ha area $r \times \text{circonferenza} \div 2$, che è l'area del nostro rettangolo.
:::

::: check chk:disc-cut
1. Un cerchio è tagliato in 12 settori uguali. Quanto misura al centro l'angolo di ogni settore?
2. Un cerchio ha un raggio di 10 cm e la sua circonferenza è 62.8 cm. I settori sono messi in fila. Circa quanto è lunga e quanto è alta la nuova figura? Qual è la sua area?
3. Perché i lati diritti di due settori vicini combaciano?
:::
