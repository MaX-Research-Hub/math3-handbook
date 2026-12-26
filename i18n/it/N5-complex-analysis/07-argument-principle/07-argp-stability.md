---
title: La stabilità
source: content/N5-complex-analysis/07-argument-principle/07-argp-stability.md
source_hash: "87661906"
translator: agent
reviewed_by: ""
---

L'equazione differenziale lineare $y''' + a y'' + b y' + c y = 0$ ha come soluzioni $e^{\lambda t}$ per ogni radice $\lambda$ di $p(z) = z^3 + a z^2 + b z + c$. Tutte le sue soluzioni tendono a $0$ per $t \to \infty$ esattamente quando tutte le radici hanno parte reale negativa. Gli ingegneri chiamano stabile un polinomio di questo tipo. Il principio dell'argomento decide la stabilità dai valori di $p$ sull'asse immaginario, senza calcolare le radici.

## La variazione dell'argomento lungo l'asse immaginario

::: proposition prop:argp-imaginary-axis (Argomento lungo l'asse immaginario) {lean="none: needs a continuous argument along the axis and a sum over the zeros; the proof is long"}
Sia $p$ un polinomio di grado $n$ privo di zeri sull'asse immaginario, con $L$ zeri nel semipiano sinistro e $R$ zeri nel semipiano destro, contati con i loro ordini. Quando $y$ varia da $-\infty$ a $\infty$, un argomento continuo di $p(iy)$ cresce di $\pi (L - R)$.
:::

::: proof
Scrivi $p(z) = c \prod_j (z - z_j)$. L'argomento di un prodotto è la somma degli argomenti, quindi basta considerare un singolo fattore $iy - z_j$ con $z_j = x_j + i y_j$. La sua parte reale è $-x_j$, che ha segno fisso. Se $x_j < 0$, il punto $iy - z_j$ si muove verso l'alto lungo la retta verticale $\operatorname{Re} = -x_j > 0$, dalla direzione $-i$ alla direzione $i$, e il suo argomento cresce di $\pi$. Se $x_j > 0$, la retta sta a sinistra di $0$ e l'argomento decresce di $\pi$.
:::

La proposizione è il principio dell'argomento sul semidisco $\{ |z| < \rho, \operatorname{Re} z < 0 \}$ nel limite $\rho \to \infty$: sulla semicirconferenza grande l'argomento di $p$ varia di circa $n\pi$. Quindi un polinomio di grado $n$ è stabile quando l'argomento di $p(iy)$ cresce di $n \pi$, il valore massimo possibile. L'immagine dell'asse immaginario deve allora girare in senso antiorario attorno a $0$ il più rapidamente possibile.

::: example ex:argp-two-cubics (Un polinomio di terzo grado stabile e uno instabile)
Il polinomio $p(z) = z^3 + 2z^2 + 2z + 1 = (z + 1)(z^2 + z + 1)$ ha zeri $-1$ e $(-1 \pm i\sqrt 3)/2$, tutti nel semipiano sinistro. Sull'asse, $p(iy) = (1 - 2y^2) + i (2y - y^3)$. Il polinomio $q(z) = z^3 + z^2 + z + 2$ ha uno zero vicino a $-1.35$ e due zeri con parte reale $0.18$. Sull'asse, $q(iy) = (2 - y^2) + i (y - y^3)$. La @fig:argp-nyquist mostra le due curve immagine. L'argomento di $p(iy)$ cresce di $3\pi$ e quello di $q(iy)$ di $\pi (1 - 2) = -\pi$.
:::

::: figure fig:argp-nyquist {fig=n5-argp-nyquist width=1}
(a) La curva $p(iy)$, $-1.6 \le y \le 1.6$, per il polinomio stabile $p(z) = z^3 + 2z^2 + 2z + 1$. Gira attorno a $0$ in senso antiorario. (b) La curva $q(iy)$ per $q(z) = z^3 + z^2 + z + 2$, che ha due zeri nel semipiano destro. Gira attorno a $0$ in senso orario.
:::

Per il polinomio stabile gli zeri della parte reale $1 - 2y^2$ e della parte immaginaria $2y - y^3$ si alternano lungo l'asse: $y = 0$, $y^2 = 1/2$, $y^2 = 2$. Ogni volta che la curva attraversa un asse, passa al quadrante successivo nell'ordine antiorario. Per $q$ gli zeri $y^2 = 2$ della parte reale e $y^2 = 1$ della parte immaginaria vengono nell'ordine sbagliato. Per il polinomio $z^3 + a z^2 + b z + c$ a coefficienti reali, la parte reale $c - a y^2$ si annulla in $y^2 = c/a$ e la parte immaginaria $by - y^3$ in $y = 0$ e $y^2 = b$. L'ordine corretto richiede $0 < c/a < b$, il che dà la regola classica: il polinomio è stabile esattamente quando $a$, $b$ e $c$ sono positivi e $ab > c$.

## Il criterio di Routh e Hurwitz

Per un polinomio reale $p(z) = a_0 z^n + a_1 z^{n - 1} + \dots + a_n$ con $a_0 > 0$, la matrice di Hurwitz è la matrice $n \times n$ $H$ con elementi $h_{ij} = a_{2j - i}$, dove $a_k = 0$ per $k < 0$ e $k > n$. Per $n = 3$,
$$ H = \begin{pmatrix} a_1 & a_3 & 0 \\ a_0 & a_2 & 0 \\ 0 & a_1 & a_3 \end{pmatrix} . $$

::: theorem thm:argp-routh-hurwitz (Criterio di Routh-Hurwitz, enunciato) {lean="none: the criterion of Routh and Hurwitz is not in Mathlib; the book gives no proof"}
Un polinomio reale $p(z) = a_0 z^n + \dots + a_n$ con $a_0 > 0$ ha tutti i suoi zeri nel semipiano sinistro esattamente quando i minori principali di testa $\Delta_1, \dots, \Delta_n$ della sua matrice di Hurwitz sono tutti positivi.
:::

Per il terzo grado, $\Delta_1 = a_1$, $\Delta_2 = a_1 a_2 - a_0 a_3$ e $\Delta_3 = a_3 \Delta_2$. Con $a_0 = 1$ le tre condizioni dicono $a_1 > 0$, $a_1 a_2 > a_3$ e $a_3 > 0$, la regola di sopra. Per $p$ nell'@ex:argp-two-cubics, $\Delta = (2, 3, 3)$; per $q$, $\Delta_2 = 1 - 2 < 0$. La dimostrazione calcola la variazione dell'argomento di $p(iy)$ dagli zeri della parte reale e della parte immaginaria, con una successione di Sturm. Le note ne raccontano la storia.

## Il criterio di Nyquist

In un circuito di retroazione, l'uscita di un amplificatore con guadagno $G(s)$, una funzione razionale, torna nel suo ingresso. Il circuito è stabile quando $1 + G$ non ha zeri nel semipiano destro chiuso. Il principio dell'argomento su semidisco grandi riduce questa condizione a un disegno.

::: theorem thm:argp-nyquist (Criterio di Nyquist, enunciato) {lean="none: the criterion of Nyquist is not in Mathlib; the book gives no proof"}
Sia $G$ una funzione razionale priva di poli in $\operatorname{Re} s \ge 0$, con un limite finito all'infinito diverso da $-1$. Allora $1 + G$ non ha zeri in $\operatorname{Re} s \ge 0$ esattamente quando la curva chiusa $G(iy)$, $-\infty \le y \le \infty$, non passa per $-1$ e non gira attorno a $-1$.
:::

La curva $G(iy)$ è la risposta in frequenza del circuito aperto, che un ingegnere può misurare senza una formula per $G$.

::: check chk:argp-stability
1. È stabile $z^3 + 3z^2 + 3z + 1$? È stabile $z^3 + z^2 + 2z + 3$?
2. Usa la @prop:argp-imaginary-axis per dimostrare che $z^2 + bz + c$ con $b$ e $c$ reali è stabile esattamente quando $b > 0$ e $c > 0$.
3. Per quali valori reali di $k$ è stabile $z^3 + 2z^2 + 3z + k$?
:::
