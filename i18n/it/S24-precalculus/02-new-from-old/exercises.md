---
title: Esercizi
source: content/S24-precalculus/02-new-from-old/exercises.md
source_hash: "93c0d444"
translator: agent
reviewed_by: ""
---

::: exercise exr:nfo-domain-sum {level=1}
Trova il dominio di (a) $\sqrt{x - 1} + \ln (5 - x)$, (b) $\frac{1}{x} \cdot \sqrt{x + 4}$, (c) $e^x \ln x$.
:::

::: exercise exr:nfo-parity {level=1}
Ogni funzione è pari, dispari o nessuna delle due? (a) $x^2 \sin x$, (b) $x + x^3$, (c) $e^x + e^{-x}$, (d) $x \cos x + 1$, (e) $\frac{\sin x}{x}$.
:::

::: exercise exr:nfo-cancel {level=1}
Semplifica $\frac{x^2 + x - 6}{x - 2}$ e disegna il suo grafico. Dove si trova il buco?
:::

::: exercise exr:nfo-chains {level=1}
Scrivi ogni funzione come catena di funzioni semplici: (a) $(3x + 1)^5$, (b) $e^{\cos x}$, (c) $\ln (1 + x^2)$, (d) $\frac{1}{\sqrt{x - 2}}$.
:::

::: exercise exr:nfo-compose-pair {level=1}
Siano $f(x) = x + 3$ e $g(x) = \sqrt{x}$. Trova $f(g(x))$ e $g(f(x))$ con i rispettivi domini.
:::

::: exercise exr:nfo-shift-read {level=1}
Descrivi come si ottiene il grafico di $y = -2(x - 1)^3 + 4$ dal grafico di $y = x^3$. Dove va il punto $(0, 0)$? E il punto $(1, 1)$?
:::

::: exercise exr:nfo-damped-cos {level=2}
Disegna $y = e^{-x} \cos 2x$ per $0 \le x \le 2\pi$ dentro il suo inviluppo. Dove tocca l'inviluppo superiore e dove quello inferiore?
:::

::: exercise exr:nfo-sign-chart {level=2}
Trova dove $\frac{x^2 - 1}{x^2 - 4x}$ è positivo, negativo e nullo, e indica gli asintoti verticali.
:::

::: exercise exr:nfo-hole-asymptote {level=2}
Trova i buchi e gli asintoti verticali di $\frac{x^2 - 3x + 2}{x^2 - 1}$.
:::

::: exercise exr:nfo-tan-ratio {level=2}
Dimostra con il @thm:nfo-sinc che $\frac{\tan x}{x} > 1$ per $0 < |x| < \frac{\pi}{2}$. Costruisci una tabella per $x = 0.5$, $0.1$ e $0.01$. A quale valore si avvicina $\frac{\tan x}{x}$ vicino a 0?
:::

::: exercise exr:nfo-domain-hard {level=2}
Trova il dominio di (a) $\frac{\sqrt{4 - x^2}}{\ln (x + 1)}$, (b) $\ln (e^x - 2)$, (c) $\sqrt{x - \lfloor x \rfloor}$.
:::

::: exercise exr:nfo-riders {level=2}
Un nuovo gioco ha $N(t) = \dfrac{500}{1 + e^{-0.3(t - 20)}}$ mila giocatori $t$ giorni dopo il lancio. Trova il numero massimo di giocatori, il giorno in cui ne ha metà del massimo e il numero di giocatori nel giorno del lancio.
:::

::: exercise exr:nfo-abs-sin {level=2}
Disegna $|\sin x|$ e $\sin |x|$ per $-2\pi \le x \le 2\pi$. Quale delle due è periodica e con quale periodo?
:::

::: exercise exr:nfo-compose-parity {level=2}
Dimostra: se $g$ è pari, allora $f \circ g$ è pari per ogni $f$. Se $f$ e $g$ sono entrambe dispari, allora $f \circ g$ è dispari. Usa questo risultato per stabilire la parità di $e^{-x^2}$ e $\sin (x^3)$.
:::

::: exercise exr:nfo-wave-fit {level=3}
Trova numeri $a > 0$, $b > 0$, $c$ e $d$ tali che $y = a \sin (b(x - c)) + d$ abbia valore massimo 5, valore minimo 1, periodo 4 e un massimo in $x = 1$.
:::

::: exercise exr:nfo-cos-ratio {level=3}
Usa $1 - \cos x = 2 \sin^2 \frac{x}{2}$ e il @thm:nfo-sinc per spiegare perché $\frac{1 - \cos x}{x^2}$ si avvicina a $\frac{1}{2}$ quando $x$ si avvicina a 0.
:::

::: exercise exr:nfo-two-roots {level=3}
Trova il dominio di $\sqrt{\sin x} + \sqrt{-\sin x}$. Com'è fatto il grafico di questa funzione?
:::

::: exercise exr:nfo-x-plus-sin {level=4}
Dimostra che $x + \sin x$ è crescente su tutta la retta reale. Usa $\sin a - \sin b = 2 \cos \frac{a + b}{2} \sin \frac{a - b}{2}$ e il @thm:nfo-sinc.
:::

## Parliamone

1. Un amico dice: «Il grafico di $f + g$ è la sovrapposizione dei due grafici.» Che cosa c'è di sbagliato in questa affermazione e come spiegheresti la somma di due funzioni con un disegno?
2. La tabella di $\frac{\sin x}{x}$ vicino a 0 suggerisce il valore 1, e il @thm:nfo-sinc lo dimostra. Una tabella può mai trarre in inganno? Prova con $\sin \left(\frac{\pi}{x}\right)$ per $x = 0.1$, $0.01$ e $0.001$.
3. Qual è più facile da disegnare a partire dai grafici di $f$ e $g$: la somma, il prodotto, il quoziente o la composizione? Spiega con un esempio.

Progetto: Scegli una quantità che cresce e poi si stabilizza, come l'altezza di un girasole durante l'estate o il numero di persone che hanno sentito una notizia. Raccogli o trova circa dieci valori. Traccia il grafico e scegli $a$, $b$ e $c$ in $\frac{a}{1 + e^{-b(t - c)}}$ in modo che la curva passi vicino ai tuoi punti. Spiega come hai scelto ogni numero.
