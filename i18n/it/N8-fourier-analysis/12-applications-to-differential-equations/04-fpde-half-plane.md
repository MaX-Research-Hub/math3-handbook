---
title: L'equazione di Laplace in un semipiano
source: content/N8-fourier-analysis/12-applications-to-differential-equations/04-fpde-half-plane.md
source_hash: "99738fb2"
translator: agent
reviewed_by: ""
---

Sia $U = \{ (x, y) : x \in \mathbb{R}, \ y > 0 \}$ il semipiano superiore. Cerchiamo una funzione armonica $u$ su $U$ con $u = f$ sulla retta $y = 0$: una temperatura stazionaria, assegnata sul bordo. Il fattore $e^{-2\pi y|\xi|}$ della tabella è la trasformata di un nucleo di N5, *Analisi complessa*, per la parte 4 dell'@ex:ftr-four e un cambio di scala.

::: definition def:fpde-half-plane-kernel (Nucleo di Poisson per il semipiano)
Il **nucleo di Poisson per il semipiano** è la famiglia di funzioni
$$ P_y(x) = \frac{1}{\pi} \, \frac{y}{x^2 + y^2} , \qquad y > 0 , \qquad \text{con }  \hat P_y(\xi) = e^{-2\pi y |\xi|} . $$ {#eq:fpde-half-plane-kernel}
:::

::: lean def:fpde-half-plane-kernel
:::

N5 indica questo nucleo con $Q_y$. Valgono $P_y > 0$, $\int P_y = \hat P_y(0) = 1$ e $P_y(x) = y^{-1} P_1(x/y)$. Quindi puoi applicare il @lem:fpde-means con $\varepsilon = y$. Il prodotto dei fattori dà $P_y * P_{y'} = P_{y + y'}$. Con $z = x + iy$ vale $P_y(x) = -\frac1\pi \operatorname{Im} \frac1z$, che è armonica su $U$. Il nucleo decade solo come $x^{-2}$ (@fig:fpde-half-plane).

::: figure fig:fpde-half-plane {fig=n8-fpde-half-plane width=0.8}
Il nucleo di Poisson per il semipiano alle altezze $y = 0.1$, $0.5$ e $1$. I valori in $x = 0$ sono $\frac{1}{\pi y} = 3.183$, $0.637$ e $0.318$, e ogni area è $1$.
:::

::: theorem thm:fpde-half-plane (Il problema di Dirichlet nel semipiano) {lean="none: Mathlib has no Poisson integral for the half-plane"}
1. Sia $f$ limitata e continua su $\mathbb{R}$. Allora $u(x, y) = (P_y * f)(x)$ è armonica su $U$ con $|u| \le \sup |f|$, e $u(x, y) \to f(x_0)$ per $(x, y) \to (x_0, 0)$. È l'unica funzione armonica limitata su $U$ con questi valori al bordo.
2. Sia $f \in L^p(\mathbb{R})$ con $1 \le p < \infty$. Allora $u(x, y) = (P_y * f)(x)$ è armonica su $U$, $\lVert u(\cdot, y) \rVert_p \le \lVert f \rVert_p$, e $u(\cdot, y) \to f$ in $L^p$ per $y \to 0$.
3. Per $f \in L^2(\mathbb{R})$ vale $\mathcal{F} u(\cdot, y) = e^{-2\pi y|\xi|} \mathcal{F} f$.
:::

::: proof
Per $(x, y)$ in un compatto di $U$, le derivate di $P_y(x - s)$ rispetto a $x$ e $y$ sono al più $\frac{C}{1 + s^2}$, e questa funzione di $s$ appartiene a ogni $L^q$. Quindi per $f$ limitata e per $f \in L^p$ possiamo derivare sotto il segno di integrale, e $u$ è armonica come il nucleo. Le maggiorazioni e i limiti seguono dal @lem:fpde-means.

Per l'unicità, sia $w$ la differenza di due soluzioni limitate con gli stessi valori al bordo. Possiamo supporre $w$ reale. Se poni $w = 0$ per $y = 0$, $w$ è continua sul semipiano chiuso. Per il @thm:harm-schwarz-reflection si estende a una funzione armonica su $\mathbb{C}$ ponendo $w(x, -y) = -w(x, y)$. L'estensione è limitata, quindi è costante per il @cor:harm-liouville, e la costante è $0$.

Per la parte 3, il @thm:ftr-convolution dà la formula per $f \in \mathcal{S}(\mathbb{R})$. Entrambi i membri sono continui in $f$ rispetto alla norma di $L^2$, e $\mathcal{S}(\mathbb{R})$ è denso in $L^2$.
:::

L'ipotesi che $u$ sia limitata serve: $u(x, y) = y$ è armonica, e vale $0$ sulla retta.

::: remark rem:fpde-corner (Perché non tutti i dati temperati)
La funzione $e^{-2\pi y|\xi|}$ ha un punto angoloso in $\xi = 0$, quindi non ha crescita temperata. Il suo prodotto con una $\hat f \in \mathcal{S}'(\mathbb{R})$ qualsiasi non è definito. L'integrale mostra lo stesso limite: per $f(x) = x^2$ il prodotto $P_y(x - s) \, s^2$ tende a $\frac y\pi$ per $|s| \to \infty$, e l'integrale diverge.
:::

## Dal disco al semipiano

N5 trova le funzioni armoniche nel disco unitario con il @thm:harm-poisson-formula. L'applicazione $\phi(z) = \frac{z - i}{z + i}$ manda $U$ sul disco, $i$ in $0$, e la retta sulla circonferenza private del punto $1$. Un punto $s$ della retta va in $e^{i\theta} = \phi(s)$, con $\frac{d\theta}{ds} = \frac{\phi'(s)}{i \, \phi(s)} = \frac{2}{(s + i)(s - i)} = \frac{2}{1 + s^2}$. Per $z \in U$ vale $1 - |\phi(z)|^2 = \frac{4y}{|z + i|^2}$ e $|\phi(s) - \phi(z)|^2 = \frac{4 |s - z|^2}{(1 + s^2) |z + i|^2}$. Quindi il nucleo del disco si trasforma nel nostro:
$$ \frac{1}{2\pi} \, \frac{1 - |\phi(z)|^2}{|\phi(s) - \phi(z)|^2} \, d\theta = \frac1\pi \, \frac{y}{|s - z|^2} \, ds = P_y(x - s) \, ds . $$
Una funzione armonica resta armonica dopo un cambio di variabile olomorfo.

## La funzione coniugata

Su $U$ una funzione armonica reale $u$ è la parte reale di una funzione olomorfa $u + iv$. Quali sono i valori al bordo di $v$? Sia
$$ \tilde P_y(x) = \frac1\pi \, \frac{x}{x^2 + y^2} , \qquad \text{quindi} \qquad P_y(x) + i \tilde P_y(x) = \frac{i}{\pi z} , \quad z = x + iy . $$

::: proposition prop:fpde-conjugate (La trasformata di Hilbert come valore al bordo) {lean="none: Mathlib has no Hilbert transform and no conjugate Poisson kernel"}
Sia $f \in L^2(\mathbb{R})$ reale, $u(\cdot, y) = P_y * f$ e $v(\cdot, y) = \tilde P_y * f$. Allora $u + iv$ è olomorfa su $U$, $v(\cdot, y) = P_y * (Hf)$, e $v(\cdot, y) \to Hf$ in $L^2$ per $y \to 0$.
:::

::: proof
Vale $(u + iv)(z) = \frac i\pi \int \frac{f(s)}{z - s} \, ds$. Questa è olomorfa su $U$, poiché possiamo derivare sotto il segno di integrale. La funzione $\tilde P_y$ appartiene a $L^2(\mathbb{R})$. La sua trasformata è $-i \operatorname{sgn}(\xi) \, e^{-2\pi y|\xi|}$, perché la trasformata inversa di quella funzione è
$$ 2 \operatorname{Re} \Big( -i \int_0^\infty e^{-2\pi(y - ix)\xi} \, d\xi \Big) = \operatorname{Re} \frac{-i}{\pi (y - ix)} = \frac1\pi \, \frac{x}{x^2 + y^2} . $$
Per la @prop:plch-product, $\tilde P_y * f$ è la trasformata inversa di $-i \operatorname{sgn}(\xi) e^{-2\pi y|\xi|} \mathcal{F} f = e^{-2\pi y|\xi|} \mathcal{F}(Hf)$. Per il @thm:fpde-half-plane questa è $P_y * (Hf)$, e tende a $Hf$ in $L^2$.
:::

::: example ex:fpde-conjugate (Una coppia di funzioni coniugate)
Sia $f(x) = \frac{1}{1 + x^2} = \pi P_1(x)$. Allora $P_y * f = \pi P_{1 + y}$, quindi
$$ u(x, y) = \frac{1 + y}{x^2 + (1 + y)^2} , \qquad v(x, y) = \frac{x}{x^2 + (1 + y)^2} , \qquad u + iv = \frac{i}{z + i} . $$
Per $y = 0$ leggi $Hf(x) = \frac{x}{1 + x^2}$, senza valore principale.
:::

::: check chk:fpde-half-plane
1. Trova la funzione armonica limitata su $U$ con valori al bordo $\cos x$.
2. Quali funzioni armoniche su $U$ hanno valori al bordo $0$ e soddisfano $0 \le u \le y$?
3. Sia $f \in L^2(\mathbb{R})$ reale. Confronta $\lVert u(\cdot, y) \rVert_2$ e $\lVert v(\cdot, y) \rVert_2$.
:::
