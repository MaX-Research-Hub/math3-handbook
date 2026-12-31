---
title: Partizioni dell'unità lisce
source: content/G4-manifolds/04-partitions-whitney/02-pou-partitions.md
source_hash: "c8c538c7"
translator: agent
reviewed_by: ""
---

G1 ha costruito partizioni dell'unità a partire da funzioni continue, prima per ricoprimenti finiti di uno spazio normale (@thm:ury-partition) e poi per spazi paracompatti (@thm:metz-partition). Su una varietà liscia vogliamo che le funzioni siano lisce, così che possano moltiplicare oggetti lisci mantenendoli lisci. Questa sezione dimostra che le partizioni dell'unità lisce esistono su ogni varietà liscia, per ogni ricoprimento aperto.

## La definizione

Sia $(U_\alpha)_{\alpha \in A}$ un ricoprimento aperto di una varietà liscia $M$. L'insieme degli indici $A$ può essere infinito e non numerabile. Una famiglia di sottoinsiemi di $M$ è localmente finita quando ogni punto di $M$ ha un intorno che incontra solo un numero finito di membri della famiglia (@def:metz-locally-finite).

::: definition def:pou-partition (Partizione dell\'unità liscia)
Sia $(U_\alpha)_{\alpha \in A}$ un ricoprimento aperto di una varietà liscia $M$. Una **partizione dell'unità liscia** subordinata a $(U_\alpha)$ è una famiglia $(\psi_\alpha)_{\alpha \in A}$ di funzioni lisce $\psi_\alpha \colon M \to [0, 1]$ tali che:

1. $\operatorname{supp} \psi_\alpha \subseteq U_\alpha$ per ogni $\alpha$;
2. la famiglia dei supporti $(\operatorname{supp} \psi_\alpha)$ è localmente finita;
3. $\sum_{\alpha \in A} \psi_\alpha(p) = 1$ per ogni $p \in M$.
:::

::: lean def:pou-partition
:::

Per la condizione 2, ogni punto $p$ ha un intorno $W$ su cui tutti tranne un numero finito di $\psi_\alpha$ si annullano. Quindi la somma nella condizione 3 è una somma finita su $W$, e non solleva problemi di convergenza. Più in generale, per qualsiasi funzione liscia $f_\alpha$ su $U_\alpha$, la somma $\sum_\alpha \psi_\alpha f_\alpha$, dove ogni termine è posto a $0$ fuori da $U_\alpha$, è una somma finita di funzioni lisce su $W$. Quindi è liscia su $M$. Ecco come le partizioni dell'unità incollano.

La condizione 1 richiede che il supporto, che è chiuso, stia dentro $U_\alpha$. La condizione più debole che $\psi_\alpha = 0$ fuori da $U_\alpha$ non basterebbe. La funzione $\psi_\alpha f_\alpha$ deve essere liscia vicino al bordo di $U_\alpha$, e lì $f_\alpha$ può diventare illimitata.

## Un'esaustione compatta

La dimostrazione di esistenza richiede un modo di dividere $M$ in una quantità numerabile di pezzi compatti. È qui che entrano le condizioni della @def:smf-smooth-manifold, di Hausdorff e a base numerabile.

::: lemma lem:pou-compact-exhaustion (Esaustione compatta)
Ogni varietà topologica $M$ ha compatti $K_1, K_2, \dots$ con $K_j \subseteq \operatorname{int} K_{j+1}$ per ogni $j$ e $\bigcup_j K_j = M$.
:::

::: proof
Ogni punto $p$ ha una carta $(U, \varphi)$, e una palla $B$ con $\bar{B} \subseteq \varphi(U)$ centrata in $\varphi(p)$. L'insieme $\varphi^{-1}(\bar{B})$ è compatto, ed è chiuso poiché $M$ è di Hausdorff. Quindi gli insiemi aperti con chiusura compatta formano una base della topologia. Ogni aperto di una base numerabile è unione di questi insiemi. Quindi possiamo scegliere una quantità numerabile di aperti $V_1, V_2, \dots$ con chiusure compatte che ricoprono $M$, perché $M$ è a base numerabile (ogni membro della base numerabile che sta in qualche insieme di questo tipo è uno dei $V_i$).

Sia $K_1 = \bar{V}_1$. Supponi che $K_j$ sia costruito. È compatto e coperto dai $V_i$, quindi $K_j \subseteq V_1 \cup \dots \cup V_m$ per qualche $m$, e possiamo prendere $m \ge j + 1$. Sia $K_{j+1} = \bar{V}_1 \cup \dots \cup \bar{V}_m$. È compatto, il suo interno contiene $V_1 \cup \dots \cup V_m \supseteq K_j$, e contiene $V_{j+1}$. Quindi l'unione dei $K_j$ contiene ogni $V_i$, ed è $M$.
:::

::: lean lem:pou-compact-exhaustion
:::

Su $\mathbb{R}^n$ le palle chiuse $K_j = \bar{B}_j$ costituiscono un'esaustione compatta. Su una varietà compatta possiamo prendere $K_j = M$ per ogni $j$. La retta lunga di G1 (@prop:metz-long-line) non ha un'esaustione compatta, poiché ogni suo compatto sta in un pezzo iniziale numerabile.

## Esistenza

::: theorem thm:pou-partition-exists (Esistenza delle partizioni dell'unità lisce)
Sia $M$ una varietà liscia e $(U_\alpha)_{\alpha \in A}$ un ricoprimento aperto di $M$. Esiste allora una partizione dell'unità liscia $(\psi_\alpha)_{\alpha \in A}$ subordinata a $(U_\alpha)$.
:::

::: proof
Prendi un'esaustione compatta $(K_j)$ dal @lem:pou-compact-exhaustion, e poni $K_0 = K_{-1} = \varnothing$. Per $j \ge 0$, sia
$$ A_j = K_{j+1} \setminus \operatorname{int} K_j , \qquad W_j = \operatorname{int} K_{j+2} \setminus K_{j-1} . $$
La corona $A_j$ è compatto, come sottoinsieme chiuso di $K_{j+1}$, e sta nell'aperto $W_j$. Le corone ricoprono $M$: per $p \in M$ prendi il più piccolo $j$ tale che $p \in K_{j+1}$; allora $p \notin K_j$, quindi $p \in A_j$.

Fissa $j$. Per ogni $p \in A_j$ scegli un indice $\alpha(p)$ con $p \in U_{\alpha(p)}$. Per il @lem:tgt-bump esiste una funzione liscia $\beta_p \colon M \to [0, 1]$ che vale $1$ su un intorno aperto $V_p$ di $p$, con supporto in un compatto di $U_{\alpha(p)} \cap W_j$. Gli insiemi $V_p$ ricoprono il compatto $A_j$, quindi un numero finito di essi lo ricopre. Raccogli le funzioni corrispondenti su tutti i $j$, e numerale $\beta_1, \beta_2, \dots$, con l'indice $\alpha(k)$ della funzione $\beta_k$.

I supporti delle $\beta_k$ sono localmente finiti. Un punto $p$ sta nell'aperto $\operatorname{int} K_{i+1}$ per qualche $i$. Una funzione del livello $j$ ha il supporto in $W_j \subseteq M \setminus K_{j-1}$, che non incontra $\operatorname{int} K_{i+1}$ quando $j - 1 \ge i + 1$. Quindi solo i livelli $j \le i + 1$ incontrano questo intorno di $p$, con un numero finito di funzioni ognuno.

Quindi $\beta = \sum_k \beta_k$ è una funzione liscia su $M$. È positiva ovunque: ogni $p$ sta in qualche corona $A_j$, quindi in qualche $V_q$, dove $\beta_q = 1$. Sia
$$ \psi_\alpha = \frac{1}{\beta} \sum_{k \, : \, \alpha(k) = \alpha} \beta_k , $$
che è $0$ quando nessun $k$ ha $\alpha(k) = \alpha$. Ogni $\psi_\alpha$ è liscia, con valori in $[0, 1]$, e $\sum_\alpha \psi_\alpha = \beta/\beta = 1$. L'unione di una famiglia localmente finita di insiemi chiusi è chiusa, quindi il supporto di $\psi_\alpha$ sta nell'unione dei supporti delle $\beta_k$ con $\alpha(k) = \alpha$, e questa unione sta in $U_\alpha$. Infine, un intorno di $p$ che incontra solo un numero finito di supporti delle $\beta_k$ incontra solo un numero finito di supporti delle $\psi_\alpha$.
:::

::: lean thm:pou-partition-exists
:::

L'ultimo passaggio raggruppa una famiglia numerabile indicizzata da $k$ in una famiglia indicizzata dal ricoprimento. I supporti delle $\beta_k$ sono compatti, ma i supporti delle $\psi_\alpha$ possono non esserlo. Per un ricoprimento finito di una varietà compatta la dimostrazione fornisce un numero finito di funzioni.

Il teorema dimostra anche che una varietà liscia è paracompatta: dato un ricoprimento aperto, gli insiemi aperti $\{ \psi_\alpha > 0 \}$ formano un raffinamento aperto localmente finito. Questo è l'enunciato del Capitolo 1 secondo cui una varietà a base numerabile è paracompatta, e il @thm:metz-partition fornisce allora le partizioni dell'unità continue. La dimostrazione qui sopra non usa il @thm:metz-partition, poiché richiede funzioni lisce e le costruisce direttamente.

## Partizioni dell\'unità sulla circonferenza e sulla sfera

Su $S^1$ indichiamo i punti con il loro angolo $\theta$, e con $d(\theta, c) \in [0, \pi]$ l'angolo tra i punti con angoli $\theta$ e $c$. Sia $c_k = 2\pi (k - 1)/3$ per $k = 1, 2, 3$, e sia $U_k$ l'arco aperto dei punti con $d(\theta, c_k) < 1.4$. Poiché $1.4 > \pi/3$, i tre archi ricoprono la circonferenza, come nella @fig:pou-opening. Il calcolo della partizione dell'unità nella figura segue la dimostrazione qui sopra, con una gobba per ogni arco.

::: algorithm alg:pou-partition (Una partizione dell'unità sulla circonferenza)
In ingresso: i centri $c_1, c_2, c_3$ di tre archi, raggi $0 < r < R < w$ con $r > \pi/3$ e $w < \pi$, e un numero $m$ di punti di prova.

1. Per $k = 1, 2, 3$ sia $\beta_k(\theta) = h\big( (R^2 - d(\theta, c_k)^2)/(R^2 - r^2) \big)$, con la funzione a gradino $h$ dell'@eq:pou-step.
2. Sia $\beta = \beta_1 + \beta_2 + \beta_3$ e $\psi_k = \beta_k/\beta$.
3. Agli angoli $\theta_i = 2\pi i/m$, $i = 0, \dots, m - 1$, calcola l'errore $\max_i \lvert \psi_1 + \psi_2 + \psi_3 - 1 \rvert$, e verifica che $\psi_k(\theta_i) = 0$ ogni volta che $d(\theta_i, c_k) \ge R$.

In uscita: le tre funzioni $\psi_k$, l'errore massimo della somma, e il risultato della verifica dei supporti.
:::

La funzione $\beta_k$ è liscia: $d(\theta, c_k)^2 = (\theta - c_k)^2$ è liscio vicino agli angoli dove $d < R$, per una scelta opportuna di $\theta$. Inoltre $\beta_k = 0$ vicino agli angoli dove $d \ge R$, incluso il punto opposto a $c_k$, dove $d$ non è liscio. Inoltre $\beta_k = 1$ dove $d(\theta, c_k) \le r$, e questi tre archi chiusi ricoprono la circonferenza poiché $r > \pi/3$. Quindi $\beta \ge 1$, e il passo 2 non divide mai per $0$. Il supporto di $\psi_k$ è l'arco chiuso $d(\theta, c_k) \le R$, dentro $U_k$ quando $R < 1.4$. Il pacchetto `examples/G4/whitney` esegue l'algoritmo con $r = 1.1$, $R = 1.3$ e $w = 1.4$.

```go file=examples/G4/whitney/partition.go region=partition
// Flat is the function g(t) = exp(-1/t) for t > 0 and 0 for t <= 0, smooth with all derivatives 0 at 0.
func Flat(t float64) float64 {
    if t <= 0 {
        return 0
    }
    return math.Exp(-1 / t)
}

// Step is the smooth step h(t) = g(t)/(g(t) + g(1 - t)): 0 for t <= 0, 1 for t >= 1, increasing in between.
func Step(t float64) float64 {
    a, b := Flat(t), Flat(1-t)
    return a / (a + b)
}

// AngleDist returns the angle in [0, pi] between the points of the circle with the angles s and t.
func AngleDist(s, t float64) float64 {
    d := math.Mod(math.Abs(s-t), 2*math.Pi)
    if d > math.Pi {
        d = 2*math.Pi - d
    }
    return d
}

// Arcs is a cover of the circle by open arcs of half-width W about the angles C, with bumps that are 1 within the
// angle R1 of their centre and 0 beyond the angle R2, where R1 < R2 < W.
type Arcs struct {
    C         []float64
    R1, R2, W float64
}

// Bump returns the bump beta_k(t) = h((R2^2 - d^2)/(R2^2 - R1^2)) of the arc k, with d the angle to its centre.
func (a Arcs) Bump(k int, t float64) float64 {
    d := AngleDist(t, a.C[k])
    return Step((a.R2*a.R2 - d*d) / (a.R2*a.R2 - a.R1*a.R1))
}

// Partition returns the values psi_k(t) = beta_k(t) / sum_j beta_j(t) of the partition of unity at the angle t.
func (a Arcs) Partition(t float64) []float64 {
    psi := make([]float64, len(a.C))
    sum := 0.0
    for k := range a.C {
        psi[k] = a.Bump(k, t)
        sum += psi[k]
    }
    for k := range psi {
        psi[k] /= sum
    }
    return psi
}

// Check evaluates the partition at m equally spaced angles. It returns the largest error |sum_k psi_k - 1| and
// whether each psi_k vanishes at the test angles at least R2 away from its centre, so outside its arc.
func (a Arcs) Check(m int) (maxErr float64, supportsOK bool) {
    supportsOK = true
    for i := 0; i < m; i++ {
        t := 2 * math.Pi * float64(i) / float64(m)
        psi := a.Partition(t)
        sum := 0.0
        for k, p := range psi {
            sum += p
            if AngleDist(t, a.C[k]) >= a.R2 && p != 0 {
                supportsOK = false
            }
        }
        maxErr = math.Max(maxErr, math.Abs(sum-1))
    }
    return maxErr, supportsOK
}

// ThreeArcs is the cover of the chapter: centres 0, 2pi/3, 4pi/3, with R1 = 1.1, R2 = 1.3 and W = 1.4.
func ThreeArcs() Arcs {
    return Arcs{C: []float64{0, 2 * math.Pi / 3, 4 * math.Pi / 3}, R1: 1.1, R2: 1.3, W: 1.4}
}
```

Su $S^1$ l'errore della somma è un errore di arrotondamento dei numeri in virgola mobile, circa $10^{-16}$: l'identità $\sum \psi_k = 1$ vale esattamente nell'algebra del passo 2.

Su $S^2$, le due carte stereografiche $\varphi_N$ e $\varphi_S$ del Capitolo 1 hanno domini $U_N = S^2 \setminus \{ N \}$ e $U_S = S^2 \setminus \{ S \}$. Sia
$$ \psi_S(x, y, z) = h(2z + 1) , \qquad \psi_N(x, y, z) = h(-2z) . $$ {#eq:pou-sphere-partition}
Per il @lem:pou-step, $\psi_S + \psi_N = h(2z + 1) + h\big( 1 - (2z + 1) \big) = 1$. La funzione $\psi_S$ vale $0$ dove $z \le -1/2$, quindi il suo supporto sta in $U_S$. La funzione $\psi_N$ vale $0$ dove $z \ge 0$, quindi il suo supporto sta in $U_N$. Quindi $(\psi_N, \psi_S)$ è una partizione dell'unità liscia subordinata a $(U_N, U_S)$. La @fig:pou-sphere-partition mostra le due funzioni.

::: figure fig:pou-sphere-partition {fig=g4-pou-sphere-partition width=1.0}
La partizione dell'unità @eq:pou-sphere-partition su $S^2$. (a) La funzione $\psi_S(x, y, z) = h(2z + 1)$, a colori pieni dove vale $1$ e pallida dove vale $0$; si annulla sulla calotta $z \le -1/2$ attorno al polo sud $S$. (b) La funzione $\psi_N = 1 - \psi_S$, che si annulla sull'emisfero superiore. Ogni supporto esclude un polo, quindi sta nel dominio di una carta stereografica.
:::

Una funzione $f$ su $S^2$ è ora la somma di $\psi_N f$ e $\psi_S f$. La prima vive nella carta $\varphi_N$, che vede tutto il suo supporto, e la seconda nella carta $\varphi_S$. Molte dimostrazioni sulle varietà iniziano con questa suddivisione: dimostra un enunciato per funzioni con supporto in una carta, e somma.

::: check chk:pou-partitions
1. Su $\mathbb{R}$ con il ricoprimento $U_1 = (-\infty, 1)$ e $U_2 = (-1, \infty)$, scrivi una partizione dell'unità liscia subordinata a questo ricoprimento con la funzione a gradino $h$.
2. Dai un'esaustione compatta del disco aperto $\{ \lVert \mathbf{x} \rVert < 1 \}$ in $\mathbb{R}^2$.
3. Perché non può esistere una partizione dell'unità liscia su $S^1$ subordinata al ricoprimento formato da un arco $S^1 \setminus \{ (1, 0) \}$ e l'insieme $\{ (1, 0) \}$?
:::
