---
title: Parti di cerchio, corone e altre figure
source: content/S7-shapes-area-and-volume/09-area-of-a-circle/04-disc-parts.md
source_hash: "5741360e"
translator: agent
reviewed_by: ""
---

Molte cose rotonde non sono cerchi intere. In questa sezione trovi le loro aree usando la regola del cerchio. Come nel Capitolo 6, aggiungi pezzi o togli pezzi.

## Semicerchi, quarti di cerchio e settori

Un [[semicircle|semicerchio]] è metà di un cerchio, quindi la sua area è metà dell'area del cerchio. Un quarto di cerchio ha un quarto dell'area. Guarda la @fig:disc-parts.

::: figure fig:disc-parts {fig=s7-disc-parts width=0.85}
(a) Un semicerchio di raggio 4 cm. (b) Un quarto di cerchio di raggio 6 cm. (c) Un settore con un angolo di $60^\circ$ e raggio 6 cm.
:::

::: example ex:disc-half-quarter (Metà e un quarto)
(a) Il cerchio intero di raggio 4 cm ha area $3.14 \times 16 = 50.24\ \text{cm}^2$. Il semicerchio ha $50.24 \div 2 = 25.12\ \text{cm}^2$. (b) Il cerchio intero di raggio 6 cm ha $3.14 \times 36 = 113.04\ \text{cm}^2$. Il quarto di cerchio ha $113.04 \div 4 = 28.26\ \text{cm}^2$.
:::

Un semicerchio è un settore con un angolo di $180^\circ$, e un quarto di cerchio è un settore con un angolo di $90^\circ$. Ogni settore è una frazione del cerchio intero, e il suo angolo ti dice quale.

::: proposition prop:disc-sector (L'area di un settore)
Un settore con un angolo di $a$ gradi al centro è $a \div 360$ della sua cerchio. La sua area è
$$\text{area} = \frac{a}{360} \times 3.14 \times r \times r.$$
:::

::: proof (Perché funziona)
Supponi che 360 diviso $a$ sia un numero naturale $n$, come per $a = 60$ e $n = 6$. Allora $n$ copie del settore riempiono tutto il giro intorno al centro, senza buchi e senza sovrapposizioni, perché la somma dei loro angoli è $360^\circ$, un giro completo (Capitolo 1). Le copie sono tutte uguali, quindi ciascuna ha $1 \div n$ dell'area del cerchio, e $1 \div n = a \div 360$. Per altri angoli, taglia il cerchio in settori di $1^\circ$. Ce ne sono 360, tutti uguali, e un settore di $a$ gradi è formato da $a$ di essi.
:::

::: example ex:disc-sixth (Un sesto di cerchio)
Il settore nella @fig:disc-parts (c) ha un angolo di $60^\circ$, e $60 \div 360 = \frac{1}{6}$. La sua area è $113.04 \div 6 = 18.84\ \text{cm}^2$.
:::

## Corone

Una corona circolare, o corona, è la parte tra due cerchi con lo stesso centro. Una rondella, un sentiero intorno a uno stagno rotondo e una ciambella hanno la forma di una corona. Per trovare l'area di una corona, togli il cerchio piccolo dal cerchio grande. Guarda la @fig:disc-ring.

::: figure fig:disc-ring {fig=s7-disc-ring width=0.8}
(a) Un cerchio con raggio 4 cm. (b) Un cerchio con raggio 2 cm, tolta dal centro. (c) La corona che resta.
:::

::: example ex:disc-ring (Una corona)
Il cerchio grande ha area $3.14 \times 4 \times 4 = 50.24\ \text{cm}^2$. Il cerchio piccolo ha $3.14 \times 2 \times 2 = 12.56\ \text{cm}^2$. La corona ha $50.24 - 12.56 = 37.68\ \text{cm}^2$.

C'è un modo più breve. In tutte e due le aree c'è il fattore 3.14, quindi prima togli i quadrati dei raggi: $16 - 4 = 12$, e $3.14 \times 12 = 37.68\ \text{cm}^2$.
:::

::: pitfall pit:disc-ring (Non togliere i raggi)
Kim prima toglie i raggi: $4 - 2 = 2$, e $3.14 \times 2 \times 2 = 12.56\ \text{cm}^2$. Questa è l'area del cerchio piccolo, non della corona. La corona è larga solo 2 cm, ma fa tutto il giro, quindi ha un'area molto più grande. Togli le aree, oppure togli i quadrati dei raggi, mai i raggi.
:::

## Figure formate da rettangoli e parti di cerchi

Una figura formata da figure più semplici è una [[composite-shape|figura composta]]. Nel Capitolo 6 hai trovato l'area di figure composte formate da rettangoli. Ora i pezzi possono essere anche semicerchi e quarti di cerchio. Guarda la @fig:disc-composite.

::: figure fig:disc-composite {fig=s7-disc-composite width=0.9}
(a) Un campo sportivo: un rettangolo lungo 100 m e largo 60 m, con un semicerchio a ogni estremità. (b) Una finestra: un rettangolo largo 60 cm e alto 80 cm, con un semicerchio in cima. (c) Un quadrato di 8 cm, senza un quarto di cerchio di raggio 8 cm.
:::

::: example ex:disc-field (Un campo sportivo)
Il campo nella @fig:disc-composite (a) è un rettangolo con un semicerchio a ogni estremità. Il diametro di ogni semicerchio è 60 m, quindi il suo raggio è 30 m. I due semicerchi formano un cerchio intero: $3.14 \times 30 \times 30 = 2826\ \text{m}^2$. Il rettangolo è $100 \times 60 = 6000\ \text{m}^2$. Il campo è $6000 + 2826 = 8826\ \text{m}^2$, un po' meno di 1 ettaro.
:::

::: example ex:disc-window (Una finestra)
La finestra nella @fig:disc-composite (b) è un rettangolo di $60 \times 80 = 4800\ \text{cm}^2$ con un semicerchio di raggio 30 cm in cima. Il semicerchio è $3.14 \times 30 \times 30 \div 2 = 1413\ \text{cm}^2$. Il vetro copre $4800 + 1413 = 6213\ \text{cm}^2$.
:::

::: example ex:disc-corner (Togli una parte)
La figura nella @fig:disc-composite (c) è un quadrato di 8 cm a cui è tolto un quarto di cerchio di raggio 8 cm. Il quadrato ha $64\ \text{cm}^2$. Il quarto di cerchio ha $3.14 \times 8 \times 8 \div 4 = 50.24\ \text{cm}^2$. Quello che resta è $64 - 50.24 = 13.76\ \text{cm}^2$.
:::

Prima di cominciare, fatti due domande. Quali pezzi formano la figura? Aggiungo ogni pezzo o lo tolgo?

::: check chk:disc-parts
1. Trova l'area di un semicerchio con diametro 20 cm.
2. Una corona sta tra due cerchi con raggi di 10 cm e 6 cm. Trova la sua area.
3. Un giardino è un rettangolo di 6 m per 4 m con un semicerchio su uno dei lati corti. Trova la sua area.
4. Un settore ha un angolo di $90^\circ$ e un raggio di 2 cm. Quale parte di un cerchio è? Trova la sua area.
:::
