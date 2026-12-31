---
title: Geometrica e binomiale negativa
source: content/P1-probability/05-discrete-distributions/02-dl-geometric.md
source_hash: "d7545783"
translator: agent
reviewed_by: ""
---

In un gioco da tavolo puoi iniziare solo dopo aver ottenuto un sei. Hai lanciato sei volte e non è uscito nessun sei. Adesso il sei deve uscire? Molti giocatori lo pensano. Questa sezione mostra in che senso preciso si sbagliano: l'attesa che resta ha la stessa legge dell'attesa dall'inizio. La legge dell'attesa è geometrica e la mancanza di memoria è la proprietà che la distingue.

## Il primo successo

Fai delle prove indipendenti con probabilità di successo $p$, con $0 < p \le 1$, e sia $T$ il numero della prova con il primo successo. L'evento $\{T = n\}$ richiede insuccessi nelle prove $1, \ldots, n - 1$ e un successo alla prova $n$. Per indipendenza la sua probabilità è $(1 - p)^{n-1} p$. Il Capitolo 2 ha mostrato che $T$ è finita con probabilità 1 (@sec:cp-first-head).

::: definition def:geometric (Distribuzione geometrica)
Sia $0 < p \le 1$. Una variabile aleatoria $T$ ha la **distribuzione geometrica** con parametro $p$ se
$$ \mathbb{P}(T = n) = (1 - p)^{n - 1} p , \qquad n = 1, 2, 3, \ldots $$
Scrivi $T \sim \operatorname{Geom}(p)$.
:::

::: lean def:geometric
:::

Le probabilità formano una progressione geometrica di ragione $1 - p$, da cui il nome. La loro somma è $p / (1 - (1 - p)) = 1$ per la serie geometrica @eq:ser-geometric. Anche la coda ha una forma semplice: $T > n$ significa che le prime $n$ prove sono tutte insuccessi, quindi
$$ \mathbb{P}(T > n) = (1 - p)^n , \qquad n = 0, 1, 2, \ldots $$ {#eq:dl-geometric-tail}

::: proposition prop:dl-geometric-mean-variance (Media e varianza della legge geometrica)
Se $T \sim \operatorname{Geom}(p)$, allora $\mathbb{E}[T] = \dfrac{1}{p}$ e $\operatorname{Var}(T) = \dfrac{1 - p}{p^2}$.
:::

::: proof
Sia $q = 1 - p$. Per la formula della coda (@prop:tail-formula) e l'@eq:dl-geometric-tail,
$$ \mathbb{E}[T] = \sum_{n \ge 1} \mathbb{P}(T \ge n) = \sum_{n \ge 1} q^{n-1} = \frac{1}{1 - q} = \frac1p . $$
Per la varianza, deriva due volte la serie di potenze $\sum_{n \ge 0} x^n = (1 - x)^{-1}$ su $(-1, 1)$, termine a termine (@thm:power-series-differentiable): $\sum_{n \ge 2} n(n-1) x^{n-2} = 2 (1 - x)^{-3}$. Con $x = q$, si ottiene
$$ \mathbb{E}[T(T-1)] = \sum_{n \ge 2} n(n-1) q^{n-1} p = pq \cdot \frac{2}{p^3} = \frac{2q}{p^2} . $$
Quindi $\operatorname{Var}(T) = \mathbb{E}[T(T-1)] + \mathbb{E}[T] - \mathbb{E}[T]^2 = \frac{2q}{p^2} + \frac{p}{p^2} - \frac{1}{p^2} = \frac{q}{p^2}$, poiché $2q + p - 1 = q$. Per $p = 1$ le due formule danno 1 e 0, come deve essere.
:::

::: lean prop:dl-geometric-mean-variance
:::

Con un dado equilibrato il primo sei richiede in media 6 lanci, e la deviazione standard dell'attesa è $\sqrt{30} \approx 5.5$ lanci. La dispersione è grande: per l'@eq:dl-geometric-tail la probabilità che 12 lanci non diano nessun sei è $(\frac56)^{12} \approx 0.11$.

## Nessuna memoria

Torniamo ora al gioco da tavolo. Sapendo che i primi $m$ lanci non hanno prodotto nessun sei, qual è la probabilità che nemmeno i successivi $n$ lanci producano un sei?

::: definition def:memoryless (Senza memoria)
Una variabile aleatoria $T$ a valori in $\{1, 2, 3, \ldots\}$ è **senza memoria** se
$$ \mathbb{P}(T > m + n \mid T > m) = \mathbb{P}(T > n) $$
per tutti gli interi $m, n \ge 0$ con $\mathbb{P}(T > m) > 0$.
:::

::: lean def:memoryless
:::

::: theorem thm:geometric-memoryless (La legge geometrica non ha memoria)
Se $T \sim \operatorname{Geom}(p)$ con $0 < p < 1$, allora $T$ è senza memoria. Inoltre, per $m \ge 0$, la legge condizionata di $T - m$ dato $T > m$ è di nuovo $\operatorname{Geom}(p)$.
:::

::: proof
Sia $q = 1 - p$. L'evento $\{T > m + n\}$ è contenuto in $\{T > m\}$, quindi per l'@eq:dl-geometric-tail
$$ \mathbb{P}(T > m + n \mid T > m) = \frac{\mathbb{P}(T > m + n)}{\mathbb{P}(T > m)} = \frac{q^{m+n}}{q^m} = q^n = \mathbb{P}(T > n) . $$
Per la seconda affermazione, prendi $k \ge 1$. Allora $\mathbb{P}(T - m = k \mid T > m) = \mathbb{P}(T = m + k) / \mathbb{P}(T > m) = q^{m+k-1} p / q^m = q^{k-1} p$.
:::

::: lean thm:geometric-memoryless
:::

Quindi dopo sei lanci senza sei, la probabilità che nei sei lanci successivi non esca un sei è $(\frac56)^6 \approx 0.33$, la stessa dell'inizio. Il dado non ha memoria e l'attesa ricomincia da zero dopo ogni insuccesso. La @fig:dl-geometric lo mostra con un'immagine: taglia le prime $m$ barre, sposta le altre di $m$ posizioni verso sinistra e moltiplicale per il fattore $1 / \mathbb{P}(T > m)$. Il risultato è la legge originale. Tra le leggi su $\{1, 2, 3, \ldots\}$ solo le leggi geometriche hanno questa proprietà (@exr:dl-memoryless-characterization).

::: figure fig:dl-geometric {fig=p1-geometric width=1}
La legge geometrica con $p = 0.3$. (a) Le probabilità $\mathbb{P}(T = n) = 0.7^{n-1} \cdot 0.3$; le barre per $n > 3$ sono più scure. (b) Le barre più scure spostate di 3 posizioni verso sinistra e divise per $\mathbb{P}(T > 3) = 0.343$: danno la legge di $T - 3$ dato $T > 3$ e coincidono con le barre del riquadro (a).
:::

Un controesempio: la durata di uno pneumatico in anni. Uno pneumatico che ha girato per cinque anni è usurato, e la probabilità che ceda nell'anno successivo è più alta di quella di uno pneumatico nuovo. La sua durata ha memoria. La legge geometrica e la sua versione continua, la legge esponenziale del Capitolo 6, sono adatte ai tempi di attesa di eventi che non invecchiano. Sono esempi un sei con un dado, un difetto prodotto da una macchina che non si usura e il decadimento di un atomo.

## L'r-esimo successo

Fissa un intero $r \ge 1$ e sia $N_r$ il numero della prova con l'$r$-esimo successo. Quindi $N_1 = T$. L'evento $\{N_r = n\}$, per $n \ge r$, richiede esattamente $r - 1$ successi nelle prime $n - 1$ prove e un successo alla prova $n$. Questi due eventi dipendono da prove diverse, quindi sono indipendenti, e
$$ \mathbb{P}(N_r = n) = \binom{n-1}{r-1} p^{r-1} (1 - p)^{n - r} \cdot p . $$

::: definition def:negative-binomial (Distribuzione binomiale negativa)
Sia $r \ge 1$ un intero e $0 < p \le 1$. Una variabile aleatoria $N$ ha la **distribuzione binomiale negativa** con parametri $r$ e $p$ se
$$ \mathbb{P}(N = n) = \binom{n - 1}{r - 1} p^r (1 - p)^{n - r} , \qquad n = r, r + 1, r + 2, \ldots $$
Scrivi $N \sim \operatorname{NegBin}(r, p)$.
:::

::: lean def:negative-binomial
:::

Perché la somma di questi numeri è 1? Gli eventi $\{N_r = n\}$ per $n \ge r$ sono disgiunti e la loro unione è l'evento «ci sono almeno $r$ successi». I successi $H_1, H_2, \ldots$ sono indipendenti con $\sum_n \mathbb{P}(H_n) = \infty$. Quindi per il secondo lemma di Borel e Cantelli (@thm:borel-cantelli-second) si verificano infiniti successi con probabilità 1, e l'unione ha probabilità 1. Il nome deriva da una serie: l'identità $\sum_{n \ge r} \binom{n-1}{r-1} q^{n-r} = (1 - q)^{-r}$ è la serie binomiale del @thm:binomial-series con esponente negativo $-r$.

::: proposition prop:dl-negative-binomial-sum (L'r-esimo successo è una somma di r attese)
Sia $G_1 = N_1$ e $G_j = N_j - N_{j-1}$ per $j \ge 2$ le attese tra successi consecutivi. Ogni $G_j$ ha legge $\operatorname{Geom}(p)$. Quindi $N_r = G_1 + \cdots + G_r$ e $\mathbb{E}[N_r] = r / p$.
:::

::: proof
Sia $j \ge 2$, $m \ge 1$ e $k \ge 1$. L'evento $\{N_{j-1} = m\}$ dipende dalle prove $1, \ldots, m$. Se questo evento si verifica, $G_j = k$ significa insuccessi nelle prove $m + 1, \ldots, m + k - 1$ e un successo alla prova $m + k$, un evento che dipende da altre prove. Per indipendenza, $\mathbb{P}(N_{j-1} = m, \, G_j = k) = \mathbb{P}(N_{j-1} = m) \, q^{k-1} p$, con $q = 1 - p$. Somma su $m$; gli eventi $\{N_{j-1} = m\}$ hanno probabilità totale 1, quindi $\mathbb{P}(G_j = k) = q^{k-1} p$. La somma $N_r = G_1 + \cdots + G_r$ è telescopica e la linearità con la @prop:dl-geometric-mean-variance dà $\mathbb{E}[N_r] = r/p$.
:::

::: lean prop:dl-negative-binomial-sum
:::

Lo stesso argomento mostra che le attese $G_1, \ldots, G_r$ sono variabili aleatorie indipendenti. Il Capitolo 7 rende preciso questo fatto e mostra che le varianze di variabili indipendenti si sommano. Allora $\operatorname{Var}(N_r) = r (1 - p) / p^2$. La @fig:dl-negative-binomial mostra la legge per tre valori di $r$. Al crescere di $r$, la somma di $r$ attese si allarga e prende la forma di una campana, come già faceva la legge binomiale.

::: figure fig:dl-negative-binomial {fig=p1-negative-binomial width=1}
La legge binomiale negativa $\operatorname{NegBin}(r, 0.4)$ del numero della prova con l'$r$-esimo successo, per (a) $r = 1$, (b) $r = 3$ e (c) $r = 6$. La linea tratteggiata indica la media $r / 0.4$. La legge con $r = 1$ è geometrica.
:::

::: example ex:dl-third-six (Un esempio svolto: il terzo sei)
Si lancia un dado equilibrato fino al terzo sei. La probabilità che servano esattamente 10 lanci è
$$ \mathbb{P}(N_3 = 10) = \binom{9}{2} \Big(\frac16\Big)^3 \Big(\frac56\Big)^7 = 36 \cdot \frac{5^7}{6^{10}} \approx 0.047 . $$
Il numero medio di lanci è $3 \cdot 6 = 18$ e la deviazione standard è $\sqrt{3 \cdot \frac56 \cdot 36} = \sqrt{90} \approx 9.5$.
:::

::: pitfall pit:dl-geometric-conventions (Due convenzioni)
Alcuni libri contano i insuccessi prima del primo successo, $T - 1$, con valori $0, 1, 2, \ldots$ e probabilità $q^k p$. La sua media è $\frac{q}{p}$, non $\frac1p$. La `geometricMeasure` di Mathlib usa questa convenzione. Allo stesso modo, la legge binomiale negativa a volte conta i insuccessi prima dell'$r$-esimo successo. Prima di usare una formula, controlla quale variabile descrive.
:::

::: check chk:dl-geometric
1. Un giocatore di basket segna un tiro libero con probabilità 0.8, in modo indipendente a ogni tentativo. Trova la probabilità che il primo errore avvenga al quinto tiro e il numero medio di tiri fino al primo errore.
2. Sia $T \sim \operatorname{Geom}(p)$. Trova $\mathbb{P}(T > 10 \mid T > 4)$ e $\mathbb{P}(T \text{ è pari})$.
3. Dimostra che la legge $\operatorname{NegBin}(1, p)$ è $\operatorname{Geom}(p)$.
:::
