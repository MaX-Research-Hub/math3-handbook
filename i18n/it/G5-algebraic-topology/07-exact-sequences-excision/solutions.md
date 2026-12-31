---
title: Soluzioni
source: content/G5-algebraic-topology/07-exact-sequences-excision/solutions.md
source_hash: "59e5b0ef"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:exc-examples
1. L'esattezza in $B$ dice che $B$ è il conucleo di $f$, quindi $B \cong \mathbb{Z} / m \mathbb{Z}$.
2. Il gruppo $\mathbb{Z}$ è libero, quindi la successione si spezza e $\mathbb{Z}^3 \cong A \oplus \mathbb{Z}$. Quindi $A$ è un sottogruppo di $\mathbb{Z}^3$, finitamente generato e privo di torsione, ed è libero per il teorema di struttura dei gruppi abeliani finitamente generati. I ranghi si sommano in una somma diretta, quindi $A$ ha rango $3 - 1 = 2$.
3. Ogni bordo è un ciclo, poiché $\partial \partial = 0$. La catena $\partial u$ sta in $U$ ed è uguale a $-\partial v$, che sta in $V$. Quindi è un ciclo della striscia $U \cap V$.
:::

::: answer chk:exc-long-exact
1. La successione $H_n(A_\bullet) \to H_n(B_\bullet) \to H_n(C_\bullet) \to H_{n-1}(A_\bullet)$ è esatta per il @thm:exc-long-exact, e i suoi gruppi esterni sono $0$. Quindi $j_*$ è iniettiva e suriettiva.
2. L'insieme vuoto non ha simplessi singolari, quindi $C_\bullet(\varnothing) = 0$ e $C_\bullet(X, \varnothing) = C_\bullet(X)$. Quindi $H_n(X, \varnothing) = H_n(X)$.
3. La fine della successione della coppia è $H_0(A) \to H_0(X) \to H_0(X, A) \to 0$. Il gruppo $H_0(X)$ è $\mathbb{Z}$, generato dalla classe di un punto qualsiasi (@thm:shom-h0). Un punto di $A$ dà una classe di $H_0(A)$ che va in questo generatore. Quindi $i_*$ è suriettiva, e $H_0(X, A) = 0$ per esattezza.
:::

::: answer chk:exc-excision
1. Sì. L'interno di $A$ in $S^1$ è la semicirconferenza superiore aperta, e contiene l'insieme chiuso $Z$. La coppia che resta è $S^1$ privata del polo nord, un arco aperto, con il sottospazio $A \setminus Z$, che è formato da due archi disgiunti ai suoi estremi. Tutti e due sono pezzi di una retta, e la successione della coppia dà $H_1(S^1, A) \cong \tilde{H}_0(A \setminus Z) \cong \mathbb{Z}$ e $H_n(S^1, A) = 0$ per $n \ne 1$.
2. Una catena di facce $\sigma_0 \subset \sigma_1 \subset \sigma_2 \subset \sigma_3$ è un ordine dei $4$ vertici, quindi ci sono $4! = 24$ simplessi di dimensione $3$.
3. No. Una coppia buona $(X, A)$ richiede che $A$ sia chiuso in $X$, e $\mathbb{Q}$ non è chiuso in $\mathbb{R}$.
:::

::: answer chk:exc-spheres
1. Lo spazio $S^1 \times \mathbb{R}^5$ si retrae per deformazione su $S^1 \times \{ 0 \}$, quindi ha l'omologia di $S^1$ (per il @thm:shom-homotopy-invariance). Quindi $H_0 \cong H_1 \cong \mathbb{Z}$ e $H_k = 0$ per $k \ge 2$.
2. Per la @prop:exc-suspension, $\tilde{H}_{k+1}(S X) \cong \tilde{H}_k(X) = 0$ per ogni $k \ge 0$. La sospensione è connessa per archi, quindi anche $\tilde{H}_0(S X) = 0$. Tutti i gruppi ridotti di $S X$ sono $0$.
3. No. L'applicazione $f(x) = \frac{1}{2} (x + e_1)$ manda il disco aperto in se stesso, poiché $|f(x)| < \frac{1}{2} (1 + 1) = 1$. Un punto fisso soddisferebbe $x = e_1$, che non sta nel disco aperto. Il teorema di Brouwer richiede il disco chiuso.
:::

::: answer chk:exc-mayer-vietoris
1. Gli archi $U$ e $V$ sono contraibili, e $U \cap V$ è dato da due archi disgiunti, quindi $\tilde{H}_0(U \cap V) \cong \mathbb{Z}$. La successione ridotta contiene $0 \to \tilde{H}_1(S^1) \xrightarrow{\partial} \tilde{H}_0(U \cap V) \to 0$, poiché i gruppi di $U$ e $V$ sono $0$. Quindi $H_1(S^1) \cong \mathbb{Z}$ e gli altri gruppi ridotti sono $0$.
2. Qui $X$ è una circonferenza, con $H_1(X) \cong \mathbb{Z}$ e $H_2(X) = 0$, e $[\varphi] = 2$. Quindi l'@eq:exc-two-cell è $0 \to H_2(\mathbb{R}P^2) \to \mathbb{Z} \xrightarrow{2} \mathbb{Z} \to H_1(\mathbb{R}P^2) \to 0$. La moltiplicazione per $2$ è iniettiva con conucleo $\mathbb{Z}/2$. Quindi $H_2(\mathbb{R}P^2) = 0$ e $H_1(\mathbb{R}P^2) \cong \mathbb{Z}/2$.
3. Un punto di una sfera ha come intorno un disco chiuso, quindi si applica l'@eq:exc-wedge. Dà $\tilde{H}_n(S^1 \vee S^2) \cong \tilde{H}_n(S^1) \oplus \tilde{H}_n(S^2)$. Quindi $H_0 \cong H_1 \cong H_2 \cong \mathbb{Z}$ e $H_n = 0$ per $n \ge 3$.
:::

::: answer chk:exc-invariance
1. Ogni punto di $\mathbb{R}$ ha come intorno $\mathbb{R}$, quindi per la parte 1 della @prop:exc-manifold-local il gruppo è $\mathbb{Z}$ in grado $1$ e $0$ negli altri gradi. La semiretta è $\mathbb{H}^1$, e $0$ sta sul suo bordo, quindi tutti i suoi gruppi locali in $0$ sono $0$ per la parte 2. Direttamente: $[0, \infty)$ e $(0, \infty)$ sono contraibili.
2. Per la parte 2 della @prop:exc-complements con $n = 4$ e $k = 1$, l'unico gruppo ridotto non nullo è $\tilde{H}_2 \cong \mathbb{Z}$. Quindi $H_0 \cong H_2 \cong \mathbb{Z}$ e gli altri gruppi sono $0$.
3. No. Per il @thm:exc-invariance-domain l'immagine sarebbe aperta in $\mathbb{R}^2$. Il punto $0$ di $\mathbb{H}^2$ ha punti $(0, -t)$ con $t > 0$ vicini, fuori da $\mathbb{H}^2$, quindi $\mathbb{H}^2$ non è aperto.
:::

## Esercizi

::: solution exr:exc-disc-pair
Lo spazio $S^{n-1}$ non è vuoto per $n \ge 1$, quindi si applica la successione ridotta della coppia:
$$ \tilde{H}_k(D^n) \to H_k(D^n, S^{n-1}) \xrightarrow{\partial} \tilde{H}_{k-1}(S^{n-1}) \to \tilde{H}_{k-1}(D^n) . $$
Il disco è contraibile, quindi i gruppi esterni sono $0$ e $\partial$ è un isomorfismo. Per il @thm:exc-spheres, $H_k(D^n, S^{n-1})$ è $\mathbb{Z}$ per $k = n$ e $0$ per $k \ne n$.

La coppia $(D^n, S^{n-1})$ è una coppia buona e $D^n / S^{n-1} \cong S^n$. Quindi la @prop:exc-good-pair-quotient dà $H_k(D^n, S^{n-1}) \cong \tilde{H}_k(S^n)$, che è la stessa risposta.
:::

::: solution exr:exc-wedge-mv
Contrai l'arco aperto della seconda circonferenza su $x_0$. Questa deformazione retrae $U$ sulla prima circonferenza, quindi $U$ ha il tipo omotopico di $S^1$, e lo stesso vale per $V$. L'intersezione $U \cap V$ è l'unione dei due archi aperti, una croce con centro $x_0$. Si retrae per deformazione su $x_0$, quindi è contraibile.

Gli interni di $U$ e $V$ ricoprono $X$ e $U \cap V$ non è vuoto. Nella successione ridotta i gruppi di $U \cap V$ sono $0$, quindi
$$ \Psi \colon \tilde{H}_n(U) \oplus \tilde{H}_n(V) \to \tilde{H}_n(X) $$
è un isomorfismo. Quindi $H_1(X) \cong \mathbb{Z}^2$, $H_0(X) \cong \mathbb{Z}$ e $H_n(X) = 0$ per $n \ge 2$. Questo è coerente con l'@eq:exc-wedge e $\Psi$ è l'applicazione indotta dalle due inclusioni, come lì.
:::

::: solution exr:exc-euler-sphere
Per $n \ge 1$, $b_0(S^n) = b_n(S^n) = 1$, e gli altri numeri di Betti sono $0$. Quindi $\chi(S^n) = 1 + (-1)^n$. Per $n = 0$ la somma è $b_0 = 2$, che coincide con la stessa formula.

Il bordo dell'$(n + 1)$-simplesso ha $n + 2$ vertici, e ogni insieme di $k + 1$ vertici genera un $k$-simplesso, per $0 \le k \le n$. Quindi la somma alternata dei conteggi è
$$ \sum_{k=0}^{n} (-1)^k \binom{n + 2}{k + 1} = - \sum_{j=1}^{n+1} (-1)^j \binom{n + 2}{j} = 1 + (-1)^{n+2} = 1 + (-1)^n , $$
poiché la somma su tutti i valori di $j$ da $0$ a $n + 2$ è $(1 - 1)^{n+2} = 0$.
:::

::: solution exr:exc-pair-point
La successione della coppia è
$$ 0 \to H_1(S^1) \to H_1(S^1, A) \xrightarrow{\partial} H_0(A) \xrightarrow{i_*} H_0(S^1) \to H_0(S^1, A) \to 0 , $$
poiché $H_1(A) = 0$. Qui $H_0(A) \cong \mathbb{Z}^2$, un generatore per ogni punto, e $i_*(a, b) = a + b$. Questa applicazione è suriettiva, quindi $H_0(S^1, A) = 0$. Il suo nucleo è generato da $(1, -1)$. Quindi $0 \to \mathbb{Z} \to H_1(S^1, A) \to \mathbb{Z} \to 0$ è esatta. Si scinde poiché $\mathbb{Z}$ è libero, e $H_1(S^1, A) \cong \mathbb{Z}^2$. Per $n \ge 2$ i gruppi $H_n(S^1)$ e $H_{n-1}(A)$ sono $0$, quindi $H_n(S^1, A) = 0$.

La coppia è buona: $A$ è un retratto per deformazione di due archi chiusi piccoli attorno ai suoi punti. Il quoziente $S^1 / A$ è una circonferenza con due punti incollati in uno, cioè il wedge $S^1 \vee S^1$. Per la @prop:exc-good-pair-quotient e l'@eq:exc-wedge, $H_1(S^1, A) \cong \tilde{H}_1(S^1 \vee S^1) \cong \mathbb{Z}^2$, come prima.
:::

::: solution exr:exc-lean-exact
Svolgi la definizione. Per ogni `y` dimostriamo tutte e due le implicazioni. La riduzione di `y` è `0` esattamente quando `2` divide `y`, e allora `y = 2 * k`.

```lean
import Mathlib.Algebra.Exact.Basic
import Mathlib.Data.ZMod.Basic

example : Function.Exact (fun n : ℤ => 2 * n) (fun n : ℤ => (n : ZMod 2)) := by
  intro y
  constructor
  · intro h
    obtain ⟨k, hk⟩ := (ZMod.intCast_zmod_eq_zero_iff_dvd y 2).mp h
    exact ⟨k, hk.symm⟩
  · rintro ⟨k, rfl⟩
    exact (ZMod.intCast_zmod_eq_zero_iff_dvd _ 2).mpr ⟨k, rfl⟩
```

La prima applicazione è iniettiva e la seconda è suriettiva. Quindi la successione $0 \to \mathbb{Z} \xrightarrow{2} \mathbb{Z} \to \mathbb{Z}/2 \to 0$ è esatta breve e non si spezza, poiché $\mathbb{Z}$ non ha elementi di ordine $2$.
:::

::: solution exr:exc-punctured-space
Induzione su $k$. Per $k = 1$, $X$ ha lo stesso tipo omotopico di $S^{n-1}$ (@prop:htpy-punctured-space), e il @thm:exc-spheres dà i gruppi.

Sia $k \ge 2$. Ruota lo spazio in modo che i punti $p_1, \dots, p_k$ abbiano prime coordinate distinte, con $p_k$ la più grande. Scegli $c$ e $\delta > 0$ tali che la fascia $c - \delta < x_1 < c + \delta$ non contenga punti $p_i$ e che solo $p_k$ abbia $x_1 > c$. Sia
$$ A = \{ x_1 > c - \delta \} \setminus \{ p_k \} , \qquad B = \{ x_1 < c + \delta \} \setminus \{ p_1, \dots, p_{k-1} \} . $$
Questi sono insiemi aperti che ricoprono $X$. Un semispazio aperto è omeomorfo a $\mathbb{R}^n$, quindi $A$ è $\mathbb{R}^n$ meno un punto e $B$ è $\mathbb{R}^n$ meno $k - 1$ punti. L'intersezione è la fascia aperta, che è convessa e non vuota. I suoi gruppi ridotti sono $0$, quindi la successione ridotta dà $\tilde{H}_i(X) \cong \tilde{H}_i(A) \oplus \tilde{H}_i(B)$. Per induzione ottieni $\mathbb{Z} \oplus \mathbb{Z}^{k-1}$ per $i = n - 1$ e $0$ negli altri casi.

Per $n = 1$ lo stesso ragionamento funziona e il risultato vale: $\tilde{H}_0(X) \cong \mathbb{Z}^k$. Ma ora il gruppo si trova in grado $0$, quindi conta le componenti per archi. La retta privata di $k$ punti è unione di $k + 1$ intervalli aperti.
:::

::: solution exr:exc-knot-complement
Per la parte 2 della @prop:exc-complements con $n = 3$ e $k = 1$, ottieni $H_0(S^3 \setminus C) \cong H_1(S^3 \setminus C) \cong \mathbb{Z}$, e gli altri gruppi sono $0$. Questo vale per ogni embedding della circonferenza.

Prendi $S^3 = \{ (z, w) \in \mathbb{C}^2 : |z|^2 + |w|^2 = 1 \}$ e il nodo banale $\{ w = 0 \}$. Il suo complementare è l'insieme $w \ne 0$. L'omotopia $((z, w), t) \mapsto ((1 - t) z, w) / |((1 - t) z, w)|$ resta in questo insieme e lo retrae per deformazione sulla circonferenza $z = 0$. Quindi il gruppo del nodo banale è $\mathbb{Z}$.

Per la @prop:svk-trefoil il gruppo del trifoglio è $G = \langle x, y \mid x^2 = y^3 \rangle$. Ha un omomorfismo suriettivo su $\mathbb{Z}/2 \ast \mathbb{Z}/3$, con $x$ e $y$ che vanno sui generatori. In quel prodotto libero $x y$ e $y x$ sono parole ridotte diverse, quindi $G$ non è abeliano e non è isomorfo a $\mathbb{Z}$. L'abelianizzazione di $G$ è $\mathbb{Z}^2 / \langle (2, -3) \rangle$. Il vettore $(2, -3)$ fa parte della base $(2, -3), (1, -1)$ di $\mathbb{Z}^2$, poiché il determinante è $1$. Quindi il quoziente è $\mathbb{Z}$, come richiede il @thm:shom-hurewicz.
:::

::: solution exr:exc-four-lemma
1. Questa è la seconda metà della dimostrazione della @prop:exc-five-lemma. Sia $z \in B_3$. Poiché $f_4$ è suriettiva, $\beta_3 z = f_4(y)$. Allora $f_5(\alpha_4 y) = \beta_4 \beta_3 z = 0$, quindi $\alpha_4 y = 0$ poiché $f_5$ è iniettiva, e $y = \alpha_3 x$. Ora $\beta_3 (z - f_3 x) = 0$, quindi $z - f_3 x = \beta_2 f_2(v)$ poiché $f_2$ è suriettiva. Quindi $z = f_3(x + \alpha_2 v)$.
2. Questa è la prima metà. Sia $f_3(x) = 0$. Allora $f_4(\alpha_3 x) = 0$, quindi $\alpha_3 x = 0$ poiché $f_4$ è iniettiva, e $x = \alpha_2 y$. Ora $\beta_2 f_2(y) = 0$, quindi $f_2(y) = \beta_1 f_1(w)$ poiché $f_1$ è suriettiva. Allora $f_2(y - \alpha_1 w) = 0$, quindi $y = \alpha_1 w$ poiché $f_2$ è iniettiva, e $x = \alpha_2 \alpha_1 w = 0$.
3. Il lemma dei cinque richiede un omomorfismo $f_3$ tra i termini centrali, con tutti i quadrati commutativi. Un isomorfismo astratto degli estremi non dà un'applicazione così. Infatti nessun $f_3$ di questo tipo esiste qui: con $0$ a tutti e due gli estremi di ogni riga, sarebbe un isomorfismo per il lemma, ma $\mathbb{Z}$ non è isomorfo a $\mathbb{Z} \oplus \mathbb{Z}/2$.
:::

::: solution exr:exc-disc-local
Sia $|x| < 1$. La palla aperta $\{ |y| < 1 \}$ è un intorno di $x$ omeomorfo a $\mathbb{R}^n$. Quindi per la parte 1 della @prop:exc-manifold-local, $H_k(D^n, D^n - x)$ è $\mathbb{Z}$ per $k = n$ e $0$ altrimenti.

Sia $|x| = 1$. Il disco è contraibile. L'insieme $D^n - x$ è stellato rispetto a $0$: per $y \ne x$ in $D^n$ e $0 \le t < 1$, ottieni $|t y| < 1$, quindi il segmento da $y$ a $0$ non incontra $x$. Quindi anche $D^n - x$ è contraibile, e la successione ridotta di $(D^n, D^n - x)$ dà $H_k(D^n, D^n - x) = 0$ per ogni $k$.

Un omeomorfismo $h$ di $D^n$ conserva l'omologia locale. Quindi manda i punti di $S^{n-1}$ in $S^{n-1}$, e anche $h^{-1}$ fa lo stesso, quindi $h(S^{n-1}) = S^{n-1}$. Ogni punto di $\mathbb{R}^n$ ha $\mathbb{Z}$ come gruppo in grado $n$, mentre i punti di $S^{n-1}$ in $D^n$ non ce l'hanno. Quindi $D^n$ non è omeomorfo a $\mathbb{R}^n$. (La compattezza mostra lo stesso risultato.)
:::

::: solution exr:exc-rp2-mv
Il nastro di Möbius $U$ e la corona circolare $U \cap V$ hanno il tipo omotopico delle loro circonferenze centrali. Quella della corona circolare è parallela al bordo del nastro, quindi percorre due volte quella di $U$ (@ex:exc-mv-klein). Il disco $V$ è contraibile. La successione ridotta è
$$ 0 \to H_2(\mathbb{R}P^2) \to H_1(U \cap V) \xrightarrow{\Phi} H_1(U) \oplus H_1(V) \xrightarrow{\Psi} H_1(\mathbb{R}P^2) \to \tilde{H}_0(U \cap V) = 0 , $$
con $H_2(U) = H_2(V) = 0$. Nelle basi date dalle circonferenze centrali, $\Phi(1) = (2, 0)$ in $\mathbb{Z} \oplus 0$. Questa applicazione è iniettiva con conucleo $\mathbb{Z}/2$. Quindi $H_2(\mathbb{R}P^2) = 0$ e $H_1(\mathbb{R}P^2) \cong \mathbb{Z}/2$. Per $n \ge 3$ tutti i gruppi nella successione sono $0$. Questo è il risultato dell'@eq:exc-two-cell con $[\varphi] = 2$.
:::

::: solution exr:exc-subdivide-compute
Con le facce massime `k` di un complesso, il ciclo `k = Subdivide(k)` seguito da `c := New(k)`, `c.Counts()`, `Betti(c)` e `c.Euler()` dà la tabella. Il toro ha i triangoli $\{ i, i + 1, i + 3 \}$ e $\{ i, i + 2, i + 3 \}$ mod $7$. Il piano proiettivo ha i $10$ triangoli dell'emicosaedro.

| complesso | livello 0 | livello 1 | livello 2 | numeri di Betti | $\chi$ |
| --- | --- | --- | --- | --- | --- |
| bordo di un tetraedro | $4, 6, 4$ | $14, 36, 24$ | $74, 216, 144$ | $1, 0, 1$ | $2$ |
| toro | $7, 21, 14$ | $42, 126, 84$ | $252, 756, 504$ | $1, 2, 1$ | $0$ |
| piano proiettivo | $6, 15, 10$ | $31, 90, 60$ | $181, 540, 360$ | $1, 0, 0$ | $1$ |

Ogni livello segue dal precedente secondo i conteggi $f_0 + f_1 + f_2$, $2 f_1 + 6 f_2$ e $6 f_2$ dell'@alg:exc-subdivide. I numeri di Betti sono gli stessi a ogni livello. La suddivisione ha lo stesso spazio, e l'omologia simpliciale è l'omologia singolare (@thm:shom-simplicial-singular). La caratteristica di Eulero non cambia: $\chi(\operatorname{Sd} \mathcal{K}) = (f_0 + f_1 + f_2) - (2 f_1 + 6 f_2) + 6 f_2 = f_0 - f_1 + f_2$.
:::

::: solution exr:exc-mv-compute
Sia $0$ il vertice. La sua stella $A$ è formata da $5$ triangoli attorno a $0$, un disco. Gli altri $5$ triangoli formano $B$, un nastro di Möbius, e $A \cap B$ è il link di $0$, un ciclo di $5$ lati. `Sequence` restituisce le righe seguenti.

| $n$ | $b_n(A \cap B)$ | $b_n(A)$ | $b_n(B)$ | $\varphi_n$ | $b_n(X)$ per l'@eq:exc-mv-ranks |
| --- | --- | --- | --- | --- | --- |
| $0$ | $1$ | $1$ | $1$ | $1$ | $1 + 1 - 1 = 1$ |
| $1$ | $1$ | $0$ | $1$ | $1$ | $0 + 1 - 1 + 1 - 1 = 0$ |
| $2$ | $0$ | $0$ | $0$ | $0$ | $0 + 0 - 0 + 1 - 1 = 0$ |

Le previsioni coincidono con i numeri di Betti $1, 0, 0$ di $X$. Il link compie due giri attorno alla circonferenza centrale del nastro, quindi $\varphi_1 = 1$: su $\mathbb{Q}$ l'applicazione $1 \mapsto 2$ è un isomorfismo. Su $\mathbb{Z}$ il suo conucleo è $\mathbb{Z}/2$, che è $H_1(\mathbb{R}P^2)$. Su $\mathbb{Q}$ il conucleo è $\mathbb{Q} / 2 \mathbb{Q} = 0$. Un numero di Betti conta solo la parte libera di un gruppo, e la torsione scompare su $\mathbb{Q}$.
:::

::: solution exr:exc-natural
Per un'applicazione di catene $f$, $f_* [z] = [f z]$. Quindi $(g f)_* = g_* f_*$, e $\beta i = i' \alpha$ dà $\beta_* i_* = i'_* \alpha_*$. Allo stesso modo $\gamma j = j' \beta$ dà $\gamma_* j_* = j'_* \beta_*$.

Sia $c$ un ciclo di $C_n$ e scegli $b$ e $a$ come nell'@eq:exc-connecting, in modo che $j(b) = c$, $i(a) = \partial b$ e $\partial [c] = [a]$. Allora $\gamma(c)$ è un ciclo di $C'_n$. L'elemento $\beta(b)$ soddisfa $j' \beta(b) = \gamma j(b) = \gamma(c)$. Inoltre
$$ \partial \beta(b) = \beta(\partial b) = \beta i(a) = i' \alpha(a) . $$
Quindi $\beta(b)$ e $\alpha(a)$ costituiscono un insieme di scelte per la costruzione dell'@eq:exc-connecting nella seconda riga, applicata a $\gamma(c)$. La Sezione 7.2 ha mostrato che la classe non dipende dalle scelte. Quindi $\partial' [\gamma(c)] = [\alpha(a)]$, cioè $\partial' \gamma_* [c] = \alpha_* \partial [c]$.
:::

::: solution exr:exc-mv-from-excision
Scrivi le due successioni di coppie come righe, con le applicazioni indotte dalle inclusioni:
$$ \begin{array}{ccccccc} H_n(A \cap B) & \xrightarrow{a} & H_n(B) & \xrightarrow{b} & H_n(B, A \cap B) & \xrightarrow{c} & H_{n-1}(A \cap B) \\ \downarrow f & & \downarrow g & & \downarrow h & & \downarrow f \\ H_n(A) & \xrightarrow{a'} & H_n(X) & \xrightarrow{b'} & H_n(X, A) & \xrightarrow{c'} & H_{n-1}(A) \end{array} $$
I quadrati commutano per la parte 4 della @prop:exc-pair-sequence. L'applicazione $h$ è un isomorfismo per il @thm:exc-excision. Qui $f = i_*$, $a = j_*$, $a' = k_*$ e $g = l_*$. Definisci
$$ \Phi(x) = (f x, -a x) , \qquad \Psi(y, z) = a' y + g z , \qquad \Delta = c h^{-1} b' \colon H_n(X) \to H_{n-1}(A \cap B) . $$
Qui $\Phi$ e $\Psi$ sono le applicazioni del @thm:exc-mayer-vietoris, e $\Delta = -\partial$. Il segno non influisce sull'esattezza. Verifichiamo l'esattezza nei tre punti. Ogni passaggio usa un quadrato e le righe esatte.

In $H_n(A) \oplus H_n(B)$: $\Psi \Phi(x) = a' f x - g a x = 0$. Viceversa, supponi $a' y + g z = 0$. Allora $h b z = b' g z = -b' a' y = 0$, quindi $b z = 0$ e $z = a x_0$ per un certo $x_0$. Ora $a'(y + f x_0) = a' y + g a x_0 = 0$, quindi $y + f x_0 = c' e'$ per un certo $e'$. Scrivi $e' = h e$. Allora $c' h e = f c e$, quindi $y = f(c e - x_0)$. Ponendo $x = c e - x_0$ ottieni $\Phi(x) = (y, a x_0) = (y, z)$, poiché $a c = 0$.

In $H_n(X)$: $\Delta(a' y) = c h^{-1} b' a' y = 0$, e $\Delta(g z) = c h^{-1} h b z = c b z = 0$. Viceversa, supponi $\Delta w = 0$. Allora $h^{-1} b' w = b z$ per qualche $z$, quindi $b'(w - g z) = b' w - h b z = 0$. Quindi $w - g z = a' y$ per qualche $y$, e $w = \Psi(y, z)$.

In $H_{n-1}(A \cap B)$: sia $e = h^{-1} b' w$. Allora $a \Delta w = a c e = 0$ e $f \Delta w = f c e = c' h e = c' b' w = 0$, quindi $\Phi \Delta = 0$. Viceversa sia $\Phi(x) = 0$, quindi $f x = 0$ e $a x = 0$. Allora $x = c e$ per qualche $e$. Poiché $c' h e = f c e = 0$, ottieni $h e = b' w$ per qualche $w$, e $\Delta w = c e = x$.
:::

::: solution exr:exc-brouwer-variant
1. Sia $D$ una palla chiusa che contiene $Y$, e sia $r \colon D \to Y$ l'applicazione che manda $x$ nel punto di $Y$ più vicino a $x$. Questo punto esiste poiché $Y$ è compatto, ed è unico poiché $Y$ è convesso. È il punto $r(x) \in Y$ tale che $(x - r(x)) \cdot (q - r(x)) \le 0$ per ogni $q \in Y$. Ponendo $q = r(y)$ in questa disuguaglianza, e $q = r(x)$ nella disuguaglianza relativa a $y$, e sommando le due ottieni $|r(x) - r(y)|^2 \le (x - y) \cdot (r(x) - r(y))$, quindi $|r(x) - r(y)| \le |x - y|$, e quindi $r$ è continua. Per un'applicazione $f \colon Y \to Y$, l'applicazione $f r \colon D \to D$ ha un punto fisso $x$ per il @cor:exc-brouwer, poiché $D$ è omeomorfa a $D^n$. Allora $x = f(r(x))$ sta in $Y$, quindi $r(x) = x$ e $f(x) = x$. Il fatto che il punto fisso sia interno non serve.
2. Supponi che $g(x) \ne 0$ per ogni $x$. Allora $x \mapsto g(x) / |g(x)|$ è un'applicazione $D^n \to S^{n-1}$ che fissa ogni punto di $S^{n-1}$. Questa è una retrazione, cosa esclusa dalla parte 1 del @cor:exc-brouwer.
3. Supponi di nuovo che $g$ non abbia zeri. Per $x \in S^{n-1}$ e $t \in [0, 1]$ poni $H(x, t) = (1 - t) x + t g(x)$. Allora $H(x, t) \cdot x = (1 - t) + t \, g(x) \cdot x > 0$, quindi $H(x, t) \ne 0$. Definisci $F \colon D^n \to \mathbb{R}^n \setminus \{ 0 \}$ ponendo $F(y) = g(2 y)$ per $|y| \le \frac{1}{2}$, e $F(y) = H(y / |y|, 2 - 2 |y|)$ per $\frac{1}{2} \le |y| \le 1$. Le due formule coincidono per $|y| = \frac{1}{2}$, quindi $F$ è continua per il lemma di incollaggio. Per $|y| = 1$ ottieni $F(y) = y$. Quindi $F / |F|$ è una retrazione di $D^n$ su $S^{n-1}$, e questo non è possibile.
:::

::: solution exr:exc-boundary-maps
1. Sia $x$ un punto interno, con una carta $h \colon U \to h(U) \subseteq \mathbb{H}^n$ tale che $h(x)_n > 0$. I punti dell'insieme aperto $h^{-1}(\{ y_n > 0 \})$ sono punti interni, quindi l'insieme dei punti interni è aperto. Per il @cor:exc-boundary, $\partial M$ è il suo complementare, quindi $\partial M$ è chiuso. Ora sia $x \in \partial M$, con una carta $h$ tale che $h(x)$ stia sull'iperpiano. Ancora per il @cor:exc-boundary, un punto di $U$ è un punto di bordo esattamente quando $h$ lo manda sull'iperpiano. Quindi $h$ si restringe a un omeomorfismo di $U \cap \partial M$ su un sottoinsieme aperto dell'iperpiano $\mathbb{R}^{n-1}$. Con la proprietà di Hausdorff di $M$, questo mostra che $\partial M$ è una varietà di dimensione $(n - 1)$. Ognuno dei suoi punti ha un intorno omeomorfo a un sottoinsieme aperto di $\mathbb{R}^{n-1}$, e quindi a $\mathbb{R}^{n-1}$. Per la @prop:exc-manifold-local non ha punti di bordo.
2. Per il @cor:exc-boundary, $f(\partial M) \subseteq \partial N$, e $f^{-1}(\partial N) \subseteq \partial M$. Quindi $f$ manda $\partial M$ su $\partial N$. La restrizione di un omeomorfismo a un sottospazio è un omeomorfismo sulla sua immagine.
3. Nella corona circolare, i punti con seconda coordinata $0$ o $1$ hanno carte a semipiano che li mandano sulla retta di bordo, mentre gli altri punti hanno dischi attorno. Quindi il suo bordo è $S^1 \times \{ 0, 1 \}$, due circonferenze, e non è connesso. Scrivi il nastro di Möbius come $[0, 1] \times [-1, 1]$ con $(0, y)$ incollato a $(1, -y)$. Allo stesso modo il suo bordo è l'immagine dei lati $y = 1$ e $y = -1$. L'incollaggio unisce l'estremo $(1, 1)$ del primo lato all'inizio $(0, -1)$ del secondo, e $(1, -1)$ a $(0, 1)$. Quindi il bordo è una sola circonferenza, che è connessa. Un omeomorfismo manderebbe un bordo sull'altro per la parte 2, quindi i due spazi non sono omeomorfi.
:::

::: solution exr:exc-brouwer-domain
1. Sia $V \subseteq M$ un insieme aperto e $x \in V$. Scegli una carta $\psi$ di $N$ intorno a $f(x)$, cioè un omeomorfismo di un insieme aperto $W$ su un sottoinsieme aperto di $\mathbb{R}^n$. Scegli poi una carta $\phi$ di $M$ intorno a $x$ il cui dominio $U$ sia contenuto in $V \cap f^{-1}(W)$. L'applicazione $\psi f \phi^{-1} \colon \phi(U) \to \mathbb{R}^n$ è continua e iniettiva, quindi la sua immagine è aperta per il @thm:exc-invariance-domain. Quindi $f(U) = \psi^{-1}(\psi f \phi^{-1}(\phi(U)))$ è aperto in $W$, e quindi in $N$. Contiene $f(x)$ e sta in $f(V)$. Perciò $f(V)$ è aperto e $f$ è un'applicazione aperta. Un'applicazione continua, aperta e iniettiva è un omeomorfismo sulla sua immagine.
2. L'immagine $f(M)$ è compatta, quindi chiusa nello spazio di Hausdorff $N$. È aperta per la parte 1 ed è non vuota. Poiché $N$ è connesso, $f(M) = N$.
3. Supponi che $f \colon S^n \to \mathbb{R}^n$ sia continua e iniettiva. La sfera è una $n$-varietà compatta e $\mathbb{R}^n$ è connesso, quindi $f$ è suriettiva per la parte 2. Ma $\mathbb{R}^n$ non è compatto, mentre l'immagine di uno spazio compatto è compatta. Ora sia $f \colon M \to N$ continua e iniettiva, con $M$ una $n$-varietà non vuota e $N$ una $m$-varietà, $m < n$. L'applicazione $x \mapsto (f(x), 0)$ nella $n$-varietà $N \times \mathbb{R}^{n-m}$ è continua e iniettiva. La sua immagine è aperta per la parte 1, ma sta in $N \times \{ 0 \}$, che non contiene nessun insieme aperto non vuoto.
:::

::: solution exr:exc-eilenberg-steenrod
Scrivi $\tilde{h}_n(X)$ per il nucleo dell'applicazione $h_n(X) \to h_n(\text{punto})$. Se $X$ è contraibile, l'assioma di omotopia mostra che $h_n(X) \to h_n(\text{punto})$ è un isomorfismo.

1. *Due punti.* Sia $X = \{ p, q \}$ e $A = \{ p \}$. L'escissione di $\{ p \}$, che è aperto e chiuso, dà $h_n(X, A) \cong h_n(\{ q \})$. L'applicazione costante $X \to A$ è un'inversa sinistra dell'inclusione, quindi $h_n(A) \to h_n(X)$ è iniettiva e si spezza per ogni $n$. Allora ogni $\partial$ è $0$ e $h_n(X) \cong h_n(A) \oplus h_n(X, A)$. Perciò $h_0(S^0) \cong G^2$, $\tilde{h}_0(S^0) \cong G$ e $h_n(S^0) = 0$ per $n \ne 0$.

*Il disco.* Sia $k \ge 1$ e sia $p \in S^{k-1}$. La composizione $\{ p \} \to S^{k-1} \to D^k$ induce isomorfismi, quindi $h_n(S^{k-1}) \to h_n(D^k)$ è suriettiva e si spezza, con nucleo $\tilde{h}_n(S^{k-1})$. Ogni applicazione $h_n(D^k) \to h_n(D^k, S^{k-1})$ è $0$, e la successione della coppia dà $h_n(D^k, S^{k-1}) \cong \tilde{h}_{n-1}(S^{k-1})$.

*La sfera.* Sia $N$ il polo nord di $S^k$, $A = S^k \setminus N$ e $Z = \{ x_{k+1} < 0 \}$. La chiusura di $Z$ è contenuta nell'insieme aperto $A$. L'escissione dà $h_n(D_+, D_+ \setminus N) \cong h_n(S^k, A)$, dove $D_+$ è l'emisfero superiore chiuso. L'insieme $A$ è contraibile, quindi come per il disco, $h_n(S^k, A) \cong \tilde{h}_n(S^k)$. L'inclusione $(D_+, S^{k-1}) \to (D_+, D_+ \setminus N)$ è l'identità su $D_+$ ed è un'equivalenza omotopica $S^{k-1} \to D_+ \setminus N$. Il lemma dei cinque sulle due successioni di coppie dà $h_n(D_+, S^{k-1}) \cong h_n(D_+, D_+ \setminus N)$. Quindi $\tilde{h}_n(S^k) \cong h_n(D^k, S^{k-1}) \cong \tilde{h}_{n-1}(S^{k-1})$.

Per induzione, $h_n(D^k, S^{k-1}) \cong G$ per $n = k$ e $0$ altrimenti. Per $k \ge 1$, $h_n(S^k) \cong G$ per $n = 0$ e $n = k$, e $h_n(S^k) = 0$ altrimenti. Questa è la dimostrazione della Sezione 7.4, con gli assiomi al posto delle catene.

2. La soluzione dell'@exr:exc-mv-from-excision usa solo tre fatti: le successioni delle coppie $(B, A \cap B)$ e $(X, A)$ sono esatte, l'inclusione dà una scala commutativa e l'applicazione di escissione è un isomorfismo. Gli assiomi danno tutti e tre. Con due calotte aperte $U$ e $V$ di $S^k$, questo dà una successione esatta $\cdots \to h_n(U \cap V) \to h_n(U) \oplus h_n(V) \to h_n(S^k) \to h_{n-1}(U \cap V) \to \cdots$.

3. *Unioni disgiunte.* Per $X = P \sqcup Q$ con $P$ e $Q$ aperti, la parte 2 con $U \cap V = \varnothing$ dà $h_n(P \sqcup Q) \cong h_n(P) \oplus h_n(Q)$. Qui $h_n(\varnothing) = 0$, dalla successione della coppia $(\varnothing, \varnothing)$. Il lemma dei cinque sulle successioni di coppie estende questo alle coppie $(P \sqcup Q, A \sqcup B)$.

*Le celle.* Sia $V$ l'insieme $X^k$ privato di piccole palle aperte $B_x$ intorno ai baricentri dei $k$-simplessi, e siano $B'_x$ le palle aperte di raggio doppio. La proiezione radiale rende $X^{k-1}$ un retratto per deformazione di $V$. Quindi per il lemma dei cinque, $h_n(X^k, X^{k-1}) \cong h_n(X^k, V)$. Applica l'escissione a $Z = X^k \setminus \bigcup_x B'_x$, che è chiuso e contenuto nell'interno di $V$. Ottieni la coppia $\bigsqcup_x (B'_x, B'_x \setminus B_x)$. L'applicazione caratteristica $\sigma_x$ è un omeomorfismo in un intorno del baricentro, quindi gli stessi passaggi in $(\Delta^k, \partial \Delta^k)$ danno $h_n(\Delta^k, \partial \Delta^k) \cong h_n(B'_x, B'_x \setminus B_x)$. Con le unioni disgiunte, $h_n(X^k, X^{k-1})$ è la somma diretta sui $k$-simplessi di copie di $h_n(\Delta^k, \partial \Delta^k) \cong h_n(D^k, S^{k-1})$. Ogni passaggio usa l'omotopia, l'esattezza, l'escissione o il lemma dei cinque, senza catene.
:::
