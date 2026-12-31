---
title: Esercizi
source: content/P1-probability/05-discrete-distributions/exercises.md
source_hash: "e82d1a11"
translator: agent
reviewed_by: ""
---

::: exercise exr:dl-classic {level=1}
Indica la legge in ogni punto, poi calcola la probabilità.

1. Almeno 2 teste in 6 lanci di una moneta equilibrata.
2. Esattamente 4 sei in 10 lanci di un dado equilibrato.
3. Il primo sei esce al quarto lancio di un dado equilibrato.
4. $X \ge 3$, dove $X$ è il numero di gol in una partita di calcio, modellato come $\operatorname{Poisson}(1.5)$.
:::

::: exercise exr:dl-lotto-prizes {level=1}
Nel lotto dell'@ex:dl-lotto, un giocatore vince un premio se indovina almeno 3 dei numeri estratti.

1. Trova le probabilità di avere esattamente 4 e esattamente 5 numeri indovinati.
2. Trova la probabilità di vincere un premio.
3. Trova il numero medio di numeri indovinati, con la @prop:dl-hypergeometric-mean-variance.
:::

::: exercise exr:dl-which-law {level=1}
Indica la legge e i suoi parametri per ogni variabile aleatoria, oppure spiega perché nessuna delle sei leggi si adatta.

1. Il numero di carte rosse in 8 carte pescate da un mazzo di 52.
2. Il numero di lanci di una moneta fino alla quinta testa.
3. Il numero di mancini tra 40 persone scelte a caso in una grande città, dove il 10% delle persone è mancino.
4. Il numero di meteoriti più grandi di 1 kg che cadono in un paese in un anno.
5. Il numero di lanci di una moneta fino alla seconda volta che escono due teste di fila.
6. L'indicatrice del fatto che una lampadina scelta a caso dalla scatola dell'@ex:dl-lotto sia difettosa.
:::

::: exercise exr:dl-typos-book {level=1}
Un libro ha 300 pagine. Il numero di refusi su ogni pagina è $\operatorname{Poisson}(0.4)$, e le pagine sono indipendenti.

1. Trova la probabilità che una pagina non abbia refusi.
2. Trova la legge e la media del numero di pagine senza refusi.
3. Trova la probabilità che una pagina abbia almeno 2 refusi.
:::

::: exercise exr:dl-binomial-indicators {level=2}
Sia $X = I_1 + \cdots + I_n$ il numero di successi in $n$ prove indipendenti, dove $I_i$ è l'indicatrice di un successo alla prova $i$, e $\mathbb{P}(I_i = 1) = p$.

1. Usa il @thm:linearity-expectation per dimostrare che $\mathbb{E}[X] = np$.
2. Dimostra che $\mathbb{E}[I_i I_j] = p^2$ per $i \ne j$ e $\mathbb{E}[I_i^2] = p$.
3. Sviluppa $X^2$ e dimostra che $\operatorname{Var}(X) = np(1-p)$. Confronta con la dimostrazione del @thm:binomial-mean-variance.
:::

::: exercise exr:dl-memoryless-characterization {level=2}
Sia $N$ una variabile aleatoria a valori in $\{1, 2, 3, \ldots\}$ con $\mathbb{P}(N > 1) < 1$. Supponi che $N$ sia senza memoria: $\mathbb{P}(N > m + n \mid N > m) = \mathbb{P}(N > n)$ per ogni $m, n \ge 0$ con $\mathbb{P}(N > m) > 0$.

1. Sia $q = \mathbb{P}(N > 1)$. Dimostra che $\mathbb{P}(N > n) = q^n$ per ogni $n \ge 0$.
2. Concludi che $N \sim \operatorname{Geom}(1 - q)$, con il caso $q = 0$ in cui $N = 1$.
3. Dimostra che una variabile a valori in $\{0, 1, 2, \ldots\}$ con $\mathbb{P}(N = 0) > 0$ non può avere questa proprietà se non è costante uguale a 0.
:::

::: exercise exr:dl-poisson-mode {level=2}
1. Sia $X \sim \operatorname{Bin}(n, p)$. Calcola il rapporto $\mathbb{P}(X = k) / \mathbb{P}(X = k - 1)$ e usalo per dimostrare di nuovo la @prop:dl-binomial-mode.
2. Sia $X \sim \operatorname{Poisson}(\lambda)$. Trova il valore di $\lambda$ che rende $\mathbb{P}(X = k)$ massimo, per un $k \ge 1$ fissato.
3. Un conteggio segue una $\operatorname{Poisson}(\lambda)$ e si osserva il valore 3. Quale $\lambda$ rende questa osservazione più probabile?
:::

::: exercise exr:dl-geometric-variance {level=2}
Sia $N \sim \operatorname{Geom}(p)$.

1. Trova $\mathbb{E}[N(N-1)]$ derivando due volte la serie geometrica, e ricava $\operatorname{Var}(N)$.
2. Trova di nuovo $\mathbb{E}[N^2]$ con la formula $\mathbb{E}[N^2] = \sum_{n \ge 1} (2n - 1) \mathbb{P}(N \ge n)$ dell'@exr:exp-tail-moments.
3. Per quali valori di $p$ la deviazione standard di $N$ è maggiore della sua media?
:::

::: exercise exr:dl-hypergeometric-symmetry {level=2}
1. Dimostra che $\operatorname{Hyp}(N, K, n)$ e $\operatorname{Hyp}(N, n, K)$ sono la stessa legge, con un calcolo sui coefficienti binomiali.
2. Spiega l'uguaglianza senza calcolo: colora di rosso $K$ palline su $N$ e segnane $n$ come estratte.
3. Verifica che la formula della varianza nella @prop:dl-hypergeometric-mean-variance è simmetrica in $K$ e $n$.
:::

::: exercise exr:dl-lean-poisson-limit {level=2 lean=true}
Mathlib enuncia il limite di Poisson per numeri reali $p_n$ con $n p_n \to r$ come teorema `ProbabilityTheory.tendsto_choose_mul_pow_of_tendsto_mul_atTop`. Prende $k$ come argomento esplicito. Completa la dimostrazione e confronta l'enunciato con il @thm:poisson-limit. Quale ipotesi del libro manca?

```lean
open Filter Topology ProbabilityTheory

example (p : ℕ → ℝ) (r : ℝ) (k : ℕ)
    (hr : Tendsto (fun n : ℕ => (n : ℝ) * p n) atTop (𝓝 r)) :
    Tendsto (fun n : ℕ => (n.choose k : ℝ) * p n ^ k * (1 - p n) ^ (n - k)) atTop
      (𝓝 (Real.exp (-r) * r ^ k / k.factorial)) := by
  sorry
```
:::

::: lean exr:dl-lean-poisson-limit
:::

::: exercise exr:dl-horsekick-compute {level=2 compute=true}
Questo esercizio usa il pacchetto `examples/P1/horsekick`.

1. Esegui `Fit` ed `Expected` sulla tabella `Deaths` e controlla i numeri della @sec:dl-rare-events.
2. Scrivi una funzione che calcoli la somma di $(\text{osservato} - \text{previsto})^2 / \text{previsto}$ sulle celle $0$, $1$, $2$ e «3 o più».
3. Simula 10000 tabelle di 200 corpo-anni da $\operatorname{Poisson}(0.61)$, riesegui l'adattamento su ognuna e calcola la relativa somma. Quale frazione delle somme è almeno pari al valore 0.32 dei dati reali? Che cosa ci dice questa frazione sull'adattamento?
:::

::: exercise exr:dl-poisson-sum {level=3}
Siano $X \sim \operatorname{Poisson}(\lambda)$ e $Y \sim \operatorname{Poisson}(\mu)$ indipendenti.

1. Dimostra che $X + Y \sim \operatorname{Poisson}(\lambda + \mu)$. Usa $\mathbb{P}(X + Y = n) = \sum_{k=0}^{n} \mathbb{P}(X = k) \mathbb{P}(Y = n - k)$ e la formula del binomio.
2. Dimostra che la legge condizionata di $X$ dato $X + Y = n$ è $\operatorname{Bin}\big(n, \frac{\lambda}{\lambda + \mu}\big)$.
3. Spiega la parte 1 con il modello a intervalli della @sec:dl-rare-events.
:::

::: exercise exr:dl-poisson-thinning {level=3}
Il numero $N$ di clienti che entrano in un negozio in un giorno è $\operatorname{Poisson}(\lambda)$. Ogni cliente acquista qualcosa con probabilità $p$, indipendentemente dagli altri e da $N$. Sia $B$ il numero di acquirenti e $L = N - B$ il numero degli altri.

1. Dimostra che $\mathbb{P}(B = b, L = l) = \mathbb{P}(N = b + l) \binom{b + l}{b} p^b (1 - p)^l$.
2. Dimostra che $B \sim \operatorname{Poisson}(\lambda p)$, $L \sim \operatorname{Poisson}(\lambda (1 - p))$, e che $B$ e $L$ sono indipendenti.
3. Spiega perché l'indipendenza di $B$ e $L$ è sorprendente. Vale anche quando $N$ è un numero fisso?
:::

::: exercise exr:dl-matchbox {level=3 source=feller1968}
Un uomo porta due scatole di fiammiferi, una per tasca, e ogni scatola contiene inizialmente $M$ fiammiferi. Ogni volta che gli serve un fiammifero, sceglie una tasca a caso, con probabilità $\frac12$ per ognuna, indipendentemente dal passato. Un giorno prende una scatola e la trova vuota [@feller1968].

1. Dimostra che l'altra scatola contiene allora $r$ fiammiferi, per $r = 0, 1, \ldots, M$, con probabilità $u_r = \binom{2M - r}{M} 2^{-(2M - r)}$. Usa la legge binomiale negativa per le scelte di una tasca.
2. Calcola $u_0$ per $M = 50$.
3. Dimostra che $\sum_r u_r = 1$ senza calcolare la somma, usando il significato delle $u_r$.
:::

::: exercise exr:dl-binomial-parity {level=3}
Sia $X \sim \operatorname{Bin}(n, p)$.

1. Sviluppa $(q + p)^n$ e $(q - p)^n$, con $q = 1 - p$, e dimostra che $\mathbb{P}(X \text{ è pari}) = \frac12 \big(1 + (1 - 2p)^n\big)$.
2. Trova il limite per $n \to \infty$ con $p \in (0, 1)$ fissato. Che cosa succede per $p = 1$?
3. Sia $X \sim \operatorname{Poisson}(\lambda)$. Trova $\mathbb{P}(X \text{ è pari})$ nello stesso modo e confronta con il limite della parte 1 con $p = \lambda / n$.
:::

::: exercise exr:dl-horse-kicks-corps {level=4 source=bortkiewicz1898}
Bortkiewicz ha riunito i dati di 10 corpi d'armata su 20 anni [@bortkiewicz1898]. Se i corpi avessero avuto rischi diversi, il conteggio di un corpo-anno sarebbe una miscela di leggi di Poisson.

1. Sia $\Lambda$ un tasso casuale a valori $\lambda_1, \ldots, \lambda_m$ e probabilità $w_1, \ldots, w_m$. Condizionando a $\Lambda = \lambda_j$, sia $X$ una $\operatorname{Poisson}(\lambda_j)$. Dimostra che $\mathbb{E}[X] = \mathbb{E}[\Lambda]$ e $\operatorname{Var}(X) = \mathbb{E}[\Lambda] + \operatorname{Var}(\Lambda)$.
2. I dati hanno media campionaria 0.61 e varianza campionaria 0.6079. Che cosa suggerisce la parte 1 sulla dispersione dei rischi tra i corpi?
3. Trova la tabella di Bortkiewicz per corpo e per anno, nel libro o in uno studio successivo. Adatta una legge di Poisson a ogni corpo e discuti se i corpi sono diversi tra loro. Una risposta completa richiede un test di un corso di statistica, quindi esponi il tuo ragionamento e i suoi limiti.
:::

## Parliamone

- Spiega a qualcuno perché il conteggio dei decessi per calci di cavallo, un evento raro con molte cause, può seguire una formula semplice. Che cosa dovrebbe cambiare perché la formula non valga più?
- Discuti con un compagno: una lotteria dà un premio a chi indovina esattamente 3 numeri, con probabilità di circa 1 su 57. È una buona scommessa un biglietto che costa 2 euro e ne paga 10 per 3 numeri indovinati? Che cos'altro serve sapere?
- Trova nelle notizie dei conteggi di eventi rari: incidenti, gol, terremoti o guasti ai server. Confronta la media e la varianza dei conteggi e stabilisci se una legge di Poisson potrebbe adattarsi.
- Spiega a qualcuno che non conosce la probabilità perché la probabilità del primo sei al decimo lancio non dipende dai nove lanci andati male prima, e perché molti giocatori credono invece che dipenda.
- Piccolo progetto: conta i refusi, oppure le occorrenze di una parola rara, su 50 pagine di un libro. Adatta una legge di Poisson e confronta i conteggi osservati con quelli previsti in una tabella.
