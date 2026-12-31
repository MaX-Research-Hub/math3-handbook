---
title: Il differenziale in coordinate
source: content/G4-manifolds/02-tangent-spaces/04-tgt-differential.md
source_hash: "dfdc75c5"
translator: agent
reviewed_by: ""
---

Un'applicazione liscia trasforma curve in curve, quindi dovrebbe trasformare vettori tangenti in vettori tangenti. Con le derivazioni basta una riga. Questa sezione definisce il differenziale di un'applicazione liscia, dimostra la regola della catena e poi usa le carte per introdurre coordinate su ogni spazio tangente. Il risultato è che $\dim T_pM = n$ e che il differenziale è la matrice jacobiana di N2 in queste coordinate.

## Il differenziale

::: definition def:tgt-differential (Differenziale)
Sia $F \colon M \to N$ un'applicazione liscia e $p \in M$. Il **differenziale** di $F$ in $p$ è l'applicazione $dF_p \colon T_pM \to T_{F(p)}N$ definita da
$$ dF_p(v)(f) = v(f \circ F) \qquad \text{per } v \in T_pM , \ f \in C^\infty(N) . $$ {#eq:tgt-differential}
:::

::: lean def:tgt-differential
:::

La funzione $f \circ F$ è liscia su $M$ per la @prop:tgt-composition, quindi il secondo membro ha senso. L'applicazione $dF_p(v)$ è lineare in $f$ ed è una derivazione in $F(p)$:
$$ dF_p(v)(fg) = v\big( (f \circ F)(g \circ F) \big) = f(F(p)) \, dF_p(v)(g) + g(F(p)) \, dF_p(v)(f) . $$
L'applicazione $dF_p$ è lineare in $v$, poiché somma e multipli di derivazioni si definiscono punto per punto. Quindi $dF_p$ è un'applicazione lineare tra gli spazi tangenti. Molti testi scrivono $F_*$ al suo posto e la chiamano pushforward. La @fig:tgt-differential mostra l'immagine che sta dietro la definizione, che la @prop:tgt-velocity-derivation qui sotto rende precisa: $dF_p$ manda la velocità di una curva per $p$ nella velocità della sua immagine.

::: figure fig:tgt-differential {fig=g4-tgt-differential width=1.0}
Il differenziale della carta stereografica $\varphi_N \colon S^2 \setminus \{ N \} \to \mathbb{R}^2$. (a) Una curva $\gamma$ su $S^2$ per un punto $p$, con la sua velocità $\gamma'(0)$ nel piano tangente in $p$. (b) La curva immagine $\varphi_N \circ \gamma$ nel piano, con la sua velocità $d(\varphi_N)_p\big( \gamma'(0) \big)$.
:::

::: theorem thm:tgt-chain-rule (Regola della catena)
Siano $F \colon M \to N$ e $G \colon N \to P$ applicazioni lisce e sia $p \in M$. Allora
$$ d(G \circ F)_p = dG_{F(p)} \circ dF_p . $$ {#eq:tgt-chain-rule}
Inoltre $d(\mathrm{id}_M)_p = \mathrm{id}_{T_pM}$. Se $F$ è un diffeomorfismo, allora $dF_p$ è un isomorfismo, con inverso $d(F^{-1})_{F(p)}$.
:::

::: proof
Per $v \in T_pM$ e $f \in C^\infty(P)$,
$$ d(G \circ F)_p(v)(f) = v(f \circ G \circ F) = dF_p(v)(f \circ G) = dG_{F(p)}\big( dF_p(v) \big)(f) . $$
L'identità dà $d(\mathrm{id})_p(v)(f) = v(f)$. Se $F$ ha l'inversa liscia $F^{-1}$, applica l'@eq:tgt-chain-rule a $F^{-1} \circ F = \mathrm{id}_M$ e a $F \circ F^{-1} = \mathrm{id}_N$.
:::

::: lean thm:tgt-chain-rule
:::

Confronta questo con la regola della catena di N2, dove la dimostrazione richiedeva stime dei resti. Qui tutta l'analisi è raccolta nel @thm:tgt-basis, e la regola della catena è una conseguenza formale della definizione. L'analisi riappare quando calcoliamo $dF_p$ in coordinate.

Il differenziale rispetta anche gli sottoinsiemi aperti. Se $U \subseteq M$ è aperto, allora $F|_U = F \circ \iota$ e $d(F|_U)_p = dF_p \circ d\iota_p$. Con l'identificazione della @prop:tgt-open-subset, $d\iota_p$ è l'identità, quindi $d(F|_U)_p = dF_p$. Possiamo calcolare un differenziale in qualsiasi intorno aperto di $p$.

::: corollary cor:tgt-dimension (La dimensione dello spazio tangente) {lean="none: the proof needs the theorem on the tangent space of Euclidean space, which this library has not stated yet"}
Sia $M$ una varietà liscia di dimensione $n$ e sia $p \in M$. Allora $\dim T_pM = n$.
:::

::: proof
Sia $(U, \varphi)$ una carta liscia in $p$. Per la @prop:tgt-composition, $\varphi \colon U \to \varphi(U)$ è un diffeomorfismo, quindi $d\varphi_p \colon T_pU \to T_{\varphi(p)}\varphi(U)$ è un isomorfismo per il @thm:tgt-chain-rule. Il primo spazio è $T_pM$, per la @prop:tgt-open-subset, e il secondo ha dimensione $n$, per il @thm:tgt-basis.
:::

## Differenziali tra spazi euclidei

Per un insieme aperto $U \subseteq \mathbb{R}^n$ identifichiamo $T_{\mathbf{a}}U$ con $\mathbb{R}^n$ con il @thm:tgt-basis: il vettore $\mathbf{v}$ corrisponde alla derivazione $D_{\mathbf{v}}|_{\mathbf{a}}$. Che cos'è $dF_{\mathbf{a}}$ in questa identificazione?

::: proposition prop:tgt-jacobian (Il differenziale è la matrice jacobiana) {lean="none: this library has the tangent space as the space of derivations at a point, but not this result"}
Siano $U \subseteq \mathbb{R}^n$ e $V \subseteq \mathbb{R}^m$ aperti e sia $F \colon U \to V$ liscia. Allora
$$ dF_{\mathbf{a}}\Big( \frac{\partial}{\partial x^j}\Big|_{\mathbf{a}} \Big) = \sum_{i=1}^m \frac{\partial F^i}{\partial x^j}(\mathbf{a}) \, \frac{\partial}{\partial y^i}\Big|_{F(\mathbf{a})} . $$ {#eq:tgt-jacobian}
Quindi nelle basi di derivate coordinate, $dF_{\mathbf{a}}$ ha la [[jacobian-matrix|matrice jacobiana]] $\big( \partial F^i/\partial x^j(\mathbf{a}) \big)$, e $dF_{\mathbf{a}}(D_{\mathbf{v}}) = D_{\mathbf{w}}$ con $\mathbf{w} = DF(\mathbf{a})\mathbf{v}$, la [[total-derivative|derivata totale]] di N2.
:::

::: proof
Per l'@eq:tgt-basis, il coefficiente di $\partial/\partial y^i$ in $dF_{\mathbf{a}}(\partial/\partial x^j|_{\mathbf{a}})$ è il suo valore sulla funzione coordinata $y^i$. Questo valore è $\partial/\partial x^j|_{\mathbf{a}} (y^i \circ F) = \partial F^i/\partial x^j(\mathbf{a})$.
:::

Quindi per gli insiemi aperti degli spazi euclidei non c'è nulla di nuovo: il differenziale è la derivata totale. La differenza è che $dF_p$ ora ha senso su ogni varietà.

## Vettori tangenti coordinati

Una carta trasforma questo in coordinate su $T_pM$. Sia $(U, \varphi)$ una carta liscia in $p$ e scrivi $\varphi = (x^1, \dots, x^n)$, in modo che le funzioni coordinate $x^i$ siano funzioni lisce su $U$.

::: definition def:tgt-coordinate-vectors (Vettori tangenti coordinati)
I **vettori tangenti coordinati** della carta $(U, \varphi)$ in $p$ sono
$$ \frac{\partial}{\partial x^i}\Big|_p = (d\varphi_p)^{-1}\Big( \frac{\partial}{\partial x^i}\Big|_{\varphi(p)} \Big) , \qquad i = 1, \dots, n . $$
Agiscono su una funzione $f$ definita in un intorno di $p$ con le derivate parziali del suo rappresentante locale:
$$ \frac{\partial}{\partial x^i}\Big|_p f = \frac{\partial \hat{f}}{\partial x^i}\big( \varphi(p) \big) , \qquad \hat{f} = f \circ \varphi^{-1} . $$ {#eq:tgt-coordinate-vector}
:::

::: lean def:tgt-coordinate-vectors
:::

La formula segue dall'@eq:tgt-differential con $F = \varphi^{-1}$, poiché $(d\varphi_p)^{-1} = d(\varphi^{-1})_{\varphi(p)}$. Per il @cor:tgt-dimension e la sua dimostrazione, i vettori tangenti coordinati in $p$ formano una base di $T_pM$. Ogni $v \in T_pM$ è
$$ v = \sum_{i=1}^n v(x^i) \, \frac{\partial}{\partial x^i}\Big|_p , $$ {#eq:tgt-components}
come si vede applicando $d\varphi_p$ e l'@eq:tgt-basis. I numeri $v^i = v(x^i)$ sono le componenti di $v$ nella carta.

::: example ex:tgt-north-pole (Vettori coordinati al polo nord)
Prendi la carta $\varphi_S$ di $S^2$, con $\varphi_S(N) = \mathbf{0}$ e $\varphi_S^{-1}(\mathbf{u}) = (2\mathbf{u}, 1 - s)/(1 + s)$. Sia $f$ una funzione liscia su $\mathbb{R}^3$ e usa la sua restrizione a $S^2$. Per l'@eq:tgt-coordinate-vector e la regola della catena,
$$ \frac{\partial}{\partial u^1}\Big|_N f = \frac{\partial}{\partial u^1} f\big( \varphi_S^{-1}(\mathbf{u}) \big) \Big|_{\mathbf{u} = \mathbf{0}} = \nabla f(N) \cdot \frac{\partial \varphi_S^{-1}}{\partial u^1}(\mathbf{0}) = \nabla f(N) \cdot (2, 0, 0) , $$
poiché $\partial s/\partial u^1 = 2u^1$ si annulla in $\mathbf{0}$. Quindi $\partial/\partial u^1|_N$ agisce come la derivata direzionale lungo $2\mathbf{e}_1$, e $\partial/\partial u^2|_N$ lungo $2\mathbf{e}_2$. Generano il piano $N^\perp$ della @sec:tgt-velocities. Il fattore $2$ dice che la carta $\varphi_S$ riduce le lunghezze di un fattore $2$ vicino a $N$.
:::

## Il differenziale in coordinate

Sia ora $F \colon M \to N$ liscia, con carte $(U, \varphi) = (x^j)$ in $p$ e $(V, \psi) = (y^i)$ in $F(p)$, e con $F(U) \subseteq V$. Sia $\hat{F} = \psi \circ F \circ \varphi^{-1}$. Poiché $F = \psi^{-1} \circ \hat{F} \circ \varphi$ su $U$, la regola della catena e la @prop:tgt-jacobian danno
$$ dF_p\Big( \frac{\partial}{\partial x^j}\Big|_p \Big) = \sum_{i=1}^m \frac{\partial \hat{F}^i}{\partial x^j}\big( \varphi(p) \big) \, \frac{\partial}{\partial y^i}\Big|_{F(p)} . $$ {#eq:tgt-differential-coordinates}
In parole: nelle basi di vettori tangenti coordinati, la matrice di $dF_p$ è la matrice jacobiana del rappresentante locale. Ecco come si calcolano i differenziali in pratica.

::: example ex:tgt-height-differential (Il differenziale della funzione altezza)
Per l'@eq:tgt-height-north, la funzione altezza nella carta $\varphi_N$ è $\hat{h} = (s - 1)/(s + 1)$. Le sue derivate parziali sono
$$ \frac{\partial \hat{h}}{\partial u^i} = \frac{2u^i (s + 1) - 2u^i (s - 1)}{(s + 1)^2} = \frac{4u^i}{(s + 1)^2} . $$
Quindi $dh_p\big( \partial/\partial u^i|_p \big) = 4u^i/(s + 1)^2 \cdot d/dt$, dove $d/dt$ è il vettore coordinato di $\mathbb{R}$. Si annulla solo in $\mathbf{u} = \mathbf{0}$, il polo sud. Nella carta $\varphi_S$ lo stesso calcolo, con $\hat{h} = (1 - s)/(1 + s)$, mostra che $dh$ si annulla nel polo nord e in nessun altro punto di quella carta.
:::

::: example ex:tgt-column-differential (Il gruppo di rotazioni all'identità)
Prendi $F(A) = A\mathbf{e}_3$ dell'@ex:tgt-column, la carta di Cayley $c$ in $I$ con $c(I) = \mathbf{0}$ e la carta $\varphi_S$ in $F(I) = N$. Per $\mathbf{w}$ piccolo, $c^{-1}(\mathbf{w}) = (I - \hat{\mathbf{w}})(I + \hat{\mathbf{w}})^{-1} = I - 2\hat{\mathbf{w}} + O(\lVert \mathbf{w} \rVert^2)$. Poiché $\hat{\mathbf{w}}\mathbf{e}_3 = \mathbf{w} \times \mathbf{e}_3 = (w^2, -w^1, 0)$,
$$ F\big( c^{-1}(\mathbf{w}) \big) = (-2w^2, \, 2w^1, \, 1) + O(\lVert \mathbf{w} \rVert^2) , \qquad \hat{F}(\mathbf{w}) = \varphi_S\big( F(c^{-1}(\mathbf{w})) \big) = (-w^2, \, w^1) + O(\lVert \mathbf{w} \rVert^2) . $$
Quindi la matrice di $dF_I$ è $\begin{pmatrix} 0 & -1 & 0 \\ 1 & 0 & 0 \end{pmatrix}$. Ha rango $2$ e il suo nucleo è generato da $\partial/\partial w^3|_I$. Le curve di rotazioni attorno all'asse $z$ fissano $\mathbf{e}_3$ e le loro velocità formano questo nucleo.
:::

## Il cambio di coordinate

Due carte in $p$ danno due basi di $T_pM$. Che legame c'è tra loro? Applica l'@eq:tgt-differential-coordinates all'applicazione identità, con la carta $\varphi = (x^i)$ sul dominio e $\tilde{\varphi} = (\tilde{x}^j)$ sul codominio. Il rappresentante locale è l'applicazione di transizione $\tilde{\varphi} \circ \varphi^{-1}$.

::: proposition prop:tgt-change-of-coordinates (La regola del cambio di coordinate) {lean="none: this library has the tangent space as the space of derivations at a point, but not this result"}
Siano $(x^i)$ e $(\tilde{x}^j)$ le coordinate di due carte lisce in $p$. Allora
$$ \frac{\partial}{\partial x^i}\Big|_p = \sum_{j=1}^n \frac{\partial \tilde{x}^j}{\partial x^i}(p) \, \frac{\partial}{\partial \tilde{x}^j}\Big|_p , $$ {#eq:tgt-change-basis}
dove $\partial \tilde{x}^j/\partial x^i(p)$ è la derivata parziale dell'applicazione di transizione $\tilde{\varphi} \circ \varphi^{-1}$ in $\varphi(p)$. Le componenti di $v \in T_pM$ si trasformano secondo
$$ \tilde{v}^j = \sum_{i=1}^n \frac{\partial \tilde{x}^j}{\partial x^i}(p) \, v^i . $$ {#eq:tgt-change-components}
:::

::: proof
La prima formula è l'@eq:tgt-differential-coordinates per l'identità di $M$. Per la seconda, $\tilde{v}^j = v(\tilde{x}^j)$ per l'@eq:tgt-components. Scrivi $v = \sum_i v^i \, \partial/\partial x^i|_p$ e applica l'@eq:tgt-coordinate-vector a $f = \tilde{x}^j$.
:::

La regola @eq:tgt-change-components è la seconda via della @sec:tgt-velocities: un vettore tangente ha un vettore di componenti in ogni carta, e questi si trasformano con la matrice jacobiana dell'applicazione di transizione. Questa è la vecchia definizione di vettore contravariante in fisica.

::: example ex:tgt-polar (Coordinate polari)
Su $\mathbb{R}^2$ privato di una semiretta, prendi la carta polare $(r, \theta)$, con $x = r\cos\theta$ e $y = r\sin\theta$. Per l'@eq:tgt-change-basis con $(x^i) = (r, \theta)$ e $(\tilde{x}^j) = (x, y)$,
$$ \frac{\partial}{\partial r} = \cos\theta \, \frac{\partial}{\partial x} + \sin\theta \, \frac{\partial}{\partial y} , \qquad \frac{\partial}{\partial \theta} = -r\sin\theta \, \frac{\partial}{\partial x} + r\cos\theta \, \frac{\partial}{\partial y} . $$
Il vettore $\partial/\partial r$ è il versore che si allontana da $\mathbf{0}$, mentre $\partial/\partial \theta$ ha lunghezza $r$ ed è diretto lungo la circonferenza. Un vettore coordinato dipende dall'intera carta, non solo dalla propria coordinata. Nella carta $(r, \tilde{\theta})$ con $\tilde{\theta} = \theta - r$, il primo vettore coordinato è $\partial/\partial r + \partial/\partial \theta$, poiché lungo una curva con $\tilde{\theta}$ fisso sia $r$ sia $\theta$ crescono con tasso $1$.
:::

La @fig:tgt-coordinate-change mostra due carte di $S^2$ in un punto. La carta stereografica $\varphi_N$ e la carta di longitudine e latitudine danno due basi dello stesso piano.

::: figure fig:tgt-coordinate-change {fig=g4-tgt-coordinate-change width=0.9}
Due basi coordinate di $T_pS^2$ nel punto $p$ di longitudine $\pi/4$ e latitudine $\pi/6$. I vettori $\partial/\partial u^1$ e $\partial/\partial u^2$ provengono dalla carta stereografica $\varphi_N$, e i vettori $\partial/\partial \theta$ e $\partial/\partial \phi$ dalla carta di longitudine $\theta$ e latitudine $\phi$. Le linee della griglia di tutte e due le carte passano per $p$.
:::

## Velocità delle curve

Una curva liscia in $M$ è un'applicazione liscia $\gamma \colon J \to M$ su un intervallo aperto $J$. La sua velocità è l'immagine del versore di $\mathbb{R}$.

::: definition def:tgt-velocity (Velocità di una curva)
Sia $\gamma \colon J \to M$ una curva liscia e $t_0 \in J$. La **velocità di una curva** $\gamma$ in $t_0$ è
$$ \gamma'(t_0) = d\gamma_{t_0}\Big( \frac{d}{dt}\Big|_{t_0} \Big) \in T_{\gamma(t_0)}M . $$
Agisce sulle funzioni con $\gamma'(t_0) f = (f \circ \gamma)'(t_0)$.
:::

::: lean def:tgt-velocity
:::

In una carta $(x^i)$, la curva ha componenti $\hat{\gamma}^i = x^i \circ \gamma$, e l'@eq:tgt-differential-coordinates dà $\gamma'(t_0) = \sum_i (\hat{\gamma}^i)'(t_0) \, \partial/\partial x^i|_{\gamma(t_0)}$. Se $M$ è un insieme aperto di $\mathbb{R}^n$, questo è il solito vettore velocità di N1 e N2.

::: proposition prop:tgt-velocity-derivation (Ogni vettore tangente è una velocità) {lean="none: this library has the tangent space as the space of derivations at a point, but not this result"}
Sia $v \in T_pM$. Esiste una curva liscia $\gamma \colon (-\delta, \delta) \to M$ con $\gamma(0) = p$ e $\gamma'(0) = v$. Se $F \colon M \to N$ è liscia, allora $(F \circ \gamma)'(0) = dF_p(v)$.
:::

::: proof
Sia $(U, \varphi)$ una carta in $p$ e siano $\hat{\mathbf{v}} = (v(x^1), \dots, v(x^n))$ le componenti di $v$. Scegli $\delta > 0$ tale che $\varphi(p) + t\hat{\mathbf{v}} \in \varphi(U)$ per $\lvert t \rvert < \delta$, e poni $\gamma(t) = \varphi^{-1}\big( \varphi(p) + t\hat{\mathbf{v}} \big)$. Le sue componenti sono $\hat{\gamma}^i(t) = x^i(p) + t v^i$, con derivate $v^i$, quindi $\gamma'(0) = v$ per l'@eq:tgt-components. L'ultimo enunciato è la regola della catena: $(F \circ \gamma)'(0) = d(F \circ \gamma)_0(d/dt) = dF_p\big( \gamma'(0) \big)$.
:::

Quindi anche la prima via della @sec:tgt-velocities dà $T_pM$. Due curve per $p$ definiscono la stessa derivazione esattamente quando le loro componenti hanno le stesse derivate in $0$ in una carta, e quindi in ogni carta.

## Insiemi di livello

Confrontiamo ora $T_pM$ con lo spazio tangente di $\mathbb{R}^N$ quando $M$ è un insieme di $\mathbb{R}^N$. L'inclusione $\iota \colon M \to \mathbb{R}^N$ ha un differenziale $d\iota_p \colon T_pM \to T_p\mathbb{R}^N = \mathbb{R}^N$.

::: proposition prop:tgt-level-set (Derivate e velocità coincidono) {lean="none: this library has the tangent space as the space of derivations at a point, but not this result"}
Sia $M \subseteq \mathbb{R}^N$ una varietà liscia $n$-dimensionale le cui carte soddisfano le condizioni del @lem:smf-ambient-charts. Cioè, ogni carta inversa è liscia a valori in $\mathbb{R}^N$, e ogni carta è la restrizione di un'applicazione liscia su un insieme aperto di $\mathbb{R}^N$. Allora $d\iota_p$ è iniettiva e la sua immagine è lo spazio tangente $T_pM$ dell'insieme $M$ nel senso del Capitolo 2 (@def:tangent-space-level-set). Se $M$ è l'insieme di livello $\mathbf{G} = \mathbf{c}$ di un'applicazione liscia $\mathbf{G}$, e $p$ è un punto regolare di $\mathbf{G}$, allora questa immagine è $\ker D\mathbf{G}(p)$.
:::

::: proof
Sia $(U, \varphi)$ una carta in $p$, la restrizione di un'applicazione liscia $\Phi$ su un insieme aperto $O \supseteq U$. Nella carta $\varphi$ e nella carta identità di $\mathbb{R}^N$, il rappresentante locale di $\iota$ è $\varphi^{-1}$, quindi $d\iota_p$ ha matrice $D(\varphi^{-1})(\varphi(p))$. Da $\Phi \circ \varphi^{-1} = \mathrm{id}$ su $\varphi(U)$ e dalla regola della catena di N2, $D\Phi(p) \, D(\varphi^{-1})(\varphi(p)) = I_n$. Quindi $D(\varphi^{-1})(\varphi(p))$ è iniettiva, e così pure $d\iota_p$.

Sia $v \in T_pM$ e prendi $\gamma$ come nella @prop:tgt-velocity-derivation. Allora $d\iota_p(v) = (\iota \circ \gamma)'(0)$, la velocità in $\mathbb{R}^N$ di una curva liscia in $M$, quindi appartiene allo spazio di N2. Viceversa, sia $\mathbf{w} = \mathbf{c}'(0)$ per una curva $\mathbf{c}$ di classe $C^1$ in $M$ con $\mathbf{c}(0) = p$. Intorno a $0$ la curva resta in $U$, e $\varphi \circ \mathbf{c} = \Phi \circ \mathbf{c}$ è di classe $C^1$. Allora $\mathbf{c} = \varphi^{-1} \circ (\varphi \circ \mathbf{c})$, e $\mathbf{w} = D(\varphi^{-1})(\varphi(p)) \, (\varphi \circ \mathbf{c})'(0)$ appartiene all'immagine di $d\iota_p$. L'ultimo enunciato è la @prop:tangent-space-kernel di N2.
:::

Per $S^2$ le condizioni valgono per la dimostrazione del @thm:smf-sphere, quindi $d\iota_p(T_pS^2) = \mathbf{p}^\perp$. D'ora in poi identifichiamo $T_pS^2$ con il piano $\mathbf{p}^\perp$ in questo modo, e così per $S^n$ e per gli altri insiemi di livello del Capitolo 3.

## Calcolare i differenziali

La formula @eq:tgt-differential-coordinates fornisce un algoritmo. Il pacchetto `examples/G4/tangent` calcola una derivazione con una differenza centrale e un differenziale con la matrice jacobiana di un rappresentante locale.

::: algorithm alg:tgt-derivation (Una derivata per differenze centrali)
In ingresso: una funzione liscia $f$ su un insieme aperto di $\mathbb{R}^n$, un punto $\mathbf{x}$, un vettore $\mathbf{v}$ e un passo $h > 0$.

1. Calcola $f(\mathbf{x} + h\mathbf{v})$ e $f(\mathbf{x} - h\mathbf{v})$.
2. Restituisci $\big( f(\mathbf{x} + h\mathbf{v}) - f(\mathbf{x} - h\mathbf{v}) \big)/(2h)$.

In uscita: $D_{\mathbf{v}} f(\mathbf{x})$, con un errore dell'ordine di $h^2$.
:::

```go file=examples/G4/tangent/tangent.go region=derivation
// Derivation returns the derivation at x along v of a function f on an open set of R^n, by the central difference
// (f(x + hv) - f(x - hv))/(2h). Its error is of order h^2 for a smooth f.
func Derivation(f func(x []float64) float64, x, v []float64, h float64) float64 {
    n := len(x)
    plus := make([]float64, n)
    minus := make([]float64, n)
    for i := 0; i < n; i++ {
        plus[i] = x[i] + h*v[i]
        minus[i] = x[i] - h*v[i]
    }
    return (f(plus) - f(minus)) / (2 * h)
}
```

L'errore è dell'ordine di $h^2$ per il teorema di Taylor: i termini dell'ordine $h^2$ in $f(\mathbf{x} \pm h\mathbf{v})$ si cancellano nella differenza. I test lo verificano. In $\mathbf{x} = (0.3, 0.7)$ e $\mathbf{v} = (1, 2)$, per $f = e^x \cos y$, gli errori per $h = 10^{-2}$ e $h = 5 \cdot 10^{-3}$ sono $1.603 \cdot 10^{-4}$ e $4.007 \cdot 10^{-5}$, con rapporto $3.9999$. I test verificano anche la regola di Leibniz @eq:tgt-leibniz per questa derivazione in $1000$ punti casuali, con difetto massimo di $2.24 \cdot 10^{-9}$, e la regola polare dell'@ex:tgt-polar in $200$ punti casuali.

::: algorithm alg:tgt-pushforward (Il differenziale nelle carte)
In ingresso: una carta inversa $\varphi^{-1}$ di $M$, un'applicazione $F \colon M \to N$, una carta $\psi$ di $N$, un punto $\mathbf{x} = \varphi(p)$, le componenti $\mathbf{v}$ di un vettore tangente in $p$ e un passo $h$.

1. Costruisci il rappresentante locale $\hat{F} = \psi \circ F \circ \varphi^{-1}$.
2. Per $j = 1, \dots, n$, calcola la colonna $j$ della matrice jacobiana $J$ di $\hat{F}$ in $\mathbf{x}$ con l'@alg:tgt-derivation lungo $\mathbf{e}_j$.
3. Restituisci $J\mathbf{v}$.

In uscita: le componenti di $dF_p(v)$ nella carta $\psi$, per l'@eq:tgt-differential-coordinates.
:::

```go file=examples/G4/tangent/tangent.go region=pushforward
// Map is a map between open sets of R^n and R^m, such as the local representative psi o F o phi^{-1} of a smooth
// map F between manifolds in the charts phi and psi.
type Map func(x []float64) []float64

// Local returns the local representative psi o F o phi^{-1} of F, from the inverse of the chart phi of the source,
// the map F on the points of the source, and the chart psi of the target.
func Local[P, Q any](phiInv func(x []float64) P, f func(p P) Q, psi func(q Q) []float64) Map {
    return func(x []float64) []float64 { return psi(f(phiInv(x))) }
}

// Jacobian returns the m x n Jacobian matrix of f at x by central differences with the step h: its column j is the
// derivation of the m coordinates of f along the coordinate vector e_j.
func Jacobian(f Map, x []float64, h float64) [][]float64 {
    n := len(x)
    m := len(f(x))
    jac := make([][]float64, m)
    for i := range jac {
        jac[i] = make([]float64, n)
    }
    e := make([]float64, n)
    for j := 0; j < n; j++ {
        e[j] = 1
        for i := 0; i < m; i++ {
            fi := func(y []float64) float64 { return f(y)[i] }
            jac[i][j] = Derivation(fi, x, e, h)
        }
        e[j] = 0
    }
    return jac
}

// Pushforward returns the differential dF_p(v) in coordinates: the Jacobian matrix of the local representative at
// the point x = phi(p), times the coordinate vector v of a tangent vector at p.
func Pushforward(f Map, x, v []float64, h float64) []float64 {
    jac := Jacobian(f, x, h)
    out := make([]float64, len(jac))
    for i, row := range jac {
        for j, a := range row {
            out[i] += a * v[j]
        }
    }
    return out
}
```

I test eseguono l'algoritmo sugli esempi di questo capitolo. Per la funzione altezza in $\mathbf{u} = (1, 0)$, il punto $(1, 0, 0)$, il differenziale è $(1, 0)$, come prevede $4\mathbf{u}/(s + 1)^2$. Per l'applicazione $A \mapsto A\mathbf{e}_3$ in $I$, la matrice jacobiana è quella dell'@ex:tgt-column-differential, e il pushforward di $\partial/\partial w^3$ è $\mathbf{0}$.

::: check chk:tgt-differential
1. Sia $F \colon \mathbb{R}^2 \to \mathbb{R}^2$, $F(x, y) = (x^2 - y^2, 2xy)$. Scrivi $dF_{(1, 1)}(\partial/\partial x)$ nella base $\partial/\partial x, \partial/\partial y$.
2. In coordinate polari, esprimi $\partial/\partial x$ in termini di $\partial/\partial r$ e $\partial/\partial \theta$.
3. Qual è la velocità della curva $\gamma(t) = \varphi_N^{-1}(t, 0)$ in $t = 0$, come vettore di $\mathbb{R}^3$?
:::
