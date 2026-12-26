---
title: Operazioni
source: content/N8-fourier-analysis/08-tempered-distributions/03-tdis-operations.md
source_hash: "e74c705e"
translator: agent
reviewed_by: ""
---

Qual è la derivata della funzione segno? Per una funzione derivabile $g$ a crescita polinomiale con $g'$ dello stesso tipo, l'integrazione per parti dà $\int g' \varphi = -\int g \varphi'$. Il secondo membro non richiede la derivata di $g$. Per $g = \operatorname{sgn}$ si ha
$$ -\int_0^\infty \varphi'(x) \, dx + \int_{-\infty}^0 \varphi'(x) \, dx = 2 \varphi(0) . $$ {#eq:tdis-sign-derivative}
Quindi la derivata di $\operatorname{sgn}$ dovrebbe essere $2\delta$. Tutte le operazioni su $\mathcal{S}'(\mathbb{R}^n)$ seguono questo schema.

## Trasferire l'operazione alla funzione test

Sia $A : \mathcal{S}(\mathbb{R}^n) \to \mathcal{S}(\mathbb{R}^n)$ lineare e supponi che per ogni $N$ esistano $C$ e $M$ tali che $q_N(A\varphi) \le C q_M(\varphi)$ per ogni $\varphi$. Se $T$ è temperata con la maggiorazione $|T(\varphi)| \le C' q_N(\varphi)$, allora $|T(A \varphi)| \le C C' q_M(\varphi)$. Quindi $\varphi \mapsto T(A\varphi)$ è di nuovo temperata. Usiamo quattro applicazioni $A$.

::: proposition prop:tdis-operations (Derivate, prodotti, traslazioni, applicazioni lineari) {lean="none: Mathlib has derivatives and products with functions of temperate growth, but not translations and linear changes of variables of tempered distributions"}
Sia $T \in \mathcal{S}'(\mathbb{R}^n)$, sia $\beta$ un multi-indice, $g$ una funzione a crescita temperata, $h \in \mathbb{R}^n$ e $B$ una matrice reale invertibile $n \times n$. Le seguenti sono distribuzioni temperate.

1. La derivata $\partial^\beta T$, con $(\partial^\beta T)(\varphi) = (-1)^{|\beta|} \, T(\partial^\beta \varphi)$.
2. Il prodotto $g T$, con $(g T)(\varphi) = T(g \varphi)$.
3. La traslazione $T(\cdot - h)$, che manda $\varphi$ in $T(\varphi(\cdot + h))$.
4. La composizione $T(B \, \cdot)$, che manda $\varphi$ in $|\det B|^{-1} \, T(\varphi(B^{-1} \, \cdot))$.

Se $T$ è una funzione $f$ come nella parte 1 della @prop:tdis-examples, le parti da 2 a 4 danno le funzioni $gf$, $f(x - h)$ e $f(Bx)$. Se $f$ è $C^1$ e $f$ e $\partial_j f$ sono maggiorate da polinomi, la parte 1 dà la funzione $\partial_j f$. Inoltre $\partial_j (g T) = (\partial_j g) \, T + g \, \partial_j T$.
:::

::: proof
Controlliamo la maggiorazione per ogni $A$. Per $\partial^\beta$, $q_N(\partial^\beta \varphi) \le q_{N + |\beta|}(\varphi)$. Per il prodotto, la regola di Leibniz e l'@eq:tdis-temperate maggiorano $|x^\alpha \partial^\beta(g \varphi)|$ con una somma finita di termini $C (1 + |x|^2)^{m + |\alpha|} |\partial^\gamma \varphi|$ con $\gamma \le \beta$, e l'@eq:tdis-weight li maggiora con $C' q_M(\varphi)$. Per la traslazione, $x^\alpha = ((x + h) - h)^\alpha$ è un polinomio in $x + h$. Quindi le seminorme di $\varphi(\cdot + h)$ sono maggiorate da quelle di $\varphi$. Per $B$, la regola della catena e $|x| \le \lVert B \rVert \, |B^{-1} x|$ danno la maggiorazione.

Se $T = f$ è una funzione, la parte 2 è l'@eq:tdis-function, e le parti 3 e 4 sono cambi di variabile. Nella parte 1, $\int \partial_j (f \varphi) \, dx = 0$, perché $f \varphi$ e la sua derivata rispetto a $x_j$ sono integrabili. Questo dà $-\int f \, \partial_j \varphi = \int (\partial_j f) \, \varphi$. Infine, $(\partial_j (gT))(\varphi) = -T(g \, \partial_j \varphi) = -T(\partial_j(g \varphi)) + T((\partial_j g) \varphi)$, che è la regola del prodotto.
:::

Su $C_c^\infty(\mathbb{R}^n)$ la derivata è quella della @def:lcvx-derivative. Per l'@eq:tdis-sign-derivative, $\operatorname{sgn}' = 2\delta$ in $\mathcal{S}'(\mathbb{R})$. Ecco quattro prodotti su $\mathbb{R}$:
$$ x \, \delta = 0 , \qquad x \, \delta' = -\delta , \qquad x \operatorname{pv} \tfrac1x = 1 , \qquad g \, \delta_a = g(a) \, \delta_a . $$ {#eq:tdis-products}
Per il secondo, $(x \delta')(\varphi) = -(x\varphi)'(0) = -\varphi(0)$. Per il terzo, $\operatorname{pv} \frac1x$ applicato a $x \varphi$ è $\int_0^\infty (\varphi(x) + \varphi(-x)) \, dx = \int \varphi$.

Puoi moltiplicare solo per funzioni a crescita temperata. Se esistesse un prodotto associativo e commutativo con le regole dell'@eq:tdis-products, allora $(\delta \cdot x) \cdot \operatorname{pv} \frac1x = 0$, mentre $\delta \cdot (x \cdot \operatorname{pv} \frac1x) = \delta$.

## Convoluzione con una funzione di Schwartz

Per una funzione $f$ e $\varphi \in \mathcal{S}(\mathbb{R}^n)$ la convoluzione è $\int f(y) \varphi(x - y) \, dy$, il valore di $f$ sulla funzione test $y \mapsto \varphi(x - y)$. Per $T \in \mathcal{S}'(\mathbb{R}^n)$ definiamo, come in N7,
$$ (T * \varphi)(x) = T\big( \varphi(x - \cdot) \big) , \qquad x \in \mathbb{R}^n . $$ {#eq:tdis-convolution}
Per esempio $\delta_a * \varphi = \varphi(\cdot - a)$. Scrivi $\tilde \varphi(y) = \varphi(-y)$.

::: proposition prop:tdis-convolution-smooth (La convoluzione è liscia) {lean="none: Mathlib has no convolution of a tempered distribution with a Schwartz function"}
Sia $T \in \mathcal{S}'(\mathbb{R}^n)$ e $\varphi \in \mathcal{S}(\mathbb{R}^n)$.

1. La funzione $T * \varphi$ ha derivate di ogni ordine ed è a crescita temperata. Per ogni $\beta$, $\partial^\beta (T * \varphi) = T * \partial^\beta \varphi = (\partial^\beta T) * \varphi$.
2. Come distribuzione temperata, $(T * \varphi)(\psi) = T(\tilde \varphi * \psi)$ per ogni $\psi \in \mathcal{S}(\mathbb{R}^n)$.
:::

::: proof
Parte 1. Sia $|T(\theta)| \le C q_N(\theta)$ per $\theta \in \mathcal{S}(\mathbb{R}^n)$. Poiché $1 + |y| \le (1 + |x|)(1 + |x - y|)$, per $|\alpha| \le N$ vale
$$ |y^\alpha| \le (1 + |x|)^N (1 + |x - y|)^N . $$ {#eq:tdis-shift}
Quindi $q_N(\varphi(x - \cdot)) \le C' (1 + |x|)^N q_{2N}(\varphi)$, per l'@eq:tdis-weight, e
$$ |(T * \varphi)(x)| \le C'' \, (1 + |x|)^N q_{2N}(\varphi) . $$ {#eq:tdis-growth}
Per la derivata nella direzione $e_j$, sia $0 < |t| \le 1$ e
$$ \theta_t(y) = \tfrac1t \big( \varphi(x + t e_j - y) - \varphi(x - y) \big) - \partial_j \varphi(x - y) . $$
Per la formula di Taylor $|\partial^\gamma \theta_t(y)| \le 2|t| \, \sup_{|r| \le 1} |\partial_j^2 \partial^\gamma \varphi(x - y + r e_j)|$. Con l'@eq:tdis-shift questo dà $q_N(\theta_t) \le C''' |t| (1 + |x|)^N q_{2N + 2}(\varphi)$, che tende a $0$ con $t$. Quindi $T(\theta_t) \to 0$, e questo dice che $\partial_j (T * \varphi)(x)$ esiste ed è uguale a $(T * \partial_j \varphi)(x)$. Per l'@eq:tdis-growth con $\partial_j \varphi$ al posto di $\varphi$, e per induzione sull'ordine, tutte le derivate esistono e crescono al più come $(1 + |x|)^N$. Infine $\partial_{y_j} \big( \varphi(x - y) \big) = -(\partial_j \varphi)(x - y)$ dà $(\partial_j T) * \varphi = T * \partial_j \varphi$.

Parte 2. Dobbiamo portare $T$ fuori dall'integrale $\int T(\varphi(x - \cdot)) \, \psi(x) \, dx$. Per $t > 0$ sia
$$ S_t(y) = t^n \sum_{k \in \mathbb{Z}^n} \psi(t k) \, \varphi(t k - y) , $$
una somma di Riemann per $\int \psi(x) \varphi(x - y) \, dx = (\tilde \varphi * \psi)(y)$. Per $\alpha$ e $\beta$ fissati considera $F_y(x) = y^\alpha \partial_y^\beta \big( \psi(x) \varphi(x - y) \big)$. Per l'@eq:tdis-shift e il decadimento di $\psi$, $|F_y(x)|$ e $|\nabla_x F_y(x)|$ sono al più $M (1 + |x|^2)^{-n}$, con $M$ indipendente da $y$. Quindi la serie per $S_t$ converge in ogni seminorma. Su un cubo di lato $t \le 1$ i valori di $F_y$ differiscono al più di $\sqrt n \, t$ moltiplicato per il massimo del gradiente. La somma sui cubi dà $\lVert S_t - \tilde \varphi * \psi \rVert_{\alpha, \beta} \le C M t$. Quindi $S_t \to \tilde \varphi * \psi$ in $\mathcal{S}(\mathbb{R}^n)$, e
$$ T(\tilde \varphi * \psi) = \lim_{t \to 0} T(S_t) = \lim_{t \to 0} t^n \sum_k \psi(tk) \, (T * \varphi)(tk) = \int \psi \, (T * \varphi) \, dx . $$
L'ultimo passaggio vale perché $\psi \, (T * \varphi)$ appartiene a $\mathcal{S}(\mathbb{R}^n)$, per la parte 1.
:::

## Convergenza debole\*

Come per il duale di uno spazio normato (@def:wtop-weak-star), la topologia debole\* di $\mathcal{S}'(\mathbb{R}^n)$ è la topologia i cui insiemi aperti sono le unioni degli insiemi
$$ V(T; \varphi_1, \dots, \varphi_r; \varepsilon) = \{ S \in \mathcal{S}'(\mathbb{R}^n) : |S(\varphi_i) - T(\varphi_i)| < \varepsilon \text{ per } i = 1, \dots, r \} , $$ {#eq:tdis-weak-star}
con $T \in \mathcal{S}'(\mathbb{R}^n)$, $\varphi_1, \dots, \varphi_r \in \mathcal{S}(\mathbb{R}^n)$ e $\varepsilon > 0$. Una successione o una rete $T_k$ converge a $T$ in questa topologia esattamente quando $T_k(\varphi) \to T(\varphi)$ per ogni $\varphi \in \mathcal{S}(\mathbb{R}^n)$. Scrivi $T_k \to T$ in $\mathcal{S}'(\mathbb{R}^n)$.

Per l'@eq:tdis-gauss-limit, $G_\delta \to \delta_0$ in $\mathcal{S}'(\mathbb{R})$ per $\delta \to 0$. Per il lemma di Riemann-Lebesgue (@thm:ftr-riemann-lebesgue), $e^{2\pi i k x} \to 0$ per $k \to \infty$, benché ogni funzione abbia valore assoluto $1$. Se $g_k \to g$ quasi ovunque e $|g_k| \le G$ con una $G$ fissa come nella parte 1 della @prop:tdis-examples, allora $g_k \to g$ in $\mathcal{S}'(\mathbb{R}^n)$, per la convergenza dominata.

Le operazioni della @prop:tdis-operations commutano con i limiti: se $T_k \to T$, allora $T_k(A \varphi) \to T(A \varphi)$ per ogni $\varphi$. Quindi $\partial^\beta T_k \to \partial^\beta T$ sempre. Per le funzioni, la convergenza di $g_k$ di solito non dice niente su $g_k'$. In $\mathcal{S}'$ invece sì.

::: check chk:tdis-operations
1. Calcola $x^2 \delta''$ su $\mathbb{R}$.
2. Per $t > 0$, dimostra che la composizione $\delta(t \, \cdot)$ su $\mathbb{R}^n$ è $t^{-n} \delta$.
3. Quanto vale $T * \varphi$ per $T = 1$, e per $T = x$ su $\mathbb{R}$?
:::
