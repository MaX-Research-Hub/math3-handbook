---
title: Il disco e il tamburo
source: content/N9-partial-differential-equations/07-separation-eigenfunctions/03-psv-disc.md
source_hash: "3fb7a025"
translator: agent
reviewed_by: ""
---

## L'equazione di Bessel

Sia $B$ il disco unitario in $\mathbb{R}^2$. In coordinate polari
$$ \Delta u = u_{rr} + \frac1r u_r + \frac{1}{r^2} u_{\theta\theta} . $$ {#eq:psv-polar}
Cerchiamo prodotti $u = R(r) \Theta(\theta)$ con $-\Delta u = \lambda u$ e $u = 0$ per $r = 1$. Moltiplica per $\frac{r^2}{R\Theta}$ e separa:
$$ \frac{r^2 R'' + r R'}{R} + \lambda r^2 = -\frac{\Theta''}{\Theta} = m^2 . $$
Poiché $\Theta$ ha periodo $2\pi$, $m$ è un intero $\ge 0$ e $\Theta$ è una combinazione di $\cos m\theta$ e $\sin m\theta$. L'equazione per $R$ è
$$ r^2 R'' + r R' + (\lambda r^2 - m^2) R = 0 . $$ {#eq:psv-radial}
Per $\lambda > 0$ e $x = \sqrt\lambda \, r$ questa è l'equazione di Bessel di ordine $m$. Quindi l'equazione della @sec:frob-bessel nasce dal disco, e $R(r) = J_m(\sqrt\lambda \, r)$ è una soluzione. Il bordo richiede $J_m(\sqrt\lambda) = 0$. Siano $j_{m,1} < j_{m,2} < \cdots$ gli zeri positivi di $J_m$. Sono infiniti (@sec:frob-bessel-zeros), e la @fig:psv-bessel mostra i primi.

::: figure fig:psv-bessel {fig=n9-psv-bessel width=0.8}
Le funzioni di Bessel $J_0$, $J_1$ e $J_2$ su $[0, 12]$ con i loro zeri. I primi zeri sono $j_{0,1} = 2.40483$, $j_{1,1} = 3.83171$ e $j_{2,1} = 5.13562$.
:::

::: theorem thm:psv-disc (Autofunzioni del disco) {lean="none: Mathlib has no Bessel functions and no zeros of them"}
1. Per ogni intero $m \ge 0$ le funzioni $R_{m,k}(r) = J_m(j_{m,k} r)$, $k \ge 1$, sono ortogonali e complete nello spazio $H$ delle funzioni $f$ su $(0, 1)$ con $\int_0^1 f^2 \, r \, dr < \infty$ e prodotto scalare $\int_0^1 f g \, r \, dr$. Inoltre
$$ \int_0^1 J_m(j_{m,k} r)^2 \, r \, dr = \tfrac12 J_{m+1}(j_{m,k})^2 . $$ {#eq:psv-bessel-norm}
2. Le funzioni $J_m(j_{m,k} r) \cos m\theta$ per $m \ge 0$ e $J_m(j_{m,k} r) \sin m\theta$ per $m \ge 1$, con $k \ge 1$, sono ortogonali e complete in $L^2(B)$.
3. Ogni funzione $u$ della parte 2 ha derivate di ogni ordine su $\mathbb{R}^2$. Si annulla su $\partial B$ e soddisfa $-\Delta u = j_{m,k}^2 u$.
:::

L'@eq:psv-radial è singolare in $r = 0$, quindi il teorema di sviluppo della @sec:strm-expansion non si applica. La condizione al bordo in $0$ è sostituita da «$R$ è limitato». La dimostrazione è lunga. Ecco il piano.

1. Scrivi il problema $-(rR')' + \frac{m^2}{r} R = r f$, $R$ limitato, $R(1) = 0$, come $R = A_m f$ con un operatore integrale.
2. Dimostra che $A_m$ è compatto, autoaggiunto e iniettivo su $H$.
3. Trova le sue autofunzioni: sono le $R_{m,k}$. Il teorema spettrale dà la parte 1.
4. Passa al disco con i coefficienti di Fourier in $\theta$.

::: proof
*Passo 1.* Le soluzioni di $(rR')' = \frac{m^2}{r} R$ sono $r^m$ e $r^{-m}$, oppure $1$ e $\log r$ per $m = 0$. Una delle due è limitata in $0$, e una combinazione si annulla in $1$. Per $0 < r, s < 1$ poni $a = \min(r, s)$, $b = \max(r, s)$ e
$$ G_m(r, s) = \frac{1}{2m} a^m ( b^{-m} - b^m ) \quad (m \ge 1) , \qquad G_0(r, s) = -\log b . $$ {#eq:psv-disc-green}
Sia $(A_m f)(r) = \int_0^1 G_m(r, s) f(s) \, s \, ds$ per $f \in H$. Per la disuguaglianza di Cauchy-Schwarz $\int_0^r s |f| \, ds \le \frac{r}{\sqrt2} \lVert f \rVert$, quindi gli integrali qui sotto esistono. Per $u = A_m f$ e $m \ge 1$ vale
$$ u(r) = \frac{r^{-m} - r^m}{2m} \int_0^r s^{m+1} f(s) \, ds + \frac{r^m}{2m} \int_r^1 (s^{-m} - s^m) \, s f(s) \, ds , $$ {#eq:psv-disc-solve}
e $u(r) = -\log r \int_0^r s f \, ds - \int_r^1 s \log s \, f \, ds$ per $m = 0$. Deriva. I termini con $f(r)$ si cancellano in $u'$, per quasi ogni $r$. Il resto è continuo e $u$ è il suo integrale, quindi $u$ è di classe $C^1$. La derivata seconda esiste per quasi ogni $r$:
$$ (r u')' = \frac{m^2}{r} u - r f , \qquad u(1) = 0 . $$ {#eq:psv-disc-ode}

*Il comportamento in $0$.* La funzione $u$ è limitata. Per $m \ge 1$ il primo integrale nell'@eq:psv-disc-solve è al più $r^{m+1} \lVert f \rVert$. Il secondo è al più $\big( \int_r^1 s^{1-2m} ds \big)^{1/2} \lVert f \rVert$, che è al più $r^{1-m} \lVert f \rVert$ per $m \ge 2$ e $|\log r|^{1/2} \lVert f \rVert$ per $m = 1$. Per $m = 0$ usa $r |\log r| \le 1$ e $\int_0^1 s \log^2 s \, ds < \infty$.

*Passo 2.* Vale $0 \le G_m \le \frac{1}{2m}$ per $m \ge 1$, e $\int_0^1 \int_0^1 \log^2 (\max(r, s)) \, r s \, dr \, ds < \infty$. L'applicazione $f \mapsto \sqrt r f$ manda $H$ su $L^2(0, 1)$ e conserva la norma. Trasforma $A_m$ nell'operatore integrale con nucleo $\sqrt{rs} \, G_m(r, s)$, che è a quadrato integrabile, reale e simmetrico. Quindi $A_m$ è autoaggiunto, ed è compatto per il @thm:cst-hilbert-schmidt-kernel e la @prop:cst-hs-compact. Se $A_m f = 0$, allora l'@eq:psv-disc-ode dà $r f = 0$ quasi ovunque, quindi $f = 0$. Quindi $A_m$ è iniettivo.

*Passo 3, ogni autofunzione è una $R_{m,k}$.* Sia $A_m f = \mu f$ con $f \ne 0$. Allora $\mu \ne 0$, e $f = \frac1\mu A_m f$ è limitata e continua. Per l'@eq:psv-disc-ode è di classe $C^2$ su $(0, 1]$ e risolve l'@eq:psv-radial con $\lambda = \frac1\mu$, con $f(1) = 0$. Una soluzione dell'@eq:psv-radial è la serie di potenze
$$ f_1(r) = r^m \sum_{i=0}^\infty \frac{m!}{i! \, (i + m)!} \Big( -\frac{\lambda r^2}{4} \Big)^i . $$ {#eq:psv-regular-solution}
Per un'altra soluzione $f_2$, indipendente da $f_1$, il wronskiano è $f_1 f_2' - f_1' f_2 = \frac{c}{r}$ con $c \ne 0$. Quindi $\big( \frac{f_2}{f_1} \big)' = \frac{c}{r f_1^2}$ vicino a $0$. Qui $f_1$ è vicina a $r^m$, quindi $\frac{f_2}{f_1}$ cresce come $r^{-2m}$, oppure come $|\log r|$ per $m = 0$. Quindi in entrambi i casi $f_2$ non è limitata. Perciò $f$ è un multiplo di $f_1$. Se $\lambda < 0$, tutti i termini dell'@eq:psv-regular-solution sono $\ge 0$ e il primo è positivo, quindi $f_1(1) > 0$, e questo è escluso. Quindi $\lambda > 0$, $f_1$ è un multiplo di $J_m(\sqrt\lambda \, r)$, e $\sqrt\lambda$ è uno zero di $J_m$.

*Passo 3, ogni $R_{m,k}$ è un'autofunzione.* Sia $j = j_{m,k}$, $R = R_{m,k}$ e $v = j^2 A_m R - R$. Per l'@eq:psv-disc-ode e l'@eq:psv-radial, $(rv')' = \frac{m^2}{r} v$. La funzione $v$ è limitata, quindi $v = C r^m$, e $v(1) = 0$ dà $v = 0$. Quindi $A_m R = j^{-2} R$. Le autofunzioni relative a autovalori diversi sono ortogonali, ogni autospazio ha dimensione $1$, e $A_m$ è iniettivo. Per il @thm:cst-spectral le $R_{m,k}$ sono complete in $H$.

*La norma.* Moltiplica $r(rR')' + (j^2 r^2 - m^2) R = 0$ per $2R'$. Ottieni $\big( (rR')^2 \big)' + (j^2 r^2 - m^2)(R^2)' = 0$. Integra da $0$ a $1$, per parti nel secondo termine. I termini di bordo con $R^2$ si annullano, perché $R(1) = 0$ e $m R(0) = 0$. Quindi $R'(1)^2 = 2 j^2 \int_0^1 R^2 \, r \, dr$. Per l'@eq:frob-bessel-derivative, $J_m'(j) = -J_{m+1}(j)$ in uno zero $j$ di $J_m$, quindi $R'(1)^2 = j^2 J_{m+1}(j)^2$.

*Passo 4.* L'ortogonalità segue dagli integrali in $\theta$ e dalla parte 1. Sia $f \in L^2(B)$ ortogonale a tutte le funzioni della parte 2. Per il teorema di Fubini in coordinate polari $\alpha_m(r) = \int_0^{2\pi} f(r, \theta) \cos m\theta \, d\theta$ esiste per quasi ogni $r$. Per la disuguaglianza di Cauchy-Schwarz appartiene a $H$. È ortogonale a tutte le $R_{m,k}$, quindi $\alpha_m = 0$ quasi ovunque. Lo stesso vale con $\sin m\theta$. Quindi per quasi ogni $r$ tutti i coefficienti di Fourier di $f(r, \cdot) \in L^2(0, 2\pi)$ si annullano. Per il @thm:hilb-trig-complete $f(r, \cdot) = 0$ quasi ovunque, e $f = 0$ in $L^2(B)$.

*Parte 3.* La funzione $r^m \cos m\theta$ è la parte reale di $(x + iy)^m$, e $r^m \sin m\theta$ è la parte immaginaria. Per l'@eq:frob-bessel-series $J_m(jr)$ è il prodotto di $r^m$ e di una serie di potenze in $r^2 = x^2 + y^2$ che converge ovunque. Quindi $u$ è liscia su $\mathbb{R}^2$. L'equazione vale per $r > 0$ per la separazione, e in $0$ per continuità.
:::

Un'ultima osservazione sul piano. Per $\lambda = 0$ i prodotti sono $r^m \cos m\theta$ e $r^m \sin m\theta$, che sono armoniche. Con queste funzioni l'equazione $\Delta u = 0$ nel disco si risolve con la serie di Fourier dei valori al bordo, come mostra l'@exr:psv-disc-data. Questa è di nuovo la formula di Poisson.

## I toni di un tamburo

Un tamburo di raggio $a$ con velocità di propagazione $c$ si muove secondo $u_{tt} = c^2 \Delta u$ con $u = 0$ sul bordo. I prodotti $J_m\big( j_{m,k} \frac ra \big) \cos m\theta \, \cos \omega t$ risolvono questa equazione per $\omega = \frac{c}{a} \, j_{m,k}$. La @fig:psv-drum mostra i sei più bassi. Gli $m$ diametri e le $k - 1$ circonferenze interne formano l'insieme nodale.

::: figure fig:psv-drum {fig=n9-psv-drum width=0.95}
Sei modi $J_m(j_{m,k} r) \cos m\theta$ del disco unitario nell'ordine dei loro toni, con $(m, k) = (0,1)$, $(1,1)$, $(2,1)$, $(0,2)$, $(3,1)$, $(1,2)$. Il numero è il rapporto $\frac{j_{m,k}}{j_{0,1}}$. Le parti scure sono positive, quelle chiare negative.
:::

::: example ex:psv-drum (Un tamburo non ha una nota definita)
I quattro toni più bassi hanno frequenze $1$, $1.5933$, $2.1355$ e $2.2954$ in unità del più basso, che è $\frac{2.40483 \, c}{2\pi a}$. Per una corda i numeri sono $1, 2, 3, 4$. Il moto di una corda è periodico, ma i rapporti di un tamburo non sono frazioni semplici, quindi l'orecchio non trova un periodo comune. Il tono $1$ viene da un modo senza linee nodali. Un colpo al centro eccita solo i modi con $m = 0$, poiché gli altri vi si annullano.
:::

## Calcolo degli zeri

::: algorithm alg:psv-bessel-zeros (Zeri di una funzione di Bessel)
In ingresso: un intero $m \ge 0$ e un estremo $x_{\max}$. In uscita: tutti gli zeri di $J_m$ in $(0, x_{\max}]$ in ordine crescente.

1. Vai da $x = 0$ a passi di $1$ e calcola $J_m$ in ogni punto. Vicino a $0$ il segno di $J_m$ è positivo.
2. A ogni passo con un cambio di segno, dimezza l'intervallo finché la sua lunghezza è inferiore a $10^{-13} x$, e conserva la metà con il cambio di segno. Aggiungi il punto medio all'elenco.
:::

Un passo di lunghezza $1$ contiene al più uno zero. Per $m \ge 1$ gli zeri distano almeno $\pi$ (@sec:frob-bessel-zeros). Per $m = 0$ la serie dà $J_0 > 1 - \frac{x^2}{4} \ge 0$ su $(0, 2]$. Per $x > 2$ il coefficiente nell'@eq:frob-bessel-normal è al più $1 + \frac{1}{16}$, quindi per lo stesso confronto gli zeri distano più di $3$.

```go file=examples/N9/eigen/eigen.go region=zeros
// Zeros returns the zeros of the Bessel function J_m in (0, max].
func Zeros(m int, max float64) []float64 {
    var zeros []float64
    for a := 0.0; a < max; a++ {
        l, r := a, math.Min(a+1, max)
        positive := math.Jn(m, l) >= 0
        if (math.Jn(m, r) >= 0) == positive {
            continue
        }
        for r-l > 1e-13*r {
            c := (l + r) / 2
            if (math.Jn(m, c) >= 0) == positive {
                l = c
            } else {
                r = c
            }
        }
        zeros = append(zeros, (l+r)/2)
    }
    return zeros
}
```

::: check chk:psv-disc
1. Quali sono i tre autovalori distinti più bassi di un disco di raggio $2$, e quali molteplicità hanno?
2. Perché è necessaria la condizione «$R$ è limitata vicino a $0$», e dove la usa la dimostrazione?
3. Sviluppa $f = 1$ nelle funzioni $J_0(j_{0,k} r)$. Usa $\big( x J_1(x) \big)' = x J_0(x)$.
4. Un tamburo con tono più basso di $100$ Hz viene sostituito da uno di raggio doppio e con lo stesso $c$. Trova i suoi due toni più bassi.
:::
