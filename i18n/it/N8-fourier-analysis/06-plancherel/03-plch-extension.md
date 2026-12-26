---
title: La trasformata su $L^2$
source: content/N8-fourier-analysis/06-plancherel/03-plch-extension.md
source_hash: "46c3c7d4"
translator: agent
reviewed_by: ""
---

Un'applicazione lineare che conserva le norme su un sottospazio denso si estende alla chiusura. Qui il sottospazio è $\mathcal{S}(\mathbb{R}^n)$, la chiusura è $L^2(\mathbb{R}^n)$ e l'estensione è la trasformata di una funzione a quadrato integrabile.

L'applicazione $f \mapsto \hat f$ da $\mathcal{S}(\mathbb{R}^n)$ in $L^2(\mathbb{R}^n)$ soddisfa $\lVert \hat f - \hat g \rVert_2 = \lVert f - g \rVert_2$ per il @thm:plch-schwartz, quindi è uniformemente continua rispetto alla distanza di $L^2$. Lo spazio di Schwartz è denso in $L^2(\mathbb{R}^n)$ e $L^2(\mathbb{R}^n)$ è completo (@thm:lsp-riesz-fischer). Per il @thm:cmpl-extension esiste esattamente un'applicazione continua di $L^2(\mathbb{R}^n)$ in sé che coincide con $f \mapsto \hat f$ su $\mathcal{S}(\mathbb{R}^n)$ (@fig:plch-extension).

::: definition def:plch-transform-l2 (Trasformata di Fourier-Plancherel)
La **trasformata di Fourier-Plancherel** è l'applicazione continua $\mathcal{F} \colon L^2(\mathbb{R}^n) \to L^2(\mathbb{R}^n)$ con $\mathcal{F} f = \hat f$ per $f \in \mathcal{S}(\mathbb{R}^n)$. Se $f_k \in \mathcal{S}(\mathbb{R}^n)$ e $\lVert f_k - f \rVert_2 \to 0$, allora $\mathcal{F} f$ è il limite in $L^2$ di $\hat f_k$.
:::

::: lean def:plch-transform-l2
:::

::: figure fig:plch-extension {fig=n8-plch-extension width=0.85}
L'estensione. Le funzioni di Schwartz $f_k \to f$ hanno trasformate $\hat f_k$ alle stesse distanze reciproche, quindi queste convergono, e il loro limite è $\mathcal{F} f$.
:::

::: theorem thm:plch-plancherel (Teorema di Plancherel)
1. $\mathcal{F}$ è un operatore unitario di $L^2(\mathbb{R}^n)$: è lineare e suriettiva, e $\langle \mathcal{F} f, \mathcal{F} g \rangle = \langle f, g \rangle$ per ogni $f, g$. In particolare $\lVert \mathcal{F} f \rVert_2 = \lVert f \rVert_2$. L'inversa è l'estensione continua di $g \mapsto \check g$ da $\mathcal{S}(\mathbb{R}^n)$.
2. Se $f \in L^1(\mathbb{R}^n) \cap L^2(\mathbb{R}^n)$, allora $\mathcal{F} f = \hat f$ quasi ovunque.
:::

::: proof
Parte 1. Sia $f_k \to f$ e $g_k \to g$ in $L^2$, con $f_k, g_k \in \mathcal{S}(\mathbb{R}^n)$, e siano $a, b \in \mathbb{C}$. Allora $a f_k + b g_k \to a f + b g$, quindi $\mathcal{F}(a f + b g)$ è il limite di $a \hat f_k + b \hat g_k$, che è $a \mathcal{F} f + b \mathcal{F} g$. Il prodotto scalare è continuo su $L^2 \times L^2$, per la disuguaglianza di Cauchy-Schwarz. Quindi il limite di $\langle \hat f_k, \hat g_k \rangle = \langle f_k, g_k \rangle$ (@thm:plch-schwartz) dà $\langle \mathcal{F} f, \mathcal{F} g \rangle = \langle f, g \rangle$.

Allo stesso modo $g \mapsto \check g$ si estende a un'applicazione lineare continua $\mathcal{G}$ di $L^2(\mathbb{R}^n)$, poiché $\lVert \check g \rVert_2 = \lVert g \rVert_2$ su $\mathcal{S}(\mathbb{R}^n)$. Per la formula di inversione di Fourier, $\mathcal{G} \mathcal{F} f = f$ e $\mathcal{F} \mathcal{G} f = f$ per $f \in \mathcal{S}(\mathbb{R}^n)$. Entrambi i membri sono continui in $f$ e coincidono su un insieme denso, quindi coincidono su $L^2(\mathbb{R}^n)$. Perciò $\mathcal{F}$ è una biiezione con inversa $\mathcal{G}$.

Parte 2. Sia $f \in L^1 \cap L^2$. Per la convergenza dominata (@thm:mct-dominated), $g_k = f \, \mathbf{1}_{\{|x| \le R_k\}}$ soddisfa $\lVert f - g_k \rVert_1 < \frac1k$ e $\lVert f - g_k \rVert_2 < \frac1k$ per un $R_k$. Sia $\varphi$ un mollificatore (@def:lsp-mollifier). Per la @prop:lsp-mollify con $p = 1$ e $p = 2$, un opportuno $r_k > 0$ dà $f_k = g_k * \varphi_{r_k}$ a distanza minore di $\frac1k$ da $g_k$ in entrambe le norme. La funzione $f_k$ ha supporto compatto e derivate di ogni ordine per il @thm:mct-parameter-derivative, come nella dimostrazione della @prop:ftr-schwartz-dense. Quindi $f_k \in \mathcal{S}(\mathbb{R}^n)$ e $f_k \to f$ in $L^1$ e in $L^2$.

 Ora $|\hat f_k(\xi) - \hat f(\xi)| \le \lVert f_k - f \rVert_1$ per ogni $\xi$, quindi $\hat f_k \to \hat f$ in ogni punto. Inoltre $\hat f_k \to \mathcal{F} f$ in $L^2$. Per la @prop:lsp-modes e la @prop:lsp-riesz-subsequence, una sottosuccessione di $(\hat f_k)$ converge a $\mathcal{F} f$ quasi ovunque. Quindi $\mathcal{F} f = \hat f$ quasi ovunque.
:::

::: lean thm:plch-plancherel
:::

Questo è il **teorema di Plancherel**. Per la parte 1, $\mathcal{F}$ è un [[unitary-operator|operatore unitario]] nel senso di A2, *Algebra lineare avanzata*, ora su uno spazio di dimensione infinita. La parte 1 mantiene una promessa: N7, *Analisi funzionale*, rimandava a questo volume per la dimostrazione. Per la parte 2 puoi scrivere $\hat f$ al posto di $\mathcal{F} f$ senza ambiguità, e qui lo faremo spesso.

La parte 2 non è automatica. La trasformata $\mathcal{F} f$ è una classe di funzioni uguali quasi ovunque, senza un valore in un punto, e la parte 2 dice che questa classe contiene la funzione continua $\hat f$.

## La trasformata come limite

Per $f \in L^2$ l'integrale $\int f(x) e^{-2\pi i x \cdot \xi} \, dx$ può divergere, ma gli integrali troncati convergono in $L^2$.

::: proposition prop:plch-limit (La trasformata come limite di integrali) {lean="none: Mathlib defines the transform on L2 by density from Schwartz functions and has no truncated integrals converging to it"}
Sia $f \in L^2(\mathbb{R}^n)$ e per $R > 0$ sia
$$ F_R(\xi) = \int_{|x| \le R} f(x) \, e^{-2\pi i x \cdot \xi} \, dx . $$
Allora $F_R(\xi)$ è definita per ogni $\xi$, e $\lVert F_R - \mathcal{F} f \rVert_2 \to 0$ per $R \to \infty$.
:::

::: proof
Sia $f_R = f \, \mathbf{1}_{\{|x| \le R\}}$ e sia $B_R$ la palla di raggio $R$. Per la disuguaglianza di Hölder con $p = 2$ (@thm:lsp-holder), $\lVert f_R \rVert_1 \le m(B_R)^{1/2} \lVert f \rVert_2$, quindi $f_R \in L^1 \cap L^2$ e $F_R = \hat f_R$ è definita ovunque. Per la parte 2 del @thm:plch-plancherel, $F_R = \mathcal{F} f_R$ quasi ovunque. Per la parte 1, $\lVert F_R - \mathcal{F} f \rVert_2 = \lVert f_R - f \rVert_2$. Questo tende a $0$ per la convergenza dominata, poiché $|f - f_R|^2 \le |f|^2$ e $f_R \to f$ in ogni punto.
:::

Prendi la funzione $s(x) = \frac{\sin \pi x}{\pi x}$ della Sezione 6.1, con $n = 1$. Per la @prop:plch-limit, $\hat s_R \to \mathcal{F} s$ in $L^2$. Per l'inversione del rettangolo nella @prop:ftr-dirichlet-integral, $\hat s_R(\xi) \to \chi(\xi)$ per $\xi \ne \pm\frac12$. Esiste una successione $R_k \to \infty$ lungo la quale $\hat s_{R_k} \to \mathcal{F} s$ quasi ovunque, per la @prop:lsp-riesz-subsequence. Quindi $\mathcal{F} s = \chi$, la trasformata prevista nella Sezione 6.1. Per la parte 1 del @thm:plch-plancherel,
$$ \lVert \hat s_R - \chi \rVert_2^2 = \lVert s_R - s \rVert_2^2 = 2 \int_R^\infty \frac{\sin^2 \pi x}{\pi^2 x^2} \, dx \approx \frac{1}{\pi^2 R} , $$
poiché $\sin^2$ ha media $\frac12$. Questo dà $0.2251$, $0.1125$ e $0.0563$ per $R = 2$, $8$ e $32$, rispetto ai valori esatti $0.2237$, $0.1125$ e $0.0563$ della Sezione 6.1.

La proposizione vale anche con i cubi $[-R, R]^n$ al posto delle palle, con la stessa dimostrazione. Non dice che $F_R(\xi) \to \mathcal{F} f(\xi)$ per quasi ogni $\xi$. A questa domanda, per le serie di Fourier, risponde il teorema di Carleson (@rem:fejr-carleson), e questo capitolo non ne ha bisogno.

::: check chk:plch-extension
1. Perché un'applicazione $T$ di uno spazio normato con $\lVert T f - T g \rVert = \lVert f - g \rVert$ è uniformemente continua?
2. Sia $f = \mathbf{1}_{[0, 1]}$. Quanto vale $\mathcal{F} f$?
3. Usa la parte 1 del @thm:plch-plancherel e $\mathcal{F} s = \chi$ per calcolare $\int s(x) \, \frac{\sin 2\pi x}{2\pi x} \, dx$, dove $s(x) = \frac{\sin \pi x}{\pi x}$.
:::
