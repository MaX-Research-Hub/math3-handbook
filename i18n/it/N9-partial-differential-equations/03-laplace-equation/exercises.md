---
title: Esercizi
source: content/N9-partial-differential-equations/03-laplace-equation/exercises.md
source_hash: "3726bd1e"
translator: agent
reviewed_by: ""
---

::: exercise exr:plp-which {level=1}
Quali di queste funzioni sono armoniche? Calcola il laplaciano di ciascuna.

1. $x^3 - 3xy^2$ su $\mathbb{R}^2$.
2. $e^{2x} \sin y$ su $\mathbb{R}^2$.
3. $x^2 + y^2 - 2z^2$ su $\mathbb{R}^3$.
4. $|x|^{-2}$ su $\mathbb{R}^4 \setminus \{0\}$.
5. $|x|^{-1}$ su $\mathbb{R}^2 \setminus \{0\}$.
:::

::: exercise exr:plp-constant {level=1}
Trova la costante $a$ per cui $x^2 + y^2 + az^2$ è armonica su $\mathbb{R}^3$. Per quali valori di $a$ è subarmonica?
:::

::: exercise exr:plp-mean {level=1}
Calcola la media di $x^2 + 3y$ sulla sfera unitaria di $\mathbb{R}^3$, senza usare un integrale. Poi calcola la sua media sulla sfera di centro $(1, 2, 0)$ e raggio $2$.
:::

::: exercise exr:plp-max-disc {level=1}
Trova il massimo e il minimo di $x^2 - y^2$ sul disco unitario chiuso, e tutti i punti in cui vengono raggiunti.
:::

::: exercise exr:plp-radial {level=2}
Dimostra la @prop:plp-radial.

1. Ricava l'@eq:plp-radial-laplacian.
2. Calcola $\frac{d}{dr} \big( r^{n-1} \varphi'(r) \big)$ e trova tutte le funzioni $\varphi$.
:::

::: exercise exr:plp-square-harmonic {level=2}
Siano $u$ e $u^2$ armoniche su un aperto connesso $U$. Dimostra che $u$ è costante. Che cosa vale se $U$ non è connesso?
:::

::: exercise exr:plp-ball-source {level=2}
Sia $-\Delta u = 1$ sulla palla unitaria di $\mathbb{R}^n$ e $u = 0$ sul bordo, con $u$ continua sulla palla chiusa. Usa la @prop:plp-bound per maggiorare e minorare $u$. Poi trova $u$.
:::

::: exercise exr:plp-gradient-subharmonic {level=2}
Sia $u$ armonica su $U$. Dimostra che $|\nabla u|^2$ è subarmonica. Su un $U$ connesso, dove può $|\nabla u|$ avere un massimo, se $u$ non è affine?
:::

::: exercise exr:plp-positive {level=2}
Sia $u$ armonica su $\mathbb{R}^n$ con $u > 0$. Dimostra che $u$ è costante. Deduci che una funzione armonica su $\mathbb{R}^n$ che è maggiorata è costante.
:::

::: exercise exr:plp-gradient {level=3}
Dimostra la disuguaglianza $|\nabla u(x)| \le \frac{n}{r} \max_{\partial B(x, r)} |u|$ della @prop:plp-gradient con il teorema della divergenza.

1. Per un versore $e$, applica la proprietà del valor medio a $e \cdot \nabla u$ e trasforma l'integrale sulla palla in un integrale sulla sfera.
2. Mantieni il fattore $|e \cdot \nu|$ e trova la costante migliore $\frac{3}{2r}$ per $n = 3$.
:::

::: exercise exr:plp-polynomial {level=3}
Sia $u$ armonica su $\mathbb{R}^n$ con $|u(x)| \le C(1 + |x|)^k$ per ogni $x$ e un intero $k \ge 0$. Dimostra che $u$ è un polinomio di grado al più $k$.
:::

::: exercise exr:plp-removable {level=3}
Sia $n \ge 2$ e sia $u$ armonica e limitata per $0 < |x| < R$. Dimostra che $u$ si prolunga a una funzione armonica su $B(0, R)$. Puoi usare il fatto che il problema di Dirichlet in una palla ha soluzione per dati continui (N5 per $n = 2$, Capitolo 4 per ogni $n$).

1. Sia $0 < \rho < R$ e sia $h$ la soluzione del problema in $B(0, \rho)$ con $h = u$ sulla sfera. Confronta $u - h$ con un piccolo multiplo di una funzione armonica radiale che vale $0$ per $|x| = \rho$.
2. In quale punto della dimostrazione si usa che $u$ è limitata? Quale condizione più debole basta per $n \ge 3$?
:::

::: exercise exr:plp-exterior {level=3}
Sia $E = \{ x \in \mathbb{R}^n : |x| > 1 \}$.

1. Trova una funzione armonica su $E$ che sia continua su $\bar E$, sia $0$ per $|x| = 1$ e non sia ovunque $0$, per ogni $n \ge 2$.
2. Sia $n \ge 3$. Dimostra che per valori assegnati su $|x| = 1$ esiste al più una soluzione con $u(x) \to 0$ per $|x| \to \infty$.
3. Sia $n = 2$. Dimostra che esiste al più una soluzione limitata.
:::

::: exercise exr:plp-corner {level=3}
Sia $Q = (0, 1)^2$ e $u(x, y) = -xy$.

1. Dimostra che $u$ è armonica, raggiunge il suo massimo su $\bar Q$ nel vertice $0$, con $u < u(0)$ in $Q$, e che tutte le derivate direzionali in $0$ valgono $0$.
2. Dimostra che nessuna palla aperta in $Q$ ha $0$ sul proprio bordo.
3. Sia $S$ il settore $0 < r < 1$, $0 < \theta < \alpha$ in coordinate polari, con $\alpha < \pi$. Trova una funzione armonica su $S$ che mostri la stessa anomalia in $0$.
:::

::: exercise exr:plp-harnack-1887 {level=4 source=harnack1887}
Nel suo libro del 1887 sul potenziale logaritmico Harnack dimostrò la sua disuguaglianza nel piano. Sia $u$ armonica per $|z| < R$ e poni $q(r) = \frac{R + r}{R - r}$.

1. Sia $u \ge 0$. Usa la formula di Poisson di N5 (@thm:harm-poisson-formula) per dimostrare che $\frac{1}{q(r)} u(0) \le u(z) \le q(r) u(0)$ per $|z| = r < R$.
2. Sia $m \le u \le M$ per $|z| < R$. Applica la parte 1 a $M - u$ e $u - m$, e dimostra che
$$ \max_{|z| \le r} u - \min_{|z| \le r} u \le \frac{2r}{R + r} (M - m) . $$
3. Sia $u$ armonica su $\mathbb{R}^2$ e sia $\omega(R)$ la differenza tra il suo estremo superiore e il suo estremo inferiore per $|z| < R$. Dimostra che $u$ è costante se $\omega(R)/R$ non resta maggiore di un numero positivo per $R \to \infty$.
:::

::: exercise exr:plp-hopf-1952 {level=4 source=hopf1952}
L'articolo di Hopf del 1952 tratta equazioni a coefficienti variabili. Sia $Lu = \sum_{i,j} a_{ij} u_{x_i x_j} + \sum_i b_i u_{x_i}$ con funzioni $a_{ij} = a_{ji}$ e $b_i$ su $U$. Supponi che esistano costanti $0 < \lambda \le \Lambda$ e $\beta \ge 0$ tali che $\lambda |\xi|^2 \le \sum a_{ij}(x) \xi_i \xi_j \le \Lambda |\xi|^2$ e $|b(x)| \le \beta$ per ogni $x \in U$ e $\xi \in \mathbb{R}^n$.

1. Dimostra che $Lw > 0$ su $U$ esclude un massimo locale di $w$ in $U$.
2. Per la funzione $v$ dell'@eq:plp-barrier trova un $\alpha$ tale che $Lv > 0$ per $\frac{R}{2} < |x| < R$. Deduci il @thm:plp-hopf con $Lu \ge 0$ al posto di $\Delta u \ge 0$.
3. Sia $U$ connesso, $u$ di classe $C^2$ con $Lu \ge 0$, e supponi che $u$ raggiunga il massimo su $U$ in un punto di $U$. Dimostra che $u$ è costante. Questa dimostrazione non usa medie.
:::

::: exercise exr:plp-best-factor {level=2 compute=true}
Usa l'@alg:plp-relax per il quadrato con un lato caldo, con la tolleranza $10^{-10}$. Per $N = 8, 16, 32$ prova i fattori $\omega = 1.00, 1.01, \dots, 1.99$ e trova quello con il minor numero di passate. Come variano il fattore migliore e il numero di passate al variare di $N$? Confronta $\frac{2}{\omega} - 1$ con $\sin \frac{\pi}{N}$.
:::

::: exercise exr:plp-lean-add {level=1 lean=true}
In Lean con Mathlib, dimostra che la somma di due funzioni armoniche su un insieme $U \subseteq \mathbb{R}^3$ è armonica su $U$. Usa `InnerProductSpace.HarmonicOnNhd.add`.
:::

## Approfondimenti

- Tre dimostrazioni del principio del massimo appaiono in questo capitolo: con le medie, con $\varepsilon |x|^2$ e con la corona di Hopf. Quale di queste si adatta a $\Delta u + u_{x_1} = 0$, o a $\Delta u + u = 0$?
- Un'app mostra la temperatura media di ogni regione. La vera temperatura può essere armonica se una regione è più calda di tutte le sue vicine? Che cosa può dire l'app sulle sorgenti di calore?
- Spiega la proprietà del valor medio a qualcuno che conosce solo le medie. Parti dalla griglia della @sec:plp-discrete con $N = 2$.
- Progetto: modifica il programma in modo che il quadrato abbia un buco mantenuto alla temperatura $1$. Verifica il principio del massimo discreto e trova come varia il fattore migliore.
