---
title: Convergenza uniforme e convergenza compatta
source: content/G1-topology/12-function-spaces/02-fsp-uniform.md
source_hash: "b2efd54b"
translator: agent
reviewed_by: ""
---

Sia $(Y, d)$ uno spazio metrico. La distanza tra due applicazioni si misura con la massima distanza tra i loro valori (@def:nsp-uniform-convergence). La massima distanza può essere infinita, quindi taglia $d$ a $1$. Su $Y^X$ poni
$$ \rho(f, g) = \sup_{x \in X} \min \bigl( d(f(x), g(x)), 1 \bigr) . $$
Questa è una metrica, la *metrica uniforme*, e una successione converge in questa metrica esattamente quando [[uniform-convergence-metric|converge uniformemente]]. La sua topologia è la *topologia della convergenza uniforme*. Una palla di centro $f$ è una striscia attorno al grafico di $f$ (@fig:fsp-uniform). Se $X$ è uno spazio, il limite uniforme di applicazioni continue è continuo (@thm:nsp-uniform-limit), quindi $C(X, Y)$ è chiuso in $Y^X$ rispetto a questa metrica.

::: figure fig:fsp-uniform {fig=g1-fsp-uniform width=0.7}
Una palla di raggio $\varepsilon$ e centro $f$ nella metrica uniforme: le applicazioni il cui grafico resta nella striscia di altezza $2 \varepsilon$ attorno al grafico di $f$, sull'intera retta. L'applicazione $g$ resta nella striscia su $[-3, 3]$ ma più in là ne esce, quindi non appartiene alla palla.
:::

La metrica uniforme chiede troppo alle applicazioni su $\mathbb{R}$. Le applicazioni $f_n(x) = x/n$ convergono a $0$ in ogni punto, e uniformemente su ogni intervallo limitato, ma $\rho(f_n, 0) = 1$ per ogni $n$. Una terza topologia sta tra le due.

::: definition def:fsp-compact-convergence (topologia della convergenza compatta)
Sia $X$ uno spazio topologico e $(Y, d)$ uno spazio metrico. Per $f \in Y^X$, un compatto $K \subseteq X$ e $\varepsilon > 0$, poni
$$ B_K(f, \varepsilon) = \Bigl\{ g \in Y^X : \sup_{x \in K} d(f(x), g(x)) < \varepsilon \Bigr\} . $$
La **topologia della convergenza compatta** su $Y^X$ ha come base gli insiemi $B_K(f, \varepsilon)$.
:::

::: lean def:fsp-compact-convergence
:::

Questi insiemi formano una base. Se $g \in B_K(f, \varepsilon)$, sia $\delta = \varepsilon - \sup_K d(f, g) > 0$. Allora $B_K(g, \delta) \subseteq B_K(f, \varepsilon)$ per la disuguaglianza triangolare. Quindi per $g$ in $B_{K_1}(f_1, \varepsilon_1) \cap B_{K_2}(f_2, \varepsilon_2)$, con i numeri $\delta_1$ e $\delta_2$ trovati in questo modo, l'insieme $B_{K_1 \cup K_2}(g, \min(\delta_1, \delta_2))$ è contenuto nell'intersezione. Una rete $(f_i)$ converge a $f$ in questa topologia esattamente quando converge uniformemente su ogni compatto. Quindi $f_n(x) = x/n$ converge a $0$ (@fig:fsp-compact).

::: figure fig:fsp-compact {fig=g1-fsp-compact width=0.7}
Un intorno della base $B_K(f, \varepsilon)$ per la topologia della convergenza compatta, con $K = [-2, 2]$. Conta solo la parte della striscia sopra $K$. L'applicazione $g$ esce dalla striscia fuori da $K$, e appartiene lo stesso all'intorno.
:::

::: proposition prop:fsp-comparison (Confronto tra le topologie)
Sia $X$ uno spazio topologico e $(Y, d)$ uno spazio metrico. Su $Y^X$,
$$ \text{puntuale} \subseteq \text{convergenza compatta} \subseteq \text{uniforme} . $$
Se $X$ è compatto, le ultime due topologie coincidono. Se ogni insieme compatto di $X$ è finito, come per un $X$ discreto, le prime due coincidono.
:::

::: proof
Sia $f \in \{ g : g(x) \in U \}$ e scegli $\varepsilon$ tale che $B(f(x), \varepsilon) \subseteq U$. Allora $B_{\{ x \}}(f, \varepsilon)$ è contenuto in questo insieme della sottobase, quindi la topologia puntuale è più grossolana. Sia $g \in B_K(f, \varepsilon)$ e $\delta$ come prima. Se $\rho(g, h) < \min(\delta, 1)$, allora $d(g(x), h(x)) < \delta$ per ogni $x$, quindi $h \in B_K(g, \delta) \subseteq B_K(f, \varepsilon)$. Quindi la topologia della convergenza compatta è più grossolana di quella uniforme. Se $X$ è compatto e $\varepsilon \le 1$, la palla uniforme di raggio $\varepsilon$ e centro $f$ è $B_X(f, \varepsilon)$. Se $K = \{ x_1, \dots, x_k \}$ è finito, allora $B_K(f, \varepsilon)$ è l'insieme della base della topologia puntuale determinato dalle palle $B(f(x_i), \varepsilon)$.
:::

Ogni applicazione continua è continua su ogni compatto, e un limite uniforme di applicazioni continue su $K$ è continuo su $K$. Quindi il limite di una rete di applicazioni continue nella topologia della convergenza compatta è continuo su ogni compatto. Se $X$ è localmente compatto, ogni punto ha un intorno compatto, e un limite così è continuo su $X$. Quindi per un $X$ localmente compatto l'insieme $C(X, Y)$ è chiuso in $Y^X$ rispetto a questa topologia.

::: check chk:fsp-uniform
1. Su $C(\mathbb{R}, \mathbb{R})$, le funzioni $f_n(x) = \sin(x/n)$ convergono a $0$ uniformemente? Nella topologia della convergenza compatta?
2. Su $C([0, 1], \mathbb{R})$, le funzioni $x^n$ convergono nella topologia della convergenza compatta?
3. Trova un compatto $K$ e un $\varepsilon$ tali che $B_K(0, \varepsilon)$ sia contenuto nell'intorno puntuale $\{ g : |g(1)| < 1, |g(2)| < 3 \}$ di $0$ in $\mathbb{R}^{\mathbb{R}}$.
:::
