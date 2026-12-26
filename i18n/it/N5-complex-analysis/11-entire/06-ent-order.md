---
title: L'ordine di una funzione intera
source: content/N5-complex-analysis/11-entire/06-ent-order.md
source_hash: "6ec974f9"
translator: agent
reviewed_by: ""
---

Per la @prop:cif-polynomial-growth, una funzione intera con $|f(z)| \le C |z|^d$ per $|z|$ sufficientemente grande è un polinomio. Ogni altra funzione intera cresce più velocemente di ogni potenza di $|z|$. La scala di questa crescita è $e^{|z|^{\lambda}}$, e l'esponente corretto $\lambda$ è l'ordine. In tutto il capitolo, $M(r) = \max_{|z| = r} |f(z)|$.

## L'ordine

::: definition def:ent-order (Ordine di una funzione intera)
Una funzione intera $f$ ha **ordine finito** quando esiste un $\lambda \ge 0$ tale che
$$ M(r) \le e^{r^{\lambda}} \qquad \text{per ogni grande } r . $$
L'estremo inferiore $\rho$ di tutti questi $\lambda$ è l'**ordine di una funzione intera** $f$. Se non esiste alcun $\lambda$, la funzione $f$ ha ordine $\rho = \infty$.
:::

::: lean def:ent-order
:::

Per $f$ non costante, $M(r) \to \infty$ per il [[liouville-theorem|teorema di Liouville]], e l'ordine è
$$ \rho = \limsup_{r \to \infty} \frac{\log \log M(r)}{\log r} . $$ {#eq:ent-order-limsup}
Infatti, $M(r) \le e^{r^{\lambda}}$ significa che $\log \log M(r) \le \lambda \log r$. Quindi l'ordine è la pendenza di $\log \log M(r)$ rispetto a $\log r$ per $r$ grande, come mostra la @fig:ent-order.

::: proposition prop:ent-order-examples (Ordine di alcune funzioni intere) {lean="none: needs a separate growth estimate for each of the functions; the proof is long"}
1. Un polinomio ha ordine $0$.
2. Per ogni intero $k \ge 1$, la funzione $e^{z^k}$ ha ordine $k$. Le funzioni $\sin z$ e $\cos z$ hanno ordine $1$.
3. La funzione $\cos \sqrt{z} = \sum_{n \ge 0} \frac{(-1)^n z^n}{(2n)!}$ è intera e ha ordine $\frac{1}{2}$.
4. La funzione $e^{e^z}$ ha ordine $\infty$.
:::

::: proof
1. Se $|p(z)| \le C r^d$ su $|z| = r$, allora $\log \log M(r) \le \log(\log C + d \log r)$, che diviso per $\log r$ tende a $0$.

2. Su $|z| = r$, $|e^{z^k}| = e^{\operatorname{Re} z^k} \le e^{r^k}$, con uguaglianza in $z = r$. Quindi $M(r) = e^{r^k}$ e $\rho = k$. Per il seno, $|\sin z| \le \frac{1}{2}(|e^{iz}| + |e^{-iz}|) \le e^{r}$ su $|z| = r$. In $z = ir$, $|\sin z| = \sinh r \ge e^{r}/4$ per $r \ge 1$. Questo supera $e^{r^{\lambda}}$ per $\lambda < 1$ e $r$ grande, quindi $\rho = 1$. Per il coseno vale lo stesso.

3. La serie ha raggio $\infty$, quindi la funzione è intera. Su $|z| = r$ la funzione è al più $\sum r^n/(2n)! = \cosh \sqrt{r} \le e^{\sqrt{r}}$. In $z = -r$ ogni termine è positivo e il valore è $\cosh \sqrt{r} \ge e^{\sqrt{r}}/2$. Quindi $\rho = \frac{1}{2}$, come al punto 2.

4. In $z = r$ il valore è $e^{e^{r}}$, che supera $e^{r^{\lambda}}$ per ogni $\lambda$ e $r$ grande.
:::

::: figure fig:ent-order {fig=n5-ent-order width=0.52}
I valori $\log \log M(r)$ rispetto a $\log r$ per $e^z$, $\sin z$ e $\cos \sqrt{z}$, per $e \le r \le e^5$. I primi due hanno pendenza $1$ e il terzo ha pendenza $\frac{1}{2}$. Per $r = 100$ i tre valori sono $4.605$, $4.598$ e $2.231$.
:::

Esistono funzioni intere di ogni ordine $\rho \in [0, \infty]$. Una funzione trascendente può avere ordine $0$: il prodotto $\prod_{n \ge 1} (1 - z/2^n)$ è un esempio (@exr:ent-zeros-order). L'ordine non aumenta per somme e prodotti (@exr:ent-order-sum-product).

## Zeri e crescita

La formula di Jensen limita gli zeri di una funzione di ordine finito.

::: definition def:ent-exponent-convergence (Esponente di convergenza)
Siano $a_1, a_2, \dots$ numeri complessi non nulli con $|a_n| \to \infty$. L'**esponente di convergenza** $\lambda$ della successione è l'estremo inferiore dei numeri $s > 0$ tali che $\sum_n |a_n|^{-s} < \infty$. È $\infty$ quando non esistono $s$ di questo tipo, e $0$ quando la successione è finita.
:::

::: lean def:ent-exponent-convergence
:::

L'esponente di convergenza degli zeri di $\sin z$, i punti $k\pi$ con $k \ne 0$, è $1$. Gli zeri $((k + \frac{1}{2})\pi)^2$ di $\cos \sqrt{z}$ hanno esponente $\frac{1}{2}$, poiché $\sum k^{-2s}$ converge esattamente quando $s > \frac{1}{2}$. I numeri $\log n$ hanno esponente $\infty$.

::: proposition prop:ent-zero-count (Zeri di funzioni di ordine finito) {lean="none: needs a count of the zeros by the formula of Jensen and a sum by parts; the proof is long"}
Sia $f$ intera di ordine finito $\rho$ con $f(0) \ne 0$, e siano $a_1, a_2, \dots$ i suoi zeri, contati con la loro molteplicità. Sia $\varepsilon > 0$. Allora:

1. $n(r) \le r^{\rho + \varepsilon}$ per ogni $r$ sufficientemente grande;
2. $\sum_n |a_n|^{-s} < \infty$ per ogni $s > \rho$.

Quindi l'esponente di convergenza degli zeri è al più $\rho$.
:::

::: proof
1. Prendi $\lambda = \rho + \frac{\varepsilon}{2}$, quindi $M(2r) \le e^{(2r)^{\lambda}}$ per $r$ grande. La funzione $n$ è crescente, quindi $\int_r^{2r} \frac{n(t)}{t} \, dt \ge n(r) \log 2$. Per l'@eq:ent-jensen-counting con raggio $2r$,
$$ n(r) \log 2 \le \int_0^{2r} \frac{n(t)}{t} \, dt \le \log M(2r) - \log |f(0)| \le (2r)^{\lambda} - \log |f(0)| . $$
Per $r$ grande il secondo membro è minore di $r^{\rho + \varepsilon} \log 2$.

2. Prendi $\varepsilon$ con $\rho + \varepsilon < s$. Gli zeri con $2^j \le |a_n| < 2^{j+1}$ sono al più $n(2^{j+1}) \le 2^{(j + 1)(\rho + \varepsilon)}$ per $j$ sufficientemente grande, e ciascuno soddisfa $|a_n|^{-s} \le 2^{-js}$. Quindi la loro parte della somma è al più $2^{\rho + \varepsilon} \, 2^{-j(s - \rho - \varepsilon)}$, i termini di una serie geometrica convergente. Gli zeri in $D(0, 1)$, in numero finito, aggiungono una quantità finita.
:::

La @fig:ent-counting mostra la funzione di conteggio di $\sin z$. Cresce come $\frac{2r}{\pi}$, la prima potenza di $r$, come consente l'ordine $1$.

::: figure fig:ent-counting {fig=n5-ent-counting width=0.52}
La funzione di conteggio $n(r)$ degli zeri $k\pi$ di $\sin z$, una funzione a gradini con salti di $2$ in $\pi, 2\pi, 3\pi, \dots$, e la retta $\frac{2r}{\pi}$, per $0 \le r \le 20$. Per $r = 20$, $n(20) = 13$ e $\frac{40}{\pi} = 12.73$.
:::

La disuguaglianza $\lambda \le \rho$ può valere in senso stretto: $e^{z}$ ha ordine $1$ e nessuno zero, quindi $\lambda = 0$. La sezione successiva mostra che $\lambda < \rho$ è possibile solo quando $\rho$ è un intero.

::: check chk:ent-order
1. Trova l'ordine di $z^3 e^{2z}$, $e^{z^2} + z$ e $\sin(z^2)$.
2. Trova l'esponente di convergenza delle successioni $n^2$, $n^{1/3}$ e $2^n$.
3. Una funzione intera $f$ con $f(0) = 1$ soddisfa $M(r) \le e^{r^2}$ per ogni $r$. Dimostra che $f$ ha al più $4r^2/\log 2$ zeri in $D(0, r)$.
:::
