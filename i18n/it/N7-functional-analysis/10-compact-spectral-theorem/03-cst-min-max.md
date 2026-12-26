---
title: Il principio min-max
source: content/N7-functional-analysis/10-compact-spectral-theorem/03-cst-min-max.md
source_hash: "0137e06d"
translator: agent
reviewed_by: ""
---

Per una matrice simmetrica l'autovalore massimo è il massimo del [[rayleigh-quotient|quoziente di Rayleigh]] (@thm:rayleigh), e il teorema di Courant e Fischer dà ogni autovalore come massimo di minimi (@thm:man-courant-fischer). Entrambi i fatti valgono per gli autovalori positivi di un operatore compatto autoaggiunto, e danno minorazioni a partire da funzioni di prova.

In questa sezione $T \in B(H)$ è compatto e autoaggiunto, e il suo quoziente di Rayleigh è
$$ R_T(x) = \frac{\langle x, T x \rangle}{\langle x, x \rangle} , \qquad x \ne 0 . $$
È reale. Elenca gli autovalori positivi di $T$ in ordine decrescente, ciascuno tante volte quanta è la dimensione del suo autospazio, come $\mu_1^+ \ge \mu_2^+ \ge \cdots > 0$, con autovettori ortonormali $e_1^+, e_2^+, \ldots$. Compaiono tra i $\mu_n$ del @thm:cst-spectral. Per $K$ tutti gli autovalori sono positivi, e $\mu_n^+ = \mu_n = 1/(n^2 \pi^2)$.

## L'autovalore massimo

::: proposition prop:cst-rayleigh-bound (Il quoziente di Rayleigh e l'autovalore massimo)
Sia $T \in B(H)$ compatto e autoaggiunto, e supponi che $T$ abbia un autovalore positivo. Allora $R_T(x) \le \mu_1^+$ per ogni $x \ne 0$, con uguaglianza quando $x$ è un autovettore relativo a $\mu_1^+$. Quindi $\mu_1^+$ è il massimo di $R_T$.
:::

::: proof
Sia $x \ne 0$. Per l'@eq:cst-expansion, $\langle x, T x \rangle = \sum_n \mu_n |\langle e_n, x \rangle|^2$. Elimina i termini con $\mu_n < 0$ e maggiora ogni $\mu_n > 0$ con $\mu_1^+$. Allora la disuguaglianza di Bessel dà $\langle x, T x \rangle \le \mu_1^+ \sum_n |\langle e_n, x \rangle|^2 \le \mu_1^+ \lVert x \rVert^2$. Per $T x = \mu_1^+ x$ il quoziente è $\mu_1^+$.
:::

::: lean prop:cst-rayleigh-bound
:::

Così ogni vettore di prova dà una minorazione per $\mu_1^+$. Per $K$ prendi $f(x) = x (1 - x)$. Allora $K f$ risolve $-u'' = x - x^2$ con $u(0) = u(1) = 0$, quindi
$$ K f(x) = \frac{x - 2 x^3 + x^4}{12} , \qquad \langle f, f \rangle = \frac{1}{30} , \qquad \langle f, K f \rangle = \frac{17}{5040} . $$
Quindi $R_K(f) = 17/168 = 0.1011905$, mentre $\mu_1 = 1/\pi^2 = 0.1013212$. La minorazione è più bassa solo dello $0.13$ per cento, poiché $f$ è vicina all'autovettore $e_1 = \sqrt2 \sin(\pi x)$. La @fig:cst-rayleigh confronta le due funzioni.

::: figure fig:cst-rayleigh {fig=n7-cst-rayleigh width=0.6}
La funzione di prova $4 x (1 - x)$ (tratto pieno) e la prima autofunzione $\sin(\pi x)$ di $K$ (tratteggiata), riscalate in modo che coincidano in $x = \frac12$. Le due curve differiscono al più di $0.06$, e $4 x (1 - x)$ sta sopra $\sin(\pi x)$.
:::

## Il principio min-max

Il secondo autovalore è il massimo di $R_T$ sui vettori ortogonali a $e_1^+$, ma per usarlo devi conoscere $e_1^+$. La forma di Courant e Fischer non ha bisogno di autovettori.

::: theorem thm:cst-min-max (Il principio min-max)
Sia $T \in B(H)$ compatto e autoaggiunto, sia $n \ge 1$ e supponi che $T$ abbia almeno $n$ autovalori positivi, contati con la loro molteplicità. Allora
$$ \mu_n^+ = \max_{\dim E = n} \; \min_{x \in E, \, x \ne 0} R_T(x) , $$ {#eq:cst-min-max}
dove $E$ varia tra i sottospazi di $H$ di dimensione $n$. Il massimo è raggiunto sullo spazio generato da $e_1^+, \dots, e_n^+$.
:::

::: lean thm:cst-min-max
:::

L'@exr:cst-min-max-proof dà la dimostrazione, che segue quella del @thm:man-courant-fischer, con l'@eq:cst-expansion al posto della base di autovettori di $\mathbb{C}^n$. Il teorema è il **principio min-max per operatori compatti**. Applicato a $-T$ dà allo stesso modo gli autovalori negativi.

## Minorazioni di Rayleigh-Ritz

Restringi i sottospazi $E$ dell'@eq:cst-min-max ai sottospazi di uno spazio fissato $E_m$ di dimensione $m$. Il massimo può soltanto diminuire. Su $E_m$ il problema è quello di una matrice simmetrica $m \times m$, e il risultato è una minorazione per ciascuno dei primi $m$ autovalori.

::: algorithm alg:cst-rayleigh-ritz (Minorazioni di Rayleigh-Ritz)
Sia $\varphi_1, \dots, \varphi_m$ una base di $E_m$. Forma la matrice di Gramma $G_{ij} = \langle \varphi_i, \varphi_j \rangle$ e la matrice $A_{ij} = \langle \varphi_i, T \varphi_j \rangle$. Fattorizza $G = L L^{\mathsf T}$ con il metodo di Cholesky e trova gli autovalori $\rho_1 \ge \cdots \ge \rho_m$ della matrice simmetrica $C = L^{-1} A L^{-\mathsf T}$. Se $T$ ha almeno $j$ autovalori positivi e $\rho_j > 0$, allora $\rho_j \le \mu_j^+$.

```go file=examples/N7/compactspec/compactspec.go region=rayleigh-ritz
g := make([][]float64, m)
a := make([][]float64, m)
for i := range m {
    g[i] = make([]float64, m)
    a[i] = make([]float64, m)
    for j := range m {
        g[i][j] = integral(phi[i], phi[j])
        a[i][j] = integral(phi[i], applyK(phi[j]))
    }
}
l := cholesky(g)
c := lowerSolve(l, transpose(lowerSolve(l, a)))
vals, _ := Jacobi(c)
```
:::

La minorazione vale per questa ragione. Per $x = \sum_i c_i \varphi_i$ il quoziente di Rayleigh è $R_T(x) = c^{\mathsf T} A c / c^{\mathsf T} G c$ e posto $d = L^{\mathsf T} c$ eguaglia $d^{\mathsf T} C d / d^{\mathsf T} d$. Per il @thm:man-courant-fischer applicato a $C$, $\rho_j$ è il massimo del minimo di $R_T$ sui sottospazi di dimensione $j$ di $E_m$. Questi sono tra gli spazi dell'@eq:cst-min-max, quindi $\rho_j \le \mu_j^+$.

Per $K$ il programma usa i polinomi $\varphi_j = x^j (1 - x)$, $j = 1, \dots, m$. Allora $K \varphi_j$ è un polinomio, e gli elementi di $G$ e di $A$ sono integrali esatti di polinomi. Per $m = 1$ ritrovi la minorazione $17/168$. Per $m = 4$ il programma dà i valori seguenti.

| $j$ | $\rho_j$ per $m = 4$ | $\mu_j = 1/(j^2 \pi^2)$ |
|---|---|---|
| 1 | 0.101321135 | 0.101321184 |
| 2 | 0.025328922 | 0.025330296 |
| 3 | 0.010800077 | 0.011257909 |
| 4 | 0.005806609 | 0.006332574 |

Ogni $\rho_j$ sta sotto $\mu_j$. La prima minorazione ha sei cifre corrette (errore $5 \cdot 10^{-8}$), e le minorazioni peggiorano al crescere di $j$, poiché i polinomi di basso grado non possono seguire gli zeri di $\sin(j \pi x)$.

I autovalori di $C$ si ottengono con il metodo di Jacobi di A1 (@alg:jacobi-eigen).

::: algorithm alg:cst-jacobi (Metodo di Jacobi)
Per ogni coppia di indici $p < q$ con $b_{pq} \ne 0$, poni $\theta = (b_{qq} - b_{pp}) / (2 b_{pq})$, sia $t$ la radice di modulo minore dell'equazione $t^2 + 2 \theta t - 1 = 0$, e poni $c = 1/\sqrt{t^2 + 1}$ e $s = t c$. Sostituisci $B$ con $J^{\mathsf T} B J$ e $W$ con $W J$, dove $J$ è la rotazione di $c$ e $s$ nel piano delle coordinate $p$ e $q$, e $W$ parte dalla matrice identità. Ripeti i passaggi su tutte le coppie finché gli elementi fuori dalla diagonale non sono trascurabili.

```go file=examples/N7/compactspec/compactspec.go region=jacobi
theta := (b[q][q] - b[p][p]) / (2 * b[p][q])
t := 1 / (math.Abs(theta) + math.Sqrt(theta*theta+1))
if theta < 0 {
    t = -t
}
c := 1 / math.Sqrt(t*t+1)
s := t * c
rotate(b, v, p, q, c, s)
```
:::

::: check chk:cst-min-max
1. Calcola $R_K(f)$ per $f = 1$. È una minorazione per $1/\pi^2$, e quanto è buona?
2. Sia $T$ l'operatore diagonale $T x = (x_1, -x_2/2, x_3/3, -x_4/4, \ldots)$ su $\ell^2$, con $T e_k = (-1)^{k+1} e_k / k$. Trova $\mu_1^+$ e $\mu_2^+$.
3. Perché la minorazione di Rayleigh-Ritz $\rho_1$ non diminuisce mai quando $E_m$ cresce?
:::
