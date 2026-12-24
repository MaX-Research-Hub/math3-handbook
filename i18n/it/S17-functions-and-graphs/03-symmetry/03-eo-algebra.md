---
title: "Somme e prodotti"
source: content/S17-functions-and-graphs/03-symmetry/03-eo-algebra.md
source_hash: "70a26b7a"
translator: agent
reviewed_by: ""
---

I nomi derivano dalle potenze. La funzione $x^n$ è pari quando l'esponente $n$ è pari, e dispari quando $n$ è dispari, perché $(-x)^n = (-1)^n x^n$ e $(-1)^n$ vale $1$ oppure $-1$. La @fig:eo-powers mostra le due famiglie. In questa sezione costruiamo altre funzioni pari e dispari a partire da queste, con somme, prodotti e quozienti.

::: figure fig:eo-powers {fig=s17-eo-powers width=1}
(a) Le potenze pari $y = x^2$ e $y = x^4$: simmetriche rispetto all'asse $y$. (b) Le potenze dispari $y = x$ e $y = x^3$: simmetriche rispetto all'origine. Tutti e quattro i grafici passano per $(1, 1)$.
:::

## Regole per somme e prodotti

Pensa a una funzione pari come a una funzione con segno $+1$, e a una funzione dispari come a una funzione con segno $-1$. Allora le regole per i prodotti sono le regole dei segni del prodotto.

::: proposition prop:eo-rules (Regole per funzioni pari e dispari)
Siano $f$ e $g$ definite sullo stesso dominio simmetrico $D$.

1. Se $f$ e $g$ sono pari, allora $f + g$, $f - g$ e $fg$ sono pari.
2. Se $f$ e $g$ sono dispari, allora $f + g$ e $f - g$ sono dispari, e $fg$ è pari.
3. Se $f$ è pari e $g$ è dispari, allora $fg$ è dispari.
4. Per ogni numero $c$, la funzione $cf$ è pari quando $f$ è pari, e dispari quando $f$ è dispari.
:::

::: proof
Sia $x$ in $D$.

1. $(f + g)(-x) = f(-x) + g(-x) = f(x) + g(x) = (f + g)(x)$. Le dimostrazioni per $f - g$ e $fg$ sono analoghe.
2. $(f + g)(-x) = -f(x) - g(x) = -(f + g)(x)$, e per $f - g$ è lo stesso. Per il prodotto, $(fg)(-x) = \big(-f(x)\big)\big(-g(x)\big) = f(x)g(x)$.
3. $(fg)(-x) = f(x)\big(-g(x)\big) = -(fg)(x)$.
4. $c f(-x) = c f(x)$ nel caso pari, e $c f(-x) = -c f(x)$ nel caso dispari.
:::

Le stesse dimostrazioni valgono per i quozienti. Dove $g(x) \ne 0$, il quoziente $\frac fg$ segue la regola del prodotto $fg$.

::: example ex:eo-rules-use
(a) $x^3 \cdot x^2 = x^5$: dispari per pari è dispari.

(b) $\frac{x}{x^2 + 1}$: dispari diviso pari è dispari. Questa è la funzione dell'@ex:eo-range-odd.

(c) $x \cdot \frac1x = 1$ per $x \ne 0$: dispari per dispari è pari, e una costante è pari.

(d) $x^3 + x^2$ è la somma di una funzione dispari e di una funzione pari. La proposizione non dice nulla su una somma di questo tipo, e infatti non è né pari né dispari.
:::

## Polinomi

::: proposition prop:eo-polynomial (Polinomi pari e dispari)
Un polinomio in cui ogni potenza di $x$ ha esponente pari è una funzione pari. Un polinomio in cui ogni potenza di $x$ ha esponente dispari è una funzione dispari.
:::

::: proof
Ogni termine $a x^n$ con $n$ pari è pari, per l'osservazione all'inizio della sezione e per la regola 4. Una somma di funzioni pari è pari, per la regola 1. Il caso dispari è analogo, con la regola 2. Un termine costante è $a x^0$, e il suo esponente 0 è pari.
:::

Quindi $x^6 - 2x^2 + 7$ è pari, e $4x^5 - x^3 + x$ è dispari. Vale anche il viceversa: un polinomio pari non ha termini di grado dispari. La dimostrazione richiede il fatto che un polinomio nullo per ogni $x$ ha tutti i coefficienti nulli. Il Capitolo 8 dimostra questo fatto. Un polinomio che contiene entrambi i tipi di termini con coefficienti non nulli non è né pari né dispari.

## Metà del lavoro per le funzioni dispari

Per disegnare una funzione dispari, traccia il grafico per $x \ge 0$ e aggiungi il suo mezzo giro attorno all'origine. I valori per $x < 0$ sono gli opposti dei valori per $x > 0$.

::: example ex:eo-half-turn
Disegna $f(x) = \frac{x}{x^2 + 1}$. Per $x \ge 0$ la funzione vale 0 in 0 e poi è positiva. Il Capitolo 1 ha mostrato che il suo valore massimo è $\frac12$, in $x = 1$: infatti $\frac12 - \frac{x}{x^2 + 1} = \frac{(x - 1)^2}{2(x^2 + 1)} \ge 0$. Per $x$ grande i valori si avvicinano a 0, poiché $f(10) = \frac{10}{101}$. La @fig:eo-half mostra la metà destra e poi il grafico intero. Il valore minimo è $f(-1) = -\frac12$.
:::

::: figure fig:eo-half {fig=s17-eo-half width=1}
(a) Il grafico di $y = \frac{x}{x^2 + 1}$ per $x \ge 0$, con il suo punto più alto $\left(1, \frac12\right)$. (b) Il mezzo giro attorno all'origine aggiunge la metà sinistra (tratteggiata), con il punto più basso $\left(-1, -\frac12\right)$.
:::

::: pitfall pit:eo-sum-odd-even (La somma di una funzione pari e di una funzione dispari)
La somma di una funzione pari e di una funzione dispari di solito non è né l'una né l'altra. Non dire «pari più dispari è dispari», per analogia con i numeri interi. Per $x^2 + x$ l'analogia non funziona: la funzione non è né pari né dispari.
:::

::: check chk:eo-algebra
1. Stabilisci se ogni funzione è pari, dispari o nessuna delle due: $x^7 - 3x$, $x^4 + x^2 - 1$, $x^5 + 1$, $\frac{x^2}{x^4 + 1}$, $\frac{x^3}{x^2 - 1}$.
2. Sia $f$ dispari e $g$ pari. $f^2$ è pari o dispari? $f g^2$ è pari o dispari?
3. Spiega perché il grafico di $y = 2x^4 - x^2$ è simmetrico rispetto all'asse $y$.
4. Trova tutti i numeri $a$ per cui $x^3 + a x^2 + x$ è dispari.
:::
