---
title: Soluzioni
source: content/F7-type-theory/12-lean-kernel/solutions.md
source_hash: "07efb79b"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:lkern-role
1. Il kernel. L'elaboratore passa il termine a `addDecl`, il kernel ne ricava il tipo e lo confronta con il tipo dichiarato, il confronto fallisce e la dichiarazione non entra nell'ambiente.
2. Ogni dichiarazione passa dal kernel, quindi un bug nel kernel può far passare un enunciato falso. Un bug nell'elaboratore può solo far fallire una dimostrazione. Più il kernel è piccolo, meno codice c'è da leggere e di cui fidarsi.
:::

::: answer chk:lkern-expressions
1. `lam a (sort zero) (lam b (sort zero) (bvar 1))`. `Prop` è `Sort 0`, e `a` è `bvar 1` perché tra `a` e il suo legatore ce n'è un altro, quello di `b`.
2. La rifiuta. Prima del controllo il kernel verifica che il tipo e il valore non contengano `mvar`, e la dichiarazione non entra nell'ambiente.
:::

::: answer chk:lkern-checking
1. Passo 3: `whnf_core` esegue il passo β a sinistra, e il test rapido trova lo stesso termine `OfNat.ofNat Nat 3 (instOfNatNat 3)` su entrambi i lati. Il secondo è il passo 9, η per strutture: il lato sinistro è il costruttore `Prod.mk` applicato a due proiezioni, e il lato destro è la variabile `p`.
2. La risposta del passo 4 dipende solo dai tipi: se $h_1$ e $h_2$ hanno tipi uguali che sono proposizioni, le dimostrazioni sono uguali, quali che siano. Confrontarle costerebbe solo tempo, dato che una dimostrazione può essere un termine grande.
:::

::: answer chk:lkern-quotients
1. `Quot.ind` costruisce una dimostrazione della proposizione $P\,q$. Due dimostrazioni qualsiasi di una proposizione sono già uguali per definizione per il passo 4 della @def:lkern-defeq, quindi la regola non cambia mai il risultato del controllo.
2. `Quot.sound` si usa una volta, per costruire $\mathrm{Quot.sound}\,h$, la dimostrazione a cui si applica `congrArg e`; non prende parte al confronto dei tipi. La regola di `Quot.lift` è il passo 3 della lista nella dimostrazione.
:::

::: answer chk:lkern-axioms
1. `propext`, per $U\,x = V\,x$, e `Quot.sound`, tramite l'estensionalità funzionale, per $U = V$. `Classical.choice` non serve in questo passo.
2. Dopo la riscrittura di $U$ in $V$, il termine $\mathrm{choose}\,h_U$ diventa $\mathrm{choose}\,h'$, dove $h'$ è $h_U$ trasportato lungo l'equazione, un termine diverso da $h_V$. La dimostrazione richiede che questo elemento sia $v = \mathrm{choose}\,h_V$. $h'$ e $h_V$ dimostrano tutte e due $\exists x,\ V\,x$, quindi l'irrilevanza delle dimostrazioni, passo 4 della @def:lkern-defeq, le rende uguali per definizione, e `rfl` chiude l'obiettivo.
:::

::: answer chk:lkern-print-axioms
1. Il suo tipo `(N → N) → N → N` nomina `N`, e il tipo di una dichiarazione è uno dei suoi usi. `N` è un assioma, e un assioma raggiunge sé stesso con una catena di zero usi.
2. $D(d)$ è vuoto, quindi le dichiarazioni senza assiomi formano un ambiente che il kernel accetta e che contiene $d$: il teorema vale nella teoria dei tipi di Lean senza nessun assioma.
:::

::: answer chk:lkern-trust
1. `native_decide` introduce un nuovo assioma nel termine della dimostrazione, e `#print axioms` trova ogni assioma che il termine raggiunge. `debug.skipKernelTC` non cambia nulla nel termine: la dichiarazione entra nell'ambiente con il suo valore, non controllato, e `#print axioms` legge il termine, non la storia del controllo.
2. La parte 4: il controllo decide una relazione che non è transitiva, quindi un termine ben tipato il cui tipo richiede una catena di conversioni può essere rifiutato. La parte 3 dice che nessun controllo decidibile può evitarlo.
:::

## Soluzioni

::: solution exr:lkern-expr-succ
Con `set_option pp.all true`, Lean 4.36.0 stampa il termine come

```text
fun (x : Nat) =>
  @HAdd.hAdd.{0, 0, 0} Nat Nat Nat (@instHAdd.{0} Nat instAddNat) x
    (@OfNat.ofNat.{0} Nat (nat_lit 1) (instOfNatNat (nat_lit 1)))
```

Quindi l'albero è `lam x (const Nat [])` su una spina di sei applicazioni con testa `const HAdd.hAdd [0, 0, 0]`. I suoi argomenti sono `const Nat []` tre volte, l'istanza `app (app (const instHAdd [0]) (const Nat [])) (const instAddNat [])`, la variabile `bvar 0`, e il numerale `app (app (app (const OfNat.ofNat [0]) (const Nat [])) (lit (natVal 1))) (app (const instOfNatNat []) (lit (natVal 1)))`. I nodi `Nat`, `HAdd.hAdd`, `instHAdd`, `instAddNat`, `OfNat.ofNat` e `instOfNatNat` sono `const`, il nodo `bvar` è `x`, e i due nodi `lit` sono il letterale grezzo 1, stampato `nat_lit 1`.
:::

::: solution exr:lkern-beta-rfl
Il primo è il passo β, passo 1 della @def:lkern-whnf, e il secondo il passo ζ, passo 2. Entrambi appartengono a `whnf_core`, quindi il controllo della @def:lkern-defeq li usa al passo 3. Lì il lato sinistro si riduce a `OfNat.ofNat Nat 3 (instOfNatNat 3)`, lo stesso termine del lato destro, e il test rapido lo accetta.
:::

::: solution exr:lkern-print-small
`t1` è `Or.inl hp`. Le sue costanti sono `Or` e `Or.inl`, un tipo induttivo e il suo costruttore, i cui tipi non nominano nessun assioma, quindi `'t1' does not depend on any axioms`. `t2` usa `Classical.em`, quindi eredita i suoi tre assiomi, e le altre costanti, `Or.elim`, `id` e `absurd`, non ne aggiungono nessuno: `'t2' depends on axioms: [propext, Classical.choice, Quot.sound]`. Lean 4.36.0 stampa queste due righe.
:::

::: solution exr:lkern-heights
In Lean 4.36.0, `a` ha altezza 2: il suo valore `OfNat.ofNat Nat 1 (instOfNatNat 1)` nomina `instOfNatNat`, di altezza 1, e `OfNat.ofNat`, un `abbrev`, che non conta. `b` ha altezza 3, da `a` e da `instAddNat`, entrambi di altezza 2, e `c` ha altezza 4. Quindi `c` ha l'altezza maggiore.

Nel controllo di `c ≡ b`, i passi da 1 a 4 non rispondono: le costanti differiscono, e `Nat` non è una proposizione. Al passo 5 entrambe le teste sono definizioni regolari, e `c` ha l'altezza maggiore, quindi il kernel espande `c` in `b`. Il test rapido trova poi `b` e `b` uguali. Il kernel non espande mai `b`, e quindi nemmeno `a`. Lean accetta `example : c = b := rfl`.
:::

::: solution exr:lkern-eta-pair
Nel sorgente `p.1` è `Prod.fst p`, una definizione il cui valore è la proiezione `proj Prod 0 p`. Per `p ≡ (p.1, p.2)`, i passi da 1 a 8 non rispondono: `p` è una variabile, il lato destro ha il costruttore `Prod.mk` in testa, e nessun passo δ si applica a nessuna delle due teste. Il passo 9, η per strutture, confronta `Prod.fst p` con `proj Prod 0 p` e `Prod.snd p` con `proj Prod 1 p`, e ogni confronto riesce dopo un passo δ.

Per le due funzioni, il test rapido del passo 1 confronta due λ-termini parte per parte. I domini sono entrambi `Nat × Nat`, e i corpi sono `q` e `(q.1, q.2)` per una nuova variabile `q`, che è di nuovo il primo controllo. Quindi entrambi i controlli usano η per strutture, e nessuno usa η per funzioni, dato che entrambi i lati del secondo sono λ-termini. La regola η per funzioni serve quando un lato non è un λ-termine, come in `f ≡ fun x => f x` con una variabile `f`.
:::

::: solution exr:lkern-axioms-std
`Nat.add_comm` si dimostra per induzione sul secondo argomento, con i lemmi `Nat.zero_add` e `Nat.succ_add`, anch'essi dimostrati per induzione. L'induzione si compila nel ricursore di `Nat`, e le riscritture diventano `Eq.mpr` e `congrArg`. Nessuna di queste costanti raggiunge un assioma, quindi la lista è vuota.

In `Classical.em`, `Classical.choice` entra tramite `choose` e `choose_spec`, che definiscono $u$, $v$ e le loro proprietà. `propext` entra in `hpred`, dove dalle due implicazioni dà $U\,x = V\,x$. `Quot.sound` entra tramite `funext`, che trasforma queste equazioni in $U = V$ (@thm:lkern-funext).
:::

::: solution exr:lkern-funext-steps
Non sono uguali per definizione. Il controllo confronta i corpi `0 + n` e `n` per una variabile `n`, e `Nat.add 0 n` è bloccato, poiché `Nat.add` fa ricorsione sul secondo argomento. Lean rifiuta `rfl` per `f = g`.

La dimostrazione è il termine del @thm:lkern-funext con $E\,k\,k' := \forall x,\ k\,x = k'\,x$, $e := \lambda q\,x.\,\mathrm{Quot.lift}\,(\lambda k.\,k\,x)\,(\lambda k\,k'\,p.\,p\,x)\,q$ e $h := \mathrm{Nat.zero\_add}$, che ha tipo $\forall n,\ 0 + n = n$, cioè $E\,f\,g$ dopo passi β. Il termine $\mathrm{congrArg}\,e\,(\mathrm{Quot.sound}\,h)$ ha tipo $e\,(\mathrm{Quot.mk}\,E\,f) = e\,(\mathrm{Quot.mk}\,E\,g)$, e il kernel lo confronta con $f = g$. Entrambi hanno in testa `Eq`, quindi il passo 7 confronta gli argomenti. A sinistra, un passo β trasforma $e\,(\mathrm{Quot.mk}\,E\,f)$ nel λ-termine $\lambda x.\,\mathrm{Quot.lift}\,(\lambda k.\,k\,x)\,(\ldots)\,(\mathrm{Quot.mk}\,E\,f)$. Qui $f$ è un λ-termine, quindi il test rapido confronta i corpi, senza η per funzioni. Il passo ι di `Quot.lift` dà $(\lambda k.\,k\,x)\,f$, e due passi β danno $0 + x$, il corpo di $f$. Il lato destro è analogo con $g$ e $x$. In Lean, con i `let` della libreria espliciti:

```lean
theorem funext' {α : Sort u} {β : α → Sort v} {f g : (x : α) → β x}
    (h : ∀ x, f x = g x) : f = g :=
  let eqv (f g : (x : α) → β x) : Prop := ∀ x, f x = g x
  let extfunApp (q : Quot eqv) (x : α) : β x :=
    Quot.lift (fun (f : (x : α) → β x) => f x) (fun _ _ h => h x) q
  congrArg extfunApp (Quot.sound h)

theorem zfun : (fun n : Nat => 0 + n) = (fun n => n) := funext Nat.zero_add
```

`#print axioms` dà `[Quot.sound]` per entrambi.
:::

::: solution exr:lkern-quot-iota
$F\,(\mathrm{Quot.mk}\,r\,7)$ è $\mathrm{Quot.lift}\,(\lambda n.\,n \% 2)\,h\,(\mathrm{Quot.mk}\,r\,7)$. Il passo ι dell'@eq:lkern-quot-iota dà $(\lambda n.\,n \% 2)\,7$, e un passo β dà $7 \% 2$. È `HMod.hMod 7 2`, che i passi δ espandono in `Nat.mod 7 2`, e l'aritmetica della @prop:lkern-nat-literals dà il letterale 1. Il lato destro `1` si espande nello stesso letterale, quindi `rfl` riesce.

Per una variabile `q`, il termine $\mathrm{Quot.lift}\,(\lambda n.\,n \% 2)\,h\,q$ è in forma normale debole: il passo ι richiede `Quot.mk` nell'ultimo argomento, e `q` è una variabile. Nessun passo della @def:lkern-defeq lo mette in relazione con il letterale 1, quindi Lean rifiuta `rfl`. Né si può dimostrare `F q = 1` per ogni `q`, con `Quot.ind` o altrimenti, dato che $F\,(\mathrm{Quot.mk}\,r\,8) = 0$.
:::

::: solution exr:lkern-read-export
Le espressioni da 19 a 21 sono `s z`, `s (s z)` e `P (s (s z))`, e 23 è `P two`. La riga 24 è il tipo Π con il legatore `h`, il nome 16, di tipo 21 e corpo 23. Il corpo non usa `bvar 0`, quindi questa è la freccia `P (s (s z)) → P two`. La riga 25 è `fun h : P (s (s z)) => h`, con corpo `bvar 0`. L'ultima riga è il teorema con nome 15, di tipo 24 e valore 25: è `two_eq`. Le tabelle sono separate, quindi il nome 16 e l'espressione 16 sono oggetti diversi. Per controllarlo, il kernel ricava il tipo `P (s (s z)) → P (s (s z))` del valore e lo confronta con 24, e per questo serve `P (s (s z)) ≡ P two`: δ `two`, δ `twice`, β e β, la traccia della @sec:lkern-print-axioms.
:::

::: solution exr:lkern-native-decide
Per `theorem nd : (12345 : Nat) * 6789 = 83810205 := by native_decide`, Lean 4.36.0 stampa `'nd' depends on axioms: [nd._native.native_decide.ax_1_1]`. L'assioma ha tipo `decide (12345 * 6789 = 83810205) = true`, e il valore di `nd` è `of_decide_eq_true` applicato all'istanza `instDecidableEqNat` e all'assioma. `checkaxioms` rifiuta `nd` perché l'assioma non è uno dei tre (@prop:m3l-axioms-check). L'enunciato è vero, ma la sua dimostrazione si basa su un'esecuzione del compilatore, che il kernel non ha controllato. Un enunciato falso: con `def liar (n : Nat) : Bool := true` e `@[implemented_by liar] def g (n : Nat) : Bool := false`, `native_decide` dimostra `g 0 = true`, mentre `rfl` dimostra `g 0 = false`, e le due danno `False`. L'attributo `implemented_by` lo rende possibile.
:::

::: solution exr:lkern-compute-axioms
Prendi il file

```lean
theorem c1 : 2 + 2 = 4 := rfl
theorem c2 (f : Nat → Nat) : (fun x => f x + 0) = f := funext fun _ => rfl
theorem c3 (p : Prop) : p ∨ ¬p := Classical.em p
```

Compilalo con `lean Cmp.lean -o Cmp.olean` ed esportalo con `LEAN_PATH=. leanexport Cmp -- c1 c2 c3 > cmp.ndjson`, che scrive 3672 righe con 160 dichiarazioni. Poi `lkern -axioms -only c1,c2,c3 cmp.ndjson` stampa

```text
read 3672 lines, 160 declarations
'c1' does not depend on any axioms
'c2' depends on axioms: [Quot.sound]
'c3' depends on axioms: [propext, Classical.choice, Quot.sound]
```

e `#print axioms` in Lean 4.36.0 stampa le stesse tre righe. `c1` si controlla con l'aritmetica sui letterali, `c2` usa `funext` e quindi `Quot.sound`, e `c3` usa `Classical.em`. `lkern -check cmp.ndjson` si ferma subito con `stopped: Eq has universe parameters`. L'esportazione elenca prima le dipendenze, e `Eq` è la prima dichiarazione fuori dal frammento dell'@alg:lkern-check, che non ha parametri di universo né tipi induttivi.
:::

::: solution exr:lkern-diaconescu-lean
Questa dimostrazione usa `Classical.choose` e `Classical.choose_spec` al posto di `Classical.em`:

```lean
theorem diaconescu (p : Prop) : p ∨ ¬p := by
  let U : Prop → Prop := fun x => x = True ∨ p
  let V : Prop → Prop := fun x => x = False ∨ p
  have exU : ∃ x, U x := ⟨True, Or.inl rfl⟩
  have exV : ∃ x, V x := ⟨False, Or.inl rfl⟩
  have hu : U (Classical.choose exU) := Classical.choose_spec exU
  have hv : V (Classical.choose exV) := Classical.choose_spec exV
  -- if p holds, U = V, so the two choices are equal
  have same : p → Classical.choose exU = Classical.choose exV := by
    intro hp
    have hUV : U = V := funext fun x =>
      propext ⟨fun _ => Or.inr hp, fun _ => Or.inr hp⟩
    have hch : ∀ (eU : ∃ x, U x) (eV : ∃ x, V x),
        Classical.choose eU = Classical.choose eV := by
      rw [hUV]; intro _ _; rfl
    exact hch exU exV
  rcases hu with hu | hp
  · rcases hv with hv | hp
    · right
      intro hp
      have e := same hp
      rw [hu, hv] at e
      exact e ▸ trivial
    · exact Or.inl hp
  · exact Or.inl hp
```

Lean 4.36.0 la accetta, e `#print axioms diaconescu` stampa `[propext, Classical.choice, Quot.sound]`. Il `rfl` dopo `rw [hUV]` è l'irrilevanza delle dimostrazioni: entrambi i lati sono `choose` di una dimostrazione di $\exists x,\ V\,x$. L'ultima riga trasforma $\mathrm{True} = \mathrm{False}$ in una dimostrazione di `False`.
:::

::: solution exr:lkern-diaconescu-bool
Sia $U\,b := (b = \mathrm{true}) \vee p$ e $V\,b := (b = \mathrm{false}) \vee p$. Valgono per `true` e per `false` grazie alle loro parti sinistre, e la scelta dà $u$ e $v$ con $U\,u$ e $V\,v$. Se $p$ vale, $U\,b \leftrightarrow V\,b$ per ogni $b$, `propext` dà $U\,b = V\,b$, l'estensionalità funzionale dà $U = V$, e come nella dimostrazione del @thm:lkern-diaconescu, l'irrilevanza delle dimostrazioni dà $u = v$. Se vale la parte destra di $U\,u$ o di $V\,v$, allora vale $p$. Altrimenti $u = \mathrm{true}$ e $v = \mathrm{false}$, e $u \neq v$, quindi $\neg p$.

Solo il passo $u \neq v$ cambia: `true` e `false` sono costruttori distinti di `Bool`, e `Bool.noConfusion` confuta `true = false`, senza passare per una dimostrazione di `False`. Questa dimostrazione usa comunque `propext`: $U\,b$ e $V\,b$ sono proposizioni diverse, non uguali per definizione, e per $U = V$ devono essere uguali; non dimostriamo che `propext` serva in ogni dimostrazione. In Lean 4.36.0 questa versione dipende da `[propext, Classical.choice, Quot.sound]`.
:::

::: solution exr:lkern-funext-proof
Nella dimostrazione del @thm:lkern-funext, il kernel trasforma $e\,(\mathrm{Quot.mk}\,E\,f)$ con passi β, ι e β in $\lambda x.\,f\,x$, e gli stessi passi trasformano $e\,(\mathrm{Quot.mk}\,E\,g)$ in $\lambda x.\,g\,x$. Due λ-termini si confrontano sui corpi, quindi senza η per funzioni il tipo del termine è uguale per definizione a $(\lambda x.\,f\,x) = (\lambda x.\,g\,x)$, e il termine dimostra questa equazione.

Supponiamo che $f = \lambda x.\,f\,x$ sia dimostrabile per ogni $f$. Allora $f = \lambda x.\,f\,x = \lambda x.\,g\,x = g$, per il termine di prima e per simmetria e transitività, quindi `funext` vale. Viceversa, supponiamo `funext`. Poiché $(\lambda y.\,f\,y)\,x$ si riduce a $f\,x$ per un passo β, $\lambda x.\,\mathrm{rfl}$ dimostra $\forall x,\ f\,x = (\lambda y.\,f\,y)\,x$, e `funext` dà $f = \lambda x.\,f\,x$.
:::

::: solution exr:lkern-axiom-closure-go
Sia $G$ il grafo i cui archi sono gli usi della @def:lkern-axiom-dependency, che `Deps` elenca. Allora $D(d)$ è l'insieme degli assiomi raggiungibili da $d$ in $G$. Il metodo di Tarjan produce le componenti fortemente connesse in modo che una componente venga dopo ciascuna componente a cui ha un arco. Per una componente $C$, il programma prende come $S(C)$ gli assiomi in $C$ insieme a $S(C')$ per ogni componente $C'$ con un arco da $C$.

Dimostriamo $S(C) = D(d)$ per ogni $d$ in $C$, per induzione sull'ordine di uscita. Ogni $C'$ con un arco da $C$ viene prima di $C$, quindi $S(C') = D(d')$ per i suoi elementi $d'$. Un cammino da $d$ o resta in $C$ o ne esce con un arco verso qualche $C'$. Quindi un assioma raggiungibile da $d$ è in $C$ o in qualche $D(d')$, ed è in $S(C)$. Viceversa, gli elementi di $C$ si raggiungono a vicenda, e con l'arco raggiungono ogni $C'$, quindi ogni elemento di $S(C)$ è raggiungibile da $d$. Un assioma è nella propria componente e raggiunge sé stesso. Il programma ordina ogni insieme con `Cmp`, che è `Name.lt` (@prop:lkern-print-axioms), e lo stampa nella stessa forma.
:::

::: solution exr:lkern-eta-structure-proof
Sia $s = S.\mathrm{mk}\,\vec{p}\,(\mathrm{proj}\,S\,0\,t) \dots (\mathrm{proj}\,S\,(n-1)\,t)$. Prima supponiamo che la testa di $t$ sia una definizione. Al passo 5 la testa di $s$ è un costruttore e la testa di $t$ è una definizione, quindi il kernel espande $t$. Sia $t_0 = t$, e sia $t_{j+1}$ il termine $t_j$ dopo un passo δ e `whnf_core`, fino a $t_k$, la cui testa non è una definizione. Dimostriamo per induzione su $k - j$ che il controllo dimostra $t_j \equiv s$. Per $j = k$, il controllo raggiunge il passo 9 con $t_k$, e confronta $\mathrm{proj}\,S\,i\,t$ con $\mathrm{proj}\,S\,i\,t_k$. Sono due proiezioni dello stesso campo, e il passo 6 confronta $t$ con $t_k$, che gli stessi $k$ passi δ collegano. Per $j < k$, il controllo di $t_j \equiv s$ richiede un passo δ per passare al controllo di $t_{j+1} \equiv s$, che riesce per induzione.

Ora sia la forma normale debole di $t$ uguale a $S.\mathrm{mk}\,\vec{p}\,\vec{a}$. Dopo i passi δ entrambi i lati hanno in testa $S.\mathrm{mk}$, e il passo 7 confronta gli argomenti. I parametri sono uguali. Il campo $i$ di $s$ è $\mathrm{proj}\,S\,i\,t$, che gli stessi passi δ e il passo di proiezione della @def:lkern-whnf riducono a $a_i$. Quindi gli argomenti sono uguali, e il controllo riesce.
:::

::: solution exr:lkern-diaconescu1975
I due insiemi sono sottoinsiemi di $\{0, 1\}$, formati per separazione con la formula $p$. Si ha $0 \in A$ e $1 \in B$, quindi entrambi non sono vuoti, e l'assioma della scelta dà $f$ su $\{A, B\}$ con $f(A) \in A$ e $f(B) \in B$. Se $f(A) = 1$, allora $1 = 0 \vee p$, quindi $p$. Se $f(B) = 0$, allora $p$ nello stesso modo. Altrimenti $f(A) = 0$ e $f(B) = 1$. Se $p$ valesse, allora $A = \{0, 1\} = B$ per estensionalità, e $f(A) = f(B)$, una contraddizione; quindi $\neg p$. In ogni caso $p \vee \neg p$, e l'argomento non usa il terzo escluso: ogni distinzione per casi si basa sull'uguaglianza di due elementi di $\{0, 1\}$, che è decidibile.

L'assioma di estensionalità degli insiemi prende il posto sia di `propext` che di `funext`: rende $A$ e $B$ uguali quando hanno gli stessi elementi, come `propext` e `funext` rendono $U$ e $V$ uguali. Poiché $f$ è una funzione sugli insiemi, $f(A)$ dipende solo da $A$; in Lean questo passo richiedeva l'irrilevanza delle dimostrazioni. Goodman e Myhill diedero questa dimostrazione per la teoria degli insiemi costruttiva [@goodman1978].
:::

::: solution exr:lkern-carneiro2019
Prendiamo il termine $\mathrm{id}_\alpha\,(\mathrm{id}_\beta\,e)$, dove $\mathrm{id}_\tau : \tau \to \tau$. Il controllo accetta $\mathrm{id}_\beta\,e$ al tipo $\beta$, poiché $e : \gamma$ e $\gamma \Leftrightarrow \beta$. Poi accetta $\mathrm{id}_\alpha\,(\mathrm{id}_\beta\,e)$ al tipo $\alpha$, poiché $\beta \Leftrightarrow \alpha$. Il termine si riduce con un passo δ e un passo β a $\mathrm{id}_\alpha\,e$. Per questo termine il controllo richiede $\gamma \Leftrightarrow \alpha$, che non vale, quindi rifiuta il termine al tipo $\alpha$, e a ogni tipo. Quindi la riduzione non conserva i tipi per la relazione che il kernel decide, benché lo faccia per l'uguaglianza definizionale, che è transitiva. È l'esempio della Sezione 3.1.2 di Carneiro [@carneiro2019], e la @sec:cic-limits dà tipi $\alpha$, $\beta$ e $\gamma$ di questo genere.
:::
