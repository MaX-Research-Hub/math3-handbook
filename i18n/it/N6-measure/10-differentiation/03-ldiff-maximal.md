---
title: La funzione massimale
source: content/N6-measure/10-differentiation/03-ldiff-maximal.md
source_hash: "fd23af56"
translator: agent
reviewed_by: ""
---

La dimostrazione del teorema di differenziazione deve controllare tutte le medie insieme, per tutti i raggi piccoli. Per questo prendiamo la media più grande.

::: definition def:ldiff-maximal (Funzione massimale di Hardy-Littlewood)
Sia $f \in L^1_{\mathrm{loc}}(\mathbb{R}^n)$. La **funzione massimale di Hardy-Littlewood** di $f$ è
$$ Mf(x) = \sup_{r > 0} A_r |f|(x) = \sup_{r > 0} \frac{1}{m(B(x, r))} \int_{B(x, r)} |f| \, dm , $$ {#eq:ldiff-maximal}
con valori in $[0, \infty]$.
:::

Per la @prop:ldiff-continuous-averages ogni $A_r |f|$ è continua, quindi $\{ Mf > \alpha \} = \bigcup_{r > 0} \{ A_r |f| > \alpha \}$ è aperto per ogni $\alpha$. Dunque $Mf$ è semicontinua inferiormente e, in particolare, misurabile secondo Borel. Dalla definizione, $M(f + g) \le Mf + Mg$ e $M(tf) = |t| \, Mf$, e $Mf \le L$ quando $|f| \le L$ quasi ovunque. La @fig:ldiff-maximal disegna $Mf$ per una gaussiana.

::: figure fig:ldiff-maximal {fig=n6-ldiff-maximal width=0.95}
La funzione $f(x) = e^{-x^2}$ (in nero) e la sua funzione massimale $Mf$ (a colori), calcolata con raggi su una griglia fitta. $Mf(0) = 1$, e $Mf \ge f$. Per $|x|$ grande la palla migliore contiene quasi tutta la massa $\int f = \sqrt{\pi}$, e $Mf(x)$ si comporta come $\frac{\sqrt{\pi}}{2 |x|}$ (linea tratteggiata), ma il rapporto tende a $1$ lentamente. Per $x = 6$, $Mf(x) \approx 0.118$ e $\frac{\sqrt{\pi}}{12} \approx 0.148$.
:::

::: proposition prop:ldiff-maximal-not-integrable (La funzione massimale non è integrabile)
Sia $f \in L^1_{\mathrm{loc}}(\mathbb{R}^n)$ non nulla su un insieme di misura positiva. Allora esistono $\kappa > 0$ e $R > 0$ tali che $Mf(x) \ge \kappa \, |x|^{-n}$ per $|x| \ge R$, e $Mf$ non è integrabile su $\mathbb{R}^n$.
:::

::: proof
Per la convergenza monotona $\int_{B(0, k)} |f| \to \int |f| > 0$, quindi $\beta = \int_{B(0, R)} |f| > 0$ per un opportuno $R$. Se $|x| \ge R$, allora $B(0, R) \subseteq B(x, 2|x|)$, dunque $Mf(x) \ge \beta / m(B(x, 2|x|)) = \kappa \, |x|^{-n}$ con $\kappa = \beta / (2^n m(B(0, 1)))$. Sul guscio $D_k = \{ 2^k R \le |x| < 2^{k+1} R \}$, di misura $(2^n - 1) \, 2^{kn} R^n \, m(B(0, 1))$, si ha $|x|^{-n} > 2^{-(k+1)n} R^{-n}$. Quindi $\int_{D_k} Mf \ge \kappa (1 - 2^{-n}) \, m(B(0, 1))$, lo stesso numero positivo per ogni $k \ge 0$, e i gusci sono disgiunti.
:::

Dunque $Mf$ non appartiene a $L^1$, nemmeno per $f \in L^1$. Però ci va vicino. La disuguaglianza di Markov dà $m\{ |f| > \alpha \} \le \frac{1}{\alpha} \lVert f \rVert_1$ (@prop:lint-markov), e $Mf$ soddisfa la stessa stima a meno di una costante.

::: theorem thm:ldiff-maximal-inequality (Disuguaglianza massimale di Hardy-Littlewood)
Per $f \in L^1(\mathbb{R}^n)$ e $\alpha > 0$,
$$ m\{ Mf > \alpha \} \le \frac{3^n}{\alpha} \lVert f \rVert_1 . $$ {#eq:ldiff-weak-type}
:::

::: proof
Sia $E = \{ Mf > \alpha \}$, un insieme aperto, e sia $K \subseteq E$ compatto. Per ogni $x \in K$ esiste un raggio $r_x$ tale che $A_{r_x} |f|(x) > \alpha$, cioè
$$ m(B(x, r_x)) < \frac{1}{\alpha} \int_{B(x, r_x)} |f| \, dm . $$
Le palle aperte $B(x, r_x)$ ricoprono $K$, quindi un numero finito di esse ricopre $K$. La parte 1 del @thm:ldiff-vitali-lemma dà tra queste palle disgiunte $B_1, \dots, B_j$ con
$$ m(K) \le 3^n \sum_{l=1}^{j} m(B_l) \le \frac{3^n}{\alpha} \sum_{l=1}^{j} \int_{B_l} |f| \, dm \le \frac{3^n}{\alpha} \lVert f \rVert_1 . $$
Per il @thm:omeas-regularity, che vale su $\mathbb{R}^n$ per la @sec:omeas-rn, per ogni $\varepsilon > 0$ esiste un chiuso $F \subseteq E$ con $m(E \setminus F) < \varepsilon$. Gli insiemi compatti $F \cap \{ |x| \le k \}$ hanno misure crescenti verso $m(F)$, quindi $m(E) \le \frac{3^n}{\alpha} \lVert f \rVert_1 + \varepsilon$ per ogni $\varepsilon$.
:::

Una stima $m\{ |Tf| > \alpha \} \le \frac{C}{\alpha} \lVert f \rVert_1$ per ogni $f$ e $\alpha > 0$ è una **disuguaglianza di tipo debole** per l'applicazione $T$. L'identità la soddisfa con $C = 1$, per la disuguaglianza di Markov. La @fig:ldiff-weak-type verifica l'@eq:ldiff-weak-type per una funzione.

::: figure fig:ldiff-weak-type {fig=n6-ldiff-weak-type width=0.95}
La funzione $f$ con due gobbe $\max(0, 1 - 4|x|)$ e $\max(0, 1 - 2|x - 2|)$, con $\lVert f \rVert_1 = 0.75$ (in nero), e $Mf$ (a colori). Per $\alpha = 0.3$ l'insieme $\{ Mf > \alpha \}$ è dato dai due segmenti spessi sull'asse, di lunghezza totale circa $1.45$. La stima dell'@eq:ldiff-weak-type è $3 \cdot 0.75 / 0.3 = 7.5$.
:::

Per $p > 1$, mettendo insieme le stime deboli per tutti gli $\alpha$ si ottiene una stima in $L^p$.

::: proposition prop:ldiff-maximal-lp (Disuguaglianza massimale in $L^p$)
Sia $1 < p \le \infty$ e $f \in L^p(\mathbb{R}^n)$. Allora $\lVert Mf \rVert_p \le C_p \lVert f \rVert_p$, con $C_\infty = 1$ e $C_p = 2 \big( \frac{3^n p}{p - 1} \big)^{1/p}$ per $p < \infty$.
:::

::: proof
Il caso $p = \infty$ è $Mf \le \lVert f \rVert_\infty$. Sia $p < \infty$ e $\alpha > 0$. Scrivi $f = f_1 + f_2$ con $f_1 = f \mathbf{1}_{\{ |f| > \alpha/2 \}}$. Allora $|f_2| \le \alpha/2$, quindi $Mf \le Mf_1 + \frac{\alpha}{2}$, e $\{ Mf > \alpha \} \subseteq \{ Mf_1 > \alpha/2 \}$. Inoltre $f_1 \in L^1$, poiché $|f_1| \le |f|^p (2/\alpha)^{p-1}$. Per il @thm:ldiff-maximal-inequality,
$$ m\{ Mf > \alpha \} \le \frac{2 \cdot 3^n}{\alpha} \int_{\{ |f| > \alpha/2 \}} |f| \, dm . $$
Come nella dimostrazione della @prop:fub-layer-cake, il teorema di Tonelli dà $\int (Mf)^p = p \int_0^\infty \alpha^{p-1} m\{ Mf > \alpha \} \, d\alpha$. Con la stima e ancora Tonelli,
$$ \int (Mf)^p \, dm \le 2 \cdot 3^n p \int |f(x)| \int_0^{2|f(x)|} \alpha^{p-2} \, d\alpha \, dx = \frac{2^p \, 3^n p}{p - 1} \int |f|^p \, dm . $$
L'integrale interno è finito perché $p > 1$.
:::

La dimostrazione non funziona per $p = 1$ solo nell'ultimo passaggio, dove $\int_0 \alpha^{-1} \, d\alpha = \infty$, e la @prop:ldiff-maximal-not-integrable mostra che in $L^1$ non vale nessuna stima.

Le stesse idee funzionano per le successioni. Per $a_1, \dots, a_N$, poni $a_j = 0$ per gli altri interi $j$, e sia $Ma(i)$ la media più grande di $|a_j|$ sulle finestre $i - k \le j \le i + k$ con $k \ge 0$. La scelta golosa dell'@alg:ldiff-vitali funziona per finestre di interi, e dà $\#\{ i : 1 \le i \le N, \ Ma(i) > \alpha \} \le \frac{3}{\alpha} \sum_j |a_j|$.

::: algorithm alg:ldiff-maximal (Funzione massimale discreta)
1. dati i numeri $a_1, \dots, a_N$
2. poni $S_0 = 0$ e $S_j = S_{j-1} + |a_j|$ per $j = 1, \dots, N$
3. per ogni $i$, sia $Ma(i)$ il valore più grande di $(S_{\min(i+k, N)} - S_{\max(i-k, 1) - 1}) / (2k + 1)$ per $k = 0, \dots, N$
4. restituisci $Ma$
:::

```go file=examples/N6/maximal/maximal.go region=maximal
for i := range n {
    for k := 0; k <= n; k++ {
        lo, hi := max(i-k, 0), min(i+k+1, n)
        avg := (s[hi] - s[lo]) / float64(2*k+1)
        m[i] = max(m[i], avg)
    }
}
```

Le somme parziali $S_j$ danno la somma su ogni finestra in un passaggio, quindi l'algoritmo richiede $O(N^2)$ passaggi, contro $O(N^3)$ se si ricalcolasse ogni finestra daccapo. Le finestre con $k > N$ aggiungono solo zeri, quindi abbassano la media.

::: check chk:ldiff-maximal
1. Sia $f = \mathbf{1}_{[0, 1]}$ su $\mathbb{R}$. Dimostra che $Mf(3) \ge \frac16$ con la palla $B(3, 3)$.
2. Perché $Mf(x) \ge |f(x)|$ in ogni punto di continuità di $f$?
3. Calcola $Ma$ per la successione $a = (0, 3, 0)$.
:::
