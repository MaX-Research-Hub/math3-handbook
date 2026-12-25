---
title: Esercizi
source: content/S22-statistics/07-least-squares-line/exercises.md
source_hash: "124ea43a"
translator: agent
reviewed_by: ""
---

::: exercise exr:lsl-from-summary {level=1}
Alcune coppie hanno $\bar{x} = 20$, $\sigma_x = 4$, $\bar{y} = 50$, $\sigma_y = 6$ e $r = -0.6$. Trova la retta dei minimi quadrati e il $y$ previsto per $x = 25$.
:::

::: exercise exr:lsl-residuals-small {level=1}
Per i quattro punti $(1, 3)$, $(2, 5)$, $(3, 4)$, $(4, 8)$ e la retta $y = 1 + 1.5x$, trova i valori previsti, i residui e la somma dei quadrati dei residui.
:::

::: exercise exr:lsl-z {level=1}
Due variabili hanno $r = 0.7$. Prevedi il punteggio z di $y$ per un punto con punteggio z di $x$ uguale a (a) $-1.5$, (b) 2, (c) 0.
:::

::: exercise exr:lsl-share {level=1}
Per ciascun coefficiente di correlazione, trova la quota della varianza di $y$ che la retta dei minimi quadrati spiega, e la deviazione standard dei residui come frazione di $\sigma_y$: (a) $r = 0.3$, (b) $r = -0.9$, (c) $r = 0.7$.
:::

::: exercise exr:lsl-extrapolate {level=1}
Una retta è stata adattata alle masse dei neonati dalla nascita ai 12 mesi. Quali previsioni sono estrapolazioni? (a) La massa a 6 mesi. (b) La massa a 3 anni. (c) La massa a 2 settimane. (d) La massa a 20 anni.
:::

::: exercise exr:lsl-pattern {level=1}
Che cosa dice della retta ciascun grafico dei residui? (a) Una striscia intorno a 0 senza regolarità. (b) Una forma a U: residui positivi a entrambi gli estremi, negativi al centro. (c) Una striscia che si allarga da sinistra a destra.
:::

::: exercise exr:lsl-four-points {level=2}
Trova la retta dei minimi quadrati dei quattro punti dell'@exr:lsl-residuals-small e la sua somma dei quadrati dei residui. Verifica che sia minore della somma dei quadrati della retta $y = 1 + 1.5x$.
:::

::: exercise exr:lsl-five {level=2}
Per le cinque coppie $(2, 9)$, $(4, 7)$, $(6, 8)$, $(8, 4)$, $(10, 2)$ dell'@exr:crr-five, trova la retta dei minimi quadrati, i residui, la somma dei quadrati dei residui e $r^2$. Verifica i tre punti del @thm:lsl-residuals.
:::

::: exercise exr:lsl-check-data {level=2}
Trova la retta dei minimi quadrati delle quattro coppie $(1, 4)$, $(3, 2)$, $(5, 3)$, $(7, 1)$ del @chk:crr-coefficient, dove $r = -0.8$.
:::

::: exercise exr:lsl-fahrenheit {level=2}
La retta delle bibite è $y = a + bx$ con $x$ in gradi Celsius. Scrivi la retta per la temperatura $t$ in gradi Fahrenheit, dove $t = 1.8x + 32$. Trova la sua pendenza e la sua intercetta per $a = -67.16$ e $b = 7.2455$.
:::

::: exercise exr:lsl-study-back {level=2}
Per i cinque alunni dell'@ex:crr-study, trova la retta dei minimi quadrati per prevedere le ore di studio dal punteggio. Prevedi le ore di uno studente con 70 punti e confronta con il valore ottenuto risolvendo $y = 46.5 + 4.5x$ rispetto a $x$.
:::

::: exercise exr:lsl-slope-sums {level=2}
Dimostra che la pendenza della retta dei minimi quadrati è $b = \frac{\frac{1}{n} \sum x_i y_i - \bar{x}\bar{y}}{\sigma_x^2}$. Usala per i quattro punti dell'@exr:lsl-residuals-small.
:::

::: exercise exr:lsl-add-trend {level=2}
La retta dei minimi quadrati delle coppie $(x_i, y_i)$ ha pendenza $b$. Dimostra che le coppie $(x_i, y_i + k x_i)$ hanno una retta dei minimi quadrati con pendenza $b + k$.
:::

::: exercise exr:lsl-product {level=2}
Sia $b_1$ la pendenza della retta per prevedere $y$ da $x$, e $b_2$ la pendenza della retta per prevedere $x$ da $y$, nella forma $\hat{x} = \bar{x} + b_2 (y - \bar{y})$. Dimostra che $b_1 b_2 = r^2$.
:::

::: exercise exr:lsl-tests-80 {level=2}
Nell'@ex:lsl-tests, la retta per il secondo test è $\hat{y} = 23.3 + 0.614x$, con $\bar{x} = 59.7$, $\sigma_x = 9.76$, $\bar{y} = 59.95$, $\sigma_y = 9.91$ e $r = 0.605$. Prevedi in due modi il punteggio nel secondo test di un alunno con 80 punti nel primo: con la retta e con i punteggi z.
:::

::: exercise exr:lsl-median {level=3}
Per la lista 1, 2, 10, sia $T(c) = |1 - c| + |2 - c| + |10 - c|$. Dimostra che $T$ è minima in $c = 2$, la mediana, e confronta $T(2)$ con il valore di $T$ nella media.
:::

::: exercise exr:lsl-origin {level=3}
Alcune rette devono passare per l'origine, come quella che lega una massa al suo prezzo, con un prezzo fisso al chilogrammo. Dimostra che tra le rette $y = bx$, la somma dei quadrati dei residui è minima per $b = \frac{\sum x_i y_i}{\sum x_i^2}$, quando non tutti gli $x_i$ sono 0.
:::

::: exercise exr:lsl-orthogonal {level=3}
Dimostra che i valori previsti e i residui della retta dei minimi quadrati soddisfano $\sum_{i=1}^{n} \hat{y}_i e_i = 0$.
:::

::: exercise exr:lsl-mean-point {level=3}
Una retta passa per il punto delle medie e ha una pendenza $b$ diversa dalla pendenza dei minimi quadrati $b^*$. Di quanto è maggiore la sua somma dei quadrati dei residui rispetto a quella della retta dei minimi quadrati? Usa la formula per $Q(b)$ nella dimostrazione del @thm:lsl-line e verifica con la retta di pendenza 2 della @fig:lsl-slope.
:::

::: exercise exr:lsl-galton {level=4 source=galton1886}
Galton scoprì che lo scarto di un figlio adulto dall'altezza media era in media circa due terzi dello scarto della media dei due genitori [@galton1886]. Supponiamo che la media dei due genitori abbia deviazione standard $\frac{\sigma}{\sqrt{2}}$, dove $\sigma$ è la deviazione standard dei figli (un'ipotesi per questo esercizio). Trova $r$. Poi spiega perché l'effetto di regressione non rende i figli meno dispersi dei genitori.
:::

## Parliamone

1. Spiega a un amico perché la retta migliore usa i quadrati dei residui e non i residui stessi. Usa due rette con somma dei residui pari a 0.
2. Una scuola dà lezioni aggiuntive agli alunni con i voti più bassi in una verifica. Nella verifica successiva, questi alunni migliorano in media. Questo dimostra che le lezioni funzionano? Con che cosa faresti il confronto?
3. Uno studio trova $r = 0.4$ tra le ore di sonno e i voti degli alunni. Un giornale dice che «il sonno spiega il 40% dei voti». Correggi la frase.
4. Progetto. Prendi dati reali a coppie, per esempio l'apertura delle braccia e l'altezza nella tua classe, o un insieme di dati dal libro gratuito OpenIntro [@diez2019]. Trova la retta dei minimi quadrati, $r^2$ e la deviazione standard dei residui. Disegna il grafico dei residui e stabilisci se una retta è la forma giusta.
