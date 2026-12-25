---
title: Logica e ricerca
source: content/F4-formal-mathematics/07-automation/05-auto-search.md
source_hash: "c9d4842a"
translator: agent
reviewed_by: ""
---

Le tattiche finora decidono una classe fissa di obiettivi. Le tattiche di questa sezione cercano: applicano regole all'obiettivo, lo scompongono e tornano indietro quando un ramo fallisce. Possono dimostrare obiettivi di molte forme, ma un fallimento non significa che l'obiettivo sia falso.

## tauto

La tattica `tauto` dimostra le tautologie della logica proposizionale, le formule della @sec:tautologies che sono vere per tutti i valori di verità delle loro lettere. Le lettere possono rappresentare qualsiasi proposizione:

```lean
example (p q : Prop) : (p → q) → (¬ q → ¬ p) := by tauto
example (p q r : Prop) : (p ∨ q) ∧ r ↔ (p ∧ r) ∨ (q ∧ r) := by tauto
example (p q : Prop) : (p → q) ∨ (q → p) := by tauto
```

Il terzo obiettivo richiede la logica classica, e `tauto` la usa. `tauto` scompone le ipotesi e l'obiettivo nelle loro parti e chiude ogni ramo con un'ipotesi. La logica proposizionale è decidibile, quindi su obiettivi di questo tipo `tauto` riesce esattamente quando l'obiettivo è una tautologia. Su $(p \to q) \to (q \to p)$ fallisce con `Tactic tauto failed`, e i valori di verità $p$ falso, $q$ vero mostrano il perché.

## aesop

La tattica `aesop` cerca una dimostrazione con un insieme di regole [@limperg2023aesop]. Una regola agisce su un obiettivo e produce zero o più nuovi obiettivi. Ce ne sono tre tipi:

- Le regole di normalizzazione vengono eseguite per prime su ogni obiettivo. La principale è `simp_all`, che semplifica l'obiettivo e tutte le ipotesi usando le une le altre;
- Le regole sicure non perdono mai un obiettivo dimostrabile, come scomporre `p ∧ q` in `p` e `q`, o introdurre una variabile. Aesop le applica senza tornare indietro;
- Le regole non sicure possono condurre a un vicolo cieco, come applicare un lemma le cui ipotesi possono essere false. Ognuna ha una probabilità di successo, ad esempio del 50%.

Aesop mantiene un albero di obiettivi, come nella @fig:auto-aesop-search. A ogni passo espande l'obiettivo aperto con la probabilità più alta, dove la probabilità di un obiettivo è il prodotto delle probabilità delle regole non sicure che lo hanno prodotto. Questa è una ricerca «prima il migliore» (*best-first*). Si conclude quando la radice è dimostrata: qualche regola applicata a essa lascia obiettivi tutti dimostrati allo stesso modo.

::: figure fig:auto-aesop-search {fig=f4-auto-aesop-search width=1.0}
Un albero di ricerca di `aesop`. Ogni casella è un obiettivo e ogni freccia è una regola con la sua probabilità. La ricerca espande prima l'obiettivo aperto con la probabilità più alta: qui l'obiettivo a sinistra, con probabilità 0,5, fallisce, e la ricerca prosegue con l'obiettivo di probabilità 0,25, che si chiude. Le regole sicure non hanno un numero, poiché la ricerca non torna mai su di esse.
:::

Come `simp?`, `aesop?` stampa la dimostrazione che ha trovato come una sequenza di tattiche:

```lean
example {α : Type*} (s t : Set α) (x : α) (h : x ∈ s) : x ∈ s ∪ t := by
  simp_all only [Set.mem_union, true_or]
example {α : Type*} (p q : α → Prop) (h : ∀ x, p x → q x) (a : α) (ha : p a) :
    ∃ x, q x := by
  apply Exists.intro
  · apply h
    exact ha
```

Queste sono le sequenze che `aesop?` ha stampato per i due obiettivi. Nel secondo, `apply Exists.intro` lascia il testimone aperto come metavariabile. Poi `apply h` lascia l'obiettivo `p ?w`, e `exact ha` fissa il testimone a `a`. Mathlib aggiunge le proprie regole: un lemma marcato `@[aesop safe]` o `@[aesop unsafe 50%]` entra nell'insieme delle regole, come un lemma di simp entra nell'insieme di simp.

Aesop può fallire dove un piccolo passo aiuta. Sull'obiettivo `s ∩ u ⊆ t ∩ u`, con `h : s ⊆ t`, si ferma con `failed to prove the goal after exhaustive search`, benché l'obiettivo sia un lemma di Mathlib. Dopo `intro x hx`, `aesop` lo dimostra. Le sue regole non avevano raggiunto gli elementi degli insiemi finché `intro` non ha dato un nome a uno di essi.

## grind

La tattica `grind` raccoglie i fatti nelle ipotesi e la negazione dell'obiettivo, e cerca una contraddizione. La sua parte centrale è la chiusura per congruenza [@nelson1980]. Questa tiene i termini in classi di termini noti come uguali, e fonde le classi con due regole. Un'ipotesi $s = t$ fonde le classi di $s$ e $t$. Se $s$ e $t$ stanno in una classe, allora anche $f(s)$ e $f(t)$ vi stanno. Ecco un esempio:

```lean
example (f : ℕ → ℕ) (a b c : ℕ) (h1 : f a = b) (h2 : f b = c) (h3 : a = b) :
    f c = c := by grind
```

Per `h3`, $a$ e $b$ stanno in una classe, e per `h1` vi sta anche $f(a)$. Poiché $a$ e $b$ sono uguali, $f(a)$ e $f(b)$ sono uguali, e per `h2` la classe contiene anche $c$. Ora la classe contiene $a, b, c, f(a), f(b)$. Poiché $c$ e $a$ sono uguali, $f(c)$ entra nella classe di $f(a)$, quindi $f(c) = c$. Questo contraddice l'obiettivo negato $f(c) \ne c$.

Attorno a questa parte, `grind` dispone di risolutori per l'aritmetica lineare su `ℤ` e sui campi ordinati, per gli anelli commutativi, e altro ancora. Istanzia inoltre i lemmi marcati `@[grind]` quando i loro pattern compaiono tra i termini. La documentazione di `grind` al pin dice che il suo risolutore per l'aritmetica lineare sui numeri interi è completo, e la Sezione 7.6 mostra un obiettivo che `grind` dimostra e `omega` no.

```lean
example (x y : ℤ) (h1 : x ≤ y) (h2 : y < x + 1) : x = y := by grind
example (xs : List ℕ) (h : xs ≠ []) : 0 < xs.length := by grind
```

`grind?` stampa una chiamata `grind only [...]` con i lemmi che ha usato. Dalla libreria, `grind` usa solo i lemmi marcati per esso. Fallisce su $\sin^2 x + \cos^2 x = 1$, che `simp` dimostra con un lemma di simp di Mathlib.

## fun_prop e continuità

La tattica `fun_prop` dimostra proprietà delle funzioni che sono chiuse per composizione: continuità, differenziabilità, misurabilità. Scompone la funzione nelle sue parti e usa i lemmi per ogni parte e per ogni modo di combinare le parti.

```lean
example : Continuous (fun x : ℝ => x ^ 2 + Real.sin x) := by fun_prop
example : Differentiable ℝ (fun x : ℝ => x ^ 2 + Real.sin x) := by fun_prop
example : Continuous (fun x : ℝ => Real.exp (x ^ 2) * Real.cos x) := by fun_prop
```

Quando una parte richiede una condizione, `fun_prop` la indica:

```text
example : Continuous (fun x : ℝ => 1 / x) := by fun_prop
error: `fun_prop` was unable to prove `Continuous fun x => 1 / x`

Issues:
  Failed to prove necessary assumption `∀ (x : ℝ), x ≠ 0` when applying theorem `Continuous.div₀`.
```

La funzione $1/x$ non è continua in $0$ nel senso di Mathlib, dove $1/0 = 0$. La tattica più vecchia `continuity` svolge lo stesso lavoro di `fun_prop` per la continuità, con una ricerca tramite `aesop`. È più lenta, e il codice nuovo usa `fun_prop`.

::: check chk:auto-search
1. È `(p → q) → (¬ p → ¬ q)` una tautologia? Che cosa fa `tauto` con essa?
2. Nell'esempio di `grind` qui sopra, quali classi di termini ottieni se togli `h3`? L'obiettivo è ancora dimostrabile?
3. Perché `aesop` può fallire su un obiettivo vero, mentre `tauto` non può fallire su una tautologia?
:::
