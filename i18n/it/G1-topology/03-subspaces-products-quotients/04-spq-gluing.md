---
title: Incollare spazi
source: content/G1-topology/03-subspaces-products-quotients/04-spq-gluing.md
source_hash: "d65dcf32"
translator: agent
reviewed_by: ""
---

Per incollare due spazi li mettiamo prima affiancati. L'unione disgiunta $X \sqcup Y$ è l'unione di una copia di $X$ e di una copia di $Y$ che non si incontrano. Ha la topologia finale delle due inclusioni, quindi un insieme $W$ è aperto esattamente quando $W \cap X$ è aperto in $X$ e $W \cap Y$ è aperto in $Y$. Tutte e due le copie sono aperte in $X \sqcup Y$, e un'applicazione definita su $X \sqcup Y$ è continua esattamente quando lo sono le sue restrizioni a $X$ e a $Y$. Poi incolliamo con un quoziente.

::: definition def:spq-wedge (Somma wedge)
Siano $X$ e $Y$ spazi con punti scelti $x_0 \in X$ e $y_0 \in Y$. La **somma wedge** $X \vee Y$ è il quoziente di $X \sqcup Y$ che incolla $x_0$ a $y_0$ e nient'altro.
:::

::: lean def:spq-wedge
:::

La somma $S^1 \vee S^1$ è la figura a otto della @fig:spq-wedge (a). Nel piano, le circonferenze di raggio $1$ centrate in $(-1, 0)$ e $(1, 0)$ si incontrano solo nell'origine, e la loro unione è una copia di $S^1 \vee S^1$. L'applicazione da $S^1 \sqcup S^1$ su questa unione è continua e chiusa, poiché l'unione disgiunta di due insiemi compatti è compatta. La somma wedge di $n$ circonferenze è un bouquet di $n$ lacci con un punto in comune. L'incollamento generale attacca uno spazio a un altro lungo un'applicazione.

::: definition def:spq-adjunction (Spazio di aggiunzione)
Siano $X$ e $Y$ spazi, sia $A \subseteq X$ chiuso e sia $f \colon A \to Y$ continua. Lo **spazio di aggiunzione** $X \cup_f Y$ è il quoziente di $X \sqcup Y$ rispetto alla più piccola relazione di equivalenza in cui $a \sim f(a)$ per ogni $a \in A$.
:::

::: lean def:spq-adjunction
:::

Le classi sono gli insiemi $\{ y \} \cup f^{-1}(y)$ per $y \in Y$, e i punti singoli di $X \setminus A$. Due casi sono già noti. Se $A = \{ x_0 \}$ e $f(x_0) = y_0$, lo spazio di aggiunzione è la somma wedge $X \vee Y$. Se $Y$ è un singolo punto, è lo spazio $X/A$. Poiché $A$ è chiuso, l'applicazione da $Y$ in $X \cup_f Y$ è un'immersione, ma qui non lo dimostriamo. Quindi $Y$ è contenuto nel nuovo spazio, e $X \setminus A$ gli è attaccato lungo il bordo. Per esempio, attaccando il disco $D^2$ alla circonferenza lungo l'applicazione $z \mapsto z^2$ del suo bordo, in notazione complessa, si ottiene il piano proiettivo della @sec:spq-quotients.

Altri due incollamenti costruiscono nuovi spazi a partire da uno spazio $X$. Il cono su $X$ è
$$ C X = (X \times [0, 1]) / (X \times \{ 1 \}) , $$
che unisce ogni punto di $X$ a un nuovo punto, il vertice. La sospensione $S X$ è $X \times [-1, 1]$ con $X \times \{ 1 \}$ ridotto a un punto e $X \times \{ -1 \}$ ridotto a un altro. Il cono sulla circonferenza è un disco, e la sospensione della circonferenza è una sfera (@exr:spq-cone-suspension).

::: figure fig:spq-wedge {fig=g1-spq-wedge width=0.95}
(a) La somma wedge $S^1 \vee S^1$: due circonferenze incollate nel punto $x_0$. (b) Il cono su una circonferenza: ogni circonferenza $S^1 \times \{ t \}$ si rimpicciolisce al crescere di $t$, e la circonferenza superiore si riduce al vertice.
:::

L'incollamento può produrre punti che non possiamo separare. Prendi due copie della retta, $X = \mathbb{R} \times \{ 1, 2 \}$, e incolla $(x, 1)$ a $(x, 2)$ per ogni $x \ne 0$. Il quoziente $L$ è la retta con due origini della @fig:spq-two-origins. Scrivi $q$ per l'applicazione quoziente, e $0_1$ e $0_2$ per le classi di $(0, 1)$ e $(0, 2)$.

::: proposition prop:spq-two-origins (La retta con due origini)
Nella retta con due origini $L$, ogni punto ha un intorno aperto omeomorfo a $\mathbb{R}$. Ogni intorno di $0_1$ incontra ogni intorno di $0_2$, e la successione $q(1/n, 1)$ converge sia a $0_1$ sia a $0_2$.
:::

::: proof
Per un insieme $U \subseteq X$, l'unione delle classi che incontrano $U$ è $U \cup s(U')$, dove $s$ scambia $(x, 1)$ e $(x, 2)$ e $U'$ è $U$ senza i suoi punti con $x = 0$. Se $U$ è aperto, $U'$ e $s(U')$ sono aperti, quindi $q(U)$ è aperto, e $q$ è un'applicazione aperta. L'applicazione $q$ è iniettiva sull'aperto $\mathbb{R} \times \{ 1 \}$, quindi è un omeomorfismo da questo sull'aperto $q(\mathbb{R} \times \{ 1 \})$, che contiene ogni punto tranne $0_2$. Lo stesso vale per la seconda copia e per $0_2$.

Un intorno di $0_1$ contiene un insieme $q((-\varepsilon, \varepsilon) \times \{ 1 \})$, e un intorno di $0_2$ contiene un insieme $q((-\delta, \delta) \times \{ 2 \})$. Tutti e due contengono $q(x, 1) = q(x, 2)$ per $x \ne 0$ abbastanza piccolo. Per lo stesso motivo $q(1/n, 1)$ sta in ognuno di questi insiemi da un certo $n$ in poi.
:::

::: figure fig:spq-two-origins {fig=g1-spq-two-origins width=0.95}
(a) Due rette, incollate in ogni punto tranne $0$; i collegamenti tratteggiati uniscono i punti incollati. (b) Il quoziente è una retta con un'origine raddoppiata. I punti $1/n$ si avvicinano sia a $0_1$ sia a $0_2$.
:::

Quindi $L$ assomiglia alla retta intorno a ogni punto, ma le sue due origini non hanno intorni disgiunti, e una sua successione ha due limiti. In uno spazio metrico questo non può accadere. Il Capitolo 5 introduce gli spazi in cui due punti hanno sempre intorni disgiunti, e la retta con due origini mostra che un quoziente di uno di questi spazi può non essere di questo tipo.

::: check chk:spq-gluing
1. La somma wedge $[0, 1] \vee [0, 1]$, con punti base $0$ e $0$, è omeomorfo a $[-1, 1]$? Con punti base $1$ e $0$?
2. Descrivi il cono su un insieme di due punti con la topologia discreta.
3. Dimostra che $\{ 0_1 \}$ è chiuso nella retta con due origini.
:::
