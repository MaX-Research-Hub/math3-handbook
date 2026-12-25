---
title: "Somme e prodotti"
source: content/S24-precalculus/02-new-from-old/01-nfo-sums-products.md
source_hash: "0dc63515"
translator: agent
reviewed_by: ""
---

Due funzioni $f$ e $g$ danno un numero per ogni $x$ in cui sono definite entrambe. Possiamo sommare i due numeri o moltiplicarli, e così otteniamo due nuove funzioni.

## Sommare le altezze

::: definition def:nfo-sum-product (Somma e prodotto)
Siano $f$ e $g$ due funzioni. La **somma di due funzioni** $f + g$ e il **prodotto di due funzioni** $fg$ sono le funzioni definite da
$$ (f + g)(x) = f(x) + g(x), \qquad (fg)(x) = f(x)\, g(x). $$
Entrambe sono definite nei numeri $x$ che appartengono al dominio di $f$ e al dominio di $g$.
:::

Quindi il dominio di $f + g$ è l'insieme dei numeri che i due domini hanno in comune. Per $f(x) = \sqrt{x}$ e $g(x) = \ln (3 - x)$, la prima funzione richiede $x \ge 0$ e la seconda richiede $x < 3$. La somma $\sqrt{x} + \ln (3 - x)$ è definita per $0 \le x < 3$.

Su un grafico, la somma è una questione di altezze. Sopra ogni $x$, il punto di $f + g$ è alto quanto i due punti di $f$ e di $g$ messi insieme. Un'altezza negativa conta verso il basso. La @fig:nfo-add-heights rappresenta $y = x$ e $y = \frac{1}{x}$ per $x > 0$, con le altezze disegnate come barre in tre punti.

::: figure fig:nfo-add-heights {fig=s24-nfo-add-heights width=0.8}
Il grafico di $y = x + \frac{1}{x}$ per $x > 0$ (linea piena) e i suoi addendi $y = x$ e $y = \frac{1}{x}$ (linee tratteggiate). In $x = \frac{1}{2}$, 1 e 3, la barra di $\frac{1}{x}$ (chiara) sta in cima alla barra di $x$ (scura). Il punto più basso è $(1, 2)$.
:::

Tre cose si possono leggere dalla figura senza alcun calcolo.

1. Vicino a 0, l'addendo $\frac{1}{x}$ è grande e $x$ è piccolo, quindi la somma assomiglia a $\frac{1}{x}$: sale rapidamente.
2. Per $x$ grande, l'addendo $\frac{1}{x}$ è piccolo, quindi la somma assomiglia a $x$. Il grafico si avvicina dall'alto alla retta $y = x$, che è un [[slant-asymptote|asintoto obliquo]].
3. Nel mezzo la somma ha un punto più basso. Sembra che sia in $x = 1$, con altezza 2.

La terza lettura richiede una dimostrazione. Per $x > 0$,
$$ x + \frac{1}{x} - 2 = \frac{x^2 - 2x + 1}{x} = \frac{(x - 1)^2}{x} \ge 0, $$
con uguaglianza solo per $x = 1$. Quindi $x + \frac{1}{x} \ge 2$ per ogni $x > 0$. Il Capitolo 3 dimostra la stessa disuguaglianza con la disuguaglianza tra le medie.

La somma $x + \sin x$ nella @fig:nfo-opening funziona nello stesso modo. Poiché $-1 \le \sin x \le 1$, la somma sta tra le rette $y = x - 1$ e $y = x + 1$. Tocca la retta superiore dove $\sin x = 1$ e la retta inferiore dove $\sin x = -1$, e attraversa la retta $y = x$ negli zeri di $\sin x$, cioè nei multipli di $\pi$.

::: example ex:nfo-sum-table (Una somma da una tabella)
Siano $f(x) = 2^x$ e $g(x) = 2^{-x}$. Allora
$$ \begin{array}{c|ccccc} x & -2 & -1 & 0 & 1 & 2 \\ \hline 2^x & 0.25 & 0.5 & 1 & 2 & 4 \\ 2^{-x} & 4 & 2 & 1 & 0.5 & 0.25 \\ 2^x + 2^{-x} & 4.25 & 2.5 & 2 & 2.5 & 4.25 \end{array} $$
La somma è pari, perché sostituire $x$ con $-x$ scambia i due addendi. Il suo grafico è una valle con punto più basso $(0, 2)$, e da ciascun lato cresce come il maggiore dei due addendi. Lo stesso calcolo fatto per $x + \frac{1}{x}$, con $t = 2^x$, dà $2^x + 2^{-x} = t + \frac{1}{t} \ge 2$.
:::

## Moltiplicare le altezze

Un prodotto è più difficile da leggere di una somma, ma i segni e i valori assoluti aiutano. Il prodotto $f(x) g(x)$ è 0 dove un fattore è 0. È positivo dove i fattori hanno lo stesso segno, e negativo dove hanno segni opposti. Inoltre, se un fattore resta tra $-1$ e 1, il prodotto, in valore assoluto, non supera l'altro fattore.

::: proposition prop:nfo-envelope (Un'onda tra due curve)
Sia $h$ una funzione e sia $g$ una funzione con $-1 \le g(x) \le 1$ per ogni $x$. Allora
$$ -|h(x)| \le h(x)\, g(x) \le |h(x)| $$
per ogni $x$ in cui $h$ e $g$ sono definite. Il prodotto è uguale a $|h(x)|$ dove $g(x) = 1$ e $h(x) \ge 0$.
:::

::: proof
Da $|g(x)| \le 1$ si ricava $|h(x) g(x)| = |h(x)|\, |g(x)| \le |h(x)|$. Un numero con valore assoluto al massimo $|h(x)|$ sta tra $-|h(x)|$ e $|h(x)|$. Se $g(x) = 1$ e $h(x) \ge 0$, allora $h(x) g(x) = h(x) = |h(x)|$.
:::

Le due curve $y = |h(x)|$ e $y = -|h(x)|$ formano l'inviluppo del prodotto. Per $x \sin x$ l'inviluppo è $y = \pm x$, ed è la metà destra della @fig:nfo-opening. Quando $h$ si rimpicciolisce, si rimpiccioliscono anche le oscillazioni. La @fig:nfo-damped mostra $e^{-x/4} \sin x$, un'onda la cui altezza diminuisce di un fattore $e^{-\pi/2} \approx 0.21$ in ogni periodo di lunghezza $2\pi$. Un'onda smorzata come questa descrive una corda di chitarra pizzicata, oppure una porta a vento che oscilla sempre meno.

::: figure fig:nfo-damped {fig=s24-nfo-damped width=0.85}
L'onda smorzata $y = e^{-x/4} \sin x$ (linea piena) per $0 \le x \le 4\pi$, dentro il suo inviluppo $y = \pm e^{-x/4}$ (tratteggiato). Ha gli zeri di $\sin x$ e tocca l'inviluppo superiore in $x = \frac{\pi}{2}$ e $x = \frac{5\pi}{2}$.
:::

::: example ex:nfo-x-exp (Il prodotto $x e^{-x}$)
Sia $p(x) = x e^{-x}$. Il fattore $e^{-x}$ è sempre positivo, quindi $p(x)$ ha il segno di $x$: è negativo per $x < 0$, nullo in 0 e positivo per $x > 0$. Per $x < 0$ entrambi i fattori crescono in valore assoluto mentre $x$ si sposta a sinistra, quindi $p(x)$ cala rapidamente. Per $x > 0$ una tabella mostra la gara tra i due fattori:
$$ \begin{array}{c|cccccc} x & 0.5 & 1 & 2 & 3 & 5 & 10 \\ \hline x e^{-x} & 0.303 & 0.368 & 0.271 & 0.149 & 0.034 & 0.000454 \end{array} $$
Il fattore $x$ vince vicino a 0, ed $e^{-x}$ vince lontano, quindi il grafico sale fino a un punto massimo vicino a $x = 1$ e poi cala verso 0. Il Capitolo 12 completa un grafico di questo tipo.
:::

## Parti pari e dispari

La parità dei fattori determina la parità di un prodotto. Per esempio, $x \sin x$ è il prodotto di due funzioni dispari, e il suo grafico nella @fig:nfo-opening è simmetrico rispetto all'asse $y$.

::: proposition prop:nfo-parity (Parità di somme e prodotti)
Siano $f$ e $g$ funzioni con domini simmetrici rispetto a 0.

1. Se $f$ e $g$ sono entrambe pari, allora $f + g$ e $fg$ sono pari.
2. Se $f$ e $g$ sono entrambe dispari, allora $f + g$ è dispari e $fg$ è pari.
3. Se $f$ è pari e $g$ è dispari, allora $fg$ è dispari.
:::

::: proof
Dimostriamo il secondo enunciato; gli altri sono analoghi. Se $f(-x) = -f(x)$ e $g(-x) = -g(x)$, allora
$$ (f + g)(-x) = -f(x) - g(x) = -(f + g)(x), \qquad (fg)(-x) = (-f(x))(-g(x)) = f(x) g(x) = (fg)(x). $$
Quindi $f + g$ è dispari e $fg$ è pari.
:::

Sono le regole dei segni: scrivi $+$ per pari e $-$ per dispari, e moltiplica. Quindi $x^2 \sin x$ è dispari, $\sin x \cos x$ è dispari e $\sin^2 x$ è pari. Una somma di una funzione pari e una dispari in generale non è né l'una né l'altra, come mostra $x^2 + x$.

::: pitfall pit:nfo-not-compose (Un prodotto non è una composizione)
Il prodotto $(fg)(x) = f(x) g(x)$ moltiplica due valori. La composizione $f(g(x))$ dà a $f$ il valore di $g$. Per $f(x) = \sin x$ e $g(x) = x^2$, il prodotto è $x^2 \sin x$ e la composizione è $\sin (x^2)$. I loro grafici sono completamente diversi, come mostra la @sec:nfo-compositions.
:::

::: check chk:nfo-sums-products
1. Trova il dominio di $\sqrt{x + 2} + \frac{1}{x}$.
2. Tra quali due rette sta il grafico di $y = 2x + \cos x$? Dove lo tocca?
3. La funzione $x^3 \cos x$ è pari, dispari o nessuna delle due? E $x + \cos x$?
4. Dov'è positiva la funzione $(x - 2) e^{x}$?
:::
