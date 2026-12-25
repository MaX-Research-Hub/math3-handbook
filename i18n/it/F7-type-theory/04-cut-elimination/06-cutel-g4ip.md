---
title: Un calcolo senza cicli
source: content/F7-type-theory/04-cut-elimination/06-cutel-g4ip.md
source_hash: "75444560"
translator: agent
reviewed_by: ""
---

Una ricerca in LJ può durare per sempre, e la dimostrazione della @prop:cutel-decidable la ferma solo con un limite che cresce come $s \cdot 2^s$. Questa sezione presenta il calcolo G4ip di Dyckhoff [@dyckhoff1992], trovato anche da Hudelmaier [@hudelmaier1993], in cui ogni premessa è più piccola della conclusione. In questo calcolo una ricerca si ferma su ogni sequente, senza limiti imposti e senza controllo dei cicli.

## Dove LJ entra in ciclo

Prendi il sequente $(p \to q) \to p \Rightarrow p$, il nucleo della legge di Peirce. Non è un assioma, e l'unica regola che si applica è $\mathrm{L}{\to}$ su $(p \to q) \to p$. La premessa destra $p \Rightarrow p$ è un assioma, e la premessa sinistra è
$$ (p \to q) \to p \Rightarrow p \to q. $$
A questo sequente si applicano due regole. La regola $\mathrm{R}{\to}$ dà $(p \to q) \to p, p \Rightarrow q$, sulla quale $\mathrm{L}{\to}$ dà la premessa sinistra $(p \to q) \to p, p \Rightarrow p \to q$, e $\mathrm{R}{\to}$ ancora dà lo stesso sequente con una copia in più di $p$. La regola $\mathrm{L}{\to}$ dà come premessa sinistra il sequente stesso. La @fig:cutel-loop disegna entrambi. Una ricerca che prova prima $\mathrm{L}{\to}$ non ritorna mai, e una ricerca che prova prima $\mathrm{R}{\to}$ produce sequenti sempre più lunghi. In entrambi i casi la causa è la premessa sinistra di $\mathrm{L}{\to}$, che conserva la sua formula principale.

::: figure fig:cutel-loop {fig=f7-cutel-loop width=1.0}
A sinistra, la ricerca in LJ di $(p \to q) \to p \Rightarrow p$, dal basso verso l'alto. La premessa sinistra di $\mathrm{L}{\to}$ su $(p \to q) \to p \Rightarrow p \to q$ è lo stesso sequente, indicato dalla freccia, e $\mathrm{R}{\to}$ aggiunge copie di $p$ senza fine. A destra, la ricerca in G4ip dello stesso sequente. La regola $\mathrm{L}{\to}{\to}$ sostituisce $(p \to q) \to p$ con $q \to p$, e dopo tre sequenti nessuna regola si applica a $q \to p, p \Rightarrow q$, quindi la ricerca si ferma senza una derivazione.
:::

Il rimedio è guardare dentro $A$ prima di applicare $\mathrm{L}{\to}$ su $A \to E$, e usare una regola diversa per ogni forma di $A$.

::: definition def:cutel-g4ip (G4ip)
Il calcolo G4ip ha l'assioma, $\mathrm{L}{\bot}$, le regole destre e le regole $\mathrm{L}{\wedge}$ e $\mathrm{L}{\vee}$ di LJ (@def:cutel-lj). Al posto di $\mathrm{L}{\to}$ ha quattro regole, distinte per la forma della formula a sinistra dell'implicazione, dove $p$ è un atomo:
$$ \dfrac{\Gamma, p, E \Rightarrow C}{\Gamma, p, p \to E \Rightarrow C}\ \mathrm{L}0{\to} \qquad \dfrac{\Gamma, A \to (B \to E) \Rightarrow C}{\Gamma, (A \wedge B) \to E \Rightarrow C}\ \mathrm{L}{\wedge}{\to} $$
$$ \dfrac{\Gamma, A \to E, B \to E \Rightarrow C}{\Gamma, (A \vee B) \to E \Rightarrow C}\ \mathrm{L}{\vee}{\to} \qquad \dfrac{\Gamma, B \to E \Rightarrow A \to B \qquad \Gamma, E \Rightarrow C}{\Gamma, (A \to B) \to E \Rightarrow C}\ \mathrm{L}{\to}{\to} $$
:::

::: lean def:cutel-g4ip
:::

Il calcolo G4ip è un **calcolo dei sequenti senza contrazione**: nessuna premessa di una regola contiene di nuovo la sua formula principale, quindi nessuna regola nasconde una contrazione. Una formula $\bot \to E$ non ha regola; è equivalente a $\top$, e resta a sinistra senza essere usata. Ognuna delle quattro regole è corretta: le nuove formule a sinistra di ogni premessa seguono dal lato sinistro della conclusione in LJ, quindi la conclusione segue dalle premesse. In $\mathrm{L}0{\to}$, l'atomo $p$ e $p \to E$ danno $E$; in $\mathrm{L}{\wedge}{\to}$ e $\mathrm{L}{\vee}{\to}$, le nuove formule seguono da quella vecchia. In $\mathrm{L}{\to}{\to}$, la formula $B \to E$ segue da $(A \to B) \to E$, e se $A \to B$ segue da essa, allora segue anche $E$.

La regola $\mathrm{L}{\to}{\to}$ è quella che elimina il ciclo. Si legge così: per usare $(A \to B) \to E$, dimostra $A \to B$, ma con l'ipotesi più debole $B \to E$ al posto di $(A \to B) \to E$. Questo basta, dato che l'ipotesi $(A \to B) \to E$ è utile solo in una dimostrazione di $A \to B$ quando si ha già $A$, e allora $A \to B$ equivale a $B$, quindi $B \to E$ fa lo stesso lavoro.

## La ricerca si ferma

Assegniamo a ogni formula un peso:
$$ \begin{gathered} w(p) = w(\bot) = 1, \quad w(A \wedge B) = w(A) + w(B) + 2, \\ w(A \vee B) = w(A) + w(B) + 1, \quad w(A \to B) = w(A) + w(B) + 1. \end{gathered} $$
Siano $M$ e $N$ due multinsiemi finiti di numeri. Scriviamo $N \prec M$ se $N$ si ottiene da $M$ mediante la rimozione di almeno un elemento e l'aggiunta, per ogni elemento rimosso, di un numero finito di elementi più piccoli di esso. Il *peso* di un sequente $\Gamma \Rightarrow C$ è il multinsieme dei pesi delle formule di $\Gamma$ e di $C$.

::: theorem thm:cutel-g4ip-terminates (G4ip termina)
Per ogni regola di G4ip, il peso di ogni premessa è più piccolo in $\prec$ del peso della conclusione. Quindi ogni ramo di una derivazione in G4ip, e ogni ramo di una ricerca di una derivazione, è finito, e la ricerca di una derivazione di un sequente in G4ip si ferma.
:::

::: proof
Per ogni regola, identifichiamo le formule che una premessa perde e quelle che guadagna, e verifichiamo che ogni guadagno sia più leggero di una perdita.

Le regole destre perdono $C$ e guadagnano le sue parti, e $\mathrm{L}{\wedge}$ e $\mathrm{L}{\vee}$ perdono la formula principale e guadagnano le sue parti. Ogni parte è più leggera del tutto. La regola $\mathrm{L}0{\to}$ perde $p \to E$ e guadagna $E$. La regola $\mathrm{L}{\wedge}{\to}$ perde $(A \wedge B) \to E$, di peso $w(A) + w(B) + w(E) + 3$, e guadagna $A \to (B \to E)$, di peso $w(A) + w(B) + w(E) + 2$; questo è il punto in cui serve il $2$ nel peso di $\wedge$. La regola $\mathrm{L}{\vee}{\to}$ perde $(A \vee B) \to E$, di peso $w(A) + w(B) + w(E) + 2$, e guadagna $A \to E$ e $B \to E$, ognuna più leggera. La premessa sinistra di $\mathrm{L}{\to}{\to}$ perde $(A \to B) \to E$, di peso $w(A) + w(B) + w(E) + 2$, e $C$, e guadagna $B \to E$ e $A \to B$, ognuna più leggera di $(A \to B) \to E$; la premessa destra perde $(A \to B) \to E$ e guadagna $E$.

La relazione $\prec$ è ben fondata sui pesi dei sequenti. Tutti i pesi in una ricerca a partire da un sequente $S$ sono al massimo il peso massimo $n$ in $S$, poiché ogni guadagno è più leggero di una perdita. A un multinsieme $M$ di numeri in $\{1, \ldots, n\}$ associamo il vettore $(c_n, c_{n-1}, \ldots, c_1)$, dove $c_k$ è il numero di copie di $k$ in $M$. Se $N \prec M$ e $k$ è l'elemento rimosso più grande, allora $N$ ha meno copie di $k$ di $M$ e lo stesso numero di ogni elemento più grande. Quindi il vettore di $N$ è più piccolo nell'ordine lessicografico. L'ordine lessicografico sui vettori di $n$ numeri naturali non ha catene decrescenti infinite, per induzione su $n$. In una catena così la prima componente non aumenta mai, quindi da un certo punto in poi resta uguale. Da quel punto le altre componenti formano una catena decrescente infinita di vettori di $n - 1$ numeri. Quindi un ramo non ha una catena decrescente infinita di pesi.

L'albero di ricerca di un sequente ha ramificazione finita: a ogni nodo le regole e le formule principali da provare sono in numero finito. Ogni ramo è finito, quindi per il lemma di König (@thm:psc-konig) l'albero è finito, e la ricerca si ferma.
:::

::: lean thm:cutel-g4ip-terminates
:::

::: proposition prop:cutel-g4ip-equivalent (G4ip e LJ) {lean="none: the proof of the equivalence of G4ip and LJ by the method of Dyckhoff is long"}
Un sequente è derivabile in G4ip se e solo se è derivabile in LJ.
:::

::: proof
Se un sequente è derivabile in G4ip, sostituiamo ogni regola di G4ip che non è una regola di LJ con un pezzo di una derivazione in LJ + Cut. La regola $\mathrm{L}0{\to}$ è $\mathrm{L}{\to}$ con l'assioma $\Gamma, p, p \to E \Rightarrow p$ come premessa sinistra. Per ciascuna delle altre tre, LJ deriva le nuove formule dalla formula principale, e un taglio su ciascuna nuova formula la collega alla premessa di G4ip, indebolita con la formula principale. Per esempio, per $\mathrm{L}{\to}{\to}$, LJ deriva $\Gamma, (A \to B) \to E \Rightarrow B \to E$, poiché $B$ dà $A \to B$; un taglio su $B \to E$ con la premessa sinistra dà $\Gamma, (A \to B) \to E \Rightarrow A \to B$, e $\mathrm{L}{\to}$ con la premessa destra dà la conclusione. Poi il @thm:cutel-hauptsatz elimina i tagli.

Il viceversa è il teorema principale di [@dyckhoff1992], e non lo dimostriamo qui. L'@exr:cutel-dyckhoff1992 mostra perché il rimedio più semplice, una regola $\mathrm{L}{\to}$ la cui premessa sinistra non contiene più $A \to B$, perde sequenti derivabili, e come fa G4ip a conservarli.
:::

La funzione `ToLJ` è la prima metà della dimostrazione, e `Eliminate` produce poi una derivazione in LJ. Per la seconda metà abbiamo indizi sperimentali, non una dimostrazione. Il test `TestG4ip` prende $3000$ formule casuali negli atomi $p$, $q$ e $r$. Il dimostratore di G4ip ne deriva $674$. Per ciascuna delle altre $2326$, il programma del Capitolo 3 trova un contromodello di Kripke con al massimo cinque mondi, quindi per la correttezza (@prop:cuho-kripke-sound) neanche LJ la deriva. Il test verifica inoltre ciascuna delle $674$ derivazioni, la trasforma in LJ, elimina i tagli e controlla che il termine abbia come tipo la formula.

## Il dimostratore

Il dimostratore applica le regole in un ordine che risparmia lavoro: la ricerca può applicare una regola invertibile (@sec:cutel-structural) e non tornare mai indietro. In G4ip, ogni regola è invertibile tranne $\mathrm{R}{\vee}_1$, $\mathrm{R}{\vee}_2$ e $\mathrm{L}{\to}{\to}$, e la premessa destra di $\mathrm{L}{\to}{\to}$ è derivabile ogni volta che lo è la conclusione [@dyckhoff1992]. Quindi solo queste tre regole richiedono un secondo tentativo.

::: algorithm alg:cutel-g4ip (Ricerca in G4ip) {lean="none: the search needs the list of all premises of each rule on a multiset, which is long to write in Lean"}
Ingressi: un sequente $\Gamma \Rightarrow C$. Uscita: una derivazione in G4ip, oppure un ramo su cui la ricerca ha fallito.

1. Se $C$ è un atomo in $\Gamma$, o se $\bot$ è in $\Gamma$, restituisci l'assioma o $\mathrm{L}{\bot}$.
2. Se $\Gamma$ ha una formula a cui si applica $\mathrm{L}{\wedge}$, $\mathrm{L}{\vee}$, $\mathrm{L}0{\to}$, $\mathrm{L}{\wedge}{\to}$ o $\mathrm{L}{\vee}{\to}$, applicala alla prima formula adatta, cerca le premesse e restituisci il risultato.
3. Se $C$ è $A \wedge B$ o $A \to B$, applica $\mathrm{R}{\wedge}$ o $\mathrm{R}{\to}$ e cerca le premesse.
4. Se $C$ è $A \vee B$, cerca $\Gamma \Rightarrow A$ e poi $\Gamma \Rightarrow B$, e restituisci la prima derivazione trovata.
5. Per ogni $(A \to B) \to E$ in $\Gamma$, cerca le due premesse di $\mathrm{L}{\to}{\to}$ e restituisci la prima derivazione trovata.
6. Restituisci il fallimento, con il primo ramo fallito.
:::

Per il @thm:cutel-g4ip-terminates, la ricorsione si ferma. Il programma conta i sequenti che prova. Ecco i passi da 2 a 5 della funzione `Prove`, dove `step` cerca una dopo l'altra le premesse di una regola e `try` conserva il primo ramo fallito:

```go file=examples/F7/seq/g4ip.go region=cutel-g4ip
for _, m := range g {
    rest := without(g, m)
    switch {
    case m.Kind == cuho.And:
        return step(LAnd, m, Sequent{with(rest, m.A, m.B), c})
    case m.Kind == cuho.Or:
        return step(LOr, m, Sequent{with(rest, m.A), c}, Sequent{with(rest, m.B), c})
    case m.Kind != cuho.Imp:
    case m.A.Kind == cuho.Atom && index(rest, m.A) >= 0:
        return step(L0Imp, m, Sequent{with(rest, m.B), c})
    case m.A.Kind == cuho.And:
        return step(LAndImp, m, Sequent{with(rest, cuho.Im(m.A.A, cuho.Im(m.A.B, m.B))), c})
    case m.A.Kind == cuho.Or:
        return step(LOrImp, m, Sequent{with(rest, cuho.Im(m.A.A, m.B), cuho.Im(m.A.B, m.B)), c})
    }
}
switch c.Kind {
case cuho.And:
    return step(RAnd, nil, Sequent{g, c.A}, Sequent{g, c.B})
case cuho.Imp:
    return step(RImp, nil, Sequent{with(g, c.A), c.B})
}
var first []Sequent
try := func(d *Deriv, f []Sequent) *Deriv {
    if d == nil && first == nil {
        first = f
    }
    return d
}
if c.Kind == cuho.Or {
    if d := try(step(ROr1, nil, Sequent{g, c.A})); d != nil {
        return d, nil
    }
    if d := try(step(ROr2, nil, Sequent{g, c.B})); d != nil {
        return d, nil
    }
}
for _, m := range g {
    if m.Kind == cuho.Imp && m.A.Kind == cuho.Imp {
        rest := without(g, m)
        p0 := Sequent{with(rest, cuho.Im(m.A.B, m.B)), m.A}
        if d := try(step(LImpImp, m, p0, Sequent{with(rest, m.B), c})); d != nil {
            return d, nil
        }
    }
}
```

Sul sequente di Peirce, `seq -prove "(p → q) → p ⇒ p"` stampa

```text
no derivation, 3 sequents tried; a failed branch:
0  (p → q) → p ⇒ p
1  q → p ⇒ p → q
2  q → p, p ⇒ q
```

che è la metà destra della @fig:cutel-loop. Nell'ultimo sequente, $q \to p$ richiede $q$, e nulla la fornisce. Su una formula che ha una derivazione, `seq -prove "((p → q) → p) → (p → q) → q"` trova una derivazione di $8$ regole dopo $8$ sequenti:

```text
R→   ⇒ ((p → q) → p) → (p → q) → q
  R→   (p → q) → p ⇒ (p → q) → q
    L→→  (p → q) → p, p → q ⇒ q
      R→   p → q, q → p ⇒ p → q
        L0→  p → q, q → p, p ⇒ q
          Ax   q → p, p, q ⇒ q
      L0→  p → q, p ⇒ q
        Ax   p, q ⇒ q
rules 8, sequents tried 8
```

Con il flag `-lj`, il comando prosegue: `ToLJ` produce la derivazione in LJ, con $16$ regole e un taglio su $q \to p$, e `Eliminate` (@alg:cutel-eliminate) elimina il taglio, lasciando $10$ regole. Da questa derivazione priva di tagli, `ToTerm` (@sec:cutel-translation) legge il termine
$$ \lambda x_1{:}(p \to q) \to p.\,\lambda x_2{:}p \to q.\,x_2\,(x_1\,(\lambda x_3{:}p.\,x_2\,x_3)). $$

Il comando `seq -twenty` esegue il dimostratore sulle venti formule del Capitolo 3 e confronta il numero di sequenti provati con il numero di nodi della ricerca di un abitante in quel capitolo (@alg:cuho-inhabit):

```text
1  p → p                                    G4ip true     2 sequents   search    2 nodes
2  p → q → p                                G4ip true     3 sequents   search    3 nodes
3  (p → q → r) → (p → q) → p → r            G4ip true     7 sequents   search    7 nodes
4  (p → q) → (q → r) → p → r                G4ip true     6 sequents   search    6 nodes
5  ((p → q) → p) → p                        G4ip false    4 sequents   search    4 nodes
6  ¬¬p → p                                  G4ip false    4 sequents   search    6 nodes
7  p → ¬¬p                                  G4ip true     4 sequents   search    5 nodes
8  ¬¬¬p → ¬p                                G4ip true     7 sequents   search    7 nodes
9  (p → q) → ¬q → ¬p                        G4ip true     6 sequents   search    7 nodes
10 (¬q → ¬p) → p → q                        G4ip false    5 sequents   search    7 nodes
11 p ∧ q → q ∧ p                            G4ip true     5 sequents   search    4 nodes
12 (p → q ∧ r) → (p → q) ∧ (p → r)          G4ip true    10 sequents   search    8 nodes
13 (p ∧ q → r) → p → q → r                  G4ip true     7 sequents   search    7 nodes
14 (p → q → r) → p ∧ q → r                  G4ip true     6 sequents   search    5 nodes
15 ¬(p ∧ ¬p)                                G4ip true     4 sequents   search    3 nodes
16 ¬¬(¬¬p → p)                              G4ip true     9 sequents   search   12 nodes
17 (¬¬p → ¬¬q) → ¬¬(p → q)                  G4ip true    17 sequents   search   15 nodes
18 ((p → q) → r) → q → r                    G4ip true     7 sequents   search    5 nodes
19 (¬p → p) → p                             G4ip false    4 sequents   search    4 nodes
20 ((p → q) → q) → (q → p) → p              G4ip false    5 sequents   search    8 nodes
```

Le due procedure concordano su ogni formula, e i loro costi sono vicini su questi piccoli ingressi. La ricerca del Capitolo 3 ha bisogno di un controllo sugli obiettivi ripetuti per fermarsi, e non gestisce $\vee$; il dimostratore di G4ip non ha bisogno né di controlli né di limiti, e gestisce tutti i connettivi.

## L'itauto di Lean

Mathlib, la libreria di matematica per Lean, ha la tattica `itauto`, una procedura decisionale per la logica proposizionale intuizionistica. La sua documentazione dice che implementa G4ip e cita [@dyckhoff1992]. Restituisce un termine di prova, e il termine non usa nessun assioma, quindi è una dimostrazione intuizionistica nel senso del Capitolo 3. La tattica `tauto` di Mathlib dimostra tautologie classiche e usa l'assioma della scelta. Il file seguente è stato verificato con Lean 4 e Mathlib:

```lean
import Mathlib.Tactic.Tauto
import Mathlib.Tactic.ITauto

theorem g4ipTerm (A B : Prop) : ((A → B) → A) → (A → B) → B :=
  fun x1 x2 => x2 (x1 (fun x3 => x2 x3))
#print axioms g4ipTerm  -- does not depend on any axioms

theorem byITauto (A B : Prop) : ((A → B) → A) → (A → B) → B := by itauto
#print axioms byITauto  -- does not depend on any axioms

theorem byTauto (A B : Prop) : ((A → B) → A) → (A → B) → B := by tauto
#print axioms byTauto  -- [propext, Classical.choice, Quot.sound]

theorem nnem (A : Prop) : ¬¬(A ∨ ¬A) := by itauto
#print axioms nnem  -- does not depend on any axioms
```

Il primo teorema è il termine trovato dal nostro programma, scritto in Lean. Sulla legge di Peirce $((A \to B) \to A) \to A$, `itauto` fallisce con il messaggio `itauto failed` e l'obiettivo `h0 : (A → B) → A ⊢ A`, proprio dove fallisce la ricerca di G4ip, mentre `tauto` la dimostra con gli assiomi classici.

::: check chk:cutel-g4ip
1. Quale regola di G4ip si applica a $(p \wedge q) \to r, p, q \Rightarrow r$, e qual è la sua premessa?
2. Calcola i pesi di $(p \vee q) \to r$ e delle formule che $\mathrm{L}{\vee}{\to}$ mette al suo posto.
3. Perché una ricerca in G4ip non incontra mai lo stesso sequente due volte su un ramo?
:::
