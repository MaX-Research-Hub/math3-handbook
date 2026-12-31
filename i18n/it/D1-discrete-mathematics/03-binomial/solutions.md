---
title: Soluzioni
source: content/D1-discrete-mathematics/03-binomial/solutions.md
source_hash: "8c86ce58"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:bin-meanings
1. I sottoinsiemi di 2 elementi di $\{1, \dots, 5\}$ privi di 5 sono i sottoinsiemi di 2 elementi di $\{1, \dots, 4\}$, e ce ne sono $\binom{4}{2} = 6$. Quelli con 5 sono $\{x, 5\}$ con $x \in \{1, \dots, 4\}$, e ce ne sono $\binom{4}{1} = 4$. Quindi $\binom{5}{2} = 4 + 6 = 10$.
2. $\binom{10}{0} + \binom{10}{1} + \binom{10}{2} = 1 + 10 + 45 = 56$.
3. $\binom{6}{2} = 15$ è il numero di sottoinsiemi di 2 elementi di $[6]$, il numero di cammini reticolari da $(0, 0)$ a $(2, 4)$ e il coefficiente di $x^2$ in $(1 + x)^6$.
:::

::: answer chk:bin-counting
1. Per il @thm:hockey-stick con $k = 3$ e $n = 6$, la somma è $\binom{7}{4} = 35$. Sommando, $1 + 4 + 10 + 20 = 35$.
2. $\binom{9}{3} = 84$. In base al numero $j$ di tè: $\binom{4}{3} + \binom{5}{1}\binom{4}{2} + \binom{5}{2}\binom{4}{1} + \binom{5}{3} = 4 + 30 + 40 + 10 = 84$.
3. $\binom{12}{3} = 220$.
:::

::: answer chk:bin-algebra
1. $2^7 = 128$, poi $0$, poi $7 \cdot 2^6 = 448$.
2. Direttamente, $1 - 8 + 28 - 56 = -35$. Per la @prop:bin-partial-alternating con $n = 8$ e $m = 3$, la somma è $(-1)^3 \binom{7}{3} = -35$.
3. Dice che $11^n = \sum_k \binom{n}{k} 10^k$. Per $n = 4$ le voci $1, 4, 6, 4, 1$ sono cifre, e $11^4 = 14641$. La riga 5 contiene 10, che non è una cifra, quindi i riporti mescolano le posizioni: $11^5 = 161051$.
:::

::: answer chk:bin-central
1. Per $n = 4$: $256/9 \approx 28.4 \le 70 \le 256$.
2. Il rapporto $\binom{9}{k+1}/\binom{9}{k} = (9 - k)/(k + 1)$ è maggiore di 1 per $k < 4$ ed è uguale a 1 per $k = 4$. Quindi le voci massime sono $\binom{9}{4} = \binom{9}{5} = 126$.
3. $\binom{8}{4} = 4^4 \cdot \frac12 \cdot \frac34 \cdot \frac56 \cdot \frac78 = 256 \cdot \frac{105}{384} = 70$.
:::

::: answer chk:bin-paths
1. Per l'@eq:bin-paths-count, $\binom{3 + 3}{3} = 20$.
2. Qui $t = 2$, quindi $\sigma(3, 0) = (0 - 2, 3 + 2) = (-2, 5)$.
3. $\frac{5 - 3}{5 + 3}\binom{8}{5} = \frac{2}{8} \cdot 56 = 14$.
:::

::: answer chk:bin-mod-p
1. L'ultima cifra binaria di 37 è 1, e quella di 100 è 0. Quindi per il teorema di Lucas con $p = 2$, $\binom{100}{37}$ è pari.
2. $31 = 11111$ in binario, quindi la riga 31 ha $2^5 = 32$ voci dispari: tutte. $32 = 100000$, quindi la riga 32 ha $2^1 = 2$ voci dispari, ai suoi estremi.
3. $14 = 112_3$ e $5 = 012_3$, quindi $\binom{14}{5} \equiv \binom{1}{0}\binom{1}{1}\binom{2}{2} = 1 \pmod{3}$. Infatti $\binom{14}{5} = 2002 = 3 \cdot 667 + 1$.
:::

## Esercizi

::: solution exr:bin-evaluate-sums
1. $2^9 = 512$ per il @cor:bin-row-sum.
2. $\binom{11}{3} = 165$ per il @thm:hockey-stick.
3. $6 \cdot 2^5 = 192$ per l'@eq:bin-first-moment.
4. $(1 + 3)^5 = 1024$ per la @prop:bin-expansion con $x = 3$.
5. $(-1)^4\binom{9}{4} = 126$ per la @prop:bin-partial-alternating. Verifica: $1 - 10 + 45 - 120 + 210 = 126$.
:::

::: solution exr:bin-row-small
1. Le righe sono $1$; $1, 1$; $1, 2, 1$; $1, 3, 3, 1$; $1, 4, 6, 4, 1$; $1, 5, 10, 10, 5, 1$; $1, 6, 15, 20, 15, 6, 1$; $1, 7, 21, 35, 35, 21, 7, 1$; $1, 8, 28, 56, 70, 56, 28, 8, 1$.
2. La riga 8 si legge allo stesso modo da entrambe le estremità. La sua somma è $2 (1 + 8 + 28 + 56) + 70 = 256$. La sua somma alternata è $2 (1 - 8 + 28 - 56) + 70 = 0$. La somma dei quadrati della riga 4 è $1 + 16 + 36 + 16 + 1 = 70 = \binom{8}{4}$.
3. La riga 7 ha le due voci massime $\binom{7}{3} = \binom{7}{4} = 35$, in $k = 3 = (7 - 1)/2$ e $k = 4$. La riga 8 ha l'unica voce massima $\binom{8}{4} = 70$, al centro.
:::

::: solution exr:bin-lucas-small
1. $\binom{12}{k}$ è dispari esattamente quando le cifre 1 binarie di $k$ si trovano nelle posizioni delle cifre 1 di $1100$, quindi $k \in \{0, 4, 8, 12\}$. Le voci sono $1, 495, 495, 1$.
2. $20 = 202_3$ e $7 = 021_3$. La cifra centrale di 7 è 2 e quella di 20 è 0, quindi $\binom{20}{7} \equiv 0 \pmod{3}$.
3. $30 = 110_5$ e $12 = 022_5$. La cifra centrale di 12 è 2, maggiore della cifra 1 di 30, quindi $\binom{30}{12} \equiv 0 \pmod{5}$. Infatti $86\,493\,225$ termina con 5.
:::

::: solution exr:bin-vandermonde-two-ways
1. Per la @prop:bin-expansion, $(1+x)^m (1+x)^n = \bigl(\sum_i \binom{m}{i} x^i\bigr)\bigl(\sum_l \binom{n}{l} x^l\bigr)$. Il coefficiente di $x^k$ in questo prodotto raccoglie le coppie $(i, l)$ con $i + l = k$, quindi è $\sum_j \binom{m}{j}\binom{n}{k-j}$. Il coefficiente di $x^k$ in $(1 + x)^{m+n}$ è $\binom{m+n}{k}$. Due polinomi uguali hanno coefficienti uguali.
2. Entrambi i membri contano i cammini reticolari da $(0, 0)$ a $(k, m + n - k)$. Ciascun cammino attraversa la retta $x + y = m$ in un punto $(j, m - j)$, dopo $m$ passi. Vi arriva in $\binom{m}{j}$ modi e poi compie altri $n$ passi, $k - j$ dei quali in direzione E, in $\binom{n}{k-j}$ modi. Il numero totale di cammini è $\binom{m+n}{k}$.
3. Per simmetria $\binom{n}{j} = \binom{n}{n-j}$, quindi la somma è $\sum_j \binom{m}{j}\binom{n}{n-j} = \binom{m+n}{n} = \binom{m+n}{m}$ per il @thm:vandermonde con $k = n$.
:::

::: solution exr:bin-sum-squares
1. Ciascun cammino da $(0, 0)$ a $(n, n)$ incontra la retta $x + y = n$ in un punto $(j, n - j)$, dopo $n$ passi. Ci sono $\binom{n}{j}$ cammini da $(0, 0)$ a $(j, n - j)$, e $\binom{n}{n - j} = \binom{n}{j}$ cammini da lì a $(n, n)$. Quindi $\binom{2n}{n} = \sum_j \binom{n}{j}^2$.
2. Sia $S = \sum_j j \binom{n}{j}^2$. Sostituisci $j$ con $n - j$: per simmetria $S = \sum_j (n - j)\binom{n}{j}^2$. Somma le due espressioni: $2S = n \sum_j \binom{n}{j}^2 = n \binom{2n}{n}$.
:::

::: solution exr:bin-absorption
1. $\frac{1}{k+1}\binom{n}{k} = \frac{n!}{(k+1)!\,(n-k)!} = \frac{1}{n+1} \cdot \frac{(n+1)!}{(k+1)!\,(n-k)!} = \frac{1}{n+1}\binom{n+1}{k+1}$.
2. Somma la parte 1 rispetto a $k$: $\frac{1}{n+1}\sum_{k=0}^{n}\binom{n+1}{k+1} = \frac{1}{n+1}\bigl(2^{n+1} - \binom{n+1}{0}\bigr) = \frac{2^{n+1} - 1}{n+1}$.
3. $\int_0^1 (1+x)^n \, dx = \frac{2^{n+1} - 1}{n + 1}$, e $\int_0^1 \sum_k \binom{n}{k} x^k \, dx = \sum_k \binom{n}{k}\frac{1}{k+1}$.
:::

::: solution exr:bin-hockey-algebra
1. Per $n = k$ entrambi i membri valgono 1. Se l'identità vale per $n$, allora $\sum_{j=k}^{n+1}\binom{j}{k} = \binom{n+1}{k+1} + \binom{n+1}{k} = \binom{n+2}{k+1}$ per la regola di Tartaglia.
2. Per simmetria $\binom{n+j}{j} = \binom{n+j}{n}$, quindi la somma è $\sum_{i=n}^{n+k}\binom{i}{n} = \binom{n+k+1}{n+1} = \binom{n+k+1}{k}$, per il primo mazza da hockey e per simmetria. Nel triangolo la somma scorre lungo l'altra diagonale, da $\binom{n}{0}$ sul bordo sinistro, e termina sopra e a destra di $\binom{n+k+1}{k}$; è l'immagine speculare del primo bastone.
3. $j(j+1)(j+2) = 6\binom{j+2}{3}$, quindi la somma è $6\sum_{i=3}^{n+2}\binom{i}{3} = 6\binom{n+3}{4} = \frac{n(n+1)(n+2)(n+3)}{4}$.
:::

::: solution exr:bin-even-subsets
1. Manda un sottoinsieme pari $S$ di $[n]$ nel sottoinsieme $S \setminus \{n\}$, un sottoinsieme di $[n-1]$. L'inversa manda $T \subseteq [n-1]$ in $T$ se $\lvert T \rvert$ è pari e in $T \cup \{n\}$ se è dispari. Quindi ci sono $2^{n-1}$ sottoinsiemi pari, e il loro numero è $\sum_j \binom{n}{2j}$.
2. Poiché $i^{2j} = (-1)^j$ e $i^{2j+1} = (-1)^j i$, la parte reale di $(1 + i)^n = \sum_k \binom{n}{k} i^k$ è $\binom{n}{0} - \binom{n}{2} + \binom{n}{4} - \dots$. Ora $(1+i)^2 = 2i$, quindi $(1+i)^4 = -4$ e $(1+i)^8 = 16$. Verifica: $1 - 6 + 1 = -4$ e $1 - 28 + 70 - 28 + 1 = 16$.
:::

::: solution exr:bin-chains
1. Una catena massimale aggiunge un elemento a ogni passo. Il primo passo ha $n$ scelte, il successivo $n - 1$, e così via, quindi ci sono $n!$ catene per la regola del prodotto. La catena corrisponde alla permutazione che elenca gli elementi nell'ordine in cui vengono aggiunti.
2. Una catena che passa per $S$ aggiunge prima i $k$ elementi di $S$, in uno dei $k!$ ordini possibili, e poi gli altri $n - k$ elementi, in uno dei $(n-k)!$ ordini possibili.
3. Ciascuna delle $n!$ catene contiene esattamente un sottoinsieme di $k$ elementi. Ciascuno dei $\binom{n}{k}$ sottoinsiemi di $k$ elementi si trova su $k!\,(n-k)!$ catene. Quindi $n! = \binom{n}{k}\,k!\,(n-k)!$.
:::

::: solution exr:bin-catalan-paths
1. Le parole sono EEENNN, EENENN, EENNEN, ENEENN e ENENEN. Il @cor:bin-paths-below dà $\frac{1}{4}\binom{6}{3} = 5$.
2. $\frac{5 - 3 + 1}{6}\binom{8}{3} = \frac{3}{6} \cdot 56 = 28$.
3. $\binom{2n}{n+1} = \frac{n}{n+1}\binom{2n}{n}$ per la @prop:bin-unimodal con $k = n$, quindi $\binom{2n}{n} - \binom{2n}{n+1} = \frac{1}{n+1}\binom{2n}{n}$. Una differenza di interi è un intero.
:::

::: solution exr:bin-odd-entries
1. $13 = 1101$ in binario, quindi $k$ può usare le posizioni di valore 8, 4 e 1: $k \in \{0, 1, 4, 5, 8, 9, 12, 13\}$, otto valori, $2^3$.
2. Per il @cor:bin-odd-entries, tutte le $n + 1$ voci sono dispari esattamente quando $2^{s(n)} = n + 1$. Sia $n \ge 1$ con $b$ cifre binarie, in modo che $2^{b-1} \le n < 2^b$ e $s(n) \le b$. Se $2^{s(n)} = n + 1 > 2^{b-1}$, allora $s(n) = b$: tutte le cifre sono 1, e $n = 2^b - 1$. Viceversa $n = 2^b - 1$ ha $s(n) = b$ e $2^b = n + 1$. Anche il caso $n = 0 = 2^0 - 1$ è vero.
3. Per induzione su $j$, con la parte 3 della @prop:pascal-mod-2: le righe da $2^j$ a $2^{j+1} - 1$ contengono due copie delle righe da 0 a $2^j - 1$, quindi il conteggio triplica da $3^j$ a $3^{j+1}$. Queste righe contengono in totale $2^j(2^j + 1)/2$ voci, quindi la quota di voci dispari è $2 \cdot 3^j / (2^j (2^j + 1))$, che è minore di $2 (3/4)^j$ e tende a 0.
:::

::: solution exr:bin-pascal-image
La funzione `Art` di `examples/D1/binomial` stampa il triangolo con `#` e `.`, e il suo test stampa le righe da 0 a 7 modulo 2.

1. L'immagine per $p = 2$ è la @fig:sierpinski-pascal.
2. Per $p = 3$, le righe da 0 a 8 contengono sei copie delle righe da 0 a 2 su tre livelli: una copia in alto, due sotto di essa, tre in fondo, con triangoli vuoti in mezzo. Le righe da 0 a 26 contengono sei copie delle righe da 0 a 8 con lo stesso schema, e così via. Per il teorema di Lucas, $\binom{n}{k} \not\equiv 0$ esattamente quando ogni cifra di $k$ in base 3 è minore o uguale alla corrispondente cifra di $n$. Le righe $3^j a + r$ con $a \in \{0, 1, 2\}$ e $r < 3^j$ ricevono il fattore $\binom{a}{b}$ per la cifra principale, quindi ripetono le prime $3^j$ righe $a + 1$ volte.
3. I conteggi sono 6, 36, 216, 1296, quindi la formula è $6^j$. Dimostrazione: per il teorema di Lucas, le coppie $(n, k)$ con $n < 3^j$ e $\binom{n}{k} \not\equiv 0$ sono quelle le cui cifre soddisfano $k_i \le n_i$ in ciascuna delle $j$ posizioni. Ciascuna posizione ha $1 + 2 + 3 = 6$ coppie $(n_i, k_i)$ con $k_i \le n_i \le 2$, e le posizioni sono indipendenti, quindi ci sono $6^j$ coppie di questo tipo.
:::

::: solution exr:bin-lean
```lean
import Mathlib

open Finset

theorem vandermonde (m n k : ℕ) :
    (m + n).choose k = ∑ ij ∈ antidiagonal k, m.choose ij.1 * n.choose ij.2 :=
  Nat.add_choose_eq m n k

theorem four_pow_le (n : ℕ) (hn : 0 < n) : 4 ^ n ≤ 2 * n * (2 * n).choose n := by
  rw [← Nat.centralBinom_eq_two_mul_choose]
  exact Nat.four_pow_le_two_mul_self_mul_centralBinom n hn
```
3. La stima della parte 2 dice che $\binom{2n}{n} \ge 4^n/(2n)$. Poiché $2n < 2n + 1$, è più forte di $4^n/(2n + 1)$. La stima dell'@exr:bin-central-sharp è ancora più forte.
:::

::: solution exr:bin-ballot
1. Dopo $i$ voti il cammino si trova in $(x, y)$, con $x$ voti per $A$ e $y$ per $B$. $A$ non è mai in svantaggio quando $y \le x$ in ogni punto, cioè $y < x + 1$, e poiché le coordinate sono intere questo significa che nessun punto si trova su $y = x + 1$ o sopra. Un cammino che va sopra la retta deve toccarla, poiché $y - x$ varia di 1 a ogni passo.
2. I punti $(0, 0)$ e $(a, b)$ stanno sotto $y = x + 1$, poiché $b \le a$. L'immagine speculare di $(0, 0)$ è $(-1, 1)$. Per il @thm:reflection-principle e l'@eq:bin-paths-count i cammini che toccano la retta sono $\binom{a+b}{a+1}$, quindi i cammini buoni sono $\binom{a+b}{a} - \binom{a+b}{a+1} = \bigl(1 - \frac{b}{a+1}\bigr)\binom{a+b}{a} = \frac{a - b + 1}{a+1}\binom{a+b}{a}$.
3. Un ordine in cui $A$ è strettamente in vantaggio inizia con un voto per $A$. Rimuovilo. Dopo altri $i$ voti $A$ aveva $x + 1 > y$ voti nel conteggio originale, dove $x$ e $y$ sono i voti nel nuovo conteggio; cioè $x \ge y$. Quindi il resto è un ordine di $a - 1$ e $b$ voti in cui $A$ non è mai in svantaggio, e l'applicazione è una biiezione. Per la parte 2 con $a - 1 \ge b$, il numero è $\frac{a - b}{a}\binom{a+b-1}{a-1} = \frac{a - b}{a} \cdot \frac{a}{a+b}\binom{a+b}{a} = \frac{a-b}{a+b}\binom{a+b}{a}$.
4. $\frac{6 - 4 + 1}{7} = \frac{3}{7}$, quindi 90 dei 210 ordini.
:::

::: solution exr:bin-central-sharp
1. $P_n^2 = \prod_k \frac{(2k-1)^2}{(2k)^2} < \prod_k \frac{(2k-1)^2}{(2k-1)(2k+1)} = \prod_k \frac{2k-1}{2k+1} = \frac{1}{3} \cdot \frac{3}{5} \cdots \frac{2n-1}{2n+1} = \frac{1}{2n+1}$.
2. $P_n^2 = \frac14 \prod_{k=2}^{n} \frac{(2k-1)^2}{(2k)^2} \ge \frac14 \prod_{k=2}^{n} \frac{(2k-2)\,2k}{(2k)^2} = \frac14 \prod_{k=2}^{n} \frac{2k-2}{2k} = \frac14 \cdot \frac{2}{2n} = \frac{1}{4n}$, dove il prodotto si cancella a catena. Per $n = 1$ vale l'uguaglianza.
3. Prendi le radici quadrate e moltiplica per $4^n$. Per $n = 10$: $165\,794 \le 184\,756 \le 228\,818$.
4. La probabilità è $P_n \le 1/\sqrt{2n+1}$, che tende a 0. Inoltre $P_n \ge 1/(2\sqrt{n})$, e $\frac{1/(2\sqrt{n})}{1/n^{0.6}} = n^{0.1}/2$ cresce senza limite, quindi da un certo punto in poi $P_n$ è maggiore di $1/n^{0.6}$.
:::

::: solution exr:bin-primes-product
1. Ciascun primo $p$ con $m + 1 < p \le 2m + 1$ divide $(2m+1)!$ ma nessuno dei fattori di $m!$ o $(m+1)!$, quindi come nella Sezione 4 divide $\binom{2m+1}{m} = \frac{(2m+1)!}{m!\,(m+1)!}$. Allora il prodotto di questi primi distinti lo divide a sua volta (F1, Capitolo 9).
2. $\binom{2m+1}{m} = \binom{2m+1}{m+1}$, ed entrambi sono termini della riga $2m + 1$, la cui somma è $2^{2m+1}$. Quindi $2\binom{2m+1}{m} \le 2^{2m+1}$.
3. Per $x = 1$ e $x = 2$: $1 < 4$ e $2 < 16$. Per $x \ge 4$ pari, $x$ non è primo, quindi $\Pi(x) = \Pi(x - 1) < 4^{x-1} < 4^x$. Per $x = 2m + 1 \ge 3$ dispari, i primi fino a $x$ sono quelli fino a $m + 1$ e quelli in $(m + 1, 2m + 1]$. Quindi $\Pi(x) \le \Pi(m+1)\binom{2m+1}{m} < 4^{m+1} \cdot 4^m = 4^x$, per l'ipotesi induttiva con $m + 1 < x$.
4. Sia $N$ il numero di primi in $(x/2, x]$. Ciascuno è maggiore di $x/2$, e il loro prodotto è al più $\Pi(x) < 4^x$. Quindi $(x/2)^N < 4^x$, cioè $N \log_2(x/2) < 2x$.
:::

::: solution exr:bin-lucas
1. Scrivi $n = \sum_i n_i p^i$. Allora $(1 + x)^n = \prod_i \bigl((1+x)^{p^i}\bigr)^{n_i}$, e per la @prop:bin-prime-row ciascun $(1+x)^{p^i}$ è congruo a $1 + x^{p^i}$. I prodotti preservano le congruenze.
2. Per la @prop:bin-expansion, $(1 + x^{p^i})^{n_i} = \sum_{c_i=0}^{n_i}\binom{n_i}{c_i} x^{c_i p^i}$. Moltiplicando il prodotto rispetto a $i$ si sceglie un termine $c_i$ da ciascun fattore, e ottieni $\prod_i \binom{n_i}{c_i} x^{c_i p^i}$.
3. Il termine di $(c_0, \dots, c_r)$ è un multiplo di $x^e$ con $e = \sum_i c_i p^i$. Poiché $0 \le c_i \le p - 1$, le $c_i$ sono le cifre di $e$ in base $p$. Due numeri con cifre diverse in base $p$ sono distinti, per l'unicità della rappresentazione in base $p$.
4. Per la parte 3, il coefficiente di $x^k$ a destra deriva da al più una scelta, quella con $c_i = k_i$ per ogni $i$. Questa scelta esiste quando $k_i \le n_i$ per ogni $i$, e il suo coefficiente è $\prod_i \binom{n_i}{k_i}$. A sinistra il coefficiente è $\binom{n}{k}$, quindi i due sono congrui modulo $p$. Se qualche $k_i > n_i$, nessun termine dà $x^k$, quindi $\binom{n}{k} \equiv 0$; questo è coerente con la formula, poiché $\binom{n_i}{k_i} = 0$.
5. Le cifre di $pn$ in base $p$ sono 0 seguite dalle cifre di $n$, e lo stesso vale per $pk$. Il teorema di Lucas dà $\binom{pn}{pk} \equiv \binom{0}{0}\prod_i\binom{n_i}{k_i} \equiv \binom{n}{k} \pmod{p}$.
:::
