---
title: Distanza tra numeri
source: content/S10-integers-and-rational-numbers/04-subtracting-integers/04-distance-between-numbers.md
source_hash: "cfe187a0"
translator: agent
reviewed_by: ""
---

In un giorno d'inverno, la temperatura più bassa in una città è $-3$ °C, e la più alta è 5 °C. Il bollettino meteo dà l'escursione termica del giorno: il numero di gradi tra la temperatura più bassa e quella più alta. L'escursione è di 8 gradi. Non importa quale delle due c'è stata prima. Un'escursione è una distanza, e una distanza non è mai negativa.

## La distanza tra due numeri

Nel Capitolo 2, il [[absolute-value-as-distance|valore assoluto]] $\lvert a \rvert$ è la distanza da 0 ad $a$. Ora misuriamo la distanza tra due numeri qualsiasi.

::: definition def:isb-distance (Distanza tra due numeri) {lean="none: the school name for |a - b|; Mathlib has dist and abs_sub_comm"}
La **distanza tra due numeri** $a$ e $b$ è il numero di unità da $a$ a $b$ sulla retta dei numeri, contando unità intere e parti di unità. Non è mai negativa, ed è 0 solo quando $a = b$.
:::

La @fig:isb-distance mostra due esempi. La distanza tra $-3$ e 5 è 8. La distanza tra $-7$ e $-2$ è 5.

::: figure fig:isb-distance {fig=s10-isb-distance width=1}
(a) La distanza tra $-3$ e 5 è 8 unità. (b) La distanza tra $-7$ e $-2$ è 5 unità.
:::

## La distanza come differenza

La differenza $5 - (-3)$ è lo spostamento da $-3$ a 5, che è $+8$. La differenza $-3 - 5$ è lo spostamento da 5 a $-3$, che è $-8$. La @fig:isb-both-ways mostra i due spostamenti. Hanno la stessa grandezza, 8, e direzioni opposte.

::: figure fig:isb-both-ways {fig=s10-isb-both-ways width=1}
Lo spostamento da $-3$ a 5 è $+8$, quindi $5 - (-3) = 8$. Lo spostamento da 5 a $-3$ è $-8$, quindi $-3 - 5 = -8$. Le due differenze sono opposte, e la distanza è 8.
:::

::: proposition prop:isb-opposite-differences (Due ordini, due opposti)
Per due numeri qualsiasi $a$ e $b$, le differenze $a - b$ e $b - a$ sono opposte:
$$b - a = -(a - b).$$
:::

::: proof
Trasformiamo entrambe le differenze in somme: $a - b = a + (-b)$ e $b - a = b + (-a)$. Sommiamole. Per le proprietà commutativa e associativa, la somma è $(a + (-a)) + (b + (-b))$. Ogni parentesi vale 0, quindi la somma è 0. Due numeri la cui somma è 0 sono opposti, come hai visto negli ultimi esercizi del Capitolo 3. Quindi $b - a$ è l'opposto di $a - b$.
:::

::: proposition prop:isb-distance-abs (La distanza è il valore assoluto della differenza)
Per due numeri qualsiasi $a$ e $b$, la distanza tra loro è
$$\lvert a - b \rvert = \lvert b - a \rvert.$$
:::

::: proof
Per la @prop:isb-move, la differenza $a - b$ è lo spostamento da $b$ ad $a$. La grandezza di questo spostamento è il numero di unità da $b$ ad $a$, che è la distanza. La grandezza di un numero è il suo valore assoluto, quindi la distanza è $\lvert a - b \rvert$. Per la @prop:isb-opposite-differences, $b - a$ è l'opposto di $a - b$, e due opposti hanno lo stesso valore assoluto. Quindi la distanza è anche $\lvert b - a \rvert$.
:::

Quando $b = 0$, la regola dà $\lvert a - 0 \rvert = \lvert a \rvert$. Questa è la distanza da 0 ad $a$, come nel Capitolo 2.

::: example ex:isb-distance (Distanze)
1. Tra $-3$ e 5: $\lvert 5 - (-3) \rvert = \lvert 8 \rvert = 8$.
2. Tra $-7$ e $-2$: $\lvert -7 - (-2) \rvert = \lvert -5 \rvert = 5$.
3. Tra $-4.5$ e 2: $\lvert 2 - (-4.5) \rvert = \lvert 6.5 \rvert = 6.5$.
4. Un gabbiano vola 12 m sopra il livello del mare, e un pesce nuota 9 m sotto il livello del mare, a $-9$ m. La distanza tra loro è $\lvert 12 - (-9) \rvert = 21$ m. La @fig:isb-heights lo mostra.
:::

::: figure fig:isb-heights {fig=s10-isb-heights width=0.5}
Un gabbiano a 12 m e un pesce a $-9$ m. La distanza tra loro è $\lvert 12 - (-9) \rvert = 21$ m.
:::

::: example ex:isb-distance-non (Un controesempio)
Leo trova la distanza tra $-7$ e $-2$ come $-7 - (-2) = -5$. Ma una distanza non è mai negativa. Leo ha trovato lo spostamento da $-2$ a $-7$, che va di 5 unità a sinistra. La distanza è il suo valore assoluto, $\lvert -5 \rvert = 5$. Mai commette un altro errore: somma le grandezze, $7 + 2 = 9$. Ma $-7$ e $-2$ stanno dalla stessa parte di 0, quindi le distanze da 0 si sovrappongono.
:::

## L'escursione di un elenco di temperature

::: example ex:isb-range (L'escursione di una settimana)
Le temperature più basse di una settimana in una città di montagna sono $-6$, $-2$, $1$, $-9$, $-4$, $0$ e $3$ °C. Trova l'escursione della settimana.

Passo 1. Trova il valore massimo. Sulla retta dei numeri, 3 è il più a destra.

Passo 2. Trova il valore minimo. Sulla retta dei numeri, $-9$ è il più a sinistra.

Passo 3. Sottrai il valore minimo dal valore massimo: $3 - (-9) = 3 + 9 = 12$.

Passo 4. L'escursione è la distanza tra i due valori, quindi è di 12 gradi. È positiva, perché nella differenza il valore massimo viene per primo.
:::

::: pitfall pit:isb-same-side (Stessa parte o parti diverse)
Quando due numeri stanno da parti opposte di 0, la loro distanza è la somma delle loro grandezze: tra $-3$ e 5 è $3 + 5 = 8$. Quando due numeri stanno dalla stessa parte di 0, la loro distanza è la grandezza maggiore meno la grandezza minore: tra $-7$ e $-2$ è $7 - 2 = 5$. La regola $\lvert a - b \rvert$ funziona in entrambi i casi, quindi usala se non sei sicuro.
:::

::: check chk:isb-distance-between-numbers
1. Trova la distanza tra $-6$ e 4, tra $-6$ e $-1$, e tra 2.5 e $-1.5$.
2. Un ascensore va dal piano $-3$ al piano 8. Di quanti piani sale?
3. Trova i due numeri alla distanza 4 da $-1$.
4. Sai che $a - b = -7$. Trova $b - a$ e la distanza tra $a$ e $b$.
:::
