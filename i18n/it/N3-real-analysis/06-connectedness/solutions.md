---
title: Soluzioni
source: content/N3-real-analysis/06-connectedness/solutions.md
source_hash: "a999fb93"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:mcon-connected
1. L'insieme è $(-\infty, -1) \cup (1, \infty)$. Gli insiemi aperti $(-\infty, 0)$ e $(0, \infty)$ lo separano.
2. Gli insiemi aperti $(\tfrac34, 2)$ e $(-\infty, \tfrac34)$ separano $\{ 1/n : n \ge 1 \}$: il primo contiene $1$ e il secondo contiene gli altri punti. Gli stessi due insiemi separano l'insieme con lo $0$ aggiunto, quindi nemmeno quest'ultimo è connesso.
3. No. Sia $A = \{ 0, 2 \}$, $U = (-1, \tfrac32)$ e $V = (\tfrac12, 3)$. Questi insiemi aperti separano $A$, e la loro intersezione è $(\tfrac12, \tfrac32)$, che non contiene punti di $A$.
:::

::: answer chk:mcon-intervals
1. L'insieme $\{ 0 \}$ è un intervallo, quindi è connesso. Gli altri tre non sono intervalli, quindi non sono connessi. Per esempio, $(-\infty, 0)$ e $(0, \infty)$ separano $\mathbb{R} \setminus \mathbb{Q}$.
2. I punti $a$ e $b$ appartengono all'intervallo $I$, quindi $[a, b] \subseteq I$, e $a \le s \le b$.
3. L'intervallo $[0, 1]$ è connesso per il @thm:mcon-intervals, e $0$ sta tra $f(0) = -1$ e $f(1) = 1$.
:::

::: answer chk:mcon-images
1. La parabola è l'immagine di $\mathbb{R}$ tramite $x \mapsto (x, x^2)$, e l'asse è l'immagine tramite $x \mapsto (x, 0)$. Entrambi sono connessi per il @thm:mcon-image, e hanno in comune il punto $(0, 0)$. Quindi l'unione è connessa per la @prop:mcon-unions.
2. L'insieme $(0, 1) \cup (1, 2)$ non è connesso: $(-\infty, 1)$ e $(1, \infty)$ lo separano. L'insieme $(0, 1) \cup [1, 2)$ è connesso. L'insieme $(0, 1]$ è connesso per la @prop:mcon-closure, e condivide il punto $1$ con $[1, 2)$.
3. L'immagine è un sottoinsieme connesso di $\mathbb{R}$, quindi un intervallo. Se contenesse due interi $m < n$, conterrebbe pure $m + \tfrac12$, che non è intero. Quindi l'immagine è un punto.
:::

::: answer chk:mcon-components
1. L'insieme è $\mathbb{R}$ privato dei punti $k\pi$, $k \in \mathbb{Z}$. Le sue componenti sono gli intervalli aperti $(k\pi, (k+1)\pi)$.
2. Le componenti di $\mathbb{Z}$ sono i suoi punti. Le componenti di $\mathbb{R} \setminus \mathbb{Z}$ sono gli intervalli $(k, k + 1)$.
3. Le distanze tra i vicini sono $1$, $2$ e $4$, e sulla retta una catena può usare i punti vicini. Per $\varepsilon = 1.5$ le classi sono $\{ 0, 1 \}$, $\{ 3 \}$ e $\{ 7 \}$. Per $\varepsilon = 2.5$ sono $\{ 0, 1, 3 \}$ e $\{ 7 \}$. Per $\varepsilon = 5$ c'è una sola classe.
:::

::: answer chk:mcon-paths
1. Unisci ogni punto a $(-1, 0)$. Un punto $(x, y)$ con $y > 0$ è collegato da un segmento, tutti i cui punti diversi da $(-1, 0)$ hanno seconda coordinata positiva. Il caso $y < 0$ è analogo. Un punto $(x, 0)$ con $x < 0$ è collegato da un segmento dell'asse negativo.
2. L'insieme $\mathbb{Q}^2$ non è connesso per cammini. Per un cammino $\gamma = (x, y)$ contenuto in esso, l'immagine di $x$ è un intervallo di $\mathbb{R}$ contenuto in $\mathbb{Q}$, quindi è un punto, e lo stesso vale per $y$. Quindi ogni cammino è costante. Il secondo insieme è connesso per cammini. Ognuno dei suoi punti sta su una retta $\{ q \} \times \mathbb{R}$ o $\mathbb{R} \times \{ q \}$ con $q$ razionale. Una retta di questo tipo sta nell'insieme e incontra uno dei due assi, e gli assi si incontrano in $(0, 0)$.
3. L'insieme $\gamma^{-1}(J)$ è chiuso e non vuoto, quindi contiene il suo estremo superiore $t_0$.
:::

::: answer chk:mcon-uses
1. Ogni punto di L tranne i due estremi è un punto di taglio, compreso l'angolo. In E solo il punto in cui il tratto centrale incontra il tratto verticale lascia tre componenti.
2. L'applicazione che manda $t \in (-1, 0)$ in $(0, -t)$ e $t \in [0, 1)$ in $(t, 0)$ è un omeomorfismo da $(-1, 1)$ su $L$, e $(-1, 1)$ è omeomorfo a $(0, 1)$. Dunque $L$ è omeomorfo a $(0, 1)$. Ciascun punto di $L$ è un punto di taglio, mentre $0$ non è un punto di taglio di $[0, 1)$. Perciò $L$ non è omeomorfo a $[0, 1)$, per la @prop:mcon-cut-points.
3. Nessuno dei due. L'applicazione $x \mapsto x/2$ di $(0, 1)$ non ha punti fissi, e nemmeno l'applicazione $x \mapsto x + 1$ di $\mathbb{R}$.
:::

## Esercizi

::: solution exr:mcon-which-connected
1. Non connesso. Sull'iperbole $x^2 = 1 + y^2 \ge 1$, quindi $x \ne 0$, e i semipiani $x > 0$ e $x < 0$ la separano.
2. Connesso. Il disco e il segmento sono connessi per la @sec:mcon-images, e condividono il punto $(1, 0)$.
3. Connesso. L'asse $x$ è connesso e ogni retta $\{ q \} \times \mathbb{R}$ con $q \in \mathbb{Q}$ è connessa e lo interseca. Si applica il punto 2 della @prop:mcon-unions.
4. Connesso. L'insieme è l'unione dei quadranti chiusi $[0, \infty)^2$ e $(-\infty, 0]^2$. Ognuno contiene il segmento tra due suoi punti qualsiasi, quindi è connesso per cammini e connesso. Condividono il punto $(0, 0)$.
5. Non connesso. I semipiani $y > 0$ e $y < 0$ lo separano.
:::

::: solution exr:mcon-components-practice
1. I quattro quadranti aperti. Ogni quadrante $Q$ è connesso, poiché contiene il segmento tra due suoi punti qualsiasi. Ogni $Q$ è aperto, e lo è anche l'unione degli altri tre, quindi $Q$ è aperto e chiuso nell'insieme. Un insieme connesso che incontra $Q$ è contenuto in $Q$. Quindi le componenti sono i quadranti, e sono aperti.
2. Le rette $\{ k \} \times \mathbb{R}$. Ognuna è connessa, e ciascuna è l'intersezione dell'insieme con la striscia aperta $(k - \tfrac12, k + \tfrac12) \times \mathbb{R}$, quindi è aperta e chiusa nell'insieme. Le componenti sono le rette, e sono aperte.
3. I punti singoli, poiché l'insieme è numerabile (@exr:mcon-countable), oppure perché un sottoinsieme connesso di esso è un intervallo. I punti $1/n$ sono isolati, quindi le loro componenti sono aperte. La componente $\{ 0 \}$ non è aperta.
4. L'insieme è aperto in $\mathbb{R}$, quindi per l'@ex:mcon-open-line le sue componenti sono intervalli aperti. Per $x > 0$ la condizione dice $1/x \in (2k\pi, (2k+1)\pi)$ per qualche $k \ge 0$. Questo dà $(1/\pi, \infty)$ e gli intervalli $\big( 1/((2k+1)\pi), 1/(2k\pi) \big)$ per $k \ge 1$. Per $x < 0$ si ottengono gli intervalli $\big( -1/((2j-1)\pi), -1/(2j\pi) \big)$ per $j \ge 1$.
:::

::: solution exr:mcon-annulus-path
1. L'arco $\gamma(t) = \tfrac32 \big( \cos(\pi(1 - t)), \sin(\pi(1 - t)) \big)$ percorre la semicirconferenza superiore di raggio $\tfrac32$.
2. Per $x \in A$, il segmento da $x$ a $\tfrac32 x / \lVert x \rVert$ sta su una semiretta, e i suoi punti hanno norme comprese tra $\lVert x \rVert$ e $\tfrac32$, quindi appartiene ad $A$. Due punti della circonferenza di raggio $\tfrac32$ sono collegati da un arco di essa. Tre cammini di seguito collegano due punti qualsiasi di $A$.
3. Senza il primo segmento, $A$ è l'immagine dell'insieme $(1, 2) \times (0, 2\pi)$ tramite $(r, \theta) \mapsto (r \cos \theta, r \sin \theta)$. Quest'insieme contiene il segmento tra due suoi punti qualsiasi, quindi è connesso, e lo è anche la sua immagine. Senza entrambi i segmenti, i semipiani $y > 0$ e $y < 0$ separano l'insieme, poiché tutti i punti di $A$ sull'asse $x$ sono rimossi.
:::

::: solution exr:mcon-closure-interior
1. Gli insiemi $U$ e $V$ non separano $A$, quindi $A$ sta in uno di essi, diciamo $U$. Allora $A \cap V = \emptyset$, poiché $A \subseteq B$ e nessun punto di $B$ sta in entrambi gli insiemi. Prendiamo $b \in B \cap V$. Poiché $V$ è aperto, una palla intorno a $b$ sta in $V$, e poiché $b \in \overline{A}$, questa palla incontra $A$. Ciò contraddice $A \cap V = \emptyset$.
2. I dischi sono connessi e condividono il punto $(0, 0)$, quindi la loro unione è connessa. Il punto $(0, 0)$ non è interno: i punti $(0, y)$ con $y \ne 0$ distano $\sqrt{1 + y^2} > 1$ da entrambi i centri. Quindi l'interno è l'unione dei due dischi aperti, che sono disgiunti e aperti, e li separano.
3. L'intervallo $[0, 1]$ è connesso, e il suo bordo $\{ 0, 1 \}$ non lo è.
4. Un sottoinsieme connesso di $\mathbb{R}$ è un intervallo. L'interno di un intervallo con estremi $a < b$ è $(a, b)$, con la convenzione per gli estremi infiniti, e l'interno di un punto è vuoto. Entrambi sono connessi.
:::

::: solution exr:mcon-countable
1. La funzione $f$ è continua, quindi $f(X)$ è connesso per il @thm:mcon-image, ed è un intervallo per il @thm:mcon-intervals. Contiene $f(p) = 0$ e $f(q) = d(p, q)$, quindi contiene $[0, d(p, q)]$.
2. Un insieme numerabile ha immagine numerabile, e $[0, d(p, q)]$ non è numerabile.
3. Una componente con due punti sarebbe uno spazio connesso numerabile con due punti.
:::

::: solution exr:mcon-sphere
1. L'applicazione è continua, e fissa ogni punto di $S$, quindi manda $\mathbb{R}^n \setminus \{ 0 \}$ su $S$. Per $n \ge 2$ lo spazio $\mathbb{R}^n \setminus \{ 0 \}$ è connesso per l'@ex:mcon-line-plane, quindi $S$ è connessa per il @thm:mcon-image.
2. Su $S \setminus \{ N \}$ si ha $x_n < 1$, quindi $\sigma$ è continua. Sia $\tau(u)$ l'applicazione data. Un breve calcolo dà $\lVert \tau(u) \rVert = 1$, e l'ultima coordinata di $\tau(u)$ è minore di $1$. Allora $\sigma(\tau(u)) = u$, poiché $1 - (\lVert u \rVert^2 - 1)/(\lVert u \rVert^2 + 1) = 2/(\lVert u \rVert^2 + 1)$. Viceversa, per $x \in S \setminus \{ N \}$ e $u = \sigma(x)$, la relazione $\sum_{i < n} x_i^2 = 1 - x_n^2$ dà $\lVert u \rVert^2 + 1 = 2/(1 - x_n)$. Da ciò segue $\tau(u) = x$. Entrambe le applicazioni sono continue.
3. Un'applicazione ortogonale di $\mathbb{R}^n$ che manda $p$ in $N$ porta $S$ su $S$ ed è un'isometria. Quindi $S \setminus \{ p \}$ è omeomorfo a $S \setminus \{ N \}$ e a $\mathbb{R}^{n-1}$, che è connesso. Quindi $S$ non ha punti di taglio. Per $n \ge 3$, lo spazio $\mathbb{R}^{n-1}$ non ha punti di taglio per l'@ex:mcon-line-plane, mentre ogni punto di $\mathbb{R}$ è un punto di taglio.
:::

::: solution exr:mcon-product
1. L'applicazione $x \mapsto (x, y)$ è un'isometria da $X$ su $X \times \{ y \}$, poiché $d_1((x, y), (x', y)) = d(x, x')$. Quindi $X \times \{ y \}$ è connesso per il @thm:mcon-image, e lo stesso vale per $\{ x \} \times Y$.
2. Le due parti di $T_x$ sono connesse e condividono il punto $(x, y_0)$, quindi $T_x$ è connesso. Se $X$ o $Y$ è vuoto, non c'è nulla da dimostrare. Altrimenti fissa $x_0 \in X$. Ogni $T_x$ contiene $(x_0, y_0)$, e $(x, y) \in T_x$. Quindi $X \times Y$ è un'unione di insiemi connessi con un punto in comune.
3. L'applicazione $(x, y) \mapsto x$ è lipschitziana con costante $1$, e manda $X \times Y$ su $X$ quando $Y$ non è vuoto. Quindi $X$ è connesso, e nello stesso modo $Y$ lo è.
4. Per il punto 2 e per induzione, $\mathbb{R}^n = \mathbb{R}^{n-1} \times \mathbb{R}$ è connesso rispetto alla metrica del prodotto $d_1$. Poiché $d_2 \le d_1 \le \sqrt{n}\, d_2$, l'identità è un omeomorfismo tra le due metriche, e la connessione è una proprietà topologica.
:::

::: solution exr:mcon-discrete-values
1. Per ogni valore $c$, l'insieme $f^{-1}(\{ c \})$ contiene una palla intorno a ciascuno dei suoi punti, quindi è aperto. Il suo complementare è l'unione degli insiemi $f^{-1}(\{ c' \})$ con $c' \ne c$, quindi è anch'esso aperto. Per $c = f(x_0)$ l'insieme non è vuoto, quindi è $X$ per la @prop:mcon-two-values.
2. La funzione $h = f/g$ è continua e $h^2 = 1$, quindi assume valori in $\{ -1, 1 \}$. Un'applicazione continua da $X$ a un insieme di due punti è costante, per la @prop:mcon-two-values. Quindi $h = 1$ oppure $h = -1$.
3. Prendi $f(x) = x$ e $g(x) = \lvert x \rvert$.
:::

::: solution exr:mcon-lean
Nel secondo enunciato $a$ e $b$ sono punti dello spazio, e l'affermazione dice che ogni valore tra $f(a)$ e $f(b)$ è un valore di $f$.

```lean
example (a b : ℝ) (f : ℝ → ℝ) (hf : Continuous f) :
    IsPreconnected (f '' Set.Icc a b) :=
  isPreconnected_Icc.image f hf.continuousOn

example {X : Type*} [TopologicalSpace X] [PreconnectedSpace X] (a b : X) {f : X → ℝ}
    (hf : Continuous f) : Set.Icc (f a) (f b) ⊆ Set.range f :=
  intermediate_value_univ a b hf

example {X : Type*} [TopologicalSpace X] {s : Set X} (h : IsPathConnected s) :
    IsConnected s :=
  h.isConnected
```
:::

::: solution exr:mcon-comb
1. La base e ogni dente sono segmenti, quindi sono connessi per cammini. Un punto di un dente è collegato alla base lungo il dente stesso, quindi due punti qualsiasi di $K$ sono collegati da un cammino che scende lungo un dente, percorre la base e risale un altro dente. Il punto $(0, 1)$ è limite dei punti $(1/n, 1)$ di $K$, quindi $K \subseteq C \subseteq \overline{K}$, e $C$ è connesso per la @prop:mcon-closure.
2. L'insieme $T$ è la controimmagine dell'insieme chiuso $\{ (0, 1) \}$ tramite l'applicazione continua $\gamma$.
3. I punti di $C$ nella palla $B$ di raggio $\tfrac12$ intorno a $(0, 1)$ sono $(0, 1)$ e i punti $(1/n, y)$ con $y > \tfrac12$, poiché la base dista almeno $1$. Quindi sull'intervallo $(t_0 - \delta, t_0 + \delta) \cap [0, 1]$ la prima coordinata di $\gamma$ assume valori in $\{ 0 \} \cup \{ 1/n : n \ge 1 \}$. Questo insieme è numerabile, quindi è totalmente disconnesso per l'@exr:mcon-countable. Per la @prop:mcon-constant la prima coordinata è costante lì, e vale $0$. L'unico punto di $C \cap B$ con prima coordinata $0$ è $(0, 1)$. Quindi $\gamma(t) = (0, 1)$ vicino a $t_0$, e $T$ è aperto in $[0, 1]$.
4. L'insieme $T$ contiene $0$, ed è aperto e chiuso nello spazio connesso $[0, 1]$. Quindi $T = [0, 1]$, e $\gamma$ è costante. Nessun cammino collega $(0, 1)$ a un altro punto di $C$.
:::

::: solution exr:mcon-injections
1. Sia $f \colon S \to \mathbb{R}$ una funzione continua e iniettiva. La circonferenza è compatta, quindi $f$ è un omeomorfismo su $f(S)$ per il @thm:mcont-compact-bijection. L'insieme $f(S)$ è compatto e connesso, quindi è un intervallo $[m, M]$, con $m < M$ poiché $f$ è iniettiva. Ciò contraddice l'@ex:mcon-intervals-circle.
2. Una funzione continua e iniettiva da $\mathbb{R}^2$ in $\mathbb{R}$ si restringerebbe a una definita sulla circonferenza.
3. I punti $x(t)$ e $y(t)$ stanno in $I$, e $x(t) < y(t)$ per ogni $t \in [0, 1]$, poiché $p < q$ e $r < s$. La funzione $h(t) = f(y(t)) - f(x(t))$ è continua, con $h(0) = f(q) - f(p) < 0$ e $h(1) = f(s) - f(r) > 0$. Per il @cor:mcon-ivt esiste un $t$ con $h(t) = 0$, quindi $f$ assume lo stesso valore nei due punti distinti $x(t)$ e $y(t)$. Ciò contraddice l'iniettività.
:::

::: solution exr:mcon-letters
1. Ciascuna di queste lettere è tracciata con un solo tratto di penna che non si interseca. Quindi è l'immagine di $[0, 1]$ tramite una funzione continua e iniettiva, composta da segmenti e archi messi uno dopo l'altro con l'@exr:mcont-pasting. Per il @thm:mcont-compact-bijection è omeomorfa a $[0, 1]$.
2. Ciascuna tra E, F, T e Y è l'unione di tre archi che si incontrano solo in un estremo comune, il punto dove il tratto centrale o i bracci si uniscono. In E gli archi sono il tratto centrale, la metà superiore del tratto verticale con il tratto orizzontale superiore, e la metà inferiore con il tratto orizzontale inferiore. Manda ogni arco di una lettera su un arco dell'altra tramite un omeomorfismo che fissa l'estremo comune. L'applicazione incollata è una biiezione continua tra insiemi compatti, quindi è un omeomorfismo. Rimuovendo l'estremo comune di T restano tre componenti, e nessun punto di $[0, 1]$ fa lo stesso, quindi T non è omeomorfa alle lettere del punto 1.
3. Entrambe le lettere sono l'unione di quattro archi che si incontrano solo in un estremo comune, e si applica il ragionamento del punto 2.
4. Sia D che O sono curve chiuse senza intersezioni, quindi ciascuna è l'immagine della circonferenza tramite una funzione continua e iniettiva, ed entrambe sono omeomorfe alla circonferenza. La lettera H ha due punti la cui rimozione lascia tre componenti. Le lettere del punto 2 ne hanno uno, quelle dei punti 1, 3 e 4 non ne hanno nessuno, quindi la @prop:mcon-cut-points esclude ciascuna di queste possibilità.
:::

::: solution exr:mcon-countable-complement
1. Se $a$ sta sul segmento da $x$ a $z$, allora $a \ne x$, e $z$ sta sulla retta per $x$ e $a$. Questa retta non è $L$, poiché $x \notin L$, quindi incontra $L$ al più in un punto. Lo stesso vale per il segmento da $z$ a $y$. Quindi al più due punti $z$ sono «cattivi» per $a$.
2. La retta $L$ non è numerabile, mentre i suoi punti cattivi per qualche $a \in A$ sono una quantità numerabile. Per ogni altro $z$ il cammino $P_z$ evita $A$ e collega $x$ a $y$ in $\mathbb{R}^2 \setminus A$.
3. L'insieme $\mathbb{Q}^2$ è numerabile, quindi si applica il punto 2, e il @thm:mcon-path-connected dà la connessione. Un sottoinsieme connesso di $\mathbb{R} \setminus \mathbb{Q}$ con due punti sarebbe un intervallo di lunghezza positiva, e conterrebbe numeri razionali.
:::

::: solution exr:mcon-epsilon-chains
1. Gli insiemi $U$ e $V$ sono chiusi in $K$, essendo uno il complementare dell'altro, quindi sono compatti per la @prop:cpt-closed-subset. Per il punto 3 del @cor:mcont-nearest-point esiste un $r > 0$ tale che $d(u, v) \ge r$ per $u \in U$ e $v \in V$. Prendiamo una catena di passo $r$ da un punto di $U$ a un punto di $V$. Un passo va da un punto di $U$ a un punto di $V$ e la sua lunghezza è minore di $r$, il che è impossibile.
2. Un senso è il punto 1, l'altro è la @prop:mcon-epsilon-chain.
3. Per $x < y$ razionali e un intero $m > (y - x)/\varepsilon$, i punti $x + k(y - x)/m$, $k = 0, \dots, m$, sono razionali e formano una ε-catena. Ma $\mathbb{Q} \cap [0, 1]$ non è connesso.
4. L'insieme di Cantor è contenuto in $[0, \tfrac13] \cup [\tfrac23, 1]$. Una catena da $0$ a $1$ ha un passo da un punto al più $\tfrac13$ a un punto almeno $\tfrac23$. La sua lunghezza è almeno $\tfrac13$, quindi non è una $\tfrac13$-catena.
:::

::: solution exr:mcon-sierpinski
1. Supponiamo che solo $F_1, \dots, F_m$ siano non vuoti, con $m \ge 2$. Allora $F_1$ è chiuso, e il suo complementare $F_2 \cup \dots \cup F_m$ è chiuso. Quindi $F_1$ è aperto e chiuso in $[0, 1]$, non è vuoto, e non è tutto $[0, 1]$. Ciò contraddice il @thm:mcon-intervals.
2. Se $F_k$ non incontra $[a, b]$, prendiamo $a' = a$ e $b' = b$. Altrimenti $a$ o $b$ non sta in $F_k$, poiché appartengono a insiemi diversi; per simmetria sia $a \notin F_k$. L'insieme $F_k \cap [a, b]$ è chiuso, limitato e non vuoto, quindi ha un punto minimo $c$, e $c > a$. Sia $a \in F_i$, con $i \ne k$. L'insieme $F_i \cap [a, c]$ ha un punto massimo $a'$, e $a' < c$ poiché $c \in F_k$. Prendiamo un qualsiasi $b' \in (a', c)$, e sia $b' \in F_m$. Allora $m \ne i$, poiché $a'$ è il punto massimo di $F_i$ in $[a, c]$. L'intervallo $[a', b']$ sta in $[a, c)$, quindi evita $F_k$.
3. Prendiamo $a_0 < b_0$ in due insiemi diversi, e sia $J_0 = [a_0, b_0]$. Il punto 2 con $k = 1, 2, \dots$ dà intervalli chiusi incapsulati $J_k$ con $J_k \cap F_k = \emptyset$. Per la @prop:reals-nested-intervals esiste un punto $x$ che sta in ogni $J_k$. Allora $x$ non sta in alcun $F_k$, ma $x \in [0, 1]$.
4. I punti 2 e 3 usano solo un intervallo $[a, b]$ con estremi in insiemi diversi, quindi la stessa dimostrazione vale per $\mathbb{R}$. Lo spazio $\mathbb{Q}$ è l'unione degli insiemi chiusi $\{ q \}$, in quantità numerabile, $q \in \mathbb{Q}$, quindi il risultato non vale lì. Nella dimostrazione, il punto comune degli intervalli incapsulati può non essere razionale.
:::

::: solution exr:mcon-epsilon-components-compute
1. Il pacchetto `examples/N3/components` fa questo. I suoi test controllano i conteggi $2^j$ per $j = 0, \dots, 9$, con $\varepsilon$ leggermente inferiore a $3^{-j}$ e leggermente superiore a $3^{-(j+1)}$. Controllano inoltre che il programma di union-find sia d'accordo con il conteggio dei vuoti grandi su $300$ punti casuali sulla retta.
2. I vicini su una circonferenza distano $2 \sin(\pi/100) \approx 0.063$ e le due circonferenze distano $1$, nei punti $(1, 0)$ e $(2, 0)$. Per $\varepsilon = 0.5$ ogni circonferenza è una sola ε-componente e nessun passo unisce le circonferenze, quindi ce ne sono $2$. Per $\varepsilon = 1.5$ il passo da $(1, 0)$ a $(2, 0)$ le unisce e ce n'è $1$. I test controllano entrambi i conteggi.
3. Il più piccolo $\varepsilon$ è, di fatto, la lunghezza del lato più lungo di un albero ricoprente minimo dei punti. Per trovarlo, si ordinano le coppie per distanza e si uniscono le classi in questo ordine finché resta una sola classe. Per tre campioni casuali di ciascuna dimensione, il programma ha trovato valori da $0.13$ a $0.21$ per $n = 100$, da $0.050$ a $0.061$ per $n = 1000$ e da $0.018$ a $0.023$ per $n = 10000$. La distanza tipica tra vicini di $n$ punti nel quadrato unitario è $1/\sqrt{n}$, e il vuoto massimo diminuisce un po' più lentamente. I valori sono vicini a $\sqrt{\log n / (\pi n)}$, che vale $0.12$, $0.047$ e $0.017$.
:::
