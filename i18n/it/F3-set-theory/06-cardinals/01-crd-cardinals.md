---
title: Ordinali iniziali e cardinali
source: content/F3-set-theory/06-cardinals/01-crd-cardinals.md
source_hash: "afaa2d80"
translator: agent
reviewed_by: ""
---

F1, Capitolo 10 confronta le grandezze degli insiemi senza dare loro un nome. Due insiemi sono equinumerosi quando una biiezione li mette in corrispondenza (@def:equinumerous), e $A \preceq B$ quando $A$ si inietta in $B$ (@def:card-at-most). Questa sezione sceglie un insieme in ogni classe di insiemi ben ordinabili equinumerosi: è un ordinale, e lo chiama il cardinale della classe.

## Che cosa ha dimostrato F1

Tre fatti di F1 si estendono a ZF senza modifiche, poiché le loro dimostrazioni costruiscono le applicazioni a partire da applicazioni date.

1. L'equinumerosità è riflessiva, simmetrica e transitiva.
2. Se $A \preceq B$ e $B \preceq A$, allora $A$ e $B$ sono equinumerosi. Questo è il teorema di Schröder-Bernstein, il @thm:schroeder-bernstein.
3. Nessun insieme è equinumeroso al proprio insieme delle parti, e $A \preceq \mathcal{P}(A)$. Quindi $A \prec \mathcal{P}(A)$. Questo è il teorema di Cantor, il @thm:cantor-power-set.

La relazione $A \approx B$ non è una relazione su un insieme, poiché ogni classe di insiemi non vuoti equinumerosi è una classe propria. Per dare un nome a una grandezza, vogliamo un insieme in ogni classe. Gli ordinali del Capitolo 3 lo danno per ogni insieme che ammette un buon ordinamento.

## Ordinali iniziali

Ogni ordinale infinito è equinumeroso a molti ordinali maggiori. L'applicazione che manda $\omega$ in $0$ e ogni $n < \omega$ in $n + 1$ è una biiezione da $\omega + 1$ a $\omega$. Allo stesso modo, $\omega \cdot 2$ e $\omega^2$ sono numerabili. Gli ordinali che non sono equinumerosi a uno più piccolo sono quelli che cerchiamo.

::: definition def:crd-initial-ordinal (Ordinale iniziale)
Un ordinale $\kappa$ è un **ordinale iniziale** quando nessun ordinale $\alpha < \kappa$ è equinumeroso a $\kappa$.
:::

::: lean def:crd-initial-ordinal
:::

Ogni numero naturale $n$ è un ordinale iniziale, poiché un insieme finito non è equinumeroso a un suo sottoinsieme proprio, per il principio dei cassetti di F1. L'ordinale $\omega$ è un ordinale iniziale, poiché ogni $n < \omega$ è finito e $\omega$ no. L'ordinale $\omega + 1$ non lo è, per la biiezione qui sopra.

::: proposition prop:crd-initial-limit (Gli ordinali iniziali infiniti sono limiti)
Ogni ordinale iniziale infinito è un ordinale limite.
:::

::: proof
Sia $\alpha$ un ordinale infinito. Allora $\omega \subseteq \alpha$. L'applicazione $f$ su $\alpha + 1$ con $f(\alpha) = 0$, $f(n) = n + 1$ per $n < \omega$, e $f(\beta) = \beta$ per $\omega \le \beta < \alpha$ è una biiezione da $\alpha + 1$ a $\alpha$. Quindi il successore $\alpha + 1$ è equinumeroso all'ordinale più piccolo $\alpha$, e non è iniziale. Un ordinale infinito non è $0$, quindi per la @prop:wo-three-kinds un ordinale iniziale infinito è un limite.
:::

::: lean prop:crd-initial-limit
:::

Il viceversa non vale: $\omega \cdot 2$ è un ordinale limite, ed è numerabile.

## Il cardinale di un insieme

::: proposition prop:crd-unique-initial (Un ordinale iniziale per ogni grandezza)
Sia $A$ un insieme che ammette un buon ordinamento. Esiste esattamente un ordinale iniziale equinumeroso ad $A$. È l'ordinale minimo equinumeroso ad $A$.
:::

::: proof
Un buon ordinamento su $A$ ha come tipo un ordinale $\alpha$, per il @thm:wo-ordinal-type, e l'isomorfismo è una biiezione da $A$ a $\alpha$. Quindi la classe degli ordinali equinumerosi ad $A$ non è vuota, e ha un elemento minimo $\kappa$, poiché gli ordinali sono ben ordinati. Se $\beta < \kappa$ fosse equinumeroso a $\kappa$, sarebbe equinumeroso ad $A$, contro la scelta di $\kappa$. Quindi $\kappa$ è un ordinale iniziale.

Siano $\kappa < \kappa'$ due ordinali iniziali equinumerosi ad $A$. Allora $\kappa$ e $\kappa'$ sono equinumerosi, e $\kappa'$ non è iniziale. Quindi ce n'è solo uno.
:::

::: lean prop:crd-unique-initial
:::

::: definition def:crd-cardinal (Cardinale)
Un **numero cardinale**, o cardinale, è un ordinale iniziale. Per un insieme $A$ con un buon ordinamento, il cardinale di $A$, scritto $|A|$, è l'ordinale minimo equinumeroso ad $A$.
:::

::: lean def:crd-cardinal
:::

In ZF senza assioma della scelta, alcuni insiemi potrebbero non ammettere un buon ordinamento, e allora $|A|$ non ha significato nel nostro senso. Il Capitolo 7 dimostra che l'assioma della scelta dà a ogni insieme un buon ordinamento. Dalla @sec:crd-exponentiation in poi usiamo l'assioma della scelta, così che ogni insieme abbia un cardinale. Fino a quel punto, ogni insieme a cui diamo un cardinale ha un buon ordinamento che possiamo indicare.

Per gli insiemi finiti, $|A|$ è il numero di elementi di F1, poiché $|A| = n$ esattamente quando $A$ è equinumeroso a $n = \{0, 1, \dots, n - 1\}$. Come cardinale, $\omega$ si scrive $\aleph_0$, la grandezza di ogni insieme infinito numerabile. In questo capitolo $\kappa$, $\lambda$ e $\mu$ rappresentano cardinali. Quando un cardinale è infinito, $\kappa$ e $\aleph_\alpha$ indicano lo stesso insieme di $\omega_\alpha$, e la scelta della lettera indica come lo si guarda.

::: proposition prop:crd-compare (I cardinali confrontano le grandezze)
Siano $A$ e $B$ insiemi con buon ordinamento.

1. $|A| = |B|$ se e solo se $A$ e $B$ sono equinumerosi.
2. $|A| \le |B|$ se e solo se $A \preceq B$.
3. Per due insiemi qualsiasi di questo tipo, $A \preceq B$ oppure $B \preceq A$.
:::

::: proof
1. Se $A \approx B$, allora $|A|$ e $|B|$ sono ordinali iniziali equinumerosi ad $A$, e sono uguali per la @prop:crd-unique-initial. Se $|A| = |B|$, allora $A \approx |A| = |B| \approx B$.

2. Se $|A| \le |B|$, allora $|A| \subseteq |B|$, e $A \approx |A| \subseteq |B| \approx B$ dà un'iniezione da $A$ in $B$. Sia $A \preceq B$ e supponiamo che $|B| < |A|$. Allora $|B| \subseteq |A|$, quindi $|B| \preceq |A|$. Inoltre $|A| \preceq |B|$, da $A \preceq B$. Per il @thm:schroeder-bernstein, $|A|$ è equinumeroso a un ordinale più piccolo, $|B|$, e non è iniziale. Questo è falso, quindi $|A| \le |B|$.

3. Due ordinali qualsiasi sono confrontabili, per il @thm:wo-comparison, quindi $|A| \le |B|$ oppure $|B| \le |A|$. Il punto 2 conclude la dimostrazione.
:::

::: lean prop:crd-compare
:::

Il punto 3 richiede buoni ordinamenti. Senza di essi, il confronto di due insiemi qualsiasi è equivalente all'assioma della scelta. Hartogs lo dimostrò nel 1915, con il teorema della sezione successiva. F1 lo ha enunciato nell'@rem:card-axiom-of-choice.

::: pitfall
L'ordinale $\omega + 1$ e il cardinale $|\omega + 1|$ sono insiemi diversi. L'ordinale $\omega + 1$ è $\omega \cup \{\omega\}$, mentre $|\omega + 1| = \omega = \aleph_0$. Un ordinale è un cardinale solo quando è iniziale, e la maggior parte degli ordinali infiniti non lo è.
:::

::: check chk:crd-cardinals
1. Quali di questi ordinali sono cardinali: $7$, $\omega$, $\omega + 7$, $\omega \cdot 2$, $\omega^\omega$?
2. Calcola $|\omega^2 + 3|$ e $|\{0, 2, 4, 6\}|$.
3. Scrivi una biiezione da $\omega \cdot 2$ a $\omega$.
:::
