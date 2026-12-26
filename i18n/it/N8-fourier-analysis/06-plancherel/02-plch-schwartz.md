---
title: Il teorema di Plancherel sullo spazio di Schwartz
source: content/N8-fourier-analysis/06-plancherel/02-plch-schwartz.md
source_hash: "aaffee01"
translator: agent
reviewed_by: ""
---

Sullo spazio di Schwartz tutto converge, e la trasformata è una biiezione di $\mathcal{S}(\mathbb{R}^n)$ su se stesso per l'inversione di Fourier (@thm:ftr-inversion). L'identità della Sezione 6.1 segue quindi dalla formula di moltiplicazione $\int \hat \varphi \, \psi = \int \varphi \, \hat \psi$ del @thm:ftr-multiplication, che vale per tutte le funzioni integrabili $\varphi$ e $\psi$.

::: theorem thm:plch-schwartz (Teorema di Plancherel su $\mathcal{S}(\mathbb{R}^n)$)
Siano $f, g \in \mathcal{S}(\mathbb{R}^n)$. Allora
$$ \int_{\mathbb{R}^n} \overline{\hat f(\xi)} \, \hat g(\xi) \, d\xi = \int_{\mathbb{R}^n} \overline{f(x)} \, g(x) \, dx , $$ {#eq:plch-schwartz}
cioè $\langle \hat f, \hat g \rangle = \langle f, g \rangle$. In particolare $\lVert \hat f \rVert_2 = \lVert f \rVert_2$.
:::

::: proof
Sia $\psi = \overline{\hat f}$. Appartiene a $\mathcal{S}(\mathbb{R}^n)$, perché ci appartiene $\hat f$ per il @thm:ftr-schwartz-invariant. Portando il coniugio dentro l'integrale,
$$ \hat \psi(x) = \int \overline{\hat f(\xi)} \, e^{-2\pi i x \cdot \xi} \, d\xi = \overline{\int \hat f(\xi) \, e^{2\pi i x \cdot \xi} \, d\xi} = \overline{f(x)} , $$
per l'inversione di Fourier su $\mathcal{S}(\mathbb{R}^n)$. Sia $g$ che $\psi$ sono integrabili, quindi la formula di moltiplicazione dà $\int \hat g \, \psi = \int g \, \hat \psi$. Questa è l'@eq:plch-schwartz. Per $g = f$ dice che $\lVert \hat f \rVert_2^2 = \lVert f \rVert_2^2$.
:::

::: lean thm:plch-schwartz
:::

Anche la trasformata inversa conserva le norme, poiché $\check g(x) = \hat g(-x)$ e la riflessione $x \mapsto -x$ conserva gli integrali. La dimostrazione usa l'inversione, e la dimostrazione del @thm:ftr-inversion si basa sulla gaussiana.

## Due esempi

Sia $a > 0$ e $f(x) = e^{-\pi a |x|^2}$ su $\mathbb{R}^n$. Per il @thm:ftr-gaussian, $\hat f(\xi) = a^{-n/2} e^{-\pi |\xi|^2 / a}$. Con $\int_{\mathbb{R}^n} e^{-\pi b |x|^2} \, dx = b^{-n/2}$ per $b > 0$,
$$ \lVert f \rVert_2^2 = (2a)^{-n/2} , \qquad \lVert \hat f \rVert_2^2 = a^{-n} \Big( \frac{2}{a} \Big)^{-n/2} = (2a)^{-n/2} . $$
Un valore grande di $a$ rende $f$ stretta e $\hat f$ larga e bassa, e i due effetti si bilanciano. In generale, per $\delta > 0$, $f(\delta x)$ ha trasformata $\delta^{-n} \hat f(\xi / \delta)$, e la dilatazione $f \mapsto \delta^{n/2} f(\delta x)$ conserva sia la norma di $f$ sia la norma di $\hat f$.

Sulla retta, sia $f(x) = x e^{-\pi x^2}$. Per la regola sui momenti della @prop:ftr-derivative, $\hat f$ è $\frac{i}{2\pi}$ per la derivata di $e^{-\pi \xi^2}$, quindi $\hat f(\xi) = -i \xi e^{-\pi \xi^2} = -i f(\xi)$. Le due norme coincidono, come deve essere, e $f$ è un autovettore della trasformata con autovalore $-i$. La Sezione 6.4 trova tutti questi autovettori.

La costante nel teorema dipende dalla convenzione. Se $F(\xi) = \int f(x) e^{-i x \xi} \, dx$ sulla retta, allora $F(\xi) = \hat f(\frac{\xi}{2\pi})$, e la sostituzione $\xi = 2\pi \eta$ dà
$$ \int_{-\infty}^{\infty} |F(\xi)|^2 \, d\xi = 2\pi \int_{-\infty}^{\infty} |f(x)|^2 \, dx . $$ {#eq:plch-other-convention}

## Il sottospazio denso

Per la @prop:ftr-schwartz-dense, $C_c^\infty(\mathbb{R}^n)$ è denso in $L^2(\mathbb{R}^n)$ ed è contenuto in $\mathcal{S}(\mathbb{R}^n)$. Quindi lo spazio di Schwartz è un sottospazio denso di $L^2(\mathbb{R}^n)$. Lì $f \mapsto \hat f$ è una biiezione lineare del sottospazio su se stesso e, per il @thm:plch-schwartz, conserva i prodotti scalari. Un'applicazione con queste proprietà su un sottospazio denso di uno spazio di Hilbert si estende a tutto lo spazio, e la Sezione 6.3 svolge questo passaggio.

Il teorema vale anche su $L^1(\mathbb{R}^n) \cap L^2(\mathbb{R}^n)$, per la Sezione 6.3, e l'@exr:plch-gauss-proof lo dimostra direttamente con le gaussiane.

::: check chk:plch-schwartz
1. Controlla l'@eq:plch-schwartz per $f = g = e^{-\pi x^2}$ sulla retta.
2. Dimostra che $\lVert \check g \rVert_2 = \lVert g \rVert_2$ per $g \in \mathcal{S}(\mathbb{R}^n)$.
3. Per $f(x) = x e^{-\pi x^2}$, calcola $\lVert f \rVert_2^2$ a partire da $\int x^2 e^{-b x^2} \, dx = \frac{\sqrt{\pi}}{2 b^{3/2}}$.
:::
