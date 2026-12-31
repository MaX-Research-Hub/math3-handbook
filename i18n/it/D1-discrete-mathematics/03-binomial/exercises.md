---
title: Esercizi
source: content/D1-discrete-mathematics/03-binomial/exercises.md
source_hash: "18f8a860"
translator: agent
reviewed_by: ""
---

::: exercise exr:bin-evaluate-sums {level=1}
Calcola ogni somma senza sommare i termini uno per uno.

1. $\binom{9}{0} + \binom{9}{1} + \dots + \binom{9}{9}$.
2. $\binom{2}{2} + \binom{3}{2} + \dots + \binom{10}{2}$.
3. $\sum_{k=0}^{6} k \binom{6}{k}$.
4. $\sum_{k=0}^{5} 3^k \binom{5}{k}$.
5. $\binom{10}{0} - \binom{10}{1} + \binom{10}{2} - \binom{10}{3} + \binom{10}{4}$.
:::

::: exercise exr:bin-row-small {level=1}
1. Scrivi le righe da 0 a 8 del triangolo di Tartaglia.
2. Verifica sulla riga 8 la simmetria, la somma di riga $2^8$, la somma alternata 0 e l'@eq:bin-sum-squares.
3. Trova le due voci più grandi della riga 7 e la voce più grande della riga 8, e confronta con la @prop:bin-unimodal.
:::

::: exercise exr:bin-lucas-small {level=1}
1. Quali voci della riga 12 sono dispari? ($12 = 1100$ in binario.)
2. Calcola $\binom{20}{7}$ modulo 3 con il teorema di Lucas.
3. Calcola $\binom{30}{12}$ modulo 5 con il teorema di Lucas, e verifica con $\binom{30}{12} = 86\,493\,225$.
:::

::: exercise exr:bin-vandermonde-two-ways {level=2}
1. Dimostra l'identità di Vandermonde @eq:bin-vandermonde per via algebrica: sviluppa entrambi i membri di $(1 + x)^m (1 + x)^n = (1 + x)^{m+n}$ con la @prop:bin-expansion e confronta i coefficienti di $x^k$.
2. Dimostrala una terza volta con i cammini reticolari, come nell'@ex:bin-paths-midline: quale insieme contano entrambi i membri?
3. Usa l'identità per dimostrare che $\sum_{j} \binom{m}{j}\binom{n}{j} = \binom{m+n}{m}$.
:::

::: exercise exr:bin-sum-squares {level=2}
1. Dimostra l'@eq:bin-sum-squares, $\sum_{j=0}^{n} \binom{n}{j}^2 = \binom{2n}{n}$, con i cammini reticolari: ordina i cammini da $(0, 0)$ a $(n, n)$ secondo il punto in cui attraversano la retta $x + y = n$.
2. Dimostra che $\sum_{j} j \binom{n}{j}^2 = \frac{n}{2}\binom{2n}{n}$. (Suggerimento: usa la simmetria $j \mapsto n - j$.)
:::

::: exercise exr:bin-absorption {level=2}
1. Dimostra che $\frac{1}{k+1}\binom{n}{k} = \frac{1}{n+1}\binom{n+1}{k+1}$ per $0 \le k \le n$.
2. Deduci che $\sum_{k=0}^{n} \frac{1}{k+1}\binom{n}{k} = \frac{2^{n+1} - 1}{n+1}$.
3. Dimostra di nuovo il risultato della parte 2 integrando l'@eq:bin-expansion da 0 a 1.
:::

::: exercise exr:bin-hockey-algebra {level=2}
1. Dimostra il @thm:hockey-stick per induzione su $n$, usando la regola di Tartaglia.
2. Dimostra il secondo mazza da hockey, $\sum_{j=0}^{k} \binom{n + j}{j} = \binom{n + k + 1}{k}$, a partire dal primo e dalla simmetria. Dove si trova nel triangolo di Tartaglia?
3. Usa la mazza da hockey per calcolare $\sum_{j=1}^{n} j(j+1)(j+2)$.
:::

::: exercise exr:bin-even-subsets {level=2}
1. Dimostra che $\binom{n}{0} + \binom{n}{2} + \binom{n}{4} + \dots = 2^{n-1}$ per $n \ge 1$, con una biiezione tra i sottoinsiemi di dimensione pari di $[n]$ e tutti i sottoinsiemi di $[n - 1]$.
2. Sia $n \ge 1$. Poni $x = i$, un numero con $i^2 = -1$, nell'@eq:bin-expansion, e calcola $\binom{n}{0} - \binom{n}{2} + \binom{n}{4} - \dots$ per $n = 4$ e $n = 8$.
:::

::: exercise exr:bin-chains {level=2}
Una catena massimale di sottoinsiemi di $[n]$ è una successione $\varnothing = S_0 \subset S_1 \subset \dots \subset S_n = [n]$ con $\lvert S_i \rvert = i$. Nella @fig:subset-layers è un cammino lungo gli archi dall'angolo in basso all'angolo in alto.

1. Dimostra che $[n]$ ha $n!$ catene massimali.
2. Sia $S$ un sottoinsieme di dimensione $k$ di $[n]$. Dimostra che esattamente $k!\,(n-k)!$ catene massimali passano per $S$.
3. Deduci di nuovo l'@eq:bin-factorial-formula, contando in due modi le coppie (catena massimale, sottoinsieme di dimensione $k$ su di essa).
:::

::: exercise exr:bin-catalan-paths {level=2}
1. Disegna i cinque cammini reticolari da $(0, 0)$ a $(3, 3)$ che non salgono mai sopra la diagonale, e verifica il @cor:bin-paths-below per $m = n = 3$.
2. Conta i cammini da $(0, 0)$ a $(5, 3)$ che non salgono mai sopra la diagonale.
3. Dimostra che $\frac{1}{n+1}\binom{2n}{n} = \binom{2n}{n} - \binom{2n}{n+1}$, e che quindi i numeri di Catalan sono interi.
:::

::: exercise exr:bin-odd-entries {level=2}
1. Usa il teorema di Lucas per $p = 2$ per elencare i valori di $k$ per cui $\binom{13}{k}$ è dispari.
2. Dimostra che tutte le voci della riga $n$ sono dispari esattamente quando $n = 2^j - 1$ per qualche $j \ge 0$.
3. Dimostra che le righe da 0 a $2^j - 1$ contengono complessivamente $3^j$ voci dispari. Quale frazione di tutte le voci di queste righe è dispari, e che cosa succede a questa frazione al crescere di $j$?
:::

::: exercise exr:bin-pascal-image {level=2 compute=true}
Scrivi un programma che stampi le righe da 0 a $N - 1$ del triangolo di Tartaglia modulo $p$. Usa un segno scuro per una voce non divisibile per $p$ e un segno chiaro per una voce divisibile per $p$. Usa solo addizioni modulo $p$, come fa `PascalMod` in `examples/D1/binomial`.

1. Disegna il triangolo per $p = 2$ e $N = 64$, e confronta con la @fig:sierpinski-pascal.
2. Disegnalo per $p = 3$ e $N = 81$. Descrivi il disegno e spiegalo con il teorema di Lucas.
3. Conta le voci non divisibili per 3 nelle righe da 0 a $3^j - 1$ per $j = 1, 2, 3, 4$. Indovina una formula e dimostrala.
:::

::: exercise exr:bin-lean {level=2 lean=true}
In Lean con Mathlib, `Nat.choose n k` è $\binom{n}{k}$ e `Nat.centralBinom n` è $\binom{2n}{n}$. Il teorema `Nat.add_choose_eq` afferma che `(m + n).choose k = ∑ ij ∈ Finset.antidiagonal k, m.choose ij.1 * n.choose ij.2`. Qui la somma è estesa alle coppie `(i, j)` con `i + j = k`. Il teorema `Nat.four_pow_le_two_mul_self_mul_centralBinom` afferma che `4 ^ n ≤ 2 * n * n.centralBinom` per `0 < n`.

1. Enuncia il @thm:vandermonde in Lean con la somma sull'antidiagonale, e dimostralo.
2. Enuncia la disuguaglianza $4^n \le 2n \binom{2n}{n}$ per $n > 0$ con `(2 * n).choose n`, e dimostrala. (Il lemma `Nat.centralBinom_eq_two_mul_choose` afferma che `n.centralBinom = (2 * n).choose n`.)
3. La disuguaglianza della parte 2 è più forte o più debole della stima dal basso della @prop:central-binomial-bounds?
:::

::: lean exr:bin-lean
:::

::: exercise exr:bin-ballot {level=3 source=feller1968}
Sia $a \ge b \ge 0$. In questo esercizio $A$ non deve mai essere in svantaggio, ma può essere in parità con $B$.

1. Dimostra che gli ordini di scrutinio in cui $A$ non è mai in svantaggio sono i cammini reticolari da $(0, 0)$ a $(a, b)$ che non toccano mai la retta $y = x + 1$.
2. Usa il principio di riflessione per dimostrare che esistono $\frac{a - b + 1}{a + 1}\binom{a + b}{a}$ di questi ordini.
3. Dimostra che gli ordini in cui $A$ è sempre in vantaggio dopo ogni voto corrispondono agli ordini in cui $A$ non è mai in svantaggio con $a - 1$ voti e $b$ voti. Usa questo fatto per dimostrare di nuovo il @thm:ballot a partire dalla parte 2.
4. Nell'elezione dell'inizio della Sezione 5, 6 voti contro 4, calcola la probabilità che $A$ non sia mai in svantaggio.
:::

::: exercise exr:bin-central-sharp {level=3}
Sia $P_n = \prod_{k=1}^{n} \frac{2k - 1}{2k}$, così che $\binom{2n}{n} = 4^n P_n$ per l'@eq:bin-central-product.

1. Usa $(2k - 1)(2k + 1) < (2k)^2$ per dimostrare che $P_n^2 < \prod_{k=1}^{n} \frac{2k-1}{2k+1} = \frac{1}{2n+1}$.
2. Usa $(2k - 2)\,2k < (2k - 1)^2$ per $k \ge 2$ per dimostrare che $P_n^2 \ge \frac{1}{4n}$ per $n \ge 1$.
3. Concludi che $\frac{4^n}{2\sqrt{n}} \le \binom{2n}{n} \le \frac{4^n}{\sqrt{2n + 1}}$ per $n \ge 1$, e verifica per $n = 10$.
4. Dimostra che la probabilità di ottenere esattamente $n$ teste in $2n$ lanci di una moneta equilibrata tende a 0 al crescere di $n$, ma più lentamente di $1/n^{0.6}$.
:::

::: exercise exr:bin-primes-product {level=3}
Per $x \ge 1$ sia $\Pi(x)$ il prodotto di tutti i primi $p \le x$, con $\Pi(1) = 1$.

1. Dimostra che il prodotto dei primi $p$ con $m + 1 < p \le 2m + 1$ divide $\binom{2m+1}{m}$.
2. Dimostra che $\binom{2m+1}{m} \le 4^m$. (Suggerimento: il coefficiente compare due volte nella riga $2m + 1$.)
3. Dimostra per induzione forte su $x$ che $\Pi(x) < 4^x$ per ogni intero $x \ge 1$. (Suggerimento: per $x = 2m + 1$ dispari separa i primi fino a $m + 1$ dagli altri; per $x \ge 4$ pari osserva che $x$ non è primo.)
4. Deduci che ci sono meno di $2x/\log_2 (x/2)$ primi $p$ con $x/2 < p \le x$, per $x \ge 4$.
:::

::: exercise exr:bin-lucas {level=4 source=lucas1878}
Questo esercizio dimostra il @thm:lucas. Sia $p$ un primo e siano $n$ e $k$ con cifre in base $p$ uguali a $n_0, \dots, n_r$ e $k_0, \dots, k_r$.

1. Usa la @prop:bin-prime-row per dimostrare che
$$ (1 + x)^n \equiv \prod_{i=0}^{r} \bigl(1 + x^{p^i}\bigr)^{n_i} \pmod{p} . $$
2. Sviluppa ogni fattore del prodotto con la @prop:bin-expansion. Dimostra che ogni termine del prodotto sviluppato ha la forma $\prod_i \binom{n_i}{c_i} x^{c_i p^i}$, con $0 \le c_i \le n_i$ per ogni $i$.
3. Dimostra che due scelte diverse di $(c_0, \dots, c_r)$ danno potenze diverse di $x$. (Suggerimento: ogni $c_i \le n_i \le p - 1$, quindi $\sum_i c_i p^i$ è un numero scritto in base $p$, e le cifre in base $p$ sono uniche.)
4. Confronta i coefficienti di $x^k$ in entrambi i membri e dimostra il teorema. Che cosa succede quando qualche $k_i > n_i$?
5. Usa il teorema per dimostrare che $\binom{pn}{pk} \equiv \binom{n}{k} \pmod{p}$ per tutti gli $n, k \ge 0$.
:::

## Parliamone

- Scegli un'identità di questo capitolo che hai dimostrato sia per conteggio sia per via algebrica. Quale dimostrazione mostreresti a un amico che dubita dell'identità, e perché?
- La disuguaglianza $\binom{2n}{n} \le 4^n$ scarta tutte le voci della riga $2n$ tranne una, eppure dà la base 4 giusta. Discuti perché una disuguaglianza così grossolana possa essere così utile.
- Un giornale riporta che il vincitore di un'elezione è stato in vantaggio durante tutto lo scrutinio. Con il teorema del ballottaggio, discuti quando questo è sorprendente e quando non lo è.
- Osserva la @fig:sierpinski-pascal e il triangolo modulo 3 dell'@exr:bin-pascal-image. Che cosa ti aspetti per $p = 5$? Giustifica la tua ipotesi con il teorema di Lucas, poi verificala.
- Il triangolo di Tartaglia è più antico di Pascal. Scopri tutto ciò che puoi sulla sua storia in Cina, India, Persia e Europa, e confronta con le note.
