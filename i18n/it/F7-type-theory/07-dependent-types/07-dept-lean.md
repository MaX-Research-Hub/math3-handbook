---
title: Tipi dipendenti in Lean
source: content/F7-type-theory/07-dependent-types/07-dept-lean.md
source_hash: "b07e3ea0"
translator: agent
reviewed_by: ""
---

Lean scrive $\Pi x{:}A.B$ come `(x : A) → B` oppure `∀ x : A, B`, e $\Sigma x{:}A.B$ come `(x : A) × B`, notazione per `Sigma (fun x : A => B)`.

```lean
#check @Vector.append
example : ((n : Nat) → Vector Nat n) = (∀ n : Nat, Vector Nat n) := rfl
example : ((n : Nat) × Fin (n + 1)) = Sigma (fun n : Nat => Fin (n + 1)) := rfl
#check ((n : Nat) ×' n > 2)
#check {n : Nat // n > 2}
```

La prima riga stampa il tipo della funzione della @fig:dept-opening:

```text
@Vector.append : {α : Type u_1} → {n m : Nat} → Vector α n → Vector α m → Vector α (n + m)
```

## Argomenti impliciti

I legatori di `Vector.append` tra graffe sono impliciti: Lean li trova dai tipi dei vettori. È un servizio dell'elaborazione (@def:tac-elaboration), non una modifica della teoria dei tipi: il kernel (@def:tac-proof-kernel) controlla un termine con tutti e cinque gli argomenti.

La @fig:dept-elaboration segue un esempio. Per `Vector.append v w` con `v : Vector Nat 2` e `w : Vector Nat 3`, l'elaboratore crea le metavariabili ${?}\alpha$, ${?}n$ e ${?}m$. Il problema `Vector Nat 2 =?= Vector ?α ?n` dà ${?}\alpha := \mathrm{Nat}$ e ${?}n := 2$, e il secondo vettore dà ${?}m := 3$. Il kernel controlla `@Vector.append Nat 2 3 v w`, dove `@` disattiva i legatori impliciti:

```lean
def v : Vector Nat 2 := #v[1, 2]
def w : Vector Nat 3 := #v[3, 4, 5]
#check Vector.append v w
#check @Vector.append Nat 2 3 v w
example : Vector Nat 5 := Vector.append v w
```

Entrambe le righe `#check` stampano `v.append w : Vector Nat (2 + 3)`. L'ultima riga passa per la regola di conversione, poiché `2 + 3` si calcola in `5`.

::: figure fig:dept-elaboration {fig=f7-dept-elaboration width=1.0}
Elaborazione di `Vector.append v w`: una metavariabile per ogni argomento implicito, unificazione con i tipi di `v` e `w`, e il termine completo passato al kernel, che lo ricontrolla.
:::

Il kernel decide l'uguaglianza definizionale in modo diverso dalla @sec:dept-checking. Riduce entrambi i lati solo finché se ne possono confrontare le teste, espande le definizioni solo quando è necessario, e aggiunge regole come η e irrilevanza delle dimostrazioni.

## Conversione in azione

Un tipo vettore nostro mostra dove la regola di conversione aiuta e dove non aiuta. L'addizione su `Nat` è definita per ricorsione sul secondo argomento, quindi `n + 0` si calcola in `n`, ma `0 + n` non si calcola quando `n` è una variabile.

```lean
namespace Dept
inductive Vec (α : Type) : Nat → Type where
  | nil : Vec α 0
  | cons {n : Nat} : α → Vec α n → Vec α (n + 1)

def Vec.append {α : Type} {m : Nat} : {n : Nat} → Vec α n → Vec α m → Vec α (m + n)
  | _, .nil, w => w
  | _, .cons a v, w => .cons a (Vec.append v w)

example {α : Type} {n : Nat} (v : Vec α n) : Vec α (n + 0) := v
example {α : Type} {n : Nat} (v : Vec α n) : Vec α (0 + n) := by
  rw [Nat.zero_add]; exact v
end Dept
```

I casi di `Vec.append` confrontano `Vec α m` con `Vec α (m + 0)`, e `(m + n) + 1` con `m + (n + 1)`, ed entrambe le uguaglianze valgono per calcolo. Con il tipo del risultato `Vec α (n + m)` i casi contengono `0 + m` e `n + 1 + m`, che non si calcolano. Lean rifiuta entrambi i casi, e il messaggio per il secondo è

```text
Type mismatch
  cons a (append v w)
has type
  Vec α (n✝ + m + 1)
but is expected to have type
  Vec α (n✝ + 1 + m)
```

I due tipi sono uguali per ogni numero, ma solo per induzione, cosa che la regola di conversione non fa. L'ultimo esempio mostra il rimedio: la riscrittura con `Nat.zero_add` cambia l'obiettivo con una dimostrazione di `0 + n = n`, che abita un tipo identità, l'argomento del Capitolo 11.

::: check chk:dept-lean
1. Scrivi il tipo di `Vector.append` con tutti i legatori espliciti, come termine della @def:dept-pi.
2. Che cosa risolve l'elaboratore in `Vector.append v w`, e che cosa controlla il risultato?
3. `example {n : Nat} (v : Dept.Vec Nat n) : Dept.Vec Nat (n + 1 + 0) := Dept.Vec.cons 0 v` supera il controllo dei tipi?
:::
