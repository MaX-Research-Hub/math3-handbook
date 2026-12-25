---
title: Gruppi cristallografici piani al computer
source: content/G2-classical-geometry/04-wallpaper-groups/07-wpg-compute.md
source_hash: "29ddb135"
translator: agent
reviewed_by: ""
---

Un programma può costruire un gruppo cristallografico piano a partire da pochi generatori, disegnare i suoi motivi e dargli un nome. Il pacchetto `examples/G2/wallpaper` memorizza un gruppo come base `U`, `V` del suo reticolo e una lista `Reps` con un elemento $(A, \mathbf{b}_A)$ per ogni matrice del gruppo puntuale, come nella dimostrazione del @thm:wpg-seventeen. La funzione `New` chiude la lista rispetto ai generatori e prende ogni parte di traslazione modulo il reticolo. Segnala un errore quando due elementi con la stessa matrice differiscono per un vettore che non sta nel reticolo, così controlla anche che le righe del @thm:wpg-seventeen siano gruppi. I numeri sono in virgola mobile e ogni test di uguaglianza ammette un errore di $10^{-9}$.

Il primo algoritmo è la dimostrazione della @prop:wpg-reduced-basis. Risale alla riduzione delle forme quadratiche binarie di Lagrange e Gauss [@gauss1801].

::: algorithm alg:wpg-lattice-reduce (Ridurre una base di un reticolo piano)
Ingresso: una base $\mathbf{u}, \mathbf{v}$ di un reticolo piano. Uscita: una base ridotta dello stesso reticolo.

1. Se $\lVert \mathbf{v} \rVert < \lVert \mathbf{u} \rVert$, scambia $\mathbf{u}$ e $\mathbf{v}$.
2. Sia $k$ l'intero più vicino a $\mathbf{u} \cdot \mathbf{v} / \lVert \mathbf{u} \rVert^2$ e sostituisci $\mathbf{v}$ con $\mathbf{v} - k\mathbf{u}$.
3. Se $\lVert \mathbf{v} \rVert \ge \lVert \mathbf{u} \rVert$, restituisci $\mathbf{u}, \mathbf{v}$. Altrimenti scambia $\mathbf{u}$ e $\mathbf{v}$ e torna al passo 2.
:::

```go file=examples/G2/wallpaper/wallpaper.go region=lattice-reduce
// Reduce returns a reduced basis of the lattice with the basis u, v: a basis
// with |u| <= |v| and |<u, v>| <= |u|^2/2. Each step subtracts from v the
// multiple of u that makes v shortest, and swaps u and v if v is now shorter.
func Reduce(u, v Vec) (Vec, Vec) {
    if Norm2(v) < Norm2(u) {
        u, v = v, u
    }
    for {
        k := math.Round(Dot(u, v) / Norm2(u))
        v = Sub(v, Scale(k, u))
        if Norm2(v) >= Norm2(u)*(1-eps) {
            return u, v
        }
        u, v = v, u
    }
}
```

Ogni scambio nel passo 3 rende $\lVert \mathbf{u} \rVert$ più piccolo, e solo un numero finito di vettori del reticolo è più corto del primo $\mathbf{u}$, quindi l'algoritmo si ferma. Il file di test lo esegue su basi come $(101, 37)$, $(30, 11)$ e verifica che il risultato sia ridotto e generi lo stesso reticolo. La funzione `LatticeType` legge poi il tipo dalla tabella del @thm:wpg-five-lattices.

Il secondo algoritmo è il schema della @fig:wpg-flowchart.

::: algorithm alg:wpg-identify (Dare un nome a un gruppo cristallografico piano)
Ingresso: un gruppo cristallografico piano, dato da una base del suo reticolo e un elemento per ogni matrice del suo gruppo puntuale. Uscita: il suo nome.

1. Trova l'ordine massimo $n$ di una matrice di rotazione in $G_0$ e verifica se $G_0$ ha una matrice di riflessione.
2. Per ogni matrice di riflessione $S$, stabilisci se un elemento con matrice $S$ è una riflessione. Conta queste matrici: sono le direzioni degli specchi.
3. Stabilisci se un elemento $(S, \mathbf{b}_S + \boldsymbol{\lambda})$ è una glissoriflessione il cui asse non è uno specchio.
4. Per $n \ge 2$, stabilisci se ogni centro $(I - R)^{-1}(\mathbf{b}_R + \boldsymbol{\lambda})$ di una rotazione di ordine $n$ sta su uno specchio.
5. Segui il schema con queste risposte.
:::

```go file=examples/G2/wallpaper/wallpaper.go region=identify
// Identify returns the name of a wallpaper group in the international
// notation. It asks the questions of the recognition chart: the largest order
// of a rotation, whether the point group has reflections, the directions of
// the mirrors, the glide axes that are not mirrors, and whether the centres of
// the largest rotations lie on mirrors.
func Identify(g *Group) string {
    refl := len(g.reflections()) > 0
    switch g.Order() {
    case 1:
        switch {
        case !refl:
            return "p1"
        case g.MirrorDirections() == 0:
            return "pg"
        case g.GlideOffMirror():
            return "cm"
        }
        return "pm"
    case 2:
        switch {
        case !refl:
            return "p2"
        case g.MirrorDirections() == 0:
            return "pgg"
        case g.MirrorDirections() == 1:
            return "pmg"
        case g.CentresOnMirrors(2):
            return "pmm"
        }
        return "cmm"
    case 3:
        switch {
        case !refl:
            return "p3"
        case g.CentresOnMirrors(3):
            return "p3m1"
        }
        return "p31m"
    case 4:
        switch {
        case !refl:
            return "p4"
        case g.CentresOnMirrors(4):
            return "p4m"
        }
        return "p4g"
    }
    if !refl {
        return "p6"
    }
    return "p6m"
}
```

I passi da 2 a 4 richiedono solo un numero finito di $\boldsymbol{\lambda}$. Se si sostituisce $\boldsymbol{\lambda}$ con $\boldsymbol{\lambda} + 2\boldsymbol{\mu}$ con $\boldsymbol{\mu} \in \Lambda$, l'asse di $(S, \mathbf{b}_S + \boldsymbol{\lambda})$ si sposta della traslazione $\tau_{\boldsymbol{\mu}}$ del gruppo, che manda specchi in specchi. Quindi basta provare $\boldsymbol{\lambda}$ in $\{0, \mathbf{u}, \mathbf{v}, \mathbf{u} + \mathbf{v}\}$ e verificare per ogni asse se un elemento di $G$ con matrice $S$ lo fissa punto per punto. Nel passo 4 i centri modulo $\Lambda$ formano al massimo $\lvert\det(I - R)\rvert \le 4$ classi, e $\boldsymbol{\lambda} = i\mathbf{u} + j\mathbf{v}$ con $0 \le i, j \le 3$ le incontra tutte.

Il file di test costruisce ogni gruppo del catalogo, le diciassette righe del @thm:wpg-seventeen. Coniuga ogni gruppo mediante una similitudine con una rotazione di $37^\circ$, un ingrandimento e uno spostamento. Cambia anche la base del reticolo e verifica che `Identify` restituisca comunque lo stesso nome. Verifica inoltre che `New` rifiuti rotazioni di ordine $5$, $7$, $8$, $10$ e $12$, come afferma il @thm:wpg-crystallographic, e che ogni firma della @sec:wpg-recognize abbia costo $2$.

::: check chk:wpg-compute
1. Esegui a mano l'@alg:wpg-lattice-reduce su $\mathbf{u} = (1, 0)$, $\mathbf{v} = (7, 1)$.
2. Perché `New` fallisce con i generatori $R_{\pi/2}$ e il reticolo $\Lambda_6$?
:::
