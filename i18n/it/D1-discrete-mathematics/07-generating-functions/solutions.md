---
title: Soluzioni
source: content/D1-discrete-mathematics/07-generating-functions/solutions.md
source_hash: "fba12f57"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:gf-formal
1. $a_0 b_3 + a_1 b_2 + a_2 b_1 + a_3 b_0 = -1 + 2 - 3 + 4 = 2$.
2. È il coefficiente di $x^3$ in $(1 + x)^4$, che è $\binom{4}{3} = 4$.
3. La derivata è $\sum_{n \ge 1} n x^{n-1} = \sum_{n \ge 0} (n + 1) x^n$, con coefficienti $1, 2, 3, \dots$.
:::

::: answer chk:gf-inverses
1. Qui $a_0 = 1$, $a_1 = a_2 = -1$. Allora $b_0 = 1$, $b_1 = 1$, $b_2 = -(a_1 b_1 + a_2 b_0) = 2$ e $b_3 = -(a_1 b_2 + a_2 b_1) = 3$. Sono i numeri di Fibonacci $F_{n+1}$.
2. Per l'@eq:gf-negative-powers con $k = 2$ e $c = -2$, il coefficiente è $(n + 1)(-2)^n$.
3. $2 + x$ e $-1$ hanno inversi. La serie $x + x^2$ ha termine noto 0, quindi non ne ha nessuno.
:::

::: answer chk:gf-recurrences
1. $Q(x) = 1 - 3x + 2x^2$ e $P(x) = a_0 + (a_1 - 3a_0) x = 2 - 3x$. La scomposizione in fratti semplici dà allora $a_n = 1 + 2^n$.
2. $\frac{1}{(1 - x)(1 - 2x)} = \frac{2}{1 - 2x} - \frac{1}{1 - x}$, quindi il coefficiente è $2^{n+1} - 1$.
3. $\lfloor 10/2 \rfloor + 1 = 6$ modi.
:::

::: answer chk:gf-catalan
1. $C_9 = \frac{34}{10} \cdot 1430 = 4862$.
2. $UDUDUD = U \, w(L) \, D \, w(R)$ con $w(L)$ vuota e $w(R) = UDUD$. Quindi la radice ha solo un figlio destro, e quel figlio ha solo un figlio destro.
3. Le cinque sono $(((ab)c)d)$, $((a(bc))d)$, $((ab)(cd))$, $(a((bc)d))$ e $(a(b(cd)))$. L'albero con solo figli destri dà $(a(b(cd)))$.
:::

::: answer chk:gf-partitions
1. Parti distinte: $7$, $6 + 1$, $5 + 2$, $4 + 3$, $4 + 2 + 1$. Parti dispari: $7$, $5 + 1 + 1$, $3 + 3 + 1$, $3 + 1 + 1 + 1 + 1$ e sette parti uguali a 1. Ce ne sono cinque di ciascun tipo.
2. La parte 3 compare $3 = 2 + 1$ volte e dà $6$ e $3$; la parte 1 compare due volte e dà $2$. L'immagine è $6 + 3 + 2$. Per l'inversa, $12 = 3 \cdot 4$ dà quattro parti uguali a 3 e il $5$ resta invariato: $5 + 3 + 3 + 3 + 3$.
3. Dopo il passaggio per $k = 1$ si ha $r_m = 1$ per ogni $m$. Il passaggio per $k = 2$ dà $r_m = 1, 1, 2, 2, 3, 3, 4$ per $m = 0, \dots, 6$.
:::

::: answer chk:gf-egf
1. $E(2x) = \sum 2^n x^n/n!$ e $E(-x) = \sum (-1)^n x^n/n!$.
2. $D_4/4! = 1 - 1 + \frac12 - \frac16 + \frac{1}{24} = \frac{9}{24}$, quindi $D_4 = 9$.
3. $S(4, 2) = 2^3 - 1 = 7$.
:::

::: answer chk:gf-convergence
1. La serie è $\sum x^n$, con raggio 1.
2. I suoi coefficienti sono $3^{n+1} - 2^{n+1}$ (@ex:gf-extra-term), e i loro rapporti tendono a 3, quindi il raggio è $\frac13$.
3. $\binom{1/2}{2} = \frac{\frac12 \cdot (-\frac12)}{2} = -\frac18$, e $-\frac12 \cdot (-\frac18) \cdot 16 = 1 = C_1$.
:::

## Esercizi

::: solution exr:gf-simple-series
1. $\frac{1}{1 - x^2}$.
2. $\frac{1}{1 - 3x}$.
3. $\sum (n + 1) x^n + \sum x^n = \frac{1}{(1 - x)^2} + \frac{1}{1 - x} = \frac{2 - x}{(1 - x)^2}$.
4. $\frac{x^2}{1 - x}$, lo spostamento di $\frac{1}{1 - x}$ di $x^2$.
5. $\frac{1}{(1 + x)^2}$, da $\frac{1}{(1 - x)^2}$ con $-x$ al posto di $x$.
:::

::: solution exr:gf-read-coefficients
1. $5^n$.
2. $0$ per $n < 3$, e il coefficiente di $x^{n-3}$ in $\frac{1}{(1 - x)^2}$, che è $n - 2$, per $n \ge 3$.
3. $(1 + 2x + x^2) \sum x^j$ ha coefficiente $1$ per $n = 0$, $1 + 2 = 3$ per $n = 1$, e $1 + 2 + 1 = 4$ per $n \ge 2$.
4. $1$ se 3 divide $n$, e $0$ altrimenti.
:::

::: solution exr:gf-small-catalan
1. $C_5 = 14 + 5 + 4 + 5 + 14 = 42$, $C_6 = 42 + 14 + 10 + 10 + 14 + 42 = 132$ e $C_7 = 132 + 42 + 28 + 25 + 28 + 42 + 132 = 429$.
2. Una radice con un figlio sinistro dà $U (UD) D = UUDD$. Una radice con un figlio destro dà $U D (UD) = UDUD$.
3. Una triangolazione di un pentagono ha due diagonali, che si incontrano in un vertice. Quindi c'è una triangolazione per ogni vertice: le due diagonali uscenti da quel vertice. Questo dà $5 = C_3$ triangolazioni.
:::

::: solution exr:gf-small-partitions
1. $6$, $5 + 1$, $4 + 2$, $4 + 1 + 1$, $3 + 3$, $3 + 2 + 1$, $3 + 1 + 1 + 1$, $2 + 2 + 2$, $2 + 2 + 1 + 1$, $2 + 1 + 1 + 1 + 1$ e sei parti uguali a 1.
2. Parti distinte: $6$, $5 + 1$, $4 + 2$, $3 + 2 + 1$. Parti dispari: $5 + 1$, $3 + 3$, $3 + 1 + 1 + 1$ e sei parti uguali a 1. Quattro di ciascun tipo.
3. La partizione è determinata dal numero di parti uguali a 2, che è $0, 1, 2, 3$ oppure $4$. Quindi ce ne sono 5, e $\lfloor 8/2 \rfloor + 1 = 5$.
:::

::: solution exr:gf-solve-recurrences
1. $Q(x) = 1 - 5x + 6x^2 = (1 - 2x)(1 - 3x)$ e $P(x) = 0 + (1 - 0) x = x$. Poiché $x = (1 - 2x) - (1 - 3x)$, si ha $A(x) = \frac{1}{1 - 3x} - \frac{1}{1 - 2x}$, e $a_n = 3^n - 2^n$.
2. $Q(x) = 1 - 6x + 9x^2 = (1 - 3x)^2$ e $P(x) = 1 + (6 - 6) x = 1$. Quindi $A(x) = \frac{1}{(1 - 3x)^2}$ e $a_n = (n + 1) 3^n$. Verifica: $a_2 = 36 - 9 = 27 = 3 \cdot 9$.
3. $A(x) - 1 = x A(x) + \frac{1}{1 - 2x} - 1$, quindi $A(x) = \frac{1}{(1 - x)(1 - 2x)} = \frac{2}{1 - 2x} - \frac{1}{1 - x}$ e $a_n = 2^{n+1} - 1$.
:::

::: solution exr:gf-change
1. Per la @prop:gf-change, $\frac{1}{(1 - x^2)(1 - x^3)}$.
2. Moltiplica $1 + x^2 + x^4 + \dots$ per $1 + x^3 + x^6 + \dots$ e raccogli: $c_0, \dots, c_{12} = 1, 0, 1, 1, 1, 1, 2, 1, 2, 2, 2, 2, 3$.
3. Sia $e$ il numero di monete da 3 centesimi. Il resto $n - 3e$ deve essere pagato con monete da 2 centesimi, il che è possibile in un solo modo quando $n - 3e$ è pari e almeno 0, e in nessun altro caso.
4. 9 modi. Il numero di monete da 10 centesimi è 0, 1 oppure 2. Per ogni scelta, il resto $r = 20, 10$ oppure $0$ viene pagato con monete da 1 e 5 centesimi in $\lfloor r/5 \rfloor + 1$ modi, il che dà $5 + 3 + 1 = 9$.
:::

::: solution exr:gf-sum-of-squares
1. La derivata di $\frac{1}{1 - x}$ è $\frac{1}{(1 - x)^2}$ (Sezione 2), quindi $\sum n x^n = \frac{x}{(1 - x)^2}$. Per la regola $(A^k)' = k A^{k-1} A'$ con $A = \frac{1}{1 - x}$, la derivata di $\frac{1}{(1 - x)^2}$ è $\frac{2}{(1 - x)^3}$. La regola del prodotto dà
$$ \Bigl( \frac{x}{(1 - x)^2} \Bigr)' = \frac{1}{(1 - x)^2} + \frac{2x}{(1 - x)^3} = \frac{1 + x}{(1 - x)^3} , $$
e la moltiplicazione per $x$ dà la tesi.
2. Le somme parziali $1^2 + \dots + n^2$ hanno serie $\frac{x + x^2}{(1 - x)^4}$. Per l'@eq:gf-negative-powers con $k = 4$, il coefficiente di $x^n$ è $\binom{n + 2}{3} + \binom{n + 1}{3} = \frac{(n + 1) n}{6} \bigl( (n + 2) + (n - 1) \bigr) = \frac{n (n + 1)(2n + 1)}{6}$.
:::

::: solution exr:gf-egf-basics
1. $E(2x)$; $\sum n \frac{x^n}{n!} = \sum_{n \ge 1} \frac{x^n}{(n - 1)!} = x E(x)$; e $\sum (n + 1)! \frac{x^n}{n!} = \sum (n + 1) x^n = \frac{1}{(1 - x)^2}$.
2. Una parola è determinata dall'insieme $S$ delle posizioni delle lettere $a$ e da una parola su $\{b, c\}$ nelle altre posizioni. Su $S$ c'è una struttura se $\lvert S \rvert$ è pari e nessuna altrimenti, con serie $\sum_{m \text{ pari}} \frac{x^m}{m!} = \frac{E(x) + E(-x)}{2}$. Sul resto ci sono $2^m$ parole, con serie $E(2x)$. Per la @prop:gf-binomial-convolution e la @prop:gf-exp-add il prodotto è $\frac{E(3x) + E(x)}{2}$, quindi $w_n = \frac{3^n + 1}{2}$.
:::

::: solution exr:gf-partitions-compute
Il pacchetto `examples/D1/partitions` contiene entrambi i metodi: `ByParts` è l'@alg:partition-numbers e `Pentagonal` è la ricorrenza. Il suo test `TestAgree` verifica che concordino per $n \le 1000$ e che $p(1000) = 24061467864032622473692149727991$. La ricorrenza pentagonale usa circa $2\sqrt{2n/3}$ valori precedenti per ogni $n$, quindi esegue circa $n^{3/2}$ addizioni in totale, contro $n^2/2$ per l'@alg:partition-numbers. Quindi è il metodo più veloce per $n$ grandi.

1. Concordano. Per tutti gli $n \le 1000$, `ByParts` esegue circa $5 \cdot 10^5$ addizioni tra interi grandi e `Pentagonal` circa $3.5 \cdot 10^4$. I tempi di esecuzione seguono questi conteggi.
2. $p(405)$ sta in un intero a 64 bit con segno, mentre $p(406) > 2^{63} - 1$, quindi $n = 406$.
3. La verifica passa: $p(4) = 5$, $p(9) = 30$, $p(14) = 135$, e così via fino a $p(999)$.
4. Il ciclo dell'@alg:partition-numbers con $r_m = r_m + r_{m-k}$ per $m$ da $n$ a $k$ moltiplica per $1 + x^k$. Dà 444793 partizioni di 100 in parti distinte.
:::

::: solution exr:gf-catalan-lean
```lean
example (n : ℕ) : catalan n = n.centralBinom / (n + 1) :=
  catalan_eq_centralBinom_div n

example : catalan 4 = 14 := by
  rw [catalan_eq_centralBinom_div]
  decide

example (n : ℕ) : (n + 1) * catalan n = n.centralBinom :=
  succ_mul_catalan_eq_centralBinom n
```
Per la parte 2, $\binom{8}{4} = 70$ e $70 / 5 = 14$. Per la parte 3, l'ultimo teorema afferma che $n + 1$ divide $\binom{2n}{n}$ con quoziente `catalan n`. Quindi la divisione tra numeri naturali ha resto 0 e dà lo stesso risultato della divisione tra numeri razionali nell'@eq:gf-catalan-formula.
:::

::: solution exr:gf-catalan-binomial
Per $m \ge 1$,
$$ \binom{1/2}{m} = \frac{\frac12 \bigl( \frac12 - 1 \bigr) \cdots \bigl( \frac12 - m + 1 \bigr)}{m!} = \frac{(-1)^{m-1} \cdot 1 \cdot 3 \cdots (2m - 3)}{2^m \, m!} = \frac{(-1)^{m-1} (2m - 2)!}{2^{2m-1} \, m! \, (m - 1)!} , $$
poiché $1 \cdot 3 \cdots (2m - 3) = \frac{(2m - 2)!}{2 \cdot 4 \cdots (2m - 2)} = \frac{(2m - 2)!}{2^{m-1} (m - 1)!}$. Ponendo $m = n + 1$:
$$ -\frac12 \binom{1/2}{n+1} (-4)^{n+1} = -\frac12 \cdot \frac{(-1)^n (2n)!}{2^{2n+1} (n + 1)! \, n!} \cdot (-1)^{n+1} 2^{2n+2} = \frac{(2n)!}{(n + 1)! \, n!} . $$
I segni danno $(-1)^{2n+2} = 1$, e le potenze di 2 si cancellano.
:::

::: hint exr:gf-central-binomial
1. Il quoziente $\binom{2n+2}{n+1} / \binom{2n}{n}$ è $\frac{2(2n + 1)}{n + 1}$. Confronta i coefficienti di $x^n$ nei due membri.
2. La derivata è $-4B^2 + 2(1 - 4x) B B'$; usa la parte 1. Una serie con derivata 0 è il suo termine noto, qui 1. Poi dividi per $1 - 4x$.
3. Confronta i coefficienti di $x^n$ in $B(x)^2$ e in $\frac{1}{1 - 4x}$.
:::

::: hint exr:gf-motzkin
1. Un cammino non vuoto inizia con un passo piatto seguito da un cammino di lunghezza $n - 1$, oppure con un passo in alto. Nel secondo caso taglia al primo ritorno sull'asse, come nella dimostrazione della @prop:gf-dyck-count.
2. Dalla parte 1, $x^2 M^2 = (1 - x) M - 1$. Usalo per eliminare $x^4 M^2$ da $D^2$.
3. Deriva $D^2$ e moltiplica per $D$: $(1 - 2x - 3x^2) D' = -(1 + 3x) D$. Qui $d_0 = 1$, $d_1 = -1$ e $d_n = -2 M_{n-2}$ per $n \ge 2$. I valori sono $1, 1, 2, 4, 9, 21, 51$.
:::

::: hint exr:gf-glaisher-three
1. Semplifica i fattori $1 - x^k$ con $3 \mid k$, con un tetto $K$ alle parti come nella dimostrazione del @thm:odd-equals-distinct.
2. Ogni intero positivo è $m \cdot 3^j$ in un modo unico con $3 \nmid m$. Scrivi il numero di parti $m$ in base 3 e trasforma una cifra $e_j \in \{0, 1, 2\}$ in $e_j$ parti uguali a $m \cdot 3^j$.
3. Ce ne sono sette di ciascun tipo. Nessuna parte divisibile per 3: $5 + 1$, $4 + 2$, $4 + 1 + 1$, $2 + 2 + 2$, $2 + 2 + 1 + 1$, $2 + 1 + 1 + 1 + 1$, sei parti uguali a 1. Nessuna parte ripetuta tre volte: $6$, $5 + 1$, $4 + 2$, $4 + 1 + 1$, $3 + 3$, $3 + 2 + 1$, $2 + 2 + 1 + 1$.
:::

::: hint exr:gf-involutions
1. O $\sigma(n) = n$, oppure $\sigma$ scambia $n$ con uno degli altri $n - 1$ numeri.
2. Il coefficiente di $x^n/n!$ in $\hat{T}'$ è $t_{n+1}$, e in $(1 + x) \hat{T}$ è $t_n + n t_{n-1}$.
3. La derivata di $\sum \frac{x^{2k}}{2^k k!}$ è $x$ volte la stessa serie. L'equazione $G' = (1 + x) G$ determina ogni coefficiente di $G$ a partire da quelli precedenti, e $G$ e $\hat{T}$ hanno lo stesso termine noto 1.
4. Usa la @prop:gf-binomial-convolution. Il numero di modi per dividere $2k$ punti in $k$ coppie è $\frac{(2k)!}{2^k k!}$.
:::

::: hint exr:gf-sicherman
Un dado con facce $f_1, \dots, f_6$ ha serie $x^{f_1} + \dots + x^{f_6}$, e la coppia richiede il prodotto $x^2 (1 + x)^2 (1 + x + x^2)^2 (1 - x + x^2)^2$. Ogni dado ha il fattore $x$, poiché le sue facce sono positive, e il valore 6 in $x = 1$. I fattori $1 + x$, $1 + x + x^2$ e $1 - x + x^2$ assumono i valori 2, 3 e 1 in $x = 1$. Quindi ogni dado prende un $1 + x$ e un $1 + x + x^2$. Metti entrambi i fattori $1 - x + x^2$ su un dado: le facce sono $1, 2, 2, 3, 3, 4$ e $1, 3, 4, 5, 6, 8$.
:::

::: hint exr:gf-bell-egf
1. $B_n = \sum_k S(n, k)$, e solo $k \le n$ contribuisce al coefficiente di $x^n$.
2. $E' = E$, quindi la derivata di $\frac{(E - 1)^k}{k!}$ è $\frac{(E - 1)^{k-1}}{(k - 1)!} E$. Ciascun coefficiente della somma è una somma finita, quindi la somma può essere derivata termine per termine.
3. Confronta i coefficienti di $x^n/n!$ con la @prop:gf-binomial-convolution. I valori sono $1, 1, 2, 5, 15, 52, 203$. Per la dimostrazione di conteggio, sia $k$ il numero di elementi di $[n]$ che non sono nel blocco di $n + 1$.
:::

::: hint exr:gf-partition-radius
1. Ciascun fattore è una serie geometrica a termini positivi. Il prodotto delle $K$ serie è $\sum_m p_{\le K}(m) x^m$, e $p_{\le K}(n) = p(n)$.
2. $-\ln(1 - t) = \sum_{m \ge 1} \frac{t^m}{m} \le \sum_{m \ge 1} t^m$.
3. Prendi il logaritmo del prodotto nella parte 1, e usa $1 - x^k \ge 1 - x$.
4. Prendi la radice $n$-esima, fai tendere $n$ a $\infty$ e poi $x$ a 1. La formula di Cauchy-Hadamard (@thm:cauchy-hadamard) dà raggio almeno 1, e $p(n) \ge 1$ dà al più 1.
:::

::: hint exr:gf-pentagonal
1. Sviluppa $\prod_{k \le K} (1 - x^k)$: ogni termine sceglie un insieme di parti distinte, con segno $(-1)$ elevato al numero di parti.
2. Se l'applicazione sposta la parte più piccola, la nuova scala è lunga almeno $s$, quindi l'inversa la rimuove di nuovo. Controlla che i due casi $s \le \sigma$ e $s > \sigma$ si scambiano.
3. L'applicazione non è definita quando la scala contiene la parte più piccola e $s = \sigma$ oppure $s = \sigma + 1$. Con $j$ parti queste partizioni sono $(2j - 1) + \dots + j = \frac{j(3j - 1)}{2}$ e $2j + \dots + (j + 1) = \frac{j(3j + 1)}{2}$.
4. Il prodotto dei due membri è 1. Confronta i coefficienti di $x^n$ per $n \ge 1$.
:::
