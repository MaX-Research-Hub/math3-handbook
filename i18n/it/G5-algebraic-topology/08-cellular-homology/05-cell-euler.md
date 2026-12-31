---
title: La caratteristica di Eulero
source: content/G5-algebraic-topology/08-cellular-homology/05-cell-euler.md
source_hash: "7add8c6f"
translator: agent
reviewed_by: ""
---

L'icosaedro e la sfera con due celle hanno dato lo stesso numero $2$ nella @sec:cell-examples. L'omologia cellulare spiega il perché e mostra che nessun'altra struttura cellulare sulla sfera può dare un numero diverso.

::: definition def:cell-euler (Caratteristica di Eulero di un complesso CW)
Sia $X$ un complesso CW finito con $c_k$ celle di dimensione $k$. La **caratteristica di Eulero di un complesso CW** $X$ è il numero intero
$$ \chi(X) = \sum_{k \ge 0} (-1)^k c_k = c_0 - c_1 + c_2 - \cdots . $$
:::

Per come è definita, $\chi(X)$ dipende dalle celle. Il teorema seguente mostra che dipende solo dall'omologia di $X$, quindi solo dal suo tipo omotopico. Questa è la promessa della Sezione 10.4 di G3: lì la curvatura mostra che il numero $V - E + F$ di una superficie è lo stesso per tutte le triangolazioni, ma solo per superfici lisce.

::: theorem thm:cell-euler-invariance (La caratteristica di Eulero è un invariante di omotopia) {lean="none: the proof needs cellular homology, which Mathlib does not have"}
Sia $X$ un complesso CW finito. Allora
$$ \chi(X) = \sum_{k \ge 0} (-1)^k b_k(X) , $$ {#eq:cell-euler-betti}
dove $b_k(X)$ è il numero di Betti della @def:shom-betti. Quindi due complessi CW finiti dello stesso tipo omotopico hanno la stessa caratteristica di Eulero, quali che siano le loro celle.
:::

::: proof
Sia $N$ la dimensione di $X$ e sia $D_k$ la matrice a coefficienti interi di $d_k$ nella base delle celle, con $c_{k-1}$ righe e $c_k$ colonne. Considera $D_k$ come un'applicazione lineare $\mathbb{Q}^{c_k} \to \mathbb{Q}^{c_{k-1}}$, con rango $r_k$ e nullità $z_k = \dim \ker D_k$. Poni $r_0 = r_{N+1} = 0$. Per il teorema del rango, $c_k = z_k + r_k$ per ogni $k$.

Il rango $r_k$ è anche il numero di fattori invarianti di $D_k$, poiché la forma normale di Smith si ottiene con operazioni invertibili sulle righe e sulle colonne. Quindi il @thm:shom-snf-homology e il @thm:cell-cellular-singular danno $b_k(X) = c_k - r_k - r_{k+1} = z_k - r_{k+1}$. Quindi
$$ \sum_k (-1)^k c_k = \sum_k (-1)^k (b_k + r_{k+1} + r_k) = \sum_k (-1)^k b_k + \sum_k (-1)^k (r_k + r_{k+1}) . $$
Nell'ultima somma ogni $r_k$ con $1 \le k \le N$ compare due volte, con i segni $(-1)^k$ e $(-1)^{k-1}$, quindi la somma è $0$. Gli spazi omotopicamente equivalenti hanno omologia isomorfa (@thm:shom-homotopy-invariance), quindi il secondo membro dell'@eq:cell-euler-betti dipende solo dal tipo omotopico.
:::

Lo stesso calcolo è la @prop:shom-euler per un complesso di catene libero finito. Su un campo è l'enunciato dell'@exr:quo-alternating-proof, applicato alle successioni esatte $0 \to \ker D_k \to \mathbb{Q}^{c_k} \to \operatorname{im} D_k \to 0$. Il passo $c_k = z_k + r_k$ è quello che l'@exr:cell-lean-rank-nullity verifica in Lean.

::: algorithm alg:cell-euler (Caratteristica di Eulero in due modi)
1. In ingresso: i numeri $c_0, \ldots, c_N$ delle celle e le matrici di bordo $D_1, \ldots, D_N$ di un complesso CW finito
2. sia $\chi_1 = \sum_k (-1)^k c_k$
3. trova i numeri di Betti $b_k$ con l'@alg:shom-homology, e sia $\chi_2 = \sum_k (-1)^k b_k$
4. restituisci $\chi_1$ e $\chi_2$; per il @thm:cell-euler-invariance sono uguali
:::

Le funzioni `EulerCells` ed `EulerBetti` del pacchetto `cellular` calcolano $\chi_1$ e $\chi_2$. Per $\mathbb{R}P^n$ le celle danno $1 - 1 + 1 - \cdots \pm 1$, che vale $1$ per $n$ pari e $0$ per $n$ dispari. I numeri di Betti della @prop:cell-rpn danno lo stesso risultato: $b_0 = 1$ e $b_n = 1$ per $n$ dispari. Per $\mathbb{C}P^n$ i due conteggi danno $n + 1$. Le superfici della @prop:cell-surfaces danno $\chi(S^2) = 2$, $\chi(M_g) = 1 - 2 g + 1 = 2 - 2 g$ e $\chi(N_h) = 2 - h$. Il toro $T^n$ con $n \ge 1$ dà $\sum_k (-1)^k \binom{n}{k} = 0$.

## Poliedri

Un poliedro convesso $P$ in $\mathbb{R}^3$ ha $V$ vertici, $E$ spigoli e $F$ facce. Scegli un punto $o$ interno a $P$. Per la convessità, ogni semiretta da $o$ incontra il bordo $\partial P$ in esattamente un punto, e questo dà un omeomorfismo da $\partial P$ sulla sfera unitaria attorno a $o$. I vertici, gli spigoli aperti e le facce aperte sono le celle di una struttura cellulare su $\partial P$. Ogni faccia è un poligono convesso, un disco chiuso il cui bordo è un ciclo di spigoli.

::: corollary cor:cell-euler-polyhedra (Formula di Eulero) {lean="none: the proof needs the invariance of the Euler characteristic, which this library has not stated yet"}
Per un poliedro convesso con $V$ vertici, $E$ spigoli e $F$ facce, $V - E + F = 2$.
:::

::: proof
Le celle di $\partial P$ danno $\chi(\partial P) = V - E + F$. Per il @thm:cell-euler-invariance questo è uguale a $\chi$ della struttura su $S^2$ con un punto e una $2$-cella, che è $1 + 1 = 2$.
:::

La @fig:cell-polyhedra elenca i cinque solidi platonici. Hanno $(V, E, F)$ uguali a $(4, 6, 4)$, $(8, 12, 6)$, $(6, 12, 8)$, $(20, 30, 12)$ e $(12, 30, 20)$, e ognuno dà $2$. Eulero enunciò la formula nel 1758 per tutti i poliedri convessi. La convessità serve solo per avere l'omeomorfismo con $S^2$. Un toro poliedrico, come una cornice fatta di tubi quadrati, ha $V - E + F = 0 = \chi(T^2)$.

::: figure fig:cell-polyhedra {fig=g5-cell-polyhedra width=1}
I cinque solidi platonici con i loro numeri di vertici, spigoli e facce. Tetraedro $4 - 6 + 4$, cubo $8 - 12 + 6$, ottaedro $6 - 12 + 8$, dodecaedro $20 - 30 + 12$, icosaedro $12 - 30 + 20$. Ogni somma alternata è $2$, la caratteristica di Eulero della sfera.
:::

Lo stesso ragionamento funziona in ogni dimensione. Il bordo di un poliedro convesso di dimensione $d$ è omeomorfo a $S^{d-1}$, e le sue facce di dimensione $k < d$ sono le celle. Se ha $f_k$ facce di dimensione $k$, allora
$$ f_0 - f_1 + f_2 - \cdots + (-1)^{d-1} f_{d-1} = \chi(S^{d-1}) = 1 + (-1)^{d-1} . $$ {#eq:cell-euler-poincare}
Il $4$-cubo ha $16$ vertici, $32$ spigoli, $24$ quadrati e $8$ cubi sul bordo, e $16 - 32 + 24 - 8 = 0$. Poincaré dimostrò l'@eq:cell-euler-betti per i suoi complessi [@poincare1895; @poincare1899b], e l'@eq:cell-euler-poincare fu tra le sue prime applicazioni. L'@exr:cell-compute-polytopes la verifica su altri esempi.

## Rivestimenti

Un rivestimento di un complesso finito con $k$ fogli solleva ogni $k$-cella volte. Quindi moltiplica ogni conteggio $c_n$ per $k$.

::: proposition prop:cell-covering-euler (Caratteristica di Eulero di un rivestimento) {lean="none: this library has not stated it yet"}
Sia $X$ un complesso CW finito connesso e sia $p \colon \tilde{X} \to X$ un rivestimento con $k$ fogli, $1 \le k < \infty$. Allora $\tilde{X}$ è un complesso CW finito con $k c_n$ celle di dimensione $n$, dove $c_n$ è il numero di $n$-celle di $X$. Quindi $\chi(\tilde{X}) = k \, \chi(X)$.
:::

::: proof
Sia $\Phi_\alpha \colon D^n \to X$ un'applicazione caratteristica. Il disco $D^n$ è semplicemente connesso e localmente connesso per archi. Quindi per ognuno dei $k$ punti $\tilde{x}$ sopra $\Phi_\alpha(0)$ esiste esattamente un sollevamento $\tilde{\Phi}$ di $\Phi_\alpha$ con $\tilde{\Phi}(0) = \tilde{x}$ (@cor:covr-simply-connected-lift). Due di questi sollevamenti che coincidono in un punto sono uguali, per l'unicità nel @thm:covr-lifting-criterion, quindi le loro immagini del disco aperto sono disgiunte. Ogni punto $\tilde{y}$ sopra la cella aperta $e_\alpha$ sta in una di queste immagini. Infatti se $p(\tilde{y}) = \Phi_\alpha(u)$, il sollevamento con $\tilde{\Phi}(u) = \tilde{y}$ è uno dei $k$ sollevamenti. Sul disco aperto ogni sollevamento è iniettivo, poiché lo è $\Phi_\alpha$.

Quindi $\tilde{X}$ è unione disgiunta delle $k c_n$ celle aperte $\tilde{\Phi}(\operatorname{int} D^n)$. Poni $\tilde{X}^n = p^{-1}(X^n)$. Ogni sollevamento manda $S^{n-1}$ in $\tilde{X}^{n-1}$, poiché $\Phi_\alpha$ lo manda in $X^{n-1}$. Lo spazio $X$ è compatto di Hausdorff (@prop:cw-finite-hausdorff). Un rivestimento di uno spazio di Hausdorff è di Hausdorff, e $\tilde{X}^n$ è un'unione finita delle immagini compatte $\tilde{\Phi}(D^m)$ con $m \le n$. Quindi il @lem:cw-recognize mostra che $\tilde{X}^n$ si ottiene da $\tilde{X}^{n-1}$ attaccando le celle sollevate lungo le loro restrizioni a $S^{n-1}$. Il complesso è finito, quindi la condizione 3 della @def:cw-complex è soddisfatta. Il conteggio delle celle dà $\chi(\tilde{X}) = \sum_n (-1)^n k c_n = k \, \chi(X)$.
:::

La @fig:cell-covering mostra un rivestimento doppio $M_3 \to M_2$. Poni $M_3$ nello spazio con una rotazione $\rho$ di $\pi$ attorno a un asse passante per il suo buco centrale, che non incontra la superficie. Lo spazio delle orbite è $M_2$. Il rivestimento moltiplica la caratteristica di Eulero $-2$ di $M_2$ per $2$, e ottieni $-4 = \chi(M_3)$. In generale $\chi(\tilde{X}) = k \chi(X)$ impone $2 - 2 \tilde{g} = k (2 - 2 g)$ per un rivestimento $M_{\tilde{g}} \to M_g$. Quindi $\tilde{g} = k (g - 1) + 1$, e una superficie $M_{\tilde{g}}$ riveste il toro solo quando $\tilde{g} = 1$. La sfera non riveste nessuna superficie $M_g$ o $N_h$ diversa da se stessa e da $N_1 = \mathbb{R}P^2$, poiché $2 = k \chi(X)$ impone $k \le 2$.

::: figure fig:cell-covering {fig=g5-cell-covering width=0.9}
Un rivestimento doppio della superficie $M_2$ di genere $2$ da parte della superficie $M_3$ di genere $3$. La rotazione di $\pi$ attorno all'asse verticale passante per il buco centrale di $M_3$ non ha punti fissi sulla superficie. Scambia i due manici esterni e manda in sé quello centrale. Ogni cella di $M_2$ ha due sollevamenti, e $\chi(M_3) = -4 = 2 \chi(M_2)$.
:::

La proposizione dà ancora una volta il rango di un sottogruppo di un gruppo libero. Sia $X$ il bouquet di $n$ circonferenze, con un vertice e $n$ lati, quindi $\chi(X) = 1 - n$ e $\pi_1(X) = F_n$. Un sottogruppo $H$ di indice $k$ corrisponde a un rivestimento connesso $\tilde{X} \to X$ con $k$ fogli (@thm:covr-classification, @prop:covr-sheets). Il rivestimento è un grafo connesso, il suo grafo di Schreier (@prop:covr-schreier). Per la @prop:cw-graph-bouquet ha il tipo omotopico di un bouquet di $1 - \chi(\tilde{X})$ circonferenze: sono i lati fuori da un albero massimale, che ha $c_0 - 1$ lati. Quindi $H \cong \pi_1(\tilde{X})$ è libero di rango
$$ 1 - \chi(\tilde{X}) = 1 - k (1 - n) = k (n - 1) + 1 , $$
la formula della @prop:pres-schreier-index. Per $n = 2$ e $k = 2$ il rango è $3$: un sottogruppo di indice $2$ in $F_2$ è libero su tre elementi.

::: check chk:cell-euler
1. Calcola $\chi$ di $S^1 \times S^1 \times S^2$ dalle celle e dai numeri di Betti.
2. Un pallone da calcio è cucito con pentagoni ed esagoni, con tre facce in ogni vertice. Usa $V - E + F = 2$ per dimostrare che ha $12$ pentagoni.
3. La bottiglia di Klein $N_2$ può rivestire $\mathbb{R}P^2$? $N_3$ può rivestire $N_2$?
:::
