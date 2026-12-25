---
title: L'area di un trapezio
source: content/S7-shapes-area-and-volume/07-cut-and-move/04-cutm-trapezoid.md
source_hash: "32557375"
translator: agent
reviewed_by: ""
---

Un trapezio ha una coppia di lati paralleli. In questo libro li chiamiamo le due basi del trapezio. La sua altezza è la distanza tra loro, misurata ad angolo retto. Il trucco del triangolo funziona anche per il trapezio: due copie formano un parallelogramma.

## Due trapezi formano un parallelogramma

Guarda la @fig:cutm-trap-double (a). Il trapezio ABCD ha lati paralleli di 7 cm e 3 cm, e la sua altezza è 4 cm. Ritagliane due copie di carta. Gira la copia di mezzo giro e appoggiala contro il lato obliquo BC, come in (b). I due trapezi formano un parallelogramma.

::: figure fig:cutm-trap-double {fig=s7-cutm-trap-double width=0.95}
(a) Un trapezio con lati paralleli di 7 cm e 3 cm e altezza 4 cm. (b) Una copia, girata di mezzo giro attorno a M, forma con il primo un parallelogramma.
:::

Lungo la base del parallelogramma ci sono il lato lungo del primo trapezio e il lato corto della copia: $7 + 3 = 10$ cm. Lungo il lato in alto ci sono il lato corto e il lato lungo: $3 + 7 = 10$ cm. L'altezza resta 4 cm. Quindi il parallelogramma è $10 \times 4 = 40\ \text{cm}^2$, e il trapezio è la metà: $40 \div 2 = 20\ \text{cm}^2$.

::: proposition prop:cutm-trapezoid (Area di un trapezio)
Un trapezio ha lati paralleli $a$ e $b$, e la sua altezza $h$ è la distanza tra loro. La sua area è la somma dei lati paralleli, per l'altezza, diviso 2:
$$\text{area} = (a + b) \times h \div 2.$$
:::

::: proof (Perché funziona)
Gira una copia del trapezio di mezzo giro attorno al punto medio di un lato obliquo, come nella @fig:cutm-trap-double. La copia combacia con quel lato. La base della nuova figura è $a + b$, e così anche il lato in alto. Il lato in alto e quello in basso sono paralleli e della stessa lunghezza, quindi è un parallelogramma con base $a + b$ e altezza $h$. Per la @prop:cutm-para, la sua area è $(a + b) \times h$. È formato da due trapezi con la stessa area, quindi ciascuno ha area $(a + b) \times h \div 2$.
:::

Un parallelogramma è anche un trapezio, con $a$ e $b$ della stessa lunghezza. Allora la regola dà $(a + a) \times h \div 2 = a \times h$, la regola del parallelogramma. Un triangolo è come un trapezio il cui lato in alto si è ridotto a un punto, quindi $b = 0$. Allora la regola dà $a \times h \div 2$, la regola del triangolo. Una sola regola le raccoglie tutte e tre.

## Altri due modi

Puoi verificare la regola con altri tagli. Nella @fig:cutm-trap-split (a), la diagonale DB divide il trapezio in due triangoli. Entrambi hanno altezza 4 cm, perché le loro basi stanno sui due lati paralleli. Quello in basso ha una base di 7 cm, quello in alto ha una base di 3 cm. L'area è $7 \times 4 \div 2 + 3 \times 4 \div 2 = 14 + 6 = 20\ \text{cm}^2$.

::: figure fig:cutm-trap-split {fig=s7-cutm-trap-split width=0.95}
(a) Una diagonale divide il trapezio in due triangoli. (b) Taglialo a metà in altezza, gira il pezzo in alto e mettilo a destra: i pezzi formano un parallelogramma lungo 10 cm e alto 2 cm.
:::

In (b), taglia il trapezio a metà in altezza, a 2 cm dalla base. Gira il pezzo in alto di mezzo giro attorno all'estremo destro del taglio. Combacia con il fianco destro del pezzo in basso. La nuova figura è un parallelogramma con base di $7 + 3 = 10$ cm e altezza di 2 cm, metà dell'altezza originale. La sua area è $10 \times 2 = 20\ \text{cm}^2$. Per questo modo basta un solo trapezio, e mostra la regola come $(a + b) \times (h \div 2)$.

::: example ex:cutm-bed-c (L'aiuola C)
L'aiuola C nella @fig:cutm-opening ha lati paralleli di 5 m e 3 m, e un'altezza di 3 m. La sua area è $(5 + 3) \times 3 \div 2 = 8 \times 3 \div 2 = 12\ \text{m}^2$. Quindi per le tre aiuole servono $12 + 6 + 12 = 30$ sacchi di concime.
:::

::: example ex:cutm-field (Un campo)
Un campo è un trapezio con lati paralleli di 120 m e 80 m. Sono distanti 50 m. La sua area è $(120 + 80) \times 50 \div 2 = 200 \times 50 \div 2 = 5000\ \text{m}^2$. È mezzo ettaro, perché $1\ \text{ha} = 10\,000\ \text{m}^2$ (Capitolo 6).
:::

::: pitfall pit:cutm-trap-sides (Usa i lati paralleli)
Nella regola, $a$ e $b$ sono i due lati paralleli, e $h$ è la distanza tra loro. Non usare i lati obliqui. Se il trapezio sta di traverso, gira la pagina in modo che i lati paralleli siano in orizzontale, e poi trova l'altezza.
:::

::: check chk:cutm-trapezoid
1. Un trapezio ha lati paralleli di 6 cm e 10 cm e un'altezza di 5 cm. Trova la sua area.
2. Controlla la tua risposta alla domanda 1: taglia il trapezio lungo una diagonale in due triangoli, e somma le loro aree.
3. Un trapezio ha area di $36\ \text{cm}^2$ e altezza di 4 cm. Un lato parallelo è 7 cm. Quanto è lungo l'altro?
:::
