---
title: Il volume della palla in $n$ dimensioni
source: content/N2-multivariable-calculus/11-change-of-variables/05-cov-ball.md
source_hash: "eb07e673"
translator: agent
reviewed_by: ""
---

La palla unitaria in $\mathbb{R}^n$ è l'insieme dei punti a distanza al più 1 dall'origine. Per $n = 1, 2, 3$ il suo volume è 2, $\pi$ e $\frac43 \pi$. Che cosa viene dopo? Questa sezione trova tutti questi numeri con una sola ricorsione. La risposta riserva una sorpresa: il volume cresce fino alla dimensione 5 e poi scende verso 0.

## Una ricorsione

Indichiamo con $B_n(R)$ la palla chiusa di raggio $R$ centrata nell'origine di $\mathbb{R}^n$, e sia $\omega_n = v(B_n(1))$ il **volume della palla unitaria**. La palla è di Jordan misurabile, perché il suo bordo, la sfera, è l'unione dei grafici delle due funzioni continue $\pm \sqrt{1 - x_1^2 - \dots - x_{n-1}^2}$ (@prop:content-zero-graph). L'applicazione $\mathbf{x} \mapsto R\mathbf{x}$ ha matrice $RI$ e determinante $R^n$, e manda $B_n(1)$ in $B_n(R)$. Quindi per il @thm:linear-change-volume
$$ v\big( B_n(R) \big) = \omega_n R^n . $$ {#eq:cov-ball-scaling}

::: theorem thm:volume-ball (Il volume della palla)
I volumi $\omega_n$ soddisfano $\omega_1 = 2$, $\omega_2 = \pi$ e
$$ \omega_n = \frac{2\pi}{n} \, \omega_{n-2} \qquad \text{per } n \ge 3 . $$ {#eq:cov-ball-recursion}
Perciò, per $k \ge 1$,
$$ \omega_{2k} = \frac{\pi^k}{k!} , \qquad \omega_{2k+1} = \frac{2^{k+1} \pi^k}{1 \cdot 3 \cdot 5 \cdots (2k+1)} . $$
:::

::: proof
I valori $\omega_1 = 2$ e $\omega_2 = \pi$ sono la lunghezza di $[-1, 1]$ e l'area del disco unitario. Sia $n \ge 3$ e scriviamo un punto di $\mathbb{R}^n$ come $(\mathbf{y}, \mathbf{z})$ con $\mathbf{y}$ in $\mathbb{R}^{n-2}$ e $\mathbf{z}$ in $\mathbb{R}^2$. Il punto appartiene alla palla unitaria quando $\lVert \mathbf{y} \rVert^2 \le 1 - \lVert \mathbf{z} \rVert^2$. Quindi per un $\mathbf{z}$ fissato nel disco unitario $D$, la sezione della palla è la palla $B_{n-2}\big( \sqrt{1 - \lVert \mathbf{z} \rVert^2} \big)$ in $\mathbb{R}^{n-2}$, il cui volume è $\omega_{n-2} (1 - \lVert \mathbf{z} \rVert^2)^{(n-2)/2}$ per l'@eq:cov-ball-scaling. Per $\mathbf{z}$ esterno a $D$ la sezione è vuota. Per il teorema di Fubini (@thm:fubini-box), applicato alla funzione che vale 1 sulla palla e 0 altrove, con $\mathbf{z}$ come variabile esterna,
$$ \omega_n = \iint_D \omega_{n-2} \big( 1 - \lVert \mathbf{z} \rVert^2 \big)^{(n-2)/2} \, dA . $$
In coordinate polari (@thm:polar-integral) con $\lVert \mathbf{z} \rVert = r$,
$$ \omega_n = \omega_{n-2} \int_0^{2\pi} \int_0^1 (1 - r^2)^{(n-2)/2} \, r \, dr \, d\theta = \omega_{n-2} \cdot 2\pi \Big[ -\frac{(1 - r^2)^{n/2}}{n} \Big]_0^1 = \frac{2\pi}{n} \, \omega_{n-2} . $$
Per $n = 2k$ pari, applichiamo la ricorsione $k - 1$ volte, fino a $\omega_2 = \pi$: $\omega_{2k} = \frac{2\pi}{2k} \cdot \frac{2\pi}{2k - 2} \cdots \frac{2\pi}{4} \cdot \pi = \frac{\pi^k}{k!}$. Per $n = 2k + 1$ dispari, scendiamo fino a $\omega_1 = 2$: $\omega_{2k+1} = \frac{2\pi}{2k+1} \cdots \frac{2\pi}{3} \cdot 2 = \frac{2^{k+1} \pi^k}{3 \cdot 5 \cdots (2k+1)}$.
:::

::: lean thm:volume-ball
:::

Per $n = 3$ la ricorsione dà $\omega_3 = \frac{2\pi}{3} \cdot 2 = \frac43 \pi$, il valore dell'@ex:cov-ball-volume. Le due formule sono un'unica formula con la funzione gamma di N1 (@def:gamma-function): $\omega_n = \pi^{n/2} / \Gamma\big( \frac{n}{2} + 1 \big)$ per ogni $n$, perché $\Gamma(k + 1) = k!$ e $\Gamma(\frac12) = \sqrt\pi$. L'@exr:cov-ball-recursion ti chiede di verificare questo fatto.

## Dimensioni grandi

La tabella elenca i primi valori.

| $n$ | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 10 | 12 | 20 |
|---|---|---|---|---|---|---|---|---|---|---|---|
| $\omega_n$ | 2 | 3.1416 | 4.1888 | 4.9348 | 5.2638 | 5.1677 | 4.7248 | 4.0587 | 2.5502 | 1.3353 | 0.0258 |

Per l'@eq:cov-ball-recursion, $\omega_n > \omega_{n-2}$ quando $2\pi/n > 1$, cioè per $n \le 6$, e $\omega_n < \omega_{n-2}$ per $n \ge 7$. Il valore massimo è $\omega_5 \approx 5.264$. Per $n$ grande i fattori $2\pi/n$ sono piccoli, e $\omega_n \to 0$ più velocemente di qualsiasi potenza: $\omega_{2k} = \pi^k / k!$ è un termine della serie di $e^\pi$. La @fig:cov-ball-volumes mostra i valori.

::: figure fig:cov-ball-volumes {fig=n2-ball-volumes width=0.75}
Il volume $\omega_n$ della palla unitaria in $\mathbb{R}^n$ per $n = 1, \dots, 20$ (punti), e la frazione $\omega_n / 2^n$ del cubo $[-1, 1]^n$ che la palla riempie (quadrati, su scala logaritmica a destra). Il volume è massimo per $n = 5$. La frazione scende da 1 per $n = 1$ a $0.0025$ per $n = 10$ e a $2.5 \cdot 10^{-8}$ per $n = 20$.
:::

La palla unitaria è contenuta nel cubo $[-1, 1]^n$ di volume $2^n$, e il cubo cresce mentre la palla si rimpicciolisce. In dimensione 10 la palla riempie solo un quarto per cento del cubo. I vertici occupano il resto: il vertice $(1, \dots, 1)$ dista $\sqrt{n}$ dal centro, mentre ogni punto della palla dista al più 1. Questo conta per i metodi Monte Carlo che lanciano punti casuali dentro un cubo per stimare il volume di una palla (@exr:cov-ball-monte-carlo): in dimensione alta quasi tutti i punti mancano il bersaglio.

Una seconda sorpresa è dove si trova il volume di una palla. Il guscio dei punti con $1 - \varepsilon \le \lVert \mathbf{x} \rVert \le 1$ ha volume $\omega_n \big( 1 - (1 - \varepsilon)^n \big)$ per l'@eq:cov-ball-scaling, quindi contiene la frazione $1 - (1 - \varepsilon)^n$ della palla. Per $n = 100$ e $\varepsilon = 0.05$ questa è $1 - 0.95^{100} \approx 0.994$. In dimensione alta quasi tutto il volume di una palla si trova vicino alla sua superficie.

::: remark rem:cov-sphere-area (L'area della sfera)
Il volume del guscio tra i raggi $R$ e $R + \Delta R$ è $\omega_n \big( (R + \Delta R)^n - R^n \big) \approx n \omega_n R^{n-1} \Delta R$. Quindi la sfera di raggio $R$ in $\mathbb{R}^n$ ha area $n \omega_n R^{n-1}$, la derivata del volume rispetto al raggio. Per $n = 2$ questa è la lunghezza $2\pi R$ della circonferenza, e per $n = 3$ l'area $4\pi R^2$ della sfera. Il Capitolo 14 definisce l'area di una superficie e dimostra il caso $n = 3$.
:::

::: check chk:cov-ball
1. Calcola $\omega_4$ e $\omega_5$ dall'@eq:cov-ball-recursion.
2. Quale frazione del volume della palla unitaria in $\mathbb{R}^{10}$ si trova a distanza al più $\frac12$ dal centro?
:::
