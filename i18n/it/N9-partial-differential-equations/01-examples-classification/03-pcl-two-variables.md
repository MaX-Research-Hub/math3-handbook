---
title: Equazioni del secondo ordine in due variabili
source: content/N9-partial-differential-equations/01-examples-classification/03-pcl-two-variables.md
source_hash: "12b4a109"
translator: agent
reviewed_by: ""
---

Questa sezione studia l'equazione
$$ a\, u_{xx} + 2b\, u_{xy} + c\, u_{yy} + H(x, y, u, u_x, u_y) = 0 $$ {#eq:pcl-second-order}
su un aperto $U \subseteq \mathbb{R}^2$. I coefficienti $a$, $b$, $c$ sono funzioni reali continue di $(x, y)$ con $(a, b, c) \ne (0, 0, 0)$ in ogni punto. Le soluzioni $u$ sono di classe $C^2$, quindi $u_{xy} = u_{yx}$ per il @thm:schwarz.

::: definition def:pcl-types (I tre tipi)
In un punto di $U$ l'@eq:pcl-second-order è

1. un'**equazione iperbolica** se $b^2 - ac > 0$;
2. un'**equazione parabolica** se $b^2 - ac = 0$;
3. un'**equazione ellittica** se $b^2 - ac < 0$.

Ha un tipo su $U$ se ha quel tipo in ogni punto di $U$.
:::

::: lean def:pcl-types
:::

Con $y = t$ l'equazione delle onde $c^2 u_{xx} - u_{tt} = 0$ ha $b^2 - ac = c^2 > 0$: è iperbolica. L'equazione del calore $k u_{xx} - u_t = 0$ ha $b = c = 0$: è parabolica. L'equazione di Laplace ha $b^2 - ac = -1$: è ellittica.

I nomi vengono dalle sezioni coniche. Con i numeri $p$ e $q$ al posto di $\partial_x$ e $\partial_y$, i termini di ordine $2$ danno la [[quadratic-form|forma quadratica]]
$$ Q(p, q) = a p^2 + 2b\, pq + c q^2 = \begin{bmatrix} p & q \end{bmatrix} \begin{bmatrix} a & b \\ b & c \end{bmatrix} \begin{bmatrix} p \\ q \end{bmatrix} . $$ {#eq:pcl-form}
La @fig:pcl-conics mostra le curve $Q = 1$ per le tre equazioni modello.

::: figure fig:pcl-conics {fig=n9-pcl-conics width=0.95}
L'insieme di livello $Q(p, q) = 1$. (a) $Q = p^2 + q^2$, ellittica: una curva chiusa. (b) $Q = p^2$, parabolica: due rette parallele. (c) $Q = p^2 - q^2$, iperbolica: due rami. Sulle rette tratteggiate in (c) $Q$ vale $0$.
:::

## Nuove coordinate

Un cambio di variabili vicino a un punto è una coppia $\xi = \xi(x, y)$, $\eta = \eta(x, y)$ di classe $C^2$ la cui [[jacobian-matrix|matrice jacobiana]] $J = \begin{bmatrix} \xi_x & \xi_y \\ \eta_x & \eta_y \end{bmatrix}$ è invertibile. Per il @thm:inverse-function ha vicino al punto un'inversa di classe $C^1$, e per la formula della derivata dell'inversa questa è di classe $C^2$. Scrivi $u(x, y) = v(\xi(x, y), \eta(x, y))$. La regola della catena dà $u_x = v_\xi \xi_x + v_\eta \eta_x$, e poi
$$ u_{xx} = v_{\xi\xi} \xi_x^2 + 2 v_{\xi\eta} \xi_x \eta_x + v_{\eta\eta} \eta_x^2 + v_\xi \xi_{xx} + v_\eta \eta_{xx} . $$ {#eq:pcl-uxx}
Le derivate $u_{xy}$ e $u_{yy}$ hanno la stessa forma. Gli ultimi due termini hanno ordine $1$ in $v$. Quindi la nuova equazione è $A v_{\xi\xi} + 2B v_{\xi\eta} + C v_{\eta\eta} + \dots = 0$, dove nei puntini ci sono solo $\xi$, $\eta$, $v$, $v_\xi$ e $v_\eta$, e
$$ \begin{aligned} A &= a \xi_x^2 + 2b\, \xi_x \xi_y + c \xi_y^2 , \\ B &= a \xi_x \eta_x + b (\xi_x \eta_y + \xi_y \eta_x) + c \xi_y \eta_y , \\ C &= a \eta_x^2 + 2b\, \eta_x \eta_y + c \eta_y^2 . \end{aligned} $$ {#eq:pcl-new-coefficients}
Quindi $A = Q(\nabla \xi)$ e $C = Q(\nabla \eta)$.

::: proposition prop:pcl-invariant (Il tipo non dipende dalle coordinate)
Con l'@eq:pcl-new-coefficients, $B^2 - AC = (\det J)^2 (b^2 - ac)$. Quindi un cambio di variabili conserva il tipo in ogni punto.
:::

::: proof
Sia $M$ la matrice di $Q$ nell'@eq:pcl-form. Le righe di $J$ sono $\nabla \xi$ e $\nabla \eta$, quindi l'@eq:pcl-new-coefficients dice che la nuova matrice è $J M J^{\mathsf T}$. Il suo determinante è $AC - B^2 = (\det J)^2 (ac - b^2)$, e $(\det J)^2 > 0$.
:::

::: lean prop:pcl-invariant
:::

L'@exr:pcl-invariant chiede una seconda dimostrazione, senza matrici.

::: example ex:pcl-wave-variables (L'equazione delle onde nelle variabili $x + ct$ e $x - ct$)
Prendi $c^2 u_{xx} - u_{tt} = 0$ sul piano, con $c > 0$, e poni $\xi = x + ct$, $\eta = x - ct$. I coefficienti sono $c^2$, $0$ e $-1$, e $\xi_x = \eta_x = 1$, $\xi_t = c$, $\eta_t = -c$. Quindi $A = c^2 - c^2 = 0$, $C = 0$ e $B = c^2 + c^2 = 2c^2$. Le derivate seconde di $\xi$ ed $\eta$ sono $0$, e l'equazione diventa $4c^2 v_{\xi\eta} = 0$.

Quindi $(v_\xi)_\eta = 0$, e $v_\xi = \varphi(\xi)$ per una certa funzione continua $\varphi$. Sia $F$ una primitiva di $\varphi$. Allora $(v - F(\xi))_\xi = 0$, quindi $v = F(\xi) + G(\eta)$ e
$$ u(x, t) = F(x + ct) + G(x - ct) . $$ {#eq:pcl-two-waves}
Ogni soluzione di classe $C^2$ è una somma di un'onda che va a sinistra e un'onda che va a destra. Viceversa, ogni $F$ e $G$ di classe $C^2$ dà una soluzione. D'Alembert trovò questa forma nel 1747 [@dalembert1747]. La @fig:pcl-characteristics mostra le due famiglie di rette.
:::

::: figure fig:pcl-characteristics {fig=n9-pcl-characteristics width=0.7}
Le caratteristiche dell'equazione delle onde con $c = 1$. Nell'@eq:pcl-two-waves, $F$ è costante su ogni retta tratteggiata e $G$ su ogni retta continua.
:::

## Curve su cui $Q = 0$

L'equazione delle onde è diventata semplice perché $Q(\nabla \xi) = Q(\nabla \eta) = 0$. Cerchiamo funzioni di questo tipo in generale. Sia $a \ne 0$, e sia $\varphi$ tale che $Q(\nabla \varphi) = 0$ e $\varphi_y \ne 0$. Una curva $y = y(x)$ su cui $\varphi$ è costante soddisfa $\varphi_x + \varphi_y y' = 0$. Sostituisci $\varphi_x = -y' \varphi_y$ in $Q(\nabla \varphi) = 0$ e dividi per $\varphi_y^2$:
$$ a\, y'^2 - 2b\, y' + c = 0 , \qquad y' = \frac{b \pm \sqrt{b^2 - ac}}{a} . $$ {#eq:pcl-characteristic-ode}
Le soluzioni di questa equazione ordinaria si chiamano caratteristiche dell'@eq:pcl-second-order. Ce ne sono due famiglie nel caso iperbolico, una nel caso parabolico e nessuna nel caso ellittico.

::: pitfall pit:pcl-sign (Il segno del termine medio)
L'equazione per $y'$ ha $-2b$. Per $u_{xx} + 2 u_{xy} - 3 u_{yy} = 0$ le pendenze risolvono $y'^2 - 2y' - 3 = 0$, quindi sono $3$ e $-1$, non $-3$ e $1$. Infatti $\varphi = y - 3x$ ha $\nabla \varphi = (-3, 1)$ e $Q(-3, 1) = 9 - 6 - 3 = 0$.
:::

::: lemma lem:pcl-first-integral (Una funzione costante sulle curve soluzione) {lean="none: Mathlib has no solution curves of a first-order linear equation in two variables and no first integrals"}
Sia $\lambda$ una funzione reale di classe $C^\infty$ vicino a $(x_0, y_0)$. Esiste una funzione $\varphi$ di classe $C^\infty$ vicino a $(x_0, y_0)$ tale che $\varphi_x + \lambda \varphi_y = 0$ e $\varphi_y \ne 0$.
:::

::: proof
Sia $Y(x; s)$ la soluzione di $y' = \lambda(x, y)$ con $y(x_0) = s$. Per il @thm:exu-picard-lindelof e il @cor:dep-ck esiste ed è di classe $C^\infty$ per $(x, s)$ vicino a $(x_0, y_0)$. L'applicazione $(x, s) \mapsto (x, Y(x; s))$ ha in $(x_0, y_0)$ il determinante jacobiano $\partial_s Y(x_0; y_0) = 1$. Per il @thm:inverse-function ha vicino a questo punto un'inversa $(x, y) \mapsto (x, \varphi(x, y))$, e $\varphi$ è di classe $C^\infty$, per la formula della derivata dell'inversa. Da $\varphi(x, Y(x; s)) = s$, la derivata in $x$ dà $\varphi_x + \lambda \varphi_y = 0$, e la derivata in $s$ dà $\varphi_y \, \partial_s Y = 1$, quindi $\varphi_y \ne 0$.
:::

## Forme canoniche

Una funzione reale è analitica reale vicino a un punto se è la somma di una serie di potenze in $x - x_0$ e $y - y_0$ che converge vicino al punto. Nel teorema seguente «termini inferiori» indica una funzione di $\xi$, $\eta$, $v$, $v_\xi$ e $v_\eta$.

::: theorem thm:pcl-canonical (Forme canoniche) {lean="none: needs local characteristic coordinates from the inverse function theorem and the change of variables in a second-order operator, which Mathlib does not have"}
Siano $a$, $b$, $c$ di classe $C^\infty$ vicino a un punto $P$ con $(a, b, c) \ne (0, 0, 0)$ in $P$. Supponi che l'@eq:pcl-second-order abbia lo stesso tipo in tutti i punti vicini a $P$. Allora esiste un cambio di variabili di classe $C^\infty$ vicino a $P$ tale che, dopo una divisione per una funzione senza zeri, l'equazione diventa:

1. $v_{\xi\eta} + \text{termini inferiori} = 0$ nel caso iperbolico;
2. $v_{\eta\eta} + \text{termini inferiori} = 0$ nel caso parabolico;
3. $v_{\xi\xi} + v_{\eta\eta} + \text{termini inferiori} = 0$ nel caso ellittico, se $a$, $b$, $c$ sono costanti o analitiche reali in un intorno di $P$.
:::

::: proof
Piano: il Passo 1 rende $a \ne 0$, e i Passi da 2 a 4 scelgono $\xi$ ed $\eta$ nei tre casi. Sia $d = b^2 - ac$ e $P = (x_0, y_0)$.

Passo 1: possiamo supporre $a(P) \ne 0$. Se $a(P) = 0$ e $c(P) \ne 0$, scambia $x$ e $y$. Se $a(P) = c(P) = 0$, allora $b(P) \ne 0$. Nelle variabili $x' = x + y$, $y' = y$ il nuovo primo coefficiente è $Q(1, 1) = 2b(P) \ne 0$. Entrambi i cambi sono lineari, quindi i coefficienti restano regolari, o costanti, o analitici reali, e il tipo non cambia. Lavoriamo vicino a $P$, dove $a \ne 0$.

Passo 2: il caso iperbolico. Qui $d > 0$, quindi $\lambda_\pm = (b \pm \sqrt d)/a$ sono di classe $C^\infty$, con $\lambda_+ \ne \lambda_-$ e $a \lambda_\pm^2 - 2b \lambda_\pm + c = 0$. Siano $\xi$ ed $\eta$ le funzioni del @lem:pcl-first-integral per $\lambda_+$ e $\lambda_-$. Allora $\xi_x = -\lambda_+ \xi_y$, quindi
$$ A = \xi_y^2 (a \lambda_+^2 - 2b \lambda_+ + c) = 0 , $$
e $C = 0$ nello stesso modo. Il determinante jacobiano è $\xi_x \eta_y - \xi_y \eta_x = (\lambda_- - \lambda_+) \xi_y \eta_y \ne 0$. Per la @prop:pcl-invariant $B^2 = (\det J)^2 d > 0$, quindi possiamo dividere l'equazione per $2B$.

Passo 3: il caso parabolico. Qui $d = 0$, e $\lambda = b/a$ è una radice doppia dell'equazione per la pendenza. Sia $\xi$ la funzione del @lem:pcl-first-integral per $\lambda$, e poni $\eta = x$. Allora $A = 0$ come nel Passo 2, e $\det J = \xi_x \cdot 0 - \xi_y \cdot 1 \ne 0$. Per la @prop:pcl-invariant $B^2 - AC = 0$, quindi $B = 0$. Infine, $C = Q(1, 0) = a \ne 0$, e dividiamo per $a$.

Passo 4: il caso ellittico. Qui $d < 0$. Poni $\lambda = (b + i\sqrt{-d})/a$, così di nuovo $a\lambda^2 - 2b\lambda + c = 0$. Supponi che una funzione complessa $\varphi$ di classe $C^\infty$ vicino a $P$ soddisfi
$$ \varphi_x + \lambda \varphi_y = 0 , \qquad \varphi_y(P) = 1 , $$ {#eq:pcl-complex-first-integral}
e poni $\xi = \operatorname{Re} \varphi$, $\eta = \operatorname{Im} \varphi$. Il calcolo del Passo 2 dà $a \varphi_x^2 + 2b \varphi_x \varphi_y + c \varphi_y^2 = 0$. Sostituisci $\varphi = \xi + i\eta$ in questa equazione. Per l'@eq:pcl-new-coefficients il primo membro è $A - C + 2iB$, quindi $A = C$ e $B = 0$. In $P$, $\xi_y = 1$ e $\eta_y = 0$, e $\eta_x = -\operatorname{Im} \lambda$. Quindi $\det J = \operatorname{Im} \lambda \ne 0$ in $P$, e vicino a $P$ per continuità. Per la @prop:pcl-invariant $A^2 = AC - B^2 > 0$, e dividiamo per $A$.

Resta da trovare $\varphi$. Se $a$, $b$, $c$ sono costanti, prendi $\varphi = y - \lambda x$. Ora supponi che siano analitici reali vicino a $P$. Le loro serie di potenze convergono anche per $x$ e $y$ complessi vicini a $x_0$ e $y_0$. Poiché $a \ne 0$ e $-d > 0$ in $P$, la formula per $\lambda$ dà una funzione continua vicino a $P$ in $\mathbb{C}^2$ e olomorfa in ogni variabile. Sia $|\lambda| \le K$ e $|\lambda_y| \le K$ per $|x - x_0| \le r$, $|y - y_0| \le r$. Scegli $h > 0$ con $h \le r$, $hK \le r/2$ e $hK \le \frac12$. Per $|z - x_0| \le h$ e $|s - y_0| \le r/2$ poni $Y_0 = s$ e
$$ Y_{k+1}(z; s) = s + \int_{x_0}^z \lambda(\zeta, Y_k(\zeta; s)) \, d\zeta , $$
con l'integrale lungo il segmento. Per induzione $|Y_k - y_0| \le r$. Ogni $Y_k$ è continua, e olomorfa in $z$ e in $s$ (@prop:cif-integral-holomorphic). La differenza di due valori di $\lambda$ nello stesso $\zeta$ è al più $K$ volte la distanza, quindi $\sup |Y_{k+1} - Y_k| \le \frac12 \sup |Y_k - Y_{k-1}|$. Quindi $Y_k$ converge uniformemente a una funzione $Y$, che è olomorfa in $z$ e in $s$ per il @thm:cif-weierstrass. Il limite soddisfa $Y_z = \lambda(z, Y)$ e $Y(x_0; s) = s$.

Per $x$ reale considera l'applicazione $(x, s) \mapsto (x, Y(x; s))$ di $\mathbb{R} \times \mathbb{C} = \mathbb{R}^3$. È di classe $C^\infty$: per la formula di Cauchy per le derivate (@thm:cif-derivative-formula) tutte le derivate di $Y$ in $z$ e $s$ sono continue, come mostra la dimostrazione del @lem:pcl-loss. Nel punto $(x_0, y_0)$ la derivata $\partial_s Y$ vale $1$, quindi la derivata dell'applicazione è invertibile. Per il @thm:inverse-function esiste un'inversa regolare $(x, y) \mapsto (x, \varphi(x, y))$ per $(x, y)$ vicino a $P$ in $\mathbb{R} \times \mathbb{C}$. Per $x$ fissato la funzione $y \mapsto \varphi(x, y)$ è l'inversa di una funzione olomorfa con derivata non nulla, quindi è olomorfa (@prop:conf-inverse). Come nel @lem:pcl-first-integral, la derivata di $\varphi(x, Y(x; s)) = s$ in $x$ dà $\varphi_x + \lambda \varphi_y = 0$. Poiché $\varphi(x_0, y) = y$, anche $\varphi_y(P) = 1$. Restringi $\varphi$ a $y$ reale.
:::

Se $H$ è lineare in $u$, $u_x$ e $u_y$, allora anche i termini inferiori sono lineari, per l'@eq:pcl-uxx. Nel caso iperbolico le variabili $\xi + \eta$ e $\xi - \eta$ danno una seconda forma, $v_{\xi\xi} - v_{\eta\eta} + \text{termini inferiori} = 0$.

::: remark rem:pcl-smooth-elliptic (Coefficienti lisci nel caso ellittico, enunciato)
La parte 3 è vera per tutti i coefficienti di classe $C^\infty$. La dimostrazione qui sopra non lo dà, poiché un $\lambda$ liscio non ha valori nei punti complessi. Le soluzioni di $A = C$, $B = 0$ si chiamano coordinate isoterme, e Chern dimostra che esistono [@chern1955].
:::

## Un'equazione che cambia tipo

::: example ex:pcl-tricomi (L'equazione di Tricomi)
L'equazione di Tricomi è $y u_{xx} + u_{yy} = 0$. Qui $a = y$, $b = 0$, $c = 1$ e $b^2 - ac = -y$. Quindi è iperbolica per $y < 0$, parabolica sulla retta $y = 0$ ed ellittica per $y > 0$.

Per $y < 0$ l'@eq:pcl-characteristic-ode è $y\, y'^2 + 1 = 0$, cioè $\frac{dx}{dy} = \pm \sqrt{-y}$. Le soluzioni sono
$$ x \pm \tfrac23 (-y)^{3/2} = \text{const} . $$ {#eq:pcl-tricomi-curves}
In un punto $(x_0, 0)$ due di queste curve si incontrano con una tangente verticale comune. Per $\xi = x + \frac23 (-y)^{3/2}$, $\eta = x - \frac23 (-y)^{3/2}$ e $s = \sqrt{-y}$ valgono $\xi_y = -s$, $\eta_y = s$, $\xi_{yy} = \frac{1}{2s}$ e $\eta_{yy} = -\frac{1}{2s}$. Quindi $A = C = 0$ e $B = -2s^2$. L'equazione diventa $-4s^2 v_{\xi\eta} + \frac{1}{2s} (v_\xi - v_\eta) = 0$. Poiché $\xi - \eta = \frac43 s^3$, questa diventa
$$ v_{\xi\eta} = \frac{v_\xi - v_\eta}{6 (\xi - \eta)} . $$
Il coefficiente non ha limite sulla retta $y = 0$, dove $\xi = \eta$ e il tipo cambia. La @fig:pcl-tricomi mostra le curve.
:::

::: figure fig:pcl-tricomi {fig=n9-pcl-tricomi width=0.85}
L'equazione di Tricomi. Sopra la retta $y = 0$ non ci sono caratteristiche reali. Sotto, le due famiglie dell'@eq:pcl-tricomi-curves partono in verticale dalla retta.
:::

::: check chk:pcl-two-variables
1. Trova il tipo di $u_{xx} + 2x u_{xy} + y u_{yy} = 0$ nei punti $(2, 1)$, $(1, 1)$ e $(0, 1)$.
2. Trova le caratteristiche di $u_{xx} - 4 u_{yy} = 0$, e tutte le sue soluzioni di classe $C^2$ sul piano.
3. Perché un cambio di variabili non può portare l'equazione del calore nella forma $v_{\xi\xi} + v_{\eta\eta} + \dots = 0$?
:::
