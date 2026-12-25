---
title: Verifica delle dimostrazioni
source: content/F2-logic/03-propositional-deduction/08-pnd-checking.md
source_hash: "624fcbae"
translator: agent
reviewed_by: ""
---

La proprietà 2 della @sec:pnd-why richiede che un algoritmo possa verificare una dimostrazione. Questa sezione fornisce l'algoritmo per la deduzione naturale e mostra che funziona in tempo lineare. Fornisce anche una seconda disposizione delle stesse derivazioni, in righe numerate, che è la forma usata in molti libri di testo e in alcuni assistenti di dimostrazione.

## Derivazioni come dati

Un programma memorizza una derivazione come un albero di nodi. Ogni nodo contiene il nome della sua regola, le sue etichette, la sua conclusione e la lista delle derivazioni delle sue premesse. Un'ipotesi è un nodo con la regola `hyp`, la sua etichetta e nessuna premessa. Il pacchetto examples/F2/nd legge le derivazioni in un formato di testo con una coppia di parentesi per ogni nodo:

```text
(impI 1 {p → (q → p)} (impI 2 {q → p} (hyp 1 {p})))
```

Questa è la derivazione dell'@ex:pnd-h1 per $p$ e $q$. I nomi delle regole sono `andI`, `andE1`, `andE2`, `impI`, `impE`, `orI1`, `orI2`, `orE`, `botE` e `raa`. La regola `orE` prende due etichette, le altre regole che scaricano ne prendono una, e le altre regole non ne prendono nessuna.

## Il verificatore

Una prima idea è calcolare le ipotesi aperte dalle foglie verso l'alto, come fa il passo 2 della @def:pnd-derivation. Il verificatore del pacchetto procede nel senso opposto, dalla radice verso l'alto. Mantiene un ambito, cioè un'applicazione dalle etichette alle formule. Quando entra in una premessa in cui una regola scarica $\psi$ con l'etichetta $n$, imposta $n$ a $\psi$, e quando esce dalla premessa ripristina il valore precedente. Un'ipotesi con un'etichetta nell'ambito deve portare la formula dell'ambito, ed è scaricata. Un'ipotesi la cui etichetta non è nell'ambito è aperta.

::: algorithm alg:pnd-check (Verifica una derivazione)
Ingresso: un albero $D$ di nodi. Uscita: la lista delle sue ipotesi aperte, oppure un errore.

1. visita$(D, s)$ con l'ambito vuoto $s$; restituisci la lista delle ipotesi aperte che la visita raccoglie
2. visita$(D, s)$: se $D$ è un'ipotesi $\varphi$ con l'etichetta $n$:
3. se $n \in s$ e $s(n) \neq \varphi$: errore; se $n \notin s$: aggiungi $(\varphi, n)$ alla lista
4. altrimenti: se la conclusione di $D$ e le conclusioni delle sue premesse non formano un'istanza della sua regola: errore
5. per ogni premessa $D_i$: se in essa la regola scarica $\psi$ con l'etichetta $n \geq 1$, visita$(D_i, s[n \mapsto \psi])$, altrimenti visita$(D_i, s)$
:::

Il programma segue l'algoritmo. In esso, `Norm` sostituisce $\neg \varphi$ con $\varphi \to \bot$ e $\varphi \leftrightarrow \psi$ con la congiunzione di due implicazioni, così che le regole vedano solo $\wedge$, $\vee$, $\to$ e $\bot$. La funzione `under` visita una premessa con un'etichetta in più nell'ambito.

```go file=examples/F2/nd/check.go region=check
var open []*formula.Formula
scope := map[int]*formula.Formula{}
var walk func(d *Derivation) error
// under walks d with the label l in scope for the formula f, and then restores the scope
under := func(d *Derivation, l int, f *formula.Formula) error {
    if l == 0 {
        return fmt.Errorf("nd: label 0 cannot be discharged")
    }
    old, had := scope[l]
    scope[l] = f
    err := walk(d)
    if had {
        scope[l] = old
    } else {
        delete(scope, l)
    }
    return err
}
walk = func(d *Derivation) error {
    c := Norm(d.Concl)
    s := make([]*formula.Formula, len(d.Sub))
    for i, p := range d.Sub {
        s[i] = Norm(p.Concl)
    }
    bad := func() error { return fmt.Errorf("nd: the rule %s does not give %s", d.Rule, d.Concl) }
    switch d.Rule {
    case "hyp":
        if f, ok := scope[d.Labels[0]]; ok {
            if !formula.Equal(f, c) {
                return fmt.Errorf("nd: the assumption %s has label %d, which discharges %s", d.Concl,
                    d.Labels[0], f)
            }
            return nil
        }
        open = append(open, d.Concl)
        return nil
    case "andI":
        if !formula.Equal(c, formula.Conj(s[0], s[1])) {
            return bad()
        }
    case "andE1", "andE2":
        if s[0].Kind != formula.And || !formula.Equal(c, part(s[0], d.Rule == "andE1")) {
            return bad()
        }
    case "impI":
        if c.Kind != formula.Imp || !formula.Equal(c.B, s[0]) {
            return bad()
        }
        return under(d.Sub[0], d.Labels[0], c.A)
    case "impE":
        if !formula.Equal(s[0], formula.Impl(s[1], c)) {
            return bad()
        }
    case "orI1", "orI2":
        if c.Kind != formula.Or || !formula.Equal(s[0], part(c, d.Rule == "orI1")) {
            return bad()
        }
    case "orE":
        if s[0].Kind != formula.Or || !formula.Equal(s[1], c) || !formula.Equal(s[2], c) {
            return bad()
        }
        if err := walk(d.Sub[0]); err != nil {
            return err
        }
        if err := under(d.Sub[1], d.Labels[0], s[0].A); err != nil {
            return err
        }
        return under(d.Sub[2], d.Labels[1], s[0].B)
    case "botE":
        if !formula.Equal(s[0], bot) {
            return bad()
        }
    case "raa":
        if !formula.Equal(s[0], bot) {
            return bad()
        }
        return under(d.Sub[0], d.Labels[0], formula.Impl(c, bot))
    }
    for _, p := range d.Sub {
        if err := walk(p); err != nil {
            return err
        }
    }
    return nil
}
err := walk(d)
```

::: proposition prop:pnd-check (Il verificatore è corretto e lineare)
L'@alg:pnd-check segnala un errore esattamente quando $D$ non è una derivazione. Se $D$ è una derivazione, restituisce le ipotesi aperte della @def:pnd-open-assumption. Visita ogni nodo una volta sola, e il suo tempo è lineare nella lunghezza totale delle formule di $D$.
:::

::: proof
Per induzione su $D$ mostriamo che visita$(D, s)$ termina senza errori se e solo se $D$ è una derivazione e ogni coppia aperta $(\chi, n)$ di $D$ con $n \in s$ ha $\chi = s(n)$. In tal caso raccoglie le coppie aperte di $D$ la cui etichetta non è in $s$. Per una foglia questo è il passo 3. Per un nodo con una regola, il passo 4 verifica l'istanza. Sia la regola che scarica $\psi$ con l'etichetta $n$ nella premessa $D_i$. Per l'ipotesi, la visita su $D_i$ riesce esattamente quando $D_i$ è una derivazione, le sue coppie aperte con etichetta $n$ hanno la formula $\psi$, e le sue altre coppie aperte coincidono con $s$. La seconda di queste affermazioni è la condizione del passo 2 della @def:pnd-derivation. La visita raccoglie le coppie aperte di $D_i$ senza l'etichetta $n$ e senza le etichette di $s$, che sono quelle che restano aperte in $D$. Con l'ambito vuoto alla radice, si ottiene la tesi. Ogni nodo è visitato una volta, e il lavoro su un nodo è un confronto tra formule, in tempo lineare nella loro lunghezza; un'applicazione fornisce ogni passo dell'ambito in tempo costante in media.
:::

La @fig:pnd-checker mostra l'ambito a ogni riga della derivazione di H2. Un programma che verifica una derivazione non richiede alcuna ricerca né alcuna tavola di verità. La derivazione contiene tutte le informazioni, e il verificatore si limita a confermare ogni passo. Questo è ciò che rende affidabili gli assistenti di dimostrazione: il programma che verifica le dimostrazioni è piccolo, e tutta la ricerca delle dimostrazioni avviene fuori da esso.

::: figure fig:pnd-checker {fig=f2-pnd-checker width=0.95}
L'@alg:pnd-check sulla derivazione dell'assioma H2. Dalla conclusione verso l'alto, ogni ${\to}\mathrm{I}$ aggiunge la sua etichetta all'ambito, mostrato a destra riga per riga. Ogni foglia, in colore, trova la sua etichetta nell'ambito della sua riga con la stessa formula, così tutte e quattro le foglie sono scaricate e la derivazione non ha ipotesi aperte.
:::

## Righe con riquadri

Una derivazione può anche essere scritta come righe numerate. Ogni riga ha una formula e un motivo. Un'ipotesi apre un riquadro, disegnata come una barra verticale, e la regola che scarica l'ipotesi chiude il riquadro: la regola cita l'intero riquadro come un intervallo di righe. Una riga dentro un riquadro può usare le righe sopra di essa nello stesso riquadro o in un riquadro che lo contiene, ma non righe dentro un riquadro già chiuso. Questa è la disposizione di F. B. Fitch, e la @fig:pnd-fitch mostra la stessa derivazione in entrambi i modi.

::: figure fig:pnd-fitch {fig=f2-pnd-fitch width=0.95}
La derivazione di $(p \vee q) \to (q \vee p)$ come albero (a sinistra) e come sette righe con riquadri (a destra). Il riquadro della riga 1 si estende fino alla riga 6, e ${\to}\mathrm{I}$ alla riga 7 lo chiude. I riquadri dalla riga 2 alla riga 3 e dalla riga 4 alla riga 5 sono i due casi di ${\vee}\mathrm{E}$ alla riga 6.
:::

Le due disposizioni contengono le stesse informazioni. Per trasformare delle righe in un albero, si parte dall'ultima riga e si disegnano sopra ogni riga gli alberi delle righe che essa cita, e un'ipotesi chiusa da un riquadro diventa una foglia scaricata. Una riga citata due volte produce due copie, quindi l'albero può essere più grande dell'elenco di righe. Per trasformare un albero in righe, si elencano i suoi nodi in modo che ogni premessa venga prima della sua conclusione, e si disegna un riquadro per ogni ipotesi scaricata attorno alle righe che da essa dipendono. Le righe sono più facili da scrivere a mano, poiché crescono dall'alto verso il basso. L'albero mostra a colpo d'occhio da quali ipotesi ogni formula dipende.

::: check chk:pnd-checking
1. Scrivi l'albero di destra della @fig:pnd-discharge nel formato di testo.
2. Che cosa segnala l'@alg:pnd-check per `(impI 1 {p → q} (hyp 1 {q}))`?
3. Nella @fig:pnd-fitch, la riga 5 può citare la riga 3? Perché no?
:::
