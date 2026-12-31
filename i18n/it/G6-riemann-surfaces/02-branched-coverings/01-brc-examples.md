---
title: Quattro applicazioni
source: content/G6-riemann-surfaces/02-branched-coverings/01-brc-examples.md
source_hash: "c6392866"
translator: agent
reviewed_by: ""
---

Ogni superficie guida del Capitolo 1 ha con sé da un'applicazione verso $\mathbb{P}^1$. Questa sezione conta le controimmagini di un punto rispetto a quattro di queste applicazioni. In ogni caso quasi ogni punto ha lo stesso numero $n$ di controimmagini, e solo pochi punti ne hanno meno.

## Potenze sulla sfera

Sia $n \ge 1$ e sia $f \colon \mathbb{P}^1 \to \mathbb{P}^1$ l'applicazione $f(z) = z^n$, con $f(\infty) = \infty$. Nella carta $u = 1/z$ in $\infty$ l'applicazione è di nuovo $u \mapsto u^n$, quindi $f$ è olomorfa. Un punto $w \ne 0, \infty$ ha le $n$ controimmagini $a, a \zeta, \dots, a \zeta^{n-1}$, dove $a^n = w$ e $\zeta = e^{2 \pi i / n}$. I punti $0$ e $\infty$ hanno ognuno una controimmagine. Quando $w = r e^{i t}$ percorre una volta la circonferenza $|w| = r$, al variare di $t$ da $0$ a $2 \pi$, la controimmagine $r^{1/n} e^{i t / n}$ va da $r^{1/n}$ a $r^{1/n} \zeta$. Così un laccio attorno a $0$ sposta ogni controimmagine alla successiva, come nella @fig:brc-opening per $n = 3$.

## La superficie iperellittica di genere due

Sia $X$ la superficie di Riemann compatta $y^2 = x^5 - 1$ della Sezione 1.7. È la curva affine della @prop:rsurf-hyperelliptic-chart con un punto in più $\infty_X$, il punto $u = v = 0$ della carta $v^2 = u - u^6$ dell'@eq:rsurf-second-chart, dove $u = 1/x$ e $v = y/x^3$. La funzione $x$ è un'applicazione olomorfa $X \to \mathbb{P}^1$, con $x(\infty_X) = \infty$.

Sia $\zeta = e^{2 \pi i / 5}$. Un valore $x_0 \in \mathbb{C}$ con $x_0^5 \ne 1$ ha le due controimmagini $(x_0, \pm y_0)$, dove $y_0^2 = x_0^5 - 1$ e $y_0 \ne 0$. Ognuno dei cinque valori $\zeta^k$ ha una controimmagine $(\zeta^k, 0)$, e $\infty$ ha l'unica controimmagine $\infty_X$. Per la @prop:rsurf-hyperelliptic-chart, $x$ ha molteplicità $2$ in $(\zeta^k, 0)$. La stessa proposizione per $v^2 = u - u^6$ dà molteplicità $2$ a $u$ in $\infty_X$, quindi $x = 1/u$ ha lì un polo di ordine $2$. In ognuno dei sei punti dove le due controimmagini coincidono, l'applicazione $x$ si comporta come $z \mapsto z^2$.

## La funzione di Weierstrass

Sia $\Lambda = \mathbb{Z} \omega_1 + \mathbb{Z} \omega_2$ un reticolo (@def:ell-lattice) e sia $\wp$ la sua funzione di Weierstrass (@def:ell-wp). È ellittica, quindi definisce una funzione sul toro $\mathbb{C}/\Lambda$ (@def:ell-torus). I suoi unici poli sono i punti di $\Lambda$, dove ha parte principale $1/z^2$. Quindi è un'applicazione olomorfa $\wp \colon \mathbb{C}/\Lambda \to \mathbb{P}^1$, con $\wp(0) = \infty$.

::: proposition prop:brc-wp-degree (La funzione $\wp$ sul toro) {lean="none: Mathlib has no theorem that an elliptic function has as many zeros as poles"}
Ogni valore $c \in \mathbb{P}^1$ è assunto da $\wp$ in due punti di $\mathbb{C}/\Lambda$, contati con la molteplicità. Le controimmagini di $\wp(z)$ sono $z$ e $-z$. Coincidono esattamente nei quattro punti con $2z \in \Lambda$, che sono
$$ 0 , \quad \tfrac{1}{2} \omega_1 , \quad \tfrac{1}{2} \omega_2 , \quad \tfrac{1}{2} (\omega_1 + \omega_2) , $$ {#eq:brc-half-periods}
con i valori $\infty$, $e_1$, $e_3$ e $e_2$ della @prop:ell-distinct-roots, ognuno contato con molteplicità $2$.
:::

::: proof
La funzione $\wp$ è ellittica di ordine $2$, poiché il suo unico polo in un parallelogramma fondamentale è il polo doppio in $0$. Quindi assume ogni valore $c \in \mathbb{C}$ due volte, contate con la molteplicità (@thm:ell-zeros-poles). Assume $\infty$ solo in $0$, con ordine $2$. Poiché $\wp$ è pari, $\wp(-z) = \wp(z)$, quindi $z$ e $-z$ sono controimmagini di $\wp(z)$. Se sono punti distinti del toro, sono le due controimmagini, ognuna con molteplicità $1$. Coincidono quando $-z \equiv z$, cioè quando $2z \in \Lambda$, il che dà l'@eq:brc-half-periods. In $0$ la molteplicità è l'ordine $2$ del polo. In ognuno dei tre semiperiodi, $\wp'$ ha uno zero semplice (@prop:ell-distinct-roots), quindi $\wp - e_i$ ha uno zero di ordine $2$.
:::

Quindi $\wp$ è due-a-uno ovunque tranne che in quattro punti, e uno-a-uno in essi (@fig:brc-wp). La Sezione 2.7 legge qui $\mathbb{P}^1$ come il quoziente del toro rispetto a $z \mapsto -z$.

::: figure fig:brc-wp {fig=g6-brc-wp width=0.8}
A sinistra, un parallelogramma fondamentale con i quattro punti $2z \in \Lambda$ segnati: $0$ agli angoli e i tre semiperiodi. I punti $z$ e $-z$ sono disegnati nello stesso colore. A destra, $\mathbb{P}^1$ con i quattro valori $\infty$, $e_1$, $e_2$, $e_3$, ognuno con una controimmagine.
:::

## Le curve di Fermat

Sia $d \ge 2$ e sia $C_d \subset \mathbb{P}^2$ la curva di Fermat $x^d + y^d = z^d$, che è liscia per la @prop:rsurf-fermat-klein-smooth e connessa per l'@exr:rsurf-fermat. Sia $f \colon C_d \to \mathbb{P}^1$ l'applicazione $f(x : y : z) = (x : z)$. È definita in ogni punto di $C_d$, poiché $x = z = 0$ impone $y^d = 0$. È olomorfa: dove $z \ne 0$ è la funzione $x/z$, e dove $x \ne 0$ è $z/x$ nella carta in $\infty$.

La fibra sopra $(a : 1)$ è formata dai punti $(a : b : 1)$ con $b^d = 1 - a^d$. Ce ne sono $d$ se $a^d \ne 1$, e una sola, $(a : 0 : 1)$, se $a^d = 1$. La fibra sopra $(1 : 0)$ è formata dai punti $(1 : \eta : 0)$ con $\eta^d = -1$, e ce ne sono $d$. Vicino a $(a : 0 : 1)$ con $a^d = 1$, la coordinata affine $y$ è una carta, poiché $\partial (x^d + y^d - 1) / \partial x = d a^{d-1} \ne 0$. Da $x^d - 1 = -y^d$ si ricava $x - a = -y^d / g(x)$, dove $g(x) = (x^d - 1)/(x - a)$ soddisfa $g(a) = d a^{d - 1} \ne 0$. Quindi $x - a$ si annulla di ordine $d$ in questo punto. L'applicazione $f$ assume $d$ valori una volta sola e tutti gli altri $d$ volte.

::: check chk:brc-examples
1. Trova le controimmagini di $w = -8$ rispetto a $z \mapsto z^3$ e verifica che una mezza rotazione di $w$ attorno a $0$ le sposta ognuna di un angolo $\pi / 3$.
2. Per quali valori di $x$ la superficie compatta $y^2 = x^5 - 1$ ha un solo punto? Perché $y$ non è una carta in $\infty_X$?
3. Per la cubica di Fermat $x^3 + y^3 = z^3$, elenca i tre punti sopra $(1 : 0)$ e i tre valori con una sola controimmagine.
:::
