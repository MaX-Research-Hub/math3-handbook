---
title: "Al calcolatore"
source: content/G17-geometric-group-theory/06-bass-serre-theory/09-bsth-computing.md
source_hash: "e293c412"
translator: agent
reviewed_by: ""
---

Il lemma di Britton e la forma normale di un amalgama diventano programmi con una pila.

::: algorithm alg:bsth-reduce (Riduzione di Britton in BS(m, n))
In ingresso: una parola $a^{k_0}t^{\varepsilon_1}a^{k_1} \cdots t^{\varepsilon_r}a^{k_r}$. In uscita: una parola ridotta per lo stesso elemento di $BS(m, n)$.

1. Comincia con $a^{k_0}$ e aggiungi le coppie $t^{\varepsilon_i}a^{k_i}$ una dopo l'altra.
2. Prima di ogni aggiunta guarda la fine $t^{\delta}a^k$ della parola costruita finora. Se $\delta = 1$, $\varepsilon_i = -1$ e $m$ divide $k$, allora sostituisci $t^{\delta}a^kt^{\varepsilon_i}$ con $a^{kn/m}$. Se $\delta = -1$, $\varepsilon_i = 1$ e $n$ divide $k$, allora sostituisci con $a^{km/n}$. Poi unisci le potenze di $a$ alla fine.
:::

Dopo ogni passo la parola è ridotta, poiché solo la sua fine può contenere un pizzico. Per il @thm:bsth-britton l'elemento è $1$ esattamente quando il risultato è $a^0$. La parola dell'@ex:bsth-not-one non cambia, e il programma riduce la sua immagine con $a \mapsto a^2$ a $a^0$. Gli esponenti possono crescere in modo esponenziale, poiché $t^rat^{-r} = a^{2^r}$ in $BS(1, 2)$.

```go file=examples/G17/trees/trees.go region=reduce
// Reduce rimuove tutti i pizzichi da w.
func (g BS) Reduce(w Word) Word {
    r := Word{A: []int{w.A[0]}}
    for i, e := range w.T {
        k := len(r.T)
        from, to := g.N, g.M // per t^-1 a^from t = a^to
        if e == -1 {
            from, to = g.M, g.N
        }
        if k > 0 && r.T[k-1] == -e && r.A[k]%from == 0 {
            c := r.A[k] / from * to
            r = Word{r.A[:k], r.T[:k-1]}
            r.A[k-1] += c + w.A[i+1]
            continue
        }
        r = Word{append(r.A, w.A[i+1]), append(r.T, e)}
    }
    return r
}
```

::: algorithm alg:bsth-sl2 (Una matrice come parola)
In ingresso: $M \in SL(2, \mathbb{Z})$. In uscita: la forma normale di $M$ in $S$ e $U$.

1. Sia $c$ l'elemento sotto l'elemento $a$ nella prima colonna di $M$. Finché $c \neq 0$, dividi $a = qc + r$ con $0 \leq |r| < |c|$, scrivi $R^qS$ e sostituisci $M$ con $S^{-1}R^{-q}M$.
2. Alla fine $M = \pm R^q$. Scrivi questo fattore.
3. Sostituisci $R$ con $-SU$ e $R^{-1}$ con $-U^2S$. Unisci i vicini con $S^2 = U^3 = -I$ e raccogli i segni.
:::

Nel passo 1 la prima colonna diventa $(c, -r)$, quindi $|c|$ diminuisce e l'algoritmo si ferma. Per la matrice dell'@ex:bsth-matrix ottiene la parola che abbiamo trovato lì.

::: check chk:bsth-computing
1. Esegui a mano l'@alg:bsth-reduce per $t^{-1}a^3ta^2t^{-1}$ in $BS(2, 3)$.
2. Due persone scrivono la stessa matrice come parola, in modi diversi, e portano le loro parole alla forma normale. Che cosa ottengono?
:::
