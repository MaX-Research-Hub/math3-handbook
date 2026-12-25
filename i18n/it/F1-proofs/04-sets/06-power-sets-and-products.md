---
title: Insiemi delle parti e prodotti
source: content/F1-proofs/04-sets/06-power-sets-and-products.md
source_hash: "85fb5593"
translator: agent
reviewed_by: ""
---

Questa sezione costruisce due nuovi insiemi a partire da insiemi dati. Il primo raccoglie tutti i sottoinsiemi di un insieme. Il secondo raccoglie tutte le coppie con un elemento preso da ciascuno di due insiemi. Entrambi sono molto più grandi degli insiemi di partenza, e contiamo i loro elementi.

## L'insieme delle parti

::: definition def:power-set (Insieme delle parti)
L'**insieme delle parti** di un insieme $A$ è l'insieme di tutti i sottoinsiemi di $A$:
$$ \mathcal{P}(A) = \{S \mid S \subseteq A\} . $$
:::

Quindi $S \in \mathcal{P}(A)$ significa lo stesso di $S \subseteq A$. Gli elementi di $\mathcal{P}(A)$ sono insiemi. L'insieme vuoto e $A$ sono sempre due di essi, per la @prop:sets-subset-basics.

::: example ex:sets-small-power-sets (Insiemi delle parti piccoli)
$\mathcal{P}(\{1, 2\}) = \{\varnothing, \{1\}, \{2\}, \{1, 2\}\}$, con 4 elementi. $\mathcal{P}(\{1\}) = \{\varnothing, \{1\}\}$, con 2 elementi. $\mathcal{P}(\varnothing) = \{\varnothing\}$, con 1 elemento: l'insieme vuoto ha un solo sottoinsieme, sé stesso. E $\mathcal{P}(\{1, 2, 3\})$ ha gli 8 elementi
$$ \varnothing, \ \{1\}, \ \{2\}, \ \{3\}, \ \{1, 2\}, \ \{1, 3\}, \ \{2, 3\}, \ \{1, 2, 3\} . $$
:::

I numeri 1, 2, 4, 8 suggeriscono una regola, e la regola è vera.

::: proposition prop:sets-power-set-size (Il numero dei sottoinsiemi)
Se un insieme finito $A$ ha $n$ elementi, allora $\mathcal{P}(A)$ ha $2^n$ elementi.
:::

::: proof
Scriviamo $A = \{a_1, a_2, \dots, a_n\}$ con gli $a_i$ tutti distinti. Per scegliere un sottoinsieme $S$ di $A$, rispondiamo a $n$ domande: $a_1$ sta in $S$? $a_2$ sta in $S$? E così via fino a $a_n$. Ogni domanda ha due risposte, sì o no. Quindi ci sono $2 \cdot 2 \cdots 2 = 2^n$ liste di risposte. Ogni lista di risposte determina un sottoinsieme, l'insieme degli $a_i$ con risposta sì. Due liste diverse danno sottoinsiemi diversi, poiché differiscono nella risposta per un certo $a_i$, e allora $a_i$ sta in un sottoinsieme ma non nell'altro. Ogni sottoinsieme proviene da una lista: dalla lista delle proprie risposte. Quindi i sottoinsiemi corrispondono alle liste in modo biunivoco, e ce ne sono $2^n$.
:::

::: lean prop:sets-power-set-size
:::

Il Capitolo 7 dà una dimostrazione per induzione che non si appoggia alla regola di conteggio della scuola, e l'@exr:sets-power-set-induction la prepara. La @fig:power-set-cube mostra le liste di risposte per $n = 3$ come vertici di un cubo. Un vertice $(x_1, x_2, x_3)$ con $x_i = 1$ per sì e $x_i = 0$ per no rappresenta un sottoinsieme.

::: figure fig:power-set-cube {fig=f1-power-set-cube width=0.55}
Gli otto sottoinsiemi di $\{1, 2, 3\}$ come vertici di un cubo. Ogni coordinata indica se un elemento appartiene al sottoinsieme (1) oppure no (0). Uno spigolo unisce due sottoinsiemi che differiscono per un elemento, e il percorso segnato aggiunge 1, poi 2, poi 3.
:::

## Coppie ordinate

Un insieme non ha ordine: $\{1, 2\} = \{2, 1\}$. Spesso l'ordine conta. Il punto $(1, 2)$ del piano non è il punto $(2, 1)$.

::: definition def:sets-ordered-pair (Coppia ordinata)
Una **coppia ordinata** $(a, b)$ è formata da un primo elemento $a$ e da un secondo elemento $b$. Due coppie ordinate sono uguali quando i loro primi elementi sono uguali e i loro secondi elementi sono uguali:
$$ (a, b) = (c, d) \quad\text{se e solo se}\quad a = c \text{ e } b = d . $$
:::

Quindi $(1, 2) \neq (2, 1)$, mentre $\{1, 2\} = \{2, 1\}$. Inoltre $(1, 1)$ è una coppia con due elementi uguali, mentre $\{1, 1\} = \{1\}$ ha un solo elemento. Allo stesso modo una terna ordinata $(a, b, c)$ ha tre elementi, e una lista $(a_1, \dots, a_n)$ di lunghezza $n$ ha $n$ elementi in ordine.

::: remark rem:sets-kuratowski
Una coppia si può costruire con gli insiemi. Nel 1921 Kazimierz Kuratowski propose $(a, b) = \{\{a\}, \{a, b\}\}$. Questo insieme ricorda quale elemento viene per primo: $a$ appartiene a entrambi i suoi elementi, $b$ solo a uno, a meno che $a = b$. Con questa definizione la regola della @def:sets-ordered-pair diventa un teorema, e l'@exr:sets-kuratowski ti chiede di dimostrarlo. Questo libro usa solo la regola.
:::

## Il prodotto cartesiano

::: definition def:cartesian-product (Prodotto cartesiano)
Il **prodotto cartesiano** di due insiemi $A$ e $B$ è l'insieme di tutte le coppie ordinate con primo elemento in $A$ e secondo elemento in $B$:
$$ A \times B = \{(a, b) \mid a \in A \text{ e } b \in B\} . $$
:::

Il nome onora René Descartes, in italiano Cartesio, che descrisse ogni punto del piano mediante una coppia di numeri. Il piano della geometria scolastica è $\mathbb{R} \times \mathbb{R}$, che scriviamo $\mathbb{R}^2$. Allo stesso modo $A \times A$ è $A^2$, e $A_1 \times \dots \times A_n$ è l'insieme delle liste $(a_1, \dots, a_n)$ con $a_i \in A_i$ per ogni $i$.

::: example ex:sets-small-product (Un prodotto di due insiemi piccoli)
Sia $A = \{1, 2, 3\}$ e $B = \{p, q\}$. Allora
$$ A \times B = \{(1, p), (2, p), (3, p), (1, q), (2, q), (3, q)\}, $$
con $3 \cdot 2 = 6$ elementi. La @fig:product-grid li disegna come una griglia di punti. Il prodotto $B \times A$ contiene le coppie $(p, 1)$, $(p, 2)$ e così via. Sono coppie diverse, quindi $A \times B \neq B \times A$.
:::

::: figure fig:product-grid {fig=f1-product-grid width=0.55}
Il prodotto $\{1, 2, 3\} \times \{p, q\}$ come griglia: gli elementi di $A$ sull'asse orizzontale, quelli di $B$ sull'asse verticale, e un punto per ogni coppia. La riga colorata contiene le coppie con secondo elemento $q$, l'insieme $A \times \{q\}$.
:::

::: proposition prop:sets-product-size (Il numero delle coppie)
Se $A$ ha $m$ elementi e $B$ ha $n$ elementi, allora $A \times B$ ha $mn$ elementi: $\lvert A \times B \rvert = \lvert A \rvert \cdot \lvert B \rvert$.
:::

::: proof
Per ogni $b \in B$, le coppie con secondo elemento $b$ sono $(a, b)$ con $a \in A$. Ce ne sono $m$, una per ogni $a$, e sono tutte diverse, poiché i loro primi elementi differiscono. Per due elementi distinti $b$ e $b'$ di $B$, le righe di $b$ e di $b'$ non condividono alcuna coppia, poiché i loro secondi elementi differiscono. Ogni coppia di $A \times B$ si trova nella riga del proprio secondo elemento. Quindi $A \times B$ è l'unione di $n$ righe disgiunte di $m$ coppie, e ha $mn$ elementi.
:::

Se $A$ o $B$ è vuoto, non c'è nessuna coppia: $A \times \varnothing = \varnothing \times B = \varnothing$. Questo è coerente con il conteggio $m \cdot 0 = 0$.

::: check chk:sets-power-products
1. Elenca gli elementi di $\mathcal{P}(\{a, b, c\})$ che hanno esattamente due elementi. Quanti elementi ha $\mathcal{P}(\mathcal{P}(\{1\}))$?
2. Elenca $\{0, 1\} \times \{0, 1\}$. Quanti elementi ha $\{0, 1\}^3$?
3. $(1, \{2\})$ è un elemento di $\{1, 2\} \times \mathcal{P}(\{2\})$?
:::
