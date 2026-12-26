---
title: La legge di Weyl
source: content/N9-partial-differential-equations/07-separation-eigenfunctions/08-psv-weyl.md
source_hash: "35439c89"
translator: agent
reviewed_by: ""
---

Quanti autovalori di $U$ sono al più $\lambda$? Per una corda di lunghezza $L$ ce ne sono circa $\frac{L\sqrt\lambda}{\pi}$ (@eq:strm-weyl). In dimensioni superiori in generale non esiste una formula per i $\lambda_k$, ma il conteggio ha un andamento limite semplice, che vede il volume di $U$ e nient'altro. Cominciamo con un cubo, dove il conteggio è un conteggio di punti reticolari.

::: lemma lem:psv-cube (Conteggio su un cubo) {lean="none: Mathlib has no comparison of the number of lattice points in a ball with its volume"}
Siano $a, \lambda > 0$ e $R = \frac{a\sqrt\lambda}{\pi}$. Sia $N_0$ il numero degli $m \in \mathbb{Z}^n$ con tutte le $m_i \ge 1$ e $|m| \le R$, e $N_1$ il numero di quelli con tutte le $m_i \ge 0$ e $|m| \le R$. Allora $N_0$ è la funzione $N(\lambda)$ di un cubo aperto di lato $a$, e
$$ \frac{\omega_n}{2^n} \max(R - \sqrt n, 0)^n \le N_0 \le \frac{\omega_n}{2^n} R^n \le N_1 \le \frac{\omega_n}{2^n} (R + \sqrt n)^n . $$ {#eq:psv-cube}
:::

::: proof
Gli autovalori del cubo sono $\frac{\pi^2}{a^2} |m|^2$ con $m_i \ge 1$ (@eq:psv-box e l'osservazione dopo la @prop:psv-classical). Questa è la prima affermazione. Sia $O$ l'insieme dei punti $y \in \mathbb{R}^n$ con tutte le $y_i \ge 0$. La parte della palla $|y| \le \rho$ in $O$ ha volume $2^{-n} \omega_n \rho^n$.

Per $N_0$ associa a $m$ il cubo unitario che ha $m$ come vertice più lontano da $0$. Questi cubi non si sovrappongono, e stanno in $O$ e nella palla di raggio $R$. Ricoprono ogni $y \in O$ con $|y| \le R - \sqrt n$ e tutte le $y_i > 0$, poiché arrotondare per eccesso sposta $y$ di al più $\sqrt n$. Per $N_1$ associa a $m$ il cubo unitario che ha $m$ come vertice più vicino a $0$. Questi cubi ricoprono la parte della palla di raggio $R$ in $O$, per arrotondamento per difetto. Stanno in $O$ e nella palla di raggio $R + \sqrt n$.
:::

::: theorem thm:psv-weyl (Legge di Weyl) {lean="none: Mathlib has no Weyl law for the Dirichlet eigenvalues"}
Sia $U \subset \mathbb{R}^n$ limitato, aperto e non vuoto, e sia $\partial U$ un insieme di misura nulla. Allora
$$ \lim_{\lambda \to \infty} \frac{N(\lambda)}{\lambda^{n/2}} = \frac{\omega_n |U|}{(2\pi)^n} . $$ {#eq:psv-weyl}
:::

Questa è la **legge di Weyl**. Il piano della dimostrazione: i cubi interni a $U$ danno una minorazione di $N(\lambda)$, per il @cor:psv-monotone. I cubi che ricoprono $U$ danno una maggiorazione, purché su ogni cubo si contino i coseni e non i seni. La @fig:psv-bracketing mostra entrambe le famiglie.

::: figure fig:psv-bracketing {fig=n9-psv-bracketing width=0.95}
Una regione piana compresa tra due famiglie di quadrati di lato $a$. I quadrati scuri stanno all'interno della regione. Quelli chiari sono gli altri che la incontrano. (a) $a = \frac14$. (b) $a = \frac18$. Per $a \to 0$ l'area totale dei quadrati chiari tende a $0$, perché il bordo è un insieme di misura nulla.
:::

::: proof
Fissa $a > 0$ e dividi $\mathbb{R}^n$ in cubi chiusi di lato $a$ con vertici in $a\mathbb{Z}^n$. Sia $p$ il numero di questi cubi che sono contenuti in $U$, e $q$ il numero di quelli che incontrano $U$.

*Passo 1, la minorazione.* Gli interni dei $p$ cubi interni sono sottoinsiemi aperti disgiunti di $U$. Per la parte 2 del @cor:psv-monotone e per il lemma,
$$ N(\lambda) \ge p N_0 \ge p \, \frac{\omega_n}{2^n} \Big( \frac{a\sqrt\lambda}{\pi} - \sqrt n \Big)^n \quad \text{per ogni grande } \lambda , \qquad \liminf_{\lambda \to \infty} \frac{N(\lambda)}{\lambda^{n/2}} \ge \frac{\omega_n}{(2\pi)^n} \, p a^n . $$

*Passo 2, una funzione su un cubo esterno.* Sia $u \in V(U)$, prolungata con $0$, e sia $Q$ uno dei cubi esterni aperti, trasportato in $(0, a)^n$. Per $m$ con tutte le $m_i \ge 0$ poni $C_m = \prod_i \cos \frac{m_i \pi x_i}{a}$ e $\lambda_m = \frac{\pi^2}{a^2} |m|^2$. Per $m_i \ge 1$ sia $C_{m,i}$ lo stesso prodotto con un seno al posto del coseno nella variabile $x_i$. Allora
$$ \int_Q \partial_i u \; C_{m,i} \, dx = -\frac{m_i \pi}{a} \int_Q u \, C_m \, dx . $$ {#eq:psv-by-parts}
Per una funzione test $u$ questa è un'integrazione per parti in $x_i$, senza termini di bordo perché il seno è $0$ per $x_i = 0$ e $x_i = a$. Per $u \in V(U)$ segue passando al limite. Per la @prop:psv-rectangle le $C_m$ sono complete su $Q$, e così pure le $C_{m,i}$ per ogni $i$ fissato. Per $m_i \ge 1$ le norme soddisfano $\lVert C_{m,i} \rVert = \lVert C_m \rVert$. Poni $u_m = \int_Q u \, C_m \, dx \, / \, \lVert C_m \rVert$. Per l'identità di Parseval per entrambi i sistemi,
$$ \int_Q u^2 \, dx = \sum_m u_m^2 , \qquad \int_Q |\nabla u|^2 \, dx = \sum_{i=1}^n \sum_m \Big( \frac{m_i \pi}{a} \Big)^2 u_m^2 = \sum_m \lambda_m u_m^2 . $$
Quindi se $u_m = 0$ per ogni $m$ con $\lambda_m \le \lambda$, allora $\int_Q |\nabla u|^2 \, dx > \lambda \int_Q u^2 \, dx$, oppure $u = 0$ quasi ovunque su $Q$.

*Passo 3, la maggiorazione.* Affermiamo che $N(\lambda) \le q N_1$. Sia $E$ lo spazio generato dalle $\varphi_k$ con $\lambda_k \le \lambda$. La sua dimensione è $N(\lambda)$, e $D(u, u) \le \lambda \lVert u \rVert^2$ su $E$. Supponi che $N(\lambda) > q N_1$. Su ciascuno dei $q$ cubi esterni ci sono $N_1$ prodotti $C_m$ con $\lambda_m \le \lambda$. L'ortogonalità a tutti questi prodotti è un sistema di $q N_1$ equazioni lineari in $u \in E$. Quindi ha una soluzione $u \ne 0$ in $E$. I cubi esterni ricoprono $U$ a meno di un insieme di misura nulla. Somma la disuguaglianza del Passo 2 su tutti i cubi esterni, e ottieni $D(u, u) > \lambda \lVert u \rVert^2$, e questo è assurdo. Con il lemma,
$$ N(\lambda) \le q \, \frac{\omega_n}{2^n} \Big( \frac{a\sqrt\lambda}{\pi} + \sqrt n \Big)^n , \qquad \limsup_{\lambda \to \infty} \frac{N(\lambda)}{\lambda^{n/2}} \le \frac{\omega_n}{(2\pi)^n} \, q a^n . $$

*Passo 4, cubi piccoli.* I limiti in $\lambda$ valgono per ogni $a$ fissato. Ora fai tendere $a \to 0$. Ogni punto di $U$ sta in un cubo interno appena $a$ è abbastanza piccolo, quindi $p a^n \to |U|$ per convergenza dominata. I cubi esterni contengono $U$, e stanno nell'insieme dei punti a distanza al più $a\sqrt n$ da $U$. Per $a \to 0$ questi insiemi decrescono a $\overline U$. Quindi $\limsup q a^n \le |\overline U| = |U|$, poiché $\partial U$ è un insieme di misura nulla. Nel limite le due stime coincidono.
:::

L'autovalore numero $k$ soddisfa $N(\lambda) < k \le N(\lambda_k)$ per ogni $\lambda < \lambda_k$. Quindi l'@eq:psv-weyl dà $\frac{k}{\lambda_k^{n/2}} \to \frac{\omega_n |U|}{(2\pi)^n}$, cioè
$$ \lambda_k \sim (2\pi)^2 \Big( \frac{k}{\omega_n |U|} \Big)^{2/n} \qquad (k \to \infty) . $$ {#eq:psv-weyl-k}
Per $n = 1$ e $\omega_1 = 2$ questa diventa $\lambda_k \sim \big( \frac{k\pi}{L} \big)^2$, la formula per la corda.

::: example ex:psv-count (Conteggio per un quadrato e un disco)
Per $n = 2$ la legge è $N(\lambda) \approx \frac{|U| \lambda}{4\pi}$. Questa dà $\frac{\pi\lambda}{4}$ per il quadrato di lato $\pi$ e $\frac\lambda4$ per il disco unitario.

| $\lambda$ | $N$, quadrato | legge | $N$, disco | legge |
|---|---|---|---|---|
| $100$ | $69$ | $78.5$ | $21$ | $25$ |
| $1000$ | $756$ | $785.4$ | $232$ | $250$ |
| $10000$ | $7754$ | $7854.0$ | $2456$ | $2500$ |

Il conteggio per il quadrato è un conteggio di punti reticolari con $m, k \ge 1$ in un quarto di disco. Il conteggio per il disco usa l'@alg:psv-bessel-zeros, e ogni zero di $J_m$ con $m \ge 1$ conta due volte. La @fig:psv-weyl mostra che il conteggio resta sotto la legge.
:::

::: figure fig:psv-weyl {fig=n9-psv-weyl width=0.95}
Il conteggio $N(\lambda)$ (gradini) e il primo termine della legge di Weyl (retta) per $0 \le \lambda \le 200$. La curva tratteggiata è il primo termine meno $\frac{|\partial U| \sqrt\lambda}{4\pi}$. (a) Il quadrato di lato $\pi$. (b) Il disco unitario.
:::

Il distacco nella figura ha una spiegazione. Per il quadrato il primo termine conta anche i punti sugli assi, circa la metà di ciascuno. Questo è un eccesso di $\frac12 \cdot 2\sqrt\lambda = \sqrt\lambda$, e $785.4 - 31.6 = 753.8$ è vicino a $756$. Poiché $|\partial U| = 4\pi$, la correzione è $\frac{|\partial U| \sqrt\lambda}{4\pi}$. Per il disco dà $250 - 15.8 = 234.2$ contro $232$. Non dimostriamo un secondo termine per insiemi generali.

Quindi gli autovalori di un tamburo ne determinano l'area. Ne determinano anche la forma? Questa era la celebre domanda di Kac [@kac1966], e l'@exr:psv-isospectral dà la risposta.

::: check chk:psv-weyl
1. La palla unitaria in $\mathbb{R}^3$ ha $\omega_3 = \frac{4\pi}{3}$. Quanti autovalori non maggiori di $\lambda$ prevede la legge?
2. Perché usiamo i coseni sui cubi esterni?
3. Dove la dimostrazione usa che $\partial U$ è un insieme di misura nulla?
4. Quale limite viene fatto per primo nella dimostrazione, $\lambda \to \infty$ o $a \to 0$, e perché?
:::
