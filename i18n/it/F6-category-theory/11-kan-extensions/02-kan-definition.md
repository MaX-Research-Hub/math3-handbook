---
title: estensioni di Kan sinistre e destra
source: content/F6-category-theory/11-kan-extensions/02-kan-definition.md
source_hash: "28c8da92"
translator: agent
reviewed_by: ""
---

Questa sezione definisce le estensioni di Kan tramite le loro proprietà universali. Dimostra che sono aggiunti di una restrizione, e che i colimiti, i limiti e i $G$-insiemi della @sec:kan-induced sono estensioni di Kan.

## La definizione

Siano $K \colon \mathcal{C} \to \mathcal{D}$ e $F \colon \mathcal{C} \to \mathcal{E}$ funtori. La restrizione lungo $K$ manda un funtore $S \colon \mathcal{D} \to \mathcal{E}$ in $K^\ast S = S \circ K$, e una trasformazione naturale $\beta \colon S \Rightarrow S'$ nel whiskering $K^\ast \beta = \beta K$ della @def:fnt-horizontal, con componenti $\beta_{K(c)}$. Cerchiamo un funtore $L \colon \mathcal{D} \to \mathcal{E}$ tale che $L \circ K$ sia vicino a $F$.

::: definition def:kan-left (estensione di Kan sinistra)
Un'**estensione di Kan sinistra** di $F$ lungo $K$ è un funtore $L \colon \mathcal{D} \to \mathcal{E}$ con una trasformazione naturale $\eta \colon F \Rightarrow L \circ K$ che ha la seguente proprietà. Per ogni funtore $S \colon \mathcal{D} \to \mathcal{E}$ e ogni $\alpha \colon F \Rightarrow S \circ K$ esiste un unico $\beta \colon L \Rightarrow S$ tale che
$$ \alpha = \beta K \circ \eta . $$ {#eq:kan-left}
Scriviamo $\operatorname{Lan}_K F$ per $L$, e chiamiamo $\eta$ l'unità.
:::

::: lean def:kan-left
:::

::: definition def:kan-right (estensione di Kan destra)
Un'**estensione di Kan destra** di $F$ lungo $K$ è un funtore $R \colon \mathcal{D} \to \mathcal{E}$ con una trasformazione naturale $\varepsilon \colon R \circ K \Rightarrow F$ tale che per ogni funtore $S \colon \mathcal{D} \to \mathcal{E}$ e ogni $\alpha \colon S \circ K \Rightarrow F$ esista un unico $\beta \colon S \Rightarrow R$ con $\alpha = \varepsilon \circ \beta K$. Scriviamo $\operatorname{Ran}_K F$ per $R$, e chiamiamo $\varepsilon$ la counità.
:::

::: lean def:kan-right
:::

La @fig:kan-left disegna il triangolo di un'estensione di Kan sinistra, e un caso in cui $\mathcal{D}$ è la categoria $\mathsf{2}$ con un morfismo $0 \to 1$ che non è un'identità.

::: figure fig:kan-left {fig=f6-kan-left width=0.95}
L'estensione di Kan sinistra di $F$ lungo $K$, e un caso con $\mathcal{C} = \mathsf{1}$ e $\mathcal{D} = \mathsf{2}$. A sinistra: il funtore $F \colon \mathcal{C} \to \mathcal{E}$ si estende lungo $K \colon \mathcal{C} \to \mathcal{D}$ in $\operatorname{Lan}_K F \colon \mathcal{D} \to \mathcal{E}$, con la trasformazione $\eta \colon F \Rightarrow (\operatorname{Lan}_K F) K$, e ogni $\alpha \colon F \Rightarrow S K$ è $(\beta K) \eta$ per un unico $\beta$. A destra: per $K \colon \mathsf{1} \to \mathsf{2}$ che sceglie l'oggetto $0$, e $F$ con valore $A = \{a_1, a_2, a_3\}$, l'estensione di Kan sinistra è l'applicazione identità di $A$ sul morfismo $0 \to 1$. Il programma verifica la proprietà universale rispetto a tutti i $60$ funtori $S \colon \mathsf{2} \to \mathsf{Set}$ con insiemi di al massimo $3$ elementi. In ogni caso entrambi i lati hanno $|S(0)|^3$ trasformazioni.
:::

La coppia $(L, \eta)$ è una freccia universale da $F$ al funtore $K^\ast$ (@def:adj-universal-arrow). Quindi due estensioni di Kan sinistre $(L, \eta)$ e $(L', \eta')$ di $F$ lungo $K$ sono legate da un unico isomorfismo $\beta \colon L \Rightarrow L'$ con $\beta K \circ \eta = \eta'$, e lo stesso vale per le estensioni di Kan destre. L'unità $\eta$ non è necessariamente un isomorfismo, quindi $L$ è solo la migliore approssimazione di un'estensione. La @sec:kan-pointwise mostra che $\eta$ è un isomorfismo quando $K$ è pienamente fedele e l'estensione è puntuale.

L'estensione di Kan destra nell'esempio della @fig:kan-right ha un insieme di un punto in $1$. Un'estensione di Kan sinistra e un'estensione di Kan destra di uno stesso funtore possono essere diverse, anche lungo un $K$ pienamente fedele.

::: figure fig:kan-right {fig=f6-kan-right width=0.95}
L'estensione di Kan destra di $F$ lungo $K$, e lo stesso esempio con $\mathcal{C} = \mathsf{1}$ e $\mathcal{D} = \mathsf{2}$. A sinistra: il funtore $\operatorname{Ran}_K F \colon \mathcal{D} \to \mathcal{E}$ è accompagnato dalla trasformazione $\varepsilon \colon (\operatorname{Ran}_K F) K \Rightarrow F$, e ogni $\alpha \colon S K \Rightarrow F$ è $\varepsilon (\beta K)$ per un unico $\beta$. A destra: per $K \colon \mathsf{1} \to \mathsf{2}$ che sceglie l'oggetto $0$, e $F$ con valore $A = \{a_1, a_2, a_3\}$, l'estensione di Kan destra è l'applicazione da $A$ a un insieme con un elemento. Il programma verifica la proprietà universale rispetto agli stessi $60$ funtori $S$, e in ogni caso entrambi i lati hanno $3^{|S(0)|}$ trasformazioni.
:::

## estensioni di Kan come aggiunti

Quando esistono tutte le estensioni di Kan sinistre lungo $K$, esse formano un funtore.

::: theorem thm:kan-adjoint (Le estensioni di Kan sono aggiunti della restrizione)
Sia $K \colon \mathcal{C} \to \mathcal{D}$ un funtore tra categorie piccole, e sia $\mathcal{E}$ una categoria tale che ogni $F \colon \mathcal{C} \to \mathcal{E}$ abbia un'estensione di Kan sinistra $(\operatorname{Lan}_K F, \eta_F)$ lungo $K$. Allora esiste un unico modo di fare di $F \mapsto \operatorname{Lan}_K F$ un funtore $\operatorname{Lan}_K \colon [\mathcal{C}, \mathcal{E}] \to [\mathcal{D}, \mathcal{E}]$ tale che $\eta$ sia naturale in $F$. Con questo funtore,
$$ \operatorname{Lan}_K \dashv K^\ast , $$ {#eq:kan-adjoint}
con unità $\eta$. Dualmente, se ogni $F$ ha un'estensione di Kan destra lungo $K$, allora $K^\ast \dashv \operatorname{Ran}_K$, con counità $\varepsilon$.
:::

::: proof
Per una trasformazione $\alpha \colon F \Rightarrow K^\ast S$, una trasformazione $\beta \colon \operatorname{Lan}_K F \Rightarrow S$ con $K^\ast \beta \circ \eta_F = \alpha$ è esattamente il $\beta$ dell'@eq:kan-left. Quindi $(\operatorname{Lan}_K F, \eta_F)$ è una freccia universale da $F$ a $K^\ast$ (@def:adj-universal-arrow), e il @thm:adj-universal-arrows dà il funtore e l'aggiunzione. L'enunciato sulle estensioni di Kan destre è l'enunciato duale.
:::

::: lean thm:kan-adjoint
:::

Viceversa, l'unità di un'aggiunzione è una freccia universale. Quindi se $K^\ast$ ha un aggiunto sinistro $L$ con unità $\eta$, allora ogni $(L(F), \eta_F)$ è un'estensione di Kan sinistra di $F$ lungo $K$.

Per l'inclusione $i \colon \mathsf{B}H \to \mathsf{B}G$, il @thm:kan-induced dà entrambi gli aggiunti di $i^\ast$. Quindi $\operatorname{Lan}_i X = G \times_H X$, con unità $x \mapsto [e, x]$, e $\operatorname{Ran}_i X = \operatorname{Hom}_H(G, X)$, con counità $\varphi \mapsto \varphi(e)$.

## Colimiti e limiti

Sia $\mathsf{1}$ la categoria con un oggetto e un morfismo, e sia $! \colon \mathcal{C} \to \mathsf{1}$ l'unico funtore. Un funtore $\mathsf{1} \to \mathcal{E}$ è un oggetto $T$ di $\mathcal{E}$, e la restrizione $!^\ast T$ è il funtore costante $\Delta T$ con valore $T$.

::: proposition prop:kan-limits (Colimiti e limiti come estensioni di Kan)
Sia $F \colon \mathcal{C} \to \mathcal{E}$ un funtore. Una coppia $(T, \eta)$ formata da un oggetto $T$ e una trasformazione $\eta \colon F \Rightarrow \Delta T$ è un'estensione di Kan sinistra di $F$ lungo $! \colon \mathcal{C} \to \mathsf{1}$ esattamente quando i morfismi $\eta_c \colon F(c) \to T$ formano un colimite di $F$. Dualmente, le estensioni di Kan destre di $F$ lungo $!$ sono i limiti di $F$.
:::

::: proof
Una trasformazione $\alpha \colon F \Rightarrow \Delta S$ è un cocono con vertice $S$ (@def:lim-cone). Una trasformazione $T \Rightarrow S$ tra funtori $\mathsf{1} \to \mathcal{E}$ è un unico morfismo $\beta \colon T \to S$, e $\beta ! \circ \eta$ ha componenti $\beta \circ \eta_c$. Quindi l'@eq:kan-left dice che ogni cocono si fattorizza attraverso $\eta$ per un unico $\beta$, che è la definizione di colimite (@def:lim-limit). Il ragionamento duale dà i limiti.
:::

::: lean prop:kan-limits
:::

Con il @thm:kan-adjoint, la proposizione dice che $\operatorname{colim} \dashv \Delta \dashv \lim$ quando esistono tutti i colimiti e limiti di forma $\mathcal{C}$. Questa è la descrizione dei limiti data da Kan nell'@exr:lim-kan. Tre forme danno tre esempi.

1. *Due oggetti.* Per la categoria discreta con due oggetti, $\operatorname{Lan}_! F$ è il coprodotto $F(0) \sqcup F(1)$ e $\operatorname{Ran}_! F$ è il prodotto $F(0) \times F(1)$.
2. *Una coppia parallela.* Per la categoria con due morfismi $u, v \colon 0 \to 1$, $\operatorname{Lan}_! F$ è il coequalizzatore di $F(u)$ e $F(v)$, e $\operatorname{Ran}_! F$ è l'equalizzatore.
3. *Nessun oggetto.* Per la categoria vuota, $\operatorname{Lan}_! F$ è un oggetto iniziale di $\mathcal{E}$, e $\operatorname{Ran}_! F$ è un oggetto terminale.

::: check chk:kan-definition
1. Sia $K \colon \mathcal{C} \to \mathcal{D}$ un isomorfismo di categorie. Dimostra che $F \circ K^{-1}$, con la trasformazione identità, è un'estensione di Kan sinistra e un'estensione di Kan destra di $F$ lungo $K$.
2. Sia $\mathcal{C}$ la categoria vuota, e sia $\mathcal{E}$ con un oggetto iniziale $0$. Dimostra che il funtore costante con valore $0$ è un'estensione di Kan sinistra del funtore vuoto lungo ogni $K \colon \mathcal{C} \to \mathcal{D}$.
3. Sia $\mathcal{E}$ la catena $0 < 1 < 2$ come categoria, e sia $K \colon \mathsf{1} \to \mathsf{2}$ che sceglie l'oggetto $0$. Trova $\operatorname{Ran}_K F$ per il funtore $F$ con valore $1$.
:::
