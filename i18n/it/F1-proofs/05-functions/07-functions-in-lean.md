---
title: Funzioni in Lean
source: content/F1-proofs/05-functions/07-functions-in-lean.md
source_hash: "da68ac8e"
translator: agent
reviewed_by: ""
---

Questa sezione mostra come l'assistente di dimostrazione Lean, con la sua libreria Mathlib, scrive le idee di questo capitolo. Per leggerla non serve eseguire Lean. Ogni listato è breve e il testo spiega ogni riga. Il Capitolo 12 torna su Lean e scrive dimostrazioni più lunghe.

## Tipi di funzioni

In Lean ogni oggetto ha un tipo, come nella @sec:russell-paradox. I numeri naturali formano il tipo `ℕ` e i numeri reali formano il tipo `ℝ`. Per due tipi `α` e `β`, le funzioni da `α` a `β` formano un nuovo tipo, scritto `α → β`. Quindi una funzione ha un tipo, come lo ha un numero. Lean scrive una regola con la parola `fun` e applica una funzione scrivendole accanto l'argomento, senza parentesi:

```lean
def double : ℕ → ℕ := fun n => 2 * n

#eval double 7          -- 14
#eval (fun n : ℕ => n ^ 2) 7   -- 49
```

La prima riga definisce una funzione `double` da `ℕ` a `ℕ`, la regola $n \mapsto 2n$. La riga `#eval double 7` chiede a Lean di calcolare $\operatorname{double}(7)$. Il testo dopo `--` è un commento per il lettore.

Poiché ogni funzione in Lean ha un tipo `α → β`, ogni funzione ha un dominio e un codominio, come richiede la @def:function. Una funzione di Lean è totale: ha un valore per ogni elemento del suo dominio. Per esempio, Lean definisce la sottrazione su `ℕ` in modo che non esca mai da `ℕ`, e `2 - 5` dà `0`. Questa non è la sottrazione degli interi, e l'@ex:fun-not-functions spiega perché: su $\mathbb{N}$ la regola scolastica $x \mapsto x - 5$ non ha valore in $\mathbb{N}$ in $x = 2$.

La composizione è il simbolo `∘`, con lo stesso ordine della @def:composition: `(g ∘ f) x` è `g (f x)`. La funzione identità è `id`.

## Iniettività e suriettività in Mathlib

Mathlib definisce le proprietà della @sec:injective-surjective quasi parola per parola. In forma semplificata, le definizioni sono:

```lean
def Function.Injective (f : α → β) : Prop :=
  ∀ a₁ a₂, f a₁ = f a₂ → a₁ = a₂

def Function.Surjective (f : α → β) : Prop :=
  ∀ b, ∃ a, f a = b

def Function.Bijective (f : α → β) : Prop :=
  Function.Injective f ∧ Function.Surjective f
```

Il tipo `Prop` è il tipo degli enunciati. Quindi `Function.Injective f` è un enunciato su `f`, e una dimostrazione è una dimostrazione dell'enunciato «per tutti `a₁` e `a₂`, se `f a₁ = f a₂` allora `a₁ = a₂`». I simboli `∀`, `∃`, `→` e `∧` sono il «per ogni», «esiste», «implica» e «e» dei Capitoli 1 e 2.

Ecco una dimostrazione che la funzione `double` è iniettiva:

```lean
example : Function.Injective double := by
  intro a b h
  have h2 : 2 * a = 2 * b := h
  omega
```

La parola `by` avvia una dimostrazione per tattiche. Ogni tattica è un passo e Lean mostra l'obiettivo prima e dopo ogni passo. La tattica `intro a b h` è la prima riga di ogni dimostrazione di iniettività nella @sec:injective-surjective: «siano $a$ e $b$ numeri naturali con $\operatorname{double}(a) = \operatorname{double}(b)$». L'ipotesi `h` dice `double a = double b`. La riga `have` la riformula come `2 * a = 2 * b`, che è il significato di `double`. La tattica `omega` conclude quindi la dimostrazione. È una procedura di decisione per equazioni e disequazioni lineari sugli interi e sui numeri naturali e scopre che $2a = 2b$ impone $a = b$.

## Una composizione di iniezioni

Ora dimostriamo la @prop:comp-injective in Lean. L'enunciato è per tre tipi qualsiasi `α`, `β`, `γ` e per due funzioni qualsiasi `f : α → β` e `g : β → γ`:

```lean
example {α β γ : Type} (f : α → β) (g : β → γ)
    (hf : Function.Injective f) (hg : Function.Injective g) :
    Function.Injective (g ∘ f) := by
  intro a b h      -- h : (g ∘ f) a = (g ∘ f) b
  apply hf         -- goal: f a = f b
  apply hg         -- goal: g (f a) = g (f b)
  exact h
```

Confrontala con la dimostrazione della @prop:comp-injective, riga per riga.

- `intro a b h` dice: siano $a, b \in A$ con $(g \circ f)(a) = (g \circ f)(b)$.
- L'obiettivo è ora `a = b`. L'ipotesi `hf` dice che `f a = f b` implica `a = b`. La tattica `apply hf` la usa all'indietro: per dimostrare `a = b` basta dimostrare `f a = f b`.
- Allo stesso modo `apply hg` riduce l'obiettivo `f a = f b` a `g (f a) = g (f b)`.
- Questo obiettivo è l'ipotesi `h`, poiché `(g ∘ f) a` è `g (f a)` per la definizione di `∘`. La tattica `exact h` chiude la dimostrazione.

La dimostrazione del libro procedeva in avanti, da $g(f(a)) = g(f(b))$ a $f(a) = f(b)$ a $a = b$. La dimostrazione in Lean procede all'indietro, dall'obiettivo $a = b$ fino all'ipotesi. Entrambe le direzioni sono corrette e chi usa Lean spesso lavora all'indietro con `apply`. Mathlib ha questo risultato col nome `Function.Injective.comp`, quindi in pratica la dimostrazione è una riga, `hg.comp hf`. Mathlib ha anche `Function.Surjective.comp` per la @prop:comp-surjective, e l'@exr:fun-lean-surjective-comp ti chiede di scriverne la dimostrazione.

## Immagini, controimmagini e inverse

Per un insieme `S : Set α`, Mathlib scrive l'immagine come `f '' S` e la controimmagine di `T : Set β` come `f ⁻¹' T`. Le virgolette tengono questi simboli distinti dall'applicazione `f x` di una funzione a un elemento. La regola «$a \in f^{-1}(T)$ significa $f(a) \in T$» vale per definizione e Mathlib la chiama `Set.mem_preimage`.

Un'inversa sinistra è l'enunciato `Function.LeftInverse g f`, che dice `∀ x, g (f x) = x`. La prima parte della @prop:left-inverse-injective è il lemma `Function.LeftInverse.injective`. Il @thm:bijective-iff-inverse è `Function.bijective_iff_has_inverse`. Mathlib costruisce anche un'inversa sinistra di una funzione iniettiva, come nella @sec:inverse-functions. Quella costruzione è `Function.invFun` e usa l'assioma della scelta per scegliere gli elementi.

::: check chk:fun-lean
1. Qual è il tipo della funzione `fun n : ℕ => n + 1`? Che cosa stampa `#eval (fun n : ℕ => n + 1) 4`?
2. Scrivi in Lean l'enunciato «la funzione $n \mapsto n + 1$ da $\mathbb{N}$ a $\mathbb{N}$ è iniettiva», con `Function.Injective`.
3. Nella dimostrazione della composizione di iniezioni, qual è l'obiettivo dopo `apply hf`, se si parte dall'obiettivo `a = b`?
:::
