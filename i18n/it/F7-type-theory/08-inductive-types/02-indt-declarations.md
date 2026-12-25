---
title: "Tipi induttivi"
source: content/F7-type-theory/08-inductive-types/02-indt-declarations.md
source_hash: "82ea7c07"
translator: agent
reviewed_by: ""
---

Il sistema T ha un solo tipo induttivo, con le sue regole incorporate. Un assistente di dimostrazione prende invece una dichiarazione, la controlla e ne ricava le regole. F4 legge le dichiarazioni di Lean come definizioni di tipi (@def:typ-inductive-type); questa sezione le legge come regole.

::: definition def:indt-declaration (Dichiarazione induttiva)
Una dichiarazione induttiva dà un nome $T$, dei parametri $(p_1 : P_1) \cdots (p_k : P_k)$, un sort $s$ e una lista di costruttori. Scriviamo $T\,\vec{p}$ per $T\,p_1 \cdots p_k$. Ogni costruttore ha un tipo
$$ c : (a_1 : A_1) \to \cdots \to (a_m : A_m) \to T\,\vec{p}, $$
dove ciascun $A_l$ può usare $\vec{p}$ e $a_1, \dots, a_{l-1}$. Un argomento $a_l$ è *ricorsivo* se $T$ compare in $A_l$. Allora $A_l$ deve avere la forma $(y_1 : B_1) \to \cdots \to (y_r : B_r) \to T\,\vec{p}$ con $T$ in nessun $B_j$, e $r = 0$ è ammesso.
:::

::: lean def:indt-declaration
:::

La condizione su un argomento ricorsivo è la positività stretta, l'argomento della @sec:indt-positivity. In Lean la dichiarazione si scrive con `inductive`, i parametri dopo il nome e i costruttori dopo `|`. I parametri sono gli stessi in ogni costruttore, quindi Lean li omette dai tipi dei costruttori e li rende argomenti impliciti dei costruttori. Mathlib ha un proprio `Tree`, quindi, se hai aperto Mathlib, metti questo blocco in un namespace:

```lean
inductive Tree (α : Type) where
  | leaf : Tree α
  | node (l : Tree α) (a : α) (r : Tree α) : Tree α
#check @Tree.node   -- {α : Type} → Tree α → α → Tree α → Tree α
```

Cinque dichiarazioni ricorrono in questo capitolo: `Nat`, `List α`, `Tree α`, `Bool` con i costruttori `false` e `true`, ed `Empty` senza costruttori. Tutte tranne `Tree` sono nel kernel di Lean.

## Quattro regole

Una dichiarazione dà quattro regole, secondo le quattro specie di regole che Martin-Löf diede per ogni tipo della sua teoria, dove la quarta si chiama regola di uguaglianza [@martinlof1984]. Per `Tree α` sono queste, dove il motivo $C$ è una famiglia di tipi sugli alberi.

1. Formazione: `Tree α : Type` per ogni `α : Type`.
2. Introduzione: `Tree.leaf : Tree α`, e `Tree.node l a r : Tree α` per `l r : Tree α` e `a : α`.
3. Eliminazione: da `z : C Tree.leaf` e una funzione `s` che dà `C (Tree.node l a r)` da `l`, `a`, `r` e valori di `C l` e `C r`, un valore di `C t` per ogni albero `t`.
4. Calcolo: la funzione della regola 3 dà `z` in `Tree.leaf`, e `s l a r` applicato ai suoi valori in `l` e `r` in `Tree.node l a r`.

Le regole di formazione e introduzione sono la dichiarazione. La regola di eliminazione è una nuova costante, l'**eliminatore** del tipo, il cui tipo enuncia la regola, e le regole di calcolo sono i suoi passi nel kernel. Lean chiama l'eliminatore di $T$ il ricursore `T.rec`. Il nome «ricursore» mette l'accento sull'uso per definire funzioni, il nome «eliminatore» sul posto della regola nella logica, accanto alle eliminazioni del Capitolo 3. Lean ne ricava altri eliminatori, come `T.casesOn`, che fa a meno delle ipotesi induttive.

I due casi estremi mostrano cosa dicono le regole. `Bool` ha due costruttori senza argomenti, quindi il suo eliminatore prende un valore in `false` e uno in `true`: è il condizionale, con un tipo che può dipendere dal valore. `Empty` non ha costruttori, quindi l'eliminatore non ha bisogno di casi:

```lean
#check @Empty.rec   -- Empty.rec : (motive : Empty → Sort u_1) → (t : Empty) → motive t
```

Da un termine di `Empty` dà un termine di ogni tipo. La proposizione `False` ha la stessa dichiarazione in `Prop`, e il suo eliminatore è la regola del Capitolo 3 che da $\bot$ segue qualsiasi proposizione. Il motivo è esplicito, poiché nessun caso lo determina.

Il programma del capitolo legge una dichiarazione in una sintassi vicina a quella di Lean, con ogni tipo di costruttore scritto per esteso. `ParseDecl` riceve gli alberi binari così:

```text
inductive Tree (α : Type) | leaf : Tree α | node : (l : Tree α) → (a : α) → (r : Tree α) → Tree α
```

e `Chapter` contiene le dichiarazioni del capitolo in questa forma, comprese quelle malformate della @sec:indt-positivity.
