---
title: La biforcazione flip
source: content/N10-dynamical-systems/05-bifurcations/05-bif-flip.md
source_hash: "88455ece"
translator: agent
reviewed_by: ""
---

Con un moltiplicatore $-1$ il punto fisso non scompare: lì $f(x) - x$ ha derivata $-2$, quindi per il teorema della funzione implicita il punto fisso continua al variare di $\mu$. Quello che cambia è l'iterata seconda. Il punto fisso è un punto fisso di $f^2$ con moltiplicatore $\lambda^2$, che attraversa $1$, e da lì può diramarsi una coppia di punti fissi di $f^2$. Non sono punti fissi di $f$, quindi formano un ciclo di periodo $2$. Questa sezione dimostra che questo accade con una condizione su tre derivate e la applica all'applicazione logistica.

::: definition def:bif-flip (Biforcazione flip)
Sia $f(x, \mu)$ una famiglia di applicazioni con un punto fisso $p(\mu)$ che dipende da $\mu$ in modo continuo. La famiglia ha una **biforcazione flip** in $\mu_0$ se $f_{\mu_0}$ ha moltiplicatore $-1$ in $p(\mu_0)$ e vale quanto segue. Da un lato di $\mu_0$ esiste un ciclo di periodo $2$ che si riduce a $p(\mu_0)$ per $\mu \to \mu_0$, e dall'altro lato non ce n'è nessuno vicino a $p(\mu_0)$. Si chiama anche **biforcazione di raddoppio del periodo**.
:::

## Il teorema

Porta il punto fisso in $0$, in modo che $f(0, \mu) = 0$ per ogni $\mu$, e poni $\lambda(\mu) = f_x(0, \mu)$. Il coefficiente che decide la biforcazione è
$$ c = \frac14 f_{xx}(0, 0)^2 + \frac16 f_{xxx}(0, 0) . $$ {#eq:bif-flip-coefficient}
Se $f(x, 0) = -x + ax^2 + bx^3 + O(x^4)$, allora $c = a^2 + b$, il coefficiente della forma normale (@eq:bif-flip-normal). La composizione è
$$ f(f(x, 0), 0) = x - 2(a^2 + b) x^3 + O(x^4) = x - 2c x^3 + O(x^4) , $$ {#eq:bif-flip-second}
poiché in $f(y) = -y + ay^2 + by^3 + \cdots$ con $y = -x + ax^2 + bx^3 + \cdots$ il termine $-y$ dà $x - ax^2 - bx^3$, poi vengono $ax^2 - 2a^2 x^3$ da $ay^2$ e $-bx^3$ da $by^3$.

::: theorem thm:bif-flip (Biforcazione flip)
Sia $f(x, \mu)$ una famiglia di classe $C^4$ di applicazioni di $\mathbb{R}$ con $f(0, \mu) = 0$ per ogni $\mu$. Supponi che $\lambda(\mu) = f_x(0, \mu)$ abbia $\lambda(0) = -1$ e $\lambda'(0) \ne 0$, e che $c \ne 0$ nell'@eq:bif-flip-coefficient. Allora esistono $\varepsilon > 0$ e $\mu_0 > 0$ tali che per $0 < |\mu| < \mu_0$ il punto $0$ è l'unico punto fisso di $f_\mu$ in $(-\varepsilon, \varepsilon)$, e:

1. se $\lambda'(0)\mu/c < 0$, allora $f_\mu$ ha uno e un solo ciclo di periodo $2$ in $(-\varepsilon, \varepsilon)$. I suoi punti $x_1 < 0 < x_2$ soddisfano $x_i^2 = -\lambda'(0)\mu/c \, (1 + o(1))$, e il suo moltiplicatore è
$$ (f_\mu^2)'(x_i) = 1 - 4c x_i^2 (1 + o(1)) = 1 + 4\lambda'(0)\mu \, (1 + o(1)) , $$ {#eq:bif-flip-multiplier}
quindi il ciclo è attrattivo se $c > 0$ e repulsivo se $c < 0$;
2. se $\lambda'(0)\mu/c > 0$, allora $f_\mu$ non ha cicli di periodo $2$ in $(-\varepsilon, \varepsilon)$.
:::

::: proof
Poiché $f_x(0, 0) = -1$, per $(x, \mu)$ vicino a $(0, 0)$ vale $f(x, \mu) - x = x \int_0^1 (f_x(sx, \mu) - 1) \, ds$, e l'integrale è vicino a $-2$. Quindi $0$ è l'unico punto fisso vicino a $0$. Poni $f^2(x, \mu) = f(f(x, \mu), \mu)$, una funzione di classe $C^4$ con $f^2(0, \mu) = 0$, e
$$ G(x, \mu) = \frac{f^2(x, \mu) - x}{x} = \int_0^1 \big( f^2_x(sx, \mu) - 1 \big) \, ds , $$
che è di classe $C^3$. Per $x \ne 0$ vicino a $0$, $G(x, \mu) = 0$ se e solo se $x$ è un punto fisso di $f_\mu^2$ che $f_\mu$ non fissa, cioè un punto di un ciclo di periodo $2$. Per la regola della catena $f^2_x(0, \mu) = \lambda(\mu)^2$, quindi
$$ G(0, \mu) = \lambda(\mu)^2 - 1 , \qquad G_\mu(0, 0) = 2\lambda(0)\lambda'(0) = -2\lambda'(0) \ne 0 . $$
Per l'@eq:bif-flip-second, $G(x, 0) = -2cx^2 + O(x^3)$, quindi $G_x(0, 0) = 0$ e $G_{xx}(0, 0) = -4c$.

Per il @thm:bder-implicit-function gli zeri di $G$ vicino a $(0, 0)$ formano una curva $\mu = m(x)$ di classe $C^3$ con $m(0) = 0$. Come nella dimostrazione del @thm:bif-hopf, $m'(0) = 0$ e $m''(0) = -G_{xx}/G_\mu = -2c/\lambda'(0)$, quindi
$$ m(x) = kx^2 + O(x^3) , \qquad k = -\frac{c}{\lambda'(0)} . $$
Su ciascuno dei due intervalli $(-\delta, 0)$ e $(0, \delta)$ la funzione $m$ è strettamente monotona, con valori del segno di $k$. Per $\mu$ del segno opposto, $G(\cdot, \mu)$ non ha zeri $x \ne 0$ vicino a $0$, e questo dimostra 2. Per $\mu$ piccolo di segno $k$ esiste esattamente uno zero $x_1 \in (-\delta, 0)$ ed esattamente uno $x_2 \in (0, \delta)$, con $x_i^2 = (\mu/k)(1 + o(1))$. Un ciclo di periodo $2$ vicino a $0$ ha due punti distinti, entrambi zeri di $G$, e $f_\mu$ manda ciascuno dall'altra parte di $0$, poiché $f(x, \mu) = -x(1 + o(1))$. Quindi $\{ x_1, x_2 \}$ è l'unico ciclo. Questo dimostra 1, tranne la formula per il moltiplicatore.

In uno zero di $G$, $f^2_x = 1 + G + xG_x = 1 + xG_x$. La derivata di $G(x, m(x)) = 0$ dà $G_x = -G_\mu \, m'(x) = -(-2\lambda'(0) + o(1))(2kx + O(x^2)) = -4cx(1 + o(1))$. Quindi $f^2_x(x_i, \mu) = 1 - 4cx_i^2(1 + o(1))$, e il moltiplicatore è lo stesso in entrambi i punti del ciclo (@prop:orb-cycle-derivative). Con $x_i^2 = -\lambda'(0)\mu/c \, (1 + o(1))$ risulta la seconda forma dell'@eq:bif-flip-multiplier.
:::

Il punto fisso $0$ ha moltiplicatore $\lambda(\mu) = -1 + \lambda'(0)\mu + o(\mu)$, quindi respinge quando $\lambda'(0)\mu < 0$ e attira quando $\lambda'(0)\mu > 0$. Se $c > 0$ il ciclo esiste dalla parte in cui $0$ respinge, ed è attrattivo: il flip è supercritico, e un punto fisso attrattivo cede la stabilità a un ciclo attrattivo di periodo doppio. Se $c < 0$ un ciclo repulsivo circonda il punto fisso attrattivo e si stringe su questo punto: il flip è subcritico.

## L'applicazione logistica

::: proposition prop:bif-logistic-flip (Il primo flip dell'applicazione logistica)
La famiglia logistica $f_\mu(x) = \mu x(1 - x)$ ha una biforcazione flip supercritica in $\mu = 3$, nel punto fisso $p_3 = \frac23$. Per $\mu$ leggermente maggiore di $3$ il nuovo ciclo di periodo $2$ è attrattivo, i suoi punti distano $\frac13\sqrt{\mu - 3} \, (1 + o(1))$ dal punto fisso $p_\mu = 1 - 1/\mu$, e il suo moltiplicatore è $1 - 4(\mu - 3)(1 + o(1))$.
:::

::: proof
Poni $x = p_\mu + y$ e $\nu = \mu - 3$. Poiché $\mu p_\mu(1 - p_\mu) = p_\mu$ e $\mu(1 - 2p_\mu) = 2 - \mu$,
$$ g(y, \nu) = f_\mu(p_\mu + y) - p_\mu = (2 - \mu) y - \mu y^2 = -(1 + \nu) y - (3 + \nu) y^2 . $$
Quindi $g(0, \nu) = 0$, $\lambda(\nu) = -1 - \nu$ con $\lambda'(0) = -1$, $g_{yy}(0, 0) = -6$ e $g_{yyy} = 0$. Quindi $c = \frac14 \cdot 36 = 9 > 0$, e vale il @thm:bif-flip. Poiché $\lambda'(0)\nu/c = -\nu/9$, il ciclo esiste per $\nu > 0$, con $y_i^2 = \frac{\nu}{9}(1 + o(1))$, e il suo moltiplicatore è $1 + 4\lambda'(0)\nu(1 + o(1)) = 1 - 4\nu(1 + o(1))$.
:::

Per l'applicazione logistica tutto è esplicito. Nell'@ex:orb-logistic-two-cycle il ciclo è
$$ q_{1,2} = \frac{(\mu + 1) \mp \sqrt{(\mu + 1)(\mu - 3)}}{2\mu} , $$
i cui punti distano $\sqrt{(\mu + 1)(\mu - 3)}/(2\mu)$ dal loro punto medio $(\mu + 1)/(2\mu)$. Il punto medio dista $\nu/(2\mu)$ da $p_\mu$, quindi le distanze da $p_\mu$ sono $\frac13 \sqrt\nu \, (1 + O(\sqrt\nu))$. Il ciclo ha moltiplicatore $4 + 2\mu - \mu^2 = 1 - 4\nu - \nu^2$. Il teorema dà proprio i primi termini. Il moltiplicatore esatto raggiunge $-1$ in $\mu = 1 + \sqrt6$, dove anche il ciclo ha un flip. Il Capitolo 7 segue la cascata di flip che continua da lì. La @fig:bif-flip mostra l'iterata seconda mentre avviene il primo flip.

::: figure fig:bif-flip {fig=n10-bif-flip panels=3 width=1.0}
L'iterata seconda $f_\mu^2$ dell'applicazione logistica (in colore) e la diagonale, vicino al punto fisso $p_\mu$. (a) $\mu = 2.9$: il grafico attraversa la diagonale una volta, in $p_\mu = 0.6552$, con pendenza $(2 - \mu)^2 = 0.81$. (b) $\mu = 3$: tocca la diagonale in $p_3 = \frac23$ con pendenza $1$, e la attraversa per il termine cubico. (c) $\mu = 3.2$: la pendenza in $p_\mu = 0.6875$ è $1.44$, e due nuove intersezioni in $0.5130$ e $0.7995$ formano il ciclo attrattivo di periodo $2$.
:::

Lo stesso teorema vale per le orbite periodiche dei flussi con un'applicazione di Poincaré. Quando un moltiplicatore di un'orbita periodica in $\mathbb{R}^3$ attraversa $-1$, appare una nuova orbita periodica che si chiude dopo due giri, con periodo circa doppio. Nel piano questo non può accadere, poiché l'applicazione di Poincaré di un'orbita periodica del piano è crescente, quindi il suo moltiplicatore è positivo.

## Seguire un ramo

Per trovare le biforcazioni di una famiglia, segui numericamente un ramo di punti fissi e osserva il moltiplicatore. Scrivi $F(x, \mu) = f(x, \mu) - x$ per un'applicazione di $\mathbb{R}^n$, oppure $F = V$ per un campo vettoriale; il ramo è una curva in $\mathbb{R}^{n+1}$ su cui $F = 0$. Avanzare in $\mu$ e ricavare $x$ con il metodo di Newton non funziona in una piega, dove il ramo torna indietro in $\mu$ e $D_x F$ è singolare. La continuazione per pseudo-lunghezza d'arco avanza invece lungo la curva. In un punto $u = (x, \mu)$ del ramo dove $DF(u)$ ha rango $n$, il vettore tangente unitario $t$ genera il nucleo di $DF(u)$. La matrice $(n + 1) \times (n + 1)$ con le righe di $DF(u)$ e la riga $t$ è allora invertibile, anche in una piega. Il punto successivo si trova con il metodo di Newton su $F(v) = 0$, $t \cdot (v - u - st) = 0$, per un passo $s$ lungo la curva. in una piega la componente $\mu$ di $t$ cambia segno. Per un'applicazione, $\det(D_x f + I) = \prod_i (\lambda_i + 1)$ cambia segno dove un moltiplicatore reale $\lambda_i$ attraversa $-1$; una coppia complessa contribuisce $|\lambda + 1|^2 > 0$.

::: algorithm alg:bif-continuation (Continuazione per pseudo-lunghezza d'arco)
1. In ingresso: $F \colon \mathbb{R}^{n+1} \to \mathbb{R}^n$, un punto $(x_0, \mu_0)$ vicino al ramo, un passo $s > 0$, il numero di passi, e se $F = f - x$ per un'applicazione $f$.
2. Correggi $(x_0, \mu_0)$ con il metodo di Newton a $\mu$ fisso, e trova il vettore tangente unitario $t$ da $DF(u) \, t = 0$, $e_{n+1} \cdot t = 1$.
3. Ripeti: prevedi $p = u + st$; correggi $p$ in $v$ con il metodo di Newton su $F(v) = 0$, $t \cdot (v - p) = 0$; trova il nuovo vettore tangente $w$ da $DF(v) \, w = 0$, $t \cdot w = 1$, e normalizzalo.
4. Se le componenti $\mu$ di $t$ e $w$ hanno segni opposti, c'è una piega tra $u$ e $v$. Per un'applicazione, se $\det(D_x F + 2I)$ ha segni opposti in $u$ e $v$, tra i due punti c'è un flip; trova pieghe e flip per bisezione sul passo $s$.
5. Passa a $(v, w)$. In uscita, alla fine: i punti, le pieghe e i flip trovati.
:::

```go file=examples/N10/continuation/continuation.go region=continuation
step := func(u, t []float64, s float64) ([]float64, []float64, error) {
    p := make([]float64, n+1)
    for k := range p {
        p[k] = u[k] + s*t[k]
    }
    v, err := correct(F, p, t)
    if err != nil {
        return nil, nil, err
    }
    w, err := tangent(F, v, t)
    return v, w, err
}
for i := 0; i < steps; i++ {
    v, w, err := step(u, t, ds)
    if err != nil {
        return pts, evs, err
    }
    // a fold: the mu-component of the tangent changes sign
    if t[n]*w[n] < 0 {
        e, err := locate(step, u, t, ds, func(_, w []float64) float64 { return w[n] })
        if err == nil {
            evs = append(evs, Event{"fold", e})
        }
    }
    // a flip: det(D_x f + I) changes sign
    if isMap && flipTest(F, u)*flipTest(F, v) < 0 {
        e, err := locate(step, u, t, ds, func(v, _ []float64) float64 { return flipTest(F, v) })
        if err == nil {
            evs = append(evs, Event{"flip", e})
        }
    }
    u, t = v, w
    pts = append(pts, Point{X: append([]float64{}, u[:n]...), Mu: u[n]})
}
```

La condizione $t \cdot w = 1$ conserva il verso in cui si avanza. I test provano il programma su quattro famiglie. Per $x' = \mu - x^2$ trova la piega in $\mu = 0$. Per $x' = \mu + x - x^3$ trova le pieghe in $\mu = \pm 2/(3\sqrt3) = \pm 0.3849$, dove il ramo torna indietro due volte: l'isteresi dell'@eq:foe-hysteresis. Per l'applicazione logistica trova il flip in $\mu = 3$, $x = \frac23$. Per l'applicazione di Hénon $(x, y) \mapsto (1 - ax^2 + y, \, bx)$ con $b = 0.3$ trova il flip in $a = \frac34 (1 - b)^2 = 0.3675$ (@exr:bif-henon-flip).

::: check chk:bif-flip
1. Calcola $c$ nell'@eq:bif-flip-coefficient per $f(x, \mu) = -(1 + \mu)x + x^2$, e stabilisci da quale lato di $\mu = 0$ esiste il ciclo di periodo $2$ e se è attrattivo.
2. Perché un punto fisso di un'applicazione crescente di $\mathbb{R}$ non può avere una biforcazione flip?
3. Per $\mu = 3.2$ l'applicazione logistica ha il ciclo $\{ 0.5130, 0.7995 \}$. Calcola il suo moltiplicatore dall'@ex:orb-logistic-two-cycle, e confronta con $1 - 4(\mu - 3)$.
:::
