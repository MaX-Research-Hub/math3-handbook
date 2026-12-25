---
title: Definizioni ricorsive
source: content/F1-proofs/07-induction/05-recursive-definitions.md
source_hash: "8b042b21"
translator: agent
reviewed_by: ""
---

Un rompicapo ha una pila di dischi su un piolo, e devi spostare la pila su un altro piolo, un disco alla volta. Sia $a_n$ il numero di mosse per una pila di $n$ dischi. Supponiamo che le regole diano $a_0 = 0$ e $a_{n+1} = 2a_n + 1$: per spostare $n + 1$ dischi sposti via gli $n$ dischi superiori, sposti il disco più grande e rimetti sopra di esso gli $n$ dischi. Queste due righe fissano tutti i valori della successione, uno dopo l'altro:
$$ a_0 = 0, \quad a_1 = 1, \quad a_2 = 3, \quad a_3 = 7, \quad a_4 = 15, \quad a_5 = 31 . $$
I valori sono le potenze di 2 meno 1, e l'induzione lo dimostra. Caso base: $a_0 = 0 = 2^0 - 1$. Passo induttivo: se $a_k = 2^k - 1$, allora $a_{k+1} = 2(2^k - 1) + 1 = 2^{k+1} - 1$. Quindi $a_n = 2^n - 1$ per ogni $n$.

Le regole che ricavano ogni valore da quello che lo precede definiscono la maggior parte delle successioni di questo libro. Questa sezione le studia.

## Definizioni per ricorsione

Una **definizione ricorsiva** di una successione $(a_n)_{n \in \mathbb{N}}$ (@def:sequence) dà due cose:

1. il valore iniziale $a_0$, e
2. una regola che dà $a_{k+1}$ a partire da $k$ e $a_k$, per ogni $k \in \mathbb{N}$.

Alcune definizioni ricorsive usano più di un valore precedente, come fanno i numeri di Fibonacci qui sotto. Allora danno tanti valori iniziali quanti sono quelli che usa la regola.

Una regola così definisce una successione? Qui si nascondono due domande. Esiste una successione che obbedisce alla regola, ed è unica? La seconda domanda ha una risposta breve.

::: proposition prop:recursion-unique (Le definizioni ricorsive hanno un'unica soluzione)
Siano $(a_n)$ e $(b_n)$ due successioni con $a_0 = b_0$. Sia $g$ una funzione  e supponiamo che $a_{k+1} = g(k, a_k)$ e $b_{k+1} = g(k, b_k)$ per ogni $k \in \mathbb{N}$. Allora $a_n = b_n$ per ogni $n \in \mathbb{N}$.
:::

::: proof
Per induzione su $n$. Il caso base $a_0 = b_0$ è un'ipotesi. Se $a_k = b_k$, allora $a_{k+1} = g(k, a_k) = g(k, b_k) = b_{k+1}$.
:::

::: lean prop:recursion-unique
:::

La prima domanda, l'esistenza, sembra non avere bisogno di dimostrazione: calcola $a_0$, poi $a_1$, poi $a_2$, e vai avanti. Ma «vai avanti» è la parte che richiede attenzione, poiché una funzione su $\mathbb{N}$ è un insieme di coppie (@def:function) e dobbiamo mostrare che un solo insieme contiene tutte le coppie insieme. Il Capitolo 11 costruisce questo insieme a partire dagli assiomi della teoria degli insiemi. Fino ad allora usiamo liberamente le definizioni ricorsive, e sappiamo che ciascuna dà al più una successione.

## Somme, prodotti e potenze

I puntini in «$1 + 2 + \dots + n$» chiedono al lettore di indovinare lo schema. Una definizione ricorsiva toglie ogni dubbio.

::: definition def:sum-notation
Siano $a_1, a_2, a_3, \dots$ dei numeri. La **notazione di somma** $\sum_{i=1}^{n} a_i$ è definita per ricorsione su $n$:
$$ \sum_{i=1}^{0} a_i = 0, \qquad \sum_{i=1}^{k+1} a_i = \left( \sum_{i=1}^{k} a_i \right) + a_{k+1} . $$
Si legge «la somma di $a_i$ per $i$ da 1 a $n$».
:::

Quindi $\sum_{i=1}^{3} a_i = ((0 + a_1) + a_2) + a_3$, cioè $a_1 + a_2 + a_3$. La somma senza termini è 0, la somma vuota. Grazie alla somma vuota, l'identità $\sum_{i=1}^{n} i = n(n + 1)/2$ vale anche per $n = 0$. La lettera $i$ è una variabile legata, come la variabile di un quantificatore: $\sum_{i=1}^{n} i^2$ e $\sum_{j=1}^{n} j^2$ sono lo stesso numero. La stessa definizione funziona con altri estremi, come $\sum_{i=0}^{n}$ oppure $\sum_{i=m}^{n}$. Con questa notazione, la formula della @prop:finite-geometric-sum si scrive $\sum_{i=0}^{n} r^i = (r^{n+1} - 1)/(r - 1)$.

::: definition def:product-notation
La **notazione di prodotto** $\prod_{i=1}^{n} a_i$ è definita da
$$ \prod_{i=1}^{0} a_i = 1, \qquad \prod_{i=1}^{k+1} a_i = \left( \prod_{i=1}^{k} a_i \right) \cdot a_{k+1} . $$
:::

Il prodotto vuoto è 1, non 0, per lo stesso motivo per cui la somma vuota è 0: moltiplicare per 1 non cambia nulla, come aggiungere 0 non cambia nulla. Le potenze seguono lo stesso schema: $x^0 = 1$ e $x^{k+1} = x^k \cdot x$. Le regole $x^{m+n} = x^m x^n$ e $(x^m)^n = x^{mn}$ seguono per induzione su $n$ (@exr:ind-power-laws).

::: definition def:factorial
Il **fattoriale** di $n \in \mathbb{N}$ è definito da $0! = 1$ e $(k + 1)! = (k + 1) \cdot k!$. Quindi $n! = \prod_{i=1}^{n} i$.
:::

I primi valori sono $1, 1, 2, 6, 24, 120, 720$. Crescono in fretta: $10! = 3628800$, e $20!$ è circa $2.4 \cdot 10^{18}$. Una parola di 64 bit di un computer contiene $20!$ ma non $21!$. In Go la definizione diventa un ciclo che conserva il valore $k!$ e lo moltiplica per il successivo $k$:

```go file=examples/F1/recursion/recursion.go region=factorial
f := uint64(1) // 0! = 1
for k := 1; k <= n; k++ {
    f *= uint64(k) // k! = k * (k-1)!
}
return f
```

## I numeri di Fibonacci

Nel 1202 Leonardo Pisano, chiamato poi Fibonacci, propose un rompicapo sui conigli nel suo libro di aritmetica. Ogni coppia di conigli dà una nuova coppia ogni mese a partire dal secondo mese di vita. Quante coppie ci sono dopo $n$ mesi? La risposta è la successione seguente.

::: definition def:fibonacci
I **numeri di Fibonacci** $F_n$ sono definiti da
$$ F_0 = 0, \qquad F_1 = 1, \qquad F_{k+2} = F_{k+1} + F_k \text{ per ogni } k \in \mathbb{N} . $$
:::

La regola torna indietro di due posti, quindi la definizione dà due valori iniziali. I primi valori sono

| $n$ | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| $F_n$ | 0 | 1 | 1 | 2 | 3 | 5 | 8 | 13 | 21 | 34 | 55 |

Una regola che usa due valori precedenti definisce al più una successione, sempre: se due successioni le obbediscono entrambe e coincidono in 0 e in 1, l'induzione forte mostra che coincidono ovunque. Ecco un fatto con un disegno, la @fig:fibonacci-squares.

::: proposition prop:fibonacci-squares (Una somma di quadrati di numeri di Fibonacci)
Per ogni $n \in \mathbb{N}$,
$$ F_1^2 + F_2^2 + \dots + F_n^2 = F_n F_{n+1} . $$
:::

::: proof
Per induzione su $n$. Per $n = 0$ il membro di sinistra è la somma vuota 0 e il membro di destra è $F_0 F_1 = 0$. Supponiamo l'enunciato per $k$. Allora
$$ \sum_{i=1}^{k+1} F_i^2 = F_k F_{k+1} + F_{k+1}^2 = F_{k+1} (F_k + F_{k+1}) = F_{k+1} F_{k+2} , $$
cioè l'enunciato per $k + 1$.
:::

::: figure fig:fibonacci-squares {fig=f1-fibonacci-squares width=0.56}
I quadrati di lato $1, 1, 2, 3, 5, 8$ riempiono un rettangolo di 8 per 13, quindi $1 + 1 + 4 + 9 + 25 + 64 = 8 \cdot 13 = 104$. Ogni quadrato nuovo si appoggia sul lato lungo del rettangolo precedente.
:::

La figura mostra il passo induttivo. Un rettangolo di $F_k$ per $F_{k+1}$, con un quadrato di lato $F_{k+1}$ sul suo lato lungo, dà un rettangolo di $F_{k+1}$ per $F_k + F_{k+1} = F_{k+2}$.

La tabella suggerisce che i numeri di Fibonacci crescono, ma più lentamente delle potenze di 2. La dimostrazione della stima seguente usa l'induzione forte con due casi base.

::: proposition prop:fibonacci-bound (Una stima per i numeri di Fibonacci)
Per ogni $n \in \mathbb{N}$, $F_n < 2^n$.
:::

::: proof
Per induzione forte. Casi base: $F_0 = 0 < 1 = 2^0$ e $F_1 = 1 < 2 = 2^1$. Passo induttivo: sia $k \geq 1$ e supponiamo $F_j < 2^j$ per ogni $j \leq k$. Allora
$$ F_{k+1} = F_k + F_{k-1} < 2^k + 2^{k-1} < 2^k + 2^k = 2^{k+1} . $$
Il passo usa $k - 1$, che rientra nel campo dell'ipotesi perché $k \geq 1$. Quindi copre ogni $n \geq 2$, e i casi base coprono 0 e 1.
:::

## Calcolare per ricorsione

Una definizione ricorsiva è anche un programma. Scritta così com'è, la definizione di $F_n$ diventa una funzione che chiama sé stessa due volte:

```go file=examples/F1/recursion/recursion.go region=fib-rec
*calls++
if n < 2 {
    return uint64(n) // F_0 = 0, F_1 = 1
}
return FibRec(n-1, calls) + FibRec(n-2, calls)
```

La funzione è corretta, per la @prop:recursion-unique: obbedisce alla regola e ai valori iniziali, quindi restituisce $F_n$. Ma è lenta. La chiamata per $F_5$ chiama $F_4$ e $F_3$, la chiamata per $F_4$ chiama di nuovo $F_3$, e così via. Il contatore `calls` conta le chiamate. Sia $c_n$ il numero di chiamate per $F_n$. Allora $c_0 = c_1 = 1$ e $c_{k+2} = 1 + c_{k+1} + c_k$.

::: proposition prop:ind-fib-calls (Il costo della ricorsione)
Per ogni $n \in \mathbb{N}$, la funzione ricorsiva fa $c_n = 2F_{n+1} - 1$ chiamate.
:::

::: proof
Per induzione forte. Per $n = 0$ e $n = 1$: $2F_1 - 1 = 1$ e $2F_2 - 1 = 1$. Per $k + 2$ con $k \in \mathbb{N}$, supponiamo l'enunciato per $k$ e $k + 1$. Allora
$$ c_{k+2} = 1 + (2F_{k+2} - 1) + (2F_{k+1} - 1) = 2(F_{k+2} + F_{k+1}) - 1 = 2F_{k+3} - 1 . $$
:::

Quindi la funzione fa più chiamate di quante sia grande la risposta: per $F_{30} = 832040$ fa $2F_{31} - 1 = 2692537$ chiamate. Un metodo migliore ricorda gli ultimi due valori e avanza lungo la successione.

::: algorithm alg:fib-iter (Numeri di Fibonacci per iterazione)
1. dato $n \in \mathbb{N}$
2. poni $(a, b) = (0, 1)$
3. ripeti $n$ volte
4. | poni $(a, b) = (b, a + b)$
5. restituisci $a$
:::

Dopo $k$ giri del ciclo, $(a, b) = (F_k, F_{k+1})$. È un'enunciato su ogni $k$, e l'induzione su $k$ lo dimostra: vale per $k = 0$, e un giro trasforma $(F_k, F_{k+1})$ in $(F_{k+1}, F_k + F_{k+1}) = (F_{k+1}, F_{k+2})$. Un enunciato che resta vero a ogni giro di un ciclo è un invariante di ciclo, e l'induzione è il modo di dimostrarlo. In Go:

```go file=examples/F1/recursion/recursion.go region=fib-iter
a, b := uint64(0), uint64(1) // (F_0, F_1)
for k := 0; k < n; k++ {
    a, b = b, a+b // (F_k, F_{k+1}) becomes (F_{k+1}, F_{k+2})
}
return a
```

Il ciclo esegue $n$ addizioni. Con parole a 64 bit calcola $F_n$ fino a $F_{93} = 12200160415121876738$; $F_{94}$ non ci sta.

::: pitfall pit:ind-bad-recursion
Una regola definisce una successione per ricorsione solo se ricava ogni valore da valori precedenti e se ha abbastanza valori iniziali. La regola $a_{k+2} = a_{k+1} + a_k$ con il singolo valore iniziale $a_0 = 0$ non fissa una successione: le obbedisce la successione nulla, ma anche $(F_n)$ e $(2F_n)$. La regola $a_n = a_{2n} - n$ dà $a_n$ a partire da un valore successivo. Dice $a_2 = a_1 + 1$ e $a_4 = a_2 + 2$, ma nulla fissa $a_1$, $a_3$ o $a_5$, quindi molte successioni le obbediscono. Prima di usare una definizione ricorsiva, scrivila in modo che ogni valore derivi da valori precedenti, e conta i valori iniziali di cui la regola ha bisogno.
:::

::: check chk:ind-recursion
1. Calcola $\sum_{i=1}^{4} i^3$ e $\prod_{i=1}^{4} (2i - 1)$.
2. Quanto vale $\sum_{i=5}^{4} i$, per la convenzione della somma vuota?
3. Calcola $F_{11}$ e $F_{12}$, e verifica la @prop:fibonacci-squares per $n = 6$.
4. Quante chiamate fa la funzione ricorsiva per $F_{10}$?
:::
