---
title: Teorie e coerenza
source: content/F2-logic/06-first-order-deduction/06-fnd-theories.md
source_hash: "4d8a1592"
translator: agent
reviewed_by: ""
---

In matematica ragioniamo a partire da assiomi. Gli assiomi dei gruppi nella @sec:fnd-practice, gli assiomi degli ordini nel Capitolo 5 e gli assiomi dell'aritmetica nel Capitolo 10 sono enunciati. Una dimostrazione da essi è una derivazione le cui ipotesi aperte sono assiomi.

::: definition def:fnd-consistent-theory (Teoria, teoria coerente)
Sia $\mathcal{L}$ un linguaggio del primo ordine. Una *teoria* in $\mathcal{L}$ è un insieme $T$ di enunciati di $\mathcal{L}$, e i suoi elementi sono gli *assiomi* di $T$. Un enunciato $\sigma$ è un *teorema* di $T$ quando $T \vdash \sigma$. Una **teoria coerente** è una teoria $T$ tale che $T \nvdash \bot$.
:::

::: lean def:fnd-consistent-theory
:::

Una teoria può essere infinita, ma una derivazione usa un numero finito di assiomi, quindi $T \vdash \varphi$ vale esattamente quando $T_0 \vdash \varphi$ per un $T_0 \subseteq T$ finito, come nella @prop:pnd-finite-assumptions. I fatti della @prop:psc-consistent-iff valgono per le teorie con le stesse derivazioni, poiché queste usano solo le regole del Capitolo 3. Quindi $T$ è incoerente esattamente quando deriva ogni formula, $T \nvdash \sigma$ esattamente quando $T \cup \{\neg \sigma\}$ è coerente, e $T$ è coerente esattamente quando ogni sottoinsieme finito di $T$ è coerente.

Poiché gli assiomi sono enunciati, nessun assioma blocca mai un passo di ${\forall}\mathrm{I}$. Ciò dà la lettura abituale di un teorema con variabili libere, come $x \cdot e = x$, come affermazione su tutti gli $x$.

::: proposition prop:fnd-closure (Variabili libere nei teoremi)
Sia $T$ una teoria, $\varphi$ una formula e $x$ una variabile. Allora $T \vdash \varphi$ se e solo se $T \vdash \forall x \, \varphi$.
:::

::: proof
Se $T \vdash \varphi$ per una derivazione $D$, allora le ipotesi aperte di $D$ sono assiomi e $x$ non è libera in essi, quindi ${\forall}\mathrm{I}$ dà $\forall x \, \varphi$. Viceversa, ${\forall}\mathrm{E}$ con il termine $x$ dà $\varphi$ da $\forall x \, \varphi$.
:::

::: lean prop:fnd-closure
:::

## I modelli danno la coerenza

Per mostrare che una teoria è incoerente, diamo una derivazione di $\bot$. Per mostrare che è coerente, dobbiamo escludere tutte le derivazioni, e la correttezza riduce ciò a una sola struttura.

::: corollary cor:fnd-consistent-if-model (Una teoria con un modello è coerente)
Se una teoria $T$ ha un modello, allora $T$ è coerente.
:::

::: proof
Sia $\mathfrak{A} \models T$. Se $T \vdash \bot$, allora $T \models \bot$ per il @thm:fnd-soundness, quindi $\mathfrak{A} \models \bot$, il che è falso.
:::

::: lean cor:fnd-consistent-if-model
:::

Gli assiomi G1, G2 e G3 della @sec:fnd-practice formano una teoria coerente: gli interi con l'addizione e la costante $0$ come $e$ sono un modello. Lo stesso metodo mostra che un enunciato è indipendente da una teoria. L'enunciato $\forall x \, \forall y \, (x \cdot y = y \cdot x)$ non è un teorema di G1, G2 e G3. Le sei permutazioni di $\{1, 2, 3\}$, con la composizione come $\cdot$ e l'identità come $e$, formano un modello degli assiomi, e due di esse non commutano. Nemmeno la sua negazione è un teorema, poiché gli interi sono un modello in cui non vale. Una teoria che non deriva né $\sigma$ né $\neg \sigma$ per qualche enunciato $\sigma$ è detta *incompleta*, e la teoria dei gruppi è incompleta in questo senso.

Il teorema di completezza di Gödel nel Capitolo 7 dà il viceversa del @cor:fnd-consistent-if-model: ogni teoria coerente ha un modello. Il Capitolo 11 mostra il limite del metodo. Per gli assiomi dell'aritmetica, ogni dimostrazione di coerenza deve usare più degli assiomi stessi.

## Il teorema di deduzione

In matematica dimostriamo «se $\sigma$, allora $\varphi$» dagli assiomi aggiungendo $\sigma$ come nuova ipotesi. La regola ${\to}\mathrm{I}$ rende questo un teorema.

::: theorem thm:fnd-deduction (Teorema di deduzione)
Sia $T$ una teoria, $\sigma$ un enunciato e $\varphi$ una formula. Allora $T \cup \{\sigma\} \vdash \varphi$ se e solo se $T \vdash \sigma \to \varphi$.
:::

::: proof
Questo è la @prop:pnd-move-assumption per derivazioni del primo ordine, che la @sec:fnd-equality ha generalizzato. Da una derivazione di $\varphi$ con ipotesi aperte in $T \cup \{\sigma\}$, un passo di ${\to}\mathrm{I}$ che scarica le foglie $\sigma$ dà $\sigma \to \varphi$, e ${\to}\mathrm{I}$ non ha condizione. Viceversa, ${\to}\mathrm{E}$ con un'ipotesi $\sigma$ dà $\varphi$ da $\sigma \to \varphi$.
:::

::: lean thm:fnd-deduction
:::

In questo calcolo la dimostrazione funziona per ogni formula $\sigma$, non solo per enunciati. Un'ipotesi con una variabile libera $x$ rimane un'affermazione su un solo valore di $x$, perché la condizione sulla variabile propria blocca ${\forall}\mathrm{I}$ su $x$ finché l'ipotesi è aperta. Alcuni testi leggono un assioma con variabili libere come la sua chiusura universale, come nell'osservazione dopo la @def:fol-model, e permettono a una derivazione di derivare $\forall x \, \varphi$ da $\varphi$ in tutti i casi. I sistemi di Hilbert con la regola di generalizzazione dell'@exr:fnd-hilbert sono di questo tipo. Allora da $P(x)$ «si deriva» $\forall x \, P(x)$, ma $P(x) \to \forall x \, P(x)$ non è valida, e il teorema di deduzione non vale per l'ipotesi $P(x)$ (@exr:fnd-deduction-free). Se gli assiomi sono enunciati, le due letture coincidono, ed è per questo che le teorie sono insiemi di enunciati.

::: check chk:fnd-theories
1. Dimostra che la teoria $\{\forall x \, P(x), \exists x \, \neg P(x)\}$ è incoerente mediante una derivazione di $\bot$.
2. La teoria $\{\exists x \, \exists y \, \neg (x = y)\}$ è coerente? Deduce essa $\forall x \, \forall y \, (x = y)$?
3. Usa il @thm:fnd-deduction e RAA per dimostrare che $T \vdash \sigma$ se e solo se $T \cup \{\neg \sigma\}$ è incoerente, per ogni enunciato $\sigma$.
:::
