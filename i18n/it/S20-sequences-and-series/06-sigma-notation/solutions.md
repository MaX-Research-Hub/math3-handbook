---
title: Soluzioni
source: content/S20-sequences-and-series/06-sigma-notation/solutions.md
source_hash: "29b5d4c1"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:sig-symbol
1. $8 + 7 + 6 + 5 + 4 = 30$.
2. $\sum_{k=1}^{10} k^3$, poiché $1000 = 10^3$.
3. $\sum_{k=1}^{6} \frac{1}{3^k}$, poiché $729 = 3^6$.
4. Sì. Tutte e due le somme significano $1 + 8 + 27 + 64 + 125$. L'indice è una lettera muta.
:::

::: answer chk:sig-counting
1. $30 - 0 + 1 = 31$ termini, e $40 - 15 + 1 = 26$ termini.
2. Ci sono 20 termini, quindi la somma è $20 \cdot 5 = 100$.
3. Poniamo $k = j + 1$: $\sum_{j=0}^{7} 2^j$.
4. Poniamo $k = j + 4$: $\sum_{j=1}^{16} \frac1j$.
:::

::: answer chk:sig-rules
1. $2 \cdot \frac{30 \cdot 31}{2} - 30 = 900$.
2. $\sum_{k=1}^{40} k - \sum_{k=1}^{20} k = 820 - 210 = 610$.
3. $4 \cdot 12 - 5 + 10 \cdot 1 = 53$.
4. No. Il primo membro è $4 + 9 + 16 + 25 = 54$, mentre il secondo è $30 + 4 = 34$. Il quadrato di $k + 1$ non è $k^2 + 1$.
:::

::: answer chk:sig-known
1. $5 \cdot 820 - 80 = 4020$.
2. $\frac{3^8 - 1}{3 - 1} = 3280$.
3. $(2^6 - 1) - 21 = 42$.
4. $n^2 + 4n = 96$ dà $(n - 8)(n + 12) = 0$, quindi $n = 8$.
:::

::: answer chk:sig-telescoping
1. La somma è telescopica e vale $\sqrt{21} - \sqrt{1} = \sqrt{21} - 1 \approx 3.58$.
2. $1 - \frac{1}{10} = \frac{9}{10}$.
3. $\frac{1}{(k + 1)(k + 2)} = \frac{1}{k + 1} - \frac{1}{k + 2}$, quindi la somma è $\frac12 - \frac{1}{n + 2} = \frac{n}{2(n + 2)}$.
4. Sia $F(n) = n^2 + n$. Allora $F(0) = 0$ e $F(k) - F(k - 1) = k^2 + k - (k^2 - k) = 2k$.
:::

## Esercizi

::: solution exr:sig-expand
(a) $1 + 8 + 27 + 64 + 125 = 225$. (b) $5 + 8 + 11 + 14 + 17 = 55$. (c) $1 + 2 + 4 + 8 + 16 = 31$. (d) $-1 + 2 - 3 + 4 = 2$.
:::

::: solution exr:sig-write
(a) $\sum_{k=1}^{30} 3k$. (b) $\sum_{k=1}^{50} \frac1k$. (c) $\sum_{k=1}^{19} k(k + 1)$. (d) $\sum_{k=1}^{100} \frac{(-1)^{k+1}}{k}$. Anche altre forme sono corrette, per esempio (c) è $\sum_{k=2}^{20} (k - 1)k$.
:::

::: solution exr:sig-count
(a) 40. (b) 41. (c) $25 - 7 + 1 = 19$. (d) $2m - m + 1 = m + 1$.
:::

::: solution exr:sig-const
(a) 60. (b) Ci sono 8 termini, quindi 32. (c) $n$ termini uguali a $n$ danno $n^2$. (d) I termini sono $n - 1, n - 2, \dots, 0$, quindi la somma è $\frac{(n - 1)n}{2}$. Con le regole, è anche $n^2 - \frac{n(n + 1)}{2}$.
:::

::: solution exr:sig-linear
(a) $4 \cdot 210 - 3 \cdot 20 = 780$. (b) $7 \cdot 30 - 2 \cdot 465 = -720$. (c) $465 - 55 = 410$.
:::

::: solution exr:sig-shift
(a) Poniamo $k = j + 1$: $\sum_{j=0}^{9} j^2 = 285$. (b) Poniamo $k = j + 3$: $\sum_{j=0}^{9} 2^j = 2^{10} - 1 = 1023$.
:::

::: solution exr:sig-tele-basic
Per il @thm:sig-telescope: (a) $51^2 - 1^2 = 2600$. (b) $2^{31} - 2 = 2\,147\,483\,646$. (c) $1 - \frac{1}{10} = \frac{9}{10}$.
:::

::: solution exr:sig-true-false
(a) Vero, per la @prop:sig-factor. (b) Falso: l'1 si somma $n$ volte, quindi il secondo membro dovrebbe finire con $+n$. Con $n = 2$ e $a_1 = a_2 = 0$, il primo membro è 2 e il secondo è 1. (c) Falso: con $a_1 = a_2 = 1$, il primo membro è 2 e il secondo è 4. (d) Vero, per uno spostamento dell'indice. (e) Falso: il primo membro è $a_2 + \dots + a_{n+1}$, senza $a_1$. La regola corretta è $\sum_{k=1}^{n} a_{k+1} = \sum_{k=1}^{n} a_k + a_{n+1} - a_1$.
:::

::: solution exr:sig-from-data
(a) $2 \cdot 50 - 3 \cdot 30 + 20 = 30$. (b) $(a_k + 2)^2 = a_k^2 + 4a_k + 4$, quindi la somma è $400 + 4 \cdot 50 + 20 \cdot 4 = 680$.
:::

::: solution exr:sig-up-to-2n
$\sum_{k=1}^{n} 2k = 2 \cdot \frac{n(n + 1)}{2} = n(n + 1)$. Spezzando l'intervallo, $\sum_{k=n+1}^{2n} k = \frac{2n(2n + 1)}{2} - \frac{n(n + 1)}{2} = \frac{n(3n + 1)}{2}$. Per $n = 3$: $4 + 5 + 6 = 15 = \frac{3 \cdot 10}{2}$.
:::

::: solution exr:sig-alternating
(a) Le coppie $(-(2j - 1) + 2j)$ per $j$ da 1 a $n$ valgono ciascuna 1, quindi la somma è $n$. (b) Le coppie $(2j - 1)^2 - (2j)^2 = 1 - 4j$ da $j = 1$ a 50 danno $50 - 4 \cdot 1275 = -5050$.
:::

::: solution exr:sig-tele-odd
La differenza è $\frac12 \cdot \frac{(2k + 1) - (2k - 1)}{(2k - 1)(2k + 1)} = \frac{1}{(2k - 1)(2k + 1)}$. Con $b_k = \frac{1}{2k - 1}$ la somma è $\frac12\left(b_1 - b_{n+1}\right) = \frac12\left(1 - \frac{1}{2n + 1}\right) = \frac{n}{2n + 1}$.
:::

::: solution exr:sig-roots
Moltiplica numeratore e denominatore per $\sqrt{k + 1} - \sqrt{k}$. Il denominatore diventa $(k + 1) - k = 1$. Quindi la somma è $\sqrt{100} - \sqrt{1} = 9$.
:::

::: solution exr:sig-factorial
$(k + 1)! - k! = (k + 1)k! - k! = k \cdot k!$. Con $b_k = k!$ la somma è $(n + 1)! - 1! = (n + 1)! - 1$. Per $n = 3$: $1 + 4 + 18 = 23 = 24 - 1$.
:::

::: solution exr:sig-terms-from-sums
$a_1 = 2$ e $a_2 = 12 - 2 = 10$. Per $k \ge 1$, $a_k = k^2(k + 1) - (k - 1)^2 k = 3k^2 - k$. Verifica con la @prop:sig-guess: $F(n) = n^2(n + 1)$ ha $F(0) = 0$, e $F(k) - F(k - 1) = 3k^2 - k$ con lo stesso calcolo.
:::

::: hint exr:sig-tele-three
Poniamo $b_k = \frac{1}{k(k + 1)}$. La risposta è $\frac14 - \frac{1}{2(n + 1)(n + 2)}$.
:::

::: hint exr:sig-factorial-fraction
Le somme sono $\frac12$, $\frac56$, $\frac{23}{24}$. Dimostra che $\frac{k}{(k + 1)!} = \frac{1}{k!} - \frac{1}{(k + 1)!}$.
:::

::: hint exr:sig-k-two-k
$2S = \sum_{k=2}^{n+1} (k - 1)2^k$. In $2S - S$ i termini per $k$ da 2 a $n$ danno $-\sum_{k=2}^{n} 2^k$.
:::
