---
title: Derivate di funzioni con punti angolosi
source: content/N7-functional-analysis/12-schwartz-distributions/01-lcvx-examples.md
source_hash: "7cad13ed"
translator: agent
reviewed_by: ""
---

Sia $f(x) = \frac12 |x|$ su $\mathbb{R}$. Per $x \ne 0$, $f'(x) = \frac12 \operatorname{sign} x$ e $f''(x) = 0$. Quindi la derivata seconda punto per punto dimentica il punto angoloso.

Sia $\varphi$ una funzione di classe $C^2$ nulla fuori da un intervallo limitato. Per una funzione $g$ di classe $C^2$, due integrazioni per parti danno $\int g'' \varphi \, dx = \int g \, \varphi'' \, dx$. Il secondo membro ha senso anche per $g = f$. Su $(0, \infty)$,
$$ \int_0^\infty \frac{x}{2} \, \varphi''(x) \, dx = \Big[ \frac{x}{2} \, \varphi'(x) \Big]_0^\infty - \int_0^\infty \frac12 \, \varphi'(x) \, dx = \frac12 \, \varphi(0) , $$
e anche l'integrale su $(-\infty, 0)$ dà $\frac12 \varphi(0)$. Quindi
$$ \int_{\mathbb{R}} f(x) \, \varphi''(x) \, dx = \varphi(0) . $$ {#eq:lcvx-corner}
Quindi $f''$ agisce su $\varphi$ come la valutazione in $0$, come facevano i picchi della @fig:lcvx-opening. La Sezione 12.5 mostra che nessuna funzione localmente integrabile $g$ soddisfa $\int g \varphi \, dx = \varphi(0)$ per tutte queste $\varphi$. Quindi $f''$ è un nuovo oggetto, un'applicazione lineare sulle funzioni lisce a supporto compatto.

Un'applicazione $u$ di questo tipo dovrebbe essere continua. La sua derivata sarà $\varphi \mapsto - u(\varphi')$, quindi la convergenza delle funzioni test deve controllare tutte le loro derivate. Una norma sola non basta, come mostrano i due spazi seguenti.

## Due spazi senza una buona norma

Il primo spazio è $C(\mathbb{R})$ con la convergenza di G1, la convergenza uniforme sugli insiemi compatti (@def:fsp-compact-convergence). Per $k = 1, 2, \ldots$ sia
$$ p_k(g) = \sup_{|x| \le k} |g(x)| . $$
Allora $g_j \to g$ uniformemente sugli insiemi compatti esattamente quando $p_k(g_j - g) \to 0$ per ogni $k$. Nessuna $p_k$ è una norma, poiché una funzione continua può annullarsi su $[-k, k]$ e non altrove.

Il secondo spazio è $C^\infty[0, 1]$, le funzioni lisce su $[0, 1]$, con la convergenza di tutte le derivate: $g_j \to g$ quando $g_j^{(i)} \to g^{(i)}$ uniformemente su $[0, 1]$ per ogni $i$. Per $k = 0, 1, 2, \ldots$ sia
$$ q_k(g) = \max_{0 \le i \le k} \sup_{0 \le x \le 1} |g^{(i)}(x)| . $$
Ogni $q_k$ è una norma, ma $q_0$ non dà questa convergenza. Le funzioni $g_j(x) = \sin(j x)/j$ soddisfano $q_0(g_j) \le 1/j \to 0$, mentre $g_j'(x) = \cos(j x)$, quindi $q_1(g_j) = 1$ per ogni $j$.

Nei due spazi la convergenza è data da una successione di funzioni $p_k$ o $q_k$, ognuna simile a una norma. La Sezione 12.2 costruisce una topologia da una famiglia di questo tipo, e la Sezione 12.3 ne trova una metrica. L'@exr:lcvx-smooth-no-norm mostra che nessuna norma induce la topologia di $C^\infty[0, 1]$.

## Il programma

La Sezione 12.2 definisce gli spazi localmente convessi e il loro teorema di Hahn-Banach. La Sezione 12.3 tratta gli spazi di Fréchet, dove valgono i teoremi del Capitolo 5. Le Sezioni da 12.4 a 12.6 costruiscono le funzioni test e le distribuzioni, e insegnano a derivarle. La Sezione 12.7 trova le soluzioni fondamentali, e la Sezione 12.8 ritorna a N5.

::: check chk:lcvx-examples
1. Sia $g(x) = |x - 1|$. Esprimi $\int g \, \varphi'' \, dx$ in termini di $\varphi$, per $\varphi$ come nell'@eq:lcvx-corner.
2. La funzione $g \mapsto \sup_{|x| \le 1} |g'(x)|$ è una norma su $C^1(\mathbb{R})$?
3. Calcola $q_0(g)$, $q_1(g)$ e $q_2(g)$ per $g(x) = x^2$ su $[0, 1]$.
:::
