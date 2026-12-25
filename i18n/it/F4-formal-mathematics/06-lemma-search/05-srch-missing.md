---
title: Quando il lemma non c'è
source: content/F4-formal-mathematics/06-lemma-search/05-srch-missing.md
source_hash: "f0899050"
translator: agent
reviewed_by: ""
---

Mathlib è grande, ma non contiene ogni fatto. Una ricerca che non dà risultati può significare che il lemma esiste in una forma diversa, oppure che non esiste affatto. Questa sezione tratta il secondo caso con un esempio: dimostra il fatto, generalizzalo, dagli un nome e collocalo nel posto giusto.

## Un fatto che manca

Una dimostrazione sul polinomio $x^2 - x + 1$ ha bisogno del fatto che sia positivo per ogni $x$ reale. Le ricerche delle sezioni precedenti falliscono tutte.

```text
example (x : ℝ) : 0 < x ^ 2 - x + 1 := by exact?
```

```text
error: `exact?` could not close the goal. Try `apply?` to see partial suggestions.
```

Su Loogle, la query `⊢ 0 < _ ^ 2 - _ + 1` non ha trovato nessuna delle 143 dichiarazioni che usano queste costanti, e `⊢ 0 < ?x * ?x - ?x + 1` non ne ha trovata nessuna su 200. Il fatto è troppo speciale per essere un lemma di Mathlib. Mathlib contiene i fatti generali da cui esso segue, e si aspetta che tu li combini.

## Dimostralo

Per prima cosa trova una dimostrazione su carta. Il polinomio è una somma di quadrati più un numero positivo:
$$
2(x^2 - x + 1) = (x - 1)^2 + x^2 + 1 .
$$
Entrambi i quadrati non sono negativi, quindi il membro destro è almeno $1$. In Lean, la tattica `nlinarith` del Capitolo 7 moltiplica e somma ipotesi per trovare una somma di questo tipo. I suggerimenti tra parentesi sono i due quadrati:

```lean
example (x : ℝ) : 0 < x ^ 2 - x + 1 := by
  nlinarith [sq_nonneg (x - 1), sq_nonneg x]
```

Questo chiude l'obiettivo. Se il fatto serve una sola volta, la dimostrazione può restare un `have` dentro la dimostrazione più grande, come consigliava F1. Se serve di nuovo, trasformalo in un lemma.

## Generalizzalo

Prima di enunciare il lemma, chiediti quali proprietà di $\mathbb{R}$ la dimostrazione ha usato. L'identità è vera in ogni anello commutativo. Il resto richiede un ordine in cui i quadrati non sono negativi e $0 < 1$. Quindi il fatto vale in ogni anello commutativo con un ordine stretto compatibile con le operazioni, che in Mathlib è la classe `IsStrictOrderedRing` sopra `CommRing` e `LinearOrder` (Capitolo 4). La @fig:srch-generalize mostra il fatto speciale e quello generale.

```lean
theorem F4.sq_sub_self_add_one_pos {α : Type*} [CommRing α] [LinearOrder α]
    [IsStrictOrderedRing α] (x : α) : 0 < x ^ 2 - x + 1 := by
  nlinarith [sq_nonneg (x - 1), sq_nonneg x]

example (x : ℝ) : 0 < x ^ 2 - x + 1 := F4.sq_sub_self_add_one_pos x
example (n : ℤ) : 0 < n ^ 2 - n + 1 := F4.sq_sub_self_add_one_pos n
example (q : ℚ) : 0 < q ^ 2 - q + 1 := F4.sq_sub_self_add_one_pos q
```

::: figure fig:srch-generalize {fig=f4-srch-generalize width=0.9}
Un fatto speciale e il lemma generale che lo dà. La dimostrazione del fatto speciale usa solo le leggi di un anello commutativo e un ordine in cui i quadrati non sono negativi, quindi il lemma è enunciato per ogni tipo $\alpha$ con queste classi. Le istanze per $\mathbb{Z}$, $\mathbb{Q}$ e $\mathbb{R}$ danno così il fatto per ciascuno di essi, senza lavoro in più.
:::

Il lemma generale non costa nulla di più da dimostrare, e dà il fatto anche per gli interi e i razionali. Questa è la regola della Sezione 5.6: enuncia ogni fatto una sola volta, nella sua forma più generale. Non andare oltre quanto la dimostrazione consente. Il fatto è falso in $\mathbb{Z}/3$, dove $x = 2$ dà $4 - 2 + 1 = 3 = 0$, e quell'anello non ha un ordine di questa classe.

## Dagli un nome

Dai un nome al lemma secondo le convenzioni della Sezione 5.5. La conclusione è `0 < x ^ 2 - x + 1`. Una conclusione `0 < a` dà la parola `pos` alla fine, come in `add_pos` e `Real.exp_pos`. Il termine si legge `sq`, `sub`, `self` (la stessa variabile di nuovo), `add` e `one`. Quindi il nome è `sq_sub_self_add_one_pos`. Nel tuo progetto va nel tuo namespace, qui `F4`, così che non possa entrare in conflitto con un nome che Mathlib aggiunge in seguito.

Poi cerca di nuovo con il nome. Un nome che segue le convenzioni è il nome che Mathlib darebbe, quindi `#check sq_sub_self_add_one_pos` ti dice se una versione più recente di Mathlib lo ha aggiunto. Al pin viene segnalato `Unknown constant`.

## Collocalo nel posto giusto

In un progetto tuo, metti il lemma in un file di lemmi che il file principale importa, oppure sopra la dimostrazione che lo usa. Dagli una docstring che spieghi che cosa enuncia.

Per aggiungerlo a Mathlib, trova il file più basso in cui ha senso, secondo la Sezione 5.6. Il lemma `sq_nonneg` si trova in `Mathlib.Algebra.Order.Ring.Unbundled.Basic`, quindi un file nelle sue vicinanze è il posto giusto. Un file così basso non importa `nlinarith`. Quindi la dimostrazione lì deve usare i lemmi stessi, e i revisori chiederanno anche se il fatto merita di essere un lemma. Per un fatto così speciale, la risposta è spesso no, e la dimostrazione resta nel tuo progetto. L'@exr:srch-missing-style ti chiede di scrivere per esteso un lemma di questo tipo.

::: check chk:srch-missing
1. Perché il lemma è enunciato con `[CommRing α]` e non con `[Ring α]`? La legge commutativa è necessaria per l'identità?
2. Dai un nome secondo le convenzioni al fatto $0 < x^2 + 1$ e verifica se Mathlib lo contiene.
3. Perché un lemma in un file basso di Mathlib deve essere dimostrato senza `nlinarith`?
:::
