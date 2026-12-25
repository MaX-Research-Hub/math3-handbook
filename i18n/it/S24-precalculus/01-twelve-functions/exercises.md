---
title: Esercizi
source: content/S24-precalculus/01-twelve-functions/exercises.md
source_hash: "d108e21b"
translator: agent
reviewed_by: ""
---

::: exercise exr:twf-sketch {level=1}
Su carta quadrettata, disegna a memoria i grafici delle dodici funzioni fondamentali, ciascuna sui propri assi. Indica almeno due punti esatti su ogni grafico. Poi confronta i tuoi schizzi con la @fig:twf-opening.
:::

::: exercise exr:twf-order {level=1}
Metti in ordine crescente i numeri $x$, $x^2$, $x^3$, $\sqrt{x}$ e $\frac{1}{x}$: (a) per $x = 0.5$, (b) per $x = 2$.
:::

::: exercise exr:twf-parity {level=1}
Stabilisci se ogni funzione è pari, dispari o nessuna delle due, e dimostra la tua risposta: (a) $x^4$, (b) $x^5 - x$, (c) $x^2 + x$, (d) $x \sin x$, (e) $e^x + e^{-x}$, (f) $|x|^3$.
:::

::: exercise exr:twf-domains {level=1}
Indica il dominio e l'immagine di (a) $\sqrt{x - 3}$, (b) $\ln(x + 2)$, (c) $\frac{1}{x - 1}$, (d) $e^x + 1$.
:::

::: exercise exr:twf-exp-log-values {level=1}
Calcola $e^{\ln 7}$ e $\ln(e^{-3})$. Poi risolvi le equazioni $e^{2x} = 9$ e $\ln x = 3$.
:::

::: exercise exr:twf-floor-values {level=1}
Calcola $\lfloor 7.5 \rfloor$, $\lfloor -7.5 \rfloor$, $\lfloor \sqrt{50} \rfloor$ e $\lfloor -e \rfloor$. Poi risolvi $\lfloor 2x \rfloor = 3$.
:::

::: exercise exr:twf-waves-values {level=2}
Indica l'ampiezza, il periodo e gli zeri di (a) $4 \sin \frac{x}{2}$, (b) $\cos \pi x$. Traccia entrambi i grafici per $0 \le x \le 4\pi$ e $0 \le x \le 4$.
:::

::: exercise exr:twf-logistic-values {level=2}
Calcola esattamente $L(\ln 3)$ e $L(-\ln 3)$, dove $L$ è la funzione logistica. Verifica la @prop:twf-logistic con questi due valori.
:::

::: exercise exr:twf-news {level=2}
In un villaggio di 500 abitanti, quattro persone conoscono una notizia all'inizio. Un modello per il numero di persone che la conoscono dopo $t$ ore è $N(t) = \frac{500}{1 + 124 e^{-t}}$. Verifica che $N(0) = 4$. Dopo quante ore metà delle persone conosce la notizia? A quale valore tende $N(t)$?
:::

::: exercise exr:twf-power-four {level=2}
Dimostra che $x^4 < x^3$ per $0 < x < 1$. Per quali numeri reali $x$ vale $x^4 > x^3$?
:::

::: exercise exr:twf-unbounded {level=2}
Dimostra che $\sqrt{x}$ non è limitata superiormente e che $\frac{1}{x}$ non è né limitata superiormente né limitata inferiormente.
:::

::: exercise exr:twf-bounded-sum {level=2}
La funzione $\sin x + \cos x$ è limitata? E la funzione $x \sin x$? Dimostra le tue risposte.
:::

::: exercise exr:twf-name {level=2}
Indica la funzione fondamentale con le proprietà date. (a) È definita per ogni $x$, è dispari ed è limitata. (b) Il suo dominio è $x > 0$ e la sua immagine è l'insieme dei numeri reali. (c) La sua immagine è l'insieme dei numeri interi. (d) Non è mai nulla e la sua immagine è $y > 0$.
:::

::: exercise exr:twf-logistic-inverse {level=3}
Sia $0 < y < 1$. Risolvi l'equazione $L(x) = y$ rispetto a $x$. Dimostra che l'inversa della funzione logistica è $\ln \frac{y}{1 - y}$ e indica il suo dominio e la sua immagine.
:::

::: exercise exr:twf-ceiling {level=3}
La parte intera superiore $\lceil x \rceil$ di un numero reale $x$ è il più piccolo intero maggiore o uguale a $x$. (a) Dimostra che $\lceil x \rceil = -\lfloor -x \rfloor$. (b) Dimostra che il prezzo della lettera dell'@ex:twf-postage è $1.20 \lceil \frac{w}{20} \rceil$ euro per ogni peso $w > 0$, inclusi i multipli di 20.
:::

::: exercise exr:twf-frac-part {level=3}
La parte frazionaria di $x$ è $x - \lfloor x \rfloor$. Traccia il suo grafico per $-2 \le x \le 3$. Indica la sua immagine, dimostra che è periodica di periodo 1 e stabilisci se è limitata.
:::

::: exercise exr:twf-sin-x {level=3}
Dimostra che $|\sin x| \le |x|$ per ogni numero reale $x$.
:::

::: exercise exr:twf-hermite {level=4}
Dimostra che $\lfloor 2x \rfloor = \lfloor x \rfloor + \left\lfloor x + \frac{1}{2} \right\rfloor$ per ogni numero reale $x$.
:::

::: exercise exr:twf-reciprocal-close {level=4}
Trova i punti del grafico di $y = \frac{1}{x}$ più vicini all'origine e dimostra che nessun altro punto è altrettanto vicino.
:::

## Parliamone

1. Quali delle dodici funzioni fondamentali terresti, se potessi tenerne solo tre? Spiega quali delle altre potresti costruire a partire da quelle tre, usando gli strumenti del Capitolo 2.
2. La funzione logistica descrive una voce che si diffonde, le vendite di un telefono e una malattia in una città. Trova un altro processo che cresce e poi si arresta. Qual è il suo tetto? In che cosa sbaglierebbe il modello?
3. Un amico dice che calcolare la parte intera vuol dire tagliare i decimali. Trova i numeri per cui il tuo amico ha ragione e spiega la differenza con un disegno.

Progetto: Raccogli tre grafici da giornali, siti web o libri di altre materie. Per ogni grafico, stabilisci a quale delle dodici funzioni fondamentali assomiglia la sua forma, ed elenca le proprietà che hai usato: zeri, simmetria, limitatezza e comportamento agli estremi. Poi descrivi un aspetto in cui il grafico reale si differenzia dalla funzione fondamentale e spiega perché.
