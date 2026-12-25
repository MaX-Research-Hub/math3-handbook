---
title: "Inferenza del tipo, riduzione ed uguaglianza definizionale"
source: content/F7-type-theory/12-lean-kernel/03-lkern-checking.md
source_hash: "2f7a33bd"
translator: agent
reviewed_by: ""
---

Il kernel di Lean ha tre funzioni che si chiamano a vicenda: una inferisce il tipo di un'espressione, una porta un'espressione in forma normale debole di testa e una decide l'uguaglianza definizionale. Sono i tre algoritmi del Capitolo 9 (@alg:cic-kernel, @alg:cic-whnf, @alg:cic-defeq), con più riduzioni, più equazioni e qualche scorciatoia per i numeri.

## Inferenza del tipo

L'inferenza segue i costruttori della @def:lkern-expression, come nell'@alg:cic-kernel. Una costante ha il tipo della sua dichiarazione, con i livelli del nodo `const` al posto dei parametri di livello. Un legatore si apre con una nuova variabile libera, e poi il risultato si richiude. Un'applicazione `app f a` richiede il tipo di `f` in forma normale debole di testa, un tipo Π $\Pi x{:}A.\,B$, e il tipo di `a` deve essere uguale per definizione ad $A$. Una proiezione `proj S i e` richiede il tipo di `e` in forma normale debole di testa, un'applicazione della struttura `S` ai suoi parametri, e prende il tipo del campo $i$ dall'unico costruttore di `S`. Ogni definizione locale `letE x A v b` controlla `v : A` e prosegue con il corpo, dove $x$ è una nuova variabile libera che ha con sé il valore `v`.

Dentro il test di uguaglianza definizionale, il kernel ha bisogno solo di un tipo, quindi dà per buono che il termine sia ben tipato e salta il test su ciascun argomento.

## Forma normale debole di testa

::: definition def:lkern-whnf (Forma normale debole di testa in Lean) {lean="none: the steps for recursors, projections and literals on Lean.Expr need the full kernel environment, which is long to write"}
Il kernel porta un'espressione $e$ in forma normale debole di testa ripetendo il primo passo che si applica, finché non se ne applica più nessuno:

1. β: $(\lambda x{:}A.\,b)\,a\,\vec{c} \to b[x := a]\,\vec{c}$;
2. ζ: $(\mathrm{let}\ x : A := v;\ b)\,\vec{c} \to b[x := v]\,\vec{c}$;
3. ι: un ricursore applicato a un costruttore, come nella @def:indt-recursor, e la regola di calcolo di `Quot.lift` e `Quot.ind` (@def:lkern-quot);
4. proiezione: $\mathrm{proj}\,S\,i\,(S.\mathrm{mk}\,\vec{p}\,\vec{a}) \to a_i$, il campo numero $i$;
5. aritmetica: `Nat.succ`, `Nat.add` e le altre operazioni della @prop:lkern-nat-literals applicate a letterali vengono sostituite dal letterale del risultato;
6. δ: una costante $c$ con un valore, definita come $c := t$, in testa viene sostituita con $t$, con i parametri di livello istanziati.

I metadati vengono eliminati a ogni passo. La funzione `whnf_core` del kernel prende solo i passi da 1 a 4; la funzione `whnf` prende tutti e sei.
:::

Un passo 6 è una **riduzione δ** e un passo 2 è una **riduzione ζ**. Il Capitolo 9 aveva β, δ e ι (@def:cic-judgement). Il passo ζ, nuovo in Lean, è il passo β di $(\lambda x{:}A.\,b)\,v$ con una differenza nella tipizzazione. Nel corpo di un `let`, la variabile $x$ è uguale a $v$ per definizione, quindi il corpo può aver bisogno del valore di $x$ per essere ben tipato. Per esempio, `let n := 2; (rfl : n = 2)` è ben tipato, ma `(fun n => (rfl : n = 2)) 2` non lo è, poiché nel λ-termine la variabile `n` non ha valore.

Nel passo 3, la premessa principale di un ricursore viene portata prima in forma normale debole di testa. Lì un letterale diventa un costruttore: $0$ diventa `Nat.zero` e $n + 1$ diventa `Nat.succ` applicato al letterale $n$ (@prop:lkern-nat-literals).

## Uguaglianza definizionale

::: definition def:lkern-defeq (Il controllo di uguaglianza definizionale di Lean)
Il kernel decide $t \equiv s$ con il primo di questi passi che dà una risposta:

1. un test rapido: la stessa espressione, o due sort, due λ-termini, due tipi Π o due letterali, confrontati parte per parte;
2. se $s$ è `Bool.true` e $t$ non ha variabili libere, rispondere sì se la forma normale debole di testa di $t$ è `Bool.true`, e altrimenti proseguire;
3. ridurre entrambi i lati con `whnf_core`, senza δ, e ripetere il test rapido;
4. irrilevanza delle dimostrazioni: se il tipo di $t$ è una proposizione, la risposta è se i tipi di $t$ e $s$ sono uguali;
5. δ pigra: espandere le definizioni sui due lati nell'ordine della @fig:lkern-lazy, finché le teste coincidono, con l'aritmetica sui letterali provata prima;
6. la stessa costante con livelli uguali, la stessa variabile libera, o due proiezioni dello stesso campo le cui strutture sono uguali;
7. due applicazioni con teste uguali e argomenti uguali;
8. η per le funzioni: confrontare $\lambda x{:}A.\,b$ con $f$ confrontando $b$ con $f\,x$;
9. η per strutture (@prop:lkern-eta-structure);
10. espandere un letterale stringa e confrontare;
11. se il tipo di $t$ è una struttura senza campi, rispondere sì quando i tipi sono uguali.
:::

::: lean def:lkern-defeq
:::

Sono i passi della funzione `is_def_eq_core` nel file `type_checker.cpp` di Lean 4.36.0, nel loro ordine. Il passo 2 è la strada di `decide`: il suo termine di prova dà a `Eq.refl true` il tipo `decide p = true`, e il passo 2 calcola `decide p` fino alla fine. I passi 1, 3 e da 5 a 8 fanno il lavoro dell'@alg:cic-defeq, reso più veloce. I passi 4, 9 e 11 sono nuovi: sono equazioni che nessuna riduzione dà. In Lean, `rfl` le dimostra tutte:

```lean
example : (fun x : Nat => x) 3 = 3 := rfl                -- β
example : (let y := 5; y + y) = 10 := rfl              -- ζ, then arithmetic
example : 2 + 2 = 4 := by decide                       -- step 2
example (p : Nat × Nat) : p = (p.1, p.2) := rfl        -- η for structures
example (u v : Unit) : u = v := rfl                    -- a structure with no fields
example (f : Nat → Nat) : f = fun x => f x := rfl      -- η for functions
example (p : Prop) (h1 h2 : p) : h1 = h2 := rfl        -- proof irrelevance
```

Lean 4.36.0 accetta ogni riga. La @fig:lkern-defeq segue il controllo su una coppia di termini.

::: figure fig:lkern-defeq {fig=f7-lkern-defeq width=1.0}
Il controllo di `(fun p : Nat × Nat => (p.1, p.2)) q ≡ q`, con `q` una variabile. Il passo β dà `(q.1, q.2)`, un costruttore applicato a due proiezioni, mentre `q` è in forma normale debole di testa. Nessun passo δ si applica e le teste differiscono, quindi il controllo arriva a η per strutture, che confronta `q.1` con `q.1` e `q.2` con `q.2`.
:::

::: proposition prop:lkern-eta-structure (η per strutture)
Sia $S$ una struttura: un tipo induttivo con un unico costruttore $S.\mathrm{mk}$, senza indici e senza argomenti ricorsivi, con $n$ campi. Se $t : S\,\vec{p}$, allora
$$ t \equiv S.\mathrm{mk}\,\vec{p}\,(\mathrm{proj}\,S\,0\,t) \dots (\mathrm{proj}\,S\,(n-1)\,t), $$ {#eq:lkern-eta-structure}
e il controllo della @def:lkern-defeq lo dimostra. Se $n = 0$, allora due termini qualsiasi di $S\,\vec{p}$ sono uguali per definizione.
:::

::: proof
Chiamiamo il lato destro $s$. Sia $t$ in forma normale debole di testa, senza una definizione in testa e diversa da un costruttore applicato, come una variabile; l'@exr:lkern-eta-structure-proof tratta gli altri casi. Allora il kernel arriva al passo 9 su $t$ e $s$: $s$ è un costruttore applicato a $n$ campi mentre $t$ non lo è, e i passi precedenti confrontano teste che differiscono. Il passo 9 verifica che $s$ sia il costruttore applicato a tutti i suoi parametri e campi, che $S$ abbia un unico costruttore, nessun indice e nessun campo ricorsivo, e che $t$ e $s$ abbiano tipi uguali. Entrambi hanno tipo $S\,\vec{p}$. Confrontiamo poi il campo $i$ di $s$, il termine $\mathrm{proj}\,S\,i\,t$, con $\mathrm{proj}\,S\,i\,t$, che è la stessa espressione. Quindi tutti i confronti riescono. Se $n = 0$, il passo 11 si applica a qualsiasi $t, t' : S\,\vec{p}$, poiché i loro tipi sono uguali.
:::

::: lean prop:lkern-eta-structure
:::

La regola **η per strutture** è l'@eq:lkern-eta-structure. Non è una riduzione: nessun passo della @def:lkern-whnf trasforma $t$ in $S.\mathrm{mk}\,\vec{p}\,\dots$, né il contrario. Lean richiede le condizioni della proposizione perché per un tipo con due costruttori, o con indici, l'equazione sarebbe falsa: un termine `b : Bool` non è uguale a un singolo costruttore.

::: proposition prop:lkern-proof-irrelevance (Irrilevanza della dimostrazione nel kernel)
1. Se $p$ è una proposizione e $h_1, h_2 : p$, il controllo della @def:lkern-defeq risponde $h_1 \equiv h_2$ al passo 4, dopo aver inferito i tipi di $h_1$ e $h_2$, e senza guardare le dimostrazioni.
2. Se $h_1 : p$ e $h_2 : q$ con $p \not\equiv q$, risponde che $h_1 \not\equiv h_2$.
:::

::: proof
Il passo 4 inferisce il tipo $p$ di $h_1$ e chiede se $p$ è una proposizione, cioè se il tipo di $p$ si riduce a `Sort 0`. In tal caso risponde alla domanda $p \equiv q$ per il tipo $q$ di $h_2$, e la risposta di questo test è la risposta per $h_1 \equiv h_2$. Nella parte 1, $q$ è $p$, e il test rapido risponde sì. Nella parte 2 il test risponde no, e il controllo si ferma con questa risposta. In nessun caso il controllo confronta $h_1$ con $h_2$.
:::

::: lean prop:lkern-proof-irrelevance
:::

La parte 1 è la @prop:univ-irrelevance, vista dal kernel. Con l'eliminazione grande di `Acc`, questa regola rende l'uguaglianza definizionale indecidibile [@carneiro2019], quindi il controllo di Lean è corretto ma non completo (@sec:cic-limits).

## Espansione pigra per altezza

Quando entrambi i lati del passo 5 hanno una definizione in testa, il kernel deve scegliere quale espandere. Legge i suggerimenti della @def:lkern-environment. Se sono entrambe regolari, espande prima quella di altezza maggiore. Se le altezze sono uguali ed entrambi i lati hanno la stessa testa, confronta prima gli argomenti ed espande entrambi solo se il confronto fallisce. Una definizione con il suggerimento `abbrev` si espande prima di una regolare, e una con il suggerimento `opaque`, come ogni teorema, dopo. È la regola dell'@alg:cic-defeq, passo 3.

La regola è un'euristica: una definizione di altezza maggiore è costruita a partire da quelle di altezza minore, quindi espanderla prima rende i due lati più simili (@fig:lkern-lazy). Un altro ordine darebbe la stessa risposta, poiché i passi δ conservano l'uguaglianza definizionale, ma potrebbe richiedere molti più passi.

::: figure fig:lkern-lazy {fig=f7-lkern-lazy width=1.0}
Espansione pigra per altezza in due controlli, con `two := twice s z`. A sinistra, `two ≡ s (s z)`: il lato destro non ha una definizione in testa, quindi il kernel espande `two`, poi `twice`, e fa due passi β. A destra, `two ≡ twice s z`: il lato sinistro ha l'altezza maggiore, quindi `two` viene espanso prima. I due lati hanno poi la stessa testa, `twice`, e i loro argomenti sono uguali, quindi `twice` non viene mai espanso.
:::

## Letterali e aritmetica

::: proposition prop:lkern-nat-literals (Letterali e aritmetica nel kernel) {lean="none: the statement is about the checks of the kernel on literals, which a statement in Lean cannot express"}
Leggiamo il letterale `natVal n` come $\mathrm{Nat.succ}^n\,\mathrm{Nat.zero}$, e `strVal s` come `String.ofList` della lista di `Char.ofNat c` per i punti di codice $c$ di $s$. Allora:

1. un letterale ha tipo `Nat` o `String`, e il kernel lo trasforma in questo termine quando un ricursore o una proiezione richiede un costruttore;
2. su due letterali $a$ e $b$, il kernel sostituisce `Nat.add a b` con il letterale del risultato, calcolato sui numeri in binario. Fa lo stesso per `Nat.succ a` e per `Nat.sub`, `Nat.mul`, `Nat.div`, `Nat.mod`, `Nat.gcd`, `Nat.beq`, `Nat.ble`, `Nat.land`, `Nat.lor`, `Nat.xor`, `Nat.shiftLeft`, `Nat.shiftRight` e `Nat.pow`;
3. ogni sostituzione nella parte 2 dà un termine uguale per definizione a quello che sostituisce nelle regole senza la sostituzione.
:::

::: proof
Le parti 1 e 2 descrivono le funzioni `infer_lit`, `nat_lit_to_constructor`, `string_lit_to_constructor` e `reduce_nat` del kernel. Per la parte 3, prendiamo `Nat.add`, definita per ricorsione sul secondo argomento: $a + 0 = a$ e $a + \mathrm{succ}\,b = \mathrm{succ}\,(a + b)$. Dimostriamo che $\mathrm{Nat.add}\,a\,b \equiv \mathrm{succ}^{a+b}\,\mathrm{zero}$ per induzione su $b$. La definizione si compila nel ricursore di `Nat` (@prop:indt-compile). Per $b = 0$, i passi δ, β e ι danno $a$. Per $b + 1$, gli stessi passi danno $\mathrm{succ}\,(\mathrm{Nat.add}\,a\,b)$ e per ipotesi induttiva questo è $\mathrm{succ}\,(\mathrm{succ}^{a+b}\,\mathrm{zero})$. `Nat.mul`, `Nat.pow` e `Nat.beq` sono definite allo stesso modo per ricorsione strutturale, e vale la stessa induzione. `Nat.div` e `Nat.mod` fanno ricorsione su un argomento carburante maggiore del dividendo, e l'induzione è sul carburante. `Nat.gcd` è definita per ricorsione ben fondata, e l'induzione è sulla sua misura. I passi δ raggiungono `Acc.rec`, la cui premessa principale è una dimostrazione chiusa che si riduce ad `Acc.intro` una volta espansi i teoremi che contiene. Il kernel calcola gli stessi valori in binario, quindi ogni sostituzione è d'accordo con la riduzione.
:::

La parte 3 è un teorema sulle definizioni in `Init`, e il kernel non lo verifica: ci si fida che il codice di `reduce_nat` calcoli quello che calcolano le definizioni. Il guadagno è grande: il termine unario di un numerale con 40 cifre ha almeno $10^{39}$ simboli. Altre operazioni, come `Nat.log2`, non hanno una scorciatoia e vengono espanse.

::: check chk:lkern-checking
1. Quale passo della @def:lkern-defeq dimostra `(fun x : Nat => x) 3 = 3` con `rfl`? Quale dimostra `(p.1, p.2) = p` per `p : Nat × Nat`?
2. Perché il kernel non confronta le due dimostrazioni nella @prop:lkern-proof-irrelevance?
:::
