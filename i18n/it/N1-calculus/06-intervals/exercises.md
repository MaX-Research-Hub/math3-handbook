---
title: Esercizi
source: content/N1-calculus/06-intervals/exercises.md
source_hash: "7511e6bb"
translator: agent
reviewed_by: ""
---

::: exercise exr:int-roots-intervals {level=1}
Dimostra che ogni equazione ha una soluzione nell'intervallo dato.

1. $x^3 + x - 1 = 0$ in $[0, 1]$. Localizza la soluzione in un intervallo di lunghezza $\tfrac14$.
2. $x^4 = x + 1$ in $[1, 2]$.
3. $x^2 = \sqrt{x + 1}$ in $[1, 2]$.
:::

::: exercise exr:int-bisection-steps {level=1}
1. Quanti passi di bisezione su $[0, 1]$ richiede l'@eq:int-bisection-steps con $\tau = 10^{-6}$? Con $\tau = 10^{-12}$?
2. Esegui a mano quattro passi dell'@alg:bisection per $x^2 - 3$ su $[1, 2]$. A quale numero tendono gli intervalli?
:::

::: exercise exr:int-fixed-check {level=1}
Per ogni applicazione, stabilisci se si applica la @prop:fixed-point-interval e trova tutti i punti fissi.

1. $f(x) = x^2/2 + \tfrac14$ su $[0, 1]$.
2. $f(x) = 1 - x$ su $[0, 1]$.
3. $f(x) = x^2 + \tfrac12$ su $[0, 1]$.
4. $f(x) = \sqrt x$ su $[0, 1]$.
:::

::: exercise exr:int-evt-which {level=1}
Stabilisci se ogni funzione ha un massimo e un minimo sull'insieme dato e, se esistono, trovali. Quando uno non esiste, indica l'ipotesi del @thm:extreme-value che non è soddisfatta.

1. $1 - |x|$ su $[-2, 1]$.
2. $x/(1 + x^2)$ su $[0, \infty)$. Usa $1 + x^2 \ge 2x$.
3. $x - \lfloor x \rfloor$ su $[0, 2]$.
4. $1/x$ su $[1, \infty)$.
:::

::: exercise exr:int-odd-degree-bound {level=1}
Sia $p(x) = 2x^3 - 7x + 30$. Calcola la $M$ della dimostrazione della @prop:odd-degree-root e verifica i segni di $p(M)$ e $p(-M)$. Poi trova un intervallo tra due interi consecutivi che contiene una radice. Spiega in quale punto la dimostrazione non funziona per $x^2 + 1$.
:::

::: exercise exr:int-onto-coincidence {level=2}
Siano $f, g : [0, 1] \to [0, 1]$ continue e sia $g$ suriettiva: ogni $y \in [0, 1]$ è un valore di $g$. Dimostra che $f(c) = g(c)$ per un certo $c \in [0, 1]$. Mostra con un esempio che la conclusione può non valere quando $g$ non è suriettiva.
:::

::: exercise exr:int-sqrt-uniform {level=2}
1. Dimostra che $|\sqrt x - \sqrt y| \le \sqrt{|x - y|}$ per ogni $x, y \ge 0$.
2. Deduci che $\sqrt x$ è uniformemente continua su $[0, \infty)$, con $\delta = \varepsilon^2$.
3. Dimostra che non esiste $K$ tale che $|\sqrt x - \sqrt y| \le K|x - y|$ per ogni $x, y \in [0, 1]$.
:::

::: exercise exr:int-bisection-cubic {level=2 compute=true}
Esegui la bisezione per $f(x) = x^3 - x - 1$ su $[1, 2]$ con $\tau = 10^{-10}$, usando la funzione `FindRoot` della @sec:int-ivt oppure un tuo programma.

1. Prevedi il numero di passi con l'@eq:int-bisection-steps e confrontalo con il programma.
2. Fornisci l'intervallo finale e il suo punto medio, e indica la stima dimostrata per l'errore del punto medio.
3. Dimostra che $f(x) < 0$ per $x < 1$ e che $f$ è strettamente crescente su $[1, \infty)$. Deduci che il programma ha trovato l'unica radice reale.
4. Spiega perché il programma non può raggiungere $\tau = 10^{-17}$. La distanza tra due numeri `float64` consecutivi fra 1 e 2 è $2^{-52} \approx 2.2 \times 10^{-16}$.
:::

::: exercise exr:int-uniform-sequences {level=2}
Stabilisci se ogni funzione è uniformemente continua sull'insieme dato. Fornisci un $\delta$ per ogni $\varepsilon$, oppure due successioni come nella @prop:int-not-uniform.

1. $x^3$ su $[-2, 2]$.
2. $1/x^2$ su $(0, 1]$.
3. $x/(1 + x)$ su $[0, \infty)$.
4. $1/(1 + x^2)$ su $\mathbb{R}$.
:::

::: exercise exr:int-images {level=2}
1. Trova una funzione continua su $(0, 1)$ con immagine $[0, 1]$ e una con immagine $(0, 1]$.
2. Trova una funzione continua su $(0, 1)$ con immagine $\mathbb{R}$.
3. Spiega perché nessuna funzione continua su $[0, 1]$ ha immagine $(0, 1)$ o immagine $\mathbb{R}$.
:::

::: exercise exr:int-uniform-pieces {level=2}
1. Sia $f$ uniformemente continua su $[a, b]$ e su $[b, c]$. Dimostra che $f$ è uniformemente continua su $[a, c]$.
2. Sia $f$ continua su $[0, \infty)$ e uniformemente continua su $[1, \infty)$. Dimostra che $f$ è uniformemente continua su $[0, \infty)$.
3. Usa il punto 2 per dare una seconda dimostrazione che $\sqrt x$ è uniformemente continua su $[0, \infty)$.
:::

::: exercise exr:int-injective-path {level=3}
Questo esercizio fornisce una seconda dimostrazione della @prop:int-injective-monotone. Sia $f$ continua e iniettiva su un intervallo $I$, e siano $x < x'$ e $y < y'$ punti di $I$. Per $t \in [0, 1]$ poni
$$ g(t) = f\big((1 - t)x' + t y'\big) - f\big((1 - t)x + t y\big) . $$

1. Dimostra che $g$ è continua su $[0, 1]$ e non è mai nulla.
2. Deduci che $f(x') - f(x)$ e $f(y') - f(y)$ hanno lo stesso segno.
3. Concludi che $f$ è strettamente monotona.
:::

::: exercise exr:int-exactly-twice {level=3}
Dimostra che nessuna funzione continua $f : \mathbb{R} \to \mathbb{R}$ assume ogni valore reale esattamente due volte. Esiste una funzione continua che assume ogni valore esattamente tre volte?
:::

::: exercise exr:int-periodic {level=3}
Sia $f : \mathbb{R} \to \mathbb{R}$ continua con $f(x + 1) = f(x)$ per ogni $x$. Dimostra che $f$ è limitata, che ha un massimo e un minimo su $\mathbb{R}$, e che è uniformemente continua su $\mathbb{R}$.
:::

::: exercise exr:int-monotone-ivp {level=3}
Sia $f$ crescente su un intervallo $I$ e sia la sua immagine $f(I)$ un intervallo. Dimostra che $f$ è continua su $I$. Poi usa questo risultato per dare una seconda dimostrazione che l'inversa nel @thm:continuous-inverse è continua.
:::

::: exercise exr:int-uc-extension {level=3}
Sia $f$ uniformemente continua su un intervallo aperto limitato $(a, b)$.

1. Sia $x_n \to a$ con $x_n \in (a, b)$. Dimostra che $(f(x_n))$ è una successione di Cauchy e quindi converge per il @thm:cauchy-criterion.
2. Dimostra che il limite è lo stesso per tutte queste successioni, così che $\lim_{x \to a^+} f(x)$ esiste. Deduci che $f$ si estende a una funzione continua su $[a, b]$.
3. Deduci che una funzione continua su $(a, b)$ è uniformemente continua se e solo se si estende a una funzione continua su $[a, b]$. Usa questo risultato per mostrare di nuovo che $1/x$ non è uniformemente continua su $(0, 1)$.
:::

::: exercise exr:int-universal-chord {level=4 source=levy1934}
Sia $f$ continua su $[0, 1]$ con $f(0) = f(1)$.

1. Dimostra che per ogni $n \ge 1$ esiste $x \in [0, 1 - \tfrac1n]$ tale che $f(x + \tfrac1n) = f(x)$.
2. Sia $0 < h < 1$, dove $h$ non è della forma $1/n$. Con il $\sin$ del Capitolo 16, poni $f(x) = \sin^2(\pi x/h) - x \sin^2(\pi/h)$. Dimostra che $f(0) = f(1) = 0$, ma che $f(x + h) \ne f(x)$ per ogni $x \in [0, 1 - h]$.
:::

## Parliamone

- Un escursionista sale per un sentiero di montagna dalle 6 del mattino alle 6 di sera. Il giorno seguente scende per lo stesso sentiero nelle stesse ore, con un altro passo. Discuti con un compagno se esiste un punto del sentiero in cui l'escursionista passa alla stessa ora in entrambi i giorni, e individua la funzione per il @thm:intermediate-value.
- Continuità su $D$ e continuità uniforme su $D$ usano le stesse parole in ordine diverso. Scrivi entrambe le definizioni con i quantificatori e discuti quale scelta può dipendere da quale variabile in ciascun caso.
- Spiega a un amico, con la @fig:int-bisection, perché la bisezione trova sempre una radice quando si parte da un cambio di segno, e quanti passi servono per sei cifre decimali esatte.
- Un piccolo progetto: scrivi un programma che esegue la bisezione per $x^3 - 2x - 5$ su $[2, 3]$: è l'equazione che Newton usò come esempio del suo metodo, quello del Capitolo 13. Stampa il numero di passi per $\tau = 10^{-3}, 10^{-6}, 10^{-9}, 10^{-12}$ e confronta i risultati con l'@eq:int-bisection-steps. Poi prova una funzione come $(x - 1)^2$ che tocca l'asse senza cambio di segno, e descrivi che cosa va storto.
