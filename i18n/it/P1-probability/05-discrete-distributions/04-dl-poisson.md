---
title: Poisson
source: content/P1-probability/05-discrete-distributions/04-dl-poisson.md
source_hash: "d989ba49"
translator: agent
reviewed_by: ""
---

Una pagina di un libro ha circa 2000 caratteri. Supponi che chi scrive sbagli ogni carattere con probabilità 0.001, in modo indipendente dagli altri. Il numero di errori sulla pagina ha quindi legge $\operatorname{Bin}(2000, 0.001)$. Calcolare a mano $\binom{2000}{k} 0.001^k \, 0.999^{2000-k}$ è un lavoro faticoso. Ma la risposta dipende quasi solo dalla media $2000 \cdot 0.001 = 2$, e una formula più semplice la dà. Questa sezione trova quella formula.

## La distribuzione di Poisson

::: definition def:poisson (Distribuzione di Poisson)
Sia $\lambda > 0$. Una variabile aleatoria $X$ a valori in $\{0, 1, 2, \ldots\}$ ha la **distribuzione di Poisson** con parametro $\lambda$ se
$$ \mathbb{P}(X = k) = e^{-\lambda} \frac{\lambda^k}{k!} , \qquad k = 0, 1, 2, \ldots $$
Scrivi $X \sim \operatorname{Poisson}(\lambda)$.
:::

::: lean def:poisson
:::

I numeri sono positivi e la loro somma è $e^{-\lambda} e^{\lambda} = 1$ per la serie esponenziale. Quindi la definizione dà una funzione di massa. Siméon Denis Poisson trovò la legge nel 1837, come limite della legge binomiale [@poisson1837].

::: theorem thm:poisson-mean-variance (Media e varianza della legge di Poisson)
Sia $X \sim \operatorname{Poisson}(\lambda)$. Allora $\mathbb{E}[X] = \lambda$ e $\operatorname{Var}(X) = \lambda$.
:::

::: proof
Il termine $k = 0$ della somma per la media è 0. Per $k \ge 1$, $k / k! = 1 / (k-1)!$. Quindi
$$ \mathbb{E}[X] = \sum_{k=1}^{\infty} k \, e^{-\lambda} \frac{\lambda^k}{k!} = \lambda \sum_{k=1}^{\infty} e^{-\lambda} \frac{\lambda^{k-1}}{(k-1)!} = \lambda \sum_{j=0}^{\infty} e^{-\lambda} \frac{\lambda^{j}}{j!} = \lambda . $$
Allo stesso modo, i termini $k = 0$ e $k = 1$ di $\mathbb{E}[X(X-1)]$ sono 0, e $k(k-1)/k! = 1/(k-2)!$ per $k \ge 2$. Quindi $\mathbb{E}[X(X-1)] = \lambda^2$ per il @thm:lotus. Allora $\mathbb{E}[X^2] = \lambda^2 + \lambda$, e la @prop:variance-formula dà $\operatorname{Var}(X) = \lambda^2 + \lambda - \lambda^2 = \lambda$.
:::

::: lean thm:poisson-mean-variance
:::

La media e la varianza sono uguali. È una prova utile per i dati che sono conteggi: se la media campionaria e la varianza campionaria sono lontane, la legge di Poisson non va bene. La sezione successiva usa questa prova sui calci di cavallo.

La forma segue dal rapporto tra due probabilità vicine. Con $p(k) = \mathbb{P}(X = k)$,
$$ \frac{p(k)}{p(k - 1)} = \frac{\lambda}{k} , \qquad k \ge 1 . $$
Quindi $p$ cresce finché $k < \lambda$ e decresce quando $k > \lambda$. La moda è la parte intera di $\lambda$. Se $\lambda$ è intero, $p(\lambda - 1) = p(\lambda)$ e ci sono due mode. La @fig:dl-poisson-shapes mostra tre casi.

::: figure fig:dl-poisson-shapes {fig=p1-poisson-shapes width=1}
La legge di Poisson per tre medie. (a) $\lambda = 1$: le mode sono 0 e 1. (b) $\lambda = 4$: le mode sono 3 e 4. (c) $\lambda = 10$: le mode sono 9 e 10, e la forma è quasi simmetrica. La linea tratteggiata indica la media.
:::

## La legge degli eventi rari

Il teorema seguente è il motivo per cui la legge di Poisson è ovunque. Un conteggio di molte prove indipendenti, ognuna con una probabilità piccola, è vicino a Poisson.

::: theorem thm:poisson-limit (Teorema limite di Poisson)
Sia $\lambda > 0$, e siano $p_n \in [0, 1]$ numeri con $n p_n \to \lambda$ per $n \to \infty$. Sia $X_n \sim \operatorname{Bin}(n, p_n)$. Allora per ogni $k = 0, 1, 2, \ldots$
$$ \lim_{n \to \infty} \mathbb{P}(X_n = k) = e^{-\lambda} \frac{\lambda^k}{k!} . $$
:::

::: proof
Fissa $k$, e sia $n > k$. Poiché $p_n \to 0$, possiamo anche scegliere $n$ abbastanza grande da avere $p_n \le \frac12$. Scrivi la probabilità binomiale come prodotto di quattro fattori:
$$ \binom{n}{k} p_n^k (1 - p_n)^{n-k} = \frac{n (n-1) \cdots (n - k + 1)}{n^k} \cdot \frac{(n p_n)^k}{k!} \cdot (1 - p_n)^{n} \cdot (1 - p_n)^{-k} . $$
Il primo fattore è il prodotto dei $k$ rapporti $(n - i)/n$, e ognuno tende a 1. Il secondo fattore tende a $\lambda^k / k!$. L'ultimo fattore tende a 1, perché $p_n \to 0$ e $k$ è fisso. Resta da dimostrare che $(1 - p_n)^n \to e^{-\lambda}$.

Il logaritmo è concavo, quindi $\log y \le y - 1$ per $y > 0$. Con $y = 1 - x$ e con $y = 1/(1 - x)$, si ottiene, per $0 \le x \le \frac12$,
$$ -x - 2x^2 \le -\frac{x}{1 - x} \le \log(1 - x) \le -x . $$
La disuguaglianza a sinistra vale perché $\frac{x}{1-x} = x + \frac{x^2}{1 - x}$ e $\frac{1}{1-x} \le 2$. Poni $x = p_n$ e moltiplica per $n$:
$$ -n p_n - 2 (n p_n) p_n \le n \log(1 - p_n) \le -n p_n . $$
Tutti e due i limiti tendono a $-\lambda$, poiché $n p_n \to \lambda$ e $p_n \to 0$. Quindi $n \log(1 - p_n) \to -\lambda$. La funzione esponenziale è continua, quindi $(1 - p_n)^n = e^{n \log(1 - p_n)} \to e^{-\lambda}$.
:::

::: lean thm:poisson-limit
:::

Con $p_n = \lambda / n$, il limite $(1 - \lambda/n)^n \to e^{-\lambda}$ è il limite $(1 + x/n)^n \to e^x$ di N1 (@prop:elem-exp-limit). La dimostrazione qui sopra funziona per ogni successione con $n p_n \to \lambda$. La @fig:dl-poisson-limit mostra quanto rapidamente le leggi binomiali si avvicinano al limite.

::: figure fig:dl-poisson-limit {fig=p1-poisson-limit width=1}
Le leggi binomiali $\operatorname{Bin}(n, 2/n)$ si avvicinano a $\operatorname{Poisson}(2)$. (a) Le probabilità per $k = 0, \ldots, 7$: $\operatorname{Poisson}(2)$ (barre) e $\operatorname{Bin}(n, 2/n)$ per $n = 10$ e $n = 50$ (punti). (b) La distanza $\frac12 \sum_k |\mathbb{P}(X_n = k) - \mathbb{P}(X = k)|$ in funzione di $n$, su scale logaritmiche. Decresce come $1/n$.
:::

La distanza nel riquadro (b) è 0.052 per $n = 10$, 0.0093 per $n = 50$ e 0.0009 per $n = 500$. Nel 1960 Lucien Le Cam dimostrò una maggiorazione che vale per ogni $n$: la distanza è al più $n p_n^2$ [@lecam1960]. Non la dimostriamo qui.

::: example ex:dl-typos (Esempio: errori su una pagina)
Sulla pagina di 2000 caratteri, il numero $X$ di errori è $\operatorname{Bin}(2000, 0.001)$, e $\operatorname{Poisson}(2)$ è una buona approssimazione. Le probabilità di Poisson per $k = 0, 1, 2, 3, 4, 5$ sono
$$ 0.1353, \quad 0.2707, \quad 0.2707, \quad 0.1804, \quad 0.0902, \quad 0.0361 . $$
Quindi una pagina non ha errori con probabilità circa $e^{-2} \approx 0.135$, e il valore binomiale esatto è $0.999^{2000} \approx 0.1352$. La pagina ha al più 2 errori con probabilità $e^{-2}(1 + 2 + 2) \approx 0.677$, e almeno un errore con probabilità $1 - e^{-2} \approx 0.865$.
:::

Per questo esempio non ci serviva il numero esatto di caratteri né la probabilità esatta di un errore. Qualsiasi pagina con molti caratteri e una media di 2 errori dà quasi la stessa legge. Ecco perché la legge di Poisson si adatta ai dati quando conosciamo solo la media.

::: pitfall pit:dl-poisson-clusters (Eventi rari che vengono in gruppi)
Il limite richiede prove indipendenti, ognuna con una probabilità piccola. I feriti negli incidenti stradali non soddisfano questa condizione: un incidente può ferire molte persone nello stesso momento. Il numero di incidenti su una strada in un mese può essere vicino a Poisson, ma il numero di feriti è più disperso. Una varianza campionaria ben superiore alla media campionaria è un segno di questi gruppi.
:::

::: check chk:dl-poisson
1. Un servizio di assistenza riceve in media 3 chiamate al minuto, e il numero di chiamate in un minuto è $\operatorname{Poisson}(3)$. Trova la probabilità di nessuna chiamata in un minuto, e di almeno 2 chiamate.
2. Sia $X \sim \operatorname{Poisson}(\lambda)$ con $\mathbb{P}(X = 1) = \mathbb{P}(X = 2)$. Trova $\lambda$ e $\operatorname{Var}(X)$.
3. Usa la legge di Poisson per approssimare $\mathbb{P}(X \le 1)$ con $X \sim \operatorname{Bin}(1000, 0.003)$.
:::
