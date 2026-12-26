---
title: La trasformazione del grafico
source: content/N10-dynamical-systems/03-stable-manifolds/02-stm-graph-transform.md
source_hash: "7c824c80"
translator: agent
reviewed_by: ""
---

Hadamard trovò la varietà instabile spingendo in avanti una superficie [@hadamard1901]. Parti da una qualsiasi superficie che assomiglia a $E^u$, cioè da un grafico su $E^u$ con pendenza piccola, e applica $f$ tante volte. Le immagini si allungano lungo le direzioni instabili e si appiattiscono lungo quelle stabili, e convergono alla varietà instabile (@fig:stm-graph-transform). Questa sezione trasforma quella figura in una contrazione.

## Le ipotesi

Come nella @sec:hgr-theorem lavoriamo prima su tutto $\mathbb{R}^n$. Sia $A$ un'applicazione lineare iperbolica con la decomposizione $\mathbb{R}^n = E^s \oplus E^u$, siano $A_s$ e $A_u$ le sue restrizioni a $E^s$ ed $E^u$, e fissa una norma adattata con la costante $\lambda < 1$ del @thm:hgr-adapted-norm, così che
$$ \lVert A_s v \rVert \le \lambda \lVert v \rVert , \qquad \lVert A_u v \rVert \ge \lambda^{-1} \lVert v \rVert , \qquad \lVert x \rVert = \max\big( \lVert x_s \rVert, \lVert x_u \rVert \big) . $$
Sia $F \colon \mathbb{R}^n \to \mathbb{R}^n$ limitata con $F(0) = 0$ e costante di Lipschitz $\delta$, e sia $f = A + F$. Supponi
$$ \delta < \tfrac12 (1 - \lambda) \qquad \text{e} \qquad \delta \lVert A^{-1} \rVert < 1 . $$ {#eq:stm-small}
Per il @lem:hgr-perturbation-homeomorphism la seconda condizione rende $f$ un omeomorfismo di $\mathbb{R}^n$. Per la @prop:hgr-cutoff, un'applicazione di classe $C^1$ vicino a un punto fisso iperbolico in $0$ coincide vicino a $0$ con una $f$ di questo tipo, per ogni $\delta > 0$ che vuoi. Scrivi $f_s$ e $f_u$ per le parti di $f$ in $E^s$ ed $E^u$.

## Coni

::: definition def:stm-cone (Coni)
Per $\gamma > 0$ il *cono instabile* e il *cono stabile* di ampiezza $\gamma$ sono
$$ C^u_\gamma = \{ v : \lVert v_s \rVert \le \gamma \lVert v_u \rVert \} , \qquad C^s_\gamma = \{ v : \lVert v_u \rVert \le \gamma \lVert v_s \rVert \} , $$
e $C^u = C^u_1$, $C^s = C^s_1$. Un cono $C$ è un **cono invariante** di $f$ se $x - y \in C$ implica $f(x) - f(y) \in C$.
:::

Il cono $C^u$ è l'insieme dei vettori la cui componente nella direzione instabile è almeno lunga quanto quella nella direzione stabile. Non è un insieme convesso, ma contiene $E^u$ ed è simmetrico rispetto a $v \mapsto -v$. Il suo complementare è l'insieme dei vettori con $\lVert v_u \rVert < \lVert v_s \rVert$, che sta in $C^s$. L'applicazione lineare $A$ accorcia la parte stabile di un vettore e allunga quella instabile, quindi manda $C^u$ nel cono più stretto $C^u_{\lambda^2}$. La proposizione seguente dice che una piccola perturbazione conserva gran parte di questa proprietà.

::: proposition prop:stm-cone-invariant (Coni invarianti)
Supponi che valga l'@eq:stm-small e sia $\mu = \lambda^{-1} - \delta$, così che $\mu > 1$ e $\lambda + \delta < 1$. Siano $x, y \in \mathbb{R}^n$, $v = x - y$ e $w = f(x) - f(y)$.

1. Se $v \in C^u$, allora $w \in C^u$ e $\lVert w_u \rVert \ge \mu \lVert v_u \rVert$.
2. Se $w \in C^s$, allora $v \in C^s$ e $\lVert w_s \rVert \le (\lambda + \delta) \lVert v_s \rVert$.
:::

::: proof
Sia $v \in C^u$, così che $\lVert v \rVert = \lVert v_u \rVert$. Poiché $w = Av + F(x) - F(y)$ e $\lVert F(x) - F(y) \rVert \le \delta \lVert v \rVert$,
$$ \lVert w_s \rVert \le \lambda \lVert v_s \rVert + \delta \lVert v_u \rVert \le (\lambda + \delta) \lVert v_u \rVert , \qquad \lVert w_u \rVert \ge \lambda^{-1} \lVert v_u \rVert - \delta \lVert v_u \rVert = \mu \lVert v_u \rVert . $$ {#eq:stm-cone-bounds}
Ora $2\delta < 1 - \lambda \le (1 - \lambda)(1 + \lambda)/\lambda = \lambda^{-1} - \lambda$, quindi $\lambda + \delta < \mu$. Quindi $\lVert w_s \rVert < \lVert w_u \rVert$ a meno che $v_u = 0$, e in tal caso $v = 0$ e $w = 0$. In ogni caso $w \in C^u$. Inoltre $\mu > 1$, poiché $\delta < \frac12(1 - \lambda) < \lambda^{-1} - 1$, e $\lambda + \delta < 1$.

Per la parte 2, supponi $v \notin C^s$, cioè $\lVert v_u \rVert > \lVert v_s \rVert$. Allora $v \in C^u$ e $v_u \ne 0$, quindi l'@eq:stm-cone-bounds dà $\lVert w_s \rVert \le (\lambda + \delta) \lVert v_u \rVert < \mu \lVert v_u \rVert \le \lVert w_u \rVert$, e $w \notin C^s$. Quindi da $w \in C^s$ segue $v \in C^s$. Allora $\lVert v \rVert = \lVert v_s \rVert$ e $\lVert w_s \rVert \le \lambda \lVert v_s \rVert + \delta \lVert v_s \rVert$.
:::

La parte 1 dice che $C^u$ è un cono invariante e che le differenze contenute nel cono crescono almeno del fattore $\mu$. La parte 2 dice che le differenze le cui immagini stanno in $C^s$ si riducono almeno del fattore $\lambda + \delta$, quindi all'indietro crescono (@fig:stm-cones).

::: figure fig:stm-cones {fig=n10-stm-cones panels=2 width=1.0}
Coni per $A = \operatorname{diag}(\frac12, 2)$, con $E^s$ orizzontale ed $E^u$ verticale, e la norma del massimo. (a) Il cono instabile $C^u$ (chiaro) e le sue immagini secondo dodici matrici $A + E$ con $\lVert E \rVert \le 0.2$ (scure, con il bordo sottile), che stanno tutte nel cono $C^u_{0.39}$ (tratteggiato). (b) Il cono stabile $C^s$ e le sue immagini secondo le inverse delle stesse matrici, che stanno tutte in $C^s_{0.45}$ (tratteggiato).
:::

## La trasformazione del grafico

Sia $\Sigma$ l'insieme delle applicazioni limitate $\sigma \colon E^u \to E^s$ con $\sigma(0) = 0$ e $\lVert \sigma(a) - \sigma(b) \rVert \le \lVert a - b \rVert$ per ogni $a, b$, con la distanza $d(\sigma, \tau) = \sup_a \lVert \sigma(a) - \tau(a) \rVert$. Un limite uniforme di applicazioni in $\Sigma$ appartiene a $\Sigma$, quindi $\Sigma$ è un sottoinsieme chiuso dello spazio di Banach delle applicazioni limitate e continue (@thm:nsp-ck-banach) ed è completo. Il grafico di $\sigma$ è l'insieme $\{ a + \sigma(a) : a \in E^u \}$. La differenza di due suoi punti è $(a - b) + (\sigma(a) - \sigma(b))$, che sta in $C^u$.

::: lemma lem:stm-graph-image (L'immagine di un grafico)
Supponi che valga l'@eq:stm-small e sia $\sigma \in \Sigma$. L'applicazione $g(a) = f_u(a + \sigma(a))$ è una biiezione di $E^u$ con $\lVert g(a) - g(b) \rVert \ge \mu \lVert a - b \rVert$, e $f$ manda il grafico di $\sigma$ sul grafico di
$$ \Gamma \sigma = f_s \circ (I + \sigma) \circ g^{-1} , $$ {#eq:stm-graph-transform}
che sta di nuovo in $\Sigma$.
:::

::: proof
I punti $a + \sigma(a)$ e $b + \sigma(b)$ differiscono per un vettore di $C^u$ con parte instabile $a - b$, quindi la parte 1 della @prop:stm-cone-invariant dà $\lVert g(a) - g(b) \rVert \ge \mu \lVert a - b \rVert$, e $g$ è iniettiva. Per risolvere $g(a) = c$ con $c \in E^u$ dato, scrivi l'equazione come $a = A_u^{-1} \big( c - F_u(a + \sigma(a)) \big)$. Il secondo membro è una contrazione in $a$ con costante $\lambda \delta < 1$, quindi l'equazione ha una soluzione per il @thm:cmap-banach, e $g$ è suriettiva. Un punto di $f(\text{graph } \sigma)$ è $f(a + \sigma(a)) = g(a) + f_s(a + \sigma(a))$, cioè $c + \Gamma\sigma(c)$ con $c = g(a)$, e $f(\text{graph } \sigma)$ è il grafico di $\Gamma\sigma$.

Due punti di questo grafico differiscono per un vettore di $C^u$, per la parte 1 della @prop:stm-cone-invariant, quindi $\Gamma\sigma$ ha costante di Lipschitz $1$. Poiché $f(0) = 0$ vale $g(0) = 0$ e $\Gamma\sigma(0) = f_s(0) = 0$. Infine $\lVert \Gamma\sigma(c) \rVert \le \lambda \sup \lVert \sigma \rVert + \sup \lVert F \rVert$, quindi $\Gamma\sigma$ è limitata.
:::

::: definition def:stm-graph-transform (Trasformazione del grafico)
L'applicazione $\Gamma \colon \Sigma \to \Sigma$ dell'@eq:stm-graph-transform, che manda $\sigma$ nell'applicazione il cui grafico è l'immagine secondo $f$ del grafico di $\sigma$, è la **trasformazione del grafico** di $f$.
:::

## La varietà instabile

::: theorem thm:stm-unstable-manifold (Teorema della varietà instabile)
Sia $p$ un punto fisso iperbolico del diffeomorfismo $f$ di classe $C^1$, sia $A = Df(p)$ e prendi la norma adattata ad $A$. Esistono un $r > 0$, un $\mu > 1$ e un'applicazione $\sigma \colon \{ a \in E^u : \lVert a \rVert \le r \} \to E^s$ con $\sigma(0) = 0$ e costante di Lipschitz $1$ tali che, per la palla $B_r = \{ x : \lVert x - p \rVert \le r \}$,
$$ W^u_{B_r}(p) = \{ p + a + \sigma(a) : \lVert a \rVert \le r \} , $$ {#eq:stm-local-graph}
e $\lVert f^{-k}(x) - p \rVert \le \mu^{-k} \lVert x - p \rVert$ per ogni $x \in W^u_{B_r}(p)$ e $k \ge 0$. L'insieme stabile locale $W^s_{B_r}(p)$ è nello stesso modo il grafico di un'applicazione dalla palla di raggio $r$ in $E^s$ a $E^u$, per la quale $\lVert f^k(x) - p \rVert \le \mu^{-k} \lVert x - p \rVert$.
:::

Prima dimostriamo una versione globale per $f = A + F$.

::: proposition prop:stm-global-graph (Il grafico globale)
Supponi che valga l'@eq:stm-small. La trasformazione del grafico è una contrazione di $\Sigma$ con costante $\lambda + 2\delta < 1$. Il suo punto fisso $\sigma^*$ ha un grafico $W$ con $f(W) = W$, e $W$ è l'insieme dei punti $x$ la cui orbita all'indietro $(f^{-k}(x))_{k \ge 0}$ è limitata. Per $x \in W$, $\lVert f^{-k}(x) \rVert \le \mu^{-k} \lVert x \rVert$.
:::

::: proof
Siano $\sigma, \tau \in \Sigma$ con $d(\sigma, \tau) = d$, e sia $c \in E^u$. Sia $a = g^{-1}(c)$ per l'applicazione $g$ di $\sigma$, così che $x = a + \sigma(a)$ ha $f(x) = c + \Gamma\sigma(c)$. Sia $z = a + \tau(a)$, il punto del grafico di $\tau$ sopra lo stesso $a$, e scrivi $f(z) = c' + \Gamma\tau(c')$. La differenza $x - z = \sigma(a) - \tau(a)$ sta in $E^s$ e ha norma al più $d$, quindi
$$ \lVert c - c' \rVert = \lVert F_u(x) - F_u(z) \rVert \le \delta d , \qquad \lVert \Gamma\sigma(c) - \Gamma\tau(c') \rVert = \lVert f_s(x) - f_s(z) \rVert \le (\lambda + \delta) d . $$
Poiché $\Gamma\tau$ ha costante di Lipschitz $1$,
$$ \lVert \Gamma\sigma(c) - \Gamma\tau(c) \rVert \le \lVert \Gamma\sigma(c) - \Gamma\tau(c') \rVert + \lVert \Gamma\tau(c') - \Gamma\tau(c) \rVert \le (\lambda + 2\delta) \, d . $$
Per l'@eq:stm-small, $\lambda + 2\delta < 1$, e il @thm:cmap-banach dà il punto fisso $\sigma^*$. Il suo grafico $W$ soddisfa $f(W) = W$ per il @lem:stm-graph-image, e $0 \in W$ poiché $\sigma^*(0) = 0$.

Sia $x \in W$. Poiché $f$ è iniettiva e $f(W) = W$, l'orbita all'indietro $x_k = f^{-k}(x)$ resta in $W$. I punti $x_{k+1}$ e $0$ di $W$ differiscono per un vettore di $C^u$, quindi la parte 1 della @prop:stm-cone-invariant dà $\lVert (x_k)_u \rVert \ge \mu \lVert (x_{k+1})_u \rVert$. Su $W$ la norma è la norma della parte instabile, poiché $\lVert \sigma^*(a) \rVert \le \lVert a \rVert$, quindi $\lVert x_k \rVert \le \mu^{-k} \lVert x \rVert$.

Sia $x \notin W$, sia $y = x_u + \sigma^*(x_u) \in W$, e siano $x_k = f^{-k}(x)$, $y_k = f^{-k}(y)$. La differenza $x - y$ è un vettore non nullo di $E^s$, quindi sta in $C^s$. Per la parte 2 della @prop:stm-cone-invariant e per induzione su $k$, ogni $x_k - y_k$ sta in $C^s$ e $\lVert (x_k - y_k)_s \rVert \ge (\lambda + \delta)^{-k} \lVert x - y \rVert$, che è illimitato. Poiché $y_k \to 0$, l'orbita all'indietro di $x$ è illimitata.
:::

::: proof (del @thm:stm-unstable-manifold)
Porta $p$ in $0$ e scrivi $f(x) = Ax + F(x)$. Scegli $\delta$ con l'@eq:stm-small. Per la @prop:hgr-cutoff esistono $\rho > 0$ e una $\tilde F$ limitata con costante di Lipschitz $\delta$ che coincide con $F$ sulla palla di raggio $\rho$. Sia $\tilde f = A + \tilde F$, siano $\sigma^*$ e $W$ quelli dati dalla @prop:stm-global-graph per $\tilde f$, e scegli $r > 0$ tale che $B_r$ stia in quella palla e nel dominio di $f$. Sia $\sigma$ la restrizione di $\sigma^*$ alla palla di raggio $r$ in $E^u$.

Se $x \in W \cap B_r$, allora $\lVert \tilde f^{-k}(x) \rVert \le \mu^{-k} \lVert x \rVert \le r$, quindi l'orbita all'indietro di $x$ sotto $\tilde f$ resta in $B_r$, dove $\tilde f = f$. È l'orbita all'indietro rispetto a $f$, e $x \in W^u_{B_r}(0)$. Viceversa, un'orbita all'indietro di $f$ che resta in $B_r$ è un'orbita all'indietro di $\tilde f$, poiché $\tilde f = f$ su $B_r$ e $\tilde f$ è iniettiva. È limitata, quindi $x \in W$. Quindi $W^u_{B_r}(0) = W \cap B_r$. Un punto $a + \sigma^*(a)$ di $W$ ha norma $\lVert a \rVert$, quindi $W \cap B_r$ è il grafico di $\sigma$, che è l'@eq:stm-local-graph.

Per l'insieme stabile, applica questo a $f^{-1}$. La sua derivata $A^{-1}$ è iperbolica con sottospazio instabile $E^s$ e sottospazio stabile $E^u$, e la stessa norma adattata va bene anche per lei, con lo stesso $\lambda$.
:::

La dimostrazione è costruttiva: parti da $\sigma_0 = 0$, il cui grafico è $E^u$, e applica $\Gamma$. Dopo $k$ passi il grafico è a distanza $(\lambda + 2\delta)^k \sup \lVert \sigma_1 \rVert$ da $W$. In pratica non si calcola $\Gamma\sigma$ su tutto $E^u$, ma si spinge in avanti un pezzo breve di $E^u$: è l'@alg:stm-unstable, più avanti.

::: figure fig:stm-graph-transform {fig=n10-stm-graph-transform width=0.62}
La trasformazione del grafico di $f^{-1}(x, y) = (2x, \, \frac12 y + \frac72 x^2)$, la cui varietà instabile in $0$ è la parabola $y = x^2$ della @prop:stm-parabola (in colore). Il grafico $y = -x/2$ e le sue immagini secondo la trasformazione del grafico, dal chiaro allo scuro, sono $y = \sigma_k(x)$ con $\sigma_{k+1}(x) = \frac12 \sigma_k(x/2) + \frac78 x^2$. Le frecce collegano un punto del primo grafico alle sue immagini.
:::

::: check chk:stm-graph-transform
1. Per $A = \operatorname{diag}(\frac12, 2)$ e $F = 0$, trova la trasformazione del grafico di $\sigma(a) = ma$ con $|m| \le 1$, e le sue iterate.
2. Nella @prop:stm-cone-invariant, perché vale $\lVert v \rVert = \lVert v_u \rVert$ per $v \in C^u$?
3. Per l'applicazione della @fig:stm-graph-transform, trova $\sigma_1$ e $\sigma_2$ con $\sigma_0(x) = -x/2$, e dimostra che $\sigma_k(x) \to x^2$.
:::
