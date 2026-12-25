---
title: Esercizi
source: content/N4-ordinary-differential-equations/08-sturm-liouville/exercises.md
source_hash: "760652c2"
translator: agent
reviewed_by: ""
---

::: exercise exr:strm-forms {level=1}
Scrivi ogni equazione nella forma $(p y')' - q y + \lambda w y = 0$ e indica $p$, $q$ e $w$.

1. L'equazione di Chebyshev, $(1 - t^2) y'' - t y' + \lambda y = 0$ su $(-1, 1)$.
2. L'equazione di Hermite, $y'' - 2 t y' + \lambda y = 0$ su $\mathbb{R}$.
3. L'equazione di Laguerre, $t y'' + (1 - t) y' + \lambda y = 0$ su $(0, \infty)$.
4. Quali dei tre problemi sono regolari su $[-\frac12, \frac12]$, su $[1, 2]$ e sull'intero intervallo dato?
:::

::: exercise exr:strm-mixed {level=1}
Considera $-y'' = \lambda y$ su $[0, 1]$ con $y(0) = 0$ e $y'(1) = 0$.

1. Trova gli angoli $\alpha$ e $\beta$ delle condizioni.
2. Trova gli autovalori e le autofunzioni e verifica che la $k$-esima autofunzione ha $k - 1$ zeri in $(0, 1)$.
3. Trova l'angolo di Prüfer $\theta(1, \lambda)$ della soluzione con $y(0) = 0$, $y'(0) = 1$ per $\lambda > 0$ e verifica che è uguale a $\beta + (k - 1)\pi$ in $\lambda_k$.
:::

::: exercise exr:strm-sine-zeros {level=1}
1. Dimostra con il @thm:strm-separation che tra due zeri consecutivi di $\sin 3t$ si trova uno e un solo zero di $\cos 3t$.
2. Dimostra con il @thm:strm-comparison che tra due zeri consecutivi di $\sin 3t$ si trova uno zero di ogni soluzione di $y'' + 10 y = 0$.
3. Dimostra che nessuna soluzione non nulla di $y'' + 8 y = 0$ ha due zeri in un intervallo di lunghezza $1$.
:::

::: exercise exr:strm-rayleigh-parabola {level=1}
Per $-y'' = \lambda y$ su $[0, 1]$ con $y(0) = y(1) = 0$:

1. Calcola $R[t (1 - t)]$ e confronta con $\lambda_1 = \pi^2$.
2. Calcola $R[\min(t, 1 - t)]$.
3. Calcola $R[t (1 - t)(1 + c t)]$ per $c = 1$. Perché è maggiore che per $c = 0$?
:::

::: exercise exr:strm-lagrange {level=2}
Sia $L y = -((1 + t) y')' + t y$ su $[0, 1]$.

1. Calcola $L y$ e $L z$ per $y = t$ e $z = t^2$ e verifica l'@eq:strm-green calcolando entrambi i membri.
2. Dimostra che il termine di bordo dell'@eq:strm-green si annulla per tutte le $y$, $z$ con $y(0) = z(0) = 0$ e $y'(1) + y(1) = z'(1) + z(1) = 0$.
3. Trova funzioni $y$ e $z$ con $y(0) = 0$ e $z'(0) = 0$ per cui il termine di bordo in $0$ non è $0$. Perché questo non contraddice la @prop:strm-lagrange?
:::

::: exercise exr:strm-expansion-one {level=2}
Le autofunzioni dell'@exr:strm-mixed, normalizzate, sono $\varphi_k = \sqrt2 \sin\big( (k - \frac12) \pi t \big)$.

1. Calcola i coefficienti di $f = 1$ e mostra che $1 = \sum_{k \ge 1} \frac{2}{(k - \frac12)\pi} \sin\big( (k - \frac12)\pi t \big)$ nella norma dell'integrale.
2. Usa l'identità di Parseval del @thm:strm-expansion per mostrare che $\sum_{k \ge 1} \frac{1}{(2k - 1)^2} = \frac{\pi^2}{8}$.
3. La funzione $1$ non soddisfa la condizione in $0$. Che cosa significa questo per la convergenza della serie in $t = 0$?
:::

::: exercise exr:strm-airy-zeros {level=2}
Considera $y'' + (1 + t) y = 0$ su $[0, 10]$, come nella @fig:strm-interlace.

1. Dimostra che zeri consecutivi di una soluzione $y \ne 0$ hanno distanza compresa tra $\frac{\pi}{\sqrt{11}}$ e $\pi$.
2. Deduci che ogni soluzione $y \ne 0$ ha almeno $3$ e al massimo $11$ zeri in $[0, 10]$.
3. Dividi $[0, 10]$ in $[0, 5]$ e $[5, 10]$ e migliora entrambe le stime.
4. Su un intervallo breve vicino a $t$ gli zeri hanno distanza circa $\pi / \sqrt{1 + t}$. Stima il numero di zeri in $(0, 10]$ con $\frac{1}{\pi} \int_0^{10} \sqrt{1 + t} \, dt$ e confronta con i $7$ zeri di $u$ nella @fig:strm-interlace.
:::

::: exercise exr:strm-pruefer-explicit {level=2}
Per $-y'' = \lambda y$ su $[0, 1]$ con $y(0) = 0$, sia $\theta(t, \lambda)$ l'angolo di Prüfer con $\theta(0) = 0$.

1. Per $\lambda = \mu^2 > 0$ mostra che $\tan\theta = \frac{\tan \mu t}{\mu}$ e che $\theta(1, \lambda) = k\pi$ esattamente quando $\mu = k\pi$.
2. Per $\lambda = -\nu^2 < 0$ mostra che $\tan\theta = \frac{\tanh \nu t}{\nu}$ e che $\theta(1, \lambda) \to 0$ per $\nu \to \infty$.
3. Verifica direttamente che $\theta(1, \lambda)$ cresce con $\lambda$.
:::

::: exercise exr:strm-periodic {level=2}
Considera $-y'' = \lambda y$ su $[0, 2\pi]$ con $y(0) = y(2\pi)$ e $y'(0) = y'(2\pi)$.

1. Mostra che il termine di bordo dell'@eq:strm-green si annulla per due funzioni che soddisfano queste condizioni, quindi gli autovalori sono reali e le autofunzioni relative ad autovalori diversi sono ortogonali.
2. Mostra che $\cos t$ e $\sin t$ sono autofunzioni indipendenti relative allo stesso autovalore. Quale passo della dimostrazione della @prop:strm-simple non funziona?
3. Quanti zeri in $(0, 2\pi)$ hanno le autofunzioni relative a $\lambda = n^2$? Confronta con il @thm:strm-oscillation.
:::

::: exercise exr:strm-lower-bound {level=2}
Siano $0 \le \alpha \le \frac{\pi}{2}$ e $\frac{\pi}{2} \le \beta \le \pi$ nell'@eq:strm-conditions.

1. Moltiplica $L y = \lambda w y$ per $y$, integra per parti e mostra che ogni autovalore soddisfa $\lambda \ge \min_{[a, b]} q / w$.
2. Deduci che tutti gli autovalori sono positivi quando $q \ge 0$ e il problema non è il problema di Neumann con $q = 0$.
3. Mostra con un esempio che la minorazione non vale per $\beta < \frac{\pi}{2}$: trova un autovalore negativo di $-y'' = \lambda y$ su $[0, 1]$ con $y(0) = 0$ e $y'(1) = 2 y(1)$.
:::

::: exercise exr:strm-compute {level=2 compute=true}
Programma l'@alg:strm-pruefer-shoot con il tuo risolutore di Runge-Kutta, oppure usa il pacchetto Go `sturm`.

1. Calcola i primi cinque autovalori di $-((1 + t) y')' + t y = \lambda y$ su $[0, 1]$ con $y(0) = 0$ e $y'(1) + y(1) = 0$, il problema della @fig:strm-weyl.
2. Per ciascuno di essi, calcola l'autofunzione e conta i suoi zeri in $(0, 1)$.
3. Calcola $\ell \sqrt{\lambda_k} / \pi - k$ per $k = 1, \dots, 5$ con $\ell = 2(\sqrt2 - 1)$.
4. Ripeti il punto 1 con $n = 250, 500, 1000$ passi di Runge-Kutta e stima come l'errore su $\lambda_5$ diminuisce quando $n$ cresce.
:::

::: exercise exr:strm-lean {level=2 lean=true}
La funzione $y = \sin(n \pi t)$ è un'autofunzione di $-y'' = \lambda y$ su $[0, 1]$ con condizioni di Dirichlet. Dimostra in Lean, con `HasDerivAt`, che la sua derivata è $n\pi \cos(n \pi t)$, che la derivata di $n\pi \cos(n\pi t)$ è $-(n\pi)^2 \sin(n\pi t)$ e che $\sin(n\pi \cdot 0) = \sin(n \pi \cdot 1) = 0$ per un numero naturale $n$.
:::

::: lean exr:strm-lean
:::

::: exercise exr:strm-picone {level=3}
Siano $p_1 \ge p_2 > 0$ di classe $C^1$ e $Q_1 \le Q_2$ continue su $J$. Sia $u \ne 0$ una soluzione di $(p_1 u')' + Q_1 u = 0$ con zeri consecutivi $t_1 < t_2$ e sia $v$ una soluzione di $(p_2 v')' + Q_2 v = 0$.

1. Dove $v \ne 0$, dimostra l'identità di Picone
$$ \Big( \frac{u}{v} \big( p_1 u' v - p_2 u v' \big) \Big)' = (Q_2 - Q_1) u^2 + (p_1 - p_2) u'^2 + p_2 \frac{(u' v - u v')^2}{v^2} . $$
2. Supponiamo che $v$ non abbia zeri in $[t_1, t_2]$. Integra l'identità e dimostra che $v$ è un multiplo di $u$, il che è assurdo.
3. Deduci il teorema: $v$ ha uno zero in $[t_1, t_2]$. Quale caso del @thm:strm-comparison generalizza?
:::

::: exercise exr:strm-liouville {level=3}
Siano $p$ e $w$ di classe $C^2$ con $p, w > 0$ su $[a, b]$. Sia $s(t) = \int_a^t \sqrt{w / p} \, d\tau$, $\ell = s(b)$, $m = (p w)^{1/4}$ e $y(t) = u(s(t)) / m(t)$.

1. Mostra che $-(p y')' + q y = \lambda w y$ diventa $-u_{ss} + \tilde q \, u = \lambda u$ su $[0, \ell]$ con $\tilde q = \frac{q}{w} + \frac{1}{m} \frac{d^2 m}{d s^2}$ e che le condizioni di Dirichlet restano condizioni di Dirichlet.
2. Sia $|\tilde q| \le C$. Usa il @lem:strm-angle-comparison con i coefficienti costanti $\lambda - C$ e $\lambda + C$ per mostrare che con condizioni di Dirichlet
$$ \Big( \frac{k\pi}{\ell} \Big)^2 - C \le \lambda_k \le \Big( \frac{k\pi}{\ell} \Big)^2 + C . $$
3. Deduci l'@eq:strm-weyl e verifica le stime per la corda dell'@ex:strm-euler, dove $\tilde q$ è costante.
:::

::: exercise exr:strm-green-sum {level=3}
Per $-y'' = \lambda y$ su $[0, 1]$ con condizioni di Dirichlet, la funzione di Green è la funzione a tenda $G_0$ dell'@eq:bvp-green-tent, $w = 1$, $\lambda_k = (k\pi)^2$ e $\varphi_k = \sqrt2 \sin k\pi t$.

1. Verifica che $K \varphi_k = \varphi_k / \lambda_k$ calcolando l'integrale.
2. La dimostrazione del @thm:strm-expansion usa $\sum_k \varphi_k(t)^2 / \lambda_k^2 \le \int_0^1 G_0(t, s)^2 \, ds$. Calcola entrambi i membri in $t = \frac12$, usando $\sum_{k \text{ dispari}} k^{-4} = \frac{\pi^4}{96}$, e mostra che sono uguali.
3. Spiega l'uguaglianza con l'identità di Parseval per la funzione $G_0(\frac12, \cdot)$.
:::

::: exercise exr:strm-interlace-modes {level=3}
Siano $y_k$ e $y_{k + 1}$ autofunzioni di un problema regolare con condizioni di Dirichlet.

1. Mostra con il @thm:strm-comparison che tra due zeri consecutivi di $y_k$ in $[a, b]$ si trova uno zero di $y_{k + 1}$.
2. Usa il conteggio degli zeri del @thm:strm-oscillation per mostrare che uno e un solo zero di $y_{k + 1}$ si trova in ciascuno dei $k$ intervalli tra zeri consecutivi di $y_k$, estremi inclusi.
3. Verificalo per gli zeri $2^{j/k} - 1$ dei modi @eq:strm-euler con $k = 2$ e $k = 3$.
:::

::: exercise exr:strm-sturm-paper {level=4 source=sturm1836}
Nel n. XII della sua memoria [@sturm1836] Sturm confronta due equazioni $\frac{d}{dx}\big( K' \frac{dV'}{dx} \big) + G' V' = 0$ e $\frac{d}{dx}\big( K'' \frac{dV''}{dx} \big) + G'' V'' = 0$ su $[x, X]$, con $G'' \ge G'$, $0 < K'' \le K'$ e il rapporto $K'' \frac{dV''}{dx} / V''$ all'estremo sinistro non maggiore di $K' \frac{dV'}{dx} / V'$.

1. Leggi l'enunciato del teorema nel n. XII e traducine la prima parte. Che cosa dice sul numero di cambi di segno di $V''$ e $V'$ e sugli zeri dello stesso ordine?
2. Scrivi la condizione sul rapporto con gli angoli di Prüfer $\theta'$ e $\theta''$ di $V'$ e $V''$ all'estremo sinistro e mostra che significa $\theta''(x) \ge \theta'(x)$ quando entrambi gli angoli appartengono a $(0, \pi)$.
3. Dimostra la prima parte con il @lem:strm-angle-comparison.
4. Nella seconda parte Sturm fa dipendere $G$ e $K$ da un parametro $m$. Spiega come questo porta alla @prop:strm-pruefer-monotone.
:::

::: exercise exr:strm-liouville-paper {level=4 source=liouville1836}
Liouville inizia la sua memoria [@liouville1836] con il calore in una barra in cui calore specifico $g$, conducibilità $k$ ed emissività $l$ variano da punto a punto.

1. Leggi la sezione I. Scrivi la sua equazione per la temperatura e le sue condizioni agli estremi $x$ e $X$, e la sua equazione per le funzioni $V$, nella notazione della @def:strm-problem. Quali delle sue lettere corrispondono a $p$, $q$, $w$ e $\lambda$?
2. Trova gli angoli $\alpha$ e $\beta$ delle sue condizioni, per $0 \le h, H \le \infty$. Usa l'@exr:strm-lower-bound e la sua dimostrazione per mostrare che i valori del suo parametro sono positivi quando $l \ge 0$ non è identicamente nullo.
3. In una nota a piè di pagina afferma che le radici della sua equazione (C) per il parametro sono tutte distinte, come dimostrò Sturm. Quali risultati di questo capitolo corrispondono a questa affermazione?
4. Scrivi la soluzione del suo problema di calore come serie nelle $V$, con i coefficienti dati dal prodotto interno pesato.
:::
