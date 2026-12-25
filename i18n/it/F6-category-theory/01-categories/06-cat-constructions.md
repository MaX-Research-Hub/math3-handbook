---
title: Nuove categorie da categorie vecchie
source: content/F6-category-theory/01-categories/06-cat-constructions.md
source_hash: "57e9064f"
translator: agent
reviewed_by: ""
---

I gruppi hanno sottogruppi, prodotti e quozienti, e ciascuna costruzione genera nuovi gruppi da quelli esistenti. Anche le categorie hanno costruzioni. Questa sezione ne presenta quattro: la categoria opposta, il prodotto di due categorie, la categoria slice su un oggetto e le sottocategorie. La prima fornisce anche una regola che dimezza il lavoro nel resto del libro.

## La categoria opposta

::: definition def:cat-opposite (Categoria opposta)
Sia $\mathcal{C}$ una categoria. La **categoria opposta** $\mathcal{C}^{\mathrm{op}}$ ha gli stessi oggetti di $\mathcal{C}$ e gli insiemi Hom $\mathcal{C}^{\mathrm{op}}(X, Y) = \mathcal{C}(Y, X)$. Si scrive $f^{\mathrm{op}} \colon Y \to X$ per il morfismo di $\mathcal{C}^{\mathrm{op}}$ dato da $f \colon X \to Y$. La composizione è $f^{\mathrm{op}} \circ g^{\mathrm{op}} = (g \circ f)^{\mathrm{op}}$, e l'identità di $X$ è $1_X^{\mathrm{op}}$.
:::

::: lean def:cat-opposite
:::

Gli assiomi di $\mathcal{C}^{\mathrm{op}}$ sono gli assiomi di $\mathcal{C}$ letti al contrario. Per esempio, l'associatività in $\mathcal{C}^{\mathrm{op}}$ è
$$ f^{\mathrm{op}} \circ (g^{\mathrm{op}} \circ h^{\mathrm{op}}) = (h \circ g \circ f)^{\mathrm{op}} = (f^{\mathrm{op}} \circ g^{\mathrm{op}}) \circ h^{\mathrm{op}} . $$
Prendere l'opposta due volte restituisce $\mathcal{C}$: $(\mathcal{C}^{\mathrm{op}})^{\mathrm{op}} = \mathcal{C}$.

::: example ex:cat-opposite (Categorie opposte)
1. L'opposta della categoria di un preordine $\le$ è la categoria dell'ordine inverso $\ge$. La @fig:cat-opposite disegna $\mathsf{3}$ e $\mathsf{3}^{\mathrm{op}}$.
2. L'opposta di $\mathsf{B}M$ è $\mathsf{B}$ del monoide opposto $M^{\mathrm{op}}$, che ha prodotto $a * b = ba$. Per un gruppo $G$, l'applicazione $g \mapsto g^{-1}$ identifica $G^{\mathrm{op}}$ con $G$, poiché $(gh)^{-1} = h^{-1} g^{-1}$.
3. L'opposta di $\mathrm{Mat}_K$ manda una matrice $A \colon m \to n$ in $A^{\mathrm{op}} \colon n \to m$. La trasposta $A \mapsto A^{T}$ va anch'essa da $n$ a $m$, e $(BA)^T = A^T B^T$. Quindi $\mathrm{Mat}_K^{\mathrm{op}}$ ha la stessa forma di $\mathrm{Mat}_K$.
4. Un morfismo $X \to Y$ di $\mathsf{Set}^{\mathrm{op}}$ è una funzione $Y \to X$. Questa categoria non ha la stessa forma di $\mathsf{Set}$. Il Capitolo 3 mostra che $\mathsf{FinSet}^{\mathrm{op}}$ ha la forma della categoria delle algebre di Boole finite, mandando $X$ nel suo insieme delle parti.
:::

::: figure fig:cat-opposite {fig=f6-cat-opposite width=0.85}
La categoria $\mathsf{3}$ e la sua opposta. A sinistra: $a \colon 0 \to 1$, $b \colon 1 \to 2$ e $b \circ a$. A destra: gli stessi oggetti con ogni freccia invertita; la composizione di $b^{\mathrm{op}}$ e poi $a^{\mathrm{op}}$ è $a^{\mathrm{op}} \circ b^{\mathrm{op}} = (b \circ a)^{\mathrm{op}}$. Il programma verifica che invertendo ogni freccia di $\mathsf{3}$ si ottiene la categoria dell'ordine $2 < 1 < 0$.
:::

## Dualità

Un enunciato sulle categorie è un enunciato costruito con oggetti, morfismi, sorgenti, destinazioni, composizioni e identità. Il suo *enunciato duale* è l'enunciato che si ottiene invertendo ogni freccia: si scambiano sorgenti e destinazioni e si sostituisce ogni composizione $g \circ f$ con $f \circ g$. Per esempio:

| Enunciato | Enunciato duale |
| --- | --- |
| $f$ è un monomorfismo | $f$ è un epimorfismo |
| $f$ è un monomorfismo scisso | $f$ è un epimorfismo scisso |
| $f$ è un isomorfismo | $f$ è un isomorfismo |
| $r$ è una retrazione di $m$ | $s$ è una sezione di $e$ |
| il triangolo $h = g \circ f$ commuta | il triangolo $h = f \circ g$ commuta |

Un enunciato $S$ è vero per un morfismo $f^{\mathrm{op}}$ in $\mathcal{C}^{\mathrm{op}}$ esattamente quando il suo duale è vero per $f$ in $\mathcal{C}$. Per esempio, $f^{\mathrm{op}}$ è un monomorfismo di $\mathcal{C}^{\mathrm{op}}$ esattamente quando $f$ è un epimorfismo di $\mathcal{C}$, poiché $f^{\mathrm{op}} \circ g^{\mathrm{op}} = f^{\mathrm{op}} \circ h^{\mathrm{op}}$ equivale a dire $g \circ f = h \circ f$.

::: theorem thm:cat-duality (Principio di dualità) {lean="none: the principle speaks about all statements in the language of categories, and Lean has no object for such statements, only the opposite category itself"}
Se un enunciato sulle categorie vale in ogni categoria, allora il suo enunciato duale vale in ogni categoria.
:::

::: proof
Supponiamo che $S$ valga in ogni categoria e sia $\mathcal{C}$ una categoria. Allora $S$ vale in $\mathcal{C}^{\mathrm{op}}$. Un enunciato in $\mathcal{C}^{\mathrm{op}}$ è l'enunciato duale in $\mathcal{C}$. Quindi il duale di $S$ vale in $\mathcal{C}$.
:::

Questa regola è il **principio di dualità**. Ogni dimostrazione che usa solo gli assiomi di una categoria dimostra quindi due teoremi. Il @thm:cat-split-iso lo usa nell'ultima riga. I fatti della @sec:cat-mono-epi secondo cui un monomorfismo scisso è un monomorfismo, e che $m$ è un monomorfismo quando $m' \circ m$ lo è, hanno duali sugli epimorfismi senza bisogno di una nuova dimostrazione. Nel Capitolo 5 il duale di un limite è un colimite, e nel Capitolo 6 il duale di un aggiunto sinistro è un aggiunto destro.

Il principio si applica solo agli enunciati veri in tutte le categorie. L'enunciato «ogni epimorfismo di $\mathsf{Set}$ si scinde» riguarda una sola categoria, e il suo duale «ogni monomorfismo di $\mathsf{Set}$ si scinde» è falso, per l'applicazione $\varnothing \to \{0\}$.

## Il prodotto di due categorie

::: definition def:cat-product-category (Categoria prodotto)
Siano $\mathcal{C}$ e $\mathcal{D}$ categorie. La **categoria prodotto** $\mathcal{C} \times \mathcal{D}$ ha come oggetti le coppie $(X, Y)$ con $X$ in $\mathcal{C}$ e $Y$ in $\mathcal{D}$, e come morfismi $(X, Y) \to (X', Y')$ le coppie $(f, g)$ con $f \colon X \to X'$ in $\mathcal{C}$ e $g \colon Y \to Y'$ in $\mathcal{D}$. La composizione e le identità si prendono in ciascuna coordinata: $(f', g') \circ (f, g) = (f' \circ f, g' \circ g)$ e $1_{(X, Y)} = (1_X, 1_Y)$.
:::

::: lean def:cat-product-category
:::

::: example ex:cat-product-category (Categorie prodotto)
1. Per preordini $P$ e $Q$, il prodotto $P \times Q$ è la categoria del preordine con $(p, q) \le (p', q')$ quando $p \le p'$ e $q \le q'$.
2. $\mathsf{2} \times \mathsf{2}$ ha quattro oggetti, $(0, 0)$, $(0, 1)$, $(1, 0)$ e $(1, 1)$, e $9$ morfismi. È un quadrato commutativo: i due cammini da $(0, 0)$ a $(1, 1)$ danno un morfismo. Quindi un quadrato commutativo in una categoria $\mathcal{C}$ è un'immagine di $\mathsf{2} \times \mathsf{2}$ in $\mathcal{C}$.
3. Per gruppi $G$ e $H$, $\mathsf{B}G \times \mathsf{B}H$ è $\mathsf{B}(G \times H)$.
4. Un morfismo di $\mathsf{Grp} \times \mathsf{Set}$ è una coppia di un omomorfismo e una funzione. Il Capitolo 2 usa prodotti di questo tipo per applicazioni di due variabili, come $(G, S) \mapsto$ l'insieme Hom $S \to G$.
:::

## Categorie slice

Una famiglia di insiemi indicizzata da $X$ è un insieme $A$ con un'applicazione $p \colon A \to X$: l'elemento di indice $x$ è la fibra $p^{-1}(x)$. Un'applicazione tra famiglie deve rispettare gli indici. La categoria slice traduce questo in morfismi.

::: definition def:cat-slice (Categoria slice)
Sia $X$ un oggetto di una categoria $\mathcal{C}$. La **categoria slice** $\mathcal{C}/X$ ha come oggetti i morfismi $p \colon A \to X$ di $\mathcal{C}$. Un morfismo da $p \colon A \to X$ a $q \colon B \to X$ è un morfismo $f \colon A \to B$ di $\mathcal{C}$ tale che $q \circ f = p$. La composizione e le identità sono quelle di $\mathcal{C}$.
:::

::: lean def:cat-slice
:::

La condizione $q \circ f = p$ afferma che un triangolo commuta (@fig:cat-slice, pannello (a)). Se $f$ e $f'$ sono morfismi di $\mathcal{C}/X$ da $p$ a $q$ e da $q$ a $r$, allora $r \circ (f' \circ f) = (r \circ f') \circ f = q \circ f = p$, quindi la composizione è di nuovo un morfismo di $\mathcal{C}/X$.

::: example ex:cat-slice (Categorie slice)
1. $\mathsf{Set}/X$ è la categoria delle famiglie di insiemi indicizzate da $X$. Un morfismo $f$ da $p$ a $q$ manda la fibra $p^{-1}(x)$ nella fibra $q^{-1}(x)$, per ogni $x$.
2. $\mathsf{Top}/X$ è la categoria degli spazi su $X$. La @fig:cat-slice mostra $\mathbb{R}$ sulla circonferenza $S^1$ tramite $t \mapsto e^{2\pi i t}$, e $S^1$ su sé stessa tramite $z \mapsto z^2$. L'applicazione $t \mapsto e^{\pi i t}$ è un morfismo tra loro, poiché $(e^{\pi i t})^2 = e^{2 \pi i t}$. I rivestimenti vivono in questa categoria.
3. Per un insieme parzialmente ordinato $P$ e un elemento $x$, la slice $P/x$ è la categoria degli elementi $y \le x$, con l'ordine di $P$. C'è al massimo una freccia $y \to x$, quindi un oggetto di $P/x$ è un elemento sotto $x$.
4. Per un campo $K$, la slice $\mathsf{CRing}/K$ ha come oggetti gli anelli con un omomorfismo in $K$. Un omomorfismo $\mathbb{Z}[t] \to K$ è una scelta di un elemento di $K$ (@prop:pring-universal).
:::

::: figure fig:cat-slice {fig=f6-cat-slice width=1}
La categoria slice. (a) Un morfismo $f$ da $p \colon A \to X$ a $q \colon B \to X$ è una freccia con $q \circ f = p$. (b) La retta come spazio sulla circonferenza, tramite $t \mapsto e^{2 \pi i t}$, disegnata come elica sulla circonferenza. (c) La circonferenza su sé stessa tramite $z \mapsto z^2$. L'applicazione $f(t) = e^{\pi i t}$ è un morfismo da (b) a (c). Il programma verifica $(e^{\pi i t})^2 = e^{2 \pi i t}$ in molti punti.
:::

La categoria slice ha l'oggetto $1_X \colon X \to X$, e ogni oggetto $p \colon A \to X$ ha esattamente un morfismo verso di esso, cioè $p$ stesso. Il Capitolo 5 chiama un tale oggetto terminale.

## Sottocategorie

::: definition def:cat-subcategory (Sottocategoria e sottocategoria piena)
Una **sottocategoria** $\mathcal{D}$ di una categoria $\mathcal{C}$ è una classe di oggetti di $\mathcal{C}$ e, per ciascuna coppia di essi, un sottoinsieme $\mathcal{D}(X, Y) \subseteq \mathcal{C}(X, Y)$. Queste devono soddisfare una condizione: $\mathcal{D}$ contiene le identità dei suoi oggetti e le composizioni dei suoi morfismi componibili. È una **sottocategoria piena** quando $\mathcal{D}(X, Y) = \mathcal{C}(X, Y)$ per tutti gli oggetti $X$ e $Y$ di $\mathcal{D}$.
:::

::: lean def:cat-subcategory
:::

Una sottocategoria è una categoria con la composizione di $\mathcal{C}$. Una sottocategoria piena è determinata dai suoi oggetti.

::: example ex:cat-subcategories (Sottocategorie)
1. $\mathsf{Ab}$ è una sottocategoria piena di $\mathsf{Grp}$, poiché un omomorfismo di gruppi abeliani è un omomorfismo di gruppi. $\mathsf{CRing}$ è una sottocategoria piena di $\mathsf{Ring}$, e $\mathsf{Grp}$ è una sottocategoria piena di $\mathsf{Mon}$.
2. $\mathsf{Haus}$ è una sottocategoria piena di $\mathsf{Top}$, e $\mathsf{FinSet}$, gli insiemi finiti e tutte le funzioni tra loro, è una sottocategoria piena di $\mathsf{Set}$.
3. Gli insiemi e le funzioni iniettive formano una sottocategoria di $\mathsf{Set}$ che non è piena.
4. Il nucleo di una categoria, i suoi oggetti e i suoi isomorfismi, è una sottocategoria che non è piena, a meno che la categoria non sia un gruppoide.
5. $\mathsf{Grp}$ non è una sottocategoria di $\mathsf{Set}$. Un gruppo è un insieme con un prodotto, non un insieme. Il Capitolo 2 le mette in relazione tramite un funtore che dimentica il prodotto.
:::

::: pitfall pit:cat-mono-in-subcategory (La risposta dipende dalla categoria)
Un morfismo di una sottocategoria $\mathcal{D}$ può essere un epimorfismo di $\mathcal{D}$ e non di $\mathcal{C}$, poiché $\mathcal{D}$ ha meno coppie $g$, $h$ da verificare. L'inclusione $\mathbb{Q} \to \mathbb{R}$ è un epimorfismo di $\mathsf{Haus}$ e non di $\mathsf{Top}$. Allo stesso modo, un isomorfismo di $\mathcal{C}$ tra oggetti di $\mathcal{D}$ non appartiene necessariamente a $\mathcal{D}$, a meno che $\mathcal{D}$ non sia piena. Indica sempre la categoria quando chiami un morfismo mono, epi o iso.
:::

::: check chk:cat-constructions
1. Qual è il duale dell'enunciato «$g \circ f$ è un monomorfismo, quindi $f$ è un monomorfismo»?
2. Quanti morfismi ha $\mathsf{2} \times \mathsf{3}$?
3. Nella categoria dei divisori di $12$, elenca gli oggetti della slice su $6$.
:::
