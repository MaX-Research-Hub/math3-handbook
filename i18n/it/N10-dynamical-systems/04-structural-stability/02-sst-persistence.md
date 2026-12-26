---
title: Persistenza dei punti fissi iperbolici
source: content/N10-dynamical-systems/04-structural-stability/02-sst-persistence.md
source_hash: "a4a2f162"
translator: agent
reviewed_by: ""
---

Un punto fisso di $f$ è uno zero di $f(x) - x$. Se $Df(p) - I$ è invertibile nello zero $p$, cioè se $1$ non è un autovalore di $Df(p)$, una piccola variazione della funzione sposta un po' lo zero ma non lo distrugge. Questo è il teorema della funzione implicita. In questa sezione lo dimostriamo con una contrazione per un punto fisso iperbolico, e mostriamo che il punto resta iperbolico.

## I punti fissi si muovono in modo continuo

Sia $A$ una matrice $n \times n$ senza autovalori sulla circonferenza unitaria. Per $|z| = 1$ la matrice $A - zI$ è invertibile e $z \mapsto \lVert (A - zI)^{-1} \rVert$ è continua sulla circonferenza, quindi
$$ m(A) = \min_{|z| = 1} \frac{1}{\lVert (A - zI)^{-1} \rVert} > 0 . $$ {#eq:sst-margin}
Se $\lVert B - A \rVert < m(A)$ e $|z| = 1$, allora $B - zI = (A - zI)\big( I + (A - zI)^{-1}(B - A) \big)$, e il secondo fattore è invertibile per la serie di Neumann, poiché $\lVert (A - zI)^{-1}(B - A) \rVert < 1$. Quindi anche $B$ non ha autovalori sulla circonferenza unitaria. Sul segmento $A + t(B - A)$, $0 \le t \le 1$, nessun autovalore attraversa la circonferenza, e gli autovalori si muovono in modo continuo con $t$, quindi $B$ ha tanti autovalori dentro la circonferenza quanti ne ha $A$.

::: theorem thm:sst-persistence (Persistenza di un punto fisso iperbolico)
Sia $f$ un'applicazione di classe $C^1$ da un aperto $U \subseteq \mathbb{R}^n$ in $\mathbb{R}^n$ con un punto fisso iperbolico $p$, e siano $A = Df(p)$ e $L = (A - I)^{-1}$. Esistono $r > 0$ e $\varepsilon > 0$ con la seguente proprietà. Sia $B$ la palla chiusa di raggio $r$ centrata in $p$. Ogni applicazione $g \colon U \to \mathbb{R}^n$ di classe $C^1$ con $d_1(f, g) \le \varepsilon$ su $B$ ha uno e un solo punto fisso $p_g$ in $B$. Questo punto è iperbolico, $Dg(p_g)$ ha tanti autovalori dentro la circonferenza unitaria quanti ne ha $A$, e
$$ \lVert p_g - p \rVert \le 2 \lVert L \rVert \, d_1(f, g) . $$ {#eq:sst-move}
:::

::: proof
La matrice $A - I$ è invertibile, poiché $1$ non è un autovalore di $A$. Sia $\eta = \min\big( 1/(4\lVert L \rVert), \, m(A)/3 \big)$. Scegli $r$ tale che $B \subseteq U$ e $\lVert Df(x) - A \rVert \le \eta$ per $x \in B$: è possibile, poiché $Df$ è continua. Sia $\varepsilon = \min\big( \eta, \, r/(2\lVert L \rVert) \big)$ e $\delta = d_1(f, g) \le \varepsilon$. Un punto fisso di $g$ è un punto fisso di
$$ \Phi(x) = x - L\big( g(x) - x \big) , $$
poiché $L$ è invertibile. La sua derivata è $D\Phi(x) = I - L(Dg(x) - I) = L\big( (A - I) - (Dg(x) - I) \big) = L(A - Dg(x))$. Per $x \in B$,
$$ \lVert A - Dg(x) \rVert \le \lVert A - Df(x) \rVert + \lVert Df(x) - Dg(x) \rVert \le \eta + \delta \le \frac{1}{2\lVert L \rVert} , $$
quindi $\lVert D\Phi(x) \rVert \le \frac12$. La palla è convessa, quindi $\Phi$ ha costante di Lipschitz $\frac12$ su $B$. Poiché $f(p) = p$, $\Phi(p) - p = -L(g(p) - f(p))$, di norma al più $\lVert L \rVert \delta$. Quindi per $x \in B$,
$$ \lVert \Phi(x) - p \rVert \le \lVert \Phi(x) - \Phi(p) \rVert + \lVert \Phi(p) - p \rVert \le \frac r2 + \lVert L \rVert \varepsilon \le r , $$
e $\Phi$ manda l'insieme completo $B$ in sé. Per il @thm:cmap-banach $\Phi$ ha uno e un solo punto fisso $p_g$ in $B$. La stessa stima con $x = p_g$ dà $\lVert p_g - p \rVert \le \frac12 \lVert p_g - p \rVert + \lVert L \rVert \delta$, che è l'@eq:sst-move. Infine $\lVert Dg(p_g) - A \rVert \le \eta + \delta \le 2m(A)/3 < m(A)$, quindi per l'osservazione precedente al teorema $Dg(p_g)$ è iperbolico con tanti autovalori dentro la circonferenza quanti ne ha $A$.
:::

In particolare un pozzo resta un pozzo e una sella resta una sella con le stesse dimensioni, e il punto fisso dipende in modo continuo da $g$. La dimostrazione dà anche un algoritmo: itera $\Phi$ a partire da $p$, e la distanza si dimezza almeno a ogni passo.

Per una famiglia di applicazioni il teorema della funzione implicita dice di più. Sia $f_\mu(x)$ di classe $C^1$ in $(\mu, x) \in \mathbb{R} \times U$, e sia $p_0$ un punto fisso di $f_{\mu_0}$ tale che $1$ non sia un autovalore di $D_x f_{\mu_0}(p_0)$. Applica il @thm:bder-implicit-function a $F(\mu, x) = f_\mu(x) - x$, la cui derivata in $x$ è invertibile in $(\mu_0, p_0)$. Vicino a $\mu_0$ i punti fissi di $f_\mu$ vicini a $p_0$ formano una curva $p(\mu)$ di classe $C^1$, e la derivata di $f_\mu(p(\mu)) = p(\mu)$ dà
$$ p'(\mu) = -\big( D_x f_\mu(p(\mu)) - I \big)^{-1} \, \partial_\mu f_\mu(p(\mu)) . $$ {#eq:sst-branch}
La formula non vale dove $D_x f_\mu - I$ è singolare. Lì i punti fissi possono scontrarsi e scomparire, come nell'esempio seguente.

::: example ex:sst-fold-family (Una famiglia con due pieghe)
Sia $f_\mu(x) = x + 0.2(\mu + x - x^3)$ su $\mathbb{R}$. I suoi punti fissi sono le soluzioni di $\mu = x^3 - x$, e $f_\mu'(x) = 1 + 0.2(1 - 3x^2)$. Un punto fisso con $|x| < \sqrt{11/3}$, cioè con $|\mu| < 5.1$, è iperbolico tranne che per $x = \pm 1/\sqrt3$, dove $\mu = \mp 2/(3\sqrt3) = \mp 0.385$. Per $x = \pm\sqrt{11/3}$ la derivata vale $-1$. Per $|\mu| < 0.385$ ci sono tre punti fissi, i due esterni attrattivi e quello centrale repulsivo. Per $|\mu| > 0.385$ ce n'è uno. Lungo ogni ramo l'@eq:sst-branch dà $p'(\mu) = 1/(3p^2 - 1)$, che tende a infinito nelle pieghe (@exr:sst-persistence-family).
:::

La @fig:sst-persistence disegna i punti fissi nel piano $(\mu, x)$. in una piega un punto fisso attrattivo e uno repulsivo si incontrano e, per $\mu$ oltre la piega, entrambi scompaiono.

::: figure fig:sst-persistence {fig=n10-sst-persistence width=0.65}
I punti fissi di $f_\mu(x) = x + 0.2(\mu + x - x^3)$ in funzione di $\mu$, cioè la cubica $\mu = x^3 - x$: attrattivi (in colore) e repulsivi (a tratti). Il programma segue i rami in $\mu$ con la contrazione del @thm:sst-persistence e verifica che stiano sulla cubica. I punti si muovono in modo continuo finché sono iperbolici, e si scontrano nelle due pieghe $\mu = \pm 0.385$ (punti vuoti, con verticali tratteggiate), dove $f_\mu'(x) = 1$.
:::

Il teorema vale anche per un punto periodico iperbolico $p$ di periodo minimo $k$, che è un punto fisso iperbolico di $f^k$ (@def:hgr-hyperbolic-fixed-point). Se $g$ è vicina a $f$ nella distanza $C^1$ in un intorno dell'orbita di $p$, allora anche $g^k$ è vicina a $f^k$ nella distanza $C^1$ vicino a $p$ (@exr:sst-periodic-persistence). Quindi $g$ ha un punto periodico iperbolico vicino a $p$ il cui periodo divide $k$. Il suo periodo minimo è $k$ quando $g$ è abbastanza vicina, poiché i punti della sua orbita stanno vicino ai $k$ punti distinti dell'orbita di $p$.

## Diffeomorfismi di un intervallo

Su un intervallo la dinamica di un'applicazione crescente è determinata dai suoi punti fissi. Tra due punti fissi vicini ogni orbita si muove in una sola direzione, verso uno di essi.

::: lemma lem:sst-fundamental-domain (Nessun punto fisso all'interno)
Sia $f$ un omeomorfismo crescente di $[a, b]$ e $g$ uno di $[c, d]$, con $f(x) > x$ per $a < x < b$ e $g(y) > y$ per $c < y < d$. Esiste allora un omeomorfismo crescente $h$ di $[a, b]$ su $[c, d]$ con $h \circ f = g \circ h$. Lo stesso vale se $f(x) < x$ e $g(y) < y$ all'interno degli intervalli.
:::

::: proof
Fissa $x_0$ in $(a, b)$ e poni $x_k = f^k(x_0)$ per $k \in \mathbb{Z}$. La successione è crescente. Il suo limite per $k \to \infty$ è un punto fisso di $f$ in $(x_0, b]$, quindi è $b$, e similmente $x_k \to a$ per $k \to -\infty$. Gli intervalli $I_k = [x_k, x_{k+1})$ coprono quindi $(a, b)$ senza sovrapposizioni. Ragiona allo stesso modo per $g$ con i punti $y_k = g^k(y_0)$ per un $y_0$ in $(c, d)$; tendono a $d$ e a $c$. Sia $h_0$ un omeomorfismo crescente di $[x_0, x_1]$ su $[y_0, y_1]$, per esempio quello lineare. Definisci
$$ h(x) = g^k\big( h_0( f^{-k}(x) ) \big) \quad \text{per } x \in I_k , \qquad h(a) = c , \quad h(b) = d . $$
Su $I_k$, $h$ è un omeomorfismo crescente su $[y_k, y_{k+1})$, e i pezzi si incollano: al crescere di $x$ verso $x_{k+1}$ in $I_k$, $h(x) \to g^k(h_0(x_1)) = y_{k+1} = h(x_{k+1})$. Quindi $h$ è una biiezione crescente di $[a, b]$ su $[c, d]$, quindi un omeomorfismo. Per $x \in I_k$ vale $f(x) \in I_{k+1}$, e
$$ h(f(x)) = g^{k+1}\big( h_0( f^{-k-1}(f(x)) ) \big) = g\big( g^k( h_0( f^{-k}(x) ) ) \big) = g(h(x)) . $$
Il secondo caso è il primo con $f^{-1}$ e $g^{-1}$.
:::

La dimostrazione mostra quanta libertà c'è in una coniugazione: $h_0$ sul dominio fondamentale $[x_0, f(x_0)]$ è arbitrario. Quindi $h$ può non essere derivabile in $a$ e $b$, anche quando $f$ e $g$ sono lisce.

::: theorem thm:sst-interval (Diffeomorfismi stabili di un intervallo)
Sia $f$ un diffeomorfismo crescente di classe $C^1$ di $[0, 1]$ con tutti i punti fissi iperbolici, cioè $f'(p) \ne 1$ in ogni punto fisso $p$. Allora $f$ è strutturalmente stabile.
:::

::: proof
Gli estremi $0$ e $1$ sono fissi. Un punto fisso iperbolico è isolato, quindi per compattezza sono in numero finito, $0 = p_0 < p_1 < \cdots < p_m = 1$. Su ogni $(p_{i-1}, p_i)$ la funzione $f(x) - x$ non ha zeri, quindi ha segno costante $s_i$. Poiché $f'(p_i) \ne 1$, la funzione $f(x) - x$ cambia segno in ogni $p_i$ interno, quindi i segni si alternano.

Scegli $r > 0$ minore di metà delle distanze tra i $p_i$, con $|f'(x) - 1| \ge c_1 > 0$ su ogni $J_i = [p_i - r, p_i + r] \cap [0, 1]$. Fuori dall'unione dei $J_i$ vale $|f(x) - x| \ge c_2 > 0$ per compattezza. Sia $g$ un diffeomorfismo crescente di $[0, 1]$ con $d_1(f, g) < \varepsilon = \min(c_1, c_2, c_1 r)$. Ogni applicazione $g$ di classe $C^1$ con $d_1(f, g) < \min_{[0, 1]} f'$ ha $g' > 0$, quindi vicino a $f$ la condizione che $g$ sia crescente vale da sola. Allora $g(x) - x$ non ha zeri fuori dai $J_i$, con lo stesso segno di $f(x) - x$. Su $J_i$ la sua derivata $g' - 1$ ha il segno di $f' - 1$ e non si annulla, quindi $g(x) - x$ è strettamente monotona e ha lì al più uno zero. Agli estremi di $J_i$ interni a $(0, 1)$ vale $|f(x) - x| \ge c_1 r \ge \varepsilon > |g(x) - f(x)|$, quindi $g(x) - x$ ha lì il segno di $f(x) - x$, che cambia attraverso $J_i$. Quindi $g$ ha uno e un solo punto fisso $q_i$ in ogni $J_i$, con $q_0 = 0$ e $q_m = 1$, e $g(x) - x$ ha il segno $s_i$ su $(q_{i-1}, q_i)$.

Per il @lem:sst-fundamental-domain, applicato a $f$ su $[p_{i-1}, p_i]$ e a $g$ su $[q_{i-1}, q_i]$, esiste un omeomorfismo crescente $h_i$ di $[p_{i-1}, p_i]$ su $[q_{i-1}, q_i]$ con $h_i \circ f = g \circ h_i$. Le applicazioni $h_i$ coincidono negli estremi comuni, poiché tutte mandano $p_i$ in $q_i$. Insieme formano un omeomorfismo $h$ di $[0, 1]$ con $h \circ f = g \circ h$.
:::

La condizione non si può eliminare. Vicino a un punto fisso con $f'(p) = 1$, una piccola variazione di $f$ può creare punti fissi o distruggerli (@exr:sst-cubic, @exr:sst-linear-line).

::: check chk:sst-persistence
1. Per $f(x) = 2x$ e $g(x) = 2x + \delta \cos x$, stima il punto fisso di $g$ vicino a $0$ con l'@eq:sst-move e confrontalo con un passo dell'iterazione di $\Phi$ a partire da $0$.
2. Nell'@ex:sst-fold-family, quanti punti fissi ha $f_{0.2}$ e quali di essi attraggono?
3. Perché la dimostrazione del @thm:sst-interval richiede $\varepsilon \le c_1 r$ e non solo $\varepsilon \le c_1$?
:::
