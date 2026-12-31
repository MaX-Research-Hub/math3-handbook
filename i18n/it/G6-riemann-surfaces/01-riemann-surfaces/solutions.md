---
title: Soluzioni
source: content/G6-riemann-surfaces/01-riemann-surfaces/solutions.md
source_hash: "11913856"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:rsurf-many-valued
1. Lungo il laccio $\log z$ guadagna $2 \pi i$, quindi $z^{1/3} = e^{(\log z)/3}$ guadagna il fattore $e^{2 \pi i/3}$. Dopo tre giri il fattore è $e^{2 \pi i} = 1$.
2. È il grafico $z = w^3$ sul piano $w$, con tre fogli sopra $z \neq 0$ che si incontrano in $0$. L'applicazione $(z, w) \mapsto w$ è continua, con inversa continua $w \mapsto (w^3, w)$.
3. Il laccio è omotopo a $\gamma^2$. Quindi $\sqrt{z}$ ritorna a se stesso, poiché $(-1)^2 = 1$, e $\log z$ guadagna $4 \pi i$.
:::

::: answer chk:rsurf-charts
1. L'applicazione di transizione $z \mapsto 2z + 1$ è olomorfa con inversa olomorfa $(w - 1)/2$. L'applicazione $f(z) = z |z|$ ha $\partial f/\partial \bar{z} = z^2/(2|z|) \neq 0$ per $z \neq 0$, quindi non è olomorfa.
2. Qui $u = x^2 - y^2$ e $v = 2xy$, con determinante jacobiano $4x^2 + 4y^2 = 4|z|^2$. In $1 + i$ vale $8$, e $|f'(z)|^2 = |2 + 2i|^2 = 8$.
3. Sia $\psi$ una carta di questo tipo e $\varphi'$ una carta dell'atlante massimale. Vicino a un punto, prendi una carta $\varphi$ di $\mathcal{A}$. Allora $\psi \circ \varphi'^{-1} = (\psi \circ \varphi^{-1}) \circ (\varphi \circ \varphi'^{-1})$ lì, una composizione di applicazioni olomorfe.
:::

::: answer chk:rsurf-first-examples
1. Il dominio è $\varphi_1(\mathbb{P}^1 \setminus \{ 0, 1 \}) = \mathbb{C} \setminus \{ 1 \}$, e $\psi(\varphi_1^{-1}(w)) = 1/(1/w - 1) = w/(1 - w)$. Questo vale anche in $w = 0$, il punto $\infty$. È un'applicazione di Möbius, olomorfa con inversa $u/(1 + u)$.
2. I vettori più corti hanno lunghezza $1$, quindi $\varepsilon = 1/2$. Vicino a $0.45$ tutti e due i dischi contengono il punto, e l'applicazione di transizione è $z \mapsto z$. Il punto $-0.45 + 0.2 i$ appartiene a $D(0, 1/2)$, e $0.55 + 0.2 i$ appartiene a $D(0.9, 1/2)$, quindi lì l'applicazione è $z \mapsto z + 1$.
3. La funzione $[z] \mapsto \operatorname{Im} z$ è ben definita, continua e non limitata su $\mathbb{C}/\mathbb{Z}$.
:::

::: answer chk:rsurf-functions
1. Gli zeri $\pm i$ hanno ordine $1$, il polo $0$ ha ordine $-1$, e $\operatorname{ord}_\infty f = 1 - 2 = -1$. La somma è $1 + 1 - 1 - 1 = 0$.
2. La funzione $f \circ \pi$ è meromorfa e $\Lambda$-periodica, quindi gli integrali sui lati opposti si cancellano e l'integrale è $0$. Per il teorema dei residui è $2 \pi i$ volte il residuo nell'unico polo semplice all'interno, che non è $0$. Questo è il @cor:ell-no-order-one.
3. La funzione $z$ su $\mathbb{D}$ è olomorfa e non costante. Il disco non è compatto.
:::

::: answer chk:rsurf-maps
1. $F(z) = (z + \frac{1}{2})^2 - \frac{1}{4}$. Con la carta $u = z + \frac{1}{2}$ in $p$ e la carta $w = F + \frac{1}{4}$ in $F(p) = -\frac{1}{4}$, l'applicazione si scrive $w = u^2$. Poiché $F'(z) = 2z + 1$, $k = 2$ in $-\frac{1}{2}$ e $k = 1$ altrove.
2. $T(z) = 1/(1 - z)$. Allora $T^2(z) = (z - 1)/z$ e $T^3(z) = z$, mentre $T \neq \mathrm{id}$ e $T^2(0) = \infty$.
3. La sua derivata $e^z$ non si annulla mai, quindi $k = 1$ ovunque, e $e^{z + 2 \pi i} = e^z$.
:::

::: answer chk:rsurf-affine-curves
1. $F = xy - 1$ ha $F_x = y$ e $F_y = x$, che si annullano insieme solo in $(0, 0)$, dove $F = -1$. Sulla curva $x \neq 0$ e $y = 1/x$, quindi $(x, y) \mapsto x$ è un omeomorfismo su $\mathbb{C} \setminus \{ 0 \}$. La curva è biolomorfa a $\mathbb{C} \setminus \{ 0 \}$.
2. $F_y = 2y$ e $F_x = -3x^2 + 3$ si annullano in $(\pm 1, 0)$. Poiché $x^3 - 3x + 2 = (x - 1)^2 (x + 2)$, solo $(1, 0)$ appartiene alla curva, ed è l'unico punto singolare.
3. $dy/dx = 5x^4/(2y) = 40/\sqrt{31}$. Con $x = 1 + t$, $(1 + t)^5 - 1 = 5t + 10 t^2 + \cdots = y^2$ dà $x = 1 + y^2/5 - 2y^4/25 + O(y^6)$.
:::

::: answer chk:rsurf-projective-curves
1. Per la curva di Fermat, $z = 0$ dà $x^d + y^d = 0$, quindi i $d$ punti $(1 : \eta : 0)$ con $\eta^d = -1$. Per la quartica di Klein, $z = 0$ dà $x^3 y = 0$, quindi i punti $(1 : 0 : 0)$ e $(0 : 1 : 0)$.
2. Le derivate parziali $y$, $x$ e $-2z$ si annullano insieme solo in $0$. Il punto $(t^2 : 1 : t)$ appartiene alla conica, e $z/y$ ricostruisce $t$. Un punto con $y \neq 0$ è $(z^2 : 1 : z)$ normalizzato a $y = 1$, e un punto con $y = 0$ ha $z = 0$, quindi è $(1 : 0 : 0)$.
3. Su $\mathbb{F}_2$, $a^3 = a$ e $-1 = 1$, quindi l'equazione si scrive $x + y + z = 0$. I suoi punti sono $(1 : 1 : 0)$, $(1 : 0 : 1)$ e $(0 : 1 : 1)$, tre in totale.
:::

::: answer chk:rsurf-genus
1. $g(\mathbb{P}^1) = 0$ con $H_1 = 0$, e il toro ha genere $1$ con $H_1 \cong \mathbb{Z}^2$.
2. $V - E + F = 6 - 12 + 8 = 2 = 2 - 2 \cdot 0$.
3. I punti di diramazione sono le tre radici e $\infty$, quindi $\chi = 2 \cdot 2 - 4 = 0$ e il genere è $1$.
:::

::: solution exr:rsurf-sphere-transition
1. Tutte e due le immagini sono $\mathbb{C} \setminus \{ 0 \}$, e l'applicazione di transizione è $z \mapsto 1/z$.
2. È olomorfa su $\mathbb{C} \setminus \{ 0 \}$ ed è la propria inversa.
3. L'applicazione di transizione da $\bar{z}$ a $1/z$ è $w \mapsto 1/\bar{w}$, che ha $\partial/\partial \bar{w} = -1/\bar{w}^2 \neq 0$. Quindi non è olomorfa.
:::

::: solution exr:rsurf-liouville
1. $|f|$ è continua sul compatto $\mathbb{P}^1$, quindi è limitata.
2. La restrizione a $\mathbb{C}$ è una funzione intera limitata, quindi è una costante $c$ per il @thm:cif-liouville. Per continuità anche $f(\infty) = c$.
:::

::: solution exr:rsurf-order-rational
1. $f = (z - 1)(z + 1)/z^3$, quindi $\operatorname{ord}_1 f = \operatorname{ord}_{-1} f = 1$ e $\operatorname{ord}_0 f = -3$. Tutti gli altri punti di $\mathbb{C}$ hanno ordine $0$.
2. $f(1/w) = (w^{-2} - 1) w^3 = w (1 - w^2)$, quindi $\operatorname{ord}_\infty f = 1$, che è $3 - 2$, il grado del denominatore meno il grado del numeratore.
3. $1 + 1 - 3 + 1 = 0$.
:::

::: solution exr:rsurf-torus-orders
1. Per la @prop:ell-wp-laurent, $\wp(z) = z^{-2} + O(z^2)$, quindi $\operatorname{ord}_{[0]} \wp = -2$ e $\operatorname{ord}_{[0]} \wp' = -3$.
2. $\wp$ è pari, quindi $\wp'$ è dispari. Per un semiperiodo $\omega/2$, $\wp'(\omega/2) = -\wp'(-\omega/2) = -\wp'(\omega/2 - \omega) = -\wp'(\omega/2)$, quindi $\wp'(\omega/2) = 0$. Per il @thm:ell-zeros-poles, $\wp'$ ha tre zeri in un parallelogramma dei periodi contati con l'ordine, tanti quanti i suoi poli. I tre semiperiodi sono punti distinti di $\mathbb{C}/\Lambda$, quindi ognuno è uno zero semplice.
3. $1 + 1 + 1 - 3 = 0$.
:::

::: solution exr:rsurf-circle
1. $F_x = 2x$ e $F_y = 2y$ si annullano insieme solo in $(0, 0)$, dove $F = -1$.
2. Poni $t = x + iy$. Allora $t (x - iy) = x^2 + y^2 = 1$, quindi $t \neq 0$ e $x - iy = 1/t$. Risolvendo ottieni la formula per $x$ e $y$. Viceversa questi $x, y$ soddisfano $x^2 + y^2 = ((t + t^{-1})^2 - (t - t^{-1})^2)/4 = 1$.
3. Un polinomio in $x$ e $y$ è olomorfo su $C$, poiché nella carta $x$ la coordinata $y$ è una funzione olomorfa di $x$, e lo stesso vale nella carta $y$. Quindi $x + iy$ è olomorfa, ed è biettiva, quindi è biolomorfa per la Sezione 1.5. Qui $C$ è connessa: l'inversa nella parte 2 è continua, quindi $C$ è l'immagine continua di $\mathbb{C} \setminus \{ 0 \}$.
:::

::: solution exr:rsurf-fermat
1. Le derivate parziali $d x^{d-1}$, $d y^{d-1}$ e $-d z^{d-1}$ si annullano insieme solo in $0$. All'infinito, $x^d + y^d = 0$ dà i $d$ punti $(1 : \eta : 0)$ con $\eta^d = -1$.
2. $y^d = 1 - x^d$ non è $0$, quindi ha $d$ radici distinte $\zeta^k y$.
3. Vicino a $x = 1$, $1 - x^d = (1 - x) u(x)$ con $u(1) = d \neq 0$. Quindi $y = (1 - x)^{1/d} u(x)^{1/d}$, dove $u^{1/d}$ ha un ramo olomorfo su un piccolo disco. Lungo il laccio il primo fattore si moltiplica per $e^{2 \pi i/d}$, quindi $y$ torna come $\zeta y$. I punti affini con $x^d \neq 1$ formano un rivestimento a $d$ fogli di $\mathbb{C}$ privato delle radici $d$-esime dell'unità, per il @thm:rsurf-affine-curve. Il laccio permuta ciclicamente i fogli, quindi questo insieme aperto $C^\circ$ è connesso. Gli altri punti di $C$ sono in numero finito, e ognuno appartiene a una carta in cui $C^\circ$ è il complementare di un insieme finito, quindi appartiene alla chiusura di $C^\circ$. Quindi $C$ è la chiusura di un insieme connesso, ed è connesso.
:::

::: solution exr:rsurf-infinity
1. Sia $a$ il coefficiente direttivo di $h$. Allora $v^2 = h(x)/x^{2m} = u^{2m} h(1/u) = k(u)$, un polinomio. Per $n = 2m$, $k(0) = a$. Per $n = 2m - 1$, $k(u) = u (a + O(u))$. Le radici non nulle di $k$ sono gli inversi delle radici non nulle di $h$, e $0$ è una radice semplice per $n$ dispari. Quindi $k$ ha radici distinte, e $v^2 = k(u)$ è una curva liscia $C'$ per la @prop:rsurf-hyperelliptic-chart.
2. Sopra $u = 0$ serve $v^2 = k(0)$. Per $n$ dispari questo è $v = 0$, un punto. Per $n$ pari è $v = \pm \sqrt{a}$, due punti.
3. Sia $C$ che $C'$ sono di Hausdorff, quindi resta da separare un punto aggiunto $P$ da un punto $Q$ di $C$ con $x(Q) = x_0$. Prendi $\{ |x - x_0| < 1 \}$ attorno a $Q$ e $\{ |u| < r \}$ attorno a $P$, con $r < 1/(|x_0| + 1)$. Sul secondo insieme $|x| > |x_0| + 1$, quindi i due insiemi sono disgiunti. Due punti aggiunti appartengono tutti e due a $C'$.
:::

::: solution exr:rsurf-compact-onto
1. $F$ non è costante vicino a nessun punto, poiché un'applicazione localmente costante su $X$ connessa è costante (Sezione 1.5). Quindi vicino a ogni $p$ si scrive $z \mapsto z^k$ in carte con $k \ge 1$, e manda ogni piccolo disco attorno a $p$ su un disco attorno a $F(p)$. Quindi $F(X)$ è aperto.
2. $F(X)$ è compatto, quindi è chiuso nello spazio di Hausdorff $Y$. È aperto e non vuoto, e $Y$ è connesso, quindi $F(X) = Y$, e $Y$ è compatto.
3. Per la @prop:rsurf-meromorphic-maps la funzione è un'applicazione olomorfa non costante in $\mathbb{P}^1$. Per la parte 2 assume i valori $0$ e $\infty$.
:::

::: solution exr:rsurf-klein-points
1. La retta $z = 0$ incontra $C$ in $x^3 y = 0$, nei punti $(1 : 0 : 0)$ e $(0 : 1 : 0)$. La retta $x = 0$ dà $(0 : 1 : 0)$ e $(0 : 0 : 1)$, e la retta $y = 0$ dà $(1 : 0 : 0)$ e $(0 : 0 : 1)$.
2. Su $\mathbb{F}_2$ e $\mathbb{F}_3$, $a^3 = a$, quindi sui punti razionali $F$ assume i valori di $xy + yz + zx$. Su $\mathbb{F}_2$ i tre punti coordinati danno $0$, mentre $(1 : 1 : 0)$, $(1 : 0 : 1)$, $(0 : 1 : 1)$ e $(1 : 1 : 1)$ danno $1$. Quindi ci sono $3$ punti. Su $\mathbb{F}_3$ gli zeri sono i tre punti coordinati e $(1 : 1 : 1)$, poiché $3 = 0$. Un punto con esattamente una coordinata nulla dà un prodotto di due unità, che non è $0$. Un punto $(1 : b : c)$ con $bc \neq 0$ richiede $b + bc + c = 0$, e solo $b = c = 1$ funziona. Quindi ci sono $4$ punti, come trova il programma.
3. $F(y, z, x) = y^3 z + z^3 x + x^3 y = F(x, y, z)$.
:::

::: solution exr:rsurf-pole-orders
1. Nella carta $y$, $x - 1 = y^2/5 + O(y^4)$, quindi $\operatorname{ord}_{(1, 0)} (x - 1) = 2$ e $\operatorname{ord}_{(1, 0)} y = 1$.
2. In $(u, v) = (0, 0)$ la carta è $v$, e $u = v^2 + O(v^{12})$, quindi $\operatorname{ord}_\infty u = 2$. Allora $x = 1/u$ ha ordine $-2$, e $y = v/u^3$ ha ordine $1 - 6 = -5$.
3. $x^i$ ha un polo di ordine $2i$ e $x^i y$ uno di ordine $2i + 5$. Questi danno ogni ordine tranne $1$ e $3$.
:::

::: solution exr:rsurf-irreducible
1. Su $C \cap U_z \cap U_x$ il rapporto $x/z = t$ non è $0$, e $z/x = 1/t$, una funzione olomorfa di $t$ lì.
2. $F_x = G_x H + G H_x$, e lo stesso per $y$ e $z$. Tutti i termini si annullano dove $G = H = 0$.
3. Scegli coordinate in cui $(0 : 0 : 1)$ non appartiene a nessuna delle due curve. Allora $G$ e $H$ hanno i termini $c z^{\deg G}$ e $c' z^{\deg H}$ con $c, c' \neq 0$. Il loro risultante in $z$ è un polinomio omogeneo in $x, y$ di grado $\deg G \deg H \ge 1$, oppure $0$. In tutti e due i casi ha uno zero $(a, b) \neq (0, 0)$. Allora $G(a, b, z)$ e $H(a, b, z)$ hanno una radice comune $c$, poiché i loro coefficienti direttivi non sono $0$. Quindi $(a : b : c)$ è uno zero comune, e per la parte 2 un punto singolare di $C$. Una $F$ liscia è quindi irriducibile.
:::

::: solution exr:rsurf-klein-mod-p
1. Se $x = 0$, allora $F_x = z^3$ dà $z = 0$, e $F_z = y^3$ dà $y = 0$; la permutazione ciclica tratta i casi $y = 0$ e $z = 0$. Se $xyz \neq 0$, moltiplicando $z^3 = -3x^2 y$, $x^3 = -3y^2 z$ e $y^3 = -3z^2 x$ ottieni $28 (xyz)^3 = 0$. Questo è impossibile a meno che $p$ non divida $28$.
2. $F = 2 + 32 + 64 = 98$, $F_x = 6 + 64 = 70$, $F_y = 1 + 48 = 49$ e $F_z = 8 + 48 = 56$, tutti divisibili per $7$.
3. $(2 : 4 : 1) = (2 : 4 : 8) = 2 \cdot (1 : 2 : 4)$ modulo $7$.
:::

::: solution exr:rsurf-aut-c
1. $F^{-1}$ è continua, quindi $F^{-1}(\{ |w| \le R \})$ è compatto e contenuto in un qualche disco $|z| \le R'$. Per $|z| > R'$, $|F(z)| > R$.
2. Per $w \neq 0$ abbastanza piccolo, $F(1/w) \neq 0$ per la parte 1, quindi $g(w) = 1/F(1/w)$ è olomorfa, e $g(w) \to 0$ per $w \to 0$. Per il @thm:laur-riemann-removable, $g$ si estende con $g(0) = 0$. Quindi $F$ estesa con $F(\infty) = \infty$ è olomorfa nella carta $1/z$.
3. Per la @prop:rsurf-meromorphic-maps, $F$ è una funzione meromorfa su $\mathbb{P}^1$, quindi è razionale per la @prop:rsurf-sphere-functions. Non ha poli in $\mathbb{C}$, quindi è un polinomio, e non è costante. Se il suo grado fosse almeno $2$, allora $F'$ avrebbe uno zero $z_0$, e $F$ avrebbe molteplicità almeno $2$ in $z_0$. Per il @thm:rsurf-local-normal-form, $F$ non sarebbe iniettiva. Quindi $F(z) = a z + b$ con $a \neq 0$.
:::

::: solution exr:rsurf-triangulable
1. Un'applicazione olomorfa è liscia come applicazione di $\mathbb{R}^2$, quindi l'atlante è liscio. La derivata dell'inversa di una carta è una moltiplicazione per un numero complesso non nullo, che è iniettiva.
2. Per il @thm:pou-triangulation, $X$ ammette una triangolazione liscia. È localmente finita e $X$ è compatta, quindi ha un numero finito di triangoli.
3. Orienta ogni triangolo con una carta positiva. Due triangoli con un lato comune inducono su di esso orientazioni opposte, poiché l'orientazione di $X$ è la stessa su tutti e due i lati. Quindi nella parola dei triangoli ogni lettera appare una volta con esponente $1$ e una volta con $-1$, e l'incollamento mantiene questa proprietà. La parola è orientabile, quindi $X$ è $S^2$ o $M_g$ per il @thm:cw-classification.
:::

::: solution exr:rsurf-rado
1. Sia $\mathcal{U}$ la famiglia delle componenti connesse degli insiemi $f^{-1}(V)$, per dischi razionali $V$, che hanno una base numerabile. Per prima cosa, $\mathcal{U}$ è una base. Dati $y$ e un intorno $W$, prendi un disco di carta relativamente compatto $W' \subseteq W$ attorno a $y$ il cui bordo non incontri la fibra discreta $f^{-1}(f(y))$. Prendi un disco razionale $V \ni f(y)$ che non incontri il compatto $f(\partial W')$. La componente di $f^{-1}(V)$ per $y$ è connessa e non incontra $\partial W'$, quindi è contenuta in $W'$ e ha una base numerabile. Poi, un insieme $U_0 \in \mathcal{U}$ incontra solo una quantità numerabile di elementi di $\mathcal{U}$. Per ogni $V$, l'aperto $U_0 \cap f^{-1}(V)$ di $U_0$ ha una quantità numerabile di componenti. Poiché $Y$ è connessa, ogni elemento di $\mathcal{U}$ è unito a un $U_0$ fissato da una catena finita di elementi in cui ognuno incontra il successivo. Quindi $\mathcal{U}$ è numerabile.
2. Questo lo ammettiamo.
3. Poiché $X$ è connessa, anche $X \setminus D$ lo è. Localmente $u = \operatorname{Re} h$ con $h$ olomorfa, e $\partial u = \frac{1}{2} h' \, dz$, quindi $\partial u$ è olomorfa. Non è $0$, poiché $u$ non è costante. Sul rivestimento universale $\tilde{Y}$ di $X \setminus D$ il suo integrale da un punto base è una funzione olomorfa non costante. Le sue fibre sono discrete per il teorema d'identità. Per la parte 1, $\tilde{Y}$ ha una base numerabile, e lo ha la sua immagine $X \setminus D$ secondo il rivestimento, che è aperto. Aggiungendo un disco di carta attorno a $D$ si ottiene una base numerabile di $X$.
:::

::: solution exr:rsurf-polynomial-inverse
1. $F = P(w) - z$ ha $F_z = -1 \neq 0$, quindi $X$ è liscia. L'applicazione $(z, w) \mapsto w$ ha inversa olomorfa $w \mapsto (P(w), w)$, e su $X$ vale $P(w) = z$.
2. Una radice multipla $w$ di $P(w) - z$ ha $P'(w) = 0$, quindi $z$ è un valore critico. Altrimenti ci sono $n$ radici distinte.
3. $P(w) - P(w_0) = (w - w_0)^k g(w)$ con $g(w_0) \neq 0$. Allora $s = (w - w_0) g(w)^{1/k}$ è una coordinata locale in $w$ con $z - P(w_0) = s^k$. Invertendo, $w - w_0$ è una serie di potenze in $s$ con primo coefficiente $g(w_0)^{-1/k}$, e $s$ è una radice $k$-esima di $z - P(w_0)$.
4. $P'(w) = 3w^2 - 3$ si annulla in $\pm 1$, con valori critici $P(1) = -2$ e $P(-1) = 2$. Sopra $z = 2$ le radici sono $-1$, doppia, e $2$. Vicino a $-1$, $w + 1$ è una serie in $(z - 2)^{1/2}$, quindi un piccolo laccio attorno a $2$ scambia i due valori vicino a $-1$ e fissa quello vicino a $2$. Lo stesso vale in $-2$.
:::

::: solution exr:rsurf-compute
1. Il laccio $|x - 1| = 1/2$ racchiude solo la radice $1$, poiché le altre radici quinte dell'unità distano da essa almeno $2 \sin(\pi/5) > 1/2$. Il programma restituisce $-y_0 = -i \sqrt{31/32}$, entro la tolleranza.
2. Su $|x| \ge 2$, $y = x^{5/2} (1 - x^{-5})^{1/2}$, dove il secondo fattore ha un ramo a valore singolo, poiché $|x^{-5}| < 1$. Dopo un giro completo, $x^{5/2}$ guadagna il fattore $e^{5 \pi i} = -1$. Il programma restituisce $-\sqrt{31}$.
3. Ogni radice è una radice semplice di $x^5 - 1$, quindi ogni piccolo laccio scambia i due valori. Il laccio grande è il prodotto dei cinque lacci piccoli, cinque scambi, che è un solo scambio. È anche un piccolo laccio attorno a $\infty$, quindi anche $\infty$ è un punto di diramazione, l'unico punto sopra $x = \infty$ della Sezione 1.7.
:::

::: solution exr:rsurf-lean
Il lemma dà $c$ e un'equazione tra $f$ e la funzione costante di valore $c$. Poi `congrFun` valuta questa equazione in ogni punto.

```lean
import Mathlib.Geometry.Manifold.Complex

open scoped Manifold

example {M : Type*} [TopologicalSpace M] [ChartedSpace ℂ M] [IsManifold 𝓘(ℂ) 1 M]
    [CompactSpace M] [ConnectedSpace M] (f : M → ℂ) (hf : MDifferentiable 𝓘(ℂ) 𝓘(ℂ) f) :
    ∃ c : ℂ, ∀ x, f x = c := by
  obtain ⟨c, hc⟩ := hf.exists_eq_const_of_compactSpace
  exact ⟨c, fun x => congrFun hc x⟩
```
:::
