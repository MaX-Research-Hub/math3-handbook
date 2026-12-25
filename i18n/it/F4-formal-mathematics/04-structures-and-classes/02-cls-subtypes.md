---
title: Sottotipi e dati incapsulati
source: content/F4-formal-mathematics/04-structures-and-classes/02-cls-subtypes.md
source_hash: "4ecc848a"
translator: agent
reviewed_by: ""
---

Una struttura può contenere un valore e una dimostrazione su di esso. Questo caso è così comune che Lean ha una notazione per esso, il sottotipo. Mathlib usa la stessa idea su scala più ampia: un'applicazione lineare è una struttura che contiene una funzione e le dimostrazioni che la funzione è lineare.

## Sottotipi

Per un tipo `α` e un predicato `p : α → Prop`, il tipo `{x : α // p x}` ha come valori le coppie di un `x : α` e una dimostrazione di `p x`.

::: definition def:cls-subtype (Sottotipo)
Il **sottotipo** `{x : α // p x}` è la struttura `Subtype p`, con due campi: `val : α` e `property : p val`. Un valore si scrive `⟨a, h⟩`, dove `h : p a`.
:::

```lean
#check ({n : ℕ // n.Prime})
def F4.seven : {n : ℕ // n.Prime} := ⟨7, by norm_num⟩
#check F4.seven.val
#check F4.seven.property
#eval F4.seven.val
```

```text
{ n // Nat.Prime n } : Type
↑F4.seven : ℕ
F4.seven.property : Nat.Prime ↑F4.seven
7
```

Lean mostra `F4.seven.val` come `↑F4.seven`. La freccia è una coercione: dove serve un numero naturale, Lean applica `val` a un valore del sottotipo, e la freccia verso l'alto segna il punto (Sezione 4.6). Un sottotipo non è un sottoinsieme. Un sottoinsieme `{n | n.Prime}` è un predicato su `ℕ`, un termine di tipo `Set ℕ`, e i suoi elementi sono numeri naturali. Il sottotipo è un nuovo tipo, e i suoi elementi sono coppie. Mathlib usa entrambi, e trasforma un insieme in un tipo quando serve: per `S : Set α`, il tipo `↥S` è `{x : α // x ∈ S}`.

Alcuni tipi di Mathlib sono sottotipi. I naturali positivi sono uno di essi:

```lean
#print PNat
```

```text
def PNat : Type :=
{ n // 0 < n }
```

Una funzione su un sottotipo deve dare una dimostrazione insieme al valore. La somma di due numeri pari è pari, e la dimostrazione va nel risultato:

```lean
def F4.addEven (m n : {k : ℕ // Even k}) : {k : ℕ // Even k} :=
  ⟨m.val + n.val, m.property.add n.property⟩
#eval (F4.addEven ⟨4, by decide⟩ ⟨6, by decide⟩).val
```

```text
10
```

## Incapsulato e non incapsulato

Un'applicazione lineare da $V$ a $W$ è una funzione con due proprietà. Mathlib può esprimerlo in due modi. Nella forma non incapsulata, l'applicazione è una funzione `f : V → W`, e un'ipotesi separata `hf : IsLinearMap ℝ f` contiene le due proprietà. Nella forma incapsulata, l'applicazione è un singolo valore della struttura `V →ₗ[ℝ] W`, che contiene la funzione e le due dimostrazioni.

::: definition def:cls-bundled (Incapsulato e non incapsulato) {lean="none: a design of definitions, not a declaration"}
Una nozione è **incapsulata** quando una struttura contiene i dati e le dimostrazioni delle sue proprietà, e non incapsulata quando il dato è un valore semplice e le proprietà sono ipotesi separate.
:::

```lean
#print LinearMap
```

```text
structure LinearMap.{u_14, u_15, u_16, u_17} {R : Type u_14} {S : Type u_15} [Semiring R] [Semiring S] (σ : R →+* S)
  (M : Type u_16) (M₂ : Type u_17) [AddCommMonoid M] [AddCommMonoid M₂] [Module R M] [Module S M₂] :
  Type (max u_16 u_17)
number of parameters: 11
parents:
  LinearMap.toAddHom : M →ₙ+ M₂
  LinearMap.toMulActionHom : M →ₑ[⇑σ] M₂
fields:
  AddHom.toFun : M → M₂
  AddHom.map_add' : ∀ (x y : M), self.toFun (x + y) = self.toFun x + self.toFun y
  MulActionHom.map_smul' : ∀ (m : R) (x : M), self.toFun (m • x) = σ m • self.toFun x
constructor:
  LinearMap.mk.{u_14, u_15, u_16, u_17} {R : Type u_14} {S : Type u_15} [Semiring R] [Semiring S] {σ : R →+* S}
    {M : Type u_16} {M₂ : Type u_17} [AddCommMonoid M] [AddCommMonoid M₂] [Module R M] [Module S M₂]
    (toAddHom : M →ₙ+ M₂) (map_smul' : ∀ (m : R) (x : M), toAddHom.toFun (m • x) = σ m • toAddHom.toFun x) : M →ₛₗ[σ] M₂
field notation resolution order:
  LinearMap, AddHom, MulActionHom
```

La struttura è più generale di quanto A1 richieda. Ha un'applicazione di anelli `σ` dagli scalari di `M` agli scalari di `M₂`, e `V →ₗ[ℝ] W` è il caso in cui `σ` è l'identità di `ℝ`. I tre campi sono ciò che A1 chiede di un'applicazione lineare: una funzione e le due regole. La @fig:cls-bundled mette le due forme a confronto.

::: figure fig:cls-bundled {fig=f4-cls-bundled width=0.95}
Un'applicazione lineare in due forme. Non incapsulata, una funzione e un'ipotesi su di essa sono due valori separati. Incapsulata, un singolo valore di `V →ₗ[ℝ] W` contiene la funzione e le due dimostrazioni, e Lean lo trasforma in una funzione quando lo applichi.
:::

Mathlib incapsula le applicazioni che compone spesso: applicazioni lineari, applicazioni di anelli, applicazioni continue e gli isomorfismi tra loro. Allora `f.comp g` e `f + g` sono di nuovo applicazioni incapsulate, con le dimostrazioni date una volta sola nella libreria. Un lemma che prende `f : V →ₗ[ℝ] W` richiede un argomento dove la forma non incapsulata ne richiede due. Il costo è che ogni nuovo tipo di applicazione richiede una nuova struttura, e i lemmi devono passare da una all'altra. Le proprietà che non riguardano la composizione, come `Continuous f` o `Injective f`, restano non incapsulate. L'@exr:cls-bundled confronta le due forme su una somma di applicazioni lineari.

::: check chk:cls-subtypes
1. Qual è il tipo di `F4.seven` e qual è il tipo di `F4.seven.val`?
2. `{n : ℕ // n.Prime}` è un termine di `Set ℕ`? Qual è la differenza rispetto a `{n : ℕ | n.Prime}`?
3. Perché `F4.addEven` non può restituire solo `m.val + n.val`?
:::
