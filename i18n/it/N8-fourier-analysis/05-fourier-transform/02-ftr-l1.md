---
title: La trasformata di una funzione integrabile
source: content/N8-fourier-analysis/05-fourier-transform/02-ftr-l1.md
source_hash: "43fc9346"
translator: agent
reviewed_by: ""
---

I coefficienti di una funzione integrabile sulla circonferenza sono maggiorati dalla media del suo valore assoluto e tendono a $0$ (@thm:fser-riemann-lebesgue). Lo stesso vale su $\mathbb{R}^n$, con in più la continuità uniforme, perché ora $\xi$ è una variabile reale. Poni $\lVert f \rVert_1 = \int_{\mathbb{R}^n} |f|$.

::: theorem thm:ftr-riemann-lebesgue (Lemma di Riemann-Lebesgue)
Sia $f \in L^1(\mathbb{R}^n)$. Allora $|\hat f(\xi)| \le \lVert f \rVert_1$ per ogni $\xi$, la funzione $\hat f$ è uniformemente continua su $\mathbb{R}^n$ e $\hat f(\xi) \to 0$ per $|\xi| \to \infty$.
:::

::: proof
La maggiorazione vale perché la funzione integranda dell'@eq:ftr-transform ha modulo $|f|$. La trasformata è lineare, quindi dà $\sup_\xi |\hat f(\xi) - \hat g(\xi)| \le \lVert f - g \rVert_1$ per $f, g \in L^1(\mathbb{R}^n)$.

Per $\xi, h \in \mathbb{R}^n$,
$$ |\hat f(\xi + h) - \hat f(\xi)| \le \int_{\mathbb{R}^n} |f(x)| \, \big| e^{-2\pi i x \cdot h} - 1 \big| \, dx . $$
Il secondo membro non dipende da $\xi$. Tende a $0$ per $h \to 0$ per la convergenza dominata (@thm:mct-dominated), con la funzione dominante $2 |f|$. Quindi $\hat f$ è uniformemente continua.

Sia $Q = [a_1, b_1] \times \dots \times [a_n, b_n]$ un rettangolo. L'integrale del prodotto $\prod_j \mathbf{1}_{[a_j, b_j]}(x_j) e^{-2\pi i x_j \xi_j}$ si spezza per il @thm:fub-fubini, quindi
$$ \widehat{\mathbf{1}_Q}(\xi) = \prod_{j=1}^{n} \int_{a_j}^{b_j} e^{-2\pi i x_j \xi_j} \, dx_j , \qquad \Big| \int_{a_j}^{b_j} e^{-2\pi i x_j \xi_j} \, dx_j \Big| \le \min\Big( b_j - a_j, \frac{1}{\pi |\xi_j|} \Big) . $$
Una coordinata soddisfa $|\xi_j| \ge |\xi| / \sqrt{n}$, quindi $|\widehat{\mathbf{1}_Q}(\xi)| \le \frac{\sqrt n}{\pi |\xi|} \prod_{k \ne j} (b_k - a_k)$, che tende a $0$. Per linearità $\hat s(\xi) \to 0$ per ogni funzione a gradini $s$. Sia $\varepsilon > 0$. Le funzioni a gradini sono dense in $L^1(\mathbb{R}^n)$ (@thm:lsp-dense), quindi esiste $s$ con $\lVert f - s \rVert_1 < \varepsilon$. Allora $|\hat f(\xi)| \le \varepsilon + |\hat s(\xi)|$ e $\limsup_{|\xi| \to \infty} |\hat f(\xi)| \le \varepsilon$.
:::

::: lean thm:ftr-riemann-lebesgue
:::

Quindi $\hat f$ appartiene allo spazio $C_0(\mathbb{R}^n)$ delle funzioni continue che tendono a $0$ all'infinito. Il lemma non dice con quale velocità. La trasformata $\frac{\sin \pi \xi}{\pi \xi}$ della parte 1 dell'@ex:ftr-four tende a $0$ come $\frac{1}{\pi |\xi|}$, e la @fig:ftr-riemann-lebesgue mostra quanto lentamente. Non è integrabile (@prop:lint-sinc), quindi $\hat f$ può non appartenere a $L^1$ anche se $f$ vi appartiene. L'@exr:ftr-slow-decay costruisce funzioni integrabili le cui trasformate decrescono più lentamente di una qualsiasi potenza fissata di $|\xi|$.

::: figure fig:ftr-riemann-lebesgue {fig=n8-ftr-riemann-lebesgue width=0.85}
La trasformata $\frac{\sin \pi \xi}{\pi \xi}$ dell'indicatrice di $[-\frac12, \frac12]$ su $[0, 10]$, con l'inviluppo $\pm \frac{1}{\pi \xi}$ (linea tratteggiata). Gli zeri sono gli interi non nulli. Per $\xi = 9.5$ la trasformata ha ancora grandezza $\frac{1}{9.5 \pi} \approx 0.0335$.
:::

Le regole seguenti dicono come la trasformata cambia quando si trasforma $\mathbb{R}^n$. Per una matrice invertibile $A$ scrivi $A^{-\mathsf T}$ per la trasposta di $A^{-1}$.

::: proposition prop:ftr-rules (Traslazione, modulazione e applicazioni lineari)
Sia $f \in L^1(\mathbb{R}^n)$, siano $h, \eta \in \mathbb{R}^n$ e sia $A$ una matrice reale invertibile $n \times n$.

1. Se $g(x) = f(x - h)$, allora $\hat g(\xi) = e^{-2\pi i h \cdot \xi} \hat f(\xi)$.
2. Se $g(x) = e^{2\pi i x \cdot \eta} f(x)$, allora $\hat g(\xi) = \hat f(\xi - \eta)$.
3. Se $g(x) = f(A x)$, allora $\hat g(\xi) = |\det A|^{-1} \hat f(A^{-\mathsf T} \xi)$. In particolare, per $\delta > 0$ la funzione $f(\delta x)$ ha trasformata $\delta^{-n} \hat f(\xi / \delta)$, e $f(-x)$ ha trasformata $\hat f(-\xi)$.
4. La funzione $\overline{f}$ ha trasformata $\overline{\hat f(-\xi)}$. Quindi se $f$ è reale e pari, allora $\hat f$ è reale e pari.
:::

::: proof
Parte 1: sostituisci $x = y + h$, per l'invarianza per traslazioni (@prop:lint-translation). Allora $e^{-2\pi i (y + h) \cdot \xi} = e^{-2\pi i h \cdot \xi} e^{-2\pi i y \cdot \xi}$. Parte 2: $e^{2\pi i x \cdot \eta} e^{-2\pi i x \cdot \xi} = e^{-2\pi i x \cdot (\xi - \eta)}$. Parte 3: sostituisci $y = Ax$. Per il @thm:cvar-change-of-variables, $dy = |\det A| \, dx$, e $x \cdot \xi = A^{-1} y \cdot \xi = y \cdot A^{-\mathsf T} \xi$. La dilatazione è $A = \delta I$ e la riflessione è $A = -I$. Parte 4: coniuga l'@eq:ftr-transform. Se $f$ è reale e pari, le parti 3 e 4 danno $\hat f(\xi) = \hat f(-\xi) = \overline{\hat f(\xi)}$.
:::

::: lean prop:ftr-rules
:::

La traslazione diventa un fattore di modulo $1$ e la modulazione diventa una traslazione. La dilatazione scambia la larghezza in $x$ con la larghezza in $\xi$. La @fig:ftr-dilation lo mostra per la gaussiana della parte 3 dell'@ex:ftr-four. La funzione $e^{-\pi x^2 / \delta^2}$ ha trasformata $\delta \, e^{-\pi \delta^2 \xi^2}$, quindi una funzione stretta ha una trasformata larga. Il Capitolo 11 rende preciso questo scambio con il principio di indeterminazione.

::: figure fig:ftr-dilation {fig=n8-ftr-dilation width=0.95}
(a) Le gaussiane $e^{-\pi x^2 / \delta^2}$ con $\delta = \frac12$ (linea continua) e $\delta = 2$ (linea tratteggiata). (b) Le loro trasformate $\delta \, e^{-\pi \delta^2 \xi^2}$. La funzione stretta ha una trasformata bassa e larga di altezza $\frac12$, e la funzione larga ha una trasformata alta e stretta di altezza $2$. Ogni trasformata ha integrale $1$, il valore della funzione in $0$.
:::

Una funzione $f$ su $\mathbb{R}^n$ è radiale quando $f(x)$ dipende solo da $|x|$ (@def:cvar-radial). Le rotazioni non la cambiano, e la parte 3 trasferisce questa proprietà alla trasformata.

::: proposition prop:ftr-radial (Funzioni radiali)
Sia $f \in L^1(\mathbb{R}^n)$ radiale. Allora $\hat f$ è radiale.
:::

::: proof
Sia $A$ una matrice ortogonale. Allora $|\det A| = 1$, $A^{-\mathsf T} = A$ e $f(Ax) = f(x)$, quindi la parte 3 della @prop:ftr-rules dà $\hat f(A \xi) = \hat f(\xi)$. Due punti qualsiasi con $|\xi| = |\xi'|$ soddisfano $\xi' = A\xi$ per una certa $A$ ortogonale, quindi $\hat f(\xi') = \hat f(\xi)$.
:::

::: lean prop:ftr-radial
:::

::: check chk:ftr-l1
1. Usa la parte 1 della @prop:ftr-rules per trovare la trasformata di $\mathbf{1}_{[0, 1]}$ a partire dalla parte 1 dell'@ex:ftr-four.
2. Trova la trasformata di $e^{-|x|} \cos(2\pi x)$ con la parte 2 della @prop:ftr-rules.
3. Sia $f \in L^1(\mathbb{R}^2)$ con $f(x_1, x_2) = f(x_2, x_1)$. Quale simmetria ha $\hat f$?
:::
