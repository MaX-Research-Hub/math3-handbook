---
title: Conservazione e creazione
source: content/F6-category-theory/05-limits/06-lim-preservation.md
source_hash: "a845bace"
translator: agent
reviewed_by: ""
---

Un funtore manda un cono in un cono. Talvolta manda anche un limite in un limite, e talvolta un limite in basso proviene da esattamente un limite in alto. Questa sezione dà un nome a queste proprietà e le individua per i funtori Hom, i funtori dimenticanti e le categorie di funtori.

## Tre proprietà

Sia $F \colon \mathcal{C} \to \mathcal{E}$ un funtore e sia $D \colon J \to \mathcal{C}$ un diagramma. Un cono $(T, t)$ su $D$ dà il cono $(F(T), F t)$ su $F \circ D$, con gambe $F(t_i)$, poiché $F(D(u)) \circ F(t_i) = F(D(u) \circ t_i) = F(t_j)$.

::: definition def:lim-preserves (Conservazione, riflessione e creazione di limiti)
Sia $F \colon \mathcal{C} \to \mathcal{E}$ un funtore e sia $D \colon J \to \mathcal{C}$ un diagramma con $J$ piccola.

1. $F$ conserva il limite di $D$ quando, per ogni limite $(L, p)$ di $D$, il cono $(F(L), F p)$ è un limite di $F \circ D$. Diciamo che $F$ **conserva i limiti** quando conserva il limite di ciascuno di questi diagrammi.
2. $F$ riflette i limiti di $D$ quando un cono $(T, t)$ su $D$ è un limite ogni volta che $(F(T), F t)$ è un limite di $F \circ D$.
3. $F$ crea i limiti di $D$ quando li riflette e, per ogni limite $(M, q)$ di $F \circ D$, esiste un cono $(T, t)$ su $D$ e un isomorfismo di coni da $(F(T), F t)$ a $(M, q)$. Diciamo che $F$ **crea i limiti** quando crea i limiti di ciascuno di questi diagrammi.

Conservazione, riflessione e creazione di colimiti sono le proprietà duali.
:::

::: lean def:lim-preserves
:::

Due fatti rendono queste proprietà facili da usare. Primo, un cono $(T, t)$ isomorfo a un limite $(L, p)$ tramite un isomorfismo di coni $m \colon T \to L$ è esso stesso un limite. Un cono $(S, s)$ si fattorizza attraverso $L$ in un solo modo con un $h$, quindi si fattorizza attraverso $T$ con $m^{-1} \circ h$ e con nessun altro morfismo. Secondo, per il @thm:lim-unique, un funtore conserva il limite di $D$ non appena manda un solo limite di $D$ in un limite.

La creazione è la più forte delle tre proprietà.

::: lemma lem:lim-creates-preserves (La creazione dà i limiti)
Supponiamo che $F$ crei i limiti di $D$ e che $F \circ D$ abbia un limite. Allora $D$ ha un limite e $F$ lo conserva.
:::

::: proof
Sia $(M, q)$ un limite di $F \circ D$. Per definizione esiste un cono $(T, t)$ su $D$ tale che $(F(T), F t)$ sia isomorfo a $(M, q)$. Per il primo fatto sopra, $(F(T), F t)$ è un limite di $F \circ D$. Poiché $F$ riflette i limiti di $D$, $(T, t)$ è un limite di $D$. Poiché $F$ manda questo limite in un limite, conserva il limite di $D$.
:::

::: lean lem:lim-creates-preserves
:::

## Funtori hom

I funtori Hom conservano tutti i limiti. Questa è la definizione di limite letta in $\mathsf{Set}$.

::: theorem thm:lim-hom-preserves (I funtori Hom conservano i limiti)
Sia $\mathcal{C}$ localmente piccola e sia $X$ un oggetto di $\mathcal{C}$. Il funtore Hom $\operatorname{Hom}(X, -) \colon \mathcal{C} \to \mathsf{Set}$ conserva i limiti. In particolare,
$$ \operatorname{Hom}(X, \lim D) \cong \lim_i \operatorname{Hom}(X, D(i)) $$
per ogni diagramma $D$ che ha un limite, tramite l'applicazione $h \mapsto (p_i \circ h)_i$.
:::

::: proof
Sia $(L, p)$ un limite di $D \colon J \to \mathcal{C}$. Per la @prop:lim-set, un limite del diagramma $i \mapsto \operatorname{Hom}(X, D(i))$ è l'insieme $K$ delle famiglie compatibili: le famiglie $(h_i)$ con $h_i \colon X \to D(i)$ e $D(u) \circ h_i = h_j$ per ogni $u \colon i \to j$. Una tale famiglia è un cono su $D$ con vertice $X$. Per la @def:lim-limit è $(p_i \circ h)_i$ per esattamente un $h \colon X \to L$. Quindi l'applicazione $h \mapsto (p_i \circ h)_i$ è una biiezione da $\operatorname{Hom}(X, L)$ a $K$.

La biiezione è un isomorfismo di coni: l'immagine del cono $\operatorname{Hom}(X, p)$ ha gambe $h \mapsto p_i \circ h$, e queste sono le proiezioni di $K$ dopo la biiezione. Quindi $\operatorname{Hom}(X, L)$ con queste gambe è un limite, per il primo fatto di questa sezione.
:::

::: lean thm:lim-hom-preserves
:::

Il teorema dice che un morfismo in un limite è una famiglia compatibile di morfismi nelle componenti. Tre casi sono familiari.

1. Un'applicazione in un prodotto è una coppia di applicazioni: $\operatorname{Hom}(X, Y \times Z) \cong \operatorname{Hom}(X, Y) \times \operatorname{Hom}(X, Z)$.
2. Il funtore dimenticante $U \colon \mathsf{Grp} \to \mathsf{Set}$ è isomorfo a $\operatorname{Hom}(\mathbb{Z}, -)$, poiché un omomorfismo $\mathbb{Z} \to G$ è determinato dall'immagine di $1$, e ogni immagine è possibile. Quindi $U$ conserva i limiti, e così anche i funtori dimenticanti da $\mathsf{Ring}$, isomorfo a $\operatorname{Hom}(\mathbb{Z}[x], -)$, e da $\mathsf{Top}$, isomorfo a $\operatorname{Hom}(\{\ast\}, -)$. Un funtore isomorfo a uno che conserva i limiti conserva a sua volta i limiti, poiché l'isomorfismo naturale dà un isomorfismo di coni.
3. In $\mathsf{Mod}_R$, un omomorfismo da $R$ è determinato dall'immagine di $1$. Quindi gli elementi di un nucleo, di un prodotto o di un pullback di moduli sono gli elementi della stessa costruzione in $\mathsf{Set}$.

Il funtore Hom contravariante manda i colimiti in limiti: $\operatorname{Hom}(\operatorname{colim} D, X) \cong \lim_i \operatorname{Hom}(D(i), X)$ (@exr:lim-hom-colimits). Un'applicazione uscente da un coprodotto $Y \sqcup Z$ è una coppia di applicazioni uscenti da $Y$ e da $Z$, e un'applicazione uscente da un coequalizzatore è un'applicazione che coincide sulle due immagini.

## Funtori dimenticati

Il funtore dimenticante dei gruppi fa di più che conservare i limiti. Una struttura di gruppo su un limite di insiemi esiste, ed è unica se pretendiamo che le gambe siano omomorfismi.

::: proposition prop:lim-grp-creates (Il funtore dimenticante dei gruppi crea i limiti)
Il funtore dimenticante $U \colon \mathsf{Grp} \to \mathsf{Set}$ crea i limiti.
:::

::: proof
Sia $D \colon J \to \mathsf{Grp}$ un diagramma con $J$ piccola e sia $(M, q)$ un limite di $U \circ D$. Sia $K$ l'insieme delle famiglie compatibili della @prop:lim-set. È un sottogruppo del prodotto diretto $\prod_i D(i)$: se $(x_i)$ e $(y_i)$ sono compatibili, allora $D(u)(x_i y_i) = D(u)(x_i) D(u)(y_i) = x_j y_j$, e lo stesso vale per l'identità e per gli inversi. Per il @thm:lim-unique esiste un isomorfismo di coni $m \colon M \to K$ in $\mathsf{Set}$. Dai a $M$ la legge di gruppo $x \cdot y = m^{-1}(m(x) m(y))$. Allora $m$ è un isomorfismo di gruppi e ogni $q_i$ è la proiezione $K \to D(i)$ composta con $m$, quindi è un omomorfismo. Questo dà un cono in $\mathsf{Grp}$ la cui immagine tramite $U$ è $(M, q)$ stesso.

Per la riflessione, sia $(T, t)$ un cono in $\mathsf{Grp}$ la cui immagine è un limite in $\mathsf{Set}$. Due elementi $a, b \in T$ con $t_i(a) = t_i(b)$ per ogni $i$ sono uguali. Infatti, le applicazioni da un insieme di un punto a $a$ e a $b$ fattorizzano lo stesso cono su $U \circ D$, e un cono si fattorizza attraverso un limite in un solo modo. Sia $(S, s)$ un cono di gruppi. Esiste esattamente un'applicazione $h \colon S \to T$ con $t_i \circ h = s_i$. Per $x, y \in S$,
$$ t_i(h(xy)) = s_i(xy) = s_i(x) s_i(y) = t_i(h(x)) \, t_i(h(y)) = t_i(h(x) h(y)) $$
per ogni $i$, quindi $h(xy) = h(x) h(y)$. Quindi $h$ è un omomorfismo, ed è l'unico che fattorizza il cono, poiché è l'unica applicazione di insiemi.
:::

::: lean prop:lim-grp-creates
:::

La stessa dimostrazione mostra che i funtori dimenticanti da $\mathsf{Ab}$, $\mathsf{Ring}$, $\mathsf{CRing}$ e $\mathsf{Mod}_R$ a $\mathsf{Set}$ creano i limiti. Queste categorie hanno tutti i limiti perché $\mathsf{Set}$ li ha, per il @lem:lim-creates-preserves. I funtori dimenticanti non conservano i colimiti.

1. L'oggetto iniziale di $\mathsf{Grp}$ è il gruppo banale. Il suo insieme sottostante ha un elemento, e l'oggetto iniziale di $\mathsf{Set}$ è l'insieme vuoto.
2. Il coprodotto $\mathbb{Z}/2 \ast \mathbb{Z}/2$ è infinito, per la @sec:lim-products. L'unione disgiunta di due insiemi di cardinalità $2$ ha $4$ elementi. Quindi $U$ non conserva i coprodotti binari.
3. L'inclusione $\mathsf{Ab} \to \mathsf{Grp}$ conserva i limiti, poiché un prodotto o un equalizzatore di gruppi abeliani è abeliano. Non conserva i coprodotti: $\mathbb{Z} \oplus \mathbb{Z}$ è abeliano, ma $\mathbb{Z} \ast \mathbb{Z}$ non lo è.

Il Capitolo 6 spiega questo schema. Un funtore con un aggiunto sinistro conserva i limiti, e i funtori dimenticanti hanno come aggiunti sinistri i funtori liberi. Quindi un funtore dimenticante che non conserva i colimiti non ha un aggiunto destro.

Il funtore dimenticante $U \colon \mathsf{Top} \to \mathsf{Set}$ si comporta in modo nuovo. Per il @thm:lim-top, il limite e il colimite di un diagramma di spazi hanno come insieme sottostante il limite e il colimite degli insiemi sottostanti. Quindi $U$ conserva limiti e colimiti. Ma $U$ non li riflette.

1. Sia $\mathbb{R}_d$ l'insieme $\mathbb{R}$ con la topologia discreta. L'identità $\mathbb{R}_d \to \mathbb{R}$ è un cono sul diagramma con un oggetto $\mathbb{R}$ e la sua identità. La sua immagine in $\mathsf{Set}$ è una biiezione, quindi lì è un limite. Non è un limite in $\mathsf{Top}$, poiché il cono $1_{\mathbb{R}}$ non si fattorizza attraverso di esso con un'applicazione continua.
2. L'insieme $\mathbb{R}^2$ con la topologia discreta e le due proiezioni è un cono sulla coppia $\mathbb{R}, \mathbb{R}$. La sua immagine è un prodotto in $\mathsf{Set}$. Non è un prodotto in $\mathsf{Top}$, poiché la topologia prodotto non è discreta.
3. Dualmente, l'identità $\mathbb{R} \to \mathbb{R}_i$ con la topologia indiscreta è un cocono sul diagramma con un oggetto $\mathbb{R}$. È un colimite in $\mathsf{Set}$, ma non in $\mathsf{Top}$.

Quindi $U$ non crea né limiti né colimiti. Un cono di spazi è un limite solo quando il suo vertice ha la topologia giusta, e gli insiemi non vedono la topologia.

## Limiti nelle categorie di funtori

Un diagramma in una categoria di funtori $[\mathcal{C}, \mathcal{E}]$ dà un diagramma in $\mathcal{E}$ in ogni oggetto di $\mathcal{C}$. I limiti si calcolano lì, un oggetto alla volta.

::: theorem thm:lim-pointwise (Limiti in una categoria di funtori)
Siano $\mathcal{C}$ e $J$ piccole e sia $D \colon J \to [\mathcal{C}, \mathcal{E}]$ un diagramma. Per ogni oggetto $X$ di $\mathcal{C}$, sia $D_X \colon J \to \mathcal{E}$ il diagramma $i \mapsto D(i)(X)$ e sia $(L(X), p_X)$ un limite di $D_X$. Allora c'è un solo modo di fare di $L$ un funtore $\mathcal{C} \to \mathcal{E}$ tale che ogni famiglia $p_i = (p_{i, X})_X$ sia una trasformazione naturale $L \Rightarrow D(i)$. Con questo funtore, $(L, p)$ è un limite di $D$. In particolare, $[\mathcal{C}, \mathcal{E}]$ è completa quando $\mathcal{E}$ è completa.
:::

::: proof
Sia $f \colon X \to Y$ un morfismo di $\mathcal{C}$. Per $u \colon i \to j$ in $J$, la naturalità di $D(u)$ dà $D(u)_Y \circ D(i)(f) = D(j)(f) \circ D(u)_X$. Quindi
$$ D(u)_Y \circ D(i)(f) \circ p_{i, X} = D(j)(f) \circ D(u)_X \circ p_{i, X} = D(j)(f) \circ p_{j, X} , $$
e i morfismi $D(i)(f) \circ p_{i, X}$ formano un cono su $D_Y$ con vertice $L(X)$. Quindi esiste esattamente un $L(f) \colon L(X) \to L(Y)$ tale che
$$ p_{i, Y} \circ L(f) = D(i)(f) \circ p_{i, X} \quad \text{per ogni } i . $$
Questa equazione è il quadrato di naturalità di $p_i$ in $f$, quindi $L(f)$ non ha altra scelta. Per $g \colon Y \to Z$, sia $L(g) \circ L(f)$ sia $L(g \circ f)$ soddisfano l'equazione di $g \circ f$, applicando due volte l'equazione. Fattorizzano lo stesso cono su $D_Z$, quindi sono uguali. Allo stesso modo, $L(1_X) = 1_{L(X)}$. Quindi $L$ è un funtore, ogni $p_i$ è naturale e $(L, p)$ è un cono su $D$, poiché $D(u) \circ p_i = p_j$ vale in ogni $X$.

Sia $(T, t)$ un cono su $D$, con $t_i \colon T \Rightarrow D(i)$. In ogni $X$, i morfismi $t_{i, X}$ formano un cono su $D_X$, quindi esiste esattamente un $m_X \colon T(X) \to L(X)$ con $p_{i, X} \circ m_X = t_{i, X}$. Per $f \colon X \to Y$, i morfismi $L(f) \circ m_X$ e $m_Y \circ T(f)$ danno entrambi
$$ p_{i, Y} \circ L(f) \circ m_X = D(i)(f) \circ t_{i, X} = t_{i, Y} \circ T(f) = p_{i, Y} \circ m_Y \circ T(f) . $$
fattorizzano lo stesso cono su $D_Y$, quindi sono uguali, e $m$ è naturale. È l'unico morfismo di coni, poiché ogni componente è unica.
:::

::: lean thm:lim-pointwise
:::

Per l'enunciato duale, i colimiti si calcolano oggetto per oggetto, quindi $[\mathcal{C}, \mathsf{Set}]$ è completa e cocompleta. Seguono tre esempi.

1. *Azioni.* I $G$-insiemi sono i funtori $\mathsf{B}G \to \mathsf{Set}$. Il prodotto di due $G$-insiemi $X$ e $Y$ è $X \times Y$ con $g \cdot (x, y) = (g \cdot x, g \cdot y)$. Il coprodotto è l'unione disgiunta, con $G$ che agisce su ogni parte.
2. *Frecce.* I funtori $\mathsf{2} \to \mathsf{Set}$ sono le applicazioni $f \colon A \to B$. Il prodotto di $f$ e $f' \colon A' \to B'$ è $f \times f' \colon A \times A' \to B \times B'$.
3. *Prefasci.* Per uno spazio $X$, i prefasci sull'insieme parzialmente ordinato degli aperti di $X$ formano una categoria di funtori. Il prodotto dei prefasci $C(-, \mathbb{R})$ e $C(-, \mathbb{Z})$ assegna $C(V, \mathbb{R}) \times C(V, \mathbb{Z})$ all'aperto $V$.

Il teorema dà una regola per scambiare due limiti. Siano $I$ e $J$ piccole e sia $D \colon I \times J \to \mathcal{E}$ un funtore. Per il @thm:fnt-bifunctor, $D$ è un funtore $I \to [J, \mathcal{E}]$, e anche un funtore $J \to [I, \mathcal{E}]$.

::: corollary cor:lim-commute (I limiti commutano con i limiti)
Sia $\mathcal{E}$ completa e sia $D \colon I \times J \to \mathcal{E}$ un funtore con $I$ e $J$ piccole. Allora
$$ \lim_{i} \lim_{j} D(i, j) \cong \lim_{(i, j)} D(i, j) \cong \lim_{j} \lim_{i} D(i, j) . $$
:::

::: proof
Un cono con vertice $T$ sul diagramma $i \mapsto \lim_j D(i, j)$ è una famiglia di morfismi $T \to \lim_j D(i, j)$ compatibile in $i$. Per la @def:lim-limit, ogni tale morfismo è una famiglia $T \to D(i, j)$ compatibile in $j$. Quindi il cono è una famiglia $t_{ij} \colon T \to D(i, j)$ compatibile con i morfismi di $I$ e di $J$. Questi generano i morfismi di $I \times J$, quindi si tratta di un cono su $D$. La corrispondenza è naturale in $T$, quindi i due limiti rappresentano lo stesso prefascio $\operatorname{Cone}(-, D)$, e sono isomorfi per la @prop:lim-representation e il @thm:yon-unique. Il secondo isomorfismo segue per simmetria.
:::

::: lean cor:lim-commute
:::

Per esempio, $(X \times Y) \times Z \cong X \times (Y \times Z)$, poiché entrambi sono il limite del diagramma discreto su tre oggetti. Il nucleo di $f \times f' \colon A \times A' \to B \times B'$ in $\mathsf{Grp}$ è $\ker f \times \ker f'$, poiché un nucleo è un equalizzatore, e gli equalizzatori commutano con i prodotti. In generale i limiti non commutano con i colimiti. La @sec:lim-filtered individua un caso in cui commutano.

::: check chk:lim-preservation
1. Il funtore dimenticante $\mathsf{Ab} \to \mathsf{Set}$ manda il coprodotto $\mathbb{Z} \oplus \mathbb{Z}$, con le sue due inclusioni, in un coprodotto di insiemi?
2. Dimostra che il funtore $\operatorname{Hom}(\{\ast\}, -) \colon \mathsf{Top} \to \mathsf{Set}$ è isomorfo al funtore dimenticante.
3. Sia $G = \mathbb{Z}/2$ che agisce su $X = G$ per addizione, e su un insieme di un punto $Y$. Trova il numero di elementi e il numero di orbite del prodotto e del coprodotto di $X$ e $Y$ nella categoria dei $G$-insiemi.
:::
