---
title: Lo spazio di Schwartz
source: content/N8-fourier-analysis/05-fourier-transform/05-ftr-schwartz.md
source_hash: "21c96387"
translator: agent
reviewed_by: ""
---

Per l'@eq:ftr-decay, le derivate di $f$ danno il decadimento di $\hat f$, e il decadimento di $f$ dà le derivate di $\hat f$. Una classe di funzioni che ha entrambe le proprietà a ogni ordine dovrebbe essere conservata dalla trasformata. Questo è lo spazio di Schwartz. Usiamo la notazione a multi-indice della Sezione 5.3.

::: definition def:ftr-schwartz (Spazio di Schwartz)
Lo **spazio di Schwartz** $\mathcal{S}(\mathbb{R}^n)$ è l'insieme delle funzioni $f : \mathbb{R}^n \to \mathbb{C}$ con derivate di tutti gli ordini tali che
$$ \lVert f \rVert_{\alpha, \beta} = \sup_{x \in \mathbb{R}^n} \big| x^\alpha \, \partial^\beta f(x) \big| < \infty $$ {#eq:ftr-seminorm}
per tutti i multi-indici $\alpha$ e $\beta$. I suoi elementi sono le **funzioni a rapido decadimento**. Una successione $f_k$ converge a $f$ in $\mathcal{S}(\mathbb{R}^n)$ quando $\lVert f_k - f \rVert_{\alpha, \beta} \to 0$ per ogni $\alpha$ e $\beta$.
:::

::: lean def:ftr-schwartz
:::

Le quantità $\lVert \cdot \rVert_{\alpha, \beta}$ sono le seminorme di Schwartz. Ognuna è una seminorme, e nel loro insieme separano le funzioni. N7, *Analisi funzionale*, studia in generale gli spazi con una famiglia di seminorme di questo tipo (@def:lcvx-locally-convex). Qui serve solo la convergenza delle successioni definita da queste seminorme. Un'applicazione lineare $T$ di $\mathcal{S}(\mathbb{R}^n)$ in sé è continua quando ogni $\lVert Tf \rVert_{\alpha, \beta}$ è al più una costante moltiplicata per una somma finita di seminorme di $f$. Allora $f_k \to f$ implica $T f_k \to T f$.

La condizione dice che $\partial^\beta f(x)$ decade più in fretta di qualsiasi potenza di $|x|$. Poiché $(1 + |x|^2)^N$ è una somma finita di monomi $x^{2\alpha}$, e $|x^\alpha| \le (1 + |x|^2)^{|\alpha|}$, la condizione equivale a
$$ \sup_{x} \, (1 + |x|^2)^N |\partial^\beta f(x)| < \infty \quad \text{per tutti } N \text{ e } \beta . $$ {#eq:ftr-schwartz-weight}
Con $N = n$ questo mostra che $|\partial^\beta f(x)| \le C (1 + |x|^2)^{-n}$, che è integrabile in coordinate polari (@thm:cvar-polar). Quindi ogni $\partial^\beta f$ appartiene a $L^1(\mathbb{R}^n)$, e così pure ogni $x^\alpha \partial^\beta f$.

::: example ex:ftr-schwartz-members (Funzioni che appartengono e che non appartengono allo spazio)
1. La gaussiana $e^{-\pi |x|^2}$ appartiene a $\mathcal{S}(\mathbb{R}^n)$. Ogni derivata è un polinomio moltiplicato per $e^{-\pi |x|^2}$, e $|x|^N e^{-\pi |x|^2}$ è limitata per ogni $N$.
2. Ogni funzione con derivate di tutti gli ordini e supporto compatto appartiene a $\mathcal{S}(\mathbb{R}^n)$, poiché ogni $x^\alpha \partial^\beta f$ è continua a supporto compatto. Indica con $C_c^\infty(\mathbb{R}^n)$ questo spazio. Un esempio è il mollificatore $e^{-1/(1 - |x|^2)}$ della @def:lsp-mollifier, posto uguale a $0$ per $|x| \ge 1$.
3. La funzione $\frac{1}{1 + x^2}$ è liscia, ma $\frac{x^3}{1 + x^2}$ non è limitata, quindi non è a rapido decadimento. La funzione $e^{-|x|}$ decade rapidamente ma ha un punto angoloso.
:::

$\mathcal{S}(\mathbb{R}^n)$ è uno spazio vettoriale. È conservato dalle derivate $\partial^\beta$, dalla moltiplicazione per polinomi, dalle traslazioni e dalle modulazioni, e dai prodotti. Per la regola di Leibniz ogni seminorme di $fg$ è al più una somma finita di prodotti di seminorme di $f$ e $g$. Queste operazioni sono continue.

::: theorem thm:ftr-schwartz-invariant (La trasformata conserva lo spazio di Schwartz)
Sia $f \in \mathcal{S}(\mathbb{R}^n)$. Allora $\hat f \in \mathcal{S}(\mathbb{R}^n)$, e per tutti i multi-indici $\alpha$ e $\beta$
$$ \xi^\alpha \, \partial^\beta \hat f(\xi) = \frac{(-2\pi i)^{|\beta|}}{(2\pi i)^{|\alpha|}} \, \widehat{g}(\xi) , \qquad g = \partial^\alpha \big( x^\beta f \big) . $$ {#eq:ftr-schwartz-rule}
L'applicazione $f \mapsto \hat f$ di $\mathcal{S}(\mathbb{R}^n)$ in sé è lineare e continua.
:::

::: proof
Le funzioni $x^\beta f$ appartengono a $L^1$ per ogni $\beta$. Per la parte 2 della @prop:ftr-derivative, applicata $|\beta|$ volte, $\hat f$ ha derivate continue di tutti gli ordini, e $\partial^\beta \hat f$ è la trasformata di $(-2\pi i x)^\beta f$. Questa funzione appartiene a $\mathcal{S}(\mathbb{R}^n)$, quindi tutte le sue derivate sono integrabili. Per l'@eq:ftr-decay con $\partial^\alpha$, $(2\pi i \xi)^\alpha \partial^\beta \hat f$ è la trasformata di $\partial^\alpha ((-2\pi i x)^\beta f)$. Questa è l'@eq:ftr-schwartz-rule.

Per il @thm:ftr-riemann-lebesgue,
$$ \lVert \hat f \rVert_{\alpha, \beta} \le (2\pi)^{|\beta| - |\alpha|} \, \lVert \partial^\alpha (x^\beta f) \rVert_1 \le C \sup_x \, (1 + |x|^2)^n \, |\partial^\alpha (x^\beta f)(x)| , $$
con $C = (2\pi)^{|\beta| - |\alpha|} \int (1 + |x|^2)^{-n} \, dx$. La regola di Leibniz scrive $\partial^\alpha (x^\beta f)$ come una somma finita di termini $c \, x^{\beta'} \partial^{\alpha'} f$. Sviluppando $(1 + |x|^2)^n$, il secondo membro è al più una somma finita di seminorme di $f$. Quindi ogni seminorme di $\hat f$ è finita, e l'applicazione è continua.
:::

::: lean thm:ftr-schwartz-invariant
:::

La @fig:ftr-schwartz mostra tre funzioni a rapido decadimento con le loro trasformate. La gaussiana è la propria trasformata. La trasformata di $x e^{-\pi x^2}$ è dispari e puramente immaginaria, per le parti 3 e 4 della @prop:ftr-rules, e l'@exr:ftr-derivative-gaussian la calcola. Il mollificatore ha supporto compatto, ma la sua trasformata no. Una funzione non nulla e la sua trasformata non possono avere entrambe supporto compatto, perché la trasformata di una funzione a supporto compatto si prolunga a una funzione intera di $\xi$. Il Capitolo 11 dimostra questo risultato come teorema di Paley-Wiener.

::: figure fig:ftr-schwartz {fig=n8-ftr-schwartz width=0.95}
Tre funzioni di $\mathcal{S}(\mathbb{R})$ (linee continue) e le loro trasformate (linee tratteggiate), su $[-3, 3]$. (a) $e^{-\pi x^2}$, la propria trasformata. (b) $x e^{-\pi x^2}$ e la parte immaginaria della sua trasformata; la parte reale è $0$. (c) Il mollificatore $\psi(x) = e^{-1/(1 - x^2)}$ su $(-1, 1)$, e la sua trasformata, calcolata con la formula dei trapezi, con $\hat \psi(0) = \int \psi = 0.4440$ e il suo primo zero vicino a $\xi = 0.80$.
:::

La Sezione 5.6 mostra che l'applicazione del @thm:ftr-schwartz-invariant è suriettiva, con un'inversa della stessa forma. I teoremi dimostrati su $\mathcal{S}(\mathbb{R}^n)$ passano poi a spazi più grandi per densità. La densità vale in ogni $L^p$ con $p < \infty$.

::: proposition prop:ftr-schwartz-dense (Densità)
Sia $1 \le p < \infty$. Allora $C_c^\infty(\mathbb{R}^n)$, e quindi $\mathcal{S}(\mathbb{R}^n)$, è denso in $L^p(\mathbb{R}^n)$.
:::

::: proof
Sia $f \in L^p(\mathbb{R}^n)$ e $\varepsilon > 0$. Per il @thm:lsp-dense esiste una funzione continua $g$ a supporto compatto con $\lVert f - g \rVert_p < \varepsilon$. Sia $\varphi$ un mollificatore. Per la @prop:lsp-mollify, $\lVert g * \varphi_r - g \rVert_p < \varepsilon$ per $r > 0$ abbastanza piccolo. La funzione $g * \varphi_r$ ha supporto compatto. Ha derivate di tutti gli ordini, poiché $\partial^\beta (g * \varphi_r) = g * \partial^\beta \varphi_r$ per il @thm:mct-parameter-derivative. Quindi $g * \varphi_r \in C_c^\infty(\mathbb{R}^n)$, a distanza minore di $2\varepsilon$ da $f$. Infine $\mathcal{S}(\mathbb{R}^n) \subset L^p(\mathbb{R}^n)$: ogni $f \in \mathcal{S}(\mathbb{R}^n)$ è limitata e integrabile, e $|f|^p \le \lVert f \rVert_\infty^{p-1} |f|$.
:::

::: lean prop:ftr-schwartz-dense
:::

Mathlib ha $\mathcal{S}(\mathbb{R}^n)$ come `SchwartzMap`, con le seminorme dell'@eq:ftr-seminorm, e la trasformata come applicazione lineare continua su di esso. I nomi si trovano nelle note del capitolo.

::: check chk:ftr-schwartz
1. $x^3 e^{-\pi x^2}$ appartiene a $\mathcal{S}(\mathbb{R})$? E $e^{-\pi x^2} \sin(e^{x^2})$?
2. Calcola $\lVert e^{-\pi x^2} \rVert_{1, 0}$, cioè l'estremo superiore di $|x| e^{-\pi x^2}$.
3. Sia $f \in \mathcal{S}(\mathbb{R}^2)$. Usa l'@eq:ftr-schwartz-rule per scrivere $\xi_1 \, \partial_2 \hat f(\xi)$ come trasformata di una funzione costruita a partire da $f$.
:::
