---
title: Soluzioni
source: content/F1-proofs/07-induction/solutions.md
source_hash: "225af490"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:ind-principle
1. $S$ è l'insieme dei $n \in \mathbb{N}$ per cui $P(n)$ è vero. La proprietà 4 della @def:natural-numbers, l'assioma di induzione, mostra che $S = \mathbb{N}$.
2. Caso base: $3^0 = 1 \geq 1$. Passo: se $3^k \geq 2k + 1$, allora $3^{k+1} = 3 \cdot 3^k \geq 6k + 3 \geq 2k + 3 = 2(k + 1) + 1$.
3. Per ogni $n \geq 5$, per il @cor:ind-start-at-m. Non dimostra nulla riguardo a $P(0), \dots, P(4)$.
:::

::: answer chk:ind-proofs
1. Con $r = 3$ e $n = 6$: $(3^7 - 1)/2 = 2186 / 2 = 1093$.
2. Caso base: $2 = 1 \cdot 2$. Passo: $k(k + 1) + 2(k + 1) = (k + 1)(k + 2)$. Senza induzione: $2 + 4 + \dots + 2n = 2(1 + 2 + \dots + n) = n(n + 1)$.
3. Nel passo moltiplica la disuguaglianza $(1 + x)^k \geq 1 + kx$ per $1 + x$, il che richiede $1 + x \geq 0$.
4. $16 = 2^4$, quindi $(4^4 - 1)/3 = 255/3 = 85$ tromini.
:::

::: answer chk:ind-strong
1. Il passo induttivo, dove $Q(k)$ fornisce $P(0), \dots, P(k)$, e la seconda ipotesi li trasforma in $P(k + 1)$.
2. Da 8 in poi: $8 = 3 + 5$, $9 = 3 + 3 + 3$, $10 = 5 + 5$, e $7$ non è possibile. Il passo aggiunge un francobollo da 3 centesimi a $k - 2$, quindi torna indietro di 3 posti, e la dimostrazione richiede tre casi base, 8, 9 e 10.
3. Il passo usa $2^{k-1} = 1$, l'enunciato per $k - 1$. Per $k = 0$ questo è l'enunciato per $-1$, che è fuori dal campo dell'ipotesi induttiva. Quindi il passo non dimostra nulla per $k = 0$, e infatti $2^1 = 2 \neq 1$. Per $k \geq 1$ il passo è corretto, ma la catena si spezza al primo anello.
:::

::: answer chk:ind-well-ordering
1. 10, poiché $2^9 = 512$ e $2^{10} = 1024$.
2. No: per $x > 0$ il numero $x/2$ è un elemento più piccolo. Sì: 0 è l'elemento minimo di $\{x \in \mathbb{R} : x \geq 0\}$.
3. Con $a = 7$ e $b = 5$: $b' = 2$ e $2b - a = 3$. La dimostrazione richiede $b'\sqrt{2} = 2b - a$, che usa $a^2 = 2b^2$. Qui $49 \neq 50$, quindi $7/5$ non è $\sqrt{2}$, e $2\sqrt{2} \neq 3$.
:::

::: answer chk:ind-recursion
1. $1 + 8 + 27 + 64 = 100$ e $1 \cdot 3 \cdot 5 \cdot 7 = 105$.
2. 0, la somma vuota: non esiste alcun $i$ con $5 \leq i \leq 4$.
3. $F_{11} = 89$ e $F_{12} = 144$. Per $n = 6$: $1 + 1 + 4 + 9 + 25 + 64 = 104 = 8 \cdot 13 = F_6 F_7$.
4. $2F_{11} - 1 = 177$.
:::

::: answer chk:ind-binomial
1. $1, 8, 28, 56, 70, 56, 28, 8, 1$.
2. $\binom{10}{3} = 10!/(3! \, 7!) = (10 \cdot 9 \cdot 8)/6 = 120$, e $\binom{7}{9} = 0$, poiché $9 > 7$.
3. $x^4 + 8x^3 + 24x^2 + 32x + 16$.
4. $\binom{6}{3} = 20$ sottoinsiemi con 3 elementi, e $2^6 = 64$ sottoinsiemi in totale.
:::

::: answer chk:ind-lean
1. L'obiettivo `zero`, che è `P 0`, e l'obiettivo `succ k ih`, che è `P (k + 1)` con l'ipotesi `ih : P k`.
2. `k * (k + 1) + 2 * (k + 1) = (k + 1) * (k + 1 + 1)`.
3. La divisione in `ℕ` arrotonda per difetto, quindi la forma con $/2$ è più difficile da gestire. La forma $2 \cdot \operatorname{sumTo}(n) = n(n + 1)$ usa solo addizione e moltiplicazione, e `ring` la gestisce.
:::

## Esercizi

::: solution exr:ind-closed-sums
1. Base: $1 = 1 \cdot 2 \cdot 3 / 6$. Passo: $\frac{k(k+1)(2k+1)}{6} + (k + 1)^2 = \frac{(k + 1)(2k^2 + k + 6k + 6)}{6} = \frac{(k + 1)(k + 2)(2k + 3)}{6}$.
2. Base: $1 = 1^2$. Passo: $\frac{k^2 (k + 1)^2}{4} + (k + 1)^3 = \frac{(k + 1)^2 (k^2 + 4k + 4)}{4} = \left( \frac{(k + 1)(k + 2)}{2} \right)^2$.
3. Base: $2 = 1 \cdot 2 \cdot 3 / 3$. Passo: $\frac{k(k + 1)(k + 2)}{3} + (k + 1)(k + 2) = \frac{(k + 1)(k + 2)(k + 3)}{3}$.
:::

::: solution exr:ind-telescoping
I valori sono $\tfrac12, \tfrac23, \tfrac34, \tfrac45$, quindi la congettura è $\frac{n}{n + 1}$. Base: $\frac{1}{1 \cdot 2} = \frac12$. Passo: $\frac{k}{k + 1} + \frac{1}{(k + 1)(k + 2)} = \frac{k(k + 2) + 1}{(k + 1)(k + 2)} = \frac{(k + 1)^2}{(k + 1)(k + 2)} = \frac{k + 1}{k + 2}$.
:::

::: solution exr:ind-divisibility
1. Base: $6^0 - 1 = 0$. Passo: se $6^k - 1 = 5m$, allora $6^{k+1} - 1 = 6(6^k - 1) + 5 = 5(6m + 1)$.
2. Base: $10^0 - 1 = 0$. Passo: se $10^k - 1 = 9m$, allora $10^{k+1} - 1 = 10(10^k - 1) + 9 = 9(10m + 1)$.
3. Base: $0^3 - 0 = 0$. Passo: $(k + 1)^3 - (k + 1) = (k^3 - k) + 3k^2 + 3k = (k^3 - k) + 3k(k + 1)$. Il primo termine è un multiplo di 6 per ipotesi. Poiché $k(k + 1)$ è pari, $3k(k + 1)$ è un multiplo di 6.
:::

::: solution exr:ind-compute-notation
1. $1 + 3 + 5 + 7 + 9 = 25$, $1 + 2 + 4 + 8 + 16 = 31$, e $2^5 = 32$.
2. I valori sono $\tfrac12, \tfrac13, \tfrac14, \tfrac15$, quindi la congettura è $\frac1n$. Base: $1 - \frac12 = \frac12$. Passo: $\frac{1}{k} \left(1 - \frac{1}{k + 1}\right) = \frac{1}{k} \cdot \frac{k}{k + 1} = \frac{1}{k + 1}$.
3. $7!/5! = 7 \cdot 6 = 42$, e $10!/(8! \, 2!) = (10 \cdot 9)/2 = 45$.
:::

::: solution exr:ind-pascal-rows
1. Riga 8: $1, 8, 28, 56, 70, 56, 28, 8, 1$. Riga 9: $1, 9, 36, 84, 126, 126, 84, 36, 9, 1$. Riga 10: $1, 10, 45, 120, 210, 252, 210, 120, 45, 10, 1$. E $\binom{10}{4} = (10 \cdot 9 \cdot 8 \cdot 7)/24 = 210$.
2. Con $a = 2x$ e $b = -1$: $32x^5 - 80x^4 + 80x^3 - 40x^2 + 10x - 1$.
3. $\binom{12}{3} = 220$.
:::

::: solution exr:ind-two-pow-square
1. Per $n = 0$ e $n = 1$ ($1 > 0$ e $2 > 1$), ma non per $n = 2, 3, 4$ ($4 = 4$, $8 < 9$, $16 = 16$). Per $n = 5$ e $n = 6$ vale: $32 > 25$ e $64 > 36$.
2. Prima, per $k \geq 5$: $k^2 \geq 5k = 2k + 3k > 2k + 1$. Ora induzione da 5 in poi. Base: $32 > 25$. Passo: se $2^k > k^2$ con $k \geq 5$, allora $2^{k+1} = 2 \cdot 2^k > 2k^2 = k^2 + k^2 > k^2 + 2k + 1 = (k + 1)^2$.
:::

::: solution exr:ind-bernoulli-more
1. Base: entrambi i membri valgono 1. Passo: poiché $1 + x > 0$,
$(1 + x)^{k+1} \geq \left(1 + kx + \tfrac{k(k-1)}{2} x^2\right)(1 + x) \geq 1 + (k + 1)x + \left(\tfrac{k(k-1)}{2} + k\right) x^2 = 1 + (k + 1)x + \tfrac{(k+1)k}{2} x^2$, dove si elimina il termine $\tfrac{k(k-1)}{2} x^3 \geq 0$.
2. Poni $x = -\frac{1}{2n} \geq -1$ nella @prop:bernoulli-inequality: $\left(1 - \frac{1}{2n}\right)^n \geq 1 - \frac{n}{2n} = \frac12$.
3. Poni $x = 1$ nel punto 1: $2^n \geq 1 + n + \frac{n(n - 1)}{2} = 1 + \frac{n}{2} + \frac{n^2}{2} > \frac{n^2}{4}$.
:::

::: solution exr:ind-power-laws
1. Fissa $m$. Base: $x^{m+0} = x^m = x^m \cdot 1 = x^m x^0$. Passo: $x^{m+k+1} = x^{m+k} x = x^m x^k x = x^m x^{k+1}$, per definizione, ipotesi e associatività.
2. Base: $(x^m)^0 = 1 = x^0$. Passo: $(x^m)^{k+1} = (x^m)^k x^m = x^{mk} x^m = x^{mk + m} = x^{m(k+1)}$, per il punto 1.
3. Base: $1 = 1 \cdot 1$. Passo: $(xy)^{k+1} = (xy)^k (xy) = x^k y^k x y = x^{k+1} y^{k+1}$, per commutatività.
:::

::: solution exr:ind-sqrt-three
Supponiamo che $\sqrt{3}$ sia razionale, quindi l'insieme $D$ dei $b \geq 1$ con $b\sqrt{3} \in \mathbb{N}$ non è vuoto. Sia $b$ il suo elemento minimo e $a = b\sqrt{3}$, quindi $a^2 = 3b^2$. Poiché $1 < \sqrt{3} < 2$, si ha $b < a < 2b$, quindi $b' = a - b$ soddisfa $0 < b' < b$. Inoltre $b'\sqrt{3} = a\sqrt{3} - b\sqrt{3} = \frac{a^2}{b} - a = 3b - a$, che è un numero naturale, positivo poiché $a < 2b$. Quindi $b' \in D$ e $b' < b$, una contraddizione. La disuguaglianza $1 < \sqrt{3}$ dà $b' > 0$, e $\sqrt{3} < 2$ dà $b' < b$.
:::

::: solution exr:ind-hockey-stick
Base $n = k$: $\binom{k}{k} = 1 = \binom{k+1}{k+1}$, per il @lem:ind-choose-edge. Passo: $\sum_{i=k}^{n+1} \binom{i}{k} = \binom{n+1}{k+1} + \binom{n+1}{k} = \binom{n+2}{k+1}$, per la regola di Pascal. Per $k = 2$ e $n = 6$: $1 + 3 + 6 + 10 + 15 = 35 = \binom{7}{3}$. I numeri stanno lungo una diagonale del triangolo, e la somma si trova un passo oltre l'estremo della diagonale, quindi i segni disegnano un bastone da hockey.
:::

::: solution exr:ind-find-flaw
Il passo usa $a - 1$ e $b - 1$, che sono numeri naturali solo se $a \geq 1$ e $b \geq 1$. Per $k = 0$ e $(a, b) = (1, 0)$, si ha $\max(a, b) = 1$, ma $b - 1$ non appartiene a $\mathbb{N}$, quindi $P(0)$ non può essere applicato. Il passo $P(0) \Rightarrow P(1)$ non funziona, e $P(1)$ è falso.
:::

::: solution exr:ind-lean-even-sum
La dimostrazione di `odd_sum` funziona senza modifiche:

```lean
theorem even_sum (n : ℕ) :
    ∑ i ∈ Finset.range n, (2 * i + 2) = n * (n + 1) := by
  induction n with
  | zero => simp
  | succ k ih =>
    rw [Finset.sum_range_succ, ih]
    ring
```

Nel passo, `ring` chiude l'obiettivo `k * (k + 1) + (2 * k + 2) = (k + 1) * (k + 1 + 1)`.
:::

::: solution exr:ind-fib-calls-compute
1. I conteggi sono $1, 1, 3, 5, 9, 15, 25, \dots$, e il conteggio per $n = 30$ è 2692537, che è $2F_{31} - 1$. Il file di test `examples/F1/recursion/recursion_test.go` verifica questo per $n \leq 30$.
2. Il tempo di `FibRec(n)` è approssimativamente proporzionale al suo numero di chiamate, $2F_{n+1} - 1$. Quindi cresce di un fattore circa 1.6 per ogni passo di $n$, e di circa 11 ogni 5 passi. `FibIter(35)` richiede 35 addizioni, troppo veloce per essere misurato.
3. Una soluzione: una funzione `move(n, from, to, via)` che non fa nulla per $n = 0$, e altrimenti chiama `move(n-1, from, via, to)`, stampa lo spostamento del disco $n$, e chiama `move(n-1, via, to, from)`. Il numero di spostamenti $m_n$ soddisfa $m_0 = 0$, $m_{n+1} = 2m_n + 1$, quindi $m_n = 2^n - 1$, come all'inizio della @sec:recursive-definitions.
:::

::: hint exr:ind-tromino-count
1. Metti prima il tromino centrale nei tre quarti che non contengono il buco, poi fai lo stesso all'interno di ogni quarto.
2. La dimostrazione usa quattro ricoprimenti dei quarti e un tromino centrale: $t_1 = 1$ e $t_{n+1} = 4t_n + 1$.
3. I quadratini sono 35, e $3$ non divide 35.
:::

::: hint exr:ind-stamps-three-five
2. Per pagare $k + 1$, paga $k - 2$ e aggiungi un francobollo da 3 centesimi. Quindi servono tre casi base.
3. Sostituisci un francobollo da 5 centesimi con due da 3 centesimi, o tre da 3 centesimi con due da 5 centesimi.
:::

::: hint exr:ind-fibonacci-identities
1. Induzione su $n$, con $F_{k+2} - 1 + F_{k+1} = F_{k+3} - 1$.
2. Nel passo, scrivi $F_{k+2} F_k - F_{k+1}^2 = (F_{k+1} + F_k) F_k - F_{k+1} (F_k + F_{k-1})$, e usa l'ipotesi per $k$.
3. Due casi base, $n = 0$ e $n = 1$, poi somma le identità per $n$ e $n + 1$.
4. Poni $m = n$ nel punto 3.
:::

::: hint exr:ind-binet
2. Verifica $n = 0$ e $n = 1$. Nel passo, $\varphi^{k+2} = \varphi^{k+1} + \varphi^k$ per il punto 1, e lo stesso per $\psi$.
3. Due casi base; poi $\varphi^{k-1} + \varphi^{k-2} = \varphi^{k-2}(\varphi + 1) = \varphi^k$.
:::

::: hint exr:ind-binary-unique
La più grande potenza in una somma di potenze distinte di 2 è determinata dalla somma: per la disuguaglianza $2^0 + \dots + 2^{m-1} < 2^m$, una somma con la più grande potenza $2^m$ è almeno $2^m$ e minore di $2^{m+1}$. Quindi $a_1 = b_1$. Togli questa potenza da entrambi i membri e usa l'ipotesi induttiva sulla somma più piccola.
:::

::: hint exr:ind-lean-geometric
Dopo le prime due riscritture l'obiettivo è `2 * (∑ i ∈ Finset.range k, 3 ^ i + 3 ^ k) + 1 = 3 ^ k * 3`. La riscrittura `← ih` sostituisce ogni `3 ^ k` con `2 * (∑ i ∈ Finset.range k, 3 ^ i) + 1`. Quindi entrambi i membri sono polinomi nella somma, e `ring` verifica che siano uguali.
:::

::: hint exr:ind-am-gm
2. Siano $A$ e $B$ le medie delle due metà. Il caso $n$ dà $\sqrt[n]{x_1 \cdots x_n} \leq A$ e $\sqrt[n]{x_{n+1} \cdots x_{2n}} \leq B$. Il caso 2 dà $\sqrt{AB} \leq \frac{A + B}{2}$.
3. Con $x_n = A$, la media di tutti gli $n$ numeri è $A$, quindi il caso $n$ dà $x_1 \cdots x_{n-1} A \leq A^n$. Dividi per $A$.
4. Per ogni $n$, scegli $m$ con $2^m \geq n$, e procedi all'indietro da $2^m$ a $n$.
:::
