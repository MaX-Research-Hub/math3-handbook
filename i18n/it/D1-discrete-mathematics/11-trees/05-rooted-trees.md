---
title: Alberi con radice e alberi binari
source: content/D1-discrete-mathematics/11-trees/05-rooted-trees.md
source_hash: "d5abd6b2"
translator: agent
reviewed_by: ""
---

Gli alberi di ricerca del Capitolo 10 hanno un vertice iniziale, e ogni altro vertice ha un genitore. Un albero con un vertice scelto in cima ha la forma di un albero genealogico, delle cartelle su un disco e della maggior parte delle strutture dati. In questa sezione diamo un nome alle sue parti e contiamo gli alberi binari.

## Radici, genitori e figli

::: definition def:rooted-tree (Albero con radice)
Un **albero con radice** è un albero $T$ con un vertice scelto $r$, la radice. Per un vertice $v \ne r$, il [genitore]{.idx} di $v$ è il vertice che segue $v$ nel cammino da $v$ a $r$, e $v$ è un [figlio]{.idx} del suo genitore.
:::

::: lean def:rooted-tree
:::

Ogni vertice diverso dalla radice ha esattamente un genitore, e la radice non ne ha nessuno. La [profondità]{.idx} di $v$ è la lunghezza del cammino da $v$ a $r$, e l'[altezza]{.idx} dell'albero è la profondità massima. I vertici sul cammino da $v$ a $r$ sono gli [antenati]{.idx} di $v$, e $v$ è un [discendente]{.idx} di ciascuno di essi. Ogni vertice $v$ è la radice del sottoalbero dei suoi discendenti. In un albero con radice si chiama spesso foglia un vertice senza figli. Questo differisce dalla @def:leaf solo per la radice: una radice di grado 1 ha un figlio.

Qualsiasi vertice di un albero può fungere da radice, quindi un albero con $n$ vertici dà $n$ alberi con radice. La funzione genitore determina l'albero: gli archi sono le coppie $\{v, \mathrm{parent}(v)\}$. È così che i programmi memorizzano un albero con radice, come nella struttura union-find dell'@alg:union-find. Quando si ordina ogni insieme di figli di un vertice, da sinistra a destra, l'albero è un [albero ordinato]{.idx}.

## Alberi binari

Un [albero binario]{.idx} è definito per ricorsione: è vuoto, oppure è una radice con un sottoalbero sinistro e un sottoalbero destro, ciascuno dei quali è un albero binario. La radice di un sottoalbero non vuoto è un figlio della radice, il figlio sinistro o il figlio destro. Quindi ogni vertice ha al massimo due figli, e un singolo figlio è o sinistro o destro. I due alberi binari con due vertici sono una radice con un figlio sinistro e una radice con un figlio destro.

::: proposition prop:tree-binary-count (Conteggio degli alberi binari)
Sia $b_n$ il numero degli alberi binari con $n$ vertici. Allora $b_0 = 1$ e
$$ b_n = \sum_{k=0}^{n-1} b_k \, b_{n-1-k} \quad (n \ge 1) . $$ {#eq:tree-binary-recurrence}
Quindi $b_n = \frac{1}{n+1} \binom{2n}{n}$, il numero di Catalan $C_n$.
:::

::: proof
L'unico albero binario senza vertici è l'albero vuoto. Un albero binario con $n \ge 1$ vertici è formato dalla radice, da un sottoalbero sinistro con un certo numero $k$ di vertici, $0 \le k \le n - 1$, e da un sottoalbero destro con $n - 1 - k$ vertici. I due sottoalberi possono essere scelti indipendentemente, quindi la regola del prodotto e la regola della somma danno l'@eq:tree-binary-recurrence. I numeri di Catalan soddisfano la stessa ricorrenza con la stessa condizione iniziale, per il @thm:catalan-formula, quindi $b_n = C_n$ per induzione.
:::

::: lean prop:tree-binary-count
:::

I primi valori sono $1, 1, 2, 5, 14, 42$. Una biiezione diretta spiega la formula. All'albero vuoto si associa la parola vuota, e a un albero con sottoalbero sinistro $L$ e sottoalbero destro $R$ la parola $U \, w(L) \, D \, w(R)$. Un albero con $n$ vertici dà una parola di $n$ lettere $U$ e $n$ lettere $D$, e nessun suo prefisso ha più $D$ che $U$. Questi sono i cammini del @cor:bin-paths-below, che sono $\frac{1}{n+1}\binom{2n}{n}$. L'@exr:tree-dyck chiede i dettagli.

## Altezza e dimensione

::: proposition prop:tree-binary-height (Altezza di un albero binario)
Un albero binario di altezza $h$ ha al massimo $2^{h+1} - 1$ vertici. Quindi un albero binario con $n$ vertici ha altezza almeno $\log_2(n + 1) - 1$.
:::

::: proof
Alla profondità $d$ ci sono al massimo $2^d$ vertici, poiché ogni vertice ha al massimo due figli. Quindi ci sono al massimo $1 + 2 + \dots + 2^h = 2^{h+1} - 1$ vertici.
:::

::: lean prop:tree-binary-height
:::

Questa stima è alla base della velocità degli alberi di ricerca: un albero binario che memorizza $n$ chiavi può avere altezza vicina a $\log_2 n$, e una ricerca segue un solo cammino dalla radice. È anche alla base di una stima per l'ordinamento. Un metodo di ordinamento che confronta due chiavi a ogni passo segue un albero binario le cui foglie sono gli $n!$ ordini possibili, quindi qualche ordine richiede almeno $\log_2 n!$ confronti, che è circa $n \log_2 n$.

::: example ex:tree-full-binary (Alberi binari pieni)
Un albero binario è pieno quando ogni vertice ha 0 o 2 figli. Un albero binario pieno con $i$ vertici interni ha $i + 1$ foglie. Conta gli archi in due modi: ogni vertice interno ha due archi verso il basso, quindi $m = 2i$, e $m = n - 1 = i + \ell - 1$. Quindi $\ell = i + 1$. Un torneo a eliminazione diretta con $\ell$ giocatori è un albero binario pieno con i giocatori come foglie, e ha $\ell - 1$ partite.
:::

::: check chk:tree-rooted
1. Nell'albero della visita in ampiezza da $s$ nella @fig:spanning-tree, quali vertici hanno profondità 2? Qual è l'altezza?
2. Disegna i cinque alberi binari con tre vertici.
3. Un albero binario ha 100 vertici. Qual è la più piccola altezza che può avere?
:::
