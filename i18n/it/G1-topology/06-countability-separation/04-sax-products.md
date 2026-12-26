---
title: Sottospazi e prodotti
source: content/G1-topology/06-countability-separation/04-sax-products.md
source_hash: "f743583d"
translator: agent
reviewed_by: ""
---

Quasi tutte le proprietà di questo capitolo passano ai sottospazi e ai prodotti, con attenzione al numero dei fattori. La normalità è l'eccezione: non vale nemmeno per il prodotto di due copie della retta di Sorgenfrey.

::: proposition prop:sax-products (Sottospazi e prodotti)
1. Le proprietà $T_0$, $T_1$, di Hausdorff, la regolarità e i due assiomi di numerabilità passano a ogni sottospazio. La normalità e la proprietà di Lindelöf passano a ogni sottospazio chiuso.
2. Le proprietà $T_0$, $T_1$, di Hausdorff e la regolarità passano a ogni prodotto. I due assiomi di numerabilità e la separabilità passano a ogni prodotto numerabile.
:::

::: proof
Dimostriamo alcune parti; le altre sono simili, e l'@exr:sax-subspace-regular e l'@exr:sax-closed-subspace-normal ne trattano due. Per un prodotto $X = \prod_i X_i$ di spazi regolari, sia $x \in U$ con $U$ aperto. Allora $U$ contiene un insieme della base $\prod_i U_i$ attorno a $x$ con $U_i = X_i$ per tutti gli $i$ tranne un insieme finito $J$. Per $i \in J$ scegli un aperto $V_i$ con $x_i \in V_i \subseteq \overline{V_i} \subseteq U_i$, e poni $V_i = X_i$ per $i \notin J$. Per la @prop:spq-product-closure la chiusura di $\prod_i V_i$ è $\prod_i \overline{V_i}$, che è contenuto in $U$. Quindi $X$ è regolare per la @prop:sax-regular-nbhd. Per un prodotto numerabile di spazi secondo numerabili, con basi numerabili $\mathcal{B}_i$, i prodotti $\prod_i B_i$ con $B_i \in \mathcal{B}_i$ per un numero finito di $i$ e $B_i = X_i$ per tutti gli altri $i$ formano una base numerabile.
:::

::: lean prop:sax-products
:::

La separabilità non passa ai sottospazi, e la normalità e la proprietà di Lindelöf non passano ai prodotti. Un solo ragionamento sulle cardinalità dimostra tutte e tre le affermazioni. Confronta i sottoinsiemi di un insieme chiuso discreto con i sottoinsiemi di un insieme sottoinsieme denso numerabile.

::: theorem thm:sax-jones (Lemma di Jones)
Sia $X$ uno spazio separabile normale e sia $D$ un sottoinsieme chiuso di $X$ con la topologia di sottospazio discreta. Allora $2^{|D|} \le 2^{\aleph_0}$. In particolare, $|D| < \mathfrak{c}$.
:::

::: proof
Sia $Q$ un sottoinsieme denso numerabile. Sia $A \subseteq D$. Ogni sottoinsieme di $D$ è chiuso in $D$, poiché $D$ è discreto, e quindi chiuso in $X$, poiché $D$ è chiuso. Quindi $A$ e $D \setminus A$ sono insiemi chiusi disgiunti, e esistono insiemi aperti disgiunti $U_A \supseteq A$ e $V_A \supseteq D \setminus A$. Mostriamo che l'applicazione $A \mapsto U_A \cap Q$ è iniettiva. Sia $A \ne B$, per esempio con un punto $a \in A \setminus B$. Allora $a \in U_A$, e $a \in D \setminus B \subseteq V_B$. Quindi $U_A \cap V_B$ è un aperto non vuoto e contiene un punto $q \in Q$. Allora $q \in U_A$, ma $q \notin U_B$, poiché $U_B$ non incontra $V_B$. Quindi $U_A \cap Q \ne U_B \cap Q$. Questo dà un'applicazione iniettiva dai sottoinsiemi di $D$ ai sottoinsiemi di $Q$, e $|\mathcal{P}(Q)| = 2^{\aleph_0}$. Se $|D| = \mathfrak{c}$, allora $2^{|D|} = 2^{\mathfrak{c}} > \mathfrak{c} = 2^{\aleph_0}$ per il @thm:cantor-power-set e la @prop:crd-continuum, e questo è impossibile.
:::

La @fig:sax-jones illustra la dimostrazione nel piano di Moore qui sotto. Il piano di Sorgenfrey $\mathbb{R}_{\ell}^2$ è il prodotto di due copie della retta di Sorgenfrey. I suoi aperti della base sono i rettangoli $[a, b) \times [c, d)$.

::: proposition prop:sax-sorgenfrey-plane (Il piano di Sorgenfrey)
Il piano di Sorgenfrey è separabile e regolare, ma non è normale. Quindi il prodotto di due spazi normali può non essere normale, e il prodotto di due spazi di Lindelöf può non essere uno spazio di Lindelöf.
:::

::: proof
La retta di Sorgenfrey è separabile e regolare, quindi lo è anche il suo quadrato, per la @prop:sax-products. Sia $L = \{ (x, -x) : x \in \mathbb{R} \}$, l'antidiagonale. È chiusa nel piano usuale, e la topologia di $\mathbb{R}_{\ell}^2$ è più fine, quindi $L$ è chiuso. Il quadrato $[x, x + 1) \times [-x, -x + 1)$ incontra $L$ solo in $(x, -x)$: un suo punto $(y, -y)$ soddisfa $y \ge x$ e $-y \ge -x$, quindi $y = x$ (@fig:sax-sorgenfrey-plane). Quindi $L$ è discreto, e $|L| = |\mathbb{R}| = \mathfrak{c}$. Per il @thm:sax-jones lo spazio non è normale. La retta di Sorgenfrey è normale e di Lindelöf per la @sec:sax-normal. Se il piano fosse uno spazio di Lindelöf, allora il @thm:sax-lindelof-normal lo renderebbe normale.
:::

::: figure fig:sax-sorgenfrey-plane {fig=g1-sax-sorgenfrey-plane width=0.7}
L'antidiagonale $L$ del piano di Sorgenfrey. Ogni punto $(x, -x)$ ha un quadrato della base $[x, x + 1) \times [-x, -x + 1)$ con il vertice nel punto, qui disegnato più piccolo. Il quadrato sta sopra e a destra del punto, e incontra $L$ solo nel suo vertice.
:::

L'antidiagonale mostra anche che la separabilità non passa ai sottospazi: $L$ è un sottospazio discreto non numerabile di uno spazio separabile. Il secondo esempio di uno spazio regolare che non è normale sta nel semipiano superiore chiuso.

::: definition def:sax-moore-plane (Piano di Moore)
Sia $\Gamma = \{ (x, y) \in \mathbb{R}^2 : y \ge 0 \}$. Un punto con $y > 0$ ha come intorni della base i dischi aperti centrati nel punto e contenuti in $y > 0$. Un punto $(x, 0)$ ha come intorni della base gli insiemi $\{ (x, 0) \} \cup D$, dove $D$ è il disco aperto di raggio $r > 0$ centrato in $(x, r)$. Questi insiemi formano una base di una topologia su $\Gamma$. Lo spazio $\Gamma$ è il **piano di Moore**, chiamato anche piano di Niemytzki.
:::

Il disco $D$ tocca l'asse $y = 0$ solo nel punto $(x, 0)$. Quindi un intorno della base di $(x, 0)$ non contiene nessun altro punto dell'asse. La @fig:sax-moore-plane mostra questi insiemi.

::: figure fig:sax-moore-plane {fig=g1-sax-moore-plane width=0.9}
Il piano di Moore. Un punto sopra l'asse ha come intorni i dischi aperti piccoli centrati nel punto. Un punto dell'asse ha i dischi aperti che lo toccano sull'asse, ognuno con il punto aggiunto. Nel punto $a$ ne sono disegnati due, con raggi $r$ e $r/2$, e nel punto $b$ uno.
:::

::: proposition prop:sax-moore-plane (Il piano di Moore)
Il piano di Moore è separabile, primo numerabile e regolare. Non è normale e non è uno spazio di Lindelöf.
:::

::: proof
Ogni insieme della base contiene un disco aperto in $y > 0$, quindi i punti a coordinate razionali con $y > 0$ formano un insieme sottoinsieme denso numerabile. Gli insiemi della base di raggio $1/n$ danno basi di intorni numerabili. La regolarità è l'@exr:sax-moore-regular. L'asse $L = \mathbb{R} \times \{ 0 \}$ è chiuso, poiché il semipiano $y > 0$ è aperto, ed è discreto, poiché un intorno della base di $(x, 0)$ incontra $L$ solo in $(x, 0)$. Quindi $|L| = \mathfrak{c}$, e il @thm:sax-jones mostra che $\Gamma$ non è normale. Per il @thm:sax-lindelof-normal, $\Gamma$ non è uno spazio di Lindelöf.
:::

::: figure fig:sax-jones {fig=g1-sax-jones width=0.9}
Il lemma di Jones nel piano di Moore. I punti dell'asse sono divisi in un insieme $A$ e nel suo complementare. L'aperto $U_A$ è l'unione dei dischi tangenti nei punti di $A$, e $V_A$ è l'unione dei dischi tangenti negli altri punti. Un punto razionale $q$ in $U_A$ tiene traccia della divisione.
:::

Il teorema di Baire (@thm:baire-category) dà di più: i punti razionali dell'asse e gli altri punti dell'asse sono insiemi chiusi, e non esistono aperti disgiunti che li contengano [@steen1978]. Jones dimostrò il suo lemma studiando spazi come questo, con famiglie numerabili di ricoprimenti aperti che si restringono ai punti [@jones1937].

::: check chk:sax-products
1. Dimostra che il sottospazio $\mathbb{Z} \times \{ 0 \}$ del piano di Moore è chiuso e discreto. Il lemma di Jones esclude l'esistenza di insiemi aperti disgiunti intorno a $\{ (n, 0) : n \text{ pari} \}$ e $\{ (n, 0) : n \text{ dispari} \}$?
2. Il piano di Sorgenfrey è primo numerabile? È secondo numerabile?
3. Dimostra che l'insieme chiuso $L$ della @prop:sax-sorgenfrey-plane non è uno spazio di Lindelöf.
:::
