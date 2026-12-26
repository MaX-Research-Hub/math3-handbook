---
title: Limitate in ogni punto
source: content/N7-functional-analysis/05-baire-at-work/01-omap-examples.md
source_hash: "3801aaf2"
translator: agent
reviewed_by: ""
---

I rapporti incrementali dell'introduzione sono funzionali limitati sui polinomi, e sono limitati in ogni polinomio. Le loro norme non sono limitate. Il principio di limitatezza uniforme di N3 mostra che questo può accadere solo su uno spazio non completo.

::: proposition prop:omap-polynomials (Rapporti incrementali sui polinomi)
Sia $\mathcal{P}$ lo spazio dei polinomi a coefficienti reali con la norma $\lVert p \rVert_\infty = \max_{[0, 1]} |p|$, e sia $T_k p = k \big( p(1/k) - p(0) \big)$ per $k \ge 1$.

1. Ogni $T_k$ è un funzionale limitato su $\mathcal{P}$, con $k \le \lVert T_k \rVert \le 2k$.
2. Per ogni $p \in \mathcal{P}$, $T_k p \to p'(0)$. Quindi $\sup_k |T_k p| < \infty$.
3. Lo spazio $\mathcal{P}$ non è completo.
:::

::: proof
1. $|T_k p| \le k \big( |p(1/k)| + |p(0)| \big) \le 2k \lVert p \rVert_\infty$. Per la minorazione, poni $p_N(x) = (1 - x)^N$. Allora $\lVert p_N \rVert_\infty = 1$ e $|T_k p_N| = k \big( 1 - (1 - 1/k)^N \big)$, che tende a $k$ per $N \to \infty$.
2. Per il teorema di Lagrange, $T_k p = p'(\xi_k)$ per un $\xi_k$ compreso tra $0$ e $1/k$, e $p'$ è continua in $0$.
3. Se $\mathcal{P}$ fosse completo, la parte 2 e il @thm:baire-uniform-boundedness darebbero $\sup_k \lVert T_k \rVert < \infty$. Questo è falso per la parte 1.
:::

::: lean prop:omap-polynomials
:::

La stessa formula definisce funzionali limitati $T_k$ su $C[0, 1]$, con le stesse stime sulle norme, e $C[0, 1]$ è completo. Quindi la famiglia non può essere limitata in ogni punto di $C[0, 1]$. Per la parte 2 del @thm:baire-uniform-boundedness, le funzioni $f$ con $\sup_k |T_k f| = \infty$ formano un insieme residuale, e in particolare un insieme denso. La funzione $\sqrt{x}$ è una di queste, poiché $T_k \sqrt{x} = k \cdot k^{-1/2} = \sqrt{k}$. Quindi ogni funzione continua è limite uniforme di funzioni le cui secanti in $0$ hanno pendenze non limitate.

Il teorema di Baire mostra direttamente anche che $\mathcal{P}$ non è completo. Sia $\mathcal{P}_n$ lo spazio dei polinomi di grado al più $n$. Ogni $\mathcal{P}_n$ ha dimensione finita, quindi è completo e perciò chiuso in $\mathcal{P}$. Nessun $\mathcal{P}_n$ contiene una palla di $\mathcal{P}$. Infatti, se $\mathcal{P}_n$ contenesse la palla di centro $p$ e raggio $r$, allora conterrebbe $p + \frac{r}{2} x^{n+1}$, poiché $\lVert x^{n+1} \rVert_\infty = 1$. Allora conterrebbe $x^{n+1}$, e questo è falso. Quindi $\mathcal{P} = \bigcup_n \mathcal{P}_n$ è un'unione numerabile di insiemi chiusi con interno vuoto. Per la parte 3 del @cor:baire-category, uno spazio completo non è mai un'unione di questo tipo.

## Il principio e la sua dimostrazione

N3 ha dimostrato il principio per una famiglia di operatori limitati $T_i \colon X \to Y$, dove $X$ è uno spazio di Banach e $Y$ è uno spazio normato (@thm:baire-uniform-boundedness). Se $\sup_i \lVert T_i x \rVert < \infty$ per ogni $x$, allora $\sup_i \lVert T_i \rVert < \infty$. La dimostrazione ha due passi. Per prima cosa, gli insiemi chiusi $A_n = \{ x : \lVert T_i x \rVert \le n \text{ per ogni } i \}$ ricoprono $X$, quindi per il teorema di Baire uno di questi insiemi contiene una palla. Poi la linearità sposta la palla nell'origine, e una maggiorazione su una palla è una maggiorazione delle norme. Nel dettaglio, sia $A_n$ un insieme che contiene la palla di centro $x_0$ e raggio $r$. Per $\lVert x \rVert < r$ e per ogni $i$,
$$ \lVert T_i x \rVert \le \lVert T_i (x_0 + x) \rVert + \lVert T_i x_0 \rVert \le 2 n , $$
quindi $\lVert T_i \rVert \le 2 n / r$ per ogni $i$. Per la famiglia $T_k$ su $\mathcal{P}$, la parte 1 della @prop:omap-polynomials mostra che nessun insieme $A_n$ contiene una palla. Il @cor:baire-pointwise-limit aggiunge che un limite puntuale di operatori limitati su uno spazio di Banach è un operatore limitato. Lo spazio $c_{00}$ dell'@ex:baire-c00 e lo spazio $\mathcal{P}$ qui sopra mostrano che la completezza è necessaria.

Tutti i teoremi di questo capitolo hanno la stessa struttura. Uno spazio completo è un'unione numerabile di insiemi chiusi, il teorema di Baire dà una palla dentro uno di questi insiemi, e la linearità porta l'informazione dalla palla a tutto lo spazio. La Sezione 5.2 applica il principio a successioni di operatori, con formule di quadratura e serie di Fourier come esempi. Le Sezioni 5.3 e 5.4 dimostrano il teorema dell'applicazione aperta e il teorema dell'inverso limitato, e la Sezione 5.5 dimostra il teorema del grafico chiuso. La Sezione 5.6 lo usa per i sottospazi complementati, e la Sezione 5.7 ritorna al teorema della funzione inversa di N3.

::: check chk:omap-examples
1. Sia $\delta_k f = f(1/k)$ su $C[0, 1]$. Trova $\lVert \delta_k \rVert$. La famiglia è limitata in ogni punto?
2. Sia $f(x) = x \sin(1/x)$ per $x > 0$ e $f(0) = 0$. Calcola $T_k f$. La successione è limitata? Converge?
3. Perché la dimostrazione della parte 3 della @prop:omap-polynomials non vale per $C[0, 1]$?
:::
