---
title: Limiti notevoli di successioni
source: content/N1-calculus/02-sequences/06-seq-standard-limits.md
source_hash: "66acd7e0"
translator: agent
reviewed_by: ""
---

Alcuni limiti ritornano in tutti i capitoli seguenti. Ogni dimostrazione qui sotto stima l'errore con una semplice successione che tende a 0. Gli strumenti sono la disuguaglianza di Bernoulli $(1 + h)^n \ge 1 + nh$ per $h \ge -1$ e il teorema binomiale, entrambi del Capitolo 7 di F1.

## Potenze di $n$

Sappiamo che $1/n \to 0$ e $1/\sqrt{n} \to 0$ (@ex:seq-limit-proofs). Lo stesso ragionamento dà $1/\sqrt[k]{n} \to 0$ per ogni intero $k \ge 1$: dato $\varepsilon$, prendi $N > 1/\varepsilon^k$. Poiché $0 < 1/n^k \le 1/n$, anche $1/n^k \to 0$.

## Successioni geometriche

::: proposition prop:geometric-sequence-limit (Successioni geometriche)
Sia $r \in \mathbb{R}$.

1. Se $\lvert r \rvert < 1$, allora $r^n \to 0$.
2. Se $r = 1$, allora $r^n \to 1$.
3. Se $r = -1$ oppure $\lvert r \rvert > 1$, allora $(r^n)$ diverge.
:::

::: proof
1. Se $r = 0$ non c'è nulla da dimostrare. Altrimenti $1/\lvert r \rvert > 1$, quindi $1/\lvert r \rvert = 1 + h$ con $h > 0$. La disuguaglianza di Bernoulli dà $(1 + h)^n \ge 1 + nh > nh$, e quindi
$$ \lvert r^n - 0 \rvert = \frac{1}{(1 + h)^n} < \frac{1}{nh} . $$
Il secondo membro tende a 0 per il @thm:limit-algebra, e il teorema del confronto dà $\lvert r^n \rvert \to 0$, quindi $r^n \to 0$.

2. La successione è costante.

3. Per $r = -1$ si tratta dell'@ex:seq-alternating-diverges. Se $\lvert r \rvert > 1$, scriviamo $\lvert r \rvert = 1 + h$ con $h > 0$. Allora $\lvert r^n \rvert \ge 1 + nh$, che supera ogni $M$ dato non appena $n > M/h$. Quindi $(r^n)$ non è limitata e diverge per la @prop:convergent-bounded.
:::

::: lean prop:geometric-sequence-limit
:::

La stima $1/(nh)$ nella dimostrazione è molto grossolana. Per $r = 0.5$ si ha $h = 1$, e con $n = 10$ la stima vale $0.1$ mentre $0.5^{10} \approx 0.00098$. Anche una stima debole basta, purché tenda a 0. La @fig:seq-geometric-sequences mostra i tre tipi di comportamento.

::: figure fig:seq-geometric-sequences {fig=n1-geometric-sequences width=1}
Successioni geometriche $r^n$ da $n = 0$ a 30. (a) Per $r = 0.5$ i termini si dimezzano a ogni passo e tendono a 0. (b) Per $r = -0.8$ il segno cambia a ogni passo e i termini tendono a 0 da entrambe le parti, più lentamente. (c) Per $r = 1.1$ i termini crescono senza limite; $1.1^{30} \approx 17.4$.
:::

## Radici

::: proposition prop:seq-root-of-constant (Radici di una costante)
Se $c > 0$, allora $\sqrt[n]{c} \to 1$.
:::

::: proof
Se $c = 1$ la successione è costante. Sia $c > 1$. Allora $\sqrt[n]{c} > 1$, quindi $\sqrt[n]{c} = 1 + h_n$ con $h_n > 0$. La disuguaglianza di Bernoulli dà
$$ c = (1 + h_n)^n \ge 1 + n h_n , \qquad \text{quindi} \qquad 0 < h_n \le \frac{c - 1}{n} . $$
Per il teorema del confronto $h_n \to 0$, e quindi $\sqrt[n]{c} = 1 + h_n \to 1$. Se $0 < c < 1$, allora $1/c > 1$ e $\sqrt[n]{c} = 1/\sqrt[n]{1/c} \to 1/1 = 1$ per la parte 4 del @thm:limit-algebra.
:::

Per $c = 1000$ la stima dice $\sqrt[n]{1000} \le 1 + 999/n$, che è poco precisa; in realtà $\sqrt[10]{1000} \approx 1.995$ e $\sqrt[100]{1000} \approx 1.072$.

::: proposition prop:seq-nth-root-n (La radice $n$-esima di $n$)
$\sqrt[n]{n} \to 1$.
:::

::: proof
Per $n \ge 2$ si ha $\sqrt[n]{n} > 1$, quindi $\sqrt[n]{n} = 1 + h_n$ con $h_n > 0$. La disuguaglianza di Bernoulli dà solo $h_n \le (n - 1)/n$, che non tende a 0. Usiamo un termine in più del teorema binomiale. Tutti i termini dello sviluppo sono positivi, quindi
$$ n = (1 + h_n)^n \ge 1 + n h_n + \binom{n}{2} h_n^2 > \frac{n (n - 1)}{2} h_n^2 . $$
Dividiamo per $n(n - 1)/2$: $h_n^2 < 2/(n - 1)$, quindi $0 < h_n < \sqrt{2/(n - 1)}$. Il secondo membro tende a 0, come $1/\sqrt{n}$, quindi $h_n \to 0$ per il teorema del confronto.
:::

La successione della @fig:seq-nth-root-n decresce lentamente: $\sqrt[50]{50} \approx 1.081$ e $\sqrt[1000]{1000} \approx 1.0069$. L'@exr:seq-nth-root-amgm dà una seconda dimostrazione, con la disuguaglianza tra media aritmetica e media geometrica.

::: figure fig:seq-nth-root-n {fig=n1-nth-root-n width=1}
La successione $\sqrt[n]{n}$ da $n = 1$ a 50. Cresce da 1 fino al suo valore massimo $\sqrt[3]{3} \approx 1.442$, raggiunto per $n = 3$, e poi decresce verso 1. La curva tratteggiata è la stima $1 + \sqrt{2/(n - 1)}$ della dimostrazione.
:::

## Potenze ed esponenziali a confronto

Una potenza di $n$ cresce, e cresce anche $r^n$ per $r > 1$, ma l'esponenziale cresce più in fretta.

::: proposition prop:seq-power-over-exp (Potenze ed esponenziali)
Sia $k$ un numero naturale e $r > 1$. Allora $n^k / r^n \to 0$.
:::

::: proof
Scriviamo $r = 1 + h$ con $h > 0$. Per $n > k + 1$ il teorema binomiale, tenendo un solo termine, dà
$$ r^n = (1 + h)^n \ge \binom{n}{k + 1} h^{k+1} = \frac{n (n - 1) \cdots (n - k)}{(k + 1)!} h^{k+1} . $$
Per $n \ge 2k$ ciascuno dei $k + 1$ fattori $n - j$ con $j \le k$ è almeno $n/2$, quindi $r^n \ge (n/2)^{k+1} h^{k+1} / (k + 1)!$. Allora
$$ 0 < \frac{n^k}{r^n} \le \frac{2^{k+1} (k + 1)!}{h^{k+1}} \cdot \frac{1}{n} , $$
cioè una costante per $1/n$. Il teorema del confronto dà $n^k / r^n \to 0$.
:::

I primi termini possono trarre in inganno. Per $n^2 / 2^n$ i termini sono $0.5, 1, 1.125, 1, 0.78, \dots$; con $n = 10$ il termine vale circa $0.098$ e con $n = 20$ circa $0.00038$. Per $n^{10}/1.1^n$ i termini crescono per un lungo periodo: il massimo è vicino a $n = 105$, circa $7.3 \times 10^{15}$, prima che l'esponenziale abbia la meglio.

::: check chk:seq-standard-limits
1. Calcola $\lim (2^n + 3^n)/(4^n)$ e $\lim (5^n + n)/(5^n - n)$.
2. Usa la disuguaglianza di Bernoulli per trovare un $N$ tale che $0.9^n < 0.01$ per ogni $n \ge N$.
3. Che cosa è maggiore per $n = 10$: $n^3$ oppure $1.5^n$? E per $n = 30$?
:::
