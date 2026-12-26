---
title: Esercizi
source: content/N9-partial-differential-equations/01-examples-classification/exercises.md
source_hash: "f6c32e1f"
translator: agent
reviewed_by: ""
---

::: exercise exr:pcl-six-equations {level=1}
Trova l'ordine di ciascuna equazione e di' se è lineare, semilineare, quasilineare o completamente non lineare. Prendi la classe più piccola.

1. $u_t + x u_x = u$
2. $u_{xx} + u_{yy} = \sin u$
3. $u_t + u_{xxx} = 0$
4. $(1 + u_y^2) u_{xx} - 2 u_x u_y u_{xy} + (1 + u_x^2) u_{yy} = 0$
5. $u_{xx} u_{yy} - u_{xy}^2 = 1$
6. $u_x^2 + u_y^2 = u$
:::

::: exercise exr:pcl-type-constant {level=1}
Trova il tipo e le caratteristiche di $u_{xx} + 4u_{xy} + u_{yy} = 0$. Poi scrivi tutte le sue soluzioni di classe $C^2$ sul piano.
:::

::: exercise exr:pcl-mixed-derivative {level=1}
Trova tutte le funzioni $u \in C^2(\mathbb{R}^2)$ con $u_{xy} = 0$. Poi trova la soluzione con $u(x, 0) = f(x)$ e $u(0, y) = g(y)$, per $f$ e $g$ di classe $C^2$ con $f(0) = g(0)$.
:::

::: exercise exr:pcl-heat-solution {level=1}
Dimostra che $u(x, t) = e^{-t} \sin x$ risolve l'equazione del calore $u_t = u_{xx}$. Per quali valori reali di $a$ e $b$ la funzione $e^{at} \cos bx$ la risolve?
:::

::: exercise exr:pcl-parabolic-form {level=2}
1. Trova la forma canonica di $u_{xx} - 2u_{xy} + u_{yy} = u_x$, con $\eta = x$.
2. Sostituisci $v = e^{\eta/2 - \xi/4} w$ nel risultato, e dimostra che $w$ risolve l'equazione del calore $w_\xi = w_{\eta\eta}$.
:::

::: exercise exr:pcl-hyperbolic-form {level=2}
Trova le caratteristiche e la forma canonica di $u_{xx} - x^2 u_{yy} = 0$ per $x > 0$. Scrivi i coefficienti dei termini di ordine inferiore come funzioni di $\xi$ ed $\eta$.
:::

::: exercise exr:pcl-invariant {level=2}
1. Dimostra la formula $B^2 - AC = (\xi_x \eta_y - \xi_y \eta_x)^2 (b^2 - ac)$ della @prop:pcl-invariant senza matrici: sviluppa il primo membro e raccogli i termini con $a^2$, $ab$, $ac$, $b^2$, $bc$ e $c^2$.
2. Dimostra che l'@eq:pcl-second-order è ellittica in un punto se e solo se l'unica soluzione reale di $Q(p, q) = 0$ è $(0, 0)$. Deduci di nuovo che un cambio di variabili trasforma un'equazione ellittica in un'equazione ellittica.
:::

::: exercise exr:pcl-variable-conduction {level=2}
In una barra il coefficiente $\lambda$ della legge di Fourier dipende dal punto: $\lambda = \lambda(x) > 0$ è di classe $C^1$, e $\kappa > 0$ è costante.

1. Ricava l'equazione $\kappa u_t = (\lambda u_x)_x$ dalla legge di bilancio. Qual è il suo tipo?
2. Trova la soluzione su $[0, 1]$ che non dipende da $t$ con $u(0) = 0$ e $u(1) = 1$. Calcolala per $\lambda(x) = 1 + x$.
:::

::: exercise exr:pcl-backward-heat {level=2}
Sia $T > 0$. Considera $u_t = u_{xx}$ per $x \in \mathbb{R}$ e $0 < t < T$, con la temperatura $u(x, T) = g(x)$ assegnata nell'istante finale.

1. Trova una soluzione $u_n$ per $g_n(x) = \frac1n \sin nx$, e calcola l'ampiezza di $u_n(\cdot, 0)$ per $T = 1$ e $n = 10$.
2. Dimostra che il problema non è ben posto rispetto alle norme del sup dei dati e della soluzione.
3. Trova dati $g_n$ per cui tutte le derivate tendono uniformemente a $0$, con la stessa conclusione.
:::

::: exercise exr:pcl-cauchy-data {level=3}
Dimostra la @prop:pcl-cauchy-data per una superficie curva $S = \{ \varphi = 0 \}$ con $\varphi \in C^2$ e $\nabla \varphi \ne 0$.

1. Per la parte 1 poni $z = u - w$ e sia $H$ la matrice delle derivate seconde di $z$ in $P$. Dimostra che $H\tau = 0$ per ogni vettore $\tau$ tangente a $S$ in $P$, e che $H = \mu \nu \nu^{\mathsf T}$ per un numero $\mu$.
2. Per la parte 2 usa $z = \varphi^2$.
:::

::: exercise exr:pcl-light-cone {level=3}
Considera l'equazione delle onde $u_{tt} = c^2 \Delta u$ in $\mathbb{R}^n \times \mathbb{R}$.

1. Poni $c = 1$. Dimostra che una superficie è caratteristica se e solo se in ogni suo punto il piano tangente forma un angolo di $45$ gradi con l'asse $t$. Qual è l'angolo per un $c$ generale?
2. Dimostra che una superficie $t = \psi(x)$ è caratteristica se e solo se $|\nabla \psi| = \frac1c$. Trova le soluzioni $\psi$ che dipendono solo da $|x|$, per $x \ne 0$.
:::

::: exercise exr:pcl-shift-series {level=3}
Sia $u_0$ olomorfa e limitata per $|x| < R$ in $\mathbb{C}$, e considera $u_t = u_x$, $u(0, x) = u_0(x)$.

1. Scrivi la serie dell'@eq:pcl-exponential-series, e trova la sua somma e i valori di $t$ per cui deve convergere.
2. Per $u_0(x) = \frac{1}{1 - x}$ trova tutti i $t \in \mathbb{C}$ quindi la serie converge in $x$, con $|x| < 1$.
3. Confronta con il numero $T$ del @thm:pcl-kovalevskaya. In quale passo la dimostrazione perde il fattore $e$, e come si può evitare questa perdita per questa equazione?
:::

::: exercise exr:pcl-heat-diverges {level=3}
Dimostra la @prop:pcl-heat-diverges per ogni $x$ reale.

1. Dimostra che $\frac{1}{1 + x^2} = \operatorname{Im} \frac{1}{x - i}$ e deduci, ponendo $x + i = \rho e^{i\theta}$ con $0 < \theta < \pi$, che
$$ u_0^{(2k)}(x) = (2k)! \, \rho^{-2k - 1} \sin \big( (2k + 1) \theta \big) . $$
2. Dimostra che $\sin((2k + 1)\theta)$ non tende a $0$ per $k \to \infty$.
3. Concludi che per ogni $t \ne 0$ i termini dell'@eq:pcl-heat-series non sono limitati.
:::

::: exercise exr:pcl-ultrahyperbolic {level=3}
Considera $u_{x_1 x_1} + u_{x_2 x_2} - u_{y_1 y_1} - u_{y_2 y_2} = 0$ in $\mathbb{R}^4$.

1. Quale caso della @def:pcl-types-n si applica? Trova un piano caratteristico e un piano che non è caratteristico.
2. Dimostra che il problema di Cauchy con dati $u$ e $u_{y_2}$ sul piano $y_2 = 0$ non è ben posto nel senso della @prop:pcl-hadamard.
3. Quali risultati di questo capitolo si applicano all'equazione, e quale domanda su di essa il capitolo lascia aperta?
:::

::: exercise exr:pcl-majorants {level=4 source=kovalevskaya1875}
Kovalevskaya dimostrò il suo teorema con serie maggioranti. Per le serie di potenze scrivi $\sum c_{jk} t^j x^k \ll \sum C_{jk} t^j x^k$ se $|c_{jk}| \le C_{jk}$ per tutti i $j$ e $k$. Considera $u_t = a(x) u_x + b(x) u$, $u(0, x) = u_0(x)$ con $a$, $b$, $u_0$ olomorfe per $|x| < \rho_0$, e sia $0 < \rho < \rho_0$.

1. Dimostra che esiste $M$ tale che $a, b, u_0 \ll \frac{M}{1 - x/\rho}$.
2. Dimostra che esiste una sola serie di potenze formale $u = \sum c_{jk} t^j x^k$ che risolve il problema, e che ogni $c_{jk}$ è un polinomio a coefficienti non negativi nei coefficienti di $a$, $b$ e $u_0$. Deduci che $u \ll V$, se $V$ risolve $V_t = \frac{M}{1 - x/\rho} (V_x + V)$, $V(0, x) = \frac{M}{1 - x/\rho}$.
3. Poni $V = e^{-x} W$ e $s = x - \frac{x^2}{2\rho} + Mt$. Trova $V$ come funzione esplicita di $x$ e $s$, e dimostra che è olomorfa in un intorno di $(0, 0)$. Concludi che la serie di $u$ converge in un intorno di $(0, 0)$.
:::

::: exercise exr:pcl-hadamard-lectures {level=4 source=hadamard1923}
Dalle lezioni di Hadamard, il problema dell'@eq:pcl-hadamard-problem non ha soluzione per la maggior parte dei dati. Sia $D^+ = \{ (x, y) : x^2 + y^2 < r^2, \ y > 0 \}$ e $I = (-r, r)$. Sia $u$ armonica in $D^+$. Supponi che le sue derivate di ordine al più $2$ si prolunghino con continuità a $D^+ \cup I$, e che $u(x, 0) = 0$ e $u_y(x, 0) = g(x)$ su $I$.

1. Dimostra che $h = u_y + i u_x$ è una funzione olomorfa di $z = x + iy$ in $D^+$.
2. Usa il principio di riflessione (@thm:harm-schwarz-reflection) per dimostrare che $g$ è analitica reale su $I$.
3. Concludi che non esiste soluzione per $g(x) = |x|^3$, su nessuno dei due lati della retta. Perché questo non contraddice l'esistenza di soluzioni per polinomi vicini a $g$?
:::

::: exercise exr:pcl-mach {level=2 compute=true}
Un flusso stazionario di un gas con numero di Mach $M \ge 0$, leggermente perturbato, ha un potenziale con $(1 - M^2) u_{xx} + u_{yy} = 0$. Usa l'@alg:pcl-type sulla griglia $M = 0, 0.2, \dots, 2$ per determinare il tipo. Dove l'equazione è iperbolica, trova le pendenze $\pm m$ delle caratteristiche e il loro angolo con l'asse $x$. Che cosa succede all'angolo per $M \to 1$ dall'alto e per $M \to \infty$?
:::

::: exercise exr:pcl-lean-heat {level=2 lean=true}
In Lean con Mathlib, dimostra che $u(x, t) = e^{-t} \sin x$ soddisfa $u_t = u_{xx}$. Dichiara $u_t$, $u_x$ e $(u_x)_x$ con `HasDerivAt`.
:::

## Approfondimenti

- L'equazione del calore richiede una funzione per $t = 0$, mentre l'equazione delle onde ne richiede due. In che modo le superfici caratteristiche spiegano questa differenza? Quali dati chiederesti per l'equazione $u_{ttt} = \Delta u$?
- Trova un problema di medicina o di geologia che non è ben posto ma che va risolto lo stesso. Quali informazioni in più si usano?
- Spiega i tre tipi a qualcuno che conosce solo le coniche e la derivata seconda. Usa la @fig:pcl-conics.
- Progetto: risolvi l'@eq:pcl-hadamard-problem con un metodo a passi in $y$ su una griglia, con $g = 0$ e un errore di $10^{-16}$ in un punto. Disegna il valore massimo per $y = 1$ in funzione del passo $h$, e confronta con la Sezione 1.8.
