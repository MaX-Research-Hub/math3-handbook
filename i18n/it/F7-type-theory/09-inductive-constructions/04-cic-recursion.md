---
title: "Ricursori e punti fissi con guardia"
source: content/F7-type-theory/09-inductive-constructions/04-cic-recursion.md
source_hash: "1c910cdc"
translator: agent
reviewed_by: ""
---

Lean e Coq danno due risposte a una domanda: quali definizioni ricorsive può accettare il kernel? Il kernel di Lean conosce solo i ricursori, e il frontend traduce ogni definizione in ricursori (@prop:indt-compile). Il kernel di Coq ha un punto fisso generale `fix` e un costrutto per casi `match`, e accetta un punto fisso quando le sue chiamate ricorsive superano un test sintattico. L'addizione, ricorsiva sul secondo argomento, in Coq si scrive

```text
fix add (n m : nat) {struct m} : nat := match m with O => n | S k => S (add n k) end
```

con la chiamata `add n k` su `k`, una parte di `m`.

::: definition def:cic-guard (Condizione di guardia) {lean="none: the terms in Lean have no fixpoints and no match"}
Prendiamo un punto fisso $\mathrm{fix}\,f\,(x_1 : A_1) \cdots (x_k : A_k) : B := t$ con l'argomento ricorsivo $x_i$, dove $A_i$ è un tipo induttivo $T\,\vec{p}$. Consideriamo un ramo di un `match` su $x_i$ o su un termine strutturalmente più piccolo di $x_i$. Una variabile legata a un argomento ricorsivo in quel ramo è *strutturalmente più piccola* di $x_i$, e lo è anche la stessa variabile applicata ad argomenti. Il punto fisso soddisfa la **condizione di guardia** quando ogni occorrenza di $f$ in $t$ è applicata ad almeno $i$ argomenti, e il suo $i$-esimo argomento è strutturalmente più piccolo di $x_i$. Il punto fisso si riduce al suo corpo, con $f$ sostituito dal punto fisso stesso, solo quando il suo $i$-esimo argomento è un costruttore applicato ad argomenti.
:::

Un punto fisso che potesse ridursi in qualsiasi momento si ridurrebbe senza fine, anche con la guardia. Con la restrizione, ogni riduzione è seguita da un `match` su un costruttore, e le chiamate ricorsive nel risultato riguardano parti di quel valore. La @fig:cic-guard mostra un punto fisso che supera il controllo e uno che non lo supera.

::: figure fig:cic-guard {fig=f7-cic-guard width=1.0}
Due punti fissi su `nat`. Sopra, `add` chiama sé stesso su `k`, che il `match` su `m` lega nel ramo `S k`, quindi la chiamata rispetta la guardia. Sotto, `f` chiama sé stesso su `S k`, che non è una parte di `m`, e il kernel lo rifiuta. Senza la guardia, `f 1` si ridurrebbe all'infinito.
:::

::: proposition prop:cic-recursor-guard (Ricursori e punti fissi con guardia) {lean="none: the terms in Lean have no fixpoints and no match"}
1. Per ogni tipo induttivo ammissibile $T$ privo di indici, $T.\mathrm{rec}$ si può definire con un punto fisso con guardia e un `match`, e le sue regole ι valgono per conversione.
2. Viceversa, ogni punto fisso che soddisfa la condizione di guardia di Giménez si può scrivere con i ricursori [@gimenez1995].
:::

::: proof
Parte 1. Sia
$$ R = \lambda \vec{p}\,M\,\vec{f}.\,\mathrm{fix}\,r\,(t : T\,\vec{p}) : M\,t := \mathrm{match}\,t\,\mathrm{with}\,\big(c_j\,\vec{a} \Rightarrow f_j\,\vec{a}\,h_{l_1} \cdots h_{l_q}\big)_j, \qquad h_l = \lambda \vec{y}.\,r\,(a_l\,\vec{y}). $$
Ogni chiamata ricorsiva è su $a_l\,\vec{y}$, una variabile legata a un argomento ricorsivo in un ramo del `match` su $t$, applicata ad argomenti, quindi il punto fisso soddisfa la condizione di guardia. Su $c_j\,\vec{a}$ il punto fisso si riduce al suo corpo, e il `match` sceglie il ramo di $c_j$. Si ottiene $f_j\,\vec{a}\,h_{l_1} \cdots h_{l_q}$ con $h_l = \lambda \vec{y}.\,R\,\vec{p}\,M\,\vec{f}\,(a_l\,\vec{y})$, che è il lato destro della regola ι della @def:indt-recursor. La parte 2 è il teorema di [@gimenez1995], enunciato qui senza dimostrazione. La sua traduzione costruisce, come fa `brecOn` nella @prop:indt-compile, una tabella dei valori in tutte le parti dell'argomento, e legge ogni chiamata ricorsiva dalla tabella.
:::

Giménez ha inoltre dimostrato che le condizioni di guardia proposte per la teoria dei tipi di Martin-Löf non sono sufficienti per il calcolo delle costruzioni, e le ha modificate [@gimenez1995]. Entrambe le scelte conservano la normalizzazione, per motivi diversi. Un ricursore è una costante con regole ι fissate, quindi una dimostrazione di normalizzazione lo tratta una volta sola, come nel teorema di Werner. Un punto fisso è un nuovo termine ogni volta, e la guardia è un test sulla sintassi, quindi una definizione che passa in una forma può fallire in una forma uguale per conversione. I punti fissi permettono pattern annidati e chiamate attraverso altre funzioni, come `List.map` su un tipo annidato. I ricursori mantengono il kernel piccolo, ma il frontend deve produrre termini `brecOn` o `WellFounded.fix`. Lean fa questa scelta, per una breve lista di regole di cui fidarsi.
