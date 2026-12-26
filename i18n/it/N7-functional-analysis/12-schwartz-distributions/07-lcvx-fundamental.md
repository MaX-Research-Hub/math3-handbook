---
title: Soluzioni fondamentali
source: content/N7-functional-analysis/12-schwartz-distributions/07-lcvx-fundamental.md
source_hash: "2a0bf820"
translator: agent
reviewed_by: ""
---

Sia $L = \sum_{|\alpha| \le k} a_\alpha \partial^\alpha$ un operatore differenziale su $\mathbb{R}^n$ a coefficienti costanti $a_\alpha \in \mathbb{C}$. Per risolvere $L u = f$ per molti termini noti $f$, basta risolvere l'equazione una volta, per $f = \delta$.

::: definition def:lcvx-fundamental (Soluzione fondamentale)
Una **soluzione fondamentale di un operatore differenziale** $L$ a coefficienti costanti su $\mathbb{R}^n$ è una distribuzione $E \in \mathcal{D}'(\mathbb{R}^n)$ tale che $L E = \delta$.
:::

::: lean def:lcvx-fundamental
:::

Per la @prop:lcvx-heaviside, $H$ è una soluzione fondamentale di $d/dx$, e $\frac12 |x|$ è una soluzione fondamentale di $d^2/dx^2$. Se $L h = 0$, allora $E + h$ è un'altra soluzione fondamentale, per esempio $\frac12 |x| + a x + b$ per $d^2/dx^2$.

## Il laplaciano nel piano e nello spazio

Sia $\Delta = \partial_1^2 + \dots + \partial_n^2$. Per una funzione radiale $e(r)$ con $r = |x|$, $\Delta e = e'' + e'/r$ nel piano e $e'' + 2 e'/r$ nello spazio. Quindi $\log |x|$ su $\mathbb{R}^2$ e $1/|x|$ su $\mathbb{R}^3$ sono armoniche lontano da $0$. Tutte e due sono localmente integrabili, poiché in coordinate polari $\int_0^1 r |\log r| \, dr$ e $\int_0^1 r^2 \, r^{-1} \, dr$ sono finiti. La delta viene dai termini di bordo in $0$ delle formule di Green e di Gauss. La @fig:lcvx-fundamental mostra le due funzioni.

::: figure fig:lcvx-fundamental {fig=n7-lcvx-fundamental width=0.95}
A sinistra: curve di livello di $E_2(x) = \frac{1}{2 \pi} \log |x|$ nel piano, circonferenze centrate in $0$. A destra: $E_2$ e $E_3(x) = -\frac{1}{4 \pi |x|}$ lungo una retta passante per $0$, per $|x| \le 2$. Tutte e due tendono a $-\infty$ in $0$, ed $E_3$ più in fretta.
:::

::: theorem thm:lcvx-fundamental-laplace (Soluzioni fondamentali del laplaciano) {lean="none: Mathlib has no Green formula for the region outside a ball"}
1. Su $\mathbb{R}^2$, $E_2(x) = \frac{1}{2 \pi} \log |x|$ soddisfa $\Delta E_2 = \delta$.
2. Su $\mathbb{R}^3$, $E_3(x) = - \frac{1}{4 \pi |x|}$ soddisfa $\Delta E_3 = \delta$.
:::

::: proof
Parte 1. Sia $\varphi$ con supporto in $B(0, R)$. Per la convergenza dominata,
$$ \langle \Delta E_2, \varphi \rangle = \int E_2 \, \Delta \varphi \, dx = \lim_{\varepsilon \to 0} \iint_{D_\varepsilon} E_2 \, \Delta \varphi \, dA , $$
dove $D_\varepsilon$ è la corona circolare $\varepsilon \le |x| \le R$. Poni $E = E_2$ e $x = (x_1, x_2)$, e sia
$$ P = - (E \, \partial_2 \varphi - \varphi \, \partial_2 E) , \qquad Q = E \, \partial_1 \varphi - \varphi \, \partial_1 E . $$
Allora $\partial_1 Q - \partial_2 P = E \Delta \varphi - \varphi \Delta E = E \Delta \varphi$ su $D_\varepsilon$. Applica il @thm:green-general, con la circonferenza esterna percorsa in senso antiorario e quella interna in senso orario. Sulla circonferenza esterna $\varphi$ e le sue derivate sono $0$. Sulla circonferenza $(\varepsilon \cos t, \varepsilon \sin t)$, $P \, dx_1 + Q \, dx_2 = (E \, \partial_r \varphi - \varphi \, \partial_r E) \, \varepsilon \, dt$, dove $\partial_r$ è la derivata lungo $x/|x|$. Quindi
$$ \iint_{D_\varepsilon} E \, \Delta \varphi \, dA = - \int_0^{2 \pi} \Big( \frac{\log \varepsilon}{2 \pi} \partial_r \varphi - \frac{\varphi}{2 \pi \varepsilon} \Big) \varepsilon \, dt . $$
La prima parte è al più $\varepsilon |\log \varepsilon| \sup |\nabla \varphi| \to 0$. La seconda parte è la media di $\varphi$ sulla circonferenza, che tende a $\varphi(0)$.

Parte 2. Sia $S_\varepsilon$ il guscio sferico $\varepsilon \le |x| \le R$ in $\mathbb{R}^3$, $E = E_3$, e $\mathbf{F} = E \nabla \varphi - \varphi \nabla E$. Allora $\operatorname{div} \mathbf{F} = E \Delta \varphi$ su $S_\varepsilon$, e per il @thm:gauss-general, $\iiint_{S_\varepsilon} E \Delta \varphi \, dV$ è il flusso di $\mathbf{F}$ uscente da $S_\varepsilon$. Sulla sfera interna la normale esterna è $- x/\varepsilon$, $E = -1/(4 \pi \varepsilon)$ e $\partial_r E = 1/(4 \pi \varepsilon^2)$. Quindi il flusso è
$$ \iint_{|x| = \varepsilon} \Big( \frac{1}{4 \pi \varepsilon} \partial_r \varphi + \frac{\varphi}{4 \pi \varepsilon^2} \Big) \, dS . $$
La prima parte è al più $\varepsilon \sup |\nabla \varphi|$, e la seconda parte è la media di $\varphi$ sulla sfera, che tende a $\varphi(0)$.
:::

A meno del segno, le costanti sono gli inversi della lunghezza della circonferenza unitaria e dell'area della sfera unitaria. L'@exr:lcvx-heat tratta l'operatore del calore.

## Convoluzione e soluzione di $L u = f$

Per $u \in \mathcal{D}'(\mathbb{R}^n)$ e $f \in C_c^\infty(\mathbb{R}^n)$, la convoluzione è la funzione
$$ (u * f)(x) = \langle u , f(x - \cdot) \rangle , $$
dove $f(x - \cdot)$ è la funzione test $y \mapsto f(x - y)$. Per $u = u_g$ è la convoluzione $g * f$ di N6, e $\delta * f = f$.

::: proposition prop:lcvx-solve (Soluzione di $L u = f$) {lean="none: Mathlib has no convolution of a distribution and a test function"}
Sia $u \in \mathcal{D}'(\mathbb{R}^n)$ e $f \in C_c^\infty(\mathbb{R}^n)$.

1. La funzione $u * f$ è liscia, e $\partial^\alpha (u * f) = u * \partial^\alpha f = (\partial^\alpha u) * f$.
2. Se $E$ è una soluzione fondamentale di $L$, allora $L (E * f) = f$.
:::

::: proof
Parte 1. Fissa $x$ e un vettore unitario $e_j$, e poni $\theta_t(y) = (f(x + t e_j - y) - f(x - y))/t$ per $0 < |t| \le 1$. Queste funzioni hanno supporto in uno stesso compatto, e per il teorema di Lagrange $\partial^\beta \theta_t \to \partial^\beta [(\partial_j f)(x - \cdot)]$ uniformemente. Quindi $\theta_t \to (\partial_j f)(x - \cdot)$ in $\mathcal{D}(\mathbb{R}^n)$, e $\partial_j (u * f)(x) = (u * \partial_j f)(x)$. Allo stesso modo $u * f$ è continua, e per induzione ottieni tutte le derivate. Poiché $(\partial_j f)(x - y) = - \partial_{y_j} [f(x - y)]$, vale anche $u * \partial_j f = (\partial_j u) * f$.

Parte 2. Per la parte 1, $L (E * f) = (L E) * f = \delta * f = f$.
:::

Per $n = 2$ e $f \in C_c^\infty(\mathbb{R}^2)$, questo dice che
$$ u(x) = \frac{1}{2 \pi} \int_{\mathbb{R}^2} \log |x - y| \, f(y) \, dy $$ {#eq:lcvx-log-potential}
risolve $\Delta u = f$. Ogni altra soluzione differisce da questa per una funzione armonica.

Ogni operatore a coefficienti costanti ha una soluzione fondamentale? Malgrange ed Ehrenpreis, in modo indipendente, risposero di sì [@malgrange1956; @ehrenpreis1954].

::: theorem thm:lcvx-malgrange-ehrenpreis (Malgrange-Ehrenpreis) {lean="none: Mathlib has no theorem on fundamental solutions of operators with constant coefficients"}
Ogni operatore differenziale $L \ne 0$ a coefficienti costanti su $\mathbb{R}^n$ ha una soluzione fondamentale.
:::

Le dimostrazioni usano la trasformata di Fourier di N8 e il teorema di Hahn-Banach. L'@exr:lcvx-malgrange1956 tratta gli operatori differenziali ordinari.

## L'equazione di Poisson su una griglia

Verifichiamo l'@eq:lcvx-log-potential al computer, confrontandola con l'equazione alle differenze a cinque punti.

::: algorithm alg:lcvx-poisson (Risolvere l'equazione di Poisson per convoluzione)
1. in ingresso $f$ con supporto nel quadrato $[-1, 1]^2$ e un numero pari $N$; poni $h = 2/N$ e chiama $y_{i j}$ i centri delle $N^2$ celle di lato $h$ nel quadrato
2. per ogni nodo $x$ della griglia di passo $h$ su $[-2, 2]^2$, poni $u(x) = \frac{h^2}{2 \pi} \sum_{i, j} f(y_{i j}) \log |x - y_{i j}|$
3. trova $v$ sugli stessi nodi con $v = u$ sul bordo di $[-2, 2]^2$ e, in ogni nodo interno, $v(x + h e_1) + v(x - h e_1) + v(x + h e_2) + v(x - h e_2) - 4 v(x) = h^2 f(x)$, con il metodo di sovrarilassamento successivo
4. restituisci $\max |u - v|$ sui nodi
:::

```go file=examples/N7/distrib/distrib.go region=poisson
u := make([][]float64, m+1)
for a := range m + 1 {
    u[a] = make([]float64, m+1)
    for b := range m + 1 {
        x1, x2 := -2+float64(a)*h, -2+float64(b)*h
        s := 0.0
        for i := range n {
            for j := range n {
                y1, y2 := -1+(float64(i)+0.5)*h, -1+(float64(j)+0.5)*h
                s += f(y1, y2) * math.Log(math.Hypot(x1-y1, x2-y2))
            }
        }
        u[a][b] = h * h / (2 * math.Pi) * s
    }
}
```

I nodi non sono mai centri delle celle, quindi il logaritmo è finito. Il test del pacchetto esegue l'algoritmo per $f(x) = \psi(|x|)$. La differenza è $6.37 \times 10^{-4}$ per $N = 16$ e $1.69 \times 10^{-4}$ per $N = 32$. Decresce di un fattore $3.78$, vicino a $4$, come per un metodo di ordine $2$.

::: check chk:lcvx-fundamental
1. Dimostra che $\frac12 \operatorname{sign} x$ è una soluzione fondamentale di $d/dx$. Quali funzioni $c H + d$, con $c$ e $d$ costanti, lo sono?
2. Verifica che $\Delta \log |x| = 0$ su $\mathbb{R}^2 \setminus \{0\}$ nelle coordinate $x$ e $y$.
3. Per $f \in C_c^\infty(\mathbb{R})$, scrivi $H * f$ come un integrale, e verifica che la sua derivata è $f$.
:::
