---
title: Eventi rari nel tempo
source: content/P1-probability/05-discrete-distributions/05-dl-rare-events.md
source_hash: "34431a18"
translator: agent
reviewed_by: ""
---

Le chiamate arrivano a un servizio di assistenza a momenti casuali, circa 3 al minuto. Nessuno decide quando arrivano, e chi chiama agisce in modo indipendente dagli altri. Quante chiamate arrivano in due minuti e quanto si aspetta la prossima chiamata? Questa sezione costruisce un modello di questi momenti casuali a partire dalla legge binomiale e poi ritorna ai calci di cavallo.

## Un modello con intervalli di tempo piccoli

Dividi l'asse del tempo in intervalli di lunghezza $1/n$, dove $n$ è grande. In ogni intervallo si verifica un evento (una chiamata) con probabilità $\lambda / n$, indipendentemente dagli altri intervalli. Trascuriamo la possibilità di due eventi nello stesso intervallo, che è piccola quando $n$ è grande. Quindi gli intervalli sono come infiniti lanci di una moneta con $\mathbb{P}(\text{testa}) = \lambda / n$, come nel @thm:cp-coin-tossing, e il numero $\lambda$ è il numero medio di eventi per unità di tempo.

Sia $N_n(t)$ il numero di eventi nei primi $\lfloor nt \rfloor$ intervalli, cioè fino al tempo $t$. Sia $T_n$ il tempo del primo evento: $T_n = j / n$ quando il primo evento cade nell'intervallo $j$.

::: proposition prop:dl-slots-limit (Conteggi e attese nel modello a intervalli)
Sia $\lambda > 0$ e $t > 0$.

1. $N_n(t) \sim \operatorname{Bin}(\lfloor nt \rfloor, \lambda / n)$, e $\mathbb{P}(N_n(t) = k) \to e^{-\lambda t} (\lambda t)^k / k!$ per $n \to \infty$, per ogni $k$.
2. $n T_n \sim \operatorname{Geom}(\lambda / n)$, e $\mathbb{P}(T_n > t) \to e^{-\lambda t}$ per $n \to \infty$.
3. I conteggi degli eventi in intervalli di tempo disgiunti sono indipendenti.
:::

::: proof
1. Il conteggio è il numero di teste in $\lfloor nt \rfloor$ prove indipendenti, ognuna con probabilità $\lambda / n$. Poiché $nt - 1 < \lfloor nt \rfloor \le nt$, il prodotto $\lfloor nt \rfloor \cdot \lambda / n$ tende a $\lambda t$. Applica ora il @thm:poisson-limit lungo i numeri $m = \lfloor nt \rfloor$.
2. L'intervallo del primo evento è il numero della prova con la prima testa, che è $\operatorname{Geom}(\lambda / n)$. Per l'@eq:dl-geometric-tail, $\mathbb{P}(T_n > t) = \mathbb{P}(n T_n > \lfloor nt \rfloor) = (1 - \lambda / n)^{\lfloor nt \rfloor}$. Come nella dimostrazione del @thm:poisson-limit, $\lfloor nt \rfloor \log(1 - \lambda / n) \to -\lambda t$, quindi questa probabilità tende a $e^{-\lambda t}$.
3. Intervalli di tempo disgiunti contengono insiemi disgiunti di intervalli piccoli, a meno degli intervalli ai loro estremi. Eventi definiti su blocchi di prove indipendenti e disgiunti sono indipendenti, per l'@exr:cp-blocks.
:::

::: lean prop:dl-slots-limit
:::

Quindi nel limite il numero di eventi in un intervallo di lunghezza $t$ è $\operatorname{Poisson}(\lambda t)$, i conteggi in intervalli disgiunti sono indipendenti e l'attesa del primo evento ha coda $e^{-\lambda t}$. Questo limite è il processo di Poisson. Il Capitolo 6 prende il limite dell'attesa e trova la distribuzione esponenziale, l'analoga continua della legge geometrica (@prop:exponential-geometric-limit). La proprietà di assenza di memoria della legge geometrica si conserva nel limite.

Per il servizio di assistenza, $\lambda = 3$ al minuto. Il numero di chiamate in due minuti è $\operatorname{Poisson}(6)$, con media 6. La probabilità di nessuna chiamata per 20 secondi è $e^{-3/3} = e^{-1} \approx 0.37$. Nel modello a intervalli con $n = 10$ intervalli al minuto questa probabilità è $(1 - 0.3)^{3} \approx 0.343$, e con $n = 100$ è $0.97^{33} \approx 0.366$.

## I calci di cavallo

Torniamo ai dati di Bortkiewicz dall'inizio del capitolo [@bortkiewicz1898]. Un corpo d'armata aveva migliaia di soldati e ognuno aveva una piccola probabilità di morire per un calcio in un anno. Se i soldati erano quasi indipendenti, il numero di decessi in un corpo-anno dovrebbe essere vicino a una legge di Poisson. La tabella dà i conteggi dei 200 corpo-anni.

| decessi $k$ | 0 | 1 | 2 | 3 | 4 | totale |
|---|---|---|---|---|---|---|
| corpo-anni | 109 | 65 | 22 | 3 | 1 | 200 |

Per adattare una legge di Poisson, prendiamo il parametro uguale alla media campionaria, perché $\mathbb{E}[X] = \lambda$ (@thm:poisson-mean-variance). Il programma seguente calcola il numero di osservazioni, la media campionaria e la varianza campionaria di una tabella di conteggi.

```go file=examples/P1/horsekick/horsekick.go region=fit
s, s2 := 0.0, 0.0
for k, c := range counts {
    n += c
    s += float64(k * c)      // the total number of events
    s2 += float64(k * k * c) // the sum of the squares
}
mean = s / float64(n)
variance = s2/float64(n) - mean*mean
```

Il numero totale di decessi è $65 + 2 \cdot 22 + 3 \cdot 3 + 4 \cdot 1 = 122$, quindi la media è $122 / 200 = 0.61$. La somma dei quadrati è $65 + 4 \cdot 22 + 9 \cdot 3 + 16 \cdot 1 = 196$, quindi la varianza campionaria è $196 / 200 - 0.61^2 = 0.6079$. La media e la varianza sono quasi uguali, come richiede la legge di Poisson.

Ora calcoliamo i conteggi che $\operatorname{Poisson}(0.61)$ prevede tra 200 corpo-anni. L'ultima cella raccoglie tutti i valori da $m - 1$ in su, così la somma dei conteggi previsti è 200.

```go file=examples/P1/horsekick/horsekick.go region=expected
rest := float64(n)
for k := 0; k < m-1; k++ {
    e[k] = float64(n) * Poisson(lambda, k) // n times P(X = k)
    rest -= e[k]
}
e[m-1] = rest // n times P(X >= m-1)
```

| decessi $k$ | 0 | 1 | 2 | 3 | 4 o più |
|---|---|---|---|---|---|
| osservati | 109 | 65 | 22 | 3 | 1 |
| previsti | 108.67 | 66.29 | 20.22 | 4.11 | 0.71 |

L'accordo è buono in ogni cella. In statistica si misura con la somma di $(\text{osservato} - \text{previsto})^2 / \text{previsto}$ sulle celle. Con le celle per 3 e più decessi unite, in modo che ogni conteggio previsto sia vicino a 5 o superiore, la somma è circa 0.32. Una somma così piccola è tipica quando il modello è corretto. La @fig:dl-rare-events mostra lo stesso confronto.

L'adattamento non dimostra che i calci fossero indipendenti. Mostra che i dati sono in accordo con un modello di molte probabilità piccole e indipendenti, e che la media è sufficiente a descriverle. Questo è il significato del titolo del libro di Bortkiewicz, «la legge dei piccoli numeri».

::: pitfall pit:dl-fit-not-proof (Un buon adattamento non è un meccanismo)
Molti modelli con media 0.61 e molte probabilità piccole indipendenti danno quasi la stessa legge. Quindi l'adattamento di Poisson non può stabilire se ogni soldato avesse la stessa probabilità, o se le probabilità variassero da corpo a corpo ma rimanessero piccole. Quello che l'adattamento esclude è che gli eventi vengano in grandi gruppi: in tal caso la varianza supererebbe la media.
:::

::: check chk:dl-rare-events
1. Gli errori in un testo lungo arrivano con un tasso di 0.5 per pagina, come nel modello a intervalli. Trova la probabilità che 4 pagine non abbiano errori, e il loro numero medio di errori.
2. Nel modello a intervalli, spiega perché i conteggi in $[0, 1]$ e in $[1, 2]$ sono indipendenti, mentre i conteggi in $[0, 2]$ e in $[1, 3]$ non lo sono.
3. Usa la legge adattata $\operatorname{Poisson}(0.61)$ per prevedere il numero di corpo-anni con almeno 2 decessi. Confronta con i dati.
:::
