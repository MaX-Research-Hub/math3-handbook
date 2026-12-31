---
title: Accoppiamenti stabili
source: content/D1-discrete-mathematics/12-matchings/05-stable-matchings.md
source_hash: "f10b9880"
translator: agent
reviewed_by: ""
---

Nei problemi visti finora un arco è consentito oppure no. In molti problemi reali entrambi i lati hanno anche preferenze. I medici giovani ordinano gli ospedali, gli ospedali ordinano i medici, e un medico e un ospedale che si preferiscono a vicenda ai partner ricevuti possono abbandonare il programma. Questa sezione trova un accoppiamento che nessuna coppia di questo tipo può spezzare.

## Preferenze e coppie bloccanti

Ci sono $n$ [proponenti]{.idx} e $n$ [riceventi]{.idx}. Ogni proponente ha una lista di tutti i riceventi in ordine stretto di preferenza, dal migliore, e ogni ricevente ha una lista simile di tutti i proponenti. Un accoppiamento qui è un accoppiamento perfetto di $K_{n,n}$: ogni proponente ottiene un ricevente, e ogni ricevente un proponente.

Una coppia $(p, r)$ di un proponente e un ricevente che non sono partner è una [coppia bloccante]{.idx} di un accoppiamento se $p$ preferisce $r$ al proprio partner e $r$ preferisce $p$ al proprio partner.

::: definition def:stable-matching (Accoppiamento stabile)
Un accoppiamento perfetto dei proponenti con i riceventi è un **accoppiamento stabile** se non ha coppie bloccanti.
:::

::: lean def:stable-matching
:::

Usiamo tre proponenti $A$, $B$, $C$ e tre riceventi $1$, $2$, $3$ con queste liste, dal migliore:
$$ A\colon 1, 2, 3 \qquad B\colon 1, 3, 2 \qquad C\colon 2, 3, 1 \qquad\qquad 1\colon B, A, C \qquad 2\colon A, C, B \qquad 3\colon C, B, A . $$
La @fig:stable-blocking mostra l'accoppiamento $\{A1, B3, C2\}$. Qui $A$ e $C$ hanno le loro prime scelte, quindi non sono in nessuna coppia bloccante. Ma $B$ preferisce $1$ al suo partner $3$, e $1$ preferisce $B$ al suo partner $A$. Quindi $(B, 1)$ è una coppia bloccante, e l'accoppiamento non è stabile.

::: figure fig:stable-blocking {fig=d1-stable-blocking width=0.5}
Tre proponenti e tre riceventi con le loro liste, e l'accoppiamento $\{A1, B3, C2\}$. La coppia tratteggiata $(B, 1)$ lo blocca: $B$ preferisce $1$ a $3$, e $1$ preferisce $B$ ad $A$.
:::

Ci sono $n!$ accoppiamenti perfetti, quindi controllarli tutti è troppo lento per $n$ grandi. Gale e Shapley trovarono nel 1962 un algoritmo veloce, e con esso una dimostrazione che un accoppiamento stabile esiste sempre [@gale1962].

## L'algoritmo di Gale e Shapley

::: algorithm alg:gale-shapley (Gale e Shapley, con le proposte dei proponenti)
1. tutti i proponenti sono liberi, e nessun ricevente trattiene una proposta
2. finché qualche proponente $p$ è libero:
3. $\quad$ $p$ propone al miglior ricevente $r$ della sua lista a cui non ha ancora proposto
4. $\quad$ se $r$ non trattiene alcuna proposta, $r$ trattiene $p$
5. $\quad$ altrimenti, se $r$ preferisce $p$ al proponente $q$ che trattiene, $r$ trattiene $p$ e rifiuta $q$, e $q$ torna libero
6. $\quad$ altrimenti $r$ rifiuta $p$
7. restituisci le coppie $(p, r)$ tali che $r$ trattiene $p$
:::

::: lean alg:gale-shapley
:::

Un ricevente non accetta mai in via definitiva. Trattiene la migliore proposta finora e può abbandonarla più tardi. Per questo motivo il metodo è chiamato anche [accettazione differita]{.idx}. La @fig:gale-shapley-rounds lo esegue sulle liste precedenti; a ogni turno tutti i proponenti liberi propongono insieme. Al turno 1, $A$ e $B$ propongono a $1$ e $C$ a $2$. Il ricevente $1$ preferisce $B$, quindi trattiene $B$ e rifiuta $A$. Al turno 2, $A$ propone a $2$, e $2$ preferisce $A$ a $C$, quindi $C$ torna libero. Al turno 3, $C$ propone a $3$, e tutti i proponenti sono trattenuti.

::: figure fig:gale-shapley-rounds {fig=d1-gale-shapley-rounds width=1.0}
L'algoritmo di Gale e Shapley in tre turni. Una freccia colorata è una proposta che il ricevente trattiene, e una freccia grigia tratteggiata una proposta che rifiuta. Le linee sottili sono proposte trattenute dai turni precedenti. Il risultato è $\{A2, B1, C3\}$.
:::

Il risultato $\{A2, B1, C3\}$ è stabile. $B$ ha la sua prima scelta, quindi non è in nessuna coppia bloccante. $A$ preferisce $1$ a $2$, ma $1$ preferisce il suo partner $B$ ad $A$. $C$ preferisce $2$ a $3$, ma $2$ preferisce il suo partner $A$ a $C$.

::: theorem thm:gale-shapley (Teorema di Gale-Shapley) {lean="none: needs the bound on the number of proposals and the stability of the output of `matchGaleShapley`; the proof is long"}
Per tutte le liste di preferenze, l'@alg:gale-shapley si ferma dopo al massimo $n^2$ proposte, e restituisce un accoppiamento stabile. Quindi un accoppiamento stabile esiste sempre.
:::

::: proof
Un proponente propone a ogni ricevente al massimo una volta, quindi ci sono al massimo $n^2$ proposte, e l'algoritmo si ferma.

Una volta che un ricevente trattiene una proposta, ne trattiene una fino alla fine, e ogni cambiamento gli dà un proponente che preferisce. Supponi che un proponente $p$ sia libero e abbia proposto a tutte le $n$ riceventi. Allora tutte le $n$ riceventi trattengono proposte, da $n$ proponenti diversi, e $p$ non è tra loro. Ci sono solo $n$ proponenti, quindi questo è impossibile. Quindi un proponente libero ha sempre un ricevente rimasto nella sua lista, e l'algoritmo si ferma solo quando tutti i proponenti sono trattenuti. Il risultato è allora un accoppiamento perfetto.

Supponi che $(p, r)$ blocchi il risultato, dove $p$ ha il partner $r'$ e $r$ ha il partner $p'$. Poiché $p$ preferisce $r$ a $r'$, ha proposto a $r$ prima di $r'$. Quindi $r$ ha rifiutato $p$, subito o più tardi, per un proponente che $r$ preferisce a $p$. Da quel momento $r$ ha trattenuto solo proponenti migliori, quindi $r$ preferisce $p'$ a $p$. Questo contraddice la scelta di $(p, r)$. Quindi il risultato è stabile.
:::

In `examples/D1/galeshapley` la funzione `Match` mantiene una pila `free` di proponenti liberi. L'array `rank` dà la posizione di ogni proponente nella lista di ogni ricevente, quindi ogni proposta richiede tempo costante. L'array `next` dà la posizione della prossima proposta nella lista di ogni proponente, `holds` il proponente che un ricevente trattiene, e `partner` il ricevente che trattiene un proponente:

```go file=examples/D1/galeshapley/galeshapley.go region=propose
for len(free) > 0 {
    p := free[len(free)-1]
    free = free[:len(free)-1]
    r := prop[p][next[p]]
    next[p]++
    switch q := holds[r]; {
    case q < 0: // r is free and holds p
        holds[r], partner[p] = p, r
    case rank[r][p] < rank[r][q]: // r prefers p, and q is free again
        holds[r], partner[p], partner[q] = p, r, -1
        free = append(free, q)
    default: // r rejects p
        free = append(free, p)
    }
}
```

L'ordine in cui i proponenti liberi propongono non cambia il risultato. Infatti ogni proponente ottiene il miglior partner che ha in qualsiasi accoppiamento stabile, e ogni ricevente ottiene il peggiore (@exr:match-gs-optimal). Il lato che propone è avvantaggiato.

::: pitfall pit:match-roommates (Con un solo gruppo di persone può non esserci)
La dimostrazione usa due lati. Quando un solo gruppo di persone va diviso in coppie, un accoppiamento stabile potrebbe non esistere. Siano $a$, $b$, $c$, $d$ quattro persone con le liste $a\colon b, c, d$ e $b\colon c, a, d$ e $c\colon a, b, d$, e sia $d$ con qualsiasi lista. Il partner di $d$ è uno tra $a$, $b$, $c$, diciamo $c$. Allora $c$ preferisce $b$ a $d$, e $b$ preferisce $c$ al suo partner $a$. Gli altri due casi sono uguali, a meno di uno scambio ciclico dei nomi. Questo è il [problema dei coinquilini stabili]{.idx}.
:::

Ospedali e medici usano questo metodo. Roth dimostrò nel 1984 che il metodo usato dal 1952 per accoppiare medici giovani con ospedali negli Stati Uniti dà lo stesso accoppiamento di questo algoritmo con gli ospedali come proponenti [@roth1984]. Roth e Shapley ricevettero il premio per le scienze economiche in memoria di Alfred Nobel nel 2012 per questa teoria e per le sue applicazioni [@nobel2012].

::: check chk:match-stable
1. Trova tutte le coppie bloccanti dell'accoppiamento $\{A1, B2, C3\}$ per le liste della @fig:stable-blocking.
2. Dimostra che se tutti i proponenti hanno prime scelte diverse, l'algoritmo si ferma dopo $n$ proposte.
3. Siano $p\colon r, s$ e $q\colon s, r$ le liste dei proponenti, e $r\colon q, p$ e $s\colon p, q$ le liste dei riceventi. Trova entrambi gli accoppiamenti stabili, e quello che restituisce l'@alg:gale-shapley.
:::
