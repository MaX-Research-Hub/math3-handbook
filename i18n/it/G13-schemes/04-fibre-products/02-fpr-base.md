---
title: Schemi su una base
source: content/G13-schemes/04-fibre-products/02-fpr-base.md
source_hash: "92fd1c03"
translator: agent
reviewed_by: ""
---

## Schemi con un morfismo strutturale

Un'algebra su $\mathbb{R}$ è un anello con un omomorfismo da $\mathbb{R}$. Per gli schemi la freccia va nella direzione opposta, e la base può essere qualunque schema.

::: definition def:fpr-over (Schema su una base)
Sia $S$ uno schema. Un **S-schema** è uno schema $X$ insieme a un morfismo $X \to S$, il *morfismo strutturale*. Un *$S$-morfismo* da $X$ a $Y$ è un morfismo $h : X \to Y$ tale che la composizione di $h$ con $Y \to S$ sia il morfismo strutturale di $X$. Scrivi $\operatorname{Hom}_S(X, Y)$ per l'insieme degli $S$-morfismi. Se $S = \operatorname{Spec} A$, diciamo anche *$A$-schema* e *$A$-morfismo*.
:::

::: lean def:fpr-over
:::

Per il @thm:aff-adjunction un $A$-schema è uno schema $X$ con un omomorfismo $A \to \Gamma(X, \mathcal{O}_X)$. Quindi tutti gli anelli $\mathcal{O}_X(U)$ sono $A$-algebre, e le restrizioni sono $A$-lineari. Un morfismo è un $A$-morfismo esattamente quando il suo pullback di funzioni è $A$-lineare. Per un campo questa è la condizione dell'@rem:lrs-linear. Per $S = \operatorname{Spec} k$ ottieni i $k$-schemi e i $k$-morfismi della @sec:schm-points. Ogni schema è uno $\mathbb{Z}$-schema in un modo solo (@cor:aff-canonical-map), e tutti i morfismi sono $\mathbb{Z}$-morfismi.

::: example ex:fpr-over (Lo stesso schema su tre basi)
Sia $X = \operatorname{Spec}\mathbb{C}$. Quanti morfismi $X \to X$ esistono?

1. Su $\mathbb{C}$ ce n'è uno, l'identità.
2. Su $\mathbb{R}$ ce ne sono due, l'identità e la coniugazione complessa.
3. Su $\mathbb{Z}$ ce n'è uno per ogni omomorfismo di campi $\mathbb{C} \to \mathbb{C}$. Ce ne sono infiniti.

Ora sia $X = \mathbb{A}^1_{\mathbb{C}} = \operatorname{Spec}\mathbb{C}[t]$. Un $\mathbb{C}$-morfismo $\operatorname{Spec}\mathbb{C} \to X$ è un numero $c$, l'immagine di $t$. Un morfismo su $\mathbb{Z}$ è un numero insieme a un omomorfismo $\mathbb{C} \to \mathbb{C}$.
:::

Un $S$-morfismo $S \to X$ si dice *sezione* di $X \to S$. Le soluzioni intere della circonferenza sono le sezioni di $C \to \operatorname{Spec}\mathbb{Z}$. Per un campo $k$, le sezioni di $X \to \operatorname{Spec} k$ sono i punti $x$ per cui $k \to \kappa(x)$ è un isomorfismo (@prop:schm-points). Si dicono *punti $k$-razionali* e formano l'insieme $X(k)$.

## Il prodotto fibrato

Siano $X$ e $Y$ $S$-schemi. Cerchiamo l'$S$-schema i cui punti sono coppie formate da un punto di $X$ e un punto di $Y$. Qui «punto» significa un punto con valori in uno schema $T$. F6 ha la nozione generale (@def:lim-pullback).

::: definition def:fpr-fibre-product (Prodotto fibrato di schemi)
Siano $f : X \to S$ e $g : Y \to S$ morfismi di schemi. Un **prodotto fibrato di schemi** $X$ e $Y$ su $S$ è uno schema $X \times_S Y$ con morfismi $p : X \times_S Y \to X$ e $q : X \times_S Y \to Y$ tali che $f \circ p = g \circ q$, con questa proprietà universale. Per ogni schema $T$ e per tutti i morfismi $a : T \to X$ e $b : T \to Y$ con $f \circ a = g \circ b$ esiste esattamente un morfismo $h : T \to X \times_S Y$ tale che $p \circ h = a$ e $q \circ h = b$. Scrivi $h = (a, b)$.
:::

::: lean def:fpr-fibre-product
:::

La definizione dice che il quadrato nella @fig:fpr-square è un pullback nella categoria degli schemi. In termini di punti a valori in $T$ si ha una biiezione
$$ (X \times_S Y)(T) \to X(T) \times_{S(T)} Y(T) , \qquad h \mapsto (p \circ h, q \circ h) , $$ {#eq:fpr-functor}
per ogni schema $T$, e questo è naturale in $T$. Qui $X(T)$ è l'insieme di tutti i morfismi $T \to X$. Solo per un $k$-schema $X$ e per il campo $k$ stesso, $X(k)$ significa i $k$-morfismi, come nella @sec:schm-points. A destra si ha un prodotto fibrato di insiemi: le coppie $(a, b)$ con la stessa immagine in $S(T)$. Se $T$ è un $S$-schema, puoi restringerti agli $S$-morfismi e ottieni
$$ \operatorname{Hom}_S(T, X \times_S Y) = \operatorname{Hom}_S(T, X) \times \operatorname{Hom}_S(T, Y) . $$ {#eq:fpr-functor-base}
Quindi $X \times_S Y$ è il prodotto di $X$ e $Y$ nella categoria degli $S$-schemi.

::: figure fig:fpr-square {fig=g13-fpr-square width=0.66}
La proprietà universale del prodotto fibrato. Ogni coppia $(a, b)$ che coincide su $S$ proviene da esattamente un morfismo $h$, la freccia tratteggiata.
:::

Un prodotto fibrato è unico a meno di un unico isomorfismo che rispetta $p$ e $q$. Questo vale per ogni pullback, per l'unicità di $h$. La sezione seguente dimostra che esiste sempre. Spesso scriviamo un segno di uguaglianza per un isomorfismo di questo tipo.

Molti fatti seguono solo dalla proprietà universale. Si ha $X \times_S S = X$ e $X \times_S Y = Y \times_S X$. Per $S$-morfismi $u : X \to X'$ e $v : Y \to Y'$ esiste un morfismo $u \times v : X \times_S Y \to X' \times_S Y'$, dato dalla coppia $(u \circ p, v \circ q)$. La coppia di due identità dà la *diagonale*
$$ \Delta_X = (\mathrm{id}_X, \mathrm{id}_X) : X \to X \times_S X . $$ {#eq:fpr-diagonal}
Sui punti con valori in $T$ è $a \mapsto (a, a)$. Il Capitolo 6 usa la diagonale per escludere la retta con due origini. Un $S$-morfismo $u : X \to Y$ ha un *grafico* $(\mathrm{id}_X, u) : X \to X \times_S Y$, e l'@exr:fpr-graph lo mette in relazione con la diagonale di $Y$.

::: example ex:fpr-equal-functions (Prodotti fibrati che conosci)
1. Siano $f_1, f_2 : X \to \mathbb{A}^1_{\mathbb{Z}}$ due funzioni su $X$. Il prodotto fibrato di $f_1$ e $f_2$ su $\mathbb{A}^1_{\mathbb{Z}}$ ha come punti con valori in $T$ le coppie $(a, b)$ con $a^\flat(f_1) = b^\flat(f_2)$. Risolve l'equazione $f_1(x) = f_2(x')$ in due punti di $X$.
2. Sia $S$ un sottoschema aperto di uno schema $S'$, e siano $X$ e $Y$ $S$-schemi. Due morfismi $T \to S$ sono uguali esattamente quando lo sono come morfismi verso $S'$. Quindi $X \times_S Y = X \times_{S'} Y$.
:::

La base conta. Quando l'anello della base cresce, due punti devono coincidere in più modi, quindi il prodotto diventa più piccolo. Vedremo che $\operatorname{Spec}\mathbb{C} \times_{\mathbb{C}} \operatorname{Spec}\mathbb{C}$ è un punto, che il prodotto su $\mathbb{R}$ ha due punti e che il prodotto su $\mathbb{Q}$ ne ha infiniti. Qui $\times_{\mathbb{C}}$ sta per $\times_{\operatorname{Spec}\mathbb{C}}$.

::: check chk:fpr-base
1. Sia $A$ un anello. Quali $A$-morfismi $\mathbb{A}^1_A \to \mathbb{A}^1_A$ esistono?
2. Trova tutti gli $\mathbb{R}$-morfismi $\operatorname{Spec}\mathbb{C} \to \operatorname{Spec}\mathbb{R}[t]$. Quali sono le loro immagini?
3. Dimostra con l'@eq:fpr-functor che $X \times_X Y = Y$ per ogni morfismo $Y \to X$.
4. Sia $u : X \to Y$ un $S$-morfismo. $u$ è determinato dal suo grafico? Quale composizione ridà $u$?
:::
