---
title: Soluzioni
source: content/G9-differential-topology/04-oriented-intersection/solutions.md
source_hash: "3affd47b"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:oint-opening
1. Un incrocio ascendente conta $+1$ e uno discendente $-1$. Quindi la curva compie $4 - 1 = 3$ giri in senso antiorario.
2. La parità non può cambiare. Dopo una piccola perturbazione $z^2$ ha due zeri e $(x^2, y)$ ne ha due o nessuno, quindi tutti e due i numeri sono pari. Il numero di giri è $2$ e $0$, e sono diversi.
3. Il conteggio è la somma dei giri. Per $z^2 - \varepsilon$ è $1 + 1 = 2$ per tutti e due i segni di $\varepsilon$. Per $(x^2 - \varepsilon, y)$ è $1 - 1 = 0$ con due zeri, e $0$ senza zeri.
:::

::: answer chk:oint-orientation
1. La base di $T_xX$ viene prima, poi $\mathbf{e}_3$. Il determinante di $(\mathbf{e}_2, \mathbf{e}_1, \mathbf{e}_3)$ è $-1$, quindi il segno è $-1$.
2. Il complemento $H$ prende l'orientazione da $Z$, quindi resta invariante. Per $T_xX = H \oplus T_xW$ la freccia di $W$ si inverte. Quindi il punto ha segno $+1$ in $\partial W$. Il bordo $\partial X$ cambia anch'esso la sua orientazione, quindi il segno in $(\partial f)^{-1}(Z)$ è $-1$.
3. Il versore uscente è $-\mathbf{e}_2$ e $(-\mathbf{e}_2, \mathbf{e}_1)$ è positivo. Quindi l'asse $x$ percorre la direzione $\mathbf{e}_1$, con il semipiano alla sua sinistra.
:::

::: answer chk:oint-number
1. Il grado è una somma di tre segni, quindi è $3$, $1$, $-1$ oppure $-3$.
2. In dimensione $4$ il fattore è $(-1)^{2 \cdot 2} = 1$, quindi i numeri sono uguali. Per due curve su una superficie è $(-1)^{1 \cdot 1} = -1$, quindi sono opposti.
3. Il bordo orientato è la circonferenza esterna meno le due circonferenze interne. Per il @thm:oint-boundary $2 - 5 - d = 0$, quindi $d = -3$. Per il @thm:oint-hopf-degree allora $u$ si prolunga.
:::

::: answer chk:oint-hopf
1. L'applicazione antipodale di $S^n$ ha grado $(-1)^{n+1}$. Per $n = 3$ si ha $1$, quindi l'applicazione è omotopa all'identità. Per $n = 2$ si ha $-1$, quindi l'applicazione non lo è.
2. Siano $p$ e $q$ due punti nei due buchi, e sia $u(z) = (z - p)(z - q)/|(z - p)(z - q)|$. Questa è un'applicazione su $W$. Con l'orientazione antiorario il suo grado è $2$ sulla circonferenza esterna e $1$ su ogni circonferenza interna.
3. Quando si muovono gli zeri. Per $n = 1$ la circonferenza privata dei punti di $f^{-1}(b)$ non è connessa se ce ne sono due o più. Inoltre i punti su una retta non possono passarsi l'uno con l'altro. Quindi la @prop:trnv-complement e il @lem:oint-move-points richiedono $n \geq 2$. L'enunciato per le applicazioni $S^0 \to S^0$ è vero, ma non possiamo far partire da lì l'induzione.
:::

::: answer chk:oint-index
1. Il campo $-V$ ha direzione $-v/|v|$, da cui segue l'applicazione antipodale di $S^{m-1}$. Il suo grado è $(-1)^m$. Quindi l'indice è $(-1)^m i$.
2. La somma degli indici è il grado di $z^3$ sulla circonferenza, cioè $3$. Ogni zero non degenere ha indice $\pm 1$, quindi ce ne sono almeno tre. Il campo $F(z) = z^3 - c(1 - |z|^2)$ con $c > 0$ ne ha esattamente tre. Uno zero soddisfa $z^3 = c(1 - |z|^2) > 0$, quindi $z = r e^{2\pi ij/3}$ con l'unico $r \in (0, 1)$ per cui $r^3 = c(1 - r^2)$. In $z = r$ la derivata è $(a, b) \mapsto (3r^2a + 2cra, \, 3r^2b)$, con determinante positivo. Gli altri due zeri si ottengono per rotazione, poiché $F(e^{2\pi i/3}z) = F(z)$.
3. Si ottiene $-w^2 \cdot w^{-2} \, \partial_w = -\partial_w$. Questo campo non ha zero in $w = 0$. Quindi il campo $z^2 \partial_z$ si prolunga a tutta la sfera e il suo unico zero è $0$, con indice $2 = \chi(S^2)$.
:::

::: answer chk:oint-duality
1. Ora $s = 0$ e una $0$-forma chiusa $\omega$ è costante su ogni componente. Per un punto $p$ con segno $+1$ la regola è $\omega(p) = \int_M \eta_S \, \omega$. Quindi l'integrale di $\eta_S$ sulla componente di $p$ è $1$.
2. Sia $x$ la coordinata di $S^1 = \mathbb{R}/\mathbb{Z}$ e $\sigma$ la forma d'area di $S^2$. Le classi sono $\pm \sigma/4\pi$ per $\eta_S$ e $\pm dx$ per $\eta_T$. Quindi $S \cdot T = \int_S \eta_T = \pm 1$. Con le orientazioni prodotto tutti i segni sono $+1$.
3. Solo $E_{R_0}$, che è un prodotto. Per $m \neq 0$ il numero di Eulero è $m \neq 0$, quindi ogni sezione ha uno zero.
:::

::: answer chk:oint-poincare-hopf
1. La somma è $-2$, quindi $\chi = -2$. Se la superficie è connessa, è la superficie orientabile di genere $2$ oppure la somma connessa di quattro piani proiettivi.
2. Gli indici sono $1$ in $0$ e $-1$ in $\frac{1}{2}$, e $\chi(S^1) = 0$. Per $\theta_{-t}$ i segni nei due punti fissi sono $1$ e $-1$, e $L(\theta_{-t}) = L(\mathrm{id}) = 0$.
3. Il numero di Lefschetz è $1 + \deg f$. Per il grado $1$ è $2$, quindi per il @thm:lef-lefschetz esiste un punto fisso. L'applicazione antipodale ha grado $-1$ e nessun punto fisso.
:::

::: answer chk:oint-linking
1. È $0$. Solleva $L$ dal piano, perpendicolarmente ad esso. Le curve restano disgiunte e allora il disco limitato da $K$ non incontra $L$.
2. Il fattore è $(-1)^{(k+1)^2}$. Quindi l'ordine conta esattamente per $k$ pari.
3. $L$ attraversa tre volte il disco unitario in senso ascendente, quindi $\operatorname{lk}(K, L) = 3$ se $K$ percorre in senso antiorario. Una nuova orientazione di $K$ dà $\operatorname{lk}(-K, L) = -3$.
:::

::: answer chk:oint-computing
1. Se cambiano tutte e due le direzioni, tutti e due i fattori dell'@eq:oint-crossing-sign cambiano segno, quindi l'intersezione resta positiva. Se ne cambia una sola, diventa negativa. Visto da sotto, la curva superiore e quella inferiore si scambiano di posto, e lo stesso accade per la direzione dell'asse $z$. Tutti e due cambiano segno, quindi l'intersezione resta positiva.
2. La somma dei segni sulle intersezioni con $K$ sopra e la somma su quelle con $L$ sopra sono tutte e due uguali a $\operatorname{lk}(K, L)$. Una somma di $r$ segni ha la parità di $r$. Quindi i due numeri di intersezioni hanno la stessa parità e la loro somma è pari.
3. Si ottiene $\operatorname{sign} Q(1) - \operatorname{sign} Q(0) = 1 - 1 = 0$. Questo è corretto, poiché la freccia resta nel primo quadrante e non attraversa l'asse $x$.
:::

## Esercizi

::: solution exr:oint-sine
1. Un incrocio si trova in $x = n\pi$. I vettori tangenti sono $(1, \cos n\pi)$ per $X$ e $(1, 0)$ per $Z$. Il determinante è $-\cos n\pi = (-1)^{n+1}$. Quindi il segno è $-1$ dove il grafo sale e $+1$ dove scende.
2. Gli incroci sono quelli con $-3 \leq n \leq 3$. Quattro di essi hanno $n$ dispari e tre hanno $n$ pari, quindi la somma è $4 - 3 = 1$. La parte non è una curva chiusa e ha punti terminali, quindi il @thm:oint-homotopy non si applica ad essa. I segni si alternano lungo il grafo, quindi la loro somma è $-1$, $0$ oppure $1$.
:::

::: solution exr:oint-double
1. Con $z = x + iy$ il campo è $z^2$. In $e^{is}$ ha angolo $2s$, quindi l'indice è $2$.
2. Il campo è $z^2 - \varepsilon$. Gli zeri sono $(\pm\sqrt{\varepsilon}, 0)$ per $\varepsilon > 0$ e $(0, \pm\sqrt{-\varepsilon})$ per $\varepsilon < 0$. La derivata è $\begin{pmatrix} 2x & -2y \\ 2y & 2x \end{pmatrix}$ con determinante $4(x^2 + y^2) > 0$. Quindi tutti e due gli zeri hanno indice $1$, con somma $2$ come nella parte 1.
:::

::: solution exr:oint-gradients
1. Il gradiente di $xy$ è $(y, x)$. È lineare con determinante $-1$, quindi l'indice è $-1$. Il gradiente di $x^3 - 3xy^2$ è $(3x^2 - 3y^2, -6xy) = 3\bar{z}^2$, quindi l'indice è $-2$.
2. Sia $f = \operatorname{Re} z^n$. Per le equazioni di Cauchy-Riemann la derivata complessa è $n z^{n-1} = f_x - i f_y$. Quindi $f_x + i f_y = n\bar{z}^{n-1}$. Per l'@ex:oint-powers l'indice è $1 - n$.
3. Sulla circonferenza unitaria $f = \cos ns$. È negativa su $n$ archi, quindi $n$ valli scendono da $\mathbf{0}$ e $n$ creste salgono. L'indice è $1$ meno il numero delle valli. Per $n = 2$ si ha una sella ordinaria.
:::

::: solution exr:oint-square-plus-one
1. Con $w = 1/z$ a tutti e due gli estremi l'applicazione è $w \mapsto w^2/(1 + w^2)$, che è liscia vicino a $0$. Le controimmagini di $0$ sono $\pm i$. La derivata in questi punti è la moltiplicazione per $2z \neq 0$, e il suo determinante reale è $|2z|^2 > 0$. Quindi il grado è $2$.
2. L'applicazione è $f$ seguita dalla coniugazione complessa, che ha grado $-1$ sulla sfera. Quindi il grado è $-2$.
3. Il punto $\infty$ è fisso, con $df = 0$ nella coordinata $w$. Quindi $\det(1 - df) = 1$. Gli altri punti fissi soddisfano $z^2 - z + 1 = 0$, quindi $z = (1 \pm i\sqrt{3})/2$. Lì $1 - df$ è la moltiplicazione per $1 - 2z = \mp i\sqrt{3}$, con determinante $3 > 0$. La somma dei segni è $3$, e $L(f) = 1 + \deg f = 3$.
:::

::: solution exr:oint-lean-index
Sulla circonferenza $z \neq 0$, quindi $(z^k)'/z^k = kz^{k-1}/z^k = k/z$ per ogni intero $k$. L'integrale di $1/z$ lungo la circonferenza è $2\pi i$.

```lean
import Mathlib.MeasureTheory.Integral.CircleIntegral
import Mathlib.Analysis.Calculus.Deriv.ZPow

open Complex Real

example (k : ℤ) (R : ℝ) (hR : 0 < R) :
    (2 * π * I)⁻¹ * ∮ z in C(0, R), deriv (fun w : ℂ => w ^ k) z / z ^ k = k := by
  have h : ∀ z ∈ Metric.sphere (0 : ℂ) R,
      deriv (fun w : ℂ => w ^ k) z / z ^ k = k * (z - 0)⁻¹ := by
    intro z hz
    have hz0 : z ≠ 0 := by
      rintro rfl
      simp [hR.ne] at hz
    rw [deriv_zpow, zpow_sub_one₀ hz0, sub_zero]
    field_simp
  rw [circleIntegral.integral_congr hR.le h, circleIntegral.integral_const_mul,
    circleIntegral.integral_sub_center_inv 0 hR.ne']
  field_simp
```
:::

::: solution exr:oint-circle-self
1. La superficie e $C$ sono orientate, quindi il fibrato normale di $C$ è un fibrato in linea orientato e ammette una sezione unitaria. Per il @lem:trnv-compact-tube un intorno di $C$ è $C \times (-1, 1)$, con $C = C \times \{0\}$. La curva $C \times \{\frac{1}{2}\}$ è omotopa a $C$ e non la incontra. Quindi $C \cdot C = 0$.
2. Supponi che $N \setminus C$ sia connesso. Prendi un arco breve che attraversa $C$ una volta con segno $+1$ e unisci i suoi estremi con un cammino in $N \setminus C$. Si ottiene un laccio con un attraversamento, quindi $I(f, C) = 1$.
   Ora supponi che $N \setminus C$ non sia connesso. Ogni componente contiene punti del tubo, poiché $N$ è connesso. I due lati $C \times (0, 1)$ e $C \times (-1, 0)$ sono connessi. Quindi ci sono esattamente due componenti $U_+$ e $U_-$, una per ogni lato. Un laccio $f$ trasversale a $C$ passa da $U_-$ a $U_+$ agli attraversamenti di un segno e ritorna al contrario agli attraversamenti dell'altro segno. Questi si alternano lungo il laccio, quindi $I(f, C) = 0$.
:::

::: solution exr:oint-symmetry-linear
1. Sia $D$ lo spazio $A \cap B$ con l'orientazione della controimmagine, e sia $B \cap A = \epsilon D$ con un segno $\epsilon$. Per definizione esiste un complementare orientato $H$ di $D$ in $A$ tale che $H \oplus B = V$ e $A = H \oplus D$. Allo stesso modo esiste $H'$ in $B$ tale che $H' \oplus A = V$ e $B = H' \oplus \epsilon D$. Qui $\dim H = \beta$ e $\dim H' = \alpha$. Quindi
$$ V = H \oplus B = H \oplus H' \oplus \epsilon D , \qquad V = H' \oplus A = H' \oplus H \oplus D . $$
Per l'@eq:oint-swap si ha $\epsilon = (-1)^{\alpha\beta}$.
2. Allora $D$ è un punto con un segno, $\dim A = \beta$ e $\dim B = \alpha$. Questa è la regola $Z \cdot S = (-1)^{pq} S \cdot Z$ della parte 3, in un incrocio.
3. Per $A \cap B$ il vettore normale di $B$ è $\mathbf{e}_1$, poiché $(\mathbf{e}_1, \mathbf{e}_2, \mathbf{e}_3)$ è positiva. Esso appartiene ad $A$, e $(\mathbf{e}_1, \mathbf{e}_2)$ è positiva in $A$. Quindi $A \cap B$ ha direzione $\mathbf{e}_2$. Per $B \cap A$ il vettore normale di $A$ è $\mathbf{e}_3$, poiché $(\mathbf{e}_3, \mathbf{e}_1, \mathbf{e}_2)$ è positiva. In $B$ la base $(\mathbf{e}_3, -\mathbf{e}_2)$ è positiva, quindi la direzione è $-\mathbf{e}_2$. Questo è coerente con $(-1)^{1 \cdot 1}$.
:::

::: solution exr:oint-outward-ball
1. Per $\mathbf{x} \in \partial D$ e $t \in [0, 1]$ il vettore $(1 - t)V(\mathbf{x}) + t\mathbf{x}$ ha prodotto scalare positivo con $\mathbf{x}$. Quindi non è $\mathbf{0}$ e $V/|V|$ è omotopa all'identità su $\partial D$. Il grado è $1$. Se $V$ non avesse uno zero, $V/|V|$ si prolungarebbe a $D$ e il grado sarebbe $0$ per il @thm:oint-boundary.
2. Per $t < 1$ il vettore $(1 - t)V(\mathbf{x}) + t\mathbf{x}$ è $\mathbf{0}$ solo se $V(\mathbf{x}) = -c\mathbf{x}$ con $c = t/(1 - t) \geq 0$. Quindi l'omotopia del punto 1 esiste anche sotto questa condizione più debole.
3. Sia $V(\mathbf{x}) = \mathbf{x} - f(\mathbf{x})$. Se $V(\mathbf{x}) = -c\mathbf{x}$ in un punto di $\partial D$ con $c \geq 0$, allora $f(\mathbf{x}) = (1 + c)\mathbf{x}$. Poiché $|f(\mathbf{x})| \leq 1$, si ha $c = 0$ e $\mathbf{x}$ è un punto fisso. Nell'altro caso $V$ ha uno zero per il punto 2, e questo è un punto fisso.
4. Per il @lem:oint-direction la somma è il grado sul bordo, che è $1$.
:::

::: solution exr:oint-hairy-sphere
1. Un campo privo di zeri ha un numero finito di zeri, cioè nessuno, e la somma su di essi è $0$. Ma $\chi(S^{2n}) = 2$.
2. Prendi il campo costante $\partial_z$ su $\mathbb{C}$. Nella coordinata $w = 1/z$ è $-w^2 \partial_w$, per la regola del @chk:oint-index. Così si prolunga a $S^2$ con un zero in $\infty$, di indice $2$.
3. No, in tutti e due i casi. Uno zero con un indice è isolato, quindi gli zeri sono in numero finito. Le somme sarebbero un numero $\leq 0$ nel primo caso e $3$ nel secondo, ma la somma è $2$.
:::

::: solution exr:oint-product-field
1. In $(\theta, u)$ prendi il versore $\partial_\theta$ del primo fattore. Non ha zeri.
2. Supponi che tutte e due le dimensioni siano positive. La dimostrazione del @thm:oint-hopf-field dà campi $V$ e $W$ con soli zeri non degeneri. Il campo $(V, W)$ è $\mathbf{0}$ esattamente nelle coppie $(p, q)$ di zeri. La derivata in tali punti è $\begin{pmatrix} dV_p & 0 \\ 0 & dW_q \end{pmatrix}$, quindi l'indice è il prodotto degli indici. La somma su tutte le coppie è il prodotto delle due somme. Se un fattore ha dimensione $0$, la formula conta le copie dell'altro fattore.
3. Sì. Per la parte 2 si ha $\chi(M)\chi(N) = 0$, quindi un fattore ha caratteristica di Eulero $0$. Esso ha dimensione positiva e per il @thm:oint-hopf-field ammette un campo privo di zeri.
:::

::: solution exr:oint-link-direction
1. Una nuova direzione di $K$ cambia l'orientazione di $K \times L$, quindi il grado cambia segno. Lo stesso vale per $L$. Se cambiano tutti e due, il numero resta invariato.
2. L'applicazione $\rho$ è un'isometria con parte lineare $R$ di determinante $-1$. La direzione da $\rho(x)$ a $\rho(y)$ è $R\lambda(x, y)$. L'applicazione $R \colon S^2 \to S^2$ ha grado $-1$, quindi il numero di allacciamento cambia segno.
3. Durante il movimento le immagini di $K$ e $L$ restano disgiunte, quindi il numero di allacciamento non cambia. Con la parte 2 si ha $\operatorname{lk}(K, L) = -\operatorname{lk}(K, L)$. Quindi è $0$. Per esempio, il link di Hopf non può essere portato alla sua immagine speculare con queste direzioni.
:::

::: solution exr:oint-surface-sphere
1. L'integrale è $4\pi \deg f$ per il @lem:oint-degree-homology. Per la parte 2 del @thm:oint-hopf-degree $f$ è omotopa a una applicazione costante esattamente se $\deg f = 0$.
2. Il vettore $V(x)$ è la parte di $\mathbf{v}$ ortogonale a $n(x)$, quindi è tangente a $\Sigma$. È $\mathbf{0}$ esattamente se $n(x) = \pm\mathbf{v}$. In un tale punto $\mathbf{v} \cdot n$ ha un massimo o un minimo su $\Sigma$, quindi la sua derivata è $0$. Quindi $dV = -(\mathbf{v} \cdot n) \, dn = \mp dn$. Questo è un endomorfismo di $T_x\Sigma$, e gli spazi $T_x\Sigma$ e $T_{n(x)}S^2$ sono lo stesso piano con la stessa orientazione, poiché $n(x)$ viene per primo in tutti e due i casi. La dimensione è $2$, quindi $\det(\mp dn) = \det dn$. Questo non è $0$, poiché $\pm\mathbf{v}$ sono valori regolari. Quindi gli zeri sono non degeneri e l'indice è il segno di $x$ come controimmagine con $n$. I punti sopra $\mathbf{v}$ hanno somma $\deg n$, e e così i punti sopra $-\mathbf{v}$. Per il @thm:oint-poincare-hopf $2 \deg n = \chi(\Sigma)$.
3. Esattamente se $\deg n = 0$, quindi se $\chi(\Sigma) = 0$. Questo è il caso del toro, per ogni embedding.
:::

::: solution exr:oint-gauss-random
1. Le due funzioni seguenti definiscono le curve e i poligoni. Le funzioni `Linking` e `Gauss` sono quelle della Sezione 4.9 e del suo file. Per il seme $1833$ e poligoni con $200$ vertici il numero di allacciamento è $0$ per $32$ coppie, $1$ per $9$, $-1$ per $8$ e $2$ per una coppia. Con $400$ punti su ogni curva l'errore massimo dell'integrale è $2 \cdot 10^{-7}$.

```go file=examples/G9/index/index_test.go region=random
// fourier returns a random closed curve with the frequencies 1, 2 and 3.
func fourier(rng *rand.Rand) Curve {
    var a, b [4][3]float64
    for f := 1; f <= 3; f++ {
        for i := range a[f] {
            a[f][i] = rng.NormFloat64() / float64(f)
            b[f][i] = rng.NormFloat64() / float64(f)
        }
    }
    return func(t float64) (x, dx [3]float64) {
        for f := 1; f <= 3; f++ {
            w := float64(f)
            s, c := math.Sincos(w * t)
            for i := range x {
                x[i] += a[f][i]*c + b[f][i]*s
                dx[i] += w * (b[f][i]*c - a[f][i]*s)
            }
        }
        return x, dx
    }
}

// inscribe returns the polygon through n points of the curve, with the unit
// 1/10000.
func inscribe(c Curve, n int) Polygon {
    out := make(Polygon, n)
    for i := range out {
        x, _ := c(2 * math.Pi * float64(i) / float64(n))
        out[i] = round(x)
    }
    return out
}
```

2. Dove le curve hanno distanza $\delta$, l'integrale ha un picco di altezza dell'ordine di $1/\delta^2$ e larghezza dell'ordine di $\delta$. Se il passo del parametro non è molto minore di $\delta$, la regola salta il picco o lo conta troppe volte. Perciò l'errore cresce rapidamente quando $\delta$ si avvicina al passo.
   Per il poligono, si sposta ogni punto della curva lungo un segmento rettilineo verso il punto del poligono con lo stesso parametro. Se $|x''| \leq C$ e il passo è $h$, questo spostamento ha lunghezza al più $Ch^2/8$. Se la somma di questi limiti per tutte e due le curve è minore della distanza tra le curve, allora restano disgiunte durante lo spostamento e i numeri di allacciamento sono uguali.
:::

::: solution exr:oint-torus-fixed
1. Solleva un'omotopia da $f_A$ a $f$ in $\mathbb{R}^n$, partendo da $x \mapsto Ax$. Questo dà $F_t$ con $F_0(x) = Ax$. Per $k \in \mathbb{Z}^n$ il vettore $F_t(x + k) - F_t(x)$ sta in $\mathbb{Z}^n$ ed è continuo in $t$ e $x$, quindi è $Ak$ per ogni $t$. Sia $F = F_1$ e $g(x) = F(x) - Ax$. Allora $g(x + k) = g(x)$.
2. L'equazione è $x = (1 - A)^{-1}(g(x) - c)$. La funzione $g$ è continua e periodica, quindi è limitata. Il secondo membro è un'applicazione continua da $\mathbb{R}^n$ a una palla chiusa, e manda questa palla in se stessa. Per il teorema di Brouwer essa ha un punto fisso.
3. Sia $x$ una soluzione dell'equazione per $c$, e sia $x' = x + k$ una soluzione per $c'$. Allora $c' = F(x + k) - x - k = c + (A - 1)k$. Quindi le soluzioni per $c$ e $c'$ danno lo stesso punto di $T^n$ solo se $c - c' \in (1 - A)\mathbb{Z}^n$. L'indice di questo sottogruppo in $\mathbb{Z}^n$ è $|\det(1 - A)|$. Quindi ci sono almeno tanti punti fissi.
4. Per il @thm:oint-lefschetz-count la somma è $L(f) = L(f_A)$. Tutti i $|\det(1 - A)|$ punti fissi di $f_A$ hanno il segno di $\det(1 - A)$. Quindi la somma è $\det(1 - A)$.
:::

::: solution exr:oint-odd-euler
1. Sia $V$ un campo con un numero finito di zeri. Il campo $-V$ ha gli stessi zeri e per il @chk:oint-index ogni indice viene moltiplicato per $(-1)^m$. Per il @thm:oint-poincare-hopf tutte e due le somme sono $\chi(M)$. Quindi $\chi(M) = (-1)^m \chi(M)$ e $\chi(M) = 0$ per $m$ dispari. L'indice e il teorema non richiedono un'orientazione.
2. La diagonale è il grafico dell'identità, quindi per il @thm:oint-lefschetz-count $\Delta \cdot \Delta = L(\mathrm{id}) = \chi(M)$. Per $m$ dispari la sottovarietà $\Delta$ ha dimensione dispari in una varietà di dimensione $2m$. Per la parte 4 della @prop:oint-symmetry $\Delta \cdot \Delta = 0$.
3. Sia $F_j$ l'insieme dei punti fissi di $\phi_t$ per $t = 2^{-j}$. L'applicazione $\phi_t$ è omotopa all'identità, quindi $L(\phi_t) = \chi(M) \neq 0$ e $F_j$ non è vuoto per il @thm:lef-lefschetz. È chiuso e $F_{j+1} \subseteq F_j$, poiché $\phi_{2t} = \phi_t \circ \phi_t$. La varietà è compatta, quindi esiste un punto $x$ in tutte le $F_j$. È fisso per $\phi_t$ per ogni $t = r \, 2^{-j}$ con $r \in \mathbb{Z}$. Questi numeri sono densi in $\mathbb{R}$, quindi $\phi_t(x) = x$ per ogni $t$ per continuità.
:::

::: solution exr:oint-hopf-map
1. Le fibre sono $L = \{(0, w) : |w| = 1\}$ sopra $0$ e $K = \{(z, 0) : |z| = 1\}$ sopra $\infty$. Il disco
$$ D = \{ (e^{i\theta}\sin\varphi, \, \cos\varphi) : 0 \leq \varphi \leq \pi/2 \} \subset S^3 $$
ha come bordo $K$. Incontra $L$ solo in $(0, 1)$. Lì lo spazio tangente di $D$ è il piano $z$ e il tangente di $L$ è $(0, i)$. Quindi l'intersezione è trasversale. Proietta dal punto $(1, -1)/\sqrt{2}$, che sta fuori da $D$ e $L$. Per la @prop:oint-linking-bound il numero di allacciamento è $\pm 1$. *Due fibre qualsiasi.* Le fibre sono le circonferenze $e^{is}c$ con $c \in S^3$. La direzione di crescita di $s$ è l'orientazione controimmagine di tutte le fibre, oppure di nessuna, poiché $S^2$ è connesso. Per il @lem:oint-move-points esiste una famiglia di diffeomorfismi di $S^2$ che porta $0$ e $\infty$ in due punti dati distinti, lungo cammini lisci $a_t \neq b_t$. Un cammino in $S^2$ si solleva a un cammino in $S^3$, poiché $p$ è un fibrato. Quindi le fibre sopra $a_t$ e $b_t$ si muovono in modo continuo e restano disgiunte. I cammini non riempiono $S^2$ per il @thm:pou-sard, così possiamo proiettare da un punto che nessuna fibre incontra durante il moto. Quindi il numero di allacciamento resta invariante.
2. Sia $q^{-1}(a) = \{a_1, \dots, a_r\}$ con i segni $\alpha_i$ e $q^{-1}(b) = \{b_1, \dots, b_s\}$ con i segni $\beta_j$. La controimmagine di $a$ con $q \circ p$ è l'unione delle fibre $p^{-1}(a_i)$. L'applicazione $dq$ manda lo spazio normale della fibre su $T_aS^2$ e moltiplica l'orientazione per $\alpha_i$. Quindi l'orientazione di $p^{-1}(a_i)$ in $(q \circ p)^{-1}(a)$ è $\alpha_i$ volte quella della parte 1. Il grado di un'applicazione su un'unione disgiunta è la somma dei gradi. Tutti i punti $a_i$ e $b_j$ sono distinti. Quindi il numero di allacciamento è
$$ \sum_{i, j} \alpha_i \beta_j h = \Bigl( \sum_i \alpha_i \Bigr) \Bigl( \sum_j \beta_j \Bigr) h = d^2 h . $$
:::

::: solution exr:oint-cp2-maps
1. Scala un punto fisso in modo che una coordinata sia $1$. Allora $[x^d, y^d, z^d] = [x, y, z]$ dice che ogni altra coordinata è $0$ o soddisfa $x^{d-1} = 1$. Ci sono $3$ punti con una coordinata diversa da $0$, $3(d - 1)$ punti con due, e $(d - 1)^2$ con tre. La somma è $d^2 + d + 1$. Nella carta $z = 1$ l'applicazione è $(x, y) \mapsto (x^d, y^d)$. In un punto fisso la sua derivata è la matrice diagonale con elementi $dx^{d-1}$ e $dy^{d-1}$, e ogni elemento è $0$ o $d$. Quindi $1 - df$ è una matrice complessa con elementi $1$ oppure $1 - d \neq 0$ sulla diagonale. Il suo determinante reale è positivo, e il segno è $+1$.
2. Il numero di Lefschetz è $L(f) = 1 + d + d^2$. È dispari per ogni intero $d$, quindi non è $0$, e $f$ ha un punto fisso. Per $d \neq 0, -1$ si ha $1 + d + d^2 \geq 3$. Per l'@eq:oint-lefschetz la somma dei segni è almeno $3$, quindi ci sono almeno tre punti.
3. Il grado è il fattore su $H^4$, che è $d^2 \geq 0$. Quindi non è mai $-1$. In particolare nessun diffeomorfismo di $\mathbb{C}P^2$ inverte l'orientazione.
:::

::: solution exr:oint-calugareanu
1. Sia $q(s, t) = \int_0^1 x'(s + r(t - s)) \, dr$, che è liscia. Allora $x(t) - x(s) = (t - s) q(s, t)$ e $q(s, s) = T(s)$. La curva non ha punti doppi, quindi $q(s, t) \neq \mathbf{0}$ per $s \leq t < s + \ell$. Quindi $e = q/|q|$ lì, anche per $t = s$. Vicino a $t = s + \ell$ si ha $x(t) - x(s) = (t - s - \ell) \, q(s + \ell, t)$ con un fattore negativo. Quindi $e = -q(s + \ell, t)/|q(s + \ell, t)|$, che è liscio, e il suo valore per $t = s + \ell$ è $-T(s)$.
   Con il calcolo dell'@eq:oint-gauss $e^*\sigma(\partial_s, \partial_t)$ è la funzione integranda di $\operatorname{Wr}$. L'insieme $A$ è compatto e copre ogni coppia di punti distinti della curva una volta sola. Quindi l'integrale è finito e vale $4\pi \operatorname{Wr}$.
2. Si ha $c_\varphi = -\sin\varphi \, u + \cos\varphi \, T$, quindi $c_\varphi \times c = T \times u$. Quindi
$$ c^*\sigma(\partial_s, \partial_\varphi) = \det(c, c_s, c_\varphi) = (T \times u) \cdot c_s = \cos\varphi \, \det(T, u, u') + \sin\varphi \, \det(T, u, T') . $$
L'integrale su $|\varphi| \leq \pi/2$ è $2\det(T, u, u')$ e l'integrale su $s$ è $4\pi \operatorname{Tw}$.
3. Per $\varepsilon$ piccolo il numero $\operatorname{lk}(K, K_\varepsilon)$ non dipende da $\varepsilon$, e $4\pi \operatorname{Lk} = \int \lambda_\varepsilon^* \sigma$ con
$$ \lambda_\varepsilon(s, t) = \frac{x(t) + \varepsilon u(t) - x(s)}{|x(t) + \varepsilon u(t) - x(s)|} . $$

*La parte $|t - s| \geq h$.* Lì $|x(t) - x(s)|$ ha un minimo positivo. Quindi $\lambda_\varepsilon$ e le sue derivate convergono uniformemente a quelle di $e$ per $\varepsilon \to 0$. Il limite è l'integrale di $e^*\sigma$ su questa parte. Differisce da $4\pi \operatorname{Wr}$ al più di $C_1h$, poiché $e^*\sigma$ è limitato.

*La striscia.* Poni $t = s + \varepsilon r$ con $|r| \leq h/\varepsilon$. Questo mantiene l'orientazione. Allora $\lambda_\varepsilon = G/|G|$ con
$$ G(s, r) = r \, q(s, s + \varepsilon r) + u(s + \varepsilon r) . $$
La funzione integranda è $\det(G, G_s, G_r)/|G|^3$, come nell'@eq:oint-gauss. Per $h$ piccolo i vettori $q$ e $u$ sono vicini a $T(s)$ e $u(s)$, che sono versori ortogonali. Quindi $|G| \geq (1 + |r|)/4$. La derivata di $q(s, s + \varepsilon r)$ rispetto a $s$ è limitata, quindi $|G_s| \leq C(1 + |r|)$. Vale $G_r = q + \varepsilon R$ con $|R| \leq C(1 + |r|)$, e $G \times q = u \times q$. Quindi $|G \times G_r| \leq C(1 + \varepsilon(1 + |r|)^2)$. Nel complesso la funzione integranda è al più
$$ C' \bigl( (1 + |r|)^{-2} + \varepsilon \bigr) . $$
Il termine $\varepsilon$ contribuisce all'integrale al più $2C'\ell h$. L'altro termine ha integrale finito su tutto $r$, quindi per la convergenza dominata possiamo portare il limite $\varepsilon \to 0$ dentro l'integrale. Nel limite $G = rT + u$. Con $r = \tan\varphi$, la direzione di $G$ è $\cos\varphi \, u + \sin\varphi \, T$, l'applicazione $c$ della parte 2, e $r$ che varia da $-\infty$ a $\infty$ corrisponde a $\varphi$ che varia da $-\pi/2$ a $\pi/2$. Quindi l'integrale sulla striscia differisce da $4\pi \operatorname{Tw}$ al più di $C_2h$ nel limite $\varepsilon \to 0$.

*Fine.* Vale $|4\pi \operatorname{Lk} - 4\pi \operatorname{Wr} - 4\pi \operatorname{Tw}| \leq (C_1 + C_2)h$ per ogni $h$ piccolo. Quindi la formula vale.
4. In un piano i tre vettori nel determinante sono dipendenti, quindi $\operatorname{Wr} = 0$ e $\operatorname{Tw} = \operatorname{Lk}$ è un intero. In generale solo $\operatorname{Lk}$ è un intero. Solo $\operatorname{Wr}$ è determinato dalla curva $x$; $\operatorname{Lk}$ e $\operatorname{Tw}$ dipendono dal nastro. Quindi tutti i nastri sulla stessa curva hanno la stessa differenza $\operatorname{Lk} - \operatorname{Tw}$. Fuller prende questa come definizione del writhe [@fuller1971].
:::
