---
title: Insiemi compatti di $\mathbb{R}^m$ e di spazi di successioni
source: content/N3-real-analysis/04-compactness/05-cpt-heine-borel.md
source_hash: "72c445cf"
translator: agent
reviewed_by: ""
---

Il teorema principale della @sec:cpt-equivalence trasforma la questione della compattezza in due domande: l'insieme è completo ed è totalmente limitato? In $\mathbb{R}^m$ entrambe hanno risposte facili. In $\ell^2$ la seconda è la parte difficile, e la risposta dipende dalle code delle successioni.

## Il teorema di Heine-Borel

::: theorem thm:cpt-heine-borel (Teorema di Heine-Borel)
Un sottoinsieme di $\mathbb{R}^m$, con una qualunque delle metriche $d_1$, $d_2$ e $d_\infty$, è compatto esattamente quando è chiuso e limitato.
:::

::: proof
Un insieme compatto è chiuso e limitato per la @prop:cpt-closed-bounded. Viceversa, sia $K$ chiuso e limitato. Lo spazio $\mathbb{R}^m$ è completo (@prop:cmpl-rm-complete), quindi $K$ è completo per il @thm:cmpl-closed-subspace. È totalmente limitato per la @prop:cpt-rm-totally-bounded. Per il @thm:cpt-sequential-equivalence è compatto.
:::

::: lean thm:cpt-heine-borel
:::

Questa dimostrazione passa per le successioni, perché lo fa il teorema principale. Le dimostrazioni originali lavoravano solo con ricoprimenti, per bisezione. Eccone una di questo tipo. Non usa successioni, se non nel teorema dell'intersezione di Cantor.

::: proof (Una seconda dimostrazione, per bisezione)
Per la @prop:cpt-closed-subset basta mostrare che un cubo $Q_0 = [-R, R]^m$ è compatto, poiché ogni insieme chiuso e limitato è contenuto in un cubo di questo tipo. Le tre metriche hanno gli stessi insiemi aperti, quindi hanno gli stessi ricoprimenti aperti, e possiamo usare $d_\infty$. Rispetto a questa, il diametro di un cubo è il suo lato. Sia $\mathcal{U}$ un ricoprimento aperto di $Q_0$ e supponiamo che nessuna sottofamiglia finita ricopra $Q_0$.

Dividiamo a metà ogni lato di $Q_0$. Questo divide $Q_0$ in $2^m$ cubi chiusi di lato $R$. Se ciascuno avesse un sottoricoprimento finito, tutti insieme ne darebbero uno di $Q_0$. Quindi qualche cubo $Q_1$ tra questi non ha un sottoricoprimento finito. Ripetendo l'operazione, troviamo cubi chiusi $Q_0 \supseteq Q_1 \supseteq Q_2 \supseteq \cdots$, dove $Q_k$ ha lato $2R/2^k$ e nessun sottoricoprimento finito (@fig:cpt-bisection).

Per il @thm:cmpl-cantor-intersection, i cubi hanno un punto comune $x$. Qualche elemento $U$ di $\mathcal{U}$ contiene $x$, e qualche palla $B(x, r)$ sta in $U$. Scegliamo $k$ con $2R/2^k < r$. Ogni punto $y \in Q_k$ soddisfa $d_\infty(y, x) \le 2R/2^k < r$, poiché entrambi i punti stanno in $Q_k$. Quindi $Q_k \subseteq U$, e il singolo insieme $U$ è un sottoricoprimento finito di $Q_k$. Questo contraddice la scelta di $Q_k$.
:::

::: figure fig:cpt-bisection {fig=n3-cpt-bisection width=0.75}
La bisezione nella seconda dimostrazione, per $m = 2$. Il quadrato $Q_0$ è diviso in quattro quadrati, e $Q_1$ è uno di quelli che non hanno un sottoricoprimento finito. Viene diviso di nuovo, e così via. I quadrati colorati si stringono attorno a un punto $x$, e un insieme aperto del ricoprimento che contiene $x$ inghiotte un intero quadrato $Q_k$.
:::

Il teorema rende compatti molti insiemi in una volta sola. In $\mathbb{R}^m$ le palle chiuse, le sfere, i cubi chiusi e le loro unioni finite sono compatti. Lo è anche l'insieme $\{ (x, y) : x^2 + y^4 \le 1 \}$: è chiuso poiché la condizione è una disuguaglianza non stretta tra funzioni continue, e limitato poiché è contenuto nel quadrato $[-1, 1]^2$. L'insieme $\{ (x, y) : xy = 1 \}$ è chiuso ma non limitato, quindi non è compatto.

## Insiemi chiusi e limitati che non sono compatti

Negli spazi di successioni e di funzioni essere chiuso e limitato non basta più.

::: proposition prop:cpt-l2-ball (La palla unitaria chiusa di $\ell^2$ non è compatta)
La palla unitaria chiusa $\{ x \in \ell^2 : d_2(x, 0) \le 1 \}$ è chiusa e limitata, ma non è compatta.
:::

::: proof
È una palla chiusa, quindi è chiusa, ed è limitata. Non è totalmente limitata per l'@ex:cpt-l2-ball-not-tb, quindi non è compatta per il @thm:cpt-sequential-equivalence. Direttamente, la successione $(e^{(n)})$ dei versori che vi appartiene non ha nessuna sottosuccessione convergente.
:::

Lo stesso vale per le palle unitarie chiuse di $\ell^1$ e $\ell^\infty$, con i versori, e per la palla unitaria chiusa di $C[0, 1]$ con la distanza uniforme, con le funzioni a tenda della @sec:cpt-sequential. La palla unitaria chiusa di $\ell^1$ è l'oggetto dell'@exr:cpt-l1-ball. Il Capitolo 7 dimostra che non è un caso. In uno spazio normato la palla unitaria chiusa è compatta esattamente quando lo spazio ha dimensione finita.

## Il cubo di Hilbert

Gli insiemi compatti in $\ell^2$ esistono, ma devono essere sottili nelle coordinate lontane. L'esempio standard fa variare l'$n$-esimo termine in un intervallo la cui lunghezza decade con $n$.

::: definition def:cpt-hilbert-cube (Cubo di Hilbert)
Il **cubo di Hilbert** è l'insieme
$$ H = \{ x \in \ell^2 : 0 \le x_n \le 1/n \text{ per ogni } n \ge 1 \} $$
con la metrica $d_2$ di $\ell^2$.
:::

::: lean def:cpt-hilbert-cube
:::

Ogni successione con $0 \le x_n \le 1/n$ appartiene a $\ell^2$, poiché $\sum 1/n^2$ converge. Quindi $H$ è il prodotto degli intervalli $[0, 1/n]$, collocato dentro $\ell^2$ (@fig:cpt-hilbert-cube).

::: figure fig:cpt-hilbert-cube {fig=n3-cpt-hilbert-cube width=1}
Un punto $x$ del cubo di Hilbert. Le barre grigie sono gli intervalli $[0, 1/n]$ per $n = 1, \dots, 14$, e i punti colorati mostrano i termini $x_n$, uno in ogni barra. Le barre si rimpiccioliscono, quindi i termini lontani sono piccoli per tutti i punti del cubo insieme.
:::

::: proposition prop:cpt-hilbert-cube (Il cubo di Hilbert è compatto)
Il cubo di Hilbert $H$ è un insieme compatto di $\ell^2$.
:::

::: proof
L'insieme $H$ è chiuso in $\ell^2$. Se $x^{(k)} \in H$ e $x^{(k)} \to x$ in $\ell^2$, allora $|x^{(k)}_n - x_n| \le d_2(x^{(k)}, x)$, quindi ogni termine converge. I limiti conservano le disuguaglianze $0 \le x^{(k)}_n \le 1/n$, quindi $x \in H$. Lo spazio $\ell^2$ è completo (@prop:cmpl-l2-complete), quindi per il @cor:cpt-closed-totally-bounded basta mostrare che $H$ è totalmente limitato.

Sia $\varepsilon > 0$. Scegliamo $N$ con $\sum_{n > N} 1/n^2 < \varepsilon^2 / 4$, il che è possibile poiché la serie converge. Per $x \in H$ poniamo $P(x) = (x_1, \dots, x_N, 0, 0, \dots)$. Allora
$$ d_2(x, P(x))^2 = \sum_{n > N} x_n^2 \le \sum_{n > N} \frac{1}{n^2} < \frac{\varepsilon^2}{4} . $$
Le successioni nulle dopo la posizione $N$ formano una copia di $\mathbb{R}^N$ con la metrica $d_2$. In questa copia l'insieme $P(H)$ è limitato, quindi ammette una $(\varepsilon/2)$-rete finita $G$ per la @prop:cpt-rm-totally-bounded. Per $x \in H$ scegliamo $g \in G$ con $d_2(P(x), g) < \varepsilon/2$. Allora $d_2(x, g) \le d_2(x, P(x)) + d_2(P(x), g) < \varepsilon$. Quindi $G$ è una $\varepsilon$-rete finita di $H$.
:::

La dimostrazione usa solo che le code $\sum_{n > N} x_n^2$ sono piccole per tutti gli $x \in H$ insieme. L'@exr:cpt-l2-tails mostra che questa condizione, insieme alle condizioni «chiuso» e «limitato», caratterizza gli insiemi compatti di $\ell^2$. Il cubo di tutte le successioni con $0 \le x_n \le 1$ non sta in $\ell^2$. L'insieme degli $x \in \ell^2$ con $0 \le x_n \le 1$ vi sta dentro, contiene i versori e non è compatto.

::: check chk:cpt-heine-borel
1. Quali di questi insiemi sono compatti: la palla unitaria chiusa di $\mathbb{R}^5$ con $d_1$, l'insieme $\{ x \in \mathbb{R}^2 : 1 \le d_2(x, 0) < 2 \}$, il grafico $\{ (x, \sin(1/x)) : 0 < x \le 1 \}$?
2. Dimostra che l'insieme $\{ x \in \ell^2 : |x_n| \le 2^{-n} \text{ per ogni } n \}$ è compatto.
3. Nella seconda dimostrazione del @thm:cpt-heine-borel, dove si usa il fatto che i cubi $Q_k$ sono chiusi?
:::

## Ancora gli insiemi compatti di $\mathbb{R}^n$ {#sec:cpt-link-n2 link=N2}

N2, Capitolo 2, ha definito un insieme compatto di $\mathbb{R}^n$ per mezzo delle successioni (@def:compact-rn), cioè come insieme sequenzialmente compatto. Ha dimostrato che questi sono gli insiemi chiusi e limitati (@thm:heine-borel), con il teorema di Bolzano-Weierstrass in $\mathbb{R}^n$ (@thm:bolzano-weierstrass-rn). Un'osservazione di quel capitolo (@rem:top-open-covers) descriveva la compattezza mediante ricoprimenti aperti, e l'@exr:top-lebesgue-number ha dimostrato il lemma del numero di Lebesgue in $\mathbb{R}^n$ e ne ha dedotto i sottoricoprimenti finiti.

Questo capitolo colloca quei risultati in ogni spazio metrico. La definizione sequenziale di N2 e la definizione mediante ricoprimenti usate qui coincidono in ogni spazio metrico, per il @thm:cpt-sequential-equivalence. La dimostrazione che un insieme sequenzialmente compatto è compatto è il ragionamento dell'@exr:top-lebesgue-number, con una $\delta$-rete finita al posto dei cubi di $\mathbb{R}^n$. Ciò che non si trasporta è il passo da limitato a compatto. In $\mathbb{R}^n$ un insieme limitato è totalmente limitato, mentre in $\ell^2$, $\ell^\infty$ e $C[0, 1]$ può non esserlo. Perciò in questi spazi «chiuso e limitato» viene sostituito da «chiuso e totalmente limitato» oppure, per insiemi di successioni, da «chiuso, limitato e con code uniformemente piccole».
