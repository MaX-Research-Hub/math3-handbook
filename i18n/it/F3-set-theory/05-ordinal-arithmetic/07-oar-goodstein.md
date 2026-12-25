---
title: Il teorema di Goodstein
source: content/F3-set-theory/05-ordinal-arithmetic/07-oar-goodstein.md
source_hash: "73dad47e"
translator: agent
reviewed_by: ""
---

Questa sezione ritorna ai numeri dell'apertura del capitolo. La loro regola usa solo numeri naturali, ma la dimostrazione che raggiungono $0$ usa gli ordinali minori di $\varepsilon_0$.

## Notazione ereditaria

Fissa un numero naturale $b \ge 2$. Per scrivere $n$ in *notazione ereditaria in base $b$*, scrivilo in base $b$ come $n = b^{e_1} \cdot d_1 + \dots + b^{e_k} \cdot d_k$, con $e_1 > \dots > e_k$ e cifre $0 < d_i < b$, poi scrivi ogni esponente $e_i$ in notazione ereditaria in base $b$ nello stesso modo. Gli esponenti sono minori di $n$, poiché $e < b^e \le n$, quindi il processo termina. Per esempio, in base 2,

$$
35 = 2^5 + 2 + 1 = 2^{2^2 + 1} + 2 + 1 .
$$

Due operazioni agiscono su questa notazione. Il *rialzo* $B_b(n)$ sostituisce ogni $b$ con $b + 1$ e calcola il valore. L'*ordinale* $o_b(n)$ sostituisce ogni $b$ con $\omega$:

$$
B_2(35) = 3^{3^3 + 1} + 3 + 1 , \qquad o_2(35) = \omega^{\omega^\omega + 1} + \omega + 1 .
$$

In simboli, $B_b(0) = o_b(0) = 0$, e per $n$ scritto come sopra,

$$
B_b(n) = \sum_i (b + 1)^{B_b(e_i)} \cdot d_i , \qquad o_b(n) = \sum_i \omega^{o_b(e_i)} \cdot d_i .
$$ {#eq:oar-bump}

La @fig:oar-hereditary-base mostra il rialzo di 35 come un cambio di etichette su un albero.

::: figure fig:oar-hereditary-base {fig=f3-oar-hereditary-base width=0.95}
Il rialzo dalla base 2 alla base 3. L'albero della notazione ereditaria in base 2 di $35 = 2^{2^2 + 1} + 2 + 1$ resta invariato; cambia solo la base in ogni nodo. Letto con base 2, l'albero vale 35. Letto con base 3, vale $3^{28} + 4$, circa $2.3 \cdot 10^{13}$. Letto con $\omega$, è l'ordinale $\omega^{\omega^\omega + 1} + \omega + 1$.
:::

::: lemma lem:oar-hereditary (L'ordinale di una notazione)
Sia $b \ge 2$.

1. Se $m < n$, allora $o_b(m) < o_b(n)$ e $B_b(m) < B_b(n)$.
2. La notazione ereditaria in base $(b + 1)$ di $B_b(n)$ è la notazione di $n$ con $b + 1$ al posto di $b$. Quindi $o_{b + 1}(B_b(n)) = o_b(n)$.
:::

::: proof
1. Usiamo l'induzione forte su $n$. La notazione in base $b$ di $n$ è la sua forma normale in base $b$ nel senso della @def:oar-normal-form, e la dimostrazione della @prop:oar-normal-compare funziona per ogni base $b \ge 2$. Quindi $m < n$ esattamente quando le notazioni di $m$ e $n$ soddisfano uno dei due casi di quella proposizione. Per ipotesi, $o_b$ e $B_b$ mantengono l'ordine degli esponenti, che sono minori di $n$. Quindi le forme dell'@eq:oar-bump di $m$ e $n$ soddisfano lo stesso caso, in base $\omega$ e in base $b + 1$. Poiché le loro cifre sono minori di $b < b + 1 < \omega$, queste forme sono forme normali, e la @prop:oar-normal-compare dà la tesi.
2. Per il punto 1, gli esponenti $B_b(e_i)$ nell'@eq:oar-bump decrescono strettamente, e le cifre $d_i$ sono minori di $b + 1$. Quindi la somma è la forma normale in base $(b + 1)$ di $B_b(n)$. Per induzione su $n$, la notazione di ogni esponente $B_b(e_i)$ è la notazione di $e_i$ con $b + 1$ al posto di $b$. Leggere le basi come $\omega$ dà $o_{b + 1}(B_b(n)) = o_b(n)$.
:::

## Successioni di Goodstein

::: definition def:oar-goodstein (Successione di Goodstein)
La *successione di Goodstein* di un numero naturale $n$ è $g_0, g_1, g_2, \dots$, dove $g_0 = n$ e

$$
g_{k + 1} = \begin{cases} B_{k + 2}(g_k) - 1 & \text{se } g_k > 0, \\ 0 & \text{se } g_k = 0. \end{cases}
$$

Quindi il termine $k$-esimo è scritto in base $k + 2$, si alza alla base $k + 3$ e si abbassa di uno.
:::

::: example ex:oar-goodstein (Due successioni)
1. Per $n = 3$: $3 = 2 + 1$ in base 2. Il rialzo dà $3 + 1 = 4$, quindi $g_1 = 3$. In base 3, $3 = 3^1$, che si alza a $4$, quindi $g_2 = 3$. In base 4, $3$ è una cifra, e la successione prosegue come $3, 2, 1, 0$. Quindi la successione è $3, 3, 3, 2, 1, 0$, e raggiunge $0$ dopo 5 passi. Gli ordinali sono $\omega + 1$, $\omega$, $3$, $2$, $1$, $0$.
2. Per $n = 4$: $4 = 2^2$, con ordinale $\omega^\omega$. Quindi $g_1 = 3^3 - 1 = 26 = 3^2 \cdot 2 + 3 \cdot 2 + 2$, con ordinale $\omega^2 \cdot 2 + \omega \cdot 2 + 2$. I termini successivi sono $41 = 4^2 \cdot 2 + 4 \cdot 2 + 1$, $60 = 5^2 \cdot 2 + 5 \cdot 2$, $83 = 6^2 \cdot 2 + 6 + 5$ e $109 = 7^2 \cdot 2 + 7 + 4$. I loro ordinali $\omega^2 \cdot 2 + \omega \cdot 2 + 1$, $\omega^2 \cdot 2 + \omega \cdot 2$, $\omega^2 \cdot 2 + \omega + 5$ e $\omega^2 \cdot 2 + \omega + 4$ decrescono a ogni passo.
:::

::: theorem thm:oar-goodstein (Teorema di Goodstein)
Ogni successione di Goodstein raggiunge $0$.
:::

::: proof
Sia $o_k = o_{k + 2}(g_k)$, l'ordinale del termine $k$-esimo letto nella sua base. Ogni $o_k$ è un albero finito, quindi $o_k < \varepsilon_0$ per la @prop:oar-epsilon-zero. Supponiamo $g_k > 0$ e sia $b = k + 2$. Allora $g_{k + 1} = B_b(g_k) - 1 < B_b(g_k)$, quindi per il @lem:oar-hereditary,

$$
o_{k + 1} = o_{b + 1}(g_{k + 1}) < o_{b + 1}(B_b(g_k)) = o_b(g_k) = o_k .
$$

Quindi gli ordinali decrescono strettamente finché i termini sono positivi. Una successione strettamente decrescente di ordinali è finita, per la @prop:wo-basic-facts. Quindi qualche termine $g_k$ è $0$.
:::

Il rialzo fa crescere i numeri, ma non cambia l'albero. La sottrazione poi abbassa leggermente l'albero, e gli alberi sono ben ordinati. Per $n = 4$ i numeri crescono molto a lungo: il primo termine uguale a $0$ è $g_k$ con $k = 3 \cdot 2^{402653211} - 3$ [@oeisa056193]. La @fig:oar-goodstein-growth mostra l'inizio.

::: figure fig:oar-goodstein-growth {fig=f3-oar-goodstein-growth width=0.9}
I primi 40 termini della successione di Goodstein di 4, su scala logaritmica. I termini aumentano a ciascuno di questi passi. La successione raggiunge il suo massimo ben oltre la figura, e solo allora scende a $0$.
:::

::: algorithm alg:oar-goodstein (Passo di Goodstein)
1. dati: un termine $g > 0$ e la sua base $b$
2. scrivi $g$ in notazione ereditaria in base $b$, come albero $T$
3. calcola $T$ con $b + 1$ al posto di $b$; chiama il valore $h$
4. restituisci $h - 1$, il termine successivo, in base $b + 1$
:::

La funzione Go `GoodsteinStep` costruisce l'albero con `Hereditary`, che restituisce l'ordinale $o_b(g)$ nella forma del pacchetto, e lo calcola con `Eval` in base $b + 1$. I valori crescono rapidamente, quindi sono del tipo `*big.Int` del pacchetto `math/big`:

```go file=examples/F3/cnf/cnf.go region=goodstein
if n.Sign() == 0 {
    return new(big.Int)
}
bumped := Eval(Hereditary(n, b), big.NewInt(b+1))
return bumped.Sub(bumped, big.NewInt(1))
```

I test verificano che la successione di 3 sia $3, 3, 3, 2, 1, 0$, che la successione di 4 inizi con $4, 26, 41, 60, 83, 109$, e che gli ordinali `Hereditary(g, b)` decrescano strettamente lungo le successioni di 3, 4 e 5.

## Che cosa l'aritmetica di Peano non può dimostrare

L'enunciato del teorema di Goodstein riguarda solo i numeri naturali: per ogni $n$ esiste un $k$ tale che $g_k = 0$. Kirby e Paris dimostrarono nel 1982 che questo enunciato non è dimostrabile nell'aritmetica di Peano, la teoria del primo ordine dei numeri naturali con induzione [@kirby1982]. Enunciamo questo risultato senza dimostrarlo; F2 tratta le teorie del primo ordine e i loro modelli. Ogni dimostrazione del teorema deve quindi usare qualcosa che va oltre l'induzione su $\mathbb{N}$. La dimostrazione qui sopra usa il buon ordinamento degli ordinali minori di $\varepsilon_0$.

::: check chk:oar-goodstein
1. Scrivi $100$ in notazione ereditaria in base $3$, e calcola $o_3(100)$ e $B_3(100)$.
2. Calcola la successione di Goodstein di $2$, con l'ordinale di ogni termine.
3. Nella successione di 4, il termine $g_3 = 60$ ha ordinale $\omega^2 \cdot 2 + \omega \cdot 2$, un limite. Quanto vale $g_4$ in base 6, e quale cifra della notazione ha preso il posto del termine con $\omega$?
:::
