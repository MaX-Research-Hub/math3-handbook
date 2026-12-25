---
title: Esercizi
source: content/S24-precalculus/09-secant-slopes/exercises.md
source_hash: "92fa1aed"
translator: agent
reviewed_by: ""
---

::: exercise exr:sec-rates {level=1}
Trova il tasso medio di variazione: (a) di $f(x) = x^2 - 4x$ tra 0 e 2, e tra 1 e 4; (b) di $g(x) = \sqrt x$ tra 1 e 9; (c) di $\sin x$ tra 0 e $\frac{\pi}{2}$.
:::

::: exercise exr:sec-units {level=1}
Un'automobile parte da casa. Dopo 10, 25 e 40 minuti si trova a 6, 21 e 30 km da casa. Trova la sua velocità media in km/h per ciascuno dei tre tratti e per il viaggio intero.
:::

::: exercise exr:sec-cube-table {level=1}
Dimostra che la pendenza della retta secante di $y = x^3$ in $(1, 1)$ con passo $h \ne 0$ è $3 + 3h + h^2$. Costruisci una tabella per $h = \pm 0.1$ e $\pm 0.01$ e trova la pendenza.
:::

::: exercise exr:sec-polys {level=1}
Trova la pendenza del grafico di $f(x) = 2x^3 - 5x + 1$ in $x = 0$, $1$ e $2$, e la retta tangente nel punto con $x = 1$.
:::

::: exercise exr:sec-train {level=1}
Un treno percorre 60 km a 80 km/h e i 60 km successivi a 120 km/h. Trova la sua velocità media sui 120 km. Perché non è 100 km/h?
:::

::: exercise exr:sec-reciprocal-square {level=2}
Semplifica la pendenza della retta secante di $y = \frac{1}{x^2}$ in $x = a \ne 0$, e dimostra che la pendenza lì è $-\frac{2}{a^3}$. Questo è coerente con la regola $n a^{n-1}$?
:::

::: exercise exr:sec-root-tangent {level=2}
Trova la retta tangente a $y = \sqrt x$ nel punto $(4, 2)$. Usala per stimare $\sqrt{4.1}$ e confronta il risultato con una calcolatrice.
:::

::: exercise exr:sec-e-tangent {level=2}
Trova le rette tangenti a $y = e^x$ in $(0, 1)$ e in $(1, e)$. Dimostra che la seconda passa per l'origine.
:::

::: exercise exr:sec-sin-cos {level=2}
Trova la funzione pendenza di $f(x) = \sin x + \cos x$. Trova i suoi zeri in $[0, 2\pi]$, e stabilisci quali sono massimi e quali minimi di $f$.
:::

::: exercise exr:sec-sketch {level=2}
Disegna a mano le funzioni pendenza di (a) $|x|$; (b) $\sqrt x$ per $x > 0$; (c) una strada che sale in modo costante, diventa piana in cima a una collina in $x = 3$, e poi scende sempre più ripida.
:::

::: exercise exr:sec-chord-midpoint {level=2}
Dimostra che la secante di $y = x^2$ tra $x = a$ e $x = b$ ha la stessa pendenza della tangente nel punto medio $x = \frac{a + b}{2}$. Dimostra lo stesso per ogni parabola $y = px^2 + qx + r$.
:::

::: exercise exr:sec-ball {level=2}
Una palla viene lanciata verticalmente verso l'alto. Dopo $t$ secondi ha altezza $y = 20t - 5t^2$ metri. Trova la sua velocità in $t = 1$ e $t = 3$, l'istante in cui è più in alto, l'altezza massima, e la sua velocità quando tocca terra.
:::

::: exercise exr:sec-symmetric {level=2}
Il quoziente simmetrico è $\frac{f(a + h) - f(a - h)}{2h}$. Dimostra che è la media delle pendenze delle rette secanti relative ai passi $h$ e $-h$. Calcolalo per $x^2$ e per $x^3$. Poi usa la tabella della @sec:sec-exp-sin per calcolarlo per $2^x$ in 0 con $h = 0.1$ e $0.01$, e confronta con $\ln 2 = 0.693\,147$.
:::

::: exercise exr:sec-factor {level=3}
Verifica che $b^n - a^n = (b - a)\left(b^{n-1} + b^{n-2} a + \dots + a^{n-1}\right)$. Usa questa formula per dimostrare il @thm:sec-power senza il teorema del binomio. Poi dimostra che $n a^{n-1} < \frac{b^n - a^n}{b - a} < n b^{n-1}$ per $0 < a < b$ e $n \ge 2$.
:::

::: exercise exr:sec-tan {level=3}
Dimostra che il grafico di $\tan x$ ha pendenza $\frac{1}{\cos^2 a}$ in ogni punto $a$ con $\cos a \ne 0$. Qual è la sua pendenza nell'origine?
:::

::: exercise exr:sec-hyperbola-triangle {level=3}
Sia $a > 0$. La tangente a $y = \frac1x$ in $\left(a, \frac1a\right)$ forma un triangolo con i due assi. Dimostra che la sua area è 2 per ogni $a$, e che il punto di contatto è il punto medio del lato sulla tangente.
:::

::: exercise exr:sec-fermat {level=3}
Fermat trovò il prodotto massimo $x(10 - x)$ in questo modo: scrisse $\frac{f(x + e) - f(x)}{e}$, semplificò, e poi pose $e = 0$. Fai lo stesso, e trova $x$. Poi trova la lattina più economica della @sec:ieq-optimize, di volume 1000 cm$^3$, dallo zero della funzione pendenza di $S(r) = 2\pi r^2 + \frac{2000}{r}$.
:::

::: exercise exr:sec-cube-root {level=4}
Sia $f(x) = \sqrt[3]{x}$, definita per tutti i numeri reali. Dimostra che il suo grafico ha pendenza $\frac{1}{3\sqrt[3]{a^2}}$ in ogni $a \ne 0$, e che nell'origine non ha pendenza. Questo è coerente con la regola $n a^{n-1}$?
:::

::: exercise exr:sec-product {level=4}
Supponiamo che i grafici di $f$ e $g$ abbiano pendenze $p$ e $q$ in $a$. Dimostra che $f(a + h_n) \to f(a)$ ogni volta che $h_n \to 0$, e che il grafico di $fg$ ha pendenza $f(a)\,q + g(a)\,p$ in $a$. Usa questo per trovare le funzioni pendenza di $x \sin x$ e $x e^x$, e il minimo di $x e^x$.
:::

## Parliamone

1. In un istante un'automobile in moto non percorre alcuna distanza. Come può avere una velocità in un istante? Confronta questo paradosso, che risale a Zenone, con la @def:sec-slope.
2. La tangente a una curva è la stessa cosa di una retta che incontra la curva una sola volta? Verifica l'idea su $y = x^3$ in $(1, 1)$, la cui tangente $y = 3x - 2$ incontra di nuovo la curva, e sulla retta verticale $x = 1$, che incontra $y = x^2$ una sola volta.
3. Un compagno calcola $\frac{2^h - 1}{h}$ su una calcolatrice con $h = 10^{-15}$ e ottiene una risposta sbagliata, oppure 0. Perché un passo può essere troppo piccolo per una calcolatrice, se nella definizione $h$ può avvicinarsi a 0 quanto si vuole?

Progetto: Trova, con un foglio di calcolo, la base $b$ per cui il grafico di $b^x$ ha pendenza 1 in $(0, 1)$. Calcola $\frac{b^h - 1}{h}$ con $h = \pm 0.0001$ per $b = 2$ e $b = 3$, poi per il punto medio dell'intervallo delle basi, e continua a dimezzare l'intervallo, come nella bisezione del Capitolo 8. Fermati quando l'intervallo ha lunghezza $0.001$. Confronta la tua base con $e = 2.718\,28\ldots$ e spiega la risposta con il @thm:sec-exp e il @cor:sec-base.
