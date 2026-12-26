---
title: Esercizi
source: content/G1-topology/06-countability-separation/exercises.md
source_hash: "76c03025"
translator: agent
reviewed_by: ""
---

::: exercise exr:sax-finite-five {level=1}
Sia $X = \{ a, b, c \}$; considera queste cinque topologie, date dai loro insiemi aperti:

1. tutti i sottoinsiemi;
2. $\varnothing$ e $X$;
3. $\varnothing$, $\{ a \}$ e $X$;
4. $\varnothing$, $\{ a \}$, $\{ a, b \}$ e $X$;
5. $\varnothing$, $\{ a \}$, $\{ b, c \}$ e $X$.

Per ognuna, stabilisci se è uno spazio $T_0$ e uno spazio $T_1$, se un punto e un insieme chiuso che non lo contiene stanno sempre in aperti disgiunti, e se ci stanno due insiemi chiusi disgiunti.
:::

::: exercise exr:sax-cofinite-meet {level=1}
Sia $X$ un insieme infinito con la topologia cofinita. Dimostra che due insiemi aperti non vuoti di $X$ si incontrano sempre. Deducine che $X$ è uno spazio $T_1$ che non è di Hausdorff.
:::

::: exercise exr:sax-sorgenfrey-sequences {level=1}
Dimostra che $x_n \to x$ sulla retta di Sorgenfrey esattamente quando $x_n \to x$ in $\mathbb{R}$ e $x_n \ge x$ per ogni $n$ abbastanza grande. Quali tra le successioni $1/n$, $-1/n$ e $(-1)^n/n$ convergono a $0$ sulla retta di Sorgenfrey?
:::

::: exercise exr:sax-t1-closed-proof {level=2}
Dimostra la @prop:sax-t1-closed.
:::

::: exercise exr:sax-subspace-regular {level=2}
Sia $A$ un sottospazio di uno spazio regolare $X$. Dimostra che $A$ è regolare. (Gli insiemi chiusi di $A$ sono gli insiemi $F \cap A$ con $F$ chiuso in $X$.)
:::

::: exercise exr:sax-second-countable-proof {level=2}
Dimostra la parte 1 del @thm:sax-second-countable. Per la proprietà di Lindelöf, sia $\mathcal{U}$ un ricoprimento aperto e, per ogni insieme della base contenuto in qualche insieme di $\mathcal{U}$, scegli uno di questi insiemi.
:::

::: exercise exr:sax-rr-not-first {level=2}
Sia $\mathbb{R}^{\mathbb{R}}$ il prodotto di copie di $\mathbb{R}$, una per ogni numero reale, con la topologia prodotto. Dimostra che non è primo numerabile nella funzione nulla. Deducine che non è metrizzabile.
:::

::: exercise exr:sax-closed-subspace-normal {level=2}
Dimostra che un sottospazio chiuso di uno spazio normale è normale. Poi mostra che il sottospazio aperto dei punti con $y > 0$ del piano di Moore è normale, anche se il piano di Moore non lo è.
:::

::: exercise exr:sax-k-line-row {level=2}
Trova la riga della tabella della @fig:sax-table relativa allo spazio dell'@ex:sax-k-line.
:::

::: exercise exr:sax-classify-compute {level=2 compute=true}
Usa il programma dell'@alg:sax-classify.

1. Eseguilo su quattro punti e controlla i conteggi $355$, $219$, $1$, $15$ e $255$ della @fig:sax-finite.
2. Dimostra che uno spazio finito separa i punti dagli insiemi chiusi esattamente quando gli insiemi $U_x$ sono i blocchi di una partizione dello spazio. (Se $y \in U_x$ e $x \notin U_y$, separa $y$ dalla chiusura di $\{ x \}$.) Deducine che i conteggi sono i numeri di Bell $1, 2, 5, 15, 52$.
:::

::: exercise exr:sax-lean {level=2 lean=true}
In Lean con Mathlib, dimostra che ogni insieme finito di uno spazio $T_1$ è chiuso e che uno spazio con un'immersione chiusa in uno spazio normale è normale. Gli enunciati sono `s.Finite → IsClosed s` sotto `[T1Space X]`, e `Topology.IsClosedEmbedding f → NormalSpace X` per `f : X → Y` sotto `[NormalSpace Y]`. Il `NormalSpace` di Mathlib non contiene la condizione $T_1$.
:::

::: lean exr:sax-lean
:::

::: exercise exr:sax-well-ordered-1c {level=3}
Dimostra che $[0, \omega_1)$ è primo numerabile e che $[0, \omega_1]$ non lo è nel punto $\omega_1$.
:::

::: exercise exr:sax-moore-regular {level=3}
Dimostra che il piano di Moore è regolare. (In un punto dell'asse, mostra che la chiusura dell'insieme della base di raggio $r/2$ è contenuta nell'insieme della base di raggio $r$.)
:::

::: exercise exr:sax-lindelof-compact-product {level=3}
Sia $X$ uno spazio di Lindelöf e $K$ uno spazio compatto. Dimostra che $X \times K$ è uno spazio di Lindelöf. (Usa il lemma del tubo, il @thm:tcpt-tube.) Perché questo non contraddice la @prop:sax-sorgenfrey-plane?
:::

::: exercise exr:sax-jones {level=4 source=jones1937}
Jones enuncia il suo lemma per spazi separabili e normali. Leggi l'enunciato nel suo articolo. Supponi $2^{\aleph_1} > 2^{\aleph_0}$, un enunciato che gli assiomi della teoria degli insiemi non decidono. Dimostra allora che ogni sottoinsieme chiuso discreto di uno spazio separabile normale è numerabile. Quale passo della dimostrazione del @thm:sax-jones usa che $D$ è chiuso?
:::

::: exercise exr:sax-sorgenfrey {level=4 source=sorgenfrey1947}
Sorgenfrey definì la sua retta in una breve nota sui prodotti. Leggila. Poi dimostra che il piano di Sorgenfrey non è normale senza il lemma di Jones. Sia $A$ l'insieme dei punti $(x, -x)$ con $x$ razionale e $B$ l'insieme di quelli con $x$ irrazionale. Supponi che $U \supseteq A$ e $V \supseteq B$ siano disgiunti e aperti. Per ogni $x$ irrazionale scegli $n$ tale che $[x, x + 1/n) \times [-x, -x + 1/n) \subseteq V$, e sia $K_n$ l'insieme degli $x$ con questo $n$. Usa il @thm:baire-category per trovare un $n$ e un intervallo in cui $K_n$ è denso, e giungi a una contraddizione.
:::
