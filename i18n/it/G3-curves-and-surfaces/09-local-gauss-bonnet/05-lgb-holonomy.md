---
title: L'olonomia
source: content/G3-curves-and-surfaces/09-local-gauss-bonnet/05-lgb-holonomy.md
source_hash: "b802d072"
translator: agent
reviewed_by: ""
---

Fermati al polo nord con una freccia che punta lungo il meridiano di longitudine $0^\circ$. Scendi lungo questo meridiano fino all'equatore tenendo la freccia parallela, in modo che punti sempre a sud. Cammina verso est lungo l'equatore fino alla longitudine $90^\circ$: la freccia punta ancora a sud, perpendicolarmente al tuo percorso. Risali fino al polo: la freccia punta a sud, cioè proprio dietro di te. Al polo punta lungo il meridiano di $90^\circ$, quindi è ruotata di un angolo retto, anche se tu non l'hai mai girata. La @fig:lgb-holonomy mostra il percorso. L'angolo $\pi/2$ è l'area del triangolo racchiuso dal percorso, e questa sezione dimostra che non è un caso.

::: figure fig:lgb-holonomy {fig=g3-lgb-holonomy width=0.7}
Un vettore trasportato parallelamente attorno al triangolo geodetico con vertici al polo nord e alle longitudini $0^\circ$ e $90^\circ$ dell'equatore (frecce scure). Parte dal polo lungo il primo meridiano (freccia colorata) e torna lungo il secondo (freccia colorata), ruotato di $\pi/2$, l'area del triangolo.
:::

## L'angolo di olonomia

Il Capitolo 8 definisce il trasporto parallelo lungo una curva: per ogni vettore tangente $\mathbf{w}_0$ nel punto iniziale esiste esattamente un campo parallelo $\mathbf{w}$ lungo la curva con $\mathbf{w}(0) = \mathbf{w}_0$. In un poligono curvilineo trasportiamo il vettore lungo un lato dopo l'altro, e iniziamo ogni lato con il vettore con cui finisce quello precedente. Il risultato è un campo continuo $\mathbf{w}$ lungo tutta la curva, parallelo su ogni lato.

Un campo parallelo ha lunghezza costante, poiché $(\mathbf{w} \cdot \mathbf{w})' = 2\,\mathbf{w}' \cdot \mathbf{w} = 2\,\frac{D\mathbf{w}}{dt} \cdot \mathbf{w} = 0$, perché $\mathbf{w}' - D\mathbf{w}/dt$ è normale alla superficie. Conserva anche gli angoli: se $\mathbf{v}$ e $\mathbf{w}$ sono campi paralleli di versori lungo un lato e $\varphi$ è un angolo da $\mathbf{v}$ a $\mathbf{w}$, allora $\varphi' = 0$ per il @thm:lgb-angle-derivative. Lungo un poligono curvilineo $\varphi$ è continuo, per il @thm:gpc-lifting, e costante su ogni lato, quindi è costante.

Ora sia $\boldsymbol{\alpha} \colon [0, \ell] \to S$ un poligono curvilineo chiuso su una superficie orientata, con $\boldsymbol{\alpha}(0) = \boldsymbol{\alpha}(\ell) = \mathbf{p}$. Sia $\mathbf{v}$ il campo parallelo lungo $\boldsymbol{\alpha}$ che parte da un versore $\mathbf{v}(0)$. Sia $\Delta$ un angolo da $\mathbf{v}(0)$ a $\mathbf{v}(\ell)$ nel piano tangente $T_{\mathbf{p}}S$, in modo che $\mathbf{v}(\ell)$ sia $\mathbf{v}(0)$ ruotato di $\Delta$. Per un secondo campo parallelo di versori $\mathbf{w}$, l'angolo da $\mathbf{v}$ a $\mathbf{w}$ è lo stesso in $0$ e in $\ell$. Quindi $\mathbf{w}(\ell)$ è $\mathbf{w}(0)$ ruotato dello stesso $\Delta$. Poiché il trasporto parallelo è lineare e conserva le lunghezze, questo vale per ogni vettore tangente in $\mathbf{p}$, qualunque sia la sua lunghezza.

::: definition def:lgb-holonomy (Angolo di olonomia)
Sia $\boldsymbol{\alpha}$ un poligono curvilineo chiuso su una superficie orientata, con $\boldsymbol{\alpha}(0) = \boldsymbol{\alpha}(\ell) = \mathbf{p}$. L'**angolo di olonomia** di $\boldsymbol{\alpha}$ è il numero $\Delta$ tale che il trasporto parallelo lungo $\boldsymbol{\alpha}$ manda ogni vettore tangente in $\mathbf{p}$ nello stesso vettore ruotato di $\Delta$ in $T_{\mathbf{p}}S$. È definito a meno di un multiplo di $2\pi$.
:::

::: lean def:lgb-holonomy
:::

Nel piano un campo parallelo è costante, quindi ogni curva chiusa ha angolo di olonomia $0$. Su una superficie l'angolo di olonomia misura quanto, dentro la curva, la superficie è diversa da un piano.

## Il teorema dell'olonomia

::: theorem thm:lgb-holonomy (Olonomia e curvatura)
Sia $R$ una regione semplice di una superficie orientata, e sia $\boldsymbol{\alpha}$ il suo bordo orientato positivamente. Allora l'angolo di olonomia di $\boldsymbol{\alpha}$ è
$$ \Delta = \iint_R K\,dA \pmod{2\pi} . $$ {#eq:lgb-holonomy}
:::

::: proof
Sia $\mathbf{x} \colon U \to S$ la carta positiva e $D \subseteq U$ la regione della @def:lgb-simple-region, con il riferimento $\mathbf{e}_1$, $\mathbf{e}_2$ e le funzioni $a$ e $b$ della @sec:lgb-angles. Sia $\mathbf{w}$ un campo parallelo di versori lungo $\boldsymbol{\alpha}(s) = \mathbf{x}(u(s), v(s))$. L'applicazione $s \mapsto (\mathbf{w} \cdot \mathbf{e}_1, \ \mathbf{w} \cdot \mathbf{e}_2)$ è continua su $[0, \ell]$, quindi per il @thm:gpc-lifting ha una funzione angolo continua $\psi$. Su ogni lato $\psi$ è derivabile, e $\psi' = -(au' + bv')$ per l'@eq:lgb-parallel. Quindi
$$ \psi(\ell) - \psi(0) = -\oint_{\boldsymbol{\beta}} a\,du + b\,dv = \iint_R K\,dA , $$
dove il secondo passaggio è il teorema di Green con l'@eq:lgb-frame-curvature, come nella dimostrazione del @thm:lgb-gauss-bonnet. In $s = 0$ e $s = \ell$ la curva è nello stesso punto $\mathbf{p}$, dove il riferimento è lo stesso. Quindi $\mathbf{w}(\ell)$ è $\mathbf{w}(0)$ ruotato di $\psi(\ell) - \psi(0)$.
:::

Questa dimostrazione è più breve di quella del @thm:lgb-gauss-bonnet: non usa il teorema della rotazione delle tangenti, poiché un campo parallelo, a differenza della tangente al bordo, non ruota nei vertici. L'angolo di olonomia non dipende dagli angoli della curva.

Per il percorso all'inizio della sezione, il triangolo è un ottavo della sfera unitaria, con area $\pi/2$, quindi $\Delta = \pi/2$. Per il parallelo $v = v_0$ della sfera unitaria, percorso verso est, la regione a sinistra è la calotta a nord, con area $2\pi(1 - \sin v_0)$. Quindi $\Delta = 2\pi(1 - \sin v_0) = -2\pi\sin v_0 \pmod{2\pi}$, che è la rotazione trovata dall'@ex:lgb-latitude a partire dal riferimento. Quando $v_0$ è vicino a $\pi/2$, la calotta è piccola e lo è anche $\Delta$. Sull'equatore la rotazione è $0$, e l'emisfero ha area $2\pi$.

## Il pendolo di Foucault

Nel 1851 Léon Foucault appese una palla pesante a un lungo filo a Parigi e la lasciò oscillare [@foucault1851]. Un pendolo di questo tipo è un **pendolo di Foucault**. Con il passare delle ore il piano dell'oscillazione ruotava lentamente rispetto al pavimento, in senso orario visto dall'alto. La Terra ruota sotto il pendolo, e il trasporto parallelo lungo un parallelo spiega la velocità di rotazione.

::: proposition prop:lgb-foucault (Il trasporto lungo un parallelo)
Sia $\mathbf{w}$ un campo parallelo lungo il parallelo $v = v_0$ della sfera unitaria, percorso una volta verso est. Il suo angolo rispetto alla direzione est $\mathbf{e}_1$ diminuisce di $\sin v_0$ per ogni radiante di longitudine, e dopo un giro completo è diminuito di $2\pi\sin v_0$.
:::

::: proof
Questa è l'@eq:lgb-parallel con $a = \sin v_0$, $b = 0$ e $v' = 0$, come nell'@ex:lgb-latitude: $\psi' = -\sin v_0 \, u'$.
:::

Nel modello, il punto di sospensione si muove con la Terra lungo il parallelo del luogo e fa un giro in un giorno siderale, cioè in $23.93$ ore. La direzione in cui oscilla il pendolo è un vettore orizzontale, tangente alla sfera. Le forze sulla palla, la gravità e la tensione del filo, stanno nel piano verticale dell'oscillazione, quindi nulla ruota questo piano attorno alla verticale. La sua direzione cambia solo perché cambia la verticale, quindi la sua derivata è normale alla sfera: è un campo parallelo. Il pavimento, con le sue direzioni est e nord, ruota con la Terra. Quindi per la @prop:lgb-foucault il piano dell'oscillazione ruota in senso orario rispetto al pavimento nell'emisfero boreale, di $360^\circ\sin v_0$ in un giorno siderale. Al polo nord il piano fa un giro completo in un giorno: lì la Terra ruota sotto il pendolo. Sull'equatore il piano non ruota. Alle altre latitudini un giro completo dura $23.93/\sin v_0$ ore. La @fig:lgb-foucault mostra la rotazione in un giorno per ogni parallelo, e l'@exr:lgb-paris chiede i numeri per Parigi.

::: figure fig:lgb-foucault {fig=g3-lgb-foucault width=1.0}
Il pendolo di Foucault. (a) L'angolo di rotazione del piano dell'oscillazione in un giorno siderale, $360^\circ \sin v_0$, in funzione della latitudine $v_0$; il punto segna Parigi, a $48.85^\circ$ di latitudine nord. I valori negativi indicano una rotazione antioraria, nell'emisfero australe. (b) Le ore per un giro completo, $23.93/\lvert \sin v_0 \rvert$.
:::

## L'olonomia al computer

Possiamo verificare il teorema dell'olonomia con un programma che trasporta un vettore lungo una curva e confronta la rotazione con l'integrale di $K$. Un campo tangente $\mathbf{w}$ lungo una curva $\boldsymbol{\alpha}(t)$ è parallelo quando $\mathbf{w}'$ è normale alla superficie. Poiché $\mathbf{w} \cdot \mathbf{N} = 0$, la parte normale di $\mathbf{w}'$ è $(\mathbf{w}' \cdot \mathbf{N})\mathbf{N} = -(\mathbf{w} \cdot \mathbf{N}')\mathbf{N}$, quindi un campo parallelo risolve l'equazione lineare
$$ \mathbf{w}' = -(\mathbf{w} \cdot \mathbf{N}')\,\mathbf{N} , $$ {#eq:lgb-transport-ode}
dove $\mathbf{N}(t)$ è la normale unitaria in $\boldsymbol{\alpha}(t)$.

::: algorithm alg:lgb-holonomy (L'olonomia di una curva chiusa)
Input: una carta $\mathbf{x}$, una curva chiusa data a tratti $t \mapsto (u(t), v(t))$, $0 \le t \le 1$, e un numero $n$ di passi per ogni tratto.

1. Parti da $\mathbf{w} = \mathbf{x}_u/\lVert \mathbf{x}_u \rVert$ nel primo punto.
2. Su ogni tratto esegui $n$ passi del metodo classico di Runge-Kutta per l'@eq:lgb-transport-ode, con $\mathbf{N}'$ calcolata con differenze centrali. Dopo ogni passo togli la parte normale di $\mathbf{w}$ nel nuovo punto e riporta la lunghezza a $1$.
3. Restituisci l'angolo dal primo vettore $\mathbf{w}_0$ all'ultimo vettore $\mathbf{w}_1$, come $\operatorname{atan2}(\mathbf{N} \cdot (\mathbf{w}_0 \times \mathbf{w}_1), \ \mathbf{w}_0 \cdot \mathbf{w}_1)$.
:::

::: lean alg:lgb-holonomy
:::

```go file=examples/G3/holonomy/holonomy.go region=transport
// normal returns the unit normal x_u x x_v / |x_u x x_v| of x at the point c(t) of the piece c.
func normal(x surface.Patch, c Piece, t, h float64) Vec {
    u, v := c(t)
    n, _, _ := surface.Normal(x, u, v, h, 0)
    return n
}

// rate returns w' = -<w, N'> N at the parameter t of the piece c, the equation of a parallel field along a curve
// on a surface: the derivative of a parallel field is normal to the surface. N' comes from central differences
// with the step h.
func rate(x surface.Patch, c Piece, t float64, w Vec, h float64) Vec {
    n := normal(x, c, t, h)
    dn := normal(x, c, t+h, h).Sub(normal(x, c, t-h, h)).Scale(1 / (2 * h))
    return n.Scale(-w.Dot(dn))
}

// Transport moves the tangent vector w along the pieces of a closed curve on x, with n steps of the classical
// Runge-Kutta method on each piece. After each step it takes away the normal part of w and restores the length,
// which the exact solution keeps. It returns the vector at the end of the last piece.
func Transport(x surface.Patch, pieces []Piece, w Vec, n int, h float64) Vec {
    length := w.Norm()
    dt := 1 / float64(n)
    for _, c := range pieces {
        for i := 0; i < n; i++ {
            t := float64(i) * dt
            k1 := rate(x, c, t, w, h)
            k2 := rate(x, c, t+dt/2, w.Add(k1.Scale(dt/2)), h)
            k3 := rate(x, c, t+dt/2, w.Add(k2.Scale(dt/2)), h)
            k4 := rate(x, c, t+dt, w.Add(k3.Scale(dt)), h)
            w = w.Add(k1.Add(k2.Scale(2)).Add(k3.Scale(2)).Add(k4).Scale(dt / 6))
            nn := normal(x, c, t+dt, h)
            w = w.Sub(nn.Scale(w.Dot(nn)))
            w = w.Scale(length / w.Norm())
        }
    }
    return w
}

// Holonomy returns the angle in (-pi, pi] by which parallel transport along the closed curve turns the unit
// vector x_u/|x_u| at its start, measured in the tangent plane with the orientation of x_u x x_v.
func Holonomy(x surface.Patch, pieces []Piece, n int, h float64) float64 {
    u, v := pieces[0](0)
    xu, _ := surface.Partials(x, u, v, h)
    w0 := xu.Scale(1 / xu.Norm())
    w1 := Transport(x, pieces, w0, n, h)
    nn := normal(x, pieces[0], 0, h)
    return math.Atan2(nn.Dot(w0.Cross(w1)), w0.Dot(w1))
}
```

I test eseguono l'algoritmo sui paralleli della sfera unitaria e su rettangoli $[u_0, u_1] \times [v_0, v_1]$ nella carta $\mathbf{x}(u, v) = ((2 + \cos v)\cos u, \ (2 + \cos v)\sin u, \ \sin v)$ di un toro. Lì $K\,dA = \cos v\,du\,dv$, quindi l'integrale di $K$ sull'immagine del rettangolo è $(u_1 - u_0)(\sin v_1 - \sin v_0)$. Con $300$ passi per lato:

| rettangolo | angolo di olonomia | $\iint K\,dA$ |
|:--|--:|--:|
| $[0, 1] \times [-0.5, 0.7]$ | $1.123643$ | $1.123643$ |
| $[0.3, 2.5] \times [1, 2.8]$ | $-1.114262$ | $-1.114262$ |
| $[1, 1.8] \times [2, 4]$ | $-1.332880$ | $-1.332880$ |
| $[0, 0.6] \times [-2, 2]$ | $1.091157$ | $1.091157$ |

Le due colonne coincidono fino a nove cifre. Il terzo rettangolo sta nella metà interna del toro, dove $K < 0$, e il vettore ruota in senso orario. Il secondo rettangolo entra un po' nella metà esterna, e il quarto copre parti di tutte e due le metà.

::: check chk:lgb-holonomy
1. Trova l'angolo di olonomia del bordo del cappuccio $z \ge \frac12$ della sfera unitaria.
2. Su un cilindro, un vettore viene trasportato attorno a una circonferenza $v = \text{cost}$. Di quanto ruota? Perché il @thm:lgb-holonomy non si applica?
3. Dove sulla Terra un pendolo di Foucault impiega due giorni per un giro completo?
:::
