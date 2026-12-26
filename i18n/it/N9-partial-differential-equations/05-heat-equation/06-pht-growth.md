---
title: Unicità su tutto lo spazio
source: content/N9-partial-differential-equations/05-heat-equation/06-pht-growth.md
source_hash: "a1f7490f"
translator: agent
reviewed_by: ""
---

## Un principio del massimo con una condizione di crescita

Su $\mathbb{R}^n$ l'unico bordo è l'istante iniziale, $t = 0$. La dimostrazione della sezione precedente richiede un punto di massimo, e su un insieme non limitato potrebbe non essercene alcuno: il calore potrebbe arrivare dall'infinito. Perciò mettiamo una condizione su $u$ per $|x|$ grande, la stessa che chiediamo ai dati nel @thm:pht-cauchy.

Usiamo una funzione di confronto che cresce più in fretta di quanto sia consentito alla soluzione. Per $S > 0$ sia
$$ \Phi_S(x, t) = \frac{1}{(S - t)^{n/2}} \exp\Big( \frac{|x|^2}{4(S - t)} \Big) , \qquad x \in \mathbb{R}^n , \; t < S . $$ {#eq:pht-barrier}
Questo è il nucleo con $t - S$ al posto di $t$, a meno di un fattore costante, quindi lo stesso calcolo mostra che $\Phi_S$ risolve l'equazione del calore. Diventa infinita per $t = S$. La @fig:pht-growth la mostra insieme a una maggiorante di $u$.

::: figure fig:pht-growth {fig=n9-pht-growth width=0.8}
La maggiorante $A e^{ax^2}$ con $A = 1$ e $a = \frac14$ (linea tratteggiata), e la funzione di confronto $\mu \Phi_S(x, 0)$ con $n = 1$, $S = \frac12$ e $\mu = 0.1$, $0.01$, $0.001$ (linea continua). La scala verticale è logaritmica. Ogni curva continua interseca quella tratteggiata, e da quel punto in poi sta sopra, e così a ogni istante $t \ge 0$. Quando $\mu$ diminuisce, il punto di intersezione si sposta verso l'esterno.
:::

::: theorem thm:pht-growth (Principio del massimo con una condizione di crescita) {lean="none: needs the weak maximum principle for the heat equation and the Gaussian comparison functions, which Mathlib does not have"}
Sia $T > 0$, sia $u$ continua su $\mathbb{R}^n \times [0, T]$, e siano $u_t$, $u_{x_i}$ e $u_{x_i x_j}$ continue su $\mathbb{R}^n \times (0, T]$. Supponi che lì $u_t \le \Delta u$ e che, con costanti $A, a > 0$,
$$ u(x, t) \le A e^{a|x|^2} \qquad \text{per ogni } x \in \mathbb{R}^n , \; 0 \le t \le T . $$ {#eq:pht-growth-solution}
Allora
$$ \sup_{\mathbb{R}^n \times [0, T]} u = \sup_{\mathbb{R}^n} u(\cdot, 0) . $$ {#eq:pht-growth-maximum}
:::

::: proof
Sia $M = \sup u(\cdot, 0)$. Se $M = \infty$ non c'è niente da dimostrare. Il piano. Il Passo 1 dimostra $u \le M$ su un intervallo di tempo breve, la cui lunghezza dipende solo da $a$. Il Passo 2 ripete questo dall'estremo di ogni intervallo.

Passo 1. Supponi prima che $T \le \frac{1}{8a}$ e poni $S = \frac{3}{16a}$. Allora $S - t$ è compreso tra $\frac{1}{16a}$ e $\frac{3}{16a}$ per $0 \le t \le T$, e
$$ \frac{1}{4(S - t)} \ge \frac{1}{4S} = \frac{4a}{3} > a . $$
Sia $\mu > 0$ e $v = u - \mu \Phi_S$. Allora $v_t \le \Delta v$. Per $|x| = r$ e $0 \le t \le T$ vale $v(x, t) \le A e^{ar^2} - \mu S^{-n/2} e^{4ar^2/3}$. Il secondo membro tende a $-\infty$ al crescere di $r$. Perciò è al più $M$ per ogni $r \ge r_0$, dove $r_0$ dipende da $\mu$.

Sia $r \ge r_0$ e sia $U$ la palla aperta $|x| < r$. Sul fondo $v \le u \le M$ e sui lati $v \le M$ per la scelta di $r$. Per il @thm:pht-maximum, $v \le M$ su $\overline{U_T}$. Poiché ogni punto $(x, t)$ appartiene a un cilindro di questo tipo per $r$ abbastanza grande, ottieni $u(x, t) \le M + \mu \Phi_S(x, t)$ per ogni $x$ e $0 \le t \le T$. Con $(x, t)$ fissato, fai tendere $\mu \to 0$. Ottieni $u \le M$.

Passo 2. Per un $T$ generico dividi $[0, T]$ in intervalli $[t_{j-1}, t_j]$ di lunghezza al più $\frac{1}{8a}$. La funzione $u(x, t_{j-1} + t)$ soddisfa le ipotesi con la stessa $A$ e la stessa $a$. Perciò, per il Passo 1, $\sup_x u(x, t) \le \sup_x u(x, t_{j-1})$ per $t_{j-1} \le t \le t_j$. Per induzione è al più $M$.
:::

Il teorema richiede l'@eq:pht-growth-solution solo dall'alto. Per l'unicità lo applichiamo a $u$ e a $-u$, quindi la condizione serve per $|u|$. Le costanti $A$ e $a$ possono essere grandi quanto si vuole, ma devono essere le stesse per ogni $t \in [0, T]$.

::: example ex:pht-growth (Che cosa esclude la condizione e che cosa permette)
Sia $u$ soluzione dell'equazione del calore su $\mathbb{R} \times [0, T]$ con $u(x, 0) = 0$. Se $|u| \le 10^6 e^{100 x^2}$ per ogni $x$ e $0 \le t \le T$, allora $u = 0$. Una condizione con $e^{|x|^3}$ non basta per la dimostrazione, poiché nessuna $\Phi_S$ lo supera. La sezione successiva mostra che non basta nemmeno per il risultato.
:::

## Il problema di Cauchy è ben posto

Dobbiamo dire per quali dati e in quale classe di soluzioni. Sia $0 < T < T_a = \frac{1}{4a}$, con $T_a = \infty$ per $a = 0$.

*Dati.* $g$ è continua su $\mathbb{R}^n$ con $|g(x)| \le A e^{a|x|^2}$ per una qualche $A$.

*Soluzioni.* Sia $\mathcal{E}_T$ l'insieme di tutte le funzioni $u$ continue su $\mathbb{R}^n \times [0, T]$, con derivate continue $u_t$, $u_{x_i}$, $u_{x_i x_j}$ su $\mathbb{R}^n \times (0, T]$, che soddisfano una maggiorazione $|u(x, t)| \le B e^{b|x|^2}$ su $\mathbb{R}^n \times [0, T]$. Le costanti $B$ e $b$ possono dipendere da $u$.

::: corollary cor:pht-well-posed (Il problema di Cauchy per l'equazione del calore) {lean="none: needs the solution formula and the maximum principle for the heat equation, which Mathlib does not have"}
Per $g$ e $T$ come sopra, il problema
$$ u_t = \Delta u \ \text{ su } \mathbb{R}^n \times (0, T] , \qquad u(x, 0) = g(x) $$
ha una e una sola soluzione nella classe $\mathcal{E}_T$, e l'@eq:pht-solution la dà per $t > 0$. La soluzione dipende continuamente dai dati: siano $u_1, u_2$ le soluzioni relative a $g_1$ e $g_2$.

1. Se $\sup |g_1 - g_2|$ è finita, allora su $\mathbb{R}^n \times [0, T]$
$$ |u_1 - u_2| \le \sup |g_1 - g_2| . $$ {#eq:pht-stability}
2. Se $|g_1(x) - g_2(x)| \le \delta e^{a|x|^2}$ per ogni $x$, allora
$$ |u_1(x, t) - u_2(x, t)| \le \delta \, (1 - 4at)^{-n/2} \exp\Big( \frac{a|x|^2}{1 - 4at} \Big) , \qquad 0 \le t \le T . $$ {#eq:pht-stability-weight}
:::

::: proof
Esistenza. Sia $u$ data dall'@eq:pht-solution per $t > 0$, e poni $u(x, 0) = g(x)$. Per il @thm:pht-cauchy è continua su $\mathbb{R}^n \times [0, T]$, regolare per $t > 0$ e risolve l'equazione. Per l'@eq:pht-solution-growth, $|u|$ è al più $B e^{b|x|^2}$, con $b = \frac{a}{1 - 4aT}$ e $B = A(1 - 4aT)^{-n/2}$. Perciò $u \in \mathcal{E}_T$.

Unicità. Siano $u$ e $\tilde u$ due soluzioni in $\mathcal{E}_T$, e sia $w = u - \tilde u$. Allora $w_t = \Delta w$ e $w(\cdot, 0) = 0$. Se $|u| \le B e^{b|x|^2}$ e $|\tilde u| \le \tilde B e^{\tilde b|x|^2}$, allora $|w| \le (B + \tilde B) e^{c|x|^2}$ con $c = \max(b, \tilde b, 1)$. Perciò il @thm:pht-growth si applica a $w$ e a $-w$, e dà $w \le 0$ e $-w \le 0$.

Dipendenza. Per l'unicità, $u_1 - u_2$ è data dall'@eq:pht-solution con i dati $g_1 - g_2$. La parte 4 del @thm:pht-cauchy dà l'@eq:pht-stability, e la parte 2 è l'@eq:pht-solution-growth per i dati $g_1 - g_2$.
:::

Sia $X$ l'insieme delle funzioni continue limitate su $\mathbb{R}^n$ e $Y$ l'insieme delle funzioni limitate in $\mathcal{E}_T$, entrambi muniti della distanza $\sup |u_1 - u_2|$. Allora il problema di Cauchy è ben posto nel senso della @def:pcl-well-posed per ogni $T$, e la costante nella stima è $1$. Per dati che crescono come $e^{a|x|^2}$ è necessaria la condizione $T < T_a$ (@pit:pht-blow-up). Senza alcuna maggiorazione sulla crescita di $u$, l'unicità non vale, come mostra la sezione seguente.

::: check chk:pht-growth
1. Verifica per $n = 1$ che $\Phi_S$ risolve $u_t = u_{xx}$.
2. Sia $u$ una soluzione limitata su $\mathbb{R}^n \times [0, T]$ con $u(x, 0) \ge 0$. Quale condizione del @thm:pht-growth ti serve per avere $u \ge 0$? È soddisfatta?
3. La funzione $u(x, t) = x$ è una soluzione su $\mathbb{R}$ con dato iniziale non limitato. È l'unica soluzione in $\mathcal{E}_T$ con $g(x) = x$?
:::
