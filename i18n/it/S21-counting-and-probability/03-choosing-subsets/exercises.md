---
title: Esercizi
source: content/S21-counting-and-probability/03-choosing-subsets/exercises.md
source_hash: "46064e8f"
translator: agent
reviewed_by: ""
---

::: exercise exr:cmb-compute {level=1}
Calcola $\binom{7}{3}$, $\binom{9}{0}$, $\binom{11}{9}$ e $\binom{20}{1}$.
:::

::: exercise exr:cmb-books {level=1}
Applica il criterio della @sec:cmb-order, poi conta. (a) In quanti modi puoi scegliere 3 libri su 9 da leggere in vacanza? (b) In quanti modi puoi disporre in fila su un ripiano 3 libri su 9?
:::

::: exercise exr:cmb-choir {level=1}
Un coro di 12 cantori ne manda 5 a un festival. In quanti modi può sceglierli?
:::

::: exercise exr:cmb-handshakes {level=1}
A una festa di 20 persone, ogni persona stringe la mano a ogni altra persona una volta. Quante strette di mano ci sono?
:::

::: exercise exr:cmb-bits {level=1}
Quante stringhe di 8 cifre 0 o 1 hanno esattamente tre cifre uguali a 1?
:::

::: exercise exr:cmb-toppings {level=1}
Una pizzeria ha 8 ingredienti. Quante pizze hanno esattamente 3 ingredienti diversi? Quante ne hanno al massimo 3?
:::

::: exercise exr:cmb-committee {level=2}
Un club ha 8 donne e 6 uomini. Quanti comitati di 5 membri hanno 3 donne e 2 uomini? Quanti hanno almeno 4 donne?
:::

::: exercise exr:cmb-two-pairs {level=2}
Una mano di 5 carte ha «due coppie» quando contiene due carte di un valore, due carte di un secondo valore e una carta di un terzo valore. Quante mani hanno due coppie?
:::

::: exercise exr:cmb-points {level=2}
Dodici punti sono posti su un piano, e non ce ne sono tre allineati. Quante rette passano per due dei punti? Quanti triangoli hanno i vertici tra questi punti?
:::

::: exercise exr:cmb-diagonals {level=2}
Dimostra che un poligono con $n$ lati ha $\frac{n (n - 3)}{2}$ diagonali. Quale poligono ha 35 diagonali?
:::

::: exercise exr:cmb-pairs {level=2}
In quanti modi 6 persone possono formare 3 coppie? Le coppie non hanno nomi né numeri.
:::

::: exercise exr:cmb-sweets {level=2}
In quanti modi 12 dolci identici possono essere distribuiti a 4 bambini, se ogni bambino riceve almeno 2 dolci?
:::

::: exercise exr:cmb-gaps {level=3}
Quanti sottoinsiemi di 3 elementi di $\{1, 2, \dots, 10\}$ non contengono due numeri consecutivi, come 4 e 5?
:::

::: exercise exr:cmb-boys-girls {level=3}
Una classe ha $m$ ragazzi e $n$ ragazze. Conta in due modi le coppie di studenti, e dimostra che $\binom{m + n}{2} = \binom{m}{2} + \binom{n}{2} + mn$.
:::

::: exercise exr:cmb-dice {level=3}
Si lanciano insieme tre dadi dello stesso colore, così si vede solo quanti dadi mostrano ciascun numero. Quanti risultati diversi ci sono?
:::

::: exercise exr:cmb-weighted-sum {level=4}
Dimostra che
$$ 1 \cdot \binom{n}{1} + 2 \cdot \binom{n}{2} + \dots + n \cdot \binom{n}{n} = n \cdot 2^{n - 1} $$
per ogni numero intero $n \ge 1$. Conta i comitati con un presidente, tra tutti i comitati di qualsiasi dimensione.
:::

## Parliamone

1. La formula $\frac{n!}{k! \, (n - k)!}$ è una frazione. Perché $\binom{n}{k}$ è sempre un numero intero? Indica due motivi.
2. Trova tre situazioni nella vita quotidiana che si chiamano «combinazioni» o «scelte». Applica a ciascuna il criterio della @sec:cmb-order.
3. Progetto. Trova le regole di una lotteria nel tuo paese o in un paese vicino. Conta le schedine diverse. Se una persona gioca una schedina ogni settimana, quanti anni occorrono in media per vincere il primo premio?
