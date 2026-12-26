---
title: Funzioni di Hermite
source: content/N8-fourier-analysis/06-plancherel/04-plch-hermite.md
source_hash: "39a72c4f"
translator: agent
reviewed_by: ""
---

La Sezione 6.2 ha trovato che $e^{-\pi x^2}$ e $x e^{-\pi x^2}$ sono autovettori della trasformata, con autovalori $1$ e $-i$. Questa sezione trova un sistema ortonormale completo di autovettori. Allora $\mathcal{F}$ agisce su $L^2(\mathbb{R})$ come una matrice diagonale con elementi $1, -i, -1, i$, ripetuti.

## Polinomi di Hermite

I polinomi di Hermite sono dati dalla formula di Rodrigues
$$ H_n(y) = (-1)^n e^{y^2} \frac{d^n}{dy^n} e^{-y^2} , \qquad n \ge 0 . $$ {#eq:plch-rodrigues}
Deriva ancora una volta $(-1)^n \frac{d^n}{dy^n} e^{-y^2} = H_n(y) e^{-y^2}$ e moltiplica per $-e^{y^2}$. Ottieni
$$ H_{n+1}(y) = 2y H_n(y) - H_n'(y) . $$ {#eq:plch-hermite-step}
Per induzione, $H_n$ è un polinomio reale di grado $n$ con primo coefficiente $2^n$, e $H_n(-y) = (-1)^n H_n(y)$. I primi cinque sono
$$ H_0 = 1 , \quad H_1 = 2y , \quad H_2 = 4y^2 - 2 , \quad H_3 = 8y^3 - 12y , \quad H_4 = 16y^4 - 48y^2 + 12 . $$

Serve anche $H_n' = 2n H_{n-1}$ per $n \ge 1$. Vale per $n = 1$. Supponi che valga per qualche $n \ge 1$. Derivando l'@eq:plch-hermite-step e usando l'@eq:plch-hermite-step con $n - 1$,
$$ H_{n+1}' = 2H_n + 2y H_n' - H_n'' = 2H_n + 2n \big( 2y H_{n-1} - H_{n-1}' \big) = 2(n+1) H_n . $$
Quindi vale per ogni $n \ge 1$, e l'@eq:plch-hermite-step diventa la relazione di ricorrenza a tre termini
$$ H_{n+1}(y) = 2y H_n(y) - 2n H_{n-1}(y) . $$ {#eq:plch-hermite-recurrence}

::: definition def:plch-hermite (Funzioni di Hermite)
Per $n \ge 0$, l'$n$-esima **funzione di Hermite** è
$$ h_n(x) = H_n(\sqrt{2\pi} \, x) \, e^{-\pi x^2} . $$
:::

::: lean def:plch-hermite
:::

Ogni $h_n$ è un polinomio moltiplicato per una gaussiana, quindi appartiene a $\mathcal{S}(\mathbb{R})$. Con $y = \sqrt{2\pi} \, x$ si ha $\pi x^2 = \frac{y^2}{2}$, quindi $h_n(x) = H_n(y) e^{-y^2/2}$, e $h_0(x) = e^{-\pi x^2}$.

## Ortogonalità e trasformata

Sia $m \le n$. Sostituisci $y = \sqrt{2\pi} \, x$, usa l'@eq:plch-rodrigues per $H_n$ e integra per parti $n$ volte. I termini di bordo sono polinomi moltiplicati per $e^{-y^2}$, che si annullano a $\pm\infty$. Quindi
$$ \langle h_m, h_n \rangle = \frac{1}{\sqrt{2\pi}} \int H_m(y) H_n(y) e^{-y^2} \, dy = \frac{1}{\sqrt{2\pi}} \int \Big( \frac{d^n}{dy^n} H_m(y) \Big) e^{-y^2} \, dy . $$
Per $m < n$ la derivata $n$-esima di $H_m$ è $0$. Per $m = n$ è la costante $2^n n!$, e $\int e^{-y^2} dy = \sqrt{\pi}$. Perciò le $h_n$ sono ortogonali, con
$$ \lVert h_n \rVert_2^2 = 2^{n - 1/2} \, n! , \qquad e_n = \frac{h_n}{\lVert h_n \rVert_2} . $$ {#eq:plch-hermite-norm}
La @fig:plch-hermite mostra $e_0$ fino a $e_4$.

La proprietà di autovettore viene da un operatore che alza l'indice. Per $g \in \mathcal{S}(\mathbb{R})$ poni $C g(x) = x g(x) - \frac{1}{2\pi} g'(x)$. Per le regole sulle derivate e sui momenti della @prop:ftr-derivative, la trasformata di $g'$ è $2\pi i \xi \hat g$, e la trasformata di $x g$ è $\frac{i}{2\pi} \hat g'$. Quindi
$$ \widehat{C g}(\xi) = \frac{i}{2\pi} \hat g'(\xi) - i \xi \hat g(\xi) = -i \, C \hat g(\xi) . $$ {#eq:plch-ladder}

::: proposition prop:plch-hermite-transform (Trasformate delle funzioni di Hermite) {lean="none: Mathlib has no Hermite functions"}
Per ogni $n \ge 0$, $\hat h_n = (-i)^n h_n$.
:::

::: proof
Con $y = \sqrt{2\pi} \, x$ si ha $\frac{1}{2\pi} \frac{d}{dx} = \frac{1}{\sqrt{2\pi}} \frac{d}{dy}$, quindi $C = \frac{1}{\sqrt{2\pi}} (y - \frac{d}{dy})$. Per l'@eq:plch-hermite-step,
$$ C h_n = \frac{1}{\sqrt{2\pi}} \big( 2y H_n(y) - H_n'(y) \big) e^{-y^2/2} = \frac{1}{\sqrt{2\pi}} \, h_{n+1} . $$
Procedi per induzione su $n$. Per $n = 0$, $\hat h_0 = h_0$ è la trasformata della gaussiana. Se $\hat h_n = (-i)^n h_n$, allora per l'@eq:plch-ladder
$$ \hat h_{n+1} = \sqrt{2\pi} \, \widehat{C h_n} = -i \sqrt{2\pi} \, C \hat h_n = (-i)^{n+1} \sqrt{2\pi} \, C h_n = (-i)^{n+1} h_{n+1} . $$
:::

::: figure fig:plch-hermite {fig=n8-plch-hermite width=0.95}
Le funzioni di Hermite normalizzate $e_0, \dots, e_4$ su $[-3, 3]$. La funzione $e_n$ ha $n$ zeri e la parità di $n$. In $0$ quelle pari assumono i valori $1.1892$, $-0.8409$ e $0.7282$.
:::

::: theorem thm:plch-hermite-basis (La base di Hermite) {lean="none: Mathlib has no Hermite functions and no Hermite basis of L2 of the line"}
Le funzioni $e_0, e_1, e_2, \dots$ formano un [[complete-orthonormal-system|sistema ortonormale completo]] di $L^2(\mathbb{R})$.
:::

::: proof
Sono ortonormali per l'@eq:plch-hermite-norm. Sia $f \in L^2(\mathbb{R})$ con $\langle h_n, f \rangle = 0$ per ogni $n$. Poiché $H_n$ ha grado $n$ e primo coefficiente $2^n$, ogni potenza $x^k$ è una combinazione di $H_0(\sqrt{2\pi} x), \dots, H_k(\sqrt{2\pi} x)$. Quindi $\int x^k \varphi(x) \, dx = 0$ per ogni $k \ge 0$, dove $\varphi(x) = f(x) e^{-\pi x^2}$.

Fissa $\xi$. Le somme parziali di $e^{-2\pi i x \xi} = \sum_k \frac{(-2\pi i x \xi)^k}{k!}$ sono maggiorate in modulo da $e^{2\pi |x \xi|}$. Per la disuguaglianza di Cauchy-Schwarz,
$$ \int |f(x)| e^{-\pi x^2 + 2\pi |x \xi|} \, dx \le \lVert f \rVert_2 \Big( \int e^{-2\pi x^2 + 4\pi |x \xi|} \, dx \Big)^{1/2} < \infty . $$
Quindi per la convergenza dominata puoi integrare la serie termine a termine, e $\hat \varphi(\xi) = \sum_k \frac{(-2\pi i \xi)^k}{k!} \int x^k \varphi(x) \, dx = 0$. La funzione $\varphi$ è integrabile, quindi $\varphi = 0$ quasi ovunque per il @cor:ftr-injective. Perciò $f = 0$ quasi ovunque, e il sistema è completo per la @def:hilb-complete-system.
:::

::: corollary cor:plch-eigenvalues (La trasformata è diagonale) {lean="none: Mathlib has no Hermite basis and no spectral decomposition of the transform"}
Per $f \in L^2(\mathbb{R})$,
$$ \mathcal{F} f = \sum_{n=0}^{\infty} (-i)^n \langle e_n, f \rangle \, e_n . $$
Gli autovalori di $\mathcal{F}$ sono $1, -i, -1, i$ (@fig:plch-eigenvalues). L'autospazio di $(-i)^k$ è il sottospazio chiuso generato dalle $e_n$ con $n \equiv k \pmod 4$, e $L^2(\mathbb{R})$ è la somma ortogonale dei quattro autospazi. Inoltre $\mathcal{F}^4 = I$, e $\mathcal{F}^2 f(x) = f(-x)$.
:::

::: proof
Per il @thm:hilb-parseval, $f = \sum \langle e_n, f \rangle e_n$. Applica l'operatore lineare continuo $\mathcal{F}$ e usa la @prop:plch-hermite-transform. Allora $\langle e_n, \mathcal{F} f \rangle = (-i)^n \langle e_n, f \rangle$. Se $\mathcal{F} f = \lambda f$ con $f \ne 0$, scegli $n$ tale che $\langle e_n, f \rangle \ne 0$; confrontando i coefficienti ottieni $\lambda = (-i)^n$. Ognuno dei quattro valori viene assunto, da $e_0, e_1, e_2, e_3$. E $\mathcal{F} f = (-i)^k f$ esattamente quando $\langle e_n, f \rangle = 0$ per ogni $n \not\equiv k \pmod 4$. Poiché $(-i)^{4n} = 1$, $\mathcal{F}^4 f = f$. Infine $(-i)^{2n} = (-1)^n$ e $e_n(-x) = (-1)^n e_n(x)$, quindi $\mathcal{F}^2 f = \sum \langle e_n, f \rangle e_n(-x) = f(-x)$.
:::

::: figure fig:plch-eigenvalues {fig=n8-plch-eigenvalues width=0.6}
I quattro autovalori $1, -i, -1, i$ di $\mathcal{F}$ sulla circonferenza unitaria, ciascuno con le funzioni di Hermite nel proprio autospazio. La trasformata ruota ogni $e_n$ dell'angolo $-\frac{n\pi}{2}$.
:::

Per l'@exr:plch-oscillator le $h_n$ sono anche autofunzioni dell'oscillatore armonico $-\frac{d^2}{dx^2} + 4\pi^2 x^2$, che commuta con $\mathcal{F}$.

## Calcolo delle funzioni di Hermite

Per $n$ e $|y|$ grandi il polinomio $H_n(y)$ è troppo grande per i numeri in virgola mobile (overflow) ed $e^{-y^2/2}$ è troppo piccolo (underflow), quindi non puoi calcolare il loro prodotto, anche quando $e_n$ ha un valore moderato. Dividi invece l'@eq:plch-hermite-recurrence per $(2^{n+1} (n+1)!)^{1/2}$. Con $u_n = H_n(y) e^{-y^2/2} / (2^n n!)^{1/2}$ diventa
$$ u_{n+1} = \sqrt{\tfrac{2}{n+1}} \, y \, u_n - \sqrt{\tfrac{n}{n+1}} \, u_{n-1} , \qquad e_n(x) = 2^{1/4} \, u_n(\sqrt{2\pi} \, x) , $$
per l'@eq:plch-hermite-norm. I numeri $u_n$ restano di grandezza moderata.

::: algorithm alg:plch-hermite (Funzioni di Hermite con la ricorrenza normalizzata)
1. in ingresso un numero $n \ge 1$ di funzioni e un punto $x$
2. poni $y = \sqrt{2\pi} \, x$, $u_{-1} = 0$ e $u_0 = e^{-y^2/2}$
3. per $k = 0, \dots, n-2$, poni $u_{k+1} = \sqrt{2/(k+1)} \, y \, u_k - \sqrt{k/(k+1)} \, u_{k-1}$
4. restituisci $e_k(x) = 2^{1/4} u_k$ per $k = 0, \dots, n-1$
:::

```go file=examples/N8/plancherel/plancherel.go region=hermite
y := math.Sqrt(2*math.Pi) * x
prev, cur := 0.0, math.Exp(-y*y/2)
for k := 0; k < n; k++ {
    e[k] = math.Pow(2, 0.25) * cur
    next := math.Sqrt(2/float64(k+1))*y*cur - math.Sqrt(float64(k)/float64(k+1))*prev
    prev, cur = cur, next
}
```

L'esercizio al computer usa l'algoritmo per controllare l'ortonormalità e la @prop:plch-hermite-transform per le prime $20$ funzioni.

::: check chk:plch-hermite
1. Calcola $H_2$ da $H_1$ con l'@eq:plch-hermite-step, e $H_3$ con l'@eq:plch-hermite-recurrence.
2. Quanto vale $\lVert h_2 \rVert_2^2$?
3. Sia $f = e_1 + e_3$. Calcola $\mathcal{F} f$ e stabilisci se $f$ è un autovettore.
:::
