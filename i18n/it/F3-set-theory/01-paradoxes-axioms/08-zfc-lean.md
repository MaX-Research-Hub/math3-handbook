---
title: Gli assiomi in Lean
source: content/F3-set-theory/01-paradoxes-axioms/08-zfc-lean.md
source_hash: "91a46f93"
translator: agent
reviewed_by: ""
---

Mathlib ha un tipo `ZFSet` i cui elementi si comportano come gli insiemi di ZFC. Questa sezione mostra gli assiomi di questo capitolo come fatti su `ZFSet`. Come in F1, Sezione 10.9, puoi leggerla senza eseguire Lean, e il testo spiega ogni riga. Tutti i listati sono stati verificati con Lean 4 e Mathlib.

## Il tipo ZFSet

In Lean ogni oggetto ha un tipo, e un insieme nel senso di `Set α` è un insieme di oggetti di un tipo `α`. Un tale insieme non può contenere sé stesso, poiché i suoi elementi e l'insieme hanno tipi diversi. Questa è la via d'uscita di Russell della Sezione 1.1. Per studiare gli insiemi di Zermelo, Mathlib costruisce un tipo `ZFSet` i cui oggetti sono insiemi di oggetti dello stesso tipo, con una relazione di appartenenza `x ∈ y` tra essi. Il Capitolo 11 mostra come `ZFSet` sia costruito a partire da alberi. Qui usiamo solo i suoi assiomi, che Mathlib dimostra come teoremi.

```lean
example (x y : ZFSet) (h : ∀ z : ZFSet, z ∈ x ↔ z ∈ y) : x = y :=
  ZFSet.ext h

example (x : ZFSet) : x ∉ (∅ : ZFSet) :=
  ZFSet.notMem_empty x
```

Il primo elenco è l'assioma di estensionalità: dall'ipotesi `h`, che dice che `x` e `y` hanno gli stessi elementi, il teorema `ZFSet.ext` dà `x = y`. Il secondo dice che l'insieme vuoto `∅` di `ZFSet` non ha elementi. La parola `example` enuncia un fatto e lo dimostra senza dargli un nome, e il termine dopo `:=` è la dimostrazione.

## Gli assiomi che danno insiemi

```lean
example (a b z : ZFSet) : z ∈ ({a, b} : ZFSet) ↔ z = a ∨ z = b :=
  ZFSet.mem_pair

example (A y : ZFSet) : y ∈ A.sUnion ↔ ∃ z ∈ A, y ∈ z :=
  ZFSet.mem_sUnion

example (A y : ZFSet) : y ∈ A.powerset ↔ y ⊆ A :=
  ZFSet.mem_powerset

example (A y : ZFSet) (p : ZFSet → Prop) : y ∈ ZFSet.sep p A ↔ y ∈ A ∧ p y :=
  ZFSet.mem_sep
```

Ogni riga ha la forma «$y$ appartiene al nuovo insieme se e solo se vale una condizione», che è la forma forte di un assioma delle Sezioni 1.3 e 1.4. La coppia `{a, b}` ha per elementi `a` e `b`. L'unione `A.sUnion`, scritta $\bigcup A$ nel testo, ha gli elementi degli elementi di `A`. L'insieme delle parti `A.powerset` ha i sottoinsiemi di `A`. L'insieme `ZFSet.sep p A` è $\{y \in A : p(y)\}$. Qui `p` è una qualsiasi proprietà di insiemi, di tipo `ZFSet → Prop`, e non solo una formula della Sezione 1.2. Lean può quantificare sulle proprietà, per cui un solo teorema `ZFSet.mem_sep` prende il posto dell'intero schema di separazione.

Il rimpiazzamento ha la stessa forma. Per una funzione `f` da insiemi a insiemi, `ZFSet.image f A` è l'insieme $f[A]$, e `ZFSet.mem_image` dice che `y ∈ ZFSet.image f A` se e solo se `f z = y` per qualche `z ∈ A`. Mathlib richiede che `f` sia definibile, nel senso di un'istanza di classe `ZFSet.Definable₁ f`. Per le funzioni di questo libro Lean trova da solo questa istanza, come in `ZFSet.image (fun x => ({x} : ZFSet)) A`.

## Infinito e fondazione

```lean
example : (∅ : ZFSet) ∈ ZFSet.omega :=
  ZFSet.omega_zero

example (n : ZFSet) (h : n ∈ ZFSet.omega) : insert n n ∈ ZFSet.omega :=
  ZFSet.omega_succ h

example (x : ZFSet) (h : x ≠ ∅) : ∃ y ∈ x, x ∩ y = ∅ :=
  ZFSet.regularity x h

example (x : ZFSet) : x ∉ x :=
  ZFSet.mem_irrefl x
```

L'insieme `ZFSet.omega` è $\omega$. Le prime due righe dicono che è induttivo: contiene `∅`, e con ogni `n` contiene `insert n n`, che è $n \cup \{n\} = S(n)$. La terza riga è l'assioma di fondazione nella forma della @def:zfc-foundation: ogni `x` non vuoto ha un elemento `y` con $x \cap y = \emptyset$. L'ultima riga è il punto 1 del @thm:zfc-no-self-member.

## Il ragionamento di Russell

La dimostrazione della contraddizione di Russell nella Sezione 1.1 usa solo la logica di una relazione. Possiamo quindi enunciarla per una qualsiasi relazione `mem` su un qualsiasi tipo `α`, e dimostrarla con due casi.

```lean
theorem no_russell_set {α : Type} (mem : α → α → Prop) :
    ¬ ∃ r, ∀ x, mem x r ↔ ¬ mem x x := by
  rintro ⟨r, hr⟩
  by_cases hrr : mem r r
  · exact (hr r).mp hrr hrr
  · exact hrr ((hr r).mpr hrr)

theorem no_universal_set (U : ZFSet) : ∃ x, x ∉ U := by
  let r := ZFSet.sep (fun x => x ∉ x) U
  refine ⟨r, fun hU => ?_⟩
  by_cases h : r ∈ r
  · exact (ZFSet.mem_sep.mp h).2 h
  · exact h (ZFSet.mem_sep.mpr ⟨hU, h⟩)
```

In `no_russell_set`, la riga `rintro ⟨r, hr⟩` prende un `r` e il fatto `hr`, che dice che vale `mem x r` se e solo se non vale `mem x x`, per ogni `x`. I due casi sono i due casi della @fig:zfc-russell. Se `mem r r`, allora `(hr r).mp` lo trasforma in `¬ mem r r`, che applicato a `hrr` dà una contraddizione. Se non lo è, allora `(hr r).mpr` dà `mem r r`.

Il teorema `no_universal_set` è il @thm:zfc-no-universal-set. L'insieme `r` è $\{x \in U : x \notin x\}$, e l'obiettivo dopo `refine` è di trarre una contraddizione da `hU : r ∈ U`. Se `r ∈ r`, allora `ZFSet.mem_sep` dice che `r ∉ r`. Se `r ∉ r`, allora `r` sta in `U` e soddisfa $x \notin x$, quindi `ZFSet.mem_sep` lo mette in `r`. Mathlib ha anche le classi, come il tipo `ZFClass`, e dimostra che la classe di tutti gli insiemi non è un elemento di sé stessa come `ZFClass.univ_notCMem_univ`.

::: check chk:zfc-lean
1. Quale teorema di questa sezione è lo schema di separazione, e perché in Lean basta un solo teorema?
2. In `ZFSet.omega_succ`, che cosa rappresenta `insert n n` nella notazione della Sezione 1.5?
3. In `no_universal_set`, quale ipotesi usa il secondo caso per mostrare `r ∈ r`?
:::
