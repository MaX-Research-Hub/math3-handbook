---
title: Esercizi
source: content/N2-multivariable-calculus/06-higher-derivatives/exercises.md
source_hash: "4b35163c"
translator: agent
reviewed_by: ""
---

::: exercise exr:hder-hessian-practice {level=1}
Trova la matrice hessiana di ciascuna funzione nel punto indicato.

1. $f(x, y) = x^2 y + y^3$ in $(1, 1)$.
2. $f(x, y) = \sin(xy)$ in $(0, 0)$.
3. $f(x, y, z) = xy + yz + zx$ in un punto qualsiasi.
:::

::: exercise exr:hder-mixed-practice {level=1}
1. Sia $f(x, y) = x e^{xy}$. Calcola $f_{xy}$ e $f_{yx}$ e verifica che coincidono.
2. Sia $f(x, y) = x^3 y^4$. Calcola $f_{xxy}$, $f_{xyx}$ e $f_{yxx}$. Quale risultato del capitolo garantisce che coincidono?
:::

::: exercise exr:hder-taylor-practice {level=1}
Trova il polinomio di Taylor di ordine due di ciascuna funzione nel punto indicato.

1. $f(x, y) = \cos x \cos y$ in $(0, 0)$.
2. $f(x, y) = \ln(1 + x + 2y)$ in $(0, 0)$.
3. $f(x, y) = x / y$ in $(1, 1)$. Scrivi il risultato in termini di $h = x - 1$ e $k = y - 1$, e verificalo dal prodotto $(1 + h)(1 - k + k^2)$.
:::

::: exercise exr:hder-multi-index-practice {level=1}
1. Sia $\alpha = (2, 0, 1)$ e $\mathbf{h} = (1, 2, 3)$. Trova $|\alpha|$, $\alpha!$ e $\mathbf{h}^\alpha$, e calcola $\partial^\alpha f$ per $f(x, y, z) = x^3 y z^2$.
2. Quanti multi-indici di ordine 3 ci sono in tre variabili? Elencali.
3. Sviluppa $(h_1 + h_2 + h_3)^2$ con l'@eq:hder-multinomial.
:::

::: exercise exr:hder-laplacian-practice {level=1}
Calcola il laplaciano di ciascuna funzione e indica quali sono armoniche.

1. $x^2 + y^2 + z^2$ su $\mathbb{R}^3$.
2. $x^4 - 6x^2 y^2 + y^4$ su $\mathbb{R}^2$.
3. $e^{ax} \sin(by)$ su $\mathbb{R}^2$, per numeri reali $a$ e $b$.
:::

::: exercise exr:hder-second-counterexample {level=2}
Sia $f(x, y) = \dfrac{x^3 y}{x^2 + y^2}$ per $(x, y) \ne (0, 0)$ e $f(0, 0) = 0$.

1. Calcola $f_x$ e $f_y$ lontano dall'origine e nell'origine.
2. Dimostra che $|f_x(x, y)| \le 3|y|$ e $|f_y(x, y)| \le |x|$, e deduci che $f$ è di classe $C^1$ su $\mathbb{R}^2$.
3. Dimostra che $f_{xy}(0, 0) = 0$ e $f_{yx}(0, 0) = 1$.
:::

::: exercise exr:hder-harmonic-examples {level=2}
1. Sia $g$ due volte derivabile su $(0, \infty)$ e $u(\mathbf{x}) = g(\lVert \mathbf{x} \rVert)$ su $\mathbb{R}^n \setminus \{\mathbf{0}\}$. Dimostra che $\Delta u = g''(r) + \dfrac{n - 1}{r} \, g'(r)$ con $r = \lVert \mathbf{x} \rVert$.
2. Deduci che $\ln(x^2 + y^2)$ è armonica su $\mathbb{R}^2 \setminus \{\mathbf{0}\}$ e che $\lVert \mathbf{x} \rVert^{2 - n}$ è armonica su $\mathbb{R}^n \setminus \{\mathbf{0}\}$ per $n \ge 3$.
3. Dimostra che $\Delta(uv) = u \, \Delta v + 2 \nabla u \cdot \nabla v + v \, \Delta u$ per funzioni di classe $C^2$. Quando il prodotto di due funzioni armoniche è armonico? Verifica la tua risposta su $xy$ e su $x \cdot x$.
:::

::: exercise exr:hder-hessian-gradient {level=2}
1. Sia $A$ una matrice $n \times n$, non per forza simmetrica, sia $\mathbf{b} \in \mathbb{R}^n$ e sia $f(\mathbf{x}) = \tfrac12 \mathbf{x}^{\mathsf T} A \mathbf{x} + \mathbf{b} \cdot \mathbf{x}$. Dimostra che $\nabla f(\mathbf{x}) = \tfrac12 (A + A^{\mathsf T}) \mathbf{x} + \mathbf{b}$ e $H_f = \tfrac12 (A + A^{\mathsf T})$.
2. Sia $f(\mathbf{x}) = \lVert \mathbf{x} \rVert$ su $\mathbb{R}^n \setminus \{\mathbf{0}\}$ e sia $\mathbf{u} = \mathbf{x} / \lVert \mathbf{x} \rVert$. Dimostra che $H_f(\mathbf{x}) = \dfrac{1}{\lVert \mathbf{x} \rVert} (I - \mathbf{u} \mathbf{u}^{\mathsf T})$. Trova $H_f(\mathbf{x}) \mathbf{u}$ e $H_f(\mathbf{x}) \mathbf{v}$ per $\mathbf{v} \perp \mathbf{u}$, e spiega i due risultati con la forma del cono $z = \sqrt{x^2 + y^2}$.
:::

::: exercise exr:hder-taylor-error {level=2}
Sia $f(x, y) = e^x \cos y$ e $T_2(x, y) = 1 + x + \tfrac12 (x^2 - y^2)$, il polinomio di Taylor dell'@ex:hder-taylor-exp-cos.

1. Usa il @thm:taylor-higher-order-rn con $k = 2$ per dimostrare che $|f(x, y) - T_2(x, y)| \le \dfrac{e^{0.1}}{6} (|x| + |y|)^3$ sul quadrato $|x|, |y| \le 0.1$.
2. Deduci la stima $0.00148$ sul quadrato e confrontala con il valore di $|f - T_2|$ nell'angolo $(0.1, 0.1)$.
:::

::: exercise exr:hder-stencil-error {level=2}
Sia $u(x, y) = x^4 + y^4$ e $\mathbf{a} = \mathbf{0}$.

1. Calcola il quoziente a cinque punti della @prop:hder-five-point per ogni $h > 0$ e il suo errore.
2. Dimostra che l'errore è uguale alla stima $M h^2 / 6$. Quindi la costante $1/6$ della proposizione non si può rendere più piccola.
:::

::: exercise exr:hder-taylor-unique {level=3}
1. Sia $P$ un polinomio in $n$ variabili di grado al più $k$ tale che $P(\mathbf{h}) = o(\lVert \mathbf{h} \rVert^k)$ quando $\mathbf{h} \to \mathbf{0}$. Dimostra che $P = 0$. (Scrivi $P(t\mathbf{v})$ come polinomio in $t$ per un fissato $\mathbf{v}$.)
2. Deduci: se $f$ è di classe $C^k$ in un intorno di $\mathbf{a}$ e $P$ è un polinomio di grado al più $k$ tale che $f(\mathbf{a} + \mathbf{h}) = P(\mathbf{h}) + o(\lVert \mathbf{h} \rVert^k)$, allora $P$ è il polinomio di Taylor di ordine $k$ di $f$ in $\mathbf{a}$.
3. Trova il polinomio di Taylor di ordine 3 di $e^x \sin y$ nell'origine dal prodotto delle due serie di N1.
4. Sia $f$ di classe $C^{k+1}$ su $\mathbb{R}^n$ con $\partial^\alpha f = 0$ per ogni $|\alpha| = k + 1$. Dimostra che $f$ è un polinomio di grado al più $k$.
:::

::: exercise exr:hder-mean-value-property {level=3}
Sia $u$ armonica e di classe $C^3$ su un insieme aperto $U \subseteq \mathbb{R}^2$ che contiene il disco chiuso di centro $\mathbf{a}$ e raggio $R$. Per $0 < r \le R$ poni
$$ m(r) = \frac{1}{2\pi} \int_0^{2\pi} u(\mathbf{a} + r(\cos\theta, \sin\theta)) \, d\theta , $$
la media di $u$ sulla circonferenza di raggio $r$.

1. Usa il @lem:tech-differentiate-under per dimostrare che $m$ è due volte derivabile, e scrivi $m'$ e $m''$ come integrali.
2. Usa l'@eq:hder-polar-laplacian per dimostrare che $m''(r) + m'(r)/r = 0$, quindi che $r \, m'(r)$ è costante.
3. Dimostra che $m'$ è limitata vicino a 0, e deduci che $m(r) = u(\mathbf{a})$ per ogni $r$. Una funzione armonica è uguale alla sua media su ogni circonferenza.
:::

::: exercise exr:hder-mixed-zero {level=3}
1. Sia $f$ di classe $C^2$ su $\mathbb{R}^2$ con $f_{xy} = 0$. Dimostra che $f(x, y) = g(x) + h(y)$ per due funzioni $g$ e $h$ di una variabile.
2. Sia $c > 0$ e sia $u(x, t)$ di classe $C^2$ su $\mathbb{R}^2$ con $u_{tt} = c^2 u_{xx}$, l'equazione delle onde. Poni $w(\xi, \eta) = u\big(\tfrac12 (\xi + \eta), \tfrac{1}{2c} (\xi - \eta)\big)$. Dimostra che $w_{\xi\eta} = 0$, e deduci che $u(x, t) = F(x + ct) + G(x - ct)$ per due funzioni $F$ e $G$ di una variabile.
:::

::: exercise exr:hder-laplacian-rotation {level=3}
Sia $u$ di classe $C^2$ su $\mathbb{R}^n$, sia $Q$ una matrice ortogonale, sia $\mathbf{b} \in \mathbb{R}^n$ e sia $v(\mathbf{x}) = u(Q\mathbf{x} + \mathbf{b})$.

1. Dimostra che $H_v(\mathbf{x}) = Q^{\mathsf T} H_u(Q\mathbf{x} + \mathbf{b}) \, Q$.
2. Deduci che $\Delta v(\mathbf{x}) = \Delta u(Q\mathbf{x} + \mathbf{b})$. Quindi il laplaciano non risente di rotazioni e traslazioni, e una funzione armonica ruotata è armonica.
3. Dimostra che l'operatore $u \mapsto u_{xx} + 2u_{yy}$ su $\mathbb{R}^2$ non ha questa proprietà.
:::

::: exercise exr:hder-maximum-principle {level=4 source=gauss1840}
Sia $U \subseteq \mathbb{R}^n$ aperto e limitato, sia $\overline U$ la sua chiusura e $\partial U$ il suo bordo. Sia $u$ continua su $\overline U$, di classe $C^2$ su $U$ e armonica su $U$.

1. Per $\varepsilon > 0$ poni $v = u + \varepsilon \lVert \mathbf{x} \rVert^2$. Dimostra che $v$ raggiunge il suo massimo su $\overline U$ in un punto di $\partial U$.
2. Sia $\rho$ una limitazione superiore di $\lVert \mathbf{x} \rVert$ su $\overline U$. Dimostra che $\max_{\overline U} u \le \max_{\partial U} u + \varepsilon \rho^2$ per ogni $\varepsilon > 0$, e deduci il principio di massimo $\max_{\overline U} u = \max_{\partial U} u$.
3. Dimostra che anche $\min_{\overline U} u = \min_{\partial U} u$.
4. Due funzioni di questo tipo hanno gli stessi valori sul bordo $\partial U$. Dimostra che sono uguali su $\overline U$. Quindi i valori sul bordo determinano univocamente una funzione armonica.
:::

## Riflessioni

- La matrice hessiana è la matrice jacobiana del gradiente. Che cosa dice ogni riga sul campo vettoriale del gradiente?
- Il teorema di Schwarz richiede la continuità delle derivate parziali miste. L'esempio di Peano ha derivate parziali prime continue. Perché non basta?
- La formula di Taylor in $\mathbb{R}^n$ deriva dalla formula di Taylor in una variabile lungo un segmento. Quali risultati di questo capitolo derivano da N1 nello stesso modo, e quali richiedono più di una direzione alla volta?
- La formula a cinque punti trasforma il laplaciano nella differenza tra un valore e la media dei suoi vicini. Come spiega questa immagine che una funzione armonica non abbia un massimo stretto nell'interno del suo dominio?
