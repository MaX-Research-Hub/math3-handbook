---
title: L'algoritmo DPLL
source: content/F2-logic/02-boolean-algebras-sat/08-bool-dpll.md
source_hash: "99e64b38"
translator: agent
reviewed_by: ""
---

La tavola di verità prova tutte le $2^n$ assegnazioni. Una ricerca che assegna una variabile alla volta può fermarsi appena una clausola è falsa, e spesso può dedurre il valore di una variabile invece di andare per tentativi. Questa è l'idea della procedura di M. Davis e H. Putnam del 1960 [@davis1960] nella forma di M. Davis, G. Logemann e D. Loveland del 1962 [@davis1962], chiamata **algoritmo DPLL** dai quattro nomi. I risolutori in uso oggi derivano da esso.

## Tre regole

Per un insieme $S$ di clausole e un letterale $\ell$, sia $S|_\ell$ ciò che resta di $S$ quando si rende vero $\ell$: cancella ogni clausola che contiene $\ell$, e cancella $\overline{\ell}$ da ogni altra clausola. La variabile di $\ell$ non compare in $S|_\ell$. Un'assegnazione $w$ con $w(\ell) = 1$ soddisfa $S$ esattamente quando soddisfa $S|_\ell$.

1. Se $S$ contiene la clausola unitaria $\{\ell\}$, ogni assegnazione che soddisfa $S$ rende vero $\ell$, quindi $S$ è soddisfacibile esattamente quando lo è $S|_\ell$. Sostituire $S$ con $S|_\ell$ per una clausola unitaria $\{\ell\}$, finché ne esiste una, è la **propagazione unitaria**.
2. Un letterale $\ell$ è puro in $S$ se $\overline{\ell}$ non compare in nessuna clausola. Allora $S|_\ell$ è un sottoinsieme di $S$, e un'assegnazione che soddisfa $S|_\ell$ lo soddisfa ancora quando si rende vero $\ell$, e quindi soddisfa $S$. Quindi $S$ è soddisfacibile esattamente quando lo è $S|_\ell$.
3. Per ogni letterale $\ell$, $S$ è soddisfacibile esattamente quando lo è $S|_\ell$ oppure $S|_{\overline{\ell}}$. Questa è la suddivisione.

Le prime due regole non perdono nulla e non richiedono ricerca. Solo la terza regola fa un tentativo.

::: algorithm alg:bool-dpll (DPLL)
1. finché $S$ ha una clausola unitaria $\{\ell\}$ o un letterale puro $\ell$: sostituisci $S$ con $S|_\ell$ e poni $\ell$ vero
2. se $S$ è vuoto: restituisci «soddisfacibile»
3. se $S$ contiene la clausola vuota: restituisci «insoddisfacibile»
4. scegli un letterale $\ell$ di $S$; se DPLL su $S|_\ell$ restituisce «soddisfacibile»: restituisci «soddisfacibile»
5. restituisci la risposta di DPLL su $S|_{\overline{\ell}}$
:::

::: proposition prop:bool-dpll-correct (Correttezza di DPLL)
Su ogni insieme finito $S$ di clausole, l'@alg:bool-dpll si ferma, e restituisce «soddisfacibile» esattamente quando $S$ è soddisfacibile. I letterali che pone veri lungo il cammino verso la risposta «soddisfacibile», insieme a valori qualsiasi per le altre variabili, danno un'assegnazione che soddisfa $S$.
:::

::: proof
Per induzione forte sul numero $n$ di variabili di $S$. Ogni sostituzione di $S$ con $S|_\ell$ elimina una variabile, quindi il passo 1 termina dopo al massimo $n$ giri, e per le regole 1 e 2 non cambia la risposta. Se il risultato è vuoto, è soddisfatto da ogni assegnazione; se contiene la clausola vuota, nessuna assegnazione lo soddisfa. Altrimenti i passi 4 e 5 chiamano DPLL su insiemi con meno variabili, che danno risposte corrette per ipotesi, e la regola 3 mostra che la risposta per $S$ è corretta. L'insieme dei letterali resi veri a ogni passo soddisfa le clausole cancellate in quel passo, e questo dà la seconda affermazione.
:::

## Un'esecuzione

Prendi le sei clausole della @fig:bool-opening:
$$ p \vee q, \quad \neg p \vee r, \quad \neg p \vee \neg r, \quad \neg q \vee s, \quad \neg q \vee \neg s \vee r, \quad q \vee \neg r \vee s. $$
Non c'è nessuna clausola unitaria, e ogni variabile compare sia positivamente sia negativamente, quindi nessun letterale è puro. Dividi rispetto a $p$. Con $p$ vero, la prima clausola scompare e le due successive diventano $r$ e $\neg r$. La propagazione unitaria pone $r$ vero, e $\neg r$ diventa la clausola vuota: questo ramo fallisce. Con $p$ falso, la prima clausola diventa la clausola unitaria $q$, e le due successive scompaiono. La propagazione unitaria pone $q$ vera, e lascia le clausole $s$ e $\neg s \vee r$. Pone $s$ vera, il che lascia $r$, e poi $r$ vera, il che non lascia nessuna clausola. La risposta è «soddisfacibile», con $p = 0$ e $q = r = s = 1$. L'esecuzione fa un solo tentativo e chiama DPLL 3 volte.

Il programma examples/F2/sat segue l'@alg:bool-dpll. Mantiene le clausole come slice di letterali interi, e `v` registra i valori assegnati finora; `assign(c, l, v)` calcola $S|_\ell$ e pone $\ell$ vero in `v`.

```go file=examples/F2/sat/dpll.go region=dpll
st.Calls++
for {
    if len(c) == 0 {
        return true // no clause is left: each clause is satisfied
    }
    l, ok := Lit(0), false
    for _, cl := range c {
        if len(cl) == 0 {
            return false // an empty clause: this branch fails
        }
        if len(cl) == 1 {
            l, ok = cl[0], true // a unit clause
        }
    }
    if !ok {
        l, ok = pure(c)
    }
    if !ok {
        break
    }
    c = assign(c, l, v) // unit propagation, or a pure literal
}
l := c[0][0] // split on a literal of the first clause
w := append([]int{}, v...)
if dpll(assign(c, l, w), w, st) {
    copy(v, w)
    return true
}
return dpll(assign(c, -l, v), v, st)
```

I test del pacchetto confrontano DPLL con la tavola di verità di examples/F2/formula su formule casuali con al più 12 variabili. Lo eseguono sulla CNF dell'@alg:bool-cnf e sulla trasformazione di Tseitin, e confrontano l'algoritmo di marcatura con DPLL sulle formule di Horn.

## Ingressi difficili

Il principio dei cassetti dice che $n + 1$ piccioni non entrano in $n$ caselle con al più un piccione per casella (@cor:card-pigeonhole). Come CNF, con una variabile $x_{ij}$ per "il piccione $i$ sta nella casella $j$", è l'insieme $P_n$ delle clausole
$$ x_{i1} \vee \dots \vee x_{in} \quad (1 \leq i \leq n + 1), \qquad \neg x_{ij} \vee \neg x_{kj} \quad (1 \leq j \leq n, \ 1 \leq i < k \leq n + 1). $$
Le prime clausole mettono ogni piccione in una casella, e le seconde impediscono a due piccioni di stare nella stessa casella. $P_n$ è insoddisfacibile, e ha $n(n + 1)$ variabili. Su $P_n$ il programma sopra fa $2 \cdot n! - 1$ chiamate per $n \leq 8$, e il suo tempo cresce nello stesso modo (@fig:bool-pigeonhole). Per $n = 8$ fa 80639 chiamate.

::: figure fig:bool-pigeonhole {fig=f2-bool-pigeonhole width=0.5}
Il numero di chiamate di DPLL sulle formule dei cassetti $P_n$ per $n$ da 1 a 8, su scala logaritmica, misurato con examples/F2/sat. I conteggi sono $2 \cdot n! - 1$: 1, 3, 11, 47, 239, 1439, 10079 e 80639. Il tempo cresce da microsecondi per $n \leq 2$ a 7 secondi per $n = 8$.
:::

Non è una debolezza della nostra scelta di letterali. A. Haken dimostrò nel 1985 che ogni refutazione di $P_n$ per risoluzione, una regola che combina due clausole, ha un numero di passi esponenziale in $n$ [@haken1985]. Un'esecuzione insoddisfacibile di DPLL si può trasformare in una refutazione per risoluzione di dimensioni circa uguali, quindi ogni esecuzione di DPLL su $P_n$ richiede tempo esponenziale, qualunque sia l'ordine delle suddivisioni.

I risolutori moderni aggiungono a DPLL l'apprendimento di nuove clausole da ogni ramo fallito, regole per la scelta della variabile successiva e riavvii. Risolvono molti problemi di grandi dimensioni che vengono dalla verifica di hardware e software, ma le formule dei cassetti restano difficili per loro.

::: check chk:bool-dpll
1. Calcola $S|_p$ per $S = \{p \vee q, \ \neg p \vee r, \ \neg q \vee \neg r\}$.
2. Quali letterali sono puri in $\{p \vee \neg q, \ \neg q \vee r, \ q \vee \neg r\}$?
3. Quante clausole ha $P_2$?
:::
