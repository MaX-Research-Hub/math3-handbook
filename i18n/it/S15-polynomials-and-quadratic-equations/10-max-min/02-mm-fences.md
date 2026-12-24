---
title: Recinzioni e aree
source: content/S15-polynomials-and-quadratic-equations/10-max-min/02-mm-fences.md
source_hash: "3fec6783"
translator: agent
reviewed_by: ""
---

Molti problemi di massimo chiedono l'area maggiore con una data lunghezza di recinzione. Risolviamo subito il recinto dell'apertura del capitolo e poi dimostriamo due fatti generali sui rettangoli.

## Il recinto contro il muro

::: example ex:mm-pen
Trova il recinto dell'apertura del capitolo con l'area maggiore.

La larghezza $x$ deve essere positiva, e la lunghezza $40 - 2x$ deve essere positiva, quindi $0 < x < 20$. L'area è
$$ A(x) = x(40 - 2x) = -2x^2 + 40x. $$
Le radici di $A$ sono $0$ e $20$, quindi il vertice si trova in $x = 10$ per la @prop:par-factored-axis. Il vertice è nell'intervallo ammesso, e $a = -2 < 0$. Per il @thm:mm-quadratic-extreme l'area massima è $A(10) = 10 \cdot 20 = 200\ \text{m}^2$. Il recinto migliore è largo 10 m e lungo 20 m (@fig:mm-pen-graph).
:::

::: figure fig:mm-pen-graph {fig=s15-mm-pen-graph width=0.8}
L'area $A(x) = x(40 - 2x)$ del recinto contro il muro in funzione della larghezza $x$, per $0 < x < 20$. Il punto più alto è $(10, 200)$. I punti sono le cinque larghezze della tabella dell'apertura del capitolo.
:::

Il recinto migliore non è un quadrato. La sua lunghezza è il doppio della larghezza. Il muro fornisce un lato gratis, quindi conviene rendere lungo quel lato.

Ogni problema di questo capitolo ha gli stessi tre passaggi.

1. Scegli una variabile e trova i suoi valori ammessi.
2. Scrivi la quantità da rendere massima o minima come funzione della variabile.
3. Trova il vertice, verifica che sia ammesso e rispondi con il valore e la posizione.

## Il quadrato ha l'area maggiore

Senza il muro, tutti e quattro i lati richiedono recinzione. Allora il quadrato è il migliore.

::: proposition prop:mm-square-largest (Il quadrato ha l'area maggiore)
Tra tutti i rettangoli di perimetro $P$, il quadrato di lato $\frac{P}{4}$ ha l'area maggiore. La sua area è $\frac{P^2}{16}$, e ogni altro rettangolo di perimetro $P$ ha un'area minore.
:::

::: proof
*Prima dimostrazione.* Sia $x$ un lato. Due lati consecutivi hanno per somma metà del perimetro, quindi l'altro lato è $\frac{P}{2} - x$. L'area è
$$ x\left(\frac{P}{2} - x\right) = -x^2 + \frac{P}{2}x = -\left(x - \frac{P}{4}\right)^2 + \frac{P^2}{16}. $$
Per la @prop:cs-least l'area è al massimo $\frac{P^2}{16}$, con uguaglianza solo per $x = \frac{P}{4}$. Allora anche l'altro lato è $\frac{P}{4}$, e il rettangolo è un quadrato.

*Seconda dimostrazione.* Siano $a$ e $b$ i lati, quindi $a + b = \frac{P}{2}$. Allora
$$ (a + b)^2 - 4ab = a^2 - 2ab + b^2 = (a - b)^2 \ge 0, $$
quindi $4ab \le (a + b)^2 = \frac{P^2}{4}$, e $ab \le \frac{P^2}{16}$. L'uguaglianza vale solo per $a = b$.
:::

La seconda dimostrazione è la @prop:sp-square-nonneg-sum in una forma nuova. Porta a una disuguaglianza famosa.

::: proposition prop:mm-mean (La media e la radice del prodotto)
Per tutti i numeri $a \ge 0$ e $b \ge 0$,
$$ \frac{a + b}{2} \ge \sqrt{ab}, $$
con uguaglianza esattamente quando $a = b$.
:::

::: proof
I numeri $\sqrt a$ e $\sqrt b$ esistono, perché $a, b \ge 0$. Un quadrato non è mai negativo:
$$ 0 \le \left(\sqrt a - \sqrt b\right)^2 = a - 2\sqrt a \sqrt b + b = a + b - 2\sqrt{ab}. $$
Quindi $a + b \ge 2\sqrt{ab}$. L'uguaglianza vale esattamente quando $\sqrt a - \sqrt b = 0$, cioè quando $\sqrt a = \sqrt b$, e questo accade esattamente quando $a = b$.
:::

Il numero $\frac{a + b}{2}$ è la media di $a$ e $b$, e $\sqrt{ab}$ è il lato del quadrato con la stessa area del rettangolo $a \times b$. Quindi la @prop:mm-mean risponde anche alla domanda opposta sui rettangoli.

::: example ex:mm-least-perimeter
Tra tutti i rettangoli di area $36\ \text{m}^2$, quale ha il perimetro minore?

Siano $a$ e $b$ i lati, con $ab = 36$. Per la @prop:mm-mean, $a + b \ge 2\sqrt{36} = 12$, quindi il perimetro $2(a + b)$ è almeno 24 m. L'uguaglianza vale solo per $a = b = 6$. Il quadrato di lato 6 m ha il perimetro minore.
:::

## Un campo con una recinzione interna

::: example ex:mm-field
Un agricoltore ha 120 m di recinzione. Fa un campo rettangolare e lo divide in due parti con un'altra recinzione, parallela a due dei lati (@fig:mm-field). Quale campo ha l'area maggiore?

Sia $x$ la lunghezza delle tre recinzioni parallele, e $y$ la lunghezza degli altri due lati. Allora $3x + 2y = 120$, quindi $y = 60 - \frac{3}{2}x$, con $0 < x < 40$. L'area è
$$ A = xy = x\left(60 - \frac32 x\right) = -\frac32 x^2 + 60x. $$
Le radici sono $0$ e $40$, quindi il vertice si trova in $x = 20$. Allora $y = 60 - 30 = 30$, e l'area massima è $20 \cdot 30 = 600\ \text{m}^2$.
:::

::: figure fig:mm-field {fig=s15-mm-field width=0.7}
Un campo diviso da una recinzione interna. Le tre recinzioni di lunghezza $x$ sono parallele, e i due lati di lunghezza $y$ sono perpendicolari a esse. In totale $3x + 2y = 120$.
:::

Nell'@ex:mm-field la recinzione è divisa in parti uguali: i tre lati di lunghezza $x$ usano 60 m, e i due lati di lunghezza $y$ usano 60 m. Lo stesso accade nel recinto contro il muro: due larghezze di 10 m usano 20 m, e la lunghezza ne usa 20. L'@exr:mm-half-half chiede perché.

::: pitfall pit:mm-always-square
Il rettangolo migliore è un quadrato solo quando tutti e quattro i lati richiedono recinzione allo stesso modo. Con un muro, una recinzione interna, o un prezzo diverso per alcuni lati, la forma migliore non è un quadrato. Scrivi la funzione ogni volta.
:::

::: check chk:mm-fences
1. Tra tutti i rettangoli di perimetro 30 cm, quale ha l'area maggiore? Quanto vale l'area?
2. Un recinto contro un muro usa 60 m di recinzione per tre lati. Trova l'area massima.
3. Dimostra con la @prop:mm-mean che $x + \frac{1}{x} \ge 2$ per ogni $x > 0$. Quando vale l'uguaglianza?
4. Due numeri hanno somma 10. Trova il valore minimo della somma dei loro quadrati.
:::
