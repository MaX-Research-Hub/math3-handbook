---
title: Esercizi
source: content/S22-statistics/08-sampling-distributions/exercises.md
source_hash: "cac2fd7f"
translator: agent
reviewed_by: ""
---

::: exercise exr:sdi-name {level=1}
Per ciascun numero in corsivo, di' se è un parametro o una statistica. (a) Degli 640 studenti di una scuola, il *35%* viene a scuola in autobus. (b) Un campione di 80 studenti ha un tempo medio di tragitto di *18.5* minuti. (c) In un test su 200 uova di una fattoria, il *4%* era rotto.
:::

::: exercise exr:sdi-phat {level=1}
Un'indagine chiede a 1500 adulti scelti a caso se hanno letto un libro il mese scorso, e 840 rispondono di sì. Indica la popolazione, il parametro e la statistica, e calcola $\hat{p}$.
:::

::: exercise exr:sdi-se-calc {level=1}
Calcola $\operatorname{SE}(\hat{p})$ per $p = 0.3$ e (a) $n = 100$, (b) $n = 400$. Confronta i due risultati con la legge della radice quadrata.
:::

::: exercise exr:sdi-se-mean {level=1}
Una popolazione ha deviazione standard $\sigma = 15$. Calcola l'errore standard di $\bar{x}$ per campioni casuali di (a) 25, (b) 100 elementi.
:::

::: exercise exr:sdi-four {level=1}
Un campione di 50 dà un errore standard di 0.07 per $\hat{p}$. Quanto deve essere grande, circa, il campione per un errore standard di 0.035? Di 0.0175?
:::

::: exercise exr:sdi-var-sum {level=1}
Le variabili casuali $X$, $Y$ e $Z$ sono indipendenti, con varianze 1, 4 e 4. Calcola la varianza e la deviazione standard di $X + Y + Z$.
:::

::: exercise exr:sdi-exact-small {level=2}
Sia $p = 0.2$ e $n = 4$. Dai la distribuzione campionaria di $\hat{p}$ sotto forma di tabella, e verifica che $E(\hat{p}) = 0.2$.
:::

::: exercise exr:sdi-four-rolls {level=2}
Calcola il valore atteso e l'errore standard della media di 4 lanci di un dado equilibrato. Confronta con la @fig:sdi-dice.
:::

::: exercise exr:sdi-poll-normal {level=2}
Un sondaggio interpella 400 elettori scelti a caso, e la vera proporzione a favore di un partito è 0.5. Usa la curva normale per calcolare la probabilità che il sondaggio dia il 55% o più. Usa $\Phi(2) \approx 0.977$.
:::

::: exercise exr:sdi-bags {level=2}
Una macchina riempie sacchetti di riso con media 500 g e deviazione standard 6 g. Un ispettore pesa 9 sacchetti scelti a caso e calcola la loro media. Calcola l'errore standard della media, e usa la curva normale per calcolare la probabilità che la media sia inferiore a 497 g. Usa $\Phi(1.5) \approx 0.933$.
:::

::: exercise exr:sdi-rule {level=2}
Usa la regola dei 10 successi e 10 insuccessi. Per quali di questi casi la curva normale è una buona approssimazione per $\hat{p}$? (a) $n = 30$, $p = 0.2$. (b) $n = 200$, $p = 0.1$. (c) $n = 1000$, $p = 0.005$.
:::

::: exercise exr:sdi-total {level=2}
Le mele di una fattoria hanno massa media 150 g e deviazione standard 20 g. Una scatola contiene 25 mele estratte a caso. Calcola il valore atteso e la deviazione standard della massa totale della scatola.
:::

::: exercise exr:sdi-town-country {level=2}
Un sondaggio interpella 1000 elettori in una città di 20 000 elettori. Un altro interpella 1000 elettori in un paese di 80 milioni di elettori. In entrambi i casi, la vera proporzione è circa 0.5. Quale sondaggio ha l'errore standard minore? Spiega.
:::

::: exercise exr:sdi-margin {level=2}
Un sondaggio interpella 2500 elettori scelti a caso, e la vera proporzione è 0.5. Calcola $\operatorname{SE}(\hat{p})$. Tra quali due valori cade $\hat{p}$ nel 95% circa di tutti questi sondaggi? Confronta con il sondaggio di 1000 elettori della Sezione 5.
:::

::: exercise exr:sdi-product-fail {level=3}
La variabile $X$ assume i valori $-1$, 0 e 1, ciascuno con probabilità $\frac13$, e sia $Y = X^2$. Dimostra che $E(XY) = E(X)E(Y)$, ma che $X$ e $Y$ non sono indipendenti. Che cosa dice questo sul viceversa del @lem:sdi-product?
:::

::: exercise exr:sdi-difference {level=3}
Siano $X$ e $Y$ variabili casuali indipendenti con un numero finito di valori. Dimostra che $\operatorname{Var}(X - Y) = \operatorname{Var}(X) + \operatorname{Var}(Y)$.
:::

::: exercise exr:sdi-max-pq {level=3}
Dimostra che $p(1 - p) \le \frac14$ per ogni $p$, con uguaglianza solo per $p = \frac12$. Deduci che $\operatorname{SE}(\hat{p}) \le \frac{1}{2\sqrt{n}}$ per ogni $p$.
:::

::: exercise exr:sdi-sample-size {level=3}
Quanto deve essere grande un campione affinché $\operatorname{SE}(\hat{p}) \le 0.01$ per ogni valore di $p$? Usa l'@exr:sdi-max-pq.
:::

::: exercise exr:sdi-two-groups {level=3}
Due campioni casuali indipendenti danno $\hat{p}_1$ da una popolazione con $p_1$ e $n_1$, e $\hat{p}_2$ da una popolazione con $p_2$ e $n_2$. Dimostra che la deviazione standard di $\hat{p}_1 - \hat{p}_2$ è $\sqrt{\frac{p_1(1 - p_1)}{n_1} + \frac{p_2(1 - p_2)}{n_2}}$. Calcola questo valore per $p_1 = 0.5$, $n_1 = 400$, $p_2 = 0.4$, $n_2 = 600$.
:::

::: exercise exr:sdi-sim-check {level=3}
Nella @fig:sdi-simulate la deviazione standard dei 1000 valori simulati di $\hat{p}$ per $n = 25$ era 0.095, ma il @thm:sdi-proportion dà 0.098. C'è qualcosa che non va? Spiega da dove deriva la differenza e che cosa succede con 100 000 campioni simulati.
:::

::: exercise exr:sdi-de-moivre {level=4 source=demoivre1756}
Una moneta equilibrata viene lanciata 3600 volte. (a) Calcola il valore atteso e la deviazione standard del numero di teste. (b) Usa la curva normale per calcolare la probabilità che il numero di teste sia compreso tra 1770 e 1830. (c) Con un computer, calcola la probabilità binomiale esatta e confronta.
:::

::: exercise exr:sdi-without {level=4 source=freedman2007}
Una popolazione ha $N \ge 2$ elementi, e $M$ di questi hanno una caratteristica, quindi $p = \frac{M}{N}$. Si estraggono 2 elementi a caso senza reinserimento, e sia $\hat{p}$ la proporzione di elementi con la caratteristica. Dimostra che $E(\hat{p}) = p$ e
$$ \operatorname{Var}(\hat{p}) = \frac{p(1 - p)}{2} \cdot \frac{N - 2}{N - 1} . $$
Spiega perché questo è vicino al valore $\frac{p(1 - p)}{2}$ con reinserimento quando $N$ è grande.
:::

## Parliamone

1. Spiega a un amico con parole tue perché la media di 25 lanci di un dado varia meno di un singolo lancio. Usa le espressioni «distribuzione campionaria» ed «errore standard».
2. Un sondaggio di 1000 persone ha circa lo stesso errore in una piccola città che in un grande paese. Molte persone trovano difficile crederlo. Come le convinceresti?
3. Progetto. Ogni studente si mette vicino alla scuola per dieci minuti e registra i colori delle prime 25 automobili, e calcola la proporzione di automobili bianche. Rappresenta tutte le proporzioni della classe in un diagramma a punti. Usa la proporzione di tutte le automobili insieme come $p$, calcola $\operatorname{SE}(\hat{p})$ per $n = 25$, e confrontalo con la dispersione del diagramma a punti.
