---
title: Parole
source: content/A3-groups/11-free-groups/01-pres-words.md
source_hash: "86a66cd4"
translator: agent
reviewed_by: ""
---

In un gruppo, il prodotto $a b a^{-1} a b^{-1} b^{-1} b a$ è uguale ad $a^2$, quali che siano $a$ e $b$: si cancella $a^{-1} a$, poi $b b^{-1}$, poi $b^{-1} b$. Si può anche cancellare in un altro ordine, e la @fig:pres-reduction mostra due ordini che terminano con la stessa parola $a a$. Questa sezione dimostra che il risultato finale non dipende mai dall'ordine. Questo fatto è ciò che rende possibile il gruppo libero.

::: figure fig:pres-reduction {fig=a3-pres-reduction width=0.95}
La parola $a b a^{-1} a b^{-1} b^{-1} b a$ ridotta in due ordini. (a) Ogni passo cancella la prima coppia formata da una lettera e dalla sua inversa. (b) Ogni passo cancella l'ultima coppia. Entrambi gli ordini terminano con $a a$.
:::

## Lettere e parole

Lavoriamo con simboli formali, non con elementi di un gruppo. Sia $S$ un insieme. Per ogni $s \in S$ prendiamo un nuovo simbolo $s^{-1}$, e sia $S^{-1}$ l'insieme di questi simboli. Una lettera è un elemento di $S \cup S^{-1}$. Per una lettera $x$ scriviamo $x^{-1}$ per il suo partner: il partner di $s$ è $s^{-1}$, e il partner di $s^{-1}$ è $s$.

::: definition def:pres-word (Parola)
Sia $S$ un insieme. Una parola in $S$ è una sequenza finita $x_1 x_2 \cdots x_n$ di lettere di $S \cup S^{-1}$. Il numero $n$ è la sua lunghezza. La parola di lunghezza 0 è la parola vuota, scritta $1$. Il prodotto di due parole è la parola che si ottiene scrivendole una dopo l'altra.
:::

Quindi $a b^{-1} a$ e $a a b^{-1}$ sono parole diverse di lunghezza 3, e il prodotto di $a b$ e $b^{-1} a$ è $a b b^{-1} a$. Scriviamo $a^3$ per $a a a$ e $a^{-2}$ per $a^{-1} a^{-1}$. L'inversa della parola $w = x_1 \cdots x_n$ è la parola $w^{-1} = x_n^{-1} \cdots x_1^{-1}$.

## Riduzione

::: definition def:pres-reduced (Parola ridotta)
Una parola è una **parola ridotta** quando nessuna lettera al suo interno è adiacente al proprio partner, cioè quando non contiene alcun $x x^{-1}$. Una riduzione elementare elimina da una parola una coppia $x x^{-1}$ di questo tipo. Una forma ridotta di una parola $w$ è una parola ridotta che si ottiene da $w$ mediante riduzioni elementari.
:::

Ogni riduzione elementare accorcia una parola di 2, quindi dopo al più $n/2$ passi si raggiunge una parola ridotta. Scelte diverse di coppie danno cammini diversi, come nella @fig:pres-reduction. Il teorema afferma che tutti i cammini terminano nello stesso punto.

::: theorem thm:pres-reduced-unique (Unica forma ridotta)
Ogni parola ha esattamente una forma ridotta.
:::

::: proof
Sia $R$ l'insieme delle parole ridotte. Per ogni lettera $x$ definiamo un'applicazione $L_x : R \to R$ ponendo
$$ L_x(w) = \begin{cases} x w & \text{se } w \text{ non comincia con } x^{-1}, \\ w' & \text{se } w = x^{-1} w' . \end{cases} $$
Nel primo caso $x w$ è ridotta, poiché $w$ è ridotta e la sua prima lettera non è $x^{-1}$. Nel secondo caso $w'$ è ridotta, in quanto parte di $w$. Quindi $L_x$ manda $R$ in $R$.

Le applicazioni $L_x$ e $L_{x^{-1}}$ sono inverse l'una dell'altra. Prendiamo $w \in R$. Se $w$ inizia con $x^{-1}$, scriviamo $w = x^{-1} w'$. Allora $L_x(w) = w'$, e $w'$ non inizia con $x$, poiché $w$ è ridotta. Quindi $L_{x^{-1}}(w') = x^{-1} w' = w$. Se $w$ non inizia con $x^{-1}$, allora $L_x(w) = x w$ inizia con $x$, e $L_{x^{-1}}(x w) = w$. Questo mostra che $L_{x^{-1}} \circ L_x = \mathrm{id}$, e lo stesso ragionamento con $x^{-1}$ al posto di $x$ dà $L_x \circ L_{x^{-1}} = \mathrm{id}$.

Per una parola $w = x_1 \cdots x_n$ poniamo $L_w = L_{x_1} \circ \cdots \circ L_{x_n}$, con $L_1 = \mathrm{id}$. Una riduzione elementare elimina un qualche $x x^{-1}$, e $L_x \circ L_{x^{-1}} = \mathrm{id}$, quindi non modifica $L_w$. Perciò $L_w = L_r$ per ogni forma ridotta $r$ di $w$.

Infine $L_r(1) = r$ per una parola ridotta $r = y_1 \cdots y_m$. Infatti usiamo le applicazioni a partire da destra. $L_{y_m}(1) = y_m$. Se $L_{y_{k+1}} \circ \cdots \circ L_{y_m}(1) = y_{k+1} \cdots y_m$, allora $y_{k+1} \neq y_k^{-1}$ perché $r$ è ridotta, quindi $L_{y_k}$ mette $y_k$ davanti. Quindi ogni forma ridotta $r$ di $w$ coincide con $L_w(1)$, e $w$ ha una sola forma ridotta.
:::

Scriviamo $\operatorname{red}(w)$ per la forma ridotta di $w$. Ne seguono immediatamente due conseguenze. Se $w$ si riduce a $w'$ mediante riduzioni elementari, allora $\operatorname{red}(w) = \operatorname{red}(w')$. Inoltre $\operatorname{red}(u v) = \operatorname{red}(\operatorname{red}(u) \operatorname{red}(v))$, poiché si possono prima ridurre le due metà e poi continuare.

## Riduzione con una pila

Non è necessario cercare coppie. Si legge la parola da sinistra a destra e si tengono in una pila le lettere lette finora.

::: algorithm alg:pres-reduce (Riduzione libera)
Ingressi: una parola $w = x_1 \cdots x_n$. Output: $\operatorname{red}(w)$.

1. Inizia con una pila vuota.
2. Per $i = 1, \dots, n$: se in cima alla pila c'è $x_i^{-1}$, toglila. Altrimenti metti $x_i$ in cima.
3. Restituisci la pila, letta dal fondo alla cima.
:::

La pila è una parola ridotta a ogni passo: una nuova lettera va in cima solo quando non è il partner di quella in cima. Ogni rimozione è una riduzione elementare della parola «pila, poi le lettere non ancora lette». Quindi l'output è una forma ridotta di $w$, e per il @thm:pres-reduced-unique è la forma ridotta. L'algoritmo richiede $n$ passi. Il pacchetto `toddcoxeter` scrive una lettera come un intero non nullo, con $-x$ per il partner di $x$.

```go file=examples/A3/toddcoxeter/toddcoxeter.go region=reduce
var stack Word
for _, x := range w {
    if n := len(stack); n > 0 && stack[n-1] == -x {
        stack = stack[:n-1] // x cancels the letter on top
    } else {
        stack = append(stack, x)
    }
}
return stack
```

Sulla parola della @fig:pres-reduction la pila cresce fino ad $a b a^{-1}$, si riduce ad $a b$ e poi ad $a$, cresce ad $a b^{-1}$, si riduce di nuovo ad $a$, e alla fine è $a a$.

::: check chk:pres-words
1. Riduci $a b b^{-1} a^{-1} b$ e $a^{-1} b a b^{-1} b a^{-1}$.
2. Dimostra che una parola e la sua inversa hanno forme ridotte che sono inverse l'una dell'altra.
3. Quante parole ridotte di lunghezza 2 ci sono con le lettere $a, a^{-1}, b, b^{-1}$?
:::
