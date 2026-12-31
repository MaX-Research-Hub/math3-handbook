---
title: La formula di Cayley
source: content/D1-discrete-mathematics/11-trees/06-cayley-formula.md
source_hash: "674252c1"
translator: agent
reviewed_by: ""
---

Quanti alberi hanno come insieme dei vertici $\{1, 2, \dots, n\}$? Due alberi si considerano diversi quando hanno insiemi di archi diversi, anche se sono isomorfi. Per $n = 4$ ce ne sono 16, come nella @fig:cayley-counts: 4 stelle e 12 cammini. La risposta per ogni $n$ è $n^{n-2}$ e Prüfer trovò una dimostrazione breve: un codice che associa a ogni albero una parola di lunghezza $n - 2$.

::: figure fig:cayley-counts {fig=d1-cayley-counts width=0.95}
I 16 alberi sull'insieme dei vertici $\{1, 2, 3, 4\}$. I primi quattro sono le stelle, una per ogni centro. Gli altri dodici sono i cammini: ci sono $4!$ ordini dei vertici e a ogni cammino ne corrispondono due.
:::

## Il codice

::: definition def:pruefer-code (Codice di Prüfer)
Sia $T$ un albero il cui insieme dei vertici è un insieme di $n \ge 2$ numeri. Il **codice di Prüfer** di $T$ è la lista $(c_1, \dots, c_{n-2})$ costruita nel modo seguente. Per $i = 1, \dots, n - 2$: sia $\ell$ la foglia più piccola dell'albero rimasto, scrivi il suo vicino come $c_i$ e togli $\ell$.
:::

::: lean def:pruefer-code
:::

Per la @prop:tree-two-leaves e la @prop:tree-remove-leaf, a ogni passo esiste una foglia e il resto è di nuovo un albero. Dopo $n - 2$ passi restano due vertici e un arco. Per $n = 2$ il codice è vuoto. La @fig:pruefer mostra i passi per un albero con 8 vertici, con codice $(6, 4, 6, 8, 4, 8)$.

::: figure fig:pruefer {fig=d1-pruefer width=0.95}
Il codice di Prüfer di un albero con 8 vertici. In ogni riquadro la foglia più piccola è tratteggiata e il suo arco è colorato. Il passo toglie la foglia e scrive il suo vicino. Sotto ogni riquadro si trova il codice fino a quel momento. L'arco $78$ resta alla fine.
:::

::: proposition prop:tree-code-degree (Gradi nel codice) {lean="none: needs an invariant of the Prüfer encoder `treePrueferCode` through each removal of a leaf; the proof is long"}
Ogni vertice $v$ di $T$ compare esattamente $\deg v - 1$ volte nel codice di Prüfer di $T$. In particolare, le foglie di $T$ sono esattamente i vertici che non compaiono nel codice.
:::

::: proof
Un vertice $v$ viene scritto ogni volta che viene tolto un vicino di $v$ mentre $v$ resta. Alla fine $v$ è stato tolto a sua volta, come foglia con un solo vicino rimasto, oppure è uno dei due ultimi vertici, di nuovo con un solo vicino rimasto. Quindi $v$ ha perso $\deg v - 1$ dei suoi vicini, e ogni perdita ha scritto $v$ una volta.
:::

## Decodifica

La proposizione ci dice come tornare indietro. La prima foglia tolta è il vertice più piccolo che non compare nel codice, e il suo vicino è $c_1$. Una volta tolta la foglia, il resto del codice è il codice dell'albero più piccolo, e la stessa regola vale di nuovo.

::: algorithm alg:pruefer (Da un codice a un albero)
1. sia $V$ l'insieme dei $n$ numeri e $(c_1, \dots, c_{n-2})$ il codice
2. per $i = 1, \dots, n - 2$:
3. $\quad$ sia $\ell$ l'elemento più piccolo di $V$ che non compare in $(c_i, \dots, c_{n-2})$
4. $\quad$ aggiungi l'arco $\ell c_i$ e togli $\ell$ da $V$
5. aggiungi l'arco tra i due elementi rimasti in $V$
:::

::: lean alg:pruefer
:::

Nella @fig:pruefer i vertici che non compaiono in $(6, 4, 6, 8, 4, 8)$ sono 1, 2, 3, 5 e 7, quindi il primo arco è $16$. Poi 1 non c'è più, e il vertice più piccolo che non compare in $(4, 6, 8, 4, 8)$ è 2, che dà l'arco $24$. La funzione `Decode` di `examples/D1/pruefer` numera i vertici da 0. Mantiene per ogni vertice il numero di volte che compare, aumentato di 1, nel resto del codice. Un vertice con valore 1 è allora una foglia dell'albero rimasto:

```go file=examples/D1/pruefer/pruefer.go region=decode
deg := make([]int, n) // deg[v] = 1 + the number of times v occurs in the rest of the code
for v := range deg {
    deg[v] = 1
}
for _, v := range c {
    deg[v]++
}
var edges [][2]int
for _, v := range c {
    leaf := 0
    for deg[leaf] != 1 { // the smallest vertex that does not occur any more and is not used up
        leaf++
    }
    edges = append(edges, [2]int{leaf, v})
    deg[leaf]-- // the leaf is used up
    deg[v]--
}
u := -1
for w := range deg { // two vertices are left, and they form the last edge
    if deg[w] == 1 {
        if u < 0 {
            u = w
        } else {
            edges = append(edges, [2]int{u, w})
        }
    }
}
```

## Il conteggio

::: theorem thm:cayley-formula (Formula di Cayley) {lean="none: Mathlib has no Cayley formula; the proof that the Prüfer code is a bijection onto the words of length n - 2 is long"}
Per $n \ge 2$ ci sono esattamente $n^{n-2}$ alberi con insieme dei vertici $\{1, 2, \dots, n\}$.
:::

::: proof
Il codice è un'applicazione dagli alberi su un insieme $V$ di $n$ numeri alle parole di lunghezza $n - 2$ su $V$. Ci sono $n^{n-2}$ parole, quindi basta mostrare che l'applicazione è una biiezione. Dimostriamo per induzione su $n$ che ogni parola è il codice di esattamente un albero. Per $n = 2$ ci sono un albero e una parola, la parola vuota.

Sia $n \ge 3$ e sia $c = (c_1, \dots, c_{n-2})$ una parola. Supponi che $T$ sia un albero con codice $c$. Per la @prop:tree-code-degree le foglie di $T$ sono gli elementi di $V$ che non compaiono in $c$, quindi il primo passo toglie l'elemento più piccolo $\ell$ di questo tipo, e $\ell c_1$ è un arco di $T$. L'albero $T - \ell$ su $V \setminus \{\ell\}$ ha codice $(c_2, \dots, c_{n-2})$. Per induzione c'è esattamente un albero con questo codice, quindi $T$ è quell'albero con l'arco $\ell c_1$ aggiunto. Quindi al più un albero ha codice $c$.

Viceversa, sia $\ell$ l'elemento più piccolo di $V$ che non compare in $c$; esiste, perché $c$ ha $n - 2$ voci e $V$ ne ha $n$. Per induzione esiste un albero $T'$ su $V \setminus \{\ell\}$ con codice $(c_2, \dots, c_{n-2})$. Aggiungi $\ell$ come foglia attaccata a $c_1$. L'albero risultante $T$ è un albero per la @prop:tree-remove-leaf. Le sue foglie diverse da $\ell$ sono foglie di $T'$ che non sono $c_1$, quindi per la @prop:tree-code-degree non compaiono in nessun punto di $c$, e sono più grandi di $\ell$. Così il primo passo del codice di $T$ toglie $\ell$ e scrive $c_1$, i passi successivi sono quelli di $T'$, e $T$ ha codice $c$.
:::

Quindi $\tau(K_n) = n^{n-2}$: gli alberi ricoprenti di $K_n$ sono esattamente gli alberi sul suo insieme dei vertici. I valori sono $1, 3, 16, 125, 1296$ per $n = 2, \dots, 6$. I 1296 alberi su sei vertici si dividono nelle sei classi di isomorfismo della @fig:trees-six, di dimensioni diverse: il cammino ha $6!/2 = 360$ etichettature e la stella solo 6.

::: example ex:tree-code-run (Un codice fatto a mano)
Prendi il codice $(3, 3, 1)$ con $n = 5$. I numeri che non sono nel codice sono 2, 4, 5, quindi il primo arco è $23$. In $(3, 1)$ il numero più piccolo assente di $\{1, 3, 4, 5\}$ è 4, quindi l'arco successivo è $43$. In $(1)$ il numero più piccolo assente di $\{1, 3, 5\}$ è 3, che dà $31$. Restano gli elementi 1 e 5, che danno $15$. L'albero ha archi $23$, $34$, $13$, $15$, e il grado di 3 è 3, come dice la @prop:tree-code-degree.
:::

::: pitfall pit:tree-code-labels (Il codice richiede etichette)
La formula di Cayley conta gli alberi etichettati. Il numero di alberi con $n$ vertici a meno di isomorfismo è molto minore, e non se ne conosce una formula chiusa: è 6 per $n = 6$, contro $6^4 = 1296$ alberi etichettati. Non dividere $n^{n-2}$ per $n!$: le classi hanno dimensioni diverse.
:::

::: check chk:tree-pruefer
1. Trova il codice di Prüfer del cammino $(1, 2, 3, 4, 5)$ e della stella con centro 5 su $\{1, \dots, 5\}$.
2. Quale albero su $\{1, \dots, 6\}$ ha codice $(5, 5, 5, 5)$? Quale ha $(2, 3, 4, 5)$?
3. Quanti alberi su $\{1, \dots, n\}$ hanno il vertice 1 come foglia?
:::
