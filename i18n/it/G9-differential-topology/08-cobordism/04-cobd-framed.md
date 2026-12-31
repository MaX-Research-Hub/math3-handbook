---
title: Varietà con framing
source: content/G9-differential-topology/08-cobordism/04-cobd-framed.md
source_hash: "d86bba7e"
translator: agent
reviewed_by: ""
---

Nel Capitolo 4 un'applicazione $M \to S^n$ su una varietà orientabile $n$-dimensionale è diventata un insieme finito di punti con segni. Il segno dice come l'applicazione avvolge una piccola palla attorno al punto. Per un'applicazione verso una sfera di dimensione minore la controimmagine di un punto è una sottovarietà, e il segno diventa un riferimento. In questa sezione $M$ è una varietà compatta di dimensione $m$, e $k \geq 1$.

## Riferimenti e applicazioni verso una sfera

::: definition def:cobd-framed (Sottovarietà con framing e cobordismo con framing) {lean="none: Mathlib has no normal bundle of a submanifold"}
Una **sottovarietà con framing** di codimensione $k$ di $M$ è una coppia $(S, v)$. Qui $S \subseteq M$ è una sottovarietà chiusa di dimensione $m - k$, eventualmente vuota, e $v = (v_1, \dots, v_k)$ sono campi di vettori lisci $v_i(x) \in T_xM$ lungo $S$ le cui classi formano una base di $T_xM / T_xS$ in ogni $x \in S$.

Un **cobordismo con framing** da $(S_0, v)$ a $(S_1, v')$ è una coppia $(W, w)$. Qui $W \subseteq [0, 1] \times M$ è una sottovarietà compatta di codimensione $k$ e $w = (w_1, \dots, w_k)$ è un riferimento come sopra, ora per $T([0, 1] \times M)/TW$. Per un opportuno $\varepsilon > 0$ la coppia è $([0, \varepsilon] \times S_0, v)$ per $t \leq \varepsilon$ e $([1 - \varepsilon, 1] \times S_1, v')$ per $t \geq 1 - \varepsilon$. Il bordo di $W$ è $W \cap (\{0, 1\} \times M)$.
:::

Se $S$ è cobordante con framing a $S'$ e $S'$ lo è a $S''$, mettili uno sull'altro e accorcia l'intervallo. I prodotti alle estremità si incollano. La riflessione $t \mapsto 1 - t$ dà un cobordismo da $S'$ a $S$. Quindi il cobordismo con framing è una relazione di equivalenza. Contano solo le classi dei $v_i(x)$ modulo $T_xS$. Per vederlo, sia $u_i(x) \in T_xS$. Da $v$ a $v + u$ esiste il cobordismo con framing $[0, 1] \times S$ con il riferimento orientata $v + \eta(t) u$, dove $\eta$ è liscia, uguale a $0$ vicino a $0$ e a $1$ vicino a $1$. Un'omotopia di riferimenti è un cobordismo con framing nello stesso modo, dopo averla resa liscia e costante vicino alle estremità.

*Dalle applicazioni ai riferimenti.* Usiamo la sfera $S^k \subset \mathbb{R}^{k+1}$ con il punto $p = (1, 0, \dots, 0)$. La base $b = (\mathbf{e}_2, \dots, \mathbf{e}_{k+1})$ di $T_pS^k$ è positiva, poiché il vettore uscente $\mathbf{e}_1$ viene per primo. Sia $f \colon M \to S^k$ liscia, sia $y$ un valore regolare e sia $b'$ una base positiva di $T_yS^k$. Allora $S = f^{-1}(y)$ riceve il riferimento $v$ con $df(v_i) = b_i'$. Se $M$ è orientata, allora $S$ ha l'orientazione della controimmagine del Capitolo 4: una base positiva di $T_xM$ è formata prima da $v_1, \dots, v_k$ e poi da una base positiva di $T_xS$. Una sottovarietà con framing di una varietà orientata è orientata secondo questa regola.

*Dai riferimenti alle applicazioni.* Sia $s \colon [0, \infty) \to [0, 1]$ una funzione liscia con $s(r) = r$ vicino a $0$, $s' > 0$ su $[0, 1)$ e $s = 1$ su $[1, \infty)$. L'applicazione
$$ c \colon \mathbb{R}^k \to S^k , \qquad c(\mathbf{x}) = \Bigl( \cos(\pi s(|\mathbf{x}|)) , \ \sin(\pi s(|\mathbf{x}|)) \, \frac{\mathbf{x}}{|\mathbf{x}|} \Bigr) $$ {#eq:cobd-collapse}
è analoga a quella dell'@eq:oint-collapse, ora con centro in $p$. Manda la palla unitaria aperta con un diffeomorfismo su $S^k \setminus \{-p\}$ e manda tutti gli altri punti in $-p$. Inoltre $c(\mathbf{0}) = p$ e $dc_{\mathbf{0}}$ manda la base standard in $\pi b$. Ora sia $(S, v)$ una sottovarietà con framing. Per il @thm:tubn-tubular e il riferimento esiste un diffeomorfismo $e$ da $S \times \mathbb{R}^k$ su un intorno di $S$ con $e(x, \mathbf{0}) = x$ e $\partial e / \partial u_i = v_i$ modulo $TS$ in $(x, \mathbf{0})$. Sia
$$ f_{S, v}(e(x, \mathbf{u})) = c(\mathbf{u}) , \qquad f_{S, v} = -p \ \text{ fuori dal tubo} . $$ {#eq:cobd-collapse-map}
Questa applicazione è liscia, poiché l'insieme $e(S \times \{ |\mathbf{u}| \leq 1 \})$ è compatto. Contrae il complementare di un tubo in un punto. Vale $f_{S,v}^{-1}(p) = S$, e il riferimento è $v$ a meno del fattore $\pi$. La @fig:cobd-framed mostra il caso di punti su una superficie.

::: figure fig:cobd-framed {fig=g9-cobd-framed width=0.95}
Tre punti con framing su una superficie e l'applicazione $f$ in $S^2$. Ogni disco copre la sfera una volta, con il centro in $p$ e il bordo in $-p$. Il resto ombreggiato va in $-p$. I riferimenti in $x_1$ e $x_2$ sono positivi, il riferimento in $x_3$ è negativo, e il grado è $1$.
:::

::: theorem thm:cobd-pontryagin (Teorema di Pontryagin) {lean="none: Mathlib has no regular values of maps between manifolds and no framed submanifolds"}
Sia $M$ una varietà compatta e $k \geq 1$. Per un'applicazione continua $M \to S^k$ scegli un'applicazione liscia $f$ nella sua classe di omotopia, un valore regolare $y$ di $f$ e una base positiva di $T_yS^k$. La classe di $f^{-1}(y)$ con il suo riferimento non dipende dalle scelte, e ciò dà una biiezione tra

- le classi di omotopia di applicazioni $M \to S^k$, e
- le classi di cobordismo con framing di sottovarietà con framing di codimensione $k$ di $M$.
:::

Alla varietà $M$ non serve un'orientazione. Il cuore della dimostrazione è il lemma seguente. Afferma che un'applicazione è determinata, a meno di omotopia, da ciò che fa al primo ordine su una fibra.

::: lemma lem:cobd-same-frame (Una fibra con framing determina l'applicazione) {lean="none: Mathlib has no regular values of maps between manifolds"}
Siano $f, g \colon M \to S^k$ lisce con valore regolare $p$ e con la stessa fibra $S = f^{-1}(p) = g^{-1}(p)$. Se $df_x = dg_x$ per ogni $x \in S$, allora $f$ e $g$ sono omotope.
:::

::: proof
*Vicino a $S$.* Sia $\zeta \colon S^k \setminus \{-p\} \to \mathbb{R}^k$ la proiezione stereografica da $-p$, in modo che $\zeta(p) = \mathbf{0}$. Scegli un tubo $e \colon S \times \mathbb{R}^k \to M$ per il riferimento che $f$ e $\zeta$ definiscono, in modo che la derivata di $\mathbf{u} \mapsto \zeta(f(e(x, \mathbf{u})))$ in $\mathbf{0}$ sia l'identità. Se il numero $\varepsilon > 0$ è abbastanza piccolo, $f(e(x, \mathbf{u})) \neq -p$ per $|\mathbf{u}| \leq \varepsilon$, poiché $S$ è compatta. Per questi $\mathbf{u}$ e $0 < t \leq 1$ poni
$$ F_t(x, \mathbf{u}) = \tfrac{1}{t} \, \zeta\bigl( f(e(x, t\mathbf{u})) \bigr) , \qquad F_0(x, \mathbf{u}) = \mathbf{u} . $$ {#eq:cobd-blow-up}
L'applicazione $F$ è liscia in $(t, x, \mathbf{u})$, poiché $\zeta(f(e(x, \mathbf{u}))) = A(x, \mathbf{u}) \mathbf{u}$ con una matrice liscia $A$ e $A(x, \mathbf{0}) = I$. Per $\mathbf{u} \neq \mathbf{0}$ e per ogni $t$ essa non è nulla, poiché $f^{-1}(p) = S$. Sia $\eta \colon [0, \varepsilon] \to [0, 1]$ continua, uguale a $0$ su $[0, \varepsilon/2]$ e uguale a $1$ in $\varepsilon$. Modifica $f$ nel tubo $|\mathbf{u}| \leq \varepsilon$ in $\zeta^{-1}(F_{\eta(|\mathbf{u}|)}(x, \mathbf{u}))$. Le applicazioni con $(1 - s) + s\eta$ al posto di $\eta$, per $0 \leq s \leq 1$, formano un'omotopia da $f$ alla nuova applicazione $f'$. È costante fuori dal tubo e $f'^{-1}(p) = S$. Per $|\mathbf{u}| \leq \varepsilon/2$ si ha $f'(e(x, \mathbf{u})) = \zeta^{-1}(\mathbf{u})$. Fai lo stesso con $g$, con lo stesso tubo e un $\varepsilon$ comune. Questo è possibile poiché $dg = df$ su $S$. Ora $f' = g'$ nel tubo di raggio $\varepsilon/2$.

*Lontano da $S$.* Sul resto $M_0$ di $M$ tutte e due le immagini evitano $p$. L'insieme $S^k \setminus \{p\}$ è diffeomorfo a $\mathbb{R}^k$. In $\mathbb{R}^k$ i segmenti tra i valori di $f'$ e $g'$ danno un'omotopia, che è costante su $\partial M_0$, dove le applicazioni coincidono. Quindi $f' \simeq g'$.
:::

::: proof (Dimostrazione del teorema)
*Passo 1. La classe è ben definita.* Siano $f$ e $g$ lisce e omotope, tutte e due con il valore regolare $y$, e prendiamo la stessa base in $y$. Per il @cor:trnv-smooth-homotopy esiste un'omotopia liscia $F \colon [0, 1] \times M \to S^k$, e possiamo supporla costante in $t$ vicino a $t = 0$ e vicino a $t = 1$. Lì $F$ è trasversale a $y$. Per il @thm:trnv-extension modifichiamo $F$ lontano dagli estremi in modo che $F$ e $\partial F$ siano trasversali a $y$ ovunque. Per il @thm:trnv-preimage-boundary $W = F^{-1}(y)$ è una sottovarietà compatta con $\partial W = W \cap (\{0,1\} \times M)$. Con il riferimento che $F$ manda sulla base scelta, si tratta di un cobordismo con framing.

Due basi positive in $y$ sono collegate da un cammino di basi. Lungo $[0, 1] \times f^{-1}(y)$ questo cammino dà un'omotopia di riferimenti. Infine sia $y'$ un altro valore regolare. Esiste un cammino liscio $R_t$ in $SO(k+1)$ dall'identità a una rotazione con $R_1(y) = y'$. Le applicazioni $f$ e $R_1 \circ f$ sono omotope, e $(R_1 \circ f)^{-1}(y') = f^{-1}(y)$, con lo stesso riferimento per la base $dR_1(b')$. Quindi $f$ dà in $y'$ la classe che $R_1 \circ f$ vi dà, e questa è quella di $f$ in $y$.

*Passo 2. Suriettività.* La classe di $(S, v)$ proviene dall'applicazione $f_{S,v}$.

*Passo 3. Iniettività.* Siano $f$ e $g$ applicazioni lisce le cui fibre con framing sono cobordanti. Con una rotazione come nel Passo 1 possiamo supporre che tutte e due le fibre in $p$ abbiano la base $b$. Le chiamiamo $(S_0, v)$ e $(S_1, v')$, e sia $(W, w)$ un cobordismo con framing. Aggiungiamo a $W$ i prodotti $(-\infty, 0] \times S_0$ e $[1, \infty) \times S_1$. Il risultato $W^+$ è una sottovarietà con framing di $\mathbb{R} \times M$ senza bordo. Non è compatta, ma è un insieme chiuso. Vediamo $\mathbb{R} \times M$ dentro un certo $\mathbb{R} \times \mathbb{R}^K$. Sia $e_0 \colon \nu_{W^+} \to \mathbb{R} \times M$ un tubo con le due proprietà del @thm:tubn-tubular, sia $\bar{w}_i(x)$ la parte di $w_i(x)$ normale a $W^+$, e sia
$$ e \colon W^+ \times \mathbb{R}^k \to \mathbb{R} \times M , \qquad e(x, \mathbf{u}) = e_0 \Bigl( x , \ \pi \sum_{i=1}^{k} u_i \bar{w}_i(x) \Bigr) . $$
Al di fuori di un insieme compatto $W^+$ è un prodotto, e lì i campi $\bar{w}_i$ non dipendono da $t$. Quindi le loro lunghezze sono limitate, e $e$ manda $\{ |\mathbf{u}| \leq 1 \}$ su un insieme chiuso di un tubo chiuso. Per la proprietà 2 questa immagine è chiusa in $\mathbb{R} \times M$. Quindi l'@eq:cobd-collapse-map dà un'applicazione liscia $G \colon \mathbb{R} \times M \to S^k$ con $G^{-1}(p) = W^+$. Per la proprietà 1 la derivata di $e$ rispetto a $u_i$ in $(x, \mathbf{0})$ è $\pi \bar{w}_i(x)$, e $dc_{\mathbf{0}}$ manda la base standard su $\pi b$. Quindi $dG(w_i) = dG(\bar{w}_i) = b_i$.

Le restrizioni $G_0$ e $G_1$ a $\{0\} \times M$ e $\{1\} \times M$ sono omotope. I vettori $w_i = v_i$ in $t = 0$ sono tangenti a $\{0\} \times M$. Quindi $G_0$ ha il valore regolare $p$ con la fibra con framing $(S_0, v)$, la stessa di $f$. Poiché $df$ e $dG_0$ sono nulli su $TS_0$, coincidono nei punti di $S_0$. Per il @lem:cobd-same-frame si ha $f \simeq G_0$ e allo stesso modo $g \simeq G_1$. Quindi $f \simeq g$.
:::

Per $k > m$ tutti e due gli insiemi hanno un solo elemento. Per $k = m$ le sottovarietà con framing sono insiemi finiti di punti con un segno, se $M$ è connessa e orientata. Per il @thm:oint-hopf-degree la classe è la somma dei segni, cioè il grado. Se $M$ è connessa e non orientabile, un punto può percorrere un laccio che ruota il suo riferimento. Allora resta solo il numero dei punti modulo $2$. L'@exr:cobd-points dimostra tutti e due i risultati dal teorema di questa sezione, per $m \geq 2$.

::: pitfall pit:cobd-frame (Il riferimento è una parte dei dati)
L'insieme vuoto e una circonferenza in $S^3$ possono essere cobordanti con framing oppure no. Questo dipende dal riferimento della circonferenza, e un disegno della circonferenza non lo mostra. Inoltre, una $W$ compatta con $\partial W = S$ non basta per avere $[S, v] = 0$. La varietà $W$ deve stare in $[0, 1] \times M$ e il riferimento deve prolungarsi su di essa.
:::

## L'invariante di Hopf è un numero di allacciamento

Sia $n \geq 2$ e sia $f \colon S^{2n-1} \to S^n$. Le fibre di due valori regolari sono sottovarietà con framing, disgiunte, di dimensione $n - 1$ in una sfera di dimensione $2(n-1) + 1$. Questa è la dimensione in cui due varietà si possono allacciare. G5 ha un altro numero per $f$: nello spazio $C_f = S^n \cup_f D^{2n}$ il generatore $a \in H^n(C_f)$ ha quadrato $a \smile a = H(f) \, b$ (@def:cup-hopf-invariant). I due numeri sono uguali.

*Allacciamento in una sfera.* Siano $K, L \subset S^{2n-1}$ sottovarietà chiuse orientate, disgiunte, di dimensione $n - 1$. Scegli un punto $z$ esterno a tutte e due e un diffeomorfismo $S^{2n-1} \setminus \{z\} \to \mathbb{R}^{2n-1}$ che conservi l'orientazione, una proiezione stereografica da $z$, con una riflessione se necessario. Sia $\operatorname{lk}(K, L)$ il numero di allacciamento delle immagini (la @def:oint-linking-number). Un altro punto $z'$ dà lo stesso numero. Infatti $K \cup L$ ha codimensione $n \geq 2$, quindi per la @prop:trnv-complement un cammino nel suo complementare porta da $z$ a $z'$. Le rotazioni trasportano le proiezioni lungo questo cammino, e il grado nella definizione non cambia. Per lo stesso motivo $\operatorname{lk}(K, L)$ non cambia se $K$ e $L$ si muovono restando disgiunte.

*Il generatore $b$.* Il segno di $b$ è una scelta. Orientiamo $D^{2n}$ come sottoinsieme di $\mathbb{R}^{2n}$ e $S^{2n-1}$ come suo bordo. Prendi il generatore $b \in H^{2n}(C_f) \cong \mathbb{Z}$ che vale $1$ sulla cella $D^{2n}$ con questa orientazione.

::: proposition prop:cobd-hopf-linking (L'invariante di Hopf conta gli allacciamenti) {lean="none: Mathlib has no Hopf invariant and no linking number"}
Sia $n \geq 2$, sia $f \colon S^{2n-1} \to S^n$ liscia e siano $y \neq y'$ valori regolari. Con le orientazioni delle controimmagini e il generatore $b$ sopra,
$$ H(f) = \operatorname{lk}\bigl( f^{-1}(y), f^{-1}(y') \bigr) . $$ {#eq:cobd-hopf-linking}
:::

Quindi questo numero di allacciamento è un invariante omotopico. Per la dimostrazione siano $\omega$ e $\omega'$ delle $n$-forme su $S^n$ con integrale $1$. Poiché $H^n(S^{2n-1}) = 0$, esiste una $(n-1)$-forma $\alpha$ su $S^{2n-1}$ tale che $d\alpha = f^*\omega$. Sia
$$ J(\omega, \omega') = \int_{S^{2n-1}} \alpha \wedge f^*\omega' . $$ {#eq:cobd-hopf-integral}
Un'altra scelta di $\alpha$ differisce da questa per una forma chiusa, che è esatta poiché $H^{n-1}(S^{2n-1}) = 0$. Per il teorema di Stokes l'integrale non cambia.

::: proof (Passo 1. L'integrale è $H(f)$)
*Una varietà invece di $C_f$.* Ci servono forme differenziali, e $C_f$ non è una varietà. Per $N$ grande sia $S^{2n-1} \subset S^{N-1}$ la sfera standard e prendiamo l'embedding di $S^{2n-1}$ in $S^n \times S^{N-1}$ con $x \mapsto (f(x), x)$. Il fibrato normale dell'immagine è $f^*TS^n$ più un fibrato banale di rango $N - 2n \geq 1$. Il fibrato $TS^n$ più un fibrato in linea banale è banale, quindi il fibrato normale è banale. Perciò possiamo attaccare un manico di indice $2n$ a $S^n \times D^N$ lungo questa sfera. Per il @lem:hndl-core il risultato $X$ è omotopicamente equivalente a $S^n \times D^N$ con l'anima attaccata. Facciamo restringere $D^N$ al suo centro: questo dà un'equivalenza omotopica $C_f \simeq X$ che è $i(y) = (y, \mathbf{0})$ su $S^n$. Su $D^{2n}$ è un'applicazione $\Psi$ con $\Psi|_{S^{2n-1}} = i \circ f$. Per il @thm:trnv-whitney-approximation prendiamo $\Psi$ liscia, senza cambiarla vicino al bordo, dove è $(f(x/|x|), r(|x|) \, x)$ con una funzione $r$ uguale a $0$ vicino a $1$.

*Il quadrato.* Sia $A$ una $n$-forma chiusa sull'interno di $X$ la cui classe corrisponde a $a$. La sua restrizione $\omega = i^*A$ ha integrale $1$, e $\beta = \Psi^*A$ è una forma chiusa su $D^{2n}$ con $\beta = f^*\omega$ sul bordo. Il teorema di De Rham (il @thm:drc-de-rham) trasforma $a \smile a$ in $A \wedge A$. Il generatore di $H_{2n}(C_f)$ per cui $b$ vale $1$ è la classe di un ciclo costituito dalla cella $D^{2n}$ e da una $2n$-catena in $S^n$. Una forma di grado $2n$ è $0$ su $S^n$. Quindi $H(f) = \int_{D^{2n}} \beta \wedge \beta$. Poiché $D^{2n}$ è contraibile, $\beta = d\hat\alpha$. Allora $\beta \wedge \beta = d(\hat\alpha \wedge \beta)$, e il teorema di Stokes dà $H(f) = J(\omega, \omega)$.

*Altre forme.* Sia $\omega_1 = \omega + d\xi$. Allora $\alpha + f^*\xi$ corrisponde a $\omega_1$, e $\int f^*\xi \wedge f^*\omega' = \int f^*(\xi \wedge \omega') = 0$, poiché il grado $2n - 1$ è maggiore di $n$. Quindi $J$ non dipende dalla prima forma. Per il teorema di Stokes $J(\omega, \omega') = (-1)^n \int f^*\omega \wedge \alpha'$ con $d\alpha' = f^*\omega'$, e questo è $J(\omega', \omega)$ a meno di un segno che dipende solo da $n$. Quindi $J$ non dipende nemmeno dalla seconda forma, e $J(\omega, \omega') = H(f)$ per ogni $\omega$, $\omega'$ con integrale $1$.
:::

::: proof (Passo 2. L'integrale è un numero di allacciamento)
Sia $K = f^{-1}(y)$ e $K' = f^{-1}(y')$. Se uno di essi è vuoto, una forma che è $0$ fuori da un piccolo disco attorno al suo punto ha pullback $0$ e tutti e due i membri sono $0$. Supponi tutti e due non vuoti. Scegli dischi piccoli disgiunti $B$ e $B'$ attorno a $y$ e $y'$ e forme $\omega$ e $\omega'$ che sono $0$ fuori da $B$ e $B'$. Se $B'$ è piccolo, $f^{-1}(B')$ è un tubo di $K'$ su cui $f$ è la proiezione su $B'$ (@thm:tubn-ehresmann). Quindi $f^*\omega'$ è una forma duale di $K'$, nel senso della Sezione 4.6. Su questo tubo $d\alpha = f^*\omega = 0$. Per la @prop:oint-dual-form relativa al tubo, e con $\alpha \wedge f^*\omega' = (-1)^{n(n-1)} f^*\omega' \wedge \alpha = f^*\omega' \wedge \alpha$,
$$ J(\omega, \omega') = \int_{K'} \alpha . $$ {#eq:cobd-period}

*Due omomorfismi.* Sia $E = S^{2n-1} \setminus f^{-1}(\operatorname{int} B)$, con $f^{-1}(B)$ un tubo chiuso di $K$. Su $E$ la forma $\alpha$ è chiusa, quindi $z \mapsto \int_z \alpha$ è un omomorfismo $H_{n-1}(E) \to \mathbb{R}$. Il numero di allacciamento con $K$ è un altro omomorfismo. Per vederlo, togli un punto, il che non cambia $H_{n-1}(E)$, e sia $\mu$ una forma di integrale $1$ su $S^{2n-2}$. Il numero di allacciamento è il grado di un'applicazione $\psi \colon K \times L \to S^{2n-2}$ (@def:oint-linking-number), quindi è $\int_{K \times L} \psi^*\mu$ per il @lem:oint-degree-homology su ogni componente connessa di $K \times L$. Se integriamo prima su $K$, rimane una $(n-1)$-forma chiusa sul complementare di $K$, che non dipende da $L$. Così $\operatorname{lk}(K, L)$ è l'integrale di questa forma su $L$.

*Basta verificare su piccole sfere.* Il gruppo $H_{n-1}(E)$ è generato dai bordi $\partial D_j$ dei dischi normali, uno per ogni componente di $K$. Per vederlo, considera la successione esatta di $(S^{2n-1}, E)$. Poiché $H_{n-1}(S^{2n-1}) = 0$, l'applicazione $H_n(S^{2n-1}, E) \to H_{n-1}(E)$ è suriettiva. Per il teorema di escissione (@thm:exc-excision) il primo gruppo è $H_n(K \times (D^n, S^{n-1})) \cong H_0(K)$, con le classi dei dischi normali come base.

*La verifica.* Sia $D_j$ un disco normale di $K$, con l'orientazione per cui $f \colon D_j \to B$ conserva l'orientazione. Allora $\int_{\partial D_j} \alpha = \int_{D_j} f^*\omega = 1$. Il disco $D_j$ incontra $K$ in un punto $x$, e $T_xD_j$ seguito da $T_xK$ dà l'orientazione della sfera, per la regola della controimmagine. Quindi la @prop:oint-linking-bound dà $\operatorname{lk}(\partial D_j, K) = (-1)^n$. Per l'@eq:oint-linking-swap si ha $\operatorname{lk}(K, \partial D_j) = (-1)^{n \cdot n} (-1)^n = 1$. I due omomorfismi coincidono sui generatori, quindi sono uguali. Per $K'$ questo dice che $\int_{K'} \alpha = \operatorname{lk}(K, K')$.
:::

Per $n$ dispari tutti e due i membri sono $0$. Il quadrato di $a$ è il suo opposto, e $\operatorname{lk}(K', K) = -\operatorname{lk}(K, K')$, mentre una rotazione di $S^n$ scambia $y$ e $y'$.

::: example ex:cobd-hopf (L'applicazione di Hopf)
Sia $h \colon S^3 \to S^2 = \mathbb{C}P^1$, $h(z_1, z_2) = [z_1 : z_2]$, l'applicazione dell'@eq:cup-hopf-map. Le fibre sono le circonferenze $\{ e^{i\theta} (z_1, z_2) \}$. Sia $\nu$ il vettore uscente in un punto $x \in S^3$. La retta complessa per $x$ ha base positiva $(\nu, i\nu)$. La derivata $dh$ manda il complementare di questa retta in $\mathbb{C}^2$ in $T\mathbb{C}P^1$ e conserva l'orientazione complessa. Così l'ordine «prima lo spazio normale, poi la fibra» dà la direzione $i\nu$ sulla fibra: essa percorre la fibra con $\theta$ crescente.

Prendi $K = \{ z_2 = 0 \}$ e $K' = \{ z_1 = 0 \}$. Sia $z_1 = x_1 + ix_2$ e $z_2 = x_3 + ix_4$. La proiezione $(x_1, x_2, x_3)/(1 - x_4)$ dal punto $\mathbf{e}_4$ conserva l'orientazione. Manda $K$ sulla circonferenza unitaria del piano, in senso antiorario. $K'$ va sul terzo asse, diretto verso l'alto, e il punto $\mathbf{e}_4$ sta su $K'$. Sposta $K'$ su una fibra vicina ad essa. L'immagine è una grande circonferenza che attraversa una volta il disco unitario verso l'alto. Quindi $\operatorname{lk}(K, K') = 1$. Questo è il link dell'@ex:oint-hopf-link con una circonferenza nell'altra direzione, e la @fig:cobd-hopf lo mostra. Perciò $H(h) = 1$, in accordo con il @thm:cup-hopf-map: la cella è una parte di $\mathbb{C}P^2$ con la sua orientazione complessa, e lì $a \smile a$ è il generatore positivo.
:::

::: figure fig:cobd-hopf {fig=g9-cobd-hopf width=0.8}
Due fibre dell'applicazione di Hopf dopo una proiezione stereografica. La fibra $K$ è la circonferenza unitaria e delimita il disco piatto $D$. La fibra $K'$ attraversa $D$ una volta, verso l'alto. Quindi il numero di allacciamento è $1$.
:::

## Applicazioni da una sfera alla sfera di una dimensione in meno

Ora determiniamo tutte le classi di omotopia di applicazioni $S^{n+1} \to S^n$ per $n \geq 2$. Per il @thm:cobd-pontryagin esse sono le classi di link con framing: unioni disgiunte di circonferenze in $S^{n+1}$ con un riferimento di $n$ vettori. G10 definisce il gruppo $\pi_m(S^k)$ e dimostra che per $k \geq 2$ i suoi elementi sono le classi di omotopia di applicazioni $S^m \to S^k$. La somma di due link con framing in questo gruppo è la loro unione, dopo averli spostati in due palle disgiunte. Usiamo la notazione $\pi_{n+1}(S^n)$ per l'insieme delle classi con questa somma.

*Giri di un riferimento.* Sia $K$ una circonferenza con un riferimento positivo $v$, in modo che $(v, \text{vettore tangente})$ sia positivo. Un laccio $g \colon K \to SO(n)$ determina un nuovo riferimento $v \cdot g$. La classe di $v \cdot g$ a meno di omotopia dipende dalla classe di $g$ in $\pi_1(SO(n))$. Ci serve questo gruppo.

::: lemma lem:cobd-rotations (Lacci di rotazioni) {lean="none: Mathlib has no fundamental group of the rotation groups"}
$\pi_1(SO(2)) = \mathbb{Z}$ e $\pi_1(SO(n)) = \mathbb{Z}/2$ per $n \geq 3$. L'inclusione $SO(n) \to SO(n+1)$ è suriettiva su $\pi_1$ per $n \geq 2$ ed è un isomorfismo per $n \geq 3$. Quindi un giro completo in un piano genera ognuno di questi gruppi.
:::

::: proof
$SO(2)$ è una circonferenza. Per la @prop:covr-so3 si ha $\pi_1(SO(3)) = \mathbb{Z}/2$ e la classe non banale è il giro completo attorno a un asse. Quindi $\pi_1(SO(2)) \to \pi_1(SO(3))$ è suriettiva.

Sia $n \geq 3$ e sia $q \colon SO(n+1) \to S^n$ che manda $A$ in $A\mathbf{e}_{n+1}$. Questa è una submersione e $q^{-1}(\mathbf{e}_{n+1}) = SO(n)$. Su $S^n \setminus \{-\mathbf{e}_{n+1}\}$ esiste una sezione liscia $\sigma$: sia $\sigma(y)$ la rotazione nel piano generato da $\mathbf{e}_{n+1}$ e $y$ che porta $\mathbf{e}_{n+1}$ in $y$, e $\sigma(\mathbf{e}_{n+1}) = I$. Quindi $(y, B) \mapsto \sigma(y)B$ è un diffeomorfismo da $(S^n \setminus \{-\mathbf{e}_{n+1}\}) \times SO(n)$ su $SO(n+1) \setminus Z$ con $Z = q^{-1}(-\mathbf{e}_{n+1})$. Il primo fattore è contraibile, quindi $SO(n) \to SO(n+1) \setminus Z$ è un isomorfismo su $\pi_1$. La codimensione di $Z$ è $n \geq 3$. Per la @prop:trnv-complement $SO(n+1) \setminus Z \to SO(n+1)$ è anch'esso un isomorfismo su $\pi_1$.
:::

*I riferimenti si prolungano da tutte le circonferenze tranne una.* Sia $P \subset [0, 1] \times S^{n+1}$ una superficie compatta orientata da $K$ a $K'$, un prodotto vicino agli estremi. Supponi che ogni componente di $P$ incontri $K'$. Allora *ogni *frame* positivo di $K$ si prolunga a un *frame* di $P$*. Poiché $P$ è orientata, hanno senso i *frame* positivi del suo fibrato normale. Se una componente di $P$ non incontra $K$, togli da essa un piccolo disco, con un *frame* lì. Per la @prop:hndl-one-zero-handle il resto proviene da un collare di $K$, e dalle circonferenze di questi piccoli dischi, per manici di indice $1$. Un disco ammette un *frame* normale. Su un manico $D^1 \times D^1$ il *frame* è dato ai due estremi e si prolunga poiché $SO(n)$ è connesso. Quindi i cobordismi con *frame* sono facili da costruire. Usiamo la *circonferenza banale* $U$, una circonferenza tonda in $S^{n+1}$.

::: lemma lem:cobd-one-circle (Una circonferenza basta) {lean="none: Mathlib has no framed submanifolds"}
Sia $n \geq 2$. Ogni link con framing in $S^{n+1}$ è cobordante con framing alla circonferenza banale $U$ con un certo riferimento positivo.
:::

::: proof
Dal link vuoto a $U$ esiste il cobordismo costituito da un singolo disco in $[0, 1] \times S^{n+1}$. Quindi sia $K \neq \emptyset$. Per l'osservazione sui riferimenti serve una superficie orientata $P$ da $K$ a $U$ tale che ogni sua componente incontri $U$.

Sia $n \geq 3$. Sia $P$ una sfera privata di dischi aperti, con una circonferenza di bordo per ogni componente di $K$ e uno per $U$. Poiché $S^{n+1}$ è semplicemente connessa, le inclusioni delle circonferenze si prolungano a un'applicazione $P \to S^{n+1}$. Insieme a una funzione a valori in $[0, 1]$, con valori in $(0, 1)$ lontano da $\partial P$, si ottiene un'applicazione in $[0, 1] \times S^{n+1}$. Rendiamo questa un prodotto con embedding vicino agli estremi. Sia $P_0$ l'insieme $P$ privato di due stretti collari. L'applicazione manda $P_0$ in $(0, 1) \times S^{n+1}$, una varietà senza bordo di dimensione $n + 2 \geq 5$. Per la @prop:trnv-discs, usando la sua seconda parte per i due collari, una piccola variazione dell'applicazione su $P_0$, lontano da $\partial P_0$, la trasforma in un embedding che non incontra i collari.

Sia $n = 2$. Prima uniamo due componenti $K_1$ e $K_2$ con una striscia. Prendi un arco incorporato in $S^3$ da $K_1$ a $K_2$ che non incontra di nuovo $K$, e una striscia sottile lungo di esso. Agli estremi la striscia sta lungo $K_1$ e $K_2$, con un lato nel verso di uno e l'altro contro il verso dell'altro. Possiamo ruotare la striscia attorno all'arco in modo che ciò valga a tutti e due gli estremi. Aggiungi la striscia a $[0, \tfrac12] \times K$ al livello $\tfrac12$. Il nuovo bordo superiore è un link con una componente in meno. Dopo un numero finito di strisce $K$ è un nodo. Per il @lem:hndl-seifert il nodo è il bordo di una superficie compatta orientata in $S^3$. Sia $F$ la componente della superficie con questo bordo, ed elimina un piccolo disco da $F$. Il suo bordo è una piccola circonferenza, che possiamo spostare in $U$. Sia $t$ una funzione sul resto di $F$ che cresce da $0$ su $K$ fino a $1$ sulla piccola circonferenza, senza punti critici vicino a tutte e due. I punti $(t(x), x)$ formano la superficie $P$, dopo una modifica vicino agli estremi che la rende lì un prodotto.
:::

Fissa un riferimento positivo $u_0$ di $U$ che si prolunga su un disco in $[0, 1] \times S^{n+1}$ con bordo $\{0\} \times U$. Quindi $(U, u_0)$ corrisponde all'applicazione costante. Per il lemma ogni link con framing è cobordante con framing a $(U, u_0 \cdot g)$ per un laccio $g$, e la classe dipende solo da $[g] \in \pi_1(SO(n))$. La @fig:cobd-twist mostra i primi due riferimenti.

::: figure fig:cobd-twist {fig=g9-cobd-twist width=0.95}
Due riferimenti di una circonferenza banale nello spazio. Disegniamo solo il primo vettore $v_1$ e la curva parallela $U^+$ delle sue punte. (a) La curva $U^+$ non è allacciata a $U$, e la circonferenza corrisponde all'applicazione costante. (b) Il riferimento compie un giro, $\operatorname{lk}(U, U^+) = 1$, e la circonferenza corrisponde all'applicazione di Hopf.
:::

::: theorem thm:cobd-hopf-classes (Applicazioni dalla sfera di una dimensione in più) {lean="none: Mathlib has no higher homotopy groups of spheres"}
1. $\pi_3(S^2) \cong \mathbb{Z}$ con l'invariante di Hopf. La classe di un link con framing $K$ è il numero di allacciamento $\operatorname{lk}(K, K^+)$, dove $K^+$ è $K$ spostato leggermente lungo $v_1$. L'applicazione di Hopf è un generatore.
2. $\pi_{n+1}(S^n) \cong \mathbb{Z}/2$ per $n \geq 3$. La classe non nulla è la circonferenza $U$ il cui riferimento compie un giro.
:::

::: proof (Parte 1)
Sia $f \colon S^3 \to S^2$ liscia, $K = f^{-1}(y)$ con il suo riferimento $v$. Per $y'$ vicino a $y$ nella direzione di $b_1'$ la fibra $f^{-1}(y')$ è $K^+$, a meno di un piccolo movimento nel complementare di $K$, poiché $f$ è la proiezione di un tubo $K \times D^2$ vicino a $K$. Quindi $H(f) = \operatorname{lk}(K, K^+)$ per la @prop:cobd-hopf-linking. Questo numero dipende solo dalla classe di omotopia di $f$, quindi solo dalla classe di cobordismo con framing di $K$.

Per il @lem:cobd-one-circle basta trovare il numero di $(U, u_0 \cdot g_d)$, dove $g_d$ compie $d$ giri. Per $d = 0$ è $0$, poiché l'applicazione costante ha $H = 0$. Se $v_1$ compie $d$ giri in più, la curva parallela $U^+$ avvolge $d$ volte in più attorno a $U$ nel piccolo toro attorno a $U$. La sua classe in $H_1(S^3 \setminus U)$ varia di $d$ volte la piccola circonferenza attorno a $U$. Nella dimostrazione della @prop:cobd-hopf-linking abbiamo visto che $\operatorname{lk}(U, \cdot)$ è un omomorfismo che vale $\pm 1$ su questa circonferenza. Quindi il numero è $\pm d$ e, con il verso giusto dei giri, è $d$. Quindi $H$ è iniettiva e assume ogni valore intero. Per due link in palle disgiunte i numeri si sommano, poiché curve in palle disgiunte hanno numero di allacciamento $0$. L'applicazione di Hopf ha $H = 1$.
:::

Per $n \geq 3$ il lemma lascia al massimo due classi. Per vedere che sono diverse serve un invariante. Sia $K$ un link con framing in $S^{n+1}$. Prendi un punto $\infty$ della sfera che non sta su $K$, e considera $K$ in $\mathbb{R}^{n+1} = S^{n+1} \setminus \{\infty\}$. In ogni punto di una componente $K_j$ il riferimento $v$ e il vettore tangente formano insieme una base positiva di $\mathbb{R}^{n+1}$. Per il metodo di Gram e Schmidt si ottiene una matrice in $SO(n+1)$. Sia $\delta_j \in \pi_1(SO(n+1)) = \mathbb{Z}/2$ la classe di questo laccio, e
$$ \delta(K, v) = \sum_j (\delta_j + 1) \in \mathbb{Z}/2 . $$ {#eq:cobd-delta}
Il complementare di $K$ è connesso per la @prop:trnv-complement, quindi la scelta del punto $\infty$ non ha alcun ruolo. Perché l'$1$ per ogni circonferenza? Il vettore tangente di una circonferenza in un piano compie anche lui un giro, e questo giro non ha nulla a che fare con il riferimento.

::: proof (Parte 2)
*Il numero $\delta$ è un invariante.* Sia $(P, w)$ un cobordismo con framing da $(K, v)$ a $(K', v')$. La dimensione di $P$ è $2 < n + 1$, quindi per il @cor:msrd-dense, rispetto all'interno di $P$ e a $\partial P$, esiste un punto di $S^{n+1}$ che non sta nell'immagine di $P$. Lo prendiamo come punto $\infty$. Così $P \subset [0, 1] \times \mathbb{R}^{n+1}$. Le componenti chiuse di $P$ non hanno alcun ruolo. Orientiamo il resto con il riferimento. Sia $r$ il numero di circonferenze di bordo. La superficie $P$ con bordo non vuoto ha una base positiva $(a_1, a_2)$ di $TP$, un riferimento del fibrato tangente: è un disco con manici di dimensione 1, e $SO(2)$ è connesso. La base $(w, a_1, a_2)$ definisce un'applicazione $P \to SO(n+2)$. Sul bordo orientato $\partial P$ le classi dei suoi lacci hanno somma $0$. Infatti $\pi_1(SO(n+2))$ è abeliano, quindi coincide con $H_1(SO(n+2))$, e $[\partial P]$ è $0$ in $H_1(P)$.

Su una circonferenza di bordo confronta $(a_1, a_2)$ con $(o, \tau)$, il vettore uscente e il vettore tangente. Sia $\rho_j$ il numero di giri di $(o, \tau)$ rispetto a $(a_1, a_2)$. La base $(w, o, \tau)$ differisce da $(w, a_1, a_2)$ di $\rho_j$ giri in un piano. Agli estremi $o = \pm \partial_t$ è costante. Quindi il laccio di $(w, o, \tau)$ in $SO(n+2)$ è l'immagine del laccio di $(v, \tau)$ in $SO(n+1)$, a meno di un cambio costante di base. Per il @lem:cobd-rotations ha classe $\delta_j$, e il segno della direzione di $\tau$ non ha alcun ruolo in $\mathbb{Z}/2$. Quindi $\sum_j \delta_j = \sum_j \rho_j$ modulo $2$.

*I giri.* Incolla un disco a ogni circonferenza di bordo di $P$. Si ottiene una superficie chiusa orientabile $\hat P$. Il campo $o$ su $\partial P$ si prolunga a un campo su $\hat P$ con zeri isolati: in ogni disco con il campo $-\mathbf{x}$, e in $P$ grazie a $(a_1, a_2)$ e al @thm:trnv-extension. In ogni disco l'indice è $1$. In $P$ la somma degli indici è il grado di $o$ su $\partial P$, scritto nella base $(a_1, a_2)$, per il @thm:oint-boundary. Questa somma è $\sum_j \rho_j$. Per il @thm:oint-poincare-hopf si ha $r + \sum_j \rho_j = \chi(\hat P)$, e questa quantità è pari per una superficie chiusa orientabile. Quindi $\sum_j (\delta_j + 1) = 0$. Le circonferenze di $K$ e $K'$ danno insieme $\delta(K, v) + \delta(K', v') = 0$ in $\mathbb{Z}/2$.

*Le due classi.* L'applicazione costante ha $\delta = 0$, quindi $\delta(U, u_0) = 0$. Se il riferimento compie un giro in più, allora $\delta_j$ cambia del generatore, per il @lem:cobd-rotations. Quindi $\delta(U, u_0 \cdot g_1) = 1$. Per i link in palle disgiunte $\delta$ è additivo.
:::

::: example ex:cobd-two-turns (Due giri si possono annullare)
In $S^4$ prendi la circonferenza $U$ con un riferimento di tre vettori che compie due giri. Per il teorema essa è bordo: esiste una superficie con framing in $[0, 1] \times S^4$ il cui bordo è questa circonferenza. In $S^3$ questo è falso, poiché lì il numero di giri è $\operatorname{lk}(U, U^+) = 2$. Il terzo vettore normale dà lo spazio per annullare i due giri. Il progetto di questo capitolo lo verifica con una striscia.
:::

Il gruppo successivo è più difficile. Un'applicazione $S^{n+2} \to S^n$ è una superficie con framing, e per $n \geq 4$ l'@exr:cobd-arf determina l'invariante che stabilisce se è bordo.

::: check chk:cobd-framed
1. Quale sottovarietà con framing di $S^3$ di codimensione $2$ corrisponde all'applicazione costante? Dinne una vuota e una non vuota.
2. L'applicazione $f \colon S^3 \to S^2$ ha una fibra con due componenti $K_1$, $K_2$ e $\operatorname{lk}(K_1, K_2) = 1$. Il riferimento dà $\operatorname{lk}(K_i, K_i^+) = -1$ per tutte e due. L'applicazione $f$ è omotopa a un'applicazione costante?
3. Una circonferenza nel piano $\mathbb{R}^2 \subset \mathbb{R}^4$ ha il riferimento $(\mathbf{x}, \mathbf{e}_3, \mathbf{e}_4)$. Trova il suo $\delta_1$ e il suo $\delta$. Quale disco spiega il secondo numero?
:::
