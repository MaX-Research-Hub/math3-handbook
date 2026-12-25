---
title: Estensionalità, separazione e insieme vuoto
source: content/F3-set-theory/01-paradoxes-axioms/03-zfc-separation.md
source_hash: "69c4e06e"
translator: agent
reviewed_by: ""
---

L'insieme $\{1, 2\}$ è lo stesso insieme di $\{2, 1, 1\}$? In F1 la risposta era sì, poiché un insieme è determinato dai suoi elementi (@prop:extensionality). In ZFC questo è il primo assioma. Il secondo assioma è la forma sicura della comprensione della Sezione 1.1. Con questi due assiomi otteniamo l'insieme vuoto, le intersezioni e le differenze, e il primo teorema della teoria degli insiemi: non esiste un insieme di tutti gli insiemi.

## Estensionalità

::: definition def:zfc-extensionality (Assioma di estensionalità)
L'**assioma di estensionalità** afferma che due insiemi con gli stessi elementi sono uguali:
$$ \forall a \, \forall b \, \bigl( \forall x \, (x \in a \leftrightarrow x \in b) \to a = b \bigr) . $$
:::

::: lean def:zfc-extensionality
:::

Il viceversa, cioè che insiemi uguali abbiano gli stessi elementi, è una legge logica: oggetti uguali hanno le stesse proprietà. Quindi un insieme è determinato dai suoi elementi, e nient'altro conta: né l'ordine in cui li elenchiamo, né quante volte li elenchiamo. Gli insiemi $\{1, 2\}$ e $\{2, 1, 1\}$ hanno gli stessi elementi, quindi sono uguali.

L'estensionalità è lo strumento per dimostrare che due insiemi sono uguali. Per dimostrare $a = b$, dimostri $a \subseteq b$ e $b \subseteq a$. Questo è il metodo di F1, Sezione 4.2, e ora si fonda su un assioma.

## Separazione

::: definition def:zfc-separation (Schema di assiomi della separazione)
Per ogni formula $\varphi(x, p_1, \dots, p_k)$ in cui $b$ non è libera, lo **schema di assiomi della separazione** dà l'assioma
$$ \forall p_1 \dots \forall p_k \, \forall A \, \exists b \, \forall x \, \bigl( x \in b \leftrightarrow (x \in A \wedge \varphi(x, p_1, \dots, p_k)) \bigr) . $$
:::

::: lean def:zfc-separation
:::

L'assioma per $\varphi$ dice che, per ogni insieme $A$ e ogni scelta dei parametri, la classe $\{x \in A : \varphi(x)\}$ è un insieme. Per estensionalità questo insieme è unico, e lo scriviamo $\{x \in A : \varphi(x)\}$. La differenza rispetto alla comprensione ingenua è l'insieme $A$. La separazione non forma la raccolta di tutti gli insiemi con una data proprietà. Ritaglia da un insieme che hai già gli elementi con la proprietà. La @fig:zfc-separation mostra la differenza.

::: figure fig:zfc-separation {fig=f3-zfc-separation width=0.9}
A sinistra: separazione. All'interno di un dato insieme $A$, gli elementi che soddisfano $\varphi$ formano l'insieme $\{x \in A : \varphi(x)\}$, in colore. A destra: la comprensione ingenua prende gli insiemi con la proprietà $\varphi$ dalla classe $\mathbf{V}$ di tutti gli insiemi, che non ha confine, e il risultato non è per forza un insieme.
:::

La separazione è uno schema: un assioma per ogni formula $\varphi$. Una teoria con infiniti assiomi non è un problema. Una dimostrazione è finita, quindi usa solo un numero finito di essi.

## L'insieme vuoto

La separazione ha bisogno di un insieme da cui partire. La logica di questo libro suppone che esista almeno un oggetto, e l'assioma dell'infinito della Sezione 1.5 dà anche un insieme. Quindi esiste un qualche insieme $A$.

::: proposition prop:zfc-empty-unique (L'insieme vuoto)
Esiste esattamente un insieme senza elementi.
:::

::: proof
Sia $A$ un insieme. Per separazione con la formula $x \ne x$, esiste l'insieme $e = \{x \in A : x \ne x\}$. Ogni $x$ soddisfa $x = x$, quindi $e$ non ha elementi. Se $e'$ è un altro insieme senza elementi, allora $e$ ed $e'$ hanno gli stessi elementi, e $e = e'$ per estensionalità.
:::

::: lean prop:zfc-empty-unique
:::

Scriviamo $\emptyset$ per questo insieme. La dimostrazione mostra uno schema che ricorre spesso. Un assioma dà un insieme con una data proprietà, e l'estensionalità rende l'insieme unico, così che possiamo dargli un nome.

## Intersezioni e differenze

Per gli insiemi $A$ e $B$, la separazione dà
$$ A \cap B = \{x \in A : x \in B\}, \qquad A \setminus B = \{x \in A : x \notin B\} . $$
Entrambi sono sottoinsiemi di $A$. L'unione $A \cup B$ non ha questa forma, poiché i suoi elementi non stanno per forza in un insieme già dato. La Sezione 1.4 la ottiene dall'assioma dell'unione.

La separazione dà anche l'intersezione di un insieme non vuoto di insiemi. Se $\mathcal{F}$ è un insieme e $\mathcal{F} \ne \emptyset$, la sua intersezione è la classe degli insiemi che appartengono a ogni elemento di $\mathcal{F}$.

::: proposition prop:zfc-intersection-set (L'intersezione di un insieme di insiemi)
Sia $\mathcal{F}$ un insieme non vuoto. Allora la classe $\bigcap \mathcal{F} = \{x : \forall F \in \mathcal{F} \; x \in F\}$ è un insieme.
:::

::: proof
Scegliamo $A \in \mathcal{F}$. Ogni $x$ nella classe appartiene ad $A$. Quindi la classe è uguale a $\{x \in A : \forall F \in \mathcal{F} \; x \in F\}$, che è un insieme per separazione con il parametro $\mathcal{F}$.
:::

::: lean prop:zfc-intersection-set
:::

La dimostrazione non vale per $\mathcal{F} = \emptyset$. Ogni insieme $x$ soddisfa «$x \in F$ per ogni $F \in \emptyset$», quindi $\bigcap \emptyset$ sarebbe la classe di tutti gli insiemi. Per il teorema successivo, quella classe non è un insieme.

## Non esiste un insieme di tutti gli insiemi

::: theorem thm:zfc-no-universal-set (Nessun insieme di tutti gli insiemi)
Per ogni insieme $A$, l'insieme $\{x \in A : x \notin x\}$ non è un elemento di $A$. Quindi nessun insieme contiene tutti gli insiemi, e la classe $\mathbf{V}$ di tutti gli insiemi è una classe propria.
:::

::: proof
Sia $r = \{x \in A : x \notin x\}$, che è un insieme per separazione. Supponiamo che $r \in A$. Se $r \in r$, allora $r$ appartiene ad $A$ e soddisfa $x \notin x$, quindi $r \notin r$. Se $r \notin r$, allora $r$ appartiene ad $A$ e soddisfa $x \notin x$, quindi $r \in r$. Entrambi i casi sono falsi, quindi $r \notin A$. Se un qualche insieme $U$ contenesse tutti gli insiemi, allora $r = \{x \in U : x \notin x\}$ sarebbe un elemento di $U$, e la prima parte della dimostrazione lo esclude.
:::

::: lean thm:zfc-no-universal-set
:::

Questo è il ragionamento di Russell, ora con un insieme $A$ dentro. Con la comprensione ingenua il ragionamento era una contraddizione. Con la separazione è un teorema: ogni insieme esclude qualche insieme. In questo modo gli assiomi trasformano ogni paradosso della Sezione 1.1 in una dimostrazione che una certa classe è propria.

::: example ex:zfc-separation-small (Un caso piccolo)
Sia $A = \{\emptyset, \{\emptyset\}\}$. Nessun elemento è elemento di sé stesso, quindi $r = \{x \in A : x \notin x\} = A$. Infatti $A \notin A$, poiché $A$ ha due elementi e nessuno dei due è $A$. Il teorema dice lo stesso per ogni insieme: un qualche insieme, qui $A$ stesso, non è in $A$.
:::

::: check chk:zfc-separation
1. Usa l'estensionalità per dimostrare che $\{a, a\} = \{a\}$, dove $\{a\}$ è l'insieme il cui unico elemento è $a$.
2. Scrivi $A \setminus (A \setminus B)$ come insieme ottenuto per separazione da $A$, e dimostra che è uguale ad $A \cap B$.
3. Sia $\mathcal{F} = \{\{1, 2, 3\}, \{2, 3, 4\}, \{3, 4, 5\}\}$. Calcola $\bigcap \mathcal{F}$.
:::
