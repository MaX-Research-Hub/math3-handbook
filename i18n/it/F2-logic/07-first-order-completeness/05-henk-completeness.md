---
title: Il teorema di completezza
source: content/F2-logic/07-first-order-completeness/05-henk-completeness.md
source_hash: "e4c23311"
translator: agent
reviewed_by: ""
---

Ora abbiamo una teoria di Henkin coerente massimale $T^{*}$ e il suo modello dei termini. L'ultimo passo mostra che il modello dei termini rende veri esattamente gli enunciati di $T^{*}$. I tre passi precedenti danno allora il teorema.

## Lemma di verità

::: theorem thm:henk-truth-lemma (Lemma di verità)
Sia $T^{*}$ una teoria di Henkin coerente massimale in un linguaggio $\mathcal{L}'$ con almeno un simbolo di costante, e sia $\mathfrak{A} = \mathfrak{A}_{T^{*}}$ il suo modello dei termini. Per ogni enunciato $\sigma$ di $\mathcal{L}'$,
$$ \mathfrak{A} \models \sigma \quad \text{se e solo se} \quad \sigma \in T^{*} . $$
:::

::: proof
Per induzione sul numero $k$ di connettivi e quantificatori in $\sigma$. Supponiamo la tesi vera per tutti gli enunciati con meno di $k$ connettivi e quantificatori, e usiamo i punti della @prop:henk-maximal-properties. L'induzione è su $k$ e non sulla formazione di $\sigma$, poiché il caso di un quantificatore usa gli enunciati $\varphi[t/x]$. Questi non sono parti di $\sigma$, ma hanno meno connettivi e quantificatori di $\exists x \, \varphi$ e $\forall x \, \varphi$.

1. Enunciati atomici. $\mathfrak{A} \not\models \bot$, e $\bot \notin T^{*}$ per il punto 2. Sia $\sigma$ della forma $t = u$ oppure $R(t_1, \dots, t_n)$. Per il punto 3 della @prop:henk-well-defined, $\mathfrak{A} \models \sigma$ se e solo se $T^{*} \vdash \sigma$, e per il punto 1 ciò vale se e solo se $\sigma \in T^{*}$.
2. $\neg \sigma$. $\mathfrak{A} \models \neg \sigma$ se e solo se $\mathfrak{A} \not\models \sigma$, se e solo se $\sigma \notin T^{*}$, se e solo se $\neg \sigma \in T^{*}$, per il punto 3.
3. $\sigma \wedge \tau$, $\sigma \vee \tau$ e $\sigma \to \tau$. Come nel @lem:psc-truth-lemma, per i punti 4, 5 e 6 e le clausole di soddisfazione per i tre connettivi. L'enunciato $\sigma \leftrightarrow \tau$ e l'enunciato $(\sigma \to \tau) \wedge (\tau \to \sigma)$ si derivano a vicenda con le regole del Capitolo 3 e hanno lo stesso valore di verità. Quindi per il punto 1 il caso di $\leftrightarrow$ segue dai casi di $\wedge$ e $\to$.
4. $\exists x \, \varphi$. Ogni elemento di $\mathfrak{A}$ è una classe $[t] = t^{\mathfrak{A}}$ per un termine chiuso $t$, per il punto 2 della @prop:henk-well-defined. Un termine chiuso è sostituibile per $x$, quindi per il lemma di sostituzione (@thm:fol-substitution), $\mathfrak{A} \models \varphi[t/x]$ se e solo se $\varphi$ vale in $\mathfrak{A}$ quando $x$ ha valore $[t]$. Quindi $\mathfrak{A} \models \exists x \, \varphi$ se e solo se $\mathfrak{A} \models \varphi[t/x]$ per qualche termine chiuso $t$. Per l'ipotesi induttiva, ciò vale se e solo se $\varphi[t/x] \in T^{*}$ per qualche termine chiuso $t$, e per il punto 7 se e solo se $\exists x \, \varphi \in T^{*}$.
5. $\forall x \, \varphi$. Allo stesso modo, $\mathfrak{A} \models \forall x \, \varphi$ se e solo se $\mathfrak{A} \models \varphi[t/x]$ per ogni termine chiuso $t$, se e solo se $\varphi[t/x] \in T^{*}$ per ogni termine chiuso $t$, se e solo se $\forall x \, \varphi \in T^{*}$, per il punto 8.
:::

Il caso di $\exists$ è quello in cui i testimoni fanno il loro lavoro, come mostra la @fig:henk-truth-lemma. Senza di essi il punto 7 non vale, e la teoria potrebbe contenere $\exists x \, \varphi$ mentre nessun elemento del modello dei termini soddisfa $\varphi$. Il caso di $\forall$ usa il fatto che ogni elemento del modello dei termini è il valore di un termine chiuso. Una struttura con un elemento che non è il valore di nessun termine chiuso potrebbe rendere vere tutte le $\varphi[t/x]$ e falsa $\forall x \, \varphi$.

::: figure fig:henk-truth-lemma {fig=f2-henk-truth-lemma width=0.9}
Il caso di $\exists x \, \varphi$ nel lemma di verità, da sinistra a destra. L'enunciato $\exists x \, \varphi$ appartiene a $T^{*}$. Il suo assioma del testimone dà $\varphi[c/x] \in T^{*}$. L'ipotesi induttiva dà $\mathfrak{A} \models \varphi[c/x]$. Per il lemma di sostituzione l'elemento $[c]$ soddisfa $\varphi$, quindi $\mathfrak{A} \models \exists x \, \varphi$. Il cammino di ritorno da destra a sinistra usa ${\exists}\mathrm{I}$ al posto dell'assioma del testimone.
:::

## Il teorema

::: theorem thm:henk-model-existence (Esistenza del modello)
Sia $\mathcal{L}$ un linguaggio numerabile. Ogni teoria coerente in $\mathcal{L}$ ha un modello.
:::

::: proof
Sia $T$ coerente. Per il @thm:henk-lindenbaum, $T \subseteq T^{*}$ per una teoria di Henkin coerente massimale $T^{*}$ in $\mathcal{L}^{+}$. Il linguaggio $\mathcal{L}^{+}$ ha simboli di costante, per esempio il testimone di $\exists x \, (x = x)$. Sia $\mathfrak{A}$ il modello dei termini di $T^{*}$. Per il @thm:henk-truth-lemma, $\mathfrak{A} \models \sigma$ per ogni $\sigma \in T^{*}$, e in particolare per ogni $\sigma \in T$. La struttura $\mathfrak{A}$ è una struttura per $\mathcal{L}^{+}$. Il suo ridotto $\mathfrak{A}_0$ a $\mathcal{L}$ dimentica i testimoni (@sec:fol-structures). Le clausole di soddisfazione per una formula di $\mathcal{L}$ usano solo i simboli di $\mathcal{L}$, quindi per induzione sulle formule, $\mathfrak{A}_0$ e $\mathfrak{A}$ soddisfano le stesse formule di $\mathcal{L}$ per ogni assegnazione. Quindi $\mathfrak{A}_0$ è un modello di $T$.
:::

Questo è il **teorema di esistenza del modello**: una teoria coerente ha un modello. È la forma (B) della @sec:henk-statement, e la forma (A) ne segue come abbiamo visto lì.

::: theorem thm:henk-completeness (Teorema di completezza di Gödel)
Sia $\mathcal{L}$ un linguaggio numerabile, $T$ una teoria in $\mathcal{L}$ e $\varphi$ una formula di $\mathcal{L}$. Se $T \models \varphi$, allora $T \vdash \varphi$.
:::

::: proof
Per un enunciato $\varphi$, supponiamo che $T \nvdash \varphi$. Allora $T \cup \{\neg \varphi\}$ è coerente, e per il @thm:henk-model-existence ha un modello $\mathfrak{B}$. Allora $\mathfrak{B} \models T$ e $\mathfrak{B} \not\models \varphi$, quindi $T \not\models \varphi$. Per una formula con variabili libere, usiamo la sua chiusura universale, come nella @sec:henk-statement.
:::

Questo è il **teorema di completezza di Gödel**. Insieme alla correttezza dà il seguente corollario, la forma del primo ordine del @cor:psc-strong-completeness.

::: corollary cor:henk-strong-completeness (Correttezza e completezza)
Sia $\mathcal{L}$ numerabile. Per ogni teoria $T$ e ogni formula $\varphi$ di $\mathcal{L}$, $T \vdash \varphi$ se e solo se $T \models \varphi$. Una teoria è coerente se e solo se ha un modello. In particolare, $\vdash \varphi$ se e solo se $\varphi$ è valida.
:::

::: proof
La prima affermazione è il @thm:fnd-soundness insieme al @thm:henk-completeness. La seconda è il @cor:fnd-consistent-if-model insieme al @thm:henk-model-existence. L'ultima è il caso $T = \varnothing$.
:::

La relazione $T \models \varphi$ riguarda tutte le strutture, di tutte le dimensioni, e non c'è modo di esaminarle tutte. La relazione $T \vdash \varphi$ riguarda alberi finiti di simboli. Il corollario dice che le due relazioni sono la stessa cosa. Quindi ogni fatto sulla conseguenza ha una dimostrazione che si può scrivere e verificare con un programma, come il verificatore del Capitolo 6.

## La dimensione del modello

La dimostrazione dà più di un modello. Dà un modello costruito da simboli, e il numero di simboli limita la sua dimensione.

::: corollary cor:henk-countable-model (Modelli numerabili)
Sia $\mathcal{L}$ numerabile. Ogni teoria coerente in $\mathcal{L}$ ha un modello il cui universo è numerabile.
:::

::: proof
L'universo del modello $\mathfrak{A}_0$ nella dimostrazione del @thm:henk-model-existence è il quoziente dell'insieme dei termini chiusi di $\mathcal{L}^{+}$. I termini chiusi sono stringhe di simboli di $\mathcal{L}^{+}$, quindi formano un insieme numerabile, per la dimostrazione del @lem:henk-formulas-countable. L'applicazione $t \mapsto [t]$ è suriettiva sull'universo, quindi l'universo è numerabile per il @cor:card-image-countable.
:::

Il corollario ha una conseguenza sorprendente. Sia $\mathfrak{R}$ il campo dei numeri reali con il suo ordine, nel linguaggio $\{0, 1, +, \cdot, <\}$, e sia $T$ l'insieme di tutti gli enunciati veri in $\mathfrak{R}$. Allora $T$ è coerente, poiché ha un modello, e quindi ha un modello con universo numerabile. Quel modello soddisfa ogni enunciato del primo ordine che $\mathbb{R}$ soddisfa, ma non è $\mathbb{R}$, che è più che numerabile (F1, Capitolo 10). Quindi gli enunciati del primo ordine veri in $\mathbb{R}$ non determinano $\mathbb{R}$ a meno di isomorfismo: una struttura di un'altra dimensione li soddisfa tutti. Il Capitolo 8 sviluppa questo risultato, come teorema di Löwenheim e Skolem.

Il modello può anche essere finito. Per $T = \{\forall x \, \forall y \, (x = y)\}$ ogni modello ha un solo elemento, e il modello dei termini ha una sola classe. Per una teoria che ha solo modelli infiniti, il corollario ne dà uno infinito numerabile.

::: check chk:henk-completeness
1. Nella dimostrazione del @thm:henk-truth-lemma, il caso $\forall x \, \varphi$ usa il punto 8 della @prop:henk-maximal-properties. Quali punti usa a sua volta la dimostrazione del punto 8?
2. Sia $T$ coerente in un linguaggio numerabile senza simboli di costante. Da dove la dimostrazione del @thm:henk-model-existence prende i termini chiusi?
3. Un enunciato $\sigma$ di un linguaggio numerabile è vero in ogni struttura numerabile. Usa il @cor:henk-countable-model per dimostrare che $\sigma$ è valido.
:::
