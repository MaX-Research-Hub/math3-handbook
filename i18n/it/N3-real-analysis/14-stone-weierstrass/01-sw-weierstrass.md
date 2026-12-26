---
title: Il teorema di Weierstrass ancora una volta
source: content/N3-real-analysis/14-stone-weierstrass/01-sw-weierstrass.md
source_hash: "c16668e0"
translator: agent
reviewed_by: ""
---

N1 ha dimostrato che ogni funzione continua su $[a, b]$ è limite uniforme di polinomi (@thm:weierstrass-approximation). La dimostrazione usava i polinomi di Bernstein della @def:bernstein-polynomial. Questa sezione dà una seconda dimostrazione, con un integrale al posto di una somma.

## L'idea della dimostrazione di Bernstein

Il polinomio di Bernstein $B_n f(x) = \sum_k f(k/n)\, b_{n,k}(x)$ è una media dei valori di $f$ con pesi $b_{n,k}(x) \ge 0$ di somma totale $1$. Per $n$ grande quasi tutto il peso si concentra sui punti $k/n$ vicini a $x$. Quindi $B_n f(x)$ si avvicina a una media dei valori di $f$ in punti vicini a $x$, e questi valori sono vicini a $f(x)$ quando $f$ è uniformemente continua. Ciascun peso è un polinomio in $x$, e quindi lo è anche $B_n f$.

La stessa idea funziona con un integrale. Mediamo $f$ vicino a $x$ rispetto a una funzione peso, un nucleo, la cui massa si concentra in $0$. Se il nucleo è un polinomio, la media è un polinomio in $x$.

## I nuclei di Landau

Per $n \ge 1$ sia
$$ Q_n(t) = c_n (1 - t^2)^n \quad (-1 \le t \le 1) , \qquad c_n = \Big( \int_{-1}^{1} (1 - t^2)^n \, dt \Big)^{-1} . $$ {#eq:sw-landau}
Questi sono i [nuclei di Landau]{.idx}. La @fig:sw-landau ne mostra tre. Sono polinomi di grado $2n$, e la costante $c_n$ rende l'integrale uguale a $1$.

::: figure fig:sw-landau {fig=n3-sw-landau width=0.85}
I nuclei di Landau $Q_2$, $Q_8$ e $Q_{32}$ su $[-1, 1]$. Ciascuno ha integrale $1$. Le cime sono $c_2 = 0.9375$, $c_8 = 1.6692$ e $c_{32} = 3.2288$, e la massa si concentra vicino a $t = 0$ al crescere di $n$.
:::

::: lemma lem:sw-landau-kernel (I nuclei di Landau si concentrano)
1. $Q_n \ge 0$ su $[-1, 1]$, e $\int_{-1}^{1} Q_n = 1$.
2. $c_n < \sqrt n$.
3. Per $0 < \delta < 1$ e $\delta \le |t| \le 1$, si ha $Q_n(t) \le \sqrt n\, (1 - \delta^2)^n$. Questa stima tende a $0$ al crescere di $n$.
:::

::: proof
Il punto 1 vale per la scelta di $c_n$. Per il punto 2, la disuguaglianza di Bernoulli (@ex:mvt-bernoulli) dà $(1 - t^2)^n \ge 1 - nt^2$ per $|t| \le 1$. Il secondo membro è positivo per $|t| < 1/\sqrt n$. Quindi
$$ \int_{-1}^{1} (1 - t^2)^n \, dt \ge 2 \int_0^{1/\sqrt n} (1 - nt^2) \, dt = \frac{4}{3\sqrt n} > \frac{1}{\sqrt n} , $$
e $c_n < \sqrt n$. Per il punto 3, la funzione $(1 - t^2)^n$ decresce al crescere di $|t|$, quindi $Q_n(t) \le c_n (1 - \delta^2)^n < \sqrt n\, (1 - \delta^2)^n$. Poniamo $q = 1 - \delta^2 < 1$. Il rapporto tra termini consecutivi di $\sqrt n\, q^n$ tende a $q$, quindi i termini tendono a $0$.
:::

::: theorem thm:sw-weierstrass (Teorema di Weierstrass con i nuclei di Landau)
Sia $f$ continua su $[0, 1]$ con $f(0) = f(1) = 0$ e poniamo $f = 0$ fuori da $[0, 1]$. Per $0 \le x \le 1$ sia
$$ P_n(x) = \int_{-1}^{1} f(x + t)\, Q_n(t) \, dt . $$
Allora $P_n$ è un polinomio di grado al più $2n$ e $P_n \to f$ uniformemente su $[0, 1]$. Quindi ogni funzione continua su $[a, b]$ è limite uniforme di polinomi.
:::

::: proof
L'estensione di $f$ è continua su $\mathbb{R}$, poiché $f(0) = f(1) = 0$. È uniformemente continua su $[-1, 2]$ per il @thm:mcont-heine-cantor, e $|f| \le M$ con $M = \lVert f \rVert_\infty$.

Per prima cosa, $P_n$ è un polinomio. Fissato $x \in [0, 1]$, sostituiamo $u = x + t$. La funzione integranda si annulla tranne che per $0 \le u \le 1$, e $[0, 1]$ è contenuto in $[x - 1, x + 1]$, quindi
$$ P_n(x) = \int_0^1 f(u)\, Q_n(u - x) \, du . $$
Sviluppiamo $Q_n(u - x) = c_n \big(1 - (u - x)^2\big)^n$ come $\sum_{j=0}^{2n} g_j(u)\, x^j$ con polinomi $g_j$. Allora $P_n(x) = \sum_j a_j x^j$ con $a_j = \int_0^1 f(u) g_j(u) \, du$.

Passiamo alla convergenza. Sia $\varepsilon > 0$ e scegliamo $\delta \in (0, 1)$ tale che $|f(y) - f(z)| < \varepsilon/2$ per $|y - z| < \delta$ e $y, z \in [-1, 2]$. Poiché $\int Q_n = 1$,
$$ |P_n(x) - f(x)| = \Big| \int_{-1}^{1} \big( f(x + t) - f(x) \big) Q_n(t) \, dt \Big| \le \int_{|t| < \delta} \frac\varepsilon2 Q_n(t) \, dt + \int_{\delta \le |t| \le 1} 2M Q_n(t) \, dt . $$
Il primo integrale è al più $\varepsilon/2$, e per il @lem:sw-landau-kernel il secondo è al più $4M\sqrt n\,(1 - \delta^2)^n$. Questo è minore di $\varepsilon/2$ per ogni $n$ abbastanza grande, e la maggiorazione non dipende da $x$.

Per una funzione generale $g \in C[0, 1]$, la funzione $f(x) = g(x) - g(0) - x\big(g(1) - g(0)\big)$ si annulla in $0$ e in $1$. Polinomi vicini a $f$, più la funzione lineare $g(0) + x(g(1) - g(0))$, sono vicini a $g$. Un intervallo $[a, b]$ si riduce a $[0, 1]$ con il cambio di variabile usato nella dimostrazione del @thm:weierstrass-approximation.
:::

::: lean thm:sw-weierstrass
:::

Per la funzione a tenda $f(x) = \frac12 - |x - \frac12|$ l'errore massimo di $P_n$ si verifica in $x = \frac12$, con i valori $0.1839$, $0.0978$, $0.0496$ e $0.0249$ per $n = 8$, $32$, $128$ e $512$. Se il grado quadruplica, l'errore si dimezza, come per i polinomi di Bernstein in N1. Il polinomio di Bernstein dello stesso grado $2n$ ha un errore circa dimezzato.

::: pitfall pit:sw-landau-ends
La condizione $f(0) = f(1) = 0$ è necessaria per questa forma della dimostrazione. Per $f = 1$ su $[0, 1]$ l'estensione con il valore $0$ ha un salto in $0$ e in $1$. Allora $P_n(0) = \int_0^1 Q_n = \frac12$ per ogni $n$, e $P_n$ non tende a $f$ agli estremi.
:::

::: check chk:sw-weierstrass
1. Calcola $c_1$ e il polinomio $P_1$ per $f(x) = x(1 - x)$.
2. In quale punto della dimostrazione si usa che $\int_{-1}^{1} Q_n = 1$, e perché?
3. Quale proprietà dei pesi di Bernstein $b_{n,k}(x)$ svolge il ruolo del punto 3 del @lem:sw-landau-kernel?
:::
