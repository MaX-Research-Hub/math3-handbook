---
title: Convergenza in un punto
source: content/N8-fourier-analysis/02-convergence-summability/03-fejr-pointwise.md
source_hash: "591a7330"
translator: agent
reviewed_by: ""
---

I risultati di questa sezione si basano sul lemma di Riemann-Lebesgue del Capitolo 1: $\hat g(n) \to 0$ per $|n| \to \infty$ quando $g$ è integrabile. Con $\hat g(\pm n)$ il lemma dà $\int_{-\pi}^{\pi} g(t) \sin Nt \, dt \to 0$ e $\int_{-\pi}^{\pi} g(t) \cos Nt \, dt \to 0$ per $N \to \infty$.

## Localizzazione

La formula di addizione per il seno scompone la forma chiusa di $D_N$:
$$ D_N(t) = \frac{\sin Nt \cos \frac{t}{2} + \cos Nt \sin \frac{t}{2}}{\sin \frac{t}{2}} = \sin Nt \cot \frac{t}{2} + \cos Nt , \qquad 0 < |t| \le \pi . $$ {#eq:fejr-dirichlet-split}

::: proposition prop:fejr-localization (Localizzazione) {lean="none: Mathlib has no Dirichlet kernel and no localization principle"}
1. Sia $g$ integrabile su $[-\pi, \pi]$ e sia $0 < \delta \le \pi$. Allora $\int_{\delta \le |t| \le \pi} g(t) D_N(t) \, dt \to 0$ per $N \to \infty$.
2. Siano $f$ e $g$ integrabili sulla circonferenza e uguali su un intervallo aperto che contiene $\theta$. Allora $S_N f(\theta) - S_N g(\theta) \to 0$ per $N \to \infty$.
:::

::: proof
Parte 1. Sia $G(t) = g(t) \cot \frac{t}{2}$ per $\delta \le |t| \le \pi$ e $G(t) = 0$ per $|t| < \delta$, e sia $g_\delta$ dato da $g$ moltiplicato per l'indicatrice di $\delta \le |t| \le \pi$. Su quell'insieme $|\cot \frac{t}{2}| \le 1/\sin \frac{\delta}{2}$, quindi $G$ è integrabile. Per l'@eq:fejr-dirichlet-split,
$$ \int_{\delta \le |t| \le \pi} g(t) D_N(t) \, dt = \int_{-\pi}^{\pi} G(t) \sin Nt \, dt + \int_{-\pi}^{\pi} g_\delta(t) \cos Nt \, dt , $$
ed entrambi gli integrali tendono a $0$ per il lemma di Riemann-Lebesgue.

Parte 2. Scegli $\delta \in (0, \pi]$ con $f = g$ su $(\theta - \delta, \theta + \delta)$, e sia $h = f - g$. Per la @prop:fejr-dirichlet-formula,
$$ S_N f(\theta) - S_N g(\theta) = \frac{1}{2\pi} \int_{-\pi}^{\pi} h(\theta - t) D_N(t) \, dt = \frac{1}{2\pi} \int_{\delta \le |t| \le \pi} h(\theta - t) D_N(t) \, dt , $$
poiché $h(\theta - t) = 0$ per $|t| < \delta$. La parte 1, applicata a $t \mapsto h(\theta - t)$, mostra che questa quantità tende a $0$.
:::

La parte 2 è il **principio di localizzazione di Riemann** [@riemann1867]. La @fig:fejr-localization lo mostra per l'onda quadra $w$ e per la funzione $g$ che vale $1$ su $(\frac{\pi}{4}, \frac{3\pi}{4})$ e $0$ altrove.

::: figure fig:fejr-localization {fig=n8-fejr-localization width=0.95}
(a) L'onda quadra $w$ e la funzione $g$ che vale $1$ su $(\frac{\pi}{4}, \frac{3\pi}{4})$, con $S_{20} w$ e $S_{20} g$. Intorno a $\frac{\pi}{2}$ le due funzioni coincidono. (b) La differenza $S_N w - S_N g$ per $N = 20$ e $N = 80$. Intorno a $\frac{\pi}{2}$ tende a $0$; lontano dai salti tende a $w - g$.
:::

## Criterio di Dini

Poiché $D_N$ è pari, la sostituzione $t \mapsto -t$ su $[-\pi, 0]$ ripiega l'integrale della @prop:fejr-dirichlet-formula su $[0, \pi]$. Con $\frac{1}{2\pi} \int_0^\pi D_N = \frac12$ questo dà, per ogni numero $c$,
$$ S_N f(\theta) - c = \frac{1}{2\pi} \int_0^\pi \varphi(t) D_N(t) \, dt , \qquad \varphi(t) = f(\theta + t) + f(\theta - t) - 2c . $$ {#eq:fejr-symmetric}

::: theorem thm:fejr-dini (Criterio di Dini) {lean="none: Mathlib has no Dini test for pointwise convergence of Fourier series"}
Sia $f$ integrabile sulla circonferenza, sia $\theta$ un punto e $c$ un numero, e sia $\varphi$ come nell'@eq:fejr-symmetric. Se
$$ \int_0^\pi \frac{|\varphi(t)|}{t} \, dt < \infty , $$
allora $S_N f(\theta) \to c$ per $N \to \infty$.
:::

::: proof
Su $(0, \pi]$ si ha $\sin \frac{t}{2} \ge \frac{t}{\pi}$, quindi $|\cot \frac{t}{2}| \le \frac{\pi}{t}$. Sia $G(t) = \varphi(t) \cot \frac{t}{2}$ per $0 < t \le \pi$ e $G = 0$ su $[-\pi, 0]$. Per ipotesi $\int |G| \le \pi \int_0^\pi |\varphi(t)|/t \, dt < \infty$, quindi $G$ è integrabile. Sia $\varphi_+$ uguale a $\varphi$ su $(0, \pi]$ e $0$ su $[-\pi, 0]$; è integrabile, poiché lo è $f$. Per l'@eq:fejr-symmetric e l'@eq:fejr-dirichlet-split,
$$ S_N f(\theta) - c = \frac{1}{2\pi} \int_{-\pi}^{\pi} G(t) \sin Nt \, dt + \frac{1}{2\pi} \int_{-\pi}^{\pi} \varphi_+(t) \cos Nt \, dt , $$
ed entrambi gli integrali tendono a $0$ per il lemma di Riemann-Lebesgue.
:::

Questo è il **criterio di Dini** [@dini1880]. Per $c = f(\theta)$ si applica quando $f$ è di Lipschitz in $\theta$, cioè $|f(\theta + t) - f(\theta)| \le K |t|$ per $|t| \le \eta$, per certi $K$ e $\eta > 0$. Allora $|\varphi(t)|/t \le 2K$ su $(0, \eta]$, e su $[\eta, \pi]$ il rapporto è al più $|\varphi(t)|/\eta$, che è integrabile. Quindi la serie converge a $f(\theta)$ dove $f$ è derivabile.

::: example ex:fejr-pointwise-waves (L'onda quadra e l'onda a dente di sega)
In un punto $\theta \in (0, \pi)$ l'onda quadra $w$ è costante intorno a $\theta$, quindi $\varphi = 0$ intorno a $t = 0$ per $c = 1$, e il criterio di Dini dà $S_N w(\theta) \to 1$. Per $\theta \in (-\pi, 0)$ il limite è $-1$. In $\theta = 0$, $w(t) + w(-t) = 0$ per $0 < t < \pi$, quindi $\varphi = 0$ per $c = 0$. In $\theta = \pi$, $w(\pi + t) = -1$ e $w(\pi - t) = 1$ per $0 < t < \pi$, quindi anche qui $c = 0$ funziona.

L'onda a dente di sega $v(\theta) = \theta$ su $(-\pi, \pi)$ è di Lipschitz con $K = 1$ in ogni $\theta \in (-\pi, \pi)$, quindi $S_N v(\theta) \to \theta$. In $\theta = \pi$, $v(\pi + t) + v(\pi - t) = (t - \pi) + (\pi - t) = 0$ per $0 < t < \pi$. Quindi entrambe le serie convergono ovunque alla media dei limiti laterali. In $\theta = \frac{\pi}{2}$, l'@eq:fejr-sawtooth-sum dà la serie di Leibniz $2 (1 - \frac13 + \frac15 - \dots) = \frac{\pi}{2}$.
:::

## Il criterio di Dirichlet e Jordan

Il secondo criterio richiede la variazione limitata intorno a $\theta$. La sua dimostrazione ha bisogno di una stima degli integrali di $D_N$ su intervalli.

::: lemma lem:fejr-dirichlet-integrals (Gli integrali del nucleo di Dirichlet sono limitati) {lean="none: Mathlib has no Dirichlet kernel"}
Il numero $M = \sup \big\{ \big| \int_a^b D_N(t) \, dt \big| : N \ge 0, \ 0 \le a \le b \le \pi \big\}$ è finito.
:::

::: proof
Innanzitutto, $\big| \int_\alpha^\beta \frac{\sin u}{u} \, du \big| \le 3$ per $0 \le \alpha \le \beta$. La parte di $[\alpha, \beta]$ contenuta in $[0, 1]$ contribuisce al più $1$, poiché $|\sin u| \le u$. Sulla parte $[A, B]$ con $A \ge 1$, integrando per parti ottieni
$$ \int_A^B \frac{\sin u}{u} \, du = \frac{\cos A}{A} - \frac{\cos B}{B} - \int_A^B \frac{\cos u}{u^2} \, du , $$
il cui valore assoluto è al più $\frac1A + \frac1B + (\frac1A - \frac1B) = \frac2A \le 2$.

Poi, sia $h(t) = \frac{1}{\sin(t/2)} - \frac{2}{t}$ su $(0, \pi]$. È continua, e $h(t) = \frac{t/2 - \sin(t/2)}{(t/2) \sin(t/2)} \to 0$ per $t \to 0$, perché il numeratore è al più $(t/2)^3/6$. Quindi $|h| \le H$ su $(0, \pi]$ per un certo numero $H$. Ora $D_N(t) = \frac{2 \sin((N + \frac12) t)}{t} + h(t) \sin \big( (N + \frac12) t \big)$, e il cambio di variabile $u = (N + \frac12) t$ dà
$$ \Big| \int_a^b D_N(t) \, dt \Big| \le 2 \Big| \int_{(N + \frac12) a}^{(N + \frac12) b} \frac{\sin u}{u} \, du \Big| + \pi H \le 6 + \pi H . $$
:::

::: theorem thm:fejr-jordan (Il criterio di Dirichlet e Jordan) {lean="none: Mathlib has no Dirichlet-Jordan test for functions of bounded variation"}
Sia $f$ reale e integrabile sulla circonferenza, e sia $f$ a variazione limitata su $[\theta - \eta, \theta + \eta]$ per un $\eta \in (0, \pi]$. Allora esistono i limiti laterali $f(\theta+)$ e $f(\theta-)$, e
$$ S_N f(\theta) \to \tfrac12 \big( f(\theta+) + f(\theta-) \big) \qquad (N \to \infty) . $$
:::

::: proof
Per il @thm:bv-jordan, $f$ è una costante più la differenza di due funzioni crescenti su $[\theta - \eta, \theta + \eta]$. Le funzioni monotone hanno limiti laterali, quindi esistono $f(\theta\pm)$. Sia $c = \frac12 (f(\theta+) + f(\theta-))$ e sia $\varphi$ come nell'@eq:fejr-symmetric.

Passo 1: una scomposizione di $\varphi$. Su $(0, \eta]$, $\varphi$ è la somma di $t \mapsto f(\theta + t)$ e $t \mapsto f(\theta - t)$ meno una costante, quindi lì ha variazione limitata, e $\varphi(t) \to 0$ per $t \to 0+$. Poni $\varphi(0) = 0$; una modifica in un solo punto mantiene finita la variazione e non altera l'integrale nell'@eq:fejr-symmetric. Per il @thm:bv-jordan su $[0, \eta]$, $\varphi = p - n$ con $p$ e $n$ crescenti e $p(0) = n(0) = 0$. I limiti $p(0+)$ e $n(0+)$ esistono e sono uguali, poiché $\varphi(0+) = 0$; chiamali $d$. Siano $\psi_1 = p - d$ e $\psi_2 = n - d$ su $(0, \eta]$, e $\psi_1(0) = \psi_2(0) = 0$. Allora $\psi_1$ e $\psi_2$ sono crescenti e non negative su $[0, \eta]$, tendono a $0$ per $t \to 0+$, e $\varphi = \psi_1 - \psi_2$.

Passo 2: l'integrale vicino a $0$. Sia $\psi$ crescente su $[0, \delta]$ con $0 \le \psi \le \varepsilon$. Per $0 \le s < \varepsilon$ l'insieme $E_s = \{ t \in [0, \delta] : \psi(t) > s \}$ è vuoto o un intervallo con estremo destro $\delta$, poiché $\psi$ è crescente. Scrivi $\psi(t) = \int_0^\varepsilon \mathbf{1}_{E_s}(t) \, ds$. La funzione integranda $\mathbf{1}_{E_s}(t) D_N(t)$ è misurabile su $[0, \delta] \times [0, \varepsilon]$ e limitato da $2N + 1$, quindi per il teorema di Fubini
$$ \Big| \int_0^\delta \psi(t) D_N(t) \, dt \Big| = \Big| \int_0^\varepsilon \Big( \int_{E_s} D_N(t) \, dt \Big) ds \Big| \le \varepsilon M , $$
con $M$ dato dal @lem:fejr-dirichlet-integrals.

Passo 3: il limite. Sia $\varepsilon > 0$. Per il Passo 1 esiste $\delta \in (0, \eta]$ con $\psi_1(\delta) \le \varepsilon$ e $\psi_2(\delta) \le \varepsilon$. Il Passo 2, applicato a $\psi_1$ e a $\psi_2$ su $[0, \delta]$, dà $\big| \frac{1}{2\pi} \int_0^\delta \varphi D_N \big| \le \frac{\varepsilon M}{\pi}$. Prolunga $\varphi$ a $[-\pi, 0)$ ponendola uguale a $0$. La parte 1 della @prop:fejr-localization dà $\int_\delta^\pi \varphi D_N \to 0$. Quindi per l'@eq:fejr-symmetric, $\limsup_N |S_N f(\theta) - c| \le \frac{\varepsilon M}{\pi}$ per ogni $\varepsilon > 0$.
:::

Questo è il **criterio di Dirichlet-Jordan**. Dirichlet lo dimostrò nel 1829 per funzioni con un numero finito di massimi, minimi e salti [@dirichlet1829], e Jordan lo estese alla variazione limitata nel 1881, quando introdusse la nozione [@jordan1881]. Per una $f$ a valori complessi, applicalo alla parte reale e a quella immaginaria.

::: check chk:fejr-pointwise
1. Sia $f = 0$ su $(-1, 1)$, prolungata al resto della circonferenza in un modo qualsiasi che la lasci integrabile. Quanto vale $\lim_N S_N f(0)$?
2. Nella dimostrazione del @thm:fejr-dini, dove si usa l'ipotesi e dove si usa solo l'integrabilità di $f$?
3. La funzione $f = 1$ su $[0, \pi)$ e $f = 0$ su $[-\pi, 0)$ ha variazione limitata. A che cosa converge la sua serie di Fourier in $0$, in $\frac{\pi}{2}$ e in $\pi$?
:::
