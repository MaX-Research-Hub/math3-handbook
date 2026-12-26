---
title: Fratti semplici
source: content/N5-complex-analysis/05-laurent/07-laur-partial-fractions.md
source_hash: "2ab1b103"
translator: agent
reviewed_by: ""
---

N1 ha integrato funzioni razionali con i fratti semplici (@thm:partial-fractions). La dimostrazione del @thm:laur-rational dà la forma complessa di tale teorema e indica anche come trovare i coefficienti.

## La decomposizione

::: corollary cor:laur-partial-fractions (Fratti semplici) {lean="none: Mathlib has only the algebraic form for coprime factors; the step to the principal parts at the zeros is long"}
Siano $P$ e $Q$ polinomi senza zeri comuni, con $Q$ non costante. Siano $a_1, \dots, a_k$ gli zeri distinti di $Q$, con ordini $m_1, \dots, m_k$. Allora esistono un polinomio $S$ e numeri $A_{jn}$ tali che
$$ \frac{P(z)}{Q(z)} = S(z) + \sum_{j = 1}^{k} \sum_{n = 1}^{m_j} \frac{A_{jn}}{(z - a_j)^n} . $$ {#eq:laur-partial-fractions}
Qui $S$ è il quoziente nella divisione di $P$ per $Q$, e $\sum_n A_{jn} (z - a_j)^{-n}$ è la parte principale di $P/Q$ in $a_j$. La decomposizione è unica.
:::

::: proof
Sia $f = P/Q$. Poiché $P(a_j) \ne 0$, l'@eq:laur-quotient mostra che $f$ ha un polo di ordine $m_j$ in $a_j$. Dunque $f$ è meromorfa su $\hat{\mathbb{C}}$, e il @thm:laur-rational dà $f = c + P_\infty + \sum_j P_j$, con parti principali $P_j$ della forma indicata. Dividi con resto: $P = SQ + T$ con $\deg T < \deg Q$. Allora
$$ c + P_\infty(z) - S(z) = \frac{T(z)}{Q(z)} - \sum_j P_j(z) . $$
Il primo membro è un polinomio, mentre il secondo tende a $0$ per $z \to \infty$. Quindi entrambi sono uguali a $0$, e $c + P_\infty = S$. L'unicità segue dal fatto che le parti principali e $S$ sono determinate da $f$, per la @prop:laur-uniqueness.
:::

## Determinazione dei coefficienti

Sia $a$ un polo di ordine $m$ di $f$ e poni $g(z) = (z - a)^m f(z)$, olomorfa in un intorno di $a$ per il @thm:laur-pole-order. I coefficienti di Taylor di $g$ sono i coefficienti di Laurent di $f$ traslati di $m$. Dunque
$$ A_n = c_{-n} = \frac{g^{(m - n)}(a)}{(m - n)!} \qquad (1 \le n \le m) . $$ {#eq:laur-pf-coefficients}
Per un polo semplice si ottiene $A_1 = g(a) = P(a)/Q'(a)$, per l'@eq:laur-simple-pole.

::: example ex:laur-partial-fractions (Un polo doppio)
Sia $f(z) = \frac{1}{(z - 1)^2 (z + 1)}$. In $-1$ il polo è semplice, e $A = 1/(-2)^2 = \frac14$. In $1$ il polo è doppio, e $g(z) = 1/(z + 1)$ dà $g(1) = \frac12$ e $g'(1) = -\frac14$. Dunque
$$ \frac{1}{(z - 1)^2 (z + 1)} = \frac{1/4}{z + 1} - \frac{1/4}{z - 1} + \frac{1/2}{(z - 1)^2} . $$
In $z = 0$ entrambi i membri valgono $1$.
:::

La @fig:laur-partial-fractions mostra la funzione dell'@ex:laur-partial-fractions e le sue due parti principali sulla retta reale. In un intorno di ciascun polo, la funzione e la parte principale corrispondente hanno lo stesso grafico, a meno di una differenza limitata.

::: figure fig:laur-partial-fractions {fig=n5-laur-partial-fractions width=0.6}
La funzione $f(x) = 1/((x - 1)^2 (x + 1))$ (tratto pieno) per $-3 \le x \le 3$, la sua parte principale $\frac{1}{4(x + 1)}$ in $-1$ (tratto tratteggiato) e la sua parte principale $-\frac{1}{4(x - 1)} + \frac{1}{2(x - 1)^2}$ in $1$ (tratto punteggiato). La funzione è la somma delle due parti principali, e la parte polinomiale $S$ è $0$.
:::

::: example ex:laur-roots-of-unity (Poli nelle radici dell'unità)
Sia $n \ge 1$ e $\omega = e^{2\pi i/n}$. La funzione $1/(z^n - 1)$ ha poli semplici nei punti $\omega^k$, $0 \le k < n$. Per l'@eq:laur-simple-pole il coefficiente in $\omega^k$ è $1/(n \omega^{k(n - 1)}) = \omega^k/n$, poiché $\omega^{kn} = 1$. Dunque
$$ \frac{1}{z^n - 1} = \frac{1}{n} \sum_{k = 0}^{n - 1} \frac{\omega^k}{z - \omega^k} . $$
:::

## Coefficienti reali

Siano $P$ e $Q$ a coefficienti reali. Allora $\overline{f(\bar z)} = f(z)$, quindi i poli non reali vengono a coppie $a$ e $\bar a$, e la parte principale in $\bar a$ è il coniugato della parte principale in $a$. Per un polo semplice $a$ con coefficiente $A$, la coppia di termini dà
$$ \frac{A}{z - a} + \frac{\bar A}{z - \bar a} = \frac{2 \operatorname{Re}(A) \, z - 2 \operatorname{Re}(A \bar a)}{z^2 - 2 \operatorname{Re}(a) \, z + |a|^2} . $$
Per $x$ reale questo è un termine $(Bx + C)/(x^2 + px + q)$ dell'@eq:tech-partial-fractions, con un polinomio di secondo grado irriducibile. Per esempio, $1/(x^2 + 1) = \frac{-i/2}{x - i} + \frac{i/2}{x + i}$, e la coppia dà di nuovo $1/(x^2 + 1)$. La forma complessa non richiede fattori quadratici, e i suoi coefficienti si ottengono dall'@eq:laur-pf-coefficients senza risolvere un sistema lineare.

::: check chk:laur-partial-fractions
1. Scrivi $\frac{z^3}{z^2 - 1}$ come polinomio più parti principali.
2. Trova i fratti semplici di $\frac{1}{z^2 (z - 2)}$.
3. Dimostra che $\sum_{k=0}^{n-1} \omega^k = 0$ per $n \ge 2$ dall'@ex:laur-roots-of-unity, confrontando il comportamento di entrambi i membri per $z \to \infty$.
:::
