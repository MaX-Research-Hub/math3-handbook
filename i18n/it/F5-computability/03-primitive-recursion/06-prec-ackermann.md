---
title: "La funzione di Ackermann-Péter"
source: content/F5-computability/03-primitive-recursion/06-prec-ackermann.md
source_hash: "4b81bda3"
translator: agent
reviewed_by: ""
---

L'addizione itera il successore, la moltiplicazione itera l'addizione e la potenza itera la moltiplicazione. Ogni passo verso l'alto è una nuova ricorsione primitiva. Una funzione che prende come argomento il gradino della scala lo attraversa tutti in una volta e non è più ricorsiva primitiva. Questa è la funzione della @fig:prec-opening.

::: definition def:prec-ackermann (Funzione di Ackermann-Péter)
La **funzione di Ackermann-Péter** $A \colon \mathbb{N}^2 \to \mathbb{N}$ è data da
$$ A(0, n) = n + 1, \qquad A(m + 1, 0) = A(m, 1), \qquad A(m + 1, n + 1) = A(m, A(m + 1, n)). $$ {#eq:prec-ackermann}
:::

::: lean def:prec-ackermann
:::

Le equazioni definiscono una funzione. Ordina le coppie lessicograficamente: $(m', n') < (m, n)$ quando $m' < m$, oppure $m' = m$ e $n' < n$. Ogni equazione dà $A(m, n)$ a partire da valori in coppie più piccole: $(m, 1)$ e $(m, A(m + 1, n))$ sono minori di $(m + 1, \cdot)$, e $(m + 1, n)$ è minore di $(m + 1, n + 1)$. L'ordine lessicografico su $\mathbb{N}^2$ non ha catene discendenti infinite, quindi l'induzione lungo quest'ordine dimostra che esiste esattamente una funzione che soddisfa l'@eq:prec-ackermann. La ricorsione è *annidata*: il secondo argomento della chiamata esterna è un valore della funzione.

## Le righe

Fissa $m$ e scrivi $A_m$ per la riga $n \mapsto A(m, n)$. Per le ultime due equazioni,
$$ A(m + 1, n) = A_m^{(n + 1)}(1), $$ {#eq:prec-ackermann-iterate}
la riga $A_m$ applicata $n + 1$ volte a $1$, per induzione su $n$. Quindi ogni riga itera quella che la precede. Da $A_0(n) = n + 1$ si ottiene $A(1, n) = 1 + (n + 1) = n + 2$. Poi $A(2, n)$ è $1$ con $2$ aggiunto $n + 1$ volte, quindi $A(2, n) = 2n + 3$. Allo stesso modo $A(3, n) = 2^{n + 3} - 3$, e $A(4, n)$ è una torre di $n + 3$ due meno $3$ (@exr:prec-row-three, @exr:prec-ackermann-rows). La @fig:prec-growth rappresenta le righe su una scala di $\log_2$.

::: figure fig:prec-growth {fig=f5-prec-growth width=1.0}
Le righe $n \mapsto A(m, n)$ per $m = 0, 1, 2, 3$ e $n \le 12$, sulla scala $\log_2 A(m, n)$. Le prime tre righe crescono al massimo di $2$ a ogni passo e restano sotto $2^5$. La riga $m = 3$, $2^{n + 3} - 3$, è vicina a una retta. La riga $m = 4$ ha i punti vuoti $A(4, 0) = 13$ e $A(4, 1) = 65\,533$; la freccia indica il suo valore successivo $2^{65\,536} - 3$, ben fuori dalla pagina.
:::

## Un programma con uno stack

Le equazioni dell'@eq:prec-ackermann possono essere eseguite da una funzione ricorsiva, come fa la funzione Go `Ack`. Per vedere cosa memorizza la ricorsione, sostituiscila con uno stack esplicito di numeri. Una coppia $m, n$ in cima allo stack rappresenta il valore $A(m, n)$, ancora da calcolare.

::: algorithm alg:prec-ackermann (Ackermann-Péter con uno stack)
Ingressi: $m, n \in \mathbb{N}$. Uscita: $A(m, n)$.

1. sia lo stack $m, n$, con $n$ in cima
2. finché lo stack contiene almeno due numeri: estrai i due in cima, $m'$ sotto $n'$, e
   - se $m' = 0$, inserisci $n' + 1$;
   - se $m' > 0$ e $n' = 0$, inserisci $m' - 1$ e poi $1$;
   - se $m' > 0$ e $n' > 0$, inserisci $m' - 1$, poi $m'$, poi $n' - 1$
3. restituisci l'unico numero rimasto nello stack
:::

I tre casi corrispondono alle tre equazioni. L'ultimo inserisce $m' - 1$ in attesa del valore di $A(m', n' - 1)$, che la coppia $m', n' - 1$ sopra di esso calcola. La funzione `AckStack` del pacchetto fa questo:

```go file=examples/F5/prec/ackermann.go region=stack
// AckStack computes A(m, n) with an explicit stack (alg:prec-ackermann).
// The stack starts as m, n. Each step pops the top two numbers m', n' and
// pushes n' + 1 when m' = 0, the pair m' - 1, 1 when n' = 0, and the triple
// m' - 1, m', n' - 1 otherwise. The run ends when one number is left. If
// show is not nil, it is called with the stack before each step and at the end.
func AckStack(m, n int, show func([]int)) (value, steps, height int) {
    s := []int{m, n}
    for len(s) > 1 {
        if show != nil {
            show(s)
        }
        height = max(height, len(s))
        a, b := s[len(s)-2], s[len(s)-1]
        s = s[:len(s)-2]
        switch {
        case a == 0:
            s = append(s, b+1)
        case b == 0:
            s = append(s, a-1, 1)
        default:
            s = append(s, a-1, a, b-1)
        }
        steps++
    }
    if show != nil {
        show(s)
    }
    return s[0], steps, height
}
```

La @fig:prec-ackermann-stack mostra l'esecuzione su $2, 1$. Richiede $14$ passi e lo stack cresce fino a $5$ numeri.

::: figure fig:prec-ackermann-stack {fig=f5-prec-ackermann-stack width=1.0}
Lo stack dell'@alg:prec-ackermann sull'ingresso $2, 1$, una colonna per ogni passo $t = 0, \dots, 14$, con la base dello stack in basso e i due numeri che il passo successivo estrae colorati. I primi passi danno $1, 2, 0$ e $1, 1, 1$. Lo stack è al massimo, $5$ numeri, nei passi $9$ e $10$, e al passo $14$ contiene solo $A(2, 1) = 5$.
:::

::: proposition prop:prec-ackermann-computable (La funzione di Ackermann-Péter è calcolabile)
1. Per ogni lista $s$ di numeri e per tutti $m, n$, l'esecuzione dell'@alg:prec-ackermann dallo stack $s, m, n$ raggiunge lo stack $s, A(m, n)$, senza modificare $s$ nel percorso. In particolare, sull'ingresso $m, n$ termina con $A(m, n)$.
2. $A$ è una funzione totale calcolabile.
:::

::: proof
1. Per induzione su $(m, n)$ nell'ordine lessicografico. Se $m = 0$, un passo dà $s, n + 1$. Se $m > 0$ e $n = 0$, un passo dà $s, m - 1, 1$, e per induzione, poiché $(m - 1, 1) < (m, 0)$, l'esecuzione raggiunge poi $s, A(m - 1, 1) = s, A(m, 0)$. Se $m, n > 0$, un passo dà $s, m - 1, m, n - 1$. Per induzione sulla coppia $(m, n - 1)$ con la lista $s, m - 1$ sotto di essa, l'esecuzione raggiunge $s, m - 1, A(m, n - 1)$. Per induzione su $(m - 1, A(m, n - 1))$, che è minore di $(m, n)$, raggiunge poi $s, A(m - 1, A(m, n - 1)) = s, A(m, n)$. In nessun caso l'esecuzione tocca $s$, poiché estrae solo numeri che ha inserito sopra $s$.
2. $A$ è totale per definizione. Un programma a registri può mantenere lo stack $a_1, \dots, a_k$, con $a_k$ in cima, in un registro come il numero $\operatorname{code}(a_k, \dots, a_1)$ della @prop:prec-coding, prima in cima. Quindi estrarre è $\operatorname{hd}$ e $\operatorname{tl}$, inserire $a$ è $z \mapsto \operatorname{cons}(a, z)$, e il test per due numeri è $\operatorname{lh}(z) \ge 2$. Questi sono calcolabili per la @prop:prec-coding e il @thm:prec-computable. Quindi l'@alg:prec-ackermann è un programma con macro con un ciclo, e la @prop:rgm-macro lo trasforma in un programma a registri. Per la parte 1 calcola $A$.
:::

::: lean prop:prec-ackermann-computable
:::

Il numero di passate del ciclo di questo programma non è noto in anticipo e cresce con $A$. Un passo aumenta al massimo di $1$ il numero più grande nello stack, quindi l'esecuzione richiede almeno $A(m, n) - \max(m, n)$ passi (@exr:prec-compute). Sia $N(m, n)$ il numero di passi. Per la dimostrazione della parte 1,
$$ N(0, n) = 1, \qquad N(m + 1, 0) = 1 + N(m, 1), \qquad N(m + 1, n + 1) = 1 + N(m + 1, n) + N(m, A(m + 1, n)). $$
Quindi $N(1, n) = 2n + 2$, e le righe $m = 2$ e $m = 3$ iniziano così:

| $n$ | $0$ | $1$ | $2$ | $3$ | $4$ | $5$ |
|---|---|---|---|---|---|---|
| $N(2, n)$ | $5$ | $14$ | $27$ | $44$ | $65$ | $90$ |
| $N(3, n)$ | $15$ | $106$ | $541$ | $2432$ | $10\,307$ | $42\,438$ |

In queste esecuzioni lo stack più alto contiene $A(m, n)$ numeri, per esempio $5$ per $A(2, 1)$ e $253$ per $A(3, 5)$. L'esecuzione per $A(4, 1) = 65\,533$ richiede $2\,862\,984\,010$ passi. La funzione `AckSteps` calcola $N$ per ricorsione, e il test `TestAckermann` lo verifica rispetto a `AckStack`.

## Crescita

La dimostrazione che $A$ non è ricorsiva primitiva confronta la crescita. Necessita di alcune disuguaglianze, ciascuna una breve induzione.

::: proposition prop:prec-ackermann-monotone (Monotonia)
Per tutti $m, n$:

1. $A(m, n) > n$;
2. $A(m, n + 1) > A(m, n)$;
3. $A(m + 1, n) \ge A(m, n + 1)$;
4. $A(m + 1, n) > A(m, n)$, e $A(m, 0) \ge m + 1$;
5. per tutti $m_1, m_2$, con $K = \max(m_1, m_2)$, $A(m_1, A(m_2, n)) < A(K + 2, n)$.

Per le parti 2 e 4, $A(m, n) \le A(m', n')$ ogni volta che $m \le m'$ e $n \le n'$.
:::

::: proof
1. Per induzione su $m$, e per ogni $m$ su $n$. $A(0, n) = n + 1 > n$. $A(m + 1, 0) = A(m, 1) > 1 > 0$. $A(m + 1, n + 1) = A(m, A(m + 1, n)) > A(m + 1, n) > n$, quindi $A(m + 1, n + 1) \ge n + 2$.
2. $A(0, n + 1) = n + 2 > n + 1$. $A(m + 1, n + 1) = A(m, A(m + 1, n)) > A(m + 1, n)$ per la parte 1.
3. Per induzione su $n$. Per $n = 0$ entrambi i lati sono $A(m, 1)$. Per $n + 1$: per induzione $A(m + 1, n) \ge A(m, n + 1) > n + 1$, quindi $A(m + 1, n) \ge n + 2$. Allora $A(m + 1, n + 1) = A(m, A(m + 1, n)) \ge A(m, n + 2)$, per la parte 2.
4. $A(m + 1, n) \ge A(m, n + 1) > A(m, n)$, per le parti 3 e 2. Quindi $A(m, 0)$ cresce strettamente con $m$ a partire da $A(0, 0) = 1$, e $A(m, 0) \ge m + 1$.
5. Per l'osservazione dopo l'enunciato, $A(m_1, A(m_2, n)) \le A(K, A(K, n))$. Per la parte 4, $A(K, n) < A(K + 1, n)$, quindi per la parte 2, $A(K, A(K, n)) < A(K, A(K + 1, n)) = A(K + 1, n + 1)$. Per la parte 3, $A(K + 1, n + 1) \le A(K + 2, n)$.
:::

::: lean prop:prec-ackermann-monotone
:::

::: theorem thm:prec-ackermann-dominates (Ackermann-Péter domina) {lean="none: Mathlib has the bound by the Ackermann-Péter function only for functions of one argument"}
Per ogni funzione ricorsiva primitiva $f \colon \mathbb{N}^k \to \mathbb{N}$ esiste un numero $m$ tale che $f(x) < A(m, \max x)$ per ogni $x \in \mathbb{N}^k$.
:::

::: proof
Per induzione sui termini. Chiamiamo $m$ un *limite* per $f$ quando $f(x) < A(m, \max x)$ per ogni $x$. Se $m$ è un limite, lo è anche ogni $m' \ge m$, per la parte 4 della @prop:prec-ackermann-monotone. Di seguito, le parti si riferiscono a quella proposizione, e le righe $A(1, n) = n + 2$ e $A(2, n) = 2n + 3$ sono quelle dell'@eq:prec-ackermann-iterate.

*Funzioni iniziali.* $\operatorname{zero}(x) = 0 < A(0, x)$, $\operatorname{succ}(x) = x + 1 < x + 2 = A(1, x)$, e $\operatorname{proj}^k_i(x) = x_i \le \max x < A(0, \max x)$.

*Composizione.* Sia $h = g \circ (f_1, \dots, f_l)$, e sia $K$ almeno un limite per ciascuna di $g, f_1, \dots, f_l$. Sia $y = (f_1(x), \dots, f_l(x))$. Allora $\max y < A(K, \max x)$, quindi per la parte 2,
$$ h(x) = g(y) < A(K, \max y) < A(K, A(K, \max x)) < A(K + 2, \max x), $$
l'ultimo passo per la parte 5. Quindi $K + 2$ è un limite per $h$.

*Ricorsione.* Sia $h = \operatorname{Rec}(f, g)$, e sia $M$ almeno un limite per $f$ e per $g$. Scriviamo $s = \max x$. Dimostriamo per induzione su $y$ che
$$ h(x, y) < A(M + 1, s + y). $$ {#eq:prec-dominate-step}
Per $y = 0$, $h(x, 0) = f(x) < A(M, s) \le A(M + 1, s)$. Per il passo, gli argomenti $x$, $y$ e $h(x, y)$ di $g$ sono tutti minori di $A(M + 1, s + y)$: i primi due sono al massimo $s + y$, che è minore per la parte 1, e il terzo per induzione. Quindi per la parte 2,
$$ h(x, y + 1) = g(x, y, h(x, y)) < A(M, \max(s, y, h(x, y))) < A(M, A(M + 1, s + y)) = A(M + 1, s + y + 1). $$
Ora sia $t = \max(x, y) = \max(s, y)$. Allora $s + y \le 2t < A(2, t)$. Con $K = \max(M + 1, 2)$, l'@eq:prec-dominate-step e le parti 2 e 5 danno
$$ h(x, y) < A(M + 1, A(2, t)) \le A(K, A(K, t)) < A(K + 2, t). $$
Quindi $K + 2$ è un limite per $h$.

Per $h = \operatorname{Rec}(a, g)$, sia $M$ almeno un limite per $g$ e almeno $a$. Allora $h(y) < A(M + 1, y)$ per ogni $y$: per $y = 0$, $h(0) = a < a + 1 \le A(a, 0) \le A(M + 1, 0)$ per la parte 4; e $h(y + 1) = g(y, h(y)) < A(M, \max(y, h(y))) < A(M, A(M + 1, y)) = A(M + 1, y + 1)$, poiché $y < A(M + 1, y)$ per la parte 1. Quindi $M + 1$ è un limite per $h$.
:::

La @fig:prec-domination mostra il teorema all'opera sul fattoriale. La riga $m = 3$ resta sopra $n!$ solo fino a $n = 5$, e la riga $m = 4$ vi resta sopra per ogni $n$.

::: figure fig:prec-domination {fig=f5-prec-domination width=1.0}
Il fattoriale confrontato con due righe di $A$, sulla scala $\log_2$. Il fattoriale è sotto la riga $A(3, n) = 2^{n + 3} - 3$ per $n \le 5$ e sopra di essa da $n = 6$ in poi, dove $6! = 720 > A(3, 6) = 509$. La riga $m = 4$ inizia con $A(4, 0) = 13$ e $A(4, 1) = 65\,533$, e il suo valore $A(4, 2) = 2^{65\,536} - 3$ è sopra $12!$ e molto oltre. Il @thm:prec-ackermann-dominates promette una riga che resta sopra $n!$ per ogni $n$.
:::

::: theorem thm:prec-ackermann-not-pr (Ackermann-Péter non è ricorsiva primitiva)
La funzione $n \mapsto A(n, n)$ non è ricorsiva primitiva, e nemmeno $A$. Entrambe sono totali e calcolabili.
:::

::: proof
Supponiamo che $d(n) = A(n, n)$ sia ricorsiva primitiva. Per il @thm:prec-ackermann-dominates esiste un $m$ con $d(n) < A(m, n)$ per ogni $n$. Per $n = m$ questo dice $A(m, m) < A(m, m)$, il che è falso. Se $A$ fosse ricorsiva primitiva, lo sarebbe anche $d = A \circ (\operatorname{proj}^1_1, \operatorname{proj}^1_1)$. Entrambe sono calcolabili per la @prop:prec-ackermann-computable.
:::

::: lean thm:prec-ackermann-not-pr
:::

Quindi le funzioni ricorsive primitive non sono tutte le funzioni totali calcolabili. Per il @thm:prec-loop, nessun programma LOOP calcola $A$, qualunque sia la sua profondità: il programma dell'@alg:prec-ackermann necessita di un ciclo il cui numero di passate non è noto all'inizio.

## Collegamento: union-find in D12

D12 ha analizzato la struttura union-find con una sua funzione, $A_0(j) = j + 1$ e $A_k(j) = A_{k - 1}^{(j + 1)}(j)$ (@def:dsu-ackermann), e ha promesso che F5 avrebbe mostrato che una tale funzione è calcolabile ma non ricorsiva primitiva. La sua ricorsione ha la forma dell'@eq:prec-ackermann-iterate, ma inizia l'iterazione da $j$ anziché da $1$.

Le due funzioni sono vicine. Scrivi $A'_k$ per la funzione di D12 in questo paragrafo. Affermiamo che $A(k, j) \le A'_k(j)$ per ogni $k$ e ogni $j \ge 1$. Per $k = 0$ entrambe valgono $j + 1$. Supponi l'asserzione per $k$. D12 ha dimostrato che $A'_k$ è crescente (@prop:dsu-ackermann-values), e la riga $A_k$ qui lo è, per la @prop:prec-ackermann-monotone. Per $j \ge 1$,
$$ A(k + 1, j) = A_k^{(j + 1)}(1) \le A_k^{(j + 1)}(j) \le {A'_k}^{(j + 1)}(j) = A'_{k + 1}(j). $$
Il primo passo usa che $A_k$ è crescente. Il secondo confronta le iterazioni una applicazione alla volta: se $a \le b$ e $a \ge 1$, allora $A_k(a) \le A'_k(a) \le A'_k(b)$.

Quindi $A'_k(k) \ge A(k, k)$ per $k \ge 1$, e la diagonale $k \mapsto A'_k(k)$ di D12 non è ricorsiva primitiva nemmeno lei. Se lo fosse, il @thm:prec-ackermann-dominates darebbe un $m \ge 1$ con $A'_n(n) < A(m, n)$ per ogni $n$, e per $n = m$, $A(m, m) \le A'_m(m) < A(m, m)$. Lo stesso ragionamento diagonale si applica a qualsiasi funzione che cresce almeno tanto quanto $A(n, n)$. La sua inversa cresce lentamente per lo stesso motivo dell'inversa $\alpha$ di D12: poiché $A(4, 4) \ge A(4, 2) = 2^{65\,536} - 3$, il più piccolo $k$ con $A(k, k) \ge n$ è al massimo $4$ per ogni $n \le 2^{65\,536} - 3$.

::: check chk:prec-ackermann
1. Calcola $A(1, 2)$ e $A(2, 2)$ dall'@eq:prec-ackermann, e verificali rispetto alle righe.
2. Scrivi gli stack dell'@alg:prec-ackermann sull'ingresso $1, 2$. Quanti passi richiede l'esecuzione?
3. Nella dimostrazione del @thm:prec-ackermann-dominates, quale limite dà il teorema per $\operatorname{add} = \operatorname{Rec}(\operatorname{proj}^1_1, \operatorname{succ} \circ \operatorname{proj}^3_3)$? È vero un limite più piccolo?
:::
