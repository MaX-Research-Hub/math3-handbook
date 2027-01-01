---
title: Spazi di Hilbert a nucleo riproducente
source: content/C5-data-analysis/11-kernel-methods/03-krn-rkhs.md
source_hash: "f3573273"
translator: agent
reviewed_by: ""
---

Un metodo kernel adatta una funzione ai dati, come la funzione di decisione di un classificatore. Questa sezione costruisce uno spazio completo di queste funzioni con un prodotto scalare derivato dal kernel. La costruzione dimostra che ogni kernel definito positivo è un prodotto scalare di caratteristiche.

## La definizione

Uno spazio vettoriale di funzioni $\mathcal{X} \to \mathbb{R}$ ha la somma e il prodotto per scalare punto per punto, $(f + g)(x) = f(x) + g(x)$ e $(a f)(x) = a f(x)$. Uno spazio con prodotto scalare completo è uno spazio con prodotto scalare (@def:inner-product-space) che, come spazio metrico, è completo rispetto alla distanza $\lVert f - g \rVert$.

::: definition def:krn-rkhs (Spazio di Hilbert a nucleo riproducente)
Sia $\mathcal{H}$ uno spazio vettoriale di funzioni $\mathcal{X} \to \mathbb{R}$ con un prodotto scalare $\langle \cdot, \cdot \rangle_{\mathcal{H}}$ rispetto al quale è completo. Una funzione $k \colon \mathcal{X} \times \mathcal{X} \to \mathbb{R}$ è un nucleo riproducente di $\mathcal{H}$ se

1. $k(\cdot, x) \in \mathcal{H}$ per ogni $x \in \mathcal{X}$, e
2. $f(x) = \langle f, k(\cdot, x) \rangle_{\mathcal{H}}$ per ogni $f \in \mathcal{H}$ e ogni $x \in \mathcal{X}$.

Uno spazio dotato di un nucleo riproducente è uno **spazio di Hilbert a nucleo riproducente**, o RKHS. La condizione 2 è la **proprietà riproducente**.
:::

::: lean def:krn-rkhs
:::

La condizione 2 applicata a $f = k(\cdot, y)$ dà $k(x, y) = \langle k(\cdot, y), k(\cdot, x) \rangle_{\mathcal{H}}$. Quindi $k$ è un kernel definito positivo, per la parte 1 della @prop:krn-closure, con la mappa delle caratteristiche $\varphi(x) = k(\cdot, x)$ in $\mathcal{H}$.

Per il kernel lineare $\langle x, y \rangle$ su $\mathbb{R}^p$, lo spazio è l'insieme delle funzioni lineari $f_w(x) = \langle w, x \rangle$ con $\langle f_w, f_v \rangle_{\mathcal{H}} = \langle w, v \rangle$. È completo, come $\mathbb{R}^p$, contiene $k(\cdot, x) = f_x$, e $\langle f_w, f_x \rangle_{\mathcal{H}} = \langle w, x \rangle = f_w(x)$. Quindi la norma di una funzione lineare è la lunghezza del suo vettore dei pesi, la quantità che la macchina a vettori di supporto di C4 minimizza.

## La valutazione è continua

::: proposition prop:krn-evaluation (La norma controlla i valori)
Sia $\mathcal{H}$ un RKHS con kernel $k$. Per ogni $f \in \mathcal{H}$ e $x, y \in \mathcal{X}$,
$$ |f(x)| \le \lVert f \rVert_{\mathcal{H}} \sqrt{k(x, x)} , \qquad |f(x) - f(y)| \le \lVert f \rVert_{\mathcal{H}} \sqrt{k(x, x) + k(y, y) - 2 k(x, y)} . $$
Quindi se $\lVert f_m - f \rVert_{\mathcal{H}} \to 0$, allora $f_m(x) \to f(x)$ in ogni $x$, uniformemente su ogni insieme dove $k(x, x)$ è limitato.
:::

::: proof
Per la proprietà riproducente e la disuguaglianza di Cauchy-Schwarz (@thm:orth-cauchy-schwarz), $|f(x)| = |\langle f, k(\cdot, x) \rangle_{\mathcal{H}}| \le \lVert f \rVert_{\mathcal{H}} \lVert k(\cdot, x) \rVert_{\mathcal{H}}$, e $\lVert k(\cdot, x) \rVert_{\mathcal{H}}^2 = k(x, x)$. Allo stesso modo $f(x) - f(y) = \langle f, k(\cdot, x) - k(\cdot, y) \rangle_{\mathcal{H}}$, e la norma al quadrato di $k(\cdot, x) - k(\cdot, y)$ è $k(x, x) + k(y, y) - 2 k(x, y)$. L'ultima affermazione è la prima stima applicata a $f_m - f$.
:::

::: lean prop:krn-evaluation
:::

Per il kernel gaussiano la seconda stima diventa $|f(x) - f(y)| \le \lVert f \rVert_{\mathcal{H}} \sqrt{2 - 2 k(x, y)}$. Una funzione di norma piccola varia poco tra punti a distanza molto inferiore a $\sigma$. Una penalizzazione sulla norma è quindi una penalizzazione sulla rugosità alla scala $\sigma$, e la @sec:krn-representer la usa proprio così.

## Ogni kernel ha il suo spazio

::: theorem thm:krn-moore-aronszajn (Moore e Aronszajn)
Sia $k$ un kernel definito positivo su $\mathcal{X}$. Esiste un unico RKHS $\mathcal{H}_k$ di funzioni su $\mathcal{X}$ con nucleo riproducente $k$. Lo spazio generato $\mathcal{H}_0$ dalle funzioni $k(\cdot, x)$, $x \in \mathcal{X}$, è denso in $\mathcal{H}_k$.
:::

::: proof
*Un prodotto scalare sullo spazio generato.* Per $f = \sum_i a_i k(\cdot, x_i)$ e $g = \sum_j b_j k(\cdot, y_j)$ in $\mathcal{H}_0$, poni
$$ \langle f, g \rangle_0 = \sum_i \sum_j a_i b_j \, k(x_i, y_j) = \sum_j b_j f(y_j) = \sum_i a_i g(x_i) . $$
L'espressione centrale dipende da $f$ solo attraverso i suoi valori, e quella destra da $g$ solo attraverso i suoi valori. Quindi il numero non dipende da come $f$ e $g$ sono scritti come somme. È bilineare e simmetrico, $\langle f, f \rangle_0 = a^{\mathsf T} K a \ge 0$ per l'@eq:krn-psd, e $\langle f, k(\cdot, x) \rangle_0 = f(x)$. Per ogni reale $t$, $0 \le \langle f + t g, f + t g \rangle_0$, un polinomio di secondo grado in $t$, quindi il suo discriminante dà $\langle f, g \rangle_0^2 \le \langle f, f \rangle_0 \langle g, g \rangle_0$. Con $g = k(\cdot, x)$ questo dà $f(x)^2 \le \langle f, f \rangle_0 \, k(x, x)$. Quindi $\langle f, f \rangle_0 = 0$ implica $f = 0$, e $\mathcal{H}_0$ è uno spazio con prodotto scalare. Le stime della @prop:krn-evaluation valgono in $\mathcal{H}_0$.

*Le successioni di Cauchy convergono punto per punto.* Sia $(f_m)$ una successione di Cauchy in $\mathcal{H}_0$. Per la stima, $|f_m(x) - f_l(x)| \le \lVert f_m - f_l \rVert_0 \sqrt{k(x, x)}$, quindi $(f_m(x))$ è una successione di Cauchy di reali con un limite $f(x)$, per la completezza di $\mathbb{R}$. Affermiamo che se il limite punto per punto è $0$, allora $\lVert f_m \rVert_0 \to 0$. Le norme sono limitate da un certo numero $B$. Dato $\varepsilon > 0$, prendi $N$ tale che $\lVert f_m - f_l \rVert_0 < \varepsilon$ per $m, l \ge N$. Fissa $m \ge N$ e scrivi $f_m = \sum_i a_i k(\cdot, x_i)$. Allora
$$ \lVert f_m \rVert_0^2 = \langle f_m, f_m - f_l \rangle_0 + \sum_i a_i f_l(x_i) \le B \varepsilon + \sum_i a_i f_l(x_i) , $$
e l'ultima somma tende a 0 al crescere di $l$. Quindi $\lVert f_m \rVert_0^2 \le B \varepsilon$ per ogni $m \ge N$.

*Il completamento come funzioni.* Sia $\widehat{\mathcal{H}}$ il completamento dello spazio metrico $\mathcal{H}_0$, cioè l'insieme delle classi delle sue successioni di Cauchy (@thm:cmpl-completion-exists). Manda la classe di $(f_m)$ nel limite punto per punto $f$. Due successioni nella stessa classe differiscono per una successione di norme tendenti a 0, quindi hanno lo stesso limite per la stima. Due successioni con lo stesso limite differiscono per una successione di Cauchy con limite 0, quindi stanno nella stessa classe per l'affermazione appena dimostrata. Quindi la mappa è ben definita e iniettiva, ed è lineare. Sia $\mathcal{H}_k$ la sua immagine, con $\langle f, g \rangle = \lim_m \langle f_m, g_m \rangle_0$. Il limite esiste, poiché per la disuguaglianza di Cauchy-Schwarz
$$ |\langle f_m, g_m \rangle_0 - \langle f_l, g_l \rangle_0| \le \lVert f_m - f_l \rVert_0 \lVert g_m \rVert_0 + \lVert f_l \rVert_0 \lVert g_m - g_l \rVert_0 . $$
Il limite non dipende dai rappresentanti: se $(f'_m)$ sta nella classe di $(f_m)$, allora $|\langle f_m - f'_m, g_m \rangle_0| \le \lVert f_m - f'_m \rVert_0 \lVert g_m \rVert_0 \to 0$, e allo stesso modo per $g$. Il limite è bilineare, simmetrico e $\ge 0$, con $\lVert f \rVert = \lim_m \lVert f_m \rVert_0$, la distanza nel completamento. Se $\lVert f \rVert = 0$, allora la classe di $(f_m)$ è la classe di 0, quindi $f = 0$ perché la mappa verso le funzioni è iniettiva. Quindi questo è un prodotto scalare, $\mathcal{H}_k$ è completo, e $\mathcal{H}_0$, l'immagine delle successioni costanti, vi è denso. Per $f$ limite di $(f_m)$, $\langle f, k(\cdot, x) \rangle = \lim_m \langle f_m, k(\cdot, x) \rangle_0 = \lim_m f_m(x) = f(x)$. Quindi $\mathcal{H}_k$ è un RKHS con kernel $k$.

*Unicità.* Sia $\mathcal{G}$ un RKHS con kernel $k$. Contiene $\mathcal{H}_0$, con $\langle k(\cdot, x), k(\cdot, y) \rangle_{\mathcal{G}} = k(x, y)$, quindi con il prodotto scalare $\langle \cdot, \cdot \rangle_0$. Una successione di Cauchy di $\mathcal{H}_0$ converge in $\mathcal{G}$, e per la @prop:krn-evaluation il suo limite in $\mathcal{G}$ è il suo limite punto per punto. Quindi $\mathcal{G}$ contiene $\mathcal{H}_k$ con lo stesso prodotto scalare, e $\mathcal{H}_k$ è chiuso in $\mathcal{G}$, essendo completo. Sia $g \in \mathcal{G}$, sia $d$ la sua distanza da $\mathcal{H}_k$, e prendi $h_m \in \mathcal{H}_k$ con $\lVert g - h_m \rVert_{\mathcal{G}} \to d$. La legge del parallelogramma dà
$$ \tfrac14 \lVert h_m - h_l \rVert^2 = \tfrac12 \lVert g - h_m \rVert^2 + \tfrac12 \lVert g - h_l \rVert^2 - \big\lVert g - \tfrac12 (h_m + h_l) \big\rVert^2 \le \tfrac12 \lVert g - h_m \rVert^2 + \tfrac12 \lVert g - h_l \rVert^2 - d^2 , $$
che tende a 0. Quindi $h_m$ converge a un certo $h \in \mathcal{H}_k$ con $\lVert g - h \rVert = d$. Per $u \in \mathcal{H}_k$ e $t$ reale, $\lVert g - h - t u \rVert^2 \ge d^2$, quindi $\langle g - h, u \rangle_{\mathcal{G}} = 0$. Con $u = k(\cdot, x)$ questo dà $(g - h)(x) = 0$ per ogni $x$. Quindi $g = h \in \mathcal{H}_k$, e $\mathcal{G} = \mathcal{H}_k$.
:::

::: lean thm:krn-moore-aronszajn
:::

Il teorema risponde alla domanda della @sec:krn-opening. Una funzione $k$ è il prodotto scalare di una certa mappa delle caratteristiche esattamente quando è un kernel definito positivo, e $\varphi(x) = k(\cdot, x) \in \mathcal{H}_k$ è una sua mappa delle caratteristiche.

## Teorema di Mercer

Su un intervallo compatto un kernel continuo ha una mappa delle caratteristiche fatta di autofunzioni, come una matrice di Gram ne ha una fatta di autovettori per il teorema spettrale.

::: theorem thm:krn-mercer (Mercer) {lean="none: Mathlib has no spectral theorem for a compact self-adjoint integral operator on L^2 with continuous eigenfunctions, on which the series of Mercer rests"}
Sia $k$ un kernel continuo definito positivo su $[a, b]$, e sia $T f(x) = \int_a^b k(x, y) f(y) \, dy$ per $f$ continua. Esistono numeri $\mu_1 \ge \mu_2 \ge \dots \ge 0$ e funzioni continue $e_1, e_2, \dots$ con $T e_j = \mu_j e_j$ e $\int_a^b e_j e_l = 1$ se $j = l$ e $0$ altrimenti, tali che
$$ k(x, y) = \sum_j \mu_j \, e_j(x) \, e_j(y) , $$
dove la serie converge assolutamente e uniformemente su $[a, b] \times [a, b]$.
:::

Mercer dimostrò il teorema nel 1909 [@mercer1909]. Dà la mappa delle caratteristiche $\varphi(x) = (\sqrt{\mu_j} \, e_j(x))_j$ nelle successioni a quadrato sommabile. Qui non la useremo più.

## Collegamento: spazi di Hilbert {#sec:krn-link-n6 link=N6}

N6 chiama uno spazio con prodotto scalare completo uno spazio di Hilbert e ne dimostra due fatti che questa sezione ha usato in casi particolari. Ogni sottospazio chiuso ha una proiezione ortogonale, che è l'argomento della legge del parallelogramma nella parte di unicità qui sopra. E ogni funzionale lineare continuo $\ell$ ha la forma $\ell(f) = \langle f, g \rangle$ per un certo $g$, per il teorema di rappresentazione di Riesz.

Con questi fatti c'è una definizione più breve. Un RKHS è uno spazio di Hilbert di funzioni su $\mathcal{X}$ in cui ogni valutazione $f \mapsto f(x)$ è continua. Riesz dà allora la funzione $k(\cdot, x)$ che rappresenta la valutazione in $x$, e la proprietà riproducente è l'equazione che la definisce. La @prop:krn-evaluation è il viceversa.

::: check chk:krn-rkhs
1. Nello spazio delle funzioni lineari del kernel lineare, trova $\lVert f \rVert_{\mathcal{H}}$ per $f(x) = 3 x_1 - 4 x_2$ su $\mathbb{R}^2$, e verifica la @prop:krn-evaluation in $x = (1, 1)$.
2. Sia $f = k(\cdot, x_1) - k(\cdot, x_2)$ per il kernel gaussiano di ampiezza 1 in $x_1 = 0$ e $x_2 = 1$ sulla retta. Trova $\lVert f \rVert_{\mathcal{H}}^2$.
3. Perché ogni funzione nell'RKHS del kernel gaussiano deve essere limitata?
:::
