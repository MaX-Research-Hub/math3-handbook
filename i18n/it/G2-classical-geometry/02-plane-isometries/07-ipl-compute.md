---
title: Isometrie al computer
source: content/G2-classical-geometry/02-plane-isometries/07-ipl-compute.md
source_hash: "beed9ea3"
translator: agent
reviewed_by: ""
---

Un programma può memorizzare un'isometria come la coppia $(A, b)$ del @thm:ipl-affine. Con i numeri in virgola mobile, un test come $A = I$ è disturbato dagli arrotondamenti. Noi usiamo numeri razionali esatti, il tipo `big.Rat` di Go. Molte isometrie hanno dati razionali. La riflessione che scambia due punti razionali ha matrice razionale, per la formula della @def:ipl-reflection. Lo stesso vale per la matrice di rotazione con $\cos\theta = 3/5$ e $\sin\theta = 4/5$, e per le altre che vengono da una terna pitagorica. Un prodotto di tali applicazioni è di nuovo razionale.

Il pacchetto `examples/G2/isom` contiene un tipo `Isometry` con i campi `A` e `B`, e le funzioni `Compose`, `Reflect` e `Bisector`. La chiamata `Reflect(p, n)` dà la riflessione rispetto alla retta passante per `p` con vettore normale `n`, e `Bisector(p, q)` dà la riflessione che scambia `p` e `q`.

::: algorithm alg:ipl-classify (Il tipo di un'isometria)
Ingresso: un'isometria $f(x) = Ax + b$ con $A$ in $O(2)$. Uscita: il suo tipo nel @thm:ipl-chasles.

1. Se $\det A = 1$: restituisci «rotazione» se $A \ne I$, «identità» se $b = 0$, e «traslazione» altrimenti.
2. Se $\det A = -1$: restituisci «riflessione» se $Ab + b = 0$, e «glissoriflessione» altrimenti.
:::

Il Passo 2 usa il quadrato di $f$. Per un'isometria opposta $f$, la matrice $A$ è una $S_\varphi$, e $S_\varphi^2 = I$, quindi $f(f(x)) = x + (Ab + b)$. Il quadrato di una riflessione è l'identità, mentre il quadrato di una glissoriflessione con vettore $\mathbf{v}$ è $\tau_{2\mathbf{v}}$, che non lo è.

```go file=examples/G2/isom/isom.go region=classify
// Classify returns the type of the isometry f, by the theorem of Chasles.
func Classify(f Isometry) Kind {
    if f.A.Det().Sign() > 0 {
        switch {
        case !f.A.IsIdentity():
            return Rotation
        case f.B.IsZero():
            return Identity
        default:
            return Translation
        }
    }
    // f f is the translation by A B + B. It is the identity exactly
    // when f is a reflection.
    if f.A.Apply(f.B).Add(f.B).IsZero() {
        return Reflection
    }
    return Glide
}
```

Il secondo algoritmo segue la dimostrazione del @thm:ipl-three-reflections con i punti $O$, $\mathbf{e}_1$ e $\mathbf{e}_2$.

::: algorithm alg:ipl-decompose (Riflessioni per un'isometria)
Ingresso: un'isometria $f$. Uscita: riflessioni $r_1, \ldots, r_k$ con $k \le 3$ e $f = r_1 r_2 \cdots r_k$.

1. Sia $g = f$ e la lista sia vuota.
2. Per $p = O$, $\mathbf{e}_1$, $\mathbf{e}_2$, uno dopo l'altro: se $g(p) \ne p$, sia $r$ la riflessione che scambia $g(p)$ e $p$, aggiungi $r$ alla lista e sostituisci $g$ con $rg$.
3. Restituisci la lista.
:::

```go file=examples/G2/isom/isom.go region=decompose
// Decompose returns reflections r1, ..., rk with k <= 3 and f = r1 r2 ... rk.
// Each step makes one more of the points O, E1, E2 fixed, as in the proof of
// the three reflections theorem.
func Decompose(f Isometry) []Isometry {
    var rs []Isometry
    g := f
    for _, p := range []Vec{V(0, 0), V(1, 0), V(0, 1)} {
        q := g.Apply(p)
        if !q.Equal(p) {
            r := Bisector(q, p)
            rs = append(rs, r)
            g = Compose(r, g)
        }
    }
    return rs
}
```

La lista è corta quanto possibile. Se $f$ è una riflessione e $f(O) \ne O$, lo specchio di $f$ è l'asse del segmento da $O$ a $f(O)$, quindi il primo passo trova $f$ stessa e si ferma. Lo stesso vale nei passi successivi. Un'isometria diretta $f \ne \mathrm{id}$ richiede un numero pari di riflessioni per il @cor:ipl-orientation, quindi due. Una glissoriflessione ne richiede tre, che è il minimo secondo la tabella della @sec:ipl-classification.

Il file di test del pacchetto verifica entrambi gli algoritmi su ciascun tipo del @thm:ipl-chasles. Genera inoltre $200$ prodotti casuali di al massimo sei riflessioni con dati interi piccoli. Per ogni prodotto verifica che la matrice sia ortogonale, che il determinante abbia il segno del @cor:ipl-orientation, e che le riflessioni di `Decompose` moltiplicate ridiano l'applicazione.

::: check chk:ipl-compute
1. Esegui a mano l'@alg:ipl-classify su $f(x, y) = (y + 1, x + 1)$.
2. Esegui a mano l'@alg:ipl-decompose sulla traslazione $\tau_{(2, 0)}$. Quali specchi trova?
3. Perché l'@alg:ipl-classify non ha bisogno di un test su $A \ne I$ nel Passo 2?
:::
