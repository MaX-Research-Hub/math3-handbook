---
title: Orbite periodiche
source: content/N10-dynamical-systems/03-stable-manifolds/05-stm-periodic-orbits.md
source_hash: "02c10ace"
translator: agent
reviewed_by: ""
---

Un'orbita periodica iperbolica di un flusso ha anche le sue varietà stabile e instabile, e l'applicazione di Poincaré le riduce alle varietà di un punto fisso. Ogni soluzione sulla varietà stabile si avvicina sempre più all'orbita, e fa di più: si sincronizza con una particolare soluzione sull'orbita. In $\mathbb{R}^3$ le varietà sono superfici, e il segno di un moltiplicatore decide se sono cilindri o nastri di Möbius.

## Le varietà di un'orbita periodica

Sia $\Gamma$ un'orbita periodica di periodo $T$ di $x' = f(x)$, con $f$ di classe $C^k$ su un aperto di $\mathbb{R}^n$. Sia $p \in \Gamma$, sia $\Sigma$ un iperpiano per $p$ trasversale a $f(p)$, e sia $P$ l'applicazione di Poincaré del @thm:orb-poincare-map. Supponi che $\Gamma$ sia iperbolica (@def:hgr-hyperbolic-cycle), con $n_s$ dei suoi moltiplicatori non banali dentro la circonferenza unitaria e $n_u$ fuori, così che $n_s + n_u = n - 1$. L'*insieme stabile* di $\Gamma$ è l'insieme $W^s(\Gamma)$ dei punti $x$ la cui distanza $\operatorname{dist}(\varphi_t(x), \Gamma)$ da $\Gamma$ tende a $0$ per $t \to \infty$, e l'*insieme instabile* $W^u(\Gamma)$ è definito con $t \to -\infty$.

::: theorem thm:stm-periodic-orbit (Varietà di un'orbita periodica)
Con queste ipotesi sia $W^s_{\mathrm{loc}}(p)$ la varietà stabile locale di $p$ per $P$, un disco di classe $C^k$ di dimensione $n_s$ in $\Sigma$.

1. L'applicazione $(t, x) \mapsto \varphi_t(x)$ da $\mathbb{R} \times W^s_{\mathrm{loc}}(p)$ a $\mathbb{R}^n$ è di classe $C^k$ con derivata iniettiva, quindi la sua immagine è una superficie di classe $C^k$ e dimensione $n_s + 1$ vicino a ogni suo punto. Contiene $\Gamma$.
2. Un punto vicino a $\Gamma$ appartiene a $W^s(\Gamma)$ se e solo se la sua soluzione incontra $W^s_{\mathrm{loc}}(p)$.
3. Ogni $x \in W^s(\Gamma)$ ha una *fase asintotica*: esiste $y \in \Gamma$ tale che $\lVert \varphi_t(x) - \varphi_t(y) \rVert \to 0$ con convergenza esponenziale per $t \to \infty$.

Lo stesso vale per $W^u(\Gamma)$ con $t \to -\infty$ e la dimensione $n_u + 1$.
:::

::: proof
Per la @prop:hgr-cycle-multipliers gli autovalori di $DP(p)$ sono i moltiplicatori non banali, quindi $p$ è un punto fisso iperbolico di $P$, e il @thm:stm-smooth dà il disco $W^s_{\mathrm{loc}}(p) = W^s_{B_r}(p)$.

1. L'applicazione è di classe $C^k$ per il @thm:dep-differentiable. La sua derivata in $(t, x)$ manda $(s, v)$, con $v$ tangente al disco, in $s f(\varphi_t(x)) + D\varphi_t(x) v = D\varphi_t(x) \big( s f(x) + v \big)$, poiché $D\varphi_t(x) f(x) = f(\varphi_t(x))$. La matrice $D\varphi_t(x)$ è invertibile e $f(x)$ non è tangente a $\Sigma$ per $x$ vicino a $p$, quindi la derivata è iniettiva. L'immagine contiene l'orbita di $p$, che è $\Gamma$.

2. Sia $x_0 \in W^s_{\mathrm{loc}}(p)$. Allora $P^m(x_0) \to p$, e fra due intersezioni con $\Sigma$ la soluzione resta vicina all'arco di $\Gamma$ che va da $p$ a $p$, per la dipendenza continua dal dato iniziale (@thm:dep-continuous). Quindi $\operatorname{dist}(\varphi_t(x_0), \Gamma) \to 0$. Viceversa, se la distanza tende a $0$, da un certo istante in poi la soluzione sta in un tubo sottile attorno a $\Gamma$. Lì incontra $\Sigma$ una volta per giro vicino a $p$, nei punti $x_m = P^m(x_0)$, e l'unico punto di $\Gamma$ su $\Sigma$ vicino a $p$ è $p$, quindi $x_m \to p$. Per $m$ grande tutti gli $x_m$ stanno in $B_r$, quindi $x_m \in W^s_{\mathrm{loc}}(p)$.

3. Sia $x_0 \in W^s_{\mathrm{loc}}(p)$ un punto della soluzione di $x$, così che $\lVert P^m(x_0) - p \rVert \le \mu^{-m} r$ con $\mu > 1$. Il tempo di ritorno $\tau$ è di classe $C^1$ con $\tau(p) = T$, quindi $|\tau(P^m(x_0)) - T| \le C \mu^{-m}$, e le somme $s_m = \sum_{i < m} \big( \tau(P^i(x_0)) - T \big)$ convergono a un certo $s$ con velocità geometrica. Negli istanti $t_m = mT + s_m$ vale $\varphi_{t_m}(x_0) = P^m(x_0)$. Sia $y = \varphi_{-s}(p) \in \Gamma$; allora $\varphi_{t_m}(y) = \varphi_{s_m - s}(p)$. I due punti tendono a $p$ con velocità geometrica, e fra $t_m$ e $t_{m+1}$ per la disuguaglianza di Grönwall la distanza resta sotto un multiplo fisso di quella iniziale. Questo dimostra la parte 3 per $x_0$, e quindi per $x$.
:::

## Cicli di sella nello spazio

In $\mathbb{R}^3$ un ciclo iperbolico con $n_s = n_u = 1$ è un *ciclo di sella*. I suoi moltiplicatori non banali $\mu_s$ e $\mu_u$ sono reali, poiché una coppia complessa avrebbe moduli uguali. Hanno lo stesso segno: per la formula di Liouville (@thm:dep-liouville) la matrice di monodromia ha determinante $\mu_s \mu_u = \exp \int_0^T \operatorname{tr} Df(\varphi_t(p)) \, dt > 0$.

La varietà stabile locale di $P$ è un arco per $p$, e $P$ lo manda in se stesso. Se $\mu_s > 0$, $P$ lascia ogni metà dell'arco dalla sua parte rispetto a $p$; se $\mu_s < 0$, scambia le due metà. Vicino a $\Gamma$ la varietà stabile di $\Gamma$ è la striscia percorsa dall'arco mentre il flusso lo porta una volta attorno a $\Gamma$; al ritorno $P$ la incolla a se stessa. Quindi è una striscia incollata senza torsione, un annulo, se $\mu_s > 0$, e una striscia incollata con un mezzo giro di torsione, un nastro di Möbius, se $\mu_s < 0$. La varietà instabile è un annulo o un nastro di Möbius nello stesso modo, con lo stesso tipo, poiché $\mu_u$ ha il segno di $\mu_s$.

Per il ciclo di sella dell'@ex:hgr-saddle-cycle i due moltiplicatori sono positivi. La sua varietà stabile è il piano $z = 0$ vicino alla circonferenza, un annulo, e la sua varietà instabile è il cilindro $r = 1$. Nell'esempio seguente le due varietà si attorcigliano.

::: example ex:stm-twisted-cycle (Un ciclo di sella attorcigliato)
Nelle coordinate cilindriche $(r, \theta, z)$ con $u = r - 1$, sia
$$ \theta' = 1 , \qquad \begin{pmatrix} u \\ z \end{pmatrix}' = \left( \frac12 \begin{pmatrix} 0 & -1 \\ 1 & 0 \end{pmatrix} - 0.05 \, I - 0.15 \begin{pmatrix} \cos\theta & \sin\theta \\ \sin\theta & -\cos\theta \end{pmatrix} \right) \begin{pmatrix} u \\ z \end{pmatrix} . $$ {#eq:stm-twisted}
Il secondo membro dipende da $\theta$ solo attraverso $\cos\theta$ e $\sin\theta$, quindi questo è un sistema liscio su $\mathbb{R}^3$ privato dell'asse $z$, e la circonferenza $u = z = 0$ è un'orbita periodica di periodo $2\pi$. Sia $R(\phi)$ la rotazione di angolo $\phi$ nel piano $(u, z)$. Nelle coordinate $(\tilde u, \tilde z) = R(-\theta/2)(u, z)$, che ruotano di metà dell'angolo della soluzione, il sistema diventa $\tilde u' = -0.2 \tilde u$, $\tilde z' = 0.1 \tilde z$ (@exr:stm-twisted). Dopo un giro $R(\pi) = -I$, quindi l'applicazione di Poincaré su $\theta = 0$ è $(u, z) \mapsto (-e^{-0.4\pi} u, \, -e^{0.2\pi} z)$, con i moltiplicatori $-0.2846$ e $-1.8745$. La varietà stabile è l'insieme $\tilde z = 0$: nel semipiano di angolo $\theta$, è la retta per la circonferenza nella direzione $(\cos\frac\theta2, \sin\frac\theta2)$. Questa retta ruota di $\pi$ quando $\theta$ compie un giro completo, quindi la varietà stabile è un nastro di Möbius, e lo è anche la varietà instabile $\tilde u = 0$ (@fig:stm-saddle-cycle).
:::

::: figure fig:stm-saddle-cycle {fig=n10-stm-saddle-cycle panels=2 width=1.0}
Le varietà stabile (in grigio) e instabile (in colore) di due cicli di sella nello spazio, vicino al ciclo (in nero). (a) Il ciclo dell'@ex:hgr-saddle-cycle, con moltiplicatori positivi: la varietà stabile è un annulo nel piano $z = 0$ e la varietà instabile un pezzo del cilindro $r = 1$. (b) Il ciclo dell'@ex:stm-twisted-cycle, con moltiplicatori negativi: le due varietà sono nastri di Möbius, e ciascuna compie mezzo giro attorno al ciclo.
:::

::: check chk:stm-periodic-orbits
1. Per il ciclo dell'@ex:hgr-saddle-cycle descrivi per intero $W^s(\Gamma)$ e $W^u(\Gamma)$, e trova la fase asintotica di un punto $(r, \theta, 0)$ con $r > 0$.
2. Un ciclo di sella in $\mathbb{R}^3$ può avere un annulo come varietà stabile e un nastro di Möbius come varietà instabile?
3. Nell'@ex:stm-twisted-cycle, dove la soluzione per $(u, \theta, z) = (0.1, 0, 0.1)$ incontra la sezione $\theta = 0$ dopo un giro?
:::
