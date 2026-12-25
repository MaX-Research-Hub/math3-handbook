---
title: Applicazioni lineari
source: content/F4-formal-mathematics/09-formalizing-linear-maps/02-fla-maps.md
source_hash: "0eed9b28"
translator: agent
reviewed_by: ""
---

A1 definisce un'applicazione lineare nella @def:linear-map: un'applicazione $T \colon V \to W$ con $T(\mathbf{u} + \mathbf{v}) = T\mathbf{u} + T\mathbf{v}$ e $T(c\mathbf{v}) = cT\mathbf{v}$. Mathlib ha le applicazioni lineari, ma prima costruiamo la nostra, come il Capitolo 4 ha costruito le strutture. Questo mostra le scelte di progettazione che la libreria ha fatto per noi. Poi dimostriamo che le nostre applicazioni e quelle di Mathlib sono le stesse.

## Una struttura nostra

Un'applicazione lineare è una funzione insieme a due dimostrazioni. Una struttura contiene le tre parti.

::: definition def:fla-linmap (Applicazione lineare, versione nostra) {lean="none: the structure LinMap of this chapter, below"}
Per un campo `K` e spazi vettoriali `V` e `W` su `K`, un termine di `LinMap K V W` contiene una funzione `toFun : V → W` e le dimostrazioni delle due leggi `map_add` e `map_smul`. Formalizza la @def:linear-map.
:::

```lean
variable {K V W U : Type*} [Field K] [AddCommGroup V] [Module K V]
  [AddCommGroup W] [Module K W] [AddCommGroup U] [Module K U]

namespace F4

structure LinMap (K V W : Type*) [Field K] [AddCommGroup V] [Module K V]
    [AddCommGroup W] [Module K W] where
  toFun : V → W
  map_add : ∀ u v, toFun (u + v) = toFun u + toFun v
  map_smul : ∀ (c : K) (v : V), toFun (c • v) = c • toFun v

namespace LinMap

instance : CoeFun (LinMap K V W) (fun _ => V → W) := ⟨LinMap.toFun⟩
```

L'istanza di `CoeFun` ci permette di scrivere `T v` per `T.toFun v`, come spiegato nella Sezione 4.6. Il campo `K` è un argomento esplicito di `LinMap`, poiché Lean non può ricavarlo da `V` e `W`: lo stesso gruppo `V` può essere uno spazio vettoriale su diversi campi.

Due applicazioni lineari con gli stessi valori sono uguali. Le dimostrazioni fanno parte della struttura, ma due dimostrazioni di una stessa proposizione sono uguali per irrilevanza delle dimostrazioni, quindi solo le funzioni contano. L'attributo `@[ext]` rende questo lemma disponibile alla tattica `ext`.

```lean
@[ext] theorem ext {S T : LinMap K V W} (h : ∀ v, S v = T v) : S = T := by
  cases S
  cases T
  congr
  funext v
  exact h v
```

Dopo `cases`, l'obiettivo è un'equazione tra due strutture costruite con `LinMap.mk`. La tattica `congr` la riduce all'equazione delle funzioni, e chiude da sé le equazioni delle dimostrazioni.

## Identità, composizione e le prime regole

L'identità è lineare, e così anche una composizione. Questa è la @prop:composition-linear. In Lean la dimostrazione è una definizione: costruiamo l'applicazione composta, e le due dimostrazioni in essa sono la dimostrazione di A1.

```lean
def id : LinMap K V V where
  toFun v := v
  map_add _ _ := rfl
  map_smul _ _ := rfl

def comp (S : LinMap K W U) (T : LinMap K V W) : LinMap K V U where
  toFun v := S (T v)
  map_add u v := by rw [T.map_add, S.map_add]
  map_smul c v := by rw [T.map_smul, S.map_smul]
```

La prima parte della @prop:linear-map-rules dice che $T\mathbf{0} = \mathbf{0}$ e $T(-\mathbf{v}) = -T\mathbf{v}$. A1 dimostra entrambe dalla legge sugli scalari, con $c = 0$ e $c = -1$. Le dimostrazioni in Lean fanno lo stesso.

```lean
theorem map_zero (T : LinMap K V W) : T 0 = 0 := by
  have h := T.map_smul 0 0
  rwa [zero_smul, zero_smul] at h

theorem map_neg (T : LinMap K V W) (v : V) : T (-v) = -T v := by
  have h := T.map_smul (-1) v
  rwa [neg_one_smul, neg_one_smul] at h

theorem map_sub (T : LinMap K V W) (u v : V) : T (u - v) = T u - T v := by
  rw [sub_eq_add_neg, T.map_add, T.map_neg, ← sub_eq_add_neg]
```

In `map_zero`, l'ipotesi `h` è `T (0 • 0) = 0 • T 0`. Il primo `zero_smul` trasforma `0 • 0` in `0` a sinistra, e il secondo trasforma `0 • T 0` in `0` a destra. Allora `h` è l'obiettivo, e `rwa` lo chiude. La regola per le combinazioni lineari, ultima parte della @prop:linear-map-rules, è l'@exr:fla-linear-map-rules.

## Le applicazioni lineari di Mathlib

Mathlib scrive il tipo delle applicazioni lineari come `V →ₗ[K] W`. È anch'essa una struttura, con le stesse tre parti. Il comando `#print LinearMap` elenca i suoi campi; ecco quali sono, così come li stampa Lean.

```text
fields:
  AddHom.toFun : M → M₂
  AddHom.map_add' : ∀ (x y : M), self.toFun (x + y) = self.toFun x + self.toFun y
  MulActionHom.map_smul' : ∀ (m : R) (x : M), self.toFun (m • x) = σ m • self.toFun x
```

Due differenze rispetto a `LinMap` mostrano come è progettata una grande libreria. Primo, `LinearMap` estende strutture più piccole: `AddHom` per le applicazioni che preservano le somme, e `MulActionHom` per le applicazioni che preservano un'azione di uno scalare. I lemmi dimostrati una volta per queste strutture più piccole valgono allora per le applicazioni lineari. Secondo, la legge sugli scalari ha un omomorfismo di anelli `σ`: dice che $T(m\mathbf{x}) = \sigma(m)\,T\mathbf{x}$. Queste applicazioni si dicono semilineari, e la coniugazione complessa è l'esempio principale. La notazione `V →ₗ[K] W` è il caso in cui `σ` è l'identità di `K`, quindi `σ m` è `m`.

## Le due sono la stessa cosa

Le applicazioni dei due tipi si corrispondono. In un verso inseriamo i campi di una `LinMap` in una `LinearMap`. Nell'altro verso li estraiamo. Poiché `σ m` si riduce a `m` per calcolo, la dimostrazione `T.map_smul` si adatta al campo `map_smul'` senza modifiche.

```lean
def toLinearMap (T : LinMap K V W) : V →ₗ[K] W where
  toFun := T
  map_add' := T.map_add
  map_smul' := T.map_smul

def ofLinearMap (T : V →ₗ[K] W) : LinMap K V W where
  toFun := T
  map_add := T.map_add
  map_smul := T.map_smul

def equivLinearMap : LinMap K V W ≃ (V →ₗ[K] W) where
  toFun := toLinearMap
  invFun := ofLinearMap
  left_inv _ := rfl
  right_inv _ := rfl
```

Le due dimostrazioni `rfl` dicono che un viaggio di andata e ritorno restituisce la stessa struttura, per calcolo. La @fig:fla-two-definitions mostra le due strutture e l'`Equiv` tra loro. L'`Equiv` preserva anche le operazioni. La composizione di `LinMap` va nella composizione `∘ₗ` di Mathlib, e di nuovo la dimostrazione è `rfl`.

::: figure fig:fla-two-definitions {fig=f4-fla-two-definitions width=1.0}
A sinistra: la struttura `LinMap K V W` di questa sezione, con i suoi tre campi. A destra: la struttura `V →ₗ[K] W` di Mathlib, con gli stessi tre campi, di cui due provengono dalle strutture genitrici `AddHom` e `MulActionHom`. Le frecce `toLinearMap` e `ofLinearMap` spostano i campi da una parte all'altra, e formano l'`Equiv` denominato `equivLinearMap`.
:::

```lean
example (S : LinMap K W U) (T : LinMap K V W) :
    (S.comp T).toLinearMap = S.toLinearMap ∘ₗ T.toLinearMap := rfl

end LinMap

end F4
```

## Quale usare

D'ora in poi, il file lavora con `V →ₗ[K] W`. L'`Equiv` mostra che non si perde nulla: ogni enunciato su `LinMap` può passare a `→ₗ[K]` e ritorno. In cambio, Mathlib dà a ogni `T : V →ₗ[K] W` i lemmi `map_zero`, `map_neg`, `map_sub`, `map_sum` e molti altri, e la tattica `simp` li conosce. Questo è il percorso abituale di una formalizzazione. Costruisci una nozione una volta a mano per vedere di che cosa ha bisogno, dimostra che coincide con la libreria, e poi usa la libreria.

::: check chk:fla-maps
1. Perché il tipo `LinMap K V W` nomina il campo `K`? Da' un esempio di un gruppo che è uno spazio vettoriale su due campi diversi.
2. In `ext`, perché non serve nessuna ipotesi sui campi `map_add` e `map_smul`?
3. Che cos'è `σ` in `V →ₗ[K] W`, e a che cosa si riduce `σ m`?
:::
