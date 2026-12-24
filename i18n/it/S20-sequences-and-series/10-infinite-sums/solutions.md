---
title: Soluzioni
source: content/S20-sequences-and-series/10-infinite-sums/solutions.md
source_hash: "7dfe86c7"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:inf-zeno
1. $\frac12, \frac34, \frac78, \frac{15}{16}, \frac{31}{32}$.
2. Serve $2^n > 10\,000$. Poiché $2^{13} = 8192$ e $2^{14} = 16\,384$, lo scarto è minore di $0.0001$ a partire da $n = 14$.
3. Le tappe richiedono $2$ s, $0.2$ s e $0.02$ s. Per il @thm:gsm-sum le prime $n$ tappe richiedono $\frac{20}{9}\left(1 - \frac1{10^n}\right)$ s, che tende a $\frac{20}{9}$ s. Verifica: $10t = 20 + t$ dà $t = \frac{20}{9} \approx 2.22$ s.
4. $2, 0, 2, 0, 2, 0$. Saltano tra 2 e 0 e non si stabilizzano.
:::

::: answer chk:inf-partial-sums
1. $\frac12, \frac23, \frac34, \frac45$.
2. Serve $\frac1{n + 1} < 0.001$, quindi $n + 1 > 1000$. La scelta più piccola è $N = 1000$.
3. È $5$ volte la serie di Zenone, quindi la somma è $5 \cdot 1 = 5$.
4. $0.7 + 0.07 + 0.007 + \dots$ Con $a = 0.7$ e $r = 0.1$, si ha $S_n = \frac79\left(1 - \frac1{10^n}\right)$. Lo scarto $\frac{7}{9 \cdot 10^n}$ è minore di $\frac1{10^n}$, quindi la somma è $\frac79$.
:::

::: answer chk:inf-without-bound
1. $S_n = 2n$. Per ogni numero $M$, $S_n > M$ quando $n > \frac M2$, quindi le somme parziali superano ogni numero.
2. Per il @thm:gau-sum, $S_n = \frac{n(3n + 7)}{2}$. Poiché $S_{24} = 948$ e $S_{25} = 1025$, superano 1000 a partire da $n = 25$.
3. Con $m = 11$, $H_{2048} \ge 1 + \frac{11}{2} = 6.5 > 6$. (Infatti $H_n > 6$ già da $n = 227$.)
4. No. Termini che si stabilizzano vicino a 0 non garantiscono una somma: la serie armonica è divergente per il @thm:inf-harmonic.
:::

::: answer chk:inf-no-sum
1. $2, -1, 1, -2, 0, -3$. Poiché $S_{2m} = -m$, le somme parziali scendono sotto ogni numero, quindi la serie non ha somma. I termini non superano nemmeno il criterio del @thm:inf-term-test.
2. $\frac{2k}{k + 3} = 2 - \frac6{k + 3}$, e questi termini si stabilizzano vicino a 2, non a 0. Quindi la serie è divergente.
3. No. Termini che si stabilizzano vicino a 0 non dimostrano che c'è una somma (@pit:inf-converse). La serie ha una somma, ma il motivo è nell'@ex:inf-squares.
4. $1 + (-1 + 1) + (-1 + 1) + \dots$ mantiene le somme parziali $S_1, S_3, S_5, \dots$, che sono tutte uguali a 1.
:::

::: answer chk:inf-compare
1. $\frac1{k^3} \le \frac1{k^2}$, quindi ogni somma parziale è minore o uguale a quella di $\sum \frac1{k^2}$, che è minore di 2. Per il @thm:inf-bounded la serie ha somma.
2. Sì. $\frac1{10^k + k} < \frac1{10^k}$, e $\sum \frac1{10^k} = 0.111\dots = \frac19$. La parte 1 del @thm:inf-compare dà una somma.
3. No. $\frac2k \ge \frac1k$, e la serie armonica è divergente, quindi si applica la parte 2 del @thm:inf-compare.
4. $s_4 = \frac{65}{24} \approx 2.7083$, e $\frac{65}{24} < e \le \frac{65}{24} + \frac1{96} = \frac{87}{32} = 2.71875$.
:::

## Esercizi

::: solution exr:inf-first-sums
(a) $0.1, 0.11, 0.111, 0.1111$: sembrano stabilizzarsi vicino a $0.111\dots = \frac19$. (b) $1, 3, 6, 10$: crescono. (c) $1, -1, 2, -2$: saltano e si allontanano sempre di più. Solo (a) sembra stabilizzarsi vicino a un numero.
:::

::: solution exr:inf-tolerance
Serve $2^N > \frac1\varepsilon$. Per $\varepsilon = 0.1$: $2^N > 10$, quindi $N = 4$. Per $\varepsilon = 0.01$: $2^N > 100$, quindi $N = 7$. Per $\varepsilon = 0.0001$: $2^N > 10\,000$, quindi $N = 14$.
:::

::: solution exr:inf-decimals
$0.5 + 0.05 + \dots$ ha $S_n = \frac59\left(1 - \frac1{10^n}\right)$, quindi $0.555\dots = \frac59$. $0.12 + 0.0012 + \dots$ ha $a = 0.12$ e $r = 0.01$, quindi $S_n = \frac{0.12}{0.99}\left(1 - \frac1{100^n}\right)$ e $0.1212\dots = \frac{12}{99} = \frac4{33}$.
:::

::: solution exr:inf-use-rules
(a) $7 \cdot 1 = 7$. (b) $4 \cdot 1 = 4$. (c) $1 - 1 = 0$, con il fattore $c = -1$ per la seconda serie.
:::

::: solution exr:inf-which-test
(a) I termini $1 + \frac1k$ tendono a 1, quindi la serie è divergente. (b) $|a_k| = 3$ per ogni $k$, quindi la serie è divergente. (c) I termini tendono a 0, quindi il criterio non dice niente. In realtà la serie è divergente, poiché le sue somme parziali sono $H_{n+5} - H_5$.
:::

::: solution exr:inf-down
I termini sono $a_k = 13 - 3k$, quindi $a_k \le -2$ per $k \ge 5$. Per $n \ge 5$, $S_n \le S_4 - 2(n - 4) = 22 - 2(n - 4)$, che scende sotto ogni numero. Quindi la serie è divergente, per l'osservazione dopo la @prop:inf-beyond. I termini non superano nemmeno il criterio del @thm:inf-term-test.
:::

::: solution exr:inf-hare
Le tappe richiedono $\frac{72}{8} = 9$ s, poi $\frac{7.2}{8} = 0.9$ s, poi $0.09$ s. Per il @thm:gsm-sum le prime $n$ tappe richiedono $10\left(1 - \frac1{10^n}\right)$ s, quindi il tempo totale è $10$ s. Verifica: $8t = 72 + 0.8t$ dà $7.2t = 72$, quindi $t = 10$.
:::

::: solution exr:inf-odd-pairs
$\left|\frac{n}{2n + 1} - \frac12\right| = \frac1{2(2n + 1)}$, che è minore di $\varepsilon$ quando $2n + 1 > \frac1{2\varepsilon}$. Quindi la somma è $\frac12$. Per $\varepsilon = 0.01$ serve $2n + 1 > 50$, quindi $N = 25$.
:::

::: solution exr:inf-gap-two
$\frac1k - \frac1{k + 2} = \frac{(k + 2) - k}{k(k + 2)} = \frac2{k(k + 2)}$. Quasi tutti i termini si semplificano, e $S_n = 1 + \frac12 - \frac1{n + 1} - \frac1{n + 2}$. La distanza da $\frac32$ è minore di $\frac2{n + 1}$, quindi la somma è $\frac32$.
:::

::: solution exr:inf-three-factors
$\frac1{k(k + 1)} - \frac1{(k + 1)(k + 2)} = \frac{(k + 2) - k}{k(k + 1)(k + 2)} = \frac2{k(k + 1)(k + 2)}$. Con $b_k = \frac1{k(k + 1)}$, il @thm:sig-telescope dà $S_n = \frac12\left(\frac12 - \frac1{(n + 1)(n + 2)}\right)$. La somma è $\frac14$.
:::

::: solution exr:inf-upper
Passo base: $H_1 = 1 \le 1$. Passo induttivo: $H_{2^{m+2} - 1}$ aggiunge a $H_{2^{m+1} - 1}$ i $2^{m+1}$ termini da $\frac1{2^{m+1}}$ a $\frac1{2^{m+2} - 1}$. Ciascuno è minore o uguale a $\frac1{2^{m+1}}$, quindi insieme aggiungono 1 o meno, e $H_{2^{m+2} - 1} \le m + 2$. Poiché $2^m \le 2^{m+1} - 1$ e le somme parziali crescono, $H_{2^m} \le H_{2^{m+1} - 1} \le m + 1$.
:::

::: solution exr:inf-doubling
Tom suppone che la serie abbia una somma $S$. Per il @thm:gsm-sum le sue somme parziali sono $2^n - 1$, e superano ogni numero. Per la @prop:inf-beyond la serie è divergente, quindi non esiste alcun numero $S$ con cui calcolare.
:::

::: solution exr:inf-odd-harmonic
Se $\sum \frac1{2k}$ avesse una somma $A$, per la @prop:inf-rules $\sum \frac1k = \sum 2 \cdot \frac1{2k}$ avrebbe somma $2A$. Questo contraddice il @thm:inf-harmonic, quindi $\sum \frac1{2k}$ è divergente. Poiché $\frac1{2k - 1} \ge \frac1{2k}$, la parte 2 del @thm:inf-compare mostra che $1 + \frac13 + \frac15 + \dots$ è divergente.
:::

::: solution exr:inf-decide
(a) Sì: $\frac1{k \cdot 2^k} \le \frac1{2^k}$, e la somma è minore o uguale a 1. (b) No: $2k + 1 \le 3k$, quindi $\frac1{2k + 1} \ge \frac13 \cdot \frac1k$, e $\sum \frac13 \cdot \frac1k$ è divergente come nell'@exr:inf-odd-harmonic. (c) No: $k^2 + 1 \le 2k^2$, quindi $\frac{k}{k^2 + 1} \ge \frac1{2k}$. (d) No: i termini tendono a 1, non a 0.
:::

::: hint exr:inf-root-sum
Ciascuno degli $n$ termini è maggiore o uguale a $\frac1{\sqrt n}$, quindi la somma è maggiore o uguale a $n \cdot \frac1{\sqrt n} = \sqrt n$. Per un numero $M > 0$, $\sqrt n > M$ quando $n > M^2$. Poi usa la @prop:inf-beyond.
:::

::: hint exr:inf-five-thirds
Il secondo membro è $\frac1{k^2 - \frac14}$, che è maggiore di $\frac1{k^2}$. La somma del secondo membro da $k = 2$ a $n$ è telescopica e vale $\frac23 - \frac1{n + \frac12} < \frac23$. Quindi $S_n < 1 + \frac23 = \frac53 \approx 1.667$, e infatti $\frac{\pi^2}{6} \approx 1.645 < \frac53$.
:::

::: hint exr:inf-squares-of-terms
Per il @thm:inf-term-test esiste un $K$ tale che $a_k < 1$ per $k \ge K$, e allora $a_k^2 \le a_k$. Quindi ogni somma parziale di $\sum a_k^2$ è minore o uguale a $a_1^2 + \dots + a_{K-1}^2 + S$, dove $S$ è la somma di $\sum a_k$. Usa il primo passo della dimostrazione del @thm:inf-compare e poi il @thm:inf-bounded.
:::
