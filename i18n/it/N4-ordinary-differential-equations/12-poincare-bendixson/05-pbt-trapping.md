---
title: Regioni intrappolanti
source: content/N4-ordinary-differential-equations/12-poincare-bendixson/05-pbt-trapping.md
source_hash: "434ff5a3"
translator: agent
reviewed_by: ""
---

Per usare il @thm:pbt-poincare-bendixson abbiamo bisogno di una soluzione che resti in un insieme compatto e di un motivo per cui il suo insieme limite non contenga equilibri. Entrambi vengono da una regione in cui il flusso entra e da cui non può uscire.

::: definition def:pbt-trapping (Regione intrappolante)
Una **regione intrappolante** per l'@eq:pbt-system è un insieme compatto $K \subseteq W$ positivamente invariante: $\varphi_t(\boldsymbol{\xi})$ esiste e appartiene a $K$ per ogni $\boldsymbol{\xi} \in K$ e $t \ge 0$.
:::

::: lean def:pbt-trapping
:::

Basta verificare il bordo.

::: lemma lem:pbt-boundary (Verifica del bordo)
Sia $K \subseteq W$ compatto e supponiamo che per ogni punto $\mathbf{q}$ del bordo di $K$ esista un $\delta > 0$ tale che $\varphi_t(\mathbf{q}) \in K$ per $0 \le t < \delta$. Allora $K$ è una regione intrappolante.
:::

::: proof
Sia $\boldsymbol{\xi} \in K$ e sia $t^*$ l'estremo superiore dei tempi $s$ nell'intervallo di esistenza tali che $\varphi_t(\boldsymbol{\xi}) \in K$ per $0 \le t \le s$. Finché la soluzione resta nell'insieme compatto $K$ non può terminare, per il @thm:exu-blowup, quindi se $t^* < \infty$ la soluzione esiste in $t^*$ e $\mathbf{q} = \varphi_{t^*}(\boldsymbol{\xi}) \in K$ poiché $K$ è chiuso. Se $\mathbf{q}$ è un punto interno di $K$, per continuità la soluzione resta in $K$ ancora un po'. Se $\mathbf{q}$ sta sul bordo, per ipotesi resta in $K$ per $t^* \le t < t^* + \delta$. Entrambi i casi contraddicono la scelta di $t^*$, quindi $t^* = \infty$.
:::

L'ipotesi è verificata in un punto $\mathbf{q}$ di un pezzo liscio del bordo in cui $\mathbf{f}(\mathbf{q})$ punta strettamente verso l'interno di $K$, e nei punti in cui il bordo è esso stesso un pezzo di un'orbita. Agli angoli e nei punti in cui $\mathbf{f}$ è tangente al bordo serve un'analisi separata.

## Un anello

::: example ex:pbt-annulus (Un ciclo in un anello)
Consideriamo
$$ x' = x - y - x^3 , \qquad y' = x + y - y^3 . $$ {#eq:pbt-annulus}
Per l'@eq:pbt-polar-rules,
$$ r r' = x^2 - x^4 + y^2 - y^4 = r^2 - r^4 c(\theta) , \qquad c(\theta) = \cos^4 \theta + \sin^4 \theta , $$
e $c(\theta) = 1 - \frac12 \sin^2 2\theta$ appartiene a $[\frac12, 1]$. Inoltre $r^2 \theta' = x y' - y x' = r^2 + x y (x^2 - y^2)$, quindi
$$ \theta' = 1 + \tfrac14 r^2 \sin 4\theta \ge 1 - \tfrac14 r^2 . $$
Sulla circonferenza $r = \frac12$ si ottiene $r' = \frac12 (1 - \frac14 c) > 0$, e sulla circonferenza $r = \frac32$ si ottiene $r' = \frac32 (1 - \frac94 c) < 0$, poiché $\frac94 c \ge \frac98$. Quindi il campo punta strettamente verso l'interno dell'anello chiuso $K = \{ \frac12 \le r \le \frac32 \}$ su entrambe le circonferenze, e $K$ è una regione intrappolante per il @lem:pbt-boundary. In $K$ si ha $\theta' \ge 1 - \frac{9}{16} > 0$, quindi $K$ non contiene equilibri. Per ogni $\boldsymbol{\xi} \in K$ l'insieme limite $\omega(\boldsymbol{\xi})$ appartiene a $K$, e il @thm:pbt-poincare-bendixson mostra che è un'orbita periodica.

Ce n'è una sola. Nel punto in cui il raggio di un'orbita periodica è minimo, $r' = 0$, quindi $r^2 c(\theta) = 1$ e $r \ge 1$. Anche nel punto in cui è massimo vale $r^2 c(\theta) = 1$, e $r \le \sqrt 2$. Quindi ogni orbita periodica in $K$ sta nell'anello $D = \{ 0.9 < r < 1.5 \}$, dove la divergenza $2 - 3r^2$ è negativa. Per l'@exr:phpl-dulac-annulus con la funzione di Dulac $B = 1$, l'anello $D$ contiene al massimo un'orbita chiusa. Il ciclo calcolato ha periodo $6.8513$ e raggiunge $|x| = 1.1470$.
:::

## Equilibri repulsivi

Una regione intrappolante può contenere equilibri, purché nessun insieme limite possa contenerli.

::: theorem thm:pbt-trapping (Un ciclo in una regione intrappolante)
Sia $K$ una regione intrappolante che contiene un punto che non è un equilibrio e supponiamo che ogni equilibrio in $K$ sia repulsivo: entrambi gli autovalori della sua matrice jacobiana hanno parte reale positiva. Allora $K$ contiene un'orbita periodica.
:::

::: proof
Sia $\boldsymbol{\xi} \in K$ un punto che non è un equilibrio. La sua soluzione resta in $K$ per $t \ge 0$. Supponiamo che $\omega(\boldsymbol{\xi})$ contenga un equilibrio $\mathbf{p}$, e siano $\delta$, $C$ e $\mu$ come nella @prop:lzn-repelling. Esistono tempi $t_k \to \infty$ con $|\varphi_{t_k}(\boldsymbol{\xi}) - \mathbf{p}| < \delta$, e allora
$$ |\boldsymbol{\xi} - \mathbf{p}| = |\varphi_{-t_k}(\varphi_{t_k}(\boldsymbol{\xi})) - \mathbf{p}| \le C e^{-\mu t_k} \delta \to 0 . $$
Quindi $\boldsymbol{\xi} = \mathbf{p}$, una contraddizione. Perciò $\omega(\boldsymbol{\xi})$ non contiene equilibri ed è un'orbita periodica in $K$ per il @thm:pbt-poincare-bendixson.
:::

Nel piano, entrambi gli autovalori di una matrice $2 \times 2$ hanno parte reale positiva esattamente quando la sua traccia e il suo determinante sono positivi (@sec:lsys-planar). Il teorema non dice nulla sul numero di orbite periodiche; per il @thm:phpl-orbit-encloses ciascuna di esse circonda un equilibrio.

::: example ex:pbt-glycolysis (Oscillazioni nella glicolisi)
Il modello di Sel'kov di uno stadio della glicolisi, la decomposizione degli zuccheri in una cellula, è
$$ x' = -x + a y + x^2 y , \qquad y' = b - a y - x^2 y , $$ {#eq:pbt-glycolysis}
dove $x$ e $y$ sono le concentrazioni di due sostanze chimiche, ADP e F6P, e $a, b > 0$. Le due nullcline sono $y = x / (a + x^2)$, dove $x' = 0$, e $y = b / (a + x^2)$, dove $y' = 0$. Sommando le equazioni si ottiene $(x + y)' = b - x$, quindi l'unico equilibrio è $\mathbf{p} = (b, b / (a + b^2))$. La sua matrice jacobiana è
$$ \begin{pmatrix} -1 + 2xy & a + x^2 \\ -2xy & -(a + x^2) \end{pmatrix} , $$
con determinante $a + b^2 > 0$ in $\mathbf{p}$ e traccia
$$ \tau = -\frac{b^4 + (2a - 1) b^2 + a + a^2}{a + b^2} . $$
Per $a = 0.08$ e $b = 0.6$ il numeratore vale $0.1296 - 0.3024 + 0.0864 = -0.0864$, quindi $\tau > 0$ e $\mathbf{p}$ è repulsivo.

Una regione intrappolante è il pentagono $K$ della @fig:pbt-glycolysis, delimitato da cinque segmenti.

- Sul lato $x = 0$, $0 \le y \le b/a$, si ha $x' = a y \ge 0$.
- Sul lato $y = 0$ si ha $y' = b > 0$.
- Sul lato $y = b/a$, $0 \le x \le b$, si ha $y' = -x^2 b / a \le 0$.
- Dall'angolo $(b, b/a)$ un lato di pendenza $-1$ scende fino alla nullcline $y = x/(a + x^2)$. Su di esso $x \ge b$, quindi $(x + y)' = b - x \le 0$.
- Da lì un lato verticale scende fino all'asse $x$. Su di esso $y \le x / (a + x^2)$, quindi $x' \le 0$.

Quindi in ogni punto del bordo il campo punta verso l'interno di $K$ o lungo il bordo. Nei punti in cui è tangente serve l'analisi separata di cui si diceva dopo il @lem:pbt-boundary, e la svolge l'@exr:pbt-glycolysis-corners. Per il @thm:pbt-trapping, $K$ contiene un'orbita periodica. Il ciclo calcolato ha periodo $9.6226$, con $x$ compreso tra $0.245$ e $1.518$. Le concentrazioni oscillano, come avviene nelle cellule di lievito.
:::

::: figure fig:pbt-glycolysis {fig=n4-pbt-glycolysis width=0.7}
Il modello della glicolisi @eq:pbt-glycolysis con $a = 0.08$ e $b = 0.6$. Il pentagono $K$ (grigio) è una regione intrappolante, le nullcline sono tratteggiate e l'equilibrio $\mathbf{p}$ è repulsivo. Le soluzioni interne ed esterne tendono al ciclo (in colore).
:::

## Il ciclo di van der Pol

Per il sistema di van der Pol nessuna circonferenza e nessun poligono semplice fa da regione intrappolante, poiché il flusso ruota attorno all'origine e l'attrito cambia segno. L'equazione è il caso $g(x) = \mu (x^2 - 1)$, $h(x) = x$ dell'**equazione di Liénard** $x'' + g(x) x' + h(x) = 0$, e il cambio di variabili di Liénard dà un piano più adatto. Sia
$$ F(x) = \mu \Big( \frac{x^3}{3} - x \Big) , \qquad y = x' + F(x) . $$
Allora $y' = x'' + \mu (x^2 - 1) x' = -x$ per ogni soluzione di $x'' - \mu (1 - x^2) x' + x = 0$, quindi
$$ x' = y - F(x) , \qquad y' = -x . $$ {#eq:pbt-lienard-plane}
L'applicazione $(x, x') \mapsto (x, x' + F(x))$ è un diffeomorfismo del piano che trasforma le orbite dell'@eq:pbt-van-der-pol in quelle dell'@eq:pbt-lienard-plane, quindi le orbite periodiche corrispondono. Il sistema è simmetrico: poiché $F$ è dispari, $(x(t), y(t))$ è una soluzione esattamente quando $(-x(t), -y(t))$ lo è.

::: proposition prop:pbt-van-der-pol (L'equazione di van der Pol ha un ciclo)
Per ogni $\mu > 0$ il sistema di van der Pol @eq:pbt-van-der-pol ha un'orbita periodica.
:::

::: proof
Lavoriamo nel piano dell'@eq:pbt-lienard-plane, con $E = \frac12 (x^2 + y^2)$, per cui
$$ \frac{dE}{dt} = x (y - F(x)) - y x = -x F(x) , \qquad dE = F(x) \, dy . $$ {#eq:pbt-lienard-energy}
La seconda forma vale lungo le soluzioni con $x > 0$, dove $y' = -x < 0$ e $y$ può fare da parametro.

*La semiorbita.* Sia $\alpha > 0$. La soluzione da $(0, \alpha)$ si muove a destra, con $x' = \alpha > 0$. Finché sta sopra la curva $y = F(x)$ si muove a destra e in basso. Poiché lì $y \le \alpha$, $x$ resta sotto la radice di $F(x) = \alpha$, e $y' = -x$ si mantiene lontano da $0$, quindi la soluzione raggiunge la curva. La attraversa verticalmente e poi si muove a sinistra e in basso, sotto la curva, fino a raggiungere l'asse $y$ in un punto $(0, -\beta)$ con $\beta > 0$. Chiamiamo questa semiorbita $\Gamma_\alpha^+$. Su di essa $x$ cresce fino al suo valore massimo e poi decresce, e $y$ decresce.

*Il bilancio di energia.* Lungo $\Gamma_\alpha^+$,
$$ \tfrac12 (\beta^2 - \alpha^2) = \Delta E . $$
Sia $b = 2\sqrt3$, con $F(b) = 6 \sqrt3 \mu$ e $b^2/2 = 6$, e sia $\alpha \ge 7 + 6\sqrt3 \mu$. Su $[0, b]$ si ha $F \le F(b)$. Finché $y \ge \alpha - 6$ nella parte superiore di $\Gamma_\alpha^+$ con $0 \le x \le b$, si ha $y - F(x) \ge 1$ e $|dy/dx| = x / (y - F(x)) \le x$, quindi $y \ge \alpha - x^2/2 \ge \alpha - 6$. Perciò la semiorbita raggiunge $x = b$ in un punto $(b, y_1)$ con $y_1 \ge \alpha - 6$, e torna a $x = b$ in un punto $(b, y_2)$ con $y_2 < F(b)$. Spezziamo $\Gamma_\alpha^+$ in questi due punti in tre pezzi.

1. Sul primo pezzo, $dt = dx / (y - F)$ con $y - F \ge 1$, e $-x F(x) = \mu x^2 (1 - x^2/3)$ è positivo solo per $0 < x < \sqrt 3$. Quindi
$$ \Delta E_1 \le \int_0^{\sqrt3} \mu x^2 \Big( 1 - \frac{x^2}{3} \Big) dx = \frac{2\sqrt3}{5} \mu . $$
2. Sul secondo pezzo $x \ge b$, quindi $F(x) \ge F(b)$, e $y$ scende da $y_1$ a $y_2$. Per l'@eq:pbt-lienard-energy,
$$ \Delta E_2 = -\int_{y_2}^{y_1} F \, dy \le -6\sqrt3 \mu \, (y_1 - y_2) \le -6\sqrt3 \mu \, (\alpha - 6 - 6\sqrt3 \mu) . $$
3. Sul terzo pezzo $0 \le x \le b$, e $-F(x) \le -F(1) = \frac23 \mu$, mentre $y$ scende da $y_2 < 6\sqrt3\mu$ a $-\beta$. Quindi
$$ \Delta E_3 = \int_{-\beta}^{y_2} (-F) \, dy \le \tfrac23 \mu \, (6\sqrt3 \mu + \beta) . $$

Sommando, e scrivendo $\frac23 \mu \beta = \frac23 \mu (\beta - \alpha) + \frac23 \mu \alpha$,
$$ (\beta - \alpha) \Big( \frac{\beta + \alpha}{2} - \frac{2\mu}{3} \Big) \le c - \Big( 6\sqrt3 - \frac23 \Big) \mu \alpha , $$ {#eq:pbt-lienard-balance}
dove $c = \frac{2\sqrt3}{5} \mu + 36\sqrt3 \mu + (108 + 4\sqrt3) \mu^2$ non dipende da $\alpha$. Scegliamo $\alpha$ abbastanza grande perché il membro di destra sia negativo e $\alpha > \frac23 \mu$. Se $\beta \ge \alpha$, il membro di sinistra sarebbe almeno $0$. Quindi $\beta < \alpha$.

*La regione intrappolante.* Per simmetria, la soluzione da $(0, -\alpha)$ segue l'immagine simmetrica $\Gamma_\alpha^- = -\Gamma_\alpha^+$ fino a $(0, \beta)$. Poiché $y$ è monotona su ciascuna semiorbita, $\Gamma_\alpha^+$ è il grafico $x = X(y) > 0$, $-\beta < y < \alpha$, e $\Gamma_\alpha^-$ è il grafico $x = -X(-y)$, $-\alpha < y < \beta$. Sia $X_+ = X$ su $(-\beta, \alpha)$ e $X_+ = 0$ altrove, e $X_-(y) = X_+(-y)$. Allora
$$ K = \{ (x, y) : -\alpha \le y \le \alpha , \ -X_-(y) \le x \le X_+(y) \} $$
è compatto. Il suo bordo è costituito dalle due semiorbite e dai due segmenti $\{0\} \times [\beta, \alpha]$ e $\{0\} \times [-\alpha, -\beta]$, come mostra la @fig:pbt-trapping. Una soluzione su una semiorbita vi resta finché non raggiunge l'asse $y$. Sul segmento superiore il campo è $(y, 0)$ con $y > 0$, e su quello inferiore è $(y, 0)$ con $y < 0$, e in entrambi i casi punta verso l'interno di $K$. Per il @lem:pbt-boundary, $K$ è una regione intrappolante.

*L'equilibrio.* L'unico equilibrio dell'@eq:pbt-lienard-plane è $\mathbf{0}$, con matrice jacobiana $\begin{pmatrix} \mu & 1 \\ -1 & 0 \end{pmatrix}$, la cui traccia $\mu$ e il cui determinante $1$ sono positivi. Quindi è repulsivo, e il @thm:pbt-trapping dà un'orbita periodica in $K$.
:::

::: figure fig:pbt-trapping {fig=n4-pbt-trapping width=0.7}
La regione intrappolante $K$ (grigio) della dimostrazione della @prop:pbt-van-der-pol per $\mu = 1$ nel piano di Liénard, con $\alpha = 4$. La semiorbita da $(0, 4)$ attraversa la cubica $y = F(x)$ (tratteggiata) e raggiunge l'asse $y$ in $(0, -\beta)$ con $\beta < 4$; la sua immagine simmetrica chiude la regione. Il ciclo (in colore) sta all'interno. Le stime grossolane della dimostrazione richiedono qui $\alpha > 18.3$.
:::

L'applicazione $\alpha \mapsto \beta$ offre una seconda lettura della dimostrazione. Per $\alpha$ piccolo la semiorbita resta nella striscia $|x| < \sqrt 3$, dove $dE/dt = -x F(x) > 0$, quindi $\beta > \alpha$. Per $\alpha$ grande la dimostrazione dà $\beta < \alpha$. L'applicazione è continua, quindi ha un punto fisso $\alpha^*$, e la semiorbita da $(0, \alpha^*)$ insieme alla sua immagine simmetrica è un'orbita chiusa. La dimostrazione garantisce solo l'esistenza. L'unicità richiede uno studio più fine di questa applicazione, e la @sec:pbt-poincare-map enuncia il risultato.

::: check chk:pbt-trapping
1. Il disco chiuso $r \le 2$ è una regione intrappolante per l'@eq:pbt-polar? Soddisfa le ipotesi del @thm:pbt-trapping?
2. Per l'anello dell'@ex:pbt-annulus, perché il @thm:pbt-poincare-bendixson si applica direttamente, senza il @thm:pbt-trapping?
3. Nel piano di Liénard con $\mu = 1$, calcola $dE/dt$ nel punto $(2, 0)$. L'energia cresce?
:::
