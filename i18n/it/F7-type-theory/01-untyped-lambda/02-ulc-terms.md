---
title: λ-termini puri
source: content/F7-type-theory/01-untyped-lambda/02-ulc-terms.md
source_hash: "9b39bc45"
translator: agent
reviewed_by: ""
---

Questa sezione definisce i termini, li rappresenta come alberi e definisce le loro variabili libere e legate. Si conclude con la convenzione che tratta come uguali due termini che differiscono solo per i nomi delle loro variabili legate.

## Termini e alberi

::: definition def:ulc-term (λ-termini puri)
Fissiamo un insieme infinito di variabili $x, y, z, x', y', \dots$. I **λ-termini puri** sono definiti da queste regole:

1. ogni variabile $x$ è un λ-termine puro;
2. se $M$ e $N$ sono λ-termini puri, allora l'applicazione $(M N)$ è un λ-termine puro;
3. se $x$ è una variabile e $M$ è un λ-termine puro, allora l'astrazione $(\lambda x.M)$ è un λ-termine puro.

Non esistono altri λ-termini puri. In questo capitolo «termine» significa λ-termine puro.
:::

::: lean def:ulc-term
:::

Tre convenzioni permettono di omettere parentesi. Le parentesi esterne si omettono. L'applicazione si raggruppa a sinistra, quindi $M N P$ è $((M N) P)$. Il corpo di una $\lambda$ si estende il più a destra possibile, quindi $\lambda x.M N$ è $\lambda x.(M N)$ e non $(\lambda x.M) N$. Scriviamo anche $\lambda x y.M$ per $\lambda x.\lambda y.M$. Per esempio, $\lambda x.x(\lambda y.yx)z$ è $(\lambda x.((x (\lambda y.(y x))) z))$.

Un termine è un albero. Una variabile è una foglia. Un'applicazione è un nodo con due figli, la funzione a sinistra e l'argomento a destra. Un'astrazione $\lambda x.M$ è un nodo con un solo figlio, il corpo $M$. La @fig:ulc-tree disegna l'albero di $\lambda x.x(\lambda y.yx)z$. Poiché i termini sono costruiti per regole, dimostriamo fatti su tutti i termini per induzione su tali regole e definiamo funzioni sui termini per ricorsione su di essi ([[recursive-definition|definizioni ricorsive]]). La dimensione di un termine è il numero di nodi del suo albero. Una variabile ha dimensione $1$, il termine $M N$ ha dimensione $1$ più le dimensioni di $M$ e $N$, e $\lambda x.M$ ha dimensione $1$ più la dimensione di $M$. Il termine della @fig:ulc-tree ha dimensione $9$.

::: figure fig:ulc-tree {fig=f7-ulc-tree width=0.8}
L'albero di $\lambda x.x(\lambda y.yx)z$. Un nodo di applicazione @ ha la funzione a sinistra e l'argomento a destra. Un arco tratteggiato unisce ogni occorrenza legata di una variabile alla $\lambda$ che la lega, la $\lambda$ più vicina sopra di essa con lo stesso nome. La variabile $z$, nel secondo colore, è libera.
:::

## Variabili libere e legate

Un'occorrenza di $x$ in un termine è legata quando si trova nel corpo di una $\lambda x$ sopra di essa nell'albero, ed è libera altrimenti. La $\lambda x$ che la lega è quella più vicina sopra di essa. Questa è la [[bound-variable|variabile legata]] di F1 per un nuovo legatore, e l'[[free-occurrence|occorrenza libera]] di F2.

::: definition def:ulc-free-variables (Variabili libere)
L'insieme $\operatorname{FV}(M)$ delle variabili libere di un termine $M$ è definito per ricorsione su $M$:
$$ \operatorname{FV}(x) = \{ x \}, \qquad \operatorname{FV}(M N) = \operatorname{FV}(M) \cup \operatorname{FV}(N), \qquad \operatorname{FV}(\lambda x.M) = \operatorname{FV}(M) \setminus \{ x \}. $$
Un termine $M$ è chiuso quando $\operatorname{FV}(M) = \varnothing$.
:::

::: lean def:ulc-free-variables
:::

Per il termine della @fig:ulc-tree, $\operatorname{FV}(\lambda y.yx) = \{ x \}$ e $\operatorname{FV}(\lambda x.x(\lambda y.yx)z) = \{ z \}$. Una variabile può comparire sia libera sia legata in uno stesso termine: in $x(\lambda x.x)$ la prima $x$ è libera e la seconda è legata.

## Rinominare le variabili legate

I termini $\lambda x.x$ e $\lambda y.y$ sono alberi diversi, ma entrambi denotano la funzione identità, come $\int_0^1 t^2 \, dt$ e $\int_0^1 s^2 \, ds$ sono lo stesso numero. Rinominare una variabile legata è sicuro quando il nuovo nome non compare nel corpo. Scriviamo $M\{y/x\}$ per $M$ con ogni occorrenza libera di $x$ sostituita da $y$; questa è una semplice sostituzione di una variabile con un'altra, senza rinominazione.

::: definition def:ulc-alpha (α-equivalenza)
La relazione $M =_\alpha N$ è definita per ricorsione sulla dimensione di $M$:

1. $x =_\alpha x$ per ogni variabile $x$;
2. $M N =_\alpha M' N'$ quando $M =_\alpha M'$ e $N =_\alpha N'$;
3. $\lambda x.M =_\alpha \lambda y.N$ quando $M\{z/x\} =_\alpha N\{z/y\}$ per una variabile $z$ che non compare né in $M$ né in $N$.

Due termini con $M =_\alpha N$ sono α-equivalenti.
:::

::: lean def:ulc-alpha
:::

Il punto 3 confronta i corpi dopo che entrambe le variabili legate sono state rinominate con una nuova variabile $z$; i corpi rinominati sono più piccoli delle astrazioni, quindi la ricorsione termina. Perciò $\lambda x.x =_\alpha \lambda y.y$, e $\lambda x.\lambda y.x y =_\alpha \lambda y.\lambda x.y x$: si rinomina con $z$ e poi con $w$, ed entrambi i membri diventano $z w$. Ma $\lambda x.x y \neq_\alpha \lambda y.y y$, poiché i corpi rinominati $z y$ e $z z$ sono diversi. Nel punto 3 la scelta di $z$ non conta: se i corpi coincidono per una nuova variabile, coincidono per ogni variabile che non compare in nessuno dei due termini, per induzione sulla dimensione.

::: proposition prop:ulc-alpha (Proprietà dell'α-equivalenza)
1. La relazione $=_\alpha$ è una [[equivalence-relation|relazione di equivalenza]].
2. Se $M =_\alpha N$, allora $\operatorname{FV}(M) = \operatorname{FV}(N)$.
3. Per ogni termine $M$ e ogni insieme finito $X$ di variabili esiste un termine $N =_\alpha M$ le cui variabili legate sono tutte diverse tra loro e dalle variabili di $X$.
:::

::: proof
1. Riflessività e simmetria seguono per induzione sulla dimensione, poiché le clausole da 1 a 3 sono simmetriche. Per la transitività, siano $M =_\alpha N$ e $N =_\alpha P$ e procediamo per induzione sulla dimensione di $M$. Nella clausola 3, scegliamo una variabile $z$ che non compare in nessuno dei tre termini; essa serve per entrambe le coppie, poiché la scelta non conta, e l'ipotesi induttiva unisce i corpi rinominati.
2. Per induzione sulla dimensione di $M$. Nella clausola 3, $\operatorname{FV}(\lambda x.M) = \operatorname{FV}(M\{z/x\}) \setminus \{ z \}$ perché $z$ non compare in $M$, e lo stesso vale per $\lambda y.N$; l'ipotesi induttiva dà $\operatorname{FV}(M\{z/x\}) = \operatorname{FV}(N\{z/y\})$.
3. Osserviamo prima che, se $A =_\alpha B$ e una variabile $v$ non compare né in $A$ né in $B$, allora $A\{v/u\} =_\alpha B\{v/u\}$ per ogni variabile $u$. La dimostrazione è per induzione sulla dimensione di $A$, con una nuova variabile nel punto 3 che sia diversa da $u$ e $v$. Ora procediamo per induzione sulla dimensione di $M$. Una variabile non ha variabili legate. Se $M = P Q$, l'ipotesi induttiva dà $P' =_\alpha P$ per l'insieme $X$, e poi $Q' =_\alpha Q$ per $X$ con le variabili di $P'$ aggiunte, e il punto 2 dà $P' Q' =_\alpha P Q$. Se $M = \lambda x.P$, prendiamo una variabile $z$ che non compare né in $M$ né in $X$; ce n'è una, poiché l'insieme delle variabili è infinito. Il termine $P\{z/x\}$ ha la dimensione di $P$, quindi l'ipotesi induttiva dà $P' =_\alpha P\{z/x\}$ le cui variabili legate sono diverse tra loro e da $X \cup \{ z \}$. Allora $\lambda z.P' =_\alpha \lambda x.P$ per il punto 3: per una variabile $w$ che non compare in nessuno dei due termini, il fatto all'inizio di questa parte dà $P'\{w/z\} =_\alpha P\{z/x\}\{w/z\} = P\{w/x\}$.
:::

::: lean prop:ulc-alpha
:::

D'ora in poi trattiamo come uguali i termini α-equivalenti, e scriviamo $M = N$ per $M =_\alpha N$. Con il punto 3 della @prop:ulc-alpha adottiamo anche la convenzione di Barendregt [@barendregt1984, Sezione 2.1]. In una dimostrazione o in una definizione che coinvolge un numero finito di termini, le loro variabili legate sono scelte diverse tra loro e dalle loro variabili libere. Ogni definizione qui sotto dà risultati α-equivalenti su termini α-equivalenti, quindi la convenzione è sicura; la @sec:ulc-de-bruijn rende esatto tutto questo mediante una notazione in cui i termini α-equivalenti sono lo stesso oggetto.

Lean tratta i nomi legati nello stesso modo. I suoi termini conservano i nomi delle variabili legate solo come suggerimenti per la stampa (@sec:ulc-de-bruijn), quindi due funzioni che differiscono nei loro nomi legati sono lo stesso termine, e `rfl` le dimostra uguali.

```lean
example : (fun x : Nat => x) = (fun y : Nat => y) := rfl
example : (fun (f : Nat → Nat) (x : Nat) => f x) = (fun (g : Nat → Nat) (y : Nat) => g y) := rfl
```

Lean accetta entrambe le righe senza nessun messaggio.

::: check chk:ulc-terms
1. Aggiungi tutte le parentesi in $\lambda x y.x y x$ e determina la sua dimensione.
2. Trova $\operatorname{FV}(\lambda x.x y(\lambda y.y z))$.
3. Sono $\lambda x.x y$ e $\lambda y.y x$ α-equivalenti? Sono $\lambda x.\lambda y.y$ e $\lambda y.\lambda y.y$?
:::
