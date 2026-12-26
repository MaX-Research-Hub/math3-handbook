---
title: Soluzioni
source: content/N6-measure/02-sigma-algebras/solutions.md
source_hash: "f6eae4d2"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:salg-algebras
1. La prima famiglia è un'algebra: è la famiglia delle unioni delle celle $\{1\}$ e $\{2, 3, 4\}$. La seconda non lo è, poiché manca il complementare $\{2, 3, 4\}$ di $\{1\}$.
2. Per $E_1, E_2, \dots \in \mathcal{A}$, gli insiemi $A_n = E_1 \cup \dots \cup E_n$ stanno in $\mathcal{A}$ e crescono, con la stessa unione degli $E_n$.
3. È un'algebra: i complementari scambiano gli insiemi finiti e cofiniti, l'unione di due insiemi finiti è finita e l'unione con un insieme cofinito è cofinita. Non è una σ-algebra: i numeri pari sono l'unione degli insiemi $\{2n\}$, e questi non sono né finiti né cofiniti.
:::

::: answer chk:salg-generated
1. Gli atomi sono $\{1\}$, $\{2\}$, $\{3\}$ e $\{4, 5\}$, quindi $\sigma(\{A, B\})$ ha $2^4 = 16$ elementi.
2. Gli insiemi di un punto stanno nella σ-algebra $\mathcal{C}$ degli insiemi numerabili e conumerabili, quindi $\sigma(\text{punti}) \subseteq \mathcal{C}$. Ogni insieme numerabile è un'unione numerabile di punti, e ogni insieme conumerabile è il complementare di uno, quindi $\mathcal{C} \subseteq \sigma(\text{punti})$. L'intervallo $[0, 1]$ è un insieme di Borel che non sta in $\mathcal{C}$.
3. Le semirette $(x, \infty)$ sono aperte, quindi sono insiemi di Borel. I loro complementari sono le semirette $(-\infty, x]$ con $x$ razionale, e per la @prop:salg-borel-generators queste generano $\mathcal{B}(\mathbb{R})$.
:::

::: answer chk:salg-measures
1. $\mu(\{a, b, c\}) = 0.55$, $\mu(\{c, d, e\}) = 0.60$, e l'unione è $X$, di misura $1$. L'intersezione è $\{c\}$, di misura $0.15$, e $1 + 0.15 = 0.55 + 0.60$.
2. $\mu([0, 1]) = 5$, $\mu((0, 1)) = 0$ e $\mu(\{1, 2, 3\}) = 3$.
3. $\mu(A_n) = n$ cresce verso $\infty = \mu(\mathbb{N})$.
:::

::: answer chk:salg-complete
1. Gli insiemi di misura nulla sono gli insiemi di Borel che non contengono $0$. L'enunciato $x^2 > 0$ è falso solo in $0$, e $\{0\}$ non ha misura nulla, quindi non vale $\mu$-quasi ovunque. L'enunciato $x^2 \ge 0$ vale ovunque, quindi vale $\mu$-quasi ovunque.
2. L'insieme di misura nulla è $\{1, 2\}$, quindi $\overline{\mathcal{A}}$ ha gli $8$ insiemi $\emptyset$, $\{1\}$, $\{2\}$, $\{1, 2\}$, $\{3, 4\}$, $\{1, 3, 4\}$, $\{2, 3, 4\}$ e $X$.
3. Se lo spazio è completo, ogni $N$ contenuto in un insieme di misura nulla sta in $\mathcal{A}$, quindi $A \cup N \in \mathcal{A}$. Viceversa, se $\overline{\mathcal{A}} = \mathcal{A}$, allora un sottoinsieme $N$ di un insieme di misura nulla è $\emptyset \cup N \in \mathcal{A}$.
:::

::: answer chk:salg-pi-lambda
1. No: due intervalli disgiunti si intersecano in $\emptyset$, che non è un intervallo $[a, b]$ con $a \le b$. Aggiungendo $\emptyset$, la famiglia è un π-sistema.
2. $\{\emptyset, X, \{1, 2\}, \{3, 4\}, \{1, 3\}, \{2, 4\}\}$. Non è una σ-algebra, poiché manca $\{1, 2\} \cap \{1, 3\} = \{1\}$.
3. Per le leggi di De Morgan, $E \cap F = (E^c \cup F^c)^c$, quindi il sistema è un π-sistema, e si applica il @lem:salg-pi-dynkin.
:::

::: answer chk:salg-uniqueness
1. Le semirette $[x, \infty)$ formano un π-sistema, poiché $[x, \infty) \cap [y, \infty) = [\max(x, y), \infty)$. I loro complementari $(-\infty, x)$ danno $(-\infty, x] = \bigcap_n (-\infty, x + \frac1n)$, quindi generano $\mathcal{B}(\mathbb{R})$ per la @prop:salg-borel-generators. Poiché $\mu(\mathbb{R}) = \nu(\mathbb{R}) = 1$, il @thm:salg-uniqueness dà $\mu = \nu$.
2. La misura di conteggio e il doppio della misura di conteggio: entrambe danno $\infty$ a ogni intervallo aperto $(a, b)$ con $a < b$, e $0$ a $\emptyset$.
3. Gli insiemi $(a - \frac1n, a]$ decrescono a $\{a\}$ e hanno misura finita, quindi $\mu(\{a\}) = \lim_n \left(F(a) - F(a - \frac1n)\right) = F(a) - F(a^-)$, il salto di $F$ in $a$.
:::

## Esercizi

::: solution exr:salg-two-sets
Gli atomi sono $\{1, 2\} = A \setminus B$, $\{3\} = A \cap B$, $\{4\} = B \setminus A$ e $\{5\}$. Le $16$ unioni sono $\emptyset$, $\{1, 2\}$, $\{3\}$, $\{4\}$, $\{5\}$, $\{1, 2, 3\}$, $\{1, 2, 4\}$, $\{1, 2, 5\}$, $\{3, 4\}$, $\{3, 5\}$, $\{4, 5\}$, $\{1, 2, 3, 4\}$, $\{1, 2, 3, 5\}$, $\{1, 2, 4, 5\}$, $\{3, 4, 5\}$ e $X$. L'insieme $\{1\}$ non è un elemento, mentre $\{1, 2, 5\}$ lo è.
:::

::: solution exr:salg-which-families
1. Un π-sistema, poiché $\{1\} \cap \{2\} = \emptyset$. Non è un sistema di Dynkin né un'algebra, poiché manca $X$.
2. Non è un π-sistema: manca $\{2, 3, 4\} \cap \{1, 2\} = \{2\}$. Non è un sistema di Dynkin: $\{1\}$ e $\{3, 4\}$ sono disgiunti, e la loro unione $\{1, 3, 4\}$ manca. Quindi non è un'algebra.
3. Un sistema di Dynkin: contiene $X$ e i complementari, e le uniche coppie disgiunte sono un insieme con il suo complementare, oppure coppie con $\emptyset$. Non è un π-sistema, poiché manca $\{1, 2\} \cap \{1, 3\} = \{1\}$, e quindi non è un'algebra.
4. Sono le $8$ unioni delle celle $\{1\}$, $\{2\}$ e $\{3, 4\}$, quindi la famiglia è una σ-algebra, e ha tutte e tre le proprietà.
:::

::: solution exr:salg-three-sets
1. $\mu(C) = 0.9 - 0.2 - 0.3 = 0.4$ e $\mu(A \cup C) = 0.6$.
2. Per la parte 2 della @prop:salg-subadditive, $\mu(A \cup B \cup C) = \mu(A \cup B) + \mu(C) - \mu((A \cap C) \cup (B \cap C))$. Applica la stessa regola a $\mu(A \cup B)$ e a $\mu((A \cap C) \cup (B \cap C))$, il cui termine di intersezione è $\mu(A \cap B \cap C)$, e raccogli i termini.
:::

::: solution exr:salg-generators
1. Gli insiemi compatti sono chiusi, quindi sono insiemi di Borel. Ogni $[a, b]$ è compatto, e $(a, b) = \bigcup_n [a + \frac1n, b - \frac1n]$, quindi gli intervalli aperti stanno nella σ-algebra generata dagli insiemi compatti. Applica la parte 1 della @prop:salg-borel-generators.
2. Ogni $[a, b) = \bigcap_n (a - \frac1n, b)$ è un insieme di Borel. Per $a < b$ razionali, $(a, b) = \bigcup_n [a + \frac1n, b)$, con $n$ abbastanza grande, è un'unione numerabile di intervalli di questo tipo con estremi razionali. Applica la @prop:salg-borel-generators con estremi razionali.

I dischi aperti sono aperti. Sia $U \subseteq \mathbb{R}^2$ aperto, $x \in U$ e $B(x, r) \subseteq U$. Prendi un punto $q$ a coordinate razionali con $|x - q| < \frac r3$, e un razionale $s$ con $\frac r3 < s < \frac{2r}3$. Allora $x \in B(q, s)$, e per $y \in B(q, s)$ si ha $|y - x| < s + \frac r3 < r$, quindi $B(q, s) \subseteq U$. Dunque $U$ è l'unione di una quantità numerabile di dischi con centro e raggio razionali che stanno in $U$.
:::

::: solution exr:salg-finite-or-uncountable
1. Chiama $E \in \mathcal{A}$ grande se infiniti elementi di $\mathcal{A}$ stanno in $E$. L'insieme $X$ è grande. Sia $E$ grande, e prendi $G \in \mathcal{A}$ con $G \subseteq E$, $G \ne \emptyset$ e $G \ne E$. Un elemento $F \subseteq E$ è $(F \cap G) \cup (F \cap (E \setminus G))$, quindi se sia $G$ sia $E \setminus G$ avessero solo un numero finito di elementi contenuti in loro, anche $E$ ne avrebbe un numero finito. Dunque uno dei due è grande. Chiamalo $E_1$, e sia $A_1$ l'altro, che non è vuoto. Ripeti con $E_1$ al posto di $X$ per ottenere $A_2 \subseteq E_1$ e un $E_2 \subseteq E_1$ grande, e così via. Ogni $A_{n+1}$ sta in $E_n$, che è disgiunto da $A_1, \dots, A_n$.
2. Per ogni insieme $S \subseteq \mathbb{N}$, l'unione $\bigcup_{n \in S} A_n$ sta in $\mathcal{A}$, e insiemi $S$ diversi danno unioni diverse, poiché gli $A_n$ sono disgiunti e non vuoti. Quindi $\mathcal{A}$ ha almeno tanti elementi quanti ne ha $\mathcal{P}(\mathbb{N})$, che è non numerabile (@cor:card-power-nat-uncountable).
:::

::: solution exr:salg-finitely-additive
1. Se $E$ e $F$ sono disgiunti ed entrambi finiti, l'unione è finita e $0 = 0 + 0$. Se uno è infinito, l'unione è infinita e $\infty = \infty$. Ma $\mathbb{N}$ è l'unione disgiunta degli insiemi $\{n\}$, e $\mu(\mathbb{N}) = \infty \ne 0 = \sum_n \mu(\{n\})$.
2. Due insiemi cofiniti si intersecano, poiché la loro intersezione è cofinita. Quindi, tra due elementi disgiunti, al più uno è cofinito, e $\nu(E \cup F) = \nu(E) + \nu(F)$ in ogni caso. Ma $\nu(\mathbb{N}) = 1$ e $\sum_n \nu(\{n\}) = 0$, benché $\mathbb{N}$ e tutti gli $\{n\}$ siano elementi dell'algebra.
:::

::: solution exr:salg-countable-measure
L'insieme vuoto è numerabile, quindi $\mu(\emptyset) = 0$. Siano gli $E_n$ elementi disgiunti. Due insiemi conumerabili si intersecano, poiché $\mathbb{R}$ è non numerabile, quindi al più un $E_n$ è conumerabile. Se nessuno lo è, l'unione è numerabile ed entrambi i membri sono $0$. Se $E_m$ è conumerabile, l'unione è conumerabile ed entrambi i membri sono $1$. La misura è completa: gli insiemi di misura nulla sono quelli numerabili, e i loro sottoinsiemi sono numerabili, quindi sono elementi.
:::

::: solution exr:salg-dirac-completion
Gli insiemi di misura nulla sono gli insiemi di Borel che non contengono $0$. Sia $S$ un insieme che non è di Borel. Allora $S \setminus \{0\}$ non è un insieme di Borel, altrimenti $S$ sarebbe l'unione di due insiemi di Borel. Sta nell'insieme di misura nulla $\mathbb{R} \setminus \{0\}$, quindi $\mu$ non è completa. Nel completamento, ogni $E$ con $0 \notin E$ è $\emptyset \cup E$ con $E \subseteq \mathbb{R} \setminus \{0\}$, di misura $0$, e ogni $E$ con $0 \in E$ è $\{0\} \cup (E \setminus \{0\})$, di misura $\delta_0(\{0\}) = 1$. Quindi $\overline{\mathcal{A}} = \mathcal{P}(\mathbb{R})$ e $\bar\mu = \delta_0$.
:::

::: solution exr:salg-restriction
1. $\mu_E(\emptyset) = 0$, e se gli $A_n$ sono disgiunti, anche gli $A_n \cap E$ lo sono, con unione $\left(\bigcup_n A_n\right) \cap E$.
2. $E = X \cap E$; il complementare di $A \cap E$ in $E$ è $A^c \cap E$; e $\bigcup_n (A_n \cap E) = \left(\bigcup_n A_n\right) \cap E$. Ogni $A \cap E$ sta in $\mathcal{A}$, e un elemento $B \subseteq E$ è $B \cap E$.
3. Se $X = \bigcup_n X_n$ con $\mu(X_n) < \infty$, allora $Y_n = X_1 \cup \dots \cup X_n$ cresce a $X$, e $\mu(Y_n) \le \sum_{k \le n} \mu(X_k) < \infty$. Il viceversa vale per la @def:salg-measure, poiché gli insiemi monotoni sono un caso particolare.
:::

::: solution exr:salg-compute
Una simulazione con $10\,000$ prove ha dato queste medie:

| $m$ | numero medio di atomi | $2^m (1 - (1 - 2^{-m})^{10})$ | quota con $10$ atomi |
| --- | --- | --- | --- |
| $1$ | $1.998$ | $1.998$ | $0$ |
| $2$ | $3.766$ | $3.775$ | $0$ |
| $3$ | $5.897$ | $5.895$ | $0$ |
| $4$ | $7.590$ | $7.609$ | $0.026$ |
| $5$ | $8.701$ | $8.705$ | $0.203$ |
| $6$ | $9.328$ | $9.325$ | $0.481$ |

Ogni punto riceve una parola casuale di $m$ risposte, una tra $2^m$ parole, tutte ugualmente probabili. Gli atomi sono le parole che qualche punto riceve. Una data parola non tocca a nessuno dei $10$ punti con probabilità $(1 - 2^{-m})^{10}$, e sommando sulle $2^m$ parole si ottiene il numero atteso. La σ-algebra è l'insieme delle parti quando i $10$ punti ricevono $10$ parole diverse, il che per $m = 6$ ha probabilità $\frac{64 \cdot 63 \cdots 55}{64^{10}} \approx 0.477$. Per $m \le 3$ ci sono al più $8$ parole, quindi mai $10$ atomi.
:::

::: solution exr:salg-lean
La prima parte è `Measure.dirac_apply_of_mem`, che non richiede misurabilità. Per la seconda, `Measure.dirac_apply'` scrive $\delta_a(s)$ come l'indicatrice di $s$ in $a$ quando $s$ è misurabile. La terza è `tendsto_measure_iUnion_atTop`; Mathlib la dimostra per tutti gli insiemi, non solo per quelli misurabili, poiché lavora con la misura esterna. Il codice è stato verificato con Lean 4.36.0 e Mathlib.

```lean
import Mathlib

open MeasureTheory Set Filter Topology

theorem dirac_of_mem {α : Type*} [MeasurableSpace α] {a : α} {s : Set α} (h : a ∈ s) :
    Measure.dirac a s = 1 :=
  Measure.dirac_apply_of_mem h

theorem dirac_of_not_mem {α : Type*} [MeasurableSpace α] {a : α} {s : Set α}
    (hs : MeasurableSet s) (h : a ∉ s) : Measure.dirac a s = 0 := by
  rw [Measure.dirac_apply' a hs, Set.indicator_of_notMem h]

theorem from_below {α : Type*} [MeasurableSpace α] (μ : Measure α) (A : ℕ → Set α)
    (hA : Monotone A) : Tendsto (fun n => μ (A n)) atTop (𝓝 (μ (⋃ n, A n))) :=
  tendsto_measure_iUnion_atTop hA
```
:::

::: solution exr:salg-limits-of-sets
1. Gli insiemi $B_n = \bigcap_{k \ge n} E_k$ crescono a $\liminf E_n$, e $\mu(B_n) \le \inf_{k \ge n} \mu(E_k)$. Per il @thm:salg-continuity, $\mu(\liminf E_n) = \lim_n \mu(B_n) \le \lim_n \inf_{k \ge n} \mu(E_k) = \liminf \mu(E_n)$.
2. Gli insiemi $C_n = \bigcup_{k \ge n} E_k$ decrescono a $\limsup E_n$, hanno misura finita, e $\mu(C_n) \ge \sup_{k \ge n} \mu(E_k)$. La parte 2 del @thm:salg-continuity dà la tesi. Per la misura di conteggio su $\mathbb{N}$ e $E_n = \{n\}$, ogni punto appartiene a un solo $E_n$, quindi $\limsup E_n = \emptyset$, mentre $\mu(E_n) = 1$.
3. Per ogni $n$, $\mu(\limsup E_n) \le \mu(C_n) \le \sum_{k \ge n} \mu(E_k)$, per la @prop:salg-subadditive, e la coda di una serie convergente tende a $0$.
:::

::: solution exr:salg-completion-sandwich
Se $E = A \cup N$ con $N \subseteq Z$ e $\mu(Z) = 0$, prendi $B = A \cup Z$; allora $A \subseteq E \subseteq B$ e $B \setminus A \subseteq Z$. Viceversa, se $A \subseteq E \subseteq B$ con $\mu(B \setminus A) = 0$, allora $E = A \cup (E \setminus A)$ con $E \setminus A \subseteq B \setminus A$. In entrambi i casi $\bar\mu(E) = \mu(A)$ e $\mu(B) = \mu(A) + \mu(B \setminus A) = \mu(A)$.
:::

::: solution exr:salg-monotone-class
1. Per elementi $E_1, E_2, \dots$ di una classe monotona $\mathcal{M}$ che è un'algebra, gli insiemi $E_1 \cup \dots \cup E_n$ sono elementi e crescono, quindi la loro unione $\bigcup_n E_n$ è un elemento.
2. La famiglia degli insiemi $A$ con $A^c \in \mathcal{M}$ è una classe monotona, poiché i complementari trasformano successioni crescenti in decrescenti, e contiene $\mathcal{A}_0$. Quindi contiene $\mathcal{M}$, e $\mathcal{M}$ è chiusa per complementari. Passo 1: per $B \in \mathcal{A}_0$, gli insiemi $A$ con $A \cap B \in \mathcal{M}$ formano una classe monotona, poiché $\left(\bigcup_n A_n\right) \cap B = \bigcup_n (A_n \cap B)$ e analogamente per le intersezioni. Contiene $\mathcal{A}_0$, quindi contiene $\mathcal{M}$. Passo 2: per $A \in \mathcal{M}$, gli insiemi $C$ con $C \cap A \in \mathcal{M}$ formano una classe monotona che contiene $\mathcal{A}_0$ per il passo 1, quindi contiene $\mathcal{M}$. Dunque $\mathcal{M}$ è chiusa per intersezioni e complementari, e $X \in \mathcal{A}_0 \subseteq \mathcal{M}$, quindi è un'algebra.
3. Per le parti 1 e 2, $\mathcal{M}$ è una σ-algebra che contiene $\mathcal{A}_0$, quindi $\sigma(\mathcal{A}_0) \subseteq \mathcal{M}$. Una σ-algebra è una classe monotona, quindi $\mathcal{M} \subseteq \sigma(\mathcal{A}_0)$.
:::

::: solution exr:salg-four-points
1. Sia $\mu$ quella che assegna a ogni punto $\frac14$, e $\nu = \frac12 \delta_1 + \frac12 \delta_4$. Entrambe danno $\frac12$ a $\{1, 2\}$ e a $\{1, 3\}$, e $\mu(\{1\}) = \frac14 \ne \frac12 = \nu(\{1\})$. Gli atomi dei due insiemi sono i quattro punti, quindi generano $\mathcal{P}(X)$.
2. La famiglia $\{\{1, 2\}, \{1, 3\}, \{1\}\}$ è un π-sistema, e le masse totali sono entrambe $1$. Applica il @thm:salg-uniqueness.
3. Ogni insieme $(a, b] \cap \mathbb{Q}$ con $a < b$ è infinito, quindi entrambe le misure gli assegnano $\infty$. Due insiemi di questo tipo si intersecano in un insieme della stessa forma o in $\emptyset$. Ogni punto $\{q\} = \bigcap_n (q - \frac1n, q] \cap \mathbb{Q}$ sta nella σ-algebra generata, e così ogni sottoinsieme di $\mathbb{Q}$, come un'unione numerabile di punti. Ma $\mu(\{0\}) = 1 \ne 2 = \nu(\{0\})$. L'ipotesi che non vale è quella sugli insiemi $X_n$: nessun elemento del π-sistema ha misura finita.
:::

::: solution exr:salg-translation
1. L'intervallo $(0, 1]$ è l'unione disgiunta delle $q$ traslazioni $(0, \frac1q] + \frac jq$, $j = 0, \dots, q - 1$, quindi $1 = q \, \mu((0, \frac1q])$. Per $a < b$ razionali, scrivi $b - a = \frac pq$; allora $(a, b]$ è l'unione disgiunta delle $p$ traslazioni $(0, \frac1q] + a + \frac jq$, $j = 0, \dots, p - 1$.
2. Siano $a < b$ reali, e prendi i razionali $a_m \downarrow a$ e $b_n \downarrow b$. Per $n$ fisso, gli intervalli $(a_m, b_n]$ crescono a $(a, b_n]$, quindi $\mu((a, b_n]) = \lim_m (b_n - a_m) = b_n - a$. Gli intervalli $(a, b_n]$ decrescono a $(a, b]$ e hanno misura finita, quindi $\mu((a, b]) = \lim_n (b_n - a) = b - a$.
3. Due misure di questo tipo coincidono su tutti gli $(a, b]$, con valori finiti, quindi sono uguali per il @cor:salg-line.
:::

::: solution exr:salg-borel-1898
Sia $\mathcal{B}_0$ la più piccola famiglia che contiene gli intervalli di $[0, 1]$ ed è chiusa per le due operazioni. Contiene $[0, 1]$, e il complementare $[0, 1] \setminus E$ è una differenza del tipo ammesso, quindi $\mathcal{B}_0$ è un sistema di Dynkin su $[0, 1]$. Gli intervalli, con $\emptyset$, formano un π-sistema che genera $\mathcal{B}([0, 1])$, quindi $\mathcal{B}([0, 1]) \subseteq \mathcal{B}_0$ per il @thm:salg-pi-lambda. Viceversa $\mathcal{B}([0, 1])$ contiene gli intervalli ed è chiusa per entrambe le operazioni, quindi $\mathcal{B}_0 \subseteq \mathcal{B}([0, 1])$. Borel doveva ancora dimostrare che le sue regole assegnano a ogni insieme un unico valore: un insieme può essere raggiunto in molti modi, e il valore non deve dipendere dal modo, né deve essere negativo. Le lezioni non forniscono una dimostrazione completa di ciò. Per il @thm:salg-uniqueness esiste al più un valore di questo tipo, e il Capitolo 3 mostra, seguendo Lebesgue, che esiste.
:::

::: solution exr:salg-dynkin-1961
Sia $\mathcal{L}$ un sistema che contiene $X$ ed è chiuso per differenze proprie e unioni crescenti. Allora $E^c = X \setminus E \in \mathcal{L}$. Se $E$ e $F$ sono elementi disgiunti, allora $E \subseteq F^c$, quindi $F^c \setminus E \in \mathcal{L}$ e il suo complementare $E \cup F$ sta in $\mathcal{L}$. Per induzione, le unioni disgiunte finite sono elementi, e un'unione disgiunta numerabile è l'unione crescente delle sue parti finite. Quindi $\mathcal{L}$ è un sistema di Dynkin. Viceversa un sistema di Dynkin è chiuso per differenze proprie, come mostrato prima del @lem:salg-pi-dynkin, e un'unione crescente $\bigcup_n A_n$ è l'unione disgiunta di $A_1$ e delle differenze proprie $A_{n+1} \setminus A_n$. Nei termini di Dynkin il teorema si enuncia così: se un π-sistema $\mathcal{P}$ sta in un sistema $\mathcal{L}$ di questo tipo, allora $\sigma(\mathcal{P}) \subseteq \mathcal{L}$. La dimostrazione del @thm:salg-pi-lambda funziona: nel passo 1, $A^c \cap B = B \setminus (A \cap B)$ è una differenza propria, e un'unione crescente di insiemi $A_n$ dà l'unione crescente degli insiemi $A_n \cap B$.
:::
