---
title: La dimensione di un'algebra affine
source: content/A7-commutative-algebra/06-nullstellensatz/06-nlst-dimension.md
source_hash: "e3ef43f9"
translator: agent
reviewed_by: ""
---

Per un dominio affine la dimensione definita con le catene di primi (Capitolo 1) è uguale al grado di trascendenza del suo campo delle frazioni (A5). In questa sezione $A = k[a_1, \dots, a_n]$ è un dominio affine su un campo $k$, e $K = k(a_1, \dots, a_n)$ è il suo campo delle frazioni. Per il @thm:aclo-degree-invariant, alcuni degli $a_i$ formano una base di trascendenza di $K$ su $k$. Quindi $d = \operatorname{trdeg}_k K$ è al più $n$.

## Due lemmi

::: lemma lem:nlst-dimension-drop (Il grado di trascendenza diminuisce)
Sia $A$ un dominio affine su $k$ e $\mathfrak{p} \neq (0)$ un ideale primo di $A$. Il campo delle frazioni di $A/\mathfrak{p}$ ha grado di trascendenza su $k$ minore di quello del campo delle frazioni di $A$.
:::

::: proof
Siano $d$ ed $e$ i gradi di trascendenza di $A$ e di $A/\mathfrak{p}$. Scegliamo $g_1, \dots, g_e \in A$ le cui classi modulo $\mathfrak{p}$ formano una base di trascendenza di $A/\mathfrak{p}$. Una relazione polinomiale tra $g_1, \dots, g_e$ in $A$ dà la stessa relazione tra le loro classi. Quindi $g_1, \dots, g_e$ sono algebricamente indipendenti su $k$, e $e \leq d$.

Supponiamo che $e = d$. Allora $g_1, \dots, g_d$ formano una base di trascendenza di $K$ su $k$. Prendiamo $h \in \mathfrak{p}$ con $h \neq 0$. È algebrico su $k(g_1, \dots, g_d)$. Dopo aver eliminato i denominatori si ha una relazione
$$ c_0 + c_1 h + \dots + c_s h^s = 0 , \qquad c_i \in k[g_1, \dots, g_d] , $$
con $c_s \neq 0$. Scegliamone una con $s$ più piccolo possibile. Allora $s \geq 1$. Inoltre $c_0 \neq 0$, altrimenti si potrebbe dividere per $h$ nel dominio $A$. Modulo $\mathfrak{p}$ la relazione dice che la classe di $c_0$ è $0$. Ma $c_0$ è un polinomio non nullo in $g_1, \dots, g_d$, e le loro classi sono algebricamente indipendenti: una contraddizione. Quindi $e < d$.
:::

::: lean lem:nlst-dimension-drop
:::

::: lemma lem:nlst-height-one (Primi di altezza uno)
Sia $A$ un dominio affine su $k$ il cui campo delle frazioni ha grado di trascendenza $d$ su $k$. Sia $\mathfrak{p}$ un ideale primo di altezza $1$. Allora il campo delle frazioni di $A/\mathfrak{p}$ ha grado di trascendenza $d - 1$ su $k$.
:::

::: proof
Per la @prop:nlst-finite-field-normalization, $A$ è finita su un anello di polinomi $P = k[y_1, \dots, y_r]$. Poiché $K$ è algebrico su $k(y_1, \dots, y_r)$, si ha $r = d$. Poniamo $\mathfrak{q} = \mathfrak{p} \cap P$.

Mostriamo prima che $\mathfrak{q}$ ha altezza $1$. Se $\mathfrak{q} = (0)$, allora $(0)$ e $\mathfrak{p}$ stanno entrambi sopra $(0)$, cosa che la @prop:intx-incomparability vieta. Supponiamo che esista un primo $\mathfrak{q}'$ di $P$ con $(0) \subsetneq \mathfrak{q}' \subsetneq \mathfrak{q}$. L'anello $P$ è un dominio a fattorizzazione unica (@cor:pring-z-ufd), quindi è integralmente chiuso, per la @prop:intx-ufd-normal. Per il @thm:intx-going-down esiste un primo $\mathfrak{p}' \subsetneq \mathfrak{p}$ di $A$ con $\mathfrak{p}' \cap P = \mathfrak{q}'$. Allora $\mathfrak{p}' \neq (0)$, e questo contraddice il fatto che $\mathfrak{p}$ ha altezza $1$.

Il primo $\mathfrak{q}$ contiene un polinomio non nullo, e quindi uno dei suoi fattori irriducibili $f$. L'ideale $(f)$ è un primo non nullo contenuto in $\mathfrak{q}$, quindi $\mathfrak{q} = (f)$. Il polinomio $f$ non è costante: supponiamo che vi compaia $y_d$. Un multiplo non nullo di $f$ ha grado positivo in $y_d$, quindi nessun polinomio non nullo in $y_1, \dots, y_{d-1}$ sta in $(f)$. Quindi le classi di $y_1, \dots, y_{d-1}$ in $P/\mathfrak{q}$ sono algebricamente indipendenti. Il grado di trascendenza di $P/\mathfrak{q}$ è almeno $d - 1$, e per il @lem:nlst-dimension-drop è minore di $d$. Infine, $A/\mathfrak{p}$ è intero su $P/\mathfrak{q}$, quindi il suo campo delle frazioni è algebrico su quello di $P/\mathfrak{q}$ e ha lo stesso grado di trascendenza.
:::

::: lean lem:nlst-height-one
:::

## Il teorema

Una catena di primi è massimale se non si può aggiungere nessun primo, né all'interno né agli estremi. In un dominio una catena massimale parte da $(0)$ e finisce con un ideale massimale.

::: theorem thm:nlst-dimension (Dimensione di un dominio affine)
Sia $A$ un dominio affine su un campo $k$ con campo delle frazioni $K$. Allora
$$ \dim A = \operatorname{trdeg}_k K , $$
e ogni catena massimale di primi di $A$ ha questa lunghezza.
:::

::: proof
Sia $d = \operatorname{trdeg}_k K$, e sia $\mathfrak{p}_0 \subsetneq \mathfrak{p}_1 \subsetneq \dots \subsetneq \mathfrak{p}_m$ una catena di primi di $A$. Per il @lem:nlst-dimension-drop, applicato ai domini affini $A/\mathfrak{p}_i$, i gradi di trascendenza di $A/\mathfrak{p}_0, \dots, A/\mathfrak{p}_m$ decrescono strettamente. Sono interi compresi tra $0$ e $d$. Quindi $m \leq d$. In particolare ogni catena si può estendere a una massimale.

Sia la catena massimale. Mostriamo $m = d$ per induzione su $d$. Se $d = 0$, allora $A$ è algebrica, quindi intera, sul campo $k$. Quindi $A$ è un campo per la @prop:intx-field, e $m = 0$. Sia $d \geq 1$. Si ha $\mathfrak{p}_0 = (0)$. Se $m = 0$, allora $(0)$ è un ideale massimale e $A$ è un campo. Per il @thm:nlst-zariski è un'estensione finita di $k$, quindi $d = 0$, una contraddizione. Quindi $m \geq 1$, e $\mathfrak{p}_1$ ha altezza $1$, poiché nessun primo sta strettamente tra $(0)$ e $\mathfrak{p}_1$. Per il @lem:nlst-height-one il dominio affine $A/\mathfrak{p}_1$ ha grado di trascendenza $d - 1$. I primi $\mathfrak{p}_1/\mathfrak{p}_1 \subsetneq \dots \subsetneq \mathfrak{p}_m/\mathfrak{p}_1$ ne formano una catena massimale. Per induzione $m - 1 = d - 1$.
:::

::: lean thm:nlst-dimension
:::

Per una varietà irriducibile $X$ su un campo algebricamente chiuso, $\dim k[X]$ è il massimo numero di funzioni polinomiali su $X$ algebricamente indipendenti.

::: corollary cor:nlst-polynomial-dimension (Dimensione di un anello di polinomi)
Sia $k$ un campo e $P = k[x_1, \dots, x_n]$.

1. $\dim P = n$, e ogni ideale massimale di $P$ ha altezza $n$.
2. I primi di altezza $1$ in $P$ sono gli ideali $(f)$ con $f$ irriducibile, e $\dim P/(f) = n - 1$ per ogni $f$ irriducibile.
3. Se un'algebra affine $A \neq 0$ su $k$ è finita su un anello di polinomi $k[y_1, \dots, y_d]$, allora $\dim A = d$. In particolare $d$ dipende solo da $A$, e $\dim A \leq n$ se $A$ è generata da $n$ elementi.
:::

::: proof
1. Il campo $k(x_1, \dots, x_n)$ ha base di trascendenza $x_1, \dots, x_n$. Una catena di primi da $(0)$ a un ideale massimale $\mathfrak{m}$, della massima lunghezza possibile, è una catena massimale di $P$, quindi la sua lunghezza è $n$.
2. Sia $\mathfrak{p}$ di altezza $1$. Contiene un polinomio irriducibile $f$, e $(0) \subsetneq (f) \subseteq \mathfrak{p}$ con $(f)$ primo. Quindi $\mathfrak{p} = (f)$. Viceversa, sia $f$ irriducibile e sia $\mathfrak{q}$ un primo con $(0) \neq \mathfrak{q} \subseteq (f)$. Allora $\mathfrak{q}$ contiene un irriducibile $g$, e $f$ divide $g$. Quindi $(g) = (f)$ e $\mathfrak{q} = (f)$. La dimensione di $P/(f)$ segue dal @lem:nlst-height-one e dal teorema.
3. Per il @cor:intx-dimension, $\dim A = \dim k[y_1, \dots, y_d]$, che è $d$ per il punto 1. Per la @prop:nlst-finite-field-normalization esiste una normalizzazione con $d$ al più $n$.
:::

::: lean cor:nlst-polynomial-dimension
:::

La @fig:nlst-chain disegna la catena dell'@eq:prsp-poly-chain per $n = 3$, con le variabili nell'ordine $z$, $y$, $x$.

::: figure fig:nlst-chain {fig=a7-nlst-chain width=0.8}
Una catena massimale di primi in $k[x, y, z]$ e le varietà corrispondenti. I primi $(0) \subsetneq (z) \subsetneq (y, z) \subsetneq (x, y, z)$ crescono, e le varietà si restringono dallo spazio a un piano, una retta e un punto. La catena ha lunghezza $3$.
:::

::: example ex:nlst-plane-primes (Tutti i primi di $k[x, y]$)
Per il corollario, un primo di $k[x, y]$ ha altezza $0$, $1$ o $2$. Quelli di altezza $0$ e $1$ sono $(0)$ e gli ideali $(f)$ con $f$ irriducibile. Un primo di altezza $2$ è massimale, poiché $\dim k[x, y] = 2$. Se $k$ è algebricamente chiuso, è $(x - a, y - b)$ per un punto $(a, b)$. Quindi la @fig:prsp-spec-plane mostra tutti i punti di $\operatorname{Spec} k[x, y]$, come avevamo detto nel Capitolo 1: il piano, le curve irriducibili e i punti chiusi.
:::

## Catene tra due primi

::: proposition prop:nlst-catenary (Catene in un dominio affine)
Sia $A$ un dominio affine su un campo.

1. Per ogni ideale primo $\mathfrak{p}$ di $A$,
$$ \operatorname{ht}\mathfrak{p} + \dim A/\mathfrak{p} = \dim A . $$ {#eq:nlst-height-dim}
2. Siano $\mathfrak{p} \subseteq \mathfrak{q}$ primi. Ogni catena di primi da $\mathfrak{p}$ a $\mathfrak{q}$ alla quale non si può aggiungere nessun primo ha lunghezza $\dim A/\mathfrak{p} - \dim A/\mathfrak{q}$.
:::

::: proof
Dimostriamo prima il punto 2. Sia $s$ la lunghezza di una catena di questo tipo da $\mathfrak{p}$ a $\mathfrak{q}$. Prolunghiamola con una catena da $\mathfrak{q}$ a un ideale massimale, alla quale di nuovo non si può aggiungere nessun primo. Modulo $\mathfrak{q}$ la parte aggiunta è una catena massimale di $A/\mathfrak{q}$, quindi per il @thm:nlst-dimension la sua lunghezza è $\dim A/\mathfrak{q}$. Modulo $\mathfrak{p}$ l'intera catena è una catena massimale di $A/\mathfrak{p}$, di lunghezza $\dim A/\mathfrak{p}$. Quindi $s = \dim A/\mathfrak{p} - \dim A/\mathfrak{q}$.

Per il punto 1, prendiamo una catena da $(0)$ a $\mathfrak{p}$ di lunghezza $\operatorname{ht}\mathfrak{p}$. Non le si può aggiungere nessun primo, quindi il punto 2 dà $\operatorname{ht}\mathfrak{p} = \dim A - \dim A/\mathfrak{p}$.
:::

::: lean prop:nlst-catenary
:::

Un anello in cui tutte queste catene tra due primi dati hanno la stessa lunghezza finita si dice *catenario*. La proposizione trasforma la disuguaglianza dell'@eq:prsp-height-dim in un'uguaglianza per i domini affini.

L'ipotesi che l'anello sia un dominio è essenziale. L'anello $k[x, y, z]/(xy, xz)$ di un piano e una retta ha catene massimali di lunghezza $2$ e di lunghezza $1$, e l'@eq:nlst-height-dim non vale nei punti della retta fuori dal piano (@exr:nlst-plane-line).

Per un ideale $I$ di un'algebra affine $A$ si ha $\dim A/I \leq \dim A$, poiché i primi di $A/I$ sono primi di $A$. Per il punto 3 del corollario, un'algebra affine $A \neq 0$ ha dimensione $0$ esattamente quando è un'algebra finita su $k$.

::: check chk:nlst-dimension
1. Qual è la dimensione di $k[x, y, z]/(xz - y^2)$? Indica una catena massimale di primi di questo anello che parte da $(0)$ e contiene la classe di $(x, y)$.
2. Sia $X \subseteq \mathbb{C}^3$ una varietà irriducibile con $\dim \mathbb{C}[X] = 0$. Che cos'è $X$?
3. Sia $A$ un dominio affine di dimensione $5$ e $\mathfrak{p}$ un primo di altezza $2$. Quanto è lunga una catena massimale di primi di $A/\mathfrak{p}$?
:::
