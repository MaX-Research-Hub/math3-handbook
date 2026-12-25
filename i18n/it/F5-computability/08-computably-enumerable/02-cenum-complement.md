---
title: Un insieme e il suo complementare
source: content/F5-computability/08-computably-enumerable/02-cenum-complement.md
source_hash: "e2730932"
translator: agent
reviewed_by: ""
---

Un programma per un insieme r.e. $A$ risponde «sì» in tempo finito sui membri di $A$ e tace sugli altri. Se un secondo programma risponde «sì» sui membri del complementare $\overline{A} = \mathbb{N} \setminus A$, insieme decidono $A$. Post fece questa osservazione all'inizio della teoria degli insiemi r.e. [@post1944].

Un insieme il cui complementare è r.e. è un **insieme co-r.e.**

::: theorem thm:cenum-complement (Teorema del complementare)
Un insieme $A \subseteq \mathbb{N}$ è decidibile se e solo se $A$ e $\overline{A}$ sono r.e. Quindi gli insiemi decidibili sono quelli che sono sia r.e. sia co-r.e.
:::

::: lean thm:cenum-complement
:::

::: algorithm alg:cenum-decide (Decidere da due elenchi)
1. ingressi: $x$, e i programmi $P_a$ e $P_b$ con $W_a = A$ e $W_b = \overline{A}$
2. per $s = 0, 1, 2, \dots$:
3. se l'esecuzione di $P_a$ su $x$ termina entro $s$ passi, restituisci $1$
4. se l'esecuzione di $P_b$ su $x$ termina entro $s$ passi, restituisci $0$
:::

::: proof (del @thm:cenum-complement)
Se $A$ è decidibile, anche $\overline{A}$ lo è, e gli insiemi decidibili sono r.e. Viceversa, siano $W_a = A$ e $W_b = \overline{A}$. Ogni $x$ appartiene esattamente a uno tra $A$ e $\overline{A}$, quindi esattamente una delle due esecuzioni su $x$ termina, dopo un certo numero $t$ di passi. L'@alg:cenum-decide termina nella fase $s = t$, con $1$ se $x \in A$ e $0$ altrimenti. Quindi calcola $\chi_A$.
:::

La funzione Go `Decide` prende due elenchi, ciascuno una funzione che fornisce i membri trovati in una fase. Essa attende finché $x$ non appare in uno dei due elenchi.

```go file=examples/F5/ce/ce.go region=decide
for s := 0; s <= maxStage; s++ {
    if slices.Contains(in(s), x) {
        return true, s, true
    }
    if slices.Contains(out(s), x) {
        return false, s, true
    }
}
return false, maxStage, false
```

La @fig:cenum-two-listers la esegue sui numeri pari. L'elencatore di HaltsIfEven del Capitolo 1 elenca $2i$ nella fase $5i + 1$. Il suo specchio HaltsIfOdd, definito in `examples/F5/ce`, elenca $2i + 1$ nella fase $5i + 3$. Queste fasi non sono i budget di passi $s$ dell'@alg:cenum-decide. Un elencatore Go elenca $x$ nella fase $x + t$ quando l'esecuzione su $x$ termina dopo $t$ passi, così ogni fase ha un numero finito di esecuzioni da provare. Il test `TestDecide` verifica la risposta e la fase per ogni $x < 30$.

::: figure fig:cenum-two-listers {fig=f5-cenum-two-listers width=1.0}
Decidere i numeri pari da due elenchi. In alto, l'elenco di HaltsIfEven; in basso, l'elenco di HaltsIfOdd; ogni segno è un numero, nella fase in cui viene elencato, da $0$ a $20$. La procedura di decisione, interrogata su $7$, attende che $7$ appaia in uno degli elenchi, nella fase $18$ in quello inferiore, e risponde «dispari».
:::

L'insieme di arresto è il primo insieme che è r.e. e non decidibile.

::: proposition prop:cenum-k-ce ($K$ è r.e. e non co-r.e.)
$K$ e $K_0$ sono r.e. e non decidibili. Quindi $\overline{K}$ e $\overline{K_0}$ non sono r.e.
:::

::: proof
$K$ è il dominio di $e \mapsto \Phi(e, e)$, e $K_0$ di $z \mapsto \Phi(\pi_1(z), \pi_2(z))$. Entrambe le funzioni sono calcolabili per il @thm:halt-universal. Nessuno dei due insiemi è decidibile, per il @thm:halt-halting e la @prop:rice-k-k0. Se $\overline{K}$ fosse r.e., il @thm:cenum-complement renderebbe $K$ decidibile, e lo stesso vale per $K_0$.
:::

::: lean prop:cenum-k-ce
:::

Il fatto che $\overline{K}$ non sia r.e. ha anche una dimostrazione propria, di una riga. Se $\overline{K} = W_a$, allora $a \in W_a \iff a \in K \iff a \notin \overline{K} \iff a \notin W_a$. In Mathlib, `ComputablePred.halting_problem_re` afferma che l'arresto è r.e., e `ComputablePred.halting_problem_not_re` che la sua negazione non lo è.

Quindi gli insiemi r.e. non sono chiusi per il complementare. Nessun programma elenca i programmi che non terminano mai sul proprio numero, come annunciava il Capitolo 6. F2 rimandava questo fatto a questo volume nella @sec:inc-road: un insieme è decidibile quando esso e il suo complementare sono elencabili, e i programmi che terminano formano un insieme elencabile che non è decidibile.

$K$ si trova in cima agli insiemi r.e. Ogni insieme r.e. $A$ soddisfa $A \le_1 K$ (@exr:rice-k-complete). Con la @prop:cenum-union questo dà una descrizione tramite riduzioni: un insieme è r.e. esattamente quando è riducibile molti-uno a $K$.

::: check chk:cenum-complement
1. Il complementare di un insieme decidibile è r.e.?
2. Sull'ingresso $x$, quante fasi richiede l'@alg:cenum-decide, in termini delle due esecuzioni su $x$?
3. $\{ e : \varphi_e(e) \text{ è indefinito} \}$ è r.e.?
:::
