---
title: Calcoli in una varietà di Hadamard
source: content/G8-riemannian-geometry/08-cartan-hadamard-theorem/09-chad-computing.md
source_hash: "06f6d5e9"
translator: agent
reviewed_by: ""
---

In $\mathbb{H}^2$ tutte le distanze hanno formule chiuse. Usiamo l'iperboloide con la forma $\langle p, q \rangle_L = p_1 q_1 + p_2 q_2 - p_3 q_3$ e $\cosh d(p, q) = -\langle p, q \rangle_L$ (@ex:rmet-hyperbolic-distance). Per punti vicini questa formula perde tutte le cifre, perché $\cosh d - 1 \approx \frac{1}{2} d^2$. È meglio usare la forma sulla differenza: $\langle p - q, p - q \rangle_L = 2 \cosh d - 2 = 4 \sinh^2 \frac{d}{2}$.

## Triangoli

Poni $z = (0, 0, 1)$, e siano $x$ e $y$ alle distanze $a$ e $b$ con angolo $\gamma$ tra loro. Allora $-\langle x, y \rangle_L$ è
$$ \cosh c = \cosh a \cosh b - \sinh a \sinh b \cos \gamma . $$ {#eq:chad-law}
Sottrai $\cosh(a - b)$ da tutti e due i membri e usa $\cosh u - 1 = 2 \sinh^2 \frac{u}{2}$ e $1 - \cos \gamma = 2 \sin^2 \frac{\gamma}{2}$. Il risultato non ha termini negativi:
$$ \sinh^2 \tfrac{c}{2} = \sinh^2 \tfrac{a - b}{2} + \sinh a \sinh b \sin^2 \tfrac{\gamma}{2} . $$ {#eq:chad-half}
Per l'angolo poni $s = \frac{1}{2}(a + b + c)$. Dall'@eq:chad-law ottieni $2 \sin^2 \frac{\gamma}{2} \sinh a \sinh b = \cosh c - \cosh(a - b) = 2 \sinh(s - a) \sinh(s - b)$. Allo stesso modo $2 \cos^2 \frac{\gamma}{2} \sinh a \sinh b = \cosh(a + b) - \cosh c = 2 \sinh s \sinh(s - c)$. Il rapporto è
$$ \tan^2 \tfrac{\gamma}{2} = \frac{\sinh(s - a) \sinh(s - b)}{\sinh s \sinh(s - c)} . $$ {#eq:chad-tangent}
Nel piano la stessa formula vale senza le lettere $\sinh$.

::: algorithm alg:chad-triangle (Triangolo iperbolico)
In ingresso: due lati $a, b > 0$ e l'angolo $\gamma \in (0, \pi)$ tra loro.

1. Calcola $c$ dall'@eq:chad-half.
2. Calcola gli altri due angoli dall'@eq:chad-tangent, con le lettere scambiate.
3. Per il triangolo di confronto, usa la forma piana dell'@eq:chad-tangent con gli stessi $a, b, c$.
:::

```go file=examples/G8/hadamard/hadamard.go region=triangle
// ThirdSide returns the side opposite the angle gamma between the sides a and b.
func ThirdSide(a, b, gamma float64) float64 {
    u, v := math.Sinh((a-b)/2), math.Sin(gamma/2)
    return 2 * math.Asinh(math.Sqrt(u*u+math.Sinh(a)*math.Sinh(b)*v*v))
}

// Angles returns the angles opposite the sides a, b, c, which satisfy the strict triangle inequalities. With f = sinh
// they belong to the hyperbolic triangle, and with f(x) = x to the plane triangle.
func Angles(f func(float64) float64, a, b, c float64) [3]float64 {
    s := (a + b + c) / 2
    fs, fa, fb, fc := f(s), f(s-a), f(s-b), f(s-c)
    half := func(x, y, z float64) float64 { return 2 * math.Atan(math.Sqrt(y*z/(fs*x))) }
    return [3]float64{half(fa, fb, fc), half(fb, fc, fa), half(fc, fa, fb)}
}
```

Per $a = b = 1$ e $\gamma = 60°$ il programma dà $c = 1.11633$. Un test prende $1000$ terne casuali di punti, esclude $16$ che stanno quasi su una geodetica, e prende dieci corde in ogni altro triangolo. Verifica che nessun angolo e nessuna corda sia maggiore nel triangolo di confronto.

## Il centro di un insieme finito

Il centro della @prop:chad-ball è il punto dove la distanza massima è minima. La funzione $F$ non è liscia, ma una regola semplice converge: vai verso un punto più lontano, con passi sempre più piccoli.

::: algorithm alg:chad-centre (Regola del punto più lontano)
In ingresso: un insieme finito $A \subset H$ non vuoto, un punto $c_1 \in H$, e un errore $\varepsilon > 0$.

1. Sia $R$ la distanza massima da $c_1$ a un punto di $A$.
2. Per $i = 1, 2, \dots$ trova un punto $a_i$ di $A$ più lontano da $c_i$. Sia $c_{i+1}$ il punto alla frazione $\frac{1}{i + 1}$ della geodetica da $c_i$ ad $a_i$.
3. Fermati appena $i \ge (R/\varepsilon)^2$, e restituisci $c_i$.
:::

::: proposition prop:chad-rate (L'errore)
Sia $c$ il centro e $r$ il raggio di $A$. I punti dell'@alg:chad-centre soddisfano
$$ d(c_i, c)^2 \le \frac{d(c_1, c)^2 + (i - 1) r^2}{i^2} . $$ {#eq:chad-rate}
Quindi il punto restituito ha $d(c_i, c) \le \varepsilon$. Se $c_1 \in A$, allora $d(c_i, c)^2 \le r^2/i$.
:::

::: proof
Sia $e_i = d(c_i, c)$ e $t = \frac{1}{i + 1}$. Vale $d(c, a_i) \le r$, e $d(c_i, a_i)^2 = F(c_i) \ge r^2 + e_i^2$ per l'@eq:chad-centre. Quindi l'@eq:chad-cat0 per il punto $c$ e la geodetica da $c_i$ ad $a_i$ dà
$$ e_{i+1}^2 \le (1 - t) e_i^2 + t r^2 - t(1 - t)(r^2 + e_i^2) = (1 - t)^2 e_i^2 + t^2 r^2 . $$
Moltiplica per $(i + 1)^2$. Allora $(i + 1)^2 e_{i+1}^2 \le i^2 e_i^2 + r^2$, e la somma su $i$ è l'@eq:chad-rate. Per l'@eq:chad-centre $r^2 + e_1^2 \le F(c_1) = R^2$. Quindi $e_i^2 \le \frac{R^2}{i}$, che al momento dell'arresto è al più $\varepsilon^2$. Se $c_1 \in A$, allora $e_1 \le r$.
:::

```go file=examples/G8/hadamard/hadamard.go region=walk
// Farthest returns the index of a point of A with the greatest distance from c, and this distance.
func Farthest(A []Point, c Point) (k int, r float64) {
    for i, a := range A {
        if d := Dist(c, a); d > r {
            k, r = i, d
        }
    }
    return k, r
}

// Walk returns c and the next n steps of the farthest point rule for A. The step i goes the
// fraction 1/(i+1) of the way to a farthest point of A.
func Walk(A []Point, c Point, n int) []Point {
    out := []Point{c}
    for i := 1; i <= n; i++ {
        k, _ := Farthest(A, c)
        c = Along(c, A[k], 1/float64(i+1))
        out = append(out, c)
    }
    return out
}
```

La regola richiede solo distanze e geodetiche, quindi funziona in ogni varietà di Hadamard per cui queste sono note. Per l'errore $\varepsilon$ richiede circa $(R/\varepsilon)^2$ passi. `Walk` riceve il numero di passi come input. Nella @fig:chad-centre (b) l'errore reale è molto sotto la limitazione, ma diminuisce comunque lentamente. In $\mathbb{H}^2$ esiste anche un metodo finito.

::: proposition prop:chad-support (Punti che determinano la palla)
Sia $A \subset \mathbb{H}^2$ finito con almeno due punti. Allora due o tre punti di $A$ hanno la stessa palla minima di $A$.
:::

::: proof
Sia $c$ il centro e $r > 0$ il raggio. Per ogni $a \in A$ con $d(c, a) = r$ sia $u_a$ il versore in $c$ che punta ad $a$. Supponi che $0$ non stia nell'inviluppo convesso di questi vettori, e sia $w \ne 0$ il punto dell'inviluppo più vicino a $0$. Per l'@eq:chad-projection in $T_c\mathbb{H}^2$ abbiamo $|u_a|^2 \ge |w|^2 + |w - u_a|^2$, quindi $\langle w, u_a \rangle \ge |w|^2 > 0$ per tutti. Per la variazione prima le distanze da questi punti diminuiscono se $c$ si muove nella direzione $w$, e gli altri punti restano a distanze minori di $r$. Questo contraddice la scelta di $c$.

Quindi $0$ sta nell'inviluppo convesso. Questo inviluppo è un segmento o un poligono con vertici tra i vettori $u_a$. Un poligono si può scomporre in triangoli con gli stessi vertici. Quindi $0$ è una combinazione di due o tre dei vettori con coefficienti positivi. Un solo vettore non basta, poiché $|u_a| = 1$. Sia $S$ l'insieme di questi due o tre punti. Per $z \ne c$ poni $w = \exp_c^{-1}(z)$. Qualche $a \in S$ ha $\langle w, u_a \rangle \le 0$, e allora $d(z, a)^2 \ge d(z, c)^2 + r^2 > r^2$ per il @thm:chad-cosine. Quindi $c$ è anche il centro di $S$, con lo stesso raggio.
:::

Per due punti il centro è il punto medio, che è $p + q$ diviso per la sua lunghezza. Il centro $x$ di tre punti $p, q, s$ sul bordo soddisfa $\langle x, p \rangle_L = \langle x, q \rangle_L = \langle x, s \rangle_L$. Quindi $x$ è un multiplo del vettore ortogonale a $p - q$ e $p - s$ rispetto alla forma $\langle , \rangle_L$. La funzione `Ball` del pacchetto parte da un insieme $S$ di un punto di $A$. A ogni giro aggiunge a $S$ un punto di $A$ più lontano dal centro di $S$, e poi tiene i due o tre punti che determinano la palla. La palla vecchia non contiene il nuovo punto, quindi il raggio cresce a ogni giro. Quindi nessun insieme $S$ si ripete, e il metodo termina. L'@exr:chad-hundred-centres lo confronta con l'@alg:chad-centre.

::: check chk:chad-computing
1. Che cosa succede a $\gamma$ nell'@eq:chad-tangent se $c$ tende a $a + b$?
2. Quanti passi richiede l'@alg:chad-centre per $R = 1$ e $\varepsilon = 0.01$?
3. Sia $A$ formato da due punti, e sia $c_1$ uno dei due. $c_2$ è il centro? E $c_3$?
:::
