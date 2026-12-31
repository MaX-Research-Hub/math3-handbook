---
title: Al calcolatore
source: content/G17-geometric-group-theory/11-cube-complexes/08-spcc-computing.md
source_hash: "37aac54b"
translator: agent
reviewed_by: ""
---

Le due mosse della Sezione 11.4 danno un algoritmo veloce, e il completamento della Sezione 11.6 richiede solo tabelle di frecce.

::: algorithm alg:spcc-normal-form (Forma normale)
**In ingresso:** un grafo $\Gamma$, un ordine delle lettere e una parola $w$. **In uscita:** la forma normale di $w$ in $A_\Gamma$.

1. Parti dalla parola vuota $r$. Per ogni lettera $x$ di $w$, da sinistra a destra, torna indietro dalla fine di $r$ su tutte le lettere che sono unite a $x$. Se la lettera successiva è $x^{-1}$, cancellala da $r$. Altrimenti aggiungi $x$ in fondo a $r$.
2. Guarda le lettere di $r$ che sono unite a tutte le lettere che le precedono. Sposta nel risultato la prima di queste nell'ordine delle lettere. Ripeti con il resto di $r$ finché $r$ non è vuota.
:::

*Il passo 1 è corretto.* La parola $r$ è ridotta in ogni momento. Se $rx$ non è ridotta, allora per il @lem:spcc-cancel si ha $r = p\,x^{-1}u$ con $x$ unita a ogni lettera di $u$. Questo è ciò che la ricerca trova, e $rx = p\,u$ in $A_\Gamma$. Poiché $r \sim p\,u\,x^{-1}$, la parola $p\,u$ è ridotta. *Il passo 2 è corretto.* Una lettera si può portare in testa con scambi esattamente quando è unita a tutte le lettere che la precedono. Così troviamo la prima lettera più piccola tra tutte le parole equivalenti a $r$. Ciò che resta è determinato a meno di scambi, come nella dimostrazione del @thm:spcc-normal-form. Per una parola con $n$ lettere il passo 1 richiede al più $n^2$ confronti, e il passo 2 nella forma semplice del programma al più un multiplo costante di $n^3$ confronti.

Nel programma le lettere sono numeri: $2v$ rappresenta il vertice $v$, e $2v + 1$ il suo inverso. Quindi `x^1` è l'inverso di `x`.

```go file=examples/G17/cubes/raag.go region=reduce
// Reduce cancella ogni lettera rispetto all'ultima lettera della parola precedente che la blocca.
func (g Graph) Reduce(w []Letter) []Letter {
    var out []Letter
    for _, x := range w {
        i := len(out) - 1
        for i >= 0 && g.Joined(out[i], x) {
            i--
        }
        if i >= 0 && out[i] == x^1 {
            out = slices.Delete(out, i, i+1)
        } else {
            out = append(out, x)
        }
    }
    return out
}
```

Per il cammino $a, b, c, d$ e l'ordine $a, a^{-1}, b, b^{-1}, \dots$ il programma dà queste forme normali. Una lettera maiuscola è un inverso.

| Parola | Forma normale | Parola | Forma normale |
|---|---|---|---|
| $cabACB$ | vuota | $abcABC$ | $acAC$ |
| $adAD$ | $adAD$ | $dacDbA$ | $dacDAb$ |
| $bacBC$ | $a$ | $cbaBdC$ | $caCd$ |

::: algorithm alg:spcc-complete (Un rivestimento che mostra che $g \notin H$)
**In ingresso:** un grafo $\Gamma$, un complesso compatto $X$ con un'isometria locale in $S_\Gamma$ come tabella di frecce $\sigma_x$, un vertice $x_0$ e una parola $w$. **In uscita:** permutazioni $\tau_v$ che definiscono un rivestimento finito, e il vertice $y$ in cui finisce la parola.

1. Segui $w$ da $x_0$. Se manca la freccia con la lettera $z$ in $q$, trova tutti i vertici raggiungibili da $q$ con frecce le cui lettere sono unite a $z$. Aggiungi una copia di ogni vertice, le frecce tra le copie e una freccia con la lettera $z$ da ogni vertice alla sua copia.
2. Sia $y$ la fine del cammino. Per ogni $v \in V$ segui le frecce di $v$ da ogni vertice in cui nessuna freccia di $v$ arriva. Dall'ultimo vertice aggiungi una freccia al primo.
3. Restituisci le frecce e $y$. Se $y \neq x_0$, allora $w$ non sta in $H$, e lo stabilizzatore di $x_0$ è un sottogruppo di indice finito che contiene $H$ e non $w$.
:::

Il passo 1 è il @lem:spcc-attach, e il passo 2 è il @thm:spcc-completion. Nell'elenco successivo `Step[x][p]` è la fine della freccia con la lettera $x$ che parte da $p$, oppure $-1$.

```go file=examples/G17/cubes/complete.go region=close
// Close aggiunge una freccia dall'estremo di ogni cammino più lungo di frecce con una lettera alla sua origine.
func (p *Partial) Close() {
    for v := range p.G {
        x := Letter(2 * v)
        for start := range p.Step[x] {
            if p.Step[x^1][start] >= 0 {
                continue
            }
            end := start
            for p.Step[x][end] >= 0 {
                end = p.Step[x][end]
            }
            p.join(end, x, start)
        }
    }
}
```

Se $X$ è un solo vertice, l'algoritmo mostra che una parola ridotta non vuota non è $1$. La tabella seguente dà il numero di fogli.

| $\Gamma$ | Parola | Fogli | $\Gamma$ | Parola | Fogli |
|---|---|---|---|---|---|
| cammino $a, b, c$ | $acb$ | $6$ | cammino $a, b, c, d$ | $abcd$ | $8$ |
| cammino $a, b, c, d$ | $adAD$ | $5$ | triangolo | $abc$ | $8$ |
| cammino $a, b, c, d$ | $acbd$ | $8$ | ciclo $a, b, c, d, e$ | $acebd$ | $6$ |

Per il triangolo la parola $abc$ richiede tutto il cubo. Come prova il programma ha preso $750$ parole casuali con $8$ lettere e $250$ parole più lunghe che sono $1$ per costruzione, per un cammino con quattro vertici e per cicli con quattro e cinque vertici. Ha ridotto ogni parola e completato il cammino del risultato. In tutti i casi le nuove frecce erano permutazioni e le lettere unite commutavano. La parola agiva sul punto di partenza come la sua parola ridotta, e fissava il punto di partenza esattamente quando la parola ridotta era vuota. Il rivestimento più grande aveva $25$ fogli.

Un secondo programma nella stessa cartella trova gli iperpiani di un complesso di quadrati e verifica le quattro condizioni della @def:spcc-special. Conferma le affermazioni sulla superficie nell'@ex:spcc-genus-two, sulla bottiglia di Klein e sulle quattro configurazioni della @fig:spcc-pathologies.

::: check chk:spcc-computing
1. Esegui a mano il passo 1 dell'@alg:spcc-normal-form per $c\,a\,b\,a^{-1}c^{-1}b^{-1}$ e il cammino $a, b, c, d$. Qual è $r$ dopo ogni lettera?
2. Perché il passo 2 dell'@alg:spcc-complete aggiunge un laccio in un vertice senza una freccia di $v$?
:::
