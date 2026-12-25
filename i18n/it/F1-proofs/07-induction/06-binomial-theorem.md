---
title: Il teorema del binomio
source: content/F1-proofs/07-induction/06-binomial-theorem.md
source_hash: "5fd668d2"
translator: agent
reviewed_by: ""
---

Sviluppa le potenze di $a + b$ e guarda i numeri davanti ai termini:
$$ \begin{aligned} (a + b)^1 &= a + b, \\ (a + b)^2 &= a^2 + 2ab + b^2, \\ (a + b)^3 &= a^3 + 3a^2 b + 3ab^2 + b^3, \\ (a + b)^4 &= a^4 + 4a^3 b + 6a^2 b^2 + 4ab^3 + b^4 . \end{aligned} $$
I numeri sono $1, 1$, poi $1, 2, 1$, poi $1, 3, 3, 1$, poi $1, 4, 6, 4, 1$. Ciascun numero interno è la somma dei due numeri sopra di esso: $3 = 1 + 2$, e $6 = 3 + 3$. Per vedere il perché, moltiplica $(a + b)^3$ per $a + b$. Il termine $a^2 b^2$ del risultato nasce da $a \cdot 3ab^2$ e da $b \cdot 3a^2 b$, quindi il suo coefficiente è $3 + 3$. Questa sezione trasforma lo schema in una definizione ricorsiva e dimostra la formula per $(a + b)^n$ per induzione.

## La regola di Pascal

::: definition def:binomial-coefficient
I **coefficienti binomiali** $\binom{n}{k}$, per $n, k \in \mathbb{N}$, sono definiti per ricorsione su $n$:
$$ \binom{n}{0} = 1, \qquad \binom{0}{k + 1} = 0, \qquad \binom{n + 1}{k + 1} = \binom{n}{k} + \binom{n}{k + 1} . $$
Si legge $\binom{n}{k}$ come «$n$ su $k$». La terza equazione è la regola di Pascal.
:::

Scritti in righe, i coefficienti binomiali formano il **triangolo di Pascal**, la @fig:pascal-triangle: la riga $n$ elenca $\binom{n}{0}, \binom{n}{1}, \dots, \binom{n}{n}$, e ogni numero interno è la somma dei due numeri sopra di esso.

::: figure fig:pascal-triangle {fig=f1-pascal-triangle width=0.64}
Il triangolo di Pascal, righe da 0 a 7. Ogni numero è la somma dei due numeri sopra di esso; quelli in colore mostrano $\binom{4}{1} + \binom{4}{2} = 4 + 6 = 10 = \binom{5}{2}$.
:::

Il triangolo si ferma ai bordi perché oltre i valori sono 0. Questo richiede una dimostrazione, dato che la definizione assegna valori per ogni $k$.

::: lemma lem:ind-choose-edge (I bordi del triangolo)
Per ogni $n \in \mathbb{N}$: $\binom{n}{k} = 0$ per ogni $k > n$, e $\binom{n}{n} = 1$.
:::

::: proof
Per induzione su $n$. Per $n = 0$: $\binom{0}{0} = 1$, e $\binom{0}{k} = 0$ per $k \geq 1$, per definizione. Supponiamo le affermazioni per $n$. Se $k > n + 1$, scriviamo $k = j + 1$ con $j > n$. Allora $\binom{n+1}{j+1} = \binom{n}{j} + \binom{n}{j+1} = 0 + 0 = 0$, perché $j > n$ e $j + 1 > n$. E $\binom{n+1}{n+1} = \binom{n}{n} + \binom{n}{n+1} = 1 + 0 = 1$.
:::

::: lean lem:ind-choose-edge
:::

## Altre due facce degli stessi numeri

::: proposition prop:ind-choose-factorial (La formula fattoriale)
Per $0 \leq k \leq n$,
$$ \binom{n}{k} = \frac{n!}{k! \, (n - k)!} . $$
:::

Per esempio, $\binom{5}{2} = 120 / (2 \cdot 6) = 10$, come nel triangolo.

::: proof
Per induzione su $n$, con l'enunciato «la formula vale per ogni $k$ con $0 \leq k \leq n$». Per $n = 0$ l'unico caso è $k = 0$, ed entrambi i membri valgono 1.

Supponiamo l'enunciato per $n$, e sia $0 \leq k \leq n + 1$. Per $k = 0$ entrambi i membri valgono 1. Per $k = n + 1$ entrambi i membri valgono 1, per il @lem:ind-choose-edge. Per $1 \leq k \leq n$, sia $k - 1$ sia $k$ sono compresi tra 0 e $n$, quindi la regola di Pascal e l'ipotesi induttiva danno
$$ \binom{n+1}{k} = \frac{n!}{(k-1)! \, (n-k+1)!} + \frac{n!}{k! \, (n-k)!} = \frac{n! \, k + n! \, (n + 1 - k)}{k! \, (n + 1 - k)!} = \frac{(n + 1)!}{k! \, (n + 1 - k)!} . $$
Il passo intermedio scrive entrambe le frazioni con denominatore $k! \, (n + 1 - k)!$, usando $k! = k \cdot (k - 1)!$ e $(n + 1 - k)! = (n + 1 - k) \cdot (n - k)!$.
:::

La formula è comoda per calcolare un singolo coefficiente, e mostra subito la simmetria $\binom{n}{k} = \binom{n}{n - k}$. La ricorsione è comoda per calcolare un'intera riga, e per le dimostrazioni per induzione.

::: proposition prop:ind-choose-subsets (Contare i sottoinsiemi)
Per $n, k \in \mathbb{N}$, l'insieme $\{1, 2, \dots, n\}$ ha $\binom{n}{k}$ sottoinsiemi con $k$ elementi.
:::

Per esempio, i sottoinsiemi di $\{1, 2, 3, 4\}$ con 2 elementi sono $\{1, 2\}$, $\{1, 3\}$, $\{1, 4\}$, $\{2, 3\}$, $\{2, 4\}$ e $\{3, 4\}$, e $\binom{4}{2} = 6$. Questo è il motivo della lettura «$n$ su $k$»: $\binom{n}{k}$ conta i modi di scegliere $k$ oggetti fra $n$.

::: proof
Sia $s(n, k)$ il numero dei sottoinsiemi di $\{1, \dots, n\}$ con $k$ elementi. Mostriamo che $s$ soddisfa le tre equazioni della @def:binomial-coefficient. Allora $s(n, k) = \binom{n}{k}$, per induzione su $n$, come nella @prop:recursion-unique.

Ogni insieme ha un solo sottoinsieme con 0 elementi, l'insieme vuoto, quindi $s(n, 0) = 1$. L'insieme vuoto non ha sottoinsiemi con $k + 1$ elementi, quindi $s(0, k + 1) = 0$. Per la terza equazione, dividiamo i sottoinsiemi di $\{1, \dots, n + 1\}$ con $k + 1$ elementi in due categorie. Quelli che non contengono $n + 1$ sono i sottoinsiemi di $\{1, \dots, n\}$ con $k + 1$ elementi, e sono $s(n, k + 1)$. Quelli che contengono $n + 1$ sono $A \cup \{n + 1\}$, dove $A$ è un sottoinsieme di $\{1, \dots, n\}$ con $k$ elementi, e sono $s(n, k)$. Quindi $s(n + 1, k + 1) = s(n, k) + s(n, k + 1)$.
:::

Questa dimostrazione usa la cardinalità di un insieme finito come la conosci dal contare. Il Capitolo 10 rende preciso «il numero degli elementi», e D1, *Matematica discreta*, costruisce su questa base l'arte del contare.

## Il teorema del binomio

::: theorem thm:binomial-theorem (Il teorema del binomio)
Siano $a$ e $b$ numeri reali. Per ogni $n \in \mathbb{N}$,
$$ (a + b)^n = \sum_{k=0}^{n} \binom{n}{k} a^k b^{n-k} . $$
:::

Per $n = 4$ la somma è $b^4 + 4ab^3 + 6a^2b^2 + 4a^3b + a^4$, che è lo sviluppo all'inizio della sezione.

::: proof
Per induzione su $n$. Per $n = 0$ entrambi i membri valgono 1.

Supponiamo la formula per $n$. Moltiplicala per $a + b$:
$$ (a + b)^{n+1} = \sum_{k=0}^{n} \binom{n}{k} a^{k+1} b^{n-k} + \sum_{k=0}^{n} \binom{n}{k} a^k b^{n+1-k} . $$
Nella prima somma poni $j = k + 1$; diventa $\sum_{j=1}^{n+1} \binom{n}{j-1} a^j b^{n+1-j}$. Nella seconda somma poni $j$ al posto di $k$; è $\sum_{j=0}^{n} \binom{n}{j} a^j b^{n+1-j}$. Ora raccogli i termini con la stessa potenza $a^j b^{n+1-j}$.

- Per $j = 0$ solo la seconda somma ha un termine, $\binom{n}{0} b^{n+1} = \binom{n+1}{0} b^{n+1}$.
- Per $j = n + 1$ solo la prima somma ha un termine, $\binom{n}{n} a^{n+1} = \binom{n+1}{n+1} a^{n+1}$, per il @lem:ind-choose-edge.
- Per $1 \leq j \leq n$ entrambe le somme hanno un termine, e il coefficiente davanti è $\binom{n}{j-1} + \binom{n}{j} = \binom{n+1}{j}$, per la regola di Pascal.

Quindi $(a + b)^{n+1} = \sum_{j=0}^{n+1} \binom{n+1}{j} a^j b^{n+1-j}$, che è la formula per $n + 1$.
:::

::: corollary cor:ind-row-sums (Somme di riga)
Per ogni $n \in \mathbb{N}$, $\sum_{k=0}^{n} \binom{n}{k} = 2^n$, e per ogni $n \geq 1$, $\sum_{k=0}^{n} (-1)^k \binom{n}{k} = 0$.
:::

::: proof
Poniamo $a = b = 1$ nel @thm:binomial-theorem per la prima somma, e $a = -1$, $b = 1$ per la seconda; per $n \geq 1$ il membro di sinistra è $0^n = 0$.
:::

La prima somma è anche un conteggio: per la @prop:ind-choose-subsets è il numero di tutti i sottoinsiemi di $\{1, \dots, n\}$, quindi un insieme con $n$ elementi ha $2^n$ sottoinsiemi. Questa è la @prop:sets-power-set-size del Capitolo 4, ora con una dimostrazione per induzione. La seconda somma dice che un insieme con almeno un elemento ha tanti sottoinsiemi di cardinalità pari quanti di cardinalità dispari. Verificalo sulla riga 4: $1 + 6 + 1 = 4 + 4$.

## Calcolare il triangolo

Un programma calcola le righe del triangolo come fa la definizione, ogni riga a partire dalla riga precedente. I due numeri agli estremi valgono 1, e ogni numero interno viene dalla regola di Pascal:

```go file=examples/F1/recursion/recursion.go region=pascal
row := []uint64{1} // row 0
for m := 1; m <= n; m++ {
    next := make([]uint64, m+1)
    next[0], next[m] = 1, 1 // C(m, 0) = C(m, m) = 1
    for k := 1; k < m; k++ {
        next[k] = row[k-1] + row[k] // Pascal's rule
    }
    row = next
}
return row
```

Il programma fa solo addizioni, e non forma mai i grandi fattoriali della @prop:ind-choose-factorial. Con parole a 64 bit, le righe fino alla 67 ci stanno.

::: pitfall pit:ind-freshman-power
Il teorema del binomio mostra che $(a + b)^2 = a^2 + b^2$ è falso a meno che $2ab = 0$, e che $(a + b)^n = a^n + b^n$ è in generale falso per $n \geq 2$: mancano i termini interni $\binom{n}{k} a^k b^{n-k}$ con $0 < k < n$. Per esempio, $(1 + 1)^3 = 8$, ma $1^3 + 1^3 = 2$. Lo stesso errore appare come $\sqrt{a + b} = \sqrt{a} + \sqrt{b}$, che non vale per $a = b = 1$. Quando vedi una potenza di una somma, sviluppala con il teorema del binomio.
:::

::: check chk:ind-binomial
1. Scrivi la riga 8 del triangolo di Pascal a partire dalla riga 7 della @fig:pascal-triangle.
2. Calcola $\binom{10}{3}$ con la formula fattoriale, e $\binom{7}{9}$ con il @lem:ind-choose-edge.
3. Sviluppa $(x + 2)^4$.
4. Quanti sottoinsiemi con 3 elementi ha un insieme con 6 elementi? Quanti sottoinsiemi in tutto?
:::
