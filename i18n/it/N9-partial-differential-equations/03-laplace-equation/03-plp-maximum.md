---
title: Il principio del massimo forte
source: content/N9-partial-differential-equations/03-laplace-equation/03-plp-maximum.md
source_hash: "06a789dd"
translator: agent
reviewed_by: ""
---

## Insiemi connessi

::: theorem thm:plp-strong-maximum (Principio del massimo forte per le funzioni armoniche) {lean="none: Mathlib has the maximum principle only for complex differentiable functions, not for harmonic functions on R^n"}
Sia $U$ aperto e sia $u$ armonica su $U$.

1. Sia $U$ connesso. Se esiste un punto $x_0 \in U$ tale che $u(x_0) \ge u(x)$ per ogni $x \in U$, allora $u$ è costante su $U$.
2. Sia $U$ limitato e non vuoto, connesso o meno, e sia $u$ continua su $\bar U$. Allora
$$ \max_{\bar U} u = \max_{\partial U} u . $$ {#eq:plp-weak-maximum}

Entrambe le parti valgono anche per i minimi.
:::

::: proof
*Parte 1.* Sia $M = u(x_0)$ e $W = \{ x \in U : u(x) = M \}$. Allora $W$ non è vuoto ed è chiuso in $U$, poiché $u$ è continua. Mostriamo che $W$ è aperto. Sia $x \in W$ e $\bar B(x, r) \subseteq U$. Per l'@eq:plp-mean-value
$$ 0 = M - u(x) = \frac{1}{\omega_n r^n} \int_{B(x, r)} \big( M - u(y) \big) \, dy . $$
La funzione integranda è continua e è almeno $0$. Se fosse positiva in un punto, sarebbe positiva in un intorno di quel punto, e allora anche l'integrale lo sarebbe. Quindi $u = M$ su $B(x, r)$, e $B(x, r) \subseteq W$. Poiché $U$ è connesso, $W = U$.

*Parte 2.* L'insieme $\bar U$ è compatto, quindi $u$ ha un massimo $M$ su $\bar U$, in un punto $x_0$. Se $x_0 \in \partial U$, abbiamo finito. Altrimenti sia $V$ la componente connessa di $U$ che contiene $x_0$. È aperta, poiché ogni palla in $U$ centrata in un punto di $V$ è connessa e quindi sta in $V$. Per la parte 1, $u = M$ su $V$, e per continuità $u = M$ su $\bar V$.

L'insieme $V$ è limitato e non vuoto, quindi non è chiuso: gli unici sottoinsiemi di $\mathbb{R}^n$ aperti e chiusi sono $\emptyset$ e $\mathbb{R}^n$. Sia $z \in \bar V \setminus V$. Se $z$ fosse in $U$, una palla in $U$ centrata in $z$ intersecarebbe $V$, e allora $z \in V$. Quindi $z \in \partial U$, e $u(z) = M$.

Per i minimi, usa $-u$.
:::

La prima parte è il **principio del massimo forte per le funzioni armoniche**. La seconda parte non richiede un insieme connesso. Spesso si chiama principio del massimo debole. La @fig:plp-maximum mostra l'idea della prima parte.

::: figure fig:plp-maximum {fig=n9-plp-maximum width=0.8}
Una catena di palle in un insieme connesso $U$ da $x_0$ a $x$. Il centro di ogni palla sta nella palla precedente. Se $u$ ha il suo massimo in $x_0$, allora $u$ è costante sulla prima palla. Così ha il suo massimo nel centro successivo, e così via fino a $x$.
:::

::: pitfall pit:plp-connected (Un massimo interno non rende $u$ costante)
Sia $U$ l'unione di due palle aperte le cui chiusure sono disgiunte, $u = 1$ sulla prima e $u = 0$ sulla seconda. Allora $u$ è armonica su $U$ e ha il suo massimo in ogni punto della prima palla, e $u$ non è costante. Il motivo è che $U$ non è connesso. La parte 1 vale solo sulla componente del punto di massimo. La parte 2 vale: $u = 1$ sul bordo della prima palla.
:::

::: pitfall pit:plp-unbounded (Insiemi non limitati)
Nel semispazio $x_n > 0$ la funzione $u = x_n$ è armonica e vale $0$ sul bordo, ma non è minore o uguale a $0$ all'interno. La parte 2 richiede un insieme limitato, oppure una condizione all'infinito (@exr:plp-exterior).
:::

## Il problema di Dirichlet ha al più una soluzione

Sia $U$ limitato. Il [[dirichlet-problem|problema di Dirichlet]] con un termine noto consiste nel trovare $u$ di classe $C^2$ su $U$ e continua su $\bar U$ tale che
$$ -\Delta u = f \ \text{ su } U , \qquad u = g \ \text{ su } \partial U . $$ {#eq:plp-dirichlet}

::: corollary cor:plp-uniqueness (Unicità e dipendenza dai dati) {lean="none: needs the maximum principle for harmonic functions on R^n, which Mathlib does not have"}
Sia $U$ limitato, aperto e non vuoto. Siano $u_1$ e $u_2$ di classe $C^2$ su $U$ e continue su $\bar U$. Supponi che risolvano l'@eq:plp-dirichlet con la stessa funzione $f$ su $U$ e con i valori al bordo $g_1$ e $g_2$. Allora
$$ \max_{\bar U} |u_1 - u_2| = \max_{\partial U} |g_1 - g_2| . $$ {#eq:plp-dependence}
In particolare, l'@eq:plp-dirichlet ha al più una soluzione.
:::

::: proof
La funzione $w = u_1 - u_2$ è armonica su $U$ e continua su $\bar U$, con valori al bordo $g_1 - g_2$. Per la parte 2 del @thm:plp-strong-maximum, per $w$ e per $-w$, sia $\max w$ sia $\max (-w)$ sono raggiunti su $\partial U$. Il maggiore dei due è $\max |w|$. Se $g_1 = g_2$, è $0$.
:::

Quindi il problema di Dirichlet ha due delle tre proprietà di un problema ben posto (@def:pcl-well-posed): l'unicità e la dipendenza dai dati. L'esistenza è più difficile. Il Capitolo 4 la dimostra per le palle e poi per molti altri insiemi.

::: example ex:plp-hot-side (Il centro del quadrato)
Sia $Q = (0, 1)^2$. Sia $u$ una funzione armonica limitata su $Q$ che si prolunga in modo continuo a $\partial Q$ privato dei vertici, con valore $1$ sul lato superiore e $0$ sugli altri lati. Una funzione di questo tipo esiste: il programma per la @fig:plp-opening somma la sua serie di termini $\sin(k\pi x) \sinh(k\pi y)$. Quanto vale $u$ nel centro $c$?

Ruota il quadrato di $90$, $180$ e $270$ gradi. Questo dà altre tre funzioni armoniche, con valore $1$ su uno degli altri lati. La somma $s$ delle quattro funzioni ha valore al bordo uguale a $1$, tranne nei vertici. Se $s = 1$ su $Q$, allora $4u(c) = s(c) = 1$ e $u(c) = \frac14$.

Il @cor:plp-uniqueness non si applica direttamente, poiché $s$ non ha valori nei vertici $p_1, \dots, p_4$. Sia $w = s - 1$, che è limitata, e sia $\varepsilon > 0$. La funzione $q(x) = \sum_j \log \frac{2}{|x - p_j|}$ è armonica e positiva su $Q$, e tende a $\infty$ nei vertici. Quindi $w - \varepsilon q$ ha limiti minori o uguali a $0$ nei punti del bordo che non sono vertici, e tende a $-\infty$ nei vertici.

Se $w - \varepsilon q$ assumesse un valore positivo su $Q$, avrebbe un massimo positivo in $Q$. Per il principio del massimo forte sarebbe una costante positiva, e questo contraddice i suoi limiti sul bordo. Quindi $w \le \varepsilon q$ per ogni $\varepsilon > 0$, e quindi $w \le 0$. Lo stesso ragionamento per $-w$ dà $w = 0$.
:::

## Confronto con un termine noto

Per $\Delta w \ge 0$ il massimo si trova comunque sul bordo. Dimostriamo questo direttamente, poiché le sezioni successive ne hanno bisogno.

::: lemma lem:plp-weak-maximum (Principio del massimo debole) {lean="none: Mathlib has no weak maximum principle for functions with a nonnegative Laplacian on R^n"}
Sia $U$ limitato, aperto e non vuoto. Sia $w$ di classe $C^2$ su $U$ e continua su $\bar U$, con $\Delta w \ge 0$ su $U$. Allora $\max_{\bar U} w = \max_{\partial U} w$.
:::

::: proof
Sia $\varepsilon > 0$ e $w_\varepsilon(x) = w(x) + \varepsilon |x|^2$. Allora $\Delta w_\varepsilon \ge 2n\varepsilon > 0$. In un massimo interno di $U$ tutte le $\partial^2 w_\varepsilon / \partial x_j^2$ sarebbero minori o uguali a $0$, quindi $w_\varepsilon$ non ha massimi in $U$. Il suo massimo sull'insieme compatto $\bar U$ sta su $\partial U$. Sia $|x| \le R$ su $\bar U$. Allora per $x \in \bar U$
$$ w(x) \le w_\varepsilon(x) \le \max_{\partial U} w_\varepsilon \le \max_{\partial U} w + \varepsilon R^2 . $$
Passa al limite per $\varepsilon \to 0$.
:::

::: proposition prop:plp-bound (Confronto, e una stima con una funzione quadratica) {lean="none: needs the weak maximum principle for the Laplacian on R^n, which Mathlib does not have"}
Sia $U$ limitato, aperto e non vuoto. Siano $u$ e $v$ di classe $C^2$ su $U$ e continue su $\bar U$.

1. Se $-\Delta u \le -\Delta v$ su $U$ e $u \le v$ su $\partial U$, allora $u \le v$ su $U$.
2. Sia $u$ soluzione dell'@eq:plp-dirichlet con $|f| \le F$ su $U$, e sia $U \subseteq \bar B(c, R)$. Allora per ogni $x \in U$
$$ |u(x)| \le \max_{\partial U} |g| + \frac{F}{2n} \big( R^2 - |x - c|^2 \big) . $$ {#eq:plp-bound}
:::

::: proof
*Parte 1.* Sia $w = u - v$. Allora $\Delta w \ge 0$ su $U$ e $w \le 0$ su $\partial U$. Per il @lem:plp-weak-maximum, $w \le 0$.

*Parte 2.* Sia $v(x)$ il secondo membro dell'@eq:plp-bound. Allora $-\Delta v = \frac{F}{2n} \cdot 2n = F$, quindi $-\Delta(\pm u) = \pm f \le -\Delta v$. Il bordo $\partial U$ sta in $\bar B(c, R)$, quindi $v \ge \max |g| \ge \pm u$ su $\partial U$. La parte 1 dà $\pm u \le v$.
:::

::: example ex:plp-square (Tra due funzioni quadratiche)
Sia $u$ soluzione di $-\Delta u = 1$ sul quadrato $Q = (0, 1)^2$, con $u = 0$ su $\partial Q$. Questa è l'altezza di una membrana con un carico costante. Sia $c = (\frac12, \frac12)$. Allora per ogni $x \in Q$
$$ \frac14 \Big( \frac14 - |x - c|^2 \Big) \le u(x) \le \frac14 \Big( \frac12 - |x - c|^2 \Big) . $$ {#eq:plp-square}
Il secondo membro viene dalla parte 2 della @prop:plp-bound, poiché $Q$ sta nella palla centrata in $c$ con $R^2 = \frac12$. Per il primo membro, prima $u \ge 0$ su $Q$, per la parte 1 con $0$ e $u$. La funzione $v = \frac14(\frac14 - |x - c|^2)$ risolve $-\Delta v = 1$, e vale $0$ sulla circonferenza di raggio $\frac12$ centrata in $c$, dove $u \ge 0$. Quindi $v \le u$ in questo disco, e fuori da esso $v \le 0 \le u$.

Nel centro, $0.0625 \le u(c) \le 0.125$. Le equazioni a cinque punti della @sec:plp-discrete danno $u(c) = 0.0737$.
:::

::: check chk:plp-maximum
1. Una funzione armonica su un insieme limitato e connesso $U$ è continua su $\bar U$, con $0 \le u \le 1$ su $\partial U$ ed entrambi i valori raggiunti. Può valere $u(x) = 1$ per qualche $x \in U$?
2. Due insiemi di dati al bordo differiscono al più di $0.01$. Di quanto possono differire le due funzioni armoniche in $U$?
3. Stima la soluzione di $-\Delta u = f$, $|f| \le 1$, con $u = 0$ sul bordo di un insieme di $\mathbb{R}^3$ che sta in una palla di raggio $1$.
:::
