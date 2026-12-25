---
title: Prodotti e relazioni come insiemi
source: content/F3-set-theory/02-relations-naturals/02-zrel-relations.md
source_hash: "9320dae4"
translator: agent
reviewed_by: ""
---

In F1 il prodotto cartesiano $A \times B$ era l'insieme di tutte le coppie $(a, b)$ con $a \in A$ e $b \in B$ (@def:cartesian-product). Ora le coppie sono insiemi, quindi dobbiamo chiederci se la raccolta di queste coppie sia un insieme. Nessun assioma del Capitolo 1 lo forma direttamente. La separazione può ricavarlo da un insieme più grande, se troviamo un insieme che contiene tutte le coppie. L'assioma dell'insieme delle parti ce ne dà uno.

## Il prodotto

::: proposition prop:zrel-product-set (Il prodotto è un insieme)
Per tutti gli insiemi $A$ e $B$ esiste esattamente un insieme i cui elementi sono le coppie $(a, b)$ con $a \in A$ e $b \in B$.
:::

::: proof
Sia $a \in A$ e $b \in B$. Allora $\{a\}$ e $\{a, b\}$ sono sottoinsiemi di $A \cup B$, quindi sono elementi di $\mathcal{P}(A \cup B)$. Quindi $(a, b) = \{\{a\}, \{a, b\}\}$ è un sottoinsieme di $\mathcal{P}(A \cup B)$, e un elemento di $\mathcal{P}(\mathcal{P}(A \cup B))$. La separazione con la formula $\exists a \in A \; \exists b \in B \; z = (a, b)$ ricava da questo insieme gli elementi $z$ che sono coppie di questo tipo. Per estensionalità esiste un solo tale insieme.
:::

::: lean prop:zrel-product-set
:::

::: definition def:zrel-product (Prodotto)
Il *prodotto* degli insiemi $A$ e $B$ è l'insieme della @prop:zrel-product-set:
$$ A \times B = \{z \in \mathcal{P}(\mathcal{P}(A \cup B)) : \exists a \in A \; \exists b \in B \; z = (a, b)\} . $$
:::

::: lean def:zrel-product
:::

La dimostrazione usa cinque assiomi: coppia e unione per $A \cup B$, insieme delle parti due volte, separazione una volta, ed estensionalità per l'unicità. La @fig:zrel-product-inside mostra le dimensioni in un caso piccolo. L'insieme $\mathcal{P}(\mathcal{P}(A \cup B))$ è grande, e il prodotto è una piccola parte di esso.

::: figure fig:zrel-product-inside {fig=f3-zrel-product-inside width=0.95}
Il prodotto dentro un doppio insieme delle parti, per $A = \{a, b\}$ e $B = \{c\}$. A sinistra: gli otto sottoinsiemi di $A \cup B = \{a, b, c\}$; i quattro colorati compaiono nelle coppie. A destra: $\mathcal{P}(\mathcal{P}(A \cup B))$ ha $2^8 = 256$ elementi. La separazione conserva i due che sono coppie $(a, c)$ e $(b, c)$, e scarta insiemi come $\{\{a\}\}$, che è la coppia $(a, a)$ ma ha $a \notin B$.
:::

::: example ex:zrel-product-small (Un prodotto piccolo)
Sia $A = \{0, 1\}$ e $B = \{0\}$, con $0 = \emptyset$ e $1 = \{0\}$. Allora
$$ A \times B = \{(0, 0), (1, 0)\} = \{\{\{0\}\}, \{\{1\}, \{0, 1\}\}\} . $$
Il prodotto di un insieme con $m$ elementi e un insieme con $n$ elementi ha $mn$ elementi, come in F1 (@prop:sets-product-size), poiché per il @thm:zrel-pair scelte diverse di $a$ e $b$ danno coppie diverse.
:::

## Relazioni

F1 chiamava un sottoinsieme di $A \times B$ una relazione da $A$ a $B$ (@def:relation). In ZFC vogliamo anche poter parlare di una relazione senza prima nominare $A$ e $B$, quindi chiamiamo relazione qualsiasi insieme di coppie.

Una *relazione* è un insieme $R$ i cui elementi sono tutti coppie ordinate. Scriviamo $x \mathrel{R} y$ per $(x, y) \in R$. Il suo *dominio* e la sua *immagine* sono
$$ \operatorname{dom} R = \{x : \exists y \; (x, y) \in R\}, \qquad \operatorname{ran} R = \{y : \exists x \; (x, y) \in R\} . $$

Questi sono scritti come classi. Sono insiemi? La separazione ha bisogno di un insieme che li contenga, e l'assioma dell'unione ce ne dà uno. Se $(x, y) \in R$, allora $\{x, y\} \in (x, y)$, quindi $\{x, y\} \in \bigcup R$, e allora $x, y \in \bigcup \bigcup R$. Dunque
$$ \operatorname{dom} R = \{x \in \textstyle\bigcup \bigcup R : \exists y \; (x, y) \in R\}, $$
e analogamente per $\operatorname{ran} R$. Entrambi sono insiemi per separazione, e $R \subseteq \operatorname{dom} R \times \operatorname{ran} R$.

::: example ex:zrel-union-union (Unioni di una relazione)
Sia $R = \{(0, 1), (1, 2)\}$, con $2 = \{0, 1\}$. Gli elementi delle coppie sono $\{0\}$, $\{0, 1\}$, $\{1\}$ e $\{1, 2\}$, quindi
$$ \textstyle\bigcup R = \{\{0\}, \{0, 1\}, \{1\}, \{1, 2\}\}, \qquad \bigcup \bigcup R = \{0, 1, 2\} . $$
Qui $\operatorname{dom} R = \{0, 1\}$ e $\operatorname{ran} R = \{1, 2\}$, e $\bigcup \bigcup R$ è la loro unione. Questo vale per ogni relazione: un'unione apre le coppie, e la seconda apre gli insiemi $\{x\}$ e $\{x, y\}$.
:::

## Operazioni sulle relazioni

Le operazioni di F1 sulle relazioni danno insiemi nello stesso modo. Ogni nuova relazione è ricavata per separazione da un prodotto che abbiamo già.

- L'*inversa* di $R$ è $R^{-1} = \{(y, x) : (x, y) \in R\}$, un sottoinsieme di $\operatorname{ran} R \times \operatorname{dom} R$.
- La *composizione* di $R$ e $S$ è $S \circ R = \{(x, z) : \exists y \; ((x, y) \in R \wedge (y, z) \in S)\}$, un sottoinsieme di $\operatorname{dom} R \times \operatorname{ran} S$.
- La *restrizione* di $R$ a un insieme $C$ è $R \restriction C = \{(x, y) \in R : x \in C\}$, un sottoinsieme di $R$.
- L'*immagine* di $C$ tramite $R$ è $R[C] = \{y : \exists x \in C \; (x, y) \in R\}$, un sottoinsieme di $\operatorname{ran} R$.

In ogni riga l'insieme tra graffe è scritto come classe, e le parole dopo di esso indicano un insieme che lo contiene. La separazione da quell'insieme dà la nuova relazione come insieme. Questo è lo schema dell'intero capitolo: per dimostrare che una raccolta è un insieme, trova un insieme che la contiene e ricava quello che ti serve.

## Relazioni di equivalenza e quozienti

Una relazione di equivalenza su $A$ è una relazione $E \subseteq A \times A$ che è riflessiva, simmetrica e transitiva, come in F1, Capitolo 6. La classe di $a \in A$ è $[a] = \{x \in A : x \mathrel{E} a\}$, un sottoinsieme di $A$ per separazione. L'insieme quoziente è l'insieme delle classi:
$$ A/E = \{X \in \mathcal{P}(A) : \exists a \in A \; X = [a]\} . $$
Ogni classe è un sottoinsieme di $A$, quindi il quoziente è ricavato da $\mathcal{P}(A)$. Questo è il passo che costruisce $\mathbb{Z}$ e $\mathbb{Q}$ nella Sezione 2.7, quindi i quozienti di F1 (@def:quotient-set) sono insiemi di ZF.

::: check chk:zrel-relations
1. Elenca gli elementi di $\{0, 1\} \times \{1\}$ come coppie di Kuratowski.
2. Per $R = \{(0, 1), (1, 1)\}$, calcola $\bigcup R$, $\bigcup \bigcup R$, $\operatorname{dom} R$ e $R^{-1}$.
3. In quale insieme la separazione trova $R \circ R$ per una relazione $R$?
:::
