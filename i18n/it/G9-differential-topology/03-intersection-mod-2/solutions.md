---
title: Soluzioni
source: content/G9-differential-topology/03-intersection-mod-2/solutions.md
source_hash: "a03eb2e5"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:mint-opening
1. Le curve sono chiuse, quindi il numero di intersezioni è pari se ci sono solo intersezioni. O qualcuno ha sbagliato a contare, oppure un punto d'incontro è un punto in cui le curve si toccano, oppure un vertice del triangolo tocca la circonferenza da un lato.
2. I triangoli $T_i$ e il punto $\mathbf{o}$ stanno nel piano, e la somma dei loro bordi è $P$. Sul toro l'ultimo triangolo non si chiude: dopo un giro lungo il parallelo il punto $\mathbf{o}$ si è spostato in un altro sollevamento.
3. Ogni intersezione nella direzione di $x$ crescente aggiunge un giro, quindi compie tre giri. Il numero modulo $2$ è $1$, quindi non si può spostare dal meridiano.
:::

::: answer chk:mint-number
1. $3 \cdot 2 - 5 \cdot 1 = 1$, quindi il numero è $1$ e i lacci retti si incontrano una volta.
2. L'insieme $Z$ è chiuso e $f$ lo incontra solo per $\mathbf{u} = \mathbf{p}$, dove le direzioni tangenti sono diverse. Quindi $I_2(f, Z) = 1$ e per il @thm:mint-boundary $f$ non si prolunga al disco. La varietà $S^1 \times \mathbb{R}$ non è compatta, ma questo non conta.
3. Il bordo di $L$ si legge da $\partial H$. Se $\partial H$ fosse vicino solo a $g_0$ e $g_1$, il conteggio darebbe il numero di punti di altre applicazioni, mentre l'enunciato riguarda $g_0$ e $g_1$.
:::

::: answer chk:mint-degree
1. Prendi $y$ sull'equatore, con $\varphi = 0$. Presso le sue due controimmagini $f$ è liscia con derivata invertibile. Quindi $\deg_2 f \equiv 2 \equiv 0$. L'applicazione non è liscia ai poli, ma possiamo contare con $f$ stessa, poiché è liscia presso le controimmagini.
2. No. Uno spazio contraibile è connesso per archi: la contrazione porta ogni punto a un unico punto.
3. L'uguaglianza $M \cdot \{p\} = 1$ resta valida. Ma $\{p\} \times N$ è un singolo punto e non ha dimensione positiva. L'inclusione di $M \times \{q\} = M$ è l'identità di una sfera, e non è omotopa a un'applicazione costante.
:::

::: answer chk:mint-self
1. No. Nel disco e in una piccola regione oltre esso esiste una curva che scorre accanto alla circonferenza, per esempio una circonferenza un po' più grande, e non la incontra. Quindi $C \cdot C = 0$ e $C$ è a due lati.
2. No. Se sono in posizione trasversale, il numero di punti comuni è dispari per la @prop:mint-bezout, poiché $3 \cdot 3 = 9$.
3. Prendi $t \mapsto [t, 1]$ per $0 \leq t \leq 4\pi$. Si chiude dopo due giri e non incontra il nucleo, poiché $v = 1 \neq 0$. Il campo $\partial/\partial v$ lungo la curva mantiene il suo segno dopo due giri, quindi la curva è a due lati. Se fosse bordo di un disco in $E_1$, sarebbe omotopa a un laccio costante. Invece la sua proiezione sul nucleo è $z \mapsto z^2$, la cui classe in $\pi_1(S^1) = \mathbb{Z}$ è $2$. Quindi non è omotopa a un'applicazione costante.
:::

::: answer chk:mint-separation
1. L'applicazione $z \mapsto z^2$ ha grado $0$ modulo $2$, quindi $W_2 = 0$ in $\mathbf{0}$. Ma $\mathbf{0}$ sta nella componente limitata. Quindi $W_2 = 0$ non implica che un punto sia esterno.
2. No. Per la @prop:mint-sphere il numero di avvolgimento di un laccio nel toro è $0$.
3. Il passaggio «almeno due». Esiste un laccio che incontra $L$ una sola volta, ma $\mathbb{R}P^2$ non è semplicemente connesso, quindi il laccio non deve essere omotopo all'applicazione costante. Il passaggio «al più due» vale.
:::

::: answer chk:mint-borsuk-ulam
1. Il primo non esiste per il @thm:mint-odd-map. Il secondo esiste: l'inclusione dell'equatore.
2. Supponi che la superficie della Terra sia una sfera in senso topologico, con la sua applicazione antipodale, e che la temperatura e la pressione atmosferica siano funzioni continue del punto. Allora l'affermazione è la parte 3 del @cor:mint-common-zero per $n = 2$.
3. Se la derivata di $\varphi$ è $0$ in uno zero, $\varphi$ non deve necessariamente cambiare segno lì. Per esempio $\varphi$ potrebbe scendere da $1$, toccare $0$, salire e poi attraversare $0$ fino a $-1$. Questo dà due zeri.
:::

::: answer chk:mint-computing
1. La maglia non è chiusa, quindi la @prop:mint-mesh non si applica. Ma il raggio esce in una direzione vicina a $(1, 0, 0)$. Non attraversa la faccia superiore aperta, quindi la risposta è la stessa che per il cubo chiuso. Se la faccia aperta è quella sul lato in cui $x$ cresce, il raggio da ogni punto interno la attraversa, e la risposta «esterno» è errata.
2. Nessuna. Ogni spigolo sta in un numero doppio di triangoli rispetto a prima, quindi l'elenco è una maglia chiusa. Ogni raggio incontra un numero pari di triangoli.
3. $\mathbf{n} = (0 \cdot 1 - 0 \cdot 0, \ 0 \cdot 2 - 1 \cdot 1, \ 0) = (0, -1, 0)$, quindi il segno è quello di $-\varepsilon$, cioè $-1$.
:::

## Esercizi

::: solution exr:mint-great-circles
1. I piani $E_1 \neq E_2$ delle circonferenze si incontrano secondo una retta passante per $\mathbf{0}$, che taglia $S^2$ in due punti antipodali $\pm\mathbf{u}$. La retta tangente a $C_i$ in $\mathbf{u}$ è $E_i \cap \mathbf{u}^\perp$. Queste due rette sono diverse, poiché $E_i$ è generato da $\mathbf{u}$ e da questa retta. Quindi le circonferenze sono trasversali e $C_1 \cdot C_2 = 0$. Una circonferenza massima è omotopo a un altro per una rotazione, quindi anche $C_1 \cdot C_1 = C_1 \cdot C_2 = 0$.
2. I punti $\mathbf{u}$ e $-\mathbf{u}$ sono lo stesso punto di $\mathbb{R}P^2$. Quindi le due rette si incontrano una volta, e il numero è $1$. La @prop:mint-sphere riguarda solo $S^2$. In $\mathbb{R}P^2$ la sua dimostrazione non funziona, perché $\mathbb{R}P^2$ privato di un punto è un nastro di Möbius e non contraibile.
:::

::: solution exr:mint-circle-plane
Sia $E$ il piano e $F$ il piano della circonferenza. Se $F = E$, tutti i punti sono comuni. Se $F$ ed $E$ sono paralleli e distinti, non ce ne sono. Altrimenti $F \cap E$ è una retta in $F$, e la circonferenza la incontra in $0$, $1$ o $2$ punti. La circonferenza è trasversale a $E$ in un punto comune esattamente quando la sua retta tangente in quel punto non sta in $E$. La retta tangente sta in $F$, quindi questo significa che non è la retta $F \cap E$. Quindi la circonferenza e il piano sono trasversali esattamente quando hanno $0$ o $2$ punti comuni. Questo è in accordo con l'esempio: un numero di intersezioni trasversali è pari. Con un solo punto comune la circonferenza tocca il piano, e una piccola perturbazione dà $0$ o $2$ punti.
:::

::: solution exr:mint-torus-self
1. La formula della @prop:mint-torus-loops dà $2 \cdot 1 - 1 \cdot 2 = 0$. Sia $f(t) = t(2, 1)$ e spostiamola di $(0, \frac14)$. Un punto comune delle due curve darebbe $r(2, 1) + (0, \frac14) \in \mathbb{Z}^2$ per qualche reale $r$. Allora $2r = k$ è un intero e anche $r + \frac14 = \frac{2k + 1}{4}$ lo è. Ma $2k + 1$ è dispari. Quindi la curva spostata non incontra $f$.
2. Dalla stessa formula il numero è $2d - c$ modulo $2$. Quindi è $1$ esattamente quando $c$ è dispari.
3. Un laccio della classe $(a, b)$ ha numero $-b \equiv b$ con $(1, 0)$ e $a$ con $(0, 1)$. Se tutti e due sono $0$ modulo $2$, allora $a$ e $b$ sono pari. In questo caso $ad - bc$ è pari per ogni $c$ e $d$. Quindi questi sono esattamente i lacci con $a$ e $b$ pari.
:::

::: solution exr:mint-two-colours
*Regola.* Colora il punto $\mathbf{y}$ di rosso se $W_2(f, \mathbf{y}) = 1$ e di blu se vale $0$. Per la @prop:mint-winding questa quantità è costante in ogni regione.

*Dimostrazione.* Sia $\mathbf{p}$ un punto di un arco, non un incrocio. Intorno a $\mathbf{p}$ l'immagine di $f$ è un unico arco liscio $\alpha$. Questo vale perché $f$ ha una sola controimmagine $x_0$ di $\mathbf{p}$ e $f' \neq \mathbf{0}$, e l'immagine del resto della circonferenza è un insieme compatto che non contiene $\mathbf{p}$. Scegli un piccolo disco $D$ attorno a $\mathbf{p}$ che $\alpha$ taglia in due parti. Scegli un punto $\mathbf{y}$ in una parte tale che il segmento da $\mathbf{y}$ a $\mathbf{p}$ intersechi $\alpha$ in $\mathbf{p}$, non lungo la tangente. Per tutte le direzioni $\mathbf{v}$ vicine a quella di $\mathbf{p} - \mathbf{y}$ il raggio da $\mathbf{y}$ incontra $\alpha \cap D$ una volta e in modo trasversale. Per la parte 2 della @prop:mint-winding possiamo scegliere $\mathbf{v}$ tale che il raggio $R$ sia trasversale a $f$. Sia $\mathbf{y}'$ un punto di $R \cap D$ dall'altra parte di $\alpha$. Il raggio $R'$ da $\mathbf{y}'$ nella direzione $\mathbf{v}$ è una parte di $R$, quindi è trasversale a $f$, e ha esattamente un incrocio in meno. Quindi $W_2(f, \mathbf{y}') \neq W_2(f, \mathbf{y})$. Le regioni di $\mathbf{y}$ e $\mathbf{y}'$ sono le due regioni lungo l'arco in $\mathbf{p}$.
:::

::: solution exr:mint-lean-parity
1. Sotto l'ipotesi che un vertice abbia grado $1$ esattamente quando il suo grado è dispari, Mathlib sa che il numero dei vertici di grado dispari è pari. Questa è la forma discreta della @prop:pou-one-manifolds: un grafo con gradi $1$ e $2$ è fatto di cammini e cicli.
2. Nessun estremo sinistro è un estremo destro: se $a_i = b_j$, il punto sta in tutti e due gli intervalli, quindi $i = j$, contro $a_i < b_i$. Allo stesso modo gli $a_i$ sono tutti diversi, e anche i $b_i$. Quindi ci sono $n + n$ estremi.

```lean
import Mathlib.Basic.Real.Basic
import Mathlib.Combinatorics.SimpleGraph.DegreeSum
import Mathlib.Order.Interval.Set.Basic

example {V : Type*} [Fintype V] (G : SimpleGraph V) [DecidableRel G.Adj]
    (h : ∀ v, G.degree v = 1 ∨ G.degree v = 2) :
    Even (Finset.univ.filter fun v => G.degree v = 1).card := by
  classical
  have key : (Finset.univ.filter fun v => G.degree v = 1)
      = Finset.univ.filter fun v => Odd (G.degree v) := by
    ext v
    rcases h v with hv | hv <;> simp [hv]
  rw [key]
  exact G.even_card_odd_degree_vertices

example {n : ℕ} (a b : Fin n → ℝ) (hab : ∀ i, a i < b i)
    (hd : Pairwise fun i j => Disjoint (Set.Icc (a i) (b i)) (Set.Icc (a j) (b j))) :
    Even (Finset.univ.image a ∪ Finset.univ.image b).card := by
  have ha i : a i ∈ Set.Icc (a i) (b i) := ⟨le_refl _, (hab i).le⟩
  have hb i : b i ∈ Set.Icc (a i) (b i) := ⟨(hab i).le, le_refl _⟩
  have eq_of {i j : Fin n} {x : ℝ} (hi : x ∈ Set.Icc (a i) (b i))
      (hj : x ∈ Set.Icc (a j) (b j)) : i = j := by
    by_contra hne
    exact Set.disjoint_left.mp (hd hne) hi hj
  have inja : Function.Injective a := fun i j h => eq_of (ha i) (h ▸ ha j)
  have injb : Function.Injective b := fun i j h => eq_of (hb i) (h ▸ hb j)
  have hdis : Disjoint (Finset.univ.image a) (Finset.univ.image b) := by
    rw [Finset.disjoint_left]
    intro x hxa hxb
    obtain ⟨i, -, rfl⟩ := Finset.mem_image.mp hxa
    obtain ⟨j, -, hj⟩ := Finset.mem_image.mp hxb
    have hij : j = i := eq_of (hb j) (hj ▸ ha i)
    subst hij
    exact absurd hj (hab j).ne'
  rw [Finset.card_union_of_disjoint hdis, Finset.card_image_of_injective _ inja,
    Finset.card_image_of_injective _ injb]
  exact ⟨_, rfl⟩
```
:::

::: solution exr:mint-homotopy-point
1. Per il @lem:pou-stack, per $g_0$ e per $g_1$ esiste un intorno aperto $V$ di $y$ tale che ogni $z \in V$ è un valore regolare di tutte e due le applicazioni, con $\# g_i^{-1}(z) = \# g_i^{-1}(y)$. Per il @cor:trnv-smooth-homotopy esiste un'omotopia liscia $G \colon X \times [0, 1] \to N$ da $g_0$ a $g_1$. Per il teorema di Sard esiste un $z \in V$ che è un valore regolare di $G$. È anche un valore regolare di $\partial G$, che è fatto di $g_0$ e $g_1$. Per il @thm:trnv-preimage-boundary $G^{-1}(z)$ è una varietà compatta di dimensione $1$ i cui punti al bordo sono quelli di $g_0^{-1}(z)$ e $g_1^{-1}(z)$. Quindi $\# g_0^{-1}(y) + \# g_1^{-1}(y) = \# g_0^{-1}(z) + \# g_1^{-1}(z)$ è pari.
2. Sia $G(\theta, t) = (4t - 2)\sin\theta$. Allora $g_0 = -2\sin\theta$ e $g_1 = 2\sin\theta$ hanno gli zeri semplici $0$ e $\pi$. Ma $G^{-1}(0)$ è l'unione della circonferenza $t = \frac12$ e dei due segmenti $\theta = 0$ e $\theta = \pi$. Intorno a $(0, \frac12)$ si ha una croce, che non è una varietà: senza il suo centro, un piccolo intorno connesso del centro ha quattro componenti e non due.
:::

::: solution exr:mint-core-complement
1. In $E_1$ si ha $[t, v] = [t + 2\pi, -v]$. Quindi ogni punto esterno al nocciolo è della forma $[t, v]$ con $v > 0$: se $v < 0$, usa l'altra rappresentazione. L'insieme $\mathbb{R} \times (0, \infty)$ è connesso e la sua immagine con l'applicazione continua $(t, v) \mapsto [t, v]$ è tutto il complementare.
2. Per la @prop:mint-one-sided $C$ ha un intorno aperto $U$ diffeomorfo a $E_1$, con $C$ come nocciolo. Quindi $U \setminus C$ è connesso per la parte 1. Sia $D$ una componente di $N \setminus C$. La chiusura di $D$ incontra $C$, altrimenti $D$ sarebbe aperto e chiuso in $N$. Quindi $D$ incontra l'insieme aperto $U$, e quindi anche $U \setminus C$. Poiché $U \setminus C$ è connesso, $U \setminus C \subset D$. Questo vale per ogni componente, e componenti diverse sono disgiunte. Quindi esiste una sola componente.
:::

::: solution exr:mint-mobius-sphere
1. Sia $\gamma$ una parametrizzazione di $C$ con periodo $2\pi$, e scegli una metrica su $S^3$. Lungo $C$ ci sono tre fibrati in linea: il fibrato tangente $TC$, il fibrato normale $\nu$ di $C$ in $S$, e la restrizione $\lambda$ del fibrato normale di $S$ in $S^3$. La loro somma è la restrizione di $TS^3$. Scegli un'orientazione di $S^3$. Siano $\mathbf{n}(t)$ e $\mathbf{m}(t)$ versori continui in $\nu$ e $\lambda$ in $\gamma(t)$. La base $\gamma'(t), \mathbf{n}(t), \mathbf{m}(t)$ mantiene la sua orientazione. Dopo un giro completo $\gamma'$ torna a se stesso, e $\mathbf{n}$ diventa $-\mathbf{n}$, poiché $C$ è a un lato. Quindi $\mathbf{m}(t + 2\pi) = -\mathbf{m}(t)$.

Per il @lem:trnv-compact-tube esistono $c > 0$ e un diffeomorfismo $e$ dai vettori normali di $S$ di lunghezza minore di $c$ su un intorno di $S$. Il laccio
$$ \beta(t) = e \left( \tfrac{c}{2} \cos (t/2) \, \mathbf{m}(t) \right) $$
è ben definito, poiché tutti e due i fattori cambiano segno dopo un giro completo. Incontra $S$ solo quando $\cos(t/2) = 0$, quindi una volta in un periodo, in $t = \pi$. Lì è trasversale a $S$, poiché la derivata di $\cos (t/2)$ è $-\frac12$. Quindi $I_2(\beta, S) = 1$. Ciò contraddice la @prop:mint-sphere.

2. Sia
$$ F(t, \varphi) = \left( e^{it}, \ \cos\varphi \, \mathbf{e}_3 + \sin\varphi \, (\cos (t/2)\,\mathbf{e}_1 + \sin (t/2)\,\mathbf{e}_2) \right) \in S^1 \times S^2 . $$
Allora $F(t, \varphi + 2\pi) = F(t, \varphi)$ e $F(t + 2\pi, -\varphi) = F(t, \varphi)$. Sia $F(t, \varphi) = F(t', \varphi')$. Allora $t' = t + 2\pi k$, e le seconde componenti danno $\cos\varphi' = \cos\varphi$ e $(-1)^k \sin\varphi' = \sin\varphi$. Quindi $(t', \varphi')$ si ottiene da $(t, \varphi)$ con queste due mosse. Con $x = \varphi/2\pi$ e $y = t/2\pi$ le mosse sono le applicazioni $a$ e $b$ dell'@ex:covr-klein. Quindi $F$ induce un'applicazione iniettiva della bottiglia di Klein. È un'immersione: la derivata rispetto a $\varphi$ è un versore tangente a $S^2$, e la derivata rispetto a $t$ ha una componente nella direzione di $S^1$. La bottiglia di Klein è compatta, quindi $F$ è un embedding. Non c'è contraddizione con il @thm:mint-separation, perché $S^1 \times S^2$ non è semplicemente connesso.
:::

::: solution exr:mint-loops
1. Per la @prop:mint-symmetry possiamo scambiare $f$ e $g$. Supponi quindi che $f$ sia omotopa a un'applicazione costante. Sia $g$ liscia, con un'omotopia. L'immagine di $g$ ha misura nulla in $N$. Quindi $f$ è anch'essa omotopa a un'applicazione costante il cui valore $q$ non sta in $g(S^1)$: sposta la costante lungo un cammino in un piccolo intorno connesso. Allora le immagini di $f$ e $g$ sono disgiunte, $f \times g$ non incontra la diagonale, e $I_2(f, g) = 0$.
2. Sia $q(z) = z^2$ e supponi che $f$ sia omotopa a $h \circ q$. Sia $\Phi \colon S^1 \times S^1 \to N \times N$ liscia, trasversale a $\Delta$ e omotopa a $h \times g$. L'applicazione $Q(z, w) = (z^2, w)$ è un diffeomorfismo locale di $S^1 \times S^1$ in cui ogni punto ha due controimmagini. Quindi $\Phi \circ Q$ è trasversale a $\Delta$ e ha $2 \cdot \# \Phi^{-1}(\Delta)$ punti sopra $\Delta$. È omotopa a $(h \times g) \circ Q = (h \circ q) \times g$, e quindi a $f \times g$. Quindi $I_2(f, g) = 0$, contro l'ipotesi.
:::

::: solution exr:mint-no-antipode
Supponi che $(1 - t)f(\mathbf{x}) + t\mathbf{x} = \mathbf{0}$ per un certo $t \in [0, 1]$. Allora $(1 - t)f(\mathbf{x}) = -t\mathbf{x}$ e le lunghezze danno $1 - t = t$. Quindi $f(\mathbf{x}) = -\mathbf{x}$, il che è escluso. Perciò
$$ H(\mathbf{x}, t) = \frac{(1 - t)f(\mathbf{x}) + t\mathbf{x}}{|(1 - t)f(\mathbf{x}) + t\mathbf{x}|} $$
è un'omotopia da $f$ all'identità, e $\deg_2 f = \deg_2 \operatorname{id} = 1$.

Il viceversa è falso. Per $n = 1$ l'applicazione $f(z) = z^3$ ha grado $1$ e $f(i) = -i$.
:::

::: solution exr:mint-antipodal
L'applicazione antipodale $\alpha$ è un diffeomorfismo. Quindi ogni punto è un valore regolare con una sola controimmagine, e $\deg_2 \alpha = 1$. Un'applicazione costante ha grado $0$ per il @lem:mint-constant, quindi $\alpha$ non è omotopicamente equivalente a un'applicazione costante.

Sia $\deg_2 f = 0$. Se $f(\mathbf{x}) \neq -\mathbf{x}$ per ogni $\mathbf{x}$, allora $\deg_2 f = 1$ per l'@exr:mint-no-antipode, una contraddizione. Se $f(\mathbf{x}) \neq \mathbf{x}$ per ogni $\mathbf{x}$, allora $\alpha \circ f$ soddisfa $\alpha(f(\mathbf{x})) \neq -\mathbf{x}$ per ogni $\mathbf{x}$. Quindi $\alpha \circ f$ è omotopa all'identità, e $f = \alpha \circ \alpha \circ f$ è omotopa ad $\alpha$. Allora $\deg_2 f = 1$, ancora una contraddizione.
:::

::: solution exr:mint-square-root
Sia $q(z) = z^m$. Mostriamo prima che $\deg_2 (q \circ s) = \deg_2 q \cdot \deg_2 s$. Sia $s$ liscia, per un'omotopia, e sia $y$ un valore regolare di $q \circ s$. L'applicazione $q$ è un diffeomorfismo locale e $q^{-1}(y)$ ha $m$ punti $w_1, \dots, w_m$. Ogni $w_j$ è un valore regolare di $s$, per la regola della catena. Quindi il numero di punti di $q \circ s$ sopra $y$ è $\sum_j \# s^{-1}(w_j) \equiv m \deg_2 s$.

Se $q \circ s = \operatorname{id}$, allora $1 = \deg_2 \operatorname{id} \equiv m \deg_2 s$. Per $m$ pari questo è impossibile. Per $m = 3$ otteniamo solo $\deg_2 s = 1$, il che non è una contraddizione. Il grado modulo $2$ non può escludere una radice cubica sulla circonferenza. Il grado intero sì, poiché $1 = 3 \deg s$ non ha soluzione intera.
:::

::: solution exr:mint-ray-torus
1. Il programma `examples/G9/intersection` dà i numeri seguenti, per una scelta di punti casuali e coordinate in unità di $2^{-16}$.

| maglia | triangoli | $\delta$ | maglia: interni | entro $\delta$ da $T$ | risposte diverse | distanza massima di queste |
| --- | --- | --- | --- | --- | --- | --- |
| $12 \times 6$ | 144 | 0.3770 | 3113 | 5536 | 852 | 0.2134 |
| $24 \times 12$ | 576 | 0.0943 | 3743 | 1552 | 208 | 0.0556 |
| $48 \times 24$ | 2304 | 0.0236 | 3933 | 364 | 63 | 0.0125 |

Tutte le risposte possibili stanno in punti vicini a $T$. Se si raddoppiano tutti e due i numeri della maglia, $\delta$ si divide per $4$ e la distanza massima cala di un fattore quasi uguale.

2. Sia $f(u, v) = ((2 + \cos v)\cos u, (2 + \cos v)\sin u, \sin v)$ la parametrizzazione con gli angoli, e sia $f_M$ l'applicazione che è affine su ogni triangolo nel piano $(u, v)$ e coincide con $f$ nei vertici. I rettangoli hanno lati $h = 2\pi/n$ e $l = 2\pi/k$. Affermiamo che
$$ |f_M - f| \leq \delta = \tfrac18 (3h^2 + 2hl + l^2) . $$
Le derivate seconde soddisfano $|f_{uu}| \leq 3$, $|f_{uv}| \leq 1$ e $|f_{vv}| \leq 1$. Sia $\mathbf{q} = \sum \lambda_i \mathbf{q}_i$ un punto di un triangolo con vertici $\mathbf{q}_i$ e $\lambda_i \geq 0$, $\sum \lambda_i = 1$. Sia $\mathbf{q}_i - \mathbf{q} = (\xi_i, \eta_i)$. La formula di Taylor in $\mathbf{q}$ dà $f(\mathbf{q}_i)$ con un errore al massimo di $\frac12 (3\xi_i^2 + 2|\xi_i\eta_i| + \eta_i^2)$. I termini lineari si cancellano nella somma pesata con i $\lambda_i$. Le prime coordinate dei $\mathbf{q}_i$ assumono due valori alla distanza $h$, quindi $\sum \lambda_i \xi_i^2 = \lambda(1 - \lambda)h^2 \leq h^2/4$ per un opportuno $\lambda$. Allo stesso modo $\sum \lambda_i\eta_i^2 \leq l^2/4$, e la disuguaglianza di Cauchy e Schwarz dà $\sum \lambda_i|\xi_i\eta_i| \leq hl/4$. Questo dimostra l'enunciato. Il programma arrotonda i vertici a unità di $2^{-16}$, il che aggiunge meno di $2^{-16}$ a $\delta$.

Sia la distanza da $\mathbf{y}$ a $T$ maggiore di $\delta$. Allora nessun segmento da $f(u, v)$ a $f_M(u, v)$ contiene $\mathbf{y}$. Quindi $f$ e $f_M$ sono omotope in $\mathbb{R}^3 \setminus \{\mathbf{y}\}$, e $W_2(f, \mathbf{y}) = W_2(f_M, \mathbf{y})$. Il secondo numero è la risposta del test del raggio, per la @prop:mint-mesh. Il primo è $1$ dentro $T$ e $0$ fuori. Per i punti esterni si considera la componente non limitata del complementare. Da un punto interno con $\sqrt{x^2 + y^2} = 2$, $z = 0$ il raggio verticale incontra $T$ una volta e in modo trasversale, e l'interno è connesso. Quindi le due risposte coincidono in $\mathbf{y}$.
:::

::: solution exr:mint-diagonal-euler
*Il numero come conteggio di zeri.* Il fibrato normale di $\Delta$ in $M \times M$ è isomorfo a $TM$: l'applicazione $(u, w) \mapsto w - u$ da $T_pM \oplus T_pM$ su $T_pM$ ha nucleo $T_{(p,p)}\Delta$. Per il @lem:mint-sections $\Delta \cdot \Delta$ è il numero $I_2(s, B_0)$ per ogni campo vettoriale continuo $s$ su $M$.

*Dimensione 1.* Ogni componente di $M$ è una circonferenza e ammette un campo vettoriale privo di zeri. Quindi $\Delta \cdot \Delta = 0$ e $\chi(M) = 0$.

*Zeri isolati.* Sia $\dim M = 2$ e sia $s$ un campo vettoriale continuo con un numero finito di zeri. In una carta intorno a uno zero $p$ il campo è un'applicazione continua $s \colon D \to \mathbb{R}^2$ su un disco chiuso $D$, con $p$ come unico zero. Sia $D' \subset D$ un disco più piccolo intorno a $p$ e sia $m > 0$ il minimo di $|s|$ all'esterno dell'interno di $D'$. Esiste una funzione liscia $g \colon D \to \mathbb{R}^2$ con $|g - s| < m$ tale che $\mathbf{0}$ sia un valore regolare: approssima $s$ e sottrai un piccolo valore regolare. Sia $\rho$ una funzione continua che vale $1$ su $D'$ e $0$ vicino a $\partial D$. Sostituisci $s$ in $D$ con $s + \rho(g - s)$. Questa non ha zeri all'esterno di $D'$, poiché lì $|g - s| < m \leq |s|$. In $D'$ coincide con $g$ e ha solo zeri non degeneri. Per la parte 3 della @prop:mint-winding il loro numero è congruente a $W_2(g|_{\partial D'}, \mathbf{0}) = W_2(s|_{\partial D'}, \mathbf{0})$. Questo è il grado di $s/|s|$ su $\partial D'$, e anche su ogni circonferenza più piccola intorno a $p$. Quindi $\Delta \cdot \Delta$ è la somma di questi gradi su tutti gli zeri di $s$.

*Il campo.* Per il @thm:pou-triangulation $M$ ammette una triangolazione liscia, con $V$ vertici, $E$ spigoli e $F$ triangoli. Sia $\sigma = b_0^2 + b_1^2 + b_2^2$ e $\dot b_i = b_i(b_i - \sigma)$. La somma dei $\dot b_i$ è $\sigma - \sigma = 0$, quindi si tratta di un campo vettoriale sul triangolo. Sul lato $b_2 = 0$ si ha $\dot b_2 = 0$, quindi il campo è tangente al lato e dipende solo da $b_0$ e $b_1$. Perciò i campi di due triangoli coincidono sul loro spigolo comune e definiscono un campo vettoriale continuo $s$ su $M$. In uno zero tutte le coordinate $b_i$ diverse da $0$ sono uguali a $\sigma$. Gli zeri sono quindi i vertici, i punti medi degli spigoli e i centri dei triangoli.

*Centri.* In corrispondenza di $b_i = \frac13$ la derivata di $\dot b_i$ è $\delta b_i (b_i - \sigma) + b_i(\delta b_i - 2 \sum_j b_j \delta b_j) = \frac13 \delta b_i$, poiché $\sum_j \delta b_j = 0$. Questa è invertibile, quindi il grado è $1$.

*Vertici.* Vicino a $b_0 = 1$ si ha $\dot b_1 = -b_1 + \dots$ e $\dot b_2 = -b_2 + \dots$, a meno di termini di ordine superiore. In una carta di $M$ attorno al vertice $\mathbf{0}$, ogni triangolo nel vertice è l'immagine di un triangolo piatto con un'applicazione con differenziale iniettivo. Quindi in ogni triangolo $s(\mathbf{x}) = -\mathbf{x} + o(|\mathbf{x}|)$. Su una circonferenza piccola $s$ non è mai un multiplo positivo di $\mathbf{x}$. Perciò $s/|s|$ è omotopa all'applicazione antipodale e ha grado $1$.

*Punti medi.* Sia $b_2 = 0$ e $b_0 = b_1 = \frac12$. Con $d = b_0 - b_1$ la parte lineare è $\dot d = \frac12 d$ e $\dot b_2 = -\frac12 b_2$. Prendi una carta di $M$ in cui il lato è l'asse $x$ e il punto medio è $\mathbf{0}$. Nel semipiano superiore la parte lineare ha l'autovettore $\mathbf{e}_1$ con autovalore $\frac12$ e un autovettore $\mathbf{u}$ nel semipiano superiore aperto con autovalore $-\frac12$. Quindi questa applicazione lineare $L$ manda il semipiano superiore aperto nel semipiano inferiore aperto. Ogni direzione nel semipiano inferiore proviene da esattamente una direzione nel semipiano superiore. Allo stesso modo il semipiano inferiore viene mandato nel semipiano superiore. Tutte e due le applicazioni lineari coincidono sull'asse $x$. Quindi su una piccola circonferenza la direzione di $L$ assume ogni valore non sull'asse $x$ esattamente una volta, ed è regolare lì. Il grado è $1$. I termini di ordine superiore non lo cambiano su una piccola circonferenza, poiché $|L(\mathbf{x})| \geq c|\mathbf{x}|$ per un opportuno $c > 0$.

Quindi $\Delta \cdot \Delta \equiv V + E + F \equiv V - E + F = \chi(M) \pmod 2$. La dimostrazione non ha usato un'orientazione e vale per superfici con più componenti.
:::

::: solution exr:mint-projective-boundary
Sia $n$ pari e supponi che $W$ sia una varietà compatta con $\partial W = \mathbb{R}P^n$. La sua dimensione è $n + 1$. Sia $D$ l'unione di due copie $W_1$ e $W_2$ di $W$, incollate lungo il bordo con l'identità.

*$D$ è una varietà chiusa.* Sia $\varphi$ una carta di $W$ vicino a un punto di bordo, a valori nel semispazio $x_1 \geq 0$. Usa $\varphi$ su $W_1$ e $\varphi$ seguita da $x_1 \mapsto -x_1$ su $W_2$. Le due applicazioni coincidono sul bordo e insieme costituiscono un omeomorfismo su un sottoinsieme aperto di $\mathbb{R}^{n+1}$. Quindi $D$ è una varietà topologica compatta senza bordo.

*La caratteristica di Eulero di $D$.* Il bordo ha un collare in $W$, un intorno aperto omeomorfo a $\partial W \times [0, 1)$. Per ottenerlo, usa una partizione dell'unità per costruire un campo vettoriale su $W$ che punta verso l'interno lungo $\partial W$. Muoviti lungo di esso a partire dai punti del compatto $\partial W$ per un breve intervallo di tempo. Così $W_1$, $W_2$ e $W_1 \cap W_2 = \partial W$ sono retratti per deformazione di insiemi aperti come nella parte 2 del @thm:exc-mayer-vietoris. I gruppi $H_k(W; \mathbb{Z}/2)$ sono finiti, perché la piega di $D$ su $W_1$ è una retrazione, quindi sono addendi dei gruppi finiti $H_k(D; \mathbb{Z}/2)$. La somma alternata delle dimensioni nella successione esatta di Mayer-Vietoris è $0$, quindi
$$ \chi(D) = 2\chi(W) - \chi(\mathbb{R}P^n) . $$
Ora $D$ è una varietà chiusa di dimensione dispari $n + 1$, quindi $\chi(D) = 0$ per la @prop:pdual-odd-euler. Perciò $\chi(\mathbb{R}P^n)$ è pari. Ma $\mathbb{R}P^n$ ha una cella in ogni dimensione $0, \dots, n$ (@prop:cell-rpn), quindi $\chi(\mathbb{R}P^n) = 1$ per $n$ pari. Questa è una contraddizione.

*$n = 1$ e $n = 3$.* $\mathbb{R}P^1$ è una circonferenza, il bordo di $D^2$. Anche $\mathbb{R}P^3$ è un bordo. È diffeomorfo al gruppo $SO(3)$, che è l'insieme dei versori tangenti di $S^2$: una rotazione con colonne $\mathbf{a}, \mathbf{b}, \mathbf{c}$ corrisponde al vettore $\mathbf{b}$ nel punto $\mathbf{a}$. Quindi è il bordo della varietà compatta di tutti i vettori tangenti a $S^2$ di lunghezza al più $1$.
:::

::: solution exr:mint-odd-polynomial
1. Sia $q(x) = a_d x^d + \dots + a_0$ con $d$ dispari e $a_d \neq 0$. Poni $p(x, z) = z^d q(x/z) = a_d x^d + a_{d-1}x^{d-1}z + \dots + a_0 z^d$, un polinomio omogeneo di grado $d$ in due variabili. Supponi che $q$ non abbia radici reali. Allora $p$ non ha zeri in $\mathbb{R}P^1$: per $z \neq 0$ si ha $p(x, z) = z^d q(x/z) \neq 0$, e $p(x, 0) = a_d x^d \neq 0$ per $x \neq 0$. Quindi la condizione della @prop:mint-bezout è soddisfatta, poiché non c'è alcuno zero comune da verificare. La proposizione afferma che il numero $0$ di zeri è congruo a $d$, ma $d$ è dispari.

2. Sia $p_i(x_1, \dots, x_n, z) = z^{d_i} q_i(x_1/z, \dots, x_n/z)$. Per $z = 0$ questa è la parte omogenea di grado massimo di $q_i$. Per ipotesi queste parti non hanno uno zero comune diverso da $\mathbf{0}$, quindi $p_1, \dots, p_n$ non hanno uno zero comune in $\mathbb{R}P^n$ con $z = 0$. Se $q_1, \dots, q_n$ non avessero uno zero comune in $\mathbb{R}^n$, allora $p_1, \dots, p_n$ non ne avrebbero nessuno in $\mathbb{R}P^n$. Per la @prop:mint-bezout allora $0 \equiv d_1 \cdots d_n$, ma questo prodotto è dispari.

3. Per $n = 2$ prendi $q_1 = x$ e $q_2 = x + 1$. I gradi sono $1$ e non esiste uno zero comune. Le parti di grado massimo sono tutte e due $x$, con lo zero comune $(0, 1)$. Le due rette sono parallele e si incontrano all'infinito.
:::

::: solution exr:mint-lusternik
1. Dimostriamo l'enunciato per $S^n$, con $n \geq 1$: se $S^n = F_1 \cup \dots \cup F_{n+1}$ con insiemi chiusi, allora un certo $F_i$ contiene due punti antipodali. Se $F_i = \emptyset$, poni $d_i = 1$, e altrimenti sia $d_i(\mathbf{x})$ la distanza da $\mathbf{x}$ a $F_i$. Le funzioni $d_i$ sono continue, e $d_i(\mathbf{x}) = 0$ esattamente quando $\mathbf{x} \in F_i$, poiché $F_i$ è chiuso. Le $n$ funzioni $d_i(\mathbf{x}) - d_i(-\mathbf{x})$, $i = 1, \dots, n$, sono dispari. Per il @cor:mint-common-zero esiste un $\mathbf{x}$ tale che $d_i(\mathbf{x}) = d_i(-\mathbf{x})$ per $i \leq n$. Se uno di questi numeri è $0$, allora $\mathbf{x}$ e $-\mathbf{x}$ appartengono tutti e due a $F_i$. Se nessuno è $0$, né $\mathbf{x}$ né $-\mathbf{x}$ sta in $F_1 \cup \dots \cup F_n$. Quindi tutti e due stanno in $F_{n+1}$. Per $n = 2$ questo è l'enunciato per tre insiemi.

2. Prendi un tetraedro regolare con centro $\mathbf{0}$ e proietta le sue quattro facce chiuse da $\mathbf{0}$ a $S^2$. Le immagini sono chiuse e coprono $S^2$. Una faccia sta in un piano $\mathbf{a} \cdot \mathbf{x} = c$ con $c > 0$, quindi la sua proiezione sta nell'emisfero aperto $\mathbf{a} \cdot \mathbf{x} > 0$, che non contiene due punti antipodali.
:::

::: solution exr:mint-necklace
*Si taglia attraverso le perline.* Supponi che la collana abbia $N$ perline. La perla $k$ è l'intervallo $[k - 1, k]$ e $C_i \subset [0, N]$ è l'unione delle perline di colore $i$, di lunghezza $a_i$, un numero pari. Per $\mathbf{x} = (x_0, \dots, x_m) \in S^m$ dividi $[0, N]$ da sinistra a destra negli intervalli $I_0, \dots, I_m$ di lunghezze $N x_0^2, \dots, N x_m^2$. Il primo ladro prende $I_j$ se $x_j > 0$, il secondo se $x_j < 0$. Sia
$$ f_i(\mathbf{x}) = \sum_{j = 0}^{m} \operatorname{sign}(x_j) \, |I_j \cap C_i| , \qquad i = 1, \dots, m , $$
dove $|\cdot|$ è la lunghezza e $\operatorname{sign}(0) = 0$. Gli estremi di $I_j$ dipendono in modo continuo da $\mathbf{x}$, quindi $|I_j \cap C_i|$ è continuo. Tende a $0$ se $x_j \to 0$, quindi anche $f_i$ è continuo. Il punto $-\mathbf{x}$ dà gli stessi intervalli con i proprietari scambiati, quindi $f_i$ è dispari. Per il @cor:mint-common-zero esiste un $\mathbf{x}$ con $f_1 = \dots = f_m = 0$. Così tutti e due i ladri ottengono la lunghezza $a_i/2$ di ogni colore, con al più $m$ tagli.

*Tagli tra le perline.* Considera tutte le divisioni eque con al più $m$ tagli, dove un taglio è un punto in cui il proprietario cambia. Scegline una con il minor numero di tagli dentro le perline. Supponi che questo numero non sia $0$, e sia $t$ un taglio dentro una perlina di colore $i$. Il primo ladro ha la lunghezza intera $a_i/2$ di questo colore. Le perline di colore $i$ senza un taglio interno danno un intero. Se $t$ fosse l'unico taglio dentro una perlina di colore $i$, quella perlina darebbe una lunghezza che non è un intero. Quindi esiste un secondo taglio $t'$ dentro una perlina di colore $i$, forse la stessa perlina.

Sposta $t$ verso destra con velocità $1$ e sposta $t'$ con velocità $1$ nella direzione per cui la lunghezza del colore $i$ del primo ladro resta costante. Gli altri colori non cambiano finché tutti e due i tagli restano all'interno dei loro grani. Fermati quando uno dei due tagli raggiunge un'estremità del suo grano, oppure quando incontra un altro taglio. Nel primo caso ci sono meno tagli dentro i grani. Nel secondo caso l'intervallo tra i due tagli è scomparso e i suoi vicini appartengono allo stesso proprietario. Quindi spariscono due tagli e di nuovo ci sono meno tagli dentro i grani. La divisione resta equa. Questo contraddice la scelta fatta. Quindi tutti i tagli si trovano tra i grani.
:::
