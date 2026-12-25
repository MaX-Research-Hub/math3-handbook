---
title: Problemi di Sturm-Liouville
source: content/N4-ordinary-differential-equations/08-sturm-liouville/01-strm-problems.md
source_hash: "62b0d5c3"
translator: agent
reviewed_by: ""
---

Una corda sotto la tensione $T$ con densità $\rho(t)$ per unità di lunghezza si muove secondo l'equazione delle onde $\rho \, u_{\tau\tau} = T u_{tt}$, dove $\tau$ è il tempo e $t$ la posizione. Un modo è un moto $u = y(t) \cos(\omega \tau)$ che mantiene la propria forma. Se ne ricava $-T y'' = \omega^2 \rho \, y$, quindi $y$ risolve $-y'' = \lambda w y$ con $w = \rho / T$ e $\lambda = \omega^2$. Una barra con conducibilità $k(t)$ e capacità termica $c(t)$ per unità di lunghezza dà nello stesso modo $-(k y')' = \lambda c \, y$ per i modi della sua temperatura. Entrambi sono casi di un'unica equazione.

## L'equazione e le condizioni

::: definition def:strm-problem (Problema di Sturm-Liouville)
Siano $p$, $q$ e $w$ funzioni reali su $[a, b]$. Un **problema di Sturm-Liouville** è il problema agli autovalori
$$ -(p y')' + q y = \lambda w y \quad \text{on } [a, b] , $$ {#eq:strm-equation}
$$ \cos\alpha \; y(a) - \sin\alpha \; p(a) y'(a) = 0 , \qquad \cos\beta \; y(b) - \sin\beta \; p(b) y'(b) = 0 , $$ {#eq:strm-conditions}
con $0 \le \alpha < \pi$ e $0 < \beta \le \pi$. Un numero $\lambda$ è un autovalore quando il problema ha una soluzione $y \ne 0$, un'autofunzione per $\lambda$.
:::

::: lean def:strm-problem
:::

Scriviamo $L y = -(p y')' + q y$, così l'equazione è $L y = \lambda w y$. La funzione $p$ è la rigidezza, $q$ una forza di richiamo e $w$ il peso, la densità della corda. Con $p = w = 1$ e $q = 0$ si ha $L y = -y''$, e si tratta del problema della @def:bvp-eigenvalue. Le condizioni @eq:strm-conditions sono le condizioni separate @eq:bvp-separated con $\gamma_a = \gamma_b = 0$, scritte con un angolo a ciascun estremo. Il vettore dei coefficienti di una condizione separata non è nullo, quindi è un multiplo di $(\cos\alpha, -\sin\alpha)$ per un unico $\alpha$ in $[0, \pi)$. Per l'estremo $b$ prendiamo l'angolo $\beta$ in $(0, \pi]$, per un motivo che la @sec:strm-oscillation spiega. La condizione di Dirichlet $y(a) = 0$ corrisponde ad $\alpha = 0$, e $y(b) = 0$ a $\beta = \pi$. Le condizioni di Neumann $y'(a) = 0$ e $y'(b) = 0$ corrispondono ad $\alpha = \beta = \frac{\pi}{2}$. La condizione $p(b) y'(b) + c \, y(b) = 0$ con $c > 0$ ha $\cot\beta = -c$, quindi $\beta$ sta in $(\frac{\pi}{2}, \pi)$.

::: definition def:strm-regular (Problema regolare)
Un problema di Sturm-Liouville è un **problema regolare di Sturm-Liouville** quando $[a, b]$ è un intervallo chiuso limitato, $p$ è di classe $C^1$ con $p > 0$ su $[a, b]$, e $q$ e $w$ sono continue con $w > 0$ su $[a, b]$. Altrimenti è singolare.
:::

::: lean def:strm-regular
:::

Un problema regolare non ha punti singolari. Nella forma $y'' + \frac{p'}{p} y' + \frac{\lambda w - q}{p} y = 0$ i coefficienti sono continui su $[a, b]$, quindi per il @thm:lvar-global ogni problema di Cauchy ha una e una sola soluzione su tutto $[a, b]$, di classe $C^2$. Nel resto del capitolo ogni problema è regolare, a meno che non venga chiamato singolare.

## Ogni equazione ha questa forma

L'equazione $y'' + P_1 y' + P_0 y + \lambda R y = 0$ con coefficienti continui prende la forma @eq:strm-equation se la moltiplichiamo per $p = \exp \int P_1 \, dt$. Poiché $p' = P_1 p$,
$$ p y'' + P_1 p \, y' = (p y')' , $$
e l'equazione diventa $(p y')' + p P_0 \, y + \lambda p R \, y = 0$. Quindi $q = -p P_0$ e $w = p R$. Il fattore $p$ è il fattore integrante del Capitolo 7 che ha trasformato un'equazione nella forma autoaggiunta @eq:bvp-self-adjoint. Il problema è regolare quando $R > 0$ su $[a, b]$.

Due equazioni del Capitolo 6 danno problemi singolari. L'equazione di Bessel $x^2 y'' + x y' + (\lambda x^2 - \nu^2) y = 0$, divisa per $x$, è
$$ (x y')' - \frac{\nu^2}{x} y + \lambda x y = 0 , $$
con $p = x$, $q = \nu^2 / x$ e $w = x$. Su un intervallo $[c, d]$ con $0 < c$ è regolare. Su $[0, 1]$ è singolare, poiché $p(0) = 0$ e $q$ non è limitato. L'equazione di Legendre $\big( (1 - x^2) y' \big)' + \lambda y = 0$ su $[-1, 1]$ ha $p = 1 - x^2$, che si annulla a entrambi gli estremi. Problemi di questo tipo chiedono condizioni di un altro genere. La @sec:frob-legendre ha trovato che solo i polinomi di Legendre restano limitati a entrambi gli estremi, quindi le autofunzioni limitate sono $P_n$ con gli autovalori $\lambda = n(n + 1)$. L'@exr:strm-forms porta altre tre equazioni di questo tipo nella forma @eq:strm-equation.

## Una corda a densità variabile

::: example ex:strm-euler (Una corda più pesante a un estremo)
Sia $w(t) = 1/(1 + t)^2$ su $[0, 1]$, con $y(0) = y(1) = 0$. L'equazione $-y'' = \lambda w y$ è $(1 + t)^2 y'' + \lambda y = 0$, un'equazione di Eulero in $s = 1 + t$, come nel Capitolo 5. Cercando soluzioni $y = s^r$ si ha $r(r - 1) + \lambda = 0$, quindi $r = \frac12 \pm \sqrt{\frac14 - \lambda}$.

Per $\lambda < \frac14$ le soluzioni sono $c_1 s^{r_1} + c_2 s^{r_2}$ con due esponenti reali $r_1 \ne r_2$. Le condizioni in $s = 1$ e $s = 2$ danno $c_1 + c_2 = 0$ e $c_1 (2^{r_1} - 2^{r_2}) = 0$, quindi $y = 0$. Per $\lambda = \frac14$ le soluzioni sono $\sqrt{s} \, (c_1 + c_2 \ln s)$, e di nuovo solo $y = 0$ soddisfa entrambe le condizioni. Per $\lambda > \frac14$ sia $\mu = \sqrt{\lambda - \frac14}$. Le soluzioni sono $\sqrt{s} \, \big( c_1 \cos(\mu \ln s) + c_2 \sin(\mu \ln s) \big)$, e $y(0) = 0$ dà $c_1 = 0$. Allora $y(1) = c_2 \sqrt{2} \sin(\mu \ln 2) = 0$ richiede $\mu \ln 2 = k\pi$. Quindi gli autovalori e le autofunzioni sono
$$ \lambda_k = \frac14 + \Big( \frac{k\pi}{\ln 2} \Big)^2 , \qquad y_k(t) = \sqrt{1 + t} \, \sin\Big( \frac{k\pi \ln(1 + t)}{\ln 2} \Big) , \qquad k \ge 1 . $$ {#eq:strm-euler}
I primi quattro autovalori sono $20.79$, $82.42$, $185.13$ e $328.93$. Gli zeri di $y_k$ dentro $(0, 1)$ sono i punti con $\ln(1 + t) = \frac{j}{k} \ln 2$, cioè $t = 2^{j/k} - 1$ per $j = 1, \dots, k - 1$.
:::

La @fig:strm-opening mostra i quattro modi. La densità cala da $1$ all'estremo sinistro a $\frac14$ all'estremo destro, e i modi hanno i loro zeri a sinistra degli zeri $\frac{j}{k}$ di $\sin k\pi t$. Gli autovalori stanno tra quelli delle corde uniformi con densità $1$ e $\frac14$: $k^2 \pi^2 < \lambda_k < 4 k^2 \pi^2$. La @sec:strm-rayleigh spiega perché stime di questo genere valgono per ogni densità tra $\frac14$ e $1$.

L'esempio ha tre caratteristiche che il capitolo dimostra in generale. Gli autovalori sono reali e formano una successione crescente che tende all'infinito. L'autofunzione $k$-esima ha $k - 1$ zeri dentro l'intervallo. E $\lambda_k$ cresce come $k^2$: qui $\lambda_k / k^2 \to \pi^2 / (\ln 2)^2$, dove $\ln 2 = \int_0^1 \sqrt{w / p} \, dt$.

::: check chk:strm-problems
1. Scrivi $y'' + 2 y' + \lambda y = 0$ in forma di Sturm-Liouville.
2. Trova gli angoli $\alpha$ e $\beta$ per le condizioni $y'(a) = 0$ e $y(b) = 0$.
3. Il problema $-(t y')' = \lambda y$ su $[0, 1]$ è regolare? Su $[1, 2]$?
:::
