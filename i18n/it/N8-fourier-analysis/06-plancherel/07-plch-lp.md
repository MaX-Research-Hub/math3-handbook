---
title: La trasformata su $L^p$
source: content/N8-fourier-analysis/06-plancherel/07-plch-lp.md
source_hash: "49cacced"
translator: agent
reviewed_by: ""
---

Ora abbiamo due maggiorazioni per la trasformata. Per $f \in L^1(\mathbb{R}^n)$, $\lVert \hat f \rVert_\infty \le \lVert f \rVert_1$, poiché $|e^{-2\pi i x \cdot \xi}| = 1$. Per $f \in L^2(\mathbb{R}^n)$, $\lVert \mathcal{F} f \rVert_2 = \lVert f \rVert_2$. Gli esponenti tra $1$ e $2$ sono collegati dall'esponente coniugato $p' = \frac{p}{p - 1}$, con $\frac1p + \frac{1}{p'} = 1$.

Una funzione $f \in L^p(\mathbb{R}^n)$ con $1 < p < 2$ ha una trasformata. Spezza $f = f_1 + f_2$, dove $f_1 = f \mathbf{1}_{\{|f| > 1\}}$ e $f_2 = f \mathbf{1}_{\{|f| \le 1\}}$. Allora $|f_1| \le |f|^p$ e $|f_2|^2 \le |f|^p$, quindi $f_1 \in L^1$ e $f_2 \in L^2$, e poni $\mathcal{F} f = \hat f_1 + \mathcal{F} f_2$. Un'altra scomposizione dà la stessa funzione, perché le due definizioni coincidono su $L^1 \cap L^2$ per la parte 2 del @thm:plch-plancherel. Il teorema successivo stabilisce quanto è grande $\mathcal{F} f$.

::: theorem thm:plch-hausdorff-young (Disuguaglianza di Hausdorff-Young) {lean="none: Mathlib has no Riesz-Thorin interpolation and no Hausdorff-Young inequality"}
Sia $1 \le p \le 2$ e $f \in L^p(\mathbb{R}^n)$. Allora $\mathcal{F} f \in L^{p'}(\mathbb{R}^n)$ e
$$ \lVert \mathcal{F} f \rVert_{p'} \le \lVert f \rVert_p . $$
:::

La disuguaglianza è la **disuguaglianza di Hausdorff-Young**. La sua dimostrazione interpola tra i casi $p = 1$ e $p = 2$ con il teorema di M. Riesz e Thorin, dimostrato in N13, *Analisi armonica*. Il libro di Titchmarsh ne dà una dimostrazione [@titchmarsh1937], e le note ne riportano la storia.

Per la gaussiana $g(x) = e^{-\pi x^2}$ su $\mathbb{R}$, $\hat g = g$ e $\lVert g \rVert_p = p^{-1/(2p)}$. Con $p = \frac43$ e $p' = 4$,
$$ \frac{\lVert \hat g \rVert_4}{\lVert g \rVert_{4/3}} = \frac{4^{-1/8}}{(4/3)^{-3/8}} = \frac{0.840896}{0.897735} = 0.936687 . $$
Quindi per $p = \frac43$ la disuguaglianza è stretta per la gaussiana, a differenza del caso $p = 2$.

## Solo l'esponente $p'$

Supponi che $\lVert \hat f \rVert_q \le C \lVert f \rVert_p$ per ogni $f \in \mathcal{S}(\mathbb{R}^n)$. Sia $f_\lambda(x) = f(\lambda x)$ per $\lambda > 0$. Allora $\lVert f_\lambda \rVert_p = \lambda^{-n/p} \lVert f \rVert_p$, e $\hat f_\lambda(\xi) = \lambda^{-n} \hat f(\xi / \lambda)$ dà $\lVert \hat f_\lambda \rVert_q = \lambda^{-n + n/q} \lVert \hat f \rVert_q$. I due membri cambiano nello stesso modo per ogni $\lambda$ solo se $-n + \frac{n}{q} = -\frac{n}{p}$, cioè $q = p'$.

Anche le coppie con $q = p'$ e $p > 2$ non vanno bene. Prendi il chirp (un'onda di frequenza crescente) $f_t(x) = e^{-\pi (1 - i t) x^2}$ su $\mathbb{R}$, con $t$ reale. Il suo modulo è $g$, quindi $\lVert f_t \rVert_p = \lVert g \rVert_p$. Per la trasformata gaussiana del @thm:ftr-gaussian e il prolungamento analitico nel parametro, $\hat f_t(\xi) = (1 - i t)^{-1/2} e^{-\pi \xi^2 / (1 - i t)}$, il cui modulo è $(1 + t^2)^{-1/4} e^{-\pi \xi^2 / (1 + t^2)}$. Un calcolo dà
$$ \frac{\lVert \hat f_t \rVert_{p'}}{\lVert f_t \rVert_p} = c_p \, (1 + t^2)^{\frac14 - \frac{1}{2p}} , $$ {#eq:plch-chirp}
con $c_p$ indipendente da $t$. Per $p > 2$ l'esponente è positivo, quindi il rapporto non è limitato. Per $p = 4$ vale $1.9008$, $3.3761$ e $6.0035$ per $t = 10$, $100$ e $1000$. Il chirp distribuisce la sua trasformata su un intervallo largo senza cambiare $|f_t|$. La @fig:plch-lp mostra gli esponenti.

::: figure fig:plch-lp {fig=n8-plch-lp width=0.55}
Il quadrato delle coppie $(\frac1p, \frac1q)$. Una maggiorazione $\lVert \hat f \rVert_q \le C \lVert f \rVert_p$ può valere solo sulla retta $\frac1p + \frac1q = 1$. Vale nella metà continua, da $L^1 \to L^\infty$ al teorema di Plancherel in $(\frac12, \frac12)$, e non vale nella metà tratteggiata.
:::

Quindi per $p > 2$ non esiste una maggiorazione nella norma di $L^{p'}$. In effetti la trasformata di una funzione in $L^p$ con $p > 2$ può non essere una funzione. Il Capitolo 8 tratta funzioni di questo tipo come distribuzioni temperate, dove la trasformata è sempre definita.

::: check chk:plch-lp
1. Che cosa afferma la disuguaglianza di Hausdorff-Young per $p = 1$ e per $p = 2$?
2. Usa il ragionamento di scala per dimostrare che nessuna maggiorazione $\lVert \hat f \rVert_2 \le C \lVert f \rVert_1$ vale su $\mathcal{S}(\mathbb{R})$.
3. Perché il chirp non contraddice il teorema per $p = \frac43$?
:::
