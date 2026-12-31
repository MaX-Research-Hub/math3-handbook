---
title: Soluzioni
source: content/P1-probability/05-discrete-distributions/solutions.md
source_hash: "dbcdf402"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:dl-binomial
1. Il numero di sei è $\operatorname{Bin}(6, \frac16)$. Quindi $\mathbb{P}(X = 2) = \binom62 \frac{1}{36} \big(\frac56\big)^4 = \frac{9375}{46656} \approx 0.201$ e la media è $6 \cdot \frac16 = 1$.
2. Almeno un sei in 4 lanci ha probabilità $1 - (\frac56)^4 \approx 0.518$. Almeno un doppio sei in 24 lanci di due dadi ha probabilità $1 - (\frac{35}{36})^{24} \approx 0.491$. Il primo evento è più probabile.
3. $n - X$ conta gli insuccessi. Ogni prova è un insuccesso con probabilità $1 - p$, in modo indipendente, quindi $n - X \sim \operatorname{Bin}(n, 1 - p)$. In formule, $\mathbb{P}(n - X = k) = \binom{n}{n-k} p^{n-k} (1-p)^k$, e $\binom{n}{n-k} = \binom{n}{k}$.
:::

::: answer chk:dl-geometric
1. Il primo errore è $\operatorname{Geom}(0.2)$. Quindi la probabilità è $0.8^4 \cdot 0.2 = 0.08192$ e la media è $1/0.2 = 5$ tiri.
2. Per il @thm:geometric-memoryless, $\mathbb{P}(T > 10 \mid T > 4) = \mathbb{P}(T > 6) = (1 - p)^6$. Inoltre $\mathbb{P}(T \text{ è pari}) = \sum_{j \ge 1} (1 - p)^{2j - 1} p = \frac{p(1 - p)}{1 - (1 - p)^2} = \frac{1 - p}{2 - p}$.
3. Con $r = 1$, $\binom{n - 1}{0} p (1 - p)^{n - 1} = (1 - p)^{n-1} p$ per $n \ge 1$, che è la probabilità geometrica.
:::

::: answer chk:dl-hypergeometric
1. Il numero di donne è $\operatorname{Hyp}(10, 6, 4)$. Quindi $\mathbb{P}(X = 2) = \binom62 \binom42 / \binom{10}{4} = \frac{90}{210} = \frac37 \approx 0.429$ e la media è $4 \cdot \frac{6}{10} = 2.4$.
2. Il numero di assi è $\operatorname{Hyp}(52, 4, 13)$, con $p = \frac{1}{13}$. La media è $13 \cdot \frac{1}{13} = 1$ e la varianza è $13 \cdot \frac{1}{13} \cdot \frac{12}{13} \cdot \frac{39}{51} = \frac{12}{17} \approx 0.706$.
3. Se si estraggono tutte le $N$ palline, si estraggono tutte le $K$ palline rosse. Quindi $X = K$ per ogni esito.
:::

::: answer chk:dl-poisson
1. $\mathbb{P}(X = 0) = e^{-3} \approx 0.050$ e $\mathbb{P}(X \ge 2) = 1 - e^{-3}(1 + 3) \approx 0.801$.
2. $\lambda e^{-\lambda} = \frac{\lambda^2}{2} e^{-\lambda}$ dà $\lambda = 2$, poiché $\lambda > 0$. Allora $\operatorname{Var}(X) = 2$.
3. La media è $1000 \cdot 0.003 = 3$. Quindi $\mathbb{P}(X \le 1) \approx e^{-3}(1 + 3) \approx 0.199$. Il valore binomiale esatto è circa $0.1987$.
:::

::: answer chk:dl-rare-events
1. Quattro pagine formano un intervallo di lunghezza 4, quindi il numero di errori è $\operatorname{Poisson}(2)$. La probabilità di nessun errore è $e^{-2} \approx 0.135$ e la media è 2.
2. Gli intervalli $[0, 1]$ e $[1, 2]$ usano insiemi disgiunti di intervalli piccoli, tranne al massimo un intervallo al confine. Gli intervalli $[0, 2]$ e $[1, 3]$ hanno in comune gli intervalli di $[1, 2]$. Molti eventi in $[1, 2]$ rendono tutti e due i conteggi grandi. Per esempio, tutti e due i conteggi sono 0 con probabilità $e^{-3\lambda}$ nel limite, ma il prodotto delle due probabilità è $e^{-4\lambda}$.
3. $200 \big(1 - e^{-0.61}(1 + 0.61)\big) \approx 25.0$. I dati hanno $22 + 3 + 1 = 26$ di questi corpo-anni.
:::

::: answer chk:dl-table
1. (a) $\operatorname{Geom}(\frac16)$. (b) $\operatorname{Hyp}(52, 13, 5)$. (c) Quasi $\operatorname{Poisson}(\lambda)$, con $\lambda$ il numero medio di errori di stampa nel libro. (d) $\operatorname{Bin}(20, \frac12)$.
2. $T_2 > 5$ significa che in 5 lanci si ottiene al massimo una testa. Quindi $\mathbb{P}(T_2 > 5) = \mathbb{P}(X_5 \le 1) = \frac{1 + 5}{32} = \frac{3}{16}$.
3. $\operatorname{Poisson}(4)$ ha media 4 e varianza 4. Lo stesso vale per $\operatorname{NegBin}(2, \frac12)$: $r/p = 4$ e $rq/p^2 = 4$. La legge binomiale richiederebbe $q = 1$, e la legge di Bernoulli ha media al più 1. La legge geometrica con media 4 ha varianza 12, e la legge ipergeometrica ha varianza minore della media.
:::

## Esercizi

::: solution exr:dl-classic
1. $\operatorname{Bin}(6, \frac12)$: $1 - \frac{1 + 6}{64} = \frac{57}{64} \approx 0.891$.
2. $\operatorname{Bin}(10, \frac16)$: $\binom{10}{4} \big(\frac16\big)^4 \big(\frac56\big)^6 \approx 0.0543$.
3. $\operatorname{Geom}(\frac16)$: $\big(\frac56\big)^3 \frac16 = \frac{125}{1296} \approx 0.0965$.
4. $\operatorname{Poisson}(1.5)$: $1 - e^{-1.5}(1 + 1.5 + 1.125) \approx 0.191$.
:::

::: solution exr:dl-lotto-prizes
1. $\mathbb{P}(X = 4) = \binom64 \binom{43}{2} / \binom{49}{6} = \frac{13\,545}{13\,983\,816} \approx 0.00097$ e $\mathbb{P}(X = 5) = \binom65 \binom{43}{1} / \binom{49}{6} = \frac{258}{13\,983\,816} \approx 0.000018$.
2. Somma $\mathbb{P}(X = 3) \approx 0.017650$, $\mathbb{P}(X = 4)$, $\mathbb{P}(X = 5)$ e $\mathbb{P}(X = 6)$: la probabilità di un premio è circa $0.0186$, cioè 1 su 54.
3. $\mathbb{E}[X] = 6 \cdot \frac{6}{49} = \frac{36}{49} \approx 0.73$.
:::

::: solution exr:dl-which-law
1. $\operatorname{Hyp}(52, 26, 8)$.
2. $\operatorname{NegBin}(5, \frac12)$.
3. Esattamente $\operatorname{Hyp}(N, N/10, 40)$ per una città di $N$ abitanti, e quasi $\operatorname{Bin}(40, 0.1)$ per la @prop:hypergeometric-binomial-limit.
4. Quasi $\operatorname{Poisson}(\lambda)$: ci sono molti meteoriti possibili, ognuno con una probabilità piccola. La media $\lambda$ si deve ricavare dai dati.
5. Nessuna. Gli eventi «due teste di fila» in posizioni vicine condividono un lancio, quindi non sono prove indipendenti con la stessa probabilità.
6. $\operatorname{Ber}(0.05)$.
:::

::: solution exr:dl-typos-book
1. $e^{-0.4} \approx 0.670$.
2. Ogni pagina non ha errori di stampa con probabilità $e^{-0.4}$, indipendentemente dalle altre pagine. Quindi il numero di queste pagine è $\operatorname{Bin}(300, e^{-0.4})$, con media $300 e^{-0.4} \approx 201$.
3. $1 - e^{-0.4}(1 + 0.4) \approx 0.062$.
:::

::: solution exr:dl-binomial-indicators
1. $\mathbb{E}[I_i] = \mathbb{P}(I_i = 1) = p$, quindi $\mathbb{E}[X] = np$ per linearità.
2. $I_i I_j$ è l'indicatrice di $\{I_i = 1\} \cap \{I_j = 1\}$. Per $i \ne j$ i due eventi sono indipendenti, quindi $\mathbb{E}[I_i I_j] = p^2$. Inoltre $I_i^2 = I_i$, quindi $\mathbb{E}[I_i^2] = p$.
3. $X^2 = \sum_i I_i^2 + \sum_{i \ne j} I_i I_j$, con $n(n-1)$ coppie ordinate nella seconda somma. Quindi $\mathbb{E}[X^2] = np + n(n-1)p^2$ e $\operatorname{Var}(X) = np + n(n-1)p^2 - n^2 p^2 = np - np^2 = np(1 - p)$. La dimostrazione del @thm:binomial-mean-variance calcola la stessa somma con coefficienti binomiali; le indicatrici sostituiscono l'identità $k \binom{n}{k} = n \binom{n-1}{k-1}$ con l'indipendenza.
:::

::: solution exr:dl-memoryless-characterization
1. Per la definizione di probabilità condizionata, la proprietà afferma $\mathbb{P}(N > m + n) = \mathbb{P}(N > m) \, \mathbb{P}(N > n)$ quando $\mathbb{P}(N > m) > 0$. Quando $\mathbb{P}(N > m) = 0$, tutti e due i membri sono 0, poiché $\{N > m + n\} \subseteq \{N > m\}$. Quindi l'equazione vale per tutti $m, n \ge 0$. Inoltre $\mathbb{P}(N > 0) = 1$, poiché $N \ge 1$. Per induzione su $n$, con $m = n$ e la parte 1, $\mathbb{P}(N > n + 1) = \mathbb{P}(N > n) \, q = q^{n+1}$.
2. Per $n \ge 1$, $\mathbb{P}(N = n) = \mathbb{P}(N > n - 1) - \mathbb{P}(N > n) = q^{n - 1}(1 - q)$. Poiché $q < 1$, questa è $\operatorname{Geom}(1 - q)$. Quando $q = 0$, $\mathbb{P}(N = 1) = 1$, che è $\operatorname{Geom}(1)$.
3. Prendi $m = 0$ e supponi $\mathbb{P}(N > 0) > 0$. Allora $\mathbb{P}(N > n) = \mathbb{P}(N > n) \, \mathbb{P}(N > 0)$ per ogni $n$. Se $\mathbb{P}(N = 0) > 0$, allora $\mathbb{P}(N > 0) < 1$, quindi $\mathbb{P}(N > n) = 0$ per ogni $n$, e con $n = 0$ questo contraddice $\mathbb{P}(N > 0) > 0$. Quindi $\mathbb{P}(N > 0) = 0$, cioè $N = 0$ con probabilità 1.
:::

::: solution exr:dl-poisson-mode
1. $\frac{\mathbb{P}(X = k)}{\mathbb{P}(X = k - 1)} = \frac{\binom{n}{k}}{\binom{n}{k-1}} \cdot \frac{p}{q} = \frac{(n - k + 1) p}{k q}$. Questo è maggiore di 1 esattamente quando $(n - k + 1) p > k(1 - p)$, cioè quando $k < (n + 1)p$. Quindi le probabilità crescono fino a $\lfloor (n+1)p \rfloor$ e poi decrescono, con un pareggio quando $(n + 1)p$ è un intero. È la @prop:dl-binomial-mode con $k$ al posto di $k + 1$.
2. La derivata di $\lambda \mapsto e^{-\lambda} \lambda^k$ è $e^{-\lambda} \lambda^{k-1} (k - \lambda)$. È positiva per $\lambda < k$ e negativa per $\lambda > k$. Quindi $\lambda = k$ rende $\mathbb{P}(X = k)$ massima.
3. $\lambda = 3$, dalla parte 2. Questo è il primo esempio di stima di massima verosimiglianza.
:::

::: solution exr:dl-geometric-variance
1. Con $q = 1 - p$, deriva due volte $\sum_{n \ge 0} q^n = \frac{1}{1-q}$ (@thm:power-series-differentiable): $\sum_{n \ge 2} n(n-1) q^{n-2} = \frac{2}{(1 - q)^3}$. Quindi $\mathbb{E}[N(N-1)] = \sum_{n \ge 2} n(n-1) q^{n-1} p = pq \frac{2}{p^3} = \frac{2q}{p^2}$. Allora $\mathbb{E}[N^2] = \frac{2q}{p^2} + \frac1p$ e $\operatorname{Var}(N) = \frac{2q}{p^2} + \frac1p - \frac{1}{p^2} = \frac{2q + p - 1}{p^2} = \frac{q}{p^2}$.
2. $\mathbb{P}(N \ge n) = q^{n-1}$. Quindi $\mathbb{E}[N^2] = \sum_{n \ge 1} (2n - 1) q^{n-1} = \frac{2}{p^2} - \frac1p = \frac{2 - p}{p^2}$, lo stesso valore della parte 1.
3. Per nessun $p$: la deviazione standard $\frac{\sqrt{q}}{p}$ è minore della media $\frac1p$, poiché $q < 1$.
:::

::: solution exr:dl-hypergeometric-symmetry
1. Scrivi i coefficienti binomiali con i fattoriali:
$$ \frac{\binom{K}{k} \binom{N-K}{n-k}}{\binom{N}{n}} = \frac{K! \, (N - K)! \, n! \, (N - n)!}{k! \, (K - k)! \, (n - k)! \, (N - K - n + k)! \, N!} . $$
Il secondo membro non cambia quando si scambiano $K$ e $n$.
2. Tutte e due le leggi contano le palline rosse estratte. Si possono prima colorare $K$ palline e poi estrarne $n$ a caso, oppure prima segnare $n$ palline e poi colorarne $K$ a caso. In tutti e due i casi la coppia di insiemi è una coppia casuale uniforme di un insieme di dimensione $K$ e uno di dimensione $n$, quindi la dimensione della loro intersezione ha la stessa legge.
3. Con $p = K/N$, $np(1 - p)\frac{N - n}{N - 1} = \frac{nK(N - K)(N - n)}{N^2 (N - 1)}$, che è simmetrico in $K$ e $n$.
:::

::: solution exr:dl-lean-poisson-limit
Il teorema prende il numero $k$ e l'ipotesi su $n p_n$, quindi la dimostrazione è una riga:

```lean
open Filter Topology ProbabilityTheory

example (p : ℕ → ℝ) (r : ℝ) (k : ℕ)
    (hr : Tendsto (fun n : ℕ => (n : ℝ) * p n) atTop (𝓝 r)) :
    Tendsto (fun n : ℕ => (n.choose k : ℝ) * p n ^ k * (1 - p n) ^ (n - k)) atTop
      (𝓝 (Real.exp (-r) * r ^ k / k.factorial)) := by
  exact tendsto_choose_mul_pow_of_tendsto_mul_atTop k hr
```

L'enunciato in Mathlib non richiede che $p_n \in [0, 1]$, né che $r > 0$. Il limite è un fatto sui numeri reali. Da $n p_n \to r$ segue che $p_n \to 0$, quindi $p_n \in [0, \frac12]$ per $n$ sufficientemente grande, e i primi termini non contano per un limite. Il libro richiede $p_n \in [0, 1]$ solo per parlare della legge $\operatorname{Bin}(n, p_n)$.
:::

::: solution exr:dl-horsekick-compute
1. I test `TestFit` e `TestExpected` del pacchetto verificano i valori $n = 200$, la media 0.61, la varianza 0.6079 e i conteggi previsti.
2. Le funzioni `Merge`, `ChiSquare` e `Statistic` del pacchetto fanno questo lavoro. Per i dati, `Statistic(Deaths, 4)` è circa 0.32.
3. La funzione `Exceed` simula le tabelle. Estrae valori di Poisson per inversione, adatta ogni tabella e calcola la somma su 4 celle. Con il seme $(2026, 5)$ e 10000 tabelle, la frazione delle somme almeno pari a 0.32 è circa 0.85. Quindi l'85% delle tabelle da una vera legge di Poisson si adatta peggio dei dati. I dati non danno nessun motivo per dubitare del modello di Poisson.
:::

::: hint exr:dl-poisson-sum
1. La somma è $e^{-(\lambda + \mu)} \frac{1}{n!} \sum_{k} \binom{n}{k} \lambda^k \mu^{n-k}$.
2. Dividi $\mathbb{P}(X = k) \mathbb{P}(Y = n - k)$ per $\mathbb{P}(X + Y = n)$ dalla parte 1. I fattoriali danno $\binom{n}{k}$.
3. Dividi il tempo in intervalli piccoli, ognuno con probabilità $(\lambda + \mu)/n$ di un evento, e assegna a ogni evento il tipo $X$ con probabilità $\frac{\lambda}{\lambda + \mu}$.
:::

::: hint exr:dl-poisson-thinning
1. $\{B = b, L = l\} = \{N = b + l\} \cap \{\text{comprano esattamente } b \text{ dei } b + l \text{ clienti}\}$.
2. Scrivi $e^{-\lambda} = e^{-\lambda p} e^{-\lambda(1-p)}$ e $\lambda^{b + l} = (\lambda p)^b (\lambda(1-p))^l / (p^b (1-p)^l)$. La probabilità congiunta si fattorizza in una funzione di $b$ per una funzione di $l$.
3. Per un $N = n$ fissato, $B + L = n$, quindi $L$ è una funzione di $B$. Un valore grande di $B$ impone allora un valore piccolo di $L$.
:::

::: hint exr:dl-matchbox
1. Chiama «successo» la prima tasca. L'uomo trova vuota la prima scatola alla scelta numero $M + 1$ di quella tasca, quando la seconda tasca è già stata scelta $M - r$ volte. Quindi il numero di scelte fino a quel momento è $2M - r + 1$, e l'ultima è un successo. Questo dà $\binom{2M - r}{M} 2^{-(2M - r + 1)}$. Lo stesso vale con le tasche scambiate, e i due casi sono disgiunti.
2. $u_0 = \binom{100}{50} 2^{-100} \approx 0.0796$.
3. Con probabilità 1 l'uomo trova una scatola vuota a un certo momento, e l'altra scatola contiene allora un numero $r$ da 0 a $M$.
:::

::: hint exr:dl-binomial-parity
1. $(q + p)^n + (q - p)^n = 2 \sum_{k \text{ pari}} \binom{n}{k} p^k q^{n-k}$.
2. $|1 - 2p| < 1$, quindi il limite è $\frac12$. Per $p = 1$, $X = n$, e la probabilità è 1 oppure 0 secondo la parità di $n$.
3. $\sum_{k \text{ pari}} e^{-\lambda} \frac{\lambda^k}{k!} = e^{-\lambda} \cosh \lambda = \frac12(1 + e^{-2\lambda})$, e $(1 - 2\lambda/n)^n \to e^{-2\lambda}$.
:::

::: hint exr:dl-horse-kicks-corps
1. $\mathbb{E}[X] = \sum_j w_j \lambda_j$ e $\mathbb{E}[X(X - 1)] = \sum_j w_j \lambda_j^2$, per le formule del @thm:poisson-mean-variance per ogni $j$. Il Capitolo 8 dà la formula generale con la varianza condizionata.
2. La parte 1 dà $\operatorname{Var}(X) \ge \mathbb{E}[X]$. La varianza campionaria è leggermente inferiore alla media, quindi i dati non mostrano segni di una dispersione dei rischi. Una piccola dispersione non può essere esclusa con 200 corpo-anni.
3. Confronta le 10 medie di 20 anni ognuna. Sotto un tasso comune di 0.61, ogni media ha varianza $0.61/20$, per il @thm:poisson-mean-variance e la varianza di una media di valori indipendenti (Capitolo 7). Chiediti se le 10 medie sono più disperse di così.
:::
