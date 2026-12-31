---
title: Proprietà dei complessi CW
source: content/G5-algebraic-topology/05-cw-complexes-surfaces/03-cw-properties.md
source_hash: "666ef8b6"
translator: agent
reviewed_by: ""
---

Questa sezione dimostra i fatti sui complessi CW che servono nel resto del volume. Gli insiemi compatti incontrano solo un numero finito di celle. I complessi finiti sono compatti e di Hausdorff. Le coppie CW hanno la proprietà di estensione dell'omotopia, come il Capitolo 1 prometteva, e quindi un sottocomplesso contraibile si può contrarre a un punto. La sezione termina con lo spazio contraibile $S^\infty$.

## Insiemi compatti e complessi finiti

::: theorem thm:cw-compact-finite (Gli insiemi compatti incontrano un numero finito di celle) {lean="none: this library has not stated it yet"}
Sia $X$ un complesso CW.

1. Ogni sottoinsieme compatto $C$ di $X$ incontra solo un numero finito di celle aperte. In particolare $C$ è contenuto in uno scheletro $X^n$.
2. Ogni cella chiusa incontra solo un numero finito di celle aperte.
3. $X$ è compatto esattamente quando è finito.
:::

::: proof
Per la parte 1, scegli un punto $x_\alpha \in C \cap e_\alpha$ per ogni cella aperta $e_\alpha$ che incontra $C$, e sia $P$ l'insieme di questi punti. Mostriamo che ogni sottoinsieme $T \subseteq P$ è chiuso in $X$. Per la condizione 3 della @def:cw-complex è sufficiente mostrare che $T \cap X^n$ è chiuso in $X^n$, per induzione su $n$. Per $n = 0$ questo vale, poiché $X^0$ è discreto. Sia $n \ge 1$ e sia $\alpha \in J_n$. L'insieme $T$ ha al più un punto in $e_\alpha$. Quindi la controimmagine di $T \cap X^n$ in $D^n_\alpha$ è $\varphi_\alpha^{-1}(T \cap X^{n-1})$, insieme ad al più un punto di $\operatorname{int} D^n_\alpha$. Il primo insieme è chiuso per induzione, poiché $\varphi_\alpha$ è continua. Per la parte 3 del @lem:cw-attach, $T \cap X^n$ è chiuso.

Quindi $P$ è chiuso in $X$, e ogni sottoinsieme di $P$ è chiuso in $P$, quindi $P$ è uno spazio discreto. Come sottoinsieme chiuso del compatto $C$, è compatto (@thm:tcpt-closed-subset). Uno spazio discreto compatto è finito. Quindi $C$ incontra un numero finito di celle aperte, e $C$ è contenuto in $X^n$ dove $n$ è la dimensione massima di queste celle.

Per la parte 2, una cella chiusa è compatta, come immagine di $D^n$. Per la parte 3, un complesso finito è l'unione delle sue celle chiuse, che sono in numero finito, per la parte 2 del @lem:cw-topology. Ogni cella chiusa è compatta, quindi la loro unione è compatta. Viceversa, se $X$ è compatto, la parte 1 con $C = X$ mostra che $X$ ha un numero finito di celle.
:::

La parte 2 è la proprietà «chiusura finita». Alcune partizioni di uno spazio in celle aperte non la soddisfano. Il disco chiuso $D^2$ è l'unione del disco aperto e dei punti di $S^1$. Questa non è una struttura CW, poiché la $2$-cella chiusa incontra infinite $0$-celle. In un complesso CW l'applicazione di attaccamento di ogni cella attraversa solo un numero finito di celle di dimensione inferiore.

La struttura cellulare di uno spazio compatto può essere grande. Il toro ha la struttura con $1$, $2$ e $1$ celle, e la struttura più fine della @fig:cw-skeleta con $4$, $8$ e $4$ celle. Ma per la parte 3, ogni struttura sul toro è finita.

::: proposition prop:cw-finite-hausdorff (I complessi finiti sono di Hausdorff) {lean="none: the statement uses a CW complex as a space of its own, which Mathlib does not have"}
Un complesso CW finito è uno spazio compatto di Hausdorff.
:::

::: proof
La compattezza è la parte 3 del @thm:cw-compact-finite. Mostriamo per induzione su $n$ che $X^n$ è di Hausdorff. Lo spazio discreto $X^0$ è di Hausdorff. Sia $n \ge 1$ e supponi che $X^{n-1}$ sia di Hausdorff. Sia $Y$ l'unione disgiunta di $X^{n-1}$ e delle palle $D^n_\alpha$, che sono in numero finito, e sia $q \colon Y \to X^n$ l'applicazione quoziente. Lo spazio $Y$ è compatto e di Hausdorff, poiché $X^{n-1}$ è un complesso finito, compatto per la parte 3 del @thm:cw-compact-finite e di Hausdorff per induzione.

Innanzitutto, $q$ è un'applicazione chiusa. Sia $C \subseteq Y$ chiuso, e siano $C_0 = C \cap X^{n-1}$ e $C_\alpha = C \cap D^n_\alpha$. Ogni insieme $\varphi_\alpha(C_\alpha \cap S^{n-1})$ è compatto, quindi è chiuso nello spazio di Hausdorff $X^{n-1}$ (@thm:tcpt-compact-closed). Sia $B$ l'unione di $C_0$ e di questi insiemi, che sono in numero finito, un sottoinsieme chiuso di $X^{n-1}$. L'insieme $q^{-1}(q(C))$ incontra $X^{n-1}$ in $B$, e incontra $D^n_\alpha$ in $C_\alpha \cup \varphi_\alpha^{-1}(B)$. Tutti e due gli insiemi sono chiusi, quindi $q(C)$ è chiuso. In particolare ogni punto di $X^n$ è chiuso, come immagine di un punto.

Ora siano $u \neq w$ punti di $X^n$. Le loro fibre $q^{-1}(u)$ e $q^{-1}(w)$ sono sottoinsiemi chiusi e disgiunti di $Y$. Uno spazio compatto di Hausdorff è normale (@thm:sax-compact-normal), quindi esistono insiemi aperti disgiunti $U \supseteq q^{-1}(u)$ e $W \supseteq q^{-1}(w)$. Gli insiemi $U' = X^n \setminus q(Y \setminus U)$ e $W' = X^n \setminus q(Y \setminus W)$ sono aperti, poiché $q$ è chiusa. Contengono $u$ e $w$. Un punto $z$ appartenente a tutti e due avrebbe la sua fibra dentro $U \cap W = \emptyset$, il che è impossibile per un punto dell'immagine. Quindi $U'$ e $W'$ separano $u$ e $w$.
:::

Ogni complesso CW è di Hausdorff, e persino normale. Qui non serve, e rimandiamo a Hatcher per la dimostrazione [@hatcher2002, Proposizione A.3]. Tutte le superfici di questo capitolo sono complessi finiti, quindi per esse la @prop:cw-finite-hausdorff basta.

## La proprietà di estensione dell'omotopia

La Sezione 1.6 ha dimostrato la proprietà di estensione dell'omotopia per un disco e il suo bordo (@thm:htpy-disc-hep), e per un grafo e un sottografo che contiene tutti i vertici (@lem:htpy-graph-hep). Prometteva la stessa cosa per tutte le coppie CW. La dimostrazione seguente costruisce la retrazione del @lem:htpy-hep-retraction una dimensione alla volta, con la formula del @thm:htpy-disc-hep su ogni cella.

::: theorem thm:cw-hep (Le coppie CW hanno la proprietà di estensione dell'omotopia) {lean="none: the proof needs the homotopy extension property of a disc and its boundary sphere, which this library has not stated yet"}
Sia $A$ un sottocomplesso di un complesso CW $X$. Allora $X \times \{ 0 \} \cup A \times I$ è un retratto di $X \times I$, quindi la coppia $(X, A)$ ha la proprietà di estensione dell'omotopia.
:::

::: proof
Scrivi $A^n = A \cap X^n$, e sia $R_n = X^n \times \{ 0 \} \cup A^n \times I$. Costruiamo retrazioni $\rho_n \colon X^n \times I \to R_n$ tali che $\rho_n$ coincida con $\rho_{n-1}$ su $X^{n-1} \times I$.

Per $n = 0$, poni $\rho_0(x, t) = (x, t)$ per $x \in A^0$, e $\rho_0(x, t) = (x, 0)$ per $x \notin A^0$. È continua, poiché $X^0$ è discreto.

Sia $n \ge 1$ e sia data $\rho_{n-1}$. Su $X^{n-1} \times I$ poni $\rho_n = \rho_{n-1}$. Sulla cella chiusa di una $n$-cella $\alpha$ di $A$, prendi come $\rho_n$ l'identità. Per una $n$-cella $\alpha$ non in $A$, sia $r$ la retrazione di $D^n \times I$ su $D^n \times \{ 0 \} \cup S^{n-1} \times I$ del @thm:htpy-disc-hep. Definisci $\sigma_\alpha$ su $D^n \times \{ 0 \} \cup S^{n-1} \times I$ ponendo
$$ \sigma_\alpha(y, 0) = (\Phi_\alpha(y), 0) , \qquad \sigma_\alpha(y, s) = \rho_{n-1}(\varphi_\alpha(y), s) \quad (y \in S^{n-1}) . $$
Le due formule coincidono su $S^{n-1} \times \{ 0 \}$, poiché $\rho_{n-1}$ fissa $X^{n-1} \times \{ 0 \}$. Quindi $\sigma_\alpha$ è continua, per il lemma di incollaggio per due insiemi chiusi (@thm:tmap-pasting). Poni $\rho_n(\Phi_\alpha(x), t) = \sigma_\alpha(r(x, t))$ per $x \in \operatorname{int} D^n$.

Ogni punto di $X^n \times I$ appartiene esattamente a uno tra gli insiemi $X^{n-1} \times I$ e $e_\alpha \times I$, quindi $\rho_n$ è ben definita. Per $x \in S^{n-1}$ ottieni $r(x, t) = (x, t)$, quindi $\sigma_\alpha r$ coincide con $\rho_{n-1} (\Phi_\alpha \times \mathrm{id})$ su $S^{n-1} \times I$. Quindi $\rho_n (\Phi_\alpha \times \mathrm{id}) = \sigma_\alpha r$ su tutto $D^n \times I$, che è continua. L'applicazione quoziente $X^{n-1} \sqcup \bigsqcup_\alpha D^n_\alpha \to X^n$ resta un'applicazione quoziente dopo il prodotto con $I$ (@lem:htpy-quotient-product). Quindi $\rho_n$ è continua (@thm:spq-quotient-universal).

I valori di $\rho_n$ appartengono a $R_n$. Su una cella di $A$ questo è chiaro. Su una cella non in $A$, l'applicazione $\sigma_\alpha$ prende valori in $X^n \times \{ 0 \}$ e nell'immagine di $\rho_{n-1}$, che è $R_{n-1} \subseteq R_n$. L'applicazione $\rho_n$ fissa $R_n$. Un punto $(\Phi_\alpha(x), 0)$ è fisso, poiché $r(x, 0) = (x, 0)$. Un punto di $A^n \times I$ appartiene alla cella chiusa di una cella di $A$, dove $\rho_n$ è l'identità, oppure ad $A^{n-1} \times I$, che $\rho_{n-1}$ fissa.

Ora definisci $\rho \colon X \times I \to X \times I$ ponendo $\rho = \rho_n$ su $X^n \times I$. Questo è ben definito, poiché le applicazioni coincidono. Per ogni $\alpha$-cella di dimensione $n$, l'applicazione $\rho (\Phi_\alpha \times \mathrm{id}) = \rho_n (\Phi_\alpha \times \mathrm{id})$ è continua. Quindi $\rho$ è continua, per la parte 3 del @lem:cw-topology e il @lem:htpy-quotient-product. La sua immagine è $X \times \{ 0 \} \cup A \times I$, e fissa questo insieme. Poiché $A$ è chiuso, il @lem:htpy-hep-retraction dà la proprietà di estensione dell'omotopia.
:::

La dimostrazione non compone mai infinite applicazioni. Ogni punto di $X \times I$ appartiene a qualche $X^n \times I$, e lì $\rho$ è la costruzione finita $\rho_n$. Per un grafo e un sottografo che contiene tutti i vertici, $\rho_0$ è l'identità e $\rho_1$ è la retrazione del @lem:htpy-graph-hep. L'@exr:cw-hep-deformation ti chiede di trasformare $\rho$ in una retrazione per deformazione.

## Collasso di un sottocomplesso contraibile

::: proposition prop:cw-quotient-contractible (Collasso di un sottocomplesso contraibile) {lean="none: the proof needs the homotopy extension property of a CW pair, which this library has not stated yet"}
Sia $A$ un sottocomplesso contraibile di un complesso CW $X$. Allora l'applicazione quoziente $q \colon X \to X/A$ è un'equivalenza omotopica.
:::

::: proof
La coppia $(X, A)$ ha la proprietà di estensione dell'omotopia per il @thm:cw-hep. Allora si applica il @thm:htpy-collapse.
:::

Il quoziente $X/A$ è a sua volta un complesso CW. Le sue celle sono le celle di $X$ fuori da $A$, insieme a una $0$-cella, l'immagine di $A$. Le applicazioni di attaccamento sono quelle di $X$, seguite da $q$ [@hatcher2002, Capitolo 0]. Per un grafo connesso e un albero massimale, il risultato è il bouquet della @prop:htpy-graph-wedge.

Un secondo esempio usa la struttura della @fig:cw-skeleta sul toro. Il suo $1$-scheletro ha $4$ vertici e $8$ lati. Tre lati che formano un cammino attraverso i $4$ vertici costituiscono un albero $A$, contraibile per il @lem:htpy-tree. Il quoziente $T^2/A$ ha $1$ vertice, $5$ lati e $4$ quadrati, e ha il tipo omotopico del toro. Il conteggio alternato resta $1 - 5 + 4 = 0$. La contrazione di un albero con $k$ lati elimina $k$ vertici e $k$ lati, quindi non cambia mai questo conteggio.

## La sfera infinita

La circonferenza non è contraibile, poiché il suo gruppo è $\mathbb{Z}$ (@thm:fgrp-circle). Nessuna sfera $S^n$ è contraibile, un fatto che richiede l'omologia per $n \ge 2$. L'unione $S^\infty$ di tutte le sfere è diversa.

::: proposition prop:cw-s-infinity (La sfera infinita è contraibile) {lean="none: Mathlib has no infinite sphere"}
Lo spazio $S^\infty$ è contraibile.
:::

::: proof
Ricorda dalla @sec:cw-complexes che $S^\infty$ è l'insieme dei vettori unitari $x = (x_1, x_2, \ldots)$ con un numero finito di termini non nulli. Sia $s(x) = (0, x_1, x_2, \ldots)$ lo spostamento, e sia $e_1 = (1, 0, 0, \ldots)$. Per $t \in I$ poni
$$ F(x, t) = \frac{(1 - t) x + t s(x)}{|(1 - t) x + t s(x)|} , \qquad G(x, t) = \frac{(1 - t) s(x) + t e_1}{|(1 - t) s(x) + t e_1|} . $$
I denominatori non sono mai $0$. Sia $x_k$ il primo termine non nullo di $x$. Il $k$-esimo termine di $s(x)$ è $x_{k-1} = 0$, oppure $0$ se $k = 1$. Quindi il $k$-esimo termine di $(1 - t) x + t s(x)$ è $(1 - t) x_k$, che è non nullo per $t < 1$, e per $t = 1$ il vettore è $s(x) \neq 0$. Nella seconda formula, il primo termine è $t$ e il resto è $(1 - t) s(x)$, quindi il vettore è non nullo.

Tutte e due le applicazioni sono continue. Per la condizione 3 della @def:cw-complex, l'applicazione dall'unione disgiunta delle sfere $S^n$ su $S^\infty$ è un'applicazione quoziente, e lo è anche il suo prodotto con $I$, per il @lem:htpy-quotient-product. Su $S^n \times I$ tutte e due le formule sono applicazioni continue in $S^{n+1}$, seguite dall'inclusione di $S^{n+1}$, che è continua per la parte 1 del @lem:cw-topology. Quindi $F$ è un'omotopia dall'identità a $s$, e $G$ è un'omotopia da $s$ all'applicazione costante in $e_1$. Incollate, contraggono $S^\infty$.
:::

La dimostrazione usa uno spazio che nessuna sfera di dimensione finita ha: lo spostamento manda $S^n$ nella sfera più grande $S^{n+1}$, lontano dal punto $e_1$. Lo spazio $\mathbb{R}P^\infty$ è il quoziente di $S^\infty$ con $x \mapsto -x$, e la @sec:cw-fundamental-group mostra che il suo gruppo è $\mathbb{Z}/2$. Quindi $\mathbb{R}P^\infty$ non è contraibile.

::: check chk:cw-properties
1. La retta reale con i vertici $\mathbb{Z}$ e i lati $[k, k+1]$ è un complesso CW. Quali celle aperte incontrano l'insieme compatto $[-\frac12, \frac52]$?
2. Sia $X$ la circonferenza con due vertici e due lati, e sia $A$ un lato chiuso. $A$ è contraibile? Quale spazio è $X/A$, e quale applicazione la @prop:cw-quotient-contractible rende un'equivalenza omotopica?
3. Calcola $F(x, \frac12)$ nella dimostrazione della @prop:cw-s-infinity per $x = e_1$.
:::
