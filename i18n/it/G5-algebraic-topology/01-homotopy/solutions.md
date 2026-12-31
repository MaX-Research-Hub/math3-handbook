---
title: Soluzioni
source: content/G5-algebraic-topology/01-homotopy/solutions.md
source_hash: "2910c6db"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:htpy-examples
1. $H(x, t) = (1 - t) x^2$. È continua, $H_0(x) = x^2$ e $H_1(x) = 0$.
2. Nel toro tutti e quattro gli angoli sono un unico punto, quindi $(1, 0)$, $(0, 1)$ e $(1, 1)$ vengono incollati a $(0, 0)$. Nel piano proiettivo gli angoli formano due classi: $(0, 0)$ viene incollato a $(1, 1)$ e $(1, 0)$ viene incollato a $(0, 1)$.
3. No. L'insieme $q^{-1}(q(0))$ è $\{ 0, 1 \}$, ma $J(0, t) = 0$ e $J(1, t) = 1 - t$, e $q(1 - t) \ne q(0)$ per $0 < t < 1$. Quindi $q \circ J$ non è costante sugli insiemi $q^{-1}(y) \times \{ t \}$.
:::

::: answer chk:htpy-classes
1. Il segmento da $z$ a $-z$ passa per $0$: per $t = 1/2$ l'omotopia rettilinea dà $\tfrac12 z - \tfrac12 z = 0$, che non sta in $S^1$.
2. Un'applicazione da un punto è un punto, e un'omotopia di queste applicazioni è un cammino. Quindi $[\{ * \}, Y]$ è l'insieme delle componenti per archi di $Y$. Ne ha $2$ per $S^0$ e $1$ per $S^1 \vee S^1$.
3. La restrizione di $F$ a $S^1$ è l'applicazione costante $1$, e l'omotopia $F((1 - t) x)$ termina con l'applicazione costante $F(0) = 0$.
:::

::: answer chk:htpy-equivalence
1. Per la @prop:htpy-composition un'equivalenza omotopica $f \colon X \to Y$ induce una biiezione $[\{ * \}, X] \to [\{ * \}, Y]$, $[x] \mapsto [f(x)]$. L'insieme $[\{ * \}, \{ 1 \}]$ ha $1$ elemento, e $[\{ * \}, \mathbb{R} \setminus \{ 0 \}]$ ne ha $2$, uno per ogni semiretta.
2. La cifra 1 è contraibile. Le cifre 0, 6 e 9 hanno lo stesso tipo omotopico della circonferenza. La cifra 8 ha lo stesso tipo omotopico della figura a otto.
3. L'omotopia radiale $H(x, t) = (1 - t) x + t x / |x|$ della @prop:htpy-punctured-space porta la corona circolare in sé, poiché $|H(x, t)| = (1 - t)|x| + t$ sta tra $1$ e $|x|$. Quindi è una retrazione per deformazione sulla circonferenza unitaria, e si applica il @lem:htpy-deformation-equivalence.
:::

::: answer chk:htpy-retraction
1. No: $[0, 1]$ è connesso, e l'immagine di uno spazio connesso con un'applicazione è connessa, ma $\{ 0, 1 \}$ non lo è. Sì per $\mathbb{R} \setminus \{ \tfrac12 \}$: poni $r(x) = 0$ per $x < \tfrac12$ e $r(x) = 1$ per $x > \tfrac12$. È continua, poiché tutte e due le semirette sono aperte.
2. $H((z, s), t) = (z, (1 - t) s)$.
3. Poni $H((x, 1), t) = ((1 - t) x, 1)$ sul tratto orizzontale, e $H$ fissi ogni punto dell'asta. Le due formule coincidono in $(0, 1)$, dove i due tratti si incontrano, quindi $H$ è continua per il lemma di incollaggio. Parte dall'identità, termina nell'asta e la fissa.
:::

::: answer chk:htpy-cylinder
1. $M_{\mathrm{id}}$ è omeomorfo a $X \times I$ (@exr:htpy-cone-cylinder). Per l'inclusione del punto $0$ in $I$, il cilindro di un'applicazione è il segmento $\{ 0 \} \times I$ con il suo estremo $(0, 1)$ incollato al punto $0$ di $I$. Sono due segmenti uniti da un estremo, che è di nuovo un segmento chiuso.
2. I punti $(z, 1)$ con $z^2 = 1$, cioè $(1, 1)$ e $(-1, 1)$.
3. $S(I)$ è omeomorfo al disco chiuso $D^2$: il cono su $I$ è un triangolo, e due triangoli incollati lungo un lato formano un quadrato.
:::

::: answer chk:htpy-extension
1. Per $n = 1$, in $(0, 1)$: $|x| = 0 \le \tfrac12$, quindi $r = (0, 0)$. In $(\tfrac12, 1)$: $|x| = \tfrac12 = 1 - \tfrac12$, e tutte e due le formule danno $(1, 0)$. In $(1, \tfrac12)$: $|x| = 1 \ge \tfrac34$, quindi $r = (1, 2 - \tfrac32) = (1, \tfrac12)$, un punto fisso.
2. Il grafo completo su $5$ vertici ha $E = 10$, quindi $10 - 5 + 1 = 6$ circonferenze. Un ciclo con $n$ vertici ha $E = n$, quindi $1$ circonferenza.
3. Il quoziente $S^1/A$ è di nuovo una circonferenza. Considera $S^1$ come un grafo con gli estremi di $A$ come vertici e $A$ e l'altro arco come lati. Allora $A$ è un sottografo con tutti i vertici, quindi $(S^1, A)$ ha la proprietà del @lem:htpy-graph-hep, e $A$ è contraibile. Per il @thm:htpy-collapse l'applicazione quoziente $S^1 \to S^1/A$ è un'equivalenza omotopica.
:::

::: answer chk:htpy-finite
1. Gli insiemi aperti sono i sottoinsiemi discendenti: $\varnothing$, $\{ a \}$, $\{ b \}$, $\{ a, b \}$, $\{ a, b, c \}$, $\{ a, b, d \}$ e $S$.
2. Sì. Se $m$ è l'elemento massimo, allora $\mathrm{id} \le c_m$, dove $c_m$ è l'applicazione costante in $m$. Quindi $\mathrm{id} \simeq c_m$ per il @lem:htpy-finite-order-homotopy, e lo spazio non è vuoto.
3. I tre lati $01$, $02$ e $12$. Ognuno ha $012$ come unico punto sopra di sé, quindi ognuno è un punto di battuta superiore. Un vertice sta sotto due lati e sotto $012$, e i due lati non hanno un minimo. Il punto $012$ sta sopra sei punti senza massimo.
:::

## Esercizi

::: solution exr:htpy-letters-word
Le lettere T, L, G e Y sono contraibili. Le lettere O (tre volte) e P hanno lo stesso tipo omotopico della circonferenza. Quindi la parola ha due classi: $\{ T, L, G, Y \}$ e $\{ O, P \}$. Le lettere O e P hanno lo stesso tipo omotopico ma non sono omeomorfe. Rimuovendo un punto qualsiasi da O si ottiene uno spazio connesso. Rimuovendo da P il punto dove la coda incontra l'anello si ottengono due pezzi, l'arco aperto dell'anello e la coda. Un omeomorfismo conserva questa proprietà, quindi O e P non sono omeomorfe. Allo stesso modo T e L non sono omeomorfe: un punto di T la divide in tre pezzi, e nessun punto di L lo fa.
:::

::: solution exr:htpy-rn-contract
Poni $H(x, t) = (1 - t) x + t c$. Ogni coordinata di $H$ è un polinomio nelle coordinate di $x$ e in $t$, quindi $H$ è continua. Allora $H_0 = \mathrm{id}$, $H_1$ è l'applicazione costante $c$, e $H(c, t) = (1 - t) c + t c = c$.
:::

::: solution exr:htpy-retract-closed
Sia $r \colon X \to A$ una retrazione e $i \colon A \to X$ l'inclusione. Se $x \in A$, allora $r(x) = x$. Se $r(x) = x$, allora $x \in A$, poiché $r(x) \in A$. Quindi $A = \{ x : r(x) = x \}$. Sia $x \notin A$. Allora $r(x) \ne x$, e poiché $X$ è di Hausdorff esistono insiemi aperti disgiunti $U \ni x$ e $V \ni r(x)$. L'insieme $W = U \cap (i r)^{-1}(V)$ è aperto e contiene $x$. Per $y \in W$ ottieni $y \in U$ e $r(y) \in V$, quindi $r(y) \ne y$ e $y \notin A$. Quindi il complementare di $A$ è aperto.

Per uno spazio che non è di Hausdorff, prendi i due punti $a < b$ con gli insiemi aperti $\varnothing$, $\{ a \}$ e $\{ a, b \}$. L'applicazione costante in $a$ è continua, quindi è una retrazione su $\{ a \}$. Ma $\{ a \}$ non è chiuso, poiché $\{ b \}$ non è aperto.
:::

::: solution exr:htpy-mobius-minus-core
Nel quadrato $[0, 1] \times [-1, 1]$, l'insieme $M \setminus C$ proviene da $U = \{ (s, y) : y \ne 0 \}$. È aperto ed è unione di classi, quindi l'applicazione quoziente ristretta a $U$ è un'applicazione quoziente su $M \setminus C$, come nell'@ex:htpy-punctured-torus. Su $U$ poni
$$ J((s, y), t) = \Big(s, \frac{y}{|y|} \big((1 - t) |y| + t\big)\Big) . $$
Sposta ogni punto lungo il suo segmento verticale verso $y = 1$ o $y = -1$, e fissa i punti con $|y| = 1$. La seconda coordinata è una funzione dispari di $y$, quindi $J((0, y), t)$ viene incollato a $J((1, -y), t)$. Per il @cor:htpy-quotient-homotopy, $J$ induce una retrazione per deformazione di $M \setminus C$ sull'immagine $E$ dei due bordi $y = \pm 1$.

L'incollaggio unisce $(0, 1)$ a $(1, -1)$ e $(0, -1)$ a $(1, 1)$, quindi i due bordi formano una circonferenza. Con $w(u) = (\cos 2 \pi u, \sin 2 \pi u)$, manda $(s, 1)$ in $w(s/2)$ e $(s, -1)$ in $w((s + 1)/2)$. Questo rispetta l'incollaggio, quindi induce una biiezione continua $E \to S^1$, per il @thm:spq-quotient-universal e la versione chiusa dell'argomento sopra. Lo spazio $E$ è compatto e $S^1$ è di Hausdorff, quindi $E \cong S^1$ per il @thm:tcpt-homeomorphism.
:::

::: solution exr:htpy-lean-contractible
Mathlib ha un'istanza, `RealTopologicalVectorSpace.contractibleSpace`, che afferma che ogni spazio vettoriale topologico reale è contraibile. La sua dimostrazione applica `Convex.contractibleSpace` a tutto lo spazio. Lean trova l'istanza per $\mathbb{R}^n$.

```lean
import Mathlib.Analysis.Convex.Contractible
import Mathlib.Analysis.InnerProductSpace.PiL2

example (n : ℕ) : ContractibleSpace (EuclideanSpace ℝ (Fin n)) := by
  infer_instance
```
:::

::: solution exr:htpy-punctured-explicit
Poni
$$ H(x, t) = p + \Bigl( (1 - t) + \frac{t \rho}{|x - p|} \Bigr) (x - p) . $$
Il fattore tra le parentesi grandi è positivo, quindi $H(x, t) \ne p$, e $H$ è continua su $(\mathbb{R}^n \setminus \{ p \}) \times I$, poiché $|x - p| > 0$. Si ha $H_0 = \mathrm{id}$. Il punto $H_1(x) = p + \rho (x - p)/|x - p|$ sta sulla sfera. Se $|x - p| = \rho$, il fattore è $(1 - t) + t = 1$, quindi $H(x, t) = x$ per ogni $t$.
:::

::: solution exr:htpy-into-contractible
Sia $G$ un'omotopia da $\mathrm{id}_Y$ all'applicazione costante in $y_0$. Allora $G(f(x), t)$ è un'omotopia da $f$ all'applicazione costante in $y_0$, quindi $f$ è nullomotopa. Due applicazioni $f, g \colon X \to Y$ sono tutte e due omotope alla stessa applicazione costante, quindi $f \simeq g$ per il @thm:htpy-equivalence-relation. Sì, ogni applicazione $f$ da uno spazio contraibile $X$ è nullomotopa. Se $G$ è un'omotopia da $\mathrm{id}_X$ all'applicazione costante in $x_0$, allora $f(G(x, t))$ è un'omotopia da $f$ all'applicazione costante in $f(x_0)$.
:::

::: solution exr:htpy-contractible-id
Sia $X \simeq \{ * \}$ con $f \colon X \to \{ * \}$ e $g \colon \{ * \} \to X$. Allora $X$ contiene $g(*)$, e $\mathrm{id}_X \simeq g f$, che è l'applicazione costante in $g(*)$. Viceversa, supponi che $X$ non sia vuoto e che $\mathrm{id}_X$ sia omotopa all'applicazione costante $c$ in un punto $x_0$. Poni $f$ l'applicazione al punto e $g(*) = x_0$. Allora $f g = \mathrm{id}$ e $g f = c \simeq \mathrm{id}_X$.

Sia $H$ un'omotopia da $\mathrm{id}_X$ all'applicazione costante in $x_0$. Per ogni $x$, il cammino $t \mapsto H(x, t)$ va da $x$ a $x_0$. Quindi $X$ è connesso per archi.
:::

::: solution exr:htpy-solid-torus
L'omotopia $H((z, w), t) = (z, (1 - t) w)$ resta in $S^1 \times D^2$, fissa ogni punto $(z, 0)$ e termina in $(z, 0)$. Quindi è una retrazione per deformazione su $S^1 \times \{ 0 \}$.

Poni $\Phi((\cos \theta, \sin \theta), (u, v)) = ((2 + u) \cos \theta, (2 + u) \sin \theta, v)$. È continua e ha valori nel toro pieno $T$, poiché il punto ha distanza $2 + u$ dall'asse $z$ e $(2 + u - 2)^2 + v^2 \le 1$. La sua inversa manda $(x, y, z) \in T$ in $((x, y)/r, (r - 2, z))$ con $r = \sqrt{x^2 + y^2} \ge 1$, che è continua. Quindi $\Phi$ è un omeomorfismo.
:::

::: solution exr:htpy-projective-minus-point
Sia $q \colon D^2 \to \mathbb{R}P^2$ l'applicazione quoziente e $U = D^2 \setminus \{ 0 \}$. L'insieme $U$ è aperto in $D^2$ ed è unione di classi, quindi come nell'@ex:htpy-punctured-torus la restrizione di $q$ a $U$ è un'applicazione quoziente su $\mathbb{R}P^2$ meno la classe di $0$. L'omotopia $J(x, t) = (1 - t) x + t x / |x|$ su $U$ fissa ogni punto di $S^1$, quindi $q \circ J$ è costante su ogni classe $\{ x, -x \}$. Per il @cor:htpy-quotient-homotopy essa induce un'omotopia di $q(U)$, che è una retrazione per deformazione su $q(S^1)$.

L'immagine $q(S^1)$ è $S^1$ con $z$ e $-z$ incollati. La circonferenza $S^1$ è chiusa in $D^2$ ed è unione di classi, quindi $q$ ristretta a $S^1$ è un'applicazione quoziente su $q(S^1)$ nello stesso modo. L'applicazione $z \mapsto z^2$ da $S^1$ a se stessa è suriettiva e prende lo stesso valore esattamente su queste coppie. Per il @thm:spq-quotient-universal essa induce una biiezione continua da $q(S^1)$ su $S^1$. Lo spazio $q(S^1)$ è compatto e $S^1$ è di Hausdorff, quindi si tratta di un omeomorfismo (@thm:tcpt-homeomorphism).
:::

::: solution exr:htpy-cone-cylinder
Sia $f$ l'applicazione che manda $X$ nel punto $*$. Lo spazio $M_f$ è $X \times I$ unito a $*$ con ogni $(x, 1)$ incollato a $*$. L'applicazione quoziente $X \times I \to M_f$ è costante su $X \times \{ 1 \}$, quindi induce un'applicazione $\alpha \colon C X \to M_f$ per il @thm:spq-quotient-universal. Nella direzione opposta, l'applicazione quoziente $X \times I \to C X$ e l'applicazione $* \mapsto$ vertice rispettano l'incollaggio, quindi inducono $\beta \colon M_f \to C X$. Tutte e due $\alpha \beta$ e $\beta \alpha$ sono l'identità sulle classi dei punti di $X \times I$ e di $*$, quindi $\alpha$ è un omeomorfismo.

Per $\mathrm{id}_X$, lo spazio $M_{\mathrm{id}}$ è $X \times I$ unito a $X$ con $(x, 1)$ incollato a $x$. L'applicazione $X \times I \to M_{\mathrm{id}}$ è continua. L'applicazione dall'unione disgiunta a $X \times I$ che è l'identità su $X \times I$ e manda $x \in X$ in $(x, 1)$ rispetta l'incollaggio, quindi induce un'applicazione $M_{\mathrm{id}} \to X \times I$. Le due applicazioni sono inverse l'una dell'altra.
:::

::: solution exr:htpy-core-compute
La funzione `ExampleCore` del file di test stampa questa tabella, con gli spazi delle facce e i loro nuclei.

| Complesso | Punti | Nucleo |
|---|---|---|
| un punto | 1 | 1 |
| un lato | 3 | 1 |
| un cammino di 3 vertici | 5 | 1 |
| il bordo di un triangolo | 6 | 6 |
| il triangolo | 7 | 1 |
| il bordo di un quadrato | 8 | 8 |
| due triangoli su un lato | 11 | 1 |
| due bordi di triangolo in un vertice | 11 | 11 |
| il grafo theta, tagliato | 11 | 11 |
| il bordo di un tetraedro | 14 | 14 |

I nuclei formati da un punto appartengono al punto, al lato, al cammino, al triangolo e ai due triangoli su un lato. Questi complessi sono contraibili: i primi tre sono alberi (@lem:htpy-tree), e gli ultimi due si possono disegnare come insiemi convessi nel piano. Gli altri complessi hanno lo stesso tipo omotopico di $S^1$, $S^1 \vee S^1$ e $S^2$ (@prop:htpy-graph-wedge per i grafi), e i loro spazi delle facce sono i nuclei di se stessi, quindi gli spazi delle facce non sono contraibili per il @cor:htpy-core-unique. Il teorema di McCord (@exr:htpy-mccord) spiega perché le due risposte coincidono.
:::

::: solution exr:htpy-mapping-cylinder-proof
Sia $\pi \colon (X \times I) \sqcup Y \to M_f$ l'applicazione quoziente. Definisci $J$ su $((X \times I) \sqcup Y) \times I$ ponendo $J((x, s), t) = \pi(x, (1 - t) s + t)$ e $J(y, t) = \pi(y)$. È continua su ognuna delle due parti. In un punto incollato, $J((x, 1), t) = \pi(x, 1) = \pi(f(x)) = J(f(x), t)$. Quindi $J$ è costante su ogni insieme $(\pi \times \mathrm{id})^{-1}(z, t)$. L'applicazione $\pi \times \mathrm{id}$ è un'applicazione quoziente per il @lem:htpy-quotient-product, quindi $J$ induce un'applicazione continua $H$ su $M_f \times I$ per il @thm:spq-quotient-universal, e $H$ è la formula del teorema.

Allora $H_0 = \mathrm{id}$. Inoltre, $H_1([x, s]) = [x, 1] = f(x)$, quindi $H_1$ manda $M_f$ in $Y$. Infine $H(y, t) = y$ per ogni $y \in Y$ e ogni $t$. Quindi $H$ è una retrazione per deformazione su $Y$, e $M_f \simeq Y$ per il @lem:htpy-deformation-equivalence.
:::

::: solution exr:htpy-disc-hep-proof
La retta per $(0, 2)$ e $(x, t)$ è l'insieme dei punti $(\lambda x, 2 - \lambda (2 - t))$. Incontra la base, dove l'ultima coordinata è $0$, per $\lambda = 2/(2 - t)$, nel punto $(2x/(2 - t), 0)$. Questo punto sta in $D^n$ esattamente quando $|x| \le 1 - t/2$. Per $x \ne 0$ la retta incontra il fianco, dove $|\lambda x| = 1$, per $\lambda = 1/|x|$, nel punto $(x/|x|, 2 - (2 - t)/|x|)$. Queste sono le due formule.

Dove $|x| = 1 - t/2 = (2 - t)/2$, la prima formula dà $(x/|x|, 0)$, e la seconda dà $(x/|x|, 2 - 2) = (x/|x|, 0)$. Quindi coincidono. I due insiemi dei casi sono chiusi, e sul secondo $|x| \ge 1 - t/2 \ge \tfrac12$, quindi la formula è continua. Per il @thm:tmap-pasting, $r$ è continua.

Nel primo caso $r(x, t)$ sta in $D^n \times \{ 0 \}$. Nel secondo caso $|x| \le 1$ dà $(2 - t)/|x| \ge 2 - t \ge 1$, e $|x| \ge (2 - t)/2$ dà $(2 - t)/|x| \le 2$. Quindi l'ultima coordinata sta in $[0, 1]$, e $r(x, t) \in S^{n-1} \times I$. Un punto $(x, 0)$ con $|x| \le 1$ sta nel primo caso, e $r(x, 0) = (x, 0)$. Un punto $(x, t)$ con $|x| = 1$ sta nel secondo caso, e $r(x, t) = (x, 2 - (2 - t)) = (x, t)$. Quindi $r$ è una retrazione.
:::

::: solution exr:htpy-comb
Sia $x_0 \in [0, 1]$. Nella contrazione di $P$ della @sec:htpy-retraction, sostituisci la seconda metà con $H((x, y), t) = ((2 - 2t) x + (2t - 1) x_0, 0)$ per $t \ge \tfrac12$, che sposta la base dentro di sé in $(x_0, 0)$. Le due metà coincidono per $t = \tfrac12$, quindi $H$ è continua per il lemma di incollaggio. Va dall'identità all'applicazione costante in $(x_0, 0)$, e tutte e due le metà fissano $(x_0, 0)$.

Ora poni $0 < y_0 \le 1$, $c = (0, y_0)$, e sia $H$ una retrazione per deformazione di $P$ su $c$. Sia $U$ l'insieme dei punti di $P$ con $y > y_0/2$. È aperto in $P$ e contiene $c$. L'insieme $H^{-1}(U)$ è aperto e contiene $\{ c \} \times I$, quindi per il @thm:tcpt-tube contiene $W \times I$ per un insieme aperto $W \ni c$. Per $n$ grande il punto $q = (1/n, y_0)$ sta in $W$, e il cammino $t \mapsto H(q, t)$ sta in $U$ e va da $q$ a $c$. Ma $U$ è l'unione dei segmenti $\{ 1/m \} \times (y_0/2, 1]$ e $\{ 0 \} \times (y_0/2, 1]$, e il segmento con $x = 1/n$ è aperto e chiuso in $U$. Un cammino in $U$ che vi inizia dentro resta dentro, quindi non può raggiungere $c$. Questa è una contraddizione.
:::

::: solution exr:htpy-triangle-boundary-core
I punti sono i vertici $0$, $1$, $2$ e i lati $01$, $02$, $12$, con un vertice sotto un lato quando è un estremo del lato. Il diagramma di Hasse è un ciclo di sei lati, attraverso $0$, $01$, $1$, $12$, $2$, $02$ e ritorno a $0$, con i vertici in basso e i lati in alto. Ogni vertice sta sotto due lati, che non hanno un minimo, e ogni lato sta sopra due vertici, che non hanno un massimo. Quindi non esiste un punto di battuta, e $X$ è uno spazio finito minimale con $6$ punti. Quindi è il nucleo di se stesso, per definizione di nucleo. Un omeomorfismo è una biiezione, quindi $X$ non è omeomorfo alla circonferenza a quattro punti, e per il @thm:htpy-stong i due spazi hanno tipi omotopici diversi. Lo spazio delle facce del bordo di un quadrato, con $4$ vertici e $4$ lati, è un ciclo di $8$ punti nello stesso modo e non ha punti di battuta.
:::

::: solution exr:htpy-stong
Sia $X$ uno spazio finito minimale connesso con almeno due punti, e sia $x$ un punto minimo. Se $\hat{F}_x$ fosse vuoto, allora $\{ x \} = U_x$ sarebbe aperto, e il suo complementare sarebbe un insieme discendente, quindi anch'esso aperto. Questo non è possibile, poiché $X$ è connesso. Quindi $\hat{F}_x$ non è vuoto, e non ha un minimo, poiché $x$ non è un punto di battuta. Un ordine parziale finito con un solo elemento minimo lo ha come minimo, quindi $\hat{F}_x$ ha due elementi minimi $c \ne d$, non confrontabili tra loro. Il punto $x$ è massimo in $\hat{U}_c$: un punto $z$ con $x < z < c$ starebbe in $\hat{F}_x$ sotto $c$. Poiché $c$ non è un punto di battuta, $\hat{U}_c$ ha un secondo elemento massimo $b \ne x$. Allora $b \ne d$, poiché $b < c$ e $d$ non è confrontabile con $c$. Quindi $x$, $b$, $c$ e $d$ sono quattro punti distinti.

Sia ora $X = \{ x, b, c, d \}$. I punti $x$ e $b$ non sono confrontabili, poiché tutti e due sono massimi in $\hat{U}_c$. L'insieme $\hat{U}_d$ contiene $x$ e non ha un massimo, quindi contiene un altro punto. Questo punto è $b$, poiché $c$ non è confrontabile con $d$. Quindi l'ordine è $x, b < c, d$, senza altre relazioni, e $X$ è la circonferenza a quattro punti.
:::

::: solution exr:htpy-mccord
Gli insiemi aperti di $S$ sono elencati nella risposta al @chk:htpy-finite, e gli insiemi $U_v$ sono $\{ a \}$, $\{ b \}$, $\{ a, b, c \}$ e $\{ a, b, d \}$. La controimmagine $\mu^{-1}(\{ a \})$ è $a$ con gli interni dei lati $ac$ e $ad$, un arco aperto attorno ad $a$. Allo stesso modo $\mu^{-1}(\{ b \})$ è un arco aperto attorno a $b$. La controimmagine di $\{ a, b, c \}$ è $Q \setminus \{ d \}$, e la controimmagine di $\{ a, b, d \}$ è $Q \setminus \{ c \}$. Ogni insieme aperto di $S$ è unione di insiemi $U_v$, quindi la sua controimmagine è aperta, e $\mu$ è continua. Un arco aperto è omeomorfo a un intervallo aperto, e una circonferenza meno un punto è omeomorfa a un intervallo aperto, quindi ogni controimmagine $\mu^{-1}(U_v)$ è contraibile. In generale McCord usa il *complesso ordinato* di uno spazio finito $T_0$, i cui simplessi sono le sue catene, e manda ogni punto nel vertice minimo del simplesso aperto che lo contiene [@mccord1966].
:::
