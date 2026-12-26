---
title: Soluzioni
source: content/G1-topology/06-countability-separation/solutions.md
source_hash: "5bf3607b"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:sax-countability
1. Sia $A \subseteq X$ e $x \in A$, e siano $B_1, B_2, \dots$ una base di intorni in $x$ in $X$. Gli insiemi $B_n \cap A$ sono intorni di $x$ in $A$. Un intorno di $x$ in $A$ contiene un insieme $W \cap A$ con $W$ intorno di $x$ in $X$, quindi contiene qualche $B_n \cap A$.
2. La retta $\mathbb{R}$ è secondo numerabile, quindi è uno spazio di Lindelöf. La retta di Sorgenfrey è uno spazio di Lindelöf per la @prop:sax-sorgenfrey. Uno spazio discreto non numerabile non lo è.
3. Ogni intorno di $0$ contiene un intervallo $[0, \varepsilon)$, che contiene $1/n$ per ogni $n$ abbastanza grande. Quindi $1/n \to 0$. L'intorno $[0, 1)$ non contiene nessun termine $-1/n$, quindi $-1/n$ non converge a $0$.
:::

::: answer chk:sax-t-axioms
1. Tutti e due sono spazi $T_0$ e $T_1$, poiché i loro insiemi finiti sono chiusi. Nessuno dei due è uno spazio di Hausdorff, poiché due insiemi aperti non vuoti si incontrano in tutti e due. Quindi nessuno dei due è regolare o normale.
2. Gli insiemi chiusi sono $\varnothing$, $\{ a \}$, $\{ b, c \}$ e $X$, gli stessi insiemi degli aperti. Se $x \notin C$ con $C$ chiuso, allora $C$ e $X \setminus C$ sono insiemi aperti disgiunti, quindi la risposta è sì. Lo spazio non è regolare, poiché $\{ b \}$ non è chiuso, cioè lo spazio non è $T_1$.
3. Sia $y \ne x$, e prendi gli aperti disgiunti $U \ni x$ e $V \ni y$. L'insieme chiuso $X \setminus V$ contiene $U$, quindi è un intorno chiuso di $x$, e non contiene $y$.
:::

::: answer chk:sax-normal
1. Sia $F$ chiuso in uno spazio di Lindelöf $X$, e prendi una famiglia di aperti di $X$ che ricoprono $F$. Aggiungi $X \setminus F$, prendi un sottoricoprimento numerabile di $X$, e togli $X \setminus F$.
2. Prendi $F = \{ n : n \ge 2 \}$ e $G = \{ n + 1/n : n \ge 2 \}$. Tutti e due sono chiusi, e la loro distanza è $0$. Le unioni degli intervalli di raggio $1/(3n)$ attorno ai punti $n$ e $n + 1/n$ sono aperti disgiunti che li contengono.
3. Un'unione finita di insiemi chiusi è chiusa, quindi $U_n'$ è aperto. L'unione di tutti gli insiemi $\overline{V_k}$ può non essere chiusa.
:::

::: answer chk:sax-products
1. L'asse $L$ è chiuso e discreto, quindi ogni sottoinsieme di $L$ è chiuso, e $\mathbb{Z} \times \{ 0 \}$ è chiuso e discreto. È numerabile, quindi il lemma di Jones dà solo $2^{\aleph_0} \le 2^{\aleph_0}$ e non esclude niente. Infatti i dischi tangenti di raggio $1/4$ nei punti pari e nei punti dispari danno aperti disgiunti.
2. È primo numerabile per la @prop:sax-products. Non è secondo numerabile, poiché il suo sottospazio $\mathbb{R}_{\ell} \times \{ 0 \}$ è una copia della retta di Sorgenfrey, che non lo è.
3. Lo spazio $L$ è discreto e non numerabile, quindi il ricoprimento formato dai suoi punti non ha un sottoricoprimento numerabile.
:::

::: answer chk:sax-table
1. Lo spazio discreto non numerabile, la retta di Sorgenfrey, il piano di Sorgenfrey, il piano di Moore, $[0, \omega_1)$ e il quadrato ordinato.
2. Il piano di Sorgenfrey, con l'antidiagonale, e il piano di Moore, con l'asse. Nessuno dei due è normale, per il @thm:sax-jones.
3. Il cubo di Hilbert, $[0, \omega_1]$ e il quadrato ordinato. Tutti e tre sono normali, per il @thm:sax-compact-normal.
:::

## Esercizi

::: solution exr:sax-finite-five
1. Tutte e quattro le proprietà valgono: lo spazio è discreto, quindi è regolare e normale.
2. Non è uno spazio $T_0$. I suoi insiemi chiusi sono $\varnothing$ e $X$, quindi valgono tutte e due le separazioni, con $\varnothing$ come uno degli aperti.
3. Non è uno spazio $T_0$, poiché $b$ e $c$ appartengono agli stessi aperti. I suoi insiemi chiusi sono $\varnothing$, $\{ b, c \}$ e $X$. Il punto $a$ non appartiene a $\{ b, c \}$, e l'unico aperto che contiene $\{ b, c \}$ è $X$, quindi gli aperti non separano $a$ da $\{ b, c \}$. Di due insiemi chiusi disgiunti, uno è $\varnothing$, quindi gli aperti li separano.
4. È uno spazio $T_0$, poiché $U_a = \{ a \}$, $U_b = \{ a, b \}$ e $U_c = X$ sono distinti. Non è uno spazio $T_1$. I suoi insiemi chiusi sono $\varnothing$, $\{ c \}$, $\{ b, c \}$ e $X$. L'unico intorno di $c$ è $X$, quindi gli aperti non separano $a$ da $\{ c \}$. Di due insiemi chiusi disgiunti, uno è $\varnothing$, quindi gli aperti li separano.
5. Non è uno spazio $T_0$. Ogni aperto è chiuso, quindi valgono tutte e due le separazioni, come nella seconda domanda di verifica della @sec:sax-t-axioms.
:::

::: solution exr:sax-cofinite-meet
Siano $U$ e $V$ non vuoti e aperti. Il complementare di $U \cap V$ è $(X \setminus U) \cup (X \setminus V)$, un insieme finito, e $X$ è infinito, quindi $U \cap V$ non è vuoto. Gli insiemi finiti sono chiusi, quindi $X$ è uno spazio $T_1$ per la @prop:sax-t1-closed. Due punti distinti non hanno aperti disgiunti che li contengano, quindi $X$ non è uno spazio di Hausdorff.
:::

::: solution exr:sax-sorgenfrey-sequences
Sia $x_n \to x$ in $\mathbb{R}_{\ell}$. Ogni intervallo aperto è aperto in $\mathbb{R}_{\ell}$, quindi $x_n \to x$ in $\mathbb{R}$. L'insieme $[x, x + 1)$ è aperto, quindi $x_n \ge x$ per ogni $n$ abbastanza grande. Viceversa, un intorno di $x$ contiene un intervallo $[x, x + \varepsilon)$, e per ogni $n$ abbastanza grande vale $|x_n - x| < \varepsilon$ e $x_n \ge x$. La successione $1/n$ converge a $0$. Le successioni $-1/n$ e $(-1)^n/n$ non convergono, poiché hanno infiniti termini negativi.
:::

::: solution exr:sax-t1-closed-proof
L'enunciato 1 dà il 2: per ogni $y \ne x$ prendi un aperto $V_y$ che contiene $y$ e non $x$. Allora $X \setminus \{ x \}$ è l'unione degli insiemi $V_y$, quindi è aperto. L'enunciato 2 dà il 3, poiché un'unione finita di insiemi chiusi è chiusa. L'enunciato 3 dà l'1: per $x \ne y$ l'insieme $X \setminus \{ y \}$ è aperto, e contiene $x$ e non $y$.
:::

::: solution exr:sax-subspace-regular
L'insieme $\{ x \} \cap A$ è chiuso in $A$ per ogni $x \in A$, quindi $A$ è uno spazio $T_1$. Sia $G$ chiuso in $A$ e $x \in A \setminus G$. Allora $G = F \cap A$ con $F$ chiuso in $X$, e $x \notin F$. Prendi gli aperti disgiunti $U \supseteq F$ e $V \ni x$ di $X$. Allora $U \cap A$ e $V \cap A$ sono aperti disgiunti di $A$, con $G \subseteq U \cap A$ e $x \in V \cap A$.
:::

::: solution exr:sax-second-countable-proof
Sia $\mathcal{B}$ una base numerabile. Gli insiemi di $\mathcal{B}$ che contengono $x$ formano una base di intorni numerabile in $x$, per la @def:tsp-basis. Scegli un punto in ogni insieme non vuoto di $\mathcal{B}$. Questi punti formano un insieme numerabile $D$, e ogni aperto non vuoto contiene un insieme non vuoto di $\mathcal{B}$, quindi incontra $D$. Per la proprietà di Lindelöf, sia $\mathcal{U}$ un ricoprimento aperto, e scegli gli insiemi come nel suggerimento. Sono una quantità numerabile. Se $x \in U \in \mathcal{U}$, allora esiste un $B \in \mathcal{B}$ con $x \in B \subseteq U$, e l'insieme scelto per $B$ contiene $x$. Quindi gli insiemi scelti ricoprono $X$.
:::

::: solution exr:sax-rr-not-first
Supponi che $B_1, B_2, \dots$ sia una base di intorni nella funzione nulla. Ogni $B_n$ contiene un insieme della base che vincola i valori nei punti di un insieme finito $J_n \subseteq \mathbb{R}$ e in nessun altro. L'unione degli insiemi $J_n$ è numerabile, quindi esiste un $t \in \mathbb{R}$ fuori da tutti. L'intorno $\{ f : |f(t)| < 1 \}$ non contiene nessun $B_n$: la funzione che vale $5$ in $t$ e $0$ altrove appartiene a ogni $B_n$ e non a questo intorno. Uno spazio metrico è primo numerabile, quindi $\mathbb{R}^{\mathbb{R}}$ non è metrizzabile.
:::

::: solution exr:sax-closed-subspace-normal
Sia $A$ chiuso in uno spazio normale $X$. È uno spazio $T_1$. Un insieme chiuso di $A$ è chiuso in $X$, poiché $A$ è chiuso. Quindi due insiemi chiusi disgiunti di $A$ stanno in aperti disgiunti $U$ e $V$ di $X$, e quindi negli aperti disgiunti $U \cap A$ e $V \cap A$ di $A$. Nel piano di Moore, un insieme della base in un punto con $y > 0$ è un disco aperto, e un insieme della base in un punto dell'asse incontra il semipiano $y > 0$ in un disco aperto. Quindi il sottospazio $y > 0$ ha la topologia usuale del semipiano aperto. È uno spazio metrico, quindi è normale per il @thm:sax-metric-normal.
:::

::: solution exr:sax-k-line-row
Lo spazio è $T_0$, $T_1$ e di Hausdorff, ma non è regolare né normale (@ex:sax-k-line). Gli intervalli aperti con estremi razionali, con e senza i punti di $K$, formano una base numerabile. Quindi è secondo numerabile, e per il @thm:sax-second-countable è primo numerabile, separabile e di Lindelöf. Non è compatto, poiché gli intervalli $(-n, n)$ lo ricoprono e un numero finito non basta. La riga è coerente con il @thm:sax-lindelof-normal: uno spazio di Lindelöf che non è normale non può essere regolare.
:::

::: solution exr:sax-classify-compute
1. Dalla cartella `examples`, il comando `FINITETOP_CSV=1 go test -run TestClassifyTable -v ./G1/finitetop` stampa i conteggi per $n \le 5$. La riga per $n = 4$ è $355$ topologie, $219$ di tipo $T_0$, $1$ di tipo $T_1$, $15$ che separano punti da insiemi chiusi e $255$ che separano insiemi chiusi.
2. Supponi che lo spazio separi i punti dagli insiemi chiusi. Sia $y \in U_x$, e supponi che $x \notin U_y$. La chiusura di $\{ x \}$ è l'insieme dei punti $z$ con $x \in U_z$, quindi $y$ non le appartiene. Allora $U_y$ non incontra l'unione degli insiemi $U_z$ con $z$ nella chiusura, e questa unione contiene $U_x \ni y$: contraddizione. Quindi $y \in U_x$ implica $x \in U_y$. Questa relazione è riflessiva e transitiva, e ora anche simmetrica, quindi le sue classi $U_x$ formano una partizione. Viceversa, se gli insiemi $U_x$ formano una partizione, allora ogni aperto è un'unione di blocchi, e così il suo complementare, quindi ogni chiuso $C$ è aperto. Allora $C$ e $X \setminus C$ separano $C$ da ogni punto fuori da $C$. I numeri di Bell contano le partizioni di $n$ punti: $1, 2, 5, 15, 52$.
:::

::: solution exr:sax-lean
```lean
example {X : Type*} [TopologicalSpace X] [T1Space X] (s : Set X) (hs : s.Finite) :
    IsClosed s :=
  hs.isClosed

example {X Y : Type*} [TopologicalSpace X] [TopologicalSpace Y] [NormalSpace Y]
    (f : X → Y) (hf : Topology.IsClosedEmbedding f) : NormalSpace X :=
  hf.normalSpace
```
:::

::: solution exr:sax-well-ordered-1c
Sia $\alpha < \omega_1$. Se $\alpha = 0$ o $\alpha$ è un successore $\beta + 1$, allora $\{ \alpha \}$ è aperto, e da solo è una base di intorni. Sia $\alpha$ un ordinale limite. È numerabile, quindi i suoi elementi formano una successione $\beta_1, \beta_2, \dots$. Sia $\alpha_n$ il più grande tra $\beta_1, \dots, \beta_n$. Un intorno di $\alpha$ contiene un intervallo $(\beta, \alpha]$ con $\beta < \alpha$, e $\beta = \beta_k \le \alpha_k$ per qualche $k$. Quindi gli aperti $(\alpha_n, \alpha]$ formano una base di intorni numerabile in $\alpha$. In $\omega_1$, supponi che $W_1, W_2, \dots$ sia una base di intorni. Ogni $W_n$ contiene un intervallo $(\gamma_n, \omega_1]$ con $\gamma_n < \omega_1$, e l'estremo superiore $\gamma$ degli ordinali numerabili $\gamma_n$ è numerabile. L'intorno $(\gamma + 1, \omega_1]$ non contiene nessun $W_n$, poiché $\gamma + 1 \in W_n$.
:::

::: solution exr:sax-moore-regular
La topologia di $\Gamma$ è più fine della topologia usuale del semipiano chiuso: il semidisco di raggio $r$ attorno a $(x, 0)$ contiene l'insieme della base di raggio $r/2$ in $(x, 0)$. Quindi $\Gamma$ è uno spazio di Hausdorff, e la chiusura di un insieme in $\Gamma$ è contenuta nella sua chiusura usuale. Usiamo la @prop:sax-regular-nbhd. In un punto $p$ con $y > 0$, sia il disco $B(p, s)$ contenuto in $y > 0$. La chiusura di $B(p, s/2)$ è contenuta nel disco chiuso di raggio $s/2$, che è contenuto in $B(p, s)$. In $(x, 0)$, sia $N_r$ l'insieme della base di raggio $r$. La chiusura di $N_{r/2}$ è contenuta nel disco chiuso $E$ di raggio $r/2$ attorno a $(x, r/2)$. Per $p \in E$ vale $|p - (x, r)| \le |p - (x, r/2)| + r/2 \le r$, con uguaglianza solo per $p = (x, 0)$. Quindi $E \subseteq N_r$.
:::

::: solution exr:sax-lindelof-compact-product
Sia $\mathcal{U}$ un ricoprimento aperto di $X \times K$. Per ogni $x \in X$ l'insieme $\{ x \} \times K$ è compatto, quindi un numero finito di insiemi di $\mathcal{U}$ lo ricopre. La loro unione è aperta e per il lemma del tubo contiene un insieme $W_x \times K$ con $W_x$ aperto e $x \in W_x$. Gli insiemi $W_x$ ricoprono $X$, quindi una quantità numerabile di questi, $W_{x_1}, W_{x_2}, \dots$, ricopre $X$. Per ogni $k$ prendi il numero finito di insiemi di $\mathcal{U}$ scelto per $x_k$. Tutti insieme sono una quantità numerabile e ricoprono $X \times K$. La retta di Sorgenfrey non è compatta, quindi il risultato non dice niente sul piano di Sorgenfrey.
:::

::: solution exr:sax-jones
Nel suo articolo il lemma serve a dimostrare che, sotto questa ipotesi, uno spazio normale separabile con una famiglia numerabile di ricoprimenti aperti che si restringono ai punti è metrizzabile. Sia $D$ un sottoinsieme chiuso discreto non numerabile di uno spazio normale separabile. Prendi $D' \subseteq D$ con $|D'| = \aleph_1$. Ogni sottoinsieme di $D$ è chiuso, poiché $D$ è chiuso e discreto, quindi $D'$ è chiuso e discreto. Il @thm:sax-jones dà $2^{\aleph_1} \le 2^{\aleph_0}$, in contraddizione con l'ipotesi. La dimostrazione usa che $D$ è chiuso quando afferma che $A$ e $D \setminus A$ sono chiusi in $X$.
:::

::: solution exr:sax-sorgenfrey
Gli insiemi $A$ e $B$ sono chiusi, poiché $L$ è chiuso e discreto. Ogni numero reale appartiene a $\mathbb{Q}$ o a qualche $K_n$. Supponi che nessuna chiusura $\overline{K_n}$ contenga un intervallo aperto. Allora gli insiemi $\mathbb{R} \setminus \overline{K_n}$ e $\mathbb{R} \setminus \{ q \}$ con $q \in \mathbb{Q}$ sono una quantità numerabile di aperti densi, e per il @thm:baire-category la loro intersezione non è vuota. Un punto dell'intersezione non appartiene né a $\mathbb{Q}$ né a nessun $K_n$: contraddizione. Quindi qualche $K_n$ è denso in un intervallo aperto $I$. Prendi un razionale $q \in I$. Allora $(q, -q) \in U$, quindi $U$ contiene un quadrato $[q, q + \varepsilon) \times [-q, -q + \varepsilon)$ con $\varepsilon \le 1/n$. Prendi $x \in K_n$ con $q - \varepsilon < x < q$. Allora il punto $(q, -x)$ appartiene a questo quadrato e al quadrato $[x, x + 1/n) \times [-x, -x + 1/n) \subseteq V$. Quindi $U$ e $V$ si incontrano: contraddizione.
:::
