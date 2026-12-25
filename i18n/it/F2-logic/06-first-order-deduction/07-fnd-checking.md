---
title: Verifica di derivazioni del primo ordine
source: content/F2-logic/06-first-order-deduction/07-fnd-checking.md
source_hash: "ba0d4c06"
translator: agent
reviewed_by: ""
---

Il verificatore della @sec:pnd-checking si estende alle derivazioni del primo ordine. Le regole per i connettivi non richiedono modifiche. Le nuove regole richiedono due test sulle formule, uno per un'istanza $\varphi[t/x]$ e uno per una riscrittura mediante un'equazione, e la condizione sulla variabile propria richiede un test sulle ipotesi aperte di ogni premessa.

## Il formato del testo

Il pacchetto examples/F2/nd legge le derivazioni del primo ordine nel formato del Capitolo 3, con le formule del pacchetto examples/F2/fol del Capitolo 5. I nuovi nomi di regole sono `allI`, `allE`, `exI`, `exE`, `eqI` ed `eqE`. La regola `exE` prende un'etichetta, per l'ipotesi $\varphi$ della sua seconda premessa, e le altre nuove regole non ne prendono nessuna. La derivazione della @fig:fnd-opening è

```text
(impI 1 {∀x (P(x) ∧ Q(x)) → ∀x P(x)} (allI {∀x P(x)} (andE1 {P(x)}
    (allE {P(x) ∧ Q(x)} (hyp 1 {∀x (P(x) ∧ Q(x))})))))
```

Un passo di ${\forall}\mathrm{E}$ non indica il suo termine $t$: il verificatore lo trova. Dati $\varphi$, $x$ e $\psi$, la funzione `Instance` percorre $\varphi$ e $\psi$ insieme. Dove $\varphi$ ha un'occorrenza libera di $x$, la parte di $\psi$ nello stesso punto deve essere $t$, e tutte queste parti devono essere uguali. Negli altri punti le due formule devono coincidere. Alla fine, `Instance` verifica che $t$ sia sostituibile per $x$ in $\varphi$ (@def:fol-substitutable). Se $x$ non è libera in $\varphi$, allora $\psi$ deve essere $\varphi$ e qualsiasi termine va bene. Un passo di ${=}\mathrm{E}$ non indica nemmeno la sua formula $\varphi$. La funzione `Rewrites` verifica che la conclusione derivi dalla seconda premessa quando alcune occorrenze di $t$ sono sostituite con $u$. Verifica inoltre che nessuna occorrenza sostituita si trovi nell'ambito di un quantificatore su una variabile di $t$ o $u$. Un insieme così di occorrenze determina $\varphi$: si mette una nuova variabile nei posti sostituiti.

## Il test sulla variabile propria

La condizione di un passo di ${\forall}\mathrm{I}$ o ${\exists}\mathrm{E}$ riguarda le ipotesi aperte di una premessa. Una foglia d'ipotesi è aperta nella premessa di un passo $S$ esattamente quando $S$ si trova sul percorso dalla foglia alla radice, sotto la foglia. Se un passo scarica la foglia, $S$ deve trovarsi anche sopra quel passo. Il verificatore visita l'albero a partire dalla radice, come nell'@alg:pnd-check, e mantiene una pila delle condizioni in vigore. Ogni etichetta nell'ambito registra l'altezza della pila al passo che la scarica. A una foglia, le condizioni sopra questa altezza sono esattamente quelle dei passi tra la foglia e il passo che la scarica.

::: algorithm alg:fnd-eigenvariable (Verifica di una derivazione del primo ordine)
Ingresso: un albero $D$ di nodi. Uscita: la lista delle sue ipotesi aperte, oppure un errore.

1. visita$(D)$ con l'ambito vuoto e la pila $C$ vuota; restituisci la lista delle ipotesi aperte che la visita raccoglie
2. a un'ipotesi $\gamma$ con etichetta $n$: sia $k = h$ se $n$ è nell'ambito con la formula $\gamma$ e l'altezza $h$, altrimenti $k = 0$. Per ogni $(R, x)$ in $C$ sopra l'altezza $k$: se $x$ è libera in $\gamma$, errore
3. a un passo di ${\forall}\mathrm{I}$ su $x$: metti $(\forall\mathrm{I}, x)$ sulla pila, visita la premessa, toglilo dalla pila
4. a un passo di ${\exists}\mathrm{E}$ su $x$ con conclusione $\psi$ ed etichetta $n$: se $x$ è libera in $\psi$, errore. Visita la prima premessa. Metti $(\exists\mathrm{E}, x)$ sulla pila, visita la seconda premessa con $n$ nell'ambito per $\varphi$ all'altezza $|C|$, toglilo dalla pila
5. a un altro passo: verifica la regola come nell'@alg:pnd-check, con `Instance` per ${\forall}\mathrm{E}$ e ${\exists}\mathrm{I}$ e `Rewrites` per ${=}\mathrm{E}$; visita le premesse, con le etichette delle regole che scaricano nell'ambito all'altezza $|C|$
:::

Nel passo 4, l'etichetta di ${\exists}\mathrm{E}$ entra nell'ambito dopo la propria condizione, quindi il test salta l'ipotesi scaricata $\varphi$, in cui $x$ può essere libera. Nel programma, `test` è il passo 2, e `with` mette una condizione sulla pila, visita una premessa e la toglie:

```go file=examples/F2/nd/focheck.go region=fcheck
var conds []condition
// test checks the open assumption f against the conditions that came into force after the first k
test := func(f *fol.Formula, k int) error {
    for _, c := range conds[k:] {
        if f.IsFree(c.x) {
            return fmt.Errorf("nd: %s on %s breaks the eigenvariable condition: %s is free in the open "+
                "assumption %s", c.rule, c.x, c.x, f)
        }
    }
    return nil
}
```

I casi delle nuove regole seguono. Ogni commento indica la regola, e le condizioni di ${\forall}\mathrm{E}$, ${\exists}\mathrm{I}$ e ${=}\mathrm{E}$ sono dentro `Instance` e `Rewrites`:

```go file=examples/F2/nd/focheck.go region=quantifiers
case "allI": // ∀x φ from φ; x is not free in an open assumption of the premise
    if c.Kind != fol.All || !fol.Equal(c.A, s[0]) {
        return bad()
    }
    return with(d.Sub[0], "allI", c.Var, 0, nil)
case "allE": // φ[t/x] from ∀x φ, for a term t substitutable for x in φ
    if s[0].Kind != fol.All {
        return bad()
    }
    if _, ok := Instance(s[0].A, s[0].Var, c); !ok {
        return bad()
    }
case "exI": // ∃x φ from φ[t/x], for a term t substitutable for x in φ
    if c.Kind != fol.Ex {
        return bad()
    }
    if _, ok := Instance(c.A, c.Var, s[0]); !ok {
        return bad()
    }
case "exE": // ψ from ∃x φ and a derivation of ψ from [φ]; x is not free in ψ nor in another open assumption
    if s[0].Kind != fol.Ex || !fol.Equal(s[1], c) {
        return bad()
    }
    x := s[0].Var
    if c.IsFree(x) {
        return fmt.Errorf("nd: exE on %s breaks the eigenvariable condition: %s is free in the "+
            "conclusion %s", x, x, d.Concl)
    }
    if err := walk(d.Sub[0]); err != nil {
        return err
    }
    return with(d.Sub[1], "exE", x, d.Labels[0], s[0].A)
case "eqI": // t = t
    if c.Kind != fol.Eq || !fol.EqualTerms(c.Args[0], c.Args[1]) {
        return bad()
    }
case "eqE": // φ[u/x] from t = u and φ[t/x]
    if s[0].Kind != fol.Eq || !Rewrites(s[1], c, s[0].Args[0], s[0].Args[1]) {
        return bad()
    }
```

Nella derivazione difettosa della @fig:fnd-faulty-forall, il verificatore si ferma alla foglia $P(x)$. La sua etichetta 1 è entrata nell'ambito all'altezza 1, sotto il passo ${\forall}\mathrm{I}$ interno, e il messaggio è

```text
nd: allI on x breaks the eigenvariable condition: x is free in the open assumption P(x)
```

::: proposition prop:fnd-check (Il verificatore è corretto)
L'@alg:fnd-eigenvariable accetta un albero $D$ esattamente quando $D$ è una derivazione del primo ordine, e in tal caso restituisce le ipotesi aperte di $D$. Sia $n$ la lunghezza totale delle formule di $D$, e $q$ il numero massimo di passi di ${\forall}\mathrm{I}$ e ${\exists}\mathrm{E}$ su un percorso da una foglia alla radice. Se $D$ non ha passi di ${=}\mathrm{E}$, l'algoritmo richiede al massimo $c \cdot n (1 + q)$ passi per una costante $c$. Un passo di ${=}\mathrm{E}$ aggiunge al massimo $c$ volte il prodotto delle lunghezze delle sue formule.
:::

::: proof
I test delle regole sono quelli della @def:fnd-forall-rules, della @def:fnd-exists-rules e della @def:fnd-equality-rules, e l'ambito funziona come nella @prop:pnd-check. Per le condizioni, per induzione sulla visita, la pila contiene le condizioni dei passi sul percorso dalla radice al nodo corrente, in ordine. Un'etichetta nell'ambito registra il numero di quei passi sotto il passo che ha preso l'etichetta. Quindi a una foglia, le condizioni sopra l'altezza registrata, o tutte quelle per una foglia aperta in $D$, sono quelle dei passi nella cui premessa la foglia è aperta. Il passo 2 le verifica tutte, e il passo 4 verifica la conclusione di ${\exists}\mathrm{E}$.

Per il costo, ogni nodo è visitato una volta. Il test di una regola confronta le formule del suo passo. I confronti in `Instance` e nel test delle altre regole sono lineari nelle lunghezze delle formule, poiché ogni parte di una formula è confrontata una volta. In `Rewrites` ogni posizione della formula può essere confrontata con $t$, e questo dà il prodotto. A una foglia $\gamma$, il passo 2 verifica al massimo $q$ condizioni, ciascuna in tempo lineare nella lunghezza di $\gamma$.
:::

Nelle derivazioni di questo capitolo $q$ è al più 2, e il test costa poco. Una derivazione con $q$ grande ha catene lunghe di passi con quantificatori, e allora il test legge ogni foglia una volta per ogni passo.

::: check chk:fnd-checking
1. Scrivi la derivazione della @prop:fnd-exchange nel formato del testo.
2. A quale nodo e con quale messaggio il verificatore rifiuta l'albero dell'@ex:fnd-exists-faulty?
3. Che cosa restituisce `Instance` per $\varphi = P(x)$, $\psi = P(y)$, e per $\varphi = R(x, x)$, $\psi = R(c, y)$?
:::
