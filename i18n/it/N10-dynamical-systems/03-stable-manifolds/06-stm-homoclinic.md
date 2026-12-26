---
title: Punti omoclinici
source: content/N10-dynamical-systems/03-stable-manifolds/06-stm-homoclinic.md
source_hash: "7e55c229"
translator: agent
reviewed_by: ""
---

Le varietà stabile e instabile di un punto di sella sono invarianti e possono incontrarsi. Per un flusso nel piano possono incontrarsi solo lungo orbite intere, quindi o coincidono lungo un cappio o non si incontrano. Per un'applicazione possono incrociarsi in un singolo punto, e allora devono incrociarsi in infiniti punti. Poincaré lo scoprì nel 1889, mentre correggeva la sua memoria sul problema dei tre corpi [@poincare1890]; la figura che ne nasce è l'intreccio omoclinico.

## Punti omoclinici ed eteroclinici

::: definition def:stm-homoclinic-point (Punti omoclinici ed eteroclinici)
Siano $p$ e $q$ punti fissi iperbolici di un diffeomorfismo $f$. Un punto $x \ne p$ di $W^u(p) \cap W^s(p)$ è un **punto omoclinico** di $p$. Un punto di $W^u(p) \cap W^s(q)$ con $p \ne q$ è un **punto eteroclinico** da $p$ a $q$. Si usano le stesse parole per punti periodici, con $f^k$ al posto di $f$, e per equilibri e orbite periodiche di flussi.
:::

L'orbita di un punto omoclinico tende a $p$ nelle due direzioni del tempo, e l'orbita di un punto eteroclinico parte da $p$ e arriva a $q$. Le varietà sono invarianti, quindi se $x$ è un punto omoclinico, lo è anche ogni $f^k(x)$.

::: definition def:stm-transverse (Intersezione trasversale)
Due sottovarietà $M$ e $N$ di $\mathbb{R}^n$ di classe $C^1$ si incontrano trasversalmente in $x \in M \cap N$ se i loro spazi tangenti generano $\mathbb{R}^n$: $T_x M + T_x N = \mathbb{R}^n$. Un punto omoclinico $x$ è *trasversale* se $W^u(p)$ e $W^s(p)$ si incontrano trasversalmente in $x$. Un punto di questo tipo è un'**intersezione trasversale** delle due varietà.
:::

Nel piano, con due curve, la trasversalità significa che le rette tangenti in $x$ sono diverse, quindi le curve si incrociano con un angolo. Un'intersezione trasversale sopravvive a piccole perturbazioni: per il teorema della funzione implicita, curve di classe $C^1$ vicine a $M$ e $N$ si incontrano ancora vicino a $x$. Una tangenza può invece scomparire.

Per il pendolo $\theta'' + \sin\theta = 0$ la separatrice dalla sella $(-\pi, 0)$ alla sella $(\pi, 0)$, che sono lo stesso punto del cilindro, è un'orbita omoclinica del flusso. Lungo di essa $W^u$ e $W^s$ coincidono, quindi i punti della separatrice sono punti omoclinici dell'applicazione al tempo $2\pi$, ma non sono trasversali. Una piccola forza periodica può spezzare la separatrice, e allora le due varietà dell'applicazione di Poincaré si incrociano.

::: proposition prop:stm-homoclinic-accumulates (I punti omoclinici si accumulano)
Sia $x$ un punto omoclinico trasversale di una sella $p$ di un diffeomorfismo $f$ del piano di classe $C^1$. Allora ogni $f^k(x)$, $k \in \mathbb{Z}$, è un punto omoclinico trasversale, questi punti sono distinti a coppie, e $f^k(x) \to p$ per $k \to \infty$ e per $k \to -\infty$. In particolare ogni intorno di $p$ contiene infiniti punti omoclinici trasversali.
:::

::: proof
Gli insiemi $W^s(p)$ e $W^u(p)$ sono invarianti, quindi $f^k(x)$ appartiene a tutti e due. Vicino a $f^k(x)$ l'applicazione $f^k$ trasporta le due curve per $x$ nelle due curve per $f^k(x)$, e le loro rette tangenti per la matrice invertibile $Df^k(x)$, che manda due rette diverse in due rette diverse. Quindi $f^k(x)$ è trasversale. Se $f^j(x) = f^k(x)$ con $j < k$, allora $x$ è periodico, e la sua orbita è un insieme finito i cui punti tendono a $p$, quindi $x = p$, ma un punto omoclinico è diverso da $p$. I due limiti valgono perché $x \in W^s(p)$ e $x \in W^u(p)$.
:::

La proposizione ha una conseguenza sulla forma delle varietà. Sia $J$ un arco corto di $W^u(p)$ passante per $x$. Le immagini $f^k(J)$ sono archi di $W^u(p)$ passanti per i punti $f^k(x)$, che si avvicinano a $p$ lungo $W^s_{\mathrm{loc}}(p)$. Ogni $f^k(J)$ attraversa $W^s_{\mathrm{loc}}(p)$ con un angolo e si allunga nella direzione instabile. Il *lemma lambda* lo dice in modo preciso: gli archi $f^k(J)$ contengono archi che convergono in senso $C^1$ alla varietà instabile locale [@palis1982]. Così $W^u(p)$ torna ad accumularsi su se stessa. Tra due attraversamenti consecutivi fa giri sempre più lunghi, e si ripiega avanti e indietro attraverso $W^s(p)$, e $W^s(p)$ fa lo stesso attraverso $W^u(p)$. La figura formata dalle due curve insieme è l'**intreccio omoclinico** (@fig:stm-homoclinic, @fig:stm-tangle). Il Capitolo 9 mostra che vicino a un punto omoclinico trasversale qualche iterata di $f$ ha un ferro di cavallo, e quindi orbite che si comportano in modo casuale come i lanci di una moneta.

::: figure fig:stm-homoclinic {fig=n10-stm-homoclinic width=1.0}
L'applicazione di Poincaré del pendolo forzato $\theta'' + \sin\theta = 0.2 \cos t$, da $t = 0$ per $t = 2\pi$, vicino alla separatrice superiore. La sella è in $\theta_s \approx 3.04$, vicina alla posizione capovolta $\theta = \pi$, e ricompare in $\theta_s - 2\pi$, lo stesso punto del cilindro. Un ramo della sua varietà instabile (in colore) parte dalla sella di sinistra e un ramo della sua varietà stabile (in grigio) arriva alla sella di destra. Si incrociano trasversalmente in due punti omoclinici, $x$ (cerchio vuoto) e un secondo (punto piccolo). I moltiplicatori della sella sono circa $531$ e $1/531$, quindi $f(x)$ e $f^{-1}(x)$ distano già meno di $0.06$ dalla sella. I punti successivi $f^k(x)$ ci convergono lungo la varietà stabile, e quelli precedenti lungo la varietà instabile.
:::

## Il metodo di Melnikov

Un calcolo al primo ordine nell'ampiezza della perturbazione decide se le varietà si incrociano. Sia
$$ x' = f(x) + \varepsilon \, g(x, t) $$ {#eq:stm-forced}
un sistema nel piano, con $f$ hamiltoniano, $f = (\partial_y H, -\partial_x H)$, e $g$ di periodo $T$ in $t$. Supponi che per $\varepsilon = 0$ il sistema abbia una sella iperbolica $p_0$ e un'orbita omoclinica $q_0(t)$ che tende a $p_0$ per $t \to \pm\infty$. Per $\varepsilon$ piccolo l'applicazione al tempo $T$ $P_\varepsilon$ da $t = 0$ per $t = T$ ha una sella $p_\varepsilon$ vicina a $p_0$, per il teorema della funzione implicita. Scrivi $a \wedge b = a_1 b_2 - a_2 b_1$.

::: theorem thm:stm-melnikov (Teorema di Melnikov)
La **funzione di Melnikov**
$$ M(t_0) = \int_{-\infty}^{\infty} f\big( q_0(t) \big) \wedge g\big( q_0(t), t + t_0 \big) \, dt $$ {#eq:stm-melnikov}
ha periodo $T$. Se $M$ ha uno zero semplice, cioè $M(t_0) = 0 \ne M'(t_0)$, allora per ogni $\varepsilon \ne 0$ piccolo le varietà stabile e instabile di $p_\varepsilon$ per $P_\varepsilon$ si incrociano trasversalmente vicino al cappio $q_0$. Se $M$ non ha zeri, le varietà non si incontrano vicino al cappio.
:::

Non dimostriamo il teorema; vedi [@guckenheimer1983, Sezione 4.5] e l'articolo di Melnikov [@melnikov1963]. L'idea è che la distanza tra le due varietà vicino a $q_0(-t_0)$, misurata lungo la normale $f^\perp$, è $\varepsilon M(t_0) / \lVert f(q_0(0)) \rVert + O(\varepsilon^2)$. Poiché $f \wedge g = \nabla H \cdot g$, la funzione integranda è il tasso con cui la forza varia l'energia $H$, e l'integrale è la variazione totale di energia lungo il cappio non perturbato. Uno zero semplice di $M$ è un punto dove la distanza cambia segno, quindi le curve si incrociano.

::: example ex:stm-duffing (L'equazione di Duffing forzata)
L'equazione $x'' = x - x^3 + \varepsilon(\gamma \cos\omega t - \delta x')$ è l'@eq:stm-forced con $f(x, y) = (y, \, x - x^3)$, $H = \frac12 y^2 - \frac12 x^2 + \frac14 x^4$ e $g = (0, \gamma\cos\omega t - \delta y)$. La sella è $0$, e $q_0(t) = (\sqrt2 \operatorname{sech} t, \, -\sqrt2 \operatorname{sech} t \tanh t)$ è un'orbita omoclinica. Qui $f \wedge g = y(\gamma\cos\omega t - \delta y)$, quindi con $y_0(t) = -\sqrt2 \operatorname{sech} t \tanh t$
$$ M(t_0) = \gamma \int y_0(t) \cos\omega(t + t_0) \, dt - \delta \int y_0(t)^2 \, dt . $$
Il secondo integrale è $2 \int \operatorname{sech}^2 t \tanh^2 t \, dt = \frac43$. Nel primo, $y_0$ è dispari, quindi resta solo il termine $-\sin\omega t \sin\omega t_0$ del coseno, e $\int \operatorname{sech} t \tanh t \sin\omega t \, dt = \pi\omega \operatorname{sech}(\pi\omega/2)$ con i residui. Quindi
$$ M(t_0) = -\frac43 \delta + \sqrt2 \, \pi \gamma \omega \operatorname{sech}\frac{\pi\omega}{2} \, \sin\omega t_0 . $$ {#eq:stm-duffing-melnikov}
La funzione $M$ ha zeri semplici se e solo se
$$ \frac{\gamma}{\delta} > \frac{4 \cosh(\pi\omega/2)}{3\sqrt2 \, \pi\omega} , $$ {#eq:stm-duffing-threshold}
che per $\omega = 1$ dà $\gamma/\delta > 0.7530$. Sopra questa soglia l'oscillatore di Duffing forzato e smorzato ha un intreccio omoclinico (@fig:stm-melnikov).
:::

::: figure fig:stm-melnikov {fig=n10-stm-melnikov width=0.75}
La funzione di Melnikov (@eq:stm-duffing-melnikov) dell'equazione di Duffing forzata con $\omega = 1$ e $\delta = 0.25$, su un periodo. Per $\gamma = 0.3$ (in colore), sopra la soglia $\gamma = 0.188$, ha due zeri semplici (punti). Per $\gamma = 0.15$ (in nero), sotto la soglia, non ne ha nessuno. I cerchietti vuoti sono valori calcolati dall'@alg:stm-melnikov.
:::

L'integrale si può anche calcolare numericamente lungo l'orbita omoclinica, ed è l'unico metodo quando $q_0$ non ha una formula.

::: algorithm alg:stm-melnikov (L'integrale di Melnikov)
1. In ingresso: il campo $f$, la forza $g$, l'orbita omoclinica $q_0$, una fase $t_0$, un tempo di taglio $T_c$ e un numero $n$ di intervalli di Simpson per lato.
2. Poni $w(t) = f(q_0(t)) \wedge g(q_0(t), t + t_0)$ e $h = T_c / n$.
3. In uscita: la somma di Simpson $\frac h3 \big( w(-T_c) + 4 w(-T_c + h) + 2 w(-T_c + 2h) + \cdots + w(T_c) \big)$; gli zeri di $M$ si trovano per bisezione tra i cambi di segno su una griglia di fasi.
:::

```go file=examples/N10/manifold/manifold.go region=melnikov
wedge := func(t float64) float64 {
    z := q(t)
    a, b := f(z), g(z, t+t0)
    return a[0]*b[1] - a[1]*b[0]
}
h := T / float64(n)
s := wedge(-T) + wedge(T)
for i := 1; i < 2*n; i++ {
    w := 2.0
    if i%2 == 1 {
        w = 4
    }
    s += w * wedge(-T+float64(i)*h)
}
return s * h / 3
```

La funzione integranda decade come $e^{-|t|}$ lungo il cappio, poiché $q_0(t)$ tende alla sella con il tasso dato dai suoi autovalori, quindi $T_c = 40$ rende l'errore di troncamento trascurabile. Con $n = 4000$ il pacchetto riproduce l'@eq:stm-duffing-melnikov con una precisione di $10^{-10}$ e trova gli zeri $t_0 = \arcsin s$ e $\pi - \arcsin s$, con $s = 0.6275$ per $\gamma = 0.3$. Per il pendolo forzato della @fig:stm-homoclinic, l'@exr:stm-pendulum-melnikov mostra che $M$ ha zeri semplici per ogni forza non nulla, quindi la sua separatrice si spezza sempre in un intreccio (@fig:stm-tangle).

::: figure fig:stm-tangle {fig=n10-stm-tangle width=1.0}
L'intreccio omoclinico del pendolo forzato della @fig:stm-homoclinic, su un giro $\theta_s - 2\pi \le \theta \le \theta_s$ del cilindro. Pezzi più lunghi della varietà instabile (in colore) e della varietà stabile (in grigio) della sella (punti), per le due separatrici. Ogni separatrice mostra più di $40$ intersezioni. Ogni intersezione è un punto omoclinico, e gli archi tra intersezioni consecutive si allungano e si ripiegano avvicinandosi alla sella.
:::

::: check chk:stm-homoclinic
1. Perché le varietà stabile e instabile di una sella di un flusso nel piano non possono incrociarsi trasversalmente?
2. Dimostra che $\int \operatorname{sech}^2 t \tanh^2 t \, dt = \frac23$ su $\mathbb{R}$, con la sostituzione $u = \tanh t$.
3. Per $\omega = 2$, quale rapporto $\gamma/\delta$ richiede l'@eq:stm-duffing-threshold?
:::
