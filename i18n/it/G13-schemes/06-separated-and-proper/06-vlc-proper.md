---
title: Morfismi propri
source: content/G13-schemes/06-separated-and-proper/06-vlc-proper.md
source_hash: "7f2f5245"
translator: agent
reviewed_by: ""
---

## Chiuso per ogni base

L'iperbole $xy = 1$ è un chiuso del piano. La sua ombra sull'asse $y$ è la retta privata dell'origine, e questa non è chiusa (@fig:vlc-not-closed). Quando $y$ tende a $0$, il punto $(1/y, y)$ dell'iperbole va all'infinito nella direzione di $x$. La retta delle $x$ non ha un punto all'infinito che possa accoglierlo.

::: figure fig:vlc-not-closed {fig=g13-vlc-not-closed width=0.95}
L'iperbole $xy = 1$ e la sua proiezione sull'asse $y$. A sinistra: in $\mathbb{A}^1 \times \mathbb{A}^1$ all'ombra manca il punto $0$. A destra: con la retta proiettiva al posto della retta orizzontale, la chiusura dell'iperbole ha un punto in più $\infty$ sopra $y = 0$. L'ombra è l'asse intero. La figura mostra il punto $\infty$ su entrambi i lati, ed è un solo punto.
:::

Il morfismo $\mathbb{A}^1_k \to \operatorname{Spec} k$ è esso stesso un'applicazione chiusa, perché il suo codominio è un punto. Il difetto si vede solo dopo il cambio di base da $\operatorname{Spec} k$ alla retta delle $y$. Perciò la definizione deve parlare di tutti i cambi di base.

::: definition def:vlc-proper (Morfismo proprio)
Sia $f : X \to S$ un morfismo di schemi.

1. $f$ è *chiuso* se $f(Z)$ è chiuso in $S$ per ogni chiuso $Z$ di $X$. È un **morfismo universalmente chiuso** se per ogni morfismo $S' \to S$ il cambio di base $X \times_S S' \to S'$ è chiuso.
2. $f$ è un **morfismo proprio** se è separato, di tipo finito e universalmente chiuso. In tal caso diciamo che $X$ è *proprio su* $S$.
:::

::: lean def:vlc-proper
:::

In topologia un'applicazione continua è [[proper-map|propria]] se le controimmagini di insiemi compatti sono compatte (@def:tcpt-proper). Un'applicazione propria in uno spazio localmente compatto di Hausdorff è chiusa (@prop:tcpt-proper-closed), e ciò resta valido dopo un cambio di base. La definizione per gli schemi mantiene questa conseguenza e la fa diventare la condizione. La definizione di una [[complete-variety|varietà completa]] in G7 richiede che le proiezioni $X \times Y \to Y$ siano chiuse. Lì la @def:mrat-complete tratta le varietà quasi-proiettive, e la @sec:vspc-complete tratta tutte le varietà. Questo è il caso $S = \operatorname{Spec} k$, con le varietà come cambi di base. Nell'@exr:vlc-g7 dimostri che una varietà è completa se il suo schema è proprio su $k$.

::: proposition prop:vlc-finite-proper (Morfismi finiti e la retta affine)
1. I morfismi finiti sono propri. In particolare le immersioni chiuse sono proprie.
2. Per $n \ge 1$ e uno schema non vuoto $S$ il morfismo $\mathbb{A}^n_S \to S$ non è proprio.
:::

::: proof
1. Un morfismo finito è affine, quindi è separato e di tipo finito. Ogni cambio di base è finito per la @prop:mph-finite-local, e i morfismi finiti sono chiusi per la @prop:mph-finite-closed.
2. Sia $s \in S$ e $k = \kappa(s)$. Se $\mathbb{A}^n_S \to S$ fosse proprio, il suo cambio di base lungo $\operatorname{Spec} k[y] \to \operatorname{Spec} k \to S$ sarebbe chiuso. Questa è la proiezione $\operatorname{Spec} k[x_1, \dots, x_n, y] \to \operatorname{Spec} k[y]$. L'immagine di $V(x_1y - 1)$ è $D(y)$, che non è chiuso.
:::

::: lean prop:vlc-finite-proper
:::

Un morfismo finito ha fibre finite, mentre $\mathbb{P}^1_k \to \operatorname{Spec} k$ ha una fibra infinita. Vedremo nella @sec:vlc-valuative-proper che è proprio. D'altra parte, un morfismo proprio con dominio e codominio affini è finito [@stacksproject2026, Tag 01WN]. Nell'@exr:vlc-proper-affine lo dimostri su un campo. Perciò su un campo uno schema affine di tipo finito e di dimensione positiva ha sempre punti mancanti all'infinito.

::: proposition prop:vlc-proper-rules (Regole per i morfismi propri)
1. I morfismi propri sono locali sul codominio. I cambi di base e le composizioni di morfismi propri sono propri.
2. Sia $X$ proprio su $S$ e $Y$ separato su $S$. Allora ogni $S$-morfismo $u : X \to Y$ è proprio.
:::

::: proof
1. La parte 1 vale per i morfismi separati e per i morfismi di tipo finito (@prop:vlc-separated-rules, @prop:mph-finite-type-permanence). Per un ricoprimento aperto di $S$, un sottoinsieme di $S$ è chiuso se la sua parte in ogni elemento del ricoprimento è chiusa lì. Perciò «universalmente chiuso» è una condizione locale sul codominio. Un cambio di base di un cambio di base è un cambio di base del primo morfismo. Una composizione di morfismi chiusi è chiusa. Il cambio di base di $g \circ f$ è la composizione dei cambi di base di $f$ e di $g$.
2. Per la @prop:vlc-graph il morfismo $u$ è un'immersione chiusa seguita da un cambio di base di $X \to S$. Entrambi sono propri.
:::

::: lean prop:vlc-proper-rules
:::

::: proposition prop:vlc-image (Immagini di schemi propri) {lean="none: the proof is long and is left to a later pass"}
Sia $X$ proprio su $S$, sia $Y$ separato su $S$ e sia $u : X \to Y$ un $S$-morfismo. Allora $u(X)$ è chiuso in $Y$. Se $Y$ è di tipo finito su $S$, allora $u(X)$ con la sua struttura ridotta è proprio su $S$.
:::

::: proof
Per la @prop:vlc-proper-rules $u$ è proprio, quindi $u(X)$ è chiuso. Sia $Z = u(X)$ con la sua struttura ridotta, e sia $Y$ di tipo finito su $S$. Allora $Z \to Y \to S$ è separato e di tipo finito. Sia $S' \to S$ un morfismo e sia $C$ un chiuso di $Z' = Z \times_S S'$. La controimmagine di $Z$ con $u$ è $X$, quindi $X' = X \times_S S' \to Y \times_S S'$ ha immagine nel chiuso $Z'$. È suriettivo su $Z'$: un punto $z'$ di $Z'$ sta sopra un certo $z \in Z$ e un certo $s' \in S'$, e $z = u(x)$. Per la @prop:fpr-points, applicata a $X' = X \times_Y (Y \times_S S')$, esiste un punto di $X'$ sopra $x$ e $z'$. Perciò $C$ e la sua controimmagine in $X'$ hanno la stessa immagine in $S'$. Poiché $X$ è proprio su $S$, questa è un chiuso.
:::

Perciò uno schema proprio su $k$ è chiuso in ogni schema separato che lo contiene. Un sottoschema aperto di uno schema separato connesso su $k$ è proprio su $k$ solo se è vuoto o è tutto. Confronta con un sottoinsieme compatto di uno spazio connesso di Hausdorff.

## Funzioni su uno schema proprio

Su una superficie di Riemann compatta connessa ogni funzione olomorfa è costante. Il motivo è che $|f|$ ha un massimo. Per gli schemi il punto $\infty$ della retta proiettiva prende il posto del massimo.

::: proposition prop:vlc-constants (Le funzioni regolari sono costanti) {lean="none: the proof is long and is left to a later pass"}
Sia $k$ un campo e sia $X$ uno schema non vuoto, proprio su $k$, geometricamente connesso e geometricamente ridotto. Allora $k \to \Gamma(X, \mathcal{O}_X)$ è un isomorfismo.
:::

::: proof
*Il caso di un campo algebricamente chiuso $k$.* Qui $X$ è connesso e ridotto. Sia $f \in \Gamma(X, \mathcal{O}_X)$. Definisce un $k$-morfismo $X \to \mathbb{A}^1_k \subset \mathbb{P}^1_k$. Per la @prop:vlc-image la sua immagine $C$ è chiusa, perché $\mathbb{P}^1_k$ è separato su $k$. Non contiene $\infty$. Perciò non è tutta la retta, ed è un insieme finito di punti chiusi. Poiché $X$ è connesso e non vuoto, $C$ è un singolo punto chiuso $c$ di $\mathbb{A}^1_k$. Il suo campo residuo è $k$, quindi $c \in k$. La funzione $f - c$ ha valore $0$ in ogni punto di $X$. Su ogni aperto affine essa è nilpotente, e $X$ è ridotto, quindi $f = c$.

*Funzioni ed estensioni.* Sia $k$ un campo qualsiasi, $K$ una chiusura algebrica di $k$ e $X_K = X \times_k \operatorname{Spec} K$. Lo schema $X$ è separato e quasicompatto. Ammette un ricoprimento finito con aperti affini $U_i$ con intersezioni affini, e la successione @eq:vlc-sections è esatta. È una successione di spazi vettoriali su $k$, e $K \otimes_k {-}$ la mantiene esatta. Il prodotto tensoriale commute con i prodotti finiti. Perciò il risultato è la successione @eq:vlc-sections per il ricoprimento di $X_K$ formato dagli $(U_i)_K$, e
$$ K \otimes_k \Gamma(X, \mathcal{O}_X) = \Gamma(X_K, \mathcal{O}_{X_K}) . $$ {#eq:vlc-functions-base-change}

*Il caso generale.* Lo schema $X_K$ è proprio su $K$, connesso e ridotto. Per la prima parte il secondo membro dell'@eq:vlc-functions-base-change è $K$. Perciò $\Gamma(X, \mathcal{O}_X)$ ha dimensione $1$ su $k$. Contiene l'immagine di $k$, che non è $0$. Perciò è uguale a $k$.
:::

::: example ex:vlc-constants-fail (Ogni ipotesi è necessaria)
1. $\operatorname{Spec}\mathbb{C}$ è proprio su $\mathbb{R}$, connesso e ridotto. Non è geometricamente connesso, e le sue funzioni sono $\mathbb{C}$.
2. $\operatorname{Spec} k[\varepsilon]/(\varepsilon^2)$ è proprio e geometricamente connesso. Non è ridotto, e $\varepsilon$ non sta in $k$.
3. $\mathbb{A}^1_k$ è geometricamente connesso e geometricamente ridotto. Non è proprio, e le sue funzioni sono $k[x]$.
:::

::: check chk:vlc-proper
1. $\operatorname{Spec}\mathbb{Z}[i] \to \operatorname{Spec}\mathbb{Z}$ è proprio? $\operatorname{Spec}\mathbb{Z}[1/2] \to \operatorname{Spec}\mathbb{Z}$ è proprio?
2. La retta con due origini ha un morfismo $t$ verso $\mathbb{A}^1_k$. Dimostra che questo morfismo è universalmente chiuso e di tipo finito. Quale condizione della @def:vlc-proper non è soddisfatta?
3. Sia $X$ proprio su $k$ e connesso, con più di un punto. Dimostra che $X$ non è affine.
4. Nella dimostrazione della @prop:vlc-constants, dove usiamo che $X$ è di tipo finito su $k$?
:::
