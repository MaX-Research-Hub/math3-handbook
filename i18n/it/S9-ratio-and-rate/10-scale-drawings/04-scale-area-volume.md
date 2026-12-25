---
title: Scala, area e volume
source: content/S9-ratio-and-rate/10-scale-drawings/04-scale-area-volume.md
source_hash: "67efe88e"
translator: agent
reviewed_by: ""
---

La stanza di Mai è di 4 m per 3 m, e il suo disegno in scala $1 : 50$ è di 8 cm per 6 cm. L'area della stanza è 50 volte l'area del disegno? L'area del disegno è $8 \times 6 = 48$ cm². L'area della stanza è $400 \times 300 = 120{,}000$ cm². E $120{,}000 \div 48 = 2500$. Quindi l'area è $2500 = 50 \times 50$ volte più grande, non 50 volte.

## Area

La @fig:scl-area mostra il perché. Un quadrato di lato 1 cm viene ingrandito con il fattore di scala 2 e con il fattore di scala 3.

::: figure fig:scl-area {fig=s9-scl-area width=1}
Un quadrato di lato 1 ingrandito con i fattori di scala 2 e 3. Il quadrato di lato 2 contiene $2 \times 2 = 4$ copie del quadrato piccolo. Il quadrato di lato 3 ne contiene $3 \times 3 = 9$.
:::

::: proposition prop:scl-area (Area in scala)
Un rettangolo viene ingrandito o ridotto con il fattore di scala $k$. Allora l'area della copia è $k \times k$ volte l'area del rettangolo.
:::

::: proof
Sia il rettangolo di lunghezza $a$ e larghezza $b$, quindi la sua area è $a \times b$. La copia ha lunghezza $k \times a$ e larghezza $k \times b$. La sua area è $(k \times a) \times (k \times b)$. Per le proprietà della moltiplicazione, questo prodotto è $(k \times k) \times (a \times b)$.
:::

Lo stesso vale per qualsiasi figura, perché una figura si può riempire di quadratini, e l'area di ogni quadratino si moltiplica per $k \times k$. La dimostrazione completa è in un volume successivo.

::: example ex:scl-carpet (Un tappeto su un disegno)
Su un disegno in scala $1 : 50$, un tappeto occupa 12 cm². Qual è l'area del tappeto vero?

Il fattore di scala dal disegno alla stanza è 50. Quindi l'area è $50 \times 50 = 2500$ volte più grande: $2500 \times 12 = 30{,}000$ cm². 1 m² è $100 \times 100 = 10{,}000$ cm², quindi il tappeto occupa 3 m².
:::

## Volume

Il modellino di una scatola è ancora una scatola. La @fig:scl-volume mostra un cubo di lato 1 e un cubo di lato 2.

::: figure fig:scl-volume {fig=s9-scl-volume width=1}
Un cubo di lato 1 e il suo ingrandimento con il fattore di scala 2. Il cubo grande contiene $2 \times 2 \times 2 = 8$ copie del cubo piccolo: 2 strati di 4.
:::

::: proposition prop:scl-volume (Volume in scala)
Una scatola viene ingrandita o ridotta con il fattore di scala $k$. Allora il volume della copia è $k \times k \times k$ volte il volume della scatola.
:::

::: proof
Sia la scatola di lunghezza $a$, larghezza $b$ e altezza $c$, quindi il suo volume è $a \times b \times c$. La copia ha spigoli $k \times a$, $k \times b$ e $k \times c$. Il suo volume è $(k \times a) \times (k \times b) \times (k \times c) = (k \times k \times k) \times (a \times b \times c)$.
:::

::: example ex:scl-model-tank (Il modellino di un serbatoio)
Il modellino di un serbatoio d'acqua è in scala $1 : 10$ e contiene 2 L. Quanto contiene il serbatoio vero?

Il fattore di scala dal modello al serbatoio è 10. Quindi il volume è $10 \times 10 \times 10 = 1000$ volte più grande: $1000 \times 2 = 2000$ L.
:::

Quindi lunghezze, aree e volumi si moltiplicano per tre fattori diversi: $k$, $k \times k$ e $k \times k \times k$. Il modellino di una nave in scala $1 : 100$ ha lunghezze 100 volte più piccole, un ponte con un'area $10{,}000$ volte più piccola e una stiva che contiene $1{,}000{,}000$ di volte meno.

::: pitfall pit:scl-area-factor (L'area non si moltiplica per il fattore di scala)
Una foto di 10 cm per 15 cm viene ingrandita con il fattore di scala 2. Leo dice che per la nuova foto serve il doppio della carta. Ma raddoppiano tutti e due i lati, quindi la foto diventa di 20 cm per 30 cm, e la sua area è $600$ cm², 4 volte $150$ cm².
:::

::: check chk:scl-area
1. Un quadrato di lato 3 cm viene ingrandito con il fattore di scala 4. Trova l'area della copia. Quante volte è più grande?
2. Su un disegno in scala $1 : 100$ una stanza occupa 24 cm². Qual è l'area vera, in metri quadrati?
3. Un cubo di lato 5 cm viene ridotto con il fattore di scala $\tfrac{1}{5}$. Qual è il volume della copia, e quante copie riempiono il cubo originale?
:::
