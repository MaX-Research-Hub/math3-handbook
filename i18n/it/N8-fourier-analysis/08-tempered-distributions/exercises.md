---
title: Esercizi
source: content/N8-fourier-analysis/08-tempered-distributions/exercises.md
source_hash: "94361a2d"
translator: agent
reviewed_by: ""
---

::: exercise exr:tdis-delta-pairs {level=1}
Sia $a > 0$. Trova le trasformate di $\frac12(\delta_a + \delta_{-a})$, $\delta_a - \delta_{-a}$ e $\delta_a'$ su $\mathbb{R}$.
:::

::: exercise exr:tdis-square {level=1}
Trova la trasformata di $(x - 1)^2$ su $\mathbb{R}$. Controlla il risultato sulla funzione test $e^{-\pi x^2}$.
:::

::: exercise exr:tdis-sign {level=1}
Dimostra con la definizione che $|x|' = \operatorname{sgn}$ e $|x|'' = 2\delta$ in $\mathcal{S}'(\mathbb{R})$. Deduci che la trasformata $U$ di $|x|$ soddisfa $\xi^2 U = -\frac{1}{2\pi^2}$.
:::

::: exercise exr:tdis-not-tempered {level=2}
1. Dimostra che $e^x \cos(e^x)$ definisce una distribuzione temperata su $\mathbb{R}$, come derivata di una funzione limitata.
2. Dimostra che $\sum_{k \ge 1} k^5 \delta_k$ è temperata, e che la distribuzione $\sum_{k \ge 1} e^k \delta_k$ non lo è.
:::

::: exercise exr:tdis-cos {level=2}
Sia $a > 0$. Trova le trasformate di $\cos 2\pi a x$, $\cos^2 2\pi a x$ e $\operatorname{sgn}(x) \cos 2\pi a x$ su $\mathbb{R}$.
:::

::: exercise exr:tdis-pv {level=2}
Trova la trasformata di $\operatorname{pv} \frac1x$ senza la funzione segno. Per $0 < \varepsilon < R$ scrivi $\int_{\varepsilon \le |x| \le R} \frac{\hat \varphi(x)}{x} \, dx$ come $\int m_{\varepsilon, R}(\xi) \varphi(\xi) \, d\xi$, e usa l'integrale di Dirichlet (@prop:res-dirichlet-integral).
:::

::: exercise exr:tdis-delta-h {level=2}
Per quali $s$ le distribuzioni $\delta^{(m)}$, $m \ge 0$, e $\operatorname{pv} \frac1x$ appartengono a $H^s(\mathbb{R})$? Dimostra che $\operatorname{sgn}$ non appartiene a nessun $H^s(\mathbb{R})$.
:::

::: exercise exr:tdis-division {level=2}
1. Sia $T \in \mathcal{S}'(\mathbb{R})$ con $xT = 0$. Dimostra che $T = c \, \delta$ per una costante $c$.
2. Trova tutte le $T \in \mathcal{S}'(\mathbb{R})$ con $xT = 1$. Quali sono dispari?
3. Deduci la trasformata di $\operatorname{sgn}$ da $\operatorname{sgn}' = 2\delta$.
:::

::: exercise exr:tdis-chirp {level=2}
Per $\operatorname{Re} z > 0$ la trasformata di $e^{-\pi z x^2}$ è $z^{-1/2} e^{-\pi \xi^2 / z}$, con la radice che ha parte reale positiva. Dimostralo a partire dal caso $z > 0$, e poi fai tendere $z \to -i$ per dimostrare che la trasformata di $e^{i\pi x^2}$ è $e^{i\pi/4} e^{-i\pi \xi^2}$.
:::

::: exercise exr:tdis-isomorphism {level=3}
1. Sia $T \in \mathcal{S}'(\mathbb{R}^n)$. Trova funzioni $f_j \in C_c^\infty(\mathbb{R}^n)$ con $f_j \to T$ in $\mathcal{S}'(\mathbb{R}^n)$.
2. Dimostra che $T \mapsto \hat T$ è l'unica applicazione debolmente\* continua di $\mathcal{S}'(\mathbb{R}^n)$ in sé che è data dall'integrale su $C_c^\infty(\mathbb{R}^n)$.
:::

::: exercise exr:tdis-l2-restriction {level=3}
Dai una seconda dimostrazione del @thm:tdis-l2-restriction, che usa il @thm:plch-schwartz ma non il @thm:plch-plancherel. Dimostra prima che $T \in \mathcal{S}'(\mathbb{R}^n)$ è una funzione $f \in L^2(\mathbb{R}^n)$ se e solo se $|T(\varphi)| \le C \lVert \varphi \rVert_2$ per ogni $\varphi \in \mathcal{S}(\mathbb{R}^n)$, e che il minimo $C$ è $\lVert f \rVert_2$.
:::

::: exercise exr:tdis-comb {level=3}
Dimostra che $\hat \delta_{\mathbb{Z}} = \delta_{\mathbb{Z}}$ senza la formula di somma di Poisson.

1. Sia $T \in \mathcal{S}'(\mathbb{R})$ con $T(\cdot - 1) = T$ e $e^{2\pi i x} T = T$. Dimostra che $T = c \, \delta_{\mathbb{Z}}$.
2. Dimostra che $\hat \delta_{\mathbb{Z}}$ ha entrambe le proprietà, e trova $c$ con una gaussiana.
:::

::: exercise exr:tdis-sobolev-embedding {level=3}
1. Sia $0 < \sigma < 1$ e $s = \frac n2 + \sigma$. Dimostra che $|f(x) - f(y)| \le C |x - y|^\sigma \lVert f \rVert_{H^s}$ per $f \in H^s(\mathbb{R}^n)$.
2. Sia $\hat T(\xi) = \frac{(1 + |\xi|^2)^{-n/2}}{\log(2 + |\xi|^2)}$. Dimostra che $T \in H^{n/2}(\mathbb{R}^n)$, e che $T$ non è una funzione limitata.
:::

::: exercise exr:tdis-liouville {level=3}
Sia $T \in \mathcal{S}'(\mathbb{R}^n)$ con $\Delta T = 0$. Dimostra che $T$ è un polinomio. Deduci che una funzione armonica limitata su $\mathbb{R}^n$ è costante.
:::

::: exercise exr:tdis-schwartz-structure {level=4 source=schwartz1950}
Dimostra il @thm:tdis-structure su $\mathbb{R}$. Sia $|T(\varphi)| \le C q_N(\varphi)$.

1. Dimostra che $|T(\varphi)| \le C' \sum_{j \le N + 1} \int (1 + |x|)^N |\varphi^{(j)}(x)| \, dx$.
2. Deduci che $T = \sum_{j \le N + 1} g_j^{(j)}$ con $g_j$ misurabili e $|g_j(x)| \le C''(1 + |x|)^N$.
3. Scrivi $T$ come derivata, di un certo ordine, di una sola funzione continua a crescita polinomiale.
:::

::: exercise exr:tdis-bochner {level=4 source=bochner1932}
Bochner diede le trasformate di funzioni a crescita polinomiale prima che esistessero le distribuzioni. Sia $\int_{\mathbb{R}} \frac{|f(x)|}{1 + x^2} \, dx < \infty$ e
$$ E(\xi) = \int_{\mathbb{R}} f(x) \, \frac{e^{-2\pi i x \xi} - \ell(x, \xi)}{(-2\pi i x)^2} \, dx , \qquad \ell(x, \xi) = \begin{cases} 1 - 2\pi i x \xi , & |x| \le 1 , \\ 0 , & |x| > 1 . \end{cases} $$
Dimostra che $E$ è continua con $|E(\xi)| \le C(1 + \xi^2)$, e che $\hat f = E''$ in $\mathcal{S}'(\mathbb{R})$. Trova $E$ per $f = 1$ a meno di un polinomio di grado $1$.
:::

::: exercise exr:tdis-delta-compute {level=2 compute=true}
Sia $b(x) = e^{1 - 1/(1 - x^2)}$ per $|x| < 1$ e $b(x) = 0$ altrove. Calcola l'accoppiamento di $\sum_{|k| \le N} e^{2\pi i k x}$ con $b$ per $N = 4, 8, 16, 32$. Qual è il limite, e perché l'errore è più piccolo di ogni potenza di $\frac1N$ per $N$ grande?
:::

::: exercise exr:tdis-lean {level=2 lean=true}
Enuncia in Lean che la trasformata della delta in $0$ su $\mathbb{R}$ è la misura di Lebesgue, come distribuzione temperata. Dimostralo con Mathlib.
:::

## Approfondimenti

- Spiega a un amico perché la classe dei funzionali si restringe quando la classe delle funzioni test si allarga. Usa $e^x$ e la gaussiana.
- Discutine con il tuo gruppo: un'onda pura ha una sola frequenza, e una delta ha tutte le frequenze in quantità uguali. Quali distribuzioni temperate stanno tra le due?
- Spiega l'idea principale con parole tue: come si può trasformare un oggetto cambiando solo la funzione test?
- Progetto: disegna le somme parziali $\sum_{|k| \le N} e^{2\pi i k x}$ e le loro medie su $N$, i nuclei di Fejér del Capitolo 2. Metti le due figure una accanto all'altra e spiega quale convergenza fa vedere ciascuna.
