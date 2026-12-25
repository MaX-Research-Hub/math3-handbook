---
title: "Gerarchie"
source: content/F7-type-theory/10-universes/02-univ-hierarchy.md
source_hash: "00b3835d"
translator: agent
reviewed_by: ""
---

Una torre di universi si può costruire in due modi, e in ciascuno un tipo può salire da solo nella torre oppure no. Questa sezione espone le scelte di Coq, Agda e Lean, e mostra come Lean sposta un tipo verso un livello superiore senza cumulatività.

## Universi come tipi e come codici

In un universo *à la Russell*, i termini di un universo sono tipi. Da $A : \mathrm{Type}$ si può subito scrivere $x : A$, e la regola per i tipi Π è: se $A : \mathrm{Type}$ e $B : \mathrm{Type}$ sotto $x : A$, allora $\Pi x{:}A.\,B : \mathrm{Type}$. I sort di un sistema di tipi puro sono universi di questo genere, e così anche gli universi di Lean.

In un universo *à la Tarski*, i termini di un universo $V$ sono codici, e una famiglia $\mathrm{El} : V \to \mathrm{Type}$ trasforma ogni codice nel tipo che nomina. L'universo ha un codice $\hat{\mathbb{N}}$ con $\mathrm{El}\,\hat{\mathbb{N}} = \mathbb{N}$, e un codice $\hat{\Pi}\,a\,b$ per ogni $a : V$ e $b : \mathrm{El}\,a \to V$, con
$$ \mathrm{El}\,(\hat{\Pi}\,a\,b) = \Pi x{:}\mathrm{El}\,a.\,\mathrm{El}\,(b\,x). $$
Martin-Löf formulò i suoi universi successivi in questo stile. Un universo à la Tarski è un tipo induttivo di codici con una famiglia ricorsiva $\mathrm{El}$, quindi si può costruire dentro una teoria dei tipi senza un nuovo sort. La @sec:univ-girard-paradox usa questo stile per enunciare il paradosso di Girard in Lean: un tipo $V$ con un codice per ogni tipo di `Type` porta a `False`.

## Universi cumulativi

::: definition def:univ-cumulative (Universo cumulativo)
Una torre di universi $U_0 : U_1 : U_2 : \cdots$ è una gerarchia di **universi cumulativi** se ogni tipo di un universo è anche un tipo di ogni universo superiore: da $\Gamma \vdash A : U_i$ e $i \le j$ si può concludere $\Gamma \vdash A : U_j$.
:::

::: lean def:univ-cumulative
:::

Con la cumulatività un termine può avere molti tipi, uno in ogni universo a partire da un certo livello. Coq ha universi cumulativi: un tipo di `Type@{i}` è un tipo di `Type@{j}` per $i \le j$, e la regola di conversione diventa una regola di sottotipo. Lean non è cumulativo, e Agda non lo è per impostazione predefinita. In Lean ogni termine ha un solo tipo a meno dell'uguaglianza definizionale, quindi `ℕ : Type` e non `ℕ : Type 1`.

Una torre senza cumulatività ha bisogno di un modo per far salire un tipo. Agda ha un tipo record `Lift` nella sua libreria standard, e Lean ha `ULift` per i tipi e `PLift` per le proposizioni. La @fig:univ-cumulative mette le due torri a confronto.

::: figure fig:univ-cumulative {fig=f7-univ-cumulative width=1.0}
Due torri di universi. A sinistra, una torre cumulativa: ogni universo contiene quello inferiore, quindi `ℕ`, disegnato una volta nell'universo più piccolo, si trova anche in `Type 1` e in `Type 2`. A destra, la torre di Lean: ogni tipo ha un solo universo, e `ULift.{1} ℕ` è un nuovo tipo in `Type 1`, collegato a `ℕ` da `ULift.up` e `ULift.down`.
:::

## Il sollevamento in Lean

`ULift` è una struttura con un solo campo. La sua dichiarazione nella libreria di base è la seguente, qui sotto il nome `MyULift`:

```lean
structure MyULift.{r, s} (α : Type s) : Type (max s r) where
  up ::
  down : α
```

quindi `ULift.{r} α` contiene un termine di `α`, e il suo universo è il maggiore tra l'universo di `α` e il livello `r`. `PLift` fa lo stesso per ogni sort, con `PLift : Sort u → Type u`, quindi trasforma una proposizione in un tipo di `Type`.

::: proposition prop:univ-ulift (Sollevamento di un tipo)
Sia `α : Type u` e sia `v` un livello. Allora `ULift.{v} α : Type (max u v)`, e le applicazioni `ULift.up` e `ULift.down` sono inverse a meno dell'uguaglianza definizionale: `(ULift.up a).down ≡ a` per ogni `a : α`, e `ULift.up x.down ≡ x` per ogni `x : ULift.{v} α`. Lo stesso vale per `PLift` con `α : Sort u` e risultato in `Type u`.
:::

::: proof
Una struttura si può dichiarare in ogni universo grande almeno quanto quello di ciascun campo. Il campo `down : α` vive in `Type u`, e $u \le \max\,u\,v$, quindi l'universo dichiarato `Type (max u v)` è valido. La proiezione `down` è il ricursore con motivo `fun _ => α` e caso `fun a => a`. La sua regola ι (la @def:indt-recursor) dà `(ULift.up a).down ≡ a`. Per la seconda equazione, Lean ha la regola η per strutture: un termine `x` di un tipo struttura è uguale per definizione al costruttore applicato alle sue proiezioni, che è `ULift.up x.down`. La dimostrazione per `PLift` è identica, con `PLift.up` e `PLift.down`.
:::

::: lean prop:univ-ulift
:::

Mathlib enuncia la proposizione come le equivalenze `Equiv.ulift` e `Equiv.plift`. Lean chiede all'utente di inserire `ULift.up` e `ULift.down` dove un sistema cumulativo non inserirebbe nulla. In cambio, il tipo di ogni termine è unico, e la verifica di conversione non ha bisogno di regole di sottotipo.

::: check chk:univ-hierarchy
1. Qual è l'universo di `ULift.{3} Bool`?
2. `PLift (1 = 1)` è una proposizione o un tipo di `Type`?
:::
