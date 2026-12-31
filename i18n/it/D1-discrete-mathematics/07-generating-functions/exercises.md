---
title: Esercizi
source: content/D1-discrete-mathematics/07-generating-functions/exercises.md
source_hash: "6965c2ea"
translator: agent
reviewed_by: ""
---

::: exercise exr:gf-simple-series {level=1}
Scrivi la funzione generatrice ordinaria di ciascuna successione $(a_n)_{n \ge 0}$ come rapporto di polinomi.

1. $1, 0, 1, 0, 1, 0, \dots$
2. $a_n = 3^n$.
3. $a_n = n + 2$.
4. $0, 0, 1, 1, 1, \dots$
5. $a_n = (-1)^n (n + 1)$.
:::

::: exercise exr:gf-read-coefficients {level=1}
Trova il coefficiente di $x^n$ in ciascuna serie, per ogni $n \ge 0$.

1. $\frac{1}{1 - 5x}$.
2. $\frac{x^3}{(1 - x)^2}$.
3. $\frac{(1 + x)^2}{1 - x}$.
4. $\frac{1}{1 - x^3}$.
:::

::: exercise exr:gf-small-catalan {level=1}
1. Calcola $C_5$, $C_6$ e $C_7$ a partire da $C_0, \dots, C_4$ con la regola @eq:gf-catalan-rule.
2. Disegna i due alberi binari con due nodi e trova i loro cammini di Dyck mediante l'applicazione $w$ della Sezione 4.
3. Disegna le cinque triangolazioni di un pentagono convesso.
:::

::: exercise exr:gf-small-partitions {level=1}
1. Elenca le 11 partizioni di 6.
2. Segna le partizioni di 6 in parti distinte e quelle in parti dispari, e verifica il @thm:odd-equals-distinct per $n = 6$.
3. Quante partizioni di 8 hanno tutte le parti uguali a 1 o 2? Controlla la tua risposta con la formula della Sezione 3.
:::

::: exercise exr:gf-solve-recurrences {level=2}
Risolvi ciascuna ricorrenza con le funzioni generatrici e i fratti semplici.

1. $a_n = 5a_{n-1} - 6a_{n-2}$ per $n \ge 2$, con $a_0 = 0$ e $a_1 = 1$.
2. $a_n = 6a_{n-1} - 9a_{n-2}$ per $n \ge 2$, con $a_0 = 1$ e $a_1 = 6$.
3. $a_n = a_{n-1} + 2^n$ per $n \ge 1$, con $a_0 = 1$.
:::

::: exercise exr:gf-change {level=2}
1. Scrivi la funzione generatrice del numero $c_n$ di modi per pagare $n$ centesimi con monete da 2 e 3 centesimi.
2. Calcola $c_0, \dots, c_{12}$ dal prodotto delle due serie.
3. Dimostra che $c_n$ è il numero di interi $e$ con $0 \le e \le n/3$ e $n - 3e$ pari.
4. In quanti modi si possono pagare 20 centesimi con monete da 1, 5 e 10 centesimi?
:::

::: exercise exr:gf-sum-of-squares {level=2}
Per una serie $A(x)$, la serie $x A'(x)$ ha coefficienti $n a_n$.

1. Usa questo due volte, partendo da $\frac{1}{1 - x}$, per dimostrare che $\sum_{n \ge 0} n^2 x^n = \frac{x(1 + x)}{(1 - x)^3}$.
2. Dividi per $1 - x$ e usa l'@eq:gf-negative-powers per dimostrare che $1^2 + 2^2 + \dots + n^2 = \frac{n(n + 1)(2n + 1)}{6}$.
:::

::: exercise exr:gf-egf-basics {level=2}
1. Trova le funzioni generatrici esponenziali delle successioni $2^n$, $n$ e $(n + 1)!$.
2. Sia $w_n$ il numero di parole di lunghezza $n$ sull'alfabeto $\{a, b, c\}$ con un numero pari di lettere $a$. Spiega perché la funzione generatrice esponenziale di $(w_n)$ è $\frac{E(x) + E(-x)}{2} \cdot E(2x)$, e deduci $w_n = \frac{3^n + 1}{2}$.
:::

::: exercise exr:gf-partitions-compute {level=2 compute=true}
Scrivi un programma che calcoli $p(0), \dots, p(1000)$ con numeri grandi in due modi: mediante l'@alg:partition-numbers, e mediante la ricorrenza pentagonale
$$ p(n) = \sum_{j \ge 1} (-1)^{j+1} \Bigl( p\bigl(n - \tfrac{j(3j - 1)}{2}\bigr) + p\bigl(n - \tfrac{j(3j + 1)}{2}\bigr) \Bigr) , $$
dove $p(m) = 0$ per $m < 0$. L'@exr:gf-pentagonal dimostra questa ricorrenza.

1. Verifica che i due modi concordano e confronta i loro tempi di esecuzione.
2. Trova il più piccolo $n$ per cui $p(n)$ non sta in un intero con segno a 64 bit.
3. Ramanujan osservò che $p(5k + 4)$ è divisibile per 5. Verifica questo per $5k + 4 \le 1000$.
4. Calcola il numero di partizioni di 100 in parti distinte, con i fattori dell'@eq:gf-distinct-product.
:::

::: exercise exr:gf-catalan-lean {level=2 lean=true}
In Mathlib, `catalan : ℕ → ℕ` è definita dalla regola @eq:gf-catalan-rule, che è il teorema `catalan_succ`. Il teorema `catalan_eq_centralBinom_div` afferma `catalan n = n.centralBinom / (n + 1)` per ogni `n : ℕ`, dove `Nat.centralBinom n` è $\binom{2n}{n}$ e `/` è la divisione tra numeri naturali.

1. Enuncia il @thm:catalan-formula per tutti gli $n$ in Lean, e dimostrala da `catalan_eq_centralBinom_div`.
2. Dimostra `catalan 4 = 14`.
3. La divisione in `/` arrotonda per difetto. Usa `succ_mul_catalan_eq_centralBinom`, che afferma `(n + 1) * catalan n = n.centralBinom`, per spiegare perché l'arrotondamento non conta qui.
:::

::: lean exr:gf-catalan-lean
:::

::: exercise exr:gf-catalan-binomial {level=2}
(Collegamento con N1, facoltativo.) La Sezione 7 scrive $C_n = -\frac12 \binom{1/2}{n+1} (-4)^{n+1}$ con il coefficiente della serie binomiale (@def:ps-binomial-series). Calcola $\binom{1/2}{m}$ per $m \ge 1$ come rapporto di fattoriali, e dimostra che la formula dà $\frac{1}{n+1}\binom{2n}{n}$.
:::

::: exercise exr:gf-central-binomial {level=3}
Sia $B(x) = \sum_{n \ge 0} \binom{2n}{n} x^n$.

1. Dimostra che $(1 - 4x) B'(x) = 2 B(x)$.
2. Dimostra che la derivata di $(1 - 4x) B(x)^2$ è 0, e deduci che $B(x)^2 = \frac{1}{1 - 4x}$.
3. Deduci che $\sum_{k=0}^{n} \binom{2k}{k} \binom{2n - 2k}{n - k} = 4^n$ per ogni $n \ge 0$.
:::

::: exercise exr:gf-motzkin {level=3}
Un cammino di Motzkin di lunghezza $n$ va da $(0, 0)$ a $(n, 0)$ con passi $(1, 1)$, $(1, -1)$ e $(1, 0)$ e non scende mai sotto l'asse. Sia $M_n$ il loro numero, con $M_0 = 1$, e $M(x) = \sum M_n x^n$.

1. Taglia un cammino al suo primo passo per dimostrare che $M(x) = 1 + x M(x) + x^2 M(x)^2$.
2. Sia $D(x) = 1 - x - 2x^2 M(x)$. Dimostra che $D(x)^2 = 1 - 2x - 3x^2$.
3. Segui la dimostrazione del @thm:catalan-formula per dimostrare che $(n + 2) M_n = (2n + 1) M_{n-1} + 3(n - 1) M_{n-2}$ per $n \ge 2$, e calcola $M_0, \dots, M_6$.
:::

::: exercise exr:gf-glaisher-three {level=3}
Sia $n \ge 0$. Dimostra che le partizioni di $n$ senza alcuna parte divisibile per 3 sono tante quante le partizioni di $n$ in cui nessuna parte compare tre o più volte.

1. Dimostralo con le funzioni generatrici, partendo da $1 + x^k + x^{2k} = \frac{1 - x^{3k}}{1 - x^k}$.
2. Dimostralo con una biiezione nello stile della dimostrazione di Glaisher.
3. Elenca entrambi i tipi di partizioni per $n = 6$.
:::

::: exercise exr:gf-involutions {level=3}
Un'involuzione di $[n]$ è una permutazione $\sigma$ con $\sigma(\sigma(i)) = i$ per ogni $i$. Sia $t_n$ il numero delle involuzioni, con $t_0 = 1$, e sia $\hat{T}(x)$ la funzione generatrice esponenziale di $(t_n)$.

1. Guarda l'immagine di $n$ per dimostrare che $t_n = t_{n-1} + (n - 1) t_{n-2}$ per $n \ge 2$.
2. Deduci che $\hat{T}'(x) = (1 + x) \hat{T}(x)$.
3. Sia $G(x) = E(x) \cdot \sum_{k \ge 0} \frac{x^{2k}}{2^k k!}$. Dimostra che $G'(x) = (1 + x) G(x)$, e deduci $\hat{T}(x) = G(x)$.
4. Deduci $t_n = \sum_{k} \frac{n!}{k! \, 2^k (n - 2k)!}$, e spiega questa somma contando le involuzioni con $k$ coppie.
:::

::: exercise exr:gf-sicherman {level=3}
Trova due dadi con sei facce ciascuno, diversi da due dadi ordinari, tali che ogni somma da 2 a 12 esca in tanti modi quanti con due dadi ordinari (@ex:gf-dice). Ogni faccia mostra un intero positivo. Usa la fattorizzazione $x + x^2 + \dots + x^6 = x (1 + x)(1 + x + x^2)(1 - x + x^2)$.
:::

::: exercise exr:gf-bell-egf {level=3}
Sia $B_n$ il numero di partizioni di $[n]$ in blocchi non vuoti, con $B_0 = 1$, e sia $\hat{B}(x)$ la sua funzione generatrice esponenziale.

1. Usa l'@eq:gf-stirling-egf per dimostrare che $\hat{B}(x) = \sum_{k \ge 0} \frac{(E(x) - 1)^k}{k!}$.
2. Dimostra che $\hat{B}'(x) = E(x) \hat{B}(x)$.
3. Deduci $B_{n+1} = \sum_{k=0}^{n} \binom{n}{k} B_k$, e calcola $B_0, \dots, B_6$. Dai anche una dimostrazione per conteggio di questa regola.
:::

::: exercise exr:gf-partition-radius {level=3}
(Collegamento con N1, facoltativo.) Questo esercizio dimostra che la serie @eq:gf-euler-product ha raggio di convergenza 1.

1. Sia $0 < x < 1$ e $K \ge n$. Dimostra che $p(n) x^n \le \prod_{k=1}^{K} \frac{1}{1 - x^k}$, dove il secondo membro è ora un numero.
2. Dimostra che $-\ln(1 - t) \le \frac{t}{1 - t}$ per $0 \le t < 1$.
3. Deduci che $p(n) \le x^{-n} \exp\bigl( \frac{x}{(1 - x)^2} \bigr)$ per ogni $0 < x < 1$.
4. Deduci che $\limsup p(n)^{1/n} \le 1$, e che il raggio è 1.
:::

::: exercise exr:gf-pentagonal {level=4 source=franklin1881}
Questo esercizio dimostra il teorema dei numeri pentagonali di Eulero con la biiezione di F. Franklin [@franklin1881]:
$$ \prod_{k \ge 1} (1 - x^k) = 1 + \sum_{j \ge 1} (-1)^j \bigl( x^{j(3j-1)/2} + x^{j(3j+1)/2} \bigr) = 1 - x - x^2 + x^5 + x^7 - x^{12} - x^{15} + \dots . $$

1. Dimostra che il coefficiente di $x^n$ nel primo membro è $q_e(n) - q_o(n)$, dove $q_e(n)$ e $q_o(n)$ contano le partizioni di $n$ in un numero pari e dispari di parti distinte.
2. Sia $\lambda$ una partizione in parti distinte. Sia $s$ la sua parte più piccola, e sia $\sigma$ il più grande $r$ tale che $\lambda_1, \dots, \lambda_r$ siano $\lambda_1, \lambda_1 - 1, \dots, \lambda_1 - r + 1$. Se $s \le \sigma$, elimina la parte più piccola e aggiungi 1 a ciascuna delle $s$ parti più grandi. Se $s > \sigma$, sottrai 1 da ciascuna delle $\sigma$ parti più grandi e aggiungi una nuova parte più piccola $\sigma$. Dimostra che questa applicazione cambia il numero di parti di uno ed è l'inversa di sé stessa, tranne per alcune $\lambda$ dove non funziona.
3. Dimostra che l'applicazione fallisce solo quando $n = \frac{j(3j - 1)}{2}$ oppure $n = \frac{j(3j + 1)}{2}$, per una partizione con $j$ parti. Deduci il teorema.
4. Moltiplica il teorema per l'@eq:gf-euler-product per dimostrare la ricorrenza pentagonale dell'@exr:gf-partitions-compute.
:::

## Parliamone

- In questo capitolo $x$ è un simbolo e mai un numero, tranne nella Sezione 7. Discuti che cosa andrebbe storto nelle dimostrazioni delle Sezioni 4 e 5 se $x$ dovesse essere un numero.
- Due dimostrazioni del @thm:odd-equals-distinct sono nella Sezione 5. Quale spiega di più, e quale sarebbe più facile trovare per una nuova identità?
- Tre famiglie nella Sezione 4 obbediscono alla stessa regola degli alberi binari. Trova con un compagno una quarta famiglia, e trova il taglio che dà la regola.
- Quando scegli una funzione generatrice ordinaria e quando una esponenziale? Metti alla prova la tua regola sulle parole dell'@exr:gf-egf-basics e sul problema delle monete dell'@exr:gf-change.
- I numeri di partizione crescono più velocemente di ogni potenza di $n$ e più lentamente di ogni $c^n$ con $c > 1$. Discuti che cosa significa una crescita così per un programma che elenca tutte le partizioni di $n$.
