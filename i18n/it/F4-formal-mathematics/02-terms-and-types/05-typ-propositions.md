---
title: Le proposizioni come tipi
source: content/F4-formal-mathematics/02-terms-and-types/05-typ-propositions.md
source_hash: "0bead131"
translator: agent
reviewed_by: ""
---

Un enunciato è un tipo in `Prop`, e una dimostrazione è un termine di quel tipo. In questa sezione leggiamo ogni connettivo logico in questo modo. Le regole della logica diventano allora regole per costruire termini, e la verifica di una dimostrazione diventa la verifica di un tipo.

## L'implicazione è un tipo funzione

Una dimostrazione di $p \to q$ trasforma una dimostrazione di $p$ in una dimostrazione di $q$. In Lean questa è una funzione, e l'enunciato `p → q` è il tipo funzione da `p` a `q`. Per usare la dimostrazione, applicala; per costruirne una, scrivi un `fun`.

```lean
example (p q : Prop) (hp : p) (hpq : p → q) : q := hpq hp
example (p q r : Prop) : (p → q) → (q → r) → p → r :=
  fun hpq hqr hp => hqr (hpq hp)
```

La prima riga è il modus ponens: l'applicazione `hpq hp` ha tipo `q`. La seconda riga è la regola di catena dell'implicazione, e la sua dimostrazione è la composizione di due funzioni. Qui la freccia significa insieme «implica» e «funzione», e Lean non distingue le due cose.

::: definition def:typ-propositions-as-types (Le proposizioni come tipi) {lean="none: a way to read the logic of Lean, not a declaration"}
**Le proposizioni come tipi** è la lettura in cui ogni enunciato $p$ è un tipo, e una dimostrazione di $p$ è un termine di tipo $p$. Un enunciato è vero quando il suo tipo ha un termine, ed è falso quando ha un termine di tipo $p \to$ `False`. Verificare una dimostrazione di $p$ significa verificare che un termine abbia tipo $p$.
:::

La lettura è chiamata anche corrispondenza di Curry-Howard. Curry la vide negli anni Trenta per gli assiomi dell'implicazione, e Howard la espose per tutta la logica intuizionista in un manoscritto del 1969 [@howard1980]. In Lean non è una corrispondenza fra due sistemi: c'è un solo sistema, e la logica ne è una parte.

## I connettivi

Ogni connettivo è un tipo, con regole per costruire un termine di quel tipo (*introduzione*) e regole per usare un termine (*eliminazione*). La @fig:typ-connectives-table li elenca.

::: figure fig:typ-connectives-table {fig=f4-typ-connectives-table width=1.0}
I connettivi come tipi. Per ogni connettivo la tabella dà la forma in Lean, un termine che lo dimostra (introduzione) e un modo di usare una sua dimostrazione (eliminazione). L'implicazione e `∀` sono tipi funzione, e `∧` è un tipo di coppie. Il tipo `∨` ha due costruttori, e `False` non ha termini. Il tipo `¬p` è `p → False`, e `∃` è un tipo di coppie formate da un testimone e una dimostrazione.
:::

Una dimostrazione di $p \wedge q$ è una coppia di una dimostrazione di $p$ e una dimostrazione di $q$. La costruisci con `And.intro hp hq`, oppure con le parentesi angolari `⟨hp, hq⟩`, e la smonti con `h.1` e `h.2`.

```lean
#check @And.intro
example (p q : Prop) (h : p ∧ q) : q ∧ p := ⟨h.2, h.1⟩
```

```text
@And.intro : ∀ {a b : Prop}, a → b → a ∧ b
```

Una dimostrazione di $p \vee q$ è una dimostrazione di $p$ con l'etichetta «left», oppure una dimostrazione di $q$ con l'etichetta «right»: `Or.inl hp` oppure `Or.inr hq`. Per usarla, dai una dimostrazione dell'obiettivo in ciascun caso. Questa è la regola `Or.elim`, la dimostrazione per casi di F1.

```lean
#check @Or.elim
example (p q : Prop) (h : p ∨ q) : q ∨ p :=
  h.elim (fun hp => Or.inr hp) (fun hq => Or.inl hq)
```

```text
@Or.elim : ∀ {a b c : Prop}, a ∨ b → (a → c) → (b → c) → c
```

L'enunciato `False` è un tipo senza termini, quindi non ha dimostrazioni. Da una dimostrazione di `False` segue qualunque cosa: `False.elim h` ha il tipo che vuoi. La negazione non è un connettivo nuovo. L'enunciato `¬p` è definito come `p → False`, una funzione che trasforma una dimostrazione di $p$ in una dimostrazione di `False`.

```lean
#print Not
example (p : Prop) (hp : p) : ¬¬p := fun hnp => hnp hp
example (p q : Prop) (hp : p) (hnp : ¬p) : q := (hnp hp).elim
example (p q : Prop) : p ∧ q ↔ q ∧ p :=
  ⟨fun h => ⟨h.2, h.1⟩, fun h => ⟨h.2, h.1⟩⟩
```

```text
@[implicit_reducible] def Not : Prop → Prop :=
fun a => a → False
```

L'etichetta `@[implicit_reducible]` stabilisce con quanta facilità Lean sviluppa la definizione, e non ne cambia il significato. La dimostrazione di $\neg\neg p$ a partire da $p$ prende una dimostrazione `hnp` di $\neg p$ e la applica a `hp`. Il viceversa, $\neg\neg p \to p$, non ha dimostrazione con le regole di questa sezione, perché una funzione in `False` non contiene una dimostrazione di $p$ da estrarre. Lean la dimostra con `Classical.em`, il terzo escluso, che segue dall'assioma della scelta (Capitolo 3). Un'equivalenza `p ↔ q` è una coppia delle due implicazioni.

Una dimostrazione di $\exists x, P\,x$ è una coppia formata da un testimone $a$ e una dimostrazione di $P\,a$. Per usarla, estrai il testimone e la dimostrazione dalla coppia, con `match` oppure con `obtain` in una dimostrazione con tattiche.

```lean
example : ∃ n : ℕ, n + n = 6 := ⟨3, rfl⟩
example (P : ℕ → Prop) (h : ∃ n, P n ∧ P (n + 1)) : ∃ n, P n :=
  match h with
  | ⟨n, hn, _⟩ => ⟨n, hn⟩
```

L'ultimo connettivo è `∀`. Una dimostrazione di `∀ x, P x` è una funzione dipendente (la @sec:typ-dependent), e la usi per applicazione.

## Le tattiche costruiscono termini

Le dimostrazioni con tattiche di F1 costruiscono anch'esse termini. Ogni tattica aggiunge una parte di un termine, e alla fine Lean controlla il termine intero rispetto all'enunciato. Il comando `#print` mostra il termine.

```lean
theorem F4.and_swap (p q : Prop) (h : p ∧ q) : q ∧ p := by
  constructor
  · exact h.2
  · exact h.1

#print F4.and_swap
```

```text
theorem F4.and_swap : ∀ (p q : Prop), p ∧ q → q ∧ p :=
fun p q h => ⟨h.right, h.left⟩
```

La tattica `constructor` ha scelto `And.intro`, e ogni `exact` ha riempito un argomento. Il Capitolo 3 studia le tattiche in questa luce.

## Irrilevanza delle dimostrazioni

Un tipo in `Type` può avere molti termini diversi, e le differenze contano: `2 : ℕ` e `3 : ℕ` non sono lo stesso numero. Un enunciato può avere molte dimostrazioni, ma in Lean sono tutte uguali. Questa è l'**irrilevanza delle dimostrazioni**: per `p : Prop`, due termini qualsiasi `h₁ h₂ : p` sono uguali.

::: proposition prop:typ-proof-irrelevance (Irrilevanza delle dimostrazioni)
Per ogni `p : Prop` e per tutti gli `h₁ h₂ : p` vale `h₁ = h₂`.
:::

::: proof
La dimostrazione è `rfl`. Il kernel tratta due dimostrazioni qualsiasi dello stesso enunciato come lo stesso termine, quindi l'uguaglianza vale per definizione.

```lean
example (p : Prop) (h₁ h₂ : p) : h₁ = h₂ := rfl
#check @proof_irrel
```

```text
@proof_irrel : ∀ {a : Prop} (h₁ h₂ : a), h₁ = h₂
```
:::

La regola ha un uso. I termini di `Fin 3` sono coppie formate da un numero e una dimostrazione che quel numero è minore di 3. Per l'irrilevanza delle dimostrazioni, due coppie così sono uguali quando i loro numeri sono uguali, quali che siano le dimostrazioni. Senza la regola, `Fin 3` potrebbe avere più di tre termini.

## Un verificatore di tipi

Verificare una dimostrazione significa calcolare il tipo di un termine e confrontarlo con l'enunciato. Per i termini costruiti con variabili, `fun` e applicazione, il calcolo segue tre regole, una per ogni forma. Un *contesto* $\Gamma$ elenca le variabili disponibili con i loro tipi.

::: algorithm alg:typ-type-check (Verifica dei tipi di termini semplici)
1. Dato un contesto $\Gamma$ e un termine $t$
2. Se $t$ è una variabile $x$, restituisci il tipo di $x$ in $\Gamma$, oppure fallisci se $x$ non è in $\Gamma$
3. Se $t$ è `fun (x : A) => b`
4. | controlla $b$ in $\Gamma$ con $x : A$ aggiunto, e ottieni il suo tipo $B$
5. | restituisci $A \to B$
6. Se $t$ è un'applicazione $f\,u$
7. | controlla $f$, e ottieni il suo tipo $F$; controlla $u$, e ottieni il suo tipo $A$
8. | se $F$ è $A \to B$ per questa $A$, restituisci $B$; altrimenti fallisci
:::

Il programma `examples/F4/stlc` lo fa in Go, per i tipi semplici: tipi base $p, q, r, \dots$, la freccia, il prodotto $\times$ e la somma $+$. Le coppie, le proiezioni, `inl`, `inr` e `case` hanno regole della stessa forma. Le tre regole qui sopra sono le righe che seguono.

```go file=examples/F4/stlc/stlc.go region=fun-app
case "var": // a variable has the type that the context gives it
    if a, ok := g[t.Name]; ok {
        return a, nil
    }
    return nil, fmt.Errorf("unknown variable %s", t.Name)
case "fun": // fun (x : A) => body has type A -> B if body : B when x : A
    b, err := Check(g.with(t.Name, t.Ann), t.A)
    if err != nil {
        return nil, err
    }
    return Arrow(t.Ann, b), nil
case "app": // f u has type B if f : A -> B and u : A
    f, err := Check(g, t.A)
    if err != nil {
        return nil, err
    }
    u, err := Check(g, t.B)
    if err != nil {
        return nil, err
    }
    if f.Kind != "->" {
        return nil, fmt.Errorf("%s is not a function type", f)
    }
    if !Equal(f.Left, u) {
        return nil, fmt.Errorf("argument has type %s but %s is expected", u, f.Left)
    }
    return f.Right, nil
```

Leggi i tipi base come enunciati, e il verificatore controlla dimostrazioni nella logica di $\to$, $\wedge$ e $\vee$. Il termine `fun (x : p) => fun (y : q) => x` riceve il tipo $p \to q \to p$, quindi è una dimostrazione di quella tautologia. I test del programma controllano cinque dimostrazioni di questo genere e cinque termini sbagliati, ciascuno rifiutato con un messaggio. Il kernel di Lean fa lo stesso lavoro, con più forme di termine, universi e tipi induttivi. Il Capitolo 3 dice che cosa controlla il kernel.

::: check chk:typ-propositions
1. Scrivi un termine di tipo `(p → q) → ¬q → ¬p`.
2. Qual è il tipo di `fun (h : p ∧ q) => h.1`?
3. Perché nessun termine di `Prop` può distinguere due dimostrazioni dello stesso enunciato?
:::
