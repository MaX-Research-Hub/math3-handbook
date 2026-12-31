---
title: Applicazioni che restano buone
source: content/G9-differential-topology/02-transversality/06-trnv-stability.md
source_hash: "8fc692c0"
translator: agent
reviewed_by: ""
---

Ogni applicazione vicina a una buona è buona anche lei? La risposta dipende da cosa si intende per «vicina».

## Distanze tra applicazioni

Prendi l'identità della circonferenza $S^1 = \mathbb{R}/2\pi\mathbb{Z}$, scritta $f(x) = x$, e $g_n(x) = x + \tfrac2n \sin nx$. I valori di $f$ e $g_n$ differiscono al più di $2/n$. Ma $g_n'(x) = 1 + 2 \cos nx$ ha degli zeri, quindi $g_n$ non è un'immersione, per quanto grande sia $n$. Nella @fig:trnv-stability questa è la figura (b). Confrontiamo quindi anche le derivate prime.

::: figure fig:trnv-stability {fig=g9-trnv-stability width=1.0}
Tre applicazioni da un intervallo a una retta, disegnate come grafici. (a) L'applicazione $f(x) = x$ con una striscia attorno al suo grafico. (b) Un'applicazione con il grafico nella striscia, ma che torna indietro molte volte. (c) Un'applicazione la cui pendenza è anch'essa vicina a $1$. È di nuovo crescente.
:::

::: definition def:trnv-c1-topology (Distanze con derivate) {lean="none: a definition of this chapter; Mathlib has no such distance for maps between manifolds"}
Sia $M$ compatta e sia $N \subseteq \mathbb{R}^K$ chiuso come sottoinsieme. Scegli un numero finito di carte $\varphi_i \colon V_i \to \mathbb{R}^m$ di $M$ e compatti $K_i \subseteq V_i$ che coprono $M$. Per $f, g \colon M \to N$ lisce e $r \geq 0$ sia $d_r(f, g)$ il massimo di
$$ \bigl| \partial^\alpha \bigl( f \circ \varphi_i^{-1} - g \circ \varphi_i^{-1} \bigr)(u) \bigr| \qquad \text{per ogni } i , \ u \in \varphi_i(K_i) , \ |\alpha| \leq r . $$ {#eq:trnv-distance}
Un insieme $\mathcal{O}$ di applicazioni lisce $M \to N$ è aperto nella topologia $C^r$ se per ogni $f \in \mathcal{O}$ esiste un $\delta > 0$ tale che $d_r(f, g) < \delta$ implichi $g \in \mathcal{O}$. È aperto nella topologia $C^\infty$ se per ogni $f \in \mathcal{O}$ esistono un $r$ e un $\delta$ con questa proprietà. Una classe di applicazioni che è aperta nella topologia $C^1$ è una **classe stabile di applicazioni**.
:::

Gli insiemi aperti non dipendono dalle scelte. Per carte diverse la regola della catena esprime le nuove derivate come combinazioni di quelle vecchie, dello stesso ordine o di ordine inferiore, con coefficienti limitati. Sia $e \colon N \to \mathbb{R}^{K'}$ un altro embedding chiuso. Con la retrazione $\rho$ del @lem:trnv-retraction l'applicazione $\Psi = e \circ \rho$ è liscia sull'aperto $U \supseteq N$. Le derivate di $\Psi$ sono uniformemente continue su un intorno compatto di $f(M)$ in $U$. Quindi se $d_r(f, g)$ è piccola, anche le derivate di $\Psi \circ f - \Psi \circ g$ fino all'ordine $r$ sono piccole.

Sia $F \colon M \times \mathbb{R} \to N$ liscia. Tutte le derivate di $F$ sono uniformemente continue sugli insiemi compatti, quindi $d_r(F_t, F_0) \to 0$ per $t \to 0$ e per ogni $r$. Perciò, se $F_0$ sta in una classe stabile, allora $F_t$ ci sta per ogni $|t|$ piccolo.

## Il teorema di stabilità

::: theorem thm:trnv-stability (Classi stabili di applicazioni) {lean="none: Mathlib has no topology on the smooth maps between manifolds that sees derivatives"}
Sia $M$ una varietà compatta senza bordo e sia $Z \subseteq N$ una sottovarietà che è un sottoinsieme chiuso. Nell'insieme delle applicazioni lisce $M \to N$ queste classi sono aperte nella topologia $C^1$: le immersioni, le submersioni, le applicazioni trasversali a $Z$, gli embedding e i diffeomorfismi.
:::

::: proof
*Applicazioni trasversali.* Sia $f \pitchfork Z$ e $x \in M$. Troviamo un intorno compatto $K$ di $x$ e un $\delta > 0$ tali che $d_1(f, g) < \delta$ implichi che $g$ è trasversale a $Z$ nei punti di $K$. Se $f(x) \notin Z$, prendi $K$ con $f(K) \cap Z = \emptyset$. Il compatto $f(K)$ ha distanza positiva dal chiuso $Z$. Se $f(x) \in Z$, prendi una submersione $\Phi \colon V \to \mathbb{R}^k$ su un intorno $V$ di $f(x)$ con $Z \cap V = \Phi^{-1}(\mathbf{0})$. Il rango di $d(\Phi \circ f)$ in $x$ è $k$. Quindi esiste un $K$ dentro una carta con $f(K) \subseteq V$ su cui tale rango è $k$ ovunque. Se $d_1(f, g)$ è piccola, allora $g(K) \subseteq V$ e $d(\Phi \circ g)$ è vicino a $d(\Phi \circ f)$ uniformemente su $K$. Quindi ha ancora rango $k$ su $K$ e lì $g$ è trasversale a $Z$. Un numero finito di insiemi $K$ copre $M$ e il più piccolo $\delta$ va bene per $M$.

*Immersioni e submersioni.* Un'applicazione lineare iniettiva o suriettiva resta tale dopo una piccola perturbazione. Funziona lo stesso ragionamento con intorni compatti.

*Embedding.* Sia $f$ un embedding. Se l'affermazione fosse falsa, esisterebbero delle $g_j$ con $d_1(f, g_j) \to 0$ che non sono embedding. Per $j$ grande sono immersioni. Poiché $M$ è compatta, un'immersione iniettiva è un embedding, quindi esistono $x_j \neq y_j$ con $g_j(x_j) = g_j(y_j)$. Passando a una sottosuccessione, $x_j \to x$ e $y_j \to y$. Allora $f(x) = f(y)$, quindi $x = y$. In una carta attorno a $x$ la cui immagine è una palla, poni $u_j = (x_j - y_j)/|x_j - y_j|$. Passando di nuovo a una sottosuccessione, $u_j \to u$. Allora
$$ \mathbf{0} = \frac{g_j(x_j) - g_j(y_j)}{|x_j - y_j|} = \int_0^1 d(g_j)_{y_j + t(x_j - y_j)}(u_j) \, dt \longrightarrow df_x(u) . $$ {#eq:trnv-difference-quotient}
Poiché $|u| = 1$ e $df_x$ è iniettiva, questa è una contraddizione.

*Diffeomorfismi.* Sia $f$ un diffeomorfismo. Allora $N$ è compatta e la distanza tra due qualsiasi delle sue componenti connesse è positiva. Sia $N_0$ una componente e $M_0 = f^{-1}(N_0)$. Se $d_1(f, g)$ è piccola, allora $g$ è un embedding e $g(M_0) \subseteq N_0$. Poiché $\dim M = \dim N$, l'insieme $g(M_0)$ è aperto in $N_0$. È anche compatto e non vuoto, quindi $g(M_0) = N_0$. Questo vale per ogni $N_0$, quindi $g$ è suriettiva.
:::

::: corollary cor:trnv-open-dense (Le applicazioni trasversali sono aperte e dense) {lean="none: Mathlib has no topology on the smooth maps between manifolds that sees derivatives"}
Sia $M$ compatta senza bordo e sia $Z \subseteq N$ una sottovarietà che è un sottoinsieme chiuso. Le applicazioni trasversali a $Z$ formano un insieme aperto nella topologia $C^1$, e ogni applicazione liscia $f \colon M \to N$ ha applicazioni trasversali a distanza $d_r(f, g) < \delta$ da essa.
:::

::: proof
La prima parte è il @thm:trnv-stability. Nella dimostrazione del @thm:trnv-homotopy si ha $g = F(\cdot, \mathbf{s})$ per quasi ogni $\mathbf{s}$, e $d_r(F(\cdot, \mathbf{s}), f) \to 0$ per $\mathbf{s} \to \mathbf{0}$.
:::

Se la controimmagine di $Z$ è fatta di punti, anche il loro numero non cambia, purché tutte le applicazioni lungo il cammino siano trasversali.

::: corollary cor:trnv-constant-count (Un numero costante di punti) {lean="none: Mathlib has no transversality of maps to a submanifold"}
Sia $M$ compatta senza bordo, sia $Z \subseteq N$ una sottovarietà che è un sottoinsieme chiuso e sia $\dim M = \operatorname{codim} Z$. Sia $H \colon M \times \mathbb{R} \to N$ liscia e supponi che $H_t = H(\cdot, t)$ sia trasversale a $Z$ per ogni $t \in [0, 1]$. Allora $H_t^{-1}(Z)$ è un insieme finito per ogni $t \in [0, 1]$ e il suo numero di punti non dipende da $t$.
:::

::: proof
Sia $t_0 \in [0, 1]$. Per il @thm:trnv-preimage-boundary l'insieme $H_{t_0}^{-1}(Z)$ è una varietà compatta di dimensione $0$, quindi è fatto di un numero finito di punti $x_1, \dots, x_l$.

*Vicino a $x_i$.* Prendi una submersione $\Phi$ verso $\mathbb{R}^k$ vicina a $H(x_i, t_0)$ i cui zeri sono i punti di $Z$, con $k = \dim M$. Per la trasversalità la derivata di $x \mapsto \Phi(H(x, t_0))$ in $x_i$ è suriettiva, quindi è invertibile. Per il teorema della funzione implicita il punto $x_i$ ha un intorno aperto $V_i$, grande quanto vogliamo, tale che $H_t^{-1}(Z)$ ha esattamente un punto in $V_i$ per ogni $t$ vicino a $t_0$. Puoi quindi supporre i $V_i$ a due a due disgiunti.

*Lontano da tutti gli $x_i$.* L'insieme $L = M \setminus \bigcup V_i$ è compatto. Supponi che esistano $t_j \to t_0$ e $y_j \in L$ con $H(y_j, t_j) \in Z$. Passando a una sottosuccessione, $y_j \to y \in L$. Allora $H(y, t_0) \in Z$, poiché $Z$ è chiuso. Ma $H_{t_0}^{-1}(Z)$ non ha punti in $L$: contraddizione.

Quindi il numero è $l$ per ogni $t \in [0, 1]$ vicino a $t_0$. Una funzione localmente costante su $[0, 1]$ è costante.
:::

In particolare, siano $M$ e $Z$ come nel corollario, sia $f \colon M \to N$ trasversale a $Z$ e sia $d_1(f, g)$ piccola. Prendi la retrazione $\rho$ del @lem:trnv-retraction e il gradino $h$ del @lem:pou-step. Tutte le applicazioni $\rho \circ (f + h(t)(g - f))$ sono vicine a $f$, quindi sono trasversali a $Z$. Perciò $f$ e $g$ hanno lo stesso numero di punti nella controimmagine di $Z$.

Se $Z$ non è chiuso, le applicazioni trasversali non formano per forza un insieme aperto. Una circonferenza in $\mathbb{R}^2$ che tocca l'asse $x$ in $(0, 0)$ non incontra $Z = \{ (t, 0) : t > 0 \}$. Ma una piccola traslazione verso destra la fa incontrare $Z$.

## Quando M non è compatta

Per $M$ non compatta ci sono due topologie comuni. Nella topologia debole, $g$ è vicina a $f$ se le derivate sono vicine su un compatto. Un'applicazione che coincide con l'identità di $\mathbb{R}$ su $[-n, n]$ può piegarsi all'indietro all'esterno. Quindi le immersioni non formano un aperto in questa topologia. Nemmeno un'unica stima uniforme su $\mathbb{R}$ basta. L'applicazione $f(x) = e^x$ è un embedding e $g(x) = e^x + \delta \sin x$ soddisfa $|g - f| \leq \delta$ e $|g' - f'| \leq \delta$. Ma $g'(x) = e^x + \delta \cos x$ ha degli zeri molto a sinistra.

La **topologia $C^1$ forte** lascia variare la stima. Prendi un ricoprimento localmente finito di $M$ con compatti $K_i$ in carte e numeri $\varepsilon_i > 0$. Le applicazioni $g$ che differiscono da $f$ su $K_i$ di meno di $\varepsilon_i$, nei valori e nelle derivate prime, per ogni $i$, formano un intorno base di $f$. In questa topologia tutte e cinque le classi del @thm:trnv-stability sono aperte per ogni $M$ senza bordo [@hirsch1976, Capitoli 2 e 3]. Per $M$ compatta le tre nozioni coincidono.

::: check chk:trnv-stability
1. Sia $f \colon M \to N$ un'immersione di una varietà compatta. Ogni applicazione $g$ con $d_0(f, g)$ piccola è un'immersione?
2. Dove nella dimostrazione per i diffeomorfismi si usa che $M$ non ha bordo? Dai un controesempio per il disco chiuso.
3. Sia $M$ compatta e sia $f \colon M \to \mathbb{R}$ una funzione con $0$ come valore regolare. Ogni $g$ con $d_1(f, g)$ piccola ha $0$ come valore regolare?
:::
