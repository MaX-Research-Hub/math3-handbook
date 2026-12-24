---
title: Soluzioni
source: content/S21-counting-and-probability/12-binomial-distribution/solutions.md
source_hash: "97fba7e9"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:bdi-trials
1. (a) Sì, con $n = 20$: la città è grande, quindi ogni persona scelta è mancina con probabilità quasi uguale. (b) Sì, con $n = 5$ e $p = \frac{6}{36} = \frac{1}{6}$. (c) No. Le estrazioni non sono indipendenti e l'asso di cuori esce esattamente una volta.
2. Ogni sequenza di 6 lanci ha probabilità $\left(\frac{1}{2}\right)^6 = \frac{1}{64}$, anche $TTTTTT$.
3. $\frac{1}{6} \cdot \frac{1}{6} \cdot \frac{5}{6} = \frac{5}{216}$.
4. $0.2^2 \cdot 0.8^3 = 0.02048$. Ogni sequenza con 2 successi ha questa probabilità, e ce ne sono $\binom{5}{2} = 10$.
:::

::: answer chk:bdi-formula
1. $P(X = 3) = \frac{\binom{5}{3}}{32} = \frac{10}{32} = \frac{5}{16}$, e $P(X \ge 1) = 1 - \frac{1}{32} = \frac{31}{32}$.
2. $0.9^8 \approx 0.430$, e $0.9^8 + 8 \cdot 0.1 \cdot 0.9^7 \approx 0.430 + 0.383 = 0.813$.
3. $P(X = 0) = 0.6^3 = 0.216$, $P(X = 1) = 3 \cdot 0.4 \cdot 0.36 = 0.432$, $P(X = 2) = 3 \cdot 0.16 \cdot 0.6 = 0.288$ e $P(X = 3) = 0.064$. Sommate danno 1.
4. $(q + p)^3 = q^3 + 3q^2 p + 3q p^2 + p^3$. I termini sono $\binom{3}{k} p^k q^{3-k}$ per $k = 0, 1, 2, 3$.
:::

::: answer chk:bdi-shape
1. Per $\operatorname{Bin}(15, 0.3)$, $m = 16 \cdot 0.3 = 4.8$, quindi il valore più probabile è 4. Per $\operatorname{Bin}(19, 0.25)$, $m = 20 \cdot 0.25 = 5$, quindi 4 e 5 sono i due valori più probabili.
2. $\frac{P(X = 8)}{P(X = 7)} = \frac{3}{8} \cdot \frac{0.7}{0.3} = \frac{7}{8}$. Questo è minore di 1, quindi la barra a 7 è più alta.
3. Se $Y$ ha distribuzione $\operatorname{Bin}(10, 0.3)$, allora $10 - Y$ ha distribuzione $\operatorname{Bin}(10, 0.7)$. Quindi $P(Y = 7) = \binom{10}{3} (0.7)^3 (0.3)^7 \approx 0.009$.
4. Qui $m = 5p$. Il valore 0 è l'unico valore più probabile quando $5p < 1$, cioè $p < \frac{1}{5}$. Per $p = \frac{1}{5}$, 0 e 1 sono i due valori più probabili.
:::

::: answer chk:bdi-mean
1. $E(X) = 50 \cdot 0.2 = 10$, $\operatorname{Var}(X) = 10 \cdot 0.8 = 8$, e $\sigma = \sqrt{8} \approx 2.83$.
2. $np = 6$ e $np(1 - p) = 4.2$, quindi $1 - p = 0.7$. Allora $p = 0.3$ e $n = 20$.
3. Il numero di sei ha valore atteso $180 \cdot \frac{1}{6} = 30$, varianza $30 \cdot \frac{5}{6} = 25$, e $\sigma = 5$. La proporzione ha valore atteso $\frac{1}{6}$ e deviazione standard $\frac{5}{180} = \frac{1}{36} \approx 0.028$.
4. $p(1 - p) = \frac{1}{4} - \left(p - \frac{1}{2}\right)^2$ è massimo per $p = \frac{1}{2}$, e allora $\operatorname{Var}(X) = \frac{n}{4}$.
:::

::: answer chk:bdi-decide
1. Per simmetria, la probabilità è circa $2 \cdot 0.021 = 0.041$. Questo è minore di 0.05, quindi dà qualche motivo per dubitare della moneta, ma meno di quanto ne danno 16 teste.
2. $P(X \ge 7) = \frac{120 + 45 + 10 + 1}{1024} = \frac{176}{1024} \approx 0.17$. Questo non è piccolo, quindi non c'è un buon motivo per dubitare della moneta.
3. Ogni singolo valore ha probabilità piccola, anche la media: $P(X = 10) \approx 0.18$ in 20 lanci. Che $P(X = 16)$ sia piccola dice poco. La domanda giusta è quanto sia probabile un risultato lontano dalla media almeno quanto quello osservato.
4. $P(X \ge 4) = 1 - \sum_{k=0}^{3} \binom{20}{k} (0.05)^k (0.95)^{20-k} \approx 1 - 0.984 = 0.016$. Questo è piccolo, quindi c'è un motivo per dubitare dell'affermazione del 5%.
:::

## Esercizi

::: solution exr:bdi-which
(a) Sì: $n = 10$ e $p = \frac{2}{6} = \frac{1}{3}$. (b) No: le carte non vengono reinserite, quindi le prove non sono indipendenti. (c) No: il numero di tiri non è fissato. (d) Sì: $n = 50$ e $p = 0.8$.
:::

::: solution exr:bdi-family
Il numero di maschi ha distribuzione $\operatorname{Bin}(4, \frac{1}{2})$. Quindi $P(2 \text{ maschi}) = \frac{6}{16} = \frac{3}{8}$. Tre di un sesso e 1 dell'altro significa 3 maschi oppure 1 maschio, con probabilità $\frac{4 + 4}{16} = \frac{1}{2}$. Questo caso è più probabile.
:::

::: solution exr:bdi-shooter
$P(X = 3) = \binom{8}{3} (0.4)^3 (0.6)^5 = 56 \cdot 0.064 \cdot 0.07776 \approx 0.279$, e $P(X \ge 1) = 1 - 0.6^8 \approx 0.983$. Il valore atteso è $8 \cdot 0.4 = 3.2$, e la deviazione standard è $\sqrt{8 \cdot 0.4 \cdot 0.6} = \sqrt{1.92} \approx 1.39$.
:::

::: solution exr:bdi-bulbs
Il numero di lampadine difettose ha distribuzione $\operatorname{Bin}(20, 0.03)$. $P(X = 0) = 0.97^{20} \approx 0.544$, e $P(X \le 1) = 0.97^{20} + 20 \cdot 0.03 \cdot 0.97^{19} \approx 0.544 + 0.336 = 0.880$. Il valore atteso è $20 \cdot 0.03 = 0.6$.
:::

::: solution exr:bdi-seven
Le probabilità sono $\frac{1}{128}, \frac{7}{128}, \frac{21}{128}, \frac{35}{128}, \frac{35}{128}, \frac{21}{128}, \frac{7}{128}, \frac{1}{128}$ per $k = 0, \dots, 7$. Qui $m = 8 \cdot \frac{1}{2} = 4$ è un numero intero, quindi 3 e 4 sono i valori più probabili, ciascuno con probabilità $\frac{35}{128}$.
:::

::: solution exr:bdi-np
$np = 12$ e $np(1 - p) = 9$, quindi $1 - p = \frac{3}{4}$. Allora $p = \frac{1}{4}$ e $n = 48$.
:::

::: solution exr:bdi-rolls
Serve $1 - \left(\frac{5}{6}\right)^n > 0.9$, cioè $\left(\frac{5}{6}\right)^n < 0.1$. Ora $\left(\frac{5}{6}\right)^{12} \approx 0.112$ e $\left(\frac{5}{6}\right)^{13} \approx 0.093$. Quindi servono 13 lanci.
:::

::: solution exr:bdi-planes
Il numero di passeggeri che si presentano ha distribuzione $\operatorname{Bin}(52, 0.9)$. Sono troppi quando se ne presentano 51 o 52:
$$ P(X \ge 51) = 52 \cdot 0.9^{51} \cdot 0.1 + 0.9^{52} \approx 0.0241 + 0.0042 = 0.028. $$
Il valore atteso è $52 \cdot 0.9 = 46.8$.
:::

::: solution exr:bdi-series
Immagina che le squadre giochino tutte e 7 le partite, anche dopo che la serie è decisa. Se A arriva per prima a 4 vittorie, allora B vince al massimo 3 delle 7 partite, quindi A ne vince almeno 4. Se A vince almeno 4 delle 7 partite, allora B ne vince al massimo 3, quindi B non può arrivare per prima a 4. I due eventi sono quindi lo stesso evento. La probabilità è $\sum_{k=4}^{7} \binom{7}{k} (0.6)^k (0.4)^{7-k} \approx 0.290 + 0.261 + 0.131 + 0.028 = 0.710$.
:::

::: solution exr:bdi-mirror
$P(Y = n - k) = \binom{n}{n-k} (1 - p)^{n-k} p^{k}$. Poiché $\binom{n}{n-k} = \binom{n}{k}$ per il @thm:cmb-symmetry, questo è $\binom{n}{k} p^k (1 - p)^{n-k} = P(X = k)$.
:::

::: solution exr:bdi-guess
Il numero di risposte esatte ha distribuzione $\operatorname{Bin}(12, \frac{1}{3})$. Il valore atteso è 4, e la deviazione standard è $\sqrt{12 \cdot \frac{1}{3} \cdot \frac{2}{3}} = \sqrt{\frac{8}{3}} \approx 1.63$. Sommando i 7 termini della formula da $k = 6$ a 12 si ottiene $P(X \ge 6) \approx 0.178$.
:::

::: solution exr:bdi-which-p
Qui $m = 21p$. Per la @prop:bdi-mode, 5 è l'unico valore più probabile quando $5 < 21p < 6$. Per $21p = 5$ i valori più probabili sono 4 e 5, e per $21p = 6$ sono 5 e 6. Quindi 5 è un valore più probabile esattamente quando $\frac{5}{21} \le p \le \frac{2}{7}$.
:::

::: solution exr:bdi-six-tosses
$P(X \ge 5) = \frac{6 + 1}{64} = \frac{7}{64}$, e contando anche l'altro lato $\frac{14}{64} \approx 0.22$. Questo non è piccolo, quindi non dubitiamo della moneta. Per 6 teste, o per 0 teste, la probabilità è $\frac{2}{64} \approx 0.031$, che è minore di 0.05. Quindi solo 0 o 6 teste danno un motivo di dubbio.
:::

::: hint exr:bdi-even
Sviluppa $(q + p)^n$ e $(q - p)^n$ con il @thm:bnt-binomial, e somma.
:::

::: solution exr:bdi-even
Per il @thm:bnt-binomial, $(q + p)^n = \sum_k \binom{n}{k} p^k q^{n-k}$ e $(q - p)^n = \sum_k \binom{n}{k} (-1)^k p^k q^{n-k}$. Nella somma delle due, i termini con $k$ dispari si eliminano, e i termini con $k$ pari compaiono due volte. Quindi $1 + (q - p)^n = 2 P(X \text{ è pari})$. Per $n = 2$: $P(X \text{ è pari}) = q^2 + p^2$, e $\frac{1 + (q - p)^2}{2} = \frac{(q + p)^2 + (q - p)^2}{2} = q^2 + p^2$.
:::

::: hint exr:bdi-mean-direct
Per il valore atteso, porta il fattore $np$ fuori dalla somma, e poni $j = k - 1$.
:::

::: solution exr:bdi-mean-direct
Per la @prop:cmb-chair e il @thm:bnt-binomial,
$$ E(X) = \sum_{k=1}^{n} k \binom{n}{k} p^k q^{n-k} = np \sum_{k=1}^{n} \binom{n-1}{k-1} p^{k-1} q^{n-k} = np \sum_{j=0}^{n-1} \binom{n-1}{j} p^{j} q^{n-1-j} = np\,(p + q)^{n-1} = np. $$
:::

::: hint exr:bdi-sum
$X + Y$ conta i successi in tutte le $m + n$ prove. Per il secondo modo, distingui i valori $j$ di $X$.
:::

::: solution exr:bdi-sum
$X + Y$ è il numero di successi in $m + n$ prove di Bernoulli, quindi $P(X + Y = r) = \binom{m+n}{r} p^r q^{m+n-r}$. D'altra parte, $X + Y = r$ quando $X = j$ e $Y = r - j$ per un certo $j$. I due conteggi riguardano prove diverse, quindi questi eventi sono indipendenti, e
$$ P(X + Y = r) = \sum_{j} \binom{m}{j} p^j q^{m-j} \binom{n}{r-j} p^{r-j} q^{n-r+j} = p^r q^{m+n-r} \sum_{j} \binom{m}{j} \binom{n}{r-j}. $$
Confronta le due forme per $0 < p < 1$, e dividi per $p^r q^{m+n-r}$. Si ottiene $\sum_j \binom{m}{j} \binom{n}{r-j} = \binom{m+n}{r}$, l'identità dell'@exr:bnt-vandermonde.
:::

::: hint exr:bdi-points
In 4 partite in più, o A vince almeno 2 o B vince almeno 3. Immagina che tutte le 4 partite si giochino, come nell'@exr:bdi-series.
:::

::: solution exr:bdi-points
(a) In 4 partite, A ne vince al massimo 1 solo se B ne vince almeno 3. Quindi dopo 4 partite uno dei due ha vinto. (b) Come nell'@exr:bdi-series, A vince la posta esattamente quando A vince almeno 2 partite su 4. Questo ha probabilità $\frac{6 + 4 + 1}{16} = \frac{11}{16}$. Quindi A ottiene $\frac{11}{16} \cdot 32 = 22$ monete e B ne ottiene 10. (c) Il gioco finisce in al massimo $a + b - 1$ partite, e A vince quando ne vince almeno $a$:
$$ P(\text{A vince}) = \frac{1}{2^{a+b-1}} \sum_{k=a}^{a+b-1} \binom{a + b - 1}{k}. $$
:::

::: hint exr:bdi-how-many
Usa (b) dell'@exr:rvr-chebyshev per $\frac{X}{n}$, con $k\sigma = 0.1$, e usa $p(1 - p) \le \frac{1}{4}$.
:::

::: solution exr:bdi-how-many
(a) $\frac{X}{n}$ ha valore atteso $p$ e varianza $\sigma^2 = \frac{p(1 - p)}{n}$. Se $\sigma = 0$, la probabilità è 0. Altrimenti, poni $k = \frac{0.1}{\sigma}$ in (b) dell'@exr:rvr-chebyshev. La stima è $\frac{1}{k^2} = \frac{\sigma^2}{0.01} = \frac{p(1 - p)}{0.01\, n}$. Poiché $p(1 - p) \le \frac{1}{4}$, questo è al massimo $\frac{25}{n}$. (b) $\frac{25}{n} \le 0.05$ per $n \ge 500$. Quindi 500 lanci bastano per ogni $p$. (c) Con $\varepsilon$ al posto di 0.1, gli stessi passi danno la stima $\frac{1}{4 \varepsilon^2 n}$, che tende a 0 al crescere di $n$.
:::
