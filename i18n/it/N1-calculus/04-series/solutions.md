---
title: Soluzioni
source: content/N1-calculus/04-series/solutions.md
source_hash: "11072609"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:ser-partial-sums
1. $s_1 = -\tfrac13$, $s_2 = -\tfrac29$, $s_3 = -\tfrac{7}{27}$, $s_4 = -\tfrac{20}{81}$. La serie è $-\tfrac13$ volte la serie geometrica con $r = -\tfrac13$, quindi la sua somma è $-\tfrac13 \cdot \frac{1}{1 + 1/3} = -\tfrac14$.
2. $0.\overline{7} = \tfrac{7}{10} \cdot \frac{1}{1 - 1/10} = \tfrac79$. $0.1\overline{2} = \tfrac{1}{10} + \tfrac{2}{100} \cdot \frac{1}{1 - 1/10} = \tfrac{1}{10} + \tfrac{2}{90} = \tfrac{11}{90}$.
3. $a_1 = s_1 = 1$. Per $n \ge 2$, $a_n = s_n - s_{n-1} = \frac{2}{n - 1} - \frac{2}{n} = \frac{2}{n(n - 1)}$. La somma è $\lim s_n = 3$.
:::

::: answer chk:ser-terms-to-zero
1. La prima: i suoi termini tendono a $\tfrac12$. La terza: i suoi termini sono vicini alternatamente a $1$ e a $-1$, quindi non tendono a 0. Per $\sum 1/\sqrt n$ i termini tendono a 0 e la proposizione non dice nulla (la serie diverge per l'@ex:ser-comparison).
2. $s_{2^k} \ge 1 + k/2 \ge 6$ per $k = 10$, quindi $n = 1024$ va bene.
3. Il blocco ha $n$ termini, ciascuno al massimo $\frac{1}{n + 1} < \frac1n$, quindi è minore di 1.
:::

::: answer chk:ser-nonnegative
1. $\frac{1}{n^2 + 5} \le \frac{1}{n^2}$: converge. $\frac{n}{n^2 + 1} \ge \frac{n}{2n^2} = \frac{1}{2n}$: diverge. $3^n - 2 \ge 3^{n-1}$ per $n \ge 1$, quindi $\frac{1}{3^n - 2} \le \frac{1}{3^{n-1}}$: converge.
2. $\sum_{j \ge 0} 2^j \cdot 2^{-3j/2} = \sum_{j \ge 0} (2^{-1/2})^j = \frac{1}{1 - 1/\sqrt2} = 2 + \sqrt 2$.
3. Per $p > 0$ il rapporto tra $\frac{n}{n^p + 1}$ e $\frac{1}{n^{p-1}}$ è $\frac{n^p}{n^p + 1} \to 1$, quindi la serie si comporta come la serie $p$ con esponente $p - 1$ e converge esattamente quando $p > 2$. Per $p \le 0$ i termini non tendono a 0.
:::

::: answer chk:ser-ratio-root
1. $\frac{(n + 1)^2/2^{n+1}}{n^2/2^n} = \frac12 (1 + \frac1n)^2 \to \tfrac12$: converge. $\frac{3}{n + 1} \to 0$: converge. $\frac{n + 1}{2} \to \infty$: diverge.
2. $\frac{2n}{3n + 1} \to \tfrac23 < 1$: converge.
3. La stima è $\frac{1/2^{n+1}}{1/2} = \frac{1}{2^n}$, che è al massimo $10^{-3}$ a partire da $n = 10$.
:::

::: answer chk:ser-alternating
1. Sì. I termini decrescono: $\frac{n + 1}{(n + 1)^2 + 1} \le \frac{n}{n^2 + 1}$ equivale a $(n + 1)(n^2 + 1) \le n(n^2 + 2n + 2)$, cioè $1 \le n^2 + n$. Tendono a 0, quindi il criterio si applica.
2. Serve $\frac{1}{n + 1} \le 5 \times 10^{-3}$, quindi $n = 199$. Poiché $n$ è dispari, $s_{199}$ sta sopra $\ln 2$: le somme con indice dispari decrescono verso la somma.
3. Sì, i segni si alternano. Ma i valori assoluti $\frac{n + 1}{n}$ tendono a 1, quindi la serie diverge per la @prop:ser-terms-to-zero.
:::

::: answer chk:ser-absolute
1. $\sum \frac{(-1)^n}{n^{3/2}}$ converge assolutamente ($p = \tfrac32$). $\sum \frac{(-1)^n}{2n + 1}$ converge condizionalmente: il criterio delle serie a segni alterni si applica, e $\sum \frac{1}{2n + 1}$ diverge per confronto asintotico con $\sum \frac1n$. $\sum \frac{(-1)^n n}{n + 1}$ diverge, poiché i suoi termini non tendono a 0.
2. I gruppi di tre sono $(1, -\tfrac12, -\tfrac14)$, $(\tfrac13, -\tfrac16, -\tfrac18)$, $(\tfrac15, -\tfrac1{10}, -\tfrac1{12})$, e il posto 10 tocca al primo termine del quarto gruppo, $\tfrac17$.
3. No. La serie converge assolutamente, quindi ogni riordinamento ha la sua somma, per la @prop:ser-rearrange-absolute. Quella somma sta tra $s_1 = -1$ e $s_2 = -\tfrac34$ per il @thm:alternating-series-test, quindi non è 5.
:::

::: answer chk:ser-cauchy-product
1. $c_0 = a_0 b_0$, $c_1 = a_0 b_1 + a_1 b_0$, $c_2 = a_0 b_2 + a_1 b_1 + a_2 b_0$, $c_3 = a_0 b_3 + a_1 b_2 + a_2 b_1 + a_3 b_0$.
2. $c_n = \sum_{k=0}^n x^k (-x)^{n-k} = x^n \sum_{k=0}^n (-1)^{n-k}$, che vale $x^n$ per $n$ pari e 0 per $n$ dispari. Quindi il prodotto è $1 + x^2 + x^4 + \cdots = \frac{1}{1 - x^2}$, che è uguale a $\frac{1}{1 - x} \cdot \frac{1}{1 + x}$.
3. I prodotti con $i, j \le 4$ e $i + j \ge 5$: il quadrato ha 25 punti e il triangolo ne ha 15, quindi ce ne sono 10.
:::

## Esercizi

::: solution exr:ser-first-partial-sums
$s_1 = 0.75$, $s_2 = 0.9375$, $s_3 = 0.984375$, $s_4 = 0.99609375$. Per la @prop:ser-geometric, $s_n = \frac34 \cdot \frac{1 - (1/4)^n}{1 - 1/4} = 1 - \frac{1}{4^n}$, e la somma è 1. $s_n > 0.999$ significa $4^n > 1000$, quindi $n \ge 5$.
:::

::: solution exr:ser-decide-basic
1. Diverge: i termini tendono a $\tfrac13$ (@prop:ser-terms-to-zero).
2. Converge: $\frac{1}{n^2 + n + 1} \le \frac{1}{n^2}$ (@thm:comparison-test).
3. Converge: geometrica con $r = \tfrac12$; la somma è 5.
4. Diverge: la serie $p$ con $p = \tfrac13 \le 1$ (@prop:p-series).
5. Converge: $\frac{n + 1}{n^3} \big/ \frac{1}{n^2} = \frac{n + 1}{n} \to 1$, quindi confronto asintotico con $\sum \frac1{n^2}$.
:::

::: solution exr:ser-ratio-basic
$\frac{(n + 1)^3 / 3^{n+1}}{n^3 / 3^n} = \frac13 \bigl(1 + \frac1n\bigr)^3 \to \tfrac13$: converge. $\frac{4^{n+1}/(n + 1)!}{4^n/n!} = \frac{4}{n + 1} \to 0$: converge. $\frac{(n + 1)!/10^{n+1}}{n!/10^n} = \frac{n + 1}{10} \to \infty$: diverge. Il criterio decide tutte e tre.
:::

::: solution exr:ser-alternating-basic
I termini $a_n = \frac{1}{2n - 1}$ decrescono e tendono a 0, quindi la serie converge per il @thm:alternating-series-test. L'errore dopo $n$ termini è al massimo $\frac{1}{2n + 1}$, che è al massimo $10^{-2}$ quando $2n + 1 \ge 100$, cioè $n \ge 50$. Quindi servono 50 termini.
:::

::: solution exr:ser-abs-cond
1. Condizionalmente: il criterio delle serie a segni alterni si applica, e $\sum \frac{1}{\sqrt n}$ diverge.
2. Assolutamente: $\sum \frac{1}{n^3}$ converge.
3. Condizionalmente. I valori assoluti $\frac{n}{n^2 + 1}$ decrescono (@chk:ser-alternating) e tendono a 0, e $\sum \frac{n}{n^2 + 1}$ diverge per confronto asintotico con $\sum \frac1n$.
4. Diverge: $\frac{2^n}{n^2} \to \infty$ (il rapporto è $2\bigl(\frac{n}{n + 1}\bigr)^2 \to 2$), quindi i termini non tendono a 0.
:::

::: solution exr:ser-telescoping-two
$\frac{1}{n(n + 2)} = \frac12\bigl(\frac1n - \frac1{n + 2}\bigr)$, quindi $A = \tfrac12$ e $B = -\tfrac12$. Nella somma parziale ogni $-\frac{1}{k}$ con $k \ge 3$ annulla il termine $+\frac1k$ due posizioni prima, e
$$ s_n = \frac12\Bigl(1 + \frac12 - \frac{1}{n + 1} - \frac{1}{n + 2}\Bigr) \to \frac34 . $$
:::

::: solution exr:ser-nth-root-n
Poiché $n \ge 1$, $\sqrt[n]{n} \ge 1$, quindi $h_n \ge 0$. Tutti i termini dello sviluppo binomiale sono non negativi, quindi per $n \ge 2$
$$ n = (1 + h_n)^n \ge \binom{n}{2} h_n^2 = \frac{n(n - 1)}{2} h_n^2 . $$
Quindi $h_n^2 \le \frac{2}{n - 1}$. Dato $\varepsilon > 0$, scegli $N > 1 + 2/\varepsilon^2$; per $n \ge N$ si ha $h_n^2 < \varepsilon^2$, quindi $0 \le h_n < \varepsilon$. Quindi $h_n \to 0$ e $\sqrt[n]{n} \to 1$.
:::

::: solution exr:ser-limit-comparison
1. Diverge. La serie è telescopica: $s_n = \sqrt{n + 1} - 1 \to \infty$.
2. Converge. $\sqrt{n + 1} - \sqrt n = \frac{1}{\sqrt{n + 1} + \sqrt n} \le \frac{1}{2\sqrt n}$, quindi i termini sono al massimo $\frac{1}{2n^{3/2}}$, e $p = \tfrac32 > 1$.
3. Diverge. $\frac{1}{n^{1 + 1/n}} \big/ \frac1n = \frac{1}{\sqrt[n]{n}} \to 1$ per l'@exr:ser-nth-root-n, quindi si può usare il confronto asintotico con la serie armonica. Gli esponenti $1 + 1/n$ sono maggiori di 1, ma si avvicinano troppo a 1.
:::

::: solution exr:ser-condensation-log
I termini $a_n = \frac{1}{n \ln n}$ per $n \ge 2$ sono positivi e decrescono, poiché $n \ln n$ cresce. La condensazione richiede una serie che parte da $n = 1$; poni $a_1 = a_2$, il che non cambia né la convergenza (@prop:ser-tail) né la decrescita. I termini condensati sono $2^k a_{2^k} = \frac{2^k}{2^k \cdot k \ln 2} = \frac{1}{\ln 2} \cdot \frac1k$ per $k \ge 1$, un multiplo della serie armonica, che diverge. Per $a_n = \frac{1}{n (\ln n)^2}$ i termini condensati sono $\frac{1}{(\ln 2)^2} \cdot \frac{1}{k^2}$, e $\sum \frac{1}{k^2}$ converge. Quindi la prima serie diverge e la seconda converge.
:::

::: solution exr:ser-brackets
Le somme parziali di $\sum b_k$ sono $B_k = b_1 + \dots + b_k = s_{n_k}$. Quindi $(B_k)$ è una sottosuccessione (@def:subsequence) di $(s_n)$, e una sottosuccessione di una successione convergente ha lo stesso limite. Perciò $B_k \to L$. Il viceversa non vale: $(1 - 1) + (1 - 1) + \cdots$ ha tutti i termini uguali a 0 e somma 0, mentre $1 - 1 + 1 - \cdots$ diverge (@ex:ser-grandi).
:::

::: solution exr:ser-error-compute
1. I termini sono $a(k) = \frac{1}{2k - 1}$, e il programma si ferma al primo $n$ tale che $\frac{1}{2n + 1} \le$ tol.

| tolleranza | $n$ | $s_n$ | stima | errore reale |
|---|---|---|---|---|
| $10^{-2}$ | 50 | 0.78039866 | $9.9 \times 10^{-3}$ | $5.0 \times 10^{-3}$ |
| $10^{-4}$ | 5000 | 0.78534816 | $1.0 \times 10^{-4}$ | $5.0 \times 10^{-5}$ |
| $10^{-6}$ | 500000 | 0.78539766 | $1.0 \times 10^{-6}$ | $5.0 \times 10^{-7}$ |

Come per $\ln 2$, l'errore reale è circa la metà della stima, e ogni nuova cifra decimale richiede dieci volte tanti termini.

2. Per $a_n = \frac{1}{n^2 2^n}$, $\frac{a_{n+1}}{a_n} = \frac12 \bigl(\frac{n}{n + 1}\bigr)^2 \le \frac12$ per ogni $n \ge 1$, quindi $q = \tfrac12$ e $m = 1$ sono validi. Il programma si ferma a $n = 24$ con $s = 0.582240526376$ e la stima $9.5 \times 10^{-11}$. (La somma è $0.5822405264650\ldots$, quindi l'errore reale è $8.9 \times 10^{-11}$; qui la stima è stretta, perché i rapporti sono vicini a $\tfrac12$.)
:::

::: solution exr:ser-mertens-check
$c_n = \sum_{k=0}^n \frac{(-1)^k}{k + 1} \cdot \frac{1}{2^{n-k}}$. I primi termini sono $c_0 = 1$, $c_1 = 0$, $c_2 = \tfrac13$, $c_3 = -\tfrac1{12}$. Un programma dà $C_{10} = 1.413832$, $C_{100} = 1.389568$ e $C_{1000} = 1.386627$, che si avvicinano a $2 \ln 2 = 1.386294$. I termini $c_n$ decrescono solo come una costante volte $\frac1n$ (per esempio $c_{1000} \approx 0.00067$), quindi la convergenza è lenta. Il @thm:cauchy-product non si applica, poiché $\sum a_n$ converge solo condizionalmente. Si applica invece il teorema di Mertens (@rem:ser-mertens), poiché $\sum b_n$ converge assolutamente.
:::

::: hint exr:ser-root-stronger
1. $\frac{a_{n+1}}{a_n} = 2^{-1 - 2(-1)^n}$, che vale $\tfrac18$ per $n$ pari e $2$ per $n$ dispari. La radice è $2^{-1 + (-1)^n/n}$. La serie converge, per esempio per confronto con $\sum 2 \cdot 2^{-n}$. 2. Per $0 < \varepsilon < q$ esiste un $N$ tale che $q - \varepsilon < a_{k+1}/a_k < q + \varepsilon$ per $k \ge N$, quindi $a_N (q - \varepsilon)^{n-N} < a_n < a_N (q + \varepsilon)^{n-N}$ per $n > N$. Prendi le radici $n$-esime e usa che $\sqrt[n]{c} \to 1$ per ogni $c > 0$.
:::

::: hint exr:ser-rearrange-infinity
Prendi termini positivi $1, \tfrac13, \tfrac15, \dots$ finché la somma supera 1, poi un termine negativo, poi termini positivi finché la somma supera 2, poi il successivo termine negativo, e così via. Ogni fase termina perché $\sum \frac{1}{2k - 1} = \infty$. Dopo che la somma ha superato $k$, non scende mai sotto $k - \tfrac12$.
:::

::: hint exr:ser-pos-neg-parts
$0 \le a_n^{\pm} \le |a_n|$ dà un verso per confronto, e $|a_n| = a_n^+ + a_n^-$ dà l'altro. Per l'ultima parte, $a_n^+ = a_n + a_n^-$ e $a_n^- = a_n^+ - a_n$; se una delle due serie convergesse, convergerebbe anche l'altra, e allora $\sum |a_n|$ convergerebbe.
:::

::: hint exr:ser-sqrt-terms
Per $x, y$ reali, $xy \le \frac12 (x^2 + y^2)$, poiché $(x - y)^2 \ge 0$. Applicalo con $x = \sqrt{a_n}$ e $y = \frac1n$. Per l'esempio, prendi $a_n = \frac{1}{n^2}$.
:::

::: hint exr:ser-n-an
Per il blocco dei termini da $\lfloor n/2 \rfloor + 1$ a $n$, usa che ogni termine è almeno $a_n$, quindi il blocco è almeno $\frac{n}{2} a_n$. Per la @prop:ser-cauchy il blocco tende a 0. Per l'esempio, poni $a_n = \frac1n$ quando $n$ è un quadrato perfetto e $a_n = \frac{1}{n^2}$ altrimenti.
:::

::: hint exr:ser-primes
1. Al più $N/p$ dei numeri $1, \dots, N$ sono multipli di $p$, quindi al massimo $\sum_{i > k} N/p_i < N/2$ di essi hanno un fattore primo grande. 2. Il numero $m \le \sqrt N$ ha al massimo $\sqrt N$ possibilità, e $r$ è determinato da quali dei $k$ primi piccoli contiene, quindi $2^k$ possibilità. 3. Prendi $N = 2^{2k + 2}$. Allora $2^k \sqrt N = N/2$, e i punti 1 e 2 insieme contano meno di $N$ numeri, mentre ogni numero da 1 a $N$ viene contato.
:::
