---
title: Calcolo con reticoli del piano
source: content/G12-lie-groups/12-lattices/09-mahl-computing.md
source_hash: "34663f6a"
translator: agent
reviewed_by: ""
---

Questa sezione trasforma in programmi due risultati del capitolo: la riduzione di una base e la scelta di un reticolo casuale. Per $n = 2$ la riduzione è facile da fare. Sembra l'algoritmo di Euclide, con vettori al posto di numeri.

::: algorithm alg:mahl-reduce (Riduzione di Lagrange)
In ingresso: una base $v, w$ di un reticolo del piano. In uscita: una base $v, w$ con $|v| \le |w|$ e $|\langle v, w \rangle| \le \frac12|v|^2$.

1. Se $|w| < |v|$, scambia $v$ e $w$.
2. Sia $m$ un intero più vicino a $\langle v, w \rangle/|v|^2$ e sia $u = w - mv$.
3. Se $|u| \ge |w|$, fermati. Altrimenti sostituisci $w$ con $u$ e torna al passo 1.
:::

L'algoritmo si ferma, perché ogni nuovo ciclo rende il numero $|v|^2 + |w|^2$ più piccolo, e un reticolo ha solo un numero finito di vettori di lunghezza limitata. Alla fine $m = 0$ è una scelta possibile nel passo 2, quindi l'output è come promesso. Il primo vettore è allora un vettore minimo, per il calcolo nell'@eq:mahl-form-bound.

::: example ex:mahl-reduce (Due riduzioni)
Sia $v = (7, 1)$ e $w = (5, 1)$, così il covolume è $2$. Scambiali e sottrai una volta: la base è $(5, 1)$, $(2, 0)$. Scambia di nuovo. Ora $\langle v, w \rangle/|v|^2 = \frac{10}{4}$, e sia $2$ che $3$ sono interi più vicini. Con $m = 2$ la base è $(2, 0)$, $(1, 1)$. Dopo un altro scambio sottraiamo $(1, 1)$ da $(2, 0)$ e otteniamo
$$ v = (1, 1) , \qquad w = (1, -1) . $$ {#eq:mahl-reduced}
I due vettori sono ortogonali. Quindi questo è un reticolo quadrato di covolume $2$, e la sua forma è $\tau = i$.
:::

Il ciclo in Go segue l'algoritmo riga per riga. Si ferma anche in caso di parità, dove $|u| = |w|$.

```go file=examples/G12/lattices/reduce.go region=reduce
func Reduce(v, w Vec) (Vec, Vec) {
    for {
        if Dot(w, w) < Dot(v, v) {
            v, w = w, v
        }
        m := math.Round(Dot(v, w) / Dot(v, v))
        if m == 0 {
            return v, w
        }
        u := Vec{w[0] - m*v[0], w[1] - m*v[1]}
        if Dot(u, u) >= Dot(w, w) { // a tie, |<v, w>| = <v, v>/2
            return v, w
        }
        w = u
    }
}
```

Ora scegli un reticolo casuale. Per la Sezione 12.3 la forma ha densità $\frac3\pi \, dx \, dy/y^2$ su $\mathcal{F}$, e la direzione è uniforme. Scegli prima $x$ e poi $y$. Il calcolo nell'@eq:mahl-area mostra che $x$ ha densità $\frac3\pi(1 - x^2)^{-1/2}$. Quindi $x = \sin s$ con $s$ uniforme in $[-\frac\pi6, \frac\pi6]$. Per un $x$ fissato, la probabilità che $y$ sia maggiore di $c \ge \sqrt{1 - x^2}$ è $\sqrt{1 - x^2}/c$. Quindi $\sqrt{1 - x^2}/y$ è uniforme in $(0, 1]$.

::: algorithm alg:mahl-sample (Un reticolo casuale del piano)
In ingresso: numeri casuali uniformi indipendenti. In uscita: una base ridotta di un reticolo casuale con legge $\lambda_1$ su $X_2$.

1. Scegli $s$ in $[-\frac\pi6, \frac\pi6]$ e $u$ in $(0, 1]$. Sia $x = \sin s$ e $y = \sqrt{1 - x^2}/u$.
2. Scegli $\theta$ in $[0, 2\pi)$ e sia $v = y^{-1/2}(\cos\theta, \sin\theta)$.
3. Sia $w = (x + iy)v$, come prodotto di numeri complessi. Restituisci $v, w$.
:::

```go file=examples/G12/lattices/sample.go region=random
func Random(r *rand.Rand) (Vec, Vec) {
    x := math.Sin((r.Float64() - 0.5) * math.Pi / 3)
    y := math.Sqrt(1-x*x) / (1 - r.Float64())
    sin, cos := math.Sincos(2 * math.Pi * r.Float64())
    a := 1 / math.Sqrt(y)
    return Vec{a * cos, a * sin}, Vec{a * (x*cos - y*sin), a * (x*sin + y*cos)}
}
```

I test del pacchetto confrontano un campione di $100000$ reticoli con i teoremi della Sezione 12.6. Il numero medio di punti primitivi in un disco di area $5$ e in un semidisco di area $5$ deve essere vicino a $30/\pi^2 = 3.0396$. La parte dei reticoli con $\ell < \frac12$ deve essere vicina a $0.2387$. In tutti i casi la differenza deve essere inferiore a quattro errori standard.

Il terzo compito è seguire un'orbita di $g_t$. Per ogni $t$ riduciamo la base $g_t(1, 0)$, $g_t(\alpha, 1)$ e prendiamo la lunghezza del primo vettore. Ecco come è stata fatta la @fig:mahl-dani. La base $e^t(1, 0)$, $(e^t\alpha, e^{-t})$ ha vettori lunghi e quasi paralleli per $t$ grande, e allora la sottrazione perde cifre. L'errore di arrotondamento di $e^t\alpha$ viene moltiplicato per un coefficiente di grandezza circa $e^t$. Quindi con i soliti $16$ cifre e $\alpha$ vicino a $1$ la lunghezza ha un errore di circa $e^{2t} \cdot 10^{-16}$. Per $t \le 10$ questo è sotto $10^{-7}$, ma per $t = 14$ è circa $10^{-4}$.

::: example ex:mahl-orbit-table (L'orbita di $\frac27$)
Per $\alpha = \frac27$ e $t = 0, 1, 2, 3, 4$ il programma dà le lunghezze $1$, $0.8594$, $0.9473$, $0.3485$ e $0.1282$. Gli ultimi tre numeri sono $7e^{-2}$, $7e^{-3}$ e $7e^{-4}$. Da $t = 2$ in poi il vettore $(0, 7)$ di $\Lambda_\alpha$ è quello minimo.
:::

::: check chk:mahl-computing
1. Riduci la base $(4, 1)$, $(7, 2)$.
2. Nell'@alg:mahl-sample dimostra che $\ell(\Lambda) = y^{-1/2}$ per il risultato, e trova il valore massimo che può assumere.
3. Come si può ottenere un reticolo casuale di covolume $5$?
:::
