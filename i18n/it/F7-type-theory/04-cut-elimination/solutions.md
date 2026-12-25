---
title: Soluzioni
source: content/F7-type-theory/04-cut-elimination/solutions.md
source_hash: "8159276b"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:cutel-sequents
1. $\mathrm{R}{\to}$ applicato due volte sull'assioma: $p, q \Rightarrow p$ per $\mathrm{Ax}$, poi $p \Rightarrow q \to p$ e $\Rightarrow p \to (q \to p)$ per $\mathrm{R}{\to}$.
2. $\mathrm{L}{\vee}$ su $p \vee q$, $\mathrm{R}{\vee}_1$ e $\mathrm{R}{\vee}_2$. Solo $\mathrm{L}{\vee}$ porta a una derivazione: le sue premesse $p \Rightarrow q \vee p$ e $q \Rightarrow q \vee p$ seguono per $\mathrm{R}{\vee}_2$ e $\mathrm{R}{\vee}_1$ sugli assiomi. La premessa $p \vee q \Rightarrow q$ di $\mathrm{R}{\vee}_1$ non è derivabile, perché l'unica regola possibile, $\mathrm{L}{\vee}$, richiede $p \Rightarrow q$, e $p \vee q \Rightarrow p$ fallisce nello stesso modo.
3. No: i lati sinistri sono multinsiemi diversi, uno con due copie di $p$. Nessuno dei due è derivabile, poiché ciascuno richiede $\Rightarrow q$ con solo copie di $p$ a sinistra, e nessuna regola termina con $p, \ldots, p \Rightarrow q$.
:::

::: answer chk:cutel-structural
1. In ogni sequente della derivazione si aggiunge $r$ a sinistra; le regole e l'altezza restano invariate: $p \wedge q, r \Rightarrow q \wedge p$ per $\mathrm{L}{\wedge}$ da $p, q, r \Rightarrow q \wedge p$, per $\mathrm{R}{\wedge}$ dagli assiomi $p, q, r \Rightarrow q$ e $p, q, r \Rightarrow p$.
2. La derivazione è $\mathrm{L}{\to}$ su $p \to q$ con le premesse $p \to q, p \Rightarrow p$ e $p, q \Rightarrow q$, entrambe assiomi. La parte 3 sostituisce $p \to q$ con $q$ e dà $p, q \Rightarrow q$, la premessa destra.
3. Nel caso $A = B \to D$ della contrazione, la premessa destra $\Gamma, A, D \Rightarrow C$ ha una copia di $A$ che deve essere sostituita con $D$, e la parte 3 lo fa. La premessa sinistra mantiene entrambe le copie di $A$, quindi l'ipotesi induttiva si applica direttamente ad essa. Una versione della parte 3 per la premessa sinistra direbbe che $\Gamma, A \to B \Rightarrow C$ dà $\Gamma, A \to B \Rightarrow A$, che è falso: $p \to q \Rightarrow p \to q$ è derivabile e $p \to q \Rightarrow p$ non lo è.
:::

::: answer chk:cutel-translation
1. Nessuno. Ogni eliminazione nel termine ha una variabile come parte principale: $x$ in $x z$ e $y$ in $y (x z)$. L'argomento $x z$ non è una parte principale.
2. $\mathrm{L}{\wedge}$ su $x_1$, dove il termine della premessa è $\langle x_3, x_2 \rangle$ nel contesto $x_2 : p, x_3 : q$; sostituendo $\operatorname{fst} x_1$ a $x_2$ e $\operatorname{snd} x_1$ a $x_3$, il termine è $\langle \operatorname{snd} x_1, \operatorname{fst} x_1 \rangle$.
3. Se la premessa sinistra ha il termine chiuso $N$ e la premessa destra ha il termine $P$ in $x : p \to p$, il redex è $(\lambda x{:}p \to p.P) N$.
:::

::: answer chk:cutel-hauptsatz
1. Caso 1, poiché $d_1$ termina con un assioma. La formula di taglio $p$ appartiene allora a $\Gamma$, e il taglio diventa una contrazione di $p$ nella premessa destra.
2. Un taglio su $q$ tra la premessa $\Gamma \Rightarrow q$ di $\mathrm{R}{\vee}_2$ e la premessa destra $\Gamma, q \Rightarrow C$ di $\mathrm{L}{\vee}$.
3. $10 \cdot 2^{11} - 9 = 20471$, il valore che `seq -growth 11` stampa.
:::

::: answer chk:cutel-consequences
1. La sua ultima regola sarebbe una regola destra per $\vee$, con la premessa $\Rightarrow p$ oppure $\Rightarrow q$. Nessuna delle due è derivabile: la parte sinistra è vuota, quella destra è un atomo, e nessuna regola di LJ ha una conclusione di questo tipo.
2. $q$. La parte sinistra dà $q$ per $\mathrm{L}{\wedge}$, e $q \Rightarrow q \vee r$ per $\mathrm{R}{\vee}_1$. L'atomo $q$ è l'unico comune a $p \wedge q$ e $q \vee r$. Il programma dà lo stesso risultato.
3. Le sottoformule sono $p \to p$ e $p$, quindi $s = 2$ e il limite è $2 \cdot 2^2 = 8$. La derivazione di altezza minima ha altezza $2$.
:::

::: answer chk:cutel-g4ip
1. $\mathrm{L}{\wedge}{\to}$, con la premessa $p \to (q \to r), p, q \Rightarrow r$. Poi $\mathrm{L}0{\to}$ applicato due volte e un assioma completano la derivazione.
2. $w((p \vee q) \to r) = (1 + 1 + 1) + 1 + 1 = 5$, e $w(p \to r) = w(q \to r) = 3$. Entrambi sono minori di $5$.
3. Ogni premessa ha un peso minore della sua conclusione nell'ordine $\prec$, e $\prec$ è un ordine stretto, quindi i pesi lungo un ramo decrescono strettamente. Due sequenti uguali hanno lo stesso peso.
:::

::: answer chk:cutel-lk
1. $\mathrm{R}{\vee}$ dà $\Rightarrow p, \neg p$, $\mathrm{R}{\to}$ dà $p \Rightarrow p, \bot$, e questa è un assioma.
2. $p = 1$ e $q = 0$. La ricerca applica $\mathrm{L}{\to}$ a $(p \to q) \to p$: la premessa sinistra $\Rightarrow q, p \to q$ diventa $p \Rightarrow q, q$ per $\mathrm{R}{\to}$, un sequente di atomi che non è un assioma, e l'assegnazione rende $p$ vera e $q$ falsa.
3. La dimostrazione richiede che ogni regola sia invertibile, così che una confutazione di una premessa sia una confutazione della conclusione e una ricerca fallita fornisca un'assegnazione che confuta. In LJ le regole $\mathrm{R}{\vee}_1$, $\mathrm{R}{\vee}_2$ e la premessa sinistra di $\mathrm{L}{\to}$ non sono invertibili, e un sequente può valere sotto ogni assegnazione e non essere derivabile, come $\Rightarrow p \vee \neg p$. Una ricerca fallita in LJ non fornisce alcuna assegnazione che confuta; i contromodelli per LJ sono i modelli di Kripke del Capitolo 3.
:::

## Esercizi

::: solution exr:cutel-swap
L'ultima regola può essere $\mathrm{L}{\wedge}$ su $(p \vee q) \wedge r$ oppure $\mathrm{R}{\wedge}$; entrambe portano a derivazioni. Quella stampata da `seq -prove "(p ∨ q) ∧ r ⇒ r ∧ (q ∨ p)"` applica prima $\mathrm{L}{\wedge}$:

```text
L∧   (p ∨ q) ∧ r ⇒ r ∧ (q ∨ p)
  L∨   p ∨ q, r ⇒ r ∧ (q ∨ p)
    R∧   r, p ⇒ r ∧ (q ∨ p)
      Ax   r, p ⇒ r
      R∨2  r, p ⇒ q ∨ p
        Ax   r, p ⇒ p
    R∧   r, q ⇒ r ∧ (q ∨ p)
      Ax   r, q ⇒ r
      R∨1  r, q ⇒ q ∨ p
        Ax   r, q ⇒ q
rules 10, sequents tried 11
```

Una derivazione che termina con $\mathrm{R}{\wedge}$ ha le premesse $(p \vee q) \wedge r \Rightarrow r$, per $\mathrm{L}{\wedge}$ su un assioma, e $(p \vee q) \wedge r \Rightarrow q \vee p$, per $\mathrm{L}{\wedge}$ e $\mathrm{L}{\vee}$ come sopra.
:::

::: solution exr:cutel-last-rule
1. $\mathrm{L}{\wedge}$ su $p \wedge q$, $\mathrm{R}{\vee}_1$ e $\mathrm{R}{\vee}_2$. Tutte e tre possono concludere una derivazione: per esempio $\mathrm{R}{\vee}_1$ sopra $\mathrm{L}{\wedge}$ sopra l'assioma $p, q \Rightarrow p$.
2. Solo $\mathrm{L}{\to}$ su $p \to q$; l'assioma richiede $q$ a sinistra. Conclude una derivazione, con gli assiomi $p \to q, p \Rightarrow p$ e $p, q \Rightarrow q$ come premesse.
3. $\mathrm{L}{\bot}$ e $\mathrm{R}{\wedge}$. Entrambi concludono derivazioni: $\mathrm{L}{\bot}$ immediatamente, e $\mathrm{R}{\wedge}$ con $\mathrm{L}{\bot}$ per ciascuna premessa.
:::

::: solution exr:cutel-cut-formula
Il termine è un'applicazione la cui funzione $\lambda x{:}p \to p.x$ non è una variabile, quindi la traduzione dimostra prima il tipo della funzione e poi lo elimina con un taglio. La formula di taglio è quel tipo, $(p \to p) \to p \to p$. La derivazione ha $13$ regole. Rimuovere il taglio corrisponde al passo $(\lambda x{:}p \to p.x)(\lambda y{:}p.y) \to_\beta \lambda y{:}p.y$; il programma riporta `cut on (p → p) → p → p: premises of 5 and 7 rules, 13 steps, 2 rules after`, e la derivazione senza tagli ha il termine $\lambda x_1{:}p.x_1$, il ridotto a meno del nome della variabile.
:::

::: solution exr:cutel-translate
Le due astrazioni danno $\mathrm{R}{\to}$ due volte. L'applicazione $x\,(\operatorname{snd} y)$ ha la variabile $x$ come parte principale, quindi diventa $\mathrm{L}{\to}$ su $q \to r$. La sua premessa sinistra dimostra l'argomento $\operatorname{snd} y$, la cui parte principale è la variabile $y$, quindi diventa $\mathrm{L}{\wedge}$ su $p \wedge q$, sotto un assioma. Non c'è taglio. `seq -cut` stampa

```text
R→   ⇒ (q → r) → p ∧ q → r
  R→   q → r ⇒ p ∧ q → r
    L→   q → r, p ∧ q ⇒ r
      L∧   q → r, p ∧ q ⇒ q
        Ax   q → r, p, q ⇒ q
      Ax   p ∧ q, r ⇒ r
rules 6, cuts 0
```

e rilegge il termine $\lambda x_1{:}q \to r.\lambda x_2{:}p \wedge q.x_1\,(\operatorname{snd} x_2)$, lo stesso termine a meno dei nomi delle variabili.
:::

::: solution exr:cutel-eliminate-hand
Passo 1: la premessa sinistra termina con $\mathrm{R}{\wedge}$ e quella destra con $\mathrm{L}{\wedge}$ su $p \wedge p$, quindi si applica il caso 3. Il taglio diventa un taglio su $p$ tra $p, p \Rightarrow p$ (la prima premessa di $\mathrm{R}{\wedge}$, indebolita con $p$) e la premessa $p, p, p \Rightarrow p$ di $\mathrm{L}{\wedge}$. Poi segue un taglio su $p$ tra la seconda premessa $p \Rightarrow p$ di $\mathrm{R}{\wedge}$ e il risultato.

Passo 2: il primo nuovo taglio ha un assioma a sinistra, caso 1. Diventa una contrazione di $p$ in $p, p, p \Rightarrow p$, che dà l'assioma $p, p \Rightarrow p$.

Passo 3: il secondo taglio ha l'assioma $p \Rightarrow p$ a sinistra, ancora caso 1, e la contrazione dà l'assioma $p \Rightarrow p$.

Tre passi lasciano una regola. Con la $\mathrm{R}{\to}$ che sta sotto, la derivazione è $\mathrm{R}{\to}$ sull'assioma $p \Rightarrow p$, con il termine $\lambda x_1{:}p.x_1$. Il programma stampa `cut on p ∧ p: premises of 3 and 2 rules, 3 steps, 1 rules after`.
:::

::: solution exr:cutel-not-invertible
1. Prendi $(p \to q) \to r \Rightarrow (p \to q) \to r$. È derivabile in G4ip; `seq -prove` dà

```text
R→   (p → q) → r ⇒ (p → q) → r
  L→→  (p → q) → r, p → q ⇒ r
    R→   p → q, q → r ⇒ p → q
      L0→  p → q, q → r, p ⇒ q
        Ax   q → r, p, q ⇒ q
    Ax   p → q, r ⇒ r
rules 6, sequents tried 6
```

La regola $\mathrm{L}{\to}{\to}$ su $(p \to q) \to r$ si applica al sequente finale stesso, con premessa sinistra $q \to r \Rightarrow p \to q$, e `seq -prove "q → r ⇒ p → q"` non trova alcuna derivazione, con il ramo fallito $q \to r \Rightarrow p \to q$, $q \to r, p \Rightarrow q$.

2. L'algoritmo applica $\mathrm{R}{\to}$ prima di $\mathrm{L}{\to}{\to}$, poiché $\mathrm{R}{\to}$ è invertibile. Dopo, $p \to q$ si trova a sinistra e la premessa sinistra di $\mathrm{L}{\to}{\to}$ è derivabile.
:::

::: solution exr:cutel-interpolant
1. $q$. La parte sinistra dà $p$ e $p \to q$, quindi $q$; con $q$, la parte destra dà $r \wedge s$ e quindi $r$. L'unico atomo comune a $p \wedge (p \to q)$ e a $q \to r \wedge s$, $r$ è $q$.
2. $q$, come nel @chk:cutel-consequences.
3. Il sequente è derivabile, quindi il teorema fornisce un interpolante. I suoi atomi devono comparire in $p$ e in $q \to q$, e non esiste un tale atomo. La formula $\top$ è un interpolante: $p \Rightarrow \top$ e $\top \Rightarrow q \to q$ sono derivabili.
:::

::: solution exr:cutel-de-morgan
Il dimostratore deriva le prime tre, con $9$, $8$ e $10$ regole, e fallisce su $\neg(p \wedge q) \to \neg p \vee \neg q$:

```text
no derivation, 8 sequents tried; a failed branch:
0  ⇒ ¬(p ∧ q) → ¬p ∨ ¬q
1  ¬(p ∧ q) ⇒ ¬p ∨ ¬q
2  p → ¬q ⇒ ¬p ∨ ¬q
3  p → ¬q ⇒ ¬p
4  p → ¬q, p ⇒ ⊥
5  p, ¬q ⇒ ⊥
```

La regola $\mathrm{L}{\wedge}{\to}$ trasforma $\neg(p \wedge q)$ in $p \to \neg q$, e poi la ricerca deve scegliere un lato della disgiunzione. Il ramo per $\neg p$ richiede $\bot$ da $p$ e $\neg q$, impossibile senza $q$; il ramo per $\neg q$ fallisce nello stesso modo. Il fallimento riflette la proprietà della disgiunzione: una dimostrazione dovrebbe decidere quale tra $\neg p$ e $\neg q$ vale a partire solo da $\neg(p \wedge q)$. Un modello di Kripke del Capitolo 3 con una radice dove non vale nulla e due mondi sopra di essa, uno con $p$ e uno con $q$, confuta la legge. In LK, `seq -lk` la deriva:

```text
R→   ⇒ ¬(p ∧ q) → ¬p ∨ ¬q
  L→   ¬(p ∧ q) ⇒ ¬p ∨ ¬q
    R∨   ⇒ ¬p ∨ ¬q, p ∧ q
      R∧   ⇒ p ∧ q, ¬p, ¬q
        R→   ⇒ ¬p, ¬q, p
          Ax   p ⇒ ¬q, p, ⊥
        R→   ⇒ ¬p, ¬q, q
          R→   p ⇒ ¬q, q, ⊥
            Ax   p, q ⇒ q, ⊥, ⊥
    L⊥   ⊥ ⇒ ¬p ∨ ¬q
```

Ogni riga mostra la conclusione della sua regola, con le formule nell'ordine in cui il programma le conserva.
:::

::: solution exr:cutel-growth-g4ip
`seq -growth 12` dà la colonna $1$, $9$, $27$, $75$, $195$, $483$, $1155$, $2691$, $6147$, $13827$, $30723$, $67587$, $147459$. I quozienti $(g_n - 3)/2^n = 3n$ suggeriscono
$$ g_n = 3n \cdot 2^n + 3 \qquad (n \geq 1), $$
e la formula vale per ogni $n$ da $1$ a $12$: per esempio $g_{12} = 36 \cdot 4096 + 3 = 147459$. Non vale per $n = 0$, dove la derivazione è un solo assioma. Il rapporto $g_n / (10 \cdot 2^n - 9)$ tende all'infinito come $3n/10$, quindi le derivazioni del dimostratore sono più grandi delle derivazioni senza tagli della @prop:cutel-growth di un fattore che cresce con $n$. È una misura fatta su un solo dimostratore e su una sola famiglia; non dimostriamo la formula.
:::

::: solution exr:cutel-lean-term
```lean
import Mathlib.Tactic.ITauto

theorem f16 (A : Prop) : ¬¬(¬¬A → A) := by itauto
#print axioms f16  -- does not depend on any axioms

theorem f16term (A : Prop) : ¬¬(¬¬A → A) :=
  fun h => h (fun nna => (nna (fun a => h (fun _ => a))).elim)
#print axioms f16term  -- does not depend on any axioms
```

Nel termine, $h$ confuta $\neg\neg A \to A$. Per arrivare a $\bot$, si applica $h$ a una funzione che prende $nna : \neg\neg A$ e produce una dimostrazione di $A$. Quella dimostrazione applica $nna$ a una confutazione di $A$: dato $a : A$, la funzione costante di valore $a$ è una dimostrazione di $\neg\neg A \to A$, e $h$ la confuta. Il risultato è una dimostrazione di $\bot$, e `.elim` la trasforma in una dimostrazione di $A$.

Sulla formula 20, `itauto` fallisce con il messaggio `itauto failed` e l'obiettivo `h0 : (A → B) → B, h1 : B → A ⊢ A`. La formula non ha nessuna dimostrazione intuizionistica: la @prop:cutel-g4ip-equivalent con la tavola della @sec:cutel-g4ip, oppure un contromodello di Kripke del Capitolo 3, lo mostrano. Si tratta di una tautologia classica, e `seq -lk` la deriva.
:::

::: solution exr:cutel-lk-tautology
1. $\mathrm{R}{\vee}$ dà $\Rightarrow p \to q, q \to p$. $\mathrm{R}{\to}$ su $p \to q$ dà $p \Rightarrow q, q \to p$, e $\mathrm{R}{\to}$ su $q \to p$ dà $p, q \Rightarrow q, p$, un assioma. `seq -lk` stampa le stesse quattro regole.
2. Se LJ derivasse $\Rightarrow (p \to q) \vee (q \to p)$, per la @prop:cutel-disjunction deriverebbe $\Rightarrow p \to q$ oppure $\Rightarrow q \to p$. L'assegnazione $p = 1$, $q = 0$ confuta la prima, e $p = 0$, $q = 1$ la seconda. Ma LJ deriva solo sequenti che valgono sotto ogni assegnazione, poiché ogni regola di LJ prende premesse che valgono sotto un'assegnazione e arriva a una conclusione che vale sotto la stessa. Quindi LJ non deriva la formula. `seq -prove` fallisce su di essa con il ramo $\Rightarrow (p \to q) \vee (q \to p)$, $\Rightarrow p \to q$, $p \Rightarrow q$.
:::

::: solution exr:cutel-admissible-proof
1. Ciascuna parte si dimostra per induzione sull'altezza $h$ della derivazione data $d$, come nella parte 1. Supponiamo che l'ultima regola di $d$ non agisca sulla formula in questione. Allora ogni premessa la contiene nella stessa posizione (una regola sinistra rimuove solo la sua formula principale, e la premessa sinistra di $\mathrm{L}{\to}$ non rimuove nulla; una regola destra mantiene il lato sinistro). Quindi l'ipotesi induttiva si applica alle premesse, e la stessa regola dà la conclusione. Un assioma o $\mathrm{L}{\bot}$ il cui atomo o $\bot$ non è la formula in questione resta un assioma o $\mathrm{L}{\bot}$. I nuovi casi:

   - parte 2: se l'ultima regola è $\mathrm{L}{\vee}$ su $A \vee B$, le sue premesse sono i due sequenti richiesti.
   - parte 3: se l'ultima regola è $\mathrm{L}{\to}$ su $A \to B$, la sua premessa destra è $\Gamma, B \Rightarrow C$.
   - parte 4: se l'ultima regola è $\mathrm{R}{\to}$, la sua premessa è $\Gamma, A \Rightarrow B$. Se è una regola sinistra, si usa l'ipotesi induttiva sulle premesse che hanno $A \to B$ a destra; la premessa sinistra di $\mathrm{L}{\to}$ va invece indebolita con $A$ (@lem:cutel-weaken). Non può essere un assioma, e con $\mathrm{L}{\bot}$ si prende $\mathrm{L}{\bot}$ con il nuovo sequente.
   - parte 5: se l'ultima regola è $\mathrm{R}{\wedge}$, le sue premesse sono i due sequenti. Per una regola sinistra si procede come nella parte 4, senza bisogno dell'indebolimento. Non può essere un assioma; con $\mathrm{L}{\bot}$ si prende $\mathrm{L}{\bot}$ con il nuovo lato destro.

In ogni caso la nuova derivazione non è più alta di $d$.
2. Se l'ultima regola è $\mathrm{L}{\to}$ su una formula $E \to F$ di $\Gamma$, con $\Gamma = \Gamma', E \to F$, le sue premesse sono $\Gamma, A, A \Rightarrow E$ e $\Gamma', F, A, A \Rightarrow C$, entrambe di altezza minore di $h$. L'ipotesi induttiva dà $\Gamma, A \Rightarrow E$ e $\Gamma', F, A \Rightarrow C$, e $\mathrm{L}{\to}$ dà $\Gamma, A \Rightarrow C$. Se è $\mathrm{R}{\to}$ con $C = E \to F$, la sua premessa è $\Gamma, A, A, E \Rightarrow F$; l'ipotesi induttiva dà $\Gamma, A, E \Rightarrow F$, e $\mathrm{R}{\to}$ dà $\Gamma, A \Rightarrow C$.
3. Il lato destro di un sequente di LJ è una sola formula. L'indebolimento a destra produrrebbe due formule, e una contrazione a destra non ha due copie da contrarre.
:::

::: solution exr:cutel-hauptsatz-cases
1. $d_1$ termina con $\mathrm{L}{\to}$ su $A \to B$, con $\Gamma = \Gamma', A \to B$, quindi le sue premesse derivano $\Gamma \Rightarrow A$ e $\Gamma', B \Rightarrow D$. La parte 3 della @prop:cutel-inversion trasforma $d_2$, una derivazione di $\Gamma', A \to B, D \Rightarrow C$, in una derivazione $d_2'$ di $\Gamma', B, D \Rightarrow C$ non più alta. Un taglio su $D$ tra la premessa destra di $d_1$ e $d_2'$ dà $\Gamma', B \Rightarrow C$. La formula di taglio è la stessa e la somma delle altezze è minore, poiché la premessa è più bassa di $d_1$ e $d_2'$ non è più alta di $d_2$. Quindi $\mathrm{L}{\to}$ con la premessa sinistra $\Gamma \Rightarrow A$ di $d_1$, invariata, dà $\Gamma \Rightarrow C$.
2. $d_1$ termina con una regola destra per $D$, e $d_2$ termina con $\mathrm{L}{\to}$ su $E \to F$ in $\Gamma = \Gamma', E \to F$. Le sue premesse derivano $\Gamma, D \Rightarrow E$ e $\Gamma', F, D \Rightarrow C$. Un taglio su $D$ tra $d_1$ e la prima dà $\Gamma \Rightarrow E$. La parte 3 della @prop:cutel-inversion trasforma $d_1$ in una derivazione di $\Gamma', F \Rightarrow D$ non più alta, e un taglio su $D$ con la seconda premessa dà $\Gamma', F \Rightarrow C$. In entrambi i tagli la formula è $D$ e la premessa destra è più bassa di $d_2$. Quindi $\mathrm{L}{\to}$ su $E \to F$ dà $\Gamma \Rightarrow C$.
3. $d_1$ termina con $\mathrm{R}{\vee}_1$ o $\mathrm{R}{\vee}_2$ da $\Gamma \Rightarrow A$ o $\Gamma \Rightarrow B$, e $d_2$ termina con $\mathrm{L}{\vee}$ su $A \vee B$, con premesse $\Gamma, A \Rightarrow C$ e $\Gamma, B \Rightarrow C$. Per $\mathrm{R}{\vee}_1$, un taglio su $A$ tra $\Gamma \Rightarrow A$ e $\Gamma, A \Rightarrow C$ dà $\Gamma \Rightarrow C$, e $|A| < |A \vee B|$. La premessa $\Gamma, B \Rightarrow C$ non viene usata. Per $\mathrm{R}{\vee}_2$ è lo stesso con $B$.
:::

::: solution exr:cutel-interpolation-proof
1. $\mathrm{L}{\vee}$ su $A \vee B$ nella parte 2: le premesse, con $A$ e $B$ nella parte 2, danno $I_1$ e $I_2$ con atomi in $\Gamma_1$ e in $\Gamma_2', A, C$, e in $\Gamma_1$ e in $\Gamma_2', B, C$. Quindi gli atomi di $I_1 \wedge I_2$ compaiono in $\Gamma_1$ e in $\Gamma_2', A \vee B, C$. $\mathrm{L}{\to}$ su $A \to B$ nella parte 2: $J$ ha i suoi atomi in $\Gamma_1$ e in $\Gamma_2, A$, e $A$ compare in $A \to B$, che sta in $\Gamma_2$. La formula $K$ ha i suoi atomi in $\Gamma_1$ e in $\Gamma_2', B, C$, e $B$ compare in $A \to B$. Quindi gli atomi di $J \wedge K$ compaiono in $\Gamma_1$ e in $\Gamma_2, C$.
2. Con la stessa divisione, la premessa sinistra darebbe $J$ con $\Gamma_1 \Rightarrow J$ e $\Gamma_2, J \Rightarrow A$. Gli atomi di $J$ comparirebbero in $\Gamma_2, A$, ma $A$ proviene dalla parte 1, quindi $J$ potrebbe avere atomi che non sono in $\Gamma_2, C$. Inoltre, la formula $A \to B$ sta nella parte 1, quindi $\Gamma_2, J \Rightarrow A$ non è utile sul lato della parte 2, che non può applicare $\mathrm{L}{\to}$ ad $A \to B$.
3. Sia $I$ un interpolante di $A \mid \; \Rightarrow B$. Non ha atomi. Per induzione su $I$, ogni formula costruita da $\bot$ con $\wedge$, $\vee$ e $\to$ è equivalente in LJ a $\bot$ o a $\top$: per esempio $\top \to \bot$ è equivalente a $\bot$ e $\bot \to D$ a $\top$. Se $I$ è equivalente a $\bot$, allora $A \Rightarrow I$ e un taglio dà $A \Rightarrow \bot$. Se $I$ è equivalente a $\top$, allora $\Rightarrow I$ e un taglio con $I \Rightarrow B$ danno $\Rightarrow B$. Per il @thm:cutel-hauptsatz, i tagli possono essere eliminati.
:::

::: solution exr:cutel-g4ip-terminates
1. $\mathrm{L}{\wedge}{\to}$. Con il nuovo peso, $w((A \wedge B) \to E) = w(A) + w(B) + w(E) + 2 = w(A \to (B \to E))$, quindi la premessa ha lo stesso peso della conclusione. Le altre regole continuano a diminuire il peso.
2. Con $\mathrm{L}{\vee}{\to}$ la somma passa da $w(A) + w(B) + w(E) + 2$ a $w(A) + w(B) + 2w(E) + 2$, che è maggiore, poiché $w(E) \geq 1$. Quindi la somma non è una misura che diminuisce; ogni nuova formula è però più leggera di quella tolta, e l'ordine sui multinsiemi ne tiene conto.
3. La regola $\mathrm{L}{\to}$ su $(p \to q) \to p$ ha come premessa sinistra $(p \to q) \to p \Rightarrow p \to q$ quando si applica a quello stesso sequente, quindi premessa e conclusione sono uguali, e lo sono anche i loro pesi.
:::

::: solution exr:cutel-gentzen1935
1. Sia $d_2$ una derivazione che termina con una contrazione da $\Gamma, D, D \Rightarrow C$ a $\Gamma, D \Rightarrow C$. Per portare in su il taglio, si taglia $d_1$ (indebolita con $D$) con la premessa; si ottiene $\Gamma, D \Rightarrow C$ con una premessa destra più bassa. Ma una copia di $D$ è ancora presente, e serve un secondo taglio tra $d_1$ e questo risultato. La sua premessa destra è il risultato della prima eliminazione del taglio, la cui altezza non è limitata da quella di $d_2$. Quindi la coppia $(|D|, h(d_1) + h(d_2))$ non necessariamente diminuisce.
2. Un mix elimina tutte le copie di $D$ dalla premessa destra in una volta sola. Un mix di $d_1$ con $\Gamma, D, D \Rightarrow C$ dà la stessa conclusione di un mix con $\Gamma, D \Rightarrow C$, e la premessa destra è più bassa. Non serve un secondo passo.
3. Un taglio è un mix seguito da indebolimenti che reintroducono le copie di $D$ che il mix ha rimosso, tranne quella che toglie anche il taglio. Un mix è una serie di contrazioni che riducono le copie di $D$ a una sola, seguita da un taglio.
4. La contrazione con conservazione dell'altezza, cioè il @thm:cutel-admissible. Il nostro LJ non ha regola di contrazione, quindi il caso del punto 1 non sorge. Dove la dimostrazione del @lem:cutel-cut incontra due copie di $D$, nel caso 1 con un assioma, le contrae per il teorema.
:::

::: solution exr:cutel-dyckhoff1992
1. Conta i connettivi di un sequente, su entrambi i lati. Ogni regola di LJ$^-$ ha premesse con meno connettivi della conclusione. Le regole destre e $\mathrm{L}{\wedge}$, $\mathrm{L}{\vee}$ ne rimuovono uno, e la nuova regola sostituisce $A \to B$ e $C$ con $A$ nella premessa sinistra e $A \to B$ con $B$ nella premessa destra. Quindi la lunghezza di un ramo è al massimo il numero di connettivi del sequente finale più uno, e la ricerca si ferma.
2. Una derivazione di $\Rightarrow \neg\neg(p \vee \neg p)$ deve terminare con $\mathrm{R}{\to}$, poiché il lato sinistro è vuoto, quindi richiede $\neg(p \vee \neg p) \Rightarrow \bot$. L'unica regola per questo è la nuova regola su $(p \vee \neg p) \to \bot$, con la premessa sinistra $\Rightarrow p \vee \neg p$. Questa richiede $\Rightarrow p$, che nessuna regola fornisce, oppure $\Rightarrow \neg p$, che richiede $p \Rightarrow \bot$, e neanche questo viene da qualche regola. Quindi LJ$^-$ non deriva il sequente. LJ lo deriva, poiché la formula ha il termine chiuso del Capitolo 3 e il @thm:cutel-translation si applica.
3. `seq -prove "¬¬(p ∨ ¬p)"` dà

```text
R→   ⇒ ¬¬(p ∨ ¬p)
  L∨→  ¬(p ∨ ¬p) ⇒ ⊥
    L→→  ¬p, ¬¬p ⇒ ⊥
      R→   ¬p, ⊥ → ⊥ ⇒ ¬p
        L0→  ¬p, ⊥ → ⊥, p ⇒ ⊥
          L⊥   ⊥ → ⊥, p, ⊥ ⇒ ⊥
      L⊥   ¬p, ⊥ ⇒ ⊥
rules 7, sequents tried 7
```

In LJ, la dimostrazione usa $\neg(p \vee \neg p)$ due volte: una volta per confutare $\neg p$, e una volta all'interno, su $p$. In G4ip, la regola $\mathrm{L}{\vee}{\to}$ suddivide $\neg(p \vee \neg p)$ in $\neg p$ e $\neg\neg p$, e ciascuna viene usata una volta: $\mathrm{L}{\to}{\to}$ usa $\neg\neg p$, e $\mathrm{L}0{\to}$ usa $\neg p$ su $p$. Quindi $\mathrm{L}{\vee}{\to}$ fa il lavoro del secondo uso.
:::
