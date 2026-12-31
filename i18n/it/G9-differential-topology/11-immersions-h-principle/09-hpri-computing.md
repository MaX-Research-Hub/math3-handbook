---
title: Calcolo
source: content/G9-differential-topology/11-immersions-h-principle/09-hpri-computing.md
source_hash: "d772799a"
translator: agent
reviewed_by: ""
---

Le dimostrazioni di questo capitolo sono costruzioni. Questa sezione calcola una curva corrugata, scrive un'eversione della sfera come formula e lascia che un programma dimostri che la formula non ha pieghe.

## Una curva di data lunghezza

::: algorithm alg:hpri-corrugate (Corrugazione)
**Input:** un'applicazione $f$, una direzione $j$, lacci $\gamma_q$ con $\overline{\gamma_q} = \partial_jf(q)$, un numero naturale $N$, un punto $q = (p, x)$.

**Output:** il valore $f_N(q)$ dell'@eq:hpri-corrugation con $\chi = 1$.

1. Sia $u$ la parte frazionaria di $N x_j$. Questo è lecito perché $\Gamma(q, u)$ ha periodo $1$ in $u$.
2. Calcola $I_1 = \int_0^u \gamma_q(s) \, ds$ e $I_2 = \int_0^1 \gamma_q(s) \, ds$ con una regola per gli integrali.
3. Restituisci $f(q) + \frac{1}{N} (I_1 - u I_2)$.
:::

Nel passo 3 si usa la media $I_2$ e non $\partial_jf(q)$, così non serve nessuna derivata di $f$ e il risultato è continuo in $x_j$ anche se $I_2$ ha un errore.

```go file=examples/G9/immersions/corrugate.go region=corrugate
func Corrugate(f func(float64) complex128, gamma Loops, N int) func(float64) complex128 {
    n := float64(N)
    return func(x float64) complex128 {
        g := func(s float64) complex128 { return gamma(x, s) }
        u := n*x - math.Floor(n*x)
        wave := integral(g, u) - complex(u, 0)*integral(g, 1)
        return f(x) + wave/complex(n, 0)
    }
}
```

La tabella nell'@ex:hpri-long-curve proviene da questo programma. Il numero $\alpha$ si trova per bisezione, poiché $J$ decresce su $[0, \pi]$. Un altro programma segue l'omotopia regolare dell'@eq:hpri-wg in $100$ passi. Parte dalla circonferenza con due giri e arriva alla curva $e^{2\pi i s} + 2 e^{4\pi i s}$, e aggiunge i piccoli angoli fra derivate vicine. A ogni passo il numero di rotazione è $2$.

## Un'eversione con le formule

Le formule che seguono sono di Bednorz e Bednorz [@bednorz2019]. Il cilindro con i suoi parametri, la coordinata $h$, le applicazioni che chiudono le estremità e la prima componente dello svolgimento sono loro. È loro anche il calcolo del vettore normale nel @lem:hpri-cylinder. A parte una traslazione verticale, abbiamo cambiato tre cose. Il fattore $1 + 2az$ sta al posto di una funzione esponenziale, i parametri $a$ e $p$ si muovono insieme e l'altezza nello svolgimento è più semplice.

*Un cilindro.* La sfera privata dei suoi poli è un cilindro. Scrivi un punto di $S^2$ come $(\zeta, s)$ con $\zeta \in \mathbb{C}$, $s \in \mathbb{R}$ e $|\zeta|^2 + s^2 = 1$. Per $\zeta \neq 0$ sia $\varphi$ l'angolo di $\zeta$ e $h = 2s/|\zeta|^2$. Poiché $h = 2s/(1 - s^2)$ cresce da $-\infty$ a $\infty$, le coppie $(h, \varphi)$ sono coordinate sulla sfera privata dei suoi poli. Per $t$ reale e per $p \in [0, 1]$ poni $u = e^{i\varphi}$, $\kappa = 1 - p$ e
$$ G_{t,p}(h, \varphi) = (w, z), \qquad w = tu + i(hu + p \overline{u}), \qquad z = h \sin 2\varphi - \frac{t}{2} \cos 2\varphi - \kappa h . $$ {#eq:hpri-cylinder}
Useremo solo le coppie con $p = 1$, $|t| \leq 3/2$ e le coppie con $t = 3/2$, $0 \leq p \leq 1$. Per $\varphi$ fissato l'immagine è una retta. Quindi ogni superficie è fatta di rette, una per ogni $\varphi$.

::: lemma lem:hpri-cylinder (Il cilindro non ha pieghe) {lean="none: a computation for one family of maps; it was not formalized"}
Per queste coppie $(t, p)$ l'applicazione $G_{t,p}$ è un'immersione. Per $t = 3/2$ si ha $|w| \geq 1/2$.
:::

::: proof
Le derivate di $w$ sono $w_h = iu$ e $w_\varphi = itu - hu + p\overline{u}$. La componente verticale del vettore normale $G_h \times G_\varphi$ è la parte immaginaria di $\overline{w_h} w_\varphi$, cioè $h - p \cos 2\varphi$. Dove non è $0$, l'applicazione è un'immersione. Sia $h = p \cos 2\varphi$. Allora $w_\varphi = iu(t - p \sin 2\varphi)$. Scrivi la componente orizzontale del vettore normale come numero complesso:
$$ i(z_h w_\varphi - z_\varphi w_h) = -u \bigl( (\sin 2\varphi - \kappa)(t - p \sin 2\varphi) - 2p \cos^2 2\varphi - t \sin 2\varphi \bigr) = u \bigl( p(2 - \sin^2 2\varphi - \kappa \sin 2\varphi) + \kappa t \bigr) . $$
Per $p = 1$ si ha $\kappa = 0$ e il fattore di $u$ è almeno $1$. Per $t = 3/2$ è almeno $p(1 - \kappa) + \kappa t = p^2 + \frac{3}{2}(1 - p) > 0$. Quindi il vettore normale non è mai $\mathbf{0}$.

Da $w \overline{u} = t + ih + ip\overline{u}^2$ segue $|w|^2 = (t + p \sin 2\varphi)^2 + (h + p \cos 2\varphi)^2$. Per $t = 3/2$ il primo quadrato è almeno $1/4$.
:::

*Chiudere le estremità.* Per $h \to \pm\infty$ il cilindro va all'infinito. Due applicazioni lo riportano indietro. Con $a = p/4$ poni
$$ C(w, z) = \Bigl( \frac{w}{(p + |w|^2)^{1/4}}, \ \frac{z}{p + |w|^2} \Bigr), \qquad E(w, z) = \Bigl( \frac{(1 + 2az) w}{a^2 + |w|^2}, \ \frac{z(a^2 - |w|^2) + a}{a^2 + |w|^2} \Bigr) . $$ {#eq:hpri-closing}
L'applicazione $C$ appiattisce la superficie in lontananza, ed $E$ è simile a un'inversione: porta l'infinito nel punto $(0, 0)$. Poni $F_{t,p} = E \circ C \circ G_{t,p}$. Nelle coordinate $(\zeta, s)$ tutti i denominatori si cancellano nei poli. Con
$$ \begin{aligned} A &= t|\zeta|^2 + 2is + ip \overline{\zeta}^2, & Z &= 2s \operatorname{Im} \zeta^2 - \tfrac{t}{2} |\zeta|^2 \operatorname{Re} \zeta^2 - 2 \kappa s |\zeta|^2 , \\ S &= p|\zeta|^4 + |A|^2, & D &= \tfrac{p^2}{16} |\zeta|^2 \sqrt{S} + |A|^2 \end{aligned} $$
si ottiene
$$ F_{t,p}(\zeta, s) = \frac{1}{D} \Bigl( \Bigl( 1 + \frac{pZ}{2S} \Bigr) S^{1/4} A \zeta, \ \frac{Z}{S} \Bigl( \frac{p^2}{16} |\zeta|^2 \sqrt{S} - |A|^2 \Bigr) + \frac{p}{4} |\zeta|^2 \sqrt{S} \Bigr) . $$ {#eq:hpri-explicit}
Per verificare, osserva che $A\zeta = |\zeta|^3 w$, $Z = |\zeta|^4 z$ e $S = |\zeta|^4 (p + |w|^2)$ per $(w, z) = G_{t,p}(h, \varphi)$.

*Svolgimento.* Per $p = 0$ e $t = 3/2$ la superficie non è ancora una sfera tonda. Per $\lambda \in [0, 1]$ e $\mu = 1 - \lambda$ poni, con $t = 3/2$ e con $Z$ per $p = 0$,
$$ A_\lambda = t(\mu |\zeta|^2 + \lambda) + 2i\mu s, \qquad F^\lambda(\zeta, s) = \Bigl( \frac{A_\lambda \zeta}{|A_\lambda|^{3/2}}, \ -\frac{\mu Z}{|A_0|^2} + \frac{\lambda s}{\sqrt{t}} \Bigr) . $$ {#eq:hpri-unwind}
Allora $F^0 = F_{3/2, 0}$ e $F^1(\zeta, s) = (\zeta, s)/\sqrt{t}$ è la sfera tonda di raggio $\sqrt{2/3}$.

::: proposition prop:hpri-explicit (Un'eversione esplicita) {lean="none: a computation for one family of maps; it was not formalized"}
Tutte le applicazioni $F_{t,p}$ per le coppie $(t, p)$ di sopra e tutte le applicazioni $F^\lambda$ sono immersioni lisce $S^2 \to \mathbb{R}^3$, e dipendono in modo liscio dai parametri. Sia $R(w, z) = (iw, z)$. Allora $F_{-t,1}(\zeta, s) = R \bigl( F_{t,1}(i\zeta, -s) \bigr)$. Il cammino
$$ \iota/\sqrt{t} = F^1 \to F^0 = F_{3/2,0} \to F_{3/2,1} \to F_{-3/2,1} \to -\iota/\sqrt{t} $$
è un'eversione della sfera a meno di scala. La sua ultima parte è la prima a rovescio, con $(\zeta, s)$ sostituito da $(i\zeta, -s)$ e con $R$ applicata ai valori.
:::

::: proof
*Piano.* Lontano dai poli mostriamo che $C$ ed $E$ sono immersioni iniettive nei punti in cui le usiamo. Ai poli calcoliamo il differenziale. Lo svolgimento è un calcolo diretto.

*L'applicazione $C$.* Moltiplica $z$ per una funzione positiva di $|w|$ e trasforma $|w| = \varrho$ in $\varrho (p + \varrho^2)^{-1/4}$. La derivata di questa funzione è $(p + \varrho^2)^{-5/4} (p + \varrho^2/2)$, che è positiva per $p > 0$, e per $p = 0$ se $\varrho > 0$. Quindi $C$ è un diffeomorfismo da $\mathbb{R}^3$ alla sua immagine per $p > 0$. Per $p = 0$ lo è sull'insieme $w \neq 0$, e per il @lem:hpri-cylinder i valori di $G_{3/2,0}$ stanno lì.

*L'applicazione $E$.* Per $a = 0$ è $(w, z) \mapsto (w/|w|^2, -z)$, un diffeomorfismo dell'insieme $w \neq 0$. Per $a > 0$ sia $\sigma(v) = (2v, 1 - |v|^2)/(1 + |v|^2)$ l'inversa di una proiezione stereografica su $S^2$. Allora
$$ E(w, z) = \Bigl( 0, \frac{1}{2a} \Bigr) + \frac{1 + 2az}{2a} \, \sigma \Bigl( \frac{w}{a} \Bigr) . $$
Queste sono coordinate polari attorno al punto $(0, 1/2a)$, con distanza $(1 + 2az)/2a$ e direzione $\sigma(w/a)$. Quindi $E$ è un'immersione iniettiva sull'insieme $1 + 2az > 0$.

*I valori di $C \circ G$ stanno in questo insieme.* Per $(w, z) = G_{t,p}(h, \varphi)$ dobbiamo mostrare $\frac{p}{2} |z| < p + |w|^2$. Sia $y = |h + p \cos 2\varphi|$. Allora $|h| \leq y + p$ e $|z| \leq (y + p)(1 + \kappa) + \frac{3}{4}$, dove $1 + \kappa = 2 - p$. Poiché $p(2 - p) \leq 1$, se ne ricava
$$ \frac{p}{2} |z| \leq \frac{y}{2} + \frac{p}{2} + \frac{3p}{8} \leq y^2 + \frac{1}{16} + \frac{7p}{8} . $$
Per $p = 1$ il secondo membro è minore di $1 + y^2 \leq p + |w|^2$. Per $t = 3/2$ è minore di $p + y^2 + \frac{1}{4} \leq p + |w|^2$. Quindi $F_{t,p}$ è un'immersione lontano dai poli.

*I poli.* In $\zeta = 0$ si ha $s = \pm 1$, $A = 2is$, $Z = 0$ e $S = D = 4$. Lontano dai poli $S = |\zeta|^4 (p + |w|^2)$ è positivo, poiché $p > 0$ oppure $|w| \geq \frac{1}{2}$, e allora anche $D > 0$. Quindi $S$ e $D$ sono positivi su tutta la sfera e l'@eq:hpri-explicit è liscia. Vicino a un polo $\zeta$ è una coordinata. Il differenziale della prima componente in $\zeta = 0$ è la moltiplicazione per $S^{1/4} A / D = is/\sqrt{2} \neq 0$. Quindi $F_{t,p}$ è un'immersione anche nei poli.

*Lo svolgimento.* Il numero $A_\lambda$ non è mai $0$: in $s = 0$ vale $t$, e per $s \neq 0$ si ha $\mu s \neq 0$, oppure $\mu = 0$ e $A_\lambda = t$. Ai poli il differenziale della prima componente è la moltiplicazione per $A_\lambda/|A_\lambda|^{3/2} \neq 0$. Negli altri punti scrivi la prima componente come $w = \varrho e^{i(\varphi + \theta)}$, dove $\varrho$ e l'angolo $\theta$ di $A_\lambda$ dipendono solo da $s$. Allora $w_\varphi = iw$ e $w_s = (\varrho'/\varrho + i\theta')w$. La componente verticale del vettore normale è $\operatorname{Im}(\overline{w_s} w_\varphi) = \varrho \varrho'$. Con $x = |\zeta|^2 = 1 - s^2$ si ha
$$ \varrho^4 = \frac{x^2}{t^2 (\mu x + \lambda)^2 + 4\mu^2 (1 - x)} , $$
e la sua derivata rispetto a $x$ ha il segno di $t^2 \lambda (\mu x + \lambda) + 4\mu^2 - 2\mu^2 x$. Questa è positiva per $0 < x \leq 1$. Quindi $\varrho' \neq 0$, tranne sull'equatore $s = 0$, dove $x' = 0$.

Sull'equatore $w_s = i\theta' w$, e la parte orizzontale del vettore normale è $i(H_s w_\varphi - H_\varphi w_s) = -(H_s - \theta' H_\varphi) w$, dove $H$ è l'altezza. Lì $\theta' = 2\mu/t$. Nelle coordinate del cilindro $Z/|A_0|^2 = (h \sin 2\varphi - \frac{t}{2} \cos 2\varphi - h)/(t^2 + h^2)$, e $dh/ds = 2$ in $s = 0$. Quindi
$$ H_\varphi = -\frac{\mu}{t} \sin 2\varphi, \qquad H_s = \frac{2\mu}{t^2} (1 - \sin 2\varphi) + \frac{\lambda}{\sqrt{t}}, \qquad H_s - \theta' H_\varphi = \frac{2\mu}{t^2} (1 - \lambda \sin 2\varphi) + \frac{\lambda}{\sqrt{t}} > 0 . $$

*La simmetria.* Sostituisci $(t, \zeta, s)$ con $(-t, \zeta, s)$ in un punto e con $(t, i\zeta, -s)$ nell'altro, con $p = 1$. Poiché $(i\zeta)^2 = -\zeta^2$, ottieni $A(t; i\zeta, -s) = -A(-t; \zeta, s)$ e $Z(t; i\zeta, -s) = Z(-t; \zeta, s)$, e $S$ e $D$ sono uguali. Quindi le altezze sono uguali, e la prima componente di $F_{t,1}(i\zeta, -s)$ è $-i$ volta quella di $F_{-t,1}(\zeta, s)$. Questo è l'enunciato.

*Il cammino.* Ogni parte è un'omotopia regolare, e con il passo del @lem:pou-step in ogni parametro si uniscono in modo liscio. L'ultima parte comincia in $R(F_{3/2,1}(i\zeta, -s)) = F_{-3/2,1}(\zeta, s)$ e finisce in $R(F^1(i\zeta, -s)) = (i \cdot i\zeta, -s)/\sqrt{t} = -(\zeta, s)/\sqrt{t}$.
:::

La @fig:hpri-eversion mostra sei fasi. In mezzo, per $t = 0$, la simmetria dice $F_{0,1}(\zeta, s) = R(F_{0,1}(i\zeta, -s))$. Un quarto di giro dello spazio manda la superficie su se stessa e scambia il lato rosso con quello blu. Quindi i due lati hanno gli stessi diritti in mezzo all'eversione.

::: figure fig:hpri-eversion {fig=g9-hpri-eversion width=1.0}
Sei fasi dell'eversione della @prop:hpri-explicit, aperte. Il lato esterno della prima sfera è rosso, quello interno è blu. (a) La sfera tonda $F^1$. (b) La sfera attorta $F^0$. (c) $F_{3/2,1}$. (d) $F_{3/4,1}$. (e) La fase centrale $F_{0,1}$. (f) $F_{-3/2,1}$: ora la maggior parte del lato esterno è blu.
:::

Questo è il programma per $F_{t,p}$. Il tipo `T` può essere un tipo di numeri. Nella dimostrazione è un tipo di funzioni a valori intervalli. Il file contiene una seconda funzione per $F^\lambda$.

```go file=examples/G9/immersions/eversion.go region=bend
func Bend[T Real[T]](a, b, s, t, p T) [3]T {
    r := a.Sq().Add(b.Sq())
    c, d := a.Sq().Sub(b.Sq()), a.Mul(b).Scale(2) // zeta^2 = c + id
    x := t.Mul(r).Add(p.Mul(d))                   // A = x + iy
    y := s.Scale(2).Add(p.Mul(c))
    z := s.Mul(d).Scale(2).Sub(t.Mul(r).Mul(c).Scale(0.5)).
        Sub(t.Const(1).Sub(p).Mul(s).Mul(r).Scale(2))
    n := x.Sq().Add(y.Sq())
    S := p.Mul(r.Sq()).Add(n)
    root := S.Sqrt()
    e := p.Mul(r).Mul(root).Scale(0.25)
    g := e.Mul(p).Scale(0.25)
    h, i := z.Mul(S.Inv()), g.Add(n).Inv()
    k := i.Mul(root.Sqrt()).Mul(t.Const(1).Add(p.Mul(h).Scale(0.5)))
    return [3]T{
        k.Mul(x.Mul(a).Sub(y.Mul(b))),
        k.Mul(x.Mul(b).Add(y.Mul(a))),
        i.Mul(h.Mul(g.Sub(n)).Add(e)),
    }
}
```

## Un test per le pieghe

Un programma può confermare la @prop:hpri-explicit senza il nostro calcolo? Può guardare il valore singolare minimo di $d(F_{t,p})_x$, cioè la lunghezza minima dell'immagine di un versore tangente. La @fig:hpri-test mostra il minimo sulla sfera per ogni fase. Ma una griglia ha dei vuoti, e una piega può nascondersi in essi. Serve una limitazione per la rapidità con cui cambia il vettore normale.

::: figure fig:hpri-test {fig=g9-hpri-test width=1.0}
Il valore singolare minimo del differenziale su tutta la sfera, lungo la prima metà dell'eversione. La seconda metà ha gli stessi valori, per la simmetria. La curva tratteggiata è per la famiglia che spinge le due metà della sfera l'una attraverso l'altra. Raggiunge $0$ dove c'è la piega.
:::

La sfera è l'immagine delle sei facce di un cubo: una faccia con le coordinate $(v_1, v_2) \in [-1, 1]^2$ va in $(\pm 1, v_1, v_2)/\sqrt{1 + v_1^2 + v_2^2}$ o in una permutazione di questa. Su una faccia poni $n = \partial_1 f \times \partial_2 f$, funzione di $(v_1, v_2, t)$, dove $t$ è il parametro della famiglia. L'applicazione è un'immersione dove $n \neq \mathbf{0}$.

::: lemma lem:hpri-clear (Una scatola senza pieghe) {lean="none: Mathlib has the mean value inequality that the proof uses"}
Sia $B \subset \mathbb{R}^3$ una scatola con centro $c$ e semilati $\delta_1, \delta_2, \delta_3$. Sia $n \colon B \to \mathbb{R}^3$ di classe $C^1$ e sia $d \in \mathbb{R}^3$ un vettore. Supponi che
$$ d \cdot n(c) > \sum_{j=1}^3 \delta_j L_j, \qquad L_j \geq \max_B \, \lvert d \cdot \partial_j n \rvert . $$ {#eq:hpri-clear}
Allora $n$ non ha zeri in $B$.
:::

::: proof
Per $b \in B$ poni $g(\tau) = d \cdot n(c + \tau(b - c))$ per $0 \leq \tau \leq 1$. Allora $|g'(\tau)| \leq \sum_j |b_j - c_j| L_j \leq \sum_j \delta_j L_j$. Quindi $d \cdot n(b) = g(1) \geq g(0) - \sum_j \delta_j L_j > 0$.
:::

I numeri $L_j$ sono costanti di Lipschitz per una scatola. Richiedono le derivate seconde di $f$ su tutta la scatola, e noi non le calcoliamo a mano. Come nell'@alg:trnv-certificate ogni numero è sostituito da un intervallo che lo contiene, e ogni operazione arrotonda l'estremo inferiore verso il basso e quello superiore verso l'alto. Il programma porta con sé il valore di una funzione insieme alle sue derivate e usa la regola del prodotto e la regola della catena. Così gli errori dei numeri in virgola mobile stanno dentro gli intervalli. Se il test dice «clear», l'@eq:hpri-clear vale per i numeri esatti. Questo suppone che il programma e la macchina seguano le loro regole.

::: algorithm alg:hpri-crease-test (Test per le pieghe)
**Input:** una famiglia $f$ di applicazioni $S^2 \to \mathbb{R}^3$, un intervallo di tempo, una profondità.

**Output:** «no crease», oppure una piccola scatola che resta aperta.

1. Dividi le facce del cubo, per l'intervallo di tempo, in scatole.
2. Per una scatola con centro $c$ sia $d$ un valore approssimato di $n(c)$. Calcola gli intervalli per $d \cdot n(c)$ e per $d \cdot \partial_j n$ sulla scatola, e verifica l'@eq:hpri-clear con i loro estremi.
3. Se la disuguaglianza vale, la scatola è libera. Altrimenti dividila a metà lungo il lato con il prodotto $\delta_j L_j$ più grande, e passa al passo 2 per ogni metà. Se una limitazione $L_j$ è infinita, dividi il lato più lungo.
4. Se una scatola è stata divisa tante volte quante la profondità consente e non è libera, restituiscila. Se tutte le scatole sono libere, restituisci «no crease».
:::

```go file=examples/G9/immersions/crease.go region=clear
func (b Box) Clear(f Family) (bool, [3]float64) {
    mid, box := b.normal(f, false), b.normal(f, true)
    var d [3]float64
    for i := range d {
        d[i] = mid[0][i].Lo
    }
    low := dot(d, mid[0]).Lo
    var part [3]float64
    for j := range part {
        s := dot(d, box[j+1])
        part[j] = up(max(-s.Lo, s.Hi) * b.Rad[j])
        low = down(low - part[j])
    }
    return low > 0, part
}
```

Per la rotazione $(\zeta, s) \mapsto (-\zeta, s)$, che manda $w$ in $-w$, quattro delle sei facce bastano. Il programma dimostra che la prima metà dell'eversione è priva di pieghe. Nessuna scatola resta aperta:

| Parte | Famiglia | Parametro | Scatole |
| --- | --- | --- | ---: |
| svolgimento | $F^\lambda$ | $0 \leq \lambda \leq 1$ | $144142$ |
| da $F^0$ a $F_{3/2,1}$ | $F_{3/2,p}$ | $0 \leq p \leq 1$ | $1462997$ |
| la fase centrale | $F_{t,1}$ | $0 \leq t \leq 3/2$ | $5325423$ |

La seconda metà è la stessa per la simmetria della @prop:hpri-explicit. Questa esecuzione ha richiesto meno di due ore su un server occupato. Senza il flag `-full` il test esamina un cinquantesimo di ogni intervallo di parametro.

La risposta «una scatola resta aperta» non dimostra niente: la profondità può essere troppo piccola. Per la famiglia $(x, y, (1 - 2t)z)$ dell'@ex:hpri-flat il test deve finire così a ogni profondità. Con profondità $24$ restituisce scatole che contengono un punto dell'equatore in un istante con $|t - \frac{1}{2}| < 0.0002$. È lì che si trova la piega.

::: pitfall pit:hpri-grid (Un numero piccolo non è zero, e uno positivo non è una dimostrazione)
Il valore singolare minimo su una griglia era positivo per ogni fase. Questo non esclude una piega fra i punti della griglia. Dall'altra parte il minimo $0.11$ nella @fig:hpri-test è piccolo, e non è un segno di piega. Solo una limitazione della variazione, come nel @lem:hpri-clear, trasforma un numero finito di valori in una dimostrazione.
:::

::: check chk:hpri-computing
1. Nell'@alg:hpri-corrugate, che cosa succede se il passo 3 usa $\partial_jf(q)$ e il valore numerico di $I_2$ differisce da esso di $10^{-3}$?
2. Calcola $F_{0,1}$ nei punti $(\zeta, 0)$ dell'equatore con $\zeta = 1$ e con $\zeta = i$.
3. Il test usa il vettore $d$ vicino a $n(c)$. Il @lem:hpri-clear è falso per un altro $d$? Perché questa scelta è buona?
:::
