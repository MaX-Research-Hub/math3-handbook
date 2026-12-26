---
title: Soluzioni
source: content/N9-partial-differential-equations/01-examples-classification/solutions.md
source_hash: "a933c455"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:pcl-opening
1. Per $x$ fissato, la funzione $u - y^2$ di $y$ ha derivata $0$, quindi $u(x, y) = y^2 + h(x)$ con $h$ di classe $C^1$. La retta $y = x$ incontra ogni retta verticale una sola volta. I valori $u(x, x) = \varphi(x)$ danno $h(x) = \varphi(x) - x^2$, quindi individuano una soluzione per ogni $\varphi \in C^1(\mathbb{R})$.
2. L'ordine è $3$. Il termine $u_{xxx}$ ha coefficiente $1$, e il prodotto $u u_x$ non contiene derivate di ordine $3$. Quindi l'equazione è semilineare e non è lineare.
3. No. La funzione $u = \frac{x}{1 + t}$ risolve l'equazione per $t > -1$, poiché $u_t = -\frac{x}{(1 + t)^2}$ e $u u_x = \frac{x}{(1 + t)^2}$. Per $w = u + u$ ottieni $w_t + w w_x = 2u_t + 4 u u_x = 2 u u_x \ne 0$ per $x \ne 0$.
:::

::: answer chk:pcl-models
1. Il flusso è $\mathbf{F} = u b - k \nabla u$. Per $b$ e $k$ costanti e in assenza di sorgente, la legge di bilancio dà $u_t + b \cdot \nabla u = k \Delta u$.
2. Il primo membro è $a u$ e il secondo è $-3b^2 u$. Quindi $a = -3b^2$. Per $b = 0$ la funzione è $0$ e soddisfa l'equazione per ogni $a$.
3. La normale $\nu$ punta verso l'esterno del parallelepipedo. Se $\mathbf{F} \cdot \nu > 0$, la grandezza esce e quella rimasta dentro diminuisce.
:::

::: answer chk:pcl-two-variables
1. Qui $a = 1$, $b = x$, $c = y$ e $b^2 - ac = x^2 - y$. In $(2, 1)$ vale $3$: iperbolica. In $(1, 1)$ vale $0$: parabolica. In $(0, 1)$ vale $-1$: ellittica.
2. L'equazione per la pendenza è $y'^2 - 4 = 0$, quindi le caratteristiche sono le rette $y - 2x = \text{const}$ e $y + 2x = \text{const}$. Con $\xi = y - 2x$ e $\eta = y + 2x$ l'equazione diventa $v_{\xi\eta} = 0$. Quindi $u = F(y - 2x) + G(y + 2x)$ con $F$ e $G$ di classe $C^2$.
3. L'equazione del calore ha $b^2 - ac = 0$ mentre la nuova forma ha $b^2 - ac = -1$. Per la @prop:pcl-invariant il segno non può cambiare.
:::

::: answer chk:pcl-symbol
1. La matrice ha il blocco $\begin{bmatrix} 1 & 2 \\ 2 & 1 \end{bmatrix}$ per $x$ e $y$, con autovalori $3$ e $-1$, e l'elemento $2$ per $z$. I segni sono $(+, +, -)$, quindi l'equazione è iperbolica.
2. No. La normale è $(0, 1)$, e $\sigma = y \cdot 0^2 + 1^2 = 1 \ne 0$.
3. L'ordine è $4$, quindi $\partial_t^2$ è un termine di ordine inferiore. Il simbolo è $|\xi|^4$, con $\xi$ la parte spaziale della normale. È $0$ solo per $\xi = 0$, quindi i piani caratteristici sono $t = \text{const}$.
:::

::: answer chk:pcl-well-posed
1. Una soluzione non dipende da $x$, quindi esiste solo per $g$ costante: la prima proprietà non vale. Per $g = 0$ ogni funzione $h(y)$ con $h(0) = 0$ è una soluzione, quindi la seconda non vale. La terza proprietà riguarda la soluzione per dati assegnati, quindi qui non ha senso.
2. La grandezza di $g_n^{(k)}$ ora è $n^{k-1}$. Tende a $0$ solo per $k = 0$. La grandezza di $u_n$ è $\frac{\sinh n|y|}{n^2}$, che tende comunque a $\infty$. Quindi la parte 3 resta vera, e il problema non è ben posto rispetto alla norma del sup di $g$.
3. L'errore è $10^{-16} \sinh(n)/n$. Per $n = 41$ vale $0.78$ e per $n = 42$ vale $2.1$. Quindi $n$ è circa $41$.
:::

::: answer chk:pcl-kovalevskaya
1. $C = 3$ e $T = \frac{1}{3e} = 0.123$.
2. Nel Passo 1. Una derivata costa il fattore $1/\varepsilon = k/\delta$, quindi $k$ applicazioni di $L$ costano al più $(Ck/\delta)^k$, e $k!$ ripaga questo costo. Con derivate di ordine $2$ il costo crescerebbe come $k^{2k}$. Nel Passo 4 l'ordine non conta.
3. Sì. Nella forma $u_{xx} = u_t$ l'equazione è risolta rispetto alla derivata seconda in $x$, e il secondo membro ha ordine $1$ in $t$. La retta $x = 0$ non è caratteristica. Il @cor:pcl-second-order, con $x$ al posto del tempo, dà una soluzione olomorfa vicino a ogni punto della retta.
:::

::: answer chk:pcl-limits
1. Tutte le derivate di ordine pari di $e^{-x}$ sono $e^{-x}$. Quindi la serie è $\sum_k \frac{t^k}{k!} e^{-x} = e^{t - x}$ e converge per ogni $t$.
2. La retta $t = 0$ è caratteristica. Nella forma $u_t = Lu$ l'operatore $L$ ha ordine $2$, non ordine $1$. I coefficienti e i dati possono essere analitici.
3. La funzione $f$ è di classe $C^\infty$ ma non analitica reale.
:::

::: answer chk:pcl-computing
1. Il tipo non cambia moltiplicando l'equazione per $10^{-20}$ o per $10^{20}$, e gli errori di arrotondamento sono proporzionali alla grandezza degli elementi. Con il solo $\varepsilon$ l'equazione piccola avrebbe solo autovalori nulli.
2. $G = \sinh(10)/100 \approx e^{10}/200 = 110$.
3. No. Per $M = I$ e $J = 2I$ gli autovalori sono $1$ e $4$. Solo i segni coincidono. Se $J$ è ortogonale, gli autovalori sono uguali.
:::

## Esercizi

::: solution exr:pcl-six-equations
1. Ordine $1$, lineare e omogenea: tutti i coefficienti dipendono solo da $x$.
2. Ordine $2$, semilineare: le derivate seconde hanno coefficienti costanti e $\sin u$ non è lineare in $u$.
3. Ordine $3$, lineare.
4. Ordine $2$, quasilineare: le derivate seconde compaiono linearmente, con coefficienti che contengono $u_x$ e $u_y$.
5. Ordine $2$, completamente non lineare: contiene prodotti di derivate seconde.
6. Ordine $1$, completamente non lineare: le derivate prime sono quelle di ordine più alto e compaiono al quadrato.
:::

::: solution exr:pcl-type-constant
Qui $a = 1$, $b = 2$, $c = 1$ e $b^2 - ac = 3 > 0$, quindi l'equazione è iperbolica. Le pendenze soddisfano $y'^2 - 4y' + 1 = 0$, quindi $y' = 2 \pm \sqrt 3$. Le caratteristiche sono le rette $y - (2 + \sqrt 3) x = \text{const}$ e $y - (2 - \sqrt 3) x = \text{const}$.

Sia $\xi = y - (2 + \sqrt 3)x$ e $\eta = y - (2 - \sqrt 3)x$. Questo è un cambio lineare invertibile con $A = C = 0$ e $B \ne 0$. Quindi $v_{\xi\eta} = 0$ su tutto il piano e, come nell'@ex:pcl-wave-variables
$$ u(x, y) = F \big( y - (2 + \sqrt 3) x \big) + G \big( y - (2 - \sqrt 3) x \big) , \qquad F, G \in C^2(\mathbb{R}) . $$
:::

::: solution exr:pcl-mixed-derivative
Per $x$ fisso la funzione $y \mapsto u_x(x, y)$ è costante, quindi $u_x(x, y) = u_x(x, 0)$. Integra in $x$ da $0$: $u(x, y) - u(0, y) = u(x, 0) - u(0, 0)$. Quindi
$$ u(x, y) = u(x, 0) + u(0, y) - u(0, 0) , $$
e tutte le soluzioni sono della forma $F(x) + G(y)$ con $F$, $G$ di classe $C^2$. Con i dati assegnati la soluzione è $u(x, y) = f(x) + g(y) - f(0)$. $u(x, 0) = f(x) + g(0) - f(0) = f(x)$ e $u(0, y) = g(y)$. Per la formula è l'unica soluzione.
:::

::: solution exr:pcl-heat-solution
Abbiamo $u_t = -e^{-t} \sin x$ e $u_{xx} = -e^{-t} \sin x$, quindi $u_t = u_{xx}$. Per $w = e^{at} \cos bx$ ottieni $w_t = aw$ e $w_{xx} = -b^2 w$. In $x = 0$ la funzione $w$ non è $0$, quindi $w$ è soluzione se e solo se $a = -b^2$.
:::

::: solution exr:pcl-parabolic-form
1. Qui $a = 1$, $b = -1$, $c = 1$ e $b^2 - ac = 0$. La pendenza è $y' = b/a = -1$, quindi $\xi = x + y$ è costante lungo le caratteristiche. Con $\eta = x$ vale $\xi_x = \xi_y = \eta_x = 1$ e $\eta_y = 0$. Quindi $A = 1 - 2 + 1 = 0$, $B = 1 - 1 = 0$ e $C = 1$. Poiché $u_x = v_\xi + v_\eta$, la forma canonica è
$$ v_{\eta\eta} = v_\xi + v_\eta . $$
2. Sia $E = e^{\eta/2 - \xi/4}$ e $v = Ew$. Allora $v_\xi = E(w_\xi - \frac14 w)$, $v_\eta = E(w_\eta + \frac12 w)$ e $v_{\eta\eta} = E(w_{\eta\eta} + w_\eta + \frac14 w)$. Sostituisci e dividi per $E$:
$$ w_{\eta\eta} + w_\eta + \tfrac14 w = w_\xi - \tfrac14 w + w_\eta + \tfrac12 w . $$
Tutti i termini tranne $w_{\eta\eta}$ e $w_\xi$ si cancellano, quindi $w_\xi = w_{\eta\eta}$.
:::

::: solution exr:pcl-hyperbolic-form
Qui $a = 1$, $b = 0$, $c = -x^2$ e $b^2 - ac = x^2 > 0$. Le pendenze sono $y' = \pm x$, quindi le caratteristiche sono le parabole $y \mp \frac12 x^2 = \text{const}$. Siano $\xi = y - \frac12 x^2$ e $\eta = y + \frac12 x^2$. Allora $\xi_x = -x$, $\eta_x = x$, $\xi_y = \eta_y = 1$ e
$$ A = C = x^2 - x^2 = 0 , \qquad B = -x^2 - x^2 = -2x^2 . $$
I termini di ordine inferiore vengono da $\xi_{xx} = -1$ e $\eta_{xx} = 1$. Quindi l'equazione diventa $-4x^2 v_{\xi\eta} - v_\xi + v_\eta = 0$. Poiché $x^2 = \eta - \xi$, la forma canonica è
$$ v_{\xi\eta} = \frac{v_\eta - v_\xi}{4(\eta - \xi)} , \qquad \eta > \xi . $$
:::

::: solution exr:pcl-invariant
1. Scrivi $(p_1, q_1) = (\xi_x, \xi_y)$ e $(p_2, q_2) = (\eta_x, \eta_y)$. I termini di $B^2 - AC$ sono:
   - $a^2$: $p_1^2 p_2^2 - p_1^2 p_2^2 = 0$, e $c^2$ nello stesso modo;
   - $ab$: $2p_1 p_2 (p_1 q_2 + q_1 p_2) - 2p_1^2 p_2 q_2 - 2p_1 q_1 p_2^2 = 0$;
   - $bc$: $2q_1 q_2 (p_1 q_2 + q_1 p_2) - 2p_1 q_1 q_2^2 - 2q_1^2 p_2 q_2 = 0$;
   - $b^2$: $(p_1 q_2 + q_1 p_2)^2 - 4 p_1 q_1 p_2 q_2 = (p_1 q_2 - q_1 p_2)^2$;
   - $ac$: $2 p_1 p_2 q_1 q_2 - p_1^2 q_2^2 - q_1^2 p_2^2 = -(p_1 q_2 - q_1 p_2)^2$.

La somma è $(p_1 q_2 - q_1 p_2)^2 (b^2 - ac)$, e $p_1 q_2 - q_1 p_2 = \det J$.
2. Sia $d = b^2 - ac$. Allora $a Q(p, q) = (ap + bq)^2 - d q^2$. Se $d < 0$, allora $a \ne 0$, e $Q(p, q) = 0$ dà $q = 0$ e $ap = 0$, quindi $p = q = 0$. Se $d \ge 0$ e $a = 0$, allora $Q(1, 0) = 0$. Se $d \ge 0$ e $a \ne 0$, prendi $p = -b + \sqrt d$ e $q = a \ne 0$. Allora $ap + bq = a\sqrt d$ e $aQ = a^2 d - d a^2 = 0$. Quindi l'enunciato vale.

La nuova forma è $Q'(r) = r^{\mathsf T} J M J^{\mathsf T} r = Q(J^{\mathsf T} r)$ per una colonna $r \in \mathbb{R}^2$. Se $Q$ vale $0$ solo in $0$ e $Q'(r) = 0$, allora $J^{\mathsf T} r = 0$, e $r = 0$ poiché $J$ è invertibile.
:::

::: solution exr:pcl-variable-conduction
1. La densità di calore è $\kappa u$ e il flusso è $-\lambda(x) u_x$. Per $u$ con $u_t$ e $u_{xx}$ continue, la @prop:pcl-balance con $n = 1$ dà $\kappa u_t = (\lambda u_x)_x = \lambda u_{xx} + \lambda' u_x$. L'unico termine di ordine $2$ è $\lambda u_{xx}$, quindi $b^2 - ac = 0$ e l'equazione è parabolica.
2. Se $u_t = 0$, allora $\lambda u_x$ è una costante $C$, quindi $u(x) = C \int_0^x \frac{ds}{\lambda(s)}$ con $u(0) = 0$. Il valore in $1$ dà
$$ u(x) = \frac{\int_0^x ds/\lambda(s)}{\int_0^1 ds/\lambda(s)} . $$
Per $\lambda = 1 + x$ vale $u(x) = \frac{\log(1 + x)}{\log 2}$.
:::

::: solution exr:pcl-backward-heat
1. La funzione $u_n(x, t) = \frac1n e^{n^2 (T - t)} \sin nx$ soddisfa $(u_n)_t = -n^2 u_n = (u_n)_{xx}$ e $u_n(x, T) = g_n(x)$. Per $T = 1$ e $n = 10$ la grandezza per $t = 0$ è $\frac{1}{10} e^{100} = 2.7 \cdot 10^{42}$.
2. Supponi che il problema sia ben posto. La soluzione per $g = 0$ è $0$, e per $g_n$ è $u_n$, per unicità. Qui $\sup |g_n| = \frac1n \to 0$, ma per ogni $t < T$ vale $\sup_x |u_n(x, t)| = \frac1n e^{n^2(T - t)} \to \infty$. Questo contraddice la terza proprietà.
3. Prendi $g_n(x) = e^{-n} \sin nx$. La derivata di ordine $k$ ha grandezza $n^k e^{-n} \to 0$. La soluzione ha grandezza $e^{n^2(T - t) - n}$, che tende a $\infty$ per ogni $t < T$.
:::

::: solution exr:pcl-cauchy-data
1. Su $S$ vale $z = 0$ e $\partial_\nu z = 0$. La derivata di $z$ in ogni direzione tangente è $0$, poiché $z = 0$ su $S$. Quindi $\nabla z = 0$ su $S$. Sia $\tau$ tangente a $S$ in $P$ e sia $\gamma$ una curva di classe $C^1$ in $S$ con $\gamma(0) = P$ e $\gamma'(0) = \tau$. Derivando $\nabla z(\gamma(s)) = 0$ in $s = 0$ ottieni $H\tau = 0$.

Per $\tau \perp \nu$ vale $\tau \cdot H\nu = H\tau \cdot \nu = 0$, poiché $H$ è simmetrica. Quindi $H\nu = \mu\nu$ per un numero $\mu$. Le matrici $H$ e $\mu\nu\nu^{\mathsf T}$ coincidono su $\nu$ e su tutti i $\tau \perp \nu$, quindi sono uguali. In $P$ i termini di ordine al più $1$ di $Lz$ sono $0$, quindi
$$ 0 = (Lz)(P) = \sum_{i,j} a_{ij}(P) \mu \nu_i \nu_j = \mu \, \sigma(P, \nu) . $$
Poiché $\sigma(P, \nu) \ne 0$, ottieni $\mu = 0$ e $H = 0$.
2. Sia $z = \varphi^2$, di classe $C^2$. Su $S$ vale $z = 0$ e $\nabla z = 2\varphi \nabla\varphi = 0$, quindi i dati di Cauchy sono $0$. Le derivate seconde su $S$ sono $2\varphi \varphi_{x_i x_j} + 2 \varphi_{x_i} \varphi_{x_j} = 2 \varphi_{x_i} \varphi_{x_j}$. Non sono tutte nulle, poiché $\nabla \varphi \ne 0$. In $P$ vale $(Lz)(P) = 2 \sigma(P, \nabla\varphi(P)) = 0$.
:::

::: solution exr:pcl-light-cone
1. La condizione è $\varphi_t^2 = c^2 |\nabla\varphi|^2$. Sia $\alpha \in [0, \frac{\pi}{2}]$ l'angolo tra la normale $(\nabla\varphi, \varphi_t)$ e l'asse $t$. Allora $\tan \alpha = |\nabla\varphi| / |\varphi_t|$. Il piano tangente forma l'angolo $\beta = \frac{\pi}{2} - \alpha$ con l'asse $t$, quindi $\tan\beta = |\varphi_t| / |\nabla\varphi|$. (Se $\nabla\varphi = 0$, allora $\beta = \frac{\pi}{2}$ e in quel punto la superficie non è caratteristica, poiché $\varphi_t \ne 0$.) Quindi la condizione è $\tan\beta = c$. Per $c = 1$ vale $\beta = 45$ gradi e in generale $\beta = \arctan c$.
2. Con $\varphi = t - \psi(x)$ la condizione è $1 = c^2 |\nabla\psi|^2$. Se $\psi = h(|x|)$ con $h \in C^2$, allora $|\nabla\psi| = |h'|$, quindi $h' = \pm\frac1c$ con un solo segno, per continuità. Quindi $\psi(x) = t_0 \pm \frac{|x|}{c}$. Queste sono le due metà del cono con vertice in $(0, t_0)$.
:::

::: solution exr:pcl-shift-series
1. Qui $L = \partial_x$, e la serie è $\sum_k \frac{t^k}{k!} u_0^{(k)}(x)$. Questa è la serie di Taylor di $u_0$ in $x$ con incremento $t$, quindi la somma è $u_0(x + t)$. Deve convergere per $|t| < R - |x|$, poiché $u_0$ è olomorfa nel disco di questo raggio centrato in $x$. Per $|x| < R - \delta$ questo comprende tutti i $|t| \le \delta$.
2. Abbiamo $u_0^{(k)}(x) = k!\,(1 - x)^{-k-1}$, e la serie è $\frac{1}{1 - x} \sum_k \big( \frac{t}{1 - x} \big)^k$. Converge se e solo se $|t| < |1 - x|$. La somma è $\frac{1}{1 - x - t}$.
3. Qui $C = 1$, quindi $T = \delta/e$, e la vera soglia è almeno $\delta$. La perdita viene dal Passo 2. Questo passo usa $k$ volte la disuguaglianza di Cauchy per una derivata, e dà $\frac{k^k}{\delta^k}$, cioè fino a $e^k \frac{k!}{\delta^k}$. Per $L = \partial_x$ si può usare subito la stima per la derivata di ordine $k$: $|u_0^{(k)}(x)| \le \frac{k!}{\delta^k} \sup |u_0|$ (@thm:cif-estimates). Allora la serie converge per $|t| < \delta$.
:::

::: solution exr:pcl-heat-diverges
1. Abbiamo $\frac{1}{x - i} = \frac{x + i}{x^2 + 1}$, con parte immaginaria $\frac{1}{1 + x^2}$. La derivata di ordine $2k$ di $\frac{1}{x - i}$ è $(2k)!\,(x - i)^{-2k-1}$. Per $x$ reale, la derivata della parte immaginaria è la parte immaginaria della derivata. Poiché $x - i = \rho e^{-i\theta}$, ottieni $(2k)!\,\rho^{-2k-1} e^{i(2k+1)\theta}$ e la sua parte immaginaria dà la tesi.
2. Sia $s_k = \sin((2k+1)\theta)$ e $c_k = \cos((2k+1)\theta)$. Allora $s_{k+1} = s_k \cos 2\theta + c_k \sin 2\theta$. Supponi che $s_k \to 0$. Allora $|c_k| \to 1$ e l'equazione dà $\sin 2\theta = 0$. Poiché $0 < \theta < \pi$, deve essere $\theta = \frac{\pi}{2}$. Ma allora $|s_k| = 1$ per ogni $k$, e questo è assurdo.
3. Per la parte 2 esistono $\varepsilon > 0$ e infiniti $k$ tali che $|s_k| \ge \varepsilon$. Abbiamo $\frac{(2k)!}{k!} = (k + 1)(k + 2) \cdots (2k) \ge k^k$. Quindi per questi $k$ il termine della serie ha almeno grandezza
$$ \frac{|t|^k}{k!} (2k)!\,\rho^{-2k-1} \varepsilon \ge \frac{\varepsilon}{\rho} \Big( \frac{k |t|}{\rho^2} \Big)^k , $$
che tende a $\infty$ per $t \ne 0$. I termini non tendono a $0$, quindi la serie diverge.
:::

::: solution exr:pcl-ultrahyperbolic
1. I segni sono $(+, +, -, -)$, con $n = 4$. L'equazione non è ellittica, non è parabolica poiché $n_0 = 0$, e non è iperbolica poiché $n_+ = n_- = 2$. Non appartiene a nessuno dei tre tipi. Il piano $x_1 - y_1 = 0$ ha la normale $(1, 0, -1, 0)$ con $\sigma = 1 - 1 = 0$, quindi è caratteristico. Il piano $y_2 = 0$ ha $\sigma = -1$, quindi non lo è.
2. La funzione $u_n = \frac{e^{-\sqrt n}}{n} \sin(n y_1) \sinh(n y_2)$ soddisfa $(u_n)_{y_1 y_1} = -n^2 u_n$ e $(u_n)_{y_2 y_2} = n^2 u_n$, e non dipende da $x$. Quindi risolve l'equazione. I suoi dati su $y_2 = 0$ sono $u = 0$ e $u_{y_2} = e^{-\sqrt n} \sin n y_1$. Sono i dati della @prop:pcl-hadamard, e la soluzione ha la stessa grandezza. Quindi vale parola per parola la stessa dimostrazione.
3. La @prop:pcl-cauchy-data vale su $y_2 = 0$. Per dati analitici il @cor:pcl-second-order dà una soluzione in un intorno del piano. Il teorema di Holmgren garantisce l'unicità in $C^2$. Il capitolo non dice per quali dati non analitici esiste una soluzione, né quali altri dati danno un problema ben posto.
:::

::: solution exr:pcl-majorants
1. Sia $\rho < r < \rho_0$. Per le stime di Cauchy ciascuna delle tre serie ha coefficienti di modulo al più $K r^{-k} \le K \rho^{-k}$, dove $K$ limita $|a|$, $|b|$ e $|u_0|$ su $|x| = r$. I coefficienti di $\frac{M}{1 - x/\rho}$ sono $M \rho^{-k}$. Prendi $M = K$.
2. Sia $a = \sum a_i x^i$ e $b = \sum b_i x^i$. I coefficienti di $t^j x^k$ nei due membri dell'equazione danno
$$ (j + 1)\, c_{j+1, k} = \sum_{i=0}^{k} \big( a_i (k - i + 1)\, c_{j, k-i+1} + b_i\, c_{j, k-i} \big) , $$
e $c_{0k}$ è il coefficiente di $u_0$. Quindi i $c_{jk}$ sono determinati per induzione su $j$. Compaiono solo somme, prodotti e divisioni per $j + 1$, quindi $c_{jk}$ è un polinomio a coefficienti non negativi. Sostituisci $a$, $b$, $u_0$ con le loro serie maggioranti. Gli stessi polinomi danno i coefficienti $C_{jk}$ di $V$, e quindi $|c_{jk}| \le C_{jk}$.
3. Poiché $V_x + V = e^{-x} W_x$, il problema è $\big( 1 - \frac{x}{\rho} \big) W_t = M W_x$ con $W(0, x) = \frac{M e^x}{1 - x/\rho}$. Abbiamo $s_t = M$ e $s_x = 1 - \frac{x}{\rho}$, quindi ogni funzione $W = h(s)$ risolve l'equazione. Per $t = 0$, $s = x - \frac{x^2}{2\rho}$ dà $1 - \frac{x}{\rho} = \sqrt{1 - 2s/\rho}$ per $x$ piccolo, cioè $x = X(s) = \rho \big( 1 - \sqrt{1 - 2s/\rho} \big)$. Quindi
$$ V = \frac{M e^{X(s) - x}}{\sqrt{1 - 2s/\rho}} , \qquad s = x - \frac{x^2}{2\rho} + Mt . $$
Questa è olomorfa in $(t, x)$ purché $|s| < \frac{\rho}{2}$, quindi in un intorno di $(0, 0)$. La sua serie di potenze risolve il problema per $V$, quindi per l'unicità nella parte 2 è $\sum C_{jk} t^j x^k$, e converge assolutamente in un intorno di $(0, 0)$. Per la parte 2 anche la serie di $u$ converge lì. La sua somma risolve l'equazione, poiché i coefficienti nei due membri coincidono.
:::

::: solution exr:pcl-hadamard-lectures
1. La parte reale è $u_y$ e la parte immaginaria è $u_x$, entrambe di classe $C^1$. Le equazioni di Cauchy-Riemann sono $(u_y)_x = (u_x)_y$ e $(u_y)_y = -(u_x)_x$. La prima è la simmetria delle derivate seconde, e la seconda è $\Delta u = 0$.
2. La funzione $h$ si prolunga con continuità a $D^+ \cup I$. Su $I$ vale $u = 0$, quindi $u_x = 0$ e $h(x) = g(x)$ è reale. Per la parte 2 del @thm:harm-schwarz-reflection $h$ si prolunga a una funzione olomorfa nel disco $|z| < r$. La sua serie di Taylor in un punto di $I$ converge in un intorno di questo punto, e per $x$ reale la sua somma è $g(x)$. Quindi $g$ è analitica reale su $I$.
3. La funzione $|x|^3$ è di classe $C^2$, ma non è analitica reale vicino a $0$: una serie di potenze che coincide con $x^3$ per $x > 0$ piccolo è $x^3$, e questa non è $|x|^3$ per $x < 0$. Quindi non esiste soluzione in $D^+$ per nessun $r > 0$. Se $u$ è una soluzione sotto la retta, allora $-u(x, -y)$ è una soluzione sopra la retta con gli stessi dati, quindi non ce n'è nessuna nemmeno sotto. Per i polinomi $g_n \to g$ le soluzioni $u_n$ esistono su tutto il piano. Per la @prop:pcl-hadamard piccole variazioni di $g$ possono produrre grandi variazioni di $u$, quindi le $u_n$ possono non convergere, e non c'è contraddizione.
:::

::: solution exr:pcl-mach
Qui $a = 1 - M^2$, $b = 0$, $c = 1$, e gli autovalori sono $1 - M^2$ e $1$. L'equazione è ellittica per $M = 0, \dots, 0.8$ e parabolica per $M = 1$. In questo caso è $u_{yy} = 0$, e le caratteristiche sono le rette $x = \text{const}$. Per $M > 1$ è iperbolica. Le pendenze soddisfano $(1 - M^2) y'^2 + 1 = 0$, quindi $m = \frac{1}{\sqrt{M^2 - 1}}$.

| $M$ | Pendenza $m$ | Angolo in gradi |
| --- | --- | --- |
| $1.2$ | $1.508$ | $56.4$ |
| $1.4$ | $1.021$ | $45.6$ |
| $1.6$ | $0.801$ | $38.7$ |
| $1.8$ | $0.668$ | $33.7$ |
| $2.0$ | $0.577$ | $30.0$ |

L'angolo $\theta$ soddisfa $\sin\theta = \frac1M$, poiché $\tan\theta = \frac{1}{\sqrt{M^2 - 1}}$. Per $M \to 1$ dall'alto, $\theta \to 90$ gradi e le rette diventano perpendicolari al flusso. Per $M \to \infty$, $\theta \to 0$ e la perturbazione resta vicina alla direzione del flusso. In aritmetica esatta $M = 1$ è un punto della griglia; con gli arrotondamenti lo riconosce la tolleranza dell'@alg:pcl-type.
:::

::: solution exr:pcl-lean-heat
`HasDerivAt.exp` contiene la regola della catena. Ogni `convert` lascia un'equazione tra due forme dello stesso numero, che `ring` chiude.

```lean
import Mathlib.Analysis.SpecialFunctions.Trigonometric.Deriv
import Mathlib.Analysis.SpecialFunctions.ExpDeriv

open Real

theorem heat_solution (x t : ℝ) :
    HasDerivAt (fun s => exp (-s) * sin x) (-(exp (-t) * sin x)) t ∧
    HasDerivAt (fun y => exp (-t) * sin y) (exp (-t) * cos x) x ∧
    HasDerivAt (fun y => exp (-t) * cos y) (-(exp (-t) * sin x)) x := by
  refine ⟨?_, (hasDerivAt_sin x).const_mul _, ?_⟩
  · have h : HasDerivAt (fun s : ℝ => exp (-s)) (exp (-t) * -1) t :=
      (hasDerivAt_id t).neg.exp
    convert h.mul_const (sin x) using 1
    ring
  · convert (hasDerivAt_cos x).const_mul (exp (-t)) using 1
    ring
```

Le tre parti dicono che $u_t = -e^{-t} \sin x$, $u_x = e^{-t} \cos x$ e $(u_x)_x = -e^{-t} \sin x$. Quindi $u_t = u_{xx}$ in ogni punto.
:::
