---
title: Soluzioni
source: content/G1-topology/03-subspaces-products-quotients/solutions.md
source_hash: "d15072e9"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:spq-subspaces
1. Ogni punto $1/n$ è aperto in $A$, come traccia di un piccolo intervallo attorno a questo punto. Un insieme aperto di $A$ che contiene $0$ contiene tutti gli $1/n$ da un certo $n$ in poi. Quindi gli insiemi aperti di $A$ sono gli insiemi che non contengono $0$, e gli insiemi che contengono $0$ e tutti tranne un numero finito di punti $1/n$.
2. Le tracce di $\varnothing$ e $X$ sono $\varnothing$ e $A$, quindi $A$ ha la topologia indiscreta.
3. Non è aperto: ogni intorno aperto di $1$ contiene razionali in $(1, 2)$. È chiuso, come traccia $A \cap [0, 1]$ di un insieme chiuso.
:::

::: answer chk:spq-products
1. Gli aperti della base sono i prodotti $U \times V$ con $U, V \in \{ \varnothing, \{ 1 \}, S \}$. Oltre a $\varnothing$ e $S \times S$, sono $\{ (1, 1) \}$, $\{ 1 \} \times S$ e $S \times \{ 1 \}$.
2. La topologia prodotto di $\mathbb{R} \times \mathbb{R}$ è la topologia metrica del piano, e $|(x + y) - (x' + y')| \le |x - x'| + |y - y'|$.
3. È aperto nella topologia box, come prodotto di aperti. Non è aperto nella topologia prodotto: ogni aperto della base intorno a $0$ lascia libera qualche coordinata, quindi contiene un punto con quella coordinata uguale a $2$.
:::

::: answer chk:spq-quotients
1. Le controimmagini di $\{ 0 \}$ e $\{ 1 \}$ sono $(-\infty, 0)$ e $[0, \infty)$. Solo il primo è aperto, quindi gli insiemi aperti sono $\varnothing$, $\{ 0 \}$ e $\{ 0, 1 \}$: uno spazio di Sierpiński.
2. La proiezione è una suriezione continua, poiché $Y$ non è vuoto, ed è aperta per la @prop:spq-projection-open. Usa la @prop:spq-closed-surjection.
3. Un intervallo. L'applicazione $t \mapsto \max(0, t - \tfrac12)$ da $[0, 1]$ su $[0, \tfrac12]$ è continua e chiusa, poiché $[0, 1]$ è compatto, e incolla esattamente i punti di $[0, \tfrac12]$.
:::

::: answer chk:spq-gluing
1. Con punti base $0$ e $0$ sì. Manda $t$ nella prima copia a $-t$ e $t$ nella seconda a $t$: questa è una suriezione continua chiusa su $[-1, 1]$ che incolla esattamente i due zeri. Con punti base $1$ e $0$ la somma wedge è $[0, 2]$, che è ancora un intervallo.
2. Due segmenti uniti nel vertice: una copia di $[-1, 1]$, con il vertice in mezzo.
3. L'applicazione quoziente $q$ è aperta, per la dimostrazione della @prop:spq-two-origins, e $X \setminus \{ (0, 1) \}$ è aperto ed è unione di classi. Quindi la sua immagine, il complementare di $\{ 0_1 \}$, è aperto.
:::

::: answer chk:spq-groups
1. La controimmagine di $\mathbb{Z} \setminus \{ 0 \}$ tramite l'addizione è il complementare dell'insieme $\{ (m, -m) \}$. Ogni aperto della base non vuoto $(\mathbb{Z} \setminus F) \times (\mathbb{Z} \setminus F')$, con $F$ e $F'$ finiti, contiene punti $(m, -m)$. Quindi la controimmagine non contiene nessun insieme aperto non vuoto e non è aperta.
2. L'applicazione $x \mapsto |x|$ da $\mathbb{R}$ su $[0, \infty)$ è continua e costante sulle orbite $\{ x, -x \}$, e non incolla nient'altro. Manda intervalli aperti in intervalli aperti di $[0, \infty)$, quindi è aperta ed è un'applicazione quoziente. Usa il @thm:spq-quotient-universal.
3. $U A$ è l'unione degli insiemi $U a$, e $x \mapsto x a$ è un omeomorfismo (@exr:spq-translations).
:::

## Esercizi

::: solution exr:spq-subspace-examples
1. $\{ n \} = \mathbb{Z} \cap (n - \tfrac12, n + \tfrac12)$ è aperto in $\mathbb{Z}$, quindi ogni sottoinsieme è aperto.
2. $\{ 2 \} = A \cap (\tfrac32, \tfrac52)$ e $[0, 1] = A \cap (-1, \tfrac32)$ sono aperti, e ognuno è il complementare dell'altro in $A$. L'insieme $\{ 1 \}$ non è aperto in $A$: ogni intorno aperto di $1$ contiene punti di $[0, 1)$.
:::

::: solution exr:spq-open-subspace
Se $B$ è aperto in $X$, allora $B = B \cap A$ è aperto in $A$. Se $B = U \cap A$ con $U$ aperto in $X$, allora $B$ è un'intersezione di due insiemi aperti di $X$. Per $A = [0, 1]$ in $\mathbb{R}$, l'insieme $B = A$ è aperto in $A$ e non in $\mathbb{R}$.
:::

::: solution exr:spq-three-factors
1. Gli insiemi $U \times V \times W$ con $U$, $V$, $W$ aperti in $X$, $Y$, $Z$.
2. L'applicazione è una biiezione. Manda ogni insieme della base $U \times V \times W$ sull'insieme della base $(U \times V) \times W$ di $(X \times Y) \times Z$, e gli insiemi $(U \times V) \times W$ sono una base del secondo spazio. Quindi l'applicazione e la sua inversa mandano insiemi aperti in insiemi aperti.
:::

::: solution exr:spq-edge-words
1. Il toro e la bottiglia di Klein hanno $V = 1$ e $E = 2$, quindi $V - E + F = 0$. Il piano proiettivo ha $V = 2$ e $E = 2$, quindi $1$. Il nastro di Möbius ha $V = 2$ e $E = 3$, con due lati liberi, quindi $0$.
2. Gli angoli formano tre classi, quindi $V - E + F = 3 - 2 + 1 = 2$. Se chiudi la cerniera $a a^{-1}$ ottieni un cono con $b b^{-1}$ attorno alla base; se chiudi anche questa ottieni una sfera.
:::

::: solution exr:spq-product-closure
Gli aperti della base che contengono $x$ sono tali che ogni intorno aperto di $x$ ne contiene uno, e questo dà la prima affermazione. Sia $x \in \prod_i \overline{A_i}$ e sia $\prod_i U_i$ un aperto della base intorno a $x$. Ogni $U_i$ è un intorno aperto di $x_i \in \overline{A_i}$, quindi incontra $A_i$ in un punto $a_i$, e $(a_i)$ appartiene a $\prod_i U_i \cap \prod_i A_i$. Quindi $x$ è nella chiusura. Se $x \notin \prod_i \overline{A_i}$, allora qualche $x_j \notin \overline{A_j}$, e un aperto $U_j$ intorno a $x_j$ non incontra $A_j$. Allora $p_j^{-1}(U_j)$ è aperto intorno a $x$ e non incontra $\prod_i A_i$.
:::

::: solution exr:spq-subspace-of-subspace
Gli insiemi aperti di $B$ in $A$ sono gli insiemi $(U \cap A) \cap B$ con $U$ aperto in $X$. Poiché $B \subseteq A$, questi sono gli insiemi $U \cap B$, gli insiemi aperti di $B$ in $X$.
:::

::: solution exr:spq-hausdorff-product
1. Se $U$ e $V$ separano $a$ e $b$ in $X$, allora $U \cap A$ e $V \cap A$ li separano in $A$.
2. Se $x \ne y$ in $\prod_i X_i$, allora $x_j \ne y_j$ per qualche $j$. Due aperti disgiunti $U$ e $V$ intorno a $x_j$ e $y_j$ danno gli aperti disgiunti $p_j^{-1}(U)$ e $p_j^{-1}(V)$ intorno a $x$ e $y$.
3. Il punto $(x, y)$ con $x \ne y$ sta fuori dalla chiusura della diagonale esattamente quando qualche insieme della base $U \times V$ che lo contiene non incontra la diagonale, cioè quando $U \cap V = \varnothing$.
:::

::: solution exr:spq-r-mod-q
Sia $V$ un insieme aperto non vuoto di $\mathbb{R}/\mathbb{Q}$. Allora $q^{-1}(V)$ è aperto, non vuoto e unione di classi laterali, quindi contiene un intervallo e tutte le sue traslate per razionali. Ogni numero reale $y$ sta in una di queste traslate, poiché $y - x \in \mathbb{Q}$ per qualche $x$ nell'intervallo, dato che $\mathbb{Q}$ è denso. Quindi $q^{-1}(V) = \mathbb{R}$ e $V$ è tutto lo spazio.
:::

::: solution exr:spq-cone-suspension
1. L'applicazione $(p, t) \mapsto (1 - t) p$ da $S^1 \times [0, 1]$ su $D^2$ è continua e chiusa, poiché il suo dominio è compatto. Manda tutta la circonferenza $S^1 \times \{ 1 \}$ in $0$, ed è iniettiva altrove, poiché $p$ e $1 - t$ sono la direzione e la lunghezza di un punto non nullo. Usa il @thm:spq-quotient-universal.
2. Usa $(p, t) \mapsto (\sqrt{1 - t^2}\, p, t)$ da $S^1 \times [-1, 1]$ su $S^2$. Manda la circonferenza superiore e quella inferiore nei due poli ed è iniettiva altrove.
:::

::: solution exr:spq-translations
1. L'applicazione $x \mapsto x g$ è continua, con inversa continua $x \mapsto x g^{-1}$. L'inversione è continua ed è l'inversa di se stessa.
2. L'applicazione $m(x, y) = x y^{-1}$ è continua, e $m(H \times H) \subseteq H$. Per la @prop:spq-product-closure e l'@exr:tmap-closure-image, $m(\overline{H} \times \overline{H}) = m(\overline{H \times H}) \subseteq \overline{H}$. Quindi $\overline{H}$ è un sottogruppo.
:::

::: solution exr:spq-lean
Mathlib dà la proprietà universale del prodotto come `continuous_pi_iff`, e la continuità dell'applicazione quoziente come `continuous_quot_mk`:

```lean
example {Z : Type*} [TopologicalSpace Z] {ι : Type*} {X : ι → Type*}
    [∀ i, TopologicalSpace (X i)] (f : Z → ∀ i, X i) :
    Continuous f ↔ ∀ i, Continuous fun z => f z i :=
  continuous_pi_iff

example {X : Type*} [TopologicalSpace X] (r : X → X → Prop) :
    Continuous (Quot.mk r : X → Quot r) :=
  continuous_quot_mk
```
:::

::: solution exr:spq-quotient-universal
Ogni $y \in Y$ è $f(x)$ per qualche $x$, poiché $f$ è suriettiva, e $h(y) = g(x)$ non dipende dalla scelta di $x$, poiché $g$ è costante su $f^{-1}(y)$. Questa è l'unica applicazione con $h \circ f = g$. Per $W$ aperto in $Z$, $f^{-1}(h^{-1}(W)) = g^{-1}(W)$ è aperto, quindi $h^{-1}(W)$ è aperto, poiché $f$ è un'applicazione quoziente. Nell'ultima parte, la prima parte, con $g$ e $f$ scambiate, dà un'applicazione continua $k \colon Z \to Y$ con $k \circ g = f$. Allora $k \circ h \circ f = f$ e $h \circ k \circ g = g$, e poiché $f$ e $g$ sono suriettive, $k \circ h$ e $h \circ k$ sono identità.
:::

::: solution exr:spq-box-fails
1. Un aperto della base intorno a un punto $y$ vincola un numero finito di coordinate $n_1, \dots, n_m$ a intervalli aperti. Se ogni successione di coordinate converge, il $k$-esimo punto appartiene a ognuno di questi intervalli per $k$ abbastanza grande, quindi all'aperto della base. Il viceversa vale poiché le proiezioni sono continue. Qui ogni coordinata di $x_k$ è $1/k \to 0$.
2. Il prodotto $\prod_n (-1/n, 1/n)$ non contiene nessun $x_k$, poiché la coordinata $n = k$ di $x_k$ è $1/k$. Se $x_k \to y$ nella topologia box, allora converge a $y$ anche nella topologia prodotto, che è più grossolana, quindi $y = 0$ per la parte 1. Quindi non esiste un limite.
:::

::: solution exr:spq-projective-plane
Sia $P(x) = x x^{T}$, la matrice della proiezione sulla retta per $x$, per $x \in S^2$. È continua, e $P(x) = P(y)$ esattamente quando $y = \pm x$. Quindi $P$ è una suriezione continua chiusa dal compatto $S^2$ sulla sua immagine $M$ nello spazio delle matrici $3 \times 3$, e incolla esattamente le orbite: $\mathbb{R}P^2 \cong M$. Poi sia $s(u, v) = (u, v, \sqrt{1 - u^2 - v^2})$, da $D^2$ sulla semisfera superiore chiusa di $S^2$. Ogni orbita $\{ x, -x \}$ incontra questa semisfera in un punto, o in due punti antipodali dell'equatore. Quindi $P \circ s$ è una suriezione continua chiusa da $D^2$ su $M$ che incolla esattamente le coppie $x \sim -x$ della circonferenza del bordo, e $D^2/{\sim} \cong M$. Dividi la circonferenza del bordo in quattro archi: gli archi antipodali si incollano, e un quadrato con la parola $a b a b$ incolla i suoi lati nello stesso modo.
:::

::: solution exr:spq-closed-subgroup
1. L'applicazione $(x, y) \mapsto x^{-1} y$ è continua e $R$ è la controimmagine dell'insieme chiuso $H$.
2. $q$ è aperta per la @prop:spq-orbit-open, e l'immagine di un aperto della base $U \times V$ tramite $q \times q$ è $q(U) \times q(V)$, che è aperto.
3. Sia $q(x) \ne q(y)$. Allora $(x, y) \notin R$ e poiché $R$ è chiuso, qualche intorno $U \times V$ di $(x, y)$ non incontra $R$. Quindi $q(U) \times q(V)$ non incontra la diagonale di $G/H$, cioè $q(U)$ e $q(V)$ sono disgiunti.
:::

::: solution exr:spq-two-origins
1. Per la @prop:spq-two-origins, $q(\mathbb{R} \times \{ 1 \})$ e $q(\mathbb{R} \times \{ 2 \})$ sono copie aperte di $\mathbb{R}$ che ricoprono $L$. Le immagini degli intervalli con estremi razionali in tutte e due le copie formano una base numerabile, poiché $q$ è aperta.
2. Ogni intorno di $0_1$ incontra ogni intorno di $0_2$, per la @prop:spq-two-origins.
3. Tutte e due le applicazioni sono $q$ composta con le inclusioni continue delle due copie. Se due applicazioni continue $f$ e $g$ in uno spazio di Hausdorff differiscono in un punto $x$, aperti disgiunti intorno a $f(x)$ e $g(x)$ danno un intorno aperto di $x$ su cui $f \ne g$. Quindi l'insieme dove coincidono è chiuso, e se è denso coincidono ovunque.
:::

::: solution exr:spq-tychonoff
1. Questa è la parte 1 dell'@exr:spq-box-fails, con le coordinate indicate da $S$.
2. Le applicazioni $f_k(x) = x^k$ sono continue e convergono punto per punto all'applicazione che è $0$ su $[0, 1)$ e $1$ in $1$, che non è continua.
3. Il prodotto $\prod_n [0, 1/n)$ è aperto nella topologia box e non contiene nessun $f_k$, poiché $f_k(k) = 1/k$; come nell'@exr:spq-box-fails l'unico candidato limite è $0$. Quindi la topologia box non descrive la convergenza punto per punto, mentre per la parte 1 la topologia prodotto lo fa. Questo è il motivo per cui la convergenza punto per punto è chiamata anche convergenza nella topologia prodotto.
:::
