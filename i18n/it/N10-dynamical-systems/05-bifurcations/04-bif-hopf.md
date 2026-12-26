---
title: La biforcazione di Hopf
source: content/N10-dynamical-systems/05-bifurcations/04-bif-hopf.md
source_hash: "38a83942"
translator: agent
reviewed_by: ""
---

N4 enuncia il teorema della biforcazione di Hopf (@thm:lzn-hopf) e rimanda ai libri per la dimostrazione e per il numero $a$. Con la forma normale (@eq:bif-hopf-polar) possiamo ora trattare l'una e l'altro. Questa sezione dà una formula per $a$ in termini dei coefficienti di Taylor, dimostra il teorema con un'applicazione di Poincaré su un raggio e descrive ciò che accade quando $a > 0$.

## Il primo coefficiente di Ljapunov

Sia $x' = F(x, y)$, $y' = G(x, y)$ un campo vettoriale nel piano con un equilibrio in $0$ i cui autovalori sono $\pm i\omega$, $\omega > 0$. Un cambio lineare di coordinate porta la parte lineare nella forma $x' = -\omega y$, $y' = \omega x$, una rotazione in senso antiorario; l'@alg:bif-lyapunov-coefficient mostra un modo per farlo. Allora
$$ x' = -\omega y + f(x, y) , \qquad y' = \omega x + g(x, y) , $$ {#eq:bif-hopf-coordinates}
dove $f$ e $g$ e le loro derivate prime si annullano in $0$.

::: definition def:bif-lyapunov-coefficient (Primo coefficiente di Ljapunov)
Per il sistema dell'@eq:bif-hopf-coordinates, con tutte le derivate valutate in $0$, il **primo coefficiente di Ljapunov** è
$$ a = \tfrac{1}{16} \big( f_{xxx} + f_{xyy} + g_{xxy} + g_{yyy} \big) + \tfrac{1}{16\omega} \big( f_{xy}(f_{xx} + f_{yy}) - g_{xy}(g_{xx} + g_{yy}) - f_{xx} g_{xx} + f_{yy} g_{yy} \big) . $$ {#eq:bif-lyapunov-coefficient}
:::

Questo è il numero $a = \operatorname{Re} c_1$ della forma normale (@eq:bif-hopf-normal) nel parametro critico. Trovare il cambio di variabili che elimina i termini quadratici, e poi il coefficiente cubico che rimane, è lungo ma diretto; il risultato è l'@eq:bif-lyapunov-coefficient [@guckenheimer1983, Sezione 3.4]. Quando $f$ e $g$ non hanno termini quadratici, la seconda parentesi si annulla, e l'@exr:bif-hopf-average ricava la prima dalla media di $r'$ su un giro completo.

Il valore di $a$ dipende dalle coordinate. Un cambio lineare che conserva la forma dell'@eq:bif-hopf-coordinates è una rotazione seguita da un cambio di scala $x \mapsto kx$, e il cambio di scala moltiplica $a$ per $k^{-2}$. Quindi solo il segno di $a$ è una proprietà del sistema. Il raggio dell'orbita periodica, che dipende da $a$, è misurato nelle stesse coordinate.

::: example ex:bif-van-der-pol (L'equazione di van der Pol)
L'equazione $x'' - (\mu - x^2) x' + x = 0$ è il sistema $x' = y$, $y' = -x + (\mu - x^2) y$. In $0$ la matrice jacobiana $\left(\begin{smallmatrix} 0 & 1 \\ -1 & \mu \end{smallmatrix}\right)$ ha autovalori $\frac{\mu}{2} \pm i\sqrt{1 - \mu^2/4}$, quindi $\alpha(\mu) = \mu/2$ e $\omega(0) = 1$. Per $\mu = 0$ la rotazione va nel verso sbagliato, e $v = -y$ porta il sistema nell'@eq:bif-hopf-coordinates: $x' = -v$, $v' = x - x^2 v$. Quindi $f = 0$ e $g = -x^2 v$, con $g_{xxv} = -2$ e tutte le altre derivate nell'@eq:bif-lyapunov-coefficient nulle. Quindi $a = -\frac18$. Per il @thm:bif-hopf qui sotto nasce un'orbita periodica stabile quando $\mu$ attraversa $0$, con raggio
$$ \sqrt{\frac{\alpha'(0) \mu}{|a|}} = \sqrt{\tfrac12 \cdot 8 \mu} = 2\sqrt\mu $$
al primo ordine. La @fig:bif-hopf-super confronta questo valore con le orbite calcolate numericamente.
:::

::: figure fig:bif-hopf-super {fig=n10-bif-hopf-super panels=3 width=1.0}
L'equazione di van der Pol $x' = y$, $y' = -x + (\mu - x^2)y$. (a) Per $\mu = -0.1$ la soluzione da $(1, 0)$ entra a spirale nel fuoco stabile. (b) Per $\mu = 0.2$ le soluzioni da $(0.1, 0)$ e $(1.6, 0)$ si avvicinano all'orbita periodica (in colore), che incontra l'asse $x$ positivo in $0.8946$, vicino alla previsione $2\sqrt{0.2} = 0.8944$. (c) L'ampiezza, il valore massimo di $x$ sull'orbita periodica, in funzione di $\mu$ (punti), e la curva $2\sqrt\mu$.
:::

::: example ex:bif-brusselator (Il Brusselatore)
Il modello di Prigogine e Lefever di una reazione chimica oscillante [@prigogine1968] è
$$ x' = A - (B + 1)x + x^2 y , \qquad y' = Bx - x^2 y , $$
con costanti $A, B > 0$. Il suo unico equilibrio è $(A, B/A)$, con matrice jacobiana
$$ J = \begin{pmatrix} B - 1 & A^2 \\ -B & -A^2 \end{pmatrix} , \qquad \operatorname{tr} J = B - 1 - A^2 , \quad \det J = A^2 . $$
Con $B$ come parametro, gli autovalori sono complessi vicino a $B_c = 1 + A^2$, con $\alpha(B) = \frac12 (B - B_c)$ e $\omega(B_c) = A$. Nelle coordinate $X = x - A$ e $Y = -A\big( (x - A) + (y - B/A) \big)$ il sistema per $B = B_c$ assume la forma dell'@eq:bif-hopf-coordinates con $\omega = A$, $g = 0$ e
$$ f = \Big( \frac1A - A \Big) X^2 - 2XY - X^3 - \frac1A X^2 Y . $$
Quindi $f_{xx} = 2/A - 2A$, $f_{xy} = -2$, $f_{yy} = 0$, $f_{xxx} = -6$, $f_{xyy} = 0$, e
$$ a = \frac{-6}{16} + \frac{-2(2/A - 2A)}{16A} = -\frac{A^2 + 2}{8A^2} . $$
Quindi $a < 0$ per ogni $A$: al crescere di $B$ oltre $1 + A^2$, l'equilibrio perde la stabilità e appare un'oscillazione stabile (@exr:bif-brusselator).
:::

::: algorithm alg:bif-lyapunov-coefficient (Il primo coefficiente di Ljapunov)
1. In ingresso: un campo vettoriale nel piano $V$ e un equilibrio $p$ la cui matrice jacobiana $J$ ha traccia $0$ e determinante $\omega^2 > 0$.
2. Sia $v + iw$ un autovettore di $J$ per $i\omega$; se $P$ è la matrice con colonne $w$ e $v$, nelle coordinate $u$ definite da $x = p + Pu$ la parte lineare è $u' = (-\omega u_2, \omega u_1)$.
3. Scrivi il campo nelle coordinate $u$ come $(-\omega u_2 + f, \; \omega u_1 + g)$.
4. Calcola le derivate di $f$ e $g$ di ordine $2$ e $3$ in $0$, con differenze centrali di passo $h$.
5. In uscita: $\omega$ e $a$, dall'@eq:bif-lyapunov-coefficient.
:::

```go file=examples/N10/continuation/continuation.go region=lyapunov
f := func(x, y float64) float64 { r, _ := U(x, y); return r + omega*y }
g := func(x, y float64) float64 { _, r := U(x, y); return r - omega*x }
a = Taylor(f, g).Coefficient(omega)
```

Il passo 2 funziona perché $J(v + iw) = i\omega(v + iw)$ dà $Jv = -\omega w$ e $Jw = \omega v$, quindi $J P = P \left(\begin{smallmatrix} 0 & -\omega \\ \omega & 0 \end{smallmatrix}\right)$. L'autovettore è determinato solo a meno di un fattore complesso, e il programma lo normalizza in modo che $|v|^2 + |w|^2 = 2$. Nelle sue coordinate il Brusselatore con $A = 1$ ha $a = -\frac14$ invece di $-\frac38$, con lo stesso segno. Il test del programma segue anche il campo per un giro da $(r_0, 0)$ con $r_0 = 0.01$, e verifica che lo spostamento sia vicino a $2\pi a r_0^3/\omega$, come prevede l'@eq:bif-hopf-displacement qui sotto.

## Il teorema

::: theorem thm:bif-hopf (Biforcazione di Hopf)
Sia $V(x, \mu)$ una famiglia di classe $C^\infty$ di campi vettoriali su $\mathbb{R}^2$ con $V(0, \mu) = 0$. Supponi che $D_x V(0, \mu)$ abbia autovalori $\alpha(\mu) \pm i\omega(\mu)$ con $\alpha(0) = 0$, $\omega(0) > 0$ e $\alpha'(0) \ne 0$, e che il primo coefficiente di Ljapunov $a$ in $\mu = 0$ non sia $0$. Allora esistono un intorno $U$ di $0$ e un $\mu_0 > 0$ tali che per $0 < |\mu| < \mu_0$:

1. se $\alpha'(0)\mu / a < 0$, il campo $V_\mu$ ha esattamente un'orbita periodica in $U$. Il suo raggio, nelle coordinate dell'@eq:bif-hopf-polar, è $\sqrt{-\alpha'(0)\mu/a} \, (1 + o(1))$, e il suo periodo è $2\pi/\omega(0) + o(1)$. L'orbita attira le soluzioni vicine se $a < 0$ e le respinge se $a > 0$;
2. se $\alpha'(0)\mu / a > 0$, il campo $V_\mu$ non ha orbite periodiche in $U$.
:::

::: proof
Un cambio lineare di coordinate che dipende liscamente da $\mu$ porta $D_x V(0, \mu)$ nella forma $\left(\begin{smallmatrix} \alpha & -\omega \\ \omega & \alpha \end{smallmatrix}\right)$. Per il @thm:bif-normal-form, un ulteriore cambio $x = y + h_2(y) + h_3(y) + h_4(y)$, dipendente liscamente da $\mu$, dà la forma polare (@eq:bif-hopf-polar), e $a(0)$ è il primo coefficiente di Ljapunov. Le coordinate polari sono singolari in $0$, ma $r' = \cos\theta \, x' + \sin\theta \, y'$ e $\theta' = (\cos\theta \, y' - \sin\theta \, x')/r$ sono funzioni lisce di $(r, \theta, \mu)$, anche per $r \le 0$, perché $x'$ e $y'$ si annullano in $0$. Vicino a $r = 0$ vale $\theta' > \omega(0)/2 > 0$, quindi possiamo usare $\theta$ come tempo:
$$ \frac{dr}{d\theta} = R(r, \theta, \mu) = \frac{\alpha(\mu) r + a(\mu) r^3 + O(r^4)}{\omega(\mu) + O(r)} . $$
Sia $r(\theta; r_0, \mu)$ la soluzione con $r(0) = r_0$, e $P(r_0, \mu) = r(2\pi; r_0, \mu)$. Questa è l'applicazione di Poincaré dell'asse $x$ positivo (@thm:orb-poincare-map). È liscia, e $P(0, \mu) = 0$ poiché $R(0, \theta, \mu) = 0$. Quindi lo **spostamento**
$$ D(r_0, \mu) = \frac{P(r_0, \mu) - r_0}{r_0} = \int_0^1 P_r(s r_0, \mu) \, ds - 1 $$
è liscio, anche in $r_0 = 0$.

Un'orbita periodica in un piccolo disco attorno a $0$ compie un giro attorno a $0$, poiché $\theta$ cresce, e incontra l'asse positivo in un punto fisso di $P$. Viceversa un punto fisso $r_0 > 0$ di $P$ dà un'orbita periodica. Un punto dell'asse che ritorna dopo più giri è già un punto fisso di $P$, perché $P$ è crescente in $r_0$. Infatti soluzioni diverse dell'equazione scalare per $r$ non possono intersecarsi. Quindi le orbite periodiche vicino a $0$ corrispondono agli zeri di $D$ con $r_0 > 0$.

Servono tre valori di $D$. Su $r = 0$ l'equazione lineare $dr/d\theta = (\alpha/\omega) r$ dà $P_r(0, \mu) = e^{2\pi\alpha(\mu)/\omega(\mu)}$, quindi
$$ D(0, \mu) = e^{2\pi\alpha(\mu)/\omega(\mu)} - 1 , \qquad D_\mu(0, 0) = \frac{2\pi\alpha'(0)}{\omega(0)} \ne 0 . $$
Per $\mu = 0$, $dr/d\theta = (a/\omega) r^3 + O(r^4)$, quindi $r(\theta) = r_0 + O(r_0^3)$ e
$$ P(r_0, 0) = r_0 + \frac{2\pi a}{\omega} r_0^3 + O(r_0^4) , \qquad D(r_0, 0) = \frac{2\pi a}{\omega} r_0^2 + O(r_0^3) , $$ {#eq:bif-hopf-displacement}
con $a = a(0)$ e $\omega = \omega(0)$. In particolare $D(0, 0) = D_r(0, 0) = 0$ e $D_{rr}(0, 0) = 4\pi a/\omega$.

Per il @thm:bder-implicit-function, vicino a $(0, 0)$ gli zeri di $D$ formano una curva liscia $\mu = m(r_0)$ con $m(0) = 0$. Deriva due volte $D(r_0, m(r_0)) = 0$ in $r_0 = 0$: risulta $m'(0) = -D_r/D_\mu = 0$ e
$$ m''(0) = -\frac{D_{rr}(0, 0)}{D_\mu(0, 0)} = -\frac{2a}{\alpha'(0)} . $$
Quindi $m(r_0) = k r_0^2 + O(r_0^3)$ con $k = -a/\alpha'(0) \ne 0$, e $m'(r_0) = 2k r_0 + O(r_0^2)$ ha il segno di $k$ per $r_0 > 0$ piccolo. Quindi $m$ è strettamente monotona su $(0, \delta)$, con valori del segno di $k$. Per $\mu$ piccolo di segno $k$, cioè con $\alpha'(0)\mu/a < 0$, esiste uno e un solo $r^* \in (0, \delta)$ con $m(r^*) = \mu$, e $r^{*2} = (\mu/k)(1 + o(1))$, il raggio enunciato. Per $\mu$ dell'altro segno non ce n'è. Questo dimostra l'esistenza in 1 e la parte 2.

Per la stabilità, $P_r = 1 + D + r_0 D_r$, e $D(r^*, \mu) = 0$. La derivata di $D(r_0, m(r_0)) = 0$ dà $D_r = -D_\mu \, m'$, e $D_\mu(r^*, \mu) = D_\mu(0, 0) + o(1)$. Quindi
$$ P_r(r^*, \mu) = 1 - r^* D_\mu \, m'(r^*) = 1 + \frac{4\pi a}{\omega} r^{*2} (1 + o(1)) . $$
Se $a < 0$ questo sta in $(0, 1)$, e $r^*$ è un punto fisso attrattivo di $P$ (@thm:orb-attracting): le soluzioni che partono vicino all'orbita periodica le si avvicinano. Se $a > 0$ la derivata supera $1$, e le soluzioni si allontanano. Il periodo è $\int_0^{2\pi} d\theta/\theta'$ lungo l'orbita, e $\theta' = \omega(\mu) + O(r^*)$.
:::

Nelle coordinate originali l'orbita periodica è l'immagine della circonferenza di raggio $r^*$ secondo un cambio di variabili che è l'identità a meno di termini di ordine $2$. Quindi è una curva chiusa che dista $O(r^{*2})$ da un'ellisse.

## Supercritica e subcritica

I due segni di $a$ danno quadri diversi. Prendi $\alpha'(0) > 0$, in modo che l'equilibrio attragga per $\mu < 0$ e respinga per $\mu > 0$.

- Se $a < 0$ la biforcazione è **supercritica**. L'orbita periodica stabile esiste per $\mu > 0$, dalla parte in cui l'equilibrio ha perso la stabilità, e il suo raggio cresce come $\sqrt\mu$. Un sistema che attraversa $\mu = 0$ passa dal riposo a una piccola oscillazione, e torna al riposo quando $\mu$ diminuisce.
- Se $a > 0$ la biforcazione è **subcritica**. Un'orbita periodica repulsiva esiste per $\mu < 0$ e circonda l'equilibrio stabile. L'orbita si stringe sull'equilibrio per $\mu \to 0$.

::: proposition prop:bif-subcritical (Biforcazione di Hopf subcritica)
Con le ipotesi del @thm:bif-hopf supponi che $\alpha'(0) > 0$ e $a > 0$, e lavora nelle coordinate dell'@eq:bif-hopf-polar. Esiste un $\delta > 0$ tale che per $\mu > 0$ piccolo ogni soluzione che parte nel disco $0 < r \le \delta$ lo lascia. Per $\mu < 0$ piccolo, le soluzioni che partono all'interno dell'orbita periodica del @thm:bif-hopf tendono a $0$, e quelle che partono tra l'orbita e la circonferenza $r = \delta$ lasciano il disco.
:::

::: proof
Scegli $\delta$ tale che $a(\mu) r^3 + O(r^4) \ge \frac{a}{2} r^3$ nell'@eq:bif-hopf-polar per $0 < r \le \delta$ e per ogni $\mu$ abbastanza piccolo, dove $a = a(0) > 0$. Per $\mu > 0$ vale $\alpha(\mu) > 0$, quindi $r' \ge \alpha r + \frac{a}{2} r^3 \ge \frac a2 r^3 > 0$ per $0 < r \le \delta$. Allora $r$ cresce, e se restasse per sempre al più $\delta$, la disuguaglianza $r' \ge \frac a2 r(0)^3$ lo farebbe crescere oltre ogni limite. Per $\mu < 0$ l'applicazione $P$ della dimostrazione ha uno e un solo punto fisso $r^*$ in $(0, \delta)$, e $P(r_0) < r_0$ per $r_0 < r^*$ poiché $D(r_0, \mu) \to e^{2\pi\alpha/\omega} - 1 < 0$ per $r_0 \to 0$. Quindi i punti dell'asse all'interno dell'orbita si muovono sempre nello stesso verso, verso un punto fisso inferiore a $r^*$, che può essere solo $0$. All'esterno, $P(r_0) > r_0$, e lo stesso ragionamento mostra che l'orbita non può restare nel disco.
:::

Così in una biforcazione subcritica l'equilibrio, stabile per $\mu < 0$, ha un bacino di attrazione la cui dimensione si riduce a $0$ per $\mu \to 0$. Quando $\mu$ supera $0$ le soluzioni saltano verso un attrattore lontano, se c'è. Il modello
$$ r' = \mu r + r^3 - r^5 , \qquad \theta' = 1 $$ {#eq:bif-subcritical-model}
ha $a = 1$, e il termine $-r^5$ dà un attrattore lontano. Le sue orbite periodiche sono le circonferenze con $\mu + r^2 - r^4 = 0$, cioè $r^2 = \frac12 \big( 1 \pm \sqrt{1 + 4\mu} \big)$. Per $-\frac14 < \mu < 0$ ce ne sono due: quella piccola e repulsiva del @thm:bif-hopf e una grande e attrattiva. Si incontrano in $\mu = -\frac14$, $r = 1/\sqrt2$, in una piega di orbite periodiche, e per $\mu < -\frac14$ nessuna delle due esiste. Se il sistema parte in quiete con $\mu < 0$ e $\mu$ aumenta oltre $0$, il sistema salta sull'orbita grande, di raggio circa $1$. Se poi $\mu$ diminuisce, il sistema resta sull'orbita grande fino a $\mu = -\frac14$, e solo allora ricade in quiete. Questa è l'**isteresi**: su $(-\frac14, 0)$ lo stato dipende dalla storia (@fig:bif-hopf-sub).

::: figure fig:bif-hopf-sub {fig=n10-bif-hopf-sub panels=2 width=1.0}
Il modello dell'@eq:bif-subcritical-model. (a) Per $\mu = -0.15$ l'equilibrio stabile, l'orbita periodica repulsiva di raggio $0.4287$ (tratteggiata) e quella attrattiva di raggio $0.9035$ (in colore). Due soluzioni partono vicino alla circonferenza tratteggiata e la lasciano da parti opposte. (b) I raggi delle orbite periodiche in funzione di $\mu$: il ramo attrattivo (in colore), il ramo repulsivo (tratteggiato) che lascia $r = 0$ in $\mu = 0$, la piega in $\mu = -\frac14$, e il ciclo di isteresi (frecce).
:::

::: check chk:bif-hopf
1. Calcola il primo coefficiente di Ljapunov di $x' = -y - x^3$, $y' = x - y^3$.
2. Per l'@eq:lzn-hopf-example, $\alpha(\mu) = \mu$ e $a = -1$. Che cosa dà il @thm:bif-hopf per il raggio, e come si confronta con il raggio esatto?
3. Nell'@eq:bif-subcritical-model con $\mu = -0.1$, quali sono i raggi delle due orbite periodiche, e a quale si avvicina una soluzione che parte da $r = 0.5$?
:::
