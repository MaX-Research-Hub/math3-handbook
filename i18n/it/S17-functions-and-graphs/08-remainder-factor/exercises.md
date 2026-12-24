---
title: Esercizi
source: content/S17-functions-and-graphs/08-remainder-factor/exercises.md
source_hash: "a01a46e9"
translator: agent
reviewed_by: ""
---

::: exercise exr:rft-remainder-basic {level=1}
Trova il resto senza eseguire la divisione.

(a) $x^3 - 2x + 5$ per $x - 2$ (b) $x^3 - 2x + 5$ per $x + 1$ (c) $x^4 + x^3 + x^2 + x + 1$ per $x - 1$ (d) $2x^3 - x + 4$ per $2x - 1$
:::

::: exercise exr:rft-factor-check {level=1}
Sia $p(x) = x^3 - 3x + 2$.

(a) Calcola $p(1)$, $p(-1)$, $p(2)$ e $p(-2)$.

(b) Quali tra $x - 1$, $x + 1$, $x - 2$ e $x + 2$ sono fattori di $p$?

(c) Scomponi $p$ in fattori irriducibili.
:::

::: exercise exr:rft-root-count {level=1}
(a) Un polinomio di grado 4 può avere cinque radici diverse? Spiega.

(b) Indica un polinomio di grado 3 con esattamente una radice, e un polinomio di grado 4 con esattamente due radici.

(c) Un polinomio $p$ è 0 oppure ha grado al massimo 2, e $p(1) = p(2) = p(5) = 0$. Che cos'è $p$?
:::

::: exercise exr:rft-compare {level=1}
Trova i numeri $a$, $b$ e $c$ tali che $a(x - 1)^2 + b(x - 1) + c = 3x^2 - 5x + 3$ per ogni $x$. Verifica la risposta in $x = 2$.
:::

::: exercise exr:rft-factor-cubic {level=1}
Scomponi in fattori $x^3 + 2x^2 - 5x - 6$. Suggerimento: prova i numeri $\pm 1$ e $\pm 2$.
:::

::: exercise exr:rft-interpolate-line {level=1}
Trova il polinomio interpolante.

(a) Per i punti $(0, 0)$, $(1, 1)$ e $(2, 4)$.

(b) Per i punti $(1, 2)$, $(2, 5)$ e $(3, 10)$.
:::

::: exercise exr:rft-find-k {level=2}
(a) Il polinomio $x^3 + kx^2 - x + 2$ lascia resto 4 nella divisione per $x + 2$. Trova $k$.

(b) Per quali valori di $k$ il polinomio $x - 1$ è un fattore di $x^3 + kx^2 - x + 2$?
:::

::: exercise exr:rft-two-unknowns {level=2}
Il polinomio $x^3 + ax^2 + bx - 6$ è divisibile sia per $x - 1$ sia per $x + 2$. Trova $a$ e $b$, e scomponi il polinomio in fattori irriducibili.
:::

::: exercise exr:rft-two-remainders {level=2}
Un polinomio $p$ lascia resto 2 nella divisione per $x - 1$ e resto $-1$ nella divisione per $x + 2$. Trova il suo resto nella divisione per $(x - 1)(x + 2)$.
:::

::: exercise exr:rft-powers {level=2}
(a) Dimostra che $x + 1$ è un fattore di $x^5 + 1$, e trova il quoziente.

(b) $x + 1$ è un fattore di $x^6 + 1$? Spiega.

(c) Dimostra che $8^n - 1$ è divisibile per 7 per ogni numero intero $n \ge 1$. Suggerimento: $x^n - 1 = (x - 1)\,q(x)$, e usa la @prop:pdiv-integer.
:::

::: exercise exr:rft-horizontal {level=2}
Sia $p(x) = x^3 - 3x$.

(a) Trova i punti in cui la retta $y = 0$ incontra il grafico di $p$.

(b) Dimostra che $x^3 - 3x - 2 = (x + 1)^2(x - 2)$. Quante volte la retta $y = 2$ incontra il grafico?

(c) Spiega perché nessuna retta orizzontale incontra il grafico quattro volte.
:::

::: exercise exr:rft-shift-form {level=2}
Scrivi $x^3 - 2x + 1$ in potenze di $x - 1$, cioè come $a(x - 1)^3 + b(x - 1)^2 + c(x - 1) + d$. Che cosa ti dice il numero $d$ sul fattore $x - 1$?
:::

::: exercise exr:rft-partial {level=2}
(a) Trova $A$ e $B$ tali che $\dfrac{2}{x^2 - 1} = \dfrac{A}{x - 1} + \dfrac{B}{x + 1}$ per ogni $x \ne 1, -1$.

(b) Usa il punto (a) per calcolare $\dfrac{2}{2^2 - 1} + \dfrac{2}{3^2 - 1} + \cdots + \dfrac{2}{10^2 - 1}$.
:::

::: exercise exr:rft-sequence {level=2}
Una successione inizia con $2, 5, 10, 17, 26$, per le posizioni $n = 1, 2, 3, 4, 5$.

(a) Trova il polinomio di grado al massimo 2 passante per i primi tre punti $(1, 2)$, $(2, 5)$ e $(3, 10)$.

(b) Si adatta anche agli altri due termini?

(c) Indica un secondo polinomio che si adatti a tutti e cinque i termini e dia un sesto termine diverso.
:::

::: exercise exr:rft-sum-coefficients {level=3}
(a) Dimostra che la somma dei coefficienti di un polinomio $p$ è $p(1)$.

(b) Sia $p(x) = \left(x^2 - x + 1\right)^{10}$. Trova la somma di tutti i suoi coefficienti, e la somma dei coefficienti delle potenze pari $x^0, x^2, x^4, \ldots$.
:::

::: exercise exr:rft-three-values {level=3}
Un polinomio $p$ di grado 3 ha coefficiente direttore 1, e $p(1) = 1$, $p(2) = 2$, $p(3) = 3$. Trova $p(4)$.
:::

::: exercise exr:rft-periodic {level=3}
Un polinomio $p$ soddisfa $p(x + 1) = p(x)$ per ogni numero $x$. Dimostra che $p$ è costante.
:::

::: exercise exr:rft-big-remainder {level=3}
Trova il resto di $x^{100}$ nella divisione per $x^2 - 3x + 2$.
:::

::: exercise exr:rft-no-quadratic {level=3}
Dimostra che nessun polinomio di grado al massimo 2 passa per i quattro punti $(0, 0)$, $(1, 1)$, $(2, 4)$ e $(3, 10)$. Poi trova il polinomio interpolante per questi quattro punti.
:::

::: exercise exr:rft-girard {level=4 source=oconnor2010}
Nel 1629 Albert Girard scrisse dell'equazione $x^4 = 4x^3 + 7x^2 - 34x + 24$, con le quattro radici 1, 2, $-3$ e 4.

(a) Dimostra che i quattro numeri sono radici, e scrivi $x^4 - 4x^3 - 7x^2 + 34x - 24$ come prodotto di quattro fattori di grado 1. Perché non esistono altre radici?

(b) Calcola la somma delle radici, la somma dei prodotti di due radici, la somma dei prodotti di tre radici, e il prodotto di tutte e quattro le radici. Confronta con i coefficienti.

(c) Dimostra questa regolarità per ogni polinomio $(x - a)(x - b)(x - c)(x - d)$.
:::

## Parliamone

1. Un tuo amico dice: «Per trovare un resto, sostituisco la radice del divisore nel polinomio.» Quando è corretto e quando non basta?
2. Il teorema del resto e il teorema di Ruffini: quale dei due è un caso particolare dell'altro? Spiega con parole tue.
3. Una macchina ti dà i valori di un polinomio segreto di grado al massimo 5. Quanti valori ti servono per determinare il polinomio? Perché meno valori non bastano?
4. Progetto: Segna $n$ punti su una circonferenza e unisci ogni coppia con un segmento, in modo che non ci siano tre segmenti che si incontrano in uno stesso punto interno. Conta le parti del disco per $n = 1, 2, 3, 4, 5$, e poi per $n = 6$. Confronta con il @pit:rft-next-term.
