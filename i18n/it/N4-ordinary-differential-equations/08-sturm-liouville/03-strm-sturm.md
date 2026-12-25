---
title: I teoremi di Sturm
source: content/N4-ordinary-differential-equations/08-sturm-liouville/03-strm-sturm.md
source_hash: "4187a5ed"
translator: agent
reviewed_by: ""
---

Per un $\lambda$ fissato l'equazione $-(p y')' + q y = \lambda w y$ è $(p y')' + Q y = 0$ con $Q = \lambda w - q$. Nel 1836 Sturm studiò gli zeri delle sue soluzioni senza risolverla. I suoi risultati confrontano due equazioni: un coefficiente $Q$ più grande fa oscillare più rapidamente le soluzioni. Questa sezione dimostra il teorema di confronto e il teorema di separazione e li applica alla distanza tra gli zeri. In questa sezione $p$ è di classe $C^1$ con $p > 0$ e $Q$ è continua su un intervallo $J$.

## Gli zeri sono semplici

Sia $y \ne 0$ una soluzione di $(p y')' + Q y = 0$ su $J$. Se $y(t_0) = 0$, allora $y'(t_0) \ne 0$, altrimenti $y = 0$ per l'unicità del problema di Cauchy. Quindi ogni zero è semplice: $y$ vi cambia segno. Gli zeri non hanno punti di accumulazione in $J$. Se $t_n \to t_0$ in $J$ fossero zeri distinti, allora $y(t_0) = 0$ per continuità, e $y'(t_0) = \lim \big( y(t_n) - y(t_0) \big) / (t_n - t_0) = 0$, il che è falso. Perciò un intervallo compatto contiene solo un numero finito di zeri, e ogni zero $t_1$ che non è l'ultimo ha un successivo $t_2$, con $y \ne 0$ su $(t_1, t_2)$. Chiamiamo $t_1$ e $t_2$ zeri consecutivi.

## Il teorema di confronto

::: theorem thm:strm-comparison (Teorema di confronto di Sturm)
Sia $p$ di classe $C^1$ con $p > 0$ e siano $Q_1 \le Q_2$ continue su $J$. Sia $u \ne 0$ una soluzione di $(p u')' + Q_1 u = 0$, con zeri consecutivi $t_1 < t_2$ in $J$, e sia $v$ una soluzione di $(p v')' + Q_2 v = 0$. Allora $v$ ha uno zero in $(t_1, t_2)$, oppure $Q_1 = Q_2$ su $[t_1, t_2]$ e $v$ è un multiplo costante di $u$.
:::

::: proof
Supponiamo che $v$ non abbia zeri in $(t_1, t_2)$. Dopo un cambio di segno di $u$ o $v$ possiamo assumere $u > 0$ e $v > 0$ su $(t_1, t_2)$. Sia $W = p \, (u' v - u v')$. Come nella @prop:strm-lagrange,
$$ W' = (p u')' v - u (p v')' = (Q_2 - Q_1) \, u v \ge 0 \quad \text{on } (t_1, t_2) , $$ {#eq:strm-picone}
quindi $W$ non decresce su $[t_1, t_2]$. Poiché $u(t_1) = 0$ e $u > 0$ a destra di $t_1$, si ha $u'(t_1) > 0$, e $W(t_1) = p(t_1) u'(t_1) v(t_1) \ge 0$. Allo stesso modo $u'(t_2) < 0$ e $W(t_2) = p(t_2) u'(t_2) v(t_2) \le 0$. Una funzione che non decresce, che parte da un valore $\ge 0$ e finisce con un valore $\le 0$ è identicamente $0$ su $[t_1, t_2]$. Allora $W' = 0$, quindi $(Q_2 - Q_1) u v = 0$ su $(t_1, t_2)$, e lì $Q_1 = Q_2$, poiché $u v > 0$. Per continuità $Q_1 = Q_2$ su $[t_1, t_2]$. Ora $u$ e $v$ soddisfano la stessa equazione, e il loro wronskiano $u' v - u v' = W / p$ è $0$, quindi $v$ è un multiplo di $u$ per la @prop:lvar-wronskian-zero.
:::

Nel caso eccezionale $v = c u$ ha come zeri proprio $t_1$ e $t_2$. Quindi in tutti i casi $v$ ha uno zero nell'intervallo chiuso $[t_1, t_2]$, che è la forma in cui il Capitolo 6 ha usato il teorema. La @fig:strm-comparison mostra il caso più semplice. La funzione $\sin t$ risolve $y'' + y = 0$ e ha gli zeri consecutivi $0$ e $\pi$. Ogni soluzione $\sin(2t - \varphi)$ di $y'' + 4 y = 0$ ha uno zero in $(0, \pi)$, anzi uno o due, poiché i suoi zeri distano $\pi/2$ l'uno dall'altro.

::: figure fig:strm-comparison {fig=n4-strm-comparison width=1.0}
La soluzione $\sin t$ di $y'' + y = 0$ (linea continua) e la soluzione $\sin 2t$ di $y'' + 4 y = 0$ (linea tratteggiata) su $[0, 2\pi]$. La seconda equazione ha il coefficiente più grande, e tra due zeri consecutivi di $\sin t$ ciascuna delle sue soluzioni ha uno zero.
:::

## Il teorema di separazione

::: theorem thm:strm-separation (Teorema di separazione di Sturm)
Siano $u$ e $v$ soluzioni linearmente indipendenti di $(p y')' + Q y = 0$ su $J$. Tra due zeri consecutivi di $u$ c'è uno e un solo zero di $v$.
:::

::: proof
Il @thm:strm-comparison con $Q_1 = Q_2 = Q$ dà uno zero di $v$ in $(t_1, t_2)$, poiché $v$ non è un multiplo di $u$. Se $v$ avesse due zeri in $(t_1, t_2)$, lo stesso teorema con i ruoli di $u$ e $v$ scambiati darebbe uno zero di $u$ tra questi, il che è falso.
:::

Quindi gli zeri di due soluzioni indipendenti si alternano. La @fig:strm-interlace mostra due soluzioni di $y'' + (1 + t) y = 0$ su $[0, 10]$, un'equazione di Airy a meno di una traslazione di $t$. La soluzione $u$ con $u(0) = 0$, $u'(0) = 1$ ha gli zeri $0$, $2.16$, $3.74$, $5.09$, $6.31$, $7.43$, $8.48$ e $9.47$. La soluzione $v$ con $v(0) = 1$, $v'(0) = 0$ ha gli zeri $1.33$, $3.08$, $4.51$, $5.78$, $6.94$, $8.02$ e $9.03$, uno in ogni intervallo. Per il @thm:lvar-abel il loro wronskiano $u v' - u' v$ è costante, qui $-1$.

::: figure fig:strm-interlace {fig=n4-strm-interlace width=1.0}
Le soluzioni $u$ (linea continua, $u(0) = 0$, $u'(0) = 1$) e $v$ (linea tratteggiata, $v(0) = 1$, $v'(0) = 0$) di $y'' + (1 + t) y = 0$ su $[0, 10]$, con i loro zeri indicati. Gli zeri di $u$ e $v$ si alternano. Il coefficiente cresce da $1$ a $11$, e gli intervalli tra gli zeri si riducono da $2.16$ a $0.99$.
:::

## La distanza tra gli zeri

Il confronto con l'equazione a coefficiente costante $y'' + c y = 0$, le cui soluzioni $\sin\big( \sqrt{c} \, (t - t_1) \big)$ hanno zeri alla distanza $\pi / \sqrt{c}$, dà stime per gli intervalli.

::: example ex:strm-spacing (Stime per gli intervalli)
Sia $u \ne 0$ una soluzione di $u'' + Q u = 0$ con $0 < m \le Q \le M$ su $J$, e siano $t_1 < t_2$ zeri consecutivi di $u$. Allora
$$ \frac{\pi}{\sqrt{M}} \le t_2 - t_1 \le \frac{\pi}{\sqrt{m}} . $$
Per la minorazione applichiamo il @thm:strm-comparison a $u$ e a $v = \sin\big( \sqrt{M} (t - t_1) \big)$, che risolve $v'' + M v = 0$. Si ottiene uno zero di $v$ in $(t_1, t_2)$, oppure $v$ è un multiplo di $u$ e $t_2$ è uno zero di $v$. Il primo zero di $v$ dopo $t_1$ è $t_1 + \pi / \sqrt{M}$, quindi $t_1 + \pi / \sqrt{M} \le t_2$. Per la maggiorazione, $\sin\big( \sqrt{m} (t - t_1) \big)$ ha gli zeri consecutivi $t_1$ e $t_1 + \pi / \sqrt{m}$, e il teorema con i ruoli scambiati dà uno zero di $u$ in $(t_1, t_1 + \pi/\sqrt{m}]$. Il primo di questi zeri è $t_2$.
:::

Su un intervallo breve intorno a un punto $t$ il coefficiente $1 + t$ della @fig:strm-interlace è vicino a una costante, e gli intervalli lì sono vicini a $\pi / \sqrt{1 + t}$. Su tutto $[0, 10]$ l'esempio dà $\pi / \sqrt{11} = 0.947 \le t_2 - t_1 \le \pi$, e gli intervalli $2.16, 1.58, 1.35, \dots, 0.99$ rientrano tra questi due valori.

Il Capitolo 6 ha applicato il teorema di confronto all'equazione di Bessel in forma normale @eq:frob-bessel-normal, il cui coefficiente $1 + (\frac14 - \nu^2)/x^2$ è maggiore di $1$ per $\nu = 0$ e minore di $1$ per $\nu = 1$. La @fig:strm-bessel-zeros mostra il risultato: gli intervalli tra gli zeri di $J_0$ sono minori di $\pi$, gli intervalli tra gli zeri di $J_1$ sono maggiori di $\pi$, ed entrambi tendono a $\pi$. Gli zeri di $J_0$ e $J_1$ si alternano, come ha dimostrato l'@ex:frob-interlace. Il teorema di separazione non basta, poiché $J_0$ e $J_1$ soddisfano equazioni diverse.

::: figure fig:strm-bessel-zeros {fig=n4-strm-bessel-zeros width=1.0}
Le funzioni $\sqrt{x} \, J_0$ (linea continua) e $\sqrt{x} \, J_1$ (linea tratteggiata) su $[0, 20]$, con i loro zeri. Gli zeri di $J_0$ sono $2.405, 5.520, 8.654, \dots$ con intervalli $3.115, 3.134, 3.138, \dots$ minori di $\pi$. Gli zeri di $J_1$ sono $3.832, 7.016, 10.173, \dots$ con intervalli $3.184, 3.158, 3.150, \dots$ maggiori di $\pi$.
:::

## Equazioni oscillanti

::: definition def:strm-oscillatory (Equazione oscillante)
L'equazione $(p y')' + Q y = 0$ su $[t_0, \infty)$ è un'**equazione oscillante** quando una delle sue soluzioni $y \ne 0$ ha infiniti zeri. Altrimenti è non oscillante.
:::

::: lean def:strm-oscillatory
:::

Per il @thm:strm-separation, se una soluzione ha infiniti zeri, allora ogni soluzione ne ha infiniti, poiché ogni intervallo della prima soluzione contiene uno zero della seconda. Gli zeri di una soluzione oscillante tendono all'infinito, poiché un intervallo limitato contiene solo un numero finito di zeri. Se $Q \ge m > 0$ e $p = 1$, l'equazione è oscillante per l'@ex:strm-spacing, con intervalli lunghi al massimo $\pi / \sqrt{m}$. Il caso limite è l'equazione di Eulero.

::: example ex:strm-kneser (L'equazione di Eulero decide)
L'equazione $y'' + \frac{c}{t^2} y = 0$ su $[1, \infty)$ ha le soluzioni $t^r$ con $r (r - 1) + c = 0$, come nell'@ex:strm-euler. Per $c > \frac14$ sono $\sqrt{t} \cos(\mu \ln t - \varphi)$ con $\mu = \sqrt{c - \frac14}$, che hanno infiniti zeri. Per $c \le \frac14$ sono $c_1 t^{r_1} + c_2 t^{r_2}$, oppure $\sqrt{t} (c_1 + c_2 \ln t)$ per $c = \frac14$, e ciascuna ha al massimo uno zero in $[1, \infty)$. Consideriamo ora $y'' + Q y = 0$ con $Q$ continua. Se $Q(t) \ge c / t^2$ per un certo $c > \frac14$ e per ogni $t$ abbastanza grande, il teorema di confronto pone uno zero di $y$ tra due zeri consecutivi della soluzione di Eulero, quindi l'equazione è oscillante. Se $Q(t) \le \frac{1}{4 t^2}$ per $t \ge 1$ e $y$ avesse due zeri $t_1 < t_2$, allora la soluzione $\sqrt{t}$ dell'equazione di Eulero con $c = \frac14$ avrebbe uno zero in $[t_1, t_2]$, il che è falso. Quindi in questo caso ogni soluzione ha al massimo uno zero in $[1, \infty)$.
:::

Il criterio di Kneser nell'esempio mostra che è la grandezza di $Q$ rispetto a $\frac{1}{4 t^2}$ a decidere l'oscillazione, non il fatto che $Q$ sia positiva. L'equazione $y'' + \frac{1}{5 t^2} y = 0$ ha coefficiente positivo ed è non oscillante. L'equazione di Bessel nella forma @eq:frob-bessel-normal ha $Q \to 1$, ed è oscillante per ogni $\nu$.

::: check chk:strm-sturm
1. Dimostra che ogni soluzione di $y'' + (2 + \sin t) y = 0$ ha uno zero in ogni intervallo di lunghezza $\pi$.
2. Una soluzione di $y'' + e^t y = 0$ può avere gli zeri $0$ e $1$ e nessuno zero nel mezzo?
3. L'equazione $y'' + \frac{1}{t^2} y = 0$ su $[1, \infty)$ è oscillante?
:::
