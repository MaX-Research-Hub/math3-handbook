---
title: Grafi e bouquet
source: content/G5-algebraic-topology/03-van-kampen/04-svk-graphs.md
source_hash: "9c875178"
translator: agent
reviewed_by: ""
---

Il Capitolo 1 ha dimostrato che un grafo finito connesso ha il tipo omotopico di un bouquet di circonferenze (@prop:htpy-graph-wedge). Con la @prop:svk-wedge ora conosciamo il gruppo di quel bouquet. Questa sezione introduce i grafi con un numero qualsiasi di lati e calcola il gruppo di un grafo direttamente a partire da un albero massimale, con una base libera che possiamo leggere dal disegno.

## Grafi e alberi

::: definition def:svk-graph (Grafo) {lean="none: this library has no graphs as spaces yet"}
Un **grafo topologico** $X$ è dato da un insieme $X^0$ di vertici, un insieme $E$ di lati e, per ogni lato $e$, un inizio e una fine in $X^0$, che possono essere uguali. Come spazio, $X$ è un quoziente dell'unione disgiunta di $X^0$ e di una copia $I_e$ di $I$ per ogni lato. In $X$, $0 \in I_e$ è incollato all'inizio di $e$ e $1 \in I_e$ alla sua fine. L'immagine di $I_e$ è il lato chiuso $e$.
:::

Per la definizione di topologia quoziente, un insieme $W \subseteq X$ è aperto esattamente quando la sua controimmagine in ogni $I_e$ è aperta e $W \cap X^0$ è aperto nello spazio discreto $X^0$, e questa non è una condizione. Lo stesso vale per gli insiemi chiusi. Un *sottografo* è un'unione di vertici e lati chiusi che contiene gli estremi dei suoi lati. Per il criterio sopra, ogni sottografo è chiuso. Un grafo finito è il grafo finito del Capitolo 1. Un grafo è connesso esattamente quando è connesso per archi. Il motivo è che da ogni punto un cammino arriva a un vertice, e i vertici che un cammino può raggiungere da un vertice formano un sottografo aperto e chiuso.

Un *albero* è un grafo connesso in cui nessun cammino chiuso di lunghezza positiva percorre lati distinti, come nel Capitolo 1. Un albero finito è contraibile (@lem:htpy-tree). Anche un albero con infiniti lati è contraibile. L'induzione del @lem:htpy-tree non termina più, e l'@exr:svk-tree-contractible dà un'altra dimostrazione, per tutti gli alberi [@hatcher2002, Sezione 1.A].

::: definition def:svk-maximal-tree (Albero massimale) {lean="none: Mathlib has spanning trees only for simple graphs"}
Un **albero massimale** di un grafo $X$ è un sottografo che è un albero e contiene ogni vertice di $X$.
:::

Un albero $T$ in $X$ che contiene ogni vertice è massimale tra i sottografi di $X$ che sono alberi. Un lato di $X$ fuori da $T$ ha tutti e due gli estremi in $T$, quindi aggiungendolo a $T$ ottieni un cammino chiuso che percorre lati distinti. Il viceversa è il lemma seguente, che dimostra anche l'esistenza degli alberi massimali.

::: lemma lem:svk-maximal-tree (Esistenza degli alberi massimali) {lean="none: Mathlib has spanning trees only for simple graphs"}
Ogni grafo connesso $X$ ha un albero massimale.
:::

::: proof
Ordiniamo per inclusione i sottografi di $X$ che sono alberi. Un singolo vertice è uno di essi. L'unione di una catena di alberi è un albero. È connesso, poiché due suoi punti qualsiasi appartengono a un albero della catena. Non ha cicli, poiché un cammino chiuso che percorre lati distinti usa un numero finito di lati, tutti contenuti in un albero della catena. Per il lemma di Zorn (@thm:cho-zorn) esiste un albero $T$ massimale rispetto all'inclusione. Supponi che un vertice di $X$ non sia in $T$. Poiché $X$ è connesso, qualche lato $e$ ha un estremo in $T$ e l'altro estremo $v$ fuori da $T$. Altrimenti i vertici di $T$ con i lati tra loro, e gli altri vertici con i lati tra loro, sarebbero due sottografi disgiunti e non vuoti, tutti e due chiusi, di unione $X$. Allora $T \cup e$ sarebbe un albero più grande di $T$, il che è impossibile.
:::

Per un grafo finito, il Capitolo 1 costruisce un albero massimale aggiungendo un lato alla volta, senza bisogno del lemma di Zorn. Un albero finito con $V$ vertici ha $V - 1$ lati. La @fig:svk-maximal-tree mostra un albero massimale in un grafo con $5$ vertici.

::: figure fig:svk-maximal-tree {fig=g5-svk-maximal-tree width=0.75}
Un grafo con $5$ vertici e $7$ lati. I quattro lati spessi formano un albero massimale $T$. I tre lati sottili $e_1$, $e_2$ ed $e_3$ stanno fuori da $T$. Ognuno dà il laccio $\gamma_{e_i}$ che percorre $T$ da $x_0$ all'inizio di $e_i$, lungo $e_i$, e di nuovo in $T$ per il ritorno. Il gruppo del grafo è libero su questi tre lacci.
:::

## Il gruppo di un grafo

Sia $X$ un grafo connesso, $T$ un albero massimale e $x_0$ un vertice. Per ogni lato $e$ fuori da $T$ sia $\gamma_e$ il seguente laccio in $x_0$. Percorre $T$ fino all'inizio di $e$, poi lungo $e$, e poi in $T$ di nuovo dalla fine di $e$ a $x_0$. I cammini in $T$ sono unici a meno di omotopia con gli estremi fissi. Infatti $T$ è contraibile (@exr:svk-tree-contractible), quindi il suo gruppo è banale (@thm:fgrp-homotopy-invariance). Per due cammini $p$ e $p'$ in $T$ con gli stessi estremi, il laccio $p \cdot \bar{p}'$ è nullomotopo, quindi $p \simeq p'$. Così la classe $[\gamma_e]$ dipende solo da $e$.

::: theorem thm:svk-graph-free (Il gruppo di un grafo è libero) {lean="none: the proof needs the theorem of Seifert and van Kampen, which Mathlib does not have"}
Sia $X$ un grafo connesso con un albero massimale $T$. Allora $\pi_1(X, x_0)$ è il gruppo libero con base $[\gamma_e]$, per i lati $e$ di $X$ che non stanno in $T$.
:::

::: proof
Usiamo il fatto che $T$ è contraibile, che l'@exr:svk-tree-contractible dimostra per un albero infinito. Se ogni lato sta in $T$, allora $X = T$ è contraibile e il suo gruppo è il gruppo libero senza generatori. Altrimenti, sia $Y$ un sottografo che contiene tutti i vertici. Sia $N(Y)$ l'unione di $Y$ e dei punti degli altri lati a distanza minore di $\frac13$ da un estremo, misurata in $I_e$. La sua controimmagine in ogni $I_e$ è aperta, quindi $N(Y)$ è aperto. Far rientrare i pezzetti finali di questi lati nei loro estremi è una retrazione per deformazione di $N(Y)$ su $Y$. Deriva da un'omotopia dell'unione disgiunta che rispetta l'incollaggio. La controimmagine di $N(Y)$ è aperta e satura, quindi l'applicazione quoziente si restringe a un'applicazione quoziente su $N(Y)$, come nell'@ex:htpy-punctured-torus, e il @cor:htpy-quotient-homotopy si applica.

Per ogni lato $e$ fuori da $T$ sia $A_e = N(T \cup e) = N(T) \cup e$. Questi insiemi sono aperti e coprono $X$, ognuno contiene $x_0$, e per $e \neq f$ ogni intersezione doppia e ogni intersezione tripla è $N(T)$. L'insieme $N(T)$ si retrae su $T$, quindi è connesso per archi e semplicemente connesso. L'insieme $A_e$ si retrae su $T \cup e$. La dimostrazione del @lem:htpy-graph-hep, per il singolo lato $e$, mostra che $(T \cup e, T)$ ha la proprietà di estensione dell'omotopia. Per il @thm:htpy-collapse l'applicazione quoziente $T \cup e \to (T \cup e)/T$ è un'equivalenza omotopica. Il quoziente è il lato $e$ con i suoi due estremi incollati, una circonferenza (@prop:spq-circle), e manda $\gamma_e$ nel laccio che la percorre una volta. Quindi $\pi_1(A_e) \cong \mathbb{Z}$, generato da $[\gamma_e]$ (@thm:fgrp-circle, @thm:fgrp-homotopy-invariance). Per il @thm:svk-van-kampen, con $N$ banale, $\pi_1(X)$ è il prodotto libero di queste copie di $\mathbb{Z}$, che è il gruppo libero sui $[\gamma_e]$ (@ex:svk-free-group).
:::

Questa è la dimostrazione che A3 aveva promesso nelle sue note: il gruppo fondamentale di un grafo è libero.

::: corollary cor:svk-graph-rank (Il rango di un grafo) {lean="none: the proof needs the group of a graph, which this library has not stated yet"}
Un grafo finito connesso con $V$ vertici ed $E$ lati ha gruppo $F_{E - V + 1}$. Due grafi finiti connessi hanno lo stesso tipo omotopico esattamente quando hanno lo stesso numero $E - V$.
:::

::: proof
Un albero massimale ha $V - 1$ lati, quindi $E - V + 1$ lati stanno fuori dall'albero, e il @thm:svk-graph-free si applica. Se due grafi hanno lo stesso $E - V$, tutti e due hanno il tipo omotopico di un bouquet di $E - V + 1$ circonferenze (@prop:htpy-graph-wedge). Se hanno lo stesso tipo omotopico, i loro gruppi sono isomorfi (@thm:fgrp-homotopy-invariance), e il rango di un gruppo libero è determinato dal gruppo (@prop:pres-rank).
:::

Il grafo della @fig:svk-maximal-tree ha $7 - 5 + 1 = 3$ generatori liberi. Il grafo completo su $4$ vertici ha $E = 6$ e $V = 4$, quindi il suo gruppo è $F_3$. Il grafo theta ha $E = 3$ e $V = 2$, e il suo gruppo è $F_2$, in accordo con l'@ex:svk-figure-eight.

::: definition def:svk-bouquet (Bouquet) {lean="none: Mathlib has no bouquet of circles"}
Il **bouquet** indicizzato da un insieme $J$ è il wedge $\bigvee_{j \in J} S^1$. Come grafo ha un vertice e un lato per ogni $j \in J$, con tutti e due gli estremi nel vertice.
:::

Il bouquet ha gruppo $F(J)$, per il @thm:svk-graph-free con l'albero di un vertice, oppure per la @prop:svk-wedge. La dimostrazione della @prop:htpy-graph-wedge funziona anche per un grafo connesso infinito $X$, usando il @lem:htpy-graph-hep su tutti i lati insieme e l'@exr:svk-tree-contractible: $X$ ha il tipo omotopico del bouquet $X / T$ sui lati fuori da $T$.

## Il grafo di Cayley del gruppo libero

Il grafo di Cayley $\Gamma$ di $F_2$ rispetto ai generatori $a$ e $b$ (@def:cos-cayley-graph) è un grafo nel senso della @def:svk-graph. I suoi vertici sono gli elementi di $F_2$, e per ogni $w$ ha un lato etichettato $a$ da $w$ a $w a$ e un lato etichettato $b$ da $w$ a $w b$. A3 ha mostrato che $\Gamma$ è un albero: un cammino da $1$ che non torna indietro legge una parola ridotta, e due parole ridotte diverse indicano elementi diversi. La @fig:svk-cayley-tree disegna i vertici a distanza al più $4$ da $1$. Il numero di parole ridotte di lunghezza $n \ge 1$ è $4 \cdot 3^{n - 1}$, poiché la prima lettera ha $4$ scelte e ogni lettera successiva $3$. Quindi la palla di raggio $4$ ha $1 + 4 + 12 + 36 + 108 = 161$ vertici.

::: figure fig:svk-cayley-tree {fig=g5-svk-cayley-tree width=0.75}
Il grafo di Cayley di $F_2$ fino alla profondità $4$. Il vertice $1$ è al centro. I lati orizzontali portano la lettera $a$, i lati verticali la lettera $b$, e i lati si dimezzano a ogni passo, così l'albero non interseca se stesso. Ogni vertice di $\Gamma$ ha quattro vicini.
:::

Mandiamo ogni vertice di $\Gamma$ nel punto $x_0$ di $S^1 \vee S^1$, ogni lato etichettato $a$ una volta lungo il laccio $a$, e ogni lato etichettato $b$ una volta lungo il laccio $b$. Questa applicazione $p \colon \Gamma \to S^1 \vee S^1$ è continua, per il criterio sugli insiemi aperti sopra. Un cammino in $S^1 \vee S^1$ che percorre i lacci nell'ordine di una parola si solleva al cammino in $\Gamma$ da $1$ che legge la stessa parola. Il sollevamento è un laccio esattamente quando la parola si riduce a $1$, cioè quando il cammino è nullomotopo. Il Capitolo 4 rende questo preciso: $p$ è il rivestimento universale della figura a otto, e i suoi grafi di rivestimento danno una dimostrazione del teorema di Nielsen-Schreier (@thm:pres-nielsen-schreier).

::: check chk:svk-graphs
1. Calcola $E - V + 1$ per il grafo degli spigoli di un prisma triangolare, con $6$ vertici e $9$ lati.
2. Nella @fig:svk-maximal-tree, sostituisci l'albero con un altro albero massimale. Cambia il numero di generatori liberi?
3. Nel grafo di Cayley di $F_2$, quanti vertici stanno a distanza esattamente $3$ da $1$, e quale parola ridotta indica il vertice raggiunto dal cammino $a$, $b$, $b^{-1}$, $a$?
:::
