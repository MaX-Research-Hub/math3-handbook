---
title: Il numero e
source: content/N1-calculus/03-completeness/02-cpl-number-e.md
source_hash: "53e36f4e"
translator: agent
reviewed_by: ""
---

Metti 1 euro in una banca che paga il 100 percento di interesse all'anno. Se la banca accredita gli interessi una volta sola, alla fine dell'anno, hai 2 euro. Se ne accredita metà dopo sei mesi e l'altra metà alla fine, hai $(1 + \tfrac12)^2 = 2.25$. Con $n$ accrediti uguali hai
$$ e_n = \Bigl( 1 + \frac{1}{n} \Bigr)^n . $$
Più accrediti danno più denaro: $e_4 = 2.4414$, $e_{12} = 2.6130$, $e_{365} = 2.7146$. La somma cresce senza limite o si stabilizza? La domanda ha una risposta famosa, e il teorema di convergenza monotona la dimostra.

## Due successioni monotone

Ogni fattore $1 + 1/n$ si avvicina a 1 al crescere di $n$, mentre il numero dei fattori cresce. I due effetti tirano in direzioni opposte, quindi l'algebra dei limiti qui non dice nulla. Confrontiamo $e_n$ con una seconda successione,
$$ f_n = \Bigl( 1 + \frac{1}{n} \Bigr)^{n+1} = e_n \Bigl( 1 + \frac{1}{n} \Bigr) . $$
Lo strumento per entrambe è la disuguaglianza di Bernoulli di F1, Capitolo 7: $(1 + x)^m \ge 1 + mx$ per $x \ge -1$ e ogni intero $m \ge 1$, con disuguaglianza stretta quando $x \ne 0$ e $m \ge 2$.

::: proposition prop:e-limit-exists (Il limite ed esiste)
La successione $e_n = (1 + 1/n)^n$ è strettamente crescente, la successione $f_n = (1 + 1/n)^{n+1}$ è strettamente decrescente, e $e_n < f_n$ per ogni $n$. Entrambe le successioni convergono e hanno lo stesso limite.
:::

::: proof
Per $e_n$, scriviamo il quoziente di due termini con un esponente:
$$ \frac{e_{n+1}}{e_n} = \Bigl( \frac{n+2}{n+1} \Bigr)^{n+1} \Bigl( \frac{n}{n+1} \Bigr)^{n} = \Bigl( \frac{n(n+2)}{(n+1)^2} \Bigr)^{n+1} \frac{n+1}{n} = \Bigl( 1 - \frac{1}{(n+1)^2} \Bigr)^{n+1} \frac{n+1}{n} . $$
La disuguaglianza di Bernoulli con $x = -1/(n+1)^2$ e $m = n + 1 \ge 2$ dà
$$ \frac{e_{n+1}}{e_n} > \Bigl( 1 - \frac{1}{n+1} \Bigr) \frac{n+1}{n} = \frac{n}{n+1} \cdot \frac{n+1}{n} = 1 . $$
Per $f_n$, sia $n \ge 2$ e facciamo lo stesso con $f_{n-1}$ e $f_n$:
$$ \frac{f_{n-1}}{f_n} = \Bigl( \frac{n}{n-1} \Bigr)^{n} \Bigl( \frac{n}{n+1} \Bigr)^{n+1} = \Bigl( \frac{n^2}{n^2 - 1} \Bigr)^{n} \frac{n}{n+1} = \Bigl( 1 + \frac{1}{n^2 - 1} \Bigr)^{n} \frac{n}{n+1} . $$
La disuguaglianza di Bernoulli, e poi $n/(n^2 - 1) > n/n^2 = 1/n$, danno
$$ \frac{f_{n-1}}{f_n} > \Bigl( 1 + \frac{n}{n^2 - 1} \Bigr) \frac{n}{n+1} > \Bigl( 1 + \frac{1}{n} \Bigr) \frac{n}{n+1} = 1 . $$
Quindi $e_1 < e_2 < \dots$ e $f_1 > f_2 > \dots$. Inoltre $e_n < e_n (1 + 1/n) = f_n$. Insieme, $2 = e_1 \le e_n < f_n \le f_1 = 4$ per ogni $n$. Per il @thm:monotone-convergence la successione $(e_n)$ converge, poiché cresce ed è limitata superiormente da 4. Allora $f_n = e_n (1 + 1/n)$ converge allo stesso limite per il @thm:limit-algebra.
:::

::: lean prop:e-limit-exists
:::

::: definition def:euler-number (Il numero di Eulero)
**Il numero di Eulero** è il limite
$$ e = \lim_{n \to \infty} \Bigl( 1 + \frac{1}{n} \Bigr)^n . $$
:::

Quindi il conto in banca si stabilizza: nessun numero di accrediti dà più di $e \approx 2.71828$. La @fig:cpl-e-sequence mostra le due successioni che si avvicinano a $e$ dai due lati.

::: figure fig:cpl-e-sequence {fig=n1-e-sequence width=1}
Le successioni $e_n = (1 + 1/n)^n$ (punti pieni) e $f_n = (1 + 1/n)^{n+1}$ (punti vuoti) per $n = 1, \dots, 30$. La prima cresce da 2, la seconda decresce da 4, ed entrambe tendono a $e$ (la linea tratteggiata). La distanza $f_n - e_n = e_n / n$ si riduce come $1/n$.
:::

## Stime che puoi calcolare

Una successione crescente sta sotto il suo limite, e una decrescente sta sopra il suo limite. Poiché entrambe le successioni sono strettamente monotone,
$$ e_n < e < f_n \quad \text{per ogni } n . $$ {#eq:cpl-e-bounds}
È una coppia di stime che si possono calcolare, e la loro distanza è $f_n - e_n = e_n / n < 3/n$ per $n \ge 6$, poiché allora $e_n < f_n \le f_6 < 3$.

| $n$ | $e_n$ | $f_n$ | $f_n - e_n$ |
| --- | --- | --- | --- |
| 1 | 2 | 4 | 2 |
| 10 | 2.59374 | 2.85312 | 0.25937 |
| 100 | 2.70481 | 2.73186 | 0.02705 |
| 1000 | 2.71692 | 2.71964 | 0.00272 |
| $10^6$ | 2.7182805 | 2.7182832 | 0.0000027 |

Le stime dell'@eq:cpl-e-bounds danno $2.71692 < e < 2.71964$ con $n = 1000$, quindi $e = 2.71\dots$ con due decimali corretti. La convergenza è lenta: ogni nuovo decimale costa un fattore 10 in $n$. Il Capitolo 16 dimostra che
$$ e = \sum_{k=0}^{\infty} \frac{1}{k!} = 1 + 1 + \frac{1}{2} + \frac{1}{6} + \frac{1}{24} + \dots , $$
e questa serie dà dieci decimali con 14 termini. Il Capitolo 4 usa già questa serie come esempio di serie convergente.

::: remark rem:cpl-e-closed-form (Che cosa non abbiamo usato)
Non abbiamo usato alcuna proprietà della funzione esponenziale o del logaritmo. Il numero $e$ è definito qui come un limite, e la sua esistenza si fonda sulla completezza. I capitoli successivi definiscono $\exp$ e $\ln$, e dimostrano che $e = \exp(1)$ e che $(1 + x/n)^n \to e^x$ per ogni numero reale $x$. L'@exr:cpl-e-variants tratta già ora alcuni casi particolari.
:::

::: check chk:cpl-number-e
1. Calcola $e_2$, $e_3$, $f_2$ e $f_3$ come frazioni, e verifica che $e_2 < e_3 < f_3 < f_2$.
2. Quale $n$ rende minore di $10^{-4}$ la stima $f_n - e_n < 3/n$?
3. Perché la dimostrazione che $(f_n)$ decresce richiede $n \ge 2$?
:::
