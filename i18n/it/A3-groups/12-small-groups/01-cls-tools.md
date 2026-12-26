---
title: Gli strumenti e il piano
source: content/A3-groups/12-small-groups/01-cls-tools.md
source_hash: "62529f11"
translator: agent
reviewed_by: ""
---

Confrontiamo $D_4$ e $Q_8$. Entrambi hanno 8 elementi e nessuno dei due è abeliano. In $D_4$ le rotazioni $r$ e $r^3$ hanno ordine 4, mentre il mezzo giro $r^2$ e le quattro riflessioni hanno ordine 2. In $Q_8$ l'elemento $-1$ ha ordine 2, e i sei elementi $\pm i$, $\pm j$, $\pm k$ hanno ordine 4, poiché $i^2 = j^2 = k^2 = -1$. Quindi $D_4$ ha cinque elementi di ordine 2 e $Q_8$ ne ha uno. Un isomorfismo manda un elemento di ordine 2 in un elemento di ordine 2, dunque $D_4$ e $Q_8$ non sono isomorfi. Questo conteggio è l'invariante principale del capitolo.

## Il profilo degli ordini

::: definition def:cls-order-profile (Profilo degli ordini)
Sia $G$ un gruppo finito. Il **profilo degli ordini** di $G$ è la funzione che manda ogni intero $d \geq 1$ nel numero di elementi di ordine $d$ in $G$. Lo scriviamo come un elenco di coppie $d{:}c$, una per ogni $d$ con $c \neq 0$ elementi di ordine $d$.
:::

Quindi $D_4$ ha profilo $1{:}1 \ 2{:}5 \ 4{:}2$, e $Q_8$ ha profilo $1{:}1 \ 2{:}1 \ 4{:}6$. In ogni profilo i conteggi hanno somma $|G|$, il conteggio per $d = 1$ è 1, e ogni $d$ che compare divide $|G|$, per il teorema di Lagrange (@thm:cos-lagrange).

Per la @prop:grp-isomorphism-invariants, gruppi isomorfi hanno lo stesso numero di elementi di ogni ordine. Quindi gruppi isomorfi hanno lo stesso [profilo degli ordini]{.idx}, e due gruppi con profili diversi non sono isomorfi. Il viceversa in generale è falso: la @sec:cls-beyond mostra due gruppi di ordine 16 con lo stesso profilo. Fino all'ordine 15 il viceversa è vero, e la @prop:cls-profiles-differ lo dimostra.

Tre tipi di gruppi hanno un profilo che si può scrivere subito.

1. *Gruppi ciclici.* In $\mathbb{Z}/n$ gli elementi di ordine $d$ sono i generatori dell'unico sottogruppo di ordine $d$. Quindi per ogni divisore $d$ di $n$ ce ne sono $\varphi(d)$, come mostra la dimostrazione della @prop:cos-phi-sum. Per $n = 8$ il profilo è $1{:}1 \ 2{:}1 \ 4{:}2 \ 8{:}4$.
2. *Prodotti.* L'ordine di $(a, b)$ in $A \times B$ è il minimo comune multiplo degli ordini di $a$ e $b$. In $\mathbb{Z}/4 \times \mathbb{Z}/2$ gli elementi $(2, 0)$, $(0, 1)$ e $(2, 1)$ hanno ordine 2, e i quattro elementi con prima componente 1 o 3 hanno ordine 4. Il profilo è $1{:}1 \ 2{:}3 \ 4{:}4$.
3. *Gruppi diedrali.* In $D_n$ le $n$ riflessioni hanno ordine 2, e le rotazioni formano un gruppo ciclico di ordine $n$. Per $n$ dispari il profilo di $D_n$ è quello di $\mathbb{Z}/n$ con $2{:}n$ aggiunto.

Un programma trova il profilo di un gruppo dalla sua tabella. Calcola l'ordine di ogni elemento con moltiplicazioni ripetute e conta.

::: algorithm alg:cls-order-profile (Profilo degli ordini)
Ingressi: la tabella di moltiplicazione di un gruppo finito $G$, con l'elemento neutro come elemento 0. Output: il profilo degli ordini di $G$.

1. Per ogni elemento $a$, moltiplica $a$ per sé stesso finché il prodotto non è l'elemento neutro. Il numero di fattori è l'ordine di $a$.
2. Conta gli elementi di ogni ordine.
:::

Il pacchetto `smallgroups` lo fa in poche righe.

```go file=examples/A3/smallgroups/smallgroups.go region=profile
prof := map[int]int{}
for a := range t {
    prof[ElementOrder(t, a)]++
}
```

Ogni ordine richiede al più $|G|$ prodotti, quindi il lavoro è al più $|G|^2$ prodotti, poche centinaia per i gruppi di questo capitolo.

## Gli strumenti

Le dimostrazioni di questo capitolo usano questi risultati dei capitoli precedenti.

1. *Lagrange.* L'ordine di ogni elemento divide $|G|$ (@thm:cos-lagrange). Un gruppo di ordine primo è ciclico (@cor:cos-prime-order).
2. *Cauchy.* Se un primo $p$ divide $|G|$, allora $G$ ha un elemento di ordine $p$ (@thm:act-cauchy).
3. *Sylow.* Se $|G| = p^a m$ con $p \nmid m$, il numero $n_p$ di $p$-sottogruppi di Sylow divide $m$ ed è congruo a 1 modulo $p$ (@thm:syl-third). Tutti i $p$-sottogruppi di Sylow sono coniugati (@thm:syl-second), quindi $n_p = 1$ esattamente quando il $p$-sottogruppo di Sylow è normale.
4. *Indice 2.* Un sottogruppo di indice 2 è normale (@prop:hom-index-two) e contiene il quadrato di ogni elemento (@lem:cos-index-two-squares).
5. *Prodotti semidiretti.* Se $N$ è normale in $G$ e $H$ è un complemento di $N$, allora $G \cong N \rtimes_\varphi H$, dove $\varphi$ è il coniugio (@thm:sdp-internal-semidirect). Torsioni che differiscono per automorfismi danno gruppi isomorfi (@prop:sdp-isomorphic-twists).
6. *Gruppi abeliani.* Se $n = p_1^{e_1} \cdots p_r^{e_r}$, ci sono $p(e_1) \cdots p(e_r)$ gruppi abeliani di ordine $n$, dove $p(e)$ è il numero di partizioni di $e$ (@prop:fab-count-p-power).
7. *Presentazioni.* Se gli elementi di un gruppo soddisfano i relatori di una presentazione, il teorema di von Dyck dà un omomorfismo dal gruppo presentato (@thm:pres-dyck).

Il sesto strumento risolve i gruppi abeliani. Poiché $p(1) = 1$, $p(2) = 2$ e $p(3) = 3$, gli ordini fino a 15 hanno ciascuno un solo gruppo abeliano, tranne 4, 9 e 12 che ne hanno due ciascuno e 8 che ne ha tre. Questo dà 20 gruppi abeliani. Il lavoro del capitolo è trovare i gruppi che non sono abeliani, e mostrare che non ce ne sono altri.

## Il piano

Ordiniamo gli ordini fino a 15 secondo la forma della loro scomposizione in primi:

| forma | ordini | sezione |
| --- | --- | --- |
| $1$ e $p$ | 1, 2, 3, 5, 7, 11, 13 | @sec:cls-prime-squares |
| $p^2$ | 4, 9 | @sec:cls-prime-squares |
| $pq$ | 6, 10, 14, 15 | @sec:cls-pq |
| $p^3$ | 8 | @sec:cls-order-eight |
| $p^2 q$ | 12 | @sec:cls-order-twelve |

Per ogni ordine prima mostriamo che ogni gruppo di quell'ordine è isomorfo a uno di un breve elenco, e poi mostriamo che i gruppi dell'elenco hanno profili diversi. La @sec:cls-table raccoglie i risultati in un'unica tabella.

::: check chk:cls-tools
1. Trova i profili degli ordini di $\mathbb{Z}/6$ e di $S_3$.
2. Trova il profilo degli ordini di $\mathbb{Z}/2 \times \mathbb{Z}/2 \times \mathbb{Z}/2$.
3. Usa la @prop:fab-count-p-power per contare i gruppi abeliani di ordine 8 e di ordine 12, ed elencali.
:::
