---
title: Regole strutturali
source: content/F7-type-theory/04-cut-elimination/02-cutel-structural.md
source_hash: "833f3cf7"
translator: agent
reviewed_by: ""
---

Il calcolo di Gentzen aveva tre regole che non menzionano un connettivo, le *regole strutturali*. Lo scambio cambia l'ordine delle formule a sinistra, e LJ non ne ha bisogno, poiché i suoi lati sinistri sono multinsiemi. Le altre due sono l'indebolimento e la contrazione:
$$ \dfrac{\Gamma \Rightarrow C}{\Gamma, A \Rightarrow C}\ \mathrm{W} \qquad\qquad \dfrac{\Gamma, A, A \Rightarrow C}{\Gamma, A \Rightarrow C}\ \mathrm{C} $$
L'indebolimento aggiunge un'ipotesi che non viene usata, e la contrazione usa due volte un'ipotesi. Questa sezione mostra che LJ non ne ha bisogno come regole, e poi aggiunge la regola di cui tratta il resto del capitolo, il taglio.

Una regola è *ammissibile* in LJ se la sua conclusione è derivabile quando lo sono le sue premesse. È *ammissibile con conservazione dell'altezza* se inoltre una derivazione della premessa di altezza $h$ dà una derivazione della conclusione di altezza al massimo $h$.

## Indebolimento

::: lemma lem:cutel-weaken (Indebolimento)
Se $\Gamma \Rightarrow C$ ha una derivazione di altezza $h$, allora $\Gamma, A \Rightarrow C$ ha una derivazione di altezza $h$, per ogni formula $A$.
:::

::: proof
Aggiungi $A$ al lato sinistro di ogni sequente della derivazione. Ogni passo resta un'istanza della sua regola, poiché ogni regola di LJ consente qualsiasi contesto. Un assioma $\Gamma, p \Rightarrow p$ diventa l'assioma $\Gamma, A, p \Rightarrow p$, e in ogni altra regola $A$ entra nel contesto della conclusione e di ciascuna premessa. L'albero ha la stessa forma, quindi la stessa altezza.
:::

::: lean lem:cutel-weaken
:::

```go file=examples/F7/seq/admissible.go region=cutel-weaken
// Weaken adds a to the left side of every sequent of d: a derivation of Γ ⇒ C becomes one of Γ, a ⇒ C with the
// same height (lem:cutel-weaken).
func Weaken(d *Deriv, a *P) *Deriv {
    return down(d, func(g []*P) []*P { return with(g, a) }, func(p *Deriv) *Deriv { return Weaken(p, a) })
}
```

La funzione ausiliaria `down` ricostruisce l'ultimo passo di una derivazione con un nuovo lato sinistro e nuove premesse, e `with` aggiunge formule a un lato sinistro.

## Inversione

Una regola è *invertibile* se le sue premesse sono derivabili quando lo è la sua conclusione. Quasi tutte le regole di LJ lo sono, ed è questo che permette a una ricerca di applicarle senza dover scegliere.

::: proposition prop:cutel-inversion (Inversione)
Sia $h$ l'altezza di una derivazione del sequente a sinistra. Ciascun sequente a destra ha una derivazione di altezza al massimo $h$.

1. Da $\Gamma, A \wedge B \Rightarrow C$, il sequente $\Gamma, A, B \Rightarrow C$.
2. Da $\Gamma, A \vee B \Rightarrow C$, i sequenti $\Gamma, A \Rightarrow C$ e $\Gamma, B \Rightarrow C$.
3. Da $\Gamma, A \to B \Rightarrow C$, il sequente $\Gamma, B \Rightarrow C$.
4. Da $\Gamma \Rightarrow A \to B$, il sequente $\Gamma, A \Rightarrow B$.
5. Da $\Gamma \Rightarrow A \wedge B$, i sequenti $\Gamma \Rightarrow A$ e $\Gamma \Rightarrow B$.
:::

::: proof
Dimostriamo la parte 1 per induzione su $h$; l'@exr:cutel-admissible-proof chiede le altre parti, le cui dimostrazioni sono dello stesso tipo. Sia $d$ una derivazione di $\Gamma, A \wedge B \Rightarrow C$ di altezza $h$, e consideriamo la sua ultima regola.

Se è $\mathrm{L}{\wedge}$ che agisce su $A \wedge B$, la sua premessa è $\Gamma, A, B \Rightarrow C$, con una derivazione di altezza $h - 1$. Se è $\mathrm{Ax}$, allora $C$ è un atomo del lato sinistro, che non è $A \wedge B$, quindi $C$ è in $\Gamma$ e anche $\Gamma, A, B \Rightarrow C$ è un assioma. Se è $\mathrm{L}{\bot}$, allora $\bot$ è in $\Gamma$ e vale lo stesso. In ogni altro caso la regola agisce sul lato destro o su una formula di $\Gamma$, e ciascuna delle sue premesse ha $A \wedge B$ a sinistra. Infatti una regola sinistra toglie solo la sua formula principale, e la premessa sinistra di $\mathrm{L}{\to}$ non toglie nulla. Le premesse hanno altezza minore di $h$, quindi l'ipotesi induttiva sostituisce $A \wedge B$ con $A, B$ in ciascuna di esse, senza aumentare l'altezza, e la stessa regola dà $\Gamma, A, B \Rightarrow C$ con altezza al massimo $h$.
:::

::: lean prop:cutel-inversion
:::

Le funzioni `InvOr` e `InvImpL` per le parti 2 e 3 hanno la stessa forma di `InvAnd` per la parte 1. Ecco `InvAnd` e la funzione `InvImpR` per la parte 4, che deve indebolire:

```go file=examples/F7/seq/admissible.go region=cutel-invert
// InvAnd turns a derivation of Γ, A ∧ B ⇒ C into one of Γ, A, B ⇒ C, no higher (prop:cutel-inversion).
func InvAnd(d *Deriv, ab *P) *Deriv {
    if acts(d, ab) {
        return d.Prem[0]
    }
    edit := func(g []*P) []*P { return with(without(g, ab), ab.A, ab.B) }
    return down(d, edit, func(p *Deriv) *Deriv { return InvAnd(p, ab) })
}

// InvImpR turns a derivation of Γ ⇒ A → B into one of Γ, A ⇒ B. Every premise of a left rule has A → B on the
// right, except the left premise of L→, which gets A by weakening.
func InvImpR(d *Deriv) *Deriv {
    ab := d.Seq.C
    if d.Rule == RImp {
        return d.Prem[0]
    }
    prem := make([]*Deriv, len(d.Prem))
    for i, p := range d.Prem {
        if d.Rule == LImp && i == 0 {
            prem[i] = Weaken(p, ab.A)
        } else {
            prem[i] = InvImpR(p)
        }
    }
    return mk(with(d.Seq.Gamma, ab.A), ab.B, d.Rule, d.Main, prem...)
}
```

La funzione `acts` stabilisce se l'ultima regola è una regola sinistra che agisce su una data formula. Sugli assiomi `InvAnd` passa a `down`, che lascia un assioma invariato con il nuovo lato sinistro; questa è l'osservazione della dimostrazione.

Alcune regole mancano dall'elenco. Le regole $\mathrm{R}{\vee}_1$ e $\mathrm{R}{\vee}_2$ non sono invertibili: $p \vee q \Rightarrow p \vee q$ è derivabile per il @lem:cutel-identity, ma né $p \vee q \Rightarrow p$ né $p \vee q \Rightarrow q$ lo è. La premessa sinistra di $\mathrm{L}{\to}$ non è nemmeno garantita dalla conclusione: $p \to q \Rightarrow p \to q$ è derivabile, ma $p \to q \Rightarrow p$ non lo è. Per $p \vee q \Rightarrow p$, nessun assioma si applica, e l'unica altra regola è $\mathrm{L}{\vee}$, la cui premessa $q \Rightarrow p$ non è la conclusione di nessuna regola. Per $p \to q \Rightarrow p$, l'unica regola che si applica è $\mathrm{L}{\to}$, la cui premessa sinistra è di nuovo $p \to q \Rightarrow p$; quindi una derivazione di altezza minima conterrebbe una derivazione più bassa dello stesso sequente, e questo è impossibile. Una ricerca deve provare queste regole ed essere pronta a tornare indietro, ed è da qui che parte la @sec:cutel-g4ip.

## Contrazione

::: theorem thm:cutel-admissible (L'indebolimento e la contrazione sono ammissibili)
L'indebolimento e la contrazione sono ammissibili con conservazione dell'altezza in LJ. Una derivazione di $\Gamma \Rightarrow C$ di altezza $h$ dà una derivazione di $\Gamma, A \Rightarrow C$ di altezza $h$, e una derivazione di $\Gamma, A, A \Rightarrow C$ di altezza $h$ dà una derivazione di $\Gamma, A \Rightarrow C$ di altezza al massimo $h$.
:::

::: proof
L'indebolimento è il @lem:cutel-weaken. Per la contrazione procediamo per induzione su $h$, per tutti i $\Gamma$, $A$ e $C$ insieme. Sia $d$ una derivazione di $\Gamma, A, A \Rightarrow C$ di altezza $h$.

Supponiamo che l'ultima regola di $d$ non agisca su una copia di $A$. Allora, come nella dimostrazione della @prop:cutel-inversion, un assioma resta un assioma con una copia di $A$ in meno, e in ogni altra regola entrambe le copie di $A$ sono nel lato sinistro di ciascuna premessa. L'ipotesi induttiva rimuove una copia da ciascuna premessa, e la stessa regola dà $\Gamma, A \Rightarrow C$.

Se l'ultima regola agisce su una copia di $A$, consideriamo la forma di $A$.

Se $A = B \wedge D$, la premessa è $\Gamma, A, B, D \Rightarrow C$, di altezza $h - 1$. L'inversione (@prop:cutel-inversion, parte 1) dà $\Gamma, B, D, B, D \Rightarrow C$ con altezza al massimo $h - 1$, l'ipotesi induttiva applicata due volte dà $\Gamma, B, D \Rightarrow C$ con altezza al massimo $h - 1$, e $\mathrm{L}{\wedge}$ dà $\Gamma, A \Rightarrow C$.

Se $A = B \vee D$, le premesse sono $\Gamma, A, B \Rightarrow C$ e $\Gamma, A, D \Rightarrow C$. L'inversione (parte 2) trasforma la prima in $\Gamma, B, B \Rightarrow C$ e la seconda in $\Gamma, D, D \Rightarrow C$, l'ipotesi induttiva le contrae, e $\mathrm{L}{\vee}$ dà $\Gamma, A \Rightarrow C$.

Se $A = B \to D$, le premesse sono $\Gamma, A, A \Rightarrow B$, poiché la premessa sinistra di $\mathrm{L}{\to}$ mantiene entrambe le copie, e $\Gamma, A, D \Rightarrow C$. L'ipotesi induttiva trasforma la prima in $\Gamma, A \Rightarrow B$. L'inversione (parte 3) trasforma la seconda in $\Gamma, D, D \Rightarrow C$, e l'ipotesi induttiva in $\Gamma, D \Rightarrow C$. Allora $\mathrm{L}{\to}$ dà $\Gamma, A \Rightarrow C$.

Il caso in cui $A$ è un atomo o $\bot$ non può verificarsi qui, poiché nessuna regola agisce su un atomo o su $\bot$ a sinistra. In ogni caso la nuova derivazione ha altezza al massimo $h$.
:::

::: lean thm:cutel-admissible
:::

La dimostrazione è un programma. La funzione `Contract` la segue caso per caso.

```go file=examples/F7/seq/admissible.go region=cutel-contract
// Contract turns a derivation of Γ, A, A ⇒ C into one of Γ, A ⇒ C, no higher (thm:cutel-admissible). If the last
// rule acts on one copy of A, the other copy is taken apart by an inversion, and the parts are contracted.
func Contract(d *Deriv, a *P) *Deriv {
    g, c := without(d.Seq.Gamma, a), d.Seq.C
    if !acts(d, a) {
        return down(d, func(h []*P) []*P { return without(h, a) }, func(p *Deriv) *Deriv { return Contract(p, a) })
    }
    switch a.Kind {
    case cuho.And:
        p := InvAnd(d.Prem[0], a) // Γ', A, B, A, B ⇒ C
        return mk(g, c, LAnd, a, Contract(Contract(p, a.A), a.B))
    case cuho.Or:
        p0 := Contract(InvOr(d.Prem[0], a, 0), a.A)
        p1 := Contract(InvOr(d.Prem[1], a, 1), a.B)
        return mk(g, c, LOr, a, p0, p1)
    }
    p0 := Contract(d.Prem[0], a)               // Γ', A → B ⇒ A
    p1 := Contract(InvImpL(d.Prem[1], a), a.B) // Γ', B ⇒ C
    return mk(g, c, LImp, a, p0, p1)
}
```

## La regola di taglio

::: definition def:cutel-cut (Taglio)
La **regola di taglio** è la regola
$$ \dfrac{\Gamma \Rightarrow D \qquad \Gamma, D \Rightarrow C}{\Gamma \Rightarrow C}\ \mathrm{Cut} $$
per ogni multinsieme $\Gamma$ e formule $D$ e $C$. La formula $D$ è la *formula di taglio*. LJ con la regola di taglio è il calcolo LJ + Cut.
:::

::: lean def:cutel-cut
:::

Il taglio è il modo in cui un matematico usa un lemma: dimostra $D$ da $\Gamma$, poi usa $D$ con $\Gamma$ per dimostrare $C$. È corretto secondo la lettura dei sequenti, ed è la regola che rende brevi le derivazioni. È anche l'unica regola che viola la proprietà della sottoformula. La formula di taglio $D$ non compare nella conclusione, quindi una ricerca che legge il taglio dal basso verso l'alto dovrebbe indovinarla tra infinite formule. L'Hauptsatz di Gentzen, nella @sec:cutel-hauptsatz, afferma che la regola di taglio è ammissibile in LJ. La @sec:cutel-translation mostra prima che i tagli sono ciò che diventano le eliminazioni della deduzione naturale.

::: check chk:cutel-structural
1. Applica l'indebolimento per $r$ alla derivazione di $p \wedge q \Rightarrow q \wedge p$ della @sec:cutel-sequents. Che cosa cambia?
2. Trova una derivazione di $p \to q, p \Rightarrow q$ e invertila con la parte 3 della @prop:cutel-inversion. Quale sequente ottieni?
3. Perché la dimostrazione del @thm:cutel-admissible ha bisogno della parte 3 della @prop:cutel-inversion e non di una sua versione per la premessa sinistra di $\mathrm{L}{\to}$?
:::
