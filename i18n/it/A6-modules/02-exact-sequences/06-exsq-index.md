---
title: L'indice di un'applicazione
source: content/A6-modules/02-exact-sequences/06-exsq-index.md
source_hash: "002b6c44"
translator: agent
reviewed_by: ""
---

## Contare nuclei e conuclei

Per un'applicazione lineare $f: V \to W$ tra spazi a dimensione finita, $\dim \ker f - \dim \operatorname{coker} f = \dim V - \dim W$ (@cor:quo-alternating-sum). Per un omomorfismo di gruppi abeliani le dimensioni non hanno significato. Lo hanno invece gli ordini del nucleo e del conucleo, quando sono finiti, e il loro quoziente prende il posto del membro di sinistra.

::: definition def:exsq-index (Indice di un'applicazione)
Sia $f: M \to N$ un omomorfismo di moduli il cui nucleo e conucleo sono finiti. L'**indice di un'applicazione** $f$ è il numero razionale
$$ i(f) = \frac{|\operatorname{coker} f|}{|\ker f|}. $$ {#eq:exsq-index}
:::

::: lean def:exsq-index
:::

::: example ex:exsq-index-n (Moltiplicazione per n)
Sia $n \neq 0$ e sia $f: \mathbb{Z} \to \mathbb{Z}$ data da $f(x) = nx$. Allora $\ker f = 0$ e $\operatorname{coker} f = \mathbb{Z}/n$, quindi $i(f) = |n|$. Su $\mathbb{Z}/6$, la moltiplicazione per $2$ ha nucleo $\{0, 3\}$ e immagine $\{0, 2, 4\}$, quindi il suo conucleo è $\mathbb{Z}/2$ e il suo indice è $2/2 = 1$. La @fig:exsq-index disegna le due applicazioni.
:::

::: figure fig:exsq-index {fig=a6-exsq-index width=0.9}
A sinistra: moltiplicazione per $3$ su $\mathbb{Z}$, con nucleo $0$ e conucleo $\mathbb{Z}/3$, quindi l'indice è $3$. A destra: moltiplicazione per $2$ su $\mathbb{Z}/6$, con nucleo $\{0, 3\}$ e immagine $\{0, 2, 4\}$, quindi il conucleo è $\mathbb{Z}/2$ e l'indice è $1$.
:::

## Ordini lungo una successione esatta

::: lemma lem:exsq-alternating-product (Prodotto alternato di ordini) {lean="none: this library has only the case of a short exact sequence"}
Sia $0 \to A_1 \to A_2 \to \cdots \to A_k \to 0$ una successione esatta di moduli finiti. Allora
$$ |A_1| \, |A_2|^{-1} \, |A_3| \cdots |A_k|^{(-1)^{k+1}} = 1. $$ {#eq:exsq-alternating-product}
:::

::: proof
Per una successione esatta breve $0 \to A \to B \to C \to 0$ il modulo $C$ è isomorfo a $B / A$, quindi $|B| = |A| \, |C|$ per il teorema di Lagrange, e l'enunciato vale. Per una successione più lunga, sia $K_j$ l'immagine di $A_{j-1} \to A_j$, che è il nucleo di $A_j \to A_{j+1}$, con $K_1 = 0$ e $K_{k+1} = 0$. Le successioni $0 \to K_j \to A_j \to K_{j+1} \to 0$ sono esatte, quindi $|A_j| = |K_j| \, |K_{j+1}|$. Nel prodotto alternato ogni $|K_j|$ con $2 \le j \le k$ compare una volta con esponente $1$ e una volta con esponente $-1$, quindi il prodotto è $|K_1|^{\pm 1} |K_{k+1}|^{\pm 1} = 1$.
:::

La stessa dimostrazione, con somme di dimensioni al posto di prodotti di ordini, dà il @cor:quo-alternating-sum di A2.

## L'indice di una composizione

::: theorem thm:exsq-index-product (L'indice è moltiplicativo) {lean="none: the proof needs the six-term sequence of kernels and cokernels of a composite, a long argument that is not in Lean yet"}
Siano $f: L \to M$ e $g: M \to N$ omomorfismi di moduli con nucleo e conucleo finiti. Allora $gf$ ha nucleo e conucleo finiti, e $i(gf) = i(g) \, i(f)$.
:::

::: proof
Costruiamo una successione esatta
$$ 0 \to \ker f \to \ker gf \to \ker g \to \operatorname{coker} f \to \operatorname{coker} gf \to \operatorname{coker} g \to 0 $$ {#eq:exsq-six-term}
con il lemma del serpente. Prendiamo le righe $0 \to L \to L \oplus M \to M \to 0$ e $0 \to M \to M \oplus N \to N \to 0$, dove le prime applicazioni sono $x \mapsto (x, 0)$ e le seconde sono $(x, y) \mapsto y$. Le applicazioni verticali sono $f$ a sinistra, $g$ a destra, e in mezzo
$$ \beta: L \oplus M \to M \oplus N, \qquad \beta(x, y) = (f(x) + y, \; g(y)). $$
Entrambi i quadrati commutano: $\beta(x, 0) = (f(x), 0)$, e la seconda coordinata di $\beta(x, y)$ è $g(y)$. Le righe sono esatte, quindi il @thm:exsq-snake dà la successione esatta
$$ 0 \to \ker f \to \ker \beta \to \ker g \to \operatorname{coker} f \to \operatorname{coker} \beta \to \operatorname{coker} g \to 0. $$
Lo $0$ a sinistra c'è perché $L \to L \oplus M$ è iniettiva, e lo $0$ a destra perché $M \oplus N \to N$ è suriettiva.

Ora identifichiamo i termini centrali. Se $\beta(x, y) = 0$, allora $y = -f(x)$ e $g(f(x)) = 0$. Quindi $x \mapsto (x, -f(x))$ è un isomorfismo $\ker gf \to \ker \beta$. Per il conucleo, sia $\psi: M \oplus N \to N$ data da $\psi(y, z) = z - g(y)$. È suriettiva, e $\psi(\beta(x, y)) = g(y) - gf(x) - g(y) = -gf(x)$, quindi $\psi$ manda $\operatorname{im} \beta$ in $\operatorname{im} gf$ e induce un'applicazione suriettiva $\operatorname{coker} \beta \to \operatorname{coker} gf$. È iniettiva: se $z - g(y) = gf(x)$, allora $(y, z) = \beta(-x, y + f(x))$. Quindi $\operatorname{coker} \beta \cong \operatorname{coker} gf$, e l'@eq:exsq-six-term è esatta.

Nell'@eq:exsq-six-term il modulo $\ker gf$ si trova tra i moduli finiti $\ker f$ e $\ker g$, quindi è finito, e lo è anche $\operatorname{coker} gf$. Per il @lem:exsq-alternating-product,
$$ |\ker f| \, |\ker g| \, |\operatorname{coker} gf| = |\ker gf| \, |\operatorname{coker} f| \, |\operatorname{coker} g|. $$
Dividiamo entrambi i membri per $|\ker f| \, |\ker g| \, |\ker gf|$ per ottenere $i(gf) = i(f) \, i(g)$.
:::

Il test `TestIndex` di `examples/A6/exact` verifica il teorema su una composizione. Prendiamo $h: \mathbb{Z}/2 \to \mathbb{Z}/4$, $h(x) = 2x$, di indice $2$, e la riduzione $g: \mathbb{Z}/4 \to \mathbb{Z}/2$, di indice $1/2$. Allora $gh = 0$ su $\mathbb{Z}/2$, con nucleo e conucleo di ordine $2$, e $i(gh) = 1 = 2 \cdot \tfrac12$.

## Applicazioni tra moduli finiti

::: proposition prop:exsq-index-endomorphism (Indice su moduli finiti)
Sia $f: M \to N$ un omomorfismo di moduli finiti. Allora $i(f) = |N| / |M|$. In particolare ogni endomorfismo di un modulo finito ha indice $1$.
:::

::: proof
La successione $0 \to \ker f \to M \xrightarrow{f} N \to \operatorname{coker} f \to 0$ è esatta. Per il @lem:exsq-alternating-product, $|\ker f| \, |N| = |M| \, |\operatorname{coker} f|$.
:::

::: lean prop:exsq-index-endomorphism
:::

Questo è l'analogo di $\dim \ker f - \dim \operatorname{coker} f = \dim V - \dim W$. L'indice non dipende dall'applicazione, ma solo dal suo dominio e dal suo codominio. Le applicazioni tra moduli infiniti possono avere qualsiasi indice: l'indice di $n$ su $\mathbb{Z}$ è $|n|$. Per una matrice quadrata a coefficienti interi $A$ con $\det A \neq 0$, l'@exr:exsq-index-det mostra che $i(A) = |\det A|$ su $\mathbb{Z}^n$, e poi il @thm:exsq-index-product dà di nuovo $|\det AB| = |\det A| \, |\det B|$.

::: check chk:exsq-index
1. Trova l'indice della moltiplicazione per $4$ su $\mathbb{Z}/6$, e l'indice dell'applicazione $\mathbb{Z}/3 \to \mathbb{Z}/6$, $x \mapsto 2x$.
2. Trova l'indice di $f: \mathbb{Z}^2 \to \mathbb{Z}$, $f(x, y) = 2x + 4y$. È definito?
3. Sia $f: \mathbb{Z} \to \mathbb{Z} \oplus \mathbb{Z}/2$ data da $f(x) = (3x, x \bmod 2)$. Trova $\ker f$, $\operatorname{coker} f$ e $i(f)$.
:::
