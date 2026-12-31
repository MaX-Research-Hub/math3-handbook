---
title: Permutazioni per cicli
source: content/D1-discrete-mathematics/08-partitions-stirling/03-permutation-cycles.md
source_hash: "d4738e8f"
translator: agent
reviewed_by: ""
---

Nel Capitolo 2 abbiamo scritto una permutazione $\sigma$ di $[n]$ come parola $\sigma(1) \sigma(2) \cdots \sigma(n)$ (@def:permutation). Prendi $\sigma = 4\,7\,1\,3\,8\,6\,2\,5$, una permutazione di $[8]$, e segui le frecce $i \to \sigma(i)$. Da 1 si va a 4, poi a 3, e poi di nuovo a 1. Da 2 si va a 7 e di nuovo a 2. Da 5 si va a 8 e di nuovo a 5, e 6 va in sé stesso. Quindi $\sigma$ sposta gli elementi lungo quattro anelli chiusi, come nella @fig:ptn-cycles. Questa sezione dimostra che ogni permutazione di un insieme finito suddivide l'insieme in questi anelli, e conta le permutazioni secondo il numero di anelli.

::: figure fig:ptn-cycles {fig=d1-permutation-cycles width=0.9}
Nel primo riquadro: la permutazione $\sigma = 4\,7\,1\,3\,8\,6\,2\,5$ di $[8]$, con $\sigma(i)$ sotto ogni $i$. Nel secondo: le frecce $i \to \sigma(i)$ formano quattro cicli, $(1\,4\,3)$, $(2\,7)$, $(5\,8)$ e il punto fisso $(6)$.
:::

## Cicli

Sia $\sigma$ una permutazione di un insieme finito $A$, e scrivi $\sigma^i$ per $\sigma$ applicata $i$ volte, con $\sigma^0$ uguale all'identità. Sia $a \in A$. Gli elementi $a, \sigma(a), \sigma^2(a), \dots$ appartengono tutti all'insieme finito $A$, quindi due di essi sono uguali, diciamo $\sigma^i(a) = \sigma^j(a)$ con $i < j$. Poiché $\sigma$ è iniettiva, possiamo semplificare $\sigma$ a sinistra $i$ volte, e otteniamo $\sigma^{j-i}(a) = a$. Quindi esiste un intero minimo $\ell \ge 1$ tale che $\sigma^\ell(a) = a$. Gli elementi $a, \sigma(a), \dots, \sigma^{\ell-1}(a)$ sono tutti distinti: se $\sigma^i(a) = \sigma^j(a)$ con $0 \le i < j < \ell$, la stessa semplificazione dà $\sigma^{j-i}(a) = a$ con $0 < j - i < \ell$, in contraddizione con la scelta di $\ell$.

::: definition def:cycle-decomposition (Cicli e decomposizione in cicli)
Sia $\sigma$ una permutazione di un insieme finito $A$, sia $a \in A$, e sia $\ell \ge 1$ l'intero minimo tale che $\sigma^\ell(a) = a$. Il ciclo di $\sigma$ per $a$ è la lista $(a \; \sigma(a) \; \cdots \; \sigma^{\ell-1}(a))$, e $\ell$ è la sua lunghezza. Un ciclo di lunghezza 1 è un punto fisso di $\sigma$. La **decomposizione in cicli** di $\sigma$ è la lista dei suoi cicli distinti, scritti uno accanto all'altro.
:::

::: lean def:cycle-decomposition
:::

La decomposizione in cicli della $\sigma$ della @fig:ptn-cycles è $(1\,4\,3)(2\,7)(5\,8)(6)$. Il ciclo per 4 è $(4\,3\,1)$, lo stesso anello con un punto di partenza diverso. Consideriamo due cicli uguali quando uno è una rotazione dell'altro. Per ottenere una sola parola per ogni $\sigma$, si inizia ogni ciclo con il suo elemento minimo e si ordinano i cicli secondo i loro primi elementi. Questa è la forma standard, e l'esempio qui sopra è in questa forma.

::: theorem thm:cycle-decomposition-unique (La decomposizione in cicli è unica)
Sia $\sigma$ una permutazione di un insieme finito $A$.

1. Gli insiemi degli elementi dei cicli di $\sigma$ formano una partizione di $A$. Su ogni ciclo $(a_1 \; a_2 \; \cdots \; a_\ell)$, la permutazione $\sigma$ manda ogni $a_i$ in $a_{i+1}$ e $a_\ell$ in $a_1$.
2. La decomposizione in cicli di $\sigma$ è unica a meno dell'ordine dei cicli e di una rotazione di ciascun ciclo.
3. Viceversa, per ogni partizione di $A$ e ogni scelta di un ordine ciclico su ogni blocco, esiste esattamente una permutazione di $A$ i cui cicli sono questi blocchi in questi ordini.
:::

::: proof
1. Scrivi $a \approx b$ quando $b = \sigma^i(a)$ per qualche $i \ge 0$. Questa relazione è riflessiva con $i = 0$, e transitiva, poiché $\sigma^j(\sigma^i(a)) = \sigma^{i+j}(a)$. È anche simmetrica: sia $b = \sigma^i(a)$ e sia $\ell$ la lunghezza del ciclo per $a$. Scegli $m$ con $m \ell \ge i$. Allora $\sigma^{m\ell - i}(b) = \sigma^{m\ell}(a) = a$. Quindi $\approx$ è una relazione di equivalenza, e la classe di $a$ è l'insieme $\{a, \sigma(a), \dots, \sigma^{\ell-1}(a)\}$ degli elementi del suo ciclo. Per il @thm:equivalence-partition questi insiemi formano una partizione di $A$. La regola per $\sigma$ su un ciclo è la definizione del ciclo stesso.

2. Il ciclo per $a$ dipende solo da $\sigma$ e $a$. Il ciclo per un altro elemento $b$ della stessa classe è $(b \; \sigma(b) \; \cdots)$, una rotazione del ciclo per $a$. Quindi l'insieme dei cicli, ciascuno a meno di rotazione, è determinato da $\sigma$.

3. Dati i blocchi con i loro ordini ciclici, sia $\sigma(a)$ l'elemento che segue $a$ nel suo blocco, con il primo elemento dopo l'ultimo. L'applicazione che manda $a$ nell'elemento che lo precede è l'inversa, quindi $\sigma$ è una permutazione, e i suoi cicli sono i blocchi dati negli ordini dati. Qualsiasi permutazione con questi cicli manda ogni $a$ nell'elemento che lo segue, per la parte 1, quindi coincide con questa $\sigma$.
:::

::: lean thm:cycle-decomposition-unique
:::

Una permutazione è determinata dai suoi cicli, quindi possiamo anche scrivere una permutazione con i suoi cicli. La parola $3\,1\,2$ e i cicli $(1\,3\,2)$ indicano la stessa permutazione di $[3]$. I cicli rendono alcune proprietà facili da leggere. L'inversa di $\sigma$ percorre ogni ciclo all'indietro, quindi $\sigma^{-1} = (1\,3\,4)(2\,7)(5\,8)(6)$ per la $\sigma$ della @fig:ptn-cycles. La potenza $\sigma^m$ è l'identità esattamente quando $m$ è un multiplo della lunghezza di ogni ciclo; per la nostra $\sigma$ il più piccolo $m \ge 1$ di questo tipo è 6.

Le lunghezze dei cicli di $\sigma$ hanno somma $n$. Ordinate in modo decrescente, formano una partizione di $n$ (@def:integer-partition), il **tipo di ciclo** di $\sigma$. La $\sigma$ della @fig:ptn-cycles ha tipo di ciclo $3 + 2 + 2 + 1$.

## Numeri di Stirling di prima specie

::: definition def:stirling-first (Numeri di Stirling di prima specie)
Siano $n, k \ge 0$ interi. Il **numero di Stirling di prima specie** $c(n, k)$ è il numero di permutazioni di $[n]$ con esattamente $k$ cicli.
:::

::: lean def:stirling-first
:::

La permutazione vuota di $[0]$ non ha cicli, quindi $c(0, 0) = 1$, e $c(n, 0) = 0$ per $n \ge 1$. L'identità è l'unica permutazione con $n$ cicli, quindi $c(n, n) = 1$. Ogni permutazione ha un certo numero di cicli, quindi la regola della somma e il @thm:count-permutations danno
$$ \sum_{k=0}^{n} c(n, k) = n! . $$
Altri libri chiamano $c(n, k)$ il numero di Stirling di prima specie senza segno, e scrivono $(-1)^{n-k} c(n, k)$ per quello con segno. Noi usiamo solo i numeri senza segno.

::: theorem thm:stirling-first-recurrence (La ricorrenza per $c(n, k)$)
Per tutti gli interi $n, k \ge 1$,
$$ c(n, k) = (n - 1) \, c(n - 1, k) + c(n - 1, k - 1) . $$ {#eq:ptn-first-rule}
:::

::: proof
Ordina le permutazioni di $[n]$ con $k$ cicli secondo il ciclo che contiene $n$.

Se $n$ è un punto fisso, elimina il ciclo $(n)$. Ciò che resta è una permutazione di $[n - 1]$ con $k - 1$ cicli, e ogni permutazione così compare una volta. Questo dà $c(n - 1, k - 1)$ permutazioni.

Se $n$ appartiene a un ciclo di lunghezza almeno 2, elimina $n$ dal suo ciclo: l'elemento che precede $n$ ora va verso l'elemento che segue $n$. Il risultato $\tau$ è una permutazione di $[n - 1]$ con $k$ cicli. Viceversa, da una $\tau$ di questo tipo otteniamo una permutazione di questo tipo inserendo $n$ in un ciclo subito dopo un qualche $i \in [n - 1]$, cioè ponendo $\sigma(i) = n$ e $\sigma(n) = \tau(i)$. Le $n - 1$ scelte di $i$ danno $n - 1$ permutazioni diverse. Ciascuna $\sigma$ di questo tipo compare esattamente una volta, a partire dalla propria $\tau$ con $i$ uguale all'elemento che precede $n$. Questo dà $(n - 1) \, c(n - 1, k)$ permutazioni, e la regola della somma riunisce i due casi.
:::

::: lean thm:stirling-first-recurrence
:::

La regola differisce dall'@eq:ptn-second-rule in un punto: il peso è il numero di riga $n - 1$, non il numero di colonna $k$. Le righe $n \le 7$ sono:

| $n$ | $c(n, 1)$ | $c(n, 2)$ | $c(n, 3)$ | $c(n, 4)$ | $c(n, 5)$ | $c(n, 6)$ | $c(n, 7)$ |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | 1 | | | | | | |
| 2 | 1 | 1 | | | | | |
| 3 | 2 | 3 | 1 | | | | |
| 4 | 6 | 11 | 6 | 1 | | | |
| 5 | 24 | 50 | 35 | 10 | 1 | | |
| 6 | 120 | 274 | 225 | 85 | 15 | 1 | |
| 7 | 720 | 1764 | 1624 | 735 | 175 | 21 | 1 |

La prima colonna è $(n - 1)!$, il numero di permutazioni con un ciclo (@exr:ptn-one-cycle).

## Il fattoriale crescente

::: definition def:rising-factorial (Fattoriale crescente)
Per un numero $x$ e un intero $n \ge 0$, il **fattoriale crescente** è $x^{\overline{n}} = x (x + 1) \cdots (x + n - 1)$, il prodotto di $n$ fattori che partono da $x$ e aumentano di 1, con $x^{\overline{0}} = 1$.
:::

::: lean def:rising-factorial
:::

::: proposition prop:ptn-rising-expansion (Il fattoriale crescente e i cicli)
Per ogni intero $n \ge 0$,
$$ x^{\overline{n}} = \sum_{k=0}^{n} c(n, k) \, x^k . $$ {#eq:ptn-rising}
:::

::: proof
Procediamo per induzione su $n$. Per $n = 0$ entrambi i membri valgono 1. Sia $n \ge 1$ e supponi la formula per $n - 1$. Allora
$$ x^{\overline{n}} = x^{\overline{n-1}} \, (x + n - 1) = \sum_{k} c(n - 1, k) \, x^{k+1} + (n - 1) \sum_{k} c(n - 1, k) \, x^k . $$
Il coefficiente di $x^k$ nel secondo membro è $c(n - 1, k - 1) + (n - 1) \, c(n - 1, k)$, che è $c(n, k)$ per l'@eq:ptn-first-rule con $k \ge 1$. Per $k = 0$ è $(n - 1) \, c(n - 1, 0) = 0 = c(n, 0)$.
:::

::: lean prop:ptn-rising-expansion
:::

Ad esempio, $x (x + 1) (x + 2) = x^3 + 3x^2 + 2x$ dà la riga 3 della tabella. Con $x = 1$, @eq:ptn-rising dà di nuovo la somma $\sum_k c(n, k) = n!$.

::: remark rem:ptn-two-kinds (Le due specie insieme)
Sostituisci $x$ con $-x$ nell'@eq:ptn-rising. Poiché $(-x)^{\overline{n}} = (-1)^n x^{\underline{n}}$, otteniamo $x^{\underline{n}} = \sum_k (-1)^{n-k} c(n, k) \, x^k$. Quindi i numeri di prima specie con segno trasformano i fattoriali decrescenti in potenze, e per la @prop:powers-by-falling-factorials i numeri di seconda specie trasformano le potenze in fattoriali decrescenti. I due triangoli, come matrici, sono inversi l'uno dell'altro: $\sum_k S(n, k) \, (-1)^{k-m} c(k, m)$ vale 1 per $m = n$ e 0 altrimenti.
:::

::: check chk:ptn-cycles
1. Scrivi la permutazione $3\,1\,2\,5\,4$ di $[5]$ in cicli, nella forma standard.
2. Usa la riga 4 della tabella per calcolare $c(5, 2)$.
3. Sviluppa $x^{\overline{4}}$ e confronta con la riga 4 della tabella.
:::
