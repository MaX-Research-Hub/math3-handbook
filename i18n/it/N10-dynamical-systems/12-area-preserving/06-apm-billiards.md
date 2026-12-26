---
title: Biliardi
source: content/N10-dynamical-systems/12-area-preserving/06-apm-billiards.md
source_hash: "ba594d20"
translator: agent
reviewed_by: ""
---

Una biglia rotola senza attrito su un tavolo e rimbalza sul bordo, con angolo di riflessione uguale all'angolo di incidenza. Prendi un tavolo circolare di raggio $1$ e fai partire la biglia dal punto di ascissa curvilinea $s$ con angolo $\alpha \in (0, \pi)$ rispetto alla tangente. La corda che la biglia percorre stacca un arco di lunghezza $2\alpha$ e incontra di nuovo la circonferenza con lo stesso angolo. Così i rimbalzi seguono l'applicazione $(s, \alpha) \mapsto (s + 2\alpha, \alpha)$, un'applicazione a torsione dell'annulo che lascia fisso l'angolo di ogni punto.

::: definition def:apm-billiard (Applicazione del biliardo)
Sia $\Gamma$ una curva chiusa di classe $C^2$ e di lunghezza $\ell$ che delimita un insieme convesso, con curvatura positiva in ogni punto, e sia $\gamma(s)$ il suo punto di ascissa curvilinea $s$, in senso antiorario. L'**applicazione del biliardo** $B$ manda $(s, \alpha)$, con $\alpha \in (0, \pi)$, in $(s', \alpha')$. Qui $\gamma(s')$ è il punto successivo di $\Gamma$ sulla retta che parte da $\gamma(s)$ con angolo $\alpha$ rispetto a $\gamma'(s)$, e $\alpha'$ è l'angolo da $\gamma'(s')$ alla direzione riflessa. Usiamo $p = -\cos\alpha \in (-1, 1)$ al posto di $\alpha$.
:::

::: proposition prop:apm-billiard-area (L'applicazione del biliardo conserva l'area)
Nelle coordinate $(s, p)$ l'applicazione del biliardo è un'applicazione a torsione del cilindro di circonferenza $\ell$. La funzione $h(s, s') = -|\gamma(s') - \gamma(s)|$ la genera nel senso del @thm:apm-generating-function.
:::

::: proof
Sia $L(s, s') = |\gamma(s') - \gamma(s)|$ per $s < s' < s + \ell$, e $u = (\gamma(s') - \gamma(s))/L$. Allora $\partial L/\partial s = -\langle u, \gamma'(s) \rangle = -\cos\alpha = p$. E $\partial L/\partial s' = \langle u, \gamma'(s') \rangle = \cos\alpha' = -p'$, poiché la riflessione conserva la componente tangenziale di $u$. Così $p = -\partial_1 h$ e $p' = \partial_2 h$, che è l'@eq:apm-generating. Un'altra derivata dà $\partial_1 \partial_2 L = \sin\alpha \sin\alpha' / L > 0$, quindi $\partial_1 \partial_2 h < 0$. La parte 1 del @thm:apm-generating-function dà il resto, poiché l'applicazione del biliardo è iniettiva: una biglia che torna indietro ripercorre la stessa corda.
:::

Così si conserva la misura $ds \, dp = \sin\alpha \, ds \, d\alpha$. Nel tavolo circolare si conserva anche $p$, e ogni circonferenza $p = c$ è una circonferenza invariante. Le orbite dell'applicazione del biliardo sono i punti critici della lunghezza dei poligoni chiusi inscritti in $\Gamma$, per l'@eq:apm-euler-lagrange. Birkhoff trovò in questo modo, per ogni $p$ e $q$ coprimi con $0 < p < q$, almeno due orbite di periodo $q$ che fanno $p$ giri del tavolo [@birkhoff1927]. Il poligono di perimetro massimo è una di queste. Dimostriamo il caso $q = 2$.

::: theorem thm:apm-billiard-two-periodic (Due orbite di periodo due)
Ogni tavolo della @def:apm-billiard ha almeno due orbite di periodo $2$ che non sono la stessa corda. Se ne ha esattamente due, sono il suo diametro e la sua corda più stretta.
:::

::: proof
Un'orbita di periodo $2$ rimbalza avanti e indietro lungo una corda perpendicolare a $\Gamma$ nei due estremi. Una corda massima $\gamma(s_1)\gamma(s_2)$, che esiste per compattezza, è un punto critico di $L$. Così $\partial_1 L = \partial_2 L = 0$, i due angoli sono $\pi/2$, e la corda è un'orbita.

Per la seconda orbita, sia $u(\varphi) = (\cos\varphi, \sin\varphi)$ e siano $x_\pm(\varphi)$ i punti di $\Gamma$ in cui $\pm\langle x, u(\varphi) \rangle$ è massimo. La larghezza $w(\varphi) = \langle x_+ - x_-, u \rangle$ è derivabile e, poiché $u$ è normale a $\Gamma$ in $x_\pm$, $w'(\varphi) = \langle x_+ - x_-, u'(\varphi) \rangle$. In un minimo di $w$ la corda $x_+ - x_-$ è perpendicolare a $u'$, quindi parallela a $u$, ed è perpendicolare a $\Gamma$ nei due estremi. La corda più lunga ha lunghezza $\max w$. Se le due corde coincidono, allora $\min w = \max w$, il tavolo ha larghezza costante e ogni direzione dà una corda di periodo $2$.
:::

## L'ellisse

Per l'ellisse $x_1^2/a^2 + x_2^2/b^2 = 1$ con $a > b > 0$, sia $A = \operatorname{diag}(1/a^2, 1/b^2)$. Per un punto $x$ dell'ellisse e la velocità unitaria $v$ con cui la biglia parte, l'integrale di Joachimsthal è $J = \langle Ax, v \rangle$. L'@exr:apm-joachimsthal dimostra che l'applicazione del biliardo conserva $J$. Una **caustica** di un biliardo è una curva che ogni corda di un'orbita tocca. La @fig:apm-ellipse mostra due orbite e le loro caustiche.

::: figure fig:apm-ellipse {fig=n10-apm-ellipse panels=2 width=1.0}
Orbite del biliardo nell'ellisse $x^2/4 + y^2 = 1$, $40$ corde per ognuna. (a) Dal parametro $t = 0.3$ con angolo $0.9$: le corde girano attorno a un'ellisse confocale, con $\lambda = 0.774$. (b) Da $t = 1.2$ con angolo $0.8$: le corde passano tra i fuochi $(\pm\sqrt3, 0)$ e toccano un'iperbole confocale, con $\lambda = 1.856$.
:::

::: proposition prop:apm-ellipse-caustic (Caustiche dell'ellisse)
Sia $\lambda = a^2 b^2 J^2$ per un'orbita nell'ellisse, con $\lambda \ne b^2$. Ogni corda dell'orbita tocca la conica $x_1^2/(a^2 - \lambda) + x_2^2/(b^2 - \lambda) = 1$, con gli stessi fuochi del tavolo. È un'ellisse se $\lambda < b^2$ e un'iperbole se $b^2 < \lambda < a^2$.
:::

::: proof
La retta con normale unitaria $n$ e distanza $d$ da $0$ tocca $x_1^2/c_1 + x_2^2/c_2 = 1$ se e solo se $d^2 = c_1 n_1^2 + c_2 n_2^2$. Per la retta che passa per $x$ con direzione $v$, $n = (-v_2, v_1)$ e $d = x_1 v_2 - x_2 v_1$. Così tocca la conica di parametro $\lambda$ quando $\lambda = b^2 v_1^2 + a^2 v_2^2 - d^2$. Poni $y = (x_1/a, x_2/b)$, un vettore unitario, e $z = (b v_1, a v_2)$. Allora $\langle y, z \rangle = abJ$ e $y_1 z_2 - y_2 z_1 = d$, e l'identità $\langle y, z \rangle^2 + (y_1 z_2 - y_2 z_1)^2 = |y|^2 |z|^2$ dà $a^2 b^2 J^2 = b^2 v_1^2 + a^2 v_2^2 - d^2$. Poiché $J$ è lo stesso per ogni corda, lo è anche $\lambda$. I fuochi sono in $\pm\sqrt{(a^2 - \lambda) - (b^2 - \lambda)}$, come per il tavolo.
:::

Nella @fig:apm-billiard-phase le orbite con $\lambda < 1$ girano attorno al tavolo, e quelle con $\lambda > 1$ oscillano attorno all'asse minore. L'ellisse non ha orbite caotiche.

::: figure fig:apm-billiard-phase {fig=n10-apm-billiard-phase panels=1 width=1.0}
Il cilindro delle fasi del biliardo in $x^2/4 + y^2 = 1$, di lunghezza $9.688$, con $s$ misurato da $(2, 0)$. Le $16$ orbite partono da $(0, 1)$ con angoli $k\pi/17$; ognuna sta su un livello di $J$. I punti pieni sono l'orbita di periodo $2$ sull'asse minore, che è ellittica; i cerchietti vuoti sono quella sull'asse maggiore, che è iperbolica.
:::

::: algorithm alg:apm-billiard (L'applicazione del biliardo)
1. In ingresso: una curva convessa $c(t)$ di periodo $P$, un parametro $t$ e una velocità unitaria $v$ verso l'interno del tavolo.
2. Per $j = 1, \dots, 63$ trova il primo $j$ tale che $c(t + jP/64)$ stia sulla retta che parte da $c(t)$ con direzione $v$, o alla sua sinistra.
3. Trova $t'$ con la bisezione tra gli ultimi due parametri provati, fino all'ultimo bit.
4. Rifletti: $v' \leftarrow 2\langle v, \tau \rangle \tau - v$, con $\tau$ la tangente unitaria in $t'$.
5. In uscita: $t'$ modulo $P$ e $v'$.
:::

La funzione `Bounce` segue l'algoritmo per una `Curve` qualunque, come `Ellipse` e `Stadium`.

```go file=examples/N10/symplectic/symplectic.go region=billiard
x0, y0 := c.Point(t)
P := c.Period()
// side(s) > 0 while c(t+s) lies to the right of the ray, <= 0 after it
side := func(s float64) float64 {
    x, y := c.Point(t + s)
    return ((x-x0)*vy - (y-y0)*vx) / s
}
const scan = 64
lo, hi := 0.0, P
for j := 1; j < scan; j++ {
    if side(P*float64(j)/scan) <= 0 {
        hi = P * float64(j) / scan
        break
    }
    lo = P * float64(j) / scan
}
for i := 0; i < 200; i++ { // bisection down to the last bit
    mid := (lo + hi) / 2
    if mid <= lo || mid >= hi {
        break
    }
    if side(mid) > 0 {
        lo = mid
    } else {
        hi = mid
    }
}
t2 := math.Mod(t+(lo+hi)/2, P)
tx, ty := c.Tangent(t2)
n := math.Hypot(tx, ty)
tx, ty = tx/n, ty/n
d := vx*tx + vy*ty // reflect: keep the tangential part, reverse the normal part
return t2, 2*d*tx - vx, 2*d*ty - vy
```

Per l'orbita della @fig:apm-ellipse (a), $J = -0.439989324241$, e dopo $1000$ rimbalzi cambia di $3.5 \times 10^{-14}$. Allora $\lambda = 0.774362$, e ogni corda soddisfa la condizione di tangenza della dimostrazione a meno di $1.7 \times 10^{-13}$. Per (b), $J = -0.681119179680$ cambia di $1.3 \times 10^{-14}$, e $\lambda = 1.855693$.

## Lo stadio

Il bordo dello stadio è di classe $C^1$ ma non $C^2$, e la sua curvatura è $0$ sui segmenti, quindi la @def:apm-billiard non lo comprende. `Bounce` funziona lo stesso. Bunimovich dimostrò che l'applicazione del biliardo dello stadio è ergodica rispetto alla misura $ds \, dp$ [@bunimovich1979]: quasi ogni orbita si distribuisce su tutto il cilindro delle fasi, come nella @fig:apm-stadium. Due orbite che partono a distanza $10^{-10}$ distano $1.81 \times 10^{-6}$, $0.125$, $1.71$ e $2.82$ dopo $10$, $20$, $30$ e $40$ rimbalzi. Il libro di Tabachnikov è una guida ai biliardi [@tabachnikov2005].

::: figure fig:apm-stadium {fig=n10-apm-stadium panels=2 width=1.0}
Lo stadio: due semicerchi di raggio $1$ uniti da segmenti di lunghezza $2$. (a) Le prime $30$ corde di un'orbita da $s = 0.5$ con angolo $1.0$. (b) Le celle di una griglia di $120$ per $40$ sul cilindro delle fasi che la stessa orbita visita in $20000$ rimbalzi: più del $97$ per cento del totale.
:::

::: check chk:apm-billiards
1. Nel tavolo circolare, quali orbite sono periodiche? Quali sono dense nel tavolo?
2. Calcola $\lambda$ per un'orbita dell'ellisse la cui prima corda passa per un fuoco.
3. Perché l'applicazione del biliardo non ha un punto fisso attrattivo?
:::
