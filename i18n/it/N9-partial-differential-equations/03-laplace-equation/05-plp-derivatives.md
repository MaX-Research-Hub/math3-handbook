---
title: Derivate
source: content/N9-partial-differential-equations/03-laplace-equation/05-plp-derivatives.md
source_hash: "e69def89"
translator: agent
reviewed_by: ""
---

## La stima del gradiente

Una funzione armonica è una media dei suoi valori. Se spostiamo la palla di poco, la media cambia solo di poco. Così la grandezza della funzione dà una maggiorazione delle derivate.

::: proposition prop:plp-gradient (Maggiorazioni per le derivate) {lean="none: needs the mean value property for harmonic functions on balls of R^n, which Mathlib has only in the plane"}
Sia $u$ armonica su $U$ e sia $\bar B(x, r) \subseteq U$.

1. $\displaystyle |\nabla u(x)| \le \frac{2 \omega_{n-1}}{\omega_n r} \max_{\partial B(x, r)} |u| \le \frac{n}{r} \max_{\partial B(x, r)} |u|$.
2. Per ogni multi-indice $\alpha$ con $|\alpha| = k \ge 1$,
$$ |D^\alpha u(x)| \le \Big( \frac{nk}{r} \Big)^k \max_{\bar B(x, r)} |u| . $$ {#eq:plp-derivative-bound}
:::

::: proof
*Parte 1.* Sia $e$ un versore e sia $h > 0$ abbastanza piccolo che $\bar B(x, r + h) \subseteq U$. Sia $M_h$ il massimo di $|u|$ su $\bar B(x, r + h)$. Poni $B = B(x, r)$ e $B' = B(x + he, r)$. Per la proprietà del valor medio su entrambe le palle,
$$ u(x + he) - u(x) = \frac{1}{\omega_n r^n} \Big( \int_{B' \setminus B} u \, dy - \int_{B \setminus B'} u \, dy \Big) , $$
perché la parte $B \cap B'$ si annulla. Una retta parallela a $e$ incontra $B$ in un intervallo, e incontra $B'$ nello stesso intervallo traslato di $h$. Quindi incontra $B' \setminus B$ in un insieme di lunghezza al più $h$. Le rette che incontrano $B$ formano una palla di dimensione $n - 1$ e raggio $r$. Perciò il volume di $B' \setminus B$ è al più $h \omega_{n-1} r^{n-1}$, e lo stesso vale per $B \setminus B'$. Quindi
$$ \frac{|u(x + he) - u(x)|}{h} \le \frac{2 \omega_{n-1} r^{n-1}}{\omega_n r^n} \, M_h = \frac{2 \omega_{n-1}}{\omega_n r} \, M_h . $$
Passa al limite per $h \to 0$: per la continuità uniforme $M_h$ tende al massimo di $|u|$ su $\bar B(x, r)$. Per la parte 2 del @thm:plp-strong-maximum applicata a $u$ e a $-u$, questo è il massimo su $\partial B(x, r)$. Quindi la prima maggiorazione vale per $|e \cdot \nabla u(x)|$. Se $\nabla u(x) \ne 0$, prendi $e = \nabla u(x)/|\nabla u(x)|$.

Per la seconda maggiorazione serve $2\omega_{n-1} \le n\omega_n$. La palla unitaria contiene il doppio cono dei punti $(y, t)$ con $y \in \mathbb{R}^{n-1}$ e $|y| < 1 - |t|$. Il suo volume è $\omega_{n-1} \int_{-1}^1 (1 - |t|)^{n-1} \, dt = \frac{2 \omega_{n-1}}{n}$.

*Parte 2.* Procediamo per induzione su $k$. Per $k = 1$ segue dalla parte 1. Sia $k \ge 2$ e scrivi $D^\alpha u = \partial_i (D^\beta u)$ con $|\beta| = k - 1$. La funzione $D^\beta u$ è armonica per il @cor:plp-smooth. Sia $M = \max_{\bar B(x, r)} |u|$. La parte 1 sulla palla di raggio $\frac{r}{k}$ dà
$$ |D^\alpha u(x)| \le \frac{nk}{r} \max_{\bar B(x, r/k)} |D^\beta u| . $$
Per $y \in \bar B(x, \frac{r}{k})$ la palla chiusa di centro $y$ e raggio $\frac{(k-1) r}{k}$ è contenuta in $\bar B(x, r)$. Per l'ipotesi induttiva su questa palla,
$$ |D^\beta u(y)| \le \Big( \frac{n(k - 1) k}{(k - 1) r} \Big)^{k-1} M = \Big( \frac{nk}{r} \Big)^{k-1} M . $$
Il prodotto delle due maggiorazioni è l'@eq:plp-derivative-bound.
:::

La prima costante è $\frac{4}{\pi} \cdot \frac1r$ nel piano e $\frac32 \cdot \frac1r$ in $\mathbb{R}^3$. L'@exr:plp-gradient dimostra la maggiorazione con $\frac{n}{r}$ con il teorema della divergenza.

::: example ex:plp-gradient-numbers (Un gradiente di temperatura)
In un corpo senza sorgenti tutte le temperature sono comprese tra $0$ e $100$ gradi. Quanto può essere grande il gradiente in un punto che dista $2$ cm dalla superficie? Applica la parte 1 a $u - 50$, il cui valore massimo è $50$. Per $n = 3$ e per ogni $r < 2$ il gradiente è al più $\frac{3}{2r} \cdot 50$. Quindi è al più $37.5$ gradi per cm.
:::

## Analiticità

::: proposition prop:plp-analytic (Le funzioni armoniche sono analitiche)
Sia $u$ armonica su $U$ e sia $\bar B(x_0, r) \subseteq U$. Allora per $|h| < \frac{r}{2 e n^{3/2}}$ la serie di Taylor di $u$ in $x_0$ converge assolutamente, e
$$ u(x_0 + h) = \sum_\alpha \frac{D^\alpha u(x_0)}{\alpha!} \, h^\alpha . $$ {#eq:plp-taylor}
:::

::: proof
Sia $M = \max_{\bar B(x_0, r)} |u|$ e $s = \frac{r}{2}$. Allora $|h| < s$. Per ogni punto $y$ sul segmento da $x_0$ a $x_0 + h$ la palla $\bar B(y, s)$ è contenuta in $\bar B(x_0, r)$. Per l'@eq:plp-derivative-bound e il teorema multinomiale,
$$ \sum_{|\alpha| = k} \frac{|D^\alpha u(y)|}{\alpha!} \, |h^\alpha| \le M \Big( \frac{nk}{s} \Big)^k \sum_{|\alpha| = k} \frac{|h^\alpha|}{\alpha!} = M \Big( \frac{nk}{s} \Big)^k \frac{(|h_1| + \dots + |h_n|)^k}{k!} . $$
Qui $|h_1| + \dots + |h_n| \le \sqrt n \, |h|$, e $\frac{k^k}{k!} \le e^k$, poiché $\frac{k^k}{k!}$ è un termine della serie di $e^k$. Quindi il primo membro è al più $M q^k$ con
$$ q = \frac{e n^{3/2} |h|}{s} = \frac{2 e n^{3/2} |h|}{r} < 1 . $$
Con $y = x_0$ questo mostra che la serie converge assolutamente. Per la formula di Taylor (parte 1 del @thm:taylor-higher-order-rn) la differenza tra $u(x_0 + h)$ e i termini con $|\alpha| < k$ è una somma della stessa forma, con un opportuno $y$ sul segmento. È al più $M q^k$, che tende a $0$.
:::

::: lean prop:plp-analytic
:::

Quindi una funzione armonica su un insieme connesso $U$ che vale $0$ su una palla piccola vale $0$ su tutto $U$. Per vederlo, sia $E$ l'insieme dei punti di $U$ in cui tutte le $D^\alpha u$ sono $0$. È chiuso in $U$. Per l'@eq:plp-taylor è aperto. Non è vuoto, quindi $E = U$.

## Il teorema di Liouville

::: corollary cor:plp-liouville (Teorema di Liouville)
Sia $u$ armonica su tutto $\mathbb{R}^n$.

1. Se $u$ è limitata, allora $u$ è costante.
2. Se esistono $C$ e un intero $k \ge 0$ tali che $|u(x)| \le C(1 + |x|)^k$ per ogni $x$, allora $u$ è un polinomio di grado al più $k$.
:::

::: proof
Sia $|u| \le M$. Per la @prop:plp-gradient, $|\nabla u(x)| \le \frac{nM}{r}$ per ogni $r > 0$. Per $r \to \infty$ ottieni $\nabla u = 0$, e $u$ è costante per la @prop:zero-derivative-constant-rn. La parte 2 usa nello stesso modo le derivate di ordine $k + 1$, ed è l'oggetto dell'@exr:plp-polynomial.
:::

::: lean cor:plp-liouville
:::

Il polinomio $x_1^2 - x_2^2$ mostra che la parte 2 è ottimale per $k = 2$. Una maggiorazione da un solo lato basta per la parte 1 (@exr:plp-positive).

## Limiti

::: proposition prop:plp-limits (Limiti di funzioni armoniche) {lean="none: Mathlib has no theorem that a locally uniform limit of harmonic functions on R^n is harmonic"}
Siano $u_1, u_2, \dots$ armoniche su $U$, e sia $u_k \to u$ uniformemente su ogni compatto di $U$. Allora $u$ è armonica su $U$, e $D^\alpha u_k \to D^\alpha u$ uniformemente su ogni compatto di $U$, per ogni $\alpha$.
:::

::: proof
Il limite $u$ è continuo. Per $\bar B(x, r) \subseteq U$ le funzioni convergono uniformemente sulla sfera, quindi $M_{u_k}(x, r) \to M_u(x, r)$. Poiché $M_{u_k}(x, r) = u_k(x) \to u(x)$, ottieni $u(x) = M_u(x, r)$. Per il @thm:plp-converse, $u$ è armonica.

Sia $K \subset U$ compatto. Scegli $r > 0$ tale che l'insieme $K_r$ di tutti i punti alla distanza al più $r$ da $K$ sia contenuto in $U$. È compatto. Per $x \in K$ e $|\alpha| = m \ge 1$, l'@eq:plp-derivative-bound per la funzione armonica $u_k - u$ dà
$$ |D^\alpha u_k(x) - D^\alpha u(x)| \le \Big( \frac{nm}{r} \Big)^m \max_{K_r} |u_k - u| \longrightarrow 0 . $$
:::

Per funzioni generali questo è falso: $\frac1k \sin(kx) \to 0$ uniformemente su $\mathbb{R}$, e le derivate $\cos(kx)$ non convergono.

::: check chk:plp-derivatives
1. Sia $u$ armonica su $B(0, 1) \subset \mathbb{R}^2$ con $|u| \le 1$. Maggiora $|\nabla u(0)|$ e confronta con $u = x_1$.
2. Una funzione armonica su $\mathbb{R}^n$ con $|u(x)| \le 5 + \sqrt{|x|}$ è costante?
3. Sia $u$ armonica su $\mathbb{R}^2$ e $0$ per $x_1^2 + x_2^2 < 1$. Quanto vale $u(7, 7)$?
:::
