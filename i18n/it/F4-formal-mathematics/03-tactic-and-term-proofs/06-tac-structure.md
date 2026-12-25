---
title: Dimostrazioni strutturate
source: content/F4-formal-mathematics/03-tactic-and-term-proofs/06-tac-structure.md
source_hash: "260fa6fe"
translator: agent
reviewed_by: ""
---

Una dimostrazione di dieci righe si può leggere come un elenco. Una dimostrazione di cinquanta righe ha bisogno di una struttura: il lettore deve vedere quali fatti si dimostrano, in quale ordine e dove finisce ogni caso. Lean ha strumenti per questo, e sono gli stessi strumenti che si usano in una dimostrazione su carta: passaggi con nome, una riduzione dell'obiettivo e i casi.

## Passaggi con nome: have e suffices

La tattica `have h : A := by tac` dimostra il fatto `A` e lo aggiunge al contesto con il nome `h`. Questo è il passaggio «prima mostriamo $A$» di una dimostrazione su carta. La tattica `suffices h : A by tac` va nella direzione opposta: dice che `A` basta, e il blocco `tac` dimostra l'obiettivo da `h : A`. Dopo, l'obiettivo è `A`.

```lean
example (n : ℕ) (h : 3 ≤ n) : 9 ≤ n ^ 2 := by
  suffices h' : 3 * 3 ≤ n * n by
    rw [sq]
    exact h'
  exact Nat.mul_le_mul h h
```

Il primo blocco mostra che $3 \cdot 3 \le n \cdot n$ basta, poiché $n^2 = n \cdot n$ e $3 \cdot 3$ dà $9$. L'ultima riga dimostra l'obiettivo ridotto moltiplicando le due disuguaglianze. Su carta questo corrisponde a «basta dimostrare che $9 \le n \cdot n$, e ciò segue da $3 \le n$». Usa `suffices` quando la riduzione dell'obiettivo è l'idea della dimostrazione, e `have` quando lo è un fatto.

Entrambe le tattiche costruiscono lo stesso tipo di termine: una dimostrazione di `A` e una dimostrazione dell'obiettivo in cui `h` è il nome di quella dimostrazione. Differiscono nell'ordine in cui si scrivono le due parti.

## Molti obiettivi insieme

Gli obiettivi prodotti da una tattica spesso richiedono la stessa dimostrazione. Due strumenti evitano la ripetizione. `all_goals tac` esegue `tac` su ogni obiettivo. Il combinatore `t <;> s` esegue `t` e poi `s` su ogni obiettivo che `t` ha prodotto.

```lean
example (p q r : Prop) (hp : p) (hq : q) (hr : r) : (p ∧ q) ∧ r := by
  refine ⟨⟨?_, ?_⟩, ?_⟩
  all_goals assumption
example (p q r : Prop) (hp : p) (hq : q) (hr : r) : (p ∧ q) ∧ r := by
  refine ⟨⟨?_, ?_⟩, ?_⟩ <;> assumption
```

Dopo il `refine` ci sono tre obiettivi, che Lean nomina secondo la tattica che li ha prodotti:

```text
case refine_1
p q r : Prop
hp : p
hq : q
hr : r
⊢ p

case refine_2
p q r : Prop
hp : p
hq : q
hr : r
⊢ q

case refine_3
p q r : Prop
hp : p
hq : q
hr : r
⊢ r
```

La tattica `assumption` chiude un obiettivo con un'ipotesi dello stesso tipo, quindi chiude tutti e tre gli obiettivi. La tattica `any_goals tac` è come `all_goals`, ma riesce quando `tac` funziona su almeno un obiettivo. Usa questi strumenti quando gli obiettivi sono simili. Quando ogni obiettivo richiede una propria dimostrazione, un punto di focus per ogni obiettivo è più chiaro.

## Casi con nome

La tattica `case name => tac` si concentra sull'obiettivo con nome `name`, ovunque si trovi nell'elenco. Con `induction` e `cases`, i nomi sono quelli dei costruttori:

```lean
example (n : ℕ) : 0 + n = n := by
  induction n
  case zero => rfl
  case succ k ih => rw [Nat.add_succ, ih]
```

La riga `case succ k ih =>` nomina anche le variabili del caso: la `k` di `k + 1` e l'ipotesi di induzione `ih : 0 + k = k`. Senza nomi, Lean assegna nomi che non si possono usare nella dimostrazione, mostrati con una croce (†) nell'infoview. La forma `induction n with` con le righe `| zero => ...` e `| succ k ih => ...`, come nella @sec:tac-basic, fa la stessa cosa.

## L'albero degli obiettivi

Una dimostrazione per induzione produce un albero: l'obiettivo alla radice e, sotto di esso, gli obiettivi che ogni tattica lascia. Ecco la formula $2 \sum_{i=0}^{n} i = n(n+1)$ del Capitolo 7 di F1:

```lean
theorem F4.sum_id (n : ℕ) : 2 * ∑ i ∈ Finset.range (n + 1), i = n * (n + 1) := by
  induction n with
  | zero => simp
  | succ k ih =>
    rw [Finset.sum_range_succ, mul_add, ih]
    ring
```

La @fig:tac-goal-tree mostra gli obiettivi. Nel caso `succ`, `Finset.sum_range_succ` estrae l'ultimo termine dalla somma, `mul_add` distribuisce il fattore $2$ sulle due parti e `ih` sostituisce $2 \sum_{i=0}^{k} i$ con $k(k + 1)$. L'obiettivo che resta è un'identità tra polinomi e `ring` la dimostra.

::: figure fig:tac-goal-tree {fig=f4-tac-goal-tree width=1.0}
Gli obiettivi della dimostrazione di `F4.sum_id`, con `Finset.range` scritto come `range`. La tattica `induction` suddivide l'obiettivo nei casi `zero` e `succ`, e il caso `succ` ha l'ipotesi `ih`. Ogni cammino termina in una casella senza obiettivi. Il testo della dimostrazione elenca le tattiche di questo albero nell'ordine di una visita da sinistra a destra.
:::

## Una dimostrazione più lunga

Ecco il lemma di F1 che è il primo passo della dimostrazione che $\sqrt 2$ è irrazionale: se $n^2$ è pari, allora $n$ è pari.

```lean
theorem F4.even_of_sq_even (n : ℤ) (h : Even (n ^ 2)) : Even n := by
  by_contra hn
  have hodd : Odd n := Int.not_even_iff_odd.mp hn
  obtain ⟨k, rfl⟩ := hodd
  have hsq : ¬Even ((2 * k + 1) ^ 2) := by
    rw [Int.not_even_iff_odd]
    exact ⟨2 * k ^ 2 + 2 * k, by ring⟩
  exact hsq h
```

La dimostrazione ha la stessa forma di una dimostrazione su carta. Supponi che $n$ non sia pari. Allora $n$ è dispari, quindi $n = 2k + 1$. Il pattern `rfl` in `obtain` sostituisce $2k + 1$ al posto di $n$ ovunque, così `h` diventa un enunciato su $(2k + 1)^2$. Poi $(2k + 1)^2 = 2(2k^2 + 2k) + 1$ è dispari, quindi non è pari. Questo contraddice `h`.

Ogni `have` enuncia un fatto con il suo nome e il suo tipo, così un lettore può seguire la dimostrazione senza infoview. La dimostrazione di `hsq` è rientrata sotto di esso e il lettore può saltarla.

## Regole di disposizione

Mathlib mantiene uno stile per le dimostrazioni e le sue regole rendono una dimostrazione lunga più facile da leggere:

- Una tattica per riga, tranne tattiche brevi unite con `<;>` o `;`.
- Un punto di focus `·` per ogni obiettivo quando una tattica produce più obiettivi, con la dimostrazione di ogni obiettivo rientrata sotto il suo punto.
- Un nome per ogni ipotesi che la dimostrazione usa in seguito, dato nel punto in cui appare: in `intro`, `obtain`, `case` o `have`.
- Un `have` con il suo tipo per ogni fatto che il lettore deve conoscere, e `suffices` quando una riduzione dell'obiettivo è l'idea della dimostrazione.
- Nessun `show_term` o `exact?` lasciato in una dimostrazione conclusa.

::: check chk:tac-structure
1. Riscrivi la dimostrazione con `suffices` qui sopra usando `have` al posto di `suffices`.
2. Qual è la differenza tra `constructor <;> assumption` e `constructor; assumption`?
3. Nella dimostrazione di `F4.even_of_sq_even`, cos'è `h` dopo `obtain ⟨k, rfl⟩ := hodd`?
:::
