---
title: Il teorema di Denjoy
source: content/N10-dynamical-systems/06-circle-homeomorphisms/05-rotn-denjoy.md
source_hash: "d6d8d62a"
translator: agent
reviewed_by: ""
---

L'esempio di Denjoy è un diffeomorfismo di classe $C^1$, e gli intervalli erranti si restringono lungo l'orbita con un tasso che dipende dalla derivata. Se la derivata varia troppo poco, gli intervalli non possono restringersi abbastanza in fretta. Questa sezione dimostra il teorema di Denjoy: un diffeomorfismo di classe $C^2$ della circonferenza con numero di rotazione irrazionale è coniugato alla rotazione.

## Tempi di ritorno più vicino

La dimostrazione confronta l'applicazione nei tempi in cui un'orbita ritorna più vicina al punto di partenza. Per un numero reale $t$ sia $\| t \|$ la sua distanza dall'intero più vicino, così che $\| n\rho \|$ è la distanza sulla circonferenza da $0$ a $R_\rho^n(0)$.

Sia $\rho$ irrazionale. Un numero $q \ge 1$ è un *tempo di ritorno più vicino* di $\rho$ se $\| q\rho \| < \| j\rho \|$ per $1 \le j < q$. Il numero $1$ è un tempo di ritorno più vicino, e ce ne sono infiniti, poiché $\| j\rho \|$ non è mai $0$ ma assume valori piccoli quanto si vuole, per il @thm:orb-irrational-rotation. La @sec:rotn-link-t1 li trova tutti dalla frazione continua di $\rho$; per il rapporto aureo sono i numeri di Fibonacci $1, 2, 3, 5, 8, \ldots$

::: lemma lem:rotn-disjoint-arcs (Archi fino al tempo di ritorno più vicino)
Sia $f$ un omeomorfismo della circonferenza con numero di rotazione irrazionale $\rho$, sia $q$ un tempo di ritorno più vicino di $\rho$ e sia $x \in \mathbb{S}$. Sia $J_0$ l'arco aperto più breve tra i due archi aperti con estremi $-q\rho$ e $0$, di lunghezza $\| q\rho \|$. Sia $J$ l'arco aperto con estremi $f^{-q}(x)$ e $x$ percorso nello stesso verso di $J_0$. Quindi $J$ va da $f^{-q}(x)$ a $x$ in senso positivo se $J_0$ va da $-q\rho$ a $0$ in senso positivo, e da $x$ a $f^{-q}(x)$ altrimenti. Allora gli archi $J, f(J), \ldots, f^{q-1}(J)$ sono a due a due disgiunti.
:::

::: proof
Supponi prima $f = R_\rho$ e $x = 0$. Allora $J = J_0$ è un arco di lunghezza $\| q\rho \|$ con estremi $0$ e $-q\rho$, e $R_\rho^i(J)$ è lo stesso arco traslato di $i\rho$. Due archi della stessa lunghezza $\| q\rho \|$ che si sovrappongono hanno gli estremi corrispondenti a distanza minore di $\| q\rho \|$. Per $0 \le i < k < q$ gli estremi di $R_\rho^i(J)$ e $R_\rho^k(J)$ differiscono di $(k - i)\rho$ modulo $1$, e $\| (k - i)\rho \| > \| q\rho \|$ poiché $0 < k - i < q$. Quindi gli archi sono disgiunti.

Per $f$ qualsiasi, gli archi $f^i(J)$ hanno gli estremi nell'orbita di $x$, nelle posizioni $i - q$ e $i$. Per la @prop:rotn-order i punti $f^n(x)$, $-q \le n < q$, stanno sulla circonferenza nello stesso ordine ciclico dei punti $n\rho$. Che due archi con estremi in un'orbita si sovrappongano dipende solo dall'ordine ciclico dei quattro estremi e dai versi degli archi. Quindi gli archi $f^i(J)$ sono disgiunti perché lo sono gli archi $R_\rho^i(J_0)$.
:::

## Il teorema

Misuriamo quanto varia la derivata con la variazione totale di $\log f'$ lungo la circonferenza, come nella @def:bv-variation:
$$ V = \sup \sum_{i = 1}^{k} | \log f'(t_i) - \log f'(t_{i-1}) | , $$
con l'estremo superiore su tutti i punti $t_0 < t_1 < \cdots < t_k = t_0 + 1$. Se $f$ è di classe $C^2$, allora $\log f'$ è di classe $C^1$ e $V = \int_0^1 |f''/f'| \, dt$ è finita, per la @prop:bv-lipschitz.

::: theorem thm:rotn-denjoy (Teorema di Denjoy)
Sia $f$ un diffeomorfismo di classe $C^1$ della circonferenza con numero di rotazione irrazionale $\rho$, e supponi che $\log f'$ abbia variazione limitata $V < \infty$. In particolare, $f$ può essere un diffeomorfismo di classe $C^2$ della circonferenza. Allora $f$ non ha intervalli erranti ed è coniugato alla rotazione $R_\rho$.
:::

::: proof
La dimostrazione si basa su una stima della distorsione di $f^q$. Siano $x$ e $y$ punti tali che gli archi tra $f^i(x)$ e $f^i(y)$, per $0 \le i < q$, siano a due a due disgiunti. Per la regola della catena,
$$ | \log (f^q)'(x) - \log (f^q)'(y) | \le \sum_{i=0}^{q-1} | \log f'(f^i(x)) - \log f'(f^i(y)) | \le V , $$ {#eq:rotn-distortion}
poiché i $q$ termini sono differenze di $\log f'$ su archi disgiunti e la loro somma è al più la variazione totale.

Sia $q$ un tempo di ritorno più vicino e $x \in \mathbb{S}$, e poni $y = f^{-q}(x)$. Per il @lem:rotn-disjoint-arcs gli archi $f^i(J)$ tra $f^i(y)$ e $f^i(x)$ sono disgiunti per $0 \le i < q$. Quindi vale l'@eq:rotn-distortion, e poiché $(f^{-q})'(x) = 1/(f^q)'(y)$,
$$ (f^q)'(x) \, (f^{-q})'(x) = \frac{(f^q)'(x)}{(f^q)'(y)} \ge e^{-V} . $$ {#eq:rotn-denjoy-product}

Supponi ora che $I$ sia un intervallo errante, e indica con $|I|$ la lunghezza di un arco. Gli archi $f^n(I)$, $n \in \mathbb{Z}$, sono disgiunti, quindi $\sum_n |f^n(I)| \le 1$, e $|f^n(I)| \to 0$ per $|n| \to \infty$. Per ogni $q$, gli archi $I, f(I), \ldots, f^{q-1}(I)$ sono disgiunti, quindi l'@eq:rotn-distortion vale per due punti qualsiasi di $I$, e nello stesso modo per $f^{-q}$ e gli archi $f^{-1}(I), \ldots, f^{-q}(I)$. Per il teorema di Lagrange esistono $\xi$ ed $\eta$ in $I$ tali che $|f^q(I)| = (f^q)'(\xi) |I|$ e $|f^{-q}(I)| = (f^{-q})'(\eta) |I|$. Fissa $x \in I$. Allora, per la stima della distorsione usata due volte e per l'@eq:rotn-denjoy-product,
$$ |f^q(I)| \, |f^{-q}(I)| \ge e^{-2V} (f^q)'(x) (f^{-q})'(x) |I|^2 \ge e^{-3V} |I|^2 $$
per ogni tempo di ritorno più vicino $q$. Questi tempi sono infiniti e per loro il primo membro tende a $0$. Questa è una contraddizione, quindi $f$ non ha intervalli erranti.

Per la discussione dopo la @def:rotn-wandering-interval, l'insieme $\Omega$ del @thm:rotn-poincare è allora tutta la circonferenza, ogni orbita è densa, e $f$ è coniugato a $R_\rho$ per la parte 2 di questo teorema.
:::

La coniugazione $h$ del teorema di Denjoy è un omeomorfismo, ma può non essere liscia. Arnold dimostrò che $h$ è analitica quando $f$ è un'applicazione analitica vicina a una rotazione e $\rho$ soddisfa una condizione diofantea, che la tiene lontana dalle frazioni con denominatori piccoli. Herman dimostrò una versione globale: per quasi ogni $\rho$, un diffeomorfismo $f$ liscio è coniugato a $R_\rho$ in modo liscio [@arnold1961; @herman1979]. Per altri valori irrazionali di $\rho$, la coniugazione può non essere liscia, e nemmeno assolutamente continua.

La conclusione del teorema di Denjoy vale anche per applicazioni come quelle di Arnold $f_{\omega, 1}$, che non sono diffeomorfismi per colpa di un punto. Yoccoz dimostrò che nemmeno queste hanno intervalli erranti, con uno studio più fine della distorsione vicino al punto critico [@demelo1993]. Quindi per $0 \le K \le 1$, ogni membro della famiglia di Arnold con numero di rotazione irrazionale è coniugato a una rotazione, e ogni orbita è densa.

::: check chk:rotn-denjoy
1. Calcola la variazione $V$ di $\log F'$ per l'applicazione di Arnold $F_{\omega, K}$ con $K = \frac12$.
2. Perché il teorema di Denjoy non vale per l'esempio della @prop:rotn-denjoy-example?
3. L'applicazione di Arnold $f_{\omega, 1}$ è un diffeomorfismo di classe $C^2$?
:::
