---
title: "Le regole"
source: content/F7-type-theory/05-system-f/02-sysf-rules.md
source_hash: "1295439c"
translator: agent
reviewed_by: ""
---

Il Sistema F ha due tipi di variabili: variabili di termine $x, y, z, \dots$ come prima, e variabili di tipo $X, Y, Z, \dots$.

## Tipi e termini

::: definition def:sysf-types (Tipi del Sistema F)
I tipi del Sistema F si costruiscono con la grammatica
$$ A, B ::= X \mid A \to B \mid \forall X.A. $$
In $\forall X.A$ la variabile di tipo $X$ è legata, con campo d'azione $A$. Le variabili di tipo libere $\operatorname{FTV}(A)$ si definiscono come le variabili libere di un λ-termine, e si identificano i tipi che differiscono solo per i nomi delle variabili legate, come nella @def:ulc-alpha. La sostituzione $A[X := B]$ sostituisce la $X$ libera in $A$ con $B$ e rinomina le variabili legate di $A$ in modo che nessuna variabile libera di $B$ venga catturata, come nella @def:ulc-substitution. Un tipo con un $\forall$ è un **tipo polimorfo**.
:::

::: lean def:sysf-types
:::

Quindi $\forall X.X \to X$ e $\forall Y.Y \to Y$ sono lo stesso tipo, e $(\forall Y.X \to Y)[X := Y] = \forall Z.Y \to Z$. La freccia associa a destra, e $\forall X$ si estende il più a destra possibile: $\forall X.X \to X$ è $\forall X.(X \to X)$.

::: definition def:sysf-typing (Sistema F)
I termini del Sistema F nello stile di Church sono
$$ M, N ::= x \mid \lambda x{:}A.M \mid M N \mid \Lambda X.M \mid M\,[A]. $$
Il termine $\Lambda X.M$ lega $X$ in $M$, e $M\,[A]$ applica $M$ al tipo $A$. Un contesto $\Gamma$ è una lista di variabili di termine distinte con i rispettivi tipi, e $\operatorname{FTV}(\Gamma)$ è l'insieme delle variabili di tipo libere nei suoi tipi. Il **Sistema F** deriva i giudizi $\Gamma \vdash M : A$ con le regole var, ${\to}\mathrm{I}$ e ${\to}\mathrm{E}$ della @def:stlc-typing e altre due:
$$ \dfrac{\Gamma \vdash M : A}{\Gamma \vdash \Lambda X.M : \forall X.A}\ {\forall}\mathrm{I}\ (X \notin \operatorname{FTV}(\Gamma)) \qquad \dfrac{\Gamma \vdash M : \forall X.A}{\Gamma \vdash M\,[B] : A[X := B]}\ {\forall}\mathrm{E} $$
La riduzione $\to_\beta$ è la relazione minima chiusa rispetto ai costruttori di termini che contiene le due regole
$$ (\lambda x{:}A.M)\,N \to_\beta M[x := N], \qquad (\Lambda X.M)\,[B] \to_\beta M[X := B], $$
dove $M[X := B]$ sostituisce $B$ a $X$ nei tipi interni a $M$. Quando serve distinguerle, la seconda è un passo $\beta\forall$. Scriviamo $\twoheadrightarrow_\beta$ per zero o più passi e $=_\beta$ per l'equivalenza che generano, come nel Capitolo 1.
:::

::: lean def:sysf-typing
:::

Ogni forma di termine ha una sola regola, quindi il termine determina l'ultima regola di una derivazione. Per induzione su $M$, un termine ha al massimo un tipo in un contesto, a meno dei nomi delle variabili di tipo legate, come nella @prop:stlc-unique-type. La condizione di ${\forall}\mathrm{I}$ dice che il tipo $X$ è arbitrario: nessuna ipotesi di $\Gamma$ dice nulla su di esso. Senza di essa, $x : X \vdash x : X$ darebbe $x : X \vdash \Lambda X.x : \forall X.X$, poi $x : X \vdash (\Lambda X.x)\,[\mathrm{Bool}] : \mathrm{Bool}$ per il tipo $\mathrm{Bool}$ della @sec:sysf-encodings, e il termine $\Lambda X.\lambda x{:}X.(\Lambda X.x)\,[\mathrm{Bool}]$ avrebbe il tipo $\forall X.X \to \mathrm{Bool}$, anche se restituisce il suo argomento. La regola si applica comunque a $\Lambda X.x$ nel contesto $x : X$ dopo aver rinominato la variabile in $\Lambda X_1.x$, e dà il tipo innocuo $\forall X_1.X$.

## Un verificatore

Il verificatore di `examples/F7/sysf` è quello del Capitolo 2 con due casi in più. Un termine della libreria, come `id` o un numerale, è una foglia `def` con il tipo della sua definizione. Ecco i nuovi casi:

```go file=examples/F7/sysf/check.go region=sysf-check
case TLam:
    if g.freeIn(m.Name) { // rename the bound variable, so that it is not free in g
        y := fresh(m.Name, func(z string) bool { return g.freeIn(z) || ftv(z, m.M) })
        m = TL(y, SubstT(m.M, m.Name, TV(y)))
        d.Term = m
    }
    p, err := Check(g, m.M)
    if err != nil {
        return nil, err
    }
    d.Rule, d.Type, d.Premises = "∀I", All(m.Name, p.Type), []*Deriv{p}
case TApp:
    p, err := Check(g, m.M)
    if err != nil {
        return nil, err
    }
    if p.Type.Kind != Forall {
        return nil, fmt.Errorf("(∀E) %s has type %s, not a type ∀X.A", m.M, p.Type)
    }
    d.Rule, d.Type, d.Premises = "∀E", TSubst(p.Type.R, p.Type.Name, m.Ann), []*Deriv{p}
```

::: algorithm alg:sysf-check (Verifica dei tipi nel Sistema F)
`Check(g, m)` segue l'unica regola corrispondente alla forma di `m`, verifica prima le premesse e restituisce la derivazione oppure la regola che fallisce. Su $\Lambda X.M$ rinomina $X$ quando $X$ è libera in $\Gamma$; su $M\,[B]$ richiede un tipo $\forall X.A$ per $M$ e sostituisce $B$ a $X$ con `TSubst`, che evita la cattura. Visita ogni sottotermine una sola volta e per ciascuno confronta o sostituisce tipi.
:::

::: lean alg:sysf-check
:::

Il comando `sysf -check "id [Nat] 2"` stampa la derivazione, con le premesse rientrate sotto la conclusione:

```text
(→E) ⊢ id [Nat] 2 : Nat
  (∀E) ⊢ id [Nat] : Nat → Nat
    (def) ⊢ id : ∀X.X → X
  (def) ⊢ 2 : Nat
```

Il tipo $\mathrm{Nat}$ è definito nella @sec:sysf-encodings. Il termine $\lambda x{:}\forall X.X \to X.x\,[\forall X.X \to X]\,x$ ha il tipo $(\forall X.X \to X) \to \forall X.X \to X$: applica il proprio argomento a sé stesso, dopo un'istanza al tipo dell'argomento. La sua cancellazione $\lambda x.x x$ non ha un tipo semplice.

## Sostituzione e conservazione del tipo

::: proposition prop:sysf-substitution (Sostituzione)
1. Se $\Gamma, x : A \vdash M : B$ e $\Gamma \vdash N : A$, allora $\Gamma \vdash M[x := N] : B$.
2. Se $\Gamma \vdash M : A$, allora $\Gamma[X := B] \vdash M[X := B] : A[X := B]$, dove in $\Gamma[X := B]$ la sostituzione si fa in ogni tipo di $\Gamma$.
:::

::: proof
1. Per induzione su $M$, come nella @prop:stlc-substitution, con due casi in più. Se $M = \Lambda Y.P$, rinominiamo $Y$ in modo che non sia libera in $\Gamma$, $A$ né $N$. Allora $B = \forall Y.C$ con $\Gamma, x : A \vdash P : C$; l'ipotesi induttiva dà $\Gamma \vdash P[x := N] : C$, e ${\forall}\mathrm{I}$ si applica, poiché $Y \notin \operatorname{FTV}(\Gamma)$. Se $M = P\,[C]$, applichiamo l'ipotesi induttiva a $P$ e poi ${\forall}\mathrm{E}$.
2. Per induzione sulla derivazione. Per var, $x : A$ in $\Gamma$ dà $x : A[X := B]$ in $\Gamma[X := B]$. Le regole per $\to$ commutano con la sostituzione. Per ${\forall}\mathrm{I}$, sia $M = \Lambda Y.P$ e $A = \forall Y.C$ con $\Gamma \vdash P : C$ e $Y \notin \operatorname{FTV}(\Gamma)$; rinominiamo $Y$ in modo che sia anche $Y \ne X$ e $Y \notin \operatorname{FTV}(B)$. L'ipotesi induttiva dà $\Gamma[X := B] \vdash P[X := B] : C[X := B]$, e $Y$ non è libera in $\Gamma[X := B]$, quindi ${\forall}\mathrm{I}$ dà il tipo $\forall Y.C[X := B] = A[X := B]$. Per ${\forall}\mathrm{E}$, sia $M = P\,[D]$ e $A = C[Y := D]$ con $\Gamma \vdash P : \forall Y.C$, con $Y$ rinominata come prima. L'ipotesi induttiva e ${\forall}\mathrm{E}$ danno il tipo $C[X := B][Y := D[X := B]]$, che è $C[Y := D][X := B]$ per il lemma di sostituzione per i tipi, dimostrato per induzione su $C$ come il @thm:ulc-substitution-lemma.
:::

::: lean prop:sysf-substitution
:::

::: theorem thm:sysf-subject-reduction (Conservazione del tipo)
Se $\Gamma \vdash M : A$ e $M \to_\beta N$, allora $\Gamma \vdash N : A$.
:::

::: proof
Per induzione sul passo, per tutti i $\Gamma$ e $A$ insieme. Un passo $\beta$ alla radice è il caso del @thm:stlc-subject-reduction, con la parte 1 della @prop:sysf-substitution. Per un passo $\beta\forall$ alla radice, $M = (\Lambda X.P)\,[B]$ e $N = P[X := B]$. L'ultima regola della derivazione è ${\forall}\mathrm{E}$, quindi $A = C[X := B]$ con $\Gamma \vdash \Lambda X.P : \forall X.C$, e la regola che la precede è ${\forall}\mathrm{I}$, quindi $\Gamma \vdash P : C$ con $X \notin \operatorname{FTV}(\Gamma)$, dopo una rinominazione di $X$ in $P$ e $C$ insieme. La parte 2 dà $\Gamma[X := B] \vdash P[X := B] : C[X := B]$, e $\Gamma[X := B] = \Gamma$ poiché $X$ non è libera in $\Gamma$. Un passo interno a un termine segue dall'ipotesi induttiva e dalla regola corrispondente alla forma del termine, come nel @thm:stlc-subject-reduction. Per $\Lambda X.P$ e $P\,[B]$ le regole sono ${\forall}\mathrm{I}$ e ${\forall}\mathrm{E}$, e la condizione di ${\forall}\mathrm{I}$ resta vera, poiché $\Gamma$ non cambia.
:::

::: lean thm:sysf-subject-reduction
:::

Il test `TestArithmetic` del pacchetto verifica il teorema lungo ogni riduzione che esegue: ogni termine della riduzione ha il tipo del primo.

::: theorem thm:sysf-church-rosser (Church e Rosser per il Sistema F) {lean="none: the proof needs parallel reduction for the terms and types of System F with the lemmas on two kinds of substitution, which is long"}
Se $M \twoheadrightarrow_\beta N_1$ e $M \twoheadrightarrow_\beta N_2$, allora $N_1 \twoheadrightarrow_\beta P$ e $N_2 \twoheadrightarrow_\beta P$ per un qualche $P$.
:::

::: proof
Va bene la dimostrazione del @thm:ulc-church-rosser. Aggiungiamo alla riduzione parallela della @def:ulc-parallel le regole: $\Lambda X.M \Rightarrow \Lambda X.M'$ e $M\,[B] \Rightarrow M'\,[B]$ se $M \Rightarrow M'$, e $(\Lambda X.M)\,[B] \Rightarrow M'[X := B]$ se $M \Rightarrow M'$. Aggiungiamo allo sviluppo completo i punti $(\Lambda X.M)^* = \Lambda X.M^*$, $((\Lambda X.M)\,[B])^* = M^*[X := B]$ e $(M\,[B])^* = M^*\,[B]$ quando $M$ non è una $\Lambda$. Il @lem:ulc-parallel vale con una parte in più: $M \Rightarrow M'$ dà $M[X := B] \Rightarrow M'[X := B]$, e si dimostra per induzione sulle regole di $\Rightarrow$; i tipi non si riducono, quindi una sostituzione nei tipi non cambia i redex. Nella dimostrazione del @thm:ulc-triangle, il nuovo caso $M = (\Lambda X.P)\,[B]$ è il caso 4 con questa parte al posto della parte 3 del @lem:ulc-parallel. Il resto della dimostrazione è uguale.
:::

## Stile Church e stile Curry

La cancellazione $|M|$ di un termine ne elimina i tipi: $|x| = x$, $|\lambda x{:}A.M| = \lambda x.|M|$, $|M N| = |M|\,|N|$, $|\Lambda X.M| = |M|$ e $|M\,[A]| = |M|$. Un passo $\beta$ di $M$ dà un passo $\beta$ di $|M|$, e un passo $\beta\forall$ non cambia $|M|$. Quindi una riduzione di $M$ e quella di $|M|$ che ne risulta hanno lo stesso numero di passi $\beta$, e la riduzione tipata ha in più i passi $\beta\forall$. Per $\mathrm{add}\,\overline{2}\,\overline{3}$ e $\mathrm{mul}\,\overline{2}\,\overline{3}$, `sysf -norm` conta $10$ e $30$ passi $\beta$, con $3$ e $9$ passi $\beta\forall$, e $10$ e $30$ passi dopo la cancellazione.

Nello stile di Curry i termini sono λ-termini puri, e le regole per $\forall$ non cambiano il termine:
$$ \dfrac{\Gamma \vdash M : A}{\Gamma \vdash M : \forall X.A}\ (X \notin \operatorname{FTV}(\Gamma)) \qquad \dfrac{\Gamma \vdash M : \forall X.A}{\Gamma \vdash M : A[X := B]} $$
Per induzione sulle derivazioni, $\Gamma \vdash M : A$ vale nello stile di Curry esattamente quando $M = |M'|$ per un termine $M'$ nello stile di Church con $\Gamma \vdash M' : A$, dove in $\Gamma$ le variabili di termine portano gli stessi tipi. Le regole dello stile di Curry non sono guidate dalla sintassi: nulla in $M$ mostra dove sono state usate le due nuove regole, né con quale $B$. Per i tipi semplici, il Capitolo 2 ha trovato i tipi principali per unificazione. Per il Sistema F non esiste un algoritmo del genere.

::: theorem thm:sysf-wells (Wells) {lean="none: the proof needs a reduction from the semi-unification problem, which is long"}
Per i λ-termini puri $M$, è indecidibile se esistano $\Gamma$ e $A$ tali che $\Gamma \vdash M : A$ nel Sistema F nello stile di Curry. È indecidibile anche, dati $\Gamma$, $M$ e $A$, stabilire se $\Gamma \vdash M : A$.
:::

Enunciamo il teorema senza dimostrazione [@wells1999]. La dimostrazione riduce la semi-unificazione, un problema indecidibile su equazioni tra termini, alla verifica dei tipi. Nello stile di Church, l'@alg:sysf-check decide entrambe le domande, poiché il termine porta le istanze. È per questo che Lean chiede gli argomenti di tipo, oppure li ricava dagli altri argomenti.

::: check chk:sysf-rules
1. Dai la derivazione di $\vdash \mathrm{id}\,[\forall X.X \to X]\,\mathrm{id} : \forall X.X \to X$.
2. Quanto vale $(\forall Y.X \to Y \to Z)[Z := Y]$?
3. Quali passi $\beta$ e $\beta\forall$ fa $(\Lambda X.\lambda x{:}X.x)\,[A]\,N$, e quali sono le cancellazioni dei termini?
:::
