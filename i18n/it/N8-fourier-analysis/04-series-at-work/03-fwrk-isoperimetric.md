---
title: La disuguaglianza isoperimetrica
source: content/N8-fourier-analysis/04-series-at-work/03-fwrk-isoperimetric.md
source_hash: "034ba519"
translator: agent
reviewed_by: ""
---

Scrivi il punto $(x, y)$ del piano come $z = x + iy$. Una curva chiusa percorsa una volta nel tempo $2\pi$ è allora una funzione $z(\theta)$ di periodo $2\pi$. La sua lunghezza e la sua area si calcolano con somme sui suoi coefficienti di Fourier.

## Lunghezza e area dai coefficienti

Sia $z = x + iy$ di classe $C^1$ su $\mathbb{R}$ con periodo $2\pi$, e sia $c_n = \hat z(n)$. La curva può non essere semplice. Chiama
$$ \mathcal{A}(z) = \frac12 \int_{-\pi}^{\pi} \big( x(\theta) y'(\theta) - y(\theta) x'(\theta) \big) \, d\theta $$ {#eq:fwrk-signed-area}
la sua area orientata. Per una curva chiusa semplice percorsa in senso antiorario, il teorema di Green nella forma della @prop:area-line-integral dice che $\mathcal{A}(z)$ è l'area della regione interna alla curva.

::: proposition prop:fwrk-area (Lunghezza e area con i coefficienti) {lean="none: Mathlib has no area of a closed curve"}
Sia $z$ di classe $C^1$ su $\mathbb{R}$ con periodo $2\pi$, e sia $c_n = \hat z(n)$. Allora
$$ \frac{1}{2\pi} \int_{-\pi}^{\pi} |z'(\theta)|^2 \, d\theta = \sum_{n \in \mathbb{Z}} n^2 |c_n|^2 , \qquad \mathcal{A}(z) = \pi \sum_{n \in \mathbb{Z}} n |c_n|^2 . $$ {#eq:fwrk-area}
:::

::: proof
Per la @prop:fser-derivative, $\widehat{z'}(n) = in c_n$, e l'identità di Parseval applicata a $z'$ dà la prima formula. Per la seconda, $\overline{z} z' = (x - iy)(x' + iy') = (x x' + y y') + i (x y' - y x')$, quindi $x y' - y x' = \operatorname{Im}(\overline{z} z')$. La forma polarizzata dell'identità di Parseval, parte 4 del @thm:hilb-parseval, dà
$$ \frac{1}{2\pi} \int_{-\pi}^{\pi} \overline{z(\theta)} \, z'(\theta) \, d\theta = \langle z, z' \rangle = \sum_{n} \overline{c_n} \, (in c_n) = i \sum_n n |c_n|^2 . $$
La serie converge assolutamente, poiché $|n| \, |c_n|^2 \le n^2 |c_n|^2$. Prendi le parti immaginarie e moltiplica per $\frac12 \cdot 2\pi = \pi$.
:::

I termini con $n$ e $-n$ hanno un significato geometrico. La coppia $c_n e^{in\theta} + c_{-n} e^{-in\theta}$ percorre $|n|$ volte un'ellisse con semiassi $|c_n| + |c_{-n}|$ e $\big| |c_n| - |c_{-n}| \big|$, e la sua area orientata è $n \pi (|c_n|^2 - |c_{-n}|^2)$. Quindi l'@eq:fwrk-area dice che $\mathcal{A}(z)$ è la somma delle aree orientate di queste ellissi. La @fig:fwrk-curve mostra una curva e le sue prime ellissi. Per la stessa ellisse $z = a \cos\theta + i b \sin\theta$, $c_{\pm 1} = \frac{a \pm b}{2}$ e gli altri coefficienti si annullano, quindi $\mathcal{A}(z) = \pi \big( \frac{(a + b)^2}{4} - \frac{(a - b)^2}{4} \big) = \pi a b$.

::: figure fig:fwrk-curve {fig=n8-fwrk-curve panels=2 width=1.0}
(a)~La curva chiusa $z = e^{i\theta} + 0.3 e^{-i\theta} + 0.15 i e^{2i\theta} + 0.05 e^{-2i\theta} + 0.03 e^{3i\theta} + 0.08 e^{-3i\theta}$ (linea continua), la sua somma parziale $S_1 z$, un'ellisse (linea tratteggiata) e $S_2 z$ (linea punteggiata). La curva ha $L = 6.80456$ e $A = 2.93268$, quindi $4\pi A/L^2 = 0.79593$. (b)~Le ellissi delle coppie $n = \pm 2$ e $n = \pm 3$, ingrandite cinque volte, con le aree orientate $0.12566$ e $-0.05184$. Aggiunte all'area $2.85885$ di $S_1 z$, danno $A$.
:::

## La disuguaglianza

La lunghezza di una curva di classe $C^1$ è $L = \int |z'|$. Quando la velocità $|z'|$ è costante, la prima formula dell'@eq:fwrk-area dà direttamente $L$, ed è qui che entra in gioco la lunghezza d'arco.

::: theorem thm:fwrk-isoperimetric (La disuguaglianza isoperimetrica) {lean="none: Mathlib has no area enclosed by a simple closed curve and no isoperimetric inequality"}
Sia $C$ una curva chiusa semplice, parametrizzata da una funzione periodica di classe $C^1$ su $\mathbb{R}$ con velocità non nulla. Sia $L$ la sua lunghezza e $A$ l'area della regione interna. Allora
$$ 4\pi A \le L^2 , $$
con uguaglianza esattamente quando $C$ è una circonferenza.
:::

::: proof
Sia $\gamma : [0, L] \to \mathbb{C}$ la parametrizzazione per lunghezza d'arco, percorsa in senso antiorario. È di classe $C^1$ con $|\gamma'| = 1$, perché la velocità della parametrizzazione data non si annulla. Poiché la funzione data è periodica e di classe $C^1$, $\gamma$ si prolunga a $\mathbb{R}$ con periodo $L$ e resta di classe $C^1$. Poni $z(\theta) = \gamma(L\theta/2\pi)$. Allora $z$ ha periodo $2\pi$ e velocità costante $|z'(\theta)| = L/2\pi$. Per la @prop:area-line-integral, $A = \mathcal{A}(z)$. Quindi per l'@eq:fwrk-area,
$$ \frac{L^2}{4\pi^2} = \sum_n n^2 |c_n|^2 , \qquad A = \pi \sum_n n |c_n|^2 , $$
e quindi
$$ L^2 - 4\pi A = 4\pi^2 \sum_{n \in \mathbb{Z}} (n^2 - n) |c_n|^2 . $$ {#eq:fwrk-deficit}
Per ogni intero $n$, $n^2 - n = n(n - 1) \ge 0$, poiché $n$ e $n - 1$ non sono mai di segno opposto. Quindi $4\pi A \le L^2$. L'uguaglianza vale esattamente quando $c_n = 0$ per tutti gli $n$ con $n(n - 1) \ne 0$, cioè per tutti gli $n \ne 0, 1$. Allora $z$ e $c_0 + c_1 e^{i\theta}$ sono continue con gli stessi coefficienti, e sono uguali per il @thm:fser-uniqueness. Quindi $C$ è la circonferenza di centro $c_0$ e raggio $|c_1|$. Viceversa, una circonferenza di raggio $r$ ha $L^2 = 4\pi^2 r^2 = 4\pi A$.
:::

Questa è la dimostrazione di Hurwitz del 1902 [@hurwitz1902]. La disuguaglianza di Wirtinger dà la disuguaglianza, senza il caso di uguaglianza, in una riga. Trasla la curva in modo che $c_0 = 0$. Allora $A = \frac12 \operatorname{Im} \int \overline{z} z' \le \frac12 \int |z| \, |z'|$, e la disuguaglianza di Cauchy-Schwarz e il @thm:fwrk-wirtinger danno
$$ A \le \pi \lVert z \rVert_2 \lVert z' \rVert_2 \le \pi \lVert z' \rVert_2^2 = \pi \frac{L^2}{4\pi^2} = \frac{L^2}{4\pi} . $$

Il difetto $L^2 - 4\pi A$ nell'@eq:fwrk-deficit controlla quanto $C$ si discosta da una circonferenza, e l'@exr:fwrk-stability lo trasforma in una stima sulla distanza. Per una curva chiusa che si interseca, l'@eq:fwrk-deficit dà comunque $4\pi \mathcal{A}(z) \le L^2$ per l'area orientata. G3, *Curve e superfici*, dimostra la disuguaglianza isoperimetrica per curve di classe $C^1$ a tratti con la circonferenza di confronto di Schmidt; la disuguaglianza vale per tutte le curve chiuse rettificabili [@hurwitz1902].

L'ellisse con semiassi $2$ e $1$ mostra quanto può valere il difetto. La sua lunghezza è un integrale ellittico, $L = 9.68845$, e la sua area è $2\pi$, quindi $4\pi A/L^2 = 0.84117$ (@exr:fwrk-ellipse).

::: algorithm alg:fwrk-area (Lunghezza e area dai coefficienti)
1. in ingresso i coefficienti $c_n$ di una curva chiusa per $|n| \le N$, e un numero $M > 2N$ di punti di campionamento
2. $A \leftarrow \pi \sum_{|n| \le N} n |c_n|^2$
3. per $j = 0, \dots, M - 1$: $\theta_j \leftarrow 2\pi j/M$ e $v_j \leftarrow \big| \sum_{|n| \le N} in c_n e^{in\theta_j} \big|$
4. $L \leftarrow \frac{2\pi}{M} \sum_j v_j$
5. restituisci $L$, $A$ e il rapporto $4\pi A/L^2$
:::

Il passo 4 è la formula dei trapezi per $\int |z'|$, che converge in fretta perché $|z'|$ è liscia e periodica quando $z'$ non si annulla.

```go file=examples/N8/heat/heat.go region=area
area = 0.0
for n, cn := range c {
    area += float64(n) * real(cn*cmplx.Conj(cn))
}
area *= math.Pi
length = 0.0
for j := 0; j < m; j++ {
    theta := 2 * math.Pi * float64(j) / float64(m)
    var v complex128
    for n, cn := range c {
        v += complex(0, float64(n)) * cn * cmplx.Exp(complex(0, float64(n)*theta))
    }
    length += cmplx.Abs(v)
}
length *= 2 * math.Pi / float64(m)
```

::: check chk:fwrk-isoperimetric
1. Usa l'@eq:fwrk-area per trovare l'area orientata di $z(\theta) = e^{-i\theta}$. Che cosa dice il segno?
2. Per $0 < \varepsilon < 1$ la curva $z = e^{i\theta} + \varepsilon e^{-i\theta}$ è un'ellisse. Trova i suoi semiassi e la sua area con l'@eq:fwrk-area.
3. Dove la dimostrazione usa che $n$ è un intero?
:::
