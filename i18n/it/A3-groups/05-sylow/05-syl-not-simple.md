---
title: Nessun gruppo semplice di questo ordine
source: content/A3-groups/05-sylow/05-syl-not-simple.md
source_hash: "d2648f1e"
translator: agent
reviewed_by: ""
---

Un gruppo diverso da $\{e\}$ è semplice quando i suoi unici sottogruppi normali sono $\{e\}$ e il gruppo stesso. Il Capitolo 6 studia i gruppi semplici e dimostra che $A_5$ lo è. Qui usiamo i teoremi di Sylow per dimostrare che molti ordini non ammettono gruppi semplici. Il metodo è contare. Se $n_p = 1$ per qualche primo $p$ che divide $|G|$, allora il $p$-sottogruppo di Sylow è normale per il @cor:syl-normal-iff-unique, e non è né $\{e\}$ né $G$ a meno che $|G|$ non sia una potenza di $p$.

I gruppi di ordine potenza di un primo sono già risolti. Un gruppo di ordine $p$ è ciclico e semplice. Un gruppo $G$ di ordine $p^k$ con $k \geq 2$ non è semplice: il suo centro non è $\{e\}$ (@prop:act-p-group-center), ed è normale. Se il centro è tutto $G$, allora $G$ è abeliano, e un sottogruppo di ordine $p$, che esiste per il teorema di Cauchy, è normale e non è né $\{e\}$ né $G$.

## Gruppi di ordine pq

::: proposition prop:syl-order-pq-cyclic (Gruppi di ordine pq)
Siano $p < q$ primi con $p \nmid q - 1$. Ogni gruppo di ordine $pq$ è ciclico.
:::

::: proof
Per il @thm:syl-third, $n_q$ divide $p$ e $n_q \equiv 1 \pmod q$. Poiché $1 < p < q + 1$, il numero $p$ non è congruo a 1 modulo $q$, quindi $n_q = 1$. Allo stesso modo $n_p$ divide $q$, e per ipotesi $q \not\equiv 1 \pmod p$, quindi $n_p = 1$. Siano $P = \langle x \rangle$ e $Q = \langle y \rangle$ i sottogruppi di Sylow, di ordini $p$ e $q$. Entrambi sono normali. La loro intersezione è un sottogruppo di entrambi, quindi il suo ordine divide $p$ e $q$, e $P \cap Q = \{e\}$.

L'elemento $c = xyx^{-1}y^{-1}$ sta in $Q$, poiché $c = (xyx^{-1}) y^{-1}$ e $Q$ è normale. Sta in $P$, poiché $c = x (yx^{-1}y^{-1})$ e $P$ è normale. Quindi $c = e$, e $xy = yx$. Allora $(xy)^j = x^j y^j$ per ogni $j$. L'ordine di $xy$ divide $pq$. Se $(xy)^p = e$, allora $y^p = x^{-p} = e$, quindi $q$ divide $p$, il che è falso. Se $(xy)^q = e$, allora $x^q = y^{-q} = e$, quindi $p$ divide $q$, il che è falso. Inoltre $xy \neq e$, poiché $x \notin Q$. Quindi $xy$ ha ordine $pq$, e $G = \langle xy \rangle$.
:::

Quindi ogni gruppo di ordine $15 = 3 \cdot 5$, $33 = 3 \cdot 11$ o $35 = 5 \cdot 7$ è ciclico. La condizione $p \nmid q - 1$ è necessaria. Per $6 = 2 \cdot 3$ si ha $2 \mid 2$, e $S_3$ non è ciclico. Per $21 = 3 \cdot 7$ si ha $3 \mid 6$, e il Capitolo 7 costruisce un gruppo di ordine 21 che non è abeliano. In ogni gruppo di ordine $pq$ con $p < q$ il primo passo della dimostrazione funziona ancora: $n_q = 1$, quindi il gruppo non è semplice.

## Contare gli elementi

Quando $n_p > 1$ per ogni $p$, il conteggio degli elementi può comunque escludere un ordine. Due sottogruppi distinti di ordine primo $p$ si intersecano solo in $e$, poiché la loro intersezione è un sottogruppo il cui ordine divide $p$. Quindi $n_p$ sottogruppi di ordine $p$ contengono $n_p (p - 1)$ elementi di ordine $p$.

::: proposition prop:syl-not-simple (Nessun gruppo semplice di questi ordini)
Sia $G$ un gruppo il cui ordine $n$ soddisfa $1 < n < 60$ e non è primo. Allora $G$ non è semplice.
:::

::: proof
Se $n$ è una potenza di un primo, $G$ non è semplice, come dimostrato sopra. Se qualche primo $p$ che divide $n$ ha come unico valore possibile $n_p = 1$ per il @thm:syl-third, allora $G$ non è semplice. Un controllo di tutti gli ordini minori di 60, a mano o con il programma qui sotto, lascia sei ordini: 12, 24, 30, 36, 48 e 56. Li esaminiamo uno per uno, supponendo che $G$ sia semplice, quindi che $n_p > 1$ per ogni primo $p$ che divide $n$.

1. $n = 12 = 4 \cdot 3$. Allora $n_3 = 4$. Quattro sottogruppi di ordine 3 contengono $4 \cdot 2 = 8$ elementi di ordine 3. Un 2-sottogruppo di Sylow ha 4 elementi, nessuno di ordine 3, quindi è formato dagli altri 4 elementi. Quindi ce n'è solo uno, e $n_2 = 1$, una contraddizione.
2. $n = 24 = 8 \cdot 3$ oppure $n = 48 = 16 \cdot 3$. Allora $n_2 = 3$. Facciamo agire $G$ sui suoi tre 2-sottogruppi di Sylow per coniugio. Questo dà un omomorfismo $\rho : G \to S_3$. Il suo nucleo non è $G$, poiché l'azione è transitiva per il @thm:syl-second. Non è $\{e\}$, poiché $|G| > 6 = |S_3|$. Quindi il nucleo è un sottogruppo normale diverso da $\{e\}$ e $G$.
3. $n = 36 = 4 \cdot 9$. Allora $n_3 = 4$, e l'azione sui quattro 3-sottogruppi di Sylow dà un omomorfismo $G \to S_4$. Come nel caso 2, il suo nucleo non è $G$, e non è $\{e\}$, poiché $36 > 24$.
4. $n = 30 = 2 \cdot 3 \cdot 5$. Allora $n_3 = 10$ e $n_5 = 6$. Questo dà $10 \cdot 2 = 20$ elementi di ordine 3 e $6 \cdot 4 = 24$ elementi di ordine 5. Ma $20 + 24 = 44 > 30$.
5. $n = 56 = 8 \cdot 7$. Allora $n_7 = 8$, il che dà $8 \cdot 6 = 48$ elementi di ordine 7. Gli altri 8 elementi devono formare l'unico 2-sottogruppo di Sylow, come nel caso 1, quindi $n_2 = 1$.

Ogni caso porta a una contraddizione, quindi nessun gruppo di questi ordini è semplice.
:::

La griglia della @fig:syl-count-table mostra come cadono gli ordini fino a 60. La maggior parte degli ordini che non sono potenze di un primo ha qualche $p$ con unico valore possibile $n_p = 1$. L'ordine 60 è il primo che il conteggio e gli argomenti sopra lasciano aperto, e il Capitolo 6 dimostra che $A_5$ è semplice.

::: figure fig:syl-count-table {fig=a3-syl-count-table width=0.95}
Gli ordini da 1 a 60, in quattro tonalità. I colori indicano i primi, le altre potenze di primi, gli ordini per cui il @thm:syl-third impone $n_p = 1$ per un certo $p$, e i sette ordini 12, 24, 30, 36, 48, 56 e 60 che restano aperti. La dimostrazione della @prop:syl-not-simple risolve i primi sei degli ordini aperti. $A_5$ ha ordine 60.
:::

## Un setaccio per gli ordini

Il primo passo della dimostrazione è meccanico, quindi un programma può farlo per tutti gli ordini fino a un limite dato.

::: algorithm alg:syl-sieve (Ordini lasciati aperti dal terzo teorema)
Ingressi: un limite $B$. Output: gli ordini $n \leq B$ che non sono potenze di un primo e per cui il @thm:syl-third consente qualche $n_p > 1$ per ogni primo $p$ che divide $n$.

1. Per ogni $n$ da 2 a $B$, trova i primi che dividono $n$.
2. Se ce n'è solo uno, $n$ è una potenza di un primo: saltalo.
3. Altrimenti, per ognuno di questi primi $p$, trova i conteggi ammissibili con l'@alg:syl-admissible. Se per un certo $p$ l'unico conteggio ammissibile è 1, salta $n$.
4. Conserva gli altri $n$.
:::

```go file=examples/A3/sylow/sylow.go region=sieve
for n := 2; n <= bound; n++ {
    ps := Primes(n)
    if len(ps) == 1 {
        continue // a prime power
    }
    left := true
    for _, p := range ps {
        if len(Admissible(n, p)) == 1 {
            left = false // n_p = 1 is forced
            break
        }
    }
    if left {
        open = append(open, n)
    }
}
```

Sotto 200 il setaccio lascia 22 ordini (@fig:syl-orders-ruled-out), e un test verifica l'elenco. Due di essi sono gli ordini di gruppi semplici: 60, di $A_5$, e 168, di $\mathrm{GL}_3(\mathbb{F}_2)$, che è semplice anch'esso, anche se non lo dimostriamo qui. Per gli altri 20 ordini, argomenti più fini dello stesso tipo dimostrano che nessun gruppo di quell'ordine è semplice. Alcuni di essi sono negli esercizi.

::: figure fig:syl-orders-ruled-out {fig=a3-syl-orders-ruled-out width=0.95}
I numeri da 0 a 199 in quattro righe di 50. I 22 ordini che l'@alg:syl-sieve lascia aperti hanno tacche alte con il loro numero. Gli ordini 60 e 168 dei gruppi semplici $A_5$ e $\mathrm{GL}_3(\mathbb{F}_2)$ sono messi in evidenza. Il programma in `examples/A3/sylow/` calcola l'elenco.
:::

::: check chk:syl-not-simple
1. Perché ogni gruppo di ordine 77 è ciclico?
2. Un gruppo di ordine 21 ha $n_7 = 1$. È semplice?
3. Nel caso 4 della dimostrazione, perché un elemento non può avere insieme ordine 3 e ordine 5, in modo che i due conteggi non si sovrappongano?
4. Quali ordini tra 100 e 150 il setaccio lascia aperti?
:::
