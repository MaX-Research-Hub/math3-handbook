---
title: Soluzioni
source: content/N4-ordinary-differential-equations/08-sturm-liouville/solutions.md
source_hash: "72ae35db"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:strm-problems
1. Moltiplica per $e^{2t}$. Poiché $(e^{2t} y')' = e^{2t} (y'' + 2 y')$, l'equazione è $(e^{2t} y')' + \lambda e^{2t} y = 0$, con $p = w = e^{2t}$ e $q = 0$.
2. La condizione $y'(a) = 0$ è $\cos\alpha \, y(a) - \sin\alpha \, p(a) y'(a) = 0$ con $\alpha = \frac{\pi}{2}$. La condizione $y(b) = 0$ ha $\beta = \pi$.
3. Su $[0, 1]$ è singolare, poiché $p(t) = t$ si annulla in $0$. Su $[1, 2]$ è regolare: $p = t$ è di classe $C^1$ e positiva, $q = 0$ e $w = 1$.
:::

::: answer chk:strm-self-adjoint
1. $\langle 1, t \rangle_w = \int_{-1}^1 t (1 + t^2) \, dt = 0$, poiché la funzione integranda è dispari.
2. Per $y = t$, $L y = -(t^2)' = -2t$, e per $z = 1$, $L z = 0$. Quindi $z L y - y L z = -2t$, e $-\big( p (y' z - y z') \big)' = -(t^2)' = -2t$.
3. No. Per la @prop:strm-simple tutte le autofunzioni relative a un dato autovalore sono multipli di un'unica funzione, e $\sin t$ e $\cos t$ sono linearmente indipendenti.
:::

::: answer chk:strm-sturm
1. Sia $[s, s + \pi]$ un intervallo di questo tipo. La funzione $\sin(t - s)$ risolve $y'' + y = 0$ e ha zeri consecutivi $s$ e $s + \pi$. Poiché $2 + \sin t \ge 1$ e i due coefficienti non sono uguali nell'intervallo, il @thm:strm-comparison dà uno zero di ogni soluzione in $(s, s + \pi)$.
2. No. Su $[0, 1]$ il coefficiente soddisfa $e^t \le e$, quindi per l'@ex:strm-spacing due zeri consecutivi distano almeno $\pi / \sqrt{e} = 1.91$.
3. Sì. È l'equazione di Eulero dell'@ex:strm-kneser con $c = 1 > \frac14$, con soluzioni $\sqrt{t} \cos\big( \frac{\sqrt3}{2} \ln t - \varphi \big)$.
:::

::: answer chk:strm-pruefer
1. Per $y = \sin t$, si ha $p y' = \cos t$, quindi $\rho = 1$ e $\theta = t$. Inoltre $\theta' = 1 = \cos^2 t + \sin^2 t$, che è l'@eq:strm-pruefer con $p = 1$ e $Q = 1$.
2. $y'(a) = 0$ significa $\cos\theta(a) = 0$, quindi $\theta(a) = \frac{\pi}{2}$.
3. Per $\lambda = 1$, $y = \sin t$ e $\theta = t$, quindi $\theta(\pi, 1) = \pi$. Per $\lambda = 4$, $y = \frac12 \sin 2t$ ha gli zeri $\frac{\pi}{2}$ e $\pi$, dove l'angolo passa per $\pi$ e raggiunge $2\pi$. Quindi $\theta(\pi, 4) = 2\pi$.
:::

::: answer chk:strm-oscillation
1. Quattro, per il @thm:strm-oscillation.
2. $\ell = \int_0^1 (1 + t) \, dt = \frac32$, e $\lambda_{10} \approx (10 \pi / 1.5)^2 = 438.6$.
3. A $\lambda_3$, poiché la $k$-esima autofunzione ha $k - 1$ zeri.
:::

::: answer chk:strm-expansion
1. L'equazione $L y + c w y = \mu w y$ è $L y = (\mu - c) w y$. Quindi $y$ è un'autofunzione del nuovo problema per $\mu$ esattamente quando lo è del problema precedente per $\mu - c$, con le stesse condizioni.
2. $f = \frac{1}{\sqrt2} \varphi_1 + \frac{3}{\sqrt2} \varphi_2$, quindi $c_1 = \frac{1}{\sqrt2}$, $c_2 = \frac{3}{\sqrt2}$ e $c_k = 0$ per $k \ge 3$.
3. I numeri $1/\lambda_k$, $k \ge 1$, per la parte 1 della @prop:strm-green-compact. Il numero $0$ non è un autovalore di $K$, poiché $K f = 0$ solo per $f = 0$.
:::

::: answer chk:strm-rayleigh
1. $R[\sin \pi t] = \int_0^1 \pi^2 \cos^2 \pi t \, dt / \int_0^1 \sin^2 \pi t \, dt = \pi^2$.
2. È continua, di classe $C^1$ su $[0, \frac12]$ e su $[\frac12, 1]$, e si annulla in $0$ e $1$. La sua derivata è $\pm 1$, quindi il numeratore è $1$ e il denominatore è $2 \int_0^{1/2} t^2 \, dt = \frac{1}{12}$. Quindi $R = 12$.
3. Da $1 \le w \le 2$, segue $\frac12 \int y'^2 / \int y^2 \le R[y] \le \int y'^2 / \int y^2$. Minimizzando rispetto a $y$ si ottiene $\frac{\pi^2}{2} \le \lambda_1 \le \pi^2$.
:::

## Esercizi

::: solution exr:strm-forms
1. $(\sqrt{1 - t^2} \, y')' = \sqrt{1 - t^2} \, y'' - \frac{t}{\sqrt{1 - t^2}} y'$. Quindi dividendo per $\sqrt{1 - t^2}$ si ottiene $(\sqrt{1 - t^2} \, y')' + \frac{\lambda}{\sqrt{1 - t^2}} y = 0$, con $p = \sqrt{1 - t^2}$, $q = 0$ e $w = (1 - t^2)^{-1/2}$.
2. Moltiplicando per $e^{-t^2}$ si ottiene $(e^{-t^2} y')' + \lambda e^{-t^2} y = 0$, con $p = w = e^{-t^2}$ e $q = 0$.
3. Moltiplicando per $e^{-t}$ si ottiene $(t e^{-t} y')' + \lambda e^{-t} y = 0$, con $p = t e^{-t}$, $w = e^{-t}$ e $q = 0$.
4. Su $[-\frac12, \frac12]$ i problemi di Chebyshev e Hermite sono regolari, mentre quello di Laguerre non lo è, poiché $p = t e^{-t} \le 0$ per $t \le 0$. Su $[1, 2]$ i problemi di Hermite e Laguerre sono regolari, mentre il coefficiente $\sqrt{1 - t^2}$ di Chebyshev non è definito. Sugli intervalli completi tutti e tre sono singolari: Chebyshev ha $p(\pm 1) = 0$ e un $w$ non limitato, Hermite ha un intervallo non limitato, e Laguerre ha $p(0) = 0$ e un intervallo non limitato.
:::

::: solution exr:strm-mixed
1. $y(0) = 0$ dà $\alpha = 0$ e $y'(1) = 0$ dà $\beta = \frac{\pi}{2}$.
2. Per $\lambda = 0$ le soluzioni con $y(0) = 0$ sono $c t$ e $y'(1) = c = 0$. Per $\lambda = -\nu^2 < 0$ sono $c \sinh \nu t$ con $y'(1) = c \nu \cosh \nu \ne 0$ per $c \ne 0$. Per $\lambda = \mu^2 > 0$ sono $c \sin \mu t$ e $y'(1) = c \mu \cos \mu = 0$ richiede $\mu = (k - \frac12)\pi$. Quindi $\lambda_k = \big( (k - \frac12)\pi \big)^2$ con autofunzioni $\sin\big( (k - \frac12)\pi t \big)$. I loro zeri in $(0, 1)$ sono $t = j / (k - \frac12)$ con $1 \le j < k - \frac12$, cioè $j = 1, \dots, k - 1$.
3. La soluzione è $y = \sin(\mu t) / \mu$ con $y' = \cos \mu t$, quindi $\tan\theta = \tan(\mu t) / \mu$ e $\theta$ passa per $j \pi$ in $t = j\pi / \mu$. Per $\mu = (k - \frac12)\pi$ si ha $y'(1) = 0$ e $y(1) \ne 0$, e l'angolo ha superato i livelli $\pi, \dots, (k - 1)\pi$. Quindi $\theta(1) = \frac{\pi}{2} + (k - 1)\pi = \beta + (k - 1)\pi$.
:::

::: solution exr:strm-sine-zeros
1. $\sin 3t$ e $\cos 3t$ sono soluzioni linearmente indipendenti di $y'' + 9 y = 0$, quindi si applica il @thm:strm-separation.
2. I coefficienti $9 \le 10$ non sono uguali, quindi il caso eccezionale del @thm:strm-comparison non si verifica, e ogni soluzione di $y'' + 10 y = 0$ ha uno zero tra gli zeri consecutivi $\frac{j\pi}{3}$ e $\frac{(j+1)\pi}{3}$ di $\sin 3t$.
3. Le soluzioni sono $A \sin(\sqrt8 \, t - \varphi)$, i cui zeri consecutivi distano $\pi / \sqrt8 = 1.11 > 1$.
:::

::: solution exr:strm-rayleigh-parabola
1. $\int_0^1 (1 - 2t)^2 \, dt = \frac13$ e $\int_0^1 t^2 (1 - t)^2 \, dt = \frac{1}{30}$, quindi $R = 10$, circa l'$1.3$ per cento in più di $\pi^2 = 9.8696$.
2. $R = 12$, come nella risposta al @chk:strm-rayleigh.
3. Per $y = t - t^3$, $\int_0^1 (1 - 3t^2)^2 \, dt = \frac45$ e $\int_0^1 (t - t^3)^2 \, dt = \frac{8}{105}$, quindi $R = 10.5$. Per l'identità di Parseval, come nella dimostrazione della parte 2 del @thm:strm-rayleigh, $R[y] - \lambda_1$ è la media pesata delle distanze $\lambda_k - \lambda_1$ con pesi $c_k^2 / \sum_j c_j^2$. La funzione $t (1 - t)$ è simmetrica rispetto a $\frac12$, quindi i suoi coefficienti per i modi pari $\sin 2j\pi t$ sono $0$. Il fattore $1 + t$ rompe la simmetria e dà un coefficiente per $\sin 2\pi t$, la cui distanza $\lambda_2 - \lambda_1 = 3\pi^2$ è grande.
:::

::: solution exr:strm-lagrange
1. $L t = -1 + t^2$ e $L t^2 = -(2t + 2t^2)' + t^3 = -2 - 4t + t^3$. Allora $z L y - y L z = t^4 - t^2 + 2t + 4t^2 - t^4 = 3t^2 + 2t$, il cui integrale è $2$. Il membro di destra è $\big[ (1 + t)(t \cdot 2t - 1 \cdot t^2) \big]_0^1 = \big[ (1 + t) t^2 \big]_0^1 = 2$.
2. In $0$ entrambe le funzioni si annullano. In $1$, $y' = -y$ e $z' = -z$, quindi $y z' - y' z = -y z + y z = 0$.
3. $y = t$ e $z = 1$ soddisfano $y(0) = 0$ e $z'(0) = 0$, e $p (y z' - y' z) = -1$ in $0$. La proposizione richiede che entrambe le funzioni soddisfino la stessa condizione a ciascun estremo.
:::

::: solution exr:strm-expansion-one
1. $\langle 1, \varphi_k \rangle = \sqrt2 \int_0^1 \sin\big( (k - \frac12)\pi t \big) \, dt = \frac{\sqrt2}{(k - \frac12)\pi} \big( 1 - \cos (k - \frac12)\pi \big) = \frac{\sqrt2}{(k - \frac12)\pi}$. Per la parte 2 del @thm:strm-expansion la serie $\sum_k \langle 1, \varphi_k \rangle \varphi_k$ converge a $1$ nella norma, e $\langle 1, \varphi_k \rangle \varphi_k = \frac{2}{(k - \frac12)\pi} \sin\big( (k - \frac12)\pi t \big)$.
2. Parseval dà $\sum_k \frac{2}{(k - \frac12)^2 \pi^2} = \| 1 \|^2 = 1$, quindi $\sum_k \frac{8}{(2k - 1)^2} = \pi^2$.
3. Ogni somma parziale si annulla in $0$. Supponiamo che la serie converga uniformemente su $[0, 1]$. Allora la sua somma sarebbe continua con gli stessi coefficienti di $1$, quindi uguale a $1$ per la parte 1 del teorema, e il suo valore in $0$ sarebbe $1$. Quindi la convergenza non è uniforme vicino a $0$.
:::

::: solution exr:strm-airy-zeros
1. Su $[0, 10]$ si ha $1 \le 1 + t \le 11$, e l'@ex:strm-spacing dà $\frac{\pi}{\sqrt{11}} = 0.947 \le t_2 - t_1 \le \pi$.
2. Poiché $1 + t \ge 1$, il confronto con $\sin(t - s)$ nel @thm:strm-comparison dà uno zero in ogni intervallo aperto $(s, s + \pi)$. I tre intervalli disgiunti $(0, \pi)$, $(\pi, 2\pi)$ e $(2\pi, 3\pi)$ sono contenuti in $[0, 10]$, quindi ci sono almeno $3$ zeri. Dodici zeri occuperebbero almeno $11 \cdot 0.947 > 10$, quindi ce ne sono al massimo $11$.
3. Su $[0, 5]$ si ha $1 \le 1 + t \le 6$. Le distanze sono almeno $\pi / \sqrt6 = 1.28$, quindi ci sono al massimo $4$ zeri, e $(0, \pi)$ ne dà almeno $1$. Su $[5, 10]$ si ha $6 \le 1 + t \le 11$. Ogni intervallo aperto di lunghezza $\pi / \sqrt6 = 1.28$ contiene uno zero, e tre intervalli disgiunti stanno in $[5, 10]$, quindi ci sono almeno $3$ zeri. Le distanze sono almeno $0.947$, quindi ce ne sono al massimo $6$. Complessivamente ci sono tra $4$ e $10$ zeri in $[0, 10]$.
4. $\frac{1}{\pi} \int_0^{10} \sqrt{1 + t} \, dt = \frac{2}{3\pi} \big( 11^{3/2} - 1 \big) = 7.53$. Va d'accordo con i $7$ zeri di $u$ nella figura.
:::

::: solution exr:strm-pruefer-explicit
1. $y = \sin(\mu t)/\mu$ e $y' = \cos \mu t$, quindi $\tan\theta = y / y' = \tan(\mu t)/\mu$. L'angolo supera $j\pi$ esattamente agli zeri $j\pi / \mu$ di $y$. Se $\theta(1) = k\pi$, allora $y(1) = 0$, quindi $\mu = j\pi$ per un certo $j$, e l'angolo ha superato $\pi, \dots, (j - 1)\pi$ prima di $t = 1$, quindi $j = k$.
2. $y = \sinh(\nu t)/\nu$ e $y' = \cosh \nu t > 0$, quindi $\theta \in (0, \frac{\pi}{2})$ con $\tan\theta = \tanh(\nu t)/\nu$. Per $t = 1$ questo è al massimo $1/\nu$, quindi $\theta(1) \to 0$.
3. $\cot\theta(1) = y'(1)/y(1)$ è $\nu \coth \nu$ per $\lambda = -\nu^2$, $1$ per $\lambda = 0$ e $\mu \cot \mu$ per $\lambda = \mu^2$. Il primo decresce quando $\lambda$ cresce verso $0$, poiché $\nu \coth \nu$ cresce con $\nu$. L'ultimo ha derivata $(\sin \mu \cos \mu - \mu)/\sin^2 \mu < 0$ in $\mu$. Poiché $\cot$ decresce su ogni intervallo $(j\pi, (j + 1)\pi)$ e $\theta(1)$ è continua, $\theta(1)$ cresce tra i valori $\mu = k\pi$. Per $\mu = k\pi$ il valore $\mu \cot\mu$ salta da $-\infty$ a $+\infty$, quindi $\theta(1)$ supera $k\pi$ dal basso, e lì cresce ugualmente.
:::

::: solution exr:strm-periodic
1. Il termine di bordo è $p (y z' - y' z)$ in $2\pi$ meno il suo valore in $0$. Con $p = 1$ e valori uguali di $y, y', z, z'$ ai due estremi, è $0$. La dimostrazione del @thm:strm-real-orthogonal allora si applica senza modifiche.
2. Entrambe sono $2\pi$-periodiche e risolvono $-y'' = y$. La dimostrazione della @prop:strm-simple usa il fatto che le autofunzioni soddisfano entrambe una condizione separata in $a$, il che impone che il loro wronskiano si annulli lì. Le condizioni periodiche non danno alcuna condizione che coinvolga solo l'estremo $a$, e il wronskiano di $\cos t$ e $\sin t$ è $1$.
3. Le autofunzioni $A \sin(n t + \varphi)$ hanno $2n$ zeri in $[0, 2\pi)$: $2n - 1$ in $(0, 2\pi)$ quando uno zero è in $0$, e $2n$ altrimenti. Il numero non è $k - 1$ per la $k$-esima autofunzione, e non è nemmeno determinato dall'autovalore.
:::

::: solution exr:strm-lower-bound
1. Sia $L y = \lambda w y$ con $y \ne 0$ reale. L'integrazione per parti dà $\lambda \int w y^2 = \int (p y'^2 + q y^2) + \cot\alpha \, y(a)^2 - \cot\beta \, y(b)^2$, dove un termine va omesso per $\alpha = 0$ o $\beta = \pi$. Per gli angoli dati si ha $\cot\alpha \ge 0$ e $\cot\beta \le 0$, quindi $\lambda \int w y^2 \ge \int q y^2 \ge \min(q/w) \int w y^2$.
2. Se $q \ge 0$, allora $\lambda \ge 0$, e $\lambda = 0$ richiede $\int p y'^2 = 0$, quindi $y$ è una costante $c \ne 0$, e allora $q = 0$ ed entrambi i termini al bordo si annullano: $\cot\alpha = \cot\beta = 0$, il problema di Neumann con $q = 0$.
3. La condizione $y'(1) = 2 y(1)$ ha $\cot\beta = 2$, quindi $\beta < \frac{\pi}{2}$. Per $\lambda = -\nu^2$ la soluzione $\sinh \nu t$ la soddisfa quando $\nu \cosh\nu = 2 \sinh \nu$, cioè $\tanh \nu = \frac{\nu}{2}$. Il metodo di Newton dà $\nu = 1.9150$, quindi $\lambda = -3.6673$ è un autovalore.
:::

::: solution exr:strm-compute
1. I primi cinque autovalori sono $6.637406$, $35.709789$, $93.272832$, $179.570578$ e $294.623875$.
2. Le autofunzioni hanno $0$, $1$, $2$, $3$ e $4$ zeri in $(0, 1)$, come afferma il @thm:strm-oscillation.
3. Gli scostamenti sono $-0.3206$, $-0.4242$, $-0.4533$, $-0.4664$ e $-0.4738$, in cammino verso $-\frac12$ come nella @fig:strm-weyl.
4. Per $\lambda_5$ gli errori con $n = 250, 500, 1000$ passi sono $0.368$, $0.0369$ e $0.00235$. I rapporti $10.0$ e $15.7$ tendono a $16 = 2^4$, il fattore di un metodo di ordine $4$. Il primo rapporto è più lontano da $16$, poiché per $n = 250$ l'errore non ha ancora raggiunto la sua forma asintotica $C n^{-4}$.
:::

::: solution exr:strm-lean
La derivata di $t \mapsto n \pi t$ è $n\pi$, da `hasDerivAt_id` e `HasDerivAt.const_mul`. La regola della catena nella forma `HasDerivAt.sin` e `HasDerivAt.cos` dà le due derivate, e `ring` fa coincidere le espressioni. I valori in $0$ e $1$ seguono da `Real.sin_zero` e `Real.sin_nat_mul_pi`, che `simp` trova. Il file è stato verificato con Mathlib.

```lean
open Real

theorem sin_mode_deriv (n t : ℝ) :
    HasDerivAt (fun t => Real.sin (n * π * t)) (n * π * Real.cos (n * π * t)) t := by
  have h : HasDerivAt (fun t => n * π * t) (n * π) t := by
    simpa using (hasDerivAt_id t).const_mul (n * π)
  convert h.sin using 1
  ring

theorem sin_mode_deriv2 (n t : ℝ) :
    HasDerivAt (fun t => n * π * Real.cos (n * π * t))
      (-(n * π) ^ 2 * Real.sin (n * π * t)) t := by
  have h : HasDerivAt (fun t => n * π * t) (n * π) t := by
    simpa using (hasDerivAt_id t).const_mul (n * π)
  convert h.cos.const_mul (n * π) using 1
  ring

theorem sin_mode_ends (n : ℕ) :
    Real.sin ((n : ℝ) * π * 0) = 0 ∧ Real.sin ((n : ℝ) * π * 1) = 0 := by
  constructor
  · simp
  · simp
```
:::

::: solution exr:strm-picone
1. Sia $F = \frac{u}{v} (p_1 u' v - p_2 u v') = p_1 u u' - p_2 u^2 \frac{v'}{v}$. Con $(p_1 u')' = -Q_1 u$ e $(p_2 v')' = -Q_2 v$,
$$ F' = -Q_1 u^2 + p_1 u'^2 + Q_2 u^2 - p_2 \Big( \frac{2 u u' v'}{v} - \frac{u^2 v'^2}{v^2} \Big) , $$
e il membro di destra dell'identità si sviluppa nella stessa espressione.
2. Se $v \ne 0$ su $[t_1, t_2]$, allora $F$ è di classe $C^1$ lì e si annulla in $t_1$ e $t_2$, dove $u = 0$. Quindi l'integrale del membro di destra è $0$. Tutti e tre i termini non sono negativi, quindi ciascuno si annulla, e $u' v - u v' = 0$ dà $(u/v)' = 0$. Allora $u = c v$, e $u(t_1) = 0$ con $v(t_1) \ne 0$ dà $c = 0$, quindi $u = 0$, il che è assurdo.
3. Quindi $v$ ha uno zero in $[t_1, t_2]$. Per $p_1 = p_2$ questa è la forma del @thm:strm-comparison con l'intervallo chiuso, enunciata dopo la sua dimostrazione, che include il caso eccezionale $v = c u$. L'identità la estende al caso $p_1 \ge p_2$.
:::

::: solution exr:strm-liouville
1. Scriviamo $' = d/dt$ e usiamo $s' = \sqrt{w/p}$, quindi $p s' = \sqrt{p w} = m^2$. Allora $p y' = p s' (u/m)_s = m u_s - u m_s$ e $(p y')' = s' (m u_{ss} - u m_{ss})$. L'equazione diventa $-s' (m u_{ss} - u m_{ss}) + q u / m = \lambda w u / m$. Dividendo per $s' m$ e usando $s' m^2 = w$ si ottiene $-u_{ss} + \big( \frac{q}{w} + \frac{m_{ss}}{m} \big) u = \lambda u$. Poiché $m > 0$, $u$ si annulla esattamente dove si annulla $y$.
2. L'angolo di Prüfer di $u$ soddisfa l'@eq:strm-pruefer con $p = 1$ e $Q = \lambda - \tilde q$, che sta tra $\lambda - C$ e $\lambda + C$. Per il @lem:strm-angle-comparison, $\theta_{\lambda - C} \le \theta \le \theta_{\lambda + C}$, dove $\theta_\mu$ è l'angolo relativo al valore costante $\mu$ con la stessa condizione iniziale $0$. Per $\mu > 0$ l'angolo $\theta_\mu$ è quello di $\sin(\sqrt\mu \, s)$, quindi $\theta_\mu(\ell) \ge k\pi$ esattamente quando $\sqrt\mu \, \ell \ge k\pi$, mentre per $\mu \le 0$ resta inferiore a $\pi$. Per $\lambda = \lambda_k$ l'angolo è $k\pi$ in $\ell$, quindi $\theta_{\lambda_k + C}(\ell) \ge k\pi$ dà $\lambda_k + C \ge (k\pi/\ell)^2$ e $\theta_{\lambda_k - C}(\ell) \le k\pi$ dà $\lambda_k - C \le (k\pi/\ell)^2$.
3. Quindi $\lambda_k = (k\pi/\ell)^2 + O(1)$, il che implica l'@eq:strm-weyl. Per l'@ex:strm-euler, $s = \ln(1 + t)$, $\ell = \ln 2$ e $m = (1 + t)^{-1/2} = e^{-s/2}$, quindi $\tilde q = m_{ss}/m = \frac14$ e $C = \frac14$. Gli autovalori esatti $(k\pi/\ln 2)^2 + \frac14$ raggiungono la maggiorazione.
:::

::: solution exr:strm-green-sum
1. Per l'@eq:bvp-green-eigen, $\int_0^1 G_0(t, s) \sin(k\pi s) \, ds = \sin(k\pi t)/(k\pi)^2$, che è $K \varphi_k = \varphi_k / \lambda_k$ moltiplicato per $\sqrt2$.
2. $\varphi_k(\frac12)^2 = 2 \sin^2 \frac{k\pi}{2}$ vale $2$ per $k$ dispari e $0$ per $k$ pari, quindi il membro di sinistra è $\frac{2}{\pi^4} \sum_{k \text{ dispari}} k^{-4} = \frac{1}{48}$. A destra, $G_0(\frac12, s) = \frac{s}{2}$ per $s \le \frac12$ e $\frac{1 - s}{2}$ per $s \ge \frac12$, quindi $\int_0^1 G_0(\frac12, s)^2 \, ds = 2 \int_0^{1/2} \frac{s^2}{4} \, ds = \frac{1}{48}$.
3. I coefficienti di $g = G_0(\frac12, \cdot)$ sono $\langle g, \varphi_k \rangle = K \varphi_k(\frac12) = \varphi_k(\frac12)/\lambda_k$, quindi il membro di sinistra è $\sum_k \langle g, \varphi_k \rangle^2$. L'identità di Parseval nella parte 2 del @thm:strm-expansion dice che è uguale a $\| g \|^2$, il membro di destra.
:::

::: solution exr:strm-interlace-modes
1. $y_k$ risolve $(p y')' + Q_k y = 0$ con $Q_k = \lambda_k w - q$, e $Q_{k+1} - Q_k = (\lambda_{k+1} - \lambda_k) w > 0$. Quindi il caso eccezionale del @thm:strm-comparison è escluso, e $y_{k+1}$ ha uno zero strettamente compreso tra due zeri consecutivi di $y_k$. Con condizioni di Dirichlet, $a$ e $b$ sono zeri di $y_k$.
2. Gli zeri $a = z_0 < z_1 < \dots < z_k = b$ di $y_k$ formano $k$ intervalli, e ciascuno contiene uno zero di $y_{k+1}$ nel suo interno. Per il @thm:strm-oscillation, $y_{k+1}$ ha esattamente $k$ zeri in $(a, b)$, quindi ogni intervallo ne contiene esattamente uno.
3. $y_2$ ha lo zero $0.4142$, e $y_3$ ha gli zeri $0.2599$ e $0.5874$, uno in ciascuno degli intervalli $(0, 0.4142)$ e $(0.4142, 1)$. $y_4$ ha gli zeri $0.1892$, $0.4142$ e $0.6818$, uno in ciascuno degli intervalli $(0, 0.2599)$, $(0.2599, 0.5874)$ e $(0.5874, 1)$.
:::

::: solution exr:strm-sturm-paper
1. La prima parte dice che $V''$ si annulla e cambia segno tra $x$ e $X$ un numero di volte pari a quello di $V'$ o superiore. Inoltre, contando a partire da $x$, ogni zero di $V'$ è maggiore dello zero di $V''$ di rango corrispondente.
2. Con $V = \rho \sin\theta$ e $K \frac{dV}{dx} = \rho \cos\theta$, il rapporto $K \frac{dV}{dx} / V$ è $\cot\theta$. La condizione dice $\cot\theta''(x) \le \cot\theta'(x)$, e poiché $\cot$ decresce su $(0, \pi)$, questo significa $\theta''(x) \ge \theta'(x)$.
3. Gli angoli soddisfano $\theta' = f'(x, \theta)$ e $\theta'' = f''(x, \theta)$ con $f = \frac{\cos^2\theta}{K} + G \sin^2\theta$. Da $K'' \le K'$ e $G'' \ge G'$ si ottiene $f' \le f''$. Per il @lem:strm-angle-comparison, $\theta' \le \theta''$ su $[x, X]$. Lo zero $j$-esimo di $V'$ dopo $x$ è il punto in cui $\theta'$ raggiunge $j\pi$, e in quel punto $\theta'' \ge j\pi$, quindi $V''$ ha il suo $j$-esimo zero lì o prima. Poiché $\theta''(X) \ge \theta'(X)$, l'angolo di $V''$ supera un numero di livelli $j\pi$ almeno pari a quello di $V'$.
4. Sturm prende $G(x, m)$ non decrescente e $K(x, m)$ non crescente in $m$, da $G', K'$ in $m'$ a $G'', K''$ in $m''$, e un rapporto iniziale non crescente. Afferma che l'eccesso del numero di cambi di segno di $V''$ in $[x, X]$ rispetto a quello di $V'$ è esattamente il numero di cambi di segno di $V(X, m)$ quando $m$ cresce da $m'$ a $m''$. In termini di angolo, il lemma mostra che $\theta(X, m)$ non decresce in $m$. Ogni volta che supera un multiplo di $\pi$, $V(X, m)$ cambia segno, e la soluzione guadagna uno zero interno all'intervallo. Con $G = \lambda w - q$, $K = p$ e il parametro $\lambda$, la crescenza stretta di $\theta(b, \lambda)$ è la @prop:strm-pruefer-monotone, e contando i livelli $k\pi$ superati si ottiene il @thm:strm-oscillation.
:::

::: solution exr:strm-liouville-paper
1. La sua equazione è $g \frac{\partial u}{\partial t} = \frac{\partial}{\partial x}\big( k \frac{\partial u}{\partial x} \big) - l u$, con $\frac{\partial u}{\partial x} - h u = 0$ in $x$ e $\frac{\partial u}{\partial x} + H u = 0$ in $X$. Le funzioni $V$ risolvono la sua equazione (A), $\frac{d}{dx}\big( k \frac{dV}{dx} \big) + (g r - l) V = 0$, con le stesse condizioni (B). Quindi $p = k$, $q = l$, $w = g$ e $\lambda = r$.
2. In $x$ la condizione è $k V' = h k \, V$, quindi $\cot\alpha = h k$, con $\alpha \in (0, \frac{\pi}{2}]$ per $0 \le h < \infty$ e $\alpha = 0$ per $h = \infty$. In $X$, $k V' = -H k \, V$, quindi $\cot\beta = -H k$, con $\beta \in [\frac{\pi}{2}, \pi)$, e $\beta = \pi$ per $H = \infty$. Questi sono gli angoli dell'@exr:strm-lower-bound, e la sua identità dà $r \int g V^2 \ge \int l V^2$. Se $l \ge 0$ non è $0$ ovunque, il membro di destra è positivo, poiché $V$ ha solo zeri isolati.
3. Le radici sono distinte se la funzione in (C) cambia segno a ogni radice. In questo capitolo questo corrisponde alla crescenza stretta di $\theta(b, \lambda)$ nella @prop:strm-pruefer-monotone, per cui ogni livello viene attraversato una sola volta, insieme alla @prop:strm-simple, per cui ogni autovalore ha un'unica autofunzione.
4. $u(x, t) = \sum_n A_n e^{-r_n t} V_n(x)$ con $A_n = \int_x^X g f V_n \, dx / \int_x^X g V_n^2 \, dx$, i coefficienti per il prodotto interno pesato con peso $g$.
:::
