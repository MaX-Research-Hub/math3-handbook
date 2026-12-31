---
title: Soluzioni
source: content/G5-algebraic-topology/08-cellular-homology/solutions.md
source_hash: "dcc8d625"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:cell-examples
1. Il cubo ha $8$ vertici, $12$ spigoli e $6$ facce, e $8 - 12 + 6 = 2$.
2. Ogni lettera $a_i$ compare due volte con esponente $+1$, quindi $d_2 = 2 a_1 + 2 a_2 + 2 a_3$. L'unico vertice dà $d_1 = 0$. Quindi $H_1(N_3) = \mathbb{Z}^3 / \langle 2 (a_1 + a_2 + a_3) \rangle$. Nella base $a_1 + a_2 + a_3$, $a_2$, $a_3$ questa è $\mathbb{Z}/2 \oplus \mathbb{Z}^2$.
3. Per il wedge, $d_1 = 0$ poiché tutte e due le $1$-celle sono lacci, e $d_2 = 0$ poiché la $2$-cella è attaccata con un'applicazione costante. Per il toro, $d_1 = 0$ e $d_2 = a + b - a - b = 0$. Tutti e due i complessi sono $\mathbb{Z} \xleftarrow{0} \mathbb{Z}^2 \xleftarrow{0} \mathbb{Z}$. Gli spazi non sono omotopicamente equivalenti: il wedge ha come gruppo fondamentale il gruppo libero $F_2$, che non è abeliano, mentre il toro ha $\mathbb{Z}^2$.
:::

::: answer chk:cell-degree
1. Per la @prop:cell-antipodal i gradi sono $(-1)^2 = 1$, $(-1)^3 = -1$ e $(-1)^4 = 1$. Le applicazioni antipodali di $S^1$ e $S^3$ sono omotope all'identità, con le rotazioni $x \mapsto e^{i \pi t} x$. Quella di $S^2$ non lo è, poiché il suo grado è $-1$.
2. Le controimmagini sono $(0, 0, 1)$ e $(0, 0, -1)$. Intorno alla prima, $f$ è l'identità, con grado locale $1$. Intorno alla seconda, $f$ è la riflessione $x_2 \mapsto -x_2$, con grado locale $-1$. La somma è $0$, che è $\deg f$, poiché $f$ evita l'emisfero inferiore aperto (parte 3 del @thm:cell-degree-properties).
3. Se $f$ non avesse punti fissi, allora $\deg f = (-1)^3 = -1$ per la @prop:cell-antipodal. Se $f(x) \neq -x$ per ogni $x$, allora $\deg f = 1$. Nessuno dei due è $0$.
:::

::: answer chk:cell-cellular
1. I gruppi $C^{\mathrm{CW}}_k$ sono $0$ per $k$ pari e $k \ge 2$, e per $k = 1$. Ogni $d_k$ con $k$ dispari arriva in uno di questi gruppi, oppure in $C_0$ solo per $k = 1$, dove $C_1 = 0$. Ogni $d_k$ con $k$ pari parte da un gruppo nullo. Quindi tutti i $d_k$ sono $0$.
2. Una $1$-cella da $v$ a $w$ ha $d_1 = w - v$ per la parte 2 del @thm:cell-boundary-formula. Il bordo simpliciale è $\partial [v, w] = w - v$. Quindi i due complessi coincidono.
3. Qui $d_1 = 0$, quindi $H_1 = \mathbb{Z}^3 / \operatorname{im} d_2$ e $H_2 = \ker d_2$. Tutti e due i ranghi sono al più $3$, e tutti e due valgono $3$ quando $d_2 = 0$, come nel wedge di tre circonferenze e tre sfere.
:::

::: answer chk:cell-computations
1. Il complesso è $\mathbb{Z} \xleftarrow{0} \mathbb{Z} \xleftarrow{2} \mathbb{Z} \xleftarrow{0} \mathbb{Z} \xleftarrow{2} \mathbb{Z} \xleftarrow{0} \mathbb{Z} \xleftarrow{2} \mathbb{Z}$, da $C_0$ a $C_6$. Quindi $H_*(\mathbb{R}P^6) = \mathbb{Z}, \mathbb{Z}/2, 0, \mathbb{Z}/2, 0, \mathbb{Z}/2, 0$.
2. Per $a a b b$, $d_2 = 2 a + 2 b$, e $H_1 = \mathbb{Z}^2 / \langle 2 (a + b) \rangle \cong \mathbb{Z} \oplus \mathbb{Z}/2$, con base $a + b$, $b$. Per $a b a b^{-1}$, $d_2 = 2 a$ e $H_1 = \mathbb{Z}/2 \oplus \mathbb{Z}$. I gruppi coincidono, come devono per la stessa superficie.
3. Il prodotto ha una cella di dimensione $0$, due di dimensione $1$, una di dimensione $2$, una di dimensione $3$, due di dimensione $4$ e una di dimensione $5$. Ogni bordo tra dimensioni consecutive elimina un fattore $e^1$, e la riflessione in quella coordinata annulla i due gradi locali. Gli altri bordi vengono da applicazioni costanti. Quindi $H_* = \mathbb{Z}, \mathbb{Z}^2, \mathbb{Z}, \mathbb{Z}, \mathbb{Z}^2, \mathbb{Z}$.
:::

::: answer chk:cell-euler
1. Il prodotto delle strutture $e^0 \cup e^1$, $e^0 \cup e^1$ e $e^0 \cup e^2$ ha i numeri $1, 2, 2, 2, 1$ nelle dimensioni da $0$ a $4$, quindi $\chi = 1 - 2 + 2 - 2 + 1 = 0$. Tutti i bordi sono $0$, quindi i numeri di Betti sono gli stessi numeri, con la stessa somma.
2. Siano $P$ e $H$ il numero di pentagoni ed esagoni. Allora $F = P + H$, $2 E = 5 P + 6 H$ e $3 V = 5 P + 6 H$. Quindi $V - E + F = (5 P + 6 H) (\frac{1}{3} - \frac{1}{2}) + P + H = \frac{P}{6}$. La formula di Eulero dà $P = 12$.
3. No in tutti e due i casi. Un rivestimento a $k$ fogli darebbe $\chi(N_2) = 0 = k \cdot 1$ nel primo caso e $\chi(N_3) = -1 = k \cdot 0$ nel secondo.
:::

::: answer chk:cell-approximation
1. La rotazione di $\theta$ è cellulare esattamente quando fissa il vertice $1$, cioè quando $\theta$ è un multiplo di $2 \pi$. Ogni applicazione $z \mapsto z^k$ fissa $1$, e lo $1$-scheletro è tutto $S^1$, quindi tutte queste applicazioni sono cellulari.
2. L'applicazione di catene $f_1$ è moltiplicazione per un intero $m$ su $C^{\mathrm{CW}}_1 = \mathbb{Z}$. Poiché $H_1 = \mathbb{Z} / 2 \mathbb{Z}$ è un quoziente di $C_1$, $f_*$ su $H_1$ è moltiplicazione per $m$ modulo $2$.
3. Dai a $S^1$ e $S^2$ le strutture con un vertice. Un'applicazione cellulare $S^1 \to S^2$ manda $S^1$ nello $1$-scheletro di $S^2$, che è il vertice. Per il @thm:cell-approximation ogni applicazione è omotopa a questa applicazione costante.
:::

## Esercizi

::: solution exr:cell-power-map
1. Il punto $1$ ha le $k$ controimmagini $e^{2 \pi i j / k}$. Vicino a ognuna, $f_k$ è un omeomorfismo su un intorno di $1$ che conserva il verso, quindi ogni grado locale è $1$ e $\deg f_k = k$.
2. Sulla circonferenza unitaria vale $z^{-1} = \bar{z}$, quindi $z^k = \bar{z}^{-k} = f_{-k}(r(z))$. Così $\deg f_k = \deg f_{-k} \cdot \deg r = (-k)(-1) = k$, per le parti 1 e 6 del @thm:cell-degree-properties.
3. L'applicazione $f_0$ è costante, quindi non è suriettiva e ha grado $0$. Per la parte 5 del @thm:cell-degree-properties, $\deg S f_k = k$ per ogni $k$.
:::

::: solution exr:cell-platonic
1. Ogni spigolo sta su due facce e unisce due vertici. Ogni faccia ha $p$ spigoli e in ogni vertice arrivano $q$ spigoli. Contando le coppie (spigolo, faccia) e (spigolo, vertice) ottieni $2 E = p F$ e $2 E = q V$.
2. Sostituisci $V = 2 E / q$ e $F = 2 E / p$ in $V - E + F = 2$ e dividi per $2 E$.
3. Poiché $\frac{1}{E} > 0$, deve valere $\frac{1}{p} + \frac{1}{q} > \frac{1}{2}$, cioè $(p - 2)(q - 2) < 4$. Con $p, q \ge 3$ le soluzioni sono $(3, 3)$, $(3, 4)$, $(4, 3)$, $(3, 5)$ e $(5, 3)$. Danno $E = 6, 12, 12, 30, 30$ e quindi $(V, F) = (4, 4)$, $(6, 8)$, $(8, 6)$, $(12, 20)$ e $(20, 12)$. Sono il tetraedro, l'ottaedro, il cubo, l'icosaedro e il dodecaedro della @fig:cell-polyhedra.
:::

::: solution exr:cell-s2-s1
1. La $1$-cella $e^0 \times e^1$ è un laccio nell'unico vertice, quindi $d_1 = 0$. La $2$-cella $e^2 \times e^0$ è attaccata con un'applicazione costante, quindi $d_2 = 0$.
2. La $3$-cella $e^2 \times e^1$ può incontrare solo $e^2 \times e^0$. Un punto di questa cella aperta ha due controimmagini $(x, \pm 1)$ in $\partial (D^2 \times D^1)$. La riflessione $t \mapsto -t$ le scambia, ha grado $-1$ e non modifica l'applicazione di attaccamento. Per l'@eq:cell-symmetric i gradi locali si cancellano e $d_3 = 0$.
3. Tutti i bordi sono $0$, quindi $H_k(S^2 \times S^1) \cong \mathbb{Z}$ per $k = 0, 1, 2, 3$, e $\chi = 1 - 1 + 1 - 1 = 0$.
:::

::: solution exr:cell-moore
1. Il complesso è $\mathbb{Z} \xleftarrow{0} \mathbb{Z} \xleftarrow{k} \mathbb{Z}$, poiché l'applicazione di attaccamento ha grado $k$ sulla circonferenza. Quindi $H_0 = \mathbb{Z}$, $H_1 = \mathbb{Z}/k$ e $H_2 = 0$.
2. Per $k = 1$ l'applicazione di attaccamento è un omeomorfismo e $X_1 \cong D^2$ è contraibile. Per $k = 2$ è l'applicazione $z \mapsto z^2$ della @prop:cw-projective, e $X_2 \cong \mathbb{R}P^2$. Per $k \ge 2$, $H_1 \ne 0$, quindi $X_k$ non è contraibile. Per $k \ne 2$, $H_1 \not\cong \mathbb{Z}/2$, quindi $X_k \not\cong \mathbb{R}P^2$.
3. $\chi(X_k) = 1 - 1 + 1 = 1$ per ogni $k$. Il gruppo $H_1 = \mathbb{Z}/k$ ha $k$ elementi, quindi determina $k$.
:::

::: solution exr:cell-rp3
1. Per la @prop:cell-rpn il complesso è $\mathbb{Z} \xleftarrow{0} \mathbb{Z} \xleftarrow{2} \mathbb{Z} \xleftarrow{0} \mathbb{Z}$, e $H_* = \mathbb{Z}, \mathbb{Z}/2, 0, \mathbb{Z}$. Lo spazio lenticolare con $m = 2$ e $n = 2$ è $\mathbb{R}P^3$, e la @sec:cell-computations dà lo stesso elenco.
2. Sia $q \colon \mathbb{R}P^3 \to \mathbb{R}P^3 / \mathbb{R}P^2$. Poiché $d_3 = 0$ e $H_3(\mathbb{R}P^2) = 0$, l'applicazione $j_3$ è un isomorfismo e $q_*$ manda $H_3(\mathbb{R}P^3)$ isomorficamente su $H_3$ della sfera quoziente. Quindi $\deg p = \pm \deg (q \circ p)$. L'applicazione $q \circ p$ soddisfa $q \circ p \circ a = q \circ p$. Un punto della $3$-cella aperta ha le due controimmagini $\pm x$, e il grado locale in $x$ è un certo $\varepsilon = \pm 1$. Su $S^3$ l'applicazione antipodale ha grado $1$, quindi per l'@eq:cell-symmetric tutti e due i gradi locali sono $\varepsilon$, e $\deg (q \circ p) = 2 \varepsilon$.
3. Su $S^2$ l'applicazione antipodale ha grado $-1$, quindi i due gradi locali sono $\varepsilon$ e $-\varepsilon$, e la loro somma è $0$. Questo è il bordo $d_3 = 0$ della @fig:cell-rpn-boundary.
:::

::: solution exr:cell-cpn-euler
1. C'è una cella in ogni dimensione $0, 2, \ldots, 2n$, quindi $\chi = n + 1$. Per la @prop:cell-cpn i numeri di Betti sono $1$ in queste dimensioni e $0$ altrimenti, con la stessa somma.
2. $H_k$ è un quoziente di $\ker d_k$, che è un sottogruppo di $\mathbb{Z}^{c_k}$. Quindi $b_k \le \operatorname{rank} \ker d_k \le c_k$. Per $\mathbb{C}P^n$ il numero totale di celle è almeno $\sum_k b_k = n + 1$.
3. Per $n \ge 1$, $H_0 \ne 0$ e $H_1 \ne 0$, quindi $c_0 \ge 1$ e $c_1 \ge 1$. Per $\mathbb{R}P^2$, $H_1 = \mathbb{Z}/2$ è un quoziente di un sottogruppo di $\mathbb{Z}^{c_1}$ per un'immagine non nulla di $d_2$, quindi anche $c_2 \ge 1$. Una struttura su $\mathbb{R}P^2$ richiede almeno tre celle, e quella standard ne ha tre.
:::

::: solution exr:cell-even-sphere-fields
1. Se $f$ non ha punti fissi, allora $\deg f = (-1)^{n+1} = -1$, per la parte 2 della @prop:cell-antipodal. Se $f(x) \ne -x$ per ogni $x$, allora $\deg f = 1$, per la parte 3. Le due condizioni non possono valere tutte e due, quindi $f$ ha un punto tale che $f(x) = x$ oppure $f(x) = -x$.
2. Se $v$ fosse un campo tangente senza zeri, allora $f(x) = v(x) / |v(x)|$ sarebbe ortogonale a $x$, quindi $f(x) \ne \pm x$ per ogni $x$. Questo contraddice la parte 1.
3. L'applicazione antipodale non ha punti fissi, e l'identità non ha punti tali che $f(x) = -x$.
:::

::: solution exr:cell-covering-euler
1. $\chi(\mathbb{R}P^{2n}) = 1$, poiché c'è una cella in ogni dimensione da $0$ a $2 n$, e $\chi(S^{2n}) = 2 = 2 \cdot 1$, come prevede la @prop:cell-covering-euler per il rivestimento a due fogli. Se $\mathbb{R}P^{2n}$ riveste un complesso finito $Y$ con $k$ fogli, allora $1 = k \chi(Y)$, quindi $k = 1$.
2. La @prop:cell-covering-euler dà $\chi(M_g) = k \chi(N_h)$, cioè $2 - 2 g = k (2 - h)$. Per $k = 2$ ottieni $2 - 2 g = 4 - 2 h$, quindi $g = h - 1$. Per $h = 2$ diventa $2 - 2 g = 0$, quindi $g = 1$, e non c'è nessuna condizione su $k$.
3. Per la @prop:pres-schreier-index il rango è $3 (2 - 1) + 1 = 4$. Un grafo di Schreier ha vertici $0, 1, 2$, i lati $a$ da $i$ a $i + 1$ modulo $3$, e un cappio $b$ in ogni vertice. Ha $3$ vertici e $6$ lati, e $1 - \chi = 1 - (3 - 6) = 4$.
:::

::: solution exr:cell-surface-degree
1. Il vertice $(1, 1)$ è fisso e lo $1$-scheletro $S^1 \times \{ 1 \} \cup \{ 1 \} \times S^1$ va in se stesso.
2. Sia $\Phi(s, t) = (e^{2 \pi i s}, e^{2 \pi i t})$ sul quadrato $[0, 1]^2$ e sia $q$ la contrazione dello $1$-scheletro in un punto. Per $k, l \ne 0$, un punto $\Phi(s_0, t_0)$ della cella aperta ha $|k l|$ controimmagini $(s, t)$ nel quadrato aperto con $k s \equiv s_0$ e $l t \equiv t_0$ modulo $1$. Vicino a ognuna, $q \circ f$ è l'applicazione lineare $(s, t) \mapsto (k s, l t)$ in queste coordinate. Il suo grado locale è il segno di $k l$, poiché una dilatazione positiva è omotopa all'identità e una riflessione ha grado $-1$. Quindi $f_2(e) = |k l| \operatorname{sign}(k l) \, e = k l \, e$. Se $k$ o $l$ è $0$, allora $f$ manda $T^2$ nello $1$-scheletro e $f_2 = 0$. Poiché $j_2 [T^2] = e$ da tutte e due le parti e $j_2$ commuta con $f$, ottieni $f_* [T^2] = k l [T^2]$.
3. L'applicazione $(z, w) \mapsto (z^d, w)$ ha grado $d$. Un'applicazione $S^2 \to T^2$ ha grado $0$ per il sollevamento a $\mathbb{R}^2$ nella @sec:cell-degree.
:::

::: solution exr:cell-lean-rank-nullity
La prima affermazione è `LinearMap.finrank_range_add_finrank_ker` in Mathlib. Per la seconda, `Submodule.finrank_quotient_add_finrank` dà $\dim (W / \operatorname{im} f) + \dim \operatorname{im} f = \dim W$. Le due equazioni di numeri naturali diventano un'unica equazione di interi, e `omega` la risolve.

```lean
import Mathlib.LinearAlgebra.FiniteDimensional.Lemmas

open Module

example {V W : Type*} [AddCommGroup V] [Module ℚ V] [AddCommGroup W] [Module ℚ W]
    [FiniteDimensional ℚ V] (f : V →ₗ[ℚ] W) :
    finrank ℚ (LinearMap.range f) + finrank ℚ (LinearMap.ker f) = finrank ℚ V := by
  exact LinearMap.finrank_range_add_finrank_ker f

example {V W : Type*} [AddCommGroup V] [Module ℚ V] [AddCommGroup W] [Module ℚ W]
    [FiniteDimensional ℚ V] [FiniteDimensional ℚ W] (f : V →ₗ[ℚ] W) :
    (finrank ℚ W : ℤ) - finrank ℚ V =
      (finrank ℚ (W ⧸ LinearMap.range f) : ℤ) - finrank ℚ (LinearMap.ker f) := by
  have h1 := LinearMap.finrank_range_add_finrank_ker f
  have h2 := Submodule.finrank_quotient_add_finrank (LinearMap.range f)
  omega
```

La seconda forma è il conucleo meno il nucleo. Sommando sui gradi con segni alterni, si passa dalle celle ai numeri di Betti. Mathlib definisce `HomologicalComplex.eulerChar`, la somma alternata delle dimensioni delle catene, e `HomologicalComplex.homologyEulerChar`, la somma alternata delle dimensioni dell'omologia. La loro uguaglianza è il nuovo passo.
:::

::: solution exr:cell-compute-projective
1. Il test `Example` in `cellular_test.go` stampa l'omologia da $\mathbb{R}P^1$ a $\mathbb{R}P^{10}$ e da $\mathbb{C}P^1$ a $\mathbb{C}P^3$. Per esempio $\mathbb{R}P^{10}$ dà $\mathbb{Z}$, cinque volte $\mathbb{Z}/2$ nei gradi dispari, e $0$ nei gradi pari da $2$ a $10$. Le matrici di bordo sono a turno $(0)$ e $(2)$ per $\mathbb{R}P^n$, e vuote per $\mathbb{C}P^n$.
2. Le celle danno $\sum_{k=0}^{n} (-1)^k$, che è $1$ per $n$ pari e $0$ per $n$ dispari. I numeri di Betti sono $b_0 = 1$, e $b_n = 1$ per $n$ dispari, con le stesse somme.
3. Il programma dà $\mathbb{Z}$, $\mathbb{Z}/2 \oplus \mathbb{Z}/2$, $\mathbb{Z}/2$, $\mathbb{Z}/2$, $0$. Tutti i gruppi di grado superiore a $0$ sono finiti, quindi $b_0 = 1$ e gli altri numeri di Betti sono $0$, come per un punto. Le celle di un prodotto si moltiplicano, quindi $\chi(X \times Y) = \chi(X) \chi(Y)$, che qui è $1 \cdot 1$.
:::

::: solution exr:cell-compute-polytopes
1. Un breve calcolo con i numeri di facce dà $2$ per i solidi platonici, e $1 + (-1)^{d-1}$ per il $d$-simplesso, il $d$-cubo e l'ortoplesso, con $f_k = 2^{k+1} \binom{d}{k+1}$ per l'ortoplesso. Il test `TestPolyhedra` verifica i solidi e il $4$-cubo.
2. $24 - 96 + 96 - 24 = 0$, $120 - 720 + 1200 - 600 = 0$ e $600 - 1200 + 720 - 120 = 0$, poiché $\chi(S^3) = 0$.
3. Per il cubo, $\sum_{k=0}^{d} (-1)^k 2^{d-k} \binom{d}{k} = (2 - 1)^d = 1$, e il termine $k = d$ è $(-1)^d$. Quindi la somma fino a $d - 1$ è $1 - (-1)^d = 1 + (-1)^{d-1}$. Per il simplesso, poni $j = k + 1$. Allora $\sum_{j=1}^{d} (-1)^{j-1} \binom{d+1}{j} = 1 + (-1)^{d+1}$, poiché la somma alternata completa su $0 \le j \le d + 1$ è $(1 - 1)^{d+1} = 0$.
:::

::: solution exr:cell-cellular-proof
1. La dimostrazione usa $H_n(X^{n-1}) = 0$, $H_{n-1}(X^{n-2}) = 0$ e $H_n(X^{n+1}) \cong H_n(X)$. Le prime due sono la parte 2 del @lem:cell-skeleta, che usa solo scheletri finiti. La terza è la parte 3, la cui dimostrazione copre il caso infinito per compattezza: ogni catena sta in uno scheletro finito. Un'applicazione cellulare $f$ manda ogni coppia $(X^k, X^{k-1})$ in $(Y^k, Y^{k-1})$ e ogni $X^k$ in $Y^k$. Le applicazioni $j_n$ e $\partial_{n+1}$ e le inclusioni $X^{n+1} \to X$ sono naturali rispetto a queste applicazioni, per il @thm:exc-long-exact. Quindi $f_*$ commuta con ognuno dei quattro isomorfismi della dimostrazione, e l'isomorfismo composto $H^{\mathrm{CW}}_n(X) \cong H_n(X)$ commuta con $f$.
2. Sia $e_\alpha$ la cella di un $n$-simplesso $\sigma \colon \Delta^n \to X$, e scegli $\iota_n$ come la classe del simplesso identità di $\Delta^n$ in $H_n(\Delta^n, \partial \Delta^n)$. Allora $\partial \iota_n = \sum_i (-1)^i \delta_i$, e per la dimostrazione del @thm:cell-boundary-formula, $d_n(e_\alpha)$ corrisponde alla classe di $\sum_i (-1)^i \sigma \circ \delta_i$. Ogni $\sigma \circ \delta_i$ è l'applicazione caratteristica di una faccia. Quindi $d_n(e_\alpha) = \sum_i (-1)^i e_{\sigma \delta_i}$, che è il bordo simpliciale.
:::

::: solution exr:cell-antipodal-proof
1. $\Phi_\pm$ ristretto a $S^{k-1} = \partial D^k$ è $y \mapsto (y, 0)$, l'identità di $S^{k-1}$. Quindi $d(e^k_+) = d(e^k_-)$ e $z_k$ è un ciclo. Per $k \ge 2$ il ciclo $z_{k-1} = d(e^k_+)$ non è $0$. Per $k = 1$, $d(e^1_\pm) = (1, 0) - (-1, 0) \ne 0$. Quindi $\ker d_k = \mathbb{Z} z_k$.
2. $a$ manda $S^k$ in sé per ogni $k$, quindi è cellulare. Inoltre $a(\Phi_+(y)) = (-y, -\sqrt{1 - |y|^2}) = \Phi_-(-y)$.
3. L'applicazione $-\mathrm{id}$ di $(D^k, S^{k-1})$ agisce su $H_k(D^k, S^{k-1}) \cong \tilde{H}_{k-1}(S^{k-1})$ come l'applicazione antipodale di $S^{k-1}$. Per ipotesi induttiva è la moltiplicazione per $(-1)^k$. Per $k = 1$ scambia i due punti di $S^0$ e agisce per $-1$ su $\tilde{H}_0(S^0)$. Quindi $a_k(e^k_+) = (-1)^k e^k_-$ e nello stesso modo $a_k(e^k_-) = (-1)^k e^k_+$.
4. $a_n(z_n) = (-1)^n (e^n_- - e^n_+) = (-1)^{n+1} z_n$. Poiché $H_n(S^n) \cong \ker d_n = \mathbb{Z} z_n$ e l'isomorfismo commuta con l'applicazione cellulare $a$, $\deg a = (-1)^{n+1}$.
:::

::: solution exr:cell-lens
1. Sia $f$ l'applicazione di attaccamento della $(2k - 1)$-cella, seguita dalla contrazione sulla $(2k - 2)$-cella. Per la parte 3 della @prop:cw-lens, $f(x, u) = q \Phi_k(x)$ per $u \le 0$ e $f(x, u) = q \Phi_k(\rho(x))$ per $u \ge 0$. Sia $g(x, u) = (\rho(x), -u)$. Allora $f = f \circ g$ vicino a ogni punto dell'emisfero superiore. Un punto della cella aperta ha una controimmagine $p$ con $u < 0$ e una controimmagine $g^{-1}(p)$ con $u > 0$. Il ragionamento dell'@eq:cell-symmetric usa solo $f = f \circ g$ vicino al punto, quindi i due gradi locali differiscono per il fattore $\deg g$. Qui $\rho$ è lineare complessa e quindi omotopa all'identità, e $u \mapsto -u$ è una riflessione. Quindi $\deg g = -1$ e $d_{2k-1} = 0$.
2. $H_*(L(m, r)) = \mathbb{Z}, \mathbb{Z}/m, 0, \mathbb{Z}$. Per la dimensione $5$ e $m = 3$, $H_* = \mathbb{Z}, \mathbb{Z}/3, 0, \mathbb{Z}/3, 0, \mathbb{Z}$.
3. $H_1(L(m, r)) = \mathbb{Z}/m$ e $H_1(\mathbb{R}P^3) = \mathbb{Z}/2$, quindi coincidono solo per $m = 2$. Poiché $m \ge 2$, $H_1 \neq 0 = H_1(S^3)$.
:::

::: solution exr:cell-free-action
1. Ogni $g$ è un omeomorfismo, quindi $\deg g = \pm 1$, e $\deg (g h) = \deg g \deg h$ per la parte 1 del @thm:cell-degree-properties.
2. Per $g \ne 1$ l'applicazione $g$ non ha punti fissi, quindi $\deg g = (-1)^{2n+1} = -1$. Quindi il nucleo è banale e $G$ si immerge in $\{ \pm 1 \}$.
3. L'applicazione quoziente è un rivestimento con $|G|$ fogli. Quindi $2 = \chi(S^{2n}) = |G| \, \chi(S^{2n}/G)$ e $|G|$ divide $2$.
4. $\mathbb{Z}/m$ agisce su $S^{2n-1} \subseteq \mathbb{C}^n$ con $z \mapsto e^{2 \pi i j / m} z$. Per $j \not\equiv 0$ non ci sono punti fissi, poiché $e^{2 \pi i j / m} z = z$ impone $z = 0$.
:::

::: solution exr:cell-hopf1927
1. La proiezione inversa $\sigma^{-1}$ è conforme con fattore $2 / (1 + |x|^2)$. Quindi $|v| = 2 / (1 + |x|^2)$, che tende a $0$ quando il punto tende a $N$, cioè per $|x| \to \infty$. Lontano da $N$, $d \sigma^{-1}$ è iniettiva, quindi $v \ne 0$.
2. La carta $w = x / |x|^2$ è la proiezione stereografica dal polo sud, e manda $N$ in $w = 0$. La sua derivata in $x$ manda $e$ in $(|x|^2 e - 2 (x \cdot e) x) / |x|^4 = |x|^{-2} (e - 2 (u \cdot e) u)$, con $u = x / |x| = w / |w|$.
3. $g(-u) = g(u)$ è evidente. Se $g(u) = -e$, allora $(u \cdot e) u = e$, quindi $u = \pm e$, e $g(\pm e) = -e$. Vicino a $e$, scrivi $u = e + h$ con $h \perp e$. Allora $g(u) = -e - 2 h + O(|h|^2)$, quindi $g$ è un omeomorfismo locale lì, con grado locale $\varepsilon = \pm 1$. L'applicazione antipodale di $S^{n-1}$ ha grado $(-1)^n$, quindi l'@eq:cell-symmetric dà $\deg g = \varepsilon (1 + (-1)^n)$.
4. L'indice è il grado della direzione di $v$ su una piccola sfera attorno allo zero, che è $\pm \deg g = \pm (1 + (-1)^n) = \pm \chi(S^n)$. Per $n = 2$, in notazione complessa, $e - 2 (u \cdot e) u = 1 - (u + \bar{u}) u = -u^2$, il campo $-w^2$ della @fig:cell-hairy-ball, e l'indice è $2$.
:::

::: solution exr:cell-whitehead1949
1. La chiusura di una cella è l'insieme compatto $\Phi_\alpha(D^n)$, che incontra un numero finito di celle per il @thm:cw-compact-finite. Se $F$ incontra ogni cella chiusa in un insieme chiuso, allora ogni $\Phi_\alpha^{-1}(F)$ è chiuso, quindi $F$ è chiuso per la parte 3 del @lem:cw-topology.
2. Ogni segmento chiuso incontra tre celle: se stesso, il suo estremo e $0$. L'insieme $B$ incontra ogni segmento chiuso in un punto e ogni vertice in al più un punto, quindi queste intersezioni sono chiuse. Ma i punti di $B$ tendono a $0 \notin B$, quindi $B$ non è chiuso in $Y$.
3. Le celle chiuse sono i punti di $S^1$ e tutto il disco $D^2$. Un insieme che incontra $D^2$ in un insieme chiuso è chiuso, quindi la topologia debole vale. La chiusura del disco aperto incontra tutte le $0$-celle, che sono in numero non numerabile, quindi la finitezza della chiusura non vale. L'unione delle $0$-celle è la circonferenza, che è connessa per archi, quindi il suo $H_0$ è $\mathbb{Z}$ e non libero sulle $0$-celle. La parte 1 del @lem:cell-skeleta non vale per $k = 0$.
:::
