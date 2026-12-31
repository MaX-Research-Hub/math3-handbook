---
title: Calcolo
source: content/G12-lie-groups/06-representations-su2/09-sutw-computing.md
source_hash: "ae725faa"
translator: agent
reviewed_by: ""
---

## Matrici di Wigner

Nell'@eq:sutw-wigner-formula i termini hanno tutti e due i segni e per $m$ grande sono molto più grandi della somma. Per $m = 40$ e $\beta = 90^\circ$ l'elemento centrale è $P_{20}(0) \approx 0.176$, ma il termine più grande della sua somma è $\binom{20}{10}^2/2^{20} \approx 32553$. Quindi si perdono cifre. Una ricorsione sul grado evita il problema.

::: proposition prop:sutw-recursion (Dal grado $m - 1$ al grado $m$) {lean="none: the statement uses the representations V_m of SU(2), which this library has not defined yet"}
Per $m \ge 1$ l'applicazione lineare $W \colon V_m \to V_{m-1} \otimes V_1$ data da
$$ Wp_k = \sqrt{\tfrac{m-k}{m}} \; p_k \otimes p_0 + \sqrt{\tfrac km} \; p_{k-1} \otimes p_1 $$ {#eq:sutw-lift}
è una $G$-applicazione che conserva il prodotto scalare. Quindi $D^m(g) = W^*\big( D^{m-1}(g) \otimes g \big)W$.
:::

::: proof
Per l'@eq:sutw-basis $W$ è l'applicazione $p \mapsto \frac{1}{\sqrt m}\big( w_1\frac{\partial p}{\partial z_1} + w_2\frac{\partial p}{\partial z_2} \big)$ dai polinomi in $z$ ai polinomi in $z$ e $w$. Questa è la derivata di $p$ nella direzione $w$, quindi $W$ commuta con la sostituzione di $g^{-1}z$ e $g^{-1}w$. I vettori $Wp_k$ sono ortonormali, perché i quadrati dei due fattori hanno somma $1$. Quindi $W^*W = 1$ e $W^*(D^{m-1}(g) \otimes g)W = W^*WD^m(g) = D^m(g)$.
:::

::: algorithm alg:sutw-wigner-d (Matrice di Wigner per ricorsione)
In ingresso: $m \ge 0$ e $g$ con elementi $a$, $b$ come nell'@eq:sutw-element.
In uscita: $D^m(g)$.

1. Sia $D = (1)$, una matrice $1 \times 1$.
2. Per $n = 1, \dots, m$ sia $D'$ la matrice $(n+1) \times (n+1)$ nulla. Per ogni elemento $D_{jk}$ poni $x = D_{jk}/n$ e aggiungi
$$ \begin{aligned} & \sqrt{(n-j)(n-k)}\,ax \text{ a } D'_{j,k} , & & \sqrt{(n-j)(k+1)}\,bx \text{ a } D'_{j,k+1} , \\ & -\sqrt{(j+1)(n-k)}\,\bar bx \text{ a } D'_{j+1,k} , & & \sqrt{(j+1)(k+1)}\,\bar ax \text{ a } D'_{j+1,k+1} . \end{aligned} $$
Poi sostituisci $D$ con $D'$.
3. Restituisci $D$.
:::

```go file=examples/G12/su2/wigner.go region=wigner
func Wigner(m int, g Element) [][]complex128 {
    a, b := g.A, g.B
    d := [][]complex128{{1}}
    for n := 1; n <= m; n++ {
        e := make([][]complex128, n+1)
        for j := range e {
            e[j] = make([]complex128, n+1)
        }
        for j, row := range d {
            for k, x := range row {
                x /= complex(float64(n), 0)
                p, q := root(n-j), root(j+1)
                u, v := root(n-k), root(k+1)
                e[j][k] += p * u * a * x
                e[j][k+1] += p * v * b * x
                e[j+1][k] -= q * u * cmplx.Conj(b) * x
                e[j+1][k+1] += q * v * cmplx.Conj(a) * x
            }
        }
        d = e
    }
    return d
}
```

Il numero di operazioni è dell'ordine di $m^3$. Le applicazioni $W$, $W^*$ e $D^{n-1} \mapsto D^{n-1} \otimes g$ non aumentano le norme. Quindi un errore in un passaggio non viene amplificato dai passaggi successivi. Per $m = 40$ e la rotazione di $90^\circ$ gli elementi di $D^{\mathsf{T}}D - 1$ sono inferiori a $10^{-14}$, mentre la formula con la somma, con i fattoriali calcolati dal logaritmo della funzione gamma, ha un errore superiore a $10^{-10}$.

## Coefficienti di un prodotto tensoriale

Qui $a$ e $b$ sono gradi. Sia $M = a + b - 2r$ con $0 \le r \le \min(a, b)$. Il sottospazio $V_M$ di $V_a \otimes V_b$ ha una base ortonormale $q_0, \dots, q_M$ che $E$ e $F$ trasformano come nell'@eq:sutw-ladder. A causa dei pesi, solo i prodotti $p_i \otimes p_k$ con $i + k = j + r$ compaiono in $q_j$. Il vettore $q_0 = \sum_i c_i \, p_i \otimes p_{r-i}$ soddisfa $Eq_0 = 0$ e per l'@eq:sutw-ladder questo significa
$$ \sqrt{(i+1)(a-i)} \; c_{i+1} = -\sqrt{(r-i)(b-r+i+1)} \; c_i , \qquad 0 \le i < r . $$ {#eq:sutw-highest}
Quindi $q_0$ è unico a meno di un fattore. Scegli $c_0 > 0$.

::: algorithm alg:sutw-cg-coefficient (Coefficienti con gli operatori a scala)
In ingresso: $a$, $b$, $r$.
In uscita: i coefficienti di $q_0, \dots, q_M$.

1. Poni $c_0 = 1$, calcola $c_1, \dots, c_r$ dall'@eq:sutw-highest e dividi per la norma. Questo è $q_0$.
2. Per $j = 0, \dots, M - 1$ poni $q_{j+1} = Fq_j/\sqrt{(j+1)(M-j)}$, dove $F(p_i \otimes p_k) = Fp_i \otimes p_k + p_i \otimes Fp_k$.
:::

```go file=examples/G12/su2/couple.go region=couple
func Couple(a, b, r int) [][]float64 {
    // step is the factor in F p_i = step(m, i) p_{i+1}.
    step := func(m, i int) float64 { return math.Sqrt(float64((i + 1) * (m - i))) }
    m := a + b - 2*r
    c := make([][]float64, m+1)
    for j := range c {
        c[j] = make([]float64, a+1)
    }
    c[0][0] = 1
    norm := 1.0
    for i := range r {
        c[0][i+1] = -c[0][i] * step(b, r-i-1) / step(a, i)
        norm += c[0][i+1] * c[0][i+1]
    }
    for i := range r + 1 {
        c[0][i] /= math.Sqrt(norm)
    }
    for j := range m {
        for i, x := range c[j] {
            k := j + r - i
            if k < 0 || k > b {
                continue
            }
            if i < a {
                c[j+1][i+1] += x * step(a, i) / step(m, j)
            }
            if k < b {
                c[j+1][i] += x * step(b, k) / step(m, j)
            }
        }
    }
    return c
}
```

Per $a = b = 1$ questo dà $1$ e $\frac{1}{\sqrt2}$ come nell'@ex:sutw-one-one. Per $a = 2$, $b = 1$, $r = 1$ ottieni $q_0 = \sqrt{\frac23}\,p_0 \otimes p_1 - \frac{1}{\sqrt3}\,p_1 \otimes p_0$. Per $a, b \le 6$ i vettori $q_j$ sono ortonormali entro $10^{-14}$. Una scala lunga perde cifre: per $a = b = 20$ l'errore è circa $10^{-9}$. L'@exr:sutw-coefficients contiene una formula chiusa.

::: check chk:sutw-computing
1. Esegui il passaggio 2 dell'@alg:sutw-wigner-d per $n = 1$. Quanto vale $D^1(g)$?
2. Trova $q_0$ per $a = b = 2$ e $r = 2$.
3. Quale test mostra che una tabella di coefficienti per $V_a \otimes V_b$ è completa e ortonormale?
:::
