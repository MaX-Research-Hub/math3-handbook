---
title: "Il punteggio z di un valore"
source: content/S22-statistics/05-z-scores/01-zsc-scores.md
source_hash: "dc7497de"
translator: agent
reviewed_by: ""
---

Un valore di una lista significa poco finché non sappiamo dove si colloca nella lista. È vicino alla mediana o è lontano? La media dà il centro, e la deviazione standard dà la distanza tipica dal centro. Misuriamo quindi la distanza di un valore dalla media e la contiamo in deviazioni standard.

## Distanza dalla media in deviazioni standard

::: definition def:zsc-score (Punteggio z)
Sia $x_1, x_2, \dots, x_n$ una lista con media $\bar{x}$ e deviazione standard $\sigma > 0$. Il **punteggio z** di un valore $x$ è
$$ z = \frac{x - \bar{x}}{\sigma} . $$
:::

Il punteggio z dice quante deviazioni standard il valore si trova sopra la media. Un punteggio z positivo è sopra la media, uno negativo è sotto la media, e il punteggio z 0 è la media. Alcuni testi dicono che $x$ è a «$z$ unità standard» dalla media.

Possiamo anche tornare indietro. Moltiplichiamo la definizione per $\sigma$ e aggiungiamo $\bar{x}$:
$$ x = \bar{x} + z\sigma . $$
Quindi il valore con punteggio z $-1.5$ è una deviazione standard e mezza sotto la media.

::: example ex:zsc-eight (Otto punteggi)
Otto alunni hanno i punteggi inventati 45, 55, 55, 55, 60, 60, 70, 80. Trova i punteggi z.

La somma è 480, quindi la media è $\bar{x} = 60$. Gli scarti dalla media sono $-15, -5, -5, -5, 0, 0, 10, 20$. I loro quadrati danno $225 + 3 \cdot 25 + 0 + 0 + 100 + 400 = 800$. Quindi $\sigma^2 = \frac{800}{8} = 100$ e $\sigma = 10$.

Dividiamo ogni scarto per 10. I punteggi z sono $-1.5, -0.5, -0.5, -0.5, 0, 0, 1, 2$. La @fig:zsc-scale mostra le due scale: la scala dei punti e, sotto, la scala dei punteggi z.
:::

::: figure fig:zsc-scale {fig=s22-zsc-scale width=0.9}
Gli otto punteggi dell'@ex:zsc-eight sulla scala dei punti. Sulla scala dei punteggi z in basso, la media 60 è a 0, e ogni passo di 10 punti, cioè una deviazione standard, è un'unità.
:::

Per una lista di lunghezze in centimetri, un punteggio z è una lunghezza divisa per una lunghezza. Le unità si annullano, quindi un punteggio z non ha unità. È per questo che possiamo confrontare punteggi z di liste con unità diverse, come nella @sec:zsc-change.

## I punteggi z di una lista intera

Nell'@ex:zsc-eight, i punteggi z hanno somma $-1.5 - 1.5 + 0 + 1 + 2 = 0$, e i loro quadrati hanno somma $2.25 + 0.75 + 1 + 4 = 8$. Quindi la loro media è 0 e la media dei loro quadrati è 1. Questo vale per ogni lista.

::: proposition prop:zsc-mean-sd (I punteggi z hanno media 0 e deviazione standard 1)
Sia $x_1, \dots, x_n$ una lista con media $\bar{x}$ e deviazione standard $\sigma > 0$, e sia $z_i = \frac{x_i - \bar{x}}{\sigma}$. Allora la lista $z_1, \dots, z_n$ ha media 0 e deviazione standard 1.
:::

::: proof
Per prima cosa, gli scarti hanno somma 0. Per la @prop:sig-add e la @prop:sig-constant,
$$ \sum_{i=1}^{n} (x_i - \bar{x}) = \sum_{i=1}^{n} x_i - n\bar{x} = n\bar{x} - n\bar{x} = 0 , $$
poiché $\bar{x}$ è la somma divisa per $n$. Per la @prop:sig-factor, $\sum z_i = \frac{1}{\sigma} \sum (x_i - \bar{x}) = 0$, quindi la media dei $z_i$ è 0.

La media dei $z_i$ è 0, quindi gli scarti dei $z_i$ dalla loro media sono i $z_i$ stessi. La loro varianza è la media dei loro quadrati. Per la @prop:sig-factor,
$$ \frac{1}{n} \sum_{i=1}^{n} z_i^2 = \frac{1}{\sigma^2} \cdot \frac{1}{n} \sum_{i=1}^{n} (x_i - \bar{x})^2 = \frac{\sigma^2}{\sigma^2} = 1 . $$
La deviazione standard è la radice quadrata della varianza, che è 1.
:::

Quindi il passo dai valori ai punteggi z sposta la media a 0 e dilata o comprime la scala in modo che la deviazione standard diventi 1. La forma della lista resta la stessa: nella @fig:zsc-scale i punti mantengono il loro ordine e le loro distanze relative. Nel Capitolo 4 lo stesso passo ha trasformato ogni curva normale nella standard (@thm:nor-any).

::: pitfall pit:zsc-zero-sd (Nessuna dispersione, nessun punteggio z)
Quando tutti i valori di una lista sono uguali, la deviazione standard è 0 e la definizione divide per 0. Una lista così non ha punteggi z. Ogni valore è la media, e non c'è una dispersione con cui misurare le distanze.
:::

::: pitfall pit:zsc-negative (Un punteggio z negativo non è un cattivo risultato)
Un punteggio z negativo dice solo «sotto la media». Per una lista di tempi di corsa o di prezzi, un valore sotto la media può essere il migliore. Leggi il segno insieme al significato della lista.
:::

::: check chk:zsc-scores
Una lista di masse ha media 52 kg e deviazione standard 4 kg. (a) Trova il punteggio z di 58 kg e di 47 kg. (b) Quale massa ha punteggio z $-2.5$?
:::
