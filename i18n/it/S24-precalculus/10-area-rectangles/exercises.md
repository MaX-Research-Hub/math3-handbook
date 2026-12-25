---
title: Esercizi
source: content/S24-precalculus/10-area-rectangles/exercises.md
source_hash: "abf60f72"
translator: agent
reviewed_by: ""
---

::: exercise exr:are-four-sums {level=1}
Per $f(x) = x^2 + 1$ su $[0, 2]$ con $n = 4$ strisce, calcola $L_4$, $R_4$, $M_4$ e $T_4$. Quali di queste sono minori dell'area e quali maggiori?
:::

::: exercise exr:are-line {level=1}
Dimostra che le somme destra e sinistra di $f(x) = x$ su $[0, b]$ con $n$ strisce sono $R_n = \frac{b^2}{2}\left(1 + \frac1n\right)$ e $L_n = \frac{b^2}{2}\left(1 - \frac1n\right)$, e trova il loro limite comune. Confrontalo con l'area del triangolo sotto la retta.
:::

::: exercise exr:are-how-many {level=1}
Quante strisce servono perché lo scarto tra le somme sinistra e destra sia al massimo $0.001$ per (a) $e^x$ su $[0, 1]$; (b) $\frac1x$ su $[1, 10]$; (c) $x^3$ su $[1, 2]$?
:::

::: exercise exr:are-areas {level=1}
Trova le aree esatte: (a) sotto $x^2$ da 0 a 6; (b) sotto $x^3$ da 0 a 2; (c) tra la retta $y = x$ e la parabola $y = x^2$; (d) sotto $3x^2 + 2$ da 0 a 1. Per il punto (d), confronta le somme di $3x^2 + 2$ con le somme di $x^2$.
:::

::: exercise exr:are-segment {level=1}
Trova l'area del segmento parabolico staccato da $y = x^2$ con (a) la retta $y = x + 2$; (b) la retta $y = 4$.
:::

::: exercise exr:are-braking {level=2}
Un'auto frena e la sua velocità viene registrata ogni 2 secondi: 30, 26, 20, 12 e 0 m/s a $t = 0, 2, 4, 6, 8$. Dai una stima per difetto e una per eccesso dello spazio di frenata, e una stima con la somma dei trapezi. Perché le prime due sono sicure?
:::

::: exercise exr:are-negative {level=2}
Dimostra che l'area sotto $x^2$ da $a$ a $b$ è $\frac{b^3 - a^3}{3}$ quando $a < 0 < b$ e quando $a < b \le 0$. Usa la simmetria della parabola.
:::

::: exercise exr:are-sqrt-exact {level=2}
Dimostra che l'area sotto $\sqrt x$ da 0 a 4 è $\frac{16}{3}$. La regione sotto il grafico e la regione tra il grafico e l'asse $y$ riempiono insieme un rettangolo, e la seconda regione è la regione sotto la parabola $x = y^2$, vista di lato.
:::

::: exercise exr:are-signed-cube {level=2}
Trova l'area con segno tra il grafico di $x^3$ e l'asse $x$ da $-1$ a $2$, e l'area totale. Verifica che l'area con segno sia uguale a $\frac{2^4 - (-1)^4}{4}$.
:::

::: exercise exr:are-sketch {level=2}
Sia $A$ la funzione area di $f(t) = 2 - t$ a partire da 0. Trova $A(x)$ per $0 \le x \le 4$ usando le aree dei triangoli, e disegna il suo grafico. Dove $A$ cresce, dove decresce e dove è massima? Spiegalo con il segno di $f$.
:::

::: exercise exr:are-simpson {level=3}
Per una singola striscia su $[0, b]$, la regola di Simpson $\frac{2M_1 + T_1}{3}$ è $\frac{b}{6}\left(f(0) + 4f\left(\frac b2\right) + f(b)\right)$. Dimostra che dà l'area esatta per $f = 1$, $x$, $x^2$ e $x^3$. Deduci che è esatta per ogni polinomio di terzo grado $px^3 + qx^2 + rx + s$ positivo su $[0, b]$.
:::

::: exercise exr:are-fourth {level=3}
Usa la formula $\sum_{k=1}^{n} k^4 = \frac{n(n + 1)(2n + 1)(3n^2 + 3n - 1)}{30}$ per dimostrare che l'area sotto $x^4$ da 0 a $b$ è $\frac{b^5}{5}$. Confronta con l'@ex:are-fourth-power.
:::

::: exercise exr:are-log3 {level=3}
Calcola $M_4$ e $T_4$ per $\frac1x$ su $[1, 3]$, e dimostra che $\ln 3$ è compreso tra i due valori. Poi usa la @prop:are-stretch per dimostrare che l'area sotto $\frac1x$ da 1 a 9 è il doppio dell'area da 1 a 3.
:::

::: exercise exr:are-harmonic {level=3}
Confronta la somma $H_n = 1 + \frac12 + \dots + \frac1n$ con rettangoli di larghezza 1 sotto e sopra $\frac1x$, e dimostra che
$$ \ln(n + 1) < H_n \le 1 + \ln n. $$
Deduci che $H_n \to \infty$, e stima $H_{1000}$.
:::

::: exercise exr:are-circle {level=4}
Il quarto di cerchio di raggio 1 nel primo quadrante è la regione sotto $y = \sqrt{1 - x^2}$ da 0 a 1, di area $\frac{\pi}{4}$. Calcola $L_4$ e $R_4$ e deduci due stime per $\pi$. Secondo la @prop:are-gap, quante strisce servono per avere $\pi$ con un errore di al massimo $0.01$? Spiega perché la somma dei punti medi fa meglio.
:::

::: exercise exr:are-exp {level=4}
Dimostra che la somma destra di $e^t$ su $[0, 1]$ con $n$ strisce è
$$ R_n = (e - 1) \cdot \frac{h\,e^h}{e^h - 1}, \qquad h = \frac{1}{n}, $$
usando la somma di una serie geometrica (@thm:gsm-sum). Usa la @prop:enum-chord per dimostrare che $R_n \to e - 1$. Gli stessi passi mostrano che l'area sotto $e^t$ da 0 a $x$ è $e^x - 1$. Qual è la pendenza di questa funzione area in $x$?
:::

## Parliamone

1. Un amico dice: «L'area sotto una curva è una somma di infiniti rettangoli di larghezza zero.» Che cosa c'è di giusto in questa frase, e che cosa non va? Come dice la stessa cosa questo capitolo, senza larghezze zero?
2. Il contachilometri di un'auto mostra la distanza percorsa. Potrebbe mostrare invece la variazione di posizione? Che cosa mostrerebbe dopo un tragitto di andata e ritorno?
3. Quando sceglieresti la somma dei trapezi e quando la somma dei punti medi? Pensa a una funzione data da una tabella di misure.

Progetto: Scegli una forma curva da una mappa o da una fotografia, come un lago o una foglia, e disegnala su carta quadrettata. Stima la sua area in quattro modi: contando i quadratini, con le somme sinistra e destra in una direzione, con la somma dei trapezi e con la somma dei punti medi. Raddoppia il numero di strisce e ripeti. Prepara una tabella delle stime e spiega quale metodo si avvicina più in fretta e perché.
