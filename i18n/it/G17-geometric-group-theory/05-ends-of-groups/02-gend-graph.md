---
title: "Le estremità di un grafo"
source: content/G17-geometric-group-theory/05-ends-of-groups/02-gend-graph.md
source_hash: "ef507b2b"
translator: agent
reviewed_by: ""
---

Sia $X$ un grafo localmente finito e $K$ un insieme finito non vuoto di suoi vertici. Ogni componente di $X \setminus K$ contiene un vicino di un vertice di $K$, poiché $X$ è connesso. Questi vicini sono solo in numero finito. Quindi $X \setminus K$ ha solo un numero finito di componenti e, se $X$ è infinito, almeno una di esse è infinita.

::: definition def:gend-ends (Estremi di un grafo)
Sia $X$ un grafo localmente finito. Un *estremità* di $X$ è un'applicazione $\varepsilon$ che associa a ogni insieme finito $K \subseteq V$ una componente infinita $\varepsilon(K)$ di $X \setminus K$, tale che $\varepsilon(K') \subseteq \varepsilon(K)$ ogni volta che $K \subseteq K'$. Gli **estremità di un grafo** $X$ formano l'insieme $\operatorname{Ends}(X)$. Per un insieme finito $K$ e una componente infinita $C$ di $X \setminus K$ sia
$$ U(K, C) = \{ \varepsilon \in \operatorname{Ends}(X) : \varepsilon(K) = C \} . $$
Un insieme di estremità è *aperto* se è unione di insiemi $U(K, C)$.
:::

Un raggio è un cammino infinito $x_0, x_1, x_2, \dots$ senza vertici ripetuti. Lascia per sempre ogni insieme finito $K$, quindi da un certo punto in poi resta in una componente di $X \setminus K$. Così ogni raggio determina un'estremità. Le estremità di $T_4$ sono le parole ridotte infinite nelle lettere $a^{\pm1}, b^{\pm1}$.

::: proposition prop:gend-topology (Lo spazio delle estremità)
Sia $X$ un grafo localmente finito.

1. Per ogni $K$ finito e ogni componente infinita $C$ di $X \setminus K$ esiste un'estremità $\varepsilon$ con $\varepsilon(K) = C$. Quindi $\operatorname{Ends}(X)$ è vuoto esattamente quando $X$ è finito.
2. Gli insiemi aperti definiscono una topologia, e $\operatorname{Ends}(X)$ è compatto, metrizzabile e totalmente disconnesso.
:::

::: proof
Scegli un vertice $x_0$, sia $B_n$ l'insieme dei vertici a distanza al più $n$ da $x_0$, e sia $\mathcal{C}_n$ l'insieme delle componenti infinite di $X \setminus B_n$. L'insieme $B_n$ è finito perché $X$ è localmente finito, quindi $\mathcal{C}_n$ è finito.

*Estremi come successioni.* Un'estremità $\varepsilon$ determina la successione $C_0 \supseteq C_1 \supseteq \cdots$ con $C_n = \varepsilon(B_n) \in \mathcal{C}_n$. Viceversa, data una successione di questo tipo, per ogni insieme finito $K$ scegli $n$ con $K \subseteq B_n$ e chiama $\varepsilon(K)$ la componente di $X \setminus K$ che contiene $C_n$. Un $n$ più grande dà la stessa componente, poiché $C_{n+1} \subseteq C_n$. Quindi $\varepsilon$ è ben definita. Se $K \subseteq K' \subseteq B_n$, allora $\varepsilon(K')$ e $\varepsilon(K)$ contengono tutti e due $C_n$, quindi $\varepsilon(K') \subseteq \varepsilon(K)$. È l'unica estremità con questa successione. Quindi le estremità sono le successioni $C_0 \supseteq C_1 \supseteq \cdots$ con $C_n \in \mathcal{C}_n$.

*Parte 1.* Sia $C$ una componente infinita di $X \setminus K$ e sia $K \subseteq B_n$. L'insieme infinito $C \setminus B_n$ è unione di componenti di $X \setminus B_n$. Poiché queste sono in numero finito, $C$ contiene qualche $C_n \in \mathcal{C}_n$. Allo stesso modo $C_n$ contiene qualche $C_{n+1} \in \mathcal{C}_{n+1}$, e così via. Per $k < n$ sia $C_k$ la componente di $X \setminus B_k$ che contiene $C_n$. Questa successione è un'estremità $\varepsilon$ con $\varepsilon(K) = C$. Per un $X$ infinito prendi $K = \emptyset$ e $C = V$. Se $X$ è finito, allora $X \setminus \emptyset$ non ha componenti infinite, quindi non esiste alcuna estremità.

*Parte 2.* Per due estremità distinte $\varepsilon, \eta$ poni $\delta(\varepsilon, \eta) = 2^{-n}$ per il più piccolo $n$ con $\varepsilon(B_n) \neq \eta(B_n)$, e poni $\delta(\varepsilon, \varepsilon) = 0$. Se $\varepsilon, \eta$ coincidono fino a $n$, e anche $\eta, \zeta$, allora anche $\varepsilon, \zeta$ coincidono. Quindi $\delta(\varepsilon, \zeta) \leq \max(\delta(\varepsilon, \eta), \delta(\eta, \zeta))$, e $\delta$ è una metrica. Le sue palle sono gli insiemi $U(B_n, C)$ con $C \in \mathcal{C}_n$ e tutto lo spazio. Per $K \subseteq B_n$ l'insieme $U(K, C)$ è l'unione degli $U(B_n, C')$ con $C' \in \mathcal{C}_n$ e $C' \subseteq C$. Quindi gli insiemi aperti sono quelli della metrica $\delta$.

Sia $\varepsilon_1, \varepsilon_2, \dots$ una successione di estremità. L'insieme $\mathcal{C}_0$ è finito, quindi infinite $\varepsilon_j$ hanno lo stesso valore $C_0$ in $B_0$. Tra queste, infinite hanno lo stesso valore $C_1$ in $B_1$, e così via. La successione $C_0 \supseteq C_1 \supseteq \cdots$ è un'estremità, e una sottosuccessione converge a questa estremità. Quindi lo spazio è compatto. Per un $n$ fissato, gli insiemi aperti $U(B_n, C)$ con $C \in \mathcal{C}_n$ sono disgiunti e coprono lo spazio, quindi ognuno di essi è anche chiuso. Due estremità distinte appartengono a due insiemi diversi di questo tipo per qualche $n$. Quindi nessun insieme connesso contiene due estremità.
:::

La finitezza locale è necessaria. Una stella con infinite foglie è infinita, ma senza il suo centro ha solo componenti finite, e non ha estremità.

Per la parte 1, e poiché un $B_n$ sufficientemente grande separa $m$ estremità date, $X$ ha almeno $m$ estremità esattamente quando qualche insieme finito $K$ lascia almeno $m$ componenti infinite.

## Quasi-isometrie

Una quasi-isometria può non mandare una componente in una componente. Ma allontana le estremità di un lato solo di una distanza limitata. Quindi basta togliere un insieme un po' più grande.

::: theorem thm:gend-invariant (Le quasi-isometrie conservano le estremità)
Siano $X$ e $Y$ grafi localmente finiti con insiemi di vertici $V$ e $W$, e sia $f \colon V \to W$ una quasi-isometria. Esiste esattamente un'applicazione $f_* \colon \operatorname{Ends}(X) \to \operatorname{Ends}(Y)$ con la seguente proprietà: per ogni estremità $\varepsilon$ di $X$ e ogni insieme finito $K \subseteq W$ esiste un insieme finito $K' \subseteq V$ tale che
$$ f(\varepsilon(K')) \subseteq f_*(\varepsilon)(K) . $$ {#eq:gend-induced}
L'applicazione $f_*$ è un omeomorfismo.
:::

::: proof
Siano $(L, C)$ le costanti di $f$ e sia $M \geq L + C$. Per un insieme finito $K \subseteq W$, sia $K^+$ l'insieme dei punti di $W$ a distanza al più $M$ da $K$, e sia $K' = f^{-1}(K^+)$. L'insieme $K^+$ è finito. Due punti di $V$ con la stessa immagine hanno distanza al più $LC$, quindi ogni punto ha solo un numero finito di controimmagini e $K'$ è finito.

*Una componente va in una componente.* Siano $x, y \in V \setminus K'$ vicini. Allora $d(f(x), f(y)) \leq L + C \leq M$, e $f(x) \notin K^+$. Quindi ogni vertice di un cammino minimo da $f(x)$ a $f(y)$ ha distanza al più $M$ da $f(x)$, e non appartiene a $K$. Così $f(x)$ e $f(y)$ appartengono alla stessa componente di $Y \setminus K$. Passo dopo passo lungo i cammini, $f$ manda ogni componente $D$ di $X \setminus K'$ in una componente di $Y \setminus K$. Se $D$ è infinita, allora $f(D)$ è infinita, quindi questa componente è infinita.

*L'applicazione.* Sia $f_*(\varepsilon)(K)$ la componente di $Y \setminus K$ che contiene $f(\varepsilon(K'))$. Per l'@eq:gend-induced non c'è altra scelta: se $K''$ è un altro insieme finito con questa proprietà, allora l'insieme $\varepsilon(K' \cup K'')$ non è vuoto e sta sia in $\varepsilon(K')$ sia in $\varepsilon(K'')$. Quindi tutte e due le scelte danno la stessa componente. Se $K_1 \subseteq K_2$, prendi un insieme finito $K''$ che funzioni per tutti e due. Le componenti $f_*(\varepsilon)(K_1)$ e $f_*(\varepsilon)(K_2)$ hanno allora in comune un punto di $f(\varepsilon(K''))$, quindi la seconda contiene la prima. Quindi $f_*(\varepsilon)$ è un'estremità. Tutte le estremità $\varepsilon$ con lo stesso valore $\varepsilon(K')$ hanno lo stesso valore $f_*(\varepsilon)(K)$. Quindi la controimmagine di $U(K, C)$ è un'unione di insiemi $U(K', D)$, e $f_*$ è continua.

*L'inversa.* Supponi che $\tilde f \colon V \to W$ sia una quasi-isometria con $d(f(x), \tilde f(x)) \leq M$ per ogni $x$. Per $x \notin K'$ un cammino minimo da $f(x)$ a $\tilde f(x)$ evita $K$. Quindi tutte e due le applicazioni mandano $\varepsilon(K')$ nella stessa componente, e $\tilde f_* = f_*$. Se $g \colon W \to Z$ è un'altra quasi-isometria verso i vertici di un grafo localmente finito, allora l'@eq:gend-induced per $f$ e per $g$ dà $g(f(\varepsilon(K''))) \subseteq g_*(f_*(\varepsilon))(K)$ per un opportuno $K''$. Quindi $(g \circ f)_* = g_* \circ f_*$. Ora sia $g \colon W \to V$ una quasi-inversa di $f$ (@prop:qiso-inverse). Le applicazioni $g \circ f$ e $f \circ g$ hanno distanza limitata dalle identità, quindi $g_* \circ f_*$ e $f_* \circ g_*$ sono le identità.
:::

::: definition def:gend-group (Estremi di un gruppo)
Sia $G$ un gruppo finitamente generato. Gli **estremità di un gruppo** $G$ sono le estremità del suo grafo di Cayley rispetto a un insieme finito di generatori $S$. Scrivi $\operatorname{Ends}(G)$ per questo spazio.
:::

Rispetto a un altro insieme finito di generatori, l'identità di $G$ è una quasi-isometria (@prop:qiso-first). Quindi dà un omeomorfismo tra i due spazi, e il numero di estremità dipende solo da $G$. Per il @thm:gend-invariant questo numero è un invariante di quasi-isometria (@def:qiso-invariant). In particolare, $G$, i suoi sottogruppi di indice finito e i suoi quozienti per sottogruppi normali finiti hanno lo stesso numero di estremità.

Il gruppo agisce sulle sue estremità. Un elemento $g$ manda le componenti di $X \setminus K$ nelle componenti di $X \setminus gK$, e
$$ (g\varepsilon)(K) = g \, \varepsilon(g^{-1}K) $$ {#eq:gend-action}
definisce un'estremità $g\varepsilon$. Questa è l'applicazione $f_*$ per $f(x) = gx$.

## Spazi geodetici

La stessa definizione funziona per uno spazio geodetico proprio $P$. Un'estremità di $P$ associa a ogni insieme limitato $K \subseteq P$ una componente connessa per lati illimitata di $P \setminus K$, con la stessa condizione per $K \subseteq K'$, e gli insiemi $U(K, C)$ sono definiti come prima.

::: proposition prop:gend-space (Estremi di uno spazio geodetico)
Sia $P$ uno spazio geodetico proprio quasi-isometrico a un grafo localmente finito $X$. Allora $\operatorname{Ends}(P)$ e $\operatorname{Ends}(X)$ sono omeomorfi. Se un gruppo $G$ agisce geometricamente su $P$, allora $\operatorname{Ends}(G)$ e $\operatorname{Ends}(P)$ sono omeomorfi.
:::

::: proof
Ripetiamo la dimostrazione del @thm:gend-invariant e sostituiamo «finito» con «limitato». In un grafo localmente finito, gli insiemi limitati di vertici sono quelli finiti. L'insieme $f^{-1}(K^+)$ è limitato, poiché $d(x, y) \leq L \, d(f(x), f(y)) + LC$, e $f$ manda insiemi illimitati in insiemi illimitati. Se $x$ e $y$ appartengono alla stessa componente connessa per lati di $P \setminus K'$, allora il cammino che li congiunge contiene punti $x = x_0, x_1, \dots, x_k = y$ in cui ognuno ha distanza al più $1$ dal successivo. Tra le immagini di due punti consecutivi prendiamo una geodetica, o un cammino minimo del grafo. Ha lunghezza al più $L + C$ e inizia fuori da $K^+$, quindi evita $K$. Il resto della dimostrazione non cambia. L'ultima frase segue dal @thm:qiso-svarc-milnor.
:::

Quindi $\mathbb{Z}$ ha le due estremità della retta $\mathbb{R}$. Per $n \geq 2$ l'esterno di una palla in $\mathbb{R}^n$ è connesso, quindi $\mathbb{Z}^n$ ha una sola estremità. Anche il piano iperbolico ha una sola estremità (@exr:gend-hyperbolic-plane). Quindi il gruppo $\pi_1(M_g)$ di una superficie chiusa di genere $g \geq 2$ ha una sola estremità per il @thm:qiso-octagon.

::: check chk:gend-graph
1. Quale passo della dimostrazione della @prop:gend-topology non funziona per una stella con un numero infinito di foglie?
2. Dai un'applicazione $f$ dalla retta $\mathbb{Z}$ a se stessa che sia una quasi-isometria e non mandi due vicini in due vicini. Quanto vale $f_*$?
:::
