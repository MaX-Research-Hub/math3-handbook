---
title: "Termini"
source: content/F5-computability/05-lambda-calculus/01-lcalc-terms.md
source_hash: "4dc0d91b"
translator: agent
reviewed_by: ""
---

Il λ-calcolo scrive la regola $x \mapsto x^2 + 1$ come $\lambda x.\, x^2 + 1$ e fa di queste regole gli oggetti della teoria.

::: definition def:lcalc-term (λ-termini)
Fissiamo un insieme infinito di variabili $x, y, z, x', \dots$. I **λ-termini** sono dati da tre regole:

1. ogni variabile $x$ è un λ-termine;
2. se $M$ e $N$ sono λ-termini, allora l'applicazione $(M N)$ è un λ-termine;
3. se $x$ è una variabile e $M$ è un λ-termine, allora l'astrazione $(\lambda x.\, M)$ è un λ-termine.

Non esistono altri λ-termini. In questo capitolo «termine» significa λ-termine.
:::

::: lean def:lcalc-term
:::

L'applicazione $M N$ è $M$ applicato a $N$, e $\lambda x.\, M$ è la funzione che manda $x$ in $M$. L'applicazione si raggruppa a sinistra, quindi $M N P$ è $((M N) P)$, il corpo di un $\lambda$ si estende il più a destra possibile, e $\lambda x y.\, M$ è $\lambda x.\, \lambda y.\, M$.

Un termine è un albero, come disegna la @fig:lcalc-tree, e definiamo funzioni sui termini per ricorsione su quest'albero.

## Variabili libere e legate

Un'occorrenza di $x$ è legata dal più vicino $\lambda x$ al di sopra di essa nell'albero, e libera se non ce n'è nessuno. Questa è la [[bound-variable|variabile legata]] di F1, con $\lambda$ come legatore al posto di $\forall$. Una variabile $x$ è una **variabile libera di un λ-termine** $M$ quando $x$ ha un'occorrenza libera in $M$. L'insieme $\operatorname{FV}(M)$ di queste variabili soddisfa
$$ \operatorname{FV}(x) = \{ x \}, \qquad \operatorname{FV}(M N) = \operatorname{FV}(M) \cup \operatorname{FV}(N), \qquad \operatorname{FV}(\lambda x.\, M) = \operatorname{FV}(M) \setminus \{ x \}. $$ {#eq:lcalc-fv}
Un termine senza variabili libere è chiuso. In $x (\lambda x.\, x y)$ la prima $x$ è libera e la seconda è legata.

Due termini che differiscono solo nei nomi delle loro variabili legate si dicono uguali a meno di **α-equivalenza**, scritto $M =_\alpha N$. Precisamente, $=_\alpha$ è la più piccola relazione di equivalenza che contiene $\lambda x.\, M =_\alpha \lambda y.\, M[y/x]$, per $y$ non in $M$, ed è preservata dalle regole di formazione dei termini. D'ora in poi trattiamo come uguali i termini α-equivalenti.

::: figure fig:lcalc-tree {fig=f5-lcalc-tree width=1.0}
L'albero di $c_2 = \lambda f x.\, f (f x)$, a sinistra, e di $(\lambda x.\, x x)(\lambda y.\, y)$, a destra. Un nodo $@$ è un'applicazione, con la funzione a sinistra e l'argomento a destra. Un arco tratteggiato unisce ogni occorrenza legata al suo $\lambda$, e il numero sotto una foglia è il suo indice di de Bruijn.
:::

I numeri nella @fig:lcalc-tree eliminano del tutto i nomi. Sostituisci ogni occorrenza legata con il suo *indice di de Bruijn*, il numero di nodi $\lambda$ attraversati risalendo verso il rispettivo legatore. Allora $\lambda x y.\, x$ e $\lambda y z.\, y$ diventano entrambi $\lambda\, \lambda\, 1$: due termini sono α-equivalenti esattamente quando hanno lo stesso albero di indici.

::: algorithm alg:lcalc-parse (Leggere un termine)
Ingressi: una stringa come `\x y. x (y z)`, con `\` per $\lambda$, e una tabella di termini con nome. Uscita: l'albero del termine, con indici di de Bruijn per le variabili legate.

1. leggere un termine come una lista di atomi, applicati da sinistra. Un atomo è un nome, un termine tra parentesi, oppure `\x1 ... xk.` seguito da un termine che si estende fino alla fine della parentesi che lo racchiude
2. mantenere la lista dei nomi legati attorno alla posizione corrente, dal più interno al più esterno
3. sostituire un nome con la sua posizione in quella lista, altrimenti con il termine della tabella, altrimenti con una variabile libera
:::

`Parse` segue questi passi, e `String` ristampa un albero con i nomi.

## Sostituzione

Applicare $\lambda x.\, M$ a $N$ dà $M$ con $N$ al posto di $x$. Questa è la [[term-substitution|sostituzione]] di F2 (@def:fol-term-substitution), con il medesimo pericolo. Metti $y$ al posto di $x$ nella funzione costante $\lambda y.\, x$: la risposta ingenua $\lambda y.\, y$ è l'identità. La $y$ libera è stata catturata, come nella @fig:fol-capture di F2, e la cura è rinominare prima la variabile legata.

La sostituzione $M[N/x]$ di $N$ per le occorrenze libere di $x$ in $M$ è definita per ricorsione su $M$:
$$ x[N/x] = N, \quad y[N/x] = y, \quad (P Q)[N/x] = P[N/x]\, Q[N/x], \quad (\lambda y.\, P)[N/x] = \lambda y.\, P[N/x], $$ {#eq:lcalc-subst}
dove $y \ne x$, e nell'ultimo caso $y$ è scelto, per rinomina, fuori da $\operatorname{FV}(N) \cup \{ x \}$. Quindi $(\lambda y.\, x)[y/x] = \lambda y'.\, y$. Con gli indici di de Bruijn non serve alcuna rinomina.

::: proposition prop:lcalc-substitution (Lemma di sostituzione) {lean="none: the proof is long and is left to a later pass"}
Sia $x \ne y$ e $x \notin \operatorname{FV}(P)$. Allora
$$ M[N/x][P/y] = M[P/y]\, [\, N[P/y]/x \,]. $$
:::

::: proof
Per induzione su $M$. Se $M = x$, entrambi i membri sono $N[P/y]$. Se $M = y$, entrambi i membri sono $P$, poiché $x \notin \operatorname{FV}(P)$. Le altre variabili restano invariate. Le applicazioni seguono dall'ipotesi induttiva, e allo stesso modo per $M = \lambda z.\, Q$, dopo aver rinominato $z$ in modo che sia diversa da $x$, $y$, $N$ e $P$.
:::

::: check chk:lcalc-terms
1. Aggiungi tutte le parentesi in $\lambda x.\, x y \lambda z.\, z x$ e indica le sue variabili libere.
2. Quali tra $\lambda x y.\, x y$, $\lambda y x.\, y x$ e $\lambda x y.\, y x$ sono α-equivalenti?
3. Calcola $(\lambda x.\, y x)[x z/y]$.
:::
