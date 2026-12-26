---
title: Soluzioni
source: content/N9-partial-differential-equations/04-green-poisson/solutions.md
source_hash: "496ef2ad"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:pgn-opening
1. $n(n - 2)\omega_n = 4 \cdot 2 \cdot \frac{\pi^2}{2} = 4\pi^2$, quindi $\Phi(x) = \frac{1}{4\pi^2 |x|^2}$.
2. L'area della sfera piccola è dell'ordine di $\varepsilon^{n-1}$. Nel passo 2 la funzione integranda ha l'ordine di $\Phi$, cioè $\varepsilon^{2-n}$ (o $|\log\varepsilon|$), e il prodotto tende a $0$. Nel passo 4 ha l'ordine di $\nabla\Phi$, cioè $\varepsilon^{1-n}$, e il prodotto non tende a $0$.
3. Ogni carica aggiunge il proprio valore, ovunque si trovi nella palla. Il flusso è $2 - 1 = 1$.
:::

::: answer chk:pgn-representation
1. Con $v = 1$ ottieni $\int_U \Delta u \, dx = \int_{\partial U} \partial_\nu u \, dS$. Quindi $-\int_U f \, dx = \int_{\partial U} h \, dS$: il calore generato in $U$ esce attraverso il bordo.
2. Sulla sfera $\Phi(y - x)$ è una costante $c$, e $\int \partial_\nu u \, dS = \int_{B(x, r)} \Delta u \, dy = 0$. Inoltre $-\partial_\nu\Phi = \frac{1}{n\omega_n r^{n-1}}$. Quindi l'@eq:pgn-representation dice che $u(x)$ è la media di $u$ sulla sfera.
3. $G_2 \ge G_1$. Come funzione di $y$, $G_2 - G_1$ è una differenza di due funzioni $h_x$. Quindi è armonica su $U_1$ e continua su $\bar U_1$. Su $\partial U_1$ vale $G_2 \ge 0$. Il principio del massimo dà $G_2 - G_1 \ge 0$ su $U_1$.
:::

::: answer chk:pgn-half-space
1. La densità è $-P(x, y) = -\frac{2a}{4\pi|x - y|^3}$. Il suo valore assoluto è massimo nel punto del piano sotto la carica, dove $|x - y| = a$. Lì vale $-\frac{1}{2\pi a^2}$.
2. $\frac1\pi \int_{-x_2}^{x_2} \frac{x_2}{y^2 + x_2^2} \, dy = \frac2\pi \arctan 1 = \frac12$.
3. Sia $\varepsilon > 0$ e scegli $A$ tale che $|g(y)| \le \varepsilon$ per $|y| \ge A$. La parte dell'integrale su $|y| \ge A$ è al più $\varepsilon$, poiché la massa è $1$. Per $x = (0, x_n)$ vale $P(x, y) \le \frac{2}{n\omega_n x_n^{n-1}}$. Quindi la parte su $|y| < A$ tende a $0$ al crescere di $x_n$.
:::

::: answer chk:pgn-ball
1. $\tilde x = (0, 0, 2)$ e il rapporto deve essere $|x| = \frac12$. Per il polo nord le distanze sono $\frac12$ e $1$. Per $(1, 0, 0)$ sono $\frac{\sqrt5}{2}$ e $\sqrt5$.
2. Nel passo 4. Serve a far tendere il nucleo a $0$ in tutti i punti $y$ che non sono vicini a $x_0$. Serve anche nel passo 1, poiché $|x - y|^{-n}$ da solo non è armonica.
3. È $x_1$. La funzione $x_1$ è armonica con valori al bordo $y_1$ e la soluzione è unica.
:::

::: answer chk:pgn-consequences
1. Tra $\frac29$ e $6$, per l'@eq:pgn-harnack con $R = 2$ e $\rho = 1$.
2. Per la @prop:pgn-reflection, $v$ si prolunga a una funzione armonica $V$ su $\mathbb{R}^n$ con $|V(x)| \le 1 + |x|$. Per la parte 2 del @cor:plp-liouville è affine. È $0$ sul piano $x_n = 0$, quindi $v = c \, x_n$ con una costante $c$, $|c| \le 1$.
3. La trasformata di Kelvin di $x_3$ è $\frac{x_3}{|x|^3}$. Ha i valori giusti per $|x| = 1$ e tende a $0$.
:::

::: answer chk:pgn-perron
1. Nel passo 1 il massimo rende la successione $v_k$ crescente. Nel passo 2 dà un elemento di $S_g$ che sta sopra sia $V_k$ sia $w$.
2. Le funzioni armoniche sono quelle affini, e le funzioni subarmoniche sono quelle convesse. La più grande funzione convessa con $v(0) \le g(0)$ e $v(1) \le g(1)$ è il segmento $u_g(x) = (1 - x) g(0) + x \, g(1)$.
3. La palla $B(0, 1)$ non interseca la corona e $x_0$ appartiene al suo bordo. Quindi $a = 0$ e $R = 1$ è una scelta possibile.
:::

::: answer chk:pgn-irregular
1. Di nuovo $0$. Per il principio del massimo $u_g \le 0$. Per $\varepsilon > 0$ la funzione $\max\big( {-1}, -\varepsilon ( \frac{1}{|x|} - 1 ) \big)$, con valore $-1$ in $0$, appartiene a $S_g$. Per $\varepsilon \to 0$ tende a $0$ in ogni $x \in U$.
2. Sì, la costante $0$. L'esempio mostra che ogni $v \in S_g$ è al più $0$ su $U$, e per continuità anche nel punto $0$.
3. I punti $t e_1$ con $0 \le t < 1$ non sono regolari: vicino a un punto di questo tipo il complementare di $U$ è una parte del segmento, quindi tutti i termini della serie da un certo punto in poi sono $0$. L'estremo $e_1$ appartiene alla sfera unitaria. Lì $U$ ha una palla esterna, e il punto è regolare.
:::

::: answer chk:pgn-computing
1. Il risultato esatto è $1$. Quindi la regola è troppo grossolana per questo $x$, che deve trovarsi vicino alla sfera. Tutti i risultati per questo $x$ e $m$ sono inutili.
2. In una carica $\Phi(x - s_j)$ è infinita, quindi $v$ non sarebbe armonica su $U$ e continua su $\bar U$. Allora il principio del massimo non si applica a $v - u$.
3. Se il massimo fosse stato calcolato su tutto $\partial U$, l'errore al centro è al più $2 \cdot 10^{-6}$. Un massimo su molti punti rende questo solo plausibile.
:::

::: answer chk:pgn-p4-link
1. La probabilità è la funzione armonica che vale $1$ per $|x| = 1$ e $0$ per $|x| = 2$. Questa è $\frac{2}{|x|} - 1$.
2. È $\int G(x, y) \, dy$, quindi $-\Delta u = 1$ sulla palla e $u = 0$ sulla sfera. Perciò $u = \frac16 (1 - |x|^2)$ e $u(0) = \frac16$.
:::

## Esercizi

::: solution exr:pgn-harmonic
Sia $\delta_{ij}$ uguale a $1$ per $i = j$ e a $0$ altrimenti. Da $\partial_i \Phi = -\frac{1}{n\omega_n} x_i |x|^{-n}$ e $\partial_j |x|^{-n} = -n x_j |x|^{-n-2}$ si ottiene
$$ \partial_j \partial_i \Phi(x) = -\frac{1}{n\omega_n} \Big( \frac{\delta_{ij}}{|x|^n} - \frac{n x_i x_j}{|x|^{n+2}} \Big) . $$
Poni $j = i$ e somma. La somma dei $\delta_{ii}$ è $n$ e la somma dei $x_i^2$ è $|x|^2$. Quindi $\Delta\Phi = -\frac{1}{n\omega_n} \big( n|x|^{-n} - n|x|^{-n} \big) = 0$.
:::

::: solution exr:pgn-cube-flux
Sulla sfera $\nabla\Phi \cdot \frac{x}{r} = -\frac{1}{n\omega_n r^{n-1}}$ e l'area è $n\omega_n r^{n-1}$. Il prodotto è $-1$.

Togli la palla $\bar B(0, \frac12)$ dal cubo. Sul resto $\nabla\Phi$ ha divergenza $0$. Per il teorema della divergenza il flusso uscente dal cubo è uguale al flusso uscente dalla sfera, quindi vale $-1$. Le sei facce si scambiano tra loro per rotazioni e riflessioni che non cambiano $\Phi$. Quindi il flusso uscente da una faccia è $-\frac16$.
:::

::: solution exr:pgn-quarter-plane
1. Per $y_2 = 0$ il punto $y$ ha la stessa distanza da $(a, b)$ e $(a, -b)$, e la stessa distanza da $(-a, b)$ e $(-a, -b)$. Quindi il quoziente è $1$ e il logaritmo è $0$. Per $y_1 = 0$ le coppie sono $(a, b), (-a, b)$ e $(a, -b), (-a, -b)$.
2. L'angolo polare $\theta$ è armonico nel quarto di piano, come parte immaginaria del logaritmo. È $0$ sul lato $x_2 = 0$ e $\frac\pi2$ sul lato $x_1 = 0$. Quindi $u = 1 - \frac{2\theta}{\pi}$ è limitata e assume i valori giusti. In $(\sqrt3, 1)$ l'angolo è $\frac\pi6$, e $u = \frac23$.
:::

::: solution exr:pgn-center
$K(0, y) = \frac{r^2}{n\omega_n r \cdot r^n} = \frac{1}{n\omega_n r^{n-1}}$, che è $1$ diviso per l'area della sfera. Quindi la formula di Poisson in $x = 0$ è la proprietà del valor medio. Se $x \ne 0$, allora $|x - y|$ dipende da $y$, e così pure $K(x, y)$. Quindi solo $x = 0$ ha questa proprietà.
:::

::: solution exr:pgn-shell
Come nell'@ex:pgn-uniform-ball, il guscio sottile di raggio $s$ aggiunge $\frac{s^2}{\max(s, |x|)} \, ds$. Con $\rho = |x|$:

- Per $\rho \le a$, $u = \int_a^b s \, ds = \frac{b^2 - a^2}{2}$.
- Per $a \le \rho \le b$, $u = \int_a^\rho \frac{s^2}{\rho} \, ds + \int_\rho^b s \, ds = \frac{b^2}{2} - \frac{\rho^2}{6} - \frac{a^3}{3\rho}$.
- Per $\rho \ge b$, $u = \int_a^b \frac{s^2}{\rho} \, ds = \frac{b^3 - a^3}{3\rho}$.

Il potenziale è costante nella cavità, quindi il campo è $0$ lì. Tra i raggi il campo è $-u' = \frac{\rho}{3} - \frac{a^3}{3\rho^2}$, che cresce. All'esterno è $\frac{b^3 - a^3}{3\rho^2}$, che decresce. Quindi è massimo sulla superficie esterna $\rho = b$.
:::

::: solution exr:pgn-symmetry
*Parte 1.* Per ogni $x$ la funzione $h_x$ risolve un problema di Dirichlet e per il @cor:plp-uniqueness c'è una sola soluzione.

*Parte 2.* Fissa $x$ e poni $v(y) = G(x, y)$. Per $y \to x$, $\Phi(y - x) \to \infty$ e $h_x$ è limitata, quindi $v \to \infty$. Quindi $v > 0$ su $\bar B(x, \varepsilon) \setminus \{x\}$ per $\varepsilon$ abbastanza piccolo. Su $U \setminus \bar B(x, \varepsilon)$ la funzione $v$ è armonica. È continua sulla chiusura e sul bordo vale $0$ oppure è positiva. Il principio del massimo dà $v \ge 0$.

Ora supponi che $U$ sia connesso. Allora anche $U \setminus \{x\}$ è connesso, poiché $n \ge 2$. Supponi che $v(y) = 0$ per qualche $y \ne x$ in $U$. Allora la funzione armonica $v \ge 0$ ha un minimo in $y$. Per il @thm:plp-strong-maximum applicato a $-v$, è identicamente $0$ su $U \setminus \{x\}$. Ma $v > 0$ in un intorno di $x$.

*Parte 3.* Sia $x \ne y$, $v = G(x, \cdot)$ e $w = G(y, \cdot)$. Sia $\varepsilon$ abbastanza piccolo che le palle chiuse di raggio $\varepsilon$ attorno a $x$ e $y$ siano disgiunte e contenute in $U$. Sia $V_\varepsilon$ l'insieme $U$ privato di queste palle. Intorno a $\bar V_\varepsilon$ entrambe le funzioni sono di classe $C^2$, e su $V_\varepsilon$ sono armoniche. Su $\partial U$ entrambe valgono $0$. Quindi la seconda identità su $V_\varepsilon$ dà
$$ 0 = \int_{\partial B(x, \varepsilon)} (v \, \partial_\nu w - w \, \partial_\nu v) \, dS + \int_{\partial B(y, \varepsilon)} (v \, \partial_\nu w - w \, \partial_\nu v) \, dS , $$
dove $\nu$ è orientata verso l'interno delle palle. Intorno a $x$ la funzione $w$ è di classe $C^2$, e $v = \Phi(\cdot - x) - h_x$. Come nel passo 2 della dimostrazione del @thm:pgn-representation, il primo integrale tende a $-w(x)$ per $\varepsilon \to 0$. La parte con $h_x$ tende a $0$, poiché il suo integrando è limitato. Sulla seconda sfera $v$ e $w$ si scambiano i ruoli, e l'integrale tende a $+v(y)$. Quindi $v(y) = w(x)$, cioè $G(x, y) = G(y, x)$.
:::

::: solution exr:pgn-harnack-three
Sia prima $u$ armonica su un aperto contenente la palla chiusa. Per $|x| = \frac12$ e $|y| = 1$ la distanza è compresa tra $\frac12$ e $\frac32$. Quindi
$$ 4\pi K(x, y) = \frac{3/4}{|x - y|^3} \quad \text{è compresa tra} \quad \frac{3/4}{27/8} = \frac29 \quad \text{e} \quad \frac{3/4}{1/8} = 6 . $$
Moltiplica per $u(y) \ge 0$ e prendi la media sulla sfera, che dà $u(0)$ per il fattore $1$. In generale applica la @prop:pgn-harnack, la cui dimostrazione usa palle più piccole e un limite.

Sia $u(x) = \frac{1 - |x|^2}{|x - e_1|^3}$, che è $4\pi K(x, e_1)$. È positiva e armonica con $u(0) = 1$. In $\frac12 e_1$ vale $\frac{3/4}{1/8} = 6$, mentre in $-\frac12 e_1$ vale $\frac{3/4}{27/8} = \frac29$.
:::

::: solution exr:pgn-half-ball
1. Sia $g(y) = u(y)$ per $|y| = 1$, $y_n \ge 0$, e $g(y) = -u(y^*)$ per $y_n < 0$. Poiché $u = 0$ per $y_n = 0$, $g$ è continua. Sia $V$ il suo integrale di Poisson. Vale $|x^* - y| = |x - y^*|$, e la riflessione non cambia $dS$. Quindi
$$ V(x^*) = \int K(x^*, y) g(y) \, dS(y) = \int K(x, y^*) g(y) \, dS(y) = \int K(x, y) g(y^*) \, dS(y) = -V(x) . $$
   Quindi $V = 0$ per $x_n = 0$. Sul bordo di $B^+$ le funzioni $V$ e $u$ coincidono. Per l'unicità $V = u$ su $B^+$, e $V$ è il prolungamento.
2. La funzione $V$ è armonica sulla palla, e $V = \partial_n V = 0$ per $x_n = 0$. Mostriamo che tutte le derivate di $V$ sono nulle nei punti con $x_n = 0$. Le derivate nelle direzioni $e_1, \dots, e_{n-1}$ di $V$ e di $\partial_n V$ sono nulle lì. Una derivata con almeno due fattori $\partial_n$ si riduce a queste con $\partial_n^2 V = -(\partial_1^2 + \dots + \partial_{n-1}^2) V$, usata più volte. Quindi la serie di Taylor di $V$ in $0$ è nulla. Per la @prop:plp-analytic e l'osservazione che la segue, $V = 0$ sulla palla.
:::

::: solution exr:pgn-half-ball-green
Sia $G$ la funzione di Green della palla (@eq:pgn-ball-green), con $r = 1$. Dimostriamo che $G^+(x, y) = G(x, y) - G(x^*, y)$ per $x \in B^+$.

Come funzione di $y$, $G(x^*, y)$ è armonica su $B^+$ e continua su $\bar B^+$, poiché il suo polo $x^*$ sta sotto il piano. Quindi $G^+ = \Phi(y - x) - h(y)$ con $h$ continua su $\bar B^+$ e armonica su $B^+$. Per $|y| = 1$ entrambi i termini sono $0$. Se $y_n = 0$ vale $y = y^*$. La formula di $G$ contiene solo distanze, quindi $G(x^*, y) = G(x, y^*) = G(x, y)$. Così $G^+ = 0$ su tutto il bordo di $B^+$ e per unicità è la funzione di Green.

Per $n = 3$ ci sono quattro cariche: $1$ in $x$, $-\frac{1}{|x|}$ in $\tilde x = \frac{x}{|x|^2}$, $-1$ in $x^*$ e $+\frac{1}{|x|}$ nel riflesso di $\tilde x$.
:::

::: solution exr:pgn-kelvin
Sia $\rho = |x|$. Allora $J_{ij} = \partial_j \sigma_i = \rho^{-2} \big( \delta_{ij} - \frac{2 x_i x_j}{\rho^2} \big)$, con $\delta_{ij}$ uguale a $1$ per $i = j$ e $0$ altrimenti. La matrice tra parentesi è una riflessione, quindi $J$ è simmetrica e $J J^{\mathsf T} = \rho^{-4} I$. Il laplaciano radiale (@eq:plp-radial-laplacian) dà $\Delta \rho^{-2} = (-2)(n - 4) \rho^{-4}$. Quindi
$$ \Delta \sigma_i = x_i \, \Delta \rho^{-2} + 2 \, \partial_i \rho^{-2} = \big( {-2(n - 4)} - 4 \big) x_i \rho^{-4} = (4 - 2n) \, x_i \rho^{-4} . $$

Sia $w(x) = u(\sigma(x))$ e indichiamo con $\nabla u$ e $\Delta u$ i valori in $\sigma(x)$. La regola della catena dà
$$ \Delta w = \sum_{i, j} (J J^{\mathsf T})_{ij} \, \partial_i \partial_j u + \nabla u \cdot \Delta\sigma = \rho^{-4} \Delta u + (4 - 2n) \rho^{-4} \, x \cdot \nabla u , $$
$$ x \cdot \nabla w = (J x) \cdot \nabla u = -\rho^{-2} \, x \cdot \nabla u . $$
La funzione $\rho^{2-n}$ è armonica, con gradiente $(2 - n) \rho^{-n} x$. Quindi
$$ \Delta(\rho^{2-n} w) = \rho^{2-n} \Delta w + 2 (2 - n) \rho^{-n} \, x \cdot \nabla w = \rho^{-n-2} \Delta u + \big( (4 - 2n) - 2(2 - n) \big) \rho^{-n-2} \, x \cdot \nabla u . $$
L'ultima parentesi vale $0$, e questa è l'@eq:pgn-kelvin-laplacian. Il fattore $\rho^{-n-2}$ non è mai $0$ e $\sigma$ manda $U^\circ$ su $U$. Quindi $\mathcal{K}u$ è armonica se e solo se lo è $u$.

Infine $\sigma(\sigma(x)) = x$ e $|\sigma(x)| = \frac1\rho$. Quindi $\mathcal{K}(\mathcal{K}u)(x) = \rho^{2-n} \cdot \rho^{n-2} \, u(x) = u(x)$.
:::

::: solution exr:pgn-half-space
*È armonica.* Per l'@eq:pgn-gradient, $P(x, y) = -2 \, \partial_n \Phi(x - y)$ per $y$ nel piano. Una derivata di una funzione armonica è armonica, quindi $P$ è armonica in $x$. Sia $x$ contenuto in una palla chiusa $\bar B \subset \mathbb{R}^n_+$. Lì $P$ e le sue derivate prime e seconde in $x$ sono in valore assoluto al più $C (1 + |y|)^{-n}$, con una costante $C$ che dipende da $\bar B$. Questa funzione è integrabile su $\mathbb{R}^{n-1}$ e $g$ è limitata. Per il @thm:mct-parameter-derivative possiamo derivare due volte sotto il segno di integrale, quindi $\Delta u = 0$.

*È limitata.* Il nucleo $P > 0$ ha integrale $1$ per l'@eq:pgn-half-space-mass. Quindi $|u| \le \sup|g|$.

*Valori al bordo.* Sia $M = \sup |g|$, $y_0 \in \mathbb{R}^{n-1}$ e $\varepsilon > 0$. Scegli $\delta$ tale che $|g(y) - g(y_0)| \le \varepsilon$ per $|y - y_0| < \delta$. Sia $|x - (y_0, 0)| < \frac\delta2$. Per $|y - y_0| \ge \delta$ vale $|x - y| \ge |y - y_0| - \frac\delta2 \ge \frac12 |y - y_0|$. Quindi
$$ |u(x) - g(y_0)| \le \varepsilon + 2M \cdot \frac{2 x_n}{n\omega_n} \int_{|y - y_0| \ge \delta} \frac{2^n \, dy}{|y - y_0|^n} . $$
L'ultimo integrale è finito, poiché l'esponente $n$ è maggiore della dimensione $n - 1$. Il secondo membro tende a $\varepsilon$ per $x_n \to 0$.

*Unicità.* Sia $w$ la differenza di due soluzioni limitate, con $w = 0$ sul piano. Per la @prop:pgn-reflection con $W = \mathbb{R}^n$ si prolunga a una funzione armonica su $\mathbb{R}^n$, e il prolungamento è limitato. Per il @cor:plp-liouville è costante, e la costante è $0$.
:::

::: solution exr:pgn-exterior-ball
1. Questa è la parte 2 dell'@exr:plp-exterior.
2. Sia $v$ la soluzione del problema di Dirichlet nella palla unitaria con dato $g$ (@thm:pgn-dirichlet-ball). Sia $u = \mathcal{K}v$, così $u(x) = \frac{1}{|x|} v\big( \frac{x}{|x|^2} \big)$ per $|x| \ge 1$. È armonica per $|x| > 1$, continua per $|x| \ge 1$ e coincide con $g$ per $|x| = 1$. Poiché $|v| \le \max|g|$, tende a $0$ all'infinito.
   Per $|y| = 1$, l'@eq:pgn-ratio dà $\big| \frac{x}{|x|^2} - y \big| = \frac{|x - y|}{|x|}$. Quindi
$$ u(x) = \frac{1}{|x|} \cdot \frac{1 - |x|^{-2}}{4\pi} \int \frac{|x|^3 g(y)}{|x - y|^3} \, dS(y) = \frac{|x|^2 - 1}{4\pi} \int_{|y| = 1} \frac{g(y)}{|x - y|^3} \, dS(y) . $$
3. $|x| \, u(x) = v\big( \frac{x}{|x|^2} \big) \to v(0)$, che è la media di $g$ sulla sfera. Da lontano la sfera appare come una carica puntiforme $4\pi v(0)$.
:::

::: solution exr:pgn-punctured-disc
1. Supponi che esista una $u$ di questo tipo, e sia $C = \max u$. Per $\varepsilon > 0$ la funzione $q(x) = \varepsilon \log \frac{1}{|x|}$ è armonica per $0 < |x| < 1$ e vale $0$ sulla circonferenza. Per ogni $s$ piccolo si ha $q \ge C$ su $|x| = s$. Il principio del massimo su $s < |x| < 1$ dà $u \le q$ lì, e quindi $u \le q$ per $0 < |x| < 1$. Passando al limite per $\varepsilon \to 0$ ottieni $u \le 0$ per $0 < |x| < 1$ e per continuità $u(0) \le 0$. Questo contraddice $u(0) = 1$.
2. Per la @prop:plp-radial la soluzione è $\frac{\log |x|}{\log \delta}$. Per $\delta = 10^{-6}$ e $|x| = \frac12$ ottieni $\frac{\log 2}{6 \log 10} = 0.0502$. Per $\delta \to 0$ tende a $0$, ma lentamente.
:::

::: solution exr:pgn-exterior-cone
1. Possiamo assumere $\alpha < \pi$. Sia $s = \frac12$ e $\beta = r^{1/2} \cos\frac\theta2$. Questa è la parte reale di $\sqrt z$, quindi è armonica lontano dalla semiretta $\theta = \pi$. In $U \cap B(0, \rho)$ vale $|\theta| \le \pi - \alpha$, e lo stesso vale per tutti i punti di $\bar U \cap B(0, \rho)$ tranne $0$. Lì $\cos\frac\theta2 \ge \cos\frac{\pi - \alpha}{2} > 0$. Quindi $\beta$ è continua, vale $0$ in $0$ ed è positiva altrove su $\bar U \cap \bar B(0, \frac\rho2)$. È una barriera intorno a $0$, e il @lem:pgn-barrier mostra che $0$ è regolare.
2. Ruota in modo che il segmento sia $\theta = \pi$, $0 \le r \le \rho$. Sia $s = \frac14$ e $\beta = r^{1/4} \cos\frac\theta4$. È armonica lontano dalla semiretta $\theta = \pi$, quindi su $U \cap B(0, \rho)$. È una funzione pari in $\theta$, quindi i suoi limiti dai due lati della semiretta coincidono e $\beta$ è continua su $\mathbb{R}^2$. Poiché $\cos\frac\theta4 \ge \cos\frac\pi4 > 0$, è positiva tranne che in $0$. Quindi è una barriera intorno a $0$.

In $\mathbb{R}^3$ questo non vale: nell'@ex:pgn-spine il complementare di $U$ contiene un segmento che termina in $0$, e $0$ non è regolare.
:::

::: solution exr:pgn-green-essay
1. Per $y \in \partial U$ e $t > 0$ piccolo si ha $G(x, y - t\nu) \ge 0 = G(x, y)$. Quindi $\partial_\nu G(x, y) \le 0$. Poni $u = 1$ nell'@eq:pgn-green-solution, con $f = 0$ e $g = 1$. Si ottiene $1 = -\int_{\partial U} \partial_\nu G(x, y) \, dS(y)$, per cui la carica totale è $-1$. La parete assorbe esattamente la carica opposta.
2. Con $\Gamma = 4\pi G$ la formula diventa $u(x) = -\frac{1}{4\pi} \int_{\partial U} u(y) \, \partial_\nu \Gamma(x, y) \, dS(y)$. Per la parte 1 il valore $u(x)$ è una media dei valori al bordo. Il peso in $y$ è la densità della carica, con segno opposto, che una carica unitaria in $x$ attira in $y$. Così un esperimento con una carica in $x$ dà $u(x)$ per tutti i valori al bordo.
3. Fissa $x$ con $0 < |x| < 1$. Supponi che esista $h_x$. Sia $h$ la funzione della @def:pgn-green per la palla intera. Allora $w = h_x - h$ è continua sulla palla chiusa, armonica per $0 < |y| < 1$ e nulla sulla sfera. Per $\varepsilon > 0$ confronta $\pm w$ con $\varepsilon (\frac{1}{|y|} - 1)$ come nell'@ex:pgn-punctured-ball. Si ottiene $w = 0$, anche in $0$ per continuità. Quindi $h_x(0) = h(0) = \Phi(x) - G(x, 0)$, dove $G$ è la funzione di Green della palla e $G(x, 0) > 0$. Ma la @def:pgn-green richiede $h_x(0) = \Phi(x)$. Questo è assurdo. In termini fisici un punto non trattiene carica.
:::

::: solution exr:pgn-perron-1923
1. Una funzione $w$ è superarmonica con $w \ge g$ su $\partial U$ se e solo se $-w$ appartiene a $S_{-g}$. Quindi $\bar u_g = \inf w = -\sup(-w) = -u_{-g}$. Per il @thm:pgn-perron è armonica. Se $v \in S_g$ e $w$ è come sopra, allora $v - w$ è subarmonica ed è al più $0$ su $\partial U$. Quindi $v \le w$ su $U$. Prendi l'estremo superiore su $v$ e l'estremo inferiore su $w$.
2. Per il @thm:pgn-regular il problema ha una soluzione $h$. Per il @thm:pgn-perron, $h = u_g$, e lo stesso teorema per $-g$ dà $-h = u_{-g}$. Quindi $\bar u_g = h = u_g$.
3. Lì $u_g = 0$, quindi $\bar u_g \ge 0$. Per $\varepsilon > 0$ sia $w = \min\big( 1, \varepsilon ( \frac{1}{|x|} - 1 ) \big)$ con $w(0) = 1$. È continua sulla palla chiusa e superarmonica su $U$, come minimo di due funzioni armoniche. Su $\partial U$ coincide con $g$. Quindi $0 \le \bar u_g \le w$, e $\varepsilon \to 0$ dà $\bar u_g = 0$.

Quindi entrambe le costruzioni qui coincidono, anche se la funzione comune non risolve il problema.
:::

::: solution exr:pgn-ellipsoid-square
Sia $q = 1 - x_1^2 - \frac{x_2^2}{0.64} - \frac{x_3^2}{0.36}$. Vale $0$ su $\partial U$ e $\Delta q = -2 \big( 1 + \frac{1}{0.64} + \frac{1}{0.36} \big)$. La funzione $x_1^2 + c \, q$ è armonica per $\frac1c = 1 + \frac{1}{0.64} + \frac{1}{0.36}$, quindi $c = 0.18725618$. Questo è anche il valore nel centro.

Il programma restituisce questi errori, prima sul bordo e poi all'interno.

| $k$ | $s = 1.5$ | $s = 2$ | $s = 3$ | $s = 4$ |
| --- | --- | --- | --- | --- |
| $25$ | $8.0 \cdot 10^{-2}$, $6.0 \cdot 10^{-2}$ | $4.3 \cdot 10^{-2}$, $3.5 \cdot 10^{-2}$ | $1.8 \cdot 10^{-2}$, $1.5 \cdot 10^{-2}$ | $8.6 \cdot 10^{-3}$, $7.1 \cdot 10^{-3}$ |
| $50$ | $3.1 \cdot 10^{-2}$, $2.1 \cdot 10^{-2}$ | $1.2 \cdot 10^{-2}$, $9.4 \cdot 10^{-3}$ | $2.9 \cdot 10^{-3}$, $2.2 \cdot 10^{-3}$ | $8.8 \cdot 10^{-4}$, $6.7 \cdot 10^{-4}$ |
| $100$ | $1.2 \cdot 10^{-2}$, $7.5 \cdot 10^{-3}$ | $2.8 \cdot 10^{-3}$, $1.8 \cdot 10^{-3}$ | $2.5 \cdot 10^{-4}$, $1.3 \cdot 10^{-4}$ | $3.6 \cdot 10^{-5}$, $1.7 \cdot 10^{-5}$ |
| $200$ | $2.0 \cdot 10^{-3}$, $1.1 \cdot 10^{-3}$ | $1.9 \cdot 10^{-4}$, $1.0 \cdot 10^{-4}$ | $4.8 \cdot 10^{-6}$, $2.2 \cdot 10^{-6}$ | $2.3 \cdot 10^{-7}$, $1.0 \cdot 10^{-7}$ |

In ogni caso l'errore interno è minore dell'errore sul bordo, come dice l'@eq:pgn-error-bound. Con questi dati la superficie più grande è migliore. La soluzione è un polinomio, quindi è armonica su tutto lo spazio, e il potenziale delle cariche lontane è più regolare. Per $s = 2$ e $k = 200$ il programma dà $0.18725632$ al centro.
:::

::: solution exr:pgn-lean-radial
La derivata prima di $s \mapsto s^{-1}$ è $-(s^2)^{-1}$ per ogni $s$ reale in Mathlib, dove $0^{-1} = 0$.

```lean
import Mathlib.Analysis.Calculus.Deriv.Add
import Mathlib.Analysis.Calculus.Deriv.Inv
import Mathlib.Analysis.Calculus.Deriv.Pow
import Mathlib.Tactic.FieldSimp
import Mathlib.Tactic.Ring
import Mathlib.Tactic.Positivity

theorem one_div_radial {r : ℝ} (hr : 0 < r) :
    deriv (deriv fun s : ℝ => s⁻¹) r + 2 / r * deriv (fun s : ℝ => s⁻¹) r = 0 := by
  have h1 : (deriv fun s : ℝ => s⁻¹) = fun s => -(s ^ 2)⁻¹ := by
    funext s
    exact deriv_inv
  have h : HasDerivAt (fun s : ℝ => -(s ^ 2)⁻¹) (2 / r ^ 3) r := by
    have h2 := HasDerivAt.fun_inv (hasDerivAt_pow 2 r) (by positivity)
    refine HasDerivAt.congr_deriv (HasDerivAt.fun_neg h2) ?_
    norm_num
    field_simp
  rw [h1, h.deriv]
  field_simp
  ring
```

Su carta, $w' = -\frac{1}{r^2}$ e $w'' = \frac{2}{r^3}$, quindi $w'' + \frac2r w' = \frac{2}{r^3} - \frac{2}{r^3} = 0$.
:::
