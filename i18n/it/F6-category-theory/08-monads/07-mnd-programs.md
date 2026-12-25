---
title: Le monadi nei programmi
source: content/F6-category-theory/08-monads/07-mnd-programs.md
source_hash: "216b809b"
translator: agent
reviewed_by: ""
---

Moggi osservò che la categoria di Kleisli di una monade è un modello di programmi con effetti [@moggi1991]. Un programma che prende un ingresso in $X$ e può fallire, scegliere o cambiare uno stato è un morfismo $X \to T(Y)$. Eseguire un programma dopo un altro è la composizione di Kleisli. Wadler trasformò questa idea in uno stile di programmazione funzionale [@wadler1995].

## Programmi come morfismi di Kleisli

Scrivi un morfismo di Kleisli $k \colon X \to T(Y)$ come programma, e un elemento $m \in T(X)$ come calcolo che produce valori in $X$. I linguaggi di programmazione usano l'operazione bind, scritta $m \gg\!= k$:
$$ m \gg\!= k = \mu_Y(T(k)(m)) , \qquad \mathrm{return} = \eta . $$
Quindi $g \circ_T f$ manda $x$ in $f(x) \gg\!= g$. Le leggi della categoria di Kleisli diventano tre regole per bind:
$$ \mathrm{return}(a) \gg\!= k = k(a) , \qquad m \gg\!= \mathrm{return} = m , \qquad (m \gg\!= k) \gg\!= h = m \gg\!= (x \mapsto k(x) \gg\!= h) . $$
Un programma in questo stile non menziona mai $\mu$. Viceversa, bind e return determinano la monade: $T(f)(m) = m \gg\!= (\eta \circ f)$ e $\mu_X(M) = M \gg\!= 1_{T(X)}$. Seguono tre esempi.

1. *Maybe.* Una divisione che fallisce in $0$ è un'applicazione $\mathbb{N} \times \mathbb{N} \to \mathbb{N} + 1$. Bind si ferma al primo fallimento. Questa è la @prop:mnd-maybe-partial nel linguaggio dei programmi.
2. *Liste.* Un programma che restituisce tutte le risposte è un'applicazione $X \to Y^\ast$. Bind esegue il programma successivo su ogni risposta e concatena i risultati.
3. *Stato.* Fissa un insieme $S$ di stati. Un programma che legge e scrive uno stato è un'applicazione $X \to (Y \times S)^S$. Il paragrafo successivo descrive questa monade.

## La monade dello stato

Per la @prop:adj-exponential, $- \times S$ è aggiunto sinistro di $(-)^S$ su $\mathsf{Set}$. Per il @thm:mnd-from-adjunction, $T(X) = (X \times S)^S$ è una monade. L'unità manda $x$ nell'applicazione $s \mapsto (x, s)$, che mantiene lo stato. La counità valuta un'applicazione in uno stato, quindi $\mu_X$ manda $p \colon S \to T(X) \times S$ nell'applicazione $s \mapsto p_1(s)(p_2(s))$: esegui $p$, poi esegui sul nuovo stato il programma che ha restituito. Il pacchetto `monad` scrive questa monade con funzioni Go.

```go file=examples/F6/monad/monad.go region=state
// State is a program that reads a state of type S and returns a value of
// type A and a new state.
type State[S, A any] func(S) (A, S)

// Return is the unit: it returns a and keeps the state.
func Return[S, A any](a A) State[S, A] {
    return func(s S) (A, S) { return a, s }
}

// Bind runs p, then runs k on its value: the Kleisli composite.
func Bind[S, A, B any](p State[S, A], k func(A) State[S, B]) State[S, B] {
    return func(s S) (B, S) {
        a, s1 := p(s)
        return k(a)(s1)
    }
}

// Tick returns the counter and adds one to it.
func Tick() State[int, int] {
    return func(n int) (int, int) { return n, n + 1 }
}
```

La funzione `Label` numera i membri di una lista con `Tick`. Dallo stato $5$, numera la lista $[a, b, c]$ come $[5{:}a, 6{:}b, 7{:}c]$ e lascia lo stato $8$. Il test verifica questo, e verifica che due tick da $0$ restituiscono $1$ con stato $2$.

Altre tre monadi della programmazione sono queste. La monade writer $M \times -$ per un monoide $M$ è il terzo esempio dopo la @def:mnd-monad, e raccoglie un registro. La monade reader $X \mapsto X^R$ passa un ambiente fisso $r \in R$ a ogni programma. La monade continuation $X \mapsto R^{(R^X)}$ deriva dall'aggiunzione tra $R^{(-)} \colon \mathsf{Set} \to \mathsf{Set}^{\mathrm{op}}$ e la sua opposta.

## Monadi in Lean {#sec:mnd-link-f4 link=F4}

Questa sezione collega il capitolo a F4, e il resto del libro non dipende da essa. In Lean, `Monad` è una [[type-class|classe di tipo]] (@def:cls-type-class) per funzioni `m : Type → Type`. Ha `pure`, che è $\eta$, e `bind`, scritto `>>=`. La notazione `do` è un modo di scrivere una catena di bind: ogni riga `let x ← e` lega `e` al resto del blocco. `Option` è la monade Maybe. `List` è la monade delle liste, e la sua istanza `Monad` è in Mathlib, in `Mathlib.Data.List.Monad`.

```lean
def safeDiv (a b : Nat) : Option Nat :=
  if b = 0 then none else some (a / b)

def twoSteps (a b c : Nat) : Option Nat := do
  let x ← safeDiv a b
  let y ← safeDiv x c
  pure (x + y)

example : twoSteps 100 5 2 = some 30 := rfl
example : twoSteps 100 0 2 = none := rfl
example : ([1, 2] >>= fun x => [x, 10 * x]) = [1, 10, 2, 20] := rfl
```

La monade dello stato è `StateM S`, con `get` e `set` per leggere e scrivere lo stato. Il programma di numerazione del pacchetto Go diventa questo.

```lean
def tick : StateM Nat Nat := do
  let n ← get
  set (n + 1)
  pure n

def label : List String → StateM Nat (List (Nat × String))
  | [] => pure []
  | x :: xs => do
    let n ← tick
    let rest ← label xs
    pure ((n, x) :: rest)

example : (label ["a", "b", "c"]).run' 5 = [(5, "a"), (6, "b"), (7, "c")] := rfl
```

La classe `Monad` non contiene le leggi. La classe `LawfulMonad` le aggiunge, e le tre regole per bind sono i teoremi `pure_bind`, `bind_pure` e `bind_assoc`. Le [[instance|istanze]] per `Option` e `List` si trovano con la ricerca di istanze, la seconda dopo `import Mathlib.Data.List.Monad`. La composizione di Kleisli è l'operatore `>=>`.

```lean
example {m : Type → Type} [Monad m] [LawfulMonad m] {α β γ : Type}
    (x : m α) (f : α → m β) (g : β → m γ) :
    (x >>= f >>= g) = (x >>= fun a => f a >>= g) :=
  bind_assoc x f g

example : (safeDiv 100 >=> fun x => safeDiv x 2) 5 = some 10 := rfl
```

Una `Monad` di Lean è una monade sulla categoria dei tipi, in forma bind. Mathlib la trasforma in una monade nel senso della @def:mnd-monad con `CategoryTheory.ofTypeMonad`, e `kleisliCatEquivKleisli` identifica le due categorie di Kleisli.

::: check chk:mnd-programs
1. Scrivi $T(f)$ per la monade delle liste in termini di bind e return, e calcolala per $f(x) = x + 1$ su $[1, 2]$.
2. Per la monade dello stato con $S = \mathbb{N}$, cosa restituisce $\mathrm{Tick} \gg\!= (n \mapsto \mathrm{Tick})$ dallo stato $3$, e qual è il nuovo stato?
3. Calcola `twoSteps 7 2 0` nella monade `Option` di Lean.
:::
