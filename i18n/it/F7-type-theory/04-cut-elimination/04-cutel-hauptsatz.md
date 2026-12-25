---
title: eliminazione del taglio
source: content/F7-type-theory/04-cut-elimination/04-cutel-hauptsatz.md
source_hash: "e5eace6a"
translator: agent
reviewed_by: ""
---

Questa sezione dimostra l'Hauptsatz di Gentzen, il teorema principale del suo articolo [@gentzen1935]. La dimostrazione è un programma che elimina i tagli uno alla volta, e mostra il costo: una derivazione può crescere esponenzialmente.

::: theorem thm:cutel-hauptsatz (Hauptsatz, Gentzen) {lean="none: the proof of cut elimination by induction on the cut formula and the heights is long"}
Se un sequente è derivabile in LJ + Cut, è derivabile in LJ.
:::

Il teorema è l'**eliminazione del taglio**. Il suo cuore è un lemma su un taglio le cui premesse non hanno taglio. Misuriamo una formula $D$ per il suo numero $|D|$ di connettivi, e una derivazione $d$ per la sua altezza $h(d)$ (@def:cutel-height).

::: lemma lem:cutel-cut (Un taglio) {lean="none: the proof that removes one cut by induction on the cut formula and the heights is long"}
Se $d_1$ deriva $\Gamma \Rightarrow D$ e $d_2$ deriva $\Gamma, D \Rightarrow C$ in LJ, allora $\Gamma \Rightarrow C$ è derivabile in LJ.
:::

::: proof
Procediamo per induzione sulla coppia $(|D|, h(d_1) + h(d_2))$ nell'ordine lessicografico. L'enunciato può essere usato per una formula di taglio con meno connettivi e con altezze qualsiasi, e per la stessa formula di taglio con una somma di altezze minore. Ci sono tre casi.

*Caso 1: $d_1$ termina con un assioma o con una regola sinistra.* Allora $D$ non interviene nell'ultima regola di $d_1$, e il taglio risale in $d_1$. Se $d_1$ è l'assioma $\Gamma', p \Rightarrow p$, allora $D = p$ è in $\Gamma$, e la contrazione (@thm:cutel-admissible) trasforma $\Gamma, D \Rightarrow C$ in $\Gamma \Rightarrow C$. Se $d_1$ è $\mathrm{L}{\bot}$, allora $\bot$ è in $\Gamma$ e $\Gamma \Rightarrow C$ è un'istanza di $\mathrm{L}{\bot}$. Se $d_1$ termina con $\mathrm{L}{\wedge}$ su $A \wedge B$, con $\Gamma = \Gamma', A \wedge B$, la sua premessa deriva $\Gamma', A, B \Rightarrow D$, e l'inversione (@prop:cutel-inversion) trasforma $d_2$ in una derivazione di $\Gamma', A, B, D \Rightarrow C$ che non è più alta. L'ipotesi induttiva, con una somma di altezze minore, dà $\Gamma', A, B \Rightarrow C$, e $\mathrm{L}{\wedge}$ dà $\Gamma \Rightarrow C$. Le regole $\mathrm{L}{\vee}$ e $\mathrm{L}{\to}$ si trattano allo stesso modo: tagliamo ogni premessa il cui lato destro è $D$ contro $d_2$ invertita nel modo adatto, e lasciamo la premessa sinistra di $\mathrm{L}{\to}$ così com'è.

*Caso 2: $d_1$ termina con una regola destra, e $d_2$ non termina con una regola sinistra che agisce su $D$.* Ora $D$ è composta, e il taglio risale in $d_2$. Se $d_2$ è un assioma, il suo atomo $C$ è in $\Gamma, D$ e non è $D$, quindi è in $\Gamma$ e $\Gamma \Rightarrow C$ è un assioma; $\mathrm{L}{\bot}$ è analogo. Se $d_2$ termina con una regola destra, tagliamo $d_1$ contro ogni premessa, dopo aver indebolito $d_1$ con $A$ per la premessa $\Gamma, D, A \Rightarrow B$ di $\mathrm{R}{\to}$, e applichiamo la regola. Se $d_2$ termina con una regola sinistra su una formula $E$ di $\Gamma$, ogni premessa ha ancora $D$ a sinistra. La tagliamo contro $d_1$ invertita sul lato sinistro di quella premessa (o contro $d_1$ stessa, per la premessa sinistra di $\mathrm{L}{\to}$), e applichiamo la regola. In ciascuno di questi tagli la formula di taglio è $D$, la derivazione da $d_1$ non è più alta di $d_1$, e la premessa di $d_2$ è più bassa di $d_2$.

*Caso 3: $d_1$ termina con la regola destra per $D$ e $d_2$ con la regola sinistra per $D$.* Il taglio è *principale*, e lo sostituiamo con tagli sulle parti di $D$.

Se $D = A \wedge B$, le premesse di $d_1$ derivano $\Gamma \Rightarrow A$ e $\Gamma \Rightarrow B$, e la premessa di $d_2$ deriva $\Gamma, A, B \Rightarrow C$. Un taglio su $A$, tra $\Gamma, B \Rightarrow A$ (indebolimento) e $\Gamma, B, A \Rightarrow C$, dà $\Gamma, B \Rightarrow C$, e un taglio su $B$ con $\Gamma \Rightarrow B$ dà $\Gamma \Rightarrow C$. Entrambe le formule di taglio hanno meno connettivi di $D$.

Se $D = A \vee B$ e $d_1$ termina con $\mathrm{R}{\vee}_1$, la sua premessa deriva $\Gamma \Rightarrow A$, e un taglio su $A$ con la premessa sinistra $\Gamma, A \Rightarrow C$ di $d_2$ dà $\Gamma \Rightarrow C$. La regola $\mathrm{R}{\vee}_2$ è analoga con $B$.

Se $D = A \to B$, la premessa di $d_1$ deriva $\Gamma, A \Rightarrow B$, e le premesse di $d_2$ derivano $\Gamma, A \to B \Rightarrow A$ e $\Gamma, B \Rightarrow C$. Tre taglio sostituiscono quello su $D$:

1. un taglio su $D$ tra $d_1$ e la premessa sinistra di $d_2$ dà $\Gamma \Rightarrow A$; la formula di taglio è la stessa, ma la premessa di $d_2$ è più bassa di $d_2$;
2. un taglio su $A$ tra questa derivazione di $\Gamma \Rightarrow A$ e la premessa $\Gamma, A \Rightarrow B$ di $d_1$ dà $\Gamma \Rightarrow B$;
3. un taglio su $B$ tra $\Gamma \Rightarrow B$ e la premessa destra $\Gamma, B \Rightarrow C$ di $d_2$ dà $\Gamma \Rightarrow C$.

Il secondo e il terzo taglio hanno premesse di altezza qualsiasi, cosa che l'induzione consente poiché $|A| < |D|$ e $|B| < |D|$. L'ipotesi induttiva elimina ogni taglio a sua volta.
:::

La @fig:cutel-principal disegna il caso di un'implicazione. Come i casi 1 e 2, può rendere la derivazione più grande: la derivazione $d_1$ è usata due volte, una volta nel primo taglio nuovo e una volta, tramite la sua premessa, nel secondo.

::: figure fig:cutel-principal {fig=f7-cutel-principal width=1.0}
Il taglio principale su $A \to B$. In alto, il taglio: la sua premessa sinistra $d_1$ termina con $\mathrm{R}{\to}$ da una derivazione $f_1$ di $\Gamma, A \Rightarrow B$, e la sua premessa destra $d_2$ termina con $\mathrm{L}{\to}$ da derivazioni $e_1$ di $\Gamma, A \to B \Rightarrow A$ e $e_2$ di $\Gamma, B \Rightarrow C$. In basso, i tre tagli della dimostrazione del @lem:cutel-cut che lo sostituiscono. Prima viene di nuovo il taglio su $A \to B$, ma contro la premessa più bassa $e_1$; poi un taglio su $A$ con $f_1$; poi un taglio su $B$ con $e_2$. Ogni taglio ha la sua formula di taglio accanto al nome.
:::

::: proof (del @thm:cutel-hauptsatz)
Procediamo per induzione sul numero dei tagli. Se una derivazione ha un taglio, ne prendiamo uno che non ne abbia altri sopra di sé. Le sue premesse sono derivazioni in LJ, quindi il @lem:cutel-cut sostituisce il taglio e le derivazioni sopra di esso con una derivazione in LJ con lo stesso sequente finale. La nuova derivazione ha un taglio in meno.
:::

## Il programma

La dimostrazione del lemma è la funzione `elim`, con gli stessi tre casi.

```go file=examples/F7/seq/cut.go region=cutel-elim
// elim takes cut-free derivations d1 of Γ ⇒ D and d2 of Γ, D ⇒ C and gives a cut-free derivation of Γ ⇒ C, by the
// cases of the proof of lem:cutel-cut: d1 does not end with a rule for D (the cut moves up into d1); d2 does
// not end with a rule for D (the cut moves up into d2); or both do, and the cut is replaced by cuts on the parts
// of D. Each call is one step; steps counts them.
func elim(d1, d2 *Deriv, steps *int) *Deriv {
    *steps++
    g, dd, c := d1.Seq.Gamma, d1.Seq.C, d2.Seq.C
    switch d1.Rule {
    case Ax: // D is an atom of Γ: contract the two copies in d2
        return Contract(d2, dd)
    case LBot:
        return mk(g, c, LBot, nil)
    case LAnd:
        return mk(g, c, LAnd, d1.Main, elim(d1.Prem[0], InvAnd(d2, d1.Main), steps))
    case LOr:
        r0 := elim(d1.Prem[0], InvOr(d2, d1.Main, 0), steps)
        r1 := elim(d1.Prem[1], InvOr(d2, d1.Main, 1), steps)
        return mk(g, c, LOr, d1.Main, r0, r1)
    case LImp:
        return mk(g, c, LImp, d1.Main, d1.Prem[0], elim(d1.Prem[1], InvImpL(d2, d1.Main), steps))
    }
    // d1 ends with the right rule for D
    if !acts(d2, dd) {
        switch d2.Rule {
        case Ax:
            return mk(g, c, Ax, c)
        case LBot:
            return mk(g, c, LBot, nil)
        case RAnd, ROr1, ROr2:
            prem := make([]*Deriv, len(d2.Prem))
            for i, p := range d2.Prem {
                prem[i] = elim(d1, p, steps)
            }
            return mk(g, c, d2.Rule, nil, prem...)
        case RImp:
            return mk(g, c, RImp, nil, elim(Weaken(d1, c.A), d2.Prem[0], steps))
        case LAnd:
            return mk(g, c, LAnd, d2.Main, elim(InvAnd(d1, d2.Main), d2.Prem[0], steps))
        case LOr:
            r0 := elim(InvOr(d1, d2.Main, 0), d2.Prem[0], steps)
            r1 := elim(InvOr(d1, d2.Main, 1), d2.Prem[1], steps)
            return mk(g, c, LOr, d2.Main, r0, r1)
        }
        // L→ on a formula M of Γ: the left premise keeps Γ, the right one has B for M
        r0 := elim(d1, d2.Prem[0], steps)
        r1 := elim(InvImpL(d1, d2.Main), d2.Prem[1], steps)
        return mk(g, c, LImp, d2.Main, r0, r1)
    }
    // both premises end with a rule for D: cut on the parts of D
    switch dd.Kind {
    case cuho.And: // Γ ⇒ A and Γ ⇒ B against Γ, A, B ⇒ C
        r := elim(Weaken(d1.Prem[0], dd.B), d2.Prem[0], steps) // Γ, B ⇒ C
        return elim(d1.Prem[1], r, steps)
    case cuho.Or: // Γ ⇒ A against Γ, A ⇒ C, or Γ ⇒ B against Γ, B ⇒ C
        side := 0
        if d1.Rule == ROr2 {
            side = 1
        }
        return elim(d1.Prem[0], d2.Prem[side], steps)
    }
    // Γ, A ⇒ B against Γ, A → B ⇒ A and Γ, B ⇒ C
    a := elim(d1, d2.Prem[0], steps)  // Γ ⇒ A, a cut on D with a lower d2
    b := elim(a, d1.Prem[0], steps)   // Γ ⇒ B, a cut on A
    return elim(b, d2.Prem[1], steps) // Γ ⇒ C, a cut on B
}
```

::: algorithm alg:cutel-eliminate (Eliminare i tagli) {lean="none: the algorithm needs the removal of one cut, lem:cutel-cut, which is not yet in Lean"}
Ingressi: una derivazione $d$ in LJ + Cut. Uscita: una derivazione in LJ dello stesso sequente finale, e un registro di ogni taglio.

1. Sostituisci la derivazione di ogni premessa dell'ultima regola di $d$ con il risultato che ne dà questo algoritmo, in modo che le premesse non abbiano taglio.
2. Se l'ultima regola non è un taglio, restituisci $d$ con le nuove premesse.
3. Se è un taglio, applica la procedura del @lem:cutel-cut (la funzione `elim`) alle due premesse. Registra la formula di taglio, le dimensioni delle premesse, il numero di passi e la dimensione del risultato, e restituisci il risultato.
:::

```go file=examples/F7/seq/cut.go region=cutel-eliminate
// Eliminate removes every cut of d, the upper cuts first, and records each one.
func Eliminate(d *Deriv) (*Deriv, []CutStep) {
    var log []CutStep
    var walk func(d *Deriv) *Deriv
    walk = func(d *Deriv) *Deriv {
        prem := make([]*Deriv, len(d.Prem))
        for i, p := range d.Prem {
            prem[i] = walk(p)
        }
        if d.Rule != Cut {
            return mk(d.Seq.Gamma, d.Seq.C, d.Rule, d.Main, prem...)
        }
        steps := 0
        r := elim(prem[0], prem[1], &steps)
        r = mk(d.Seq.Gamma, d.Seq.C, r.Rule, r.Main, r.Prem...)
        log = append(log, CutStep{d.Main, prem[0].Size(), prem[1].Size(), r.Size(), steps})
        return r
    }
    return walk(d), log
}
```

Sulla derivazione della @sec:cutel-translation, `seq -cut` continua dopo la derivazione con il registro del taglio, la derivazione senza tagli e il suo termine:

```text
cut on q ∧ p: premises of 5 and 2 rules, 5 steps, 2 rules after
cut-free: rules 3
R→   ⇒ p ∧ q → q
  L∧   p ∧ q ⇒ q
    Ax   p, q ⇒ q
term: λx1:p ∧ q.snd x1
```

I passi sono questi. La premessa sinistra termina con $\mathrm{R}{\wedge}$ e quella destra con $\mathrm{L}{\wedge}$ su $q \wedge p$, quindi il taglio è principale (caso 3). Diventa un taglio su $q$ e poi un taglio su $p$. Il taglio su $q$ ha una premessa sinistra che termina con $\mathrm{L}{\wedge}$ su $p \wedge q$, quindi risale in essa (caso 1) e incontra l'assioma $p, q \Rightarrow q$, che diventa una contrazione. Per il taglio su $p$ è lo stesso. In totale cinque chiamate lasciano $\mathrm{L}{\wedge}$ sopra un assioma, e il termine è la forma normale data dalla riduzione del Capitolo 3, $\lambda x_1{:}p \wedge q.\operatorname{snd} x_1$. La @fig:cutel-opening disegna le due derivazioni.

## Il costo dell'eliminazione del taglio

Un taglio è un lemma, e rimuoverlo significa dimostrare di nuovo il lemma in ogni punto in cui viene usato. Se un lemma è usato in due rami, la sua dimostrazione viene copiata, e se la dimostrazione di un lemma usa un altro lemma due volte, le copie si moltiplicano. Ecco una famiglia di sequenti in cui questo accade a ogni livello.

Per $n \geq 0$, sia $\Gamma_n$ il multinsieme con $q_0$ e, per $i = 1, \ldots, n$, le formule
$$ a_i \vee b_i, \qquad q_{i-1} \to a_i \to q_i, \qquad q_{i-1} \to b_i \to q_i, $$
tutte con atomi distinti. Il sequente $\Gamma_n \Rightarrow q_n$ è derivabile: da $q_{i-1}$, distinguendo i casi di $a_i \vee b_i$, si ha $q_i$ in entrambi. La derivazione $D_n$ della funzione `Family` dimostra ogni $q_i$ una volta sola, come lemma, e lo inserisce con un taglio:
$$ \dfrac{L_1 \qquad \dfrac{L_2 \qquad \dfrac{\vdots}{\Gamma_n, q_1, q_2 \Rightarrow q_n}}{\Gamma_n, q_1 \Rightarrow q_n}\ \mathrm{Cut}}{\Gamma_n \Rightarrow q_n}\ \mathrm{Cut} $$
dove $L_i$ deriva $\Gamma_n, q_1, \ldots, q_{i-1} \Rightarrow q_i$ con $\mathrm{L}{\vee}$ su $a_i \vee b_i$, e nel ramo di $a_i$ con $\mathrm{L}{\to}$ su $q_{i-1} \to a_i \to q_i$ e su $a_i \to q_i$, sopra tre assiomi; il ramo di $b_i$ è analogo. La cima della colonna destra è l'assioma $\Gamma_n, q_1, \ldots, q_n \Rightarrow q_n$.

::: proposition prop:cutel-growth (Crescita dell'eliminazione del taglio) {lean="none: the count of the rules that the algorithm makes needs the cut elimination algorithm, which is not yet in Lean"}
La derivazione $D_n$ ha $n$ taglio e $12n + 1$ regole. La derivazione senza tagli che l'@alg:cutel-eliminate ne ricava ha $10 \cdot 2^n - 9$ regole.
:::

::: proof
Ogni lemma $L_i$ ha $11$ regole: $\mathrm{L}{\vee}$ e due rami di $5$. Con il suo taglio, ogni livello ha $12$ regole, e con l'assioma in cima il totale è $12n + 1$.

Sia $r_i$ la dimensione della derivazione senza tagli che l'algoritmo ricava dalla parte di $D_n$ sopra il taglio su $q_{i-1}$, la parte che inizia con il taglio su $q_i$. Quindi $r_{n+1} = 1$, per l'assioma in cima, e la risposta è $r_1$. L'algoritmo rimuove prima i tagli più alti, quindi il taglio su $q_i$ è applicato a $L_i$ e a una derivazione senza tagli $R$ di dimensione $r_{i+1}$. Nessuna regola di $R$ agisce su una formula di livello $i$ o su $q_i$, quindi l'inversione su queste formule e la contrazione di $q_i$ cambiano solo i lati sinistri di $R$ e non la sua dimensione. Ora $L_i$ termina con $\mathrm{L}{\vee}$, una regola sinistra (caso 1), quindi il taglio entra in entrambi i rami, contro due copie invertite di $R$. In ogni ramo, il taglio attraversa $\mathrm{L}{\to}$ due volte, mantenendo ogni volta l'assioma della premessa sinistra, e incontra l'assioma $q_i \Rightarrow q_i$, che diventa una contrazione di $R$. Ogni ramo dà $2 + 2 + r_{i+1}$ regole, e con $\mathrm{L}{\vee}$,
$$ r_i = 2 r_{i+1} + 9. $$
Quindi $r_i + 9 = 2 (r_{i+1} + 9)$, e $r_1 + 9 = 2^n (r_{n+1} + 9) = 10 \cdot 2^n$.
:::

Il comando `seq -growth 10` costruisce $D_n$ per $n = 0, \ldots, 10$, rimuove i tagli, e inoltre esegue il dimostratore della @sec:cutel-g4ip su $\Gamma_n \Rightarrow q_n$:

```text
n  cuts  rules  cut-free  G4ip
0  0     1      1         1
1  1     13     11        9
2  2     25     31        27
3  3     37     71        75
4  4     49     151       195
5  5     61     311       483
6  6     73     631       1155
7  7     85     1271      2691
8  8     97     2551      6147
9  9     109    5111      13827
10 10    121    10231     30723
```

La @fig:cutel-growth disegna le tre colonne. La proposizione riguarda l'uscita di un algoritmo. Non dice che ogni derivazione senza tagli di $\Gamma_n \Rightarrow q_n$ sia grande, e qui non lo dimostriamo. Da $n = 3$ in poi, le derivazioni che G4ip trova sono ancora più grandi, e il rapporto con la colonna senza tagli cresce con $n$ (@exr:cutel-growth-g4ip), perché il dimostratore distingue i casi delle disgiunzioni senza usare lemmi. Ogni taglio in $D_n$ ha un atomo come formula di taglio, quindi la crescita viene dalle copie e non dal caso principale. Con formule di taglio composte, e in logica del primo ordine, la crescita può essere molto maggiore; [@troelstra2000] dà i limiti.

::: figure fig:cutel-growth {fig=f7-cutel-growth width=0.8}
Le dimensioni di tre derivazioni di $\Gamma_n \Rightarrow q_n$, su scala logaritmica, per $n = 0, \ldots, 10$. Sono la derivazione $D_n$ con $n$ taglio ($12n + 1$ regole), la derivazione senza tagli ricavata da questa con l'@alg:cutel-eliminate ($10 \cdot 2^n - 9$ regole), e la derivazione trovata dal dimostratore G4ip. I valori sono quelli stampati da `seq -growth 10`.
:::

::: check chk:cutel-hauptsatz
1. Nella dimostrazione del @lem:cutel-cut, quale caso si applica a un taglio la cui premessa sinistra è l'assioma $p \Rightarrow p$? Che cosa diventa?
2. Un taglio principale su $p \vee q$ ha una premessa sinistra che termina con $\mathrm{R}{\vee}_2$. Quale taglio lo sostituisce?
3. Qual è la dimensione della derivazione senza tagli per $n = 11$, secondo la @prop:cutel-growth?
:::
