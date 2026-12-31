---
title: Ipergeometrica
source: content/P1-probability/05-discrete-distributions/03-dl-hypergeometric.md
source_hash: "92c6c20d"
translator: agent
reviewed_by: ""
---

Una fabbrica spedisce scatole di 100 lampadine. Chi compra prova 10 lampadine di ogni scatola, scelte a caso, e accetta la scatola se tutte e 10 funzionano. Una scatola ha 5 lampadine difettose. Qual è la probabilità che la scatola sia accettata? Le prove sono estrazioni senza reimmissione: una lampadina già provata non si prova di nuovo. Quindi le estrazioni non sono indipendenti e il numero di lampadine difettose nel campione non è binomiale. Questa sezione ne dà la legge e mostra quando la legge binomiale è ancora una buona approssimazione.

## Estrazione senza reimmissione

Un'urna contiene $N$ palline, di cui $K$ sono rosse. Estraiamo $n \le N$ palline a caso senza reimmissione, in modo che ognuno dei $\binom{N}{n}$ insiemi di $n$ palline abbia la stessa probabilità. Sia $X$ il numero di palline rosse estratte. Un insieme con esattamente $k$ palline rosse è composto da $k$ delle $K$ palline rosse e $n - k$ delle $N - K$ altre. Quindi di questi insiemi ce ne sono $\binom{K}{k} \binom{N-K}{n-k}$.

::: definition def:hypergeometric (Legge ipergeometrica)
Siano $N \ge 1$, $0 \le K \le N$ e $1 \le n \le N$ numeri interi. Una variabile aleatoria $X$ ha la **legge ipergeometrica** con parametri $N$, $K$ e $n$ se
$$ \mathbb{P}(X = k) = \frac{\binom{K}{k} \binom{N - K}{n - k}}{\binom{N}{n}} , \qquad k = 0, 1, \ldots, n , $$
con la convenzione $\binom{a}{b} = 0$ per $b > a$. Scrivi $X \sim \operatorname{Hyp}(N, K, n)$.
:::

::: lean def:hypergeometric
:::

La convenzione rende la probabilità pari a 0 quando $k > K$ oppure $n - k > N - K$, cioè quando l'urna ha troppo poche palline di un colore. La somma delle probabilità è 1, perché gli insiemi di $n$ palline si suddividono secondo il loro numero di palline rosse. La @fig:dl-hypergeometric-urn mostra un'urna e la legge del numero di palline rosse.

::: figure fig:dl-hypergeometric-urn {fig=p1-hypergeometric-urn width=1}
Estrazione senza reimmissione. (a) Un'urna con $N = 20$ palline, di cui $K = 8$ rosse (scure); un'estrazione di $n = 5$ palline è cerchiata. (b) La legge $\operatorname{Hyp}(20, 8, 5)$ del numero di palline rosse estratte (barre) e la legge $\operatorname{Bin}(5, 0.4)$ delle estrazioni con reimmissione (punti). La legge ipergeometrica è un po' più stretta.
:::

::: example ex:dl-lotto (Esempi: un lotto e una scatola di lampadine)
1. In un lotto sono estratti 6 numeri tra 1 e 49, e un giocatore ha scelto 6 numeri. Il numero dei numeri del giocatore tra quelli estratti ha legge $\operatorname{Hyp}(49, 6, 6)$: l'urna contiene 49 numeri e i 6 scelti sono «rossi». La probabilità di indovinare esattamente 3 numeri è $\binom63 \binom{43}{3} / \binom{49}{6} \approx 0.0177$, e la probabilità di tutti e 6 è $1 / 13\,983\,816$.
2. Nella scatola di lampadine, il numero di lampadine difettose nel campione ha legge $\operatorname{Hyp}(100, 5, 10)$. Chi compra accetta la scatola con probabilità $\binom{95}{10} / \binom{100}{10} \approx 0.584$. Con reimmissione, il conteggio sarebbe $\operatorname{Bin}(10, 0.05)$ e la probabilità di nessuna lampadina difettosa sarebbe $0.95^{10} \approx 0.599$.
:::

## Media e varianza

Consideriamo le palline nell'ordine in cui sono estratte. Allora ognuna delle $N (N-1) \cdots (N - n + 1)$ estrazioni ordinate ha la stessa probabilità. Sia $I_i$ l'indicatrice dell'evento «la $i$-esima pallina estratta è rossa», così che $X = I_1 + \cdots + I_n$. Le indicatrici non sono indipendenti, ma la linearità non richiede indipendenza.

::: proposition prop:dl-hypergeometric-mean-variance (Valore atteso e varianza della legge ipergeometrica)
Sia $X \sim \operatorname{Hyp}(N, K, n)$ e sia $p = K / N$. Allora
$$ \mathbb{E}[X] = np \qquad \text{e} \qquad \operatorname{Var}(X) = np(1 - p) \, \frac{N - n}{N - 1} , $$
dove l'ultimo fattore si legge 1 quando $N = 1$.
:::

::: proof
Per simmetria, la $i$-esima pallina estratta ha la stessa probabilità di essere ognuna delle $N$ palline: scambiare i ruoli delle posizioni $1$ e $i$ trasforma le estrazioni ordinate in se stesse in modo biunivoco. Quindi $\mathbb{P}(I_i = 1) = K / N = p$, e $\mathbb{E}[X] = np$ per il @thm:linearity-expectation. Allo stesso modo, per $i \ne j$, la coppia formata dalla $i$-esima e dalla $j$-esima pallina ha la stessa probabilità di essere ognuna delle $N(N-1)$ coppie ordinate di palline distinte. Quindi $\mathbb{E}[I_i I_j] = \mathbb{P}(I_i = I_j = 1) = \frac{K(K-1)}{N(N-1)}$. Ora $X(X - 1) = X^2 - X = \sum_{i \ne j} I_i I_j$, perché $I_i^2 = I_i$. Ci sono $n(n-1)$ coppie ordinate $i \ne j$, quindi
$$ \mathbb{E}[X(X-1)] = n(n-1) \frac{K(K-1)}{N(N-1)} = n(n-1) \, p \, \frac{K - 1}{N - 1} . $$
Allora $\operatorname{Var}(X) = \mathbb{E}[X(X-1)] + np - n^2 p^2$. Raccogliendo $np$ e portando il resto a denominatore $N - 1$:
$$ \operatorname{Var}(X) = np \Big( \frac{(n - 1)(K - 1) + (N - 1) - np(N - 1)}{N - 1} \Big) . $$
Con $K = pN$ il numeratore è $nK - n - K + 1 + N - 1 - npN + np = N - n - K + np = (N - n)(1 - p)$. Questo dà la formula.
:::

::: lean prop:dl-hypergeometric-mean-variance
:::

La media è la stessa che per le estrazioni con reimmissione. La varianza è minore del fattore $\frac{N - n}{N - 1}$, detto correzione per popolazione finita. Senza reimmissione, ogni pallina rossa estratta rende la pallina rossa successiva meno probabile, e il conteggio è meno disperso. Se estraiamo tutte le $N$ palline, il fattore è 0: allora $X = K$ con certezza.

## Quando l'urna è grande

Se l'urna contiene un milione di palline e ne estraiamo dieci, fa poca differenza rimettere dentro le palline o no. L'enunciato seguente lo dice in modo preciso.

::: proposition prop:hypergeometric-binomial-limit (La legge ipergeometrica tende alla legge binomiale)
Fissa $n \ge 1$ e $0 \le k \le n$. Per ogni $N$ sia $X_N \sim \operatorname{Hyp}(N, K_N, n)$ e supponi che $K_N / N \to p$ per $N \to \infty$. Allora
$$ \lim_{N \to \infty} \mathbb{P}(X_N = k) = \binom{n}{k} p^k (1 - p)^{n - k} . $$
:::

::: proof
Scrivi $(a)_j = a(a-1) \cdots (a - j + 1)$ per il prodotto decrescente di $j$ fattori. Poiché $\binom{a}{j} = (a)_j / j!$,
$$ \mathbb{P}(X_N = k) = \frac{(K_N)_k}{k!} \cdot \frac{(N - K_N)_{n-k}}{(n-k)!} \cdot \frac{n!}{(N)_n} = \binom{n}{k} \frac{(K_N)_k \, (N - K_N)_{n-k}}{(N)_n} . $$
Spezza $(N)_n$ nei suoi primi $k$ fattori e negli ultimi $n - k$ fattori. Allora la frazione è un prodotto di $n$ rapporti:
$$ \prod_{i=0}^{k-1} \frac{K_N - i}{N - i} \cdot \prod_{j=0}^{n-k-1} \frac{N - K_N - j}{N - k - j} . $$
Per $i$ e $j$ fissi, dividi numeratore e denominatore per $N$: i primi rapporti tendono a $p$ e i secondi tendono a $1 - p$. Il prodotto di un numero finito di fattori convergenti converge al prodotto dei limiti, che è $p^k (1-p)^{n-k}$.
:::

::: lean prop:hypergeometric-binomial-limit
:::

La scatola di lampadine mostra quanto è grande l'errore per un'urna di dimensioni modeste: 0.584 contro 0.599. Una regola usata in pratica è che l'approssimazione binomiale è buona quando il campione è meno di circa un decimo dell'urna.

::: pitfall pit:dl-sampling-independence (Campioni da una popolazione)
Un sondaggio che intervista 1000 persone di una città è un'estrazione senza reimmissione, quindi il numero di risposte «sì» è ipergeometrico, non binomiale. Per una città di un milione di abitanti la differenza è troppo piccola per avere importanza, per la @prop:hypergeometric-binomial-limit. Per una classe di 30 studenti e un campione di 10, invece, conta: il fattore $\frac{N-n}{N-1} = \frac{20}{29}$ riduce la varianza di quasi un terzo.
:::

::: check chk:dl-hypergeometric
1. Un comitato di 4 persone viene scelto a caso tra 6 donne e 4 uomini. Trova la probabilità che ci siano esattamente 2 donne e il numero medio di donne.
2. Si distribuisce una mano di 13 carte da un mazzo di 52. Trova la media e la varianza del numero di assi.
3. Spiega senza calcolo perché $\operatorname{Hyp}(N, K, N)$ è la legge di una costante.
:::
