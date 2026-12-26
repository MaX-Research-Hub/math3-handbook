---
title: Soluzioni
source: content/G1-topology/02-maps-and-homeomorphisms/solutions.md
source_hash: "eb7df038"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:tmap-continuity
1. Solo le applicazioni costanti. Se $f(a) \ne f(b)$, un intervallo aperto intorno a $f(b)$ che non contiene $f(a)$ ha controimmagine $\{ b \}$, che non è aperto.
2. Gli insiemi chiusi della topologia cofinita sono gli insiemi finiti e $\mathbb{R}$. Un'applicazione iniettiva ha controimmagine finita per ogni insieme finito, e la controimmagine di $\mathbb{R}$ è $\mathbb{R}$. Quindi è continua per il punto (2) del @thm:tmap-equivalent-forms.
3. Se $f$ è continua in $x$ e $V$ è un intorno di $f(x)$, allora $f^{-1}(V)$ contiene un intorno $U$ di $x$, quindi è un intorno. Viceversa, poni $U = f^{-1}(V)$; allora $f(U) \subseteq V$.
:::

::: answer chk:tmap-building
1. Gli insiemi $(-\infty, 0]$ e $[0, \infty)$ sono chiusi, le applicazioni $x$ e $x^2$ sono continue su questi insiemi, e coincidono in $0$. Usa il @thm:tmap-pasting.
2. Gli insiemi $(a, \infty)$ sono aperti nella topologia usuale, quindi l'identità è continua. La controimmagine di $(0, \infty)$ tramite $x \mapsto -x$ è $(-\infty, 0)$, che non è aperto in $R$.
3. Prendi $A = [0, 1)$ e $B = \mathbb{R} \setminus A$, con l'applicazione $0$ su $A$ e $1$ su $B$. Nessuno dei due insiemi è aperto o chiuso, e l'applicazione incollata ha un salto in $0$ e in $1$.
:::

::: answer chk:tmap-homeomorphisms
1. L'applicazione $t \mapsto t/(1 - t)$, con inversa $s \mapsto s/(1 + s)$.
2. No. L'identità è una biiezione continua, ma la sua inversa non è continua: $\{ 0 \}$ è aperto nella topologia discreta e non in quella usuale.
3. Poiché $f$ è continua, $f(\overline{A}) \subseteq \overline{f(A)}$ per l'@exr:tmap-closure-image. Usato per $f^{-1}$ e per $f(A)$, dà $f^{-1}(\overline{f(A)}) \subseteq \overline{A}$, quindi $\overline{f(A)} \subseteq f(\overline{A})$.
:::

::: answer chk:tmap-open-closed
1. L'esponenziale è un omeomorfismo da $\mathbb{R}$ sull'insieme aperto $(0, \infty)$, quindi manda gli insiemi aperti negli insiemi aperti di $(0, \infty)$, che sono aperti in $\mathbb{R}$. L'insieme chiuso $\mathbb{R}$ va su $(0, \infty)$, che non è chiuso.
2. Ogni sottoinsieme di uno spazio discreto è aperto e chiuso.
3. Se $f$ e $g$ sono aperte e $U$ è aperto, $f(U)$ è aperto, e anche $g(f(U))$ lo è.
:::

::: answer chk:tmap-initial-final
1. Gli insiemi $f^{-1}(V)$ con $V$ aperto in $\mathbb{R}$. Formano già una topologia, poiché le controimmagini commutano con unioni e intersezioni.
2. Le controimmagini di $\{ 0 \}$, $\{ 1 \}$ sono $(-\infty, 0)$ e $[0, \infty)$; solo la prima è aperta. Quindi gli insiemi aperti sono $\varnothing$, $\{ 0 \}$ e $\{ 0, 1 \}$, una copia dello spazio di Sierpiński.
3. La topologia iniziale di una famiglia vuota è la topologia indiscreta, poiché la sottobase vuota genera $\{ \varnothing, X \}$. La topologia finale di una famiglia vuota è la topologia discreta, poiché ogni insieme soddisfa la condizione vuota.
:::

::: answer chk:tmap-sequences
1. Una successione converge a $x$ esattamente quando è uguale a $x$ da un certo punto in poi, poiché $\{ x \}$ è un intorno di $x$. L'immagine di questa è una successione uguale a $f(x)$ da un certo punto in poi, che converge a $f(x)$ in ogni spazio.
2. Per la @prop:tsp-cocountable-sequences le successioni convergenti di $\mathbb{R}_c$ sono uguali al loro limite da un certo punto in poi, quindi basta il ragionamento del punto 1.
:::

## Esercizi

::: solution exr:tmap-finite-maps
1. $f^{-1}(\{ a \}) = \{ b \}$ non è aperto, quindi $f$ non è continua. Per $g$, le controimmagini di $\{ a \}$ e $\{ a, b \}$ sono $\{ a, b \}$ e $X$, quindi $g$ è continua. Per $h$, tutte e due le controimmagini sono $\{ a \}$, quindi $h$ è continua.
2. Un omeomorfismo manda l'insieme aperto non vuoto minimale $\{ a \}$ su se stesso, e l'insieme aperto $\{ a, b \}$ con due punti su se stesso. Quindi fissa $a$, poi $b$, poi $c$.
:::

::: solution exr:tmap-intervals
1. L'applicazione è una biiezione, e tanto l'applicazione quanto la sua inversa $s \mapsto (s - a)/(b - a)$ sono polinomi, quindi funzioni continue.
2. L'inversa è $s \mapsto s/(1 + s)$, e tutte e due le applicazioni sono quozienti di polinomi con denominatori non nulli.
:::

::: solution exr:tmap-identity
L'identità da $(\mathbb{R}, \mathcal{T})$ a $(\mathbb{R}, \mathcal{T}')$ è continua esattamente quando $\mathcal{T}' \subseteq \mathcal{T}$. La topologia cofinita è contenuta nelle altre tre, e ogni topologia è contenuta in quella discreta. Le topologie usuale e conumerabile non sono confrontabili. L'insieme $(0, 1)$ è aperto nella prima e non nella seconda, e gli irrazionali formano un insieme aperto nella seconda e non nella prima. Oltre alle quattro identità di una topologia in se stessa, quelle continue vanno dalla topologia conumerabile, da quella usuale e da quella discreta alla topologia cofinita. Vanno anche dalla topologia discreta a quelle conumerabile e usuale.
:::

::: solution exr:tmap-sierpinski
Gli insiemi aperti di $S$ sono $\varnothing$, $\{ 1 \}$ e $S$, con controimmagini $\varnothing$, $f^{-1}(1)$ e $X$. Quindi $f$ è continua esattamente quando $f^{-1}(1)$ è aperto. Un'applicazione $X \to S$ è determinata dall'insieme dove vale $1$, quindi l'applicazione $U \mapsto \chi_U$ è una biiezione dagli insiemi aperti alle applicazioni continue.
:::

::: solution exr:tmap-pasting-proof
1. Per $F$ chiuso in $Y$, $h^{-1}(F) = \bigcup_{j=1}^{k} f_j^{-1}(F)$, dove $f_j$ è l'applicazione su $A_j$. Come nella dimostrazione del @thm:tmap-pasting, ogni $f_j^{-1}(F)$ è chiuso in $X$, e un'unione finita di insiemi chiusi è chiusa.
2. Per $V$ aperto in $Y$, $h^{-1}(V) = \bigcup_i f_i^{-1}(V)$. L'insieme $f_i^{-1}(V)$ è aperto in $U_i$, quindi è della forma $O \cap U_i$ per un aperto $O$ di $X$, ed è aperto in $X$. Qualsiasi unione di insiemi aperti è aperta.
:::

::: solution exr:tmap-graph-closed
1. Sia $(x, y)$ fuori dal grafico, quindi $y \ne f(x)$. Scegli gli insiemi aperti disgiunti $V \ni y$ e $W \ni f(x)$. Allora $f^{-1}(W) \times V$ è aperto, contiene $(x, y)$ e non incontra il grafico: se $(x', f(x'))$ ci stesse, $f(x')$ starebbe in $W \cap V$. Quindi il complementare del grafico è aperto.
2. Il grafico è $\{ (0, 0), (1, 1) \}$. Ogni insieme della base $U \times V$ che contiene $(1, 0)$ ha $1 \in U$ e $0 \in V$, quindi $V = S$, e contiene $(1, 1)$. Quindi il complementare del grafico non è aperto.
:::

::: solution exr:tmap-closure-image
Sia $f$ continua e $x \in \overline{A}$. Ogni aperto $V \ni f(x)$ ha una controimmagine aperta che contiene $x$, quindi che incontra $A$, e $V$ incontra $f(A)$. Quindi $f(x) \in \overline{f(A)}$. Poi supponi vera la seconda forma e sia $A = f^{-1}(B)$. Allora $f(\overline{A}) \subseteq \overline{f(A)} \subseteq \overline{B}$, quindi $\overline{A} \subseteq f^{-1}(\overline{B})$. Infine supponi vera la terza forma e sia $B$ chiuso. Allora $\overline{f^{-1}(B)} \subseteq f^{-1}(B)$, quindi $f^{-1}(B)$ è chiuso, e $f$ è continua per il @thm:tmap-equivalent-forms.
:::

::: solution exr:tmap-open-closed-examples
1. Non è aperta, poiché $\mathbb{R}$ va su $[0, \infty)$. È chiusa: sia $F$ chiuso e $x_n^2 \to y$ con $x_n \in F$. La successione $(x_n)$ è limitata, quindi una sottosuccessione converge a un certo $x$, che appartiene a $F$, e $y = x^2 \in f(F)$.
2. È aperta, poiché un intervallo aperto di lunghezza minore di $2\pi$ va su un arco aperto, e ogni insieme aperto è unione di intervalli di questo tipo. Non è chiusa: l'insieme $\{ 2\pi n + 1/n : n \ge 1 \}$ è chiuso, poiché non ha punti di accumulazione, e la sua immagine ha il punto di accumulazione $(1, 0)$, che non le appartiene.
3. È aperta, poiché $(a, b) \times (c, d)$ va su $(a + c, b + d)$. Non è chiusa: l'insieme $\{ (x, 1/x - x) : x > 0 \}$ è chiuso, come grafico di un'applicazione continua su $(0, \infty)$ i cui valori tendono a $\infty$ per $x \to 0$, e la sua immagine è $(0, \infty)$.
:::

::: solution exr:tmap-subbasis-order
1. Vale $\{ \max(f, g) > a \} = \{ f > a \} \cup \{ g > a \}$ e $\{ \max(f, g) < b \} = \{ f < b \} \cap \{ g < b \}$, e sono tutti e due aperti. Per il minimo, scambia l'unione con l'intersezione.
2. Se $s = \sup_i f_i$, allora $\{ s > a \} = \bigcup_i \{ f_i > a \}$, che è aperto. Le applicazioni $f_n(x) = \min(1, \max(0, nx))$ sono continue, e il loro estremo superiore è $0$ per $x \le 0$ e $1$ per $x > 0$, che non è continua.
:::

::: solution exr:tmap-lean
Mathlib dimostra la forma con gli insiemi chiusi come `continuous_iff_isClosed`, dà la controimmagine di un insieme chiuso come `IsClosed.preimage`, e dà le composizioni come `Continuous.comp`:

```lean
example {X Y : Type*} [TopologicalSpace X] [TopologicalSpace Y] (f : X → Y) :
    Continuous f ↔ ∀ s : Set Y, IsClosed s → IsClosed (f ⁻¹' s) :=
  continuous_iff_isClosed

example {X Y : Type*} [TopologicalSpace X] [TopologicalSpace Y] {f : X → Y}
    (hf : Continuous f) {s : Set Y} (hs : IsClosed s) : IsClosed (f ⁻¹' s) :=
  hs.preimage hf

example {X Y Z : Type*} [TopologicalSpace X] [TopologicalSpace Y] [TopologicalSpace Z]
    {f : X → Y} {g : Y → Z} (hf : Continuous f) (hg : Continuous g) : Continuous (g ∘ f) :=
  hg.comp hf
```
:::

::: solution exr:tmap-initial-proof
1. Se $g$ è continua, anche le composizioni $f_i \circ g$ lo sono. Viceversa, gli insiemi $f_i^{-1}(V)$ formano una sottobase di $X$, e $g^{-1}(f_i^{-1}(V)) = (f_i \circ g)^{-1}(V)$ è aperto. Per la @prop:tmap-subbasis-test, $g$ è continua.
2. Sia $\mathcal{T}$ la topologia iniziale. L'identità $(X, \mathcal{T}') \to (X, \mathcal{T}')$ è continua, quindi ogni $f_i$ è continua rispetto a $\mathcal{T}'$, e $\mathcal{T} \subseteq \mathcal{T}'$. L'identità $g \colon (X, \mathcal{T}) \to (X, \mathcal{T}')$ soddisfa $f_i \circ g = f_i$, che è continua rispetto a $\mathcal{T}$, quindi $g$ è continua e $\mathcal{T}' \subseteq \mathcal{T}$.
:::

::: solution exr:tmap-cofinite
1. Se $f$ è continua, ogni fibra $f^{-1}(y)$ è chiusa, quindi è finita oppure è tutto $\mathbb{R}$, e nel secondo caso $f$ è costante. Viceversa, un'applicazione costante è continua, e se ogni fibra è finita, la controimmagine di un insieme finito è un'unione finita di insiemi finiti. Ogni fibra di un polinomio non costante ha al più tanti punti quanto è il suo grado.
2. Sia $f(a) \ne f(b)$, e prendi gli intervalli aperti disgiunti $V \ni f(a)$ e $W \ni f(b)$. Allora $f^{-1}(V)$ e $f^{-1}(W)$ sono aperti e non vuoti in $\mathbb{R}_f$, quindi hanno complementari finiti, e si incontrano. Un punto comune ha l'immagine in $V \cap W = \varnothing$, e questo è impossibile.
:::

::: solution exr:tmap-interval-not-homeomorphic
1. Sia $h \colon [0, 1) \to (0, 1)$ un omeomorfismo. Si restringe a un omeomorfismo da $(0, 1)$ su $(0, 1) \setminus \{ h(0) \}$. Il primo insieme è connesso e il secondo non è un intervallo, quindi non è connesso.
2. Se togli uno degli estremi di $[0, 1]$ resta un intervallo, quindi $[0, 1]$ ha due punti che, tolti uno alla volta, lasciano un insieme connesso. In $[0, 1)$ solo $0$ ha questa proprietà. Un omeomorfismo conserva il numero di questi punti.
3. Se togli un punto a $\mathbb{R}$ resta un insieme non connesso. Se lo togli a $\mathbb{R}^2$ resta un insieme in cui due punti qualsiasi sono uniti da un cammino di due segmenti, quindi connesso (@thm:mcon-path-connected).
:::

::: solution exr:tmap-embedding-criterion
1. Se $f$ è aperta e $U$ è aperto in $X$, allora $f(U)$ è aperto in $Y$, quindi $f(U) = f(U) \cap f(X)$ è aperto in $f(X)$. Quindi la biiezione $X \to f(X)$ è aperta, e quindi è un omeomorfismo per la @prop:tmap-open-bijection. Il caso chiuso è analogo.
2. L'inversa di $X \to f(X)$ è la restrizione di $r$ a $f(X)$, che è continua. L'inclusione di $\mathbb{R}$ come asse di $\mathbb{R}^2$, con $r(x, y) = x$, non è aperta, poiché l'asse non è aperto.
:::

::: solution exr:tmap-frechet
1. L'insieme $X$ è chiuso, e $\varnothing$ è chiuso, poiché non contiene successioni. Un'intersezione di insiemi chiusi è chiusa. Siano $A$ e $B$ chiusi, e sia una successione di $A \cup B$ con limite $x$. Infiniti termini stanno in uno dei due insiemi, per esempio in $A$, e formano una sottosuccessione con limite $x$, quindi $x \in A$. Quindi le unioni finite di insiemi chiusi sono chiuse, e i complementari formano una topologia.
2. Sia $F$ chiuso nel codominio, e sia una successione di $f^{-1}(F)$ con limite $x$. Le immagini appartengono a $F$ e hanno limite $f(x)$, quindi $f(x) \in F$. Quindi $f^{-1}(F)$ è chiuso.
3. Una successione convergente è uguale al suo limite da un certo punto in poi, quindi ogni insieme contiene i limiti delle sue successioni convergenti, e ogni insieme è chiuso. Quindi la topologia del punto 1 è discreta, ed è diversa da quella conumerabile da cui venivano i limiti.
:::
