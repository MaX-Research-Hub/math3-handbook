---
title: Deduzione naturale in Lean
source: content/F2-logic/03-propositional-deduction/09-pnd-lean.md
source_hash: "f6b545a8"
translator: agent
reviewed_by: ""
---

## Le regole come termini Lean {#sec:pnd-lean-link link=F4}

Questa sezione collega il capitolo a F4 e il resto del libro non dipende da essa. In Lean una proposizione è un tipo e una sua dimostrazione è un termine di quel tipo ([[propositions-as-types|proposizioni come tipi]], @def:typ-propositions-as-types). Ogni regola della deduzione naturale diventa un modo di costruire un termine e una derivazione diventa una dimostrazione come termine (@def:tac-term-proof). La tabella riporta le regole della @fig:pnd-rule-chart con le loro forme in Lean, per ipotesi `hp : p`, `hq : q` e così via.

| Regola | Termine Lean |
| --- | --- |
| ${\wedge}\mathrm{I}$ | `And.intro hp hq` |
| ${\wedge}\mathrm{E}$ | `h.left`, `h.right` per `h : p ∧ q` |
| ${\to}\mathrm{I}$ | `fun hp => ...`, una funzione dell'ipotesi |
| ${\to}\mathrm{E}$ | `h hp` per `h : p → q`, la funzione applicata |
| ${\vee}\mathrm{I}$ | `Or.inl hp`, `Or.inr hq` |
| ${\vee}\mathrm{E}$ | `Or.elim h f g` per `f : p → r`, `g : q → r` |
| ${\bot}\mathrm{E}$ | `False.elim h` per `h : False`, oppure `absurd hp hnp` |
| RAA | `Classical.byContradiction h` per `h : ¬p → False` |

La regola ${\to}\mathrm{I}$ è una funzione: `fun hp => t` prende una dimostrazione `hp` di `p` e restituisce la dimostrazione `t` di `q`. Il nome `hp` svolge il ruolo dell'etichetta e l'ipotesi viene scaricata dove finisce il `fun`. In Lean `¬p` è `p → False`, come nella @sec:pnd-or-negation. La regola ${\vee}\mathrm{E}$ prende i due casi come due funzioni, ciascuna delle quali scarica la propria ipotesi.

Ecco la derivazione della @fig:pnd-opening come termine. I nomi `h3`, `h2` e `h1` corrispondono alle etichette della figura:

```lean
theorem contra (p q : Prop) : (p → q) → (¬q → ¬p) :=
  fun h3 h2 h1 => h2 (h3 h1)
```

Leggi il termine dall'interno verso l'esterno. `h3 h1` è ${\to}\mathrm{E}$ da $p \to q$ e $p$, quindi una dimostrazione di $q$. `h2 (h3 h1)` è ${\to}\mathrm{E}$ da $\neg q$ e $q$, quindi una dimostrazione di `False`. I tre `fun` sono i tre passi di ${\to}\mathrm{I}$. Il comando `#print axioms contra` segnala che la dimostrazione non dipende da alcun assioma: è intuizionistica.

Le tattiche di F1 (@def:tactic) costruiscono lo stesso termine passo per passo. La tattica `intro` è ${\to}\mathrm{I}$ letta dal basso verso l'alto e `exact` fornisce la parte restante del termine:

```lean
example (p q : Prop) : (p → q) → (¬q → ¬p) := by
  intro h3 h2 h1
  exact h2 (h3 h1)
```

L'albero a destra della @fig:pnd-raa è un termine senza assiomi, mentre la legge di Peirce richiede `Classical.byContradiction`, che dipende dall'assioma `Classical.choice`:

```lean
example (p : Prop) : ¬¬(p ∨ ¬p) :=
  fun h1 => h1 (Or.inr fun h2 => h1 (Or.inl h2))

example (p q : Prop) : ((p → q) → p) → p :=
  fun h1 => Classical.byContradiction fun h2 => h2 (h1 fun h3 => absurd h3 h2)
```

Nel secondo termine, `h2 : ¬p` è l'ipotesi che RAA scarica e `fun h3 => absurd h3 h2` è la derivazione di $p \to q$ da essa mediante ${\bot}\mathrm{E}$, come nella dimostrazione della @prop:pnd-peirce. Questa corrispondenza tra derivazioni e termini è la corrispondenza tra proposizioni e tipi di W. A. Howard [@howard1980]. Il termine è il termine di dimostrazione del teorema (@def:tac-proof-term) e il verificatore di Lean svolge il ruolo dell'@alg:pnd-check.
