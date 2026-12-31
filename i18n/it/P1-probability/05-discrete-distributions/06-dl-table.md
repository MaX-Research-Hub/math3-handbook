---
title: Una tabella di distribuzioni discrete
source: content/P1-probability/05-discrete-distributions/06-dl-table.md
source_hash: "011ece61"
translator: agent
reviewed_by: ""
---

Le sei distribuzioni di questo capitolo derivano da un unico modello, una sequenza di prove con successo o insuccesso. Questa sezione raccoglie le loro formule in una tabella e mostra come sono collegate tra loro. Si conclude con una guida per scegliere una distribuzione in un problema.

## La tabella

Nella tabella, $0 < p < 1$ è la probabilità di successo, $q = 1 - p$, e $\lambda > 0$. Per la distribuzione ipergeometrica, $p = K/N$.

| distribuzione | valori $k$ | $\mathbb{P}(X = k)$ | $\mathbb{E}[X]$ | $\operatorname{Var}(X)$ |
|---|---|---|---|---|
| $\operatorname{Ber}(p)$ | $0, 1$ | $p^k q^{1-k}$ | $p$ | $pq$ |
| $\operatorname{Bin}(n, p)$ | $0, \ldots, n$ | $\binom{n}{k} p^k q^{n-k}$ | $np$ | $npq$ |
| $\operatorname{Geom}(p)$ | $1, 2, \ldots$ | $q^{k-1} p$ | $1/p$ | $q/p^2$ |
| $\operatorname{NegBin}(r, p)$ | $r, r+1, \ldots$ | $\binom{k-1}{r-1} p^r q^{k-r}$ | $r/p$ | $rq/p^2$ |
| $\operatorname{Hyp}(N, K, n)$ | $0, \ldots, n$ | $\binom{K}{k}\binom{N-K}{n-k} / \binom{N}{n}$ | $np$ | $npq \frac{N-n}{N-1}$ |
| $\operatorname{Poisson}(\lambda)$ | $0, 1, 2, \ldots$ | $e^{-\lambda} \lambda^k / k!$ | $\lambda$ | $\lambda$ |

Le medie e le varianze derivano dal @thm:binomial-mean-variance, dalla @prop:dl-geometric-mean-variance, dalla @prop:dl-negative-binomial-sum, dalla @prop:dl-hypergeometric-mean-variance e dal @thm:poisson-mean-variance. La varianza $rq/p^2$ della distribuzione binomiale negativa richiede la varianza di una somma di variabili indipendenti, che il Capitolo 7 dimostra. Il Capitolo 9 aggiunge una colonna: la funzione generatrice di ogni distribuzione, che dà tutti i momenti in una volta.

## Come sono collegate le distribuzioni

La @fig:dl-law-table mostra le sei distribuzioni e i legami tra loro.

::: figure fig:dl-law-table {fig=p1-law-table width=1}
Le sei distribuzioni discrete classiche. Una freccia piena da una distribuzione a un'altra significa «una somma di copie indipendenti della prima ha la seconda distribuzione». Una freccia tratteggiata significa «la prima distribuzione tende alla seconda in un limite». Un segno di uguaglianza indica un caso particolare.
:::

1. Una variabile di Bernoulli è il caso binomiale con $n = 1$: $\operatorname{Ber}(p) = \operatorname{Bin}(1, p)$. Una somma di $n$ variabili $\operatorname{Ber}(p)$ indipendenti è $\operatorname{Bin}(n, p)$.
2. La distribuzione geometrica è il caso della binomiale negativa con $r = 1$: $\operatorname{Geom}(p) = \operatorname{NegBin}(1, p)$. Gli intervalli tra i successi sono indipendenti e geometrici, quindi il tempo dell'$r$-esimo successo è una somma di $r$ variabili $\operatorname{Geom}(p)$ indipendenti.
3. Le distribuzioni binomiale e binomiale negativa descrivono le stesse prove da due punti di vista. Se $X_n$ è il numero di successi in $n$ prove e $T_r$ è il tempo dell'$r$-esimo successo, gli eventi $\{X_n \ge r\}$ e $\{T_r \le n\}$ sono uguali.
4. La distribuzione ipergeometrica tende alla distribuzione binomiale quando l'urna cresce e $K/N \to p$ (@prop:hypergeometric-binomial-limit).
5. La distribuzione binomiale tende alla distribuzione di Poisson per $n \to \infty$ e $np \to \lambda$ (@thm:poisson-limit).
6. Una somma di variabili di Poisson indipendenti è di nuovo di Poisson, con la somma delle medie. L'@exr:dl-poisson-sum lo dimostra.

La parte 3 trasforma una domanda sull'attesa in una domanda sul conteggio. Per esempio, il terzo sei di un dado arriva entro il decimo lancio esattamente quando in dieci lanci escono almeno tre sei. Quindi $\mathbb{P}(T_3 \le 10) = \mathbb{P}(X_{10} \ge 3)$, con $X_{10} \sim \operatorname{Bin}(10, 1/6)$, e questo vale circa 0.225.

## Scegliere una distribuzione

In un problema, poni tre domande sull'esperimento.

1. Il numero di prove è fisso, oppure si aspetta un successo? Un numero fisso di prove suggerisce la distribuzione binomiale. Un'attesa suggerisce la distribuzione geometrica o quella binomiale negativa.
2. Le prove sono indipendenti con la stessa probabilità? Le estrazioni senza reimmissione da una popolazione piccola non lo sono, e danno la distribuzione ipergeometrica.
3. Le prove sono numerose e i successi rari, in modo che sia nota solo la media? Allora usa la distribuzione di Poisson.

::: pitfall pit:dl-wrong-law (Usare una distribuzione fuori dal suo modello)
Ogni distribuzione nella tabella è un teorema su un modello, non una descrizione di dati. Il numero di maschi in famiglie con 4 figli non è esattamente $\operatorname{Bin}(4, 1/2)$: la probabilità di un maschio è vicina a 0.51 e può variare da famiglia a famiglia. Prima di usare una distribuzione, verifica che il suo modello sia adatto all'esperimento.
:::

::: check chk:dl-table
1. Quale distribuzione descrive ogni conteggio? (a) Il numero di lanci di un dado fino al primo sei. (b) Il numero di cuori in una mano di 5 carte. (c) Il numero di errori di stampa in un libro di 300 pagine. (d) Il numero di teste in 20 lanci di una moneta.
2. Usa la parte 3 dell'elenco sopra per scrivere $\mathbb{P}(T_2 > 5)$ per il tempo $T_2$ della seconda testa di una moneta equilibrata come probabilità binomiale, e calcolala.
3. Una variabile ha media 4 e varianza 4. Quali distribuzioni della tabella può avere?
:::
