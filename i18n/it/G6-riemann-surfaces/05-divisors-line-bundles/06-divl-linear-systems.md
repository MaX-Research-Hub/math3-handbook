---
title: Sistemi lineari e applicazioni nello spazio proiettivo
source: content/G6-riemann-surfaces/05-divisors-line-bundles/06-divl-linear-systems.md
source_hash: "61cc1a3d"
translator: agent
reviewed_by: ""
---

Due funzioni $f$ e $1$ definiscono un'applicazione $(f : 1)$ in $\mathbb{P}^1$. Allo stesso modo una base di $L(D)$ definisce un'applicazione in uno spazio proiettivo. In questa sezione ricaviamo l'applicazione dai divisori.

## I divisori in una classe

::: definition def:divl-linear-system (Sistema lineare completo)
Sia $D$ un divisore sulla superficie di Riemann compatta $X$. Il **sistema lineare completo** di $D$ è l'insieme
$$ |D| = \{ E \in \operatorname{Div}(X) : E \geq 0 , \ E \sim D \} . $$ {#eq:divl-linear-system}
Un punto $p \in X$ è un **punto base del sistema lineare** $|D|$ se $E \geq p$ per ogni $E \in |D|$. Il sistema è privo di punti base se non è vuoto e non ha punti base.
:::

::: lean def:divl-linear-system
:::

Se $f \in L(D)$ non è $0$, allora $\operatorname{div} f + D$ è effettivo ed equivalente a $D$, e ogni elemento di $|D|$ ha questa forma. Per il @thm:divl-principal-degree due funzioni definiscono lo stesso divisore esattamente quando differiscono per un fattore costante. Quindi
$$ (L(D) \setminus \{ 0 \})/(\mathbb{C} \setminus \{ 0 \}) \to |D| , \qquad f \mapsto \operatorname{div} f + D , $$ {#eq:divl-projective-system}
è una biiezione. Questo fa di $|D|$ uno spazio proiettivo di dimensione $l(D) - 1$, e $|D|$ è vuoto se $l(D) = 0$. Un sottospazio proiettivo di qualche $|D|$ è un **sistema lineare di divisori**. Usiamo solo quelli completi.

Il divisore $\operatorname{div} f + D$ è almeno $p$ esattamente quando $f \in L(D - p)$. Quindi $p$ è un punto base di $|D|$ se e solo se $L(D - p) = L(D)$. Per la parte 3 del @thm:divl-dimension-bound, $|D|$ è privo di punti base se e solo se
$$ l(D) \geq 1 \quad \text{e} \quad l(D - p) = l(D) - 1 \text{ per ogni } p \in X . $$ {#eq:divl-base-point-free}
Per esempio, su $y^2 = x^5 - 1$ si ha $L(3 \infty) = L(2 \infty)$ per l'@eq:divl-genus-two-dimensions, quindi $\infty$ è un punto base di $|3 \infty|$. Su un toro $|[0]|$ ha un solo elemento, il punto $[0]$, che è un punto base. Per $n \geq 2$ il sistema $|n [0]|$ è privo di punti base, poiché $l(n [0] - p) = n - 1$ per la @prop:divl-torus-spaces.

## L'applicazione di un sistema lineare

Lo spazio $\mathbb{P}^n$ è l'insieme delle rette per $0$ in $\mathbb{C}^{n + 1}$, con coordinate omogenee $(X_0 : \dots : X_n)$. È lo spazio $\mathbb{C}P^n$ di G5, Capitolo 5. Un'applicazione $\varphi \colon X \to \mathbb{P}^n$ è olomorfa se vicino a ogni punto ha la forma $(F_0 : \dots : F_n)$ con funzioni olomorfe $F_j$ che non hanno uno zero comune. È un'immersione in $p$ se, per un indice $k$ con $F_k(p) \neq 0$, uno dei quozienti $F_j/F_k$ ha derivata non nulla in $p$ in una carta. Un'applicazione olomorfa iniettiva e un'immersione ovunque è un embedding.

::: theorem thm:divl-linear-system-map (L'applicazione di un sistema lineare) {lean="none: Mathlib has no complex manifold structure on projective space"}
Sia $D$ un divisore sulla superficie di Riemann compatta $X$ con $l(D) = n + 1 \geq 1$, e siano $f_0, \dots, f_n$ una base di $L(D)$.

1. Esiste esattamente un'applicazione olomorfa $\varphi_D \colon X \to \mathbb{P}^n$ con $\varphi_D(p) = (f_0(p) : \dots : f_n(p))$ in ogni punto $p$ che non è un polo di nessuna $f_j$ e non è uno zero comune delle $f_j$.
2. Un'altra base di $L(D)$ dà l'applicazione $A \circ \varphi_D$, dove $A$ è un'applicazione lineare invertibile di $\mathbb{C}^{n + 1}$ che agisce su $\mathbb{P}^n$.
3. L'immagine $\varphi_D(X)$ non è contenuta in nessun iperpiano. Supponi che $|D|$ sia privo di punti base, sia $a \in \mathbb{C}^{n + 1}$ non nullo e sia $H$ l'iperpiano $\sum_j a_j X_j = 0$. Allora $\varphi_D^{-1}(H)$ è l'insieme dei punti del divisore
$$ \operatorname{div} \Big( \sum_j a_j f_j \Big) + D \in |D| . $$ {#eq:divl-hyperplane-divisor}
:::

::: proof
1. Sia $p \in X$, sia $z$ una carta centrata in $p$ e sia $m$ il minimo degli ordini $\operatorname{ord}_p f_j$. Le funzioni $F_j = z^{-m} f_j$ sono olomorfe in un intorno di $p$, e almeno una di esse non è $0$ in $p$. Per $q \neq p$ vicino a $p$ i numeri $F_j(q)$ e $f_j(q)$ differiscono per il fattore comune $z(q)^{-m}$. Quindi $(F_0 : \dots : F_n)$ è olomorfa in un intorno di $p$ e ha i valori richiesti. Due applicazioni di questo tipo coincidono all'esterno di un insieme finito, quindi per continuità coincidono.
2. Un'altra base è $f_j' = \sum_k A_{jk} f_k$ con una matrice invertibile $A$. Quindi i due membri coincidono all'esterno di un insieme finito, e tutti e due sono continui.
3. Sia $f = \sum_j a_j f_j$, che non è $0$ poiché le $f_j$ sono indipendenti. Se l'immagine fosse in $H$, $f$ si annullerebbe all'esterno di un insieme finito. Ora sia $|D|$ privo di punti base. Per $p \in X$ nessuna $f_j$ ha ordine minore di $- D(p)$ in $p$, e qualche $f_j$ ha ordine esattamente $- D(p)$, altrimenti $L(D) = L(D - p)$. Quindi $m = - D(p)$ nella parte 1. Il punto $\varphi_D(p)$ appartiene a $H$ esattamente quando $z^{D(p)} f$ si annulla in $p$. Questo significa che $\operatorname{ord}_p f + D(p) > 0$.
:::

Se $p$ è un punto base di $|D|$, allora $L(D - p) = L(D)$ e $\varphi_{D - p} = \varphi_D$. Quindi i punti base si possono togliere da $D$ senza cambiare l'applicazione.

## Esempi

::: example ex:divl-rational-normal-curve (Curve normali razionali)
Su $\mathbb{P}^1$ la base $1, z, \dots, z^n$ di $L(n \infty)$ con $n \geq 1$ dà
$$ \varphi(z) = (1 : z : z^2 : \dots : z^n) , \qquad \varphi(\infty) = (0 : \dots : 0 : 1) , $$ {#eq:divl-rational-normal-curve}
poiché vicino a $\infty$ l'applicazione è $(w^n : \dots : w : 1)$ con $w = 1/z$. Il quoziente delle prime due coordinate è $z$, e quello delle ultime due in $\infty$ è $w$. Quindi $\varphi$ è un embedding. L'immagine è la *curva normale razionale* di grado $n$: un iperpiano la incontra negli $n$ zeri di un polinomio di grado al più $n$, dove gli zeri mancanti sono in $\infty$. Per $n = 2$ è la conica $X_0 X_2 = X_1^2$, e per $n = 3$ la *cubica sghemba* in $\mathbb{P}^3$ (@fig:divl-twisted-cubic).
:::

::: figure fig:divl-twisted-cubic {fig=g6-divl-twisted-cubic width=0.62}
I punti reali $(t, t^2, t^3)$ della cubica sghemba per $-1 \leq t \leq 1$, con la loro proiezione $(t, t^2)$ sul piano inferiore, un arco di parabola. Il piano per i tre punti marcati della curva non la incontra in nessun altro punto.
:::

::: example ex:divl-genus-two-map (Genere 2)
Sia $X$ la superficie $y^2 = x^5 - 1$. La base $1, x$ di $L(2 \infty)$ dà $(1 : x)$, che è la funzione $1/x$ nella nostra notazione $(t : 1)$. Quindi a meno dell'ordine delle coordinate $\varphi_{2 \infty}$ è la funzione $x \colon X \to \mathbb{P}^1$ di grado $2$. Non è iniettiva, poiché $x(P) = x(\sigma(P))$. I divisori in $|2 \infty|$ sono le fibre $P + \sigma(P)$. Poiché $\infty$ è un punto base di $|3 \infty|$, il sistema $|3 \infty|$ dà la stessa applicazione. La base $1, x, x^2$ di $L(4 \infty)$ dà un'applicazione di $X$ su una conica, ancora due a uno. Con $|5 \infty|$ entra la funzione $y$, e $(1 : x : x^2 : y)$ è un embedding di $X$ in $\mathbb{P}^3$. Sulla parte affine $x$ e $y$ sono coordinate, e una di esse è una carta. In $\infty$ l'applicazione è $(1/y : x/y : x^2/y : 1)$, dove $x^2/y$ ha ordine $-4 + 5 = 1$, quindi è un'immersione lì. Nessun altro punto va in $(0 : 0 : 0 : 1)$.
:::

## Il toro come curva cubica

::: proposition prop:divl-torus-cubic (Il toro è una cubica piana liscia) {lean="none: this library has not stated the embedding of the torus as a cubic curve yet"}
Sia $X = \mathbb{C}/\Lambda$, e siano $g_2, g_3$ gli invarianti di $\Lambda$. La base $\wp, \wp', 1$ di $L(3 [0])$ dà l'applicazione
$$ \varphi(z) = (\wp(z) : \wp'(z) : 1) , \qquad \varphi(0) = (0 : 1 : 0) . $$ {#eq:divl-torus-cubic}
È un embedding di $X$ in $\mathbb{P}^2$. La sua immagine è la curva proiettiva piana liscia
$$ E : \quad Y^2 Z = 4 X^3 - g_2 X Z^2 - g_3 Z^3 , $$ {#eq:divl-cubic}
e $\varphi \colon X \to E$ è biolomorfa.
:::

::: proof
*L'applicazione.* Per la @prop:divl-torus-spaces le tre funzioni formano una base, e fuori da $[0]$ l'applicazione è l'@eq:divl-torus-cubic. Vicino a $0$ abbiamo $\wp = z^{-2} + \cdots$ e $\wp' = - 2 z^{-3} + \cdots$. Quindi
$$ \varphi(z) = \Big( \frac{\wp}{\wp'} : 1 : \frac{1}{\wp'} \Big) , \qquad \frac{\wp}{\wp'} = - \frac{z}{2} + \cdots , \quad \frac{1}{\wp'} = - \frac{z^3}{2} + \cdots . $$ {#eq:divl-cubic-at-zero}
Questo dà $\varphi(0) = (0 : 1 : 0)$.

*Iniettiva, con immagine $E$.* I punti di $E$ con $Z = 1$ sono i punti della curva affine $y^2 = 4x^3 - g_2 x - g_3$. Per $Z = 0$ l'equazione dà $X = 0$, quindi $(0 : 1 : 0)$ è l'unico altro punto di $E$. Per la @prop:ell-torus-curve, $\varphi$ è una biiezione da $X$ su $E$.

*Immersione.* In $[0]$ il quoziente $\wp/\wp'$ ha derivata $- \frac{1}{2}$ per l'@eq:divl-cubic-at-zero. Per $z \notin \Lambda$ serve $\wp'(z) \neq 0$ oppure $\wp''(z) \neq 0$. Per la @prop:ell-distinct-roots gli zeri di $\wp'$, cioè i semiperiodi, sono semplici. Quindi lì $\wp'' \neq 0$.

*Liscia.* Sia $F = Y^2 Z - 4 X^3 + g_2 X Z^2 + g_3 Z^3$. In $(0 : 1 : 0)$, $F_Z = Y^2 = 1$. In un punto con $Z = 1$ e $F_X = F_Y = 0$ avremmo $y = 0$ e $12 x^2 = g_2$, quindi $x$ sarebbe una radice multipla di $4x^3 - g_2 x - g_3$. Questo polinomio ha radici distinte per la @prop:ell-distinct-roots. Quindi $E$ è liscia. Come immagine di $X$ è connessa, quindi è una superficie di Riemann compatta per il @thm:rsurf-projective-curve. Su $E$ uno dei quozienti delle coordinate è una carta in un intorno di ogni punto. Quindi $\varphi \colon X \to E$ è olomorfa, e un'applicazione olomorfa biiettiva ha inversa olomorfa per il @thm:rsurf-local-normal-form.
:::

Qui gli iperpiani sono rette. Per la parte 3 del @thm:divl-linear-system-map la retta $\alpha X + \beta Y + \gamma Z = 0$ incontra $E$ nei tre punti di un divisore effettivo $[a] + [b] + [c] \sim 3 [0]$, con ripetizioni ammesse. Per la @prop:divl-torus-classes questo significa che $a + b + c = 0$. Quindi tre punti di $E$ sono allineati esattamente quando la loro somma sul toro è $0$ (@fig:divl-cubic). Questa è la costruzione con le corde della legge di gruppo in N5, ora ricavata da un sistema lineare. Una retta per $(0 : 1 : 0)$ diversa da $Z = 0$ è verticale, ed è il caso $c = 0$, $b = -a$. La retta $Z = 0$ è il caso $a = b = c = 0$.

::: figure fig:divl-cubic {fig=g6-divl-cubic width=0.62}
I punti reali della cubica $y^2 = 4x^3 - 4x$ nella carta $Z = 1$. La retta continua la incontra nelle immagini di tre punti $a$, $b$, $c$ del toro con $a + b + c = 0$. La retta verticale tratteggiata la incontra nelle immagini di $c$ e $-c$, e nel punto $(0 : 1 : 0)$ all'infinito, immagine di $0$.
:::

::: check chk:divl-linear-systems
1. Su $\mathbb{P}^1$ descrivi $|2 \infty|$ come spazio proiettivo, e trova il divisore corrispondente al polinomio $z$.
2. Su un toro siano $p \neq q$. Dimostra che $|[p] - [q]|$ è vuoto.
3. Trova i punti del toro nei quali la retta tangente a $E$ incontra $E$ in quel punto con molteplicità $3$.
:::
