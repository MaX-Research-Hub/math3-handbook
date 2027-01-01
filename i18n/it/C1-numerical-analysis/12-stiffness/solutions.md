---
title: Soluzioni
source: content/C1-numerical-analysis/12-stiffness/solutions.md
source_hash: "b7465d73"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:stf-stiffness
1. Il metodo di Eulero esplicito moltiplica l'errore per $1 - 1000 h$, quindi è stabile per $h \le 2 \cdot 10^{-3}$. Quello implicito lo moltiplica per $1/(1 + 1000 h)$ ed è stabile per ogni $h > 0$.
2. $(-0.04 y_1 + 10^{4} y_2 y_3) + (0.04 y_1 - 10^{4} y_2 y_3 - 3 \cdot 10^{7} y_2^{2}) + 3 \cdot 10^{7} y_2^{2} = 0$. Quindi $y_1 + y_2 + y_3$ è costante.
3. $h \le 2.8 \cdot 10^{-6}$, quindi circa $100/(2.8 \cdot 10^{-6}) \approx 3.6 \cdot 10^{7}$ passi, benché la componente lenta ne richieda pochi.
:::

::: answer chk:stf-regions
1. $A = \begin{bmatrix} 0 & 0 \\ 1 & 0 \end{bmatrix}$ e $b = (\frac{1}{2}, \frac{1}{2})$, quindi $(I - z A)^{-1} \mathbb{1} = (1, 1 + z)$ e $R(z) = 1 + z (1 + \frac{1}{2} z) = 1 + z + \frac{1}{2} z^{2}$.
2. $\lvert 1 + (-1 + i) \rvert = \lvert i \rvert = 1$, quindi $z = -1 + i$ sta sul bordo della regione e quindi le appartiene. Per RK4, $R(-2.5) = 0.648$, quindi $-2.5$ appartiene alla regione.
3. Con $\Delta x = 1/41$ il più grande autovalore in modulo è $-4 \cdot 41^{2} \sin^{2} (40 \pi/82) \approx -6714$, quindi $h \le 2.79/6714 \approx 4.15 \cdot 10^{-4}$. Dimezzando $\Delta x$ il passo si riduce di circa 4.
:::

::: answer chk:stf-multistep-regions
1. $\rho(\zeta) = \zeta - 1$ e $\sigma(\zeta) = \frac{1}{2} (\zeta + 1)$, quindi $\rho - z \sigma = (1 - \frac{1}{2} z) \zeta - (1 + \frac{1}{2} z)$. La sua radice è $\zeta = (1 + \frac{1}{2} z)/(1 - \frac{1}{2} z)$, cioè la $R(z)$ del metodo.
2. Con $\zeta = i$: $\rho(i) = -1 - i$ e $\sigma(i) = \frac{1}{2} (3 i - 1)$, quindi $z = 2 (-1 - i)/(-1 + 3 i) = -0.4 + 0.8 i$.
3. Per $z = 3$ le radici di $\rho - z \sigma$ soddisfano $\zeta^{2} + \frac{4}{3} \zeta - \frac{1}{3} = 0$ e sono $0.215$ e $-1.549$. Per $z = 5$ soddisfano $7 \zeta^{2} + 4 \zeta - 1 = 0$ e sono $0.188$ e $-0.760$. L'insieme d'instabilità di BDF2 arriva fino a 4 sull'asse reale, quindi 3 gli appartiene e 5 no.
:::

::: answer chk:stf-a-stability
1. $\lvert R(i y) \rvert = 1/\sqrt{1 + y^{2}} \le 1$. Poiché $\lvert 1 - z \rvert \ge 1$ per $\operatorname{Re} z \le 0$, il metodo è A-stabile, e $R(z) \to 0$ per $z \to \infty$, quindi è L-stabile.
2. Su $y' = \lambda y$ il metodo diventa $y_1 = y_0 + (1 - \theta) z y_0 + \theta z y_1$, quindi $y_1 = R(z) y_0$ con la $R$ data. Allora $R(\infty) = -(1 - \theta)/\theta$, che vale 0 per $\theta = 1$ e $-1$ per $\theta = \frac{1}{2}$.
3. No. L'angolo di BDF5 è $51.84°$ e $\lvert \arg (1 - 100 i) \rvert = 89.4°$, quindi $h \lambda$ esce dal settore. Un calcolo delle radici mostra che BDF5 è instabile su questa coppia per $h$ nell'intervallo circa $[0.0078, 0.093]$. L'autovalore $-10^{4}$ non crea problemi per nessun $h$.
:::

::: answer chk:stf-second-barrier
1. Per l'@eq:lmm-constants con $\alpha = (\frac{1}{3}, -\frac{4}{3}, 1)$ e $\beta = (0, 0, \frac{2}{3})$: $C_3 = \frac{1}{6} (-\frac{4}{3} + 8) - \frac{1}{2} \cdot \frac{8}{3} = \frac{10}{9} - \frac{4}{3} = -\frac{2}{9}$. Con $\sigma(1) = \frac{2}{3}$ la costante d'errore è $C = -\frac{1}{3} \le -\frac{1}{12}$, quattro volte quella del metodo dei trapezi.
2. $\zeta = 3$ va in $w = 4/2 = 2$. Per $\zeta = e^{i \phi}$ si ha $w = -i \cot (\phi/2)$, quindi $\zeta = e^{i \pi/3}$ va in $w = -i \sqrt{3}$, sull'asse immaginario.
3. Eulero implicito ha ordine 1, quindi $2 (p + 1) = 4$ bracci si incontrano in 0. $R(z) = 1/(1 - z)$ ha il polo in $z = 1$, nella parte limitata di $A_{+}$.
:::

::: answer chk:stf-implicit-rk
1. $\ell_1 = 1$, quindi $a_{11} = \theta$, $b_1 = 1$ e $c_1 = \theta$: $k = f(t_0 + \theta h, y_0 + \theta h k)$ e $y_1 = y_0 + h k$.
2. $M(\tau) = \tau^{2} - \frac{4}{3} \tau + \frac{1}{3}$, $M' = 2 \tau - \frac{4}{3}$ e $M'' = 2$. Quindi $D(z) = \frac{1}{3} z^{2} - \frac{4}{3} z + 2$ e $N(z) = 0 \cdot z^{2} + \frac{2}{3} z + 2$, e $N/D = (1 + \frac{1}{3} z)/(1 - \frac{2}{3} z + \frac{1}{6} z^{2})$.
3. Tre stadi con tre componenti ciascuno: 9 incognite. La matrice $I - h A \otimes J$ ha dimensione $9 \times 9$.
:::

::: answer chk:stf-milestone
1. Il metodo a 3 passi A-stabile di ordine 3 è escluso. Quello A($80°$)-stabile no, poiché BDF3 è A($86.03°$)-stabile. Il metodo di Runge-Kutta non è escluso: la barriera riguarda i metodi a più passi, e il metodo di Gauss con tre stadi ha ordine 6 ed è A-stabile.
2. BDF2 risolve un sistema di dimensione $n$ a ogni passo e usa i valori passati al posto degli stadi, quindi richiede circa 2.5 valutazioni per passo. Il suo ordine è 2, quindi per la tolleranza $10^{-6}$ i suoi passi devono essere molto più corti di quelli di Radau IIA di ordine 5.
3. Il controllo del passo aumenta $h$ quando la stima è piccola, finché $h \lambda$ esce dalla regione per l'autovalore più rapido. Allora la componente veloce cresce e la stima rifiuta il passo. Inoltre l'autovalore più rapido cambia lungo la soluzione, quindi cambia anche il passo stabile massimo, e il controllo lo ritrova per tentativi.
:::

## Esercizi

::: solution exr:stf-three-r
Eulero esplicito: $y_1 = (1 + z) y_0$, e con $A = 0$, $b = 1$, l'@eq:stf-stability-function dà $1 + z$. Eulero implicito: $y_1 = y_0 + z y_1$, quindi $R = 1/(1 - z)$; con $A = 1$, $b = 1$, $1 + z/(1 - z) = 1/(1 - z)$. Metodo dei trapezi: $y_1 = y_0 + \frac{1}{2} z (y_0 + y_1)$, quindi $R = (1 + \frac{1}{2} z)/(1 - \frac{1}{2} z)$. Il suo tableau ha $c = (0, 1)$, le righe $(0, 0)$ e $(\frac{1}{2}, \frac{1}{2})$ in $A$, e $b = (\frac{1}{2}, \frac{1}{2})$. Allora $\det (I - z A) = 1 - \frac{1}{2} z$ e $\det (I - z A + z \mathbb{1} b^{T}) = 1 + \frac{1}{2} z$.
:::

::: solution exr:stf-euler-step
Il fattore è $R = 1 - 100 h$. Soddisfa $\lvert R \rvert \le 1$ per $0 < h \le 0.02$ e $R \ge 0$ per $h \le 0.01$. Per $0.01 < h \le 0.02$ la soluzione calcolata decade ma cambia segno a ogni passo, cosa che la soluzione esatta non fa mai.
:::

::: solution exr:stf-ab2-poly
AB2 ha $\rho(\zeta) = \zeta^{2} - \zeta$ e $\sigma(\zeta) = \frac{1}{2} (3 \zeta - 1)$, quindi il polinomio di stabilità è $\zeta^{2} - (1 + \frac{3}{2} z) \zeta + \frac{1}{2} z$. Per $z = -1$ è $\zeta^{2} + \frac{1}{2} \zeta - \frac{1}{2} = (\zeta + 1)(\zeta - \frac{1}{2})$, con radici $-1$ e $\frac{1}{2}$. La radice $-1$ è semplice e sta sulla circonferenza, quindi le soluzioni restano limitate e $z = -1$ appartiene alla regione. È l'estremo sinistro dell'intervallo di stabilità $[-1, 0]$ di AB2.
:::

::: solution exr:stf-midpoint
Il metodo del punto medio esplicito ha $R(z) = 1 + z + \frac{1}{2} z^{2}$, un polinomio. Per il @thm:stf-explicit-not-a-stable non è A-stabile; per esempio $R(-3) = 2.5$. La regola del punto medio implicita dà $y_1 = y_0 + \frac{1}{2} z (y_0 + y_1)$ sull'equazione di prova, la stessa $R$ del metodo dei trapezi. Quindi è A-stabile per la @prop:stf-trapezoid-a-stable.
:::

::: solution exr:stf-rk4-r
Con gli stadi di RK4, $(I - z A)^{-1} \mathbb{1} = (1, \; 1 + \frac{1}{2} z, \; 1 + \frac{1}{2} z + \frac{1}{4} z^{2}, \; 1 + z + \frac{1}{2} z^{2} + \frac{1}{4} z^{3})$. Con $b = \frac{1}{6} (1, 2, 2, 1)$, $b^{T} (I - z A)^{-1} \mathbb{1} = 1 + \frac{1}{2} z + \frac{1}{6} z^{2} + \frac{1}{24} z^{3}$, quindi
$$ R(z) = 1 + z + \frac{z^{2}}{2} + \frac{z^{3}}{6} + \frac{z^{4}}{24} . $$
$R(x) + 1$ non ha radici reali, quindi sull'asse reale la condizione è $R(x) \le 1$. L'equazione $R(x) = 1$ è $x (1 + \frac{1}{2} x + \frac{1}{6} x^{2} + \frac{1}{24} x^{3}) = 0$, il cui fattore cubico ha la radice reale $x = -2.785$. Quindi l'intervallo è $[-2.785, 0]$.
:::

::: solution exr:stf-trapezoid-l
L'A-stabilità è data dalla @prop:stf-trapezoid-a-stable. Per $z \to -\infty$, $R(z) = (1 + \frac{1}{2} z)/(1 - \frac{1}{2} z) \to -1 \ne 0$, quindi il metodo non è L-stabile. Con $h \lambda = -1000$, $R = -499/501 = -0.996$. Gli errori $y_n - \cos t_n$ nei primi cinque passi sono $-0.996$, $0.992$, $-0.988$, $0.984$ e $-0.980$. L'errore esatto decade del fattore $e^{-1000}$ a ogni passo, mentre quello calcolato cambia segno a ogni passo e diminuisce solo del $0.4 \%$.
:::

::: solution exr:stf-am1-locus
$\rho(\zeta) = \zeta - 1$ e $\sigma(\zeta) = \zeta$, quindi $z(\theta) = (e^{i \theta} - 1)/e^{i \theta} = 1 - e^{-i \theta}$. Questa è la circonferenza $\lvert z - 1 \rvert = 1$. La radice di $\rho - z \sigma$ è $\zeta = 1/(1 - z)$, e $\lvert \zeta \rvert \le 1$ se e solo se $\lvert 1 - z \rvert \ge 1$. Quindi la regione è l'esterno della circonferenza, circonferenza compresa.
:::

::: solution exr:stf-bdf2-a-stable
$\rho(\zeta)/\sigma(\zeta) = \frac{3}{2} (1 - \frac{4}{3} \zeta^{-1} + \frac{1}{3} \zeta^{-2})$. Con $\zeta = e^{i \theta}$,
$$ \operatorname{Re} z(\theta) = \tfrac{3}{2} \big( 1 - \tfrac{4}{3} \cos \theta + \tfrac{1}{3} \cos 2 \theta \big) = \tfrac{3}{2} \cdot \tfrac{2}{3} \big( 1 - 2 \cos \theta + \cos^{2} \theta \big) = (1 - \cos \theta)^{2} . $$
Quindi il luogo sta in $\operatorname{Re} z \ge 0$ e incontra l'asse immaginario solo in $z = 0$. L'insieme $\{ \operatorname{Re} z \le 0 \} \setminus \{ 0 \}$ è connesso e non incontra il luogo, quindi sta in una sola componente $G$, e $z_\infty = \frac{3}{2}$ non gli appartiene. Per $z = -1$ il polinomio $5 \zeta^{2} - 4 \zeta + 1$ ha radici $0.4 \pm 0.2 i$, dentro il disco. Per la @prop:stf-boundary-locus tutta $G$ appartiene alla regione. Anche $z = 0$ vi appartiene, per la zero-stabilità, quindi BDF2 è A-stabile.
:::

::: solution exr:stf-gauss-one
Con $s = 1$, $M(\tau) = \tau - c_1$ deve soddisfare $\int_0^{1} M \, d\tau = \frac{1}{2} - c_1 = 0$, quindi $c_1 = \frac{1}{2}$. Allora $a_{11} = \int_0^{1/2} 1 \, d\tau = \frac{1}{2}$ e $b_1 = 1$. Il passo è $k = f(t_0 + \frac{1}{2} h, y_0 + \frac{1}{2} h k)$, $y_1 = y_0 + h k$. Poiché $y_0 + \frac{1}{2} h k = \frac{1}{2} (y_0 + y_1)$, questo è la regola del punto medio implicita. Il suo ordine è $2 s = 2$.
:::

::: solution exr:stf-rk4-robertson
Con $f_1 = -0.04 y_1 + 10^{4} y_2 y_3$, $f_2 = 0.04 y_1 - 10^{4} y_2 y_3 - 3 \cdot 10^{7} y_2^{2}$ e $f_3 = 3 \cdot 10^{7} y_2^{2}$,
$$ J = \begin{bmatrix} -0.04 & 10^{4} y_3 & 10^{4} y_2 \\ 0.04 & -10^{4} y_3 - 6 \cdot 10^{7} y_2 & -10^{4} y_2 \\ 0 & 6 \cdot 10^{7} y_2 & 0 \end{bmatrix} \approx \begin{bmatrix} -0.04 & 2842 & 0.092 \\ 0.04 & -3393 & -0.092 \\ 0 & 551 & 0 \end{bmatrix} . $$
Le colonne hanno somma 0, quindi 0 è un autovalore. Gli altri due sono $-0.0214$ e $-3393$. RK4 richiede $3393 h \le 2.785$, quindi $h \le 8.2 \cdot 10^{-4}$, e circa $4.9 \cdot 10^{4}$ passi su $[0, 40]$. Questo è coerente in ordine di grandezza con i 36140 passi di Dormand-Prince, il cui intervallo arriva a $-3.31$.
:::

::: solution exr:stf-robertson-compute
Su un nostro server, con la tolleranza assoluta pari a $10^{-4}$ volte quella relativa:

| Risolutore | Tolleranza | Passi | Valutazioni | Rifiutati |
| --- | --- | --- | --- | --- |
| Radau IIA | $10^{-6}$ | 23 | 1026 | 0 |
| Radau IIA | $10^{-8}$ | 35 | 1407 | 0 |
| BDF2 | $10^{-6}$ | 393 | 987 | 3 |
| BDF2 | $10^{-8}$ | 1747 | 3498 | 3 |
| Dormand-Prince | $10^{-6}$ | 36140 | 296305 | 13244 |

Un metodo di ordine $p$ controlla un errore locale di grandezza $h^{p + 1}$, quindi $h$ scala come $\mathrm{tol}^{1/(p + 1)}$. Per BDF2 il fattore 100 nella tolleranza prevede $100^{1/3} = 4.6$ volte più passi, e il numero aumenta di $4.4$. Per Radau IIA prevede $100^{1/6} = 2.2$, e il numero aumenta di $1.5$. Con così pochi passi, l'avvio e i limiti del controllo sulla crescita di $h$ decidono gran parte di essi.
:::

::: hint exr:stf-explicit-bound
$R$ è un polinomio di grado al più $s$ con $R(0) = 1$ e $R'(0) = 1$. Poni $P(t) = R(\frac{1}{2} \beta (t - 1))$, così che $\lvert P \rvert \le 1$ su $[-1, 1]$ e $P'(1) = \frac{1}{2} \beta$. La disuguaglianza di A. A. Markov dice $\lvert P'(t) \rvert \le s^{2} \max_{[-1, 1]} \lvert P \rvert$ su $[-1, 1]$. Per il polinomio $T_s(1 + z/s^{2})$ usa $T_s(1) = 1$ e $T_s'(1) = s^{2}$.
:::

::: hint exr:stf-pade
$N$ e $D$ nell'@eq:stf-mnd hanno grado al più $s$, e il @thm:stf-collocation-order dà $R(z) - e^{z} = O(z^{s + r + 1})$. Un'approssimazione di Padé con gradi $k$ e $j$ è l'unica funzione razionale con questi gradi che coincide con $e^{z}$ fino a $z^{k + j}$. Per Gauss $r = s$. Per Radau IIA $M(1) = 0$, quindi $N$ ha grado al più $s - 1$ e $r = s - 1$.
:::

::: hint exr:stf-barrier-two
La famiglia segue da $C_0 = \dots = C_3 = 0$ con $\alpha_2 = 1$. È zero-stabile per $-1 \le a < 1$. Poni $\zeta = (w + 1)/(w - 1)$ come nel Passo 3 e $b = (1 + a)/(1 - a) \ge 0$. Un breve calcolo dà
$$ Q(w) = \frac{\sigma}{\rho} = \frac{w}{2} - \frac{1}{6 (w + b)} . $$
Per $w > 0$ reale piccolo, $Q(w) < 0$. Questo contraddice il Passo 1.
:::

::: hint exr:stf-bdf3-angle
Per BDF$k$, $\rho(\zeta)/\sigma(\zeta) = \sum_{j = 1}^{k} \frac{1}{j} (1 - \zeta^{-1})^{j}$. Valuta $z(\theta)$ su una griglia fitta di $\theta \in (0, \pi]$, conserva i punti con $\operatorname{Re} z < 0$, che si hanno per $\theta < 1.318$, e prendi il più piccolo $\lvert \arg(-z) \rvert$. Dovresti trovare $\alpha = 86.03°$ per $\theta \approx 53.8°$, dove $z \approx -0.076 + 1.097 i$.
:::

::: hint exr:stf-dahlquist
Entrambe le dimostrazioni partono dal segno di $\operatorname{Re} (\sigma/\rho)$ all'esterno della circonferenza goniometrica. Cerca il passo che svolge il ruolo del principio di massimo nel Passo 5 e il modo in cui si trattano i poli sulla circonferenza.
:::

::: hint exr:stf-order-stars
Per $R(z) = 1/(1 - z + \frac{1}{2} z^{2} - \frac{1}{6} z^{3})$ l'ordine è 3, quindi 8 bracci si incontrano in 0. Sull'asse immaginario $\lvert 1/R(i y) \rvert^{2} = 1 - \frac{1}{12} y^{4} + \frac{1}{36} y^{6}$, che è minore di 1 vicino a $y^{2} = 2$. Quindi $A_{+}$ incontra l'asse immaginario lì. Confronta questo conteggio dei bracci con quello dei tre poli.
:::
