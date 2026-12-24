---
title: "Il grafico del valore assoluto"
source: content/S17-functions-and-graphs/04-absolute-value-functions/02-abs-graphs.md
source_hash: "f6be5c8f"
translator: agent
reviewed_by: ""
---

Una regola che assegna un'uscita a ogni ingresso è una funzione, e il valore assoluto è una di queste regole. In questa sezione tracciamo il suo grafico, poi trasformiamo il grafico con gli strumenti del Capitolo 2 e infine lo usiamo per piegare altri grafici.

## La forma a V

::: definition def:abs-function (Funzione valore assoluto)
La **funzione valore assoluto** è la funzione $x \mapsto |x|$ con dominio $\mathbb{R}$.
:::

Per la @prop:abs-cases, il grafico di $y = |x|$ è formato da due pezzi. Per $x \ge 0$ è la retta $y = x$, e per $x < 0$ è la retta $y = -x$. La @fig:abs-v mostra le due semirette. Si incontrano nell'origine e formano una V con uno spigolo vivo.

::: figure fig:abs-v {fig=s17-abs-v width=0.6}
Il grafico di $y = |x|$ (tratto pieno): la metà di $y = x$ per $x \ge 0$ e la metà di $y = -x$ per $x < 0$. Le rette tratteggiate sono le altre metà delle due rette.
:::

Dalla formula ricaviamo tre fatti e li vediamo nella figura.

1. L'immagine è $[0, \infty)$. Ogni uscita è positiva oppure 0, e ogni $c \ge 0$ è l'uscita di $x = c$.
2. La funzione è pari, perché $|-x| = |x|$ (@def:eo-even). Il grafico è simmetrico rispetto all'asse $y$.
3. Il punto più basso è lo spigolo $(0, 0)$. Le due metà hanno pendenze 1 e $-1$.

## Copie traslate della V

Nel Capitolo 2 abbiamo traslato grafici con il @thm:tr-combined. Il grafico di $y = a f(x - h) + k$ si ottiene dal grafico di $y = f(x)$ con una dilatazione verticale di fattore $a$ e una traslazione di $h$ verso destra e di $k$ verso l'alto. Lo usiamo con $f(x) = |x|$.

::: proposition prop:abs-v-shape (Il grafico di $a|x - h| + k$)
Siano $a \ne 0$, $h$ e $k$ numeri reali. Il grafico di $y = a|x - h| + k$ è formato da due semirette con pendenze $a$ e $-a$ che si incontrano nello spigolo $(h, k)$. È simmetrico rispetto alla retta $x = h$. Per $a > 0$ la V si apre verso l'alto e $k$ è il valore minimo. Per $a < 0$ la V si apre verso il basso e $k$ è il valore massimo.
:::

::: proof
Per la @prop:abs-cases, per $x \ge h$ si ha $y = a(x - h) + k$, una retta di pendenza $a$ passante per $(h, k)$. Per $x < h$ si ha $y = -a(x - h) + k$, una retta di pendenza $-a$ passante per $(h, k)$. Quindi il grafico è formato da due semirette che partono da $(h, k)$.

La funzione $g(t) = a|t| + k$ è pari, quindi il grafico di $y = g(x - h)$ è simmetrico rispetto a $x = h$ (@thm:eo-line). Sia $a > 0$. Allora $a|x - h| \ge 0$, quindi $y \ge k$, con uguaglianza per $x = h$. Per $a < 0$ si ha $a|x - h| \le 0$, quindi $y \le k$, con uguaglianza per $x = h$.
:::

::: example ex:abs-two-vs (Due copie traslate)
Il grafico di $y = |x - 3| + 1$ ha lo spigolo in $(3, 1)$, si apre verso l'alto e ha pendenze 1 e $-1$. Non ha radici, poiché $y \ge 1$.

Il grafico di $y = -2|x + 1| + 4$ ha lo spigolo in $(-1, 4)$, perché $x + 1 = x - (-1)$ dà $h = -1$. Si apre verso il basso e ha pendenze $-2$ e 2. Le sue radici risolvono $2|x + 1| = 4$, cioè $|x + 1| = 2$. Quindi $x = 1$ oppure $x = -3$ per l'@ex:abs-distance-read. La @fig:abs-family mostra entrambi i grafici.
:::

::: figure fig:abs-family {fig=s17-abs-family width=0.7}
Il grafico di $y = |x|$ (tratto pieno), il grafico di $y = |x - 3| + 1$ (tratteggiato) con lo spigolo $(3, 1)$, e il grafico di $y = -2|x + 1| + 4$ (punteggiato) con lo spigolo $(-1, 4)$ e le radici $-3$ e 1.
:::

Un fattore dentro le barre esce per la @prop:abs-product. Per esempio $|2x - 6| = 2|x - 3|$, quindi il grafico di $y = |2x - 6|$ è una V con spigolo $(3, 0)$ e pendenze $\pm 2$. Lo spigolo si trova nella radice dell'espressione dentro le barre.

## Piegare un grafico

Il valore assoluto può agire dopo un'altra funzione oppure prima di essa. I due ordini danno due pieghe diverse.

::: proposition prop:abs-fold (Due pieghe)
Sia $f$ una funzione.

1. Il grafico di $y = |f(x)|$ coincide con quello di $f$ dove $f(x) \ge 0$. Dove $f(x) < 0$ è il simmetrico del grafico di $f$ rispetto all'asse $x$.
2. Supponi che il dominio di $f$ contenga $-x$ per ogni $x$ che vi appartiene. Il grafico di $y = f(|x|)$ coincide con quello di $f$ per $x \ge 0$. Per $x < 0$ è il simmetrico rispetto all'asse $y$ della parte con $x > 0$.
:::

::: proof
1. Per la @prop:abs-cases, $|f(x)| = f(x)$ dove $f(x) \ge 0$, e $|f(x)| = -f(x)$ dove $f(x) < 0$. La simmetria rispetto all'asse $x$ manda $(p, q)$ in $(p, -q)$ (@thm:tr-mirror-x).
2. Per $x \ge 0$ si ha $|x| = x$, quindi $f(|x|) = f(x)$. La funzione $x \mapsto f(|x|)$ è pari, poiché $f(|-x|) = f(|x|)$. Quindi il suo grafico è simmetrico rispetto all'asse $y$ (@thm:eo-even-graph), e la parte con $x < 0$ è la simmetrica della parte con $x > 0$.
:::

A parole: $|f(x)|$ ripiega verso l'alto le parti sotto l'asse $x$, mentre $f(|x|)$ scarta la metà sinistra e la sostituisce con una copia della metà destra.

::: example ex:abs-folds (Piegare una parabola)
Sia $f(x) = x^2 - 4x + 3 = (x - 1)(x - 3)$. È negativa tra le sue radici 1 e 3, con valore minimo $f(2) = -1$.

Il grafico di $y = |x^2 - 4x + 3|$ ripiega verso l'alto l'arco tra 1 e 3. Il nuovo grafico ha un massimo locale in $(2, 1)$ e due spigoli in $(1, 0)$ e $(3, 0)$.

Poiché $|x|^2 = x^2$, la funzione $f(|x|)$ è $x^2 - 4|x| + 3$. Il suo grafico mantiene la parte per $x \ge 0$ e la riflette nella metà sinistra. Ha quattro radici, $\pm 1$ e $\pm 3$, e due punti di minimo $(\pm 2, -1)$. La @fig:abs-fold mostra entrambi i grafici.
:::

::: figure fig:abs-fold {fig=s17-abs-fold width=1}
(a) Il grafico di $y = |x^2 - 4x + 3|$ (tratto pieno). L'arco tratteggiato è la parte della parabola sotto l'asse $x$ prima della piega. (b) Il grafico di $y = x^2 - 4|x| + 3$, simmetrico rispetto all'asse $y$.
:::

::: pitfall pit:abs-corner-sign (Lo spigolo di $|x + h|$)
Lo spigolo di $y = |x + 2|$ si trova in $x = -2$, non in $x = 2$. Lo spigolo sta dove l'espressione dentro le barre vale 0. Qui si nasconde lo stesso errore del Capitolo 2: $x + 2 = x - (-2)$ è una traslazione verso sinistra.
:::

::: check chk:abs-graphs
1. Determina lo spigolo, la direzione di apertura e le pendenze di $y = 3|x + 2| - 6$. Trova le sue radici.
2. Scrivi $y = |4 - 2x| + 1$ nella forma $a|x - h| + k$ con $a > 0$.
3. Traccia i grafici di $y = |x^2 - 1|$ e $y = x^2 - 2|x|$. Indica le loro radici.
4. Un grafico a V ha lo spigolo $(2, 5)$ e passa per $(4, 1)$. Trova la sua equazione.
:::
