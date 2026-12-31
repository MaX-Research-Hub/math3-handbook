---
title: Le relazioni bilineari
source: content/G6-riemann-surfaces/07-abel-jacobi/03-ajac-bilinear.md
source_hash: "45841a09"
translator: agent
reviewed_by: ""
---

Questa sezione calcola $\int_X \theta \wedge \eta$ a partire dai periodi di $\theta$ ed $\eta$. Per i differenziali olomorfi il risultato è un'equazione e una disuguaglianza tra periodi, che portano alla matrice dei periodi.

## La formula

Sia $X$ una superficie di Riemann compatta di genere $g$ con una base canonica di omologia $a_1, b_1, \dots, a_g, b_g$. Per una $1$-forma chiusa $\theta$ poni $A_i(\theta) = \int_{a_i} \theta$ e $B_i(\theta) = \int_{b_i} \theta$. Questi sono gli *A-periodi* e i *B-periodi* di $\theta$.

::: theorem thm:ajac-bilinear (Relazioni bilineari di Riemann) {lean="none: the proof integrates differentials over a canonical basis and uses the theorem of Stokes on the cut surface, and Mathlib has no differential forms on a manifold"}
1. Per $1$-forme complesse chiuse $\theta$ ed $\eta$ su $X$,
$$ \int_X \theta \wedge \eta = \sum_{i=1}^g \big( A_i(\theta) B_i(\eta) - B_i(\theta) A_i(\eta) \big) . $$ {#eq:ajac-bilinear}
2. Per $\omega, \omega' \in \Omega(X)$ la somma $\sum_i \big( A_i(\omega) B_i(\omega') - B_i(\omega) A_i(\omega') \big)$ è $0$.
3. Per $\omega \in \Omega(X)$ con $\omega \neq 0$,
$$ \operatorname{Im} \sum_{i=1}^g \overline{A_i(\omega)} \, B_i(\omega) = \frac{i}{2} \int_X \omega \wedge \bar\omega > 0 . $$ {#eq:ajac-positivity}
:::

::: proof
1. Siano $\eta_c$ le forme dell'@eq:ajac-dual-form, e poni $\theta' = \sum_j \big( A_j(\theta) \, \eta_{b_j} - B_j(\theta) \, \eta_{a_j} \big)$. Il periodo di $\eta_c$ lungo $a$ è $a \cdot c$. Quindi l'@eq:ajac-canonical-table dà $\int_{a_i} \theta' = A_i(\theta)$ e $\int_{b_i} \theta' = - B_i(\theta) \, (b_i \cdot a_i) = B_i(\theta)$. Le forme $\theta$ e $\theta'$ hanno gli stessi periodi, quindi $\theta - \theta' = dF$ con una funzione liscia $F$ (@thm:sdf-period-map). Per il teorema di Stokes $\int_X dF \wedge \eta = \int_X d(F \eta) = 0$. Quindi
$$ \int_X \theta \wedge \eta = \sum_j \Big( A_j(\theta) \int_X \eta_{b_j} \wedge \eta - B_j(\theta) \int_X \eta_{a_j} \wedge \eta \Big) , $$
e per l'@eq:ajac-dual-form i due integrali a destra sono $B_j(\eta)$ e $A_j(\eta)$.

2. In una carta $\omega \wedge \omega' = f f' \, dz \wedge dz = 0$.

3. I periodi di $\bar\omega$ sono i coniugati di quelli di $\omega$. Quindi la parte 1 dà $\int_X \omega \wedge \bar\omega = \sum_i (A_i \bar B_i - B_i \bar A_i) = - 2i \operatorname{Im} \sum_i \bar A_i B_i$, con $A_i = A_i(\omega)$ e $B_i = B_i(\omega)$. Moltiplica per $\frac{i}{2}$. Il risultato è positivo per il @thm:sdf-positivity.
:::

Le parti 2 e 3 sono le **relazioni bilineari di Riemann**. Sul toro $\mathbb{C}/(\mathbb{Z} + i \mathbb{Z})$ con i cicli $a$ e $b$ della Sezione 7.2, prendi $\theta = dx$ ed $\eta = dy$. Allora $\int_X dx \wedge dy = 1$, $A(\theta) = B(\eta) = 1$ e $B(\theta) = A(\eta) = 0$, il che conferma il segno nell'@eq:ajac-bilinear.

## L'idea della superficie tagliata

Riemann trovò la formula aprendo la superficie con un taglio. Supponi che i cicli $a_i, b_i$ siano curve lisce a tratti su $X$ che la tagliano in un poligono $P$ con $4g$ lati, come nella @fig:ajac-cut-open. È semplicemente connesso, quindi $\theta = dF$ su $P$, e $\int_X \theta \wedge \eta = \int_{\partial P} F \eta$ per il teorema di Stokes.

I valori di $F$ nei punti incollati di $a_i$ e $a_i^{-1}$ differiscono di $B_i(\theta)$, e nei punti incollati di $b_i$ e $b_i^{-1}$ di $- A_i(\theta)$. Quindi questi quattro lati danno $A_i(\theta) B_i(\eta) - B_i(\theta) A_i(\eta)$, e la somma su $i$ è l'@eq:ajac-bilinear. L'@exr:ajac-cut-open sviluppa i dettagli.

Questo argomento ha bisogno di curve lisce, e l'omeomorfismo di $X$ con il poligono è solo continuo. La nostra dimostrazione usa solo le classi di omologia dei cicli.

::: figure fig:ajac-cut-open {fig=g6-ajac-cut-open width=0.62}
Una parte del bordo della superficie tagliata $P$, con i lati $a_i$, $b_i$, $a_i^{-1}$, $b_i^{-1}$. I punti $x$ e $x'$ sono lo stesso punto di $X$, così come $y$ e $y'$. La funzione $F$ con $dF = \theta$ cresce di $B_i(\theta)$ da $x$ a $x'$ e di $- A_i(\theta)$ da $y$ a $y'$.
:::

## La matrice dei periodi

::: proposition prop:ajac-normalized (Base normalizzata) {lean="none: the proof uses the bilinear relations of Riemann, which Mathlib does not have"}
L'applicazione $\Omega(X) \to \mathbb{C}^g$, $\omega \mapsto (A_1(\omega), \dots, A_g(\omega))$, è un isomorfismo. Quindi $\Omega(X)$ ha esattamente una base $\omega_1, \dots, \omega_g$ con
$$ A_k(\omega_j) = \int_{a_k} \omega_j = \delta_{kj} . $$ {#eq:ajac-normalized}
:::

::: proof
Se tutti gli $A_i(\omega)$ sono $0$, il primo membro dell'@eq:ajac-positivity è $0$, quindi $\omega = 0$. Quindi l'applicazione è iniettiva, e tutti e due gli spazi hanno dimensione $g$ (@thm:hodg-dimension).
:::

::: definition def:ajac-period-matrix (Matrice dei periodi) {lean="none: the definition uses the periods of holomorphic differentials over a canonical basis, which Mathlib does not have"}
Sia $\omega_1, \dots, \omega_g$ la base normalizzata @eq:ajac-normalized per una base canonica di omologia di $X$. La **matrice dei periodi** di $X$ per questa base di omologia è la matrice $g \times g$ $Z$ con elementi $Z_{kj} = B_k(\omega_j) = \int_{b_k} \omega_j$.
:::

Il primo indice è il ciclo, il secondo è il differenziale. In pratica si parte da una base qualsiasi $\omega'_1, \dots, \omega'_g$ di $\Omega(X)$ e si calcolano le matrici $\mathcal{A} = (A_k(\omega'_j))$ e $\mathcal{B} = (B_k(\omega'_j))$. Se $\omega_j = \sum_i \omega'_i M_{ij}$ è la base normalizzata, allora $\mathcal{A} M = I$, quindi $M = \mathcal{A}^{-1}$ e $Z = \mathcal{B} \mathcal{A}^{-1}$.

::: proposition prop:ajac-symmetric (Simmetria) {lean="none: the proof uses the bilinear relations of Riemann, which Mathlib does not have"}
La matrice dei periodi è simmetrica, $Z_{kj} = Z_{jk}$.
:::

::: proof
La parte 2 del @thm:ajac-bilinear per $\omega_k$ e $\omega_j$ dice $0 = \sum_i (\delta_{ik} Z_{ij} - Z_{ik} \delta_{ij}) = Z_{kj} - Z_{jk}$.
:::

::: proposition prop:ajac-positive (Parte immaginaria positiva) {lean="none: the proof uses the bilinear relations of Riemann, which Mathlib does not have"}
La matrice reale simmetrica $\operatorname{Im} Z$ è definita positiva.
:::

::: proof
Sia $t \in \mathbb{R}^g$ con $t \neq 0$, e $\omega = \sum_j t_j \omega_j \neq 0$. Allora $A_k(\omega) = t_k$ e $B_k(\omega) = \sum_j Z_{kj} t_j$. Per l'@eq:ajac-positivity, $0 < \operatorname{Im} \sum_{k, j} t_k Z_{kj} t_j = t^{\mathsf T} (\operatorname{Im} Z) \, t$.
:::

Per $g = 1$ la matrice è un numero $\tau$ con $\operatorname{Im} \tau > 0$. Dipende dalla base di omologia. Se $a' = pa + qb$ e $b' = ra + sb$ con $ps - qr = 1$, allora i periodi di $\omega_1$ lungo $a'$ e $b'$ sono $p + q\tau$ e $r + s\tau$, quindi
$$ \tau' = \frac{s \tau + r}{q \tau + p} . $$ {#eq:ajac-change}
Questa è l'azione di $\operatorname{SL}_2(\mathbb{Z})$ sul semipiano superiore.

::: example ex:ajac-fifth-periods (La matrice dei periodi di $y^2 = x^5 - 1$)
Sia $\zeta = e^{2\pi i/5}$, e prendi $\omega'_1 = dx/y$, $\omega'_2 = x \, dx/y$ e le curve $c_1, \dots, c_4$ della @fig:ajac-hyperelliptic-basis. L'automorfismo $\rho(x, y) = (\zeta x, y)$ soddisfa $\rho^* \omega'_j = \zeta^j \omega'_j$. Manda $c_k$ in una curva sul segmento successivo, quindi in $\pm c_{k+1}$. Conserva i numeri di intersezione. Sia $\varepsilon = c_1 \cdot \rho(c_1) = \pm 1$. Allora $c_{k+1} = \varepsilon \rho(c_k)$ per $k = 1, 2, 3$ è una scelta con $c_k \cdot c_{k+1} = 1$. Con $P_j = \int_{c_1} \omega'_j$ e $t_j = \varepsilon \zeta^j$ ottieni $\int_{c_k} \omega'_j = t_j^{k-1} P_j$, quindi per $a_1 = c_1$, $b_1 = c_2$, $a_2 = c_1 + c_3$ e $b_2 = c_4$
$$ \mathcal{A} = \begin{pmatrix} P_1 & P_2 \\ (1 + t_1^2) P_1 & (1 + t_2^2) P_2 \end{pmatrix} , \qquad \mathcal{B} = \begin{pmatrix} t_1 P_1 & t_2 P_2 \\ t_1^3 P_1 & t_2^3 P_2 \end{pmatrix} . $$ {#eq:ajac-fifth-ab}
La positività @eq:ajac-positivity per $\omega'_1$ è $|P_1|^2 \operatorname{Im}(2 t_1 + t_1^3) > 0$, e $\operatorname{Im}(2\zeta + \zeta^3) = 2 \sin 72^\circ - \sin 36^\circ > 0$. Quindi $P_1 \neq 0$ e $\varepsilon = 1$. Anche $P_2 \neq 0$, poiché $\mathcal{A}$ è invertibile per la @prop:ajac-normalized. In $Z = \mathcal{B} \mathcal{A}^{-1}$ i numeri $P_j$ si cancellano, e
$$ Z = \begin{pmatrix} 2i \sin 36^\circ & \dfrac{1}{\zeta + \zeta^2} \\[2ex] \dfrac{1}{\zeta + \zeta^2} & - \zeta^4 \end{pmatrix} \approx \begin{pmatrix} 1.17557 \, i & -0.19098 - 0.58779 \, i \\ -0.19098 - 0.58779 \, i & -0.30902 + 0.95106 \, i \end{pmatrix} . $$ {#eq:ajac-fifth-matrix}
È simmetrica. La parte immaginaria ha traccia positiva $2.12663$ e determinante $0.77254$, quindi è definita positiva.
:::

## Calcolo dei periodi

Sulla curva $c_k$ dell'@eq:ajac-circle si ha $dx = - r_k \sin \varphi \, d\varphi$, quindi il fattore $\sin \varphi$ si cancella e
$$ \int_{c_k} \frac{x^{j-1} \, dx}{y} = i \int_0^{2\pi} \frac{x^{j-1}}{s_k(x)} \, d\varphi , \qquad x = m_k + r_k \cos \varphi . $$ {#eq:ajac-circle-period}
La funzione integranda è una funzione olomorfa di $w = e^{i \varphi}$ in una corona circolare attorno alla circonferenza unitaria. Per queste funzioni la regola dei trapezi con $n$ passi uguali ha un errore che decresce geometricamente in $n$.

::: algorithm alg:ajac-periods (Matrice dei periodi di $y^2 = h(x)$) {lean="none: the proof that the method is correct needs error bounds for the quadrature along the cycles, which Mathlib does not have"}
In ingresso: le radici distinte $e_1, \dots, e_N$ di $h$, con $N = 2g + 1$ o $2g + 2$, numerate come nella Sezione 7.2, e un numero pari $n$ di nodi. È abbastanza grande perché la scelta nel passo 1 segua la radice continua $s_k$.

In uscita: le matrici $\mathcal{A}$ e $\mathcal{B}$ per i differenziali $x^{j-1} dx/y$, e $Z$.

1. Per $k = 1, \dots, 2g$ calcola $x_\nu = m_k + r_k \cos(2\pi\nu/n)$ per $0 \leq \nu < n$, e le radici quadrate $s_\nu$ di $q_k(x_\nu)$. Per $s_\nu$ con $\nu \geq 1$ prendi la radice più vicina a $s_{\nu - 1}$.
2. Se $k \geq 2$, calcola $u$ dalla curva $c_{k-1}$ e $v$ dalla curva $c_k$ con l'@eq:ajac-directions. Se $\operatorname{Im}(\bar u v) < 0$, cambia il segno di tutti gli $s_\nu$.
3. Poni $C_{kj} = \frac{2 \pi i}{n} \sum_\nu x_\nu^{j-1}/s_\nu$ per $1 \leq j \leq g$.
4. La riga $i$ di $\mathcal{A}$ è la somma delle righe $1, 3, \dots, 2i - 1$ di $C$, e la riga $i$ di $\mathcal{B}$ è la riga $2i$ di $C$.
5. Restituisci $\mathcal{A}$, $\mathcal{B}$ e $Z = \mathcal{B} \mathcal{A}^{-1}$.
:::

La funzione `Circles` del pacchetto `periodmatrix` fa i passi da 1 a 3, con $s_0$ alla radice $e_{k+1}$ e $s_{n/2}$ alla radice $e_k$.

```go file=examples/G6/periodmatrix/periodmatrix.go region=circles
// Circles carries out steps 1 to 3 of the algorithm for y^2 = h(x). The
// slice e holds the 2g+1 or 2g+2 distinct roots of h, in the order of the
// text. Row k of the result holds the integrals of x^j dx/y, 0 <= j < g,
// along the curve over the segment from e[k] to e[k+1]. The signs are such
// that neighbours have the intersection number +1. The number n is even.
func Circles(e []complex128, n int) [][]complex128 {
    g := (len(e) - 1) / 2
    c := make([][]complex128, 2*g)
    var u complex128 // direction of the last curve at its end e[k]
    for k := range c {
        m, r := (e[k]+e[k+1])/2, (e[k+1]-e[k])/2
        x, s := make([]complex128, n), make([]complex128, n)
        for i := range x {
            x[i] = m + r*complex(math.Cos(2*math.Pi*float64(i)/float64(n)), 0)
            q := complex(1, 0)
            for l, root := range e {
                if l != k && l != k+1 {
                    q *= x[i] - root
                }
            }
            s[i] = cmplx.Sqrt(q)
            if i > 0 && cmplx.Abs(s[i]-s[i-1]) > cmplx.Abs(s[i]+s[i-1]) {
                s[i] = -s[i]
            }
        }
        sign := complex(1, 0)
        v := -1i * r * s[n/2]
        if k > 0 && imag(cmplx.Conj(u)*v) < 0 {
            sign = -1
        }
        u = sign * 1i * r * s[0]
        c[k] = make([]complex128, g)
        for i := range x {
            term := sign * complex(0, 2*math.Pi/float64(n)) / s[i]
            for j := range c[k] {
                c[k][j] += term
                term *= x[i]
            }
        }
    }
    return c
}
```

Per $y^2 = x^3 - x$ con le radici $-1, 0, 1$ il programma trova i periodi $5.24411510\ldots$ e $5.24411510\ldots \, i$ dell'@eq:sdf-agm-period, quindi $Z = i$. Per $y^2 = x^5 - 1$ coincide con l'@eq:ajac-fifth-matrix a $10^{-12}$.

::: check chk:ajac-bilinear
1. Verifica l'@eq:ajac-bilinear su $\mathbb{C}/(\mathbb{Z} + \tau\mathbb{Z})$ per $\theta = dz$ ed $\eta = d\bar z$, con i cicli $a = [0, 1]$ e $b = [0, \tau]$.
2. Un $\omega \in \Omega(X)$ non nullo può avere solo periodi reali? Tutti i suoi A-periodi possono essere reali?
3. Un programma restituisce $Z = \left( \begin{smallmatrix} i & 2 \\ 2 & -i \end{smallmatrix} \right)$. Dimostra che questa non è una matrice dei periodi.
:::
