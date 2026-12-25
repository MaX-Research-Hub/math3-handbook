---
title: "Espressioni e ambiente"
source: content/F7-type-theory/12-lean-kernel/02-lkern-expressions.md
source_hash: "8ea15c11"
translator: agent
reviewed_by: ""
---

Il kernel legge i termini in una forma, il tipo `Lean.Expr`, e un ambiente dà significato alle costanti.

## Espressioni del kernel

::: definition def:lkern-expression (Espressione del kernel)
Un'**espressione del kernel** di Lean 4 è un valore del tipo `Lean.Expr`, costruito da dodici costruttori:

1. `bvar i`, la variabile legata con indice di de Bruijn $i$;
2. `fvar x`, una variabile libera, che rappresenta un'ipotesi del contesto locale;
3. `mvar m`, una metavariabile, un buco che l'elaboratore deve ancora riempire;
4. `sort u`, il sort $\mathrm{Sort}\,u$ per un livello $u$;
5. `const c us`, la costante di nome $c$ con una lista $us$ di livelli;
6. `app f a`, l'applicazione di $f$ ad $a$;
7. `lam x A b bi`, il λ-termine $\lambda x{:}A.\,b$, con il nome $x$ del legatore e l'informazione $bi$ sul legatore;
8. `forallE x A B bi`, il tipo Π $\Pi x{:}A.\,B$;
9. `letE x A v b nd`, la definizione locale $\mathrm{let}\ x : A := v;\ b$;
10. `lit l`, un letterale: un numero naturale `natVal n` o una stringa `strVal s`;
11. `mdata d e`, l'espressione $e$ con metadati $d$;
12. `proj S i e`, il campo numero $i$, contando da 0, di $e$, un termine della struttura $S$.

Un livello è `zero`, `succ u`, `max u v`, `imax u v`, un parametro `param p` o una metavariabile di livello.
:::

::: lean def:lkern-expression
:::

L'informazione sul legatore di `lam` e `forallE`, che indica se l'argomento è esplicito, implicito o un'istanza, serve all'elaboratore. Il kernel la ignora, così come ignora l'indicatore `nd` di `letE` e i metadati di `mdata`.

Il kernel non accetta metavariabili. Prima di controllare una dichiarazione, verifica che il tipo e il valore non contengano né `mvar` né `fvar`, e altrimenti la rifiuta. Le variabili libere compaiono solo dentro il verificatore. Quando scende sotto il legatore di $\lambda x{:}A.\,b$, sostituisce `bvar 0` in $b$ con un nuovo `fvar` di tipo $A$. È il metodo localmente senza nomi del Capitolo 1: le variabili legate sono numeri (@def:ulc-de-bruijn), e le variabili libere hanno nomi, così non può avvenire nessuna cattura. Il nome $x$ in `lam x A b bi` resta solo per la stampa.

`fun (f : N → N) (x : N) => f (f x)` è il valore della definizione `twice` in un piccolo file, che la @sec:lkern-print-axioms esporta. In questo valore ogni `f` è `bvar 1` e `x` è `bvar 0`, poiché un indice di de Bruijn conta i legatori tra una variabile e il suo. La @fig:lkern-expr disegna l'albero, che `lkern -tree twice` stampa. La freccia `N → N` è un tipo Π il cui corpo non usa la propria variabile, con un nome di legatore inventato dall'elaboratore.

::: figure fig:lkern-expr {fig=f7-lkern-expr width=1.0}
L'espressione del kernel di `fun (f : N → N) (x : N) => f (f x)` come albero. Ogni nodo è un costruttore di `Lean.Expr`. Il tipo `N → N` di `f` è un nodo `forallE`. Ogni variabile legata ha il colore del proprio legatore, il cui nome è scritto sotto la variabile.
:::

L'elaboratore espande la notazione, le classi di tipi e i livelli di ogni costante, e ogni numerale del sorgente diventa un'applicazione di `OfNat.ofNat` a un letterale (@exr:lkern-expr-succ).

## L'ambiente

::: definition def:lkern-environment (Ambiente di Lean)
L'[[typing-environment|ambiente]] del kernel associa nomi a costanti. Ogni costante ha un nome, una lista di parametri di livello e un tipo, ed è di una di otto specie:

1. un assioma, senza valore;
2. una definizione, con un valore e un suggerimento di riducibilità: `opaque`, `abbrev` oppure `regular h` con un'altezza $h$;
3. un teorema, con un valore;
4. una costante opaca, con un valore che il kernel non espande mai;
5. una delle quattro costanti dei quozienti (@def:lkern-quot);
6. un tipo induttivo, con i suoi parametri, indici e costruttori;
7. un costruttore, con il suo tipo induttivo e il suo numero di campi;
8. un ricursore, con le sue regole di calcolo.

Una dichiarazione può usare solo costanti già presenti nell'ambiente, con l'eccezione dei tipi e dei costruttori di un unico blocco induttivo mutuo, e un nome viene dichiarato una sola volta.
:::

::: lean def:lkern-environment
:::

È l'ambiente globale della @def:cic-environment, con più specie di costanti. Il kernel controlla che il tipo di un teorema sia una proposizione, e tratta un teorema come se avesse il suggerimento `opaque`, così il controllo della @sec:lkern-checking lo espande per ultimo. Una costante opaca viene controllata come una definizione, ma entra nell'ambiente come un assioma con un testimone noto, quindi il suo valore non viene mai espanso.

Il kernel non si fida dei suggerimenti: un suggerimento serve solo a ordinare le espansioni nella @sec:lkern-checking, e il sorgente di Lean dice che i suggerimenti influiscono solo sulle prestazioni. L'elaboratore assegna a una definizione un'altezza pari a uno più l'altezza massima di una definizione regolare presente nel suo valore. Quindi nel piccolo file di prima `twice` ha altezza 1, e `two := twice s z` ha altezza 2.

::: check chk:lkern-expressions
1. Scrivi l'espressione del kernel di `fun (a b : Prop) => a` con indici di de Bruijn.
2. Una tattica lascia una metavariabile in un termine di prova. Che cosa fa il kernel con la dichiarazione?
:::
