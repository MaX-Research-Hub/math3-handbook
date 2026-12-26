---
title: Il teorema di Paley-Wiener
source: content/N8-fourier-analysis/11-uncertainty/05-uncp-paley-wiener.md
source_hash: "e94e6e3b"
translator: agent
reviewed_by: ""
---

Per la @prop:uncp-compact-support un supporto compatto da una parte dà una funzione intera dall'altra, con una maggiorazione della sua crescita. Paley e Wiener dimostrarono il viceversa per $L^2(\mathbb{R})$: la crescita della funzione intera determina il supporto.

::: definition def:uncp-exponential-type (Tipo esponenziale)
Sia $\tau \ge 0$. Una **funzione intera di tipo esponenziale** $\tau$ è una funzione intera $F$ tale che per ogni $\varepsilon > 0$ esiste una costante $K_\varepsilon$ con
$$ |F(z)| \le K_\varepsilon \, e^{(\tau + \varepsilon)|z|} \qquad (z \in \mathbb{C}) . $$ {#eq:uncp-type}
:::

::: lean def:uncp-exponential-type
:::

Quindi «tipo $\tau$» vuol dire tipo al più $\tau$. Le funzioni $e^{i\tau z}$, $\sin \tau z$ e $\cos \tau z$ hanno tipo $\tau$, i polinomi hanno tipo $0$, e $e^{z^2}$ non ha tipo.

::: theorem thm:uncp-paley-wiener (Teorema di Paley-Wiener) {lean="none: Mathlib has no Paley-Wiener theorem"}
Sia $f \in L^2(\mathbb{R})$ e $M \ge 0$. Le seguenti condizioni sono equivalenti.

1. $\hat f(\xi) = 0$ per quasi ogni $\xi$ con $|\xi| > M$.
2. Esiste una funzione intera $F$ di tipo esponenziale $2\pi M$ con $f(x) = F(x)$ per quasi ogni $x \in \mathbb{R}$.

In tal caso $|F(x + iy)| \le \sqrt{2M} \, \lVert f \rVert \, e^{2\pi M |y|}$ per ogni $x, y$ reali.
:::

Questo è il **teorema di Paley-Wiener**. A parole, come nella Sezione 7.6 (@def:psum-band-limited), le funzioni a banda limitata in $[-M, M]$, $M > 0$, sono le funzioni a quadrato integrabile sulla retta che si estendono a funzioni intere di tipo $2\pi M$. La maggiorazione finale è più forte dell'@eq:uncp-type: non ha $\varepsilon$, e ha $|y|$ al posto di $|z|$.

::: proof
Da 1 a 2 scriviamo $F$ come un integrale. Da 2 a 1 calcoliamo $\hat f$ con integrali lungo l'asse immaginario, su cui $e^{-2\pi i x \xi}$ decade.

Da 1 a 2. La funzione $\hat f$ sta in $L^2(\mathbb{R})$ ed è $0$ fuori da $[-M, M]$, quindi è integrabile. Per l'@eq:psum-band-inverse, $f$ coincide quasi ovunque con
$$ F(z) = \int_{-M}^{M} \hat f(\xi) \, e^{2\pi i z \xi} \, d\xi . $$ {#eq:uncp-pw-integral}
Per la @prop:uncp-compact-support, applicata a $\hat f(-\xi)$, $F$ è intera. La disuguaglianza di Cauchy-Schwarz dà la maggiorazione $|F(x + iy)| \le e^{2\pi M |y|} \int_{-M}^M |\hat f| \le \sqrt{2M} \, \lVert f \rVert \, e^{2\pi M |y|}$, quindi $F$ ha tipo $2\pi M$.

Da 2 a 1. Sia $\alpha > 2\pi M$ e sia $|F(z)| \le K e^{\alpha |z|}$. Mostriamo che $\hat f(\xi) = 0$ per quasi ogni $\xi > \frac{\alpha}{2\pi}$. Per $w \in \mathbb{C}$ poni
$$ \Phi(w) = \int_0^\infty F(x) \, e^{-wx} \, dx \ \ (\operatorname{Re} w > 0) , \qquad \Psi(w) = -i \int_0^\infty F(-is) \, e^{iws} \, ds \ \ (\operatorname{Im} w > \alpha) . $$ {#eq:uncp-pw-rays}
Il primo integrale converge perché $F \in L^2(\mathbb{R})$ e il secondo perché $|F(-is) e^{iws}| \le K e^{(\alpha - \operatorname{Im} w) s}$. Entrambe le funzioni sono olomorfe: gli integrali su $[0, n]$ sono olomorfi (@prop:cif-integral-holomorphic) e convergono localmente in modo uniforme (@thm:cif-weierstrass).

Sia $\operatorname{Re} w \ge \beta$ e $\operatorname{Im} w \ge \beta$ con $\beta > \alpha$. L'integrale di $F(z) e^{-wz}$ lungo il quarto di disco con vertici $0$, $R$ e $-iR$ è $0$, per il teorema di Cauchy. Sul suo arco $z = R e^{-i\varphi}$, $0 \le \varphi \le \frac\pi2$, e
$$ \operatorname{Re}(wz) = R ( \operatorname{Re} w \cos\varphi + \operatorname{Im} w \sin\varphi ) \ge \beta R . $$
Quindi il contributo dell'arco è al più $\frac{\pi R}{2} K e^{(\alpha - \beta) R} \to 0$. I due segmenti danno $\Phi(w) = \Psi(w)$. Per il teorema d'identità, $\Phi = \Psi$ per $\operatorname{Re} w > 0$ e $\operatorname{Im} w > \alpha$. Il quarto di disco con vertici $0$, $-R$ e $-iR$ dà nello stesso modo $\int_{-\infty}^0 F(x) \, e^{-wx} \, dx = -\Psi(w)$ per $\operatorname{Re} w < 0$ e $\operatorname{Im} w > \alpha$.

Sia $t > \alpha$ e $\varepsilon > 0$, e prendi $w = \varepsilon + it$ e $w = -\varepsilon + it$. Allora
$$ \int_{\mathbb{R}} f(x) \, e^{-\varepsilon |x|} e^{-itx} \, dx = \Psi(\varepsilon + it) - \Psi(-\varepsilon + it) = 2 \int_0^\infty F(-is) \, e^{-ts} \sin(\varepsilon s) \, ds . $$ {#eq:uncp-pw-jump}
Poiché $|\sin \varepsilon s| \le \varepsilon s$, il secondo membro è al più $2 \varepsilon K \int_0^\infty s \, e^{-(t - \alpha)s} \, ds = \frac{2 \varepsilon K}{(t - \alpha)^2}$. Quindi per $f_\varepsilon(x) = f(x) e^{-\varepsilon|x|}$ vale $\hat f_\varepsilon(\xi) \to 0$ per $\varepsilon \to 0$, per ogni $\xi > \frac{\alpha}{2\pi}$. D'altra parte $f_\varepsilon \to f$ in $L^2(\mathbb{R})$ per la convergenza dominata, quindi $\hat f_\varepsilon \to \hat f$ in $L^2(\mathbb{R})$. La convergenza in $L^2$ implica la convergenza in misura (@prop:lsp-modes), quindi una successione di valori di $\varepsilon$ dà la convergenza quasi ovunque (@prop:lsp-riesz-subsequence), e $\hat f = 0$ quasi ovunque su $(\frac{\alpha}{2\pi}, \infty)$.

Poiché $\alpha > 2\pi M$ era arbitrario, $\hat f = 0$ quasi ovunque su $(M, \infty)$. Lo stesso ragionamento per $F(-z)$ copre $(-\infty, -M)$.
:::

Per inversione il teorema vale anche con i ruoli scambiati: $f \in L^2(\mathbb{R})$ è $0$ quasi ovunque fuori da $[-R, R]$ se e solo se $\hat f$ si estende a una funzione intera di tipo esponenziale $2\pi R$. Questo è il viceversa della @prop:uncp-compact-support per $L^2(\mathbb{R})$.

::: example ex:uncp-sinc (La crescita di una funzione a banda limitata)
La funzione $f(x) = \frac{\sin \pi x}{\pi x}$ ha trasformata $\mathbf{1}_{[-1/2, 1/2]}$, quindi $M = \frac12$ e il tipo è $\pi$. Sull'asse immaginario $F(iy) = \frac{\sinh \pi y}{\pi y}$, e
$$ \ln F(iy) = \pi y - \ln(2\pi y) + \ln(1 - e^{-2\pi y}) \qquad (y > 0) . $$
La pendenza tende a $\pi = 2\pi M$. La funzione $\frac{\sin 2\pi x}{2\pi x}$ ha $M = 1$ e pendenza $2\pi$ (@fig:uncp-paley-wiener).
:::

::: figure fig:uncp-paley-wiener {fig=n8-uncp-paley-wiener width=0.95}
A sinistra: $\frac{\sin \pi x}{\pi x}$ e $\frac{\sin 2\pi x}{2\pi x}$ (linea tratteggiata), con le frequenze massime $M = \frac12$ e $M = 1$. A destra: $\ln F(iy)$ per entrambe, con rette tratteggiate di pendenza $2\pi M$ per l'origine. Per $y = 2$ i valori sono $3.752$ e $9.342$, sotto $2\pi$ e $4\pi$.
:::

Esiste una versione per le distribuzioni, dovuta a Schwartz. Sia $R \ge 0$. Una distribuzione temperata $T$ su $\mathbb{R}$ ha supporto (@sec:lcvx-distributions) in $[-R, R]$ se e solo se $\hat T$ si estende a una funzione intera $F$ con $|F(z)| \le K (1 + |z|)^N e^{2\pi R |\operatorname{Im} z|}$ per qualche $K$ e $N$. Qui non lo dimostriamo; vedi [@hormander1983, Teorema 7.3.1].

::: check chk:uncp-paley-wiener
1. Trova il tipo minimo di $\cos^2 \pi z$.
2. Sia $f(x) = e^{-\pi x^2}$. Perché non è a banda limitata?
3. La funzione $\cos 2\pi x$ si estende a una funzione intera di tipo $2\pi$. Perché non puoi applicarle il @thm:uncp-paley-wiener?
:::
