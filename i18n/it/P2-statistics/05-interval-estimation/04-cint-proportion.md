---
title: Una proporzione
source: content/P2-statistics/05-interval-estimation/04-cint-proportion.md
source_hash: "55fd265f"
translator: agent
reviewed_by: ""
---

Sia $X$ di legge binomiale con $n$ prove e probabilità di successo $p$ (@def:binomial), e sia $\hat p = \frac Xn$. I dati sono discreti, quindi nessun intervallo per $p$ ha esattamente livello $1 - \alpha$ per ogni $p$. Questa sezione presenta tre intervalli e confronta la loro copertura.

## L'intervallo di Wald

Lo stimatore $\hat p$ ha varianza $\frac{p(1-p)}{n}$. Sostituisci $\hat p$ a $p$ nell'[[standard-error|errore standard]] e usa l'approssimazione normale del @thm:clt:
$$ \hat p \pm z_{\alpha/2} \sqrt{\frac{\hat p (1 - \hat p)}{n}} . $$
Questo è l'**intervallo di Wald** per $p$. È l'intervallo di P1 e S22, e la @sec:cint-wald dà la stessa forma per un modello qualsiasi.

::: example ex:cint-seeds (I semi di Minh)
Minh ha osservato 7 germinazioni su 20 semi (@ex:mle-seeds), quindi $\hat p = 0.35$. L'errore standard è $\sqrt{0.35 \cdot 0.65 / 20} = 0.107$ e l'intervallo di Wald al 95% è $0.35 \pm 0.209 = [0.141, 0.559]$.
:::

L'intervallo di Wald ha due difetti. Se $X = 0$ o $X = n$, l'errore standard è 0 e l'intervallo è il singolo punto $\hat p$. Inoltre la sua copertura è spesso molto inferiore a $1 - \alpha$. La @fig:cint-coverage la calcola esattamente per $n = 30$. Per $p = 0.1$ l'intervallo al 95% copre con probabilità 0.809, e per $p = 0.01$ con probabilità 0.260. Brown, Cai e DasGupta hanno mostrato che la copertura scarsa resta anche per $n$ grandi, con un andamento irregolare [@brown2001].

## L'intervallo di Wilson

Il difetto sta nell'errore standard stimato. Tieni quello vero e raccogli i valori di $p$ che i dati non rifiutano.

::: definition def:cint-wilson (Intervallo di Wilson)
L'**intervallo di Wilson** con livello $1 - \alpha$ è l'insieme
$$ \Bigl\{ p \in [0, 1] : \lvert \hat p - p \rvert \le z_{\alpha/2} \sqrt{\frac{p(1-p)}{n}} \Bigr\} . $$
:::

::: lean def:cint-wilson
:::

L'insieme è approssimativamente un intervallo di livello $1 - \alpha$: per ogni $p$ fisso, $\frac{\hat p - p}{\sqrt{p(1-p)/n}}$ tende in legge a $\mathcal N(0, 1)$. A differenza del pivot di Wald, questo non richiede nessuna stima.

::: proposition prop:cint-wilson-solves (Gli estremi di Wilson)
Scrivi $z = z_{\alpha/2}$. L'intervallo di Wilson è l'intervallo con centro e semiampiezza
$$ c = \frac{\hat p + \frac{z^2}{2n}}{1 + \frac{z^2}{n}}, \qquad h = \frac{z}{1 + \frac{z^2}{n}} \sqrt{\frac{\hat p (1 - \hat p)}{n} + \frac{z^2}{4n^2}} . $$
È contenuto in $[0, 1]$ e non è mai un singolo punto.
:::

::: proof
Tutti e due i membri della disuguaglianza sono non negativi, quindi è equivalente al suo quadrato, $(\hat p - p)^2 \le \frac{z^2}{n} p (1 - p)$. Sviluppando si ottiene
$$ q(p) = \Bigl(1 + \frac{z^2}{n}\Bigr) p^2 - \Bigl(2\hat p + \frac{z^2}{n}\Bigr) p + \hat p^2 \le 0 . $$
La parabola $y = q(p)$ è rivolta verso l'alto, quindi l'insieme è l'intervallo tra le sue radici, che sono $c \pm h$ per la formula risolutiva. Un breve calcolo dà il discriminante $\frac{4z^2}{n}\bigl(\hat p(1 - \hat p) + \frac{z^2}{4n}\bigr) > 0$, quindi le radici sono distinte. Infine $q(0) = \hat p^2 \ge 0$ e $q(1) = (1 - \hat p)^2 \ge 0$, e il vertice si trova in $c \in (0, 1)$, quindi tutte e due le radici appartengono a $[0, 1]$.
:::

::: lean prop:cint-wilson-solves
:::

Il centro $c$ è $\hat p$ spostato verso $\frac12$. Per i semi di Minh, $z^2 = 3.841$, quindi $c = \frac{0.35 + 0.096}{1.192} = 0.374$ e l'intervallo è $[0.181, 0.567]$ (@fig:cint-wilson). Per $X = 0$ con $n = 10$ prove è $[0, 0.278]$, mentre l'intervallo di Wald è $\{0\}$.

::: figure fig:cint-wilson {fig=p2-cint-wilson width=1}
Il polinomio $q(p) = (\hat p - p)^2 - \frac{z^2}{n} p (1 - p)$ per i semi di Minh, $\hat p = 0.35$, $n = 20$, $z = 1.96$. È negativo tra le sue radici 0.181 e 0.567, che sono l'intervallo di Wilson. L'intervallo di Wald $[0.141, 0.559]$ è indicato sotto per confronto.
:::

Agresti e Coull hanno trovato che una regola semplice dà quasi lo stesso risultato dell'intervallo di Wilson al 95%: aggiungi due successi e due fallimenti, poi usa la formula di Wald [@agresti1998]. Per i semi di Minh questo dà $\tilde p = \frac{9}{24} = 0.375$ e $[0.181, 0.569]$.

## L'intervallo di Clopper-Pearson

Il terzo intervallo è esatto nel senso che la sua copertura è almeno $1 - \alpha$ per ogni $p$. Usa la legge binomiale stessa al posto dell'approssimazione normale.

::: definition def:cint-clopper-pearson (Intervallo di Clopper-Pearson)
Sia $x$ il conteggio osservato. L'estremo inferiore $p_L(x)$ è 0 se $x = 0$, e altrimenti è la soluzione $p$ di $P_p(X \ge x) = \frac\alpha2$. L'estremo superiore $p_U(x)$ è 1 se $x = n$, e altrimenti è la soluzione di $P_p(X \le x) = \frac\alpha2$. L'**intervallo di Clopper-Pearson** è $[p_L(x), p_U(x)]$.
:::

::: lean def:cint-clopper-pearson
:::

Quindi $p_L$ è il più piccolo $p$ per cui un conteggio grande quanto $x$ non è ancora troppo raro, e $p_U$ è lo stesso dall'altra parte (@fig:cint-clopper). Le soluzioni esistono e sono uniche, per la parte 1 della dimostrazione qui sotto. Per il calcolo, la @prop:desc-order-statistic-cdf con variabili uniformi dà $P_p(X \ge k) = P(U_{(k)} \le p)$, dove $U_{(k)}$ ha legge beta con parametri $k$ e $n - k + 1$. Quindi $p_L(x)$ è il quantile di ordine $\frac\alpha2$ di quella legge beta, e la funzione beta incompleta del Capitolo 2 la calcola.

::: theorem thm:cint-clopper-pearson-coverage (Copertura di Clopper-Pearson)
Per ogni $p \in [0, 1]$, $P_p\bigl(p_L(X) \le p \le p_U(X)\bigr) \ge 1 - \alpha$.
:::

::: proof
1. Sia $1 \le k \le n$ e $g_k(p) = P_p(X \ge k)$. Prendi variabili uniformi indipendenti $U_1, \ldots, U_n$ su $(0, 1)$. Allora $X_p = \#\{i : U_i \le p\}$ ha legge binomiale con parametri $n$ e $p$, e $X_p \le X_{p'}$ per $p < p'$. Quindi $g_k(p) \le g_k(p')$; la disuguaglianza è stretta, perché $X_p < k \le X_{p'}$ quando $U_1, \ldots, U_k$ cadono in $(p, p']$ e le altre sopra $p'$. Inoltre $g_k$ è un polinomio, $g_k(0) = 0$ e $g_k(1) = 1$. Quindi $g_k(p) = \frac\alpha2$ ha un'unica soluzione.
2. Il limite $p_L(k)$ non decresce in $k$. Infatti $g_{k+1} \le g_k$, quindi $g_{k+1}(p_L(k)) \le \frac\alpha2$, e poiché $g_{k+1}$ cresce, $p_L(k+1) \ge p_L(k)$.
3. Fissa $p$. Per la parte 2, l'insieme dei $k$ con $p_L(k) > p$ è vuoto oppure è $\{k^*, \ldots, n\}$ per qualche $k^* \ge 1$. Nel secondo caso, $g_{k^*}(p) < g_{k^*}(p_L(k^*)) = \frac\alpha2$, quindi
$$ P_p\bigl(p_L(X) > p\bigr) = P_p(X \ge k^*) = g_{k^*}(p) < \frac\alpha2 . $$
Nel primo caso questa probabilità è 0. Lo stesso ragionamento con $P_p(X \le k)$, che decresce in $p$, dà $P_p(p_U(X) < p) \le \frac\alpha2$. Per la maggiorazione dell'unione (@thm:union-bound) l'intervallo manca $p$ con probabilità al più $\alpha$.
:::

::: lean thm:cint-clopper-pearson-coverage
:::

Per i semi di Minh l'intervallo è $[0.154, 0.592]$, più largo degli altri due. Per 0 su 10 è $[0, 0.3085]$, poiché $(1 - p)^{10} = 0.025$ per $p = 0.3085$.

::: figure fig:cint-clopper {fig=p2-cint-clopper width=1}
Le due leggi binomiali che fissano gli estremi di Clopper-Pearson per 7 su 20. A sinistra: per $p = 0.154$, la probabilità di 7 o più è 0.025 (in colore). A destra: per $p = 0.592$, la probabilità di 7 o meno è 0.025.
:::

## Copertura esatta

Per un $p$ fisso, la copertura di uno qualsiasi di questi intervalli è una somma finita: l'intervallo dipende dai dati solo attraverso $X$.

::: algorithm alg:cint-coverage (Copertura esatta di un intervallo per una proporzione)
In ingresso: un metodo che associa a un conteggio $k$ un intervallo $C(k)$, il numero $n$ di prove e $p \in (0, 1)$. In uscita: $\gamma(p) = P_p(p \in C(X))$.

1. Poni $\gamma = 0$ e $\pi = (1 - p)^n$, la probabilità di $X = 0$.
2. Per $k = 0, 1, \ldots, n$: se $p \in C(k)$, aggiungi $\pi$ a $\gamma$. Poi moltiplica $\pi$ per $\frac{n - k}{k + 1} \cdot \frac{p}{1 - p}$, che dà la probabilità di $X = k + 1$.
3. Restituisci $\gamma$.
:::

La funzione Go `Coverage` di `examples/P2/interval` esegue i passaggi.

```go file=examples/P2/interval/interval.go region=coverage
c := 0.0
pk := math.Pow(1-p, float64(n)) // P(X = 0)
for k := 0; k <= n; k++ {
    if m(k, n, alpha).Contains(p) {
        c += pk
    }
    pk *= float64(n-k) / float64(k+1) * p / (1 - p)
}
```

::: figure fig:cint-coverage {fig=p2-cint-coverage width=1}
La copertura esatta di tre intervalli al 95% per $p$ con $n = 30$, calcolata con l'@alg:cint-coverage in 981 valori di $p$. L'intervallo di Wald (in colore) scende ben sotto 0.95 vicino agli estremi, fino al fondo dell'asse a 0.7. L'intervallo di Wilson (scuro) resta vicino a 0.95. L'intervallo di Clopper-Pearson (in grigio) è sempre sopra 0.95, con minimo 0.954.
:::

Le curve di copertura sono a gradini, perché $p \in C(k)$ cambia per qualche $k$ quando $p$ attraversa un estremo. Su $p \in [0.01, 0.99]$ la copertura media è 0.889 per l'intervallo di Wald, 0.953 per quello di Wilson e 0.973 per quello di Clopper-Pearson. L'intervallo esatto paga la sua garanzia con una larghezza maggiore.

::: pitfall pit:cint-wald-proportion (L'intervallo di Wald per una proporzione)
Non usare $\hat p \pm z_{\alpha/2} \sqrt{\hat p (1 - \hat p)/n}$ per $n$ piccolo o per $p$ vicino a 0 o 1. Con 0 successi dà il singolo punto 0. Una regola comune richiede $n\hat p \ge 5$ e $n(1 - \hat p) \ge 5$, ma la copertura può essere scarsa anche così: per $n = 30$ e $p = 0.35$ è 0.911. L'intervallo di Wilson costa solo una riga in più.
:::

::: check chk:cint-proportion
1. Scrivi gli intervalli di Wald e di Wilson al 95% per 15 successi su 50 prove.
2. Dimostra che il centro di Wilson $c$ sta tra $\hat p$ e $\frac12$.
3. Scrivi l'equazione per l'estremo superiore di Clopper-Pearson quando $x = 0$, e risolvela per $n = 20$ e $\alpha = 0.05$.
:::
