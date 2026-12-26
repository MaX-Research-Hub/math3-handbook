---
title: Soluzioni
source: content/G1-topology/04-connected-spaces/solutions.md
source_hash: "76f70dac"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:tcon-connected
1. Il primo è discreto e $\{ 0 \}$ è clopen, quindi non è connesso. Il secondo è lo spazio di Sierpiński con i punti rinominati, ed è connesso: il suo unico insieme aperto proprio non vuoto $\{ 0 \}$ non è chiuso.
2. L'insieme $f(X)$ è connesso per il @thm:tcon-image, e i sottoinsiemi connessi di $\mathbb{R}$ sono gli intervalli.
3. Ogni circonferenza è connessa, come immagine continua di $[0, 1]$, e le due circonferenze hanno un punto in comune. Usa il @thm:tcon-union.
:::

::: answer chk:tcon-products
1. Tutti e due i fattori sono connessi, quindi il prodotto è connesso per il @thm:tcon-products.
2. No, quando $X$ non è vuoto. Gli insiemi $X \times \{ a \}$ e $X \times \{ b \}$ formano una separazione.
3. Un aperto della base della topologia prodotto vincola un numero finito di coordinate, e una successione che su queste coincide con un punto dell'aperto ed è $0$ altrove gli appartiene. Nella topologia box l'aperto $\prod_n (1, 2)$ non contiene successioni di questo tipo.
:::

::: answer chk:tcon-components
1. Le componenti sono $[0, 1]$, $(2, 3)$ e $\{ 4 \}$, i più grandi intervalli contenuti nell'insieme.
2. L'insieme $\{ 1, 2 \}$ è clopen e come sottospazio ha per aperti $\varnothing$, $\{ 1 \}$, $\{ 1, 2 \}$, quindi è connesso. Le componenti sono $\{ 1, 2 \}$ e $\{ 3 \}$.
3. Sia $h \colon X \to Y$ un omeomorfismo e $C$ una componente di $X$. Allora $h(C)$ è connesso, quindi appartiene a una componente $D$. L'insieme $h^{-1}(D)$ è connesso e contiene $C$, quindi coincide con $C$, e $h(C) = D$.
:::

::: answer chk:tcon-paths
1. L'applicazione $t \mapsto (\cos 2\pi t, \sin 2\pi t)$ è una suriezione continua da $[0, 1]$ su $S^1$, quindi $S^1$ è connessa per archi per il @thm:tcon-paths.
2. L'unione degli assi è connessa per archi, passando per l'origine. L'unione delle semirette aperte non è connessa: ogni semiretta aperta è la traccia di un semipiano aperto, quindi le due formano una separazione.
3. Un cammino in uno spazio discreto è costante, poiché la sua immagine è connessa e le componenti sono punti.
:::

::: answer chk:tcon-local
1. No. Ogni intorno aperto di $0$ contiene punti $1/n$, e un sottospazio che contiene $0$ e qualche $1/n$ non è connesso, poiché $\{ 1/n \}$ è un suo sottoinsieme clopen.
2. Un sottoinsieme connesso di $\mathbb{Q}$ ha al più un punto, poiché tra due razionali c'è un irrazionale $c$, e gli insiemi sulle due parti di $c$ li separano. Un insieme aperto non vuoto di $\mathbb{Q}$ è infinito, quindi non è connesso.
3. Lo spazio $X$ è aperto in se stesso, quindi le sue componenti sono le sue componenti per archi per il @thm:tcon-open-path-connected. C'è una sola componente, quindi c'è una sola componente per archi.
:::

::: answer chk:tcon-invariants
1. Se togli $0$ a $[0, 1)$, quello che resta è connesso. Se togli un punto qualsiasi a $(0, 1)$ restano due componenti. Un omeomorfismo manderebbe $0$ in un punto che, tolto, lascia una sola componente.
2. La lettera L, un segmento spezzato, ha punti di taglio. La lettera O, una circonferenza, non ne ha.
3. Ogni punto di $\mathbb{R}$ è un punto di taglio, e $0$ non è un punto di taglio di $[0, 1]$.
:::

## Esercizi

::: solution exr:tcon-plane-sets
1. Connesso per archi. Un punto con $x$ razionale sta sulla retta verticale che passa per il punto, e un punto con $y$ razionale sta su quella orizzontale. Queste rette stanno nell'insieme, e ogni retta verticale con $x$ razionale incontra ogni retta orizzontale con $y$ razionale.
2. Non connesso: la retta verticale $x = \sqrt{2}$ lo separa.
3. Non connesso: i due dischi aperti sono disgiunti, aperti e non vuoti.
4. Connesso per archi: il segmento da un punto di uno dei dischi a $(1, 0)$ sta nel disco, tranne l'estremo.
:::

::: solution exr:tcon-q-cantor
1. Per il @chk:tcon-local, i sottoinsiemi connessi di $\mathbb{Q}$ sono punti. Per le quasi-componenti, l'insieme $\mathbb{Q} \cap (-\infty, c)$ con $c$ irrazionale è clopen, quindi per due razionali qualsiasi c'è un insieme clopen che contiene solo il primo.
2. Due punti $x < y$ dell'insieme di Cantor appartengono a intervalli distinti di un certo passo della sua costruzione. I punti dell'insieme di Cantor in uno di questi intervalli formano un insieme clopen.
:::

::: solution exr:tcon-sorgenfrey
L'insieme $[a, b)$ è un aperto della base, e il suo complementare $(-\infty, a) \cup [b, \infty)$ è unione di aperti della base. Per $x < y$, l'insieme $[x, y)$ è clopen e contiene $x$ ma non $y$, quindi nessun insieme connesso contiene tutti e due. La retta non è localmente connessa, poiché ogni intorno aperto di $x$ contiene qualche $[x, y)$, che non è connesso.
:::

::: solution exr:tcon-union-proof
Sia $B_n = A_1 \cup \dots \cup A_n$. Se $B_n$ è connesso, allora $B_n$ e $A_{n + 1}$ sono connessi e hanno intersezione non vuota, quindi $B_{n+1}$ è connesso per il punto 1. Tutti gli insiemi $B_n$ contengono $A_1$. Gli insiemi non sono vuoti, perché ognuno incontra il successivo. Quindi hanno un punto in comune, e il punto 1 mostra che $\bigcup_n B_n$ è connesso.
:::

::: solution exr:tcon-cofinite
1. Due aperti non vuoti hanno complementari finiti, quindi si incontrano, poiché $X$ è infinito. Quindi $X$ non ha separazioni. La topologia indotta su un sottoinsieme infinito è di nuovo la topologia cofinita.
2. L'insieme $\mathbb{N}$ con la topologia cofinita è numerabile e connesso, così come lo spazio di Sierpiński.
:::

::: solution exr:tcon-path-relation
Riflessiva e simmetrica come nel testo. Sia $\alpha$ un cammino da $x$ a $y$ e $\beta$ un cammino da $y$ a $z$. Sia $\gamma(t) = \alpha(2t)$ per $t \le \tfrac12$ e $\gamma(t) = \beta(2t - 1)$ per $t \ge \tfrac12$. Le due formule coincidono in $t = \tfrac12$, dove tutte e due danno $y$. Sono continue sugli insiemi chiusi $[0, \tfrac12]$ e $[\tfrac12, 1]$, quindi $\gamma$ è continua per il @thm:tmap-pasting, e collega $x$ a $z$.
:::

::: solution exr:tcon-interval-square
1. Il punto $\tfrac12$ è un punto di taglio di $[0, 1]$. Il quadrato meno un punto è connesso per archi: due suoi punti sono uniti da un segmento, o da due segmenti attraverso un terzo punto quando il segmento contiene il punto rimosso.
2. Due punti della circonferenza la dividono in due archi aperti, ognuno traccia di un semipiano aperto. Nella curva theta, togli un punto interno a due degli archi. Quello che resta contiene il terzo arco con tutti e due i vertici, e ogni pezzo residuo è unito a un vertice. Quindi la circonferenza non resta connessa qualunque coppia di punti tu tolga, mentre per la curva theta una coppia adatta esiste.
3. La circonferenza meno due punti non è connessa. La sfera meno due punti è connessa per archi, per la proiezione stereografica da uno dei due: è omeomorfa al piano meno un punto.
:::

::: solution exr:tcon-sine-local
1. Sia $N$ l'insieme dei punti della curva a distanza minore di $\tfrac12$ da $(0, 0)$, e sia $V \subseteq N$ aperto con $(0, 0) \in V$. Allora $V$ contiene un punto $(x_0, \sin(1/x_0))$ del grafico. Prendi $c \in (0, x_0)$ con $\sin(1/c) = 1$. L'unico punto della curva sulla retta $x = c$ è $(c, 1)$, che non appartiene a $N$. Quindi i punti di $V$ sulle due parti di questa retta formano una separazione di $V$.
2. Per il @thm:tcon-open-path-connected con $U = X$, ogni componente è aperta. È chiusa per la @prop:tcon-components-partition.
:::

::: solution exr:tcon-lean
Mathlib contiene tutti e due i fatti, come `IsConnected.image` e `isConnected_univ_pi`:

```lean
example {X Y : Type*} [TopologicalSpace X] [TopologicalSpace Y] (s : Set X)
    (hs : IsConnected s) (f : X → Y) (hf : Continuous f) : IsConnected (f '' s) :=
  hs.image f hf.continuousOn

example {ι : Type*} {X : ι → Type*} [∀ i, TopologicalSpace (X i)] (s : ∀ i, Set (X i))
    (hs : ∀ i, IsConnected (s i)) : IsConnected (Set.univ.pi s) :=
  isConnected_univ_pi.mpr hs
```
:::

::: solution exr:tcon-products-proof
1. Ogni proiezione è continua e suriettiva, poiché $X$ non è vuoto. Usa il @thm:tcon-image.
2. Manda $y \in \prod_{i \in F} X_i$ nel punto $x$ con $x_i = y_i$ per $i \in F$ e $x_i = a_i$ altrimenti. Ogni coordinata di questa applicazione è una proiezione o una costante, quindi è continua per il @thm:spq-product-universal. La sua inversa è la restrizione della proiezione sulle coordinate in $F$, quindi è continua anche questa.
3. Scegli $x$ con $x_i \ne a_i$ per infiniti indici $i$. Allora $x \notin D$, ma $x \in \overline{D} = X$.
:::

::: solution exr:tcon-quasi-proof
Le quasi-componenti sono le classi della relazione del testo, quindi formano una partizione di $X$. Ognuna è un'intersezione di insiemi chiusi, quindi è chiusa. Per la parte 2, sia $W$ clopen con $x \in W$. Allora $W \cap C(x)$ è clopen nel connesso $C(x)$ e contiene $x$, quindi coincide con $C(x)$. Quindi $C(x) \subseteq W$ per ogni $W$ di questo tipo, e $C(x) \subseteq Q(x)$.
:::

::: solution exr:tcon-local-quotient
1. Sia $x \in q^{-1}(C)$ e sia $K$ la componente di $x$ in $q^{-1}(W)$. Allora $q(K)$ è connesso, sta in $W$ e contiene $q(x) \in C$, quindi $q(K) \subseteq C$ e $K \subseteq q^{-1}(C)$.
2. Per il punto 1 e il @thm:tcon-open-path-connected per $X$, l'insieme $q^{-1}(C)$ è unione di aperti. Quindi $C$ è aperto, poiché $q$ è un'applicazione quoziente, e $Y$ è localmente connesso per lo stesso teorema.
:::

::: solution exr:tcon-cofinite-paths
I punti sono chiusi nella topologia cofinita, quindi gli insiemi $\gamma^{-1}(n)$ sono chiusi. Sono disgiunti, sono un'infinità numerabile, ricoprono $[0, 1]$, e due non sono vuoti, quelli per $\gamma(0)$ e $\gamma(1)$. L'@exr:mcon-sierpinski mostra che questo non può accadere.
:::

::: solution exr:tcon-compact-quasi
Sia $x \in Q$, e supponi $x \in A$. Ogni punto $y$ del compatto $X \setminus (U \cup V)$ sta fuori da $Q$, quindi un insieme clopen $W_y$ intorno a $x$ non contiene $y$. I complementari degli insiemi $W_y$ ricoprono $X \setminus (U \cup V)$, quindi un numero finito di questi lo ricopre. Sia $W$ l'intersezione dei corrispondenti insiemi $W_y$. Allora $W$ è clopen, contiene $x$, e $W \subseteq U \cup V$. L'insieme $W \cap U$ è aperto, ed è $W \setminus V$, quindi è chiuso. Contiene $x$, quindi $Q \subseteq W \cap U$. Ma $B \subseteq Q$ è contenuto in $V$, che non incontra $U$. Quindi $Q$ è connesso. Contiene $C(x)$ per la @prop:tcon-quasi, ed è un insieme connesso contenente $x$, quindi $Q = C(x)$.
:::

::: solution exr:tcon-sura-bura
1. Un insieme clopen che incontra il connesso $C$ lo contiene, quindi gli insiemi clopen intorno a un punto $x$ di $C$ sono gli insiemi clopen che contengono $C$. La loro intersezione è $Q(x) = C(x) = C$.
2. Come nell'@exr:tcon-compact-quasi con $U$ al posto di $U \cup V$: il compatto $X \setminus U$ è ricoperto dai complementari di un numero finito di insiemi clopen che contengono $C$, e la loro intersezione è $W$.
3. Le componenti sono punti. Per $x$ in un aperto $U$, il punto 2 dà un insieme clopen $W$ con $x \in W \subseteq U$.
:::

::: solution exr:tcon-lennes
1. Se $A = P \cup Q$ con $P$ e $Q$ separati e non vuoti, allora $P = A \setminus \overline{Q}$ e $Q = A \setminus \overline{P}$ sono aperti in $A$, e formano una separazione. Viceversa, sia $(P, Q)$ una separazione di $A$. Allora $P$ è chiuso in $A$, quindi $P = A \cap \overline{P}$, e $Q \cap \overline{P} = \varnothing$. Allo stesso modo $P \cap \overline{Q} = \varnothing$.
2. Gli insiemi chiusi coincidono con le proprie chiusure, quindi se sono disgiunti sono separati. La chiusura $[0, 1]$ di $(0, 1)$ non incontra $(1, 2)$, e la chiusura $[1, 2]$ di $(1, 2)$ non incontra $(0, 1)$. La chiusura di $(1, 2)$ contiene $1 \in (0, 1]$.
:::
