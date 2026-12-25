---
title: Esercizi
source: content/S23-vectors-and-complex-numbers/10-roots-of-unity/exercises.md
source_hash: "f0fa0b9e"
translator: agent
reviewed_by: ""
---

::: exercise exr:uni-list {level=1}
Scrivi le radici dell'unità nella forma $a + bi$ e disegna ogni insieme nel piano.

(a) Le radici seste dell'unità. (b) Le radici ottave dell'unità. (c) Le radici dodicesime dell'unità con $a \ge 0$ e $b \ge 0$.
:::

::: exercise exr:uni-powers {level=1}
Sia $n = 7$ e $\omega = \cos\frac{2\pi}{7} + i\sin\frac{2\pi}{7}$. Scrivi ogni numero come $\omega^k$ con $0 \le k \le 6$.

(a) $\omega^{15}$ (b) $\omega^{-3}$ (c) $\omega^{50}$ (d) $\overline{\omega^5}$ (e) $\omega^4\,\omega^6$
:::

::: exercise exr:uni-cube-roots {level=1}
Trova tutte le radici cubiche di ogni numero. Dai le radici di (a) e (b) nella forma $a + bi$, e le radici di (c) in forma trigonometrica.

(a) $27$ (b) $-i$ (c) $1 + i$
:::

::: exercise exr:uni-square-roots {level=1}
Trova le radici quadrate nella forma $a + bi$, con il metodo dell'@ex:uni-square-root.

(a) $-3 - 4i$ (b) $8 - 6i$ (c) $2i$
:::

::: exercise exr:uni-is-root {level=1}
Quali di questi numeri sono radici dell'unità? Per ciascuno che lo è, trova il più piccolo $n \ge 1$ tale che $z^n = 1$.

(a) $-1$ (b) $i$ (c) $\frac{1 + i}{\sqrt{2}}$ (d) $1 + i$ (e) $\frac{-1 + \sqrt{3}\,i}{2}$ (f) $\frac{1 + i}{2}$
:::

::: exercise exr:uni-quadratic {level=2}
Risolvi le equazioni e verifica una soluzione di ciascuna per sostituzione.

(a) $z^2 - (3 + i)\,z + (2 + 2i) = 0$ (b) $z^2 + iz + 2 = 0$
:::

::: exercise exr:uni-z6 {level=2}
Risolvi $z^6 + 7z^3 - 8 = 0$. Dai tutte e sei le soluzioni nella forma $a + bi$. (Poni prima $u = z^3$.)
:::

::: exercise exr:uni-sum-cos7 {level=2}
Dimostra che $\cos\frac{2\pi}{7} + \cos\frac{4\pi}{7} + \cos\frac{6\pi}{7} = -\frac{1}{2}$.
:::

::: exercise exr:uni-power-sums {level=2}
Sia $\omega = \cos 60^\circ + i\sin 60^\circ$. Calcola, spiegando il perché:

(a) $1 + \omega^2 + \omega^4$ (b) $\omega + \omega^3 + \omega^5$ (c) $\sum_{k = 0}^{5} \omega^{3k}$ (d) $(1 + \omega)(1 + \omega^5)$
:::

::: exercise exr:uni-primitive-list {level=2}
Per $n = 6$, $n = 8$ e $n = 10$, elenca i numeri $k$ con $0 \le k \le n - 1$ per cui $\omega^k$ è una radice $n$-esima primitiva dell'unità. Quante radici primitive ci sono in ogni caso? Scrivi le radici seste primitive dell'unità nella forma $a + bi$.
:::

::: exercise exr:uni-hexagon {level=2}
Un esagono regolare ha centro $2 + i$ e un vertice $4 + i$. Trova gli altri cinque vertici nella forma $a + bi$, con valori esatti.
:::

::: exercise exr:uni-third-vertex {level=2}
Sia $a = 1 + i$ e $b = 4 + 2i$. Trova i due punti $c$ per cui $a$, $b$, $c$ sono i vertici di un triangolo equilatero.
:::

::: exercise exr:uni-z4-real {level=2}
(a) Risolvi $z^4 = -4$.

(b) Svolgi $(z - (1 + i))(z - (1 - i))$ e $(z + 1 - i)(z + 1 + i)$. Dimostra che il prodotto dei due risultati è $z^4 + 4$. Quindi $z^4 + 4$ è il prodotto di due fattori di secondo grado a coefficienti reali.
:::

::: exercise exr:uni-cos-sum-alpha {level=3}
Sia $n \ge 2$ e sia $\alpha$ un numero reale. Dimostra che
$$ \sum_{k = 0}^{n - 1} \cos\left(\alpha + \frac{2\pi k}{n}\right) = 0 \quad\text{e}\quad \sum_{k = 0}^{n - 1} \sin\left(\alpha + \frac{2\pi k}{n}\right) = 0. $$
:::

::: exercise exr:uni-golden {level=3}
(a) Nel pentagono regolare delle radici quinte dell'unità, la diagonale da $1$ a $\omega^2$ ha lunghezza $|1 - \omega^2|$. Dimostra che il rapporto tra la diagonale e il lato è $\frac{1 + \sqrt{5}}{2}$.

(b) Deduci che $\cos 36^\circ = \frac{1 + \sqrt{5}}{4}$.
:::

::: exercise exr:uni-order-divides {level=3}
Sia $\zeta$ una radice $n$-esima dell'unità e sia $d$ il più piccolo numero intero $d \ge 1$ tale che $\zeta^d = 1$. Dimostra che $d$ divide $n$ e che $\zeta$ è una radice $d$-esima primitiva dell'unità. Verifica la somma $12 = 1 + 1 + 2 + 2 + 2 + 4$ per le radici dodicesime dell'unità della @fig:unity-primitive.
:::

::: exercise exr:uni-circle-triangle {level=3}
Siano $a$, $b$, $c$ punti della circonferenza goniometrica, con $a + b + c = 0$. Dimostra che il triangolo $abc$ è equilatero.
:::

::: exercise exr:uni-sum-squares {level=3}
Sia $n \ge 2$ e sia $z$ un punto della circonferenza goniometrica. Dimostra che la somma dei quadrati delle distanze da $z$ agli $n$ vertici $1, \omega, \dots, \omega^{n - 1}$ è $2n$. Il risultato non dipende da $z$.
:::

::: exercise exr:uni-binomial {level=4 source=andreescu2005}
Sia $n \ge 1$. Dimostra che
$$ \binom{n}{0} + \binom{n}{3} + \binom{n}{6} + \dots = \frac{1}{3}\left(2^n + 2\cos\frac{n\pi}{3}\right), $$
dove la somma a sinistra è estesa ai coefficienti binomiali $\binom{n}{k}$ con $k$ multiplo di 3.
:::

::: exercise exr:uni-napoleon {level=4 source=coxeter1967}
Su ogni lato di un triangolo costruiamo, verso l'esterno, un triangolo equilatero. Dimostra che i centri dei tre triangoli equilateri sono i vertici di un triangolo equilatero.
:::

## Parliamone

1. Un amico scrive $i = \sqrt{-1}$ e poi $\sqrt{-1}\,\sqrt{-1} = \sqrt{1} = 1$. Trovate l'errore con il @pit:uni-root-sign e concordate un modo di scrivere le radici quadrate di numeri negativi.
2. Spiega a un amico perché le radici $n$-esime dell'unità sono i vertici di un poligono regolare. Usa la rotazione data da $\omega$, senza formule di seni e coseni.
3. L'equazione reale $x^n = 1$ ha una o due soluzioni, mentre l'equazione complessa $z^n = 1$ ne ha $n$. Perché il grafico di $y = x^n - 1$ non mostra le altre soluzioni, e quale figura le mostra?
4. Progetto: segna le radici dodicesime dell'unità su una circonferenza. Per ogni $m$ da 1 a 6, parti da $1$ e unisci ogni punto al punto distante $m$ passi. Per quali valori di $m$ un unico percorso chiuso passa per tutti e dodici i punti? Confronta con la @prop:uni-primitive.
