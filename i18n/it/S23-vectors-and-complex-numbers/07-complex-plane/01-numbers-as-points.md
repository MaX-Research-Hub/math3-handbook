---
title: I numeri come punti
source: content/S23-vectors-and-complex-numbers/07-complex-plane/01-numbers-as-points.md
source_hash: "1f20cd0b"
translator: agent
reviewed_by: ""
---

Un numero complesso $a + bi$ è determinato dalla coppia $(a, b)$ della sua parte reale e della sua parte immaginaria (@rem:cx-pairs). Anche un punto del piano è determinato da una coppia di numeri reali, le sue coordinate. Possiamo quindi rappresentare ogni numero complesso come un punto.

::: definition def:plane-complex-plane (Piano complesso)
Il **piano complesso** è un piano con un sistema di coordinate, in cui il numero complesso $a + bi$ è il punto $(a, b)$. L'asse $x$ è l'**asse reale** e l'asse $y$ è l'**asse immaginario**.
:::

::: lean def:plane-complex-plane
:::

I punti dell'asse reale sono i numeri $a + 0i = a$, quindi l'asse reale è la retta dei numeri dei volumi precedenti. I punti dell'asse immaginario sono i numeri puramente immaginari $0 + bi = bi$. Il numero $0$ è l'origine, $1$ è il punto $(1, 0)$ e $i$ è il punto $(0, 1)$ (@fig:plane-points). Ogni numero complesso corrisponde a un punto e ogni punto corrisponde a un numero complesso. Per questo spesso diciamo «il punto $z$» per il punto del numero complesso $z$.

::: figure fig:plane-points {fig=s23-plane-points width=0.62}
Il piano complesso. Il numero $3 + 2i$ è il punto $(3, 2)$: 3 passi lungo l'asse reale e 2 verso l'alto. Il numero reale $-1$ sta sull'asse reale e il numero puramente immaginario $3i$ sta sull'asse immaginario.
:::

Le quattro potenze $1$, $i$, $-1$ e $-i$ della @fig:cx-powers sono i quattro punti in cui gli assi incontrano la circonferenza di centro 0 e raggio 1. Ogni moltiplicazione per $i$ sposta ciascun punto di un quarto di giro lungo questa circonferenza. La Sezione 4 mostra che questo vale per ogni punto.

## Le somme sono somme di vettori

Ogni numero complesso $z = a + bi$ determina anche il vettore $(a, b)$. La sua freccia da $0$ arriva al punto $z$, quindi questo vettore è il [[position-vector|vettore posizione]] del punto $z$. Confrontiamo ora la somma di numeri complessi con la somma di vettori:
$$ (a + bi) + (c + di) = (a + c) + (b + d)i, \qquad (a, b) + (c, d) = (a + c, b + d). $$
Le parti della prima somma sono le [[component|componenti]] della seconda. Quindi per sommare numeri complessi sommiamo le loro frecce. Per la [[parallelogram-rule|regola del parallelogramma]], il punto $z + w$ è il quarto vertice del parallelogramma di vertici $0$, $z$ e $w$ (@fig:plane-sum). Allo stesso modo, per un numero reale $t$ il numero $tz = ta + tbi$ è il multiplo scalare $t(a, b)$ del vettore, e $-z$ è il [[opposite-vector|vettore opposto]].

La regola «punta meno coda» del Capitolo 2 (@thm:coord-arrow) ora si scrive: la freccia dal punto $z$ al punto $w$ è il vettore di $w - z$. Quindi $z + (w - z) = w$, come dice la regola del triangolo.

::: figure fig:plane-sum {fig=s23-plane-sum width=0.85}
(a) La somma di $z = 3 + i$ e $w = 1 + 2i$ è $z + w = 4 + 3i$, il quarto vertice del parallelogramma. (b) La freccia da $z$ a $w$ è il vettore di $w - z = -2 + i$. Disegnata da 0, termina nel punto $w - z$.
:::

::: example ex:plane-parallelogram
I punti $A = 1 + i$, $B = 4 + 2i$ e $C = 5 + 5i$ sono tre vertici di un parallelogramma $ABCD$. Trova $D$.

Nel parallelogramma $ABCD$ le frecce da $A$ a $B$ e da $D$ a $C$ sono uguali. Quindi $B - A = C - D$ e
$$ D = A + C - B = (1 + i) + (5 + 5i) - (4 + 2i) = 2 + 4i. $$
Verifica: le diagonali di un parallelogramma si tagliano a metà, e infatti $\frac{A + C}{2} = 3 + 3i = \frac{B + D}{2}$.
:::

Il punto medio del segmento da $z$ a $w$ è $\frac{z + w}{2}$, come per i vettori posizione nel Capitolo 2.

::: pitfall pit:plane-product (Un prodotto non si calcola parte per parte)
Le somme di numeri complessi sono somme di vettori. Ma il prodotto di $a + bi$ e $c + di$ non è il punto $(ac, bd)$. Per esempio $(1 + i)(1 + i) = 2i$, non $1 + i$. Il prodotto di due numeri complessi è nuovo: i vettori dei Capitoli da 1 a 3 non hanno un prodotto che sia di nuovo un vettore del piano. La Sezione 4 e il Capitolo 8 mostrano che cosa fa la moltiplicazione ai punti.
:::

::: check chk:plane-points
1. Disegna i punti $2 - 3i$, $-4$, $3i$ e $-1 + i$. Quali stanno su un asse?
2. Sia $z = 2 + i$ e $w = -1 + 3i$. Calcola $z + w$, $w - z$ e $3z$, e disegnali come frecce da 0.
3. I punti $0$, $1 + 2i$ e $3 + i$ sono tre vertici di un parallelogramma, e $0$ è opposto al quarto vertice. Trova il quarto vertice.
:::
