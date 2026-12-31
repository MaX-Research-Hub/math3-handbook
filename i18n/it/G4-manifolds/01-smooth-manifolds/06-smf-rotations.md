---
title: Il gruppo delle rotazioni
source: content/G4-manifolds/01-smooth-manifolds/06-smf-rotations.md
source_hash: "ec6deb84"
translator: agent
reviewed_by: ""
---

Le rotazioni dello spazio formano il gruppo $SO(3)$ delle matrici $3 \times 3$ $A$ con $A^{\mathsf T} A = I$ e $\det A = 1$. Ognuna di queste $A$ è una [[orthogonal-matrix|matrice ortogonale]], e i prodotti e gli inversi delle rotazioni sono rotazioni (@prop:orth-matrix-group). Diamo a $SO(3)$ la topologia di sottospazio di $\mathbb{R}^9$. Allora è di Hausdorff e a base numerabile, ed è compatta: è chiusa, come insieme dei punti nulli di funzioni continue, e limitata, poiché ogni colonna è un versore. Questa sezione determina le sue carte. Prima descriviamo ogni rotazione mediante un asse e un angolo.

## Asse e angolo

Per un vettore $\mathbf{w} = (w^1, w^2, w^3)$ sia
$$ \hat{\mathbf{w}} = \begin{pmatrix} 0 & -w^3 & w^2 \\ w^3 & 0 & -w^1 \\ -w^2 & w^1 & 0 \end{pmatrix} , \qquad \hat{\mathbf{w}} \mathbf{v} = \mathbf{w} \times \mathbf{v} . $$
Ogni matrice antisimmetrica $3 \times 3$ è $\hat{\mathbf{w}}$ per un solo $\mathbf{w}$. Per un versore $\mathbf{n}$ e un angolo $\theta$, sia $K = \hat{\mathbf{n}}$ e
$$ R(\mathbf{n}, \theta) = I + \sin\theta \, K + (1 - \cos\theta) \, K^2 . $$ {#eq:smf-rodrigues}
Questa è la formula di Rodrigues. Verifichiamo che $R(\mathbf{n}, \theta)$ ruota lo spazio di un angolo $\theta$ attorno a $\mathbf{n}$. Poiché $K\mathbf{n} = \mathbf{n} \times \mathbf{n} = \mathbf{0}$, la matrice fissa $\mathbf{n}$. Per un versore $\mathbf{a} \perp \mathbf{n}$ sia $\mathbf{b} = \mathbf{n} \times \mathbf{a}$. Allora $K\mathbf{a} = \mathbf{b}$ e $K^2\mathbf{a} = \mathbf{n} \times \mathbf{b} = -\mathbf{a}$, quindi $R(\mathbf{n}, \theta)\mathbf{a} = \cos\theta \, \mathbf{a} + \sin\theta \, \mathbf{b}$. Allo stesso modo $R(\mathbf{n}, \theta)\mathbf{b} = -\sin\theta \, \mathbf{a} + \cos\theta \, \mathbf{b}$. Nella base ortonormale $\mathbf{a}, \mathbf{b}, \mathbf{n}$ la matrice è quella della rotazione di un angolo $\theta$ nel piano di $\mathbf{a}$ e $\mathbf{b}$, con il terzo asse fisso. Quindi $R(\mathbf{n}, \theta) \in SO(3)$ e la sua traccia è $1 + 2\cos\theta$.

::: lemma lem:smf-axis (Ogni rotazione ha un asse) {lean="none: this library has not stated it yet"}
Ogni $A \in SO(3)$ coincide con $R(\mathbf{n}, \theta)$ per un versore $\mathbf{n}$ e un angolo $\theta \in [0, \pi]$. L'angolo è determinato da $\operatorname{tr} A = 1 + 2\cos\theta$. Per $0 < \theta < \pi$ l'asse $\mathbf{n}$ è determinato da $A - A^{\mathsf T} = 2\sin\theta \, \hat{\mathbf{n}}$. Per $\theta = \pi$ è determinato a meno del segno da $A = 2\mathbf{n}\mathbf{n}^{\mathsf T} - I$, e per $\theta = 0$ si ha $A = I$ per ogni $\mathbf{n}$.
:::

::: proof
Prima di tutto, $1$ è un autovalore di $A$. Infatti con le regole del [[determinant|determinante]],
$$ \det(A - I) = \det(A - A A^{\mathsf T}) = \det A \, \det(I - A^{\mathsf T}) = \det(I - A) = -\det(A - I) , $$
poiché $I - A$ è una matrice $3 \times 3$. Quindi $\det(A - I) = 0$. Sia $\mathbf{n}$ un versore tale che $A\mathbf{n} = \mathbf{n}$. Allora $A$ manda il piano $\mathbf{n}^\perp$ in sé, poiché conserva i prodotti scalari. In una base ortonormale $\mathbf{a}, \mathbf{b} = \mathbf{n} \times \mathbf{a}$ del piano la sua matrice è ortogonale con determinante $\det A = 1$. Quindi è la matrice di una rotazione del piano di un certo angolo $\theta \in (-\pi, \pi]$. Se $\theta < 0$, sostituisci $\mathbf{n}$ con $-\mathbf{n}$ e $\mathbf{b}$ con $-\mathbf{b}$, e così $\theta$ diventa $-\theta$. Ora $A$ e $R(\mathbf{n}, \theta)$ coincidono sulla base $\mathbf{a}, \mathbf{b}, \mathbf{n}$, quindi sono uguali.

La traccia dà $\cos\theta$, e quindi $\theta \in [0, \pi]$. Dall'@eq:smf-rodrigues, $A - A^{\mathsf T} = 2\sin\theta \, K$, poiché $K$ è antisimmetrica e $K^2$ è simmetrica. Per $\theta = \pi$ si ha $A = I + 2K^2$, e $K^2 = \mathbf{n}\mathbf{n}^{\mathsf T} - I$ perché $K^2\mathbf{v} = \mathbf{n} \times (\mathbf{n} \times \mathbf{v}) = (\mathbf{n} \cdot \mathbf{v})\mathbf{n} - \mathbf{v}$. La matrice $\mathbf{n}\mathbf{n}^{\mathsf T}$ fissa $\mathbf{n}$ a meno del segno.
:::

## La palla di raggio $\pi$

::: proposition prop:smf-so3-ball (Il gruppo delle rotazioni come palla) {lean="none: this library has not stated it yet"}
Sia $\bar B$ la palla chiusa di raggio $\pi$ in $\mathbb{R}^3$, e definisci $F \colon \bar B \to SO(3)$ con $F(\mathbf{v}) = R(\mathbf{v}/\lVert \mathbf{v} \rVert, \lVert \mathbf{v} \rVert)$ e $F(\mathbf{0}) = I$.

1. $F$ è continua e suriettiva, e $F(\mathbf{v}) = F(\mathbf{w})$ con $\mathbf{v} \ne \mathbf{w}$ esattamente quando $\lVert \mathbf{v} \rVert = \pi$ e $\mathbf{w} = -\mathbf{v}$.
2. $F$ induce un omeomorfismo del quoziente $\bar B/{\sim}$, che incolla ogni punto della sfera di bordo con il suo opposto, su $SO(3)$.
3. $\bar B/{\sim}$ è omeomorfo a $\mathbb{R}P^3$. Quindi $SO(3)$ è omeomorfo a $\mathbb{R}P^3$.
:::

::: proof
1. Con $\mathbf{v} = \theta\mathbf{n}$, l'@eq:smf-rodrigues diventa
$$ F(\mathbf{v}) = I + \frac{\sin \lVert \mathbf{v} \rVert}{\lVert \mathbf{v} \rVert} \, \hat{\mathbf{v}} + \frac{1 - \cos \lVert \mathbf{v} \rVert}{\lVert \mathbf{v} \rVert^2} \, \hat{\mathbf{v}}^2 . $$
I due coefficienti si estendono a funzioni continue in $\mathbf{v} = \mathbf{0}$, con valori $1$ e $1/2$. Quindi $F$ è continua. È suriettiva per il @lem:smf-axis. Se $F(\mathbf{v}) = F(\mathbf{w})$, le tracce danno $\lVert \mathbf{v} \rVert = \lVert \mathbf{w} \rVert$. Quando questa lunghezza comune sta in $(0, \pi)$, le parti antisimmetriche danno $\mathbf{v}/\lVert \mathbf{v} \rVert = \mathbf{w}/\lVert \mathbf{w} \rVert$, quindi $\mathbf{v} = \mathbf{w}$. Quando vale $\pi$, gli assi coincidono a meno del segno. E $R(\mathbf{n}, \pi) = 2\mathbf{n}\mathbf{n}^{\mathsf T} - I = R(-\mathbf{n}, \pi)$.

2. Per la parte 1, $F$ è costante sulle classi di $\sim$, quindi induce una biiezione continua da $\bar B/{\sim}$ su $SO(3)$. Il quoziente è compatto, come immagine di $\bar B$, e $SO(3)$ è di Hausdorff. Una biiezione continua da uno spazio compatto su uno spazio di Hausdorff è un omeomorfismo, per G1.

3. Sia $G(\mathbf{v}) = \big( \sin(\lVert \mathbf{v} \rVert/2) \, \mathbf{v}/\lVert \mathbf{v} \rVert, \ \cos(\lVert \mathbf{v} \rVert/2) \big)$, con $G(\mathbf{0}) = (0, 0, 0, 1)$. È un omeomorfismo di $\bar B$ sull'emisfero superiore chiuso $\{ \mathbf{x} \in S^3 : x^4 \ge 0 \}$, con inverso $\mathbf{x} \mapsto 2\arccos(x^4) \, (x^1, x^2, x^3)/\lVert (x^1, x^2, x^3) \rVert$, e $(0, 0, 0, 1) \mapsto \mathbf{0}$. Per $\lVert \mathbf{v} \rVert = \pi$ si ha $G(-\mathbf{v}) = -G(\mathbf{v})$, un punto dell'equatore $x^4 = 0$. Ogni retta per $0$ in $\mathbb{R}^4$ incontra l'emisfero superiore chiuso in un punto, oppure in due punti opposti dell'equatore. Quindi $\mathbb{R}P^3$ è l'emisfero superiore chiuso con gli opposti dell'equatore incollati, come per $\mathbb{R}P^2$ nella @sec:smf-four-examples. Con $G$, questo è $\bar B/{\sim}$.
:::

La @fig:smf-so3-ball mostra questa palla. Vicino a una rotazione di angolo minore di $\pi$, la palla aperta è una buona carta. Vicino a una rotazione di angolo $\pi$, un piccolo intorno è dato da due semipalle agli estremi opposti di un diametro, incollate lungo le facce piane rivolte verso il centro della palla. Quindi la figura non è una carta in quel punto, e servono altre carte.

::: figure fig:smf-so3-ball {fig=g4-smf-so3-ball width=0.55}
Il gruppo delle rotazioni come palla chiusa di raggio $\pi$. Il centro è l'identità $I$. Il punto $R_1$ è la rotazione di $\pi/2$ attorno all'asse verticale, e $R_2$ è la rotazione di $2\pi/3$ attorno a un asse diretto verso chi legge. I due estremi del diametro tratteggiato sono un'unica rotazione $R_3$, la rotazione di $\pi$ attorno al primo asse di coordinate.
:::

## Le carte di Cayley

Una rotazione $A$ ha angolo $\pi$ esattamente quando $-1$ è un autovalore, cioè quando $\det(I + A) = 0$. Sia $V = \{ A \in SO(3) : \det(I + A) \ne 0 \}$, l'insieme aperto delle rotazioni di angolo minore di $\pi$.

::: proposition prop:smf-cayley (La carta di Cayley) {lean="none: this library has not stated it yet"}
L'applicazione $c(A) = \mathbf{w}$, dove $\hat{\mathbf{w}} = (I - A)(I + A)^{-1}$, è un omeomorfismo di $V$ su $\mathbb{R}^3$, con inverso $\mathbf{w} \mapsto (I - \hat{\mathbf{w}})(I + \hat{\mathbf{w}})^{-1}$. Per la rotazione di angolo $\theta < \pi$ attorno a $\mathbf{n}$,
$$ c\big( R(\mathbf{n}, \theta) \big) = -\tan(\theta/2) \, \mathbf{n} . $$ {#eq:smf-cayley}
:::

::: proof
Sia $A \in V$ e $S = (I - A)(I + A)^{-1}$. Le matrici $I - A$ e $(I + A)^{-1}$ commutano, poiché $I \pm A$ commutano. Con $A^{\mathsf T} = A^{-1}$,
$$ S^{\mathsf T} = (I + A^{-1})^{-1}(I - A^{-1}) = (I + A)^{-1} A \, A^{-1}(A - I) = -(I + A)^{-1}(I - A) = -S , $$
quindi $S$ è antisimmetrica e $c(A)$ è definita. Viceversa, sia $S$ antisimmetrica. Se $(I + S)\mathbf{x} = \mathbf{0}$, allora $\mathbf{x} \cdot \mathbf{x} = -\mathbf{x} \cdot S\mathbf{x} = 0$, quindi $I + S$ è invertibile. Sia $A = (I - S)(I + S)^{-1}$. Con i fattori che commutano e $S^{\mathsf T} = -S$,
$$ A^{\mathsf T} A = (I - S)^{-1}(I + S)(I - S)(I + S)^{-1} = I , \qquad \det A = \frac{\det(I - S)}{\det(I + S)} = \frac{\det (I + S)^{\mathsf T}}{\det(I + S)} = 1 . $$
Inoltre $I + A = 2(I + S)^{-1}$ è invertibile, quindi $A \in V$. L'equazione $A(I + S) = I - S$ è equivalente a $S(I + A) = I - A$. Quindi le due applicazioni sono inverse l'una dell'altra. Tutte e due sono continue, con elementi che sono quozienti di polinomi con denominatori non nulli.

Per l'@eq:smf-cayley, usa la base $\mathbf{a}, \mathbf{b}, \mathbf{n}$ del calcolo dopo l'@eq:smf-rodrigues. $A$ fissa $\mathbf{n}$, quindi $S\mathbf{n} = \mathbf{0}$. Sul piano di $\mathbf{a}$ e $\mathbf{b}$, identificato con $\mathbb{C}$ con $\mathbf{a} \mapsto 1$ e $\mathbf{b} \mapsto i$, $A$ è la moltiplicazione per $e^{i\theta}$, e $K = \hat{\mathbf{n}}$ è la moltiplicazione per $i$. Quindi $S$ è la moltiplicazione per
$$ \frac{1 - e^{i\theta}}{1 + e^{i\theta}} = \frac{e^{-i\theta/2} - e^{i\theta/2}}{e^{-i\theta/2} + e^{i\theta/2}} = -i\tan(\theta/2) , $$
cioè $S = -\tan(\theta/2) \, K$.
:::

La carta dilata la palla aperta di raggio $\pi$ su tutto $\mathbb{R}^3$. Lungo ogni raggio manda la lunghezza $\theta$ in $\tan(\theta/2)$, a meno del segno: la rotazione di $3$ radianti va alla distanza $\tan 1.5 \approx 14.10$, e la rotazione di $3.14$ radianti a circa $1256$. Le rotazioni di angolo $\pi$ sono andate all'infinito.

Per coprire tutto $SO(3)$, spostiamo la carta con il gruppo. Per $B \in SO(3)$ sia $V_B = \{ A : B^{\mathsf T} A \in V \}$ e $c_B(A) = c(B^{\mathsf T} A)$.

::: theorem thm:smf-so3 (Il gruppo delle rotazioni è una varietà liscia) {lean="none: Mathlib has no smooth manifold structure on the rotation group"}
Le carte di Cayley $(V_B, c_B)$, per $B \in SO(3)$, formano un atlante liscio di $SO(3)$. Le quattro carte con $B = I$ e $B = R(\mathbf{e}_i, \pi)$, $i = 1, 2, 3$, coprono già $SO(3)$. Quindi $SO(3)$ è una varietà liscia compatta di dimensione $3$.
:::

::: proof
L'insieme $V_B$ è aperto, come insieme dei punti dove la funzione continua $\det(I + B^{\mathsf T} A)$ non è $0$. L'applicazione $A \mapsto B^{\mathsf T} A$ è un omeomorfismo di $SO(3)$ che manda $V_B$ su $V$, quindi $c_B$ è un omeomorfismo di $V_B$ su $\mathbb{R}^3$. L'applicazione di transizione
$$ c_{B'} \circ c_B^{-1}(\mathbf{w}) = c\big( B'^{\mathsf T} B \, c^{-1}(\mathbf{w}) \big) $$
è costruita con prodotti, somme e inversi di matrici le cui elementi sono polinomi in $\mathbf{w}$, con determinanti non nulli sul suo dominio. Quindi è liscia.

Sia $A \in SO(3)$. Se il suo angolo è minore di $\pi$, allora $A \in V_I$. Altrimenti $A = 2\mathbf{n}\mathbf{n}^{\mathsf T} - I$ per il @lem:smf-axis. Scegli $i$ con $n^i \ne 0$ e poni $B = R(\mathbf{e}_i, \pi) = 2\mathbf{e}_i\mathbf{e}_i^{\mathsf T} - I$. Allora
$$ \operatorname{tr}(B^{\mathsf T} A) = \operatorname{tr}\big( 4 (\mathbf{e}_i \cdot \mathbf{n}) \, \mathbf{e}_i\mathbf{n}^{\mathsf T} - 2\mathbf{e}_i\mathbf{e}_i^{\mathsf T} - 2\mathbf{n}\mathbf{n}^{\mathsf T} + I \big) = 4(n^i)^2 - 1 > -1 , $$
quindi $B^{\mathsf T} A$ ha angolo minore di $\pi$, e $A \in V_B$.
:::

## Calcoli con le rotazioni

Il pacchetto `examples/G4/atlas` trasforma queste formule in codice. L'asse e l'angolo si ricavano dalla traccia e dalla parte antisimmetrica di $A$, tranne vicino all'angolo $\pi$, dove la parte antisimmetrica è vicina a $0$ e la matrice $A + I = 2\mathbf{n}\mathbf{n}^{\mathsf T}$ dà l'asse al suo posto.

::: algorithm alg:smf-axis-angle (Asse e angolo di una rotazione)
In ingresso: una rotazione $A \in SO(3)$.

1. Poni $\theta = \arccos\big( (\operatorname{tr} A - 1)/2 \big)$, con l'argomento limitato a $[-1, 1]$. Se $\theta$ è $0$ entro gli arrotondamenti, restituisci $\mathbf{0}$.
2. Se $\theta$ non è vicino a $\pi$, sia $\mathbf{w}$ il vettore della parte antisimmetrica $(A - A^{\mathsf T})/2$, e poni $\mathbf{n} = \mathbf{w}/\sin\theta$.
3. Altrimenti, sia $\mathbf{n}$ la colonna più lunga di $A + I$, normalizzata. Sostituisci $\mathbf{n}$ con $-\mathbf{n}$ se il suo primo elemento non nullo è negativa, per scegliere uno dei due punti incollati.
4. Restituisci il punto $\theta\mathbf{n}$ della palla di raggio $\pi$.
:::

```go file=examples/G4/atlas/rotation.go region=axisangle
// Identity returns the 3 by 3 identity matrix.
func Identity() Mat3 { return Mat3{{1, 0, 0}, {0, 1, 0}, {0, 0, 1}} }

// Hat returns the skew-symmetric matrix K of the vector w, with K v = w x v.
func Hat(w Vec3) Mat3 {
    return Mat3{{0, -w[2], w[1]}, {w[2], 0, -w[0]}, {-w[1], w[0], 0}}
}

// Vee returns the vector w of a skew-symmetric matrix K = Hat(w), from the part K - K^T of any matrix K.
func Vee(k Mat3) Vec3 {
    return Vec3{(k[2][1] - k[1][2]) / 2, (k[0][2] - k[2][0]) / 2, (k[1][0] - k[0][1]) / 2}
}

// Mul returns the product a b.
func Mul(a, b Mat3) (c Mat3) {
    for i := 0; i < 3; i++ {
        for j := 0; j < 3; j++ {
            for k := 0; k < 3; k++ {
                c[i][j] += a[i][k] * b[k][j]
            }
        }
    }
    return c
}

// Add returns a + s b.
func Add(a Mat3, s float64, b Mat3) (c Mat3) {
    for i := 0; i < 3; i++ {
        for j := 0; j < 3; j++ {
            c[i][j] = a[i][j] + s*b[i][j]
        }
    }
    return c
}

// Rotation returns the rotation by the angle theta about the unit vector n, by the formula of Rodrigues
// R = I + sin(theta) K + (1 - cos(theta)) K^2 with K = Hat(n).
func Rotation(n Vec3, theta float64) Mat3 {
    k := Hat(n)
    return Add(Add(Identity(), math.Sin(theta), k), 1-math.Cos(theta), Mul(k, k))
}

// Ball returns the point theta n of the closed ball of radius pi for a rotation R of SO(3): the angle theta in
// [0, pi] from the trace, and the axis n from the skew part of R, or from R + I when theta = pi. At theta = pi the two
// points pi n and -pi n give the same rotation; Ball returns the one whose first nonzero entry is positive.
func Ball(r Mat3) Vec3 {
    c := (r[0][0] + r[1][1] + r[2][2] - 1) / 2
    c = math.Max(-1, math.Min(1, c))
    theta := math.Acos(c)
    if theta < 1e-12 {
        return Vec3{}
    }
    var n Vec3
    if math.Pi-theta > 1e-6 {
        w := Vee(r)
        s := math.Sin(theta)
        n = Vec3{w[0] / s, w[1] / s, w[2] / s}
    } else {
        // R + I = 2 n n^T at the angle pi: take the column of largest length.
        best := -1.0
        for j := 0; j < 3; j++ {
            col := Vec3{r[0][j], r[1][j], r[2][j]}
            col[j]++
            if l := math.Sqrt(col[0]*col[0] + col[1]*col[1] + col[2]*col[2]); l > best {
                best = l
                n = Vec3{col[0] / l, col[1] / l, col[2] / l}
            }
        }
        n = canonical(n)
    }
    l := math.Sqrt(n[0]*n[0] + n[1]*n[1] + n[2]*n[2])
    return Vec3{theta * n[0] / l, theta * n[1] / l, theta * n[2] / l}
}

// canonical returns n or -n, whichever has its first entry that is not zero positive.
func canonical(n Vec3) Vec3 {
    for _, x := range n {
        if math.Abs(x) > 1e-12 {
            if x < 0 {
                return Vec3{-n[0], -n[1], -n[2]}
            }
            return n
        }
    }
    return n
}

// FromBall returns the rotation of the point v of the ball of radius pi: the angle |v| about the axis v/|v|.
func FromBall(v Vec3) Mat3 {
    t := math.Sqrt(v[0]*v[0] + v[1]*v[1] + v[2]*v[2])
    if t == 0 {
        return Identity()
    }
    return Rotation(Vec3{v[0] / t, v[1] / t, v[2] / t}, t)
}
```

I test verificano che $F$ inverta l'algoritmo in punti casuali della palla, e che all'angolo $\pi$ i due punti $\pm\pi\mathbf{n}$ diano la stessa matrice $2\mathbf{n}\mathbf{n}^{\mathsf T} - I$. La carta di Cayley e la sua inversa richiedono poche righe in più. I test verificano l'@eq:smf-cayley su $1000$ rotazioni casuali. Per esempio, la rotazione di $\pi/2$ attorno all'asse $z$ ha vettore di Cayley $(0, 0, -1)$.

```go file=examples/G4/atlas/rotation.go region=cayley
// Inverse returns the inverse of a, by the adjugate, and its determinant.
func Inverse(a Mat3) (Mat3, float64) {
    var adj Mat3
    for i := 0; i < 3; i++ {
        for j := 0; j < 3; j++ {
            i1, i2 := (j+1)%3, (j+2)%3
            j1, j2 := (i+1)%3, (i+2)%3
            adj[i][j] = a[i1][j1]*a[i2][j2] - a[i1][j2]*a[i2][j1]
        }
    }
    det := a[0][0]*adj[0][0] + a[0][1]*adj[1][0] + a[0][2]*adj[2][0]
    for i := 0; i < 3; i++ {
        for j := 0; j < 3; j++ {
            adj[i][j] /= det
        }
    }
    return adj, det
}

// Cayley returns the Cayley chart of a rotation A of angle less than pi: the vector of the skew-symmetric matrix
// (I - A)(I + A)^{-1}. It equals -tan(theta/2) n for the rotation by theta about n.
func Cayley(a Mat3) Vec3 {
    inv, _ := Inverse(Add(Identity(), 1, a))
    return Vee(Mul(Add(Identity(), -1, a), inv))
}

// CayleyInv returns the rotation (I - S)(I + S)^{-1} of the skew-symmetric matrix S = Hat(w), the inverse of the
// Cayley chart. It is defined for every w in R^3.
func CayleyInv(w Vec3) Mat3 {
    s := Hat(w)
    inv, _ := Inverse(Add(Identity(), 1, s))
    return Mul(Add(Identity(), -1, s), inv)
}

// Dist returns the largest entry of |a - b|.
func Dist(a, b Mat3) float64 {
    d := 0.0
    for i := 0; i < 3; i++ {
        for j := 0; j < 3; j++ {
            d = math.Max(d, math.Abs(a[i][j]-b[i][j]))
        }
    }
    return d
}
```

::: check chk:smf-rotations
1. Trova l'angolo e l'asse della rotazione $A = \begin{pmatrix} 0 & 0 & 1 \\ 1 & 0 & 0 \\ 0 & 1 & 0 \end{pmatrix}$.
2. Quale punto della palla di raggio $\pi$ è la rotazione $\mathrm{diag}(-1, -1, 1)$?
3. Trova il vettore di Cayley della rotazione di $\pi/2$ attorno all'asse $x$.
:::
