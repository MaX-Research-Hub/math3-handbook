---
title: "Quando Frobenius non vale: parcheggiare un'auto"
source: content/G4-manifolds/11-frobenius/06-frb-holonomy.md
source_hash: "8d695e85"
translator: agent
reviewed_by: ""
---

Un'auto su un piazzale piano ha una posizione $(x, y)$, il centro del suo asse posteriore, e una direzione $\varphi$. Le sue configurazioni formano la varietà di dimensione $3$ $\mathbb{R}^2 \times S^1$. Usiamo un modello semplice che può guidare e girare sul posto, come una sedia a rotelle o un robot su due ruote. Avanzare è il campo $V$, e sterzare è il campo $S$:
$$ V = \cos\varphi \, \frac{\partial}{\partial x} + \sin\varphi \, \frac{\partial}{\partial y} , \qquad S = \frac{\partial}{\partial \varphi} . $$ {#eq:frb-car}
Le ruote non scivolano lateralmente, quindi la velocità dell'auto sta nel piano generato da $V$ e $S$. Questo campo di piani è il nucleo di $\theta = \sin\varphi \, dx - \cos\varphi \, dy$. Un'auto reale si muove lungo combinazioni di $V$ e $S$ con una sterzata limitata, nello stesso campo di piani.

## Il moto laterale

Per l'@eq:vff-bracket-coordinates, con $S$ costante,
$$ [V, S] = -\frac{\partial V}{\partial \varphi} = \sin\varphi \, \frac{\partial}{\partial x} - \cos\varphi \, \frac{\partial}{\partial y} . $$ {#eq:frb-sideways}
Questo è il versore perpendicolare alla direzione dell'auto, rivolto verso destra. È il moto che le ruote vietano, poiché $\theta([V, S]) = 1$. Quindi il campo di piani non è involutivo. Infatti $d\theta = \cos\varphi \, d\varphi \wedge dx + \sin\varphi \, d\varphi \wedge dy$ e $\theta \wedge d\theta = -dx \wedge dy \wedge d\varphi$, quindi $\theta$ è una forma di contatto.

::: proposition prop:frb-parking (Parcheggio in parallelo) {lean="none: this library has not stated it yet"}
Da $p = (x, y, \varphi)$, le quattro mosse avanza di $t$, sterza di $t$, avanza di $-t$, sterza di $-t$ terminano in $p + t^2 \, [V, S](p) + O(t^3)$. Da $p = 0$ terminano esattamente in $\big( t(1 - \cos t), \, -t\sin t, \, 0 \big)$.
:::

::: proof
I flussi sono esatti: avanzare per il tempo $t$ porta $(x, y, \varphi)$ in $(x + t\cos\varphi, \, y + t\sin\varphi, \, \varphi)$, e sterzare aggiunge $t$ a $\varphi$. Da $0$ le quattro mosse danno
$$ (t, 0, 0) , \quad (t, 0, t) , \quad (t - t\cos t, \, -t\sin t, \, t) , \quad (t - t\cos t, \, -t\sin t, \, 0) . $$
Poiché $t(1 - \cos t) = t^3/2 + O(t^5)$ e $t \sin t = t^2 + O(t^4)$, lo scarto è $(0, -t^2, 0) + O(t^3) = t^2 [V, S](0) + O(t^3)$. In un punto generico la prima affermazione è la @prop:vff-bracket-gap.
:::

Quindi un breve ciclo di mosse sposta l'auto di lato, di una quantità del secondo ordine in $t$. Ecco perché parcheggiare in uno spazio stretto richiede diverse mosse avanti e indietro: ogni ciclo guadagna un po' di lato. La @fig:frb-parking disegna un ciclo.

::: figure fig:frb-parking {fig=g4-frb-parking width=1.0}
Parcheggio in parallelo con le mosse della @prop:frb-parking per $t = 0.8$. (a) L'auto nel piano all'inizio e dopo ognuna delle quattro mosse, con il percorso dell'asse posteriore. Alla fine ha la direzione iniziale, ed è spostata di $t\sin t \approx 0.57$ a destra e di $t(1 - \cos t) \approx 0.24$ in avanti. (b) Lo stesso percorso nello spazio delle configurazioni con le coordinate $(x, y, \varphi)$, con i piani generati da $V$ e $S$ negli angoli. La freccia tratteggiata unisce l'inizio alla fine.
:::

::: algorithm alg:frb-parking (Lo scarto delle mosse di parcheggio)
In ingresso: una configurazione $p = (x, y, \varphi)$ e un tempo $t$.

1. Applica in sequenza i flussi esatti di $V$, $S$, $-V$, $-S$ per il tempo $t$.
2. Sottrai $p$ per ottenere lo scarto, e confronta lo scarto diviso per $t^2$ con $[V, S](p)$ dell'@eq:frb-sideways.

In uscita: lo scarto, e l'errore del quoziente, che è $O(t)$.
:::

```go file=examples/G4/frobenius/frobenius.go region=parking
// Drive and Steer are the two motions of the car on R^2 x S^1 with the coordinates (x, y, phi):
// drive is V = cos phi d/dx + sin phi d/dy and steer is S = d/dphi.
func Drive(p []float64) []float64 { return []float64{math.Cos(p[2]), math.Sin(p[2]), 0} }

// Steer turns the car in place.
func Steer(p []float64) []float64 { return []float64{0, 0, 1} }

// DriveFlow and SteerFlow are the exact flows of the two fields.
func DriveFlow(p []float64, t float64) []float64 {
    return []float64{p[0] + t*math.Cos(p[2]), p[1] + t*math.Sin(p[2]), p[2]}
}

// SteerFlow turns the car by the angle t.
func SteerFlow(p []float64, t float64) []float64 { return []float64{p[0], p[1], p[2] + t} }

// Park returns the gap of the four moves drive t, steer t, drive -t, steer -t from p. By @prop:vff-bracket-gap it
// is t^2 [V, S](p) + O(t^3), and [V, S] = sin phi d/dx - cos phi d/dy is the sideways motion.
func Park(p []float64, t float64) []float64 {
    q := SteerFlow(DriveFlow(SteerFlow(DriveFlow(p, t), t), -t), -t)
    return []float64{q[0] - p[0], q[1] - p[1], q[2] - p[2]}
}

// Sideways returns [V, S](p) = (sin phi, -cos phi, 0).
func Sideways(p []float64) []float64 { return []float64{math.Sin(p[2]), -math.Cos(p[2]), 0} }
```

In $p = (0.3, -0.2, 0.7)$ i test verificano che l'errore del quoziente resta sotto $2t$ e diminuisce quando $t$ si dimezza, da $t = 0.1$ a $t = 0.025$. La direzione torna esattamente quella iniziale. Da $0$ lo scarto coincide con la formula della @prop:frb-parking a meno di $10^{-15}$.

## Teorema di Chow

La parentesi di Lie ha dato all'auto una terza direzione di moto, oltre a $V$ e $S$. Il teorema seguente dice che, se le parentesi di Lie danno abbastanza direzioni, permettono sempre a una curva tangente a una distribuzione di raggiungere ogni punto.

::: theorem thm:frb-chow (Teorema di Chow) {lean="none: the proof is long and is left to a later pass"}
Sia $M$ connessa e sia $\mathcal{D}$ una distribuzione su $M$ tale che in ogni punto $p$ i valori in $p$ dei campi in $\mathcal{D}$ e delle loro parentesi iterate generano $T_pM$. Allora due punti qualsiasi di $M$ sono uniti da una curva liscia a tratti tangente a $\mathcal{D}$.
:::

Questo è il **teorema di Chow**, che enunciamo senza dimostrazione [@chow1939]. Raševskij lo dimostrò indipendentemente un anno prima [@rashevsky1938]. La condizione è l'opposto dell'involutività, dove le parentesi non aggiungono nulla e le curve tangenti a $\mathcal{D}$ restano in un'unica foglia. Per l'auto, $V$, $S$ e $[V, S]$ generano lo spazio tangente in ogni punto, quindi ogni configurazione è raggiungibile da ogni altra.

Per i piani di contatto della @sec:frb-plane-fields il riferimento $X$, $Y$ e la parentesi $-\partial/\partial z$ generano, quindi il teorema di Chow si applica anche lì. Qui possiamo vedere le curve. Una curva tangente a $\ker(dz - y \, dx)$ ha $dz = y \, dx$. Quindi è determinata dalla sua ombra nel piano $(x, y)$ e dalla sua altezza iniziale. Se l'ombra è un laccio chiuso, l'altezza cambia di $\oint y \, dx$, che per il teorema di Green è l'opposto dell'area racchiusa da un laccio percorso in senso antiorario. Per salire di $h$ da $(0, 0, 0)$, segui un laccio chiuso di area $h$ percorso in senso orario.

::: check chk:frb-holonomy
1. Calcola lo scarto dei quattro flussi di $X$ e $Y$ dell'@eq:frb-contact-frame da un punto $(x, y, z)$.
2. Solleva la circonferenza unitaria, percorsa una volta in senso antiorario da $(1, 0)$, a una curva tangente a $\ker(dz - y \, dx)$ da $(1, 0, 0)$. Dove finisce?
3. Calcola $[S, [V, S]]$ e $[V, [V, S]]$ per l'auto.
:::
