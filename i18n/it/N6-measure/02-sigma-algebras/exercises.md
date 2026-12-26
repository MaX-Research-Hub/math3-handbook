---
title: Esercizi
source: content/N6-measure/02-sigma-algebras/exercises.md
source_hash: "325b1a3a"
translator: agent
reviewed_by: ""
---

::: exercise exr:salg-two-sets {level=1}
Sia $X = \{1, 2, 3, 4, 5\}$, $A = \{1, 2, 3\}$ e $B = \{3, 4\}$. Trova gli atomi di $\{A, B\}$ ed elenca tutti gli elementi di $\sigma(\{A, B\})$. $\{1\}$ è un elemento? E $\{1, 2, 5\}$?
:::

::: exercise exr:salg-which-families {level=1}
Sia $X = \{1, 2, 3, 4\}$. Per ciascuna famiglia, stabilisci se è un π-sistema, un sistema di Dynkin, un'algebra.

1. $\{\emptyset, \{1\}, \{2\}, \{1, 2\}\}$.
2. $\{\emptyset, X, \{1\}, \{2, 3, 4\}, \{1, 2\}, \{3, 4\}\}$.
3. $\{\emptyset, X, \{1, 2\}, \{3, 4\}, \{1, 3\}, \{2, 4\}\}$.
4. $\{\emptyset, X, \{1\}, \{2\}, \{1, 2\}, \{3, 4\}, \{2, 3, 4\}, \{1, 3, 4\}\}$.
:::

::: exercise exr:salg-three-sets {level=1}
Sia $\mu$ una misura e siano $A$, $B$, $C$ insiemi misurabili.

1. Se $A$, $B$, $C$ sono disgiunti con $\mu(A) = 0.2$, $\mu(B) = 0.3$ e $\mu(A \cup B \cup C) = 0.9$, trova $\mu(C)$ e $\mu(A \cup C)$.
2. Se tutti i valori sono finiti, dimostra che $\mu(A \cup B \cup C) = \mu(A) + \mu(B) + \mu(C) - \mu(A \cap B) - \mu(A \cap C) - \mu(B \cap C) + \mu(A \cap B \cap C)$.
:::

::: exercise exr:salg-generators {level=2}
Dimostra che ogni famiglia genera $\mathcal{B}(\mathbb{R})$:

1. gli insiemi compatti;
2. gli intervalli $[a, b)$ con $a < b$ razionali.

Dimostra che i dischi aperti generano $\mathcal{B}(\mathbb{R}^2)$.
:::

::: exercise exr:salg-finite-or-uncountable {level=2}
Sia $\mathcal{A}$ una σ-algebra infinita su $X$.

1. Dimostra che esiste una successione di insiemi non vuoti e disgiunti $A_1, A_2, \dots$ in $\mathcal{A}$. (Se qualche $E \in \mathcal{A}$ ha $\{F \in \mathcal{A} : F \subseteq E\}$ infinito, spezza $E$ in due elementi non vuoti, uno dei quali ha di nuovo infiniti elementi contenuti in esso.)
2. Deduci che $\mathcal{A}$ è non numerabile. Quindi una σ-algebra è finita o non numerabile, e nessuna σ-algebra ha esattamente $\aleph_0$ elementi.
:::

::: exercise exr:salg-finitely-additive {level=2}
1. Su $\mathcal{P}(\mathbb{N})$ sia $\mu(E) = 0$ per $E$ finito e $\mu(E) = \infty$ per $E$ infinito. Dimostra che $\mu$ è finitamente additiva ma non è una misura.
2. Sull'algebra degli insiemi finiti di $\mathbb{N}$ e dei loro complementari, sia $\nu(E) = 0$ per $E$ finito e $\nu(E) = 1$ per $E$ cofinito. Dimostra che $\nu$ è finitamente additiva ma non σ-additiva.
:::

::: exercise exr:salg-countable-measure {level=2}
Sia $\mathcal{A}$ la σ-algebra dei sottoinsiemi numerabili e conumerabili di $\mathbb{R}$ (@ex:salg-examples). Poni $\mu(E) = 0$ se $E$ è numerabile e $\mu(E) = 1$ se $E^c$ è numerabile. Dimostra che $\mu$ è una misura. È completa?
:::

::: exercise exr:salg-dirac-completion {level=2}
Sia $\mu = \delta_0$ su $\mathcal{B}(\mathbb{R})$. Descrivi gli insiemi nulli di $\mu$, dimostra che $\mu$ non è completa e dimostra che il suo completamento è $\delta_0$ su tutti i sottoinsiemi di $\mathbb{R}$. Puoi usare il fatto che qualche sottoinsieme di $\mathbb{R}$ non è un insieme di Borel.
:::

::: exercise exr:salg-restriction {level=2}
Sia $(X, \mathcal{A}, \mu)$ uno spazio di misura e $E \in \mathcal{A}$.

1. Dimostra che $\mu_E(A) = \mu(A \cap E)$ è una misura su $\mathcal{A}$.
2. Dimostra che $\mathcal{A}_E = \{A \cap E : A \in \mathcal{A}\}$ è una σ-algebra su $E$, e che è costituita dagli elementi di $\mathcal{A}$ che stanno in $E$.
3. Dimostra che $\mu$ è σ-finita esattamente quando $X$ è unione di insiemi crescenti $X_n \in \mathcal{A}$ con $\mu(X_n) < \infty$.
:::

::: exercise exr:salg-compute {level=2 compute=true}
Usa il pacchetto `examples/N6/sigma` dell'@alg:salg-generate, oppure il tuo programma. Scegli $m$ sottoinsiemi casuali di $X = \{0, \dots, 9\}$, mettendo ogni punto in ogni insieme con probabilità $\frac12$.

1. Per $m = 1, \dots, 6$, trova il numero medio di atomi su $10\,000$ prove.
2. Dimostra che il numero atteso di atomi è $2^m \left(1 - (1 - 2^{-m})^{10}\right)$, e confronta.
3. Per $m = 6$, con che frequenza la σ-algebra generata è l'intero insieme delle parti?
:::

::: exercise exr:salg-lean {level=2 lean=true}
In Lean con Mathlib, `Measure.dirac a` è la misura di Dirac $\delta_a$ su uno spazio misurabile. Dimostra:

1. `Measure.dirac a s = 1` quando `a ∈ s`, per ogni insieme `s`;
2. `Measure.dirac a s = 0` quando `s` è misurabile e `a ∉ s`;
3. la parte 1 del @thm:salg-continuity, per una misura `μ` e una successione crescente di insiemi `A : ℕ → Set α`, come enunciato con `Filter.Tendsto`.
:::

::: exercise exr:salg-limits-of-sets {level=3}
Sia $(X, \mathcal{A}, \mu)$ uno spazio di misura e $E_1, E_2, \dots \in \mathcal{A}$. Poni $\limsup E_n = \bigcap_n \bigcup_{k \ge n} E_k$ e $\liminf E_n = \bigcup_n \bigcap_{k \ge n} E_k$.

1. Dimostra che $\mu(\liminf E_n) \le \liminf \mu(E_n)$.
2. Se $\mu(X) < \infty$, dimostra che $\limsup \mu(E_n) \le \mu(\limsup E_n)$. Trova un esempio con $\mu(X) = \infty$ dove ciò non vale.
3. Se $\sum_n \mu(E_n) < \infty$, dimostra che $\mu(\limsup E_n) = 0$: quasi ogni punto appartiene solo a un numero finito di $E_n$.
:::

::: exercise exr:salg-completion-sandwich {level=3}
Sia $(X, \mathcal{A}, \mu)$ uno spazio di misura con completamento $(X, \overline{\mathcal{A}}, \bar\mu)$. Dimostra che $E \in \overline{\mathcal{A}}$ esattamente quando esistono $A, B \in \mathcal{A}$ con $A \subseteq E \subseteq B$ e $\mu(B \setminus A) = 0$, e che allora $\bar\mu(E) = \mu(A) = \mu(B)$.
:::

::: exercise exr:salg-monotone-class {level=3}
Una famiglia $\mathcal{M}$ di sottoinsiemi di $X$ è una classe monotona se contiene l'unione di ogni successione crescente e l'intersezione di ogni successione decrescente dei suoi elementi. Sia $\mathcal{A}_0$ un'algebra su $X$.

1. Dimostra che una classe monotona che è un'algebra è una σ-algebra.
2. Sia $\mathcal{M}$ la più piccola classe monotona che contiene $\mathcal{A}_0$. Dimostra, con i due passaggi della dimostrazione del @thm:salg-pi-lambda, che $\mathcal{M}$ è un'algebra.
3. Concludi che $\mathcal{M} = \sigma(\mathcal{A}_0)$. Questo è il teorema della classe monotona.
:::

::: exercise exr:salg-four-points {level=3}
Sia $X = \{1, 2, 3, 4\}$.

1. Trova due misure di probabilità su $\mathcal{P}(X)$ che coincidono su $\{1, 2\}$ e $\{1, 3\}$ e sono diverse. Questi due insiemi generano $\mathcal{P}(X)$?
2. Dimostra che due misure di probabilità che coincidono su $\{1, 2\}$, $\{1, 3\}$ e $\{1\}$ sono uguali.
3. Siano $\mu$ e $\nu$ la misura di conteggio e il doppio della misura di conteggio su $\mathcal{P}(\mathbb{Q})$. Dimostra che coincidono sul π-sistema degli insiemi $(a, b] \cap \mathbb{Q}$ con $a < b$, che genera $\mathcal{P}(\mathbb{Q})$. Quale ipotesi della @prop:salg-sigma-finite-uniqueness non è soddisfatta?
:::

::: exercise exr:salg-translation {level=3}
Sia $\mu$ una misura su $\mathcal{B}(\mathbb{R})$ con $\mu((0, 1]) = 1$ che è invariante per traslazioni: $\mu(B + x) = \mu(B)$ per ogni insieme di Borel $B$ e $x \in \mathbb{R}$.

1. Dimostra che $\mu((0, \frac1q]) = \frac1q$ per ogni intero $q \ge 1$, e che $\mu((a, b]) = b - a$ per $a < b$ razionali.
2. Dimostra, con il @thm:salg-continuity, che $\mu((a, b]) = b - a$ per ogni $a < b$.
3. Concludi che esiste al più una misura di questo tipo.
:::

::: exercise exr:salg-borel-1898 {level=4 source=borel1898}
Nelle sue lezioni del 1898 Borel dice quali insiemi di $[0, 1]$ misurerà. Sono gli intervalli e gli insiemi che si ottengono da essi mediante due operazioni. La prima è l'unione di una quantità numerabile di insiemi disgiunti, con la somma delle loro misure. La seconda è la differenza $E \setminus F$ di due insiemi con $F \subseteq E$, con la differenza delle loro misure. Leggi il brano. Dimostra con il @thm:salg-pi-lambda che la più piccola famiglia di sottoinsiemi di $[0, 1]$ che contiene gli intervalli ed è chiusa rispetto a queste due operazioni è $\mathcal{B}([0, 1])$. Che cosa doveva ancora dimostrare Borel per sapere che la sua misura è ben definita?
:::

::: exercise exr:salg-dynkin-1961 {level=4 source=dynkin1961}
Il libro di Dynkin sui processi di Markov usa sistemi di insiemi che contengono $X$ e sono chiusi per differenze proprie $B \setminus A$ con $A \subseteq B$ e per unioni di successioni crescenti. Dimostra che questi sono esattamente i sistemi di Dynkin della @def:salg-dynkin. Poi enuncia il teorema π-λ nei suoi termini, e adatta la dimostrazione del @thm:salg-pi-lambda.
:::
