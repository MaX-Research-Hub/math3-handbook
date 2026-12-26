---
title: Lo spazio delle distribuzioni temperate
source: content/N8-fourier-analysis/08-tempered-distributions/02-tdis-definition.md
source_hash: "6103a32d"
translator: agent
reviewed_by: ""
---

Un funzionale su $\mathcal{S}(\mathbb{R}^n)$ è utile solo se piccole variazioni della funzione test producono piccole variazioni del suo valore. Le seminorme di Schwartz $\lVert \varphi \rVert_{\alpha, \beta} = \sup |x^\alpha \partial^\beta \varphi|$ dell'@eq:ftr-seminorm dicono che cosa vuol dire una piccola variazione. Per un intero $N \ge 0$ ne raccogliamo un numero finito in
$$ q_N(\varphi) = \sum_{|\alpha| \le N, \, |\beta| \le N} \lVert \varphi \rVert_{\alpha, \beta} . $$ {#eq:tdis-qn}
Allora $q_0 \le q_1 \le q_2 \le \cdots$, e $\varphi_k \to \varphi$ in $\mathcal{S}(\mathbb{R}^n)$ esattamente quando $q_N(\varphi_k - \varphi) \to 0$ per ogni $N$. Poiché $(1 + |x|^2)^m$ è una somma di multipli dei monomi $x^{2\alpha}$ con $|\alpha| \le m$, esistono costanti $C_m$ tali che
$$ (1 + |x|^2)^m \, |\partial^\beta \varphi(x)| \le C_m \, q_N(\varphi) , \qquad N \ge \max(2m, |\beta|) . $$ {#eq:tdis-weight}

## La definizione

Entrambi i funzionali della Sezione 8.1 sono maggiorati da una $q_N$. Per la delta, $|\varphi(0)| \le \sup |\varphi| = q_0(\varphi)$. Per la costante $1$ su $\mathbb{R}$, l'@eq:tdis-weight con $m = 1$ dà $\big| \int \varphi \big| \le C_1 q_2(\varphi) \int \frac{dx}{1 + x^2} = \pi C_1 q_2(\varphi)$.

::: definition def:tdis-tempered (Distribuzione temperata)
Una **distribuzione temperata** su $\mathbb{R}^n$ è un funzionale lineare $T : \mathcal{S}(\mathbb{R}^n) \to \mathbb{C}$ per il quale esistono una costante $C$ e un intero $N \ge 0$ tali che
$$ |T(\varphi)| \le C \, q_N(\varphi) \qquad \text{per ogni }  \varphi \in \mathcal{S}(\mathbb{R}^n) . $$ {#eq:tdis-bound}
Le distribuzioni temperate su $\mathbb{R}^n$ formano lo spazio vettoriale $\mathcal{S}'(\mathbb{R}^n)$.
:::

::: lean def:tdis-tempered
:::

Questa maggiorazione equivale alla continuità: un funzionale lineare $T$ su $\mathcal{S}(\mathbb{R}^n)$ è una distribuzione temperata esattamente quando $\varphi_k \to \varphi$ in $\mathcal{S}(\mathbb{R}^n)$ implica $T(\varphi_k) \to T(\varphi)$. Se vale l'@eq:tdis-bound, allora $|T(\varphi_k) - T(\varphi)| \le C q_N(\varphi_k - \varphi) \to 0$. Se la maggiorazione non vale per nessuna coppia $C = N = k$, esistono $\varphi_k$ con $|T(\varphi_k)| > k \, q_k(\varphi_k)$. Allora $q_k(\varphi_k) > 0$, e $\theta_k = \varphi_k / (k \, q_k(\varphi_k))$ soddisfa $q_N(\theta_k) \le \frac1k$ per $k \ge N$. Quindi $\theta_k \to 0$, mentre $|T(\theta_k)| > 1$.

## Le distribuzioni temperate sono distribuzioni

Una distribuzione su $\mathbb{R}^n$, nel senso della @def:lcvx-distribution, è un funzionale lineare $u$ su $C_c^\infty(\mathbb{R}^n)$ con una maggiorazione su ogni compatto $K$. Per le $\varphi$ con supporto in $K$, $|u(\varphi)|$ è al più una costante moltiplicata per una norma $p_m(\varphi) = \max_{|\beta| \le m} \sup |\partial^\beta \varphi|$. Qui la costante e $m$ possono dipendere da $K$.

::: lemma lem:tdis-dense (Le funzioni test sono dense) {lean="none: Mathlib has no density of test functions in the Schwartz space"}
Sia $\chi \in C_c^\infty(\mathbb{R}^n)$ con $\chi = 1$ sulla palla unitaria e sia $\varphi \in \mathcal{S}(\mathbb{R}^n)$. Allora $\varphi_R(x) = \chi(x/R) \, \varphi(x)$ tende a $\varphi$ in $\mathcal{S}(\mathbb{R}^n)$ per $R \to \infty$.
:::

::: proof
Sia $R \ge 1$. Per la regola di Leibniz, $\partial^\beta (\varphi_R - \varphi)$ è $(\chi(x/R) - 1) \, \partial^\beta \varphi$ più una somma finita di termini $c \, R^{-|\gamma|} (\partial^\gamma \chi)(x/R) \, \partial^{\beta - \gamma} \varphi$ con $0 \ne \gamma \le \beta$. Tutti questi termini si annullano per $|x| < R$, e i loro primi fattori sono maggiorati da una costante. Per $|x| \ge R$ vale $1 \le |x|^2 / R^2$. Quindi $|x^\alpha \partial^\beta (\varphi_R - \varphi)(x)|$ è al più $\frac{C}{R^2} \sum_{\gamma \le \beta} |x|^2 |x^\alpha \, \partial^{\gamma} \varphi(x)|$, che è al più $\frac{C'}{R^2} \, q_N(\varphi)$ con $N = |\alpha| + |\beta| + 2$.
:::

Sia $T$ una distribuzione temperata con la maggiorazione dell'@eq:tdis-bound, e sia $K$ contenuto nella palla di raggio $R \ge 1$. Per $\varphi \in C_c^\infty(\mathbb{R}^n)$ con supporto in $K$, $|x^\alpha \partial^\beta \varphi| \le R^N p_N(\varphi)$ quando $|\alpha|, |\beta| \le N$. Quindi $|T(\varphi)| \le C' R^N p_N(\varphi)$, e la restrizione di $T$ a $C_c^\infty(\mathbb{R}^n)$ è una distribuzione. La restrizione non fa perdere niente: se $T_1 = T_2$ su $C_c^\infty(\mathbb{R}^n)$, allora $T_1(\varphi) = \lim T_1(\varphi_R) = \lim T_2(\varphi_R) = T_2(\varphi)$ per ogni $\varphi \in \mathcal{S}(\mathbb{R}^n)$, per il @lem:tdis-dense. Quindi $\mathcal{S}'(\mathbb{R}^n)$ è un sottospazio dello spazio $\mathcal{D}'(\mathbb{R}^n)$ di tutte le distribuzioni, la classe più piccola annunciata da N7. Le funzioni test sono incluse nel verso opposto: $C_c^\infty(\mathbb{R}^n) \subset \mathcal{S}(\mathbb{R}^n)$. Più funzioni test vuol dire meno funzionali (@fig:tdis-classes).

::: figure fig:tdis-classes {fig=n8-tdis-classes width=0.9}
A sinistra: le funzioni test $C_c^\infty$ sono contenute nello spazio di Schwartz $\mathcal{S}$, che contiene la gaussiana $e^{-\pi x^2}$. A destra: i funzionali sono contenuti nel verso opposto. Ogni distribuzione temperata è una distribuzione, e $e^x$ è una distribuzione che non è temperata.
:::

## Esempi

Una funzione misurabile $g$ tale che $g \varphi$ sia integrabile per ogni $\varphi \in \mathcal{S}(\mathbb{R}^n)$ dà il funzionale
$$ T_g(\varphi) = \int_{\mathbb{R}^n} g(x) \, \varphi(x) \, dx . $$ {#eq:tdis-function}

::: proposition prop:tdis-examples (Funzioni, misure e valore principale)
Le seguenti sono distribuzioni temperate.

1. $T_g$, per $g$ misurabile tale che $(1 + |x|^2)^{-m} g$ sia integrabile per un $m$. Questo include ogni $g \in L^p(\mathbb{R}^n)$, $1 \le p \le \infty$. Se $T_{g_1} = T_{g_2}$, allora $g_1 = g_2$ quasi ovunque.
2. $\mu(\varphi) = \int \varphi \, d\mu$, per una misura di Borel $\mu \ge 0$ tale che $\int (1 + |x|^2)^{-m} \, d\mu < \infty$ per un $m$. Questo include ogni misura finita, e la delta $\delta_a(\varphi) = \varphi(a)$ in un punto $a$.
3. Su $\mathbb{R}$, il valore principale $\operatorname{pv} \frac1x$, che associa a $\varphi$ il limite $\lim_{\varepsilon \to 0} \int_{|x| \ge \varepsilon} \frac{\varphi(x)}{x} \, dx = \int_0^\infty \frac{\varphi(x) - \varphi(-x)}{x} \, dx$.
:::

::: proof
Parti 1 e 2. Per l'@eq:tdis-weight con $\beta = 0$, $\int |g \varphi| \le C_m \, q_{2m}(\varphi) \int (1 + |x|^2)^{-m} |g| \, dx$. La maggiorazione per $\mu$ è analoga, con $d\mu$ al posto di $|g| \, dx$. Se $g \in L^p$, prendi $2m > n$. Allora $(1 + |x|^2)^{-m}$ è limitata e integrabile, come vedi in coordinate polari (@thm:cvar-polar), quindi appartiene a $L^{p'}$, e si può applicare la disuguaglianza di Hölder (@thm:lsp-holder).

Sia $T_{g_1} = T_{g_2}$ e $g = g_1 - g_2$. Allora $g$ è integrabile su ogni palla, e $\int g \varphi = 0$ per ogni $\varphi \in C_c^\infty(\mathbb{R}^n)$. Per $\chi$ come nel @lem:tdis-dense, la funzione integrabile $f = \chi(\cdot/R) \, g$ soddisfa $\int f(y) \, \rho_\varepsilon(x - y) \, dy = 0$ per ogni $x$ e per ogni mollificatore $\rho_\varepsilon$ (@def:lsp-mollifier). Queste convoluzioni tendono a $f$ in $L^1$ per la @prop:lsp-mollify. Quindi $f = 0$ quasi ovunque, e $g = 0$ quasi ovunque sulla palla di raggio $R$, per ogni $R$.

Parte 3. I due integrali su $x \ge \varepsilon$ e $x \le -\varepsilon$ hanno per somma $\int_\varepsilon^\infty \frac{\varphi(x) - \varphi(-x)}{x} \, dx$. Per il teorema di Lagrange, applicato alla parte reale e a quella immaginaria, la funzione integranda ha valore assoluto al più $4 \sup |\varphi'|$. Per $x \ge 1$ è al più $\frac{2}{x^2} \sup |y \varphi(y)|$. Quindi il limite esiste, e il suo valore assoluto è al più $4 \sup |\varphi'| + 2 \sup |y \varphi(y)| \le 4 q_1(\varphi)$.
:::

::: lean prop:tdis-examples
:::

Per la parte 1 puoi scrivere $g$ al posto di $T_g$, e d'ora in poi lo faremo. La funzione $\frac1x$ non è integrabile intorno a $0$, quindi al suo posto mettiamo il valore principale.

::: definition def:tdis-temperate-growth (Crescita temperata)
Una **funzione a crescita temperata** su $\mathbb{R}^n$ è una funzione $g : \mathbb{R}^n \to \mathbb{C}$ con derivate di ogni ordine tale che per ogni multi-indice $\beta$ esistono $C$ e $m$ con
$$ |\partial^\beta g(x)| \le C \, (1 + |x|^2)^m \qquad \text{per ogni }  x . $$ {#eq:tdis-temperate}
:::

::: lean def:tdis-temperate-growth
:::

I numeri $C$ e $m$ possono dipendere da $\beta$. I polinomi hanno crescita temperata, così come $e^{2\pi i a \cdot x}$ e $(1 + |x|^2)^{s/2}$ per $s$ reale. Lo è anche $e^{i\pi |x|^2}$, benché le sue derivate di ordine $k$ crescano come $|x|^k$. La funzione $\sin(e^x)$ su $\mathbb{R}$ è liscia e limitata, ma la sua derivata $e^x \cos(e^x)$ non è maggiorata da un polinomio. Quindi non ha crescita temperata. Ogni funzione a crescita temperata è una distribuzione temperata, per la parte 1 della @prop:tdis-examples.

## Una distribuzione che non è temperata

La funzione $e^x$ è integrabile su intervalli limitati, quindi $u(\varphi) = \int e^x \varphi(x) \, dx$ è una distribuzione su $\mathbb{R}$. Dimostriamo che nessuna distribuzione temperata coincide con $u$ su $C_c^\infty(\mathbb{R})$. Un'estensione temperata di $u$ potrebbe non essere data dall'integrale. Servono quindi funzioni test in $C_c^\infty(\mathbb{R})$ che violino ogni maggiorazione del tipo dell'@eq:tdis-bound.

Sia $\psi \in C_c^\infty(\mathbb{R})$ con $\psi \ge 0$, $\psi \ne 0$ e supporto in $[0, 1]$, e sia $\varphi_k(x) = e^{-k/2} \psi(x - k)$ per $k = 1, 2, \dots$. Sul supporto vale $|x| \le k + 1$, quindi $q_N(\varphi_k) \le C_N e^{-k/2} (k + 1)^N \to 0$ per ogni $N$. Quindi $\varphi_k \to 0$ in $\mathcal{S}(\mathbb{R})$. Tuttavia
$$ u(\varphi_k) = e^{-k/2} \int e^x \psi(x - k) \, dx = e^{k/2} \int_0^1 e^x \psi(x) \, dx \to \infty . $$ {#eq:tdis-not-tempered}
Una $T$ temperata con $T = u$ su $C_c^\infty(\mathbb{R})$ avrebbe $T(\varphi_k) \to 0$. La @fig:tdis-not-tempered mostra il caso $\psi(x) = e^{4 - 1/(x(1 - x))}$ su $(0, 1)$, con $\int_0^1 e^x \psi = 0.6389$. I valori $u(\varphi_k)$ per $k = 2, 4, 6, 8$ sono $1.7367$, $4.7207$, $12.8323$ e $34.8818$.

::: figure fig:tdis-not-tempered {fig=n8-tdis-not-tempered width=0.95}
A sinistra: le funzioni test $\varphi_k(x) = e^{-k/2} \psi(x - k)$ per $k = 0, \dots, 4$, con altezze $e^{-k/2}$. A destra: i prodotti $e^x \varphi_k(x)$, le cui aree $u(\varphi_k)$ crescono come $e^{k/2}$.
:::

I valori grandi non bastano per escludere che una funzione sia temperata: le oscillazioni li possono compensare. L'@exr:tdis-not-tempered mostra che $e^x \cos(e^x)$ è temperata, benché sia grande quanto $e^x$ in molti punti.

::: check chk:tdis-definition
1. Trova $C$ e $N$ nell'@eq:tdis-bound per $T(\varphi) = \varphi'(2)$ su $\mathbb{R}$.
2. La funzione $\log |x|$ è una distribuzione temperata su $\mathbb{R}$?
3. La funzione $e^{-x}$, $x \in \mathbb{R}$, è a crescita temperata? E $e^{ix^3}$?
:::
