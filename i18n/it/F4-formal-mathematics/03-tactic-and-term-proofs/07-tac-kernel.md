---
title: Che cosa controlla il kernel
source: content/F4-formal-mathematics/03-tactic-and-term-proofs/07-tac-kernel.md
source_hash: "f2f54501"
translator: agent
reviewed_by: ""
---

Lean è un programma grande, e le sue tattiche sono ancora più grandi. `simp`, `linarith` e `omega` sono programmi lunghi scritti da molte persone, e un programma di quelle dimensioni contiene errori. Perché allora fidarsi di una dimostrazione che una tattica ha trovato? La risposta è che Lean non si fida nemmeno della tattica. Questa sezione mostra dove va la fiducia: nel kernel, che controlla ogni termine di dimostrazione, e in tre assiomi.

## Dal sorgente al termine

Il testo di una dimostrazione attraversa diverse fasi prima di diventare un teorema. La @fig:tac-pipeline le mostra.

::: figure fig:tac-pipeline {fig=f4-tac-pipeline width=1.0}
Il percorso dal testo sorgente a un teorema. Il parser trasforma il testo in sintassi, e l'elaboratore trasforma la sintassi in un termine: riempie gli argomenti impliciti, trova le istanze ed esegue le tattiche. Il kernel controlla il tipo del termine, e solo allora il teorema entra nell'ambiente. Solo del kernel bisogna fidarsi.
:::

::: definition def:tac-elaboration (Elaborazione) {lean="none: a stage of the Lean system, not a declaration"}
L'**elaborazione** è la fase di Lean che trasforma la sintassi di una dichiarazione in un termine della teoria dei tipi. Riempie gli argomenti impliciti per unificazione, trova le istanze delle classi di tipi, inserisce coercioni, sviluppa le notazioni ed esegue le tattiche. Il suo risultato per un teorema è un termine di dimostrazione senza metavariabili.
:::

L'elaboratore fa la maggior parte del lavoro, e gran parte di Lean è l'elaboratore. Tutte le tattiche di questo capitolo girano dentro di esso. Quando una tattica ha un errore, il suo risultato è un termine sbagliato, oppure un termine il cui tipo non è l'enunciato. L'elaboratore non deve accorgersene, dato che il suo risultato va al kernel.

::: definition def:tac-proof-kernel (Kernel) {lean="none: a part of the Lean system, not a declaration"}
Il **kernel** di Lean è il programma che controlla ogni dichiarazione prima che entri nell'ambiente. Per un teorema, calcola il tipo del termine di dimostrazione secondo le regole della teoria dei tipi del Capitolo 2, e controlla che questo tipo sia l'enunciato, a meno di uguaglianza definizionale. Conosce le regole per le forme di termine, i tipi induttivi con i loro ricursori, i quozienti e le dichiarazioni nell'ambiente. Non conosce tattiche, notazioni o classi di tipi.
:::

Il kernel è una piccola parte di Lean, scritto in C++, e non viene cambiato spesso. Le sue regole sono quelle dell'@alg:typ-type-check, con tipi dipendenti, universi, tipi induttivi e sviluppo delle definizioni in più. Uno strumento chiamato `lean4checker` riesegue le dichiarazioni di un progetto attraverso il kernel, a partire dai file compilati, e altre persone hanno scritto verificatori indipendenti per gli stessi termini. Un termine sbagliato costruito da una tattica non supera il controllo, e Lean segnala un errore sulla dichiarazione.

::: remark rem:tac-de-bruijn (Il criterio di de Bruijn)
Un assistente di dimostrazione soddisfa il **criterio di de Bruijn** quando ogni dimostrazione che accetta può essere controllata da un programma piccolo, indipendente dal resto del sistema. Barendregt e Wiedijk hanno dato questo nome al criterio in onore di de Bruijn, il cui Automath della fine degli anni Sessanta funzionava già in questo modo [@barendregt2005; @debruijn1970]. Lean lo soddisfa, con il kernel come programma piccolo. Un utente deve allora fidarsi del kernel e degli assiomi, non dell'elaboratore, delle tattiche o dell'automazione. Nuove tattiche possono essere aggiunte a Lean senza rischio per le dimostrazioni.
:::

## Un piccolo motore di cui non serve fidarsi

Un motore di tattiche per il piccolo linguaggio del Capitolo 2 mostra il criterio in azione. Il programma `examples/F4/goals` mantiene una lista di obiettivi, ciascuno con le sue ipotesi, la sua meta e un buco numerato. Le sue tattiche riempiono i buchi con pezzi di termine, come nella Sezione 3.1, e il verificatore di tipi dell'@alg:typ-type-check è il suo kernel.

::: algorithm alg:tac-goal-engine (Un motore di tattiche)
1. Si parte con un obiettivo: il contesto vuoto, l'enunciato $B$ come meta, e il buco $0$; il termine è il buco $0$
2. Per ogni tattica, si agisce sul primo obiettivo $\Gamma \vdash A$ con buco $n$:
3. | `intro x`: se $A$ è $A_1 \to A_2$, si riempie $n$ con `fun (x : A₁) => ?m`, per un nuovo buco $m$, e si sostituisce l'obiettivo con $\Gamma, x : A_1 \vdash A_2$ con buco $m$
4. | `apply f`: se $f : A_1 \to \dots \to A_k \to A$ in $\Gamma$, si riempie $n$ con $f\,?m_1 \dots ?m_k$, e si sostituisce l'obiettivo con i $k$ obiettivi $\Gamma \vdash A_i$
5. | `exact t`: se $t$ ha tipo $A$ in $\Gamma$, si riempie $n$ con $t$, e si rimuove l'obiettivo
6. Quando non resta nessun obiettivo, si inseriscono i pezzi nei loro buchi, a partire dal buco $0$, e si restituisce il termine
7. Si controlla il termine con il verificatore di tipi, e si confronta il suo tipo con $B$
:::

Le due tattiche che cambiano la forma dell'obiettivo sono poche righe ciascuna. `Intro` sposta il membro sinistro di una freccia nel contesto. `Apply` elimina le frecce dal tipo di `f` finché il resto è la meta, e crea un obiettivo per ogni argomento.

```go file=examples/F4/goals/goals.go region=intro-apply
// Intro turns a goal A -> B into the goal B with x : A in the context.
// The hole gets fun (x : A) => ?new.
func (s *State) Intro(x string) error {
    g, err := s.first()
    if err != nil {
        return err
    }
    if g.Target.Kind != "->" {
        return fmt.Errorf("intro: the target %s is not an implication", g.Target)
    }
    hyps := append(append([]Hyp{}, g.Hyps...), Hyp{x, g.Target.Left})
    ng, h := s.newGoal(hyps, g.Target.Right)
    s.fill[g.Hole] = stlc.Fun(x, g.Target.Left, h)
    s.Goals = append([]Goal{ng}, s.Goals[1:]...)
    return nil
}

// Apply uses a hypothesis f : A1 -> ... -> An -> B on a goal B. The hole
// gets f ?1 ... ?n, and the goals A1, ..., An take the place of the goal.
func (s *State) Apply(f string) error {
    g, err := s.first()
    if err != nil {
        return err
    }
    t, ok := g.lookup(f)
    if !ok {
        return fmt.Errorf("apply: unknown hypothesis %s", f)
    }
    term := stlc.Var(f)
    var goals []Goal
    for !stlc.Equal(t, g.Target) {
        if t.Kind != "->" {
            return fmt.Errorf("apply: %s does not end in %s", f, g.Target)
        }
        ng, h := s.newGoal(g.Hyps, t.Left)
        goals = append(goals, ng)
        term = stlc.App(term, h)
        t = t.Right
    }
    s.fill[g.Hole] = term
    s.Goals = append(goals, s.Goals[1:]...)
    return nil
}
```

Ecco la dimostrazione della @fig:tac-opening, eseguita nel motore. Stampa lo stato dopo le tre introduzioni, poi il termine, poi il risultato del controllo.

```go file=examples/F4/goals/goals_test.go region=run
target := stlc.Arrow(stlc.Arrow(p, q), stlc.Arrow(stlc.Arrow(q, r), stlc.Arrow(p, r)))
s := Start(target)
s.Intro("hpq")
s.Intro("hqr")
s.Intro("hp")
fmt.Println(s)
s.Apply("hqr")
s.Apply("hpq")
s.Exact(stlc.Var("hp"))
term, _ := s.Term()
fmt.Println(Show(term))
a, err := stlc.Check(stlc.Context{}, term)
fmt.Println(a, err, stlc.Equal(a, target))
```

```text
hpq : (p -> q)
hqr : (q -> r)
hp : p
⊢ r
fun hpq => fun hqr => fun hp => hqr (hpq hp)
((p -> q) -> ((q -> r) -> (p -> r))) <nil> true
```

Lo stato assomiglia all'infoview, e il termine è il termine di Lean. Il motore ha anche una tattica `Trust`, che chiude un obiettivo con un'ipotesi senza controllare nulla. È un errore voluto. Usata sull'obiettivo `r` con l'ipotesi `hq : q`, produce un termine ben tipato, ma il cui tipo non è l'enunciato:

```go file=examples/F4/goals/goals_test.go region=trust
target := stlc.Arrow(p, stlc.Arrow(q, r))
s := Start(target)
s.Intro("hp")
s.Intro("hq")
s.Trust("hq") // closes the goal r with hq : q, a bug
term, _ := s.Term()
a, err := stlc.Check(stlc.Context{}, term)
accepted := err == nil && stlc.Equal(a, target)
```

Il termine è `fun hp => fun hq => hq`, di tipo $p \to q \to q$. Il controllo trova questo tipo, lo confronta con $p \to q \to r$, e rifiuta la dimostrazione. Entrambe le parti del controllo contano. Un kernel che si limitasse a chiedere se il termine è ben tipato accetterebbe questo termine, dato che l'errore ha prodotto una dimostrazione dell'enunciato sbagliato.

## I tre assiomi

Il kernel controlla un termine rispetto alle regole e all'ambiente. L'ambiente contiene definizioni, che il kernel controlla, e assiomi, che accetta sulla fiducia. Mathlib usa tre assiomi, e Lean li dichiara nella sua libreria base:

```lean
#check @propext
#check @Quot.sound
#check @Classical.choice
```

```text
@propext : ∀ {a b : Prop}, (a ↔ b) → a = b
@Quot.sound : ∀ {α : Sort u_1} {r : α → α → Prop} {a b : α}, r a b → Quot.mk r a = Quot.mk r b
@Classical.choice : {α : Sort u_1} → Nonempty α → α
```

::: definition def:tac-standard-axioms (Gli assiomi standard) {lean="none: three declarations of Lean core, checked by #check above"}
Gli **assiomi standard** di Lean sono i tre assiomi che Mathlib usa. `propext` dice che due enunciati equivalenti sono uguali. `Quot.sound` dice che due termini correlati da $r$ hanno classi uguali nel quoziente per $r$. `Classical.choice` prende una dimostrazione che un tipo non è vuoto e dà un termine di quel tipo.
:::

I primi due sono veri nell'interpretazione dei tipi come insiemi, e fanno sì che l'uguaglianza si comporti come nella teoria degli insiemi. L'estensionalità delle funzioni, che la @sec:tac-rewrite ha usato, è un teorema dimostrato da `Quot.sound`. Il terzo è l'assioma della scelta in una forma forte: sceglie un elemento di ogni tipo non vuoto, senza altra informazione. È la fonte di tutta la logica classica in Lean.

::: proposition prop:tac-em-from-choice (Diaconescu) {lean="none: Lean core proves it as Classical.em; the proof is in F7"}
Da `Classical.choice`, `propext` e l'estensionalità delle funzioni, segue il terzo escluso: per ogni enunciato $p$, $p \vee \neg p$.
:::

La dimostrazione usa la scelta per scegliere un elemento da ciascuno di due insiemi di enunciati che dipendono da $p$, e confronta le due scelte. F7 la dà per intero, e l'@exr:tac-diaconescu la segue in Lean. Lean dimostra `Classical.em` in questo modo, quindi il terzo escluso non è un assioma di Lean: è un teorema dei tre assiomi.

## Leggere #print axioms

Il comando `#print axioms t` elenca gli assiomi che il teorema `t` usa, attraverso tutti i lemmi della sua dimostrazione. La @sec:what-lean-checks lo ha usato per trovare `sorry`. Ecco il risultato su alcuni teoremi di questo capitolo e di Mathlib:

```lean
theorem F4.and_swap2 (p q : Prop) (h : p ∧ q) : q ∧ p := ⟨h.2, h.1⟩
#print axioms F4.and_swap2
theorem F4.funext_use : (fun x : ℕ => 0 + x) = (fun x => x) := by
  funext x
  simp
#print axioms F4.funext_use
#print axioms Nat.add_comm
#print axioms Nat.Prime.two_le
#print axioms Classical.em
#print axioms irrational_sqrt_two
```

```text
'F4.and_swap2' does not depend on any axioms
'F4.funext_use' depends on axioms: [propext, Quot.sound]
'Nat.add_comm' does not depend on any axioms
'Nat.Prime.two_le' depends on axioms: [propext]
'Classical.em' depends on axioms: [propext, Classical.choice, Quot.sound]
'irrational_sqrt_two' depends on axioms: [propext, Classical.choice, Quot.sound]
```

La @fig:tac-axioms mette questi risultati in una tabella. La dimostrazione di `F4.funext_use` usa `Quot.sound` attraverso `funext`, e `propext` attraverso un lemma che `simp` usa. Una dimostrazione che non usa nessun assioma è costruttiva in senso stretto: è un calcolo. Gran parte di Mathlib usa tutti e tre, perché Mathlib usa liberamente il terzo escluso, come faceva F1. L'elenco dice quali dimostrazioni sono costruttive, e mostra `sorry` e qualsiasi altro assioma che una dimostrazione porti con sé. Non dice se l'enunciato è quello che intendevi.

::: figure fig:tac-axioms {fig=f4-tac-axioms width=1.0}
Gli assiomi usati da otto teoremi, come li riporta `#print axioms`. Un punto pieno significa che il teorema usa l'assioma. Due dimostrazioni non ne usano nessuno, e quattro usano tutti e tre. L'ultima riga, una dimostrazione con `native_decide`, usa anche un assioma che rappresenta codice compilato.
:::

## decide e native_decide

Alcuni enunciati possono essere decisi con un calcolo: un enunciato su numeri piccoli, o su un insieme finito. La tattica `decide` trova l'istanza di `Decidable` dell'enunciato, e il kernel la valuta fino a `true`. Il kernel è lento in questo, poiché calcola con termini, e funziona solo su dati piccoli. La tattica `native_decide` compila lo stesso calcolo in codice macchina e lo esegue.

```lean
theorem F4.prime_97 : Nat.Prime 97 := by decide
theorem F4.prime_big : Nat.Prime 1000003 := by native_decide
theorem F4.prime_norm : Nat.Prime 1000003 := by norm_num
#print axioms F4.prime_97
#print axioms F4.prime_big
#print axioms F4.prime_norm
```

```text
'F4.prime_97' depends on axioms: [propext, Classical.choice, Quot.sound]
'F4.prime_big' depends on axioms: [propext, Classical.choice, Quot.sound, F4.prime_big._native.native_decide.ax_1_1]
'F4.prime_norm' depends on axioms: [propext, Classical.choice, Quot.sound]
```

La dimostrazione con `native_decide` ha un nuovo assioma. Il kernel non può eseguire codice macchina, quindi Lean aggiunge un assioma che dice che il calcolo compilato ha restituito `true`, e la dimostrazione lo usa. Questo assioma sposta il compilatore, e il codice che chiama, nella parte di cui bisogna fidarsi, nella @fig:tac-pipeline. La dimostrazione con `norm_num` non ha un assioma così: costruisce un certificato che il kernel controlla, quindi ha bisogno solo dei tre assiomi standard. Mathlib non accetta `native_decide` nelle sue dimostrazioni.

::: check chk:tac-kernel
1. Una nuova tattica ha un errore e produce un termine di dimostrazione sbagliato. Che cosa succede quando la usi?
2. Perché il motore confronta il tipo del termine con l'enunciato, invece di limitarsi a controllare che il termine abbia un tipo?
3. Un teorema usa `Classical.choice`. Ne segue che la sua dimostrazione non è costruttiva?
:::
