---
title: Il teorema di Hilbert
source: content/G3-curves-and-surfaces/12-constant-curvature/05-ccs-hilbert.md
source_hash: "37b47394"
translator: agent
reviewed_by: ""
---

Le superfici con $K = -1$ della @sec:ccs-revolution hanno tutte un bordo. Hilbert dimostrò nel 1901 che questo è sempre così [@hilbert1901]: il piano iperbolico, che non ha bordo, non è una superficie nello spazio. Questo è il **teorema di Hilbert**. Questa sezione definisce le superfici complete. Mostra che le curve asintotiche di una superficie con $K = -1$ formano una rete di rombi il cui angolo soddisfa l'equazione di sine-Gordon. Poi dimostra il teorema da una stima delle aree dei rombi. Enunciamo senza dimostrazione due fatti sulle superfici complete.

## Superfici complete

::: definition def:ccs-complete (Superficie completa)
Una superficie regolare connessa $S$, oppure una superficie astratta connessa, è una **superficie completa** quando ogni geodetica $\gamma \colon (a, b) \to S$ con velocità unitaria è la restrizione di una geodetica definita su tutto $\mathbb{R}$.
:::

::: lean def:ccs-complete
:::

Il piano, la sfera e il cilindro sono completi, e lo è anche il piano iperbolico, per il @thm:ccs-hyperbolic-geodesics. Il piano senza l'origine non è completo: la geodetica $t \mapsto (t, 0)$, $t < 0$, non può essere prolungata oltre $t = 0$. La pseudosfera non è completa, poiché un meridiano raggiunge il bordo dopo una lunghezza finita. La [distanza intrinseca]{.idx} $d(p, q)$ di due punti di una superficie connessa è l'estremo inferiore delle lunghezze delle curve regolari a tratti su $S$ da $p$ a $q$. Con questa distanza $S$ è uno spazio metrico.

::: theorem thm:ccs-hopf-rinow (Hopf-Rinow)
Per una superficie regolare o astratta connessa $S$ le seguenti condizioni sono equivalenti.

1. $S$ è completa.
2. $S$ con la distanza intrinseca è uno spazio metrico completo.
3. Per qualche punto $p$, $\exp_p$ è definita su tutto $T_pS$.
4. Ogni insieme chiuso e limitato di $(S, d)$ è compatto.

Quando valgono, due punti qualsiasi $p$ e $q$ di $S$ sono uniti da una geodetica di lunghezza $d(p, q)$.
:::

Non dimostriamo il teorema [@docarmo2016, Sezione 5-3]. Dà molti esempi. Una superficie regolare $S$ che è un sottoinsieme chiuso di $\mathbb{R}^3$ è completa. Infatti $\lVert p - q \rVert \le d(p, q)$, quindi una successione di Cauchy rispetto a $d$ è una successione di Cauchy in $\mathbb{R}^3$. Converge a un punto di $S$, poiché $S$ è chiusa, e vicino a questo punto $d$ e la distanza di $\mathbb{R}^3$ danno le stesse successioni convergenti. Quindi ogni superficie compatta, ogni grafico su tutto il piano e ogni insieme di livello di un valore regolare è una superficie completa.

Il secondo fatto riguarda l'applicazione esponenziale quando $K \le 0$. Sulla sfera, $\exp_p$ manda la circonferenza di raggio $\pi$ in $T_pS$ nel punto antipodale di $p$, quindi non è un diffeomorfismo locale in quel punto. Quando $K \le 0$ le geodetiche da $p$ non si riuniscono mai in questo modo.

::: theorem thm:ccs-hadamard (Applicazione esponenziale per $K \le 0$)
Sia $S$ una superficie completa con $K \le 0$ e sia $p \in S$. Allora $\exp_p \colon T_pS \to S$ è un diffeomorfismo locale in ogni punto di $T_pS$.
:::

Non dimostriamo nemmeno questo [@docarmo2016, Sezione 5-6]. La dimostrazione mostra che $\sqrt{G}$ in coordinate polari non si annulla mai per $\rho > 0$, per l'@eq:ccs-jacobi e $K \le 0$. Hadamard dimostrò di più: $\exp_p$ è un'applicazione di rivestimento, e un diffeomorfismo quando $S$ è semplicemente connessa.

## La rete asintotica

In un punto con $K < 0$ ci sono due direzioni asintotiche (@def:gmap-asymptotic), e per il @lem:ccs-special-charts esiste una carta le cui curve coordinate sono curve asintotiche. Su una superficie con $K = -1$ questa carta ha la stessa proprietà di un tessuto.

::: definition def:ccs-chebyshev-net (Rete di Chebyshev)
Le curve coordinate di una carta $\mathbf{x}$ formano una **rete di Chebyshev** quando $E_v = 0$ e $G_u = 0$.
:::

::: lean def:ccs-chebyshev-net
:::

La lunghezza della curva coordinata da $\mathbf{x}(u_1, v)$ a $\mathbf{x}(u_2, v)$ è $\int_{u_1}^{u_2} \sqrt{E}\,du$, e in una rete di Chebyshev non dipende da $v$. Quindi i lati opposti di ogni quadrilatero coordinato hanno la stessa lunghezza, come in una rete da pesca o in un tessuto di fili che non si allungano. I nuovi parametri $\bar u = \int \sqrt{E}\,du$ e $\bar v = \int \sqrt{G}\,dv$ misurano la lunghezza d'arco sulle curve coordinate. In essi
$$ E = G = 1 , \qquad F = \cos\theta , \qquad EG - F^2 = \sin^2\theta , $$ {#eq:ccs-chebyshev-metric}
dove $0 < \theta < \pi$ è l'angolo tra le curve coordinate. Il tessuto su una superficie curva conserva le lunghezze dei suoi fili e cambia gli angoli tra i fili. Chebyshev studiò queste reti nel 1878 per il taglio dei vestiti [@chebyshev1878].

::: theorem thm:ccs-chebyshev (Le curve asintotiche formano una rete di Chebyshev)
Sia $S$ con $K = -1$. Allora vicino a ogni punto di $S$ esiste una carta con i coefficienti dell'@eq:ccs-chebyshev-metric, le cui curve coordinate sono curve asintotiche, con $e = g = 0$ e $f = \sin\theta$ per una delle due normali unitarie.
:::

::: proof
Prendiamo una carta con $e = g = 0$ come nel @lem:ccs-special-charts, e poniamo $D = EG - F^2$. Allora $-1 = K = -f^2/D$, quindi $f^2 = D$. Il segno di $f$ non cambia su una carta connessa, e scegliamo la normale con $f = \sqrt{D}$.

Prima di tutto dimostriamo che $(\log\sqrt{D})_u = \Gamma^1_{11} + \Gamma^2_{12}$ e $(\log\sqrt{D})_v = \Gamma^1_{12} + \Gamma^2_{22}$. Poniamo $\mathbf{n} = \mathbf{x}_u \times \mathbf{x}_v$, così $\lVert \mathbf{n} \rVert^2 = D$. In $\mathbf{n}_u = \mathbf{x}_{uu} \times \mathbf{x}_v + \mathbf{x}_u \times \mathbf{x}_{uv}$ scriviamo $\mathbf{x}_{uu} = \Gamma^1_{11}\mathbf{x}_u + \Gamma^2_{11}\mathbf{x}_v + e\mathbf{N}$ e $\mathbf{x}_{uv} = \Gamma^1_{12}\mathbf{x}_u + \Gamma^2_{12}\mathbf{x}_v + f\mathbf{N}$. I termini con $\mathbf{N}$ sono tangenti a $S$, quindi sono ortogonali a $\mathbf{n}$, e $\mathbf{n}_u \cdot \mathbf{n} = (\Gamma^1_{11} + \Gamma^2_{12})D$. Quindi $D_u = 2(\Gamma^1_{11} + \Gamma^2_{12})D$, e nello stesso modo per la derivata in $v$.

Le equazioni di Codazzi-Mainardi (@thm:egr-codazzi) sono
$$ e_v - f_u = e\Gamma^1_{12} + f(\Gamma^2_{12} - \Gamma^1_{11}) - g\Gamma^2_{11} , \qquad f_v - g_u = e\Gamma^1_{22} + f(\Gamma^2_{22} - \Gamma^1_{12}) - g\Gamma^2_{12} . $$
Con $e = g = 0$ e $f = \sqrt{D} > 0$ diventano
$$ -\frac{f_u}{f} = \Gamma^2_{12} - \Gamma^1_{11} , \qquad \frac{f_v}{f} = \Gamma^2_{22} - \Gamma^1_{12} . $$
Per quanto visto prima, $f_u/f = \Gamma^1_{11} + \Gamma^2_{12}$ e $f_v/f = \Gamma^1_{12} + \Gamma^2_{22}$. Sommando la prima coppia e sottraendo la seconda otteniamo $\Gamma^2_{12} = 0$ e $\Gamma^1_{12} = 0$. Quindi $\mathbf{x}_{uv} = f\mathbf{N}$ è normale a $S$, e $E_v = 2\mathbf{x}_u \cdot \mathbf{x}_{uv} = 0$ e $G_u = 2\mathbf{x}_v \cdot \mathbf{x}_{uv} = 0$. I nuovi parametri $\bar u$ e $\bar v$ danno l'@eq:ccs-chebyshev-metric. Cambiano $\mathbf{x}_u$ e $\mathbf{x}_v$ di fattori positivi, quindi le curve coordinate restano asintotiche, $e = g = 0$, e $f^2 = D = \sin^2\theta$ con $f > 0$.
:::

## L'equazione di sine-Gordon

::: theorem thm:ccs-sine-gordon (L'equazione di sine-Gordon)
In una carta con i coefficienti dell'@eq:ccs-chebyshev-metric,
$$ K = -\frac{\theta_{uv}}{\sin\theta} . $$
Quindi l'angolo $\theta$ della carta del @thm:ccs-chebyshev soddisfa l'**equazione di sine-Gordon**
$$ \theta_{uv} = \sin\theta . $$ {#eq:ccs-sine-gordon}
:::

::: proof
Usiamo la formula di Brioschi (@thm:egr-brioschi). Poiché $E$ e $G$ sono costanti, tutte le loro derivate si annullano. Poniamo $c = \cos\theta$ e $s = \sin\theta$. Allora $F_u = -s\,\theta_u$, $F_v = -s\,\theta_v$ e $F_{uv} = -c\,\theta_u\theta_v - s\,\theta_{uv}$. Il secondo determinante della formula ha prima riga $(0, E_v/2, G_u/2) = (0, 0, 0)$, quindi vale $0$. Il primo è
$$ \begin{vmatrix} F_{uv} & 0 & F_u \\ F_v & 1 & c \\ 0 & c & 1 \end{vmatrix} = F_{uv}(1 - c^2) + F_u\,c\,F_v = -s^3\theta_{uv} - c\,s^2\theta_u\theta_v + c\,s^2\theta_u\theta_v = -s^3\theta_{uv} . $$
Dividiamo per $(EG - F^2)^2 = s^4$.
:::

::: lean thm:ccs-sine-gordon
:::

Nelle variabili $x = u + v$ e $t = u - v$ l'equazione diventa $\theta_{xx} - \theta_{tt} = \sin\theta$. Con $\theta$ al posto di $\sin\theta$ sarebbe l'equazione di Klein-Gordon della fisica, e il nome è un gioco di parole su questo. L'equazione descrive, per esempio, una fila di pendoli su un filo attorcigliato.

Vale anche il viceversa. Sia $\theta$ una soluzione dell'@eq:ccs-sine-gordon con $0 < \theta < \pi$ su un aperto semplicemente connesso. Prendiamo i coefficienti dell'@eq:ccs-chebyshev-metric con $e = g = 0$ e $f = \sin\theta$. L'equazione di Gauss è soddisfatta, poiché tutti e due i membri valgono $-1$, e le equazioni di Codazzi-Mainardi valgono per il calcolo nella dimostrazione del @thm:ccs-chebyshev, letto al contrario. Il teorema di Bonnet (@thm:egr-bonnet) dà allora una superficie con questi coefficienti, e la sua curvatura è $-1$. Quindi le superfici con $K = -1$ e le soluzioni dell'equazione di sine-Gordon con $0 < \theta < \pi$ si corrispondono, a meno di moti rigidi.

::: example ex:ccs-kink (Il kink e la pseudosfera)
Poniamo $w = u + v$ e $\theta = 4\arctan e^w$. Con $t = \tan(\theta/4) = e^w$, le formule di bisezione danno $\sin(\theta/2) = 2t/(1 + t^2) = \operatorname{sech} w$ e $\cos(\theta/2) = (1 - t^2)/(1 + t^2) = -\tanh w$. Quindi
$$ \sin\theta = 2\sin\frac{\theta}{2}\cos\frac{\theta}{2} = -2\operatorname{sech} w\tanh w = \frac{d}{dw}\big( 2\operatorname{sech} w \big) = \frac{d^2\theta}{dw^2} = \theta_{uv} . $$
Quindi $\theta$ soddisfa l'@eq:ccs-sine-gordon, e $0 < \theta < \pi$ nel semipiano $w < 0$. Sulla retta $w = 0$ raggiunge $\pi$. La superficie di questa soluzione è la pseudosfera, e la retta $w = 0$ va nel suo bordo (@exr:ccs-pseudosphere-net).
:::

La @fig:ccs-chebyshev mostra le curve asintotiche della pseudosfera.

::: figure fig:ccs-chebyshev {fig=g3-ccs-chebyshev width=1.0}
A sinistra: le due famiglie di curve asintotiche sulla pseudosfera, con un quadrilatero della rete ombreggiato. A destra: la stessa rete nel semipiano dell'@ex:ccs-pseudosphere-map, dove le curve sono $u = c \pm \operatorname{arcosh} v$. I lati opposti di ogni quadrilatero hanno la stessa lunghezza.
:::

## L'area di un quadrilatero

::: proposition prop:ccs-net-area (I quadrilateri della rete)
Sia $\mathbf{x}$ una carta come nel @thm:ccs-chebyshev, e sia $R = [u_1, u_2] \times [v_1, v_2]$ contenuta nel suo dominio. Allora l'area di $\mathbf{x}(R)$ è
$$ A = \theta(u_2, v_2) - \theta(u_1, v_2) - \theta(u_2, v_1) + \theta(u_1, v_1) , $$
e $A < 2\pi$.
:::

::: proof
L'elemento d'area è $\sqrt{EG - F^2} = \sin\theta = \theta_{uv}$, per l'@eq:ccs-sine-gordon. Quindi
$$ A = \int_{v_1}^{v_2} \int_{u_1}^{u_2} \theta_{uv}\,du\,dv = \int_{v_1}^{v_2} \big( \theta_v(u_2, v) - \theta_v(u_1, v) \big)\,dv , $$
che è la somma data. Ogni valore di $\theta$ appartiene a $(0, \pi)$, quindi $\theta(u_2, v_2) + \theta(u_1, v_1) < 2\pi$ e $\theta(u_1, v_2) + \theta(u_2, v_1) > 0$. Quindi $A < 2\pi$.
:::

::: lean prop:ccs-net-area
:::

Il limite non dipende dalle dimensioni di $R$. Un grande quadrato della rete ha area minore di $2\pi$, mentre un disco di raggio $r$ nel piano iperbolico ha area $2\pi(\cosh r - 1)$, per l'@eq:ccs-polar-metric. La @fig:ccs-net-area confronta le due. La dimostrazione di Hilbert trasforma questo in una contraddizione.

::: figure fig:ccs-net-area {fig=g3-ccs-net-area width=0.8}
L'area del quadrato $[-L, 0]^2$ della rete del kink, $\pi - 8\arctan e^{-L} + 4\arctan e^{-2L}$, resta inferiore a $\pi$ e inferiore al limite $2\pi$ della @prop:ccs-net-area. L'area $2\pi(\cosh r - 1)$ di un disco iperbolico di raggio $r$ supera $2\pi$ per $r = \operatorname{arcosh} 2 \approx 1.32$.
:::

## Il teorema

Per la dimostrazione serve un altro fatto, che enunciamo soltanto. Dice che le curve asintotiche di un piano completo con $K = -1$ nello spazio formano una carta globale.

::: lemma lem:ccs-global-net (La rete asintotica globale)
Sia $S'$ il piano $\mathbb{R}^2$ con una metrica completa di curvatura $-1$, e sia $\boldsymbol{\psi} \colon S' \to \mathbb{R}^3$ un'applicazione liscia che vicino a ogni punto è un'isometria sulla sua immagine. Allora esiste un diffeomorfismo $\mathbf{x} \colon \mathbb{R}^2 \to S'$ tale che $\boldsymbol{\psi} \circ \mathbf{x}$ ha i coefficienti dell'@eq:ccs-chebyshev-metric e $e = g = 0$.
:::

L'idea della dimostrazione è partire da un punto, percorrere una curva asintotica per la lunghezza $u$, e poi percorrere l'altra curva asintotica per la lunghezza $v$. La proprietà di Chebyshev e la completezza fanno di questa costruzione un diffeomorfismo locale ben definito su $\mathbb{R}^2$, e un ragionamento con i rivestimenti mostra che è iniettivo [@docarmo2016, Sezione 5-11].

::: theorem thm:ccs-hilbert (Hilbert)
Non esiste una superficie regolare completa in $\mathbb{R}^3$ con curvatura costante $K = -1$.
:::

::: proof
Supponiamo che $S$ sia una superficie di questo tipo, e sia $p \in S$.

*Passo 1.* Per il @thm:ccs-hadamard, $\exp_p \colon T_pS \to S$ è un diffeomorfismo locale. Diamo al piano $T_pS$ la prima forma fondamentale $\langle \mathbf{a}, \mathbf{b} \rangle_q = \langle d(\exp_p)_q\mathbf{a}, d(\exp_p)_q\mathbf{b} \rangle$, e chiamiamo $S'$ questa superficie astratta. Allora $\exp_p$ è un'isometria locale di $S'$ in $S$, quindi $S'$ ha $K = -1$ per il Theorema Egregium. Le rette $t \mapsto t\mathbf{w}$ per $\mathbf{0}$ vanno in geodetiche di $S$, quindi sono geodetiche di $S'$, definite per ogni $t$. Per la condizione 3 del @thm:ccs-hopf-rinow, $S'$ è completa.

*Passo 2.* L'applicazione esponenziale di $S'$ in $\mathbf{0}$ è l'identità del piano, quindi le coordinate polari su $T_pS$ sono coordinate polari geodetiche di $S'$ per ogni $\rho > 0$. Per l'@eq:ccs-polar-metric, $\sqrt{G} = \sinh\rho$, e il disco $\rho < r$ ha area
$$ \int_0^{2\pi} \int_0^r \sinh\rho\,d\rho\,d\theta = 2\pi(\cosh r - 1) . $$
Questa supera $2\pi$ per $r > \operatorname{arcosh} 2$.

*Passo 3.* L'applicazione $\boldsymbol{\psi} = \exp_p \colon S' \to S \subseteq \mathbb{R}^3$ soddisfa le ipotesi del @lem:ccs-global-net. Quindi esiste un diffeomorfismo $\mathbf{x} \colon \mathbb{R}^2 \to S'$ il cui angolo $\theta$ soddisfa l'@eq:ccs-sine-gordon con $0 < \theta < \pi$ su tutto $\mathbb{R}^2$.

*Passo 4.* Sia $r > \operatorname{arcosh} 2$. Il disco chiuso $\rho \le r$ è compatto, quindi la sua immagine inversa con $\mathbf{x}$ è compatta e contenuta in un quadrato $R = [-n, n]^2$. Allora l'area di $\mathbf{x}(R)$ supera $2\pi$, ma per la @prop:ccs-net-area è minore di $2\pi$: contraddizione.
:::

La dimostrazione usa $S$ solo con l'applicazione $\boldsymbol{\psi}$ del Passo 3. Quindi nessuna applicazione dell'intero piano iperbolico in $\mathbb{R}^3$ conserva la prima forma fondamentale, se l'applicazione è così regolare che la curvatura è definita. Ogni superficie con $K = -1$ nello spazio è incompleta, e la pseudosfera e le superfici della @fig:ccs-sine-gordon mostrano che cosa va storto. L'angolo della rete raggiunge $0$ o $\pi$ su una curva, e lì la superficie ha un bordo.

## Superfici al computer

Per il viceversa del @thm:ccs-sine-gordon, una soluzione dell'@eq:ccs-sine-gordon dà una superficie con $K = -1$. L'equazione determina $\theta$ su un rettangolo a partire dai suoi valori su due lati, $\theta(u, v_0)$ e $\theta(u_0, v)$: è un problema di Goursat. Su una griglia di passo $h$ ogni cella si completa a partire da tre dei suoi vertici.

::: algorithm alg:ccs-goursat (L'equazione di sine-Gordon su una griglia)
In ingresso: i valori $a_i = \theta(u_0 + ih, v_0)$ e $b_j = \theta(u_0, v_0 + jh)$ per $0 \le i, j \le n$, con $a_0 = b_0$.

1. Poni $\theta_{i0} = a_i$ e $\theta_{0j} = b_j$.
2. Per $i$ e $j$ da $0$ a $n - 1$, trova $\theta_{i+1, j+1}$ da $\theta_{i+1, j+1} = \theta_{i+1, j} + \theta_{i, j+1} - \theta_{ij} + h^2\sin m$, dove $m$ è la media dei quattro vertici. Risolvi con tre passi dell'iterazione di punto fisso.
3. Restituisci la griglia $\theta_{ij}$.
:::

::: lean alg:ccs-goursat
:::

La differenza dei due membri, divisa per $h^2$, è un rapporto incrementale di $\theta_{uv} - \sin\theta$ nel centro della cella, quindi l'errore dello schema è dell'ordine di $h^2$.

```go file=examples/G3/sinegordon/sinegordon.go region=goursat
// Goursat solves theta_uv = sin theta on the grid of (n+1) x (n+1) points (u0 + i h, v0 + j h), from the
// values a[i] = theta(u0 + i h, v0) and b[j] = theta(u0, v0 + j h), with a[0] = b[0]. Each cell is closed by
// t = theta(i+1, j) + theta(i, j+1) - theta(i, j) + h^2 sin m, where m is the mean of the four corners of the
// cell; three fixed-point steps solve this for the new corner t. The error is of order h^2.
func Goursat(a, b []float64, h float64) [][]float64 {
    n := len(a) - 1
    th := make([][]float64, n+1)
    for i := range th {
        th[i] = make([]float64, n+1)
        th[i][0] = a[i]
    }
    for j := 0; j <= n; j++ {
        th[0][j] = b[j]
    }
    for i := 0; i < n; i++ {
        for j := 0; j < n; j++ {
            base := th[i+1][j] + th[i][j+1] - th[i][j]
            t := base
            for k := 0; k < 3; k++ {
                m := (th[i][j] + th[i+1][j] + th[i][j+1] + t) / 4
                t = base + h*h*math.Sin(m)
            }
            th[i+1][j+1] = t
        }
    }
    return th
}
```

Otteniamo la superficie dal triedro $\mathbf{x}_u$, $\mathbf{x}_v$, $\mathbf{N}$ lungo la griglia. Con l'@eq:ccs-chebyshev-metric, $e = g = 0$ e $f = \sin\theta$, i simboli di Christoffel sono $\Gamma^1_{11} = \theta_u\cot\theta$, $\Gamma^2_{11} = -\theta_u/\sin\theta$, $\Gamma^1_{22} = -\theta_v/\sin\theta$, $\Gamma^2_{22} = \theta_v\cot\theta$, e $\Gamma^1_{12} = \Gamma^2_{12} = 0$. Le equazioni di Gauss e di Weingarten diventano
$$ \mathbf{x}_{uu} = \theta_u\Big( \cot\theta\,\mathbf{x}_u - \frac{\mathbf{x}_v}{\sin\theta} \Big) , \quad \mathbf{x}_{uv} = \sin\theta\,\mathbf{N} , \quad \mathbf{N}_u = \cot\theta\,\mathbf{x}_u - \frac{\mathbf{x}_v}{\sin\theta} , $$ {#eq:ccs-frame}
e le stesse equazioni con $u$ e $v$ e con $\mathbf{x}_u$ e $\mathbf{x}_v$ scambiati.

::: algorithm alg:ccs-surface (La superficie di una soluzione dell'equazione di sine-Gordon)
In ingresso: una griglia $\theta_{ij}$ di passo $h$ con $0 < \theta_{ij} < \pi$.

1. Nel vertice, parti da $\mathbf{x} = \mathbf{0}$, $\mathbf{x}_u = \mathbf{e}_1$, $\mathbf{x}_v = (\cos\theta_{00}, \sin\theta_{00}, 0)$ e $\mathbf{N} = \mathbf{e}_3$.
2. Integra il triedro lungo la prima riga con l'@eq:ccs-frame e il metodo del punto medio, con $\theta$ e $\theta_u$ nel punto medio di ogni passo presi dalla griglia.
3. Da ogni punto della prima riga, integra il triedro lungo la colonna in $v$ nello stesso modo.
4. Restituisci i punti $\mathbf{x}_{ij}$.
:::

::: lean alg:ccs-surface
:::

```go file=examples/G3/sinegordon/sinegordon.go region=surface
// Surface builds the points x(u0 + i h, v0 + j h) of a surface whose coordinate curves are asymptotic curves
// parametrized by arc length at the angle th[i][j], with 0 < th < pi. It starts from the frame x = 0,
// x_u = e1, x_v = (cos t, sin t, 0), N = e3 at the corner, integrates the frame along the first row in u and
// then up each column in v, by the midpoint method with the angle and its derivative at the middle of each
// step taken from the grid.
func Surface(th [][]float64, h float64) [][]Vec {
    n := len(th) - 1
    t0 := th[0][0]
    start := frame{Vec{}, Vec{1, 0, 0}, Vec{math.Cos(t0), math.Sin(t0), 0}, Vec{0, 0, 1}}
    x := make([][]Vec, n+1)
    row := make([]frame, n+1)
    row[0] = start
    for i := 0; i < n; i++ {
        tm, tu := (th[i][0]+th[i+1][0])/2, (th[i+1][0]-th[i][0])/h
        half := row[i].add(alongU(row[i], th[i][0], tu), h/2)
        row[i+1] = row[i].add(alongU(half, tm, tu), h)
    }
    for i := 0; i <= n; i++ {
        x[i] = make([]Vec, n+1)
        f := row[i]
        x[i][0] = f.X
        for j := 0; j < n; j++ {
            tm, tv := (th[i][j]+th[i][j+1])/2, (th[i][j+1]-th[i][j])/h
            half := f.add(alongV(f, th[i][j], tv), h/2)
            f = f.add(alongV(half, tm, tv), h)
            x[i][j+1] = f.X
        }
    }
    return x
}
```

I test del pacchetto eseguono i due algoritmi sul quadrato $[-2.2, -0.2]^2$ con $n = 200$, a partire dai valori del kink. L'errore massimo di $\theta$ rispetto al kink è $3.7 \cdot 10^{-5}$. Sulla superficie calcolata, le differenze centrali danno $\lvert K + 1 \rvert \le 3.9 \cdot 10^{-4}$, $\lvert E - 1 \rvert$ e $\lvert G - 1 \rvert$ al più $1.4 \cdot 10^{-4}$ e $\lvert F - \cos\theta \rvert \le 1.2 \cdot 10^{-4}$. Le corde tra punti vicini lungo ogni retta $u + v = \text{cost}$ sono uguali con un errore minore di $2 \cdot 10^{-7}$, quindi queste rette sono circonferenze rispetto a un asse, come sulla pseudosfera. La @fig:ccs-sine-gordon mostra la soluzione, la superficie e la superficie di Kuen, che viene da una soluzione con due kink.

::: figure fig:ccs-sine-gordon {fig=g3-ccs-sine-gordon width=1.0}
A sinistra: il kink $\theta = 4\arctan e^{u + v}$ lungo la retta $v = 0$. Al centro: la superficie che l'@alg:ccs-surface costruisce dal kink su $[-2.2, -0.2]^2$, un pezzo di pseudosfera, con la sua rete asintotica. A destra: la superficie di Kuen, una superficie con $K = -1$ che viene da una soluzione con due kink.
:::

::: check chk:ccs-hilbert
1. Quale condizione del @thm:ccs-hopf-rinow non vale per il piano senza l'origine?
2. Perché l'angolo $\theta$ di una carta come nel @thm:ccs-chebyshev non può essere costante?
3. Nel Passo 4 della dimostrazione del @thm:ccs-hilbert, perché l'immagine inversa del disco è contenuta in un quadrato $[-n, n]^2$?
:::
