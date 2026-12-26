---
title: Il teorema del punto fisso di Schauder
source: content/N7-functional-analysis/09-compact-fredholm/08-fred-fixed-point.md
source_hash: "8d51ed3a"
translator: agent
reviewed_by: ""
---

La compattezza aiuta anche con le equazioni non lineari. N3 ha enunciato il teorema di Brouwer: ogni applicazione continua della palla unitaria chiusa di $\mathbb{R}^n$ in sé ha un punto fisso (@thm:cmap-brouwer). Schauder dimostrò lo stesso risultato per gli insiemi convessi compatti degli spazi di Banach nel 1930 [@schauder1930]. La dimostrazione approssima l'applicazione con applicazioni su insiemi di dimensione finita. In questa sezione gli scalari sono reali. Uno spazio normato complesso è anche uno reale, quindi non si perde generalità.

::: lemma lem:fred-brouwer-convex (Teorema di Brouwer per gli insiemi convessi compatti) {lean="none: Mathlib has no fixed point theorem of Brouwer"}
Sia $E$ uno spazio normato reale di dimensione finita e sia $C \subseteq E$ non vuoto, compatto e convesso. Allora ogni applicazione continua $f \colon C \to C$ ha un punto fisso.
:::

::: proof
Una base di $E$ dà una biiezione lineare di $E$ su $\mathbb{R}^n$. Per il @cor:nsp-finite-dim è un omeomorfismo, quindi possiamo assumere $E = \mathbb{R}^n$ con la norma euclidea. Allora $C$ è contenuto in una palla chiusa $\bar B$, e il teorema di Brouwer vale per $\bar B$, poiché $\bar B$ è omeomorfa alla palla unitaria. Per $x \in \bar B$ sia $r(x)$ il punto di $C$ più vicino a $x$ (@thm:lsp-projection). Per $x, x' \in \bar B$, la parte 2 di quel teorema dà $\langle x - r(x), r(x') - r(x) \rangle \le 0$ e $\langle x' - r(x'), r(x) - r(x') \rangle \le 0$. Somma le due disuguaglianze:
$$ \lVert r(x) - r(x') \rVert^2 \le \langle x - x', r(x) - r(x') \rangle \le \lVert x - x' \rVert \, \lVert r(x) - r(x') \rVert . $$
Quindi $r$ è continua e $f \circ r$ manda $\bar B$ continuamente in $C \subseteq \bar B$. Ha un punto fisso $x$. Allora $x \in C$, dunque $r(x) = x$, e $f(x) = x$.
:::

La @fig:fred-schauder mostra un'applicazione di un insieme convesso in sé con il suo punto fisso, e l'approssimazione di dimensione finita usata nella dimostrazione seguente.

::: figure fig:fred-schauder {fig=n7-fred-schauder width=0.95}
A sinistra: un'applicazione continua $f$ di un disco chiuso in sé, disegnata con frecce dai punti $p$ a $f(p)$, e il suo punto fisso. A destra: l'approssimazione nella dimostrazione del @thm:fred-schauder-fixed-point. I punti $x_i$ formano una $\varepsilon$-rete dell'insieme, e $P_\varepsilon(x)$ è una media degli $x_i$ entro la distanza $\varepsilon$ da $x$, quindi appartiene al loro inviluppo convesso.
:::

::: theorem thm:fred-schauder-fixed-point (Teorema del punto fisso di Schauder) {lean="none: the proof needs the fixed point theorem of Brouwer, which Mathlib does not have"}
1. Sia $C$ un sottoinsieme convesso, non vuoto e compatto di uno spazio normato $X$. Ogni applicazione continua $f \colon C \to C$ ha un punto fisso.
2. Sia $D$ un sottoinsieme convesso, chiuso e limitato di uno spazio di Banach $X$, e sia $f \colon D \to D$ continua con $f(D)$ relativamente compatto. Allora $f$ ha un punto fisso.
:::

Questo è il **teorema del punto fisso di Schauder**.

::: proof
1. Sia $\varepsilon > 0$. Poiché $C$ è compatto, contiene punti $x_1, \dots, x_m \in C$ tali che ogni $x \in C$ soddisfa $\lVert x - x_i \rVert < \varepsilon$ per qualche $i$. Poni $\mu_i(x) = \max(0, \varepsilon - \lVert x - x_i \rVert)$. Ogni $\mu_i$ è continua e $\sum_i \mu_i(x) > 0$ per $x \in C$. Poni
$$ P_\varepsilon(x) = \frac{\sum_i \mu_i(x) \, x_i}{\sum_i \mu_i(x)} . $$
$P_\varepsilon$ è continua su $C$, con valori nell'inviluppo convesso $C_\varepsilon$ di $x_1, \dots, x_m$. $C_\varepsilon$ è contenuto in $C$, ed è compatto come immagine del simplesso standard di $\mathbb{R}^m$ tramite un'applicazione continua. Inoltre $\lVert P_\varepsilon(x) - x \rVert < \varepsilon$, poiché $P_\varepsilon(x)$ è una combinazione convessa di punti $x_i$ con $\lVert x_i - x \rVert < \varepsilon$. Per il @lem:fred-brouwer-convex nello spazio generato dagli $x_i$, l'applicazione $P_\varepsilon \circ f$ di $C_\varepsilon$ in sé ha un punto fisso $x_\varepsilon$. Allora $\lVert f(x_\varepsilon) - x_\varepsilon \rVert = \lVert f(x_\varepsilon) - P_\varepsilon(f(x_\varepsilon)) \rVert < \varepsilon$. Prendi $\varepsilon = 1/k$. Una sottosuccessione degli $x_{1/k}$ converge a un $x \in C$, e per continuità $f(x) = x$.
2. Sia $C_0$ la chiusura dell'inviluppo convesso di $f(D)$. Poiché $D$ è chiuso e convesso, $C_0 \subseteq D$, e $f(C_0) \subseteq f(D) \subseteq C_0$. L'insieme $f(D)$ è totalmente limitato. Sia $N$ una sua $\varepsilon$-rete finita. L'inviluppo convesso di $N$ è compatto, come nella parte 1, quindi ha una $\varepsilon$-rete finita. Ogni combinazione convessa $\sum_j t_j s_j$ di punti di $f(D)$ dista meno di $\varepsilon$ da $\sum_j t_j n_j$, dove $n_j \in N$ dista meno di $\varepsilon$ da $s_j$. Quindi quella rete è una $2 \varepsilon$-rete dell'inviluppo convesso di $f(D)$. Così $C_0$ è chiuso e totalmente limitato, e dunque compatto per il @cor:cpt-closed-totally-bounded. Applica la parte 1 a $f$ su $C_0$.
:::

## Due equazioni

N3 ha dimostrato il teorema di Peano con i poligoni di Eulero (@thm:asc-peano, e l'@exr:asc-peano-rn per i sistemi). Il teorema di Schauder dà una seconda dimostrazione, senza soluzioni approssimate.

::: corollary cor:fred-peano (Teorema di Peano per i sistemi) {lean="none: the proof needs the fixed point theorem of Schauder; Mathlib has only the theorem of Picard and Lindelöf, which needs a Lipschitz condition"}
Siano $t_0 \in \mathbb{R}$, $u_0 \in \mathbb{R}^n$ e $a, r, b > 0$. Sia $G$ continua su $R = [t_0, t_0 + a] \times \{ u : |u - u_0| \le r \}$, con $|G| \le b$ su $R$. Poni $h = \min(a, r/b)$. Allora il problema $u' = G(t, u)$, $u(t_0) = u_0$ ha una soluzione su $J = [t_0, t_0 + h]$.
:::

::: proof
Sia $D$ l'insieme delle funzioni continue $u \colon J \to \mathbb{R}^n$ tali che $|u(t) - u_0| \le r$ per ogni $t$. È un sottoinsieme chiuso, limitato e convesso dello spazio di Banach $C(J, \mathbb{R}^n)$ con la norma del sup. Per $u \in D$ poni
$$ (\Phi u)(t) = u_0 + \int_{t_0}^t G(s, u(s)) \, ds . $$
Allora $|(\Phi u)(t) - u_0| \le b h \le r$, dunque $\Phi(D) \subseteq D$. Inoltre $|(\Phi u)(t) - (\Phi u)(t')| \le b |t - t'|$. Quindi $\Phi(D)$ è limitato ed equicontinuo, e relativamente compatto per il @thm:asc-arzela-ascoli, applicato a ciascuna coordinata. $G$ è uniformemente continua sul compatto $R$. Quindi da $u_k \to u$ uniformemente segue $G(s, u_k(s)) \to G(s, u(s))$ uniformemente, e $\Phi u_k \to \Phi u$. Per il @thm:fred-schauder-fixed-point, $\Phi u = u$ per qualche $u \in D$, e questa $u$ risolve il problema.
:::

Il teorema dà solo l'esistenza. Il problema $u' = 2 \sqrt{|u|}$, $u(0) = 0$ ha le soluzioni $u = 0$ e $u = t^2$, quindi il principio delle contrazioni, che dà una e una sola soluzione, qui non si può applicare.

::: corollary cor:fred-nonlinear (Un'equazione integrale non lineare) {lean="none: an application of the fixed point theorem of Schauder, which Mathlib does not have"}
Sia $k$ continua su $[0, 1]^2$ e sia $g \in C[0, 1]$, a valori reali. Allora l'equazione
$$ u(x) = g(x) + \int_0^1 k(x, y) \sin u(y) \, dy $$
ha una soluzione $u \in C[0, 1]$.
:::

::: proof
Sia $\Phi u$ il secondo membro e sia $m = \max |k|$. Allora $\lVert \Phi u \rVert_\infty \le \lVert g \rVert_\infty + m$ per ogni $u \in C[0, 1]$. Quindi $\Phi$ manda la palla chiusa $D$ di raggio $\lVert g \rVert_\infty + m$ in sé. Sia $T$ l'operatore integrale di $k$ su $C[0, 1]$, compatto per il @thm:asc-integral-operator. Allora $\Phi u = g + T(\sin \circ u)$, e $\sin \circ u$ appartiene alla palla unitaria chiusa. Quindi $\Phi(D)$ è relativamente compatto. Poiché $|\sin s - \sin t| \le |s - t|$, l'applicazione $u \mapsto \sin \circ u$ è continua, e lo è anche $\Phi$. Applica il @thm:fred-schauder-fixed-point.
:::

Il nucleo può essere grande quanto si vuole. Il principio delle contrazioni di N3 si applica quando $m < 1$. Per $k = 3$ e $g = 0$, ogni soluzione è una costante $c$ con $c = 3 \sin c$. Quindi ci sono tre soluzioni: $c = 0$ e $c = \pm c^*$ con $c^* \approx 2.2789$. Così è mantenuta la promessa della Sezione 8.7 di N3: il teorema di Brouwer si estende agli insiemi convessi compatti e risolve equazioni differenziali il cui secondo membro è continuo e non lipschitziano.

::: check chk:fred-fixed-point
1. Sulla palla unitaria chiusa di $\ell^2$, sia $f(x) = (\sqrt{1 - \lVert x \rVert^2}, x_1, x_2, \ldots)$. Dimostra che $f$ è continua, che manda la palla in sé e che non ha punti fissi. Quale ipotesi del @thm:fred-schauder-fixed-point non è soddisfatta?
2. Trova una soluzione di $u' = 2 \sqrt{|u|}$, $u(0) = 0$ diversa da $0$ e $t^2$.
3. Trova tutte le soluzioni $u \in C[0, 1]$ di $u(x) = \int_0^1 \sin u(y) \, dy$.
:::
