---
title: Esercizi
source: content/S23-vectors-and-complex-numbers/11-every-polynomial/exercises.md
source_hash: "d9be992d"
translator: agent
reviewed_by: ""
---

::: exercise exr:fta-degree {level=1}
Indica il grado, il coefficiente direttore e il termine noto di ciascun polinomio.

(a) $3z^4 - iz + 2$ (b) $(z - i)^3$ (c) $(1 + i)z^2 - (1 + i)z^2 + 5z - 1$ (d) $(2z + i)(iz - 1)$
:::

::: exercise exr:fta-is-root {level=1}
Stabilisci se il numero è radice del polinomio.

(a) $i$ e $z^3 - z^2 + z - 1$ (b) $1 + i$ e $z^2 - 2z + 2$ (c) $-1 + i$ e $z^2 + 2z - 2$ (d) $2i$ e $z^4 - 16$
:::

::: exercise exr:fta-factor {level=1}
Scrivi ciascun polinomio come prodotto di fattori di grado $1$.

(a) $z^2 + 9$ (b) $z^2 - 4z + 5$ (c) $z^4 - 16$ (d) $z^3 + z^2 + z + 1$
:::

::: exercise exr:fta-conjugate-given {level=1}
Il numero $1 + 2i$ è radice di $z^3 - 3z^2 + 7z - 5$. Senza fare calcoli, indica un'altra radice. Poi trova la terza radice usando la somma delle radici.
:::

::: exercise exr:fta-sum-product {level=1}
Indica la somma e il prodotto delle radici di ciascun polinomio.

(a) $z^2 - (3 + i)z + 4$ (b) $2z^3 - 4z^2 + iz + 6$ (c) $z^5 - 1$
:::

::: exercise exr:fta-build-roots {level=2}
Trova un polinomio con coefficiente direttore $1$ e con le radici date, e sviluppalo.

(a) $2$, $i$ e $-i$ (b) $i$ e $2 + i$ (c) il grado più piccolo, coefficienti reali, e le radici $3i$ e $1$
:::

::: exercise exr:fta-multiplicity {level=2}
Dimostra che $1$ è radice di $z^3 - 3z + 2$, e scrivi il polinomio come prodotto di fattori di grado $1$. Indica la molteplicità di ogni radice, e verifica che la somma delle radici, contate con la loro molteplicità, sia $0$.
:::

::: exercise exr:fta-real-sixth {level=2}
Scrivi $x^6 - 1$ come prodotto di fattori reali di grado $1$ e $2$, come nel @cor:fta-real-factors. Usa le radici seste dell'unità.
:::

::: exercise exr:fta-odd {level=2}
(a) Dai un polinomio di grado $4$ a coefficienti reali senza radici reali.

(b) Spiega perché un polinomio di grado $5$ a coefficienti reali ha $1$, $3$ o $5$ radici reali, contate con la loro molteplicità.
:::

::: exercise exr:fta-symmetric {level=2}
Siano $z_1, z_2, z_3$ le radici di $z^3 - 2z^2 + 3z - 4$. Calcola $z_1 + z_2 + z_3$, $z_1 z_2 + z_1 z_3 + z_2 z_3$, $z_1 z_2 z_3$ e $z_1^2 + z_2^2 + z_3^2$. Perché l'ultima risposta mostra che non tutte le radici sono reali?
:::

::: exercise exr:fta-two-circles {level=2}
Sia $p(z) = z^2 + 2$. Usa il @lem:fta-small e il @lem:fta-large per trovare i numeri di avvolgimento delle immagini di $|z| = 1$ e di $|z| = 3$. Confronta con le radici di $p$.
:::

::: exercise exr:fta-unity-vieta {level=2}
Sia $\omega = \cos\frac{2\pi}{5} + i\sin\frac{2\pi}{5}$. Usa il @thm:fta-vieta per $z^5 - 1$ per calcolare $\sum_{0 \le j < k \le 4} \omega^j \omega^k$, la somma dei prodotti di due radici quinte dell'unità distinte.
:::

::: exercise exr:fta-diagonals {level=3}
Sia $n \ge 2$ e siano $1, \omega, \dots, \omega^{n - 1}$ le radici $n$-esime dell'unità, i vertici di un poligono regolare inscritto nella circonferenza goniometrica. Dimostra che il prodotto delle distanze dal vertice $1$ agli altri $n - 1$ vertici è $n$:
$$ |1 - \omega|\,|1 - \omega^2| \cdots |1 - \omega^{n - 1}| = n. $$
:::

::: exercise exr:fta-equal {level=3}
Siano $p$ e $q$ polinomi di grado al massimo $n$, e supponi che $p(c) = q(c)$ per $n + 1$ numeri complessi $c$ distinti. Dimostra che $p$ e $q$ hanno gli stessi coefficienti.
:::

::: exercise exr:fta-root-bound {level=3}
Sia $p$ di grado $n \ge 1$, e sia $M = |a_0| + \dots + |a_{n - 1}|$. Dimostra che ogni radice $c$ di $p$ soddisfa $|c| \le \max\left(1, \frac{M}{|a_n|}\right)$. Applica il risultato a $z^3 - z + 1$, e confronta con le radici.
:::

::: exercise exr:fta-cubes {level=3}
Siano $z_1, z_2, z_3$ le radici di $z^3 - z + 1$. Calcola $z_1^3 + z_2^3 + z_3^3$ e $\frac{1}{z_1} + \frac{1}{z_2} + \frac{1}{z_3}$ senza trovare le radici.
:::

::: exercise exr:fta-real-roots-pair {level=3}
Un polinomio $p$ ha coefficienti reali, e $c$ è una radice di $p$ di molteplicità $2$ che non è reale. Dimostra che $p$ ha grado almeno $4$, e che $(z^2 - 2\operatorname{Re} c\; z + |c|^2)^2$ è un fattore di $p$.
:::

::: exercise exr:fta-min-modulus {level=4 source=fefferman1967}
Questo esercizio dà l'idea di un'altra dimostrazione del @thm:fta-fundamental, che risale a d'Alembert e Argand. Sia $p$ di grado $n \ge 1$, e sia $p(c) \ne 0$. Dimostra che esiste un numero $z$ con $|p(z)| < |p(c)|$. Quindi $|p|$ può avere un valore minimo solo in una radice.
:::

::: exercise exr:fta-real-enough {level=4 source=fine1997}
Per un polinomio $p$ a coefficienti complessi, sia $\overline{p}$ il polinomio i cui coefficienti sono i coniugati di quelli di $p$. Dimostra che $p\,\overline{p}$ ha coefficienti reali. Deduci che, se ogni polinomio di grado almeno $1$ a coefficienti reali ha una radice complessa, allora ogni polinomio di grado almeno $1$ a coefficienti complessi ha una radice complessa.
:::

## Parliamone

1. Un amico dice: «L'equazione $z^2 = i$ richiede un nuovo numero, come $x^2 = -1$ richiedeva $i$.» Che cosa risponde il teorema fondamentale dell'algebra?
2. Il teorema dice che una radice esiste, ma non dà una formula per trovarla. Un enunciato di questo tipo è utile? Come faresti a trovare le radici di $z^5 + z + 1$ con quattro cifre esatte?
3. Spiega a un amico l'esempio del cane al guinzaglio della @fig:fta-leash. Perché il cane non può scavalcare l'albero?
4. Progetto: con un computer, disegna le immagini di $|z| = r$ tramite $z^4 - 2z + 2$ per molti valori di $r$. Per quali valori di $r$ cambia il numero di avvolgimento, e quali sono i moduli delle radici?
