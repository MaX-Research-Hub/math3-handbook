---
title: Di nuovo la passeggiata casuale
source: content/G12-lie-groups/07-peter-weyl-theorem/09-pewe-random-walk.md
source_hash: "c944e1d1"
translator: agent
reviewed_by: ""
---

Sia $\mu$ una misura di probabilità sugli insiemi di Borel del gruppo compatto $G$, e siano $g_1, g_2, \dots$ elementi casuali indipendenti con legge $\mu$. Ci chiediamo quanto la legge $\mu_n$ del prodotto $g_n \cdots g_1$ si discosti dalla misura di Haar. La [distanza in variazione totale]{.idx} è la massima differenza di probabilità che un test può rilevare:
$$ d_{TV}(\mu_n, \mu_G) = \sup_A |\mu_n(A) - \mu_G(A)| . $$ {#eq:pewe-tv}
Se $\mu_n$ ha una densità $p$, l'estremo superiore è raggiunto in $A = \{p > 1\}$. Poiché $\int (p - 1) \, dg = 0$, è uguale a $\frac12\int_G |p - 1| \, dg$.

Sia $\mu$ invariante per coniugio, come nel caso di un asse casuale con un angolo fissato. Su una rappresentazione irriducibile $V$ la media $\int g|_V \, d\mu(g)$ allora commuta con $G$. Quindi è lo scalare
$$ r_V = \frac{1}{d_V}\int_G \chi_V \, d\mu , \qquad |r_V| \le 1 . $$ {#eq:pewe-factor}
La media di un prodotto di matrici indipendenti è il prodotto delle medie. Quindi la media di $g_n \cdots g_1$ su $V$ è $r_V^n$.

::: theorem thm:pewe-random-walk (Distanza dalla misura di Haar) {lean="none: the proof needs the Plancherel formula for compact groups, which this library has not stated yet"}
Sia $\mu$ una misura di probabilità su un gruppo compatto $G$, invariante per coniugio, e sia $n \ge 1$.

1. Se $\displaystyle B_n = \sum_{V \ne 1} d_V^2\,|r_V|^{2n} < \infty$, dove la somma è estesa alle rappresentazioni non banali $V \in \widehat G$, allora $\mu_n$ ha densità
$$ p_n = \sum_{V \in \widehat G} d_V \, \overline{r_V}^{\,n}\chi_V \in L^2(G) , \qquad \text{e} \quad d_{TV}(\mu_n, \mu_G) \le \tfrac12\sqrt{B_n} . $$ {#eq:pewe-walk-bound}
2. Per ogni rappresentazione non banale $V \in \widehat G$ vale $d_{TV}(\mu_n, \mu_G) \ge \frac12|r_V|^n$.
:::

::: proof
1\. I caratteri sono ortonormali, quindi la serie converge in $L^2(G)$ e $\lVert p_n - 1 \rVert^2 = B_n$. Sia $\varphi(g) = \langle v, gw \rangle$ un coefficiente di $V$. Allora $\int \varphi \, d\mu_n = r_V^n\langle v, w \rangle$. In $\int \varphi\,p_n \, dg$ conta solo il termine con il carattere $\overline{\chi_V}$, per ortogonalità. È il termine di $\overline V$, con il fattore $r_{\overline V} = \overline{r_V}$. Per l'@eq:pewe-orthogonality si ha $\int \overline{\chi_V}\,\varphi \, dg = \langle v, w \rangle/d_V$. Quindi $\int \varphi\,p_n \, dg = d_V \, r_V^n\langle v, w \rangle/d_V = r_V^n\langle v, w \rangle$. I due integrali coincidono su $\mathcal{R}(G)$. Per il @thm:pewe-peter-weyl coincidono su $C(G)$. La funzione $p_n$ è reale, perché i termini di $V$ e $\overline V$ sono coniugati. Scrivi $p_n = p^+ - p^-$ con $p^\pm \ge 0$. Allora le misure $\mu_n + p^- dg$ e $p^+ dg$ danno a ogni funzione continua lo stesso integrale, quindi sono uguali (@thm:rmk-regular e @thm:rmk-riesz). Quindi $\mu_n = p_n \, dg$. Infine $\int |p_n - 1| \, dg \le \lVert p_n - 1 \rVert$.

2\. La funzione $\psi = \chi_V/d_V$ soddisfa $|\psi| \le 1$, $\int \psi \, d\mu_G = 0$ e $\int \psi \, d\mu_n = r_V^n$. Per un opportuno $c$ con $|c| = 1$, la parte reale $u$ di $c\psi$ ha medie $0$ e $|r_V|^n$. Allora $-1 \le u \le 1$. Per $-1 < s < 1$ gli insiemi $\{u > s\}$ hanno probabilità per $\mu_n$ e $\mu_G$ che differiscono al più di $d_{TV}$. Poiché $\int u \, d\nu = -1 + \int_{-1}^1 \nu(u > s) \, ds$ per ogni misura di probabilità $\nu$, ottieni $|r_V|^n \le 2\,d_{TV}$.
:::

Supponi che $B_k$ sia finita per qualche $k$. Allora i fattori con $V \ne 1$ hanno un valore assoluto massimo $r$, e $B_n \le r^{2(n - k)}B_k$ per $n > k$. Quindi la distanza è compresa tra $\frac12r^n$ e una costante moltiplicata per $r^n$, e $r$ determina la velocità.

::: example ex:pewe-quarter (Rotazioni di $90^\circ$)
Per una rotazione di angolo $\alpha$ attorno a un asse casuale uniforme, il fattore di $V_{2l}$ è $r_l = \chi_{2l}(\alpha)/(2l + 1)$ (@eq:pewe-chi). Per $\alpha = 90^\circ$ i fattori sono
$$ 1, \; \tfrac13, \; -\tfrac15, \; -\tfrac17, \; \tfrac19, \; \tfrac1{11}, \; \dots \qquad (l = 0, 1, 2, \dots) , $$ {#eq:pewe-quarter}
perché $\sin(2l + 1)45^\circ = \pm\sin 45^\circ$. Quindi $B_n = \sum_{l \ge 1} (2l + 1)^{2 - 2n}$. Per $n = 1$ la somma è infinita e non esiste densità: l'angolo è sempre $90^\circ$ e la distanza è $1$. Per $n \ge 2$ le somme sono note: $B_2 = \frac{\pi^2}8 - 1$, $B_3 = \frac{\pi^4}{96} - 1$ e $B_4 = \frac{\pi^6}{960} - 1$.

| $n$ | $B_n$ | $\frac12\sqrt{B_n}$ | $d_{TV}(\mu_n, \mu_G)$ | $\frac12 \cdot 3^{-n}$ |
| --- | --- | --- | --- | --- |
| $2$ | $0.2337$ | $0.2417$ | $0.1154$ | $0.0556$ |
| $3$ | $0.01468$ | $0.0606$ | $0.0537$ | $0.0185$ |
| $4$ | $0.001447$ | $0.0190$ | $0.0143$ | $0.0062$ |
| $5$ | $0.000155$ | $0.0062$ | $0.0054$ | $0.0021$ |

Dopo quattro rotazioni nessun test sulla posizione ha un vantaggio maggiore di $0.0191$. Alla lunga ogni nuova rotazione divide la distanza per circa $3$ (@fig:pewe-walk).
:::

::: figure fig:pewe-walk {fig=g12-pewe-walk width=0.9}
La passeggiata con rotazioni di $90^\circ$. La stima del @thm:pewe-random-walk (quadrati), la distanza vera (punti) e il limite inferiore $\frac12 \cdot 3^{-n}$ (cerchi) in funzione del numero $n$ di rotazioni, con scala logaritmica.
:::

Per la distanza vera servono le densità. Dopo due rotazioni l'@eq:pewe-two-turns dà $p_2 = \pi/(4\sin\frac\theta2)$, che non è limitata. Per tre rotazioni si usa la somma $\sum_{l \ge 0} \cos((2l + 1)x)/(2l + 1)^2 = \frac{\pi^2}8 - \frac{\pi x}4$ per $0 \le x \le \pi$. Sostituisci $(2l + 1)r_l = \sqrt2\sin(2l + 1)\frac\pi4$ e l'@eq:pewe-chi nella serie per $p_3$, e usa la formula prodotto per i seni:
$$ p_3(\theta) = \frac{\sqrt2\,\pi}8 \cdot \frac{\min(\theta, \frac\pi2)}{\sin\frac\theta2} . $$ {#eq:pewe-three-turns}
Moltiplica per $(1 - \cos\theta)/\pi$ per ottenere la densità dell'angolo, $\frac{\sqrt2}4\min(\theta, \frac\pi2)\sin\frac\theta2$ (@fig:pewe-series).

::: figure fig:pewe-series {fig=g12-pewe-series width=1.0}
La densità dell'angolo dopo 2 rotazioni (a sinistra) e dopo 3 rotazioni (a destra) di $90^\circ$. Linea spessa: la densità esatta. Linea sottile: le somme parziali dell'@eq:pewe-walk-bound con $l \le 2$ e $l \le 8$. Linea tratteggiata: la misura di Haar.
:::

::: pitfall pit:pewe-finite-steps
Se $\mu$ è concentrata su un numero finito di rotazioni, lo è anche ogni $\mu_n$, e $d_{TV}(\mu_n, \mu_G) = 1$ per ogni $n$. Le medie delle funzioni continue possono comunque convergere a quelle della misura di Haar.
:::

::: algorithm alg:pewe-walk (Stima e simulazione)
**Input:** l'angolo $\alpha \in (0, \pi]$ di una rotazione, il numero $n$ di rotazioni, un grado $L$. **Output:** una stima della distanza ($n \ge 2$), e un angolo casuale dopo $n$ rotazioni.

1. Somma $(2l + 1)^2r_l^{2n}$ per $1 \le l \le L$.
2. Poiché $|(2l + 1)r_l| \le 1/\sin\frac\alpha2$, i termini con $l > L$ aggiungono al più $\dfrac{(2L + 1)^{3 - 2n}}{2(2n - 3)\sin^{2n}\frac\alpha2}$ alla somma $B_n$. Aggiungi anche questo numero, e prendi la metà della radice quadrata.
3. Per la simulazione parti dal quaternione $1$. In ogni passo scegli un asse uniforme $\mathbf{n}$, e moltiplica a sinistra per $\cos\frac\alpha2 + \sin\frac\alpha2\,\mathbf{n}$.
:::

```go file=examples/G12/peterweyl/walk.go region=walk
func AngleAfter(r *rand.Rand, a float64, n int) float64 {
    w, x, y, z := 1.0, 0.0, 0.0, 0.0
    c, s := math.Cos(a/2), math.Sin(a/2)
    for range n {
        h, phi := 2*r.Float64()-1, 2*math.Pi*r.Float64()
        k := s * math.Sqrt(1-h*h)
        p, q, t := k*math.Cos(phi), k*math.Sin(phi), s*h
        w, x, y, z = c*w-p*x-q*y-t*z, c*x+p*w+q*z-t*y,
            c*y+q*w+t*x-p*z, c*z+t*w+p*y-q*x
    }
    return 2 * math.Atan2(math.Sqrt(x*x+y*y+z*z), math.Abs(w))
}
```

La funzione `Bound` del pacchetto esegue i passi 1 e 2. Un test fa 100 000 passeggiate di tre rotazioni e divide gli angoli in $20$ intervalli. In ogni intervallo la densità misurata differisce dall'@eq:pewe-three-turns per meno di $0.02$.

::: check chk:pewe-random-walk
1. Trova i fattori $r_l$ per i mezzi giri, $\alpha = 180^\circ$. Che cosa ha di speciale la passeggiata?
2. Quante rotazioni di $90^\circ$ servono secondo la stima per una distanza al più $10^{-3}$?
3. Sia $\mu$ la misura di Haar su un sottogruppo normale chiuso $N$. Quali valori può assumere $r_V$?
:::
