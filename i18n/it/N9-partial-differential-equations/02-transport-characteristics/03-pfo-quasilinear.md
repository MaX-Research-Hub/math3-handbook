---
title: Equazioni quasilineari
source: content/N9-partial-differential-equations/02-transport-characteristics/03-pfo-quasilinear.md
source_hash: "dd0e1ad2"
translator: agent
reviewed_by: ""
---

Supponi che i coefficienti dipendano anche dalla funzione incognita. Un'equazione quasilineare del primo ordine (@def:pcl-order-linear) per $u(x)$ con $x \in \mathbb{R}^n$ è
$$ \sum_{i=1}^{n} a_i(x, u) \, u_{x_i} = c(x, u) . $$ {#eq:pfo-quasilinear}
Il tempo non ha qui un ruolo speciale; può essere una delle variabili $x_i$. Scrivi $a = (a_1, \dots, a_n)$. Supponi che $a$ e $c$ siano di classe $C^1$ su un aperto $W \subseteq \mathbb{R}^n \times \mathbb{R}$.

La direzione $a(x, u)$ non è nota prima che $u$ sia nota. Perciò seguiamo insieme il punto e il valore.

::: definition def:pfo-characteristic-system (Sistema caratteristico)
Il [sistema caratteristico]{.idx} dell'@eq:pfo-quasilinear è il sistema autonomo
$$ x' = a(x, z) , \qquad z' = c(x, z) $$ {#eq:pfo-system}
per $(x(s), z(s)) \in W$.
:::

::: lean def:pfo-characteristic-system
:::

::: lemma lem:pfo-graph (Le soluzioni sono fatte di caratteristiche)
Sia $u$ una soluzione $C^1$ dell'@eq:pfo-quasilinear su un aperto $N \subseteq \mathbb{R}^n$, e sia $x(s)$ una soluzione di $x' = a(x, u(x))$ in $N$. Allora $(x(s), u(x(s)))$ risolve il sistema caratteristico.
:::

::: proof
Sia $z(s) = u(x(s))$. Allora $x' = a(x, z)$, e $z' = \sum_i u_{x_i}(x) \, a_i(x, u(x)) = c(x, u(x)) = c(x, z)$.
:::

::: lean lem:pfo-graph
:::

Geometricamente, il vettore $(a, c)$ in $\mathbb{R}^{n+1}$ è tangente al grafico di $u$ in ciascuno dei suoi punti. Il grafico è una superficie tessuta dalle soluzioni del sistema. Per costruirla, prendi una curva di punti noti e lascia che il sistema la trasporti, come nella @fig:pfo-characteristics-3d.

::: figure fig:pfo-characteristics-3d {fig=n9-pfo-characteristics-3d width=0.8}
Il grafico della soluzione di $u_t + uu_x = 0$ con $u(x, 0) = \frac{1}{1 + x^2}$ per $0 \le t \le 1.2$. La curva spessa è la curva iniziale. Le linee sottili sono le caratteristiche: ognuna mantiene la propria altezza, e quelle più alte si muovono più velocemente in $x$.
:::

## Dati su una superficie

Siano dati i valori di $u$ su una superficie di dimensione $n - 1$. Descriviamola con un'applicazione $C^1$ $\gamma \colon V \to \mathbb{R}^n$ su un aperto $V \subseteq \mathbb{R}^{n-1}$, e i valori con una funzione $C^1$ $g \colon V \to \mathbb{R}$, con $(\gamma(y), g(y)) \in W$. Cerchiamo $u$ tale che
$$ u(\gamma(y)) = g(y) . $$ {#eq:pfo-data}
Per $n = 2$ questa è una curva con un parametro $y$.

::: definition def:pfo-noncharacteristic (Dati non caratteristici)
I dati $(\gamma, g)$ sono **non caratteristici** in $y_0 \in V$ per l'@eq:pfo-quasilinear se la matrice $n \times n$ con colonne
$$ \frac{\partial \gamma}{\partial y_1}(y_0) , \; \dots , \; \frac{\partial \gamma}{\partial y_{n-1}}(y_0) , \; a\big( \gamma(y_0), g(y_0) \big) $$
È invertibile.
:::

::: lean def:pfo-noncharacteristic
:::

Quindi le prime $n - 1$ colonne generano lo spazio tangente alla superficie, e la direzione $a$ ne esce. Il valore $g(y_0)$ fa parte della condizione, perché $a$ ne dipende. Per un'equazione lineare del primo ordine, una superficie che è caratteristica nel senso della @def:pcl-characteristic-surface è una superficie i cui spazi tangenti contengono tutti $a$.

La @fig:pfo-noncharacteristic mostra che cosa può andare storto per $u_x + \frac12 u_y = 0$, le cui soluzioni sono costanti sulle rette di pendenza $\frac12$. Una curva che attraversa queste rette assegna un valore a ciascuna di esse. Una curva che ne segue una assegna molti valori a una sola retta, e nessuno alle altre.

::: figure fig:pfo-noncharacteristic {fig=n9-pfo-noncharacteristic width=0.95}
Le rette caratteristiche di $u_x + \frac12 u_y = 0$. (a) La curva spessa attraversa ciascuna retta che incontra una sola volta, e in una direzione diversa dalla retta. Quindi i suoi valori determinano $u$ su queste rette. (b) La curva spessa è una delle rette. I suoi valori devono essere costanti, e non dicono niente su $u$ sulle altre rette.
:::

::: theorem thm:pfo-local (Esistenza e unicità locali) {lean="none: Mathlib has no method of characteristics for a quasilinear first-order equation"}
Sia $n \ge 2$, siano $a$ e $c$ di classe $C^1$ sull'aperto $W \subseteq \mathbb{R}^n \times \mathbb{R}$, e siano $\gamma \colon V \to \mathbb{R}^n$ e $g \colon V \to \mathbb{R}$ di classe $C^1$ sull'aperto $V \subseteq \mathbb{R}^{n-1}$, con $(\gamma(y), g(y)) \in W$ per $y \in V$. Supponi che i dati siano non caratteristici in $y_0 \in V$. Allora esistono un aperto $V_0 \subseteq V$ con $y_0 \in V_0$ e un aperto $N \subseteq \mathbb{R}^n$ con $\gamma(V_0) \subseteq N$ tali che una e una sola funzione $C^1$ $u \colon N \to \mathbb{R}$ soddisfa l'@eq:pfo-quasilinear in $N$, con $(x, u(x)) \in W$, e $u(\gamma(y)) = g(y)$ per ogni $y \in V_0$.
:::

::: proof
La dimostrazione ha quattro passi.

1. Risolvi il sistema caratteristico a partire da ciascun punto dei dati.
2. Dimostra che i punti $x$ così raggiunti riempiono un intorno, per il teorema della funzione inversa.
3. Definisci $u$ lì e verifica l'equazione.
4. Dimostra l'unicità seguendo le caratteristiche di una seconda soluzione.

Passo 1. Per $y \in V$ sia $s \mapsto (X(y, s), Z(y, s))$ la soluzione massimale dell'@eq:pfo-system con $X(y, 0) = \gamma(y)$ e $Z(y, 0) = g(y)$. Il flusso di un campo $C^1$ è di classe $C^1$ sul suo dominio aperto (@cor:dep-ck). Il punto iniziale $(\gamma(y), g(y))$ è una funzione $C^1$ di $y$. Perciò $X$ e $Z$ sono di classe $C^1$ su un aperto che contiene $V \times \{0\}$.

Passo 2. Poiché $X(y, 0) = \gamma(y)$ e $X_s = a(X, Z)$, la derivata di $X$ in $(y_0, 0)$ è la matrice della @def:pfo-noncharacteristic, che è invertibile. Per il @thm:inverse-function, $X$ manda un intorno aperto di $(y_0, 0)$ biunivocamente su un aperto, con inversa $C^1$. Questo aperto contiene un prodotto $B = V_0 \times (-\varepsilon, \varepsilon)$ con $V_0$ una palla aperta intorno a $y_0$. Sia $N = X(B)$. È aperto, poiché l'inversa è continua, e contiene $\gamma(V_0) = X(V_0 \times \{0\})$.

Passo 3. Per $x \in N$ sia $(y, s) \in B$ il punto tale che $X(y, s) = x$, e poni $u(x) = Z(y, s)$. Allora $u$ è di classe $C^1$, $(x, u(x)) \in W$, e $u(\gamma(y)) = Z(y, 0) = g(y)$ per $y \in V_0$. Deriva $u(X(y, s)) = Z(y, s)$ rispetto a $s$:
$$ \sum_i u_{x_i}(X) \, a_i(X, Z) = c(X, Z) , \qquad Z = u(X) . $$
Questa è l'@eq:pfo-quasilinear nel punto $X(y, s)$, e ogni punto di $N$ ha questa forma.

Passo 4. Sia $v$ una seconda soluzione con le proprietà del teorema. Fissa $y \in V_0$. Il campo $x \mapsto a(x, v(x))$ è di classe $C^1$ su $N$. Sia $x(s)$ la soluzione massimale di $x' = a(x, v(x))$ in $N$ con $x(0) = \gamma(y)$, sull'intervallo $J$. Per il @lem:pfo-graph, $(x(s), v(x(s)))$ risolve il sistema caratteristico, e per $s = 0$ coincide con $(\gamma(y), g(y))$. Per l'unicità (@lem:exu-uniqueness)
$$ x(s) = X(y, s) , \quad v(x(s)) = Z(y, s) \qquad \text{per } s \in J \cap (-\varepsilon, \varepsilon) . $$ {#eq:pfo-second}
Supponi che $J$ termini in un $s_1$ con $0 < s_1 < \varepsilon$. Per l'@eq:pfo-second, $x(s)$ resta per $0 \le s < s_1$ nell'insieme $X(\{y\} \times [0, s_1])$, un sottoinsieme compatto di $N$. Questo contraddice il @thm:exu-blowup. L'altro estremo si tratta nello stesso modo, quindi $J \supseteq (-\varepsilon, \varepsilon)$. Quindi $v(X(y, s)) = Z(y, s) = u(X(y, s))$ per ogni $(y, s) \in B$, cioè $v = u$ su $N$.
:::

La dimostrazione è anche il metodo: risolvi il sistema, risolvi $x = X(y, s)$ rispetto a $(y, s)$, e sostituisci il risultato in $Z$.

Il teorema è locale per due ragioni. Le curve possono uscire da $W$ o esplodere, e l'applicazione $X$ può smettere di essere biunivoca. La @sec:pfo-breaking studia il secondo caso.

::: example ex:pfo-euler (Funzioni omogenee)
Sia $k$ un numero reale, e considera
$$ xu_x + yu_y = ku , \qquad u(\cos \theta, \sin \theta) = g(\theta) , $$
nel piano private dell'origine, con $g$ di classe $C^1$ e di periodo $2\pi$. Il sistema caratteristico è $x' = x$, $y' = y$, $z' = kz$, con soluzione
$$ (x, y) = e^s (\cos \theta, \sin \theta) , \qquad z = e^{ks} g(\theta) . $$
I dati sono non caratteristici per ogni $\theta$, poiché la direzione $(x, y)$ è normale alla circonferenza. Qui $r = e^s$, quindi $u = r^k g(\theta)$ in coordinate polari. Queste sono le funzioni [[homogeneous-function|omogenee]] di grado $k$. Perciò l'equazione è l'identità di Eulero (@prop:euler-homogeneous), e le caratteristiche sono i raggi per l'origine. Il metodo dà subito l'identità e la sua inversa.
:::

::: example ex:pfo-implicit (Una soluzione implicita)
Sia $n = 1$ e considera $u_t + a(u)u_x = 0$ con $u(x, 0) = g(x)$, dove $a$ e $g$ sono di classe $C^1$ su $\mathbb{R}$. Nelle variabili $(x, t)$ la direzione è $(a(u), 1)$, e la curva dei dati è $\gamma(\xi) = (\xi, 0)$. Il determinante $\det \begin{pmatrix} 1 & a \\ 0 & 1 \end{pmatrix} = 1$ non è mai $0$, quindi i dati sono non caratteristici in ogni punto. Il sistema $x' = a(z)$, $t' = 1$, $z' = 0$ dà
$$ x = \xi + a(g(\xi)) t , \qquad u = g(\xi) . $$ {#eq:pfo-lines}
Poiché $\xi = x - a(u)t$, la soluzione soddisfa l'equazione implicita $u = g(x - a(u)t)$. Per $a(u) = u$ e $g(x) = x$ possiamo risolverla: $u = x - ut$, quindi $u = \frac{x}{1 + t}$. Per $g(x) = -x$ otteniamo $u = -\frac{x}{1 - t}$, che è una soluzione solo per $t < 1$.
:::

Supponi ora che i dati siano caratteristici in $y_0$, che le colonne $\partial\gamma/\partial y_j(y_0)$ siano indipendenti, e che esista una soluzione $C^1$ vicino a $\gamma(y_0)$. Allora $a = \sum_j \lambda_j \, \partial\gamma/\partial y_j$ in $y_0$ per alcuni numeri $\lambda_j$, e quindi
$$ c = \nabla u \cdot a = \sum_j \lambda_j \, \nabla u \cdot \frac{\partial \gamma}{\partial y_j} = \sum_j \lambda_j \frac{\partial g}{\partial y_j}(y_0) . $$
Questa è una condizione sui dati. Se non è soddisfatta, non esiste nessuna soluzione $C^1$. Se i dati sono caratteristici in ogni punto e la condizione è soddisfatta, possono esserci infinite soluzioni (@exr:pfo-characteristic-data).

::: check chk:pfo-quasilinear
1. Scrivi il sistema caratteristico di $u_x + uu_y = -u$, e risolvilo.
2. Per $yu_x + xu_y = 0$, in quali punti della retta $y = 1$ i dati sono non caratteristici? In quali punti della retta $y = x$?
3. Risolvi $u_x + u_y = u^2$ con $u(x, 0) = 1$. Dove esiste la soluzione?
:::
