---
title: Il teorema del buon ordinamento
source: content/F3-set-theory/07-axiom-of-choice/02-cho-well-ordering.md
source_hash: "3f4eade5"
translator: agent
reviewed_by: ""
---

Il Capitolo 6 ha definito il cardinale di un insieme dotato di un buon ordinamento. Quali insiemi ne hanno uno? Con l'assioma della scelta, tutti. Zermelo dimostrò questo risultato nel 1904 [@zermelo1904]. L'idea consiste nell'elencare l'insieme: scegliere un primo elemento, poi un elemento successivo tra i restanti, e andare avanti lungo gli ordinali finché non resta nulla.

::: theorem thm:cho-well-ordering (Il teorema del buon ordinamento)
Supponi l'assioma della scelta. Allora ogni insieme ammette un buon ordinamento.
:::

Chiamiamo **teorema del buon ordinamento** l'enunciato secondo cui ogni insieme ammette un buon ordinamento.

::: proof
Sia $A$ un insieme e sia $f$ una funzione di scelta per l'insieme $\mathcal{P}(A) \setminus \{\emptyset\}$. L'insieme $A$ non è un elemento di sé stesso, quindi possiamo usarlo come segno della fine dell'elenco. Per ricorsione transfinita (@thm:tfr-recursion), definiamo per ogni ordinale $\alpha$

$$
a_\alpha = \begin{cases} f(A \setminus \{a_\beta : \beta < \alpha\}) & \text{se questo insieme è non vuoto,} \\ A & \text{altrimenti.} \end{cases}
$$

Supponiamo che $a_\alpha \ne A$ per ogni $\alpha < h(A)$, il numero di Hartogs del @thm:crd-hartogs. Allora ogni $a_\alpha$ con $\alpha < h(A)$ è un elemento di $A$ che differisce da tutti gli $a_\beta$ con $\beta < \alpha$. Quindi $\alpha \mapsto a_\alpha$ è un'iniezione di $h(A)$ in $A$. Questo contraddice il @thm:crd-hartogs. Quindi esiste un minimo $\theta$ tale che $a_\theta = A$. Allora $A = \{a_\beta : \beta < \theta\}$ e l'applicazione $\beta \mapsto a_\beta$ è una biiezione da $\theta$ su $A$. L'ordine $a_\beta < a_\gamma$ se e solo se $\beta < \gamma$ è un buon ordinamento su $A$, poiché è una copia dell'ordine di $\theta$.
:::

::: lean thm:cho-well-ordering
:::

La @fig:cho-zermelo mostra la ricorsione su un insieme di sette punti. La funzione di scelta compie tutte le scelte in una volta sola, prima che la ricorsione abbia inizio. Questo è il punto centrale della dimostrazione: la ricorsione richiede una regola per ogni passo, ed è proprio $f$ che dà tale regola.

::: figure fig:cho-zermelo {fig=f3-cho-zermelo width=0.7}
La ricorsione del @thm:cho-well-ordering su un insieme $A$ di sette punti. Al passo $\alpha$, la funzione di scelta $f$ sceglie $a_\alpha$ tra i punti non ancora elencati. L'elenco $a_0, a_1, \dots, a_6$ è un buon ordinamento di $A$ di tipo $7$.
:::

La dimostrazione dà qualcosa di più di un buon ordinamento. L'ordinale $\theta$ è equinumeroso ad $A$, quindi ogni insieme ha un cardinale $|A|$ nel senso della @def:crd-cardinal. Con l'assioma della scelta, il Capitolo 6 si applica a tutti gli insiemi, non solo a quelli dotati di un buon ordinamento prefissato.

::: corollary cor:cho-cardinal (Ogni insieme ha un cardinale)
Supponi l'assioma della scelta. Allora ogni insieme $A$ è equinumeroso a un unico cardinale $|A|$, e per ogni coppia di insiemi $A$ e $B$, vale $|A| \le |B|$ se e solo se esiste un'iniezione di $A$ in $B$.
:::

::: proof
Per il @thm:cho-well-ordering, $A$ ammette un buon ordinamento, e la @prop:crd-compare completa la dimostrazione.
:::

::: lean cor:cho-cardinal
:::

Nessuno sa scrivere esplicitamente un buon ordinamento di $\mathbb{R}$. Il teorema afferma che un tale ordinamento esiste, ma la sua dimostrazione non indica come trovarlo.

::: check chk:cho-well-ordering
1. Esegui la ricorsione della dimostrazione su $A = \{1, 2, 3\}$ con la funzione di scelta $f(X) = \max X$. Qual è il buon ordinamento ottenuto e qual è $\theta$?
2. Perché la ricorsione usa $A$ come segno della fine, e non $\emptyset$?
3. Con la funzione di scelta $f(X) = \min X$ sui sottoinsiemi non vuoti di $\omega$, qual è $\theta$ per $A = \omega$?
:::
