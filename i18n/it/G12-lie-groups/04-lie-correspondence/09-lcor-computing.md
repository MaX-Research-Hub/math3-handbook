---
title: Calcolo di un sollevamento
source: content/G12-lie-groups/04-lie-correspondence/09-lcor-computing.md
source_hash: "3947f498"
translator: agent
reviewed_by: ""
---

Un computer ha un cammino solo in un numero finito di punti. Lo solleviamo passo per passo, e ogni passo deve essere abbastanza piccolo. Il pacchetto è `examples/G12/lifting`.

## Il sollevamento di un cammino di rotazioni

Una rotazione di angolo minore di $180°$ ha $\operatorname{tr} A > -1$. Sull'insieme aperto $U$ di queste rotazioni sia $\sigma(A) = (a, b, c, d)$ il quaternione unitario dell'@eq:lgp-section, con
$$ a = \tfrac12\sqrt{1 + \operatorname{tr} A} , \qquad (b, c, d) = \frac{1}{4a}(A_{32} - A_{23}, \; A_{13} - A_{31}, \; A_{21} - A_{12}) . $$ {#eq:lcor-section}
È quello dei due quaternioni sopra $A$ con parte reale positiva.

::: algorithm alg:lcor-lift (Sollevamento di un cammino di rotazioni)
In ingresso: rotazioni $A_0 = I, A_1, \dots, A_m$ tali che ogni $A_{k-1}^TA_k$ abbia traccia maggiore di $-1$.
In uscita: quaternioni unitari $q_0, \dots, q_m$ con $\rho(q_k) = A_k$.

1. Poni $q_0 = 1$.
2. Per $k = 1, \dots, m$ calcola $s = \sigma(A_{k-1}^TA_k)$ e poni $q_k = q_{k-1}s$.
3. Restituisci $q_0, \dots, q_m$.
:::

::: proposition prop:lcor-lift-correct (L'algoritmo dà il sollevamento) {lean="none: the statement uses the covering map from SU(2) onto SO(3), which this library has not defined yet"}
Sia $A \colon [0, 1] \to SO(3)$ un cammino continuo con $A(0) = I$, e sia $\tilde A$ il suo sollevamento a $SU(2)$ da $1$. Sia $0 = t_0 < \dots < t_m = 1$ una suddivisione tale che $\operatorname{tr}(A(t_{k-1})^TA(t)) > -1$ per $t_{k-1} \le t \le t_k$ e per ogni $k$. Allora l'@alg:lcor-lift con $A_k = A(t_k)$ dà $q_k = \tilde A(t_k)$. Per ogni cammino esiste una suddivisione di questo tipo.
:::

::: proof
Supponi che $q_{k-1} = \tilde A(t_{k-1})$. Su $[t_{k-1}, t_k]$ il cammino $q_{k-1}\sigma(A(t_{k-1})^TA(t))$ è continuo, parte da $q_{k-1}$ e $\rho$ lo manda in $A(t_{k-1})A(t_{k-1})^TA(t) = A(t)$. Quindi lì coincide con $\tilde A$, perché i sollevamenti sono unici (@prop:covr-unique-lift). La funzione $(s, t) \mapsto \operatorname{tr}(A(s)^TA(t))$ è uniformemente continua e vale $3$ per $s = t$. Quindi tutti passi abbastanza piccoli sono ammissibili.
:::

```go file=examples/G12/lifting/lifting.go region=lift
// Section returns the unit quaternion with positive real part over a rotation by less than 180 degrees.
func Section(m Mat3) (Quat, error) {
    t := 1 + m[0][0] + m[1][1] + m[2][2]
    if t < 1e-12 {
        return Quat{}, errStep
    }
    a := math.Sqrt(t) / 2
    return Quat{a, (m[2][1] - m[1][2]) / (4 * a), (m[0][2] - m[2][0]) / (4 * a), (m[1][0] - m[0][1]) / (4 * a)}, nil
}

// Lift returns the lift of a path of rotations that starts at the identity.
func Lift(path []Mat3) ([]Quat, error) {
    q := []Quat{{1, 0, 0, 0}}
    for k := 1; k < len(path); k++ {
        s, err := Section(TransposeMul(path[k-1], path[k]))
        if err != nil {
            return nil, err
        }
        q = append(q, QuatMul(q[k-1], s))
    }
    return q, nil
}
```

::: example ex:lcor-lift-turns (Un giro e due giri)
Prendi le rotazioni attorno all'asse $\mathbf{e}_3$ in passi di $30°$. Ogni passo dà $s = \cos 15° + \sin 15° \, k \approx 0.9659 + 0.2588k$. Da $0°$ a $360°$ ci sono $12$ passi, e $q_{12} = s^{12} = \cos 180° + \sin 180° \, k = -1$. Quindi il sollevamento è un cammino da $1$ a $-1$. Da $0°$ a $720°$ ci sono $24$ passi, e $q_{24} = 1$: il sollevamento è chiuso.
:::

::: pitfall pit:lcor-coarse (Passi troppo lunghi)
L'algoritmo non riesce a vedere un passo troppo lungo. Prendi un giro in due passi di $180°$: allora $\operatorname{tr} = -1$ e $\sigma$ non è definito. Prendi un giro di $450°$ in un solo passo: l'algoritmo vede un giro di $90°$ e dà $\cos 45° + \sin 45° \, k$. Il sollevamento termina in $\cos 225° + \sin 225° \, k$, che è l'opposto.
:::

## Il numero di avvolgimento in $SL(2, \mathbb{R})$

Sia $g = \begin{pmatrix} a & b \\ c & d \end{pmatrix} \in SL(2, \mathbb{R})$ e sia $g = R(\theta)P$ con $P$ simmetrica e definita positiva. Per $P = \begin{pmatrix} x & y \\ y & z \end{pmatrix}$ una moltiplicazione dà
$$ a + d = (x + z)\cos\theta , \qquad c - b = (x + z)\sin\theta . $$ {#eq:lcor-polar-angle}
Poiché $x + z > 0$, l'angolo $\theta$ del fattore polare è l'angolo del vettore $(a + d, c - b)$, che non è mai $0$. Un cammino chiuso $\gamma$ in $SL(2, \mathbb{R})$ dà allora un cammino chiuso nel piano privato dell'origine. Sia $w(\gamma)$ il [[winding-number|numero di avvolgimento]] di questo cammino attorno all'origine.

Per il @thm:gsub-polar e il @cor:gsub-components, $[\gamma] \mapsto w(\gamma)$ è l'isomorfismo $\pi_1(SL(2, \mathbb{R})) \cong \mathbb{Z}$ che manda il cammino delle rotazioni da $0$ a $2\pi$ in $1$. Quindi due cammini chiusi in $I$ si possono deformare l'uno nell'altro in $SL(2, \mathbb{R})$ esattamente quando hanno lo stesso numero di avvolgimento. Per la @prop:lcor-pi1-abelian
$$ w(t \mapsto \gamma(t)\delta(t)) = w(\gamma) + w(\delta) . $$ {#eq:lcor-winding-sum}

::: algorithm alg:lcor-winding (Numero di avvolgimento di un cammino chiuso)
In ingresso: matrici $g_0, g_1, \dots, g_m = g_0$ in $SL(2, \mathbb{R})$, tali che l'angolo $\theta$ cambi di meno di $\pi$ da ognuna alla successiva.
In uscita: il numero di avvolgimento.

1. Per ogni $k$ calcola $z_k = (a + d) + i(c - b)$ dagli elementi di $g_k$.
2. Sia $\delta_k$ il ragionamento di $z_k\bar z_{k-1}$ in $(-\pi, \pi)$.
3. Restituisci $(\delta_1 + \dots + \delta_m)/(2\pi)$.
:::

```go file=examples/G12/lifting/lifting.go region=winding
// Winding returns the winding number of a closed path in SL(2, R).
func Winding(path []Mat2) (int, error) {
    sum, prev := 0.0, complex(0, 0)
    for k, g := range path {
        z := complex(g.A+g.D, g.C-g.B)
        if k > 0 {
            sum += cmplx.Phase(z * cmplx.Conj(prev))
        }
        prev = z
    }
    w := sum / (2 * math.Pi)
    if math.Abs(w-math.Round(w)) > 1e-6 {
        return 0, errors.New("lifting: the path is not closed")
    }
    return int(math.Round(w)), nil
}
```

::: example ex:lcor-winding (Un cammino con due fattori)
Sia $D = \operatorname{diag}(3, \frac13)$ e $\gamma(t) = R(4\pi t) \, D R(-2\pi t)D^{-1}$ per $0 \le t \le 1$. Il secondo fattore si può deformare in $R(-2\pi t)$, se spostiamo $D$ in $I$ attraverso $\operatorname{diag}(s, 1/s)$. Quindi l'@eq:lcor-winding-sum dà $w(\gamma) = 2 - 1 = 1$. La @fig:lcor-winding mostra il cammino. L'algoritmo con $24$ passi dà $1$ anch'esso.
:::

::: figure fig:lcor-winding {fig=g12-lcor-winding width=1.0}
(a) I punti $\frac12(a + d, c - b)$ per il cammino chiuso dell'@ex:lcor-winding. Restano all'esterno del disco aperto unitario, perché $(a + d)^2 + (c - b)^2 = (a - d)^2 + (b + c)^2 + 4$. (b) L'angolo $\theta$ lungo il cammino, sollevato a $\mathbb{R}$. Va da $0$ a $2\pi$, quindi il numero di avvolgimento è $1$, benché l'angolo prima decresca.
:::

::: check chk:lcor-computing
1. Un cammino di rotazioni va da $0°$ a $1080°$ attorno a un asse. Dove termina il suo sollevamento?
2. Trova l'angolo $\theta$ del fattore polare di $\begin{pmatrix} 1 & 2 \\ 0 & 1 \end{pmatrix}$.
3. Sia $\gamma$ un cammino chiuso in $SL(2, \mathbb{R})$ composto di matrici simmetriche definite positive. Qual è il suo numero di avvolgimento?
:::
