---
title: Esercizi
source: content/S18-exponentials-and-logarithms/04-exponential-functions/exercises.md
source_hash: "6ae946c5"
translator: agent
reviewed_by: ""
---

::: exercise exr:expf-which {level=1}
Quali di queste funzioni sono funzioni esponenziali? Indica la base di ciascuna.

(a) $y = 7^x$ (b) $y = x^7$ (c) $y = \left(\frac{1}{3}\right)^x$ (d) $y = 2^{-x}$ (e) $y = \pi^x$ (f) $y = (-3)^x$ (g) $y = 1^x$
:::

::: exercise exr:expf-values {level=1}
Sia $f(x) = 4^x$. Calcola $f(-2)$, $f\left(-\frac{1}{2}\right)$, $f(0)$, $f\left(\frac{1}{2}\right)$ e $f\left(\frac{3}{2}\right)$. Poi dai gli stessi valori per $g(x) = \left(\frac{1}{4}\right)^x$ senza fare calcoli nuovi.
:::

::: exercise exr:expf-moves {level=1}
Indica l'asintoto, l'immagine e l'intercetta verticale di ciascun grafico.

(a) $y = 2^x + 3$ (b) $y = 5 - 3^x$ (c) $y = -2^{x + 1}$ (d) $y = \left(\frac{1}{2}\right)^x - 4$
:::

::: exercise exr:expf-through {level=1}
Trova la curva $y = a \cdot b^x$ passante per i due punti dati.

(a) $(0, 3)$ e $(2, 12)$ (b) $(1, 10)$ e $(3, 2.5)$ (c) $(-1, \frac{1}{2})$ e $(2, 32)$
:::

::: exercise exr:expf-percent {level=1}
Scrivi un modello esponenziale e indica il suo valore dopo 5 anni.

(a) Un prezzo di 400 aumenta del 4% all'anno. (b) Un lago con superficie di 50 $\text{km}^2$ si riduce del 6% all'anno.
:::

::: exercise exr:expf-tables {level=1}
Stabilisci se ogni tabella corrisponde a un modello lineare o esponenziale, e scrivi il modello.

| $t$ | 0 | 1 | 2 | 3 | 4 |
|---|---|---|---|---|---|
| $P$ | 80 | 60 | 45 | 33.75 | 25.3125 |
| $R$ | 80 | 65 | 50 | 35 | 20 |
:::

::: exercise exr:expf-shift {level=2}
(a) Scrivi $8 \cdot 2^x$ nella forma $2^{x + h}$. (b) Scrivi $3^{x - 2}$ nella forma $a \cdot 3^x$. (c) Dimostra che il grafico di $y = 4 \cdot 2^x$ è il grafico di $y = 2^x$ traslato di 2 unità a sinistra.
:::

::: exercise exr:expf-stretch {level=2}
(a) Dimostra che il grafico di $y = 9^x$ è il grafico di $y = 3^x$ compresso orizzontalmente del fattore 2. (b) Quale dilatazione orizzontale trasforma il grafico di $y = 2^x$ nel grafico di $y = 8^x$? (c) Quale lo trasforma nel grafico di $y = \sqrt{2}^{\,x}$?
:::

::: exercise exr:expf-gap {level=2}
(a) Usa la @prop:expf-left per trovare un numero intero $n$ tale che $2^x < 0.001$ per ogni $x \le -n$. Poi trova il più piccolo numero intero $n$ che va bene. (b) Usa la @prop:expf-left con base $\frac{10}{9}$ per trovare un numero intero $n$ tale che $0.9^x < 0.01$ per ogni $x \ge n$. Con una calcolatrice trova il più piccolo $n$ di questo tipo.
:::

::: exercise exr:expf-halving {level=2}
Usa la bisezione del @thm:expf-range per catturare la soluzione di $2^x = 10$ in un intervallo di ampiezza $\frac{1}{8}$. Parti da $[3, 4]$ e usa una calcolatrice per le potenze.
:::

::: exercise exr:expf-colony {level=2}
Una colonia ha 1200 cellule dopo 3 ore e 4800 cellule dopo 5 ore. Trova un modello esponenziale, il numero iniziale e il momento in cui la colonia ha 19 200 cellule.
:::

::: exercise exr:expf-cube {level=2}
Dimostra con una scala che $2^n > n^3$ per ogni numero intero $n \ge 10$.
:::

::: exercise exr:expf-paper {level=2}
Un foglio di carta è spesso 0.1 mm. Dopo $x$ pieghe è spesso $0.1 \cdot 2^x$ mm. Dopo quante pieghe è più spesso di 1 m? Più spesso di 100 km? La carta vera non si può piegare più di circa 7 o 8 volte. Quale parte del modello non funziona?
:::

::: exercise exr:expf-world {level=2}
Nel mondo c'erano circa 2.5 miliardi di persone nel 1950 e circa 5 miliardi nel 1987. Trova il modello esponenziale che passa per questi due dati, con $t$ in anni dopo il 1950. Che cosa prevede per il 2022? Il numero reale nel 2022 era di circa 8 miliardi. Che cosa ci dice questo sul modello?
:::

::: exercise exr:expf-three {level=3}
Siano $x_1$, $x_2 = x_1 + d$ e $x_3 = x_1 + 2d$ equidistanti, con $d \ne 0$, e siano $y_1$, $y_2$, $y_3$ positivi. Dimostra che una curva $y = a \cdot b^x$ passa per i tre punti $(x_i, y_i)$ esattamente quando $y_2^2 = y_1 y_3$.
:::

::: exercise exr:expf-near-four {level=3}
Dimostra che $2^x > x^2$ per ogni $x$ con $4.75 \le x \le 5$, senza calcolatrice. Usa $2^{4.75} = 16 \cdot 2^{3/4}$.
:::

::: exercise exr:expf-slow {level=3}
Trova un numero intero $N$ tale che $1.5^n > n^2$ per ogni numero intero $n \ge N$, e dimostralo con una scala.
:::

## Parliamone

1. Ben dice: «Il grafico di $2^x$ deve toccare l'asse $x$ da qualche parte molto a sinistra, perché si avvicina tantissimo». Come lo convinceresti che non è così?
2. Un quotidiano scrive che i prezzi delle case «crescono esponenzialmente». Quali dati ti servirebbero per verificare questa affermazione? Come si presenterebbe negli stessi dati una crescita lineare?
3. Progetto. Versa acqua calda in una tazza e misura la sua temperatura ogni 2 minuti per 30 minuti. Sottrai la temperatura della stanza a ogni valore. Le differenze seguono un modello esponenziale? Trova il suo fattore di decadimento per 2 minuti.
