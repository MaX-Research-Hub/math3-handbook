---
title: Derivate e convergenza
source: content/N7-functional-analysis/12-schwartz-distributions/06-lcvx-derivatives.md
source_hash: "8617103d"
translator: agent
reviewed_by: ""
---

L'integrazione per parti sposta una derivata sulla funzione test, con un segno. Per una distribuzione questa è la definizione.

::: definition def:lcvx-derivative (Derivata di una distribuzione)
Sia $u \in \mathcal{D}'(\Omega)$ e sia $\alpha$ un multi-indice. La **derivata di una distribuzione** $u$ di ordine $\alpha$ è
$$ \langle \partial^\alpha u , \varphi \rangle = (-1)^{|\alpha|} \langle u , \partial^\alpha \varphi \rangle \qquad (\varphi \in C_c^\infty(\Omega)) . $$ {#eq:lcvx-derivative}
:::

::: lean def:lcvx-derivative
:::

Se $|\langle u, \varphi \rangle| \le C p_m(\varphi)$ su $\mathcal{D}_K$, allora $|\langle \partial^\alpha u, \varphi \rangle| \le C p_{m + |\alpha|}(\varphi)$ su $\mathcal{D}_K$. Quindi ogni distribuzione ha derivate di ogni ordine, e $\partial^\alpha \partial^\beta u = \partial^{\alpha + \beta} u$. Se $g \in C^k(\Omega)$ e $|\alpha| \le k$, allora $\partial^\alpha u_g = u_{\partial^\alpha g}$, per l'integrazione per parti e il teorema di Fubini.

Su $\mathbb{R}$, $\langle \delta', \varphi \rangle = - \varphi'(0)$, e in generale $\langle \partial^\alpha \delta, \varphi \rangle = (-1)^{|\alpha|} \partial^\alpha \varphi(0)$. Quindi per la @prop:lcvx-point-support una distribuzione con supporto in $0$ è una somma finita $\sum_{|\alpha| \le m} (-1)^{|\alpha|} c_\alpha \, \partial^\alpha \delta$.

## Salti, punti angolosi e logaritmi

Sia $H = \mathbf{1}_{(0, \infty)}$ la funzione di Heaviside su $\mathbb{R}$.

::: proposition prop:lcvx-heaviside (Tre derivate sulla retta)
1. $H' = \delta$.
2. $\big( \frac12 |x| \big)' = \frac12 \operatorname{sign} x$ e $\big( \frac12 |x| \big)'' = \delta$.
3. $(\log |x|)' = \operatorname{pv} \frac{1}{x}$.
:::

::: proof
Parte 1. $\langle H', \varphi \rangle = - \int_0^\infty \varphi'(x) \, dx = \varphi(0)$.

Parte 2. Integra per parti su ogni semiretta. I termini di bordo si annullano, in $0$ per il fattore $x$:
$$ - \int_0^\infty \frac{x}{2} \varphi'(x) \, dx = \int_0^\infty \frac12 \varphi(x) \, dx , \qquad - \int_{-\infty}^0 \frac{-x}{2} \varphi'(x) \, dx = - \int_{-\infty}^0 \frac12 \varphi(x) \, dx . $$
Quindi $(\frac12 |x|)' = \frac12 \operatorname{sign} x = H - \frac12$, e la parte 1 dà $(\frac12 |x|)'' = H' = \delta$.

Parte 3. La funzione $\log |x|$ è localmente integrabile, quindi per la convergenza dominata
$$ \langle (\log |x|)', \varphi \rangle = - \int \log |x| \, \varphi'(x) \, dx = - \lim_{\varepsilon \to 0} \int_{|x| \ge \varepsilon} \log |x| \, \varphi'(x) \, dx . $$
L'integrazione per parti su $[\varepsilon, \infty)$ e su $(-\infty, -\varepsilon]$ dà
$$ - \int_{|x| \ge \varepsilon} \log |x| \, \varphi'(x) \, dx = \log \varepsilon \, \big( \varphi(\varepsilon) - \varphi(-\varepsilon) \big) + \int_{|x| \ge \varepsilon} \frac{\varphi(x)}{x} \, dx . $$
Il primo termine è al più $2 \varepsilon |\log \varepsilon| \sup |\varphi'|$, che tende a $0$. Il secondo tende a $\langle \operatorname{pv} \frac1x, \varphi \rangle$.
:::

::: lean prop:lcvx-heaviside
:::

La parte 2 è di nuovo l'@eq:lcvx-corner. La derivata vede un salto come una delta, e un punto angoloso come un salto della derivata (@exr:lcvx-jump).

## Moltiplicazione per funzioni lisce

Sia $a \in C^\infty(\Omega)$ e $u \in \mathcal{D}'(\Omega)$. Il prodotto è
$$ \langle a u , \varphi \rangle = \langle u , a \varphi \rangle . $$
È una distribuzione, poiché $p_m(a \varphi) \le c \, p_m(\varphi)$ su $\mathcal{D}_K$ per la regola di Leibniz. Per $u = u_g$ è $a g$. La regola di Leibniz vale:
$$ \langle \partial_j (a u), \varphi \rangle = - \langle u, a \, \partial_j \varphi \rangle = - \langle u, \partial_j (a \varphi) - (\partial_j a) \varphi \rangle = \langle a \, \partial_j u + (\partial_j a) u , \varphi \rangle . $$
Per la delta, $a \delta = a(0) \delta$. Due distribuzioni in generale non hanno un prodotto: $(n \mathbf{1}_{[0, 1/n]})^2$ non ha limite.

## Convergenza delle distribuzioni

Una successione $u_j \in \mathcal{D}'(\Omega)$ converge a $u$ se $\langle u_j, \varphi \rangle \to \langle u, \varphi \rangle$ per ogni funzione test $\varphi$. Questa è la **convergenza delle distribuzioni**. Due fatti la rendono facile da usare.

1. Se $u_j \to u$, allora $\partial^\alpha u_j \to \partial^\alpha u$ per ogni $\alpha$, per l'@eq:lcvx-derivative con $\partial^\alpha \varphi$ al posto di $\varphi$.
2. Se $\langle u_j, \varphi \rangle$ converge per ogni $\varphi$, i limiti definiscono una distribuzione, per la parte 2 del @thm:lcvx-frechet-baire su ogni spazio di Fréchet $\mathcal{D}_K$, con $Y = \mathbb{C}$.

Quindi una serie convergente di distribuzioni si può derivare termine a termine, senza condizioni di convergenza uniforme.

::: proposition prop:lcvx-limits (Due limiti)
Su $\mathbb{R}$, per $n \to \infty$:

1. $\sin(n x) \to 0$ in $\mathcal{D}'(\mathbb{R})$;
2. $n \mathbf{1}_{[0, 1/n]} \to \delta$ in $\mathcal{D}'(\mathbb{R})$.
:::

::: proof
Parte 1. L'integrazione per parti dà
$$ \Big| \int \sin(n x) \, \varphi(x) \, dx \Big| = \Big| \frac1n \int \cos(n x) \, \varphi'(x) \, dx \Big| \le \frac1n \int |\varphi'| \, dx , $$
che tende a $0$.

Parte 2. Poiché $n \int_0^{1/n} dx = 1$,
$$ \Big| n \int_0^{1/n} \varphi(x) \, dx - \varphi(0) \Big| \le n \int_0^{1/n} |\varphi(x) - \varphi(0)| \, dx \le \sup_{0 \le x \le 1/n} |\varphi(x) - \varphi(0)| , $$
che tende a $0$ perché $\varphi$ è continua.
:::

::: lean prop:lcvx-limits
:::

La @fig:lcvx-delta mostra la parte 2 e le gaussiane di ampiezza decrescente (@exr:lcvx-approx-identity). La @fig:lcvx-sin mostra la parte 1: $\sin(n x)$ converge solo nei multipli di $\pi$, eppure gli accoppiamenti tendono a $0$.

::: figure fig:lcvx-delta {fig=n7-lcvx-delta width=0.95}
A sinistra: le funzioni $n \mathbf{1}_{[0, 1/n]}$ per $n = 1$, $4$ e $16$, ciascuna di area $1$. A destra: le gaussiane $e^{-x^2/(2 s^2)} / (s \sqrt{2 \pi})$ per $s = 1$, $0.3$ e $0.1$.
:::

::: figure fig:lcvx-sin {fig=n7-lcvx-sin width=0.95}
A sinistra: il prodotto $\sin(20 x) \, \varphi(x)$ per una funzione test $\varphi$, con $\pm \varphi$ come inviluppo (linee tratteggiate). A destra: l'accoppiamento $\int \sin(n x) \, \varphi(x) \, dx$ per $n = 1, \dots, 30$.
:::

## Il pettine di Dirac

Le delta nei punti $2 \pi k$, $k \in \mathbb{Z}$, si sommano in una distribuzione $\sum_k \delta_{2 \pi k}$, poiché il supporto di una funzione test contiene solo un numero finito di questi punti. È un limite di polinomi trigonometrici:
$$ \frac{1}{2 \pi} \sum_{|k| \le N} e^{i k x} \to \sum_{k \in \mathbb{Z}} \delta_{2 \pi k} \qquad \text{in } \mathcal{D}'(\mathbb{R}) \text{ per } N \to \infty . $$ {#eq:lcvx-comb}
Enunciamo questo fatto senza dimostrazione. Accoppiato con $\varphi$, è la formula di somma di Poisson $\sum_k \varphi(2 \pi k) = \frac{1}{2 \pi} \sum_k \int \varphi(x) e^{i k x} \, dx$, che N8 dimostra. La @fig:lcvx-comb mostra le somme parziali. Crescono nei punti $2 \pi k$ e oscillano in mezzo.

::: figure fig:lcvx-comb {fig=n7-lcvx-comb width=0.95}
Le somme parziali $\frac{1}{2 \pi} \sum_{|k| \le N} e^{i k x}$ per $N = 3$ e $N = 10$ su $[-8, 8]$. I picchi in $0$ e $\pm 2 \pi$ hanno altezza $(2 N + 1)/(2 \pi)$.
:::

::: check chk:lcvx-derivatives
1. Calcola $\langle \delta'', \varphi \rangle$ e $\langle x \delta'', \varphi \rangle$. Scrivi $x \delta''$ tramite $\delta'$.
2. Trova la derivata seconda di $|x|$ su $\mathbb{R}$ come distribuzione.
3. $\cos(n x)$ converge in $\mathcal{D}'(\mathbb{R})$? E $n \cos(n x)$?
:::
