---
title: Convoluzione, derivate e decadimento
source: content/N8-fourier-analysis/05-fourier-transform/03-ftr-convolution.md
source_hash: "85b036b7"
translator: agent
reviewed_by: ""
---

Per $f, g \in L^1(\mathbb{R}^n)$ la convoluzione $(f * g)(x) = \int_{\mathbb{R}^n} f(x - y) \, g(y) \, dy$ converge assolutamente per quasi ogni $x$, e vale $\lVert f * g \rVert_1 \le \lVert f \rVert_1 \lVert g \rVert_1$ (@def:fub-convolution, @prop:fub-convolution-l1). Sulla circonferenza la convoluzione moltiplica i coefficienti (@thm:fser-convolution). Su $\mathbb{R}^n$ la dimostrazione è lo stesso scambio di integrali, e non compare nessun fattore.

::: theorem thm:ftr-convolution (Teorema della convoluzione)
Siano $f, g \in L^1(\mathbb{R}^n)$. Allora $\widehat{f * g}(\xi) = \hat f(\xi) \, \hat g(\xi)$ per ogni $\xi \in \mathbb{R}^n$.
:::

::: proof
La funzione $(x, y) \mapsto f(x - y) g(y) e^{-2\pi i x \cdot \xi}$ è integrabile su $\mathbb{R}^n \times \mathbb{R}^n$, poiché per il teorema di Tonelli (@thm:fub-tonelli) l'integrale del suo modulo vale $\lVert f \rVert_1 \lVert g \rVert_1$. Per il @thm:fub-fubini puoi integrare prima in $x$. Scrivendo $e^{-2\pi i x \cdot \xi} = e^{-2\pi i (x - y) \cdot \xi} e^{-2\pi i y \cdot \xi}$ e ponendo $x = z + y$,
$$ \widehat{f * g}(\xi) = \int_{\mathbb{R}^n} g(y) \, e^{-2\pi i y \cdot \xi} \Big( \int_{\mathbb{R}^n} f(z) \, e^{-2\pi i z \cdot \xi} \, dz \Big) dy = \hat f(\xi) \, \hat g(\xi) . $$
:::

::: lean thm:ftr-convolution
:::

Non esiste un elemento unità per la convoluzione in $L^1(\mathbb{R}^n)$. Se $f * u = f$ per ogni $f$, allora $\hat f \hat u = \hat f$, e con $f(x) = e^{-\pi |x|^2}$, la cui trasformata non si annulla, questo impone $\hat u = 1$. Questo contraddice il @thm:ftr-riemann-lebesgue. La Sezione 5.6 sostituisce l'elemento unità con una famiglia di gaussiane, come il Capitolo 2 l'aveva sostituito con buoni nuclei.

La derivazione in $x$ diventa moltiplicazione per $2\pi i \xi_j$, e la moltiplicazione per $x_j$ diventa derivazione in $\xi$. Scrivi $\partial_j$ per $\frac{\partial}{\partial x_j}$.

::: proposition prop:ftr-derivative (Derivate e momenti)
Sia $f \in L^1(\mathbb{R}^n)$ e $1 \le j \le n$.

1. Se $f$ è di classe $C^1$ e $\partial_j f \in L^1(\mathbb{R}^n)$, allora $\widehat{\partial_j f}(\xi) = 2\pi i \xi_j \, \hat f(\xi)$.
2. Se $x_j f \in L^1(\mathbb{R}^n)$, allora $\hat f$ ha derivata parziale continua rispetto a $\xi_j$, e $\frac{\partial \hat f}{\partial \xi_j}(\xi) = \widehat{g}(\xi)$ con $g(x) = -2\pi i x_j f(x)$.
:::

::: proof
Parte 1. Prendi $j = 1$ e scrivi $x = (t, x')$ con $t \in \mathbb{R}$. Per il @thm:fub-fubini, per quasi ogni $x'$ sia $f(\cdot, x')$ sia $\partial_1 f(\cdot, x')$ sono integrabili su $\mathbb{R}$. Per questi $x'$, $f(t, x') = f(0, x') + \int_0^t \partial_1 f(s, x') \, ds$ ha limiti per $t \to \pm \infty$, e questi limiti sono $0$ perché $f(\cdot, x')$ è integrabile. L'integrazione per parti su $[-R, R]$, con $R \to \infty$, dà
$$ \int_{\mathbb{R}} \partial_1 f(t, x') \, e^{-2\pi i t \xi_1} \, dt = 2\pi i \xi_1 \int_{\mathbb{R}} f(t, x') \, e^{-2\pi i t \xi_1} \, dt . $$
Moltiplica per $e^{-2\pi i x' \cdot \xi'}$ e integra in $x'$.

Parte 2. La derivata di $f(x) e^{-2\pi i x \cdot \xi}$ rispetto a $\xi_j$ è $-2\pi i x_j f(x) e^{-2\pi i x \cdot \xi}$, di modulo $2\pi |x_j f(x)|$, una funzione integrabile che non dipende da $\xi$. Per il @thm:mct-parameter-derivative puoi derivare sotto il segno di integrale. La derivata è $\hat g$, che è continua per il @thm:ftr-riemann-lebesgue.
:::

::: lean prop:ftr-derivative
:::

Ripetendo le due parti ottieni le regole per i multi-indici. Per $\alpha = (\alpha_1, \dots, \alpha_n)$ poni $x^\alpha = x_1^{\alpha_1} \cdots x_n^{\alpha_n}$, $\partial^\alpha = \partial_1^{\alpha_1} \cdots \partial_n^{\alpha_n}$ e $|\alpha| = \alpha_1 + \dots + \alpha_n$. Se $f$ è di classe $C^k$ e $\partial^\alpha f \in L^1$ per $|\alpha| \le k$, allora
$$ \widehat{\partial^\alpha f}(\xi) = (2\pi i \xi)^\alpha \hat f(\xi) , \qquad |\xi^\alpha| \, |\hat f(\xi)| \le (2\pi)^{-|\alpha|} \lVert \partial^\alpha f \rVert_1 . $$ {#eq:ftr-decay}
Sommando su $\alpha = 0$ e sugli $\alpha$ con $|\alpha| = k$ ottieni $|\hat f(\xi)| \le C (1 + |\xi|)^{-k}$. Applicando il risultato a $\partial^\alpha f$, il @thm:ftr-riemann-lebesgue migliora questa stima in $|\xi|^k \hat f(\xi) \to 0$. Se $x^\alpha f \in L^1$ per $|\alpha| \le k$, allora $\hat f$ è di classe $C^k$. Questo è il dizionario della Sezione 1.4 (@prop:fser-decay): la regolarità di $f$ dà il decadimento di $\hat f$, e il decadimento di $f$ dà la regolarità di $\hat f$.

Le coppie della Sezione 5.1 mostrano entrambi gli aspetti. La funzione $e^{-|x|}$ non è derivabile in $0$, ma è l'integrale della funzione integrabile $-\operatorname{sign}(x) e^{-|x|}$. La parte 1 vale per funzioni di questo tipo con la stessa integrazione per parti, quindi $|\xi \hat f(\xi)|$ è limitato. La sua trasformata decade come $\xi^{-2}$, una potenza in più rispetto alla stima. Il motivo è che la derivata salta di $-2$ in $0$, e un salto costa il fattore $\frac{1}{\xi}$, come per l'indicatrice. La @fig:ftr-smoothness la confronta su scala logaritmica con la gaussiana. La gaussiana ha tutte le derivate integrabili, e la sua trasformata decade più in fretta di ogni potenza. Nella direzione opposta, $e^{-|x|}$ decade rapidamente, quindi la sua trasformata è liscia. La trasformata $\frac{\sin \pi \xi}{\pi \xi}$ dell'indicatrice è addirittura analitica, perché l'indicatrice ha supporto compatto.

::: figure fig:ftr-smoothness {fig=n8-ftr-smoothness width=0.95}
(a) $e^{-|x|}$, con un punto angoloso in $0$, ed $e^{-\pi x^2}$, liscia. (b) Le loro trasformate $\frac{2}{1 + 4\pi^2 \xi^2}$ (linea continua) ed $e^{-\pi \xi^2}$ (linea tratteggiata) su $[0, 3]$, su scala logaritmica. Per $\xi = 3$ la prima vale $0.0056$, dell'ordine di $\xi^{-2}$, e la seconda vale $5.3 \cdot 10^{-13}$, più in basso del riquadro.
:::

Con il @thm:ftr-convolution le regole trasformano le equazioni differenziali a coefficienti costanti in equazioni algebriche. Per esempio, $u - u'' = f$ su $\mathbb{R}$ diventa $(1 + 4\pi^2 \xi^2) \hat u = \hat f$, quindi $\hat u = \frac12 \cdot \frac{2}{1 + 4\pi^2 \xi^2} \hat f$. Per la parte 2 dell'@ex:ftr-four questa è la trasformata di $\frac12 e^{-|x|} * f$. La Sezione 5.6 dimostra che la trasformata è iniettiva; quindi $u = \frac12 e^{-|x|} * f$ è, per $f$ continua e integrabile, l'unica soluzione di classe $C^2$ con $u$, $u'$ e $u''$ integrabili. Il Capitolo 8 trova lo stesso nucleo in $\mathbb{R}^3$, cioè $\frac{e^{-|x|}}{4\pi |x|}$.

::: check chk:ftr-convolution
1. Calcola $\mathbf{1}_{[-1/2, 1/2]} * \mathbf{1}_{[-1/2, 1/2]}$ e trova la sua trasformata con il @thm:ftr-convolution.
2. Usa la parte 2 della @prop:ftr-derivative per calcolare $\int x^2 e^{-|x|} \, dx$ dalla seconda derivata di $\frac{2}{1 + 4\pi^2 \xi^2}$ in $0$.
3. Perché l'@eq:ftr-decay non si applica a $\mathbf{1}_{[-1/2, 1/2]}$ con $k = 1$?
:::
