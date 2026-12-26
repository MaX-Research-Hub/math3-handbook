---
title: Sorgenti
source: content/N9-partial-differential-equations/06-wave-equation/08-pwv-sources.md
source_hash: "fb9fcd36"
translator: agent
reviewed_by: ""
---

## Il potenziale ritardato

Un altoparlante agisce sull'aria per un certo tempo. Questa è una sorgente $f(x, t)$ al secondo membro dell'equazione. Per il principio di Duhamel (@def:pht-duhamel) la soluzione è una somma di onde senza sorgente, una per ogni istante $s$. Per un'equazione con $u_{tt}$ una spinta di intensità $f(\cdot, s)$ durante un breve intervallo $ds$ aumenta la velocità di $f(\cdot, s) \, ds$. Quindi l'onda che nasce nell'istante $s$ ha valore iniziale $0$ e velocità iniziale $f(\cdot, s)$. In $\mathbb{R}^3$ questa onda è $(t - s) M_{f(\cdot, s)}(x, t - s)$ per la formula di Kirchhoff.

::: theorem thm:pwv-retarded (Onde con una sorgente) {lean="none: Mathlib has no Duhamel principle for the wave equation and no retarded potentials"}
Sia $f$ di classe $C^2$ su $\mathbb{R}^3 \times [0, \infty)$. Per $x \in \mathbb{R}^3$ e $t \ge 0$ poni
$$ u(x, t) = \int_0^t (t - s) \, M_{f(\cdot, s)}(x, t - s) \, ds . $$ {#eq:pwv-duhamel}

1. La funzione $u$ è di classe $C^2$ su $\mathbb{R}^3 \times [0, \infty)$. Risolve $u_{tt} - \Delta u = f$ con $u(x, 0) = 0$ e $u_t(x, 0) = 0$.
2. Per $T > 0$ non esiste un'altra soluzione di classe $C^2$ su $\mathbb{R}^3 \times [0, T]$ con dati nulli.
3. Vale
$$ u(x, t) = \frac{1}{4\pi} \int_{B(x, t)} \frac{f\big( y, \, t - |y - x| \big)}{|y - x|} \, dy . $$ {#eq:pwv-retarded}
:::

L'@eq:pwv-retarded è il **potenziale ritardato** di $f$. Ha la forma del potenziale di una carica con densità $f$. Ma un punto $y$ agisce su $x$ con il valore di $f$ nell'istante precedente $t - |y - x|$, quando il segnale ha lasciato $y$.

::: proof
*Passo 1: la funzione integranda.* Poni
$$ N(x, t, s) = t \, M_{f(\cdot, s)}(x, t) = \frac{t}{4\pi} \int_{S^2} f(x + tz, s) \, d\sigma(z) \qquad (x \in \mathbb{R}^3, \ t \in \mathbb{R}, \ s \ge 0) . $$
Le derivate di $f(x + tz, s)$ fino all'ordine $2$ sono continue in $(x, t, s, z)$ e $z$ varia in un compatto. Come nella dimostrazione della @prop:pwv-epd, $N$ è di classe $C^2$. Per ogni $s$ fissato, il Passo 1 della dimostrazione del @thm:pwv-kirchhoff dà
$$ N_{tt} = \Delta N , \qquad N(x, 0, s) = 0 , \qquad N_t(x, 0, s) = f(x, s) . $$ {#eq:pwv-duhamel-start}

*Passo 2: le derivate di $u$.* Vale $u(x, t) = \int_0^t N(x, t - s, s) \, ds$. Per una funzione $P(x, t, s)$ di classe $C^1$,
$$ \frac{\partial}{\partial t} \int_0^t P(x, t - s, s) \, ds = P(x, 0, t) + \int_0^t P_t(x, t - s, s) \, ds , $$
per il teorema fondamentale e la derivazione sotto il segno di integrale. Con $P = N$ e poi $P = N_t$, l'@eq:pwv-duhamel-start dà
$$ u_t = \int_0^t N_t(x, t - s, s) \, ds , \qquad u_{tt} = f(x, t) + \int_0^t N_{tt}(x, t - s, s) \, ds . $$
Le derivate rispetto a $x$ passano sotto il segno di integrale, e $\Delta u = \int_0^t \Delta N(x, t - s, s) \, ds$. Quindi $u_{tt} - \Delta u = f$.

*Passo 3: classe $C^2$ fino a $t = 0$.* Con $s = t\varsigma$ ciascuno di questi integrali è $t \int_0^1 Q(x, t - t\varsigma, t\varsigma) \, d\varsigma$ con una funzione continua $Q$. È quindi continuo in $(x, t)$ per $t \ge 0$. Lo stesso vale per $u_{x_i x_j}$ e $u_{t x_i}$. Per $t = 0$ gli integrali di $u$ e $u_t$ valgono $0$.

*Passo 4: unicità.* La differenza di due soluzioni risolve l'equazione senza sorgente e ha dato iniziale $0$. Per il @thm:pwv-kirchhoff è $0$.

*Passo 5: l'altra forma.* Poni $\rho = t - s$ e usa coordinate polari attorno a $x$ (@thm:cvar-polar):
$$ u(x, t) = \int_0^t \frac{\rho}{4\pi\rho^2} \int_{\partial B(x, \rho)} f(y, t - \rho) \, dS(y) \, d\rho = \frac{1}{4\pi} \int_{B(x, t)} \frac{f(y, t - |y - x|)}{|y - x|} \, dy . $$
L'ultima funzione integranda è integrabile, poiché $\frac{1}{|y - x|}$ è integrabile vicino a $x$ in $\mathbb{R}^3$.
:::

Con dati iniziali $g$ e $h$ come nel @thm:pwv-kirchhoff, aggiungi la soluzione di questo teorema. Per la velocità $c$ lo stesso cambio di scala dell'@eq:pwv-scale trasforma $f$ in $\frac{1}{c^2} f$, e
$$ u(x, t) = \frac{1}{4\pi c^2} \int_{B(x, ct)} \frac{f\big( y, \, t - |y - x|/c \big)}{|y - x|} \, dy . $$ {#eq:pwv-retarded-speed}

::: example ex:pwv-switch (Una sorgente che si accende)
Sia $f(y, t) = \varphi(y)$ con $\varphi \in C^2(\mathbb{R}^3)$ e $\varphi = 0$ fuori da $B(0, a)$. La sorgente si accende per $t = 0$ e poi resta costante. Per $t \ge |x| + a$ la palla $B(x, t)$ contiene $B(0, a)$, e
$$ u(x, t) = \int_{\mathbb{R}^3} \frac{\varphi(y)}{4\pi |y - x|} \, dy . $$
Da questo istante in poi, $u(x, t)$ è esattamente la soluzione stazionaria di $-\Delta u = \varphi$, il potenziale newtoniano del Capitolo 4. Per $t \le |x| - a$ il valore è $0$. Quindi il campo stazionario si costruisce dietro un fronte che si muove con velocità $1$. In $\mathbb{R}^2$ non esiste un campo stazionario: per $\varphi \ge 0$, non identicamente nulla, la coda (@eq:pwv-tail) fa crescere $u(x, t)$ almeno come un multiplo di $\ln t$.
:::

::: example ex:pwv-source-line (Una sorgente su una retta)
In una dimensione l'onda che nasce nell'istante $s$ è $\frac{1}{2c} \int_{x - c(t - s)}^{x + c(t - s)} f(y, s) \, dy$. Quindi per $f$ di classe $C^1$ su $\mathbb{R} \times [0, \infty)$ la soluzione con dati nulli è
$$ u(x, t) = \frac{1}{2c} \int_0^t \int_{x - c(t - s)}^{x + c(t - s)} f(y, s) \, dy \, ds . $$ {#eq:pwv-source-line}
Questa è $\frac{1}{2c}$ volte l'integrale di $f$ sul triangolo che ha vertice $(x, t)$ e come base il dominio di dipendenza. Per una corda soggetta al proprio peso, $f = -b$, dove $b$ è l'accelerazione di gravità. Il triangolo ha area $ct^2$, e $u = -\frac12 bt^2$. Una corda infinita lasciata andare è in caduta libera.
:::

::: check chk:pwv-sources
1. Trova la soluzione in $\mathbb{R}^3$ per $f = 1$ e dati nulli, dall'@eq:pwv-duhamel e dall'@eq:pwv-retarded.
2. La luce del Sole impiega circa $500$ secondi per raggiungere la Terra. Quale valore di $f$ in un punto del Sole usa l'@eq:pwv-retarded-speed per $u$ sulla Terra nell'istante $t$?
3. Nel Passo 2, da dove viene il termine $f(x, t)$ in $u_{tt}$? Perché non compare un termine analogo in $u_t$?
:::
