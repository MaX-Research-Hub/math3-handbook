---
title: Il teorema di Ascoli
source: content/G1-topology/12-function-spaces/05-fsp-ascoli.md
source_hash: "c29d2e8d"
translator: agent
reviewed_by: ""
---

Conosci già gli insiemi compatti di $C(K)$ per uno spazio metrico compatto $K$: sono gli insiemi chiusi, limitati ed equicontinui (@thm:asc-arzela-ascoli). Qui $X$ è uno spazio senza metrica, e $C(X, \mathbb{R}^n)$ ha la topologia compatto-aperta. Usa la norma $|\cdot|$ di $\mathbb{R}^n$. La definizione di [[equicontinuous-family|equicontinuità]] in un punto richiede un intorno al posto di un $\delta$.

Una famiglia $\mathcal{F} \subseteq C(X, \mathbb{R}^n)$ è *equicontinua in* $x \in X$ quando per ogni $\varepsilon > 0$ esiste un intorno $N$ di $x$ tale che $|f(y) - f(x)| < \varepsilon$ per ogni $f \in \mathcal{F}$ e $y \in N$. È equicontinua quando è equicontinua in ogni punto. È [[pointwise-bounded|puntualmente limitata]] quando $\{ f(x) : f \in \mathcal{F} \}$ è limitato per ogni $x$. Per uno spazio metrico $X$ queste sono le definizioni che conosci (@def:asc-equicontinuous-at, @def:asc-pointwise-bounded). La dimostrazione si basa su un lemma.

::: lemma lem:fsp-equicontinuous-topologies (Due topologie coincidono)
Su una famiglia equicontinua $\mathcal{G} \subseteq C(X, \mathbb{R}^n)$, la topologia puntuale e la topologia compatto-aperta coincidono.
:::

::: proof
La topologia compatto-aperta è più fine. Viceversa, sia $f \in \mathcal{G}$, sia $K$ compatto e $\varepsilon > 0$. Per il @thm:fsp-compact-open-metric basta trovare un intorno puntuale di $f$ i cui elementi di $\mathcal{G}$ appartengano a $B_K(f, \varepsilon)$. Ogni $x \in K$ ha un intorno $N_x$ con $|g(y) - g(x)| < \varepsilon/4$ per ogni $g \in \mathcal{G}$ e $y \in N_x$. Un numero finito di questi intorni, $N_{x_1}, \dots, N_{x_m}$, ricopre $K$. Sia $g \in \mathcal{G}$ con $|g(x_i) - f(x_i)| < \varepsilon/4$ per ogni $i$. Per $y \in K$, prendi $i$ tale che $y \in N_{x_i}$. Allora
$$ |g(y) - f(y)| \le |g(y) - g(x_i)| + |g(x_i) - f(x_i)| + |f(x_i) - f(y)| < \tfrac34 \varepsilon . $$
Quindi $\sup_K |g - f| < \varepsilon$.
:::

::: theorem thm:fsp-ascoli (Teorema di Ascoli)
Sia $X$ uno spazio di Hausdorff localmente compatto e $\mathcal{F} \subseteq C(X, \mathbb{R}^n)$. La chiusura di $\mathcal{F}$ nella topologia compatto-aperta è compatta se e solo se $\mathcal{F}$ è equicontinua e puntualmente limitata.
:::

::: proof
Sia $\mathcal{F}$ equicontinua e puntualmente limitata. Sia $\mathcal{H}$ la chiusura di $\mathcal{F}$ in $(\mathbb{R}^n)^X$ con la topologia puntuale. Sia $x \in X$ e $\varepsilon > 0$, con $N$ come nella definizione per $\varepsilon/2$. La disuguaglianza $|h(y) - h(x)| \le \varepsilon/2$ è una condizione chiusa su $h$ nella topologia puntuale, quindi vale per ogni $h \in \mathcal{H}$ e $y \in N$. Quindi $\mathcal{H}$ è equicontinua e i suoi elementi sono continui. Per ogni $x$ sia $C_x$ la chiusura di $\{ f(x) : f \in \mathcal{F} \}$, un compatto di $\mathbb{R}^n$. Il prodotto $\prod_x C_x$ è compatto per il @thm:tych-tychonoff, ed è chiuso in $(\mathbb{R}^n)^X$. Contiene $\mathcal{F}$, quindi contiene $\mathcal{H}$, e $\mathcal{H}$ è compatto nella topologia puntuale. Per il @lem:fsp-equicontinuous-topologies, $\mathcal{H}$ è compatto in $C(X, \mathbb{R}^n)$. Gli insiemi compatti dello spazio di Hausdorff $C(X, \mathbb{R}^n)$ sono chiusi (@prop:fsp-hausdorff, @thm:tcpt-compact-closed). Quindi la chiusura di $\mathcal{F}$ è contenuta in $\mathcal{H}$ e, come sottoinsieme chiuso di un compatto, è compatta.

Viceversa, sia compatta la chiusura $\mathcal{K}$ di $\mathcal{F}$. L'applicazione $f \mapsto f(x)$ è continua, quindi $\{ f(x) : f \in \mathcal{K} \}$ è compatto, e $\mathcal{F}$ è puntualmente limitata. Sia $x \in X$ e $\varepsilon > 0$. Prendi un compatto $K$ e un aperto $U$ con $x \in U \subseteq K$. Gli insiemi $B_K(f, \varepsilon/3)$ con $f \in \mathcal{K}$ sono aperti per il @thm:fsp-compact-open-metric, e un numero finito di questi, quelli di certe $f_1, \dots, f_m$, ricopre $\mathcal{K}$. Ogni $f_i$ è continuo in $x$, quindi esiste un intorno $N \subseteq U$ di $x$ con $|f_i(y) - f_i(x)| < \varepsilon/3$ per ogni $i$ e $y \in N$. Per $f \in \mathcal{F}$ prendi $i$ tale che $\sup_K |f - f_i| < \varepsilon/3$. Per $y \in N$,
$$ |f(y) - f(x)| \le |f(y) - f_i(y)| + |f_i(y) - f_i(x)| + |f_i(x) - f(x)| < \varepsilon . $$
Quindi $\mathcal{F}$ è equicontinua in $x$.
:::

La prima metà della dimostrazione non richiede condizioni su $X$. La compattezza locale entra nella seconda metà, con il compatto $K$ attorno a $x$. Quando $X$ è uno spazio metrico compatto, la topologia compatto-aperta è la topologia della norma del sup (@prop:fsp-comparison), e una famiglia equicontinua e puntualmente limitata è limitata (@prop:asc-uniform-bound). Quindi il @thm:fsp-ascoli dà il @thm:asc-arzela-ascoli. Senza compatezza la condizione cambia. Le funzioni $f_n(x) = \sin(n x)$ su $\mathbb{R}$ sono limitate da $1$ ma non sono equicontinue in $0$, quindi la loro chiusura non è compatta. Ogni funzione $x \mapsto t x$ con $0 < t \le 1$ è illimitata su $\mathbb{R}$, eppure la famiglia di queste funzioni con $t \in [0, 1]$ ha chiusura compatta.

::: check chk:fsp-ascoli
1. La famiglia $\{ x \mapsto x + c : c \in [0, 1] \}$ di $C(\mathbb{R}, \mathbb{R})$ è equicontinua? La sua chiusura è compatta?
2. La famiglia delle funzioni costanti $x \mapsto c$, $c \in \mathbb{R}$, è puntualmente limitata?
3. Perché una successione convergente in $C(X, \mathbb{R}^n)$, insieme al suo limite, forma un insieme compatto? È equicontinua?
:::
