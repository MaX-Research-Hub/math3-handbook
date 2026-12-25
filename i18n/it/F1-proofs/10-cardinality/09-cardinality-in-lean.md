---
title: Cardinalità in Lean
source: content/F1-proofs/10-cardinality/09-cardinality-in-lean.md
source_hash: "e602322f"
translator: agent
reviewed_by: ""
---

Questa sezione mostra come Lean e Mathlib enunciano i risultati di questo capitolo. Come nella @sec:functions-in-lean, puoi leggerla senza eseguire Lean, e il testo spiega ogni riga. Tutti i listati sono stati verificati con Lean 4 e Mathlib.

## Le biiezioni come dati

Mathlib scrive una biiezione tra due tipi `α` e `β` come un'equivalenza, di tipo `α ≃ β`. Un'equivalenza è un pacchetto di quattro cose: una funzione `toFun` da `α` a `β`, una funzione `invFun` inversa, e le dimostrazioni `left_inv` e `right_inv` che le due funzioni sono inverse a vicenda. Questa è la forma del @thm:bijective-iff-inverse più utile in pratica: per dimostrare che due insiemi sono equinumerosi, si dà una funzione e la sua inversa, e si verificano due uguaglianze.

Ecco la biiezione dell'@ex:card-even-numbers. In Lean i numeri pari formano il sottotipo `{n : ℕ // Even n}`, i cui elementi sono coppie di un numero e di una dimostrazione che è pari.

```lean
def evenEquiv : ℕ ≃ {n : ℕ // Even n} where
  toFun n := ⟨2 * n, even_two_mul n⟩
  invFun m := m.1 / 2
  left_inv n := by
    show 2 * n / 2 = n
    omega
  right_inv m := by
    obtain ⟨k, hk⟩ := m.2
    ext
    show 2 * (m.1 / 2) = m.1
    omega

#eval (evenEquiv 7).1                    -- 14
#eval evenEquiv.symm ⟨10, by decide⟩     -- 5
```

La funzione `toFun` manda `n` nella coppia di `2 * n` e della dimostrazione Mathlib `even_two_mul n` che $2n$ è pari. L'inversa `invFun` prende il numero `m.1` della coppia `m` e lo dimezza. La dimostrazione `left_inv` dice $2n / 2 = n$, e la tattica `omega` della @sec:functions-in-lean la dimostra, poiché conosce la divisione per 2 dei numeri naturali. La dimostrazione `right_inv` deve mostrare che dimezzare e raddoppiare un numero pari $m$ restituisce $m$. La riga `obtain ⟨k, hk⟩ := m.2` scompone la dimostrazione che $m$ è pari in un $k$ con `hk : m.1 = k + k`. La riga `ext` riduce l'uguaglianza delle coppie all'uguaglianza dei loro numeri, e `omega` conclude con `hk`. Il nome `evenEquiv.symm` è l'equivalenza inversa.

Mathlib ha molte equivalenze pronte all'uso. Per esempio `Equiv.intEquivNat : ℤ ≃ ℕ` è una biiezione tra gli interi e i naturali, come nell'@ex:card-integers.

## Il principio dei cassetti

Per i tipi finiti, Mathlib ha il numero di elementi `Fintype.card α`, e `Fin n` è il tipo $\{0, 1, \dots, n - 1\}$ di $n$ elementi. Il principio dei cassetti (@cor:card-pigeonhole) è il lemma `Fintype.exists_ne_map_eq_of_card_lt`:

```lean
example (f : Fin 5 → Fin 4) : ∃ x y, x ≠ y ∧ f x = f y :=
  Fintype.exists_ne_map_eq_of_card_lt f (by simp)
```

Il lemma richiede l'ipotesi `Fintype.card (Fin 4) < Fintype.card (Fin 5)`. La tattica `simp` riscrive entrambi i membri in 4 e 5 con il lemma `Fintype.card_fin`, e verifica $4 < 5$.

## Insiemi numerabili

`Countable α`, in Mathlib, dice che esiste una funzione iniettiva da `α` a `ℕ`, che è la forma 2 della @prop:countable-iff-injection. Per un insieme `s : Set α` l'enunciato è `s.Countable`. Mathlib conosce molti tipi numerabili, e Lean trova da solo la dimostrazione che $\mathbb{Q}$ è numerabile (@thm:rationals-countable):

```lean
example : Countable ℚ := inferInstance

example : Countable (ℕ × ℕ) := by
  rw [countable_iff_exists_injective]
  exact ⟨Nat.pairEquiv, Nat.pairEquiv.injective⟩

example {α : Type} (A B : Set α) (hA : A.Countable) (hB : B.Countable) :
    (A ∪ B).Countable :=
  hA.union hB
```

La parola `inferInstance` chiede a Lean di cercare il fatto nel suo elenco di fatti noti sui tipi. La seconda dimostrazione segue la @prop:card-pairing: `countable_iff_exists_injective` trasforma l'obiettivo in «esiste una funzione iniettiva in `ℕ`», e l'accoppiamento `Nat.pairEquiv : ℕ × ℕ ≃ ℕ` la fornisce. La terza dimostrazione è la @prop:card-union-two, con il lemma `Set.Countable.union`.

L'accoppiamento `Nat.pair` di Mathlib non è l'accoppiamento di Cantor della @sec:countable-sets. Riempie la griglia a cornici quadrate invece che per diagonali: `Nat.pair 3 4` è 19, e `Nat.unpair 100` è `(0, 10)`. Entrambi sono biiezioni, e il lemma `Nat.unpair_pair` dice che `Nat.unpair` annulla `Nat.pair`.

## il ragionamento diagonale e il teorema di Cantor

Una successione di 0 e 1 è una funzione `ℕ → Bool`, con `false` e `true` per 0 e 1, e un elenco di tali successioni è una funzione `f : ℕ → ℕ → Bool`. Ecco il @thm:cantor-diagonal:

```lean
theorem diagonal (f : ℕ → ℕ → Bool) : ¬ Function.Surjective f := by
  intro hf
  obtain ⟨k, hk⟩ := hf (fun n => !f n n)
  have h := congrFun hk k
  simp at h
```

La dimostrazione è quella del testo. Per dimostrare una negazione, `intro hf` suppone che `f` sia suriettiva, e l'obiettivo diventa `False`. La successione `fun n => !f n n` è $d$: il simbolo `!` scambia `true` e `false`, quindi il suo termine $n$ è l'elemento diagonale scambiato $f(n)_n$. Poiché `f` è suriettiva, `obtain` dà un `k` con `hk : f k = fun n => !f n n`. Applicando entrambi i membri a `k`, il lemma `congrFun` dà `h : f k k = !f k k`. Nessun valore booleano è uguale al suo opposto, e `simp` trova questa contraddizione.

Il teorema di Cantor (@thm:cantor-power-set) è in Mathlib come `Function.cantor_surjective`. Ecco una dimostrazione fatta a mano, caso per caso, come nel testo:

```lean
theorem cantor {α : Type} (f : α → Set α) : ¬ Function.Surjective f := by
  intro hf
  obtain ⟨a, ha⟩ := hf {x | x ∉ f x}
  by_cases h : a ∈ f a
  · have h' : a ∉ f a := by
      rw [ha] at h
      exact h
    exact h' h
  · have h' : a ∈ f a := by
      rw [ha]
      exact h
    exact h h'
```

Leggilo riga per riga.

- `obtain ⟨a, ha⟩ := hf {x | x ∉ f x}` dà un elemento $a$ con `ha : f a = {x | x ∉ f x}`, cioè $f(a) = D$.
- `by_cases h : a ∈ f a` suddivide la dimostrazione nei due casi del testo. Ogni caso inizia con un punto.
- Nel primo caso, `rw [ha] at h` trasforma `h : a ∈ f a` in `a ∈ {x | x ∉ f x}`, che significa $a \notin f(a)$. Quindi abbiamo sia $a \in f(a)$ sia $a \notin f(a)$, e `exact h' h` applica la negazione all'enunciato, il che dimostra `False`.
- Nel secondo caso, `h` dice $a \notin f(a)$. Allora `rw [ha]` trasforma l'obiettivo `a ∈ f a` in `a ∈ {x | x ∉ f x}`, che è `h`. Anche qui abbiamo un enunciato e la sua negazione.

Con il lemma di Mathlib la dimostrazione è una riga, e dà il fatto che $\mathcal{P}(\mathbb{N})$ non è numerabile (@cor:card-power-nat-uncountable) con la forma a elenco degli insiemi numerabili:

```lean
example {α : Type} (f : α → Set α) : ¬ Function.Surjective f :=
  Function.cantor_surjective f

example : ¬ Countable (Set ℕ) := by
  intro h
  obtain ⟨f, hf⟩ := (countable_iff_exists_surjective).mp h
  exact Function.cantor_surjective f hf
```

## Il teorema di Schröder-Bernstein

Mathlib dimostra il @thm:schroeder-bernstein come `Function.Embedding.schroeder_bernstein`:

```lean
example {α β : Type} (f : α → β) (g : β → α)
    (hf : Function.Injective f) (hg : Function.Injective g) :
    ∃ h : α → β, Function.Bijective h :=
  Function.Embedding.schroeder_bernstein hf hg
```

La dimostrazione di Mathlib trova l'insieme $C$ come punto fisso di un'applicazione sugli insiemi, non come unione degli insiemi $C_n$. L'insieme e la biiezione sono gli stessi: $f$ su $C$ e l'inversa di $g$ sul resto. Mathlib ha anche i numeri cardinali della @sec:continuum-choice, come tipo `Cardinal`. Lì, il teorema di Cantor è `Cardinal.cantor`, che dice $\kappa < 2^\kappa$ per ogni cardinale $\kappa$.

::: check chk:card-lean
1. In `evenEquiv`, qual è il valore di `evenEquiv.symm ⟨10, by decide⟩`, e quale riga della definizione lo calcola?
2. Nella dimostrazione `diagonal`, qual è il termine `n` della successione `fun n => !f n n`, nella notazione del testo?
3. Quale obiettivo resta dopo `intro hf` nella dimostrazione `cantor`?
:::
