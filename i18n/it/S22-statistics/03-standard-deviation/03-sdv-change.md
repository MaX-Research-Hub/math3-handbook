---
title: "Cambiare le unità"
source: content/S22-statistics/03-standard-deviation/03-sdv-change.md
source_hash: "14b7206f"
translator: agent
reviewed_by: ""
---

Spesso si cambiano le unità dei dati. I voti ricevono un bonus, i minuti diventano ore, i punteggi di una prova si riportano su un'altra scala. Il Capitolo 2 ha mostrato che cosa succede alla media (@prop:dst-linear). La deviazione standard segue una regola più semplice.

## Addizione e moltiplicazione

::: proposition prop:sdv-linear (La deviazione standard di a + bx)
La lista $x_1, \ldots, x_n$ abbia deviazione standard $\sigma_x$, e sia $y_i = a + b x_i$, con $a$ e $b$ numeri qualsiasi. Allora la lista $y_1, \ldots, y_n$ ha deviazione standard $\sigma_y = |b| \, \sigma_x$.
:::

::: proof
Per la @prop:dst-linear, $\bar{y} = a + b\bar{x}$. Quindi ogni scarto è $y_i - \bar{y} = (a + b x_i) - (a + b \bar{x}) = b(x_i - \bar{x})$. Allora
$$ \sigma_y^2 = \frac{1}{n} \sum_{i=1}^{n} b^2 (x_i - \bar{x})^2 = b^2 \sigma_x^2 , $$
per la @prop:sig-factor. Prendiamo le radici quadrate: $\sigma_y = \sqrt{b^2} \, \sigma_x = |b| \, \sigma_x$.
:::

I casi più usati sono due. Aggiungere lo stesso numero $a$ a ogni valore sposta la lista ma non ne cambia la dispersione, quindi la deviazione standard resta invariata. Moltiplicare ogni valore per $b$ moltiplica la deviazione standard per $|b|$. La @fig:sdv-units mostra entrambi i casi.

::: figure fig:sdv-units {fig=s22-sdv-units width=1}
La lista $x$ = 1, 2, 4, 7, 11, la lista $x + 5$ e la lista $2x$. Ogni barra va da una deviazione standard sotto la media a una deviazione standard sopra. Aggiungere 5 sposta la barra, e raddoppiare i valori ne raddoppia la lunghezza.
:::

::: example ex:sdv-hours (Da minuti a ore)
Le attese hanno deviazione standard 13.87 minuti. In ore ogni attesa è $\frac{1}{60}$ del suo valore in minuti, quindi la deviazione standard è $\frac{13.87}{60} \approx 0.231$ ore. Se ogni attesa fosse ridotta di 10 minuti, la deviazione standard resterebbe 13.87 minuti.
:::

::: pitfall pit:sdv-negative (Una deviazione standard non è mai negativa)
Per $y = 100 - x$ la regola dà $\sigma_y = |-1| \, \sigma_x = \sigma_x$, non $-\sigma_x$. La lista si ribalta, ma la sua dispersione resta invariata.
:::

## La media rende minimo lo scarto quadratico medio da c

Nel Capitolo 2 la mediana rendeva minima la somma delle distanze (@prop:dst-median-min). La media ha lo stesso ruolo per i quadrati. L'identità seguente dice esattamente di quanto cresce la media dei quadrati quando si misura rispetto a un numero $c$ diverso dalla media.

::: proposition prop:sdv-min (La media dei quadrati rispetto a c)
Per ogni lista e ogni numero $c$,
$$ \frac{1}{n} \sum_{i=1}^{n} (x_i - c)^2 = \sigma^2 + (\bar{x} - c)^2 . $$
Quindi il primo membro è minimo esattamente quando $c = \bar{x}$, e il suo valore minimo è $\sigma^2$.
:::

::: proof
Scriviamo $x_i - c = (x_i - \bar{x}) + (\bar{x} - c)$ ed eleviamo al quadrato:
$$ (x_i - c)^2 = (x_i - \bar{x})^2 + 2(\bar{x} - c)(x_i - \bar{x}) + (\bar{x} - c)^2 . $$
Prendiamo la media rispetto a $i$. I primi termini danno $\sigma^2$. I termini centrali danno $2(\bar{x} - c) \cdot \frac{1}{n} \sum (x_i - \bar{x}) = 0$, per la @prop:dst-deviations. L'ultimo termine è lo stesso per ogni $i$, quindi la sua media è $(\bar{x} - c)^2$. Il quadrato $(\bar{x} - c)^2$ è 0 esattamente quando $c = \bar{x}$, e positivo altrimenti.
:::

La @fig:sdv-parabola mostra la parabola per la lista 1, 2, 4, 7, 11. Confrontala con la @fig:dst-absdev del Capitolo 2. La somma delle distanze ha un grafico con punti angolosi ed è minima nella mediana. La media dei quadrati non ha angoli ed è minima nella media. I due centri rispondono a due domande diverse.

::: figure fig:sdv-parabola {fig=s22-sdv-parabola width=0.85}
La media $Q(c)$ dei quadrati delle distanze da $c$ per la lista 1, 2, 4, 7, 11. È la parabola $13.2 + (5 - c)^2$, minima alla media 5.
:::

::: check chk:sdv-change
1. I voti hanno media 61 e deviazione standard 8. Ogni studente riceve un bonus di 5 punti. Indica la nuova media e la nuova deviazione standard.
2. Alcune lunghezze hanno deviazione standard 4.2 cm. Qual è la loro deviazione standard in millimetri?
3. La lista 2, 4, 9 ha varianza $\frac{26}{3}$. Usa la @prop:sdv-min per trovare $\frac13 \sum (x_i - 4)^2$, e verifica direttamente il risultato.
:::
