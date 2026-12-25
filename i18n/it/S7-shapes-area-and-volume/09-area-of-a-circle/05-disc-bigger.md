---
title: Cerchi più grandi
source: content/S7-shapes-area-and-volume/09-area-of-a-circle/05-disc-bigger.md
source_hash: "3d5d2571"
translator: agent
reviewed_by: ""
---

Una pizza da 30 cm ha più area di due pizze da 20 cm. In questa sezione vedi perché, e scopri che cosa succede all'area quando il raggio diventa 2 o 3 volte più lungo.

## Raggio doppio

Guarda la @fig:disc-double. Mostra cerchi con raggi di 1 cm, 2 cm e 3 cm su quadretti di 1 cm. Ogni cerchio ha un quadrato intorno.

::: figure fig:disc-double {fig=s7-disc-double width=0.75}
Cerchi con raggi di 1 cm, 2 cm e 3 cm su quadretti di 1 cm. I quadrati intorno contengono 4, 16 e 36 quadratini.
:::

Quando il raggio raddoppia da 1 cm a 2 cm, il quadrato intorno al cerchio passa da 4 quadratini a 16, perché è lungo il doppio e largo il doppio. Il cerchio cresce nello stesso modo: la sua area passa da $3.14\ \text{cm}^2$ a $3.14 \times 2 \times 2 = 12.56\ \text{cm}^2$, cioè 4 volte tanto. Quando il raggio è 3 volte più lungo, l'area è $3.14 \times 3 \times 3 = 28.26\ \text{cm}^2$, cioè 9 volte tanto.

::: proposition prop:disc-scale (Raggio più grande, area più grande)
Se il raggio di un cerchio viene moltiplicato per un numero $k$, l'area viene moltiplicata per $k \times k$. Un raggio doppio dà un'area 4 volte più grande, e un raggio triplo un'area 9 volte più grande.
:::

::: proof (Perché funziona)
Il cerchio con raggio $r$ ha area $3.14 \times r \times r$. Il cerchio con raggio $k \times r$ ha area $3.14 \times (k \times r) \times (k \times r)$. Possiamo moltiplicare i fattori in qualsiasi ordine, quindi è $k \times k \times (3.14 \times r \times r)$, cioè $k \times k$ volte l'area del primo cerchio.
:::

Ora si capisce la storia delle pizze. La pizza grande ha raggio 15 cm, che è 1.5 volte il raggio di una piccola. Quindi la sua area è $1.5 \times 1.5 = 2.25$ volte tanto, cioè più di 2 pizze piccole.

## Circonferenza e area

La circonferenza di un cerchio è $2 \times 3.14 \times r$ (Capitolo 8), e la sua area è $3.14 \times r \times r$. Tutte e due crescono quando il raggio cresce, ma non nello stesso modo. La tabella mostra alcuni cerchi.

| raggio | circonferenza | area |
|---|---|---|
| 1 cm | 6.28 cm | 3.14 cm$^2$ |
| 2 cm | 12.56 cm | 12.56 cm$^2$ |
| 3 cm | 18.84 cm | 28.26 cm$^2$ |
| 4 cm | 25.12 cm | 50.24 cm$^2$ |
| 10 cm | 62.8 cm | 314 cm$^2$ |

Quando il raggio raddoppia da 2 cm a 4 cm, la circonferenza raddoppia, da 12.56 cm a 25.12 cm. L'area diventa 4 volte tanto, da $12.56\ \text{cm}^2$ a $50.24\ \text{cm}^2$. Una circonferenza è una lunghezza, quindi cresce come il raggio. Un'area cresce come il quadrato del raggio.

::: pitfall pit:disc-units (Una lunghezza e un'area non sono la stessa cosa)
Per un raggio di 2 cm, la tabella mostra 12.56 due volte. Questo non vuol dire che la circonferenza e l'area sono uguali. Una è 12.56 cm, una lunghezza, e l'altra è $12.56\ \text{cm}^2$, un'area. Se misuri in millimetri, i due numeri non sono più uguali.
:::

## L'area più grande con una recinzione

Ben ha 62.8 m di rete per fare un recinto alle sue capre. Quale forma dà più erba alle capre? Guarda la @fig:disc-same-fence.

::: figure fig:disc-same-fence {fig=s7-disc-same-fence width=0.85}
Tre recinti, ognuno con 62.8 m di rete, disegnati nella stessa scala. (a) Un rettangolo di 21.4 m per 10 m. (b) Un quadrato con lati di 15.7 m. (c) Un cerchio con raggio di 10 m.
:::

::: example ex:disc-fence (Tre recinti)
(a) Un rettangolo di 21.4 m per 10 m ha bisogno di una rete di $2 \times (21.4 + 10) = 62.8$ m. La sua area è $214\ \text{m}^2$. (b) Un quadrato con lati di $62.8 \div 4 = 15.7$ m ha un'area di $15.7 \times 15.7 = 246.49\ \text{m}^2$. (c) Un cerchio con circonferenza di 62.8 m ha raggio 10 m, perché $2 \times 3.14 \times 10 = 62.8$. La sua area è $314\ \text{m}^2$, la più grande delle tre.
:::

Nel Capitolo 6 hai visto che il quadrato ha l'area più grande tra tutti i rettangoli con lo stesso perimetro. Il cerchio fa ancora meglio: tra tutte le forme con lo stesso contorno, è quella con l'area più grande. Per dimostrarlo serve più matematica di quella di questo libro. Puoi provarlo con uno spago annodato ad anello su carta quadrettata: più la forma è tonda, più quadratini copre.

::: check chk:disc-bigger
1. Un cerchio ha area $20\ \text{cm}^2$. Qual è l'area di un cerchio con raggio 3 volte più grande?
2. Un tappeto rotondo ha raggio 1 m. Un secondo tappeto ha raggio 2 m. Quante volte tanta stoffa serve per il secondo tappeto?
3. Un cerchio ha circonferenza 31.4 cm. Trova il suo raggio e la sua area. Un quadrato ha lo stesso perimetro. Trova la sua area.
:::
