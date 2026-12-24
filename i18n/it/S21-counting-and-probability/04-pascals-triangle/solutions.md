---
title: Soluzioni
source: content/S21-counting-and-probability/04-pascals-triangle/solutions.md
source_hash: "69cadbd2"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:pas-rows
1. $\binom{6}{0} = 1$, $\binom{6}{1} = 6$, $\binom{6}{2} = \frac{6 \cdot 5}{2} = 15$, $\binom{6}{3} = \frac{6 \cdot 5 \cdot 4}{6} = 20$, e per simmetria la riga 6 è $1, 6, 15, 20, 15, 6, 1$.
2. Il secondo numero della riga $n$ è $\binom{n}{1} = n$, quindi è la riga 12. I suoi primi tre numeri sono $1, 12, \binom{12}{2} = 66$.
3. $2^9 = 512$.
4. Nelle posizioni 2 e 5, perché $\binom{7}{2} = \binom{7}{5} = 21$.
:::

::: answer chk:pas-rule
1. $\binom{12}{5} = 330 + 462 = 792$.
2. La riga 11 è $1, 11, 55, 165, 330, 462, 462, 330, 165, 55, 11, 1$.
3. Con Bo: $\binom{14}{5} = 2002$ squadre. Senza Bo: $\binom{14}{6} = 3003$ squadre. La somma è $2002 + 3003 = 5005$.
:::

::: answer chk:pas-paths
1. $\binom{6}{3} = 20$.
2. Ha 4 passi R e 3 passi U, quindi termina in $(4, 3)$.
3. $\binom{7}{5} = \binom{7}{2} = 21$. Sulla griglia, la riga $y = 1$ è $1, 2, 3, 4, 5, 6$, e la riga $y = 2$ è $1, 3, 6, 10, 15, 21$.
4. Da $(0, 0)$ a $(1, 3)$ ci sono $\binom{4}{1} = 4$ cammini. Da $(1, 3)$ a $(4, 4)$ ci sono 3 passi R e 1 passo U, quindi $\binom{4}{1} = 4$ cammini. In tutto, $4 \cdot 4 = 16$ cammini.
:::

::: answer chk:pas-patterns
1. I numeri sono $\binom{3}{3}, \binom{4}{3}, \dots, \binom{7}{3}$, quindi la somma è $\binom{8}{4} = 70$.
2. $\binom{1}{1} + \dots + \binom{30}{1} = \binom{31}{2} = \frac{31 \cdot 30}{2} = 465$.
3. La somma da $\binom{2}{2}$ a $\binom{9}{2}$ è $\binom{10}{3} = 120$. La parte mancante è $\binom{2}{2} + \binom{3}{2} + \binom{4}{2} = \binom{5}{3} = 10$. Quindi la risposta è $120 - 10 = 110$.
4. $\binom{2}{0} + \binom{3}{1} + \binom{4}{2} + \binom{5}{3} = 1 + 3 + 6 + 10 = 20 = \binom{6}{3}$.
:::

## Esercizi

::: solution exr:pas-rows-eight
La riga 8 è $1, 8, 28, 56, 70, 56, 28, 8, 1$. La riga 9 è $1, 9, 36, 84, 126, 126, 84, 36, 9, 1$.
:::

::: solution exr:pas-read
$\binom{7}{3} = 35$, $\binom{8}{2} = 28$, $\binom{9}{8} = 9$ e $\binom{6}{6} = 1$.
:::

::: solution exr:pas-rule-use
Per la regola di Tartaglia, $\binom{16}{7} = \binom{15}{6} + \binom{15}{7} = 5005 + 6435 = 11\,440$. Per simmetria, $\binom{16}{9} = \binom{16}{7} = 11\,440$.
:::

::: solution exr:pas-small-grids
$\binom{7}{6} = 7$ cammini verso $(6, 1)$: il passo U singolo può occupare una delle 7 posizioni. $\binom{7}{3} = 35$ cammini verso $(3, 4)$.
:::

::: solution exr:pas-sum-rows
$2^{10} = 1024$ e $2^{12} = 4096$.
:::

::: solution exr:pas-hockey-check
$1 + 5 + 15 + 35 = 56$, e 56 si trova nella posizione 5 della riga 8. I quattro numeri sono $\binom{4}{4}, \binom{5}{4}, \binom{6}{4}, \binom{7}{4}$. Questo è il @thm:pas-hockey con $k = 4$ e $n = 7$.
:::

::: solution exr:pas-through-point
Ci sono $\binom{10}{6} = 210$ cammini. Da $(0, 0)$ a $(3, 2)$ ci sono $\binom{5}{3} = 10$ cammini. Da $(3, 2)$ a $(6, 4)$ ci sono 3 passi R e 2 passi U, quindi $\binom{5}{3} = 10$ cammini. Quindi $10 \cdot 10 = 100$ cammini passano per $(3, 2)$.
:::

::: solution exr:pas-avoid
Ci sono in tutto $\binom{8}{4} = 70$ cammini. Per $(2, 2)$ passano $\binom{4}{2} \cdot \binom{4}{2} = 36$ cammini. Quindi $70 - 36 = 34$ cammini non passano per $(2, 2)$.
:::

::: solution exr:pas-find-n
$\frac{n (n - 1)}{2} = 45$ dà $n (n - 1) = 90 = 10 \cdot 9$, quindi $n = 10$. Inoltre $n (n - 1) = 156 = 13 \cdot 12$, quindi $n = 13$. Nel triangolo, 45 e 78 si trovano nella posizione 2 delle righe 10 e 13.
:::

::: solution exr:pas-twice
Per la regola di Tartaglia, $\binom{n}{k} = \binom{n - 1}{k - 1} + \binom{n - 1}{k}$. Applichiamo di nuovo la regola a ciascun termine. Si può fare, perché $1 \le k - 1 \le n - 2$ e $1 \le k \le n - 2$:
$$ \binom{n}{k} = \binom{n - 2}{k - 2} + \binom{n - 2}{k - 1} + \binom{n - 2}{k - 1} + \binom{n - 2}{k}. $$
Per $n = 6$ e $k = 3$: $\binom{4}{1} + 2 \binom{4}{2} + \binom{4}{3} = 4 + 12 + 4 = 20 = \binom{6}{3}$.
:::

::: solution exr:pas-fifty
$1 + \dots + 50 = \binom{51}{2} = \frac{51 \cdot 50}{2} = 1275$. Con $k = 3$ e $n = 10$, la seconda somma è $\binom{11}{4} = 330$.
:::

::: solution exr:pas-space
Un cammino è una stringa di 6 lettere, con due lettere X, due lettere S e due lettere Z per i passi nelle tre direzioni. Per il @thm:pmn-repeats ci sono $\frac{6!}{2! \, 2! \, 2!} = \frac{720}{8} = 90$ cammini. Inoltre, scegli le posizioni delle lettere X in $\binom{6}{2} = 15$ modi e poi le posizioni delle lettere S in $\binom{4}{2} = 6$ modi: $15 \cdot 6 = 90$.
:::

::: hint exr:pas-oranges
Scrivi il numero di arance in ogni strato come coefficiente binomiale.
:::

::: solution exr:pas-oranges
Lo strato $m$ ha $\binom{m + 1}{2}$ arance, per $m = 1, \dots, 10$. Per l'identità della mazza da hockey con $k = 2$ e $n = 11$,
$$ \binom{2}{2} + \binom{3}{2} + \dots + \binom{11}{2} = \binom{12}{3} = \frac{12 \cdot 11 \cdot 10}{6} = 220. $$
:::

::: hint exr:pas-increase
Dividi le due frazioni del @thm:cmb-formula. Poi confronta $n - k + 1$ con $k$.
:::

::: solution exr:pas-increase
Per il @thm:cmb-formula,
$$ \frac{\binom{n}{k}}{\binom{n}{k - 1}} = \frac{n!}{k! \, (n - k)!} \cdot \frac{(k - 1)! \, (n - k + 1)!}{n!} = \frac{(n - k + 1)!}{(n - k)!} \cdot \frac{(k - 1)!}{k!} = \frac{n - k + 1}{k}. $$
Il quoziente è maggiore di 1 quando $n - k + 1 > k$, cioè quando $k < \frac{n + 1}{2}$. Allora $\binom{n}{k} > \binom{n}{k - 1}$, e la riga cresce. Quando $k > \frac{n + 1}{2}$ il quoziente è minore di 1, e la riga decresce. Quando $n$ è dispari e $k = \frac{n + 1}{2}$, i due numeri centrali sono uguali.
:::

::: hint exr:pas-squares
Nel punto (b), somma le equazioni del punto (a) per $m = 2, \dots, n$, e tratta separatamente $1^2 = 1$.
:::

::: solution exr:pas-squares
(a) $2 \binom{m}{2} + \binom{m}{1} = m (m - 1) + m = m^2$.

(b) Somma le equazioni del punto (a) per $m = 2, \dots, n$ e aggiungi $1^2 = 1$:
$$ 1^2 + 2^2 + \dots + n^2 = 1 + 2 \Bigl(\binom{2}{2} + \dots + \binom{n}{2}\Bigr) + \Bigl(\binom{2}{1} + \dots + \binom{n}{1}\Bigr). $$
Per l'identità della mazza da hockey la prima somma è $\binom{n + 1}{3}$. Inoltre $1 + \binom{2}{1} + \dots + \binom{n}{1} = \binom{n + 1}{2}$. Quindi la somma è $2 \binom{n + 1}{3} + \binom{n + 1}{2}$. Con la formula,
$$ 2 \cdot \frac{(n + 1) n (n - 1)}{6} + \frac{(n + 1) n}{2} = \frac{n (n + 1)}{6} \bigl(2 (n - 1) + 3\bigr) = \frac{n (n + 1) (2n + 1)}{6}. $$

(c) $2 \binom{11}{3} + \binom{11}{2} = 2 \cdot 165 + 55 = 385$.
:::

::: hint exr:pas-fibonacci
Nel punto (b), poni $\binom{m}{i} = 0$ quando $i < 0$ oppure $i > m$. Verifica che allora la regola di Tartaglia è vera per tutti gli interi $i$ e tutti gli $m \ge 1$. Applica la regola a ciascun termine di $f(n)$.
:::

::: solution exr:pas-fibonacci
(a) $f(0) = 1$, $f(1) = 1$, $f(2) = 1 + 1 = 2$, $f(3) = 1 + 2 = 3$, $f(4) = 5$, $f(5) = 1 + 4 + 3 = 8$, $f(6) = 1 + 5 + 6 + 1 = 13$.

(b) Poni $\binom{m}{i} = 0$ quando $i < 0$ oppure $i > m$. Allora la regola di Tartaglia $\binom{m}{i} = \binom{m - 1}{i - 1} + \binom{m - 1}{i}$ è vera per tutti gli interi $i$ e tutti gli $m \ge 1$: per $i = 0$ dice $1 = 0 + 1$, per $i = m$ dice $1 = 1 + 0$, e per $i < 0$ o $i > m$ dice $0 = 0 + 0$. Con questa convenzione, $f(n)$ è la somma di $\binom{n - j}{j}$ per $j = 0, 1, \dots, n - 1$, perché ogni termine aggiunto ha $j > n - j$ e vale 0. Applica la regola a ciascun termine:
$$ f(n) = \sum_{j = 0}^{n - 1} \binom{n - 1 - j}{j} + \sum_{j = 0}^{n - 1} \binom{n - 1 - j}{j - 1}. $$
La prima somma è $f(n - 1)$. Nella seconda somma il termine $j = 0$ è 0. Poni $i = j - 1$: la seconda somma è la somma di $\binom{n - 2 - i}{i}$ per $i = 0, \dots, n - 2$, e questa è $f(n - 2)$. Quindi $f(n) = f(n - 1) + f(n - 2)$.
:::

::: hint exr:pas-squares-sum
Dopo $n$ passi un cammino si trova in un punto $(k, n - k)$. Conta i cammini che passano per questo punto con il principio di moltiplicazione.
:::

::: solution exr:pas-squares-sum
Per il @thm:pas-paths ci sono $\binom{2n}{n}$ cammini su reticolo da $(0, 0)$ a $(n, n)$. Ogni cammino ha $2n$ passi. Dopo i primi $n$ passi si trova sulla retta $x + y = n$, in un punto $(k, n - k)$ con $0 \le k \le n$. Dividiamo quindi i cammini secondo $k$.

Da $(0, 0)$ a $(k, n - k)$ ci sono $\binom{n}{k}$ cammini. Da $(k, n - k)$ a $(n, n)$ un cammino ha $n - k$ passi R e $k$ passi U, quindi ci sono $\binom{n}{n - k} = \binom{n}{k}$ cammini. Per il principio di moltiplicazione, $\binom{n}{k}^2$ cammini passano per $(k, n - k)$. Per il principio di addizione, la somma di questi numeri per $k = 0, \dots, n$ è $\binom{2n}{n}$. Per esempio, per $n = 3$: $1 + 9 + 9 + 1 = 20 = \binom{6}{3}$.
:::
