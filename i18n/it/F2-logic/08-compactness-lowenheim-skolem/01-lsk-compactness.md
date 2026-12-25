---
title: Compattezza
source: content/F2-logic/08-compactness-lowenheim-skolem/01-lsk-compactness.md
source_hash: "e6651345"
translator: agent
reviewed_by: ""
---

Il Capitolo 4 ha dimostrato il teorema di compattezza per le formule proposizionali (@thm:psc-compactness). Questa sezione lo dimostra per gli enunciati del primo ordine. La dimostrazione è la stessa: una derivazione è finita, e il teorema di completezza trasforma i modelli in derivazioni. In questo capitolo $\mathcal{L}$ è un linguaggio di qualsiasi cardinalità, a meno che non sia detto che è numerabile.

## Il teorema

Un insieme $T$ di enunciati di $\mathcal{L}$ è *soddisfacibile* quando ha un modello. È *finitamente soddisfacibile* quando ogni sottoinsieme finito di $T$ ha un modello, come nella @def:psc-finitely-satisfiable. Un insieme soddisfacibile è finitamente soddisfacibile, poiché un modello di $T$ è un modello di ogni suo sottoinsieme.

::: theorem thm:lsk-compactness (Compattezza)
Sia $T$ un insieme di enunciati di $\mathcal{L}$. Allora $T$ ha un modello se e solo se ogni sottoinsieme finito di $T$ ha un modello.
:::

::: proof
Una direzione è già dimostrata qui sopra. Per l'altra, supponiamo che ogni sottoinsieme finito di $T$ abbia un modello e che $T$ non abbia modelli. Per il teorema di esistenza del modello (@thm:henk-model-existence, e la @prop:henk-any-language quando $\mathcal{L}$ è più che numerabile), $T$ è incoerente. Quindi esiste una derivazione di $\bot$ le cui ipotesi aperte appartengono a $T$. Una derivazione è un albero finito, quindi ha un numero finito di ipotesi aperte. Sia $T_0$ il loro insieme. Allora $T_0$ è un sottoinsieme finito di $T$ e $T_0 \vdash \bot$. Ma $T_0$ ha un modello, quindi è coerente per il @cor:fnd-consistent-if-model. Questa è una contraddizione.
:::

::: lean thm:lsk-compactness
:::

Chiamiamo @thm:lsk-compactness il **teorema di compattezza per la logica del primo ordine**. Non dice nulla sulle derivazioni, ma la sua dimostrazione le usa. La @sec:lsk-ultraproducts fornisce una dimostrazione che costruisce il modello direttamente. Il teorema ha una seconda forma, sulle conseguenze.

::: corollary cor:lsk-compactness-consequence (Compattezza per le conseguenze)
Sia $T$ un insieme di enunciati e $\sigma$ un enunciato. Se $T \models \sigma$, allora $T_0 \models \sigma$ per qualche sottoinsieme finito $T_0$ di $T$.
:::

::: proof
Se $T \models \sigma$, allora $T \cup \{\neg \sigma\}$ non ha modelli. Per il @thm:lsk-compactness qualche sottoinsieme finito di $T \cup \{\neg \sigma\}$ non ha modelli. Questo sottoinsieme è contenuto in $T_0 \cup \{\neg \sigma\}$ per un $T_0 \subseteq T$ finito, quindi anche $T_0 \cup \{\neg \sigma\}$ non ha modelli. Cioè, $T_0 \models \sigma$.
:::

::: lean cor:lsk-compactness-consequence
:::

## Come si usa la compattezza

La maggior parte degli usi della compattezza segue uno stesso schema. Si vuole una struttura con una proprietà che nessuna lista finita di enunciati può imporre, come un universo infinito o un elemento più grande di tutti i numeri. Si scrive un insieme $T$ di enunciati, spesso con nuovi simboli di costante, i cui modelli sono le strutture che si vogliono. Poi si verifica che ogni sottoinsieme finito di $T$ abbia un modello. Di solito un sottoinsieme così menziona solo un numero finito delle nuove costanti, e una struttura vecchia le interpreta. La compattezza dà allora un modello di tutto $T$.

::: example ex:lsk-infinite (Una teoria con modelli arbitrariamente grandi)
Sia $\mathcal{L} = \{E\}$ con un simbolo di relazione binario $E$, e sia $T$ la teoria che dice che $E$ è una relazione di equivalenza con ogni classe di due elementi:
$$ \forall x \, E(x, x), \quad \forall x \, \forall y \, (E(x, y) \to E(y, x)), \quad \forall x \, \forall y \, \forall z \, ((E(x, y) \wedge E(y, z)) \to E(x, z)), $$
$$ \forall x \, \exists y \, (E(x, y) \wedge \neg (x = y) \wedge \forall z \, (E(x, z) \to (z = x \vee z = y))) . $$
I modelli finiti di $T$ hanno $2, 4, 6, \dots$ elementi. Aggiungi gli enunciati $\lambda_n$ della @prop:fol-at-least-n, che dicono «almeno $n$ elementi». Un sottoinsieme finito di $T \cup \{\lambda_n : n \geq 1\}$ contiene $\lambda_n$ per un numero finito di $n$, e un modello di $T$ con $2m$ elementi, con $2m$ maggiore di tutti questi $n$, è un modello del sottoinsieme. Quindi $T$ ha un modello infinito. Qui ne conosciamo uno, $\mathbb{N} \times \{0, 1\}$ con $(n, i) \mathrel{E} (m, j)$ quando $n = m$, ma il ragionamento non ne aveva bisogno.
:::

L'esempio è lo schema nella sua forma più semplice. La @sec:lsk-uses dimostra il caso generale e usa lo stesso schema in altri tre casi.

::: check chk:lsk-compactness
1. Sia $T = \{\lambda_1, \lambda_2, \lambda_3, \dots\} \cup \{\neg \lambda_{100}\}$. $T$ è finitamente soddisfacibile? Ha un modello? Quale passo della dimostrazione del @thm:lsk-compactness permette di trovare un sottoinsieme finito senza modello?
2. Sia $\mathcal{L} = \{c_0, c_1, c_2, \dots\}$ con un numero numerabile di simboli di costante, e sia $T = \{\neg (c_i = c_j) : i < j\}$. Mostra con la compattezza che $T$ ha un modello, e poi danne uno.
3. Mostra che vale il viceversa del @cor:lsk-compactness-consequence: se $T_0 \models \sigma$ per un $T_0 \subseteq T$ finito, allora $T \models \sigma$.
:::
