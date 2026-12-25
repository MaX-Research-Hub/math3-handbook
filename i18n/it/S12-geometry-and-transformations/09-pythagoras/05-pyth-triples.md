---
title: Terne, radici e il percorso più breve
source: content/S12-geometry-and-transformations/09-pythagoras/05-pyth-triples.md
source_hash: "93f526ed"
translator: agent
reviewed_by: ""
---

Il triangolo con lati 3, 4 e 5 è raro: tutti e tre i lati sono numeri interi. La maggior parte dei triangoli rettangoli con cateti interi ha un'ipotenusa che non è un numero intero, come $\sqrt{13}$ per i cateti 2 e 3. Questa sezione trova altri triangoli del tipo raro. Poi usa il teorema per tracciare le lunghezze $\sqrt{n}$, e per dimostrare che la perpendicolare è il percorso più breve per arrivare a una retta.

## Terne pitagoriche

::: definition def:pyth-triple (Terna pitagorica)
Una **terna pitagorica** è una terna di tre numeri interi $a$, $b$, $c$, tutti maggiori di 0, con $a^2 + b^2 = c^2$.
:::

Per il @thm:pyth-converse, i numeri di una terna pitagorica sono i lati di un triangolo rettangolo con ipotenusa $c$. La terna 3, 4, 5 è la più piccola: $9 + 16 = 25$. La terna 5, 12, 13 è un'altra: $25 + 144 = 169$.

::: proposition prop:pyth-multiple (Multipli di una terna)
Se $a$, $b$, $c$ è una terna pitagorica e $k$ è un numero intero maggiore di 0, allora $ka$, $kb$, $kc$ è anch'essa una terna pitagorica.
:::

::: proof
$(ka)^2 + (kb)^2 = k^2 a^2 + k^2 b^2 = k^2 (a^2 + b^2) = k^2 c^2 = (kc)^2$.
:::

Quindi 3, 4, 5 dà 6, 8, 10 e 9, 12, 15 e 30, 40, 50. Questi triangoli hanno tutti la stessa forma. Ognuno è il triangolo 3, 4, 5 con tutti i lati moltiplicati per lo stesso numero.

## Una regola per i numeri dispari

Le terne 3, 4, 5 e 5, 12, 13 hanno qualcosa in comune: l'ipotenusa è di 1 più lunga del cateto maggiore. Possiamo trovare altre terne così?

Guarda la @fig:pyth-odd-triple. Un quadrato di $5 \times 5$ quadretti è un quadrato di $4 \times 4$ quadretti con una striscia di $4 + 4 + 1 = 9$ quadretti lungo due lati. La striscia ha 9 quadretti, e 9 è il quadrato $3^2$. Quindi $3^2 + 4^2 = 5^2$.

::: figure fig:pyth-odd-triple {fig=s12-pyth-odd-triple width=0.32}
Un quadrato di $5 \times 5$ quadretti. Il quadrato chiaro ha 16 quadretti, e la striscia scura attorno ha $4 + 4 + 1 = 9$ quadretti.
:::

 Allo stesso modo, un quadrato di lato $b + 1$ è un quadrato di lato $b$ più una striscia di $2b + 1$ quadretti:
$$
(b + 1)^2 = b^2 + 2b + 1 .
$$
Se la striscia $2b + 1$ è un quadrato perfetto $a^2$, allora $a^2 + b^2 = (b + 1)^2$ e abbiamo una terna. Il numero $2b + 1$ è dispari, quindi $a$ deve essere dispari.

::: proposition prop:pyth-odd (Terne da numeri dispari)
Sia $a$ un numero dispari, 3 o maggiore. Poniamo $b = \dfrac{a^2 - 1}{2}$ e $c = b + 1$. Allora $a$, $b$, $c$ è una terna pitagorica.
:::

::: proof
Il numero $a^2$ è dispari, quindi $a^2 - 1$ è pari, e $b$ è un numero intero. Inoltre $2b + 1 = a^2$. Quindi $c^2 = (b + 1)^2 = b^2 + 2b + 1 = b^2 + a^2$.
:::

La regola dà una nuova terna per ogni numero dispari:

| $a$ | $b = (a^2 - 1)/2$ | $c = b + 1$ | verifica |
| --- | --- | --- | --- |
| 3 | 4 | 5 | $9 + 16 = 25$ |
| 5 | 12 | 13 | $25 + 144 = 169$ |
| 7 | 24 | 25 | $49 + 576 = 625$ |
| 9 | 40 | 41 | $81 + 1600 = 1681$ |
| 11 | 60 | 61 | $121 + 3600 = 3721$ |

Quindi ci sono infinite terne pitagoriche, e infinite forme di triangoli rettangoli con lati interi. Non ogni terna deriva da questa regola. Nella terna 8, 15, 17, l'ipotenusa è di due più del cateto maggiore. L'@exr:pyth-even-rule trova una regola per le terne di questo tipo.

## Una spirale di radici

Il Capitolo 8 ha mostrato che $\sqrt{2}$ è la diagonale di un quadrato di lato 1 (@prop:irr-diagonal). Il teorema di Pitagora ci permette di tracciare ogni radice $\sqrt{n}$ come lunghezza nello stesso modo.

Partiamo da un triangolo rettangolo con cateti 1 e 1. La sua ipotenusa è $\sqrt{1 + 1} = \sqrt{2}$. Su questa ipotenusa, costruisci un nuovo triangolo rettangolo: l'ipotenusa $\sqrt{2}$ è un cateto, e un segmento di lunghezza 1 perpendicolare a essa è l'altro cateto. La nuova ipotenusa è
$$
\sqrt{(\sqrt{2})^2 + 1^2} = \sqrt{2 + 1} = \sqrt{3} .
$$
Ripeti più volte. Ogni passo aggiunge 1 al numero sotto la radice, quindi le ipotenuse sono $\sqrt{2}$, $\sqrt{3}$, $\sqrt{4} = 2$, $\sqrt{5}$, e così via. I triangoli ruotano attorno al primo vertice e formano una spirale, come nella @fig:pyth-spiral.

::: figure fig:pyth-spiral {fig=s12-pyth-spiral width=0.5}
Una spirale di triangoli rettangoli. Ogni lato esterno ha lunghezza 1, e le ipotenuse sono $\sqrt{2}$, $\sqrt{3}$, fino a $\sqrt{10}$.
:::

Per tracciare una sola radice, spesso è possibile un metodo più breve. Per $\sqrt{13}$, disegna un triangolo rettangolo con cateti 2 e 3, perché $4 + 9 = 13$. Per $\sqrt{8}$, usa i cateti 2 e 2.

## Il percorso più breve per arrivare a una retta

Sia $P$ un punto e $l$ una retta che non passa per $P$. Per la @prop:apl-one-perpendicular-through, esiste esattamente una retta per $P$ perpendicolare a $l$. Questa retta incontri $l$ nel punto $H$, come nella @fig:pyth-shortest. Il segmento $PH$ è la perpendicolare da $P$ a $l$.

::: figure fig:pyth-shortest {fig=s12-pyth-shortest width=0.5}
Un punto $P$, una retta $l$ e il piede $H$ della perpendicolare da $P$. Per ogni altro punto $Q$ su $l$, il triangolo $PHQ$ ha un angolo retto in $H$.
:::

::: proposition prop:pyth-shortest (La perpendicolare è la più breve)
Sia $H$ il piede della perpendicolare da $P$ alla retta $l$. Per ogni punto $Q$ su $l$ diverso da $H$, $PQ > PH$.
:::

::: proof
Il triangolo $PHQ$ ha un angolo retto in $H$, quindi $PQ$ è la sua ipotenusa. Per il @thm:pyth-theorem,
$$
PQ^2 = PH^2 + HQ^2 .
$$
Poiché $Q \ne H$, la lunghezza $HQ$ è maggiore di 0, quindi $PQ^2 > PH^2$. Entrambe le lunghezze sono positive, quindi $PQ > PH$ (@prop:sqr-root-order).
:::

Quindi la lunghezza $PH$ è la distanza minima da $P$ alla retta $l$. La chiamiamo la distanza del punto dalla retta. Chi è in un campo e vuole arrivare il prima possibile a una strada rettilinea cammina lungo la perpendicolare.

::: check chk:pyth-triples
1. 20, 21, 29 è una terna pitagorica?
2. Usa la regola dei numeri dispari con $a = 13$ per trovare una terna.
3. Quale triangolo rettangolo con cateti interi ha ipotenusa $\sqrt{10}$? Quanti triangoli della spirale fa risparmiare?
4. Un rubinetto dista 6 m da una staccionata rettilinea. Un tubo lungo 5 m può arrivare dal rubinetto alla staccionata?
:::
