---
title: Usare la regola
source: content/S7-shapes-area-and-volume/09-area-of-a-circle/03-disc-formula.md
source_hash: "fd6b6cdf"
translator: agent
reviewed_by: ""
---

In questa sezione usi la regola con un raggio, con un diametro e con numeri decimali, e incontri gli errori più comuni.

## Quattro passaggi

Per trovare l'area di un cerchio, segui questi quattro passaggi:

1. Trova il raggio. Se conosci il diametro, dividilo a metà.
2. Moltiplica il raggio per sé stesso: $r \times r$.
3. Moltiplica il risultato per 3.14.
4. Scrivi l'unità di misura. Se il raggio è in centimetri, l'area è in centimetri quadrati.

::: example ex:disc-ten (Un raggio di 10 cm)
Il raggio è 10 cm. Allora $r \times r = 10 \times 10 = 100$, e $3.14 \times 100 = 314$. L'area è $314\ \text{cm}^2$. È un numero utile da ricordare: un cerchio di raggio 10 cm copre poco più di 3 quadrati di 10 cm per 10 cm.
:::

::: example ex:disc-play-circle (Il cerchio dei giochi)
Torniamo al cortile. Il raggio del cerchio dei giochi è 3 m. Allora $r \times r = 3 \times 3 = 9$, e $3.14 \times 9 = 28.26$. L'area è $28.26\ \text{m}^2$. Una latta copre $5\ \text{m}^2$, e $28.26 \div 5 = 5.652$. Cinque latte non bastano, quindi alla classe ne servono 6.
:::

Per moltiplicare per 3.14 puoi scomporre: $3.14 \times 9 = 3 \times 9 + 0.14 \times 9 = 27 + 1.26 = 28.26$. Oppure puoi moltiplicare $314 \times 9 = 2826$ e poi rimettere la virgola, due posti da destra (S6).

## Da un diametro

Molte cose si misurano da una parte all'altra: un piatto, un tubo, una pizza, una moneta. Allora conosci il diametro, non il raggio. Prima dividi il diametro a metà.

::: example ex:disc-plate (Un piatto)
Un piatto ha diametro 24 cm. Il suo raggio è $24 \div 2 = 12$ cm. Allora $12 \times 12 = 144$ e $3.14 \times 144 = 452.16$. Il piatto ha un'area di circa $452\ \text{cm}^2$.
:::

::: pitfall pit:disc-diameter (Prima dividi il diametro a metà)
Ben usa il diametro del piatto nella regola: $3.14 \times 24 \times 24 = 1808.64\ \text{cm}^2$. È 4 volte troppo grande. La regola vuole il raggio. Quando un problema ti dà il diametro, prima di cominciare scrivi «$r = \ldots$».
:::

::: pitfall pit:disc-times-two (r per r non è r per 2)
Lan trova l'area di un cerchio con raggio 3 cm come $3.14 \times 3 \times 2 = 18.84\ \text{cm}^2$. Ma $r \times 2$ è il diametro, che è una lunghezza. La regola vuole $r \times r$, l'area del quadrato del raggio. Guarda la @fig:disc-pitfall. Il quadrato del raggio ha $3 \times 3 = 9$ quadratini di $1\ \text{cm}^2$, non 6. L'area è $3.14 \times 9 = 28.26\ \text{cm}^2$.
:::

::: figure fig:disc-pitfall {fig=s7-disc-pitfall width=0.6}
(a) Un cerchio di raggio 3 cm con il quadrato del raggio, diviso in 9 quadratini di 1 centimetro quadrato. (b) Lo stesso cerchio con il diametro, $3 \times 2 = 6$ cm.
:::

Un controllo veloce scopre tutti e due gli errori. Per la @prop:disc-trap l'area deve essere compresa tra $2 \times r \times r$ e $4 \times r \times r$. Per un raggio di 3 cm, è tra 18 e 36. La risposta di Lan, 18.84, è troppo vicina a 18, quindi ricontrolla. La risposta di Ben, 1808.64 per il piatto, è ben oltre $4 \times 12 \times 12 = 576$.

## Numeri decimali e altre unità

La regola funziona con qualsiasi raggio, anche decimale.

::: example ex:disc-decimal (Un tappeto rotondo)
Un tappeto rotondo ha raggio 1.5 m. Allora $1.5 \times 1.5 = 2.25$, e $3.14 \times 2.25 = 7.065$. Il tappeto copre circa $7.07\ \text{m}^2$, arrotondato a due cifre decimali.
:::

Tieni tutte le lunghezze nella stessa unità. Se un raggio è 50 cm e vuoi l'area in metri quadrati, scrivi prima il raggio come 0.5 m: $3.14 \times 0.5 \times 0.5 = 0.785\ \text{m}^2$. In centimetri quadrati è $3.14 \times 50 \times 50 = 7850\ \text{cm}^2$. Tutte e due le risposte sono giuste, perché $1\ \text{m}^2 = 10\,000\ \text{cm}^2$ (Capitolo 6).

## Una pizza grande o due piccole?

Una pizzeria vende pizze rotonde in due misure. Una pizza grande è larga 30 cm, una piccola è larga 20 cm. Due pizze piccole costano quanto una grande. Quale ti dà più pizza? Guarda la @fig:disc-pizzas.

::: figure fig:disc-pizzas {fig=s7-disc-pizzas width=0.7}
(a) Una pizza con diametro 30 cm. (b) Due pizze con diametro 20 cm. Tutte e tre sono disegnate in scala.
:::

::: example ex:disc-pizza (Confronta le pizze)
La pizza grande ha raggio 15 cm. La sua area è $3.14 \times 15 \times 15 = 3.14 \times 225 = 706.5\ \text{cm}^2$. Una pizza piccola ha raggio 10 cm, quindi la sua area è $314\ \text{cm}^2$, e due insieme fanno $628\ \text{cm}^2$. La pizza grande ne dà $78.5\ \text{cm}^2$ in più. Due pizze piccole hanno più bordo, ma meno pizza.
:::

Molti pensano che due pizze da 20 cm siano di più, perché $20 + 20 = 40$ è più di 30. Ma le aree non si sommano come le lunghezze. La Sezione 5 mostra perché.

## Dall'area al raggio

A volte conosci l'area e vuoi il raggio. Allora fai i passaggi a ritroso. Dividi l'area per 3.14 per ottenere $r \times r$. Poi trova il numero che, moltiplicato per sé stesso, dà $r \times r$.

::: example ex:disc-back (Uno stagno)
Uno stagno rotondo ha un'area di $78.5\ \text{m}^2$. Allora $r \times r = 78.5 \div 3.14 = 25$. Il numero che per sé stesso fa 25 è 5, perché $5 \times 5 = 25$. Quindi il raggio è 5 m e il diametro è 10 m.
:::

::: check chk:disc-formula
1. Trova l'area di un cerchio con raggio 4 cm.
2. Trova l'area di una moneta con diametro 2 cm.
3. Un cerchio ha raggio 0.1 m. Trova la sua area in metri quadrati e in centimetri quadrati.
4. Un coperchio rotondo ha un'area di $1256\ \text{cm}^2$. Trova il suo raggio.
:::
