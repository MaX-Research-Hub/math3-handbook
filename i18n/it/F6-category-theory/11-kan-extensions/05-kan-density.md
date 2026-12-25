---
title: Il teorema di densità
source: content/F6-category-theory/11-kan-extensions/05-kan-density.md
source_hash: "df9af634"
translator: agent
reviewed_by: ""
---

Questa sezione mostra che ogni prefascio è un colimite di prefasci rappresentabili. Poi un funtore su una categoria piccola si estende lungo l'immersione di Yoneda a tutti i prefasci, e l'estensione è un aggiunto sinistro.

## I prefasci come colimiti di rappresentabili

Sia $\mathcal{C}$ una categoria piccola e sia $P$ un prefascio su $\mathcal{C}$ (@def:yon-presheaf). Sia $\pi \colon \operatorname{el}(P) \to \mathcal{C}$ la proiezione $(c, p) \mapsto c$ dalla categoria degli elementi (@def:yon-elements). Per ogni oggetto $(c, p)$, il lemma di Yoneda (@thm:yon-lemma) dà la trasformazione $\hat{p} \colon \mathsf{y}(c) \Rightarrow P$ con $\hat{p}_x(f) = P(f)(p)$ per $f \colon x \to c$. Sia $f \colon (c', p') \to (c, p)$ un morfismo di $\operatorname{el}(P)$, quindi $P(f)(p) = p'$. Per $g \colon x \to c'$,
$$ \hat{p}_x(f \circ g) = P(g)(P(f)(p)) = P(g)(p') = \hat{p}'_x(g) . $$
Quindi $\hat{p} \circ \mathsf{y}(f) = \hat{p}'$, e le trasformazioni $\hat{p}$ formano un cocono su $\mathsf{y} \circ \pi$ con vertice $P$.

::: theorem thm:kan-density (Teorema di densità)
Sia $\mathcal{C}$ una categoria piccola e sia $P$ un prefascio su $\mathcal{C}$. Il cocono $(\hat{p})$ è un colimite, quindi
$$ P \cong \operatorname{colim}_{(c, p) \in \operatorname{el}(P)} \mathsf{y}(c) . $$ {#eq:kan-density}
Ogni prefascio è un colimite di prefasci rappresentabili.
:::

::: proof
Per il duale del @thm:lim-pointwise, basta verificare il colimite in ogni oggetto $x$. Per la @prop:lim-set, il colimite degli insiemi $\mathsf{y}(c)(x) = \mathcal{C}(x, c)$ è l'insieme delle coppie $[(c, p), f]$ con $f \colon x \to c$, modulo la relazione generata da $[(c', p'), g] \sim [(c, p), f \circ g]$ per ogni morfismo $f \colon (c', p') \to (c, p)$. Il cocono manda $[(c, p), f]$ in $P(f)(p)$. Il morfismo $f \colon (x, P(f)(p)) \to (c, p)$ di $\operatorname{el}(P)$ dà $[(x, P(f)(p)), 1_x] \sim [(c, p), f]$. Quindi ogni classe contiene una coppia $[(x, q), 1_x]$, che l'applicazione manda in $q$. Due classi con immagine $q$ contengono entrambe $[(x, q), 1_x]$, quindi sono uguali, e l'applicazione è una biiezione.
:::

::: lean thm:kan-density
:::

Questo risultato è il **teorema di densità**: i prefasci rappresentabili sono densi, poiché ogni prefascio è incollato a partire da essi. La @fig:kan-density calcola il colimite per un prefascio su $\mathsf{2}$.

::: figure fig:kan-density {fig=f6-kan-density width=0.95}
Un prefascio $P$ sulla categoria $\mathsf{2}$ come colimite di rappresentabili. A sinistra: la categoria degli elementi $\operatorname{el}(P)$ del prefascio $P$ con $P(1) = \{a\}$, $P(0) = \{b, c\}$ e $P(u)(a) = b$, per il morfismo $u \colon 0 \to 1$. Ha gli oggetti $(0, b)$, $(0, c)$ e $(1, a)$, e un morfismo che non è un'identità, $u \colon (0, b) \to (1, a)$. A destra: i rappresentabili $\mathsf{y}(0)$, $\mathsf{y}(0)$ e $\mathsf{y}(1)$, uno per ogni oggetto di $\operatorname{el}(P)$. La copia di $\mathsf{y}(0)$ in $(0, b)$ è incollata a $\mathsf{y}(1)$ lungo $\mathsf{y}(u)$, mentre la copia in $(0, c)$ resta isolata. Il programma calcola il colimite in ogni oggetto e trova $2$ elementi in $0$ e $1$ elemento in $1$.
:::

Seguono tre casi particolari.

1. *Prefasci su $\mathsf{2}$.* Un prefascio su $\mathsf{2}$ è un'applicazione $P(1) \to P(0)$. Per la @fig:kan-density, è incollato a partire da una copia di $\mathsf{y}(1)$ per ogni elemento di $P(1)$ e una copia di $\mathsf{y}(0)$ per ogni elemento di $P(0)$.
2. *Grafi.* Per la categoria con due morfismi $s, t \colon 0 \to 1$, i prefasci sono i grafi orientati. Il rappresentabile $\mathsf{y}(0)$ è un vertice, e $\mathsf{y}(1)$ è un arco con due estremi distinti. Il teorema costruisce ogni grafo a partire da un vertice per ogni vertice e un arco per ogni arco, incollati lungo le applicazioni sorgente e destinazione.
3. *Gruppi.* Per un gruppo $G$, un prefascio su $\mathsf{B}G$ è un $G$-insieme a destra $X$, e $\mathsf{y}(\ast)$ è $G$ che agisce su sé stesso a destra. Un oggetto di $\operatorname{el}(X)$ è un elemento $x$, e un morfismo $x' \to x$ è un $g$ con $x g = x'$. Quindi $X$ è incollato a partire da una copia di $G$ per ogni elemento, e un'orbita $x G$ è $G$ modulo lo stabilizzatore di $x$.

## Estensione lungo l'immersione di Yoneda

::: theorem thm:kan-yoneda-extension (Estensione lungo l'immersione di Yoneda)
Sia $\mathcal{C}$ una categoria piccola, sia $\mathcal{E}$ una categoria localmente piccola e cocompleta, e sia $F \colon \mathcal{C} \to \mathcal{E}$ un funtore.

1. L'estensione di Kan sinistra $\operatorname{Lan}_{\mathsf{y}} F$ esiste, è puntuale, e
$$ (\operatorname{Lan}_{\mathsf{y}} F)(P) = \operatorname{colim}_{(c, p) \in \operatorname{el}(P)} F(c) . $$ {#eq:kan-realization}
La sua unità $F \Rightarrow (\operatorname{Lan}_{\mathsf{y}} F) \circ \mathsf{y}$ è un isomorfismo.
2. Il funtore $\operatorname{Lan}_{\mathsf{y}} F$ è aggiunto sinistro di $R \colon \mathcal{E} \to [\mathcal{C}^{\mathrm{op}}, \mathsf{Set}]$ con $R(e) = \mathcal{E}(F(-), e)$.
3. Ogni funtore $L \colon [\mathcal{C}^{\mathrm{op}}, \mathsf{Set}] \to \mathcal{E}$ che conserva i colimiti, con $L \circ \mathsf{y} \cong F$, è isomorfo a $\operatorname{Lan}_{\mathsf{y}} F$.
:::

::: proof
Un oggetto di $(\mathsf{y} \downarrow P)$ è una coppia $(c, a)$ con $a \colon \mathsf{y}(c) \Rightarrow P$. Per il lemma di Yoneda, $a = \hat{p}$ per un unico $p \in P(c)$. Un morfismo $(c, \hat{p}) \to (c', \hat{p}')$ è un $f \colon c \to c'$ con $\hat{p}' \circ \mathsf{y}(f) = \hat{p}$, cioè con $P(f)(p') = p$. Quindi $(\mathsf{y} \downarrow P) \cong \operatorname{el}(P)$ su $\mathcal{C}$. La categoria $\operatorname{el}(P)$ è piccola, quindi il colimite esiste, e il @thm:kan-pointwise dà il punto 1. L'unità è un isomorfismo poiché $\mathsf{y}$ è pienamente fedele (@thm:yon-embedding), per la @sec:kan-pointwise.

Per il punto 2, un morfismo dal colimite dell'@eq:kan-realization a $e$ è un cocono, cioè una famiglia di morfismi $F(c) \to e$, cioè di elementi di $R(e)(c)$. La condizione di cocono dice che questa famiglia è una trasformazione naturale $P \Rightarrow R(e)$, e l'@exr:kan-yoneda-unique verifica i dettagli.

Per il punto 3, scriviamo $P$ come il colimite dell'@eq:kan-density. Allora $L(P) \cong \operatorname{colim} L(\mathsf{y}(c)) \cong \operatorname{colim} F(c)$, e questi isomorfismi sono naturali in $P$.
:::

::: lean thm:kan-yoneda-extension
:::

Il punto 3 afferma che $[\mathcal{C}^{\mathrm{op}}, \mathsf{Set}]$ è il cocompletamento libero di $\mathcal{C}$: un funtore da essa che conserva i colimiti è determinato dai suoi valori sui rappresentabili. La @fig:kan-yoneda-extension calcola un'estensione.

::: figure fig:kan-yoneda-extension {fig=f6-kan-yoneda-extension width=0.95}
L'estensione lungo l'immersione di Yoneda, per la categoria con due morfismi $s, t \colon 0 \to 1$. A sinistra: un prefascio $P$ su questa categoria è un grafo orientato, con vertici $P(0)$, archi $P(1)$, e le applicazioni $P(s)$ e $P(t)$ che danno la sorgente e la destinazione di ogni arco. Il triangolo ha $3$ vertici e $3$ archi. A destra: il funtore $F$ manda $0$ in un punto, $1$ nell'intervallo $[0, 1]$, e $s$ e $t$ nei suoi due estremi. Allora $\operatorname{Lan}_{\mathsf{y}} F$ incolla un intervallo per ogni arco ai punti dei suoi due estremi, e manda il triangolo in una circonferenza. Il programma costruisce la categoria degli elementi del triangolo, con $6$ oggetti e $6$ morfismi che non sono identità. Verifica che lo spazio incollato è connesso, con caratteristica di Eulero $0$ e due estremi in ogni punto.
:::

Seguono tre casi particolari.

1. *L'identità.* Per $F = \mathsf{y}$, il colimite dell'@eq:kan-realization è $P$ per il @thm:kan-density. Quindi $\operatorname{Lan}_{\mathsf{y}} \mathsf{y}$ è il funtore identità, e $R$ è l'identità, poiché $R(Q)(c) = \operatorname{Nat}(\mathsf{y}(c), Q) \cong Q(c)$.
2. *Grafi e spazi.* Per $F$ come nella @fig:kan-yoneda-extension, $\operatorname{Lan}_{\mathsf{y}} F$ manda un grafo nello spazio con un punto per ogni vertice e un intervallo per ogni arco. L'aggiunto destro $R$ manda uno spazio $X$ nel grafo con i punti di $X$ come vertici e i cammini $[0, 1] \to X$ come archi.
3. *Insiemi simpliciali.* Sia $\mathcal{C}$ la categoria simpliciale, con le catene $[n] = \{0 < 1 < \dots < n\}$ come oggetti e le applicazioni monotone come morfismi. I suoi prefasci sono gli insiemi simpliciali. Se $F([n])$ è l'$n$-simplesso standard, $\operatorname{Lan}_{\mathsf{y}} F$ è la realizzazione geometrica, e $R$ è il complesso singolare di uno spazio. Se $F([n])$ è la catena $[n]$ come categoria, $R$ manda una categoria piccola nel suo nervo.

Il nervo è il punto di partenza dei metodi simpliciali di G5.

::: check chk:kan-density
1. Sia $P$ il prefascio su $\mathsf{2}$ con $P(1) = \{a, a'\}$ e $P(0) = \{b\}$. Elenca gli oggetti e i morfismi di $\operatorname{el}(P)$ che non sono identità.
2. Sia $P$ il grafo con un vertice e un cappio. Descrivi $(\operatorname{Lan}_{\mathsf{y}} F)(P)$ per $F$ come nella @fig:kan-yoneda-extension.
3. Per il funtore $F$ della @fig:kan-yoneda-extension, descrivi gli archi di $R(X)$ da un vertice $x$ a sé stesso.
:::
