---
title: Esercizi
source: content/P2-statistics/12-normal-linear-model/exercises.md
source_hash: "52e95789"
translator: agent
reviewed_by: ""
---

::: exercise exr:nlm-blue-mean {level=1}
Tre strumenti misurano la stessa lunghezza $\mu$. Le letture sono $10.2$, $9.8$ e $10.6$, con varianze degli errori $\sigma^2$, $\sigma^2$ e $4\sigma^2$, e gli errori sono indipendenti.

1. Scrivi il modello nella forma della @sec:nlm-gls, con $X = \mathbf{1}$ e una matrice $V$ diagonale.
2. Trova i pesi del miglior stimatore lineare non distorto di $\mu$, e il suo valore.
3. Confronta la sua varianza con la varianza della media semplice delle tre letture.
:::

::: exercise exr:nlm-one-coefficient {level=1}
Una regressione con $n = 24$ osservazioni e $p = 4$ coefficienti dà $\hat\beta_3 = 1.5$ con errore standard $0.6$, e $\operatorname{RSS} = 40$.

1. Trova la statistica $F$ per $H_0 : \beta_3 = 0$ e i suoi gradi di libertà.
2. Confrontala con $F_{1, 20, 0.05} = 4.351$. $H_0$ si rifiuta al livello $0.05$?
3. Trova $\operatorname{RSS}_0$ del modello senza la terza colonna.
:::

::: exercise exr:nlm-cochran-df {level=1}
Uno schema a una via ha cinque gruppi con 4, 4, 6, 6 e 10 osservazioni.

1. Dai $n$ e i gradi di libertà delle tre parti dell'@ex:nlm-one-way-cochran.
2. Dai i gradi di libertà del test $F$ per l'uguaglianza delle medie dei gruppi.
3. Dimostra che le due parti dopo la prima hanno gradi di libertà la cui somma è $n - 1$, e spiega perché.
:::

::: exercise exr:nlm-mle-bias {level=2}
Nel modello lineare normale, poni $m = n - p$ e considera gli stimatori $\frac{\operatorname{RSS}}{c}$ di $\sigma^2$ per $c > 0$.

1. Usa il fatto che $\frac{\operatorname{RSS}}{\sigma^2} \sim \chi^2(m)$ per dimostrare che l'errore quadratico medio è $\sigma^4\big(\frac{2m}{c^2} + (\frac{m}{c} - 1)^2\big)$.
2. Dimostra che $c = m + 2$ dà il più piccolo errore quadratico medio.
3. Per $n = 10$ e $p = 3$, confronta $c = 7$, $c = 9$ e $c = 10$. Quale di questi è lo stimatore di massima verosimiglianza?
:::

::: exercise exr:nlm-projection-form {level=2}
Sia $\mathbf{Z}$ un vettore normale standard in $\mathbb{R}^3$, $J$ la matrice $3 \times 3$ con tutti gli elementi uguali a 1, $A = I - \frac13J$ e $B = \frac13J$.

1. Dimostra che $A$ e $B$ sono simmetriche con $A^2 = A$ e $B^2 = B$, e trova i loro ranghi.
2. Trova le leggi di $\mathbf{Z}^{\mathsf T}A\mathbf{Z}$ e $\mathbf{Z}^{\mathsf T}B\mathbf{Z}$, e dimostra che sono indipendenti.
3. Scrivi le due forme quadratiche con $\bar Z$ e gli $Z_i - \bar Z$.
:::

::: exercise exr:nlm-noncentral-direct {level=2}
Sia $\mathbf{Y} \sim \mathcal{N}_r(\boldsymbol{\mu}, I_r)$, senza usare la funzione generatrice della @prop:nlm-noncentral-mean.

1. Dimostra che $E\,Y_i^2 = 1 + \mu_i^2$, e deduci che $E\lVert\mathbf{Y}\rVert^2 = r + \lVert\boldsymbol{\mu}\rVert^2$.
2. Scrivi $Y_i^2 = \mu_i^2 + 2\mu_iZ_i + Z_i^2$ con $Z_i$ normale standard, e dimostra che $\operatorname{Var}Y_i^2 = 2 + 4\mu_i^2$.
3. Deduci la varianza di $\chi^2(r, \lambda)$.
:::

::: exercise exr:nlm-two-rss {level=2}
Un modello con $n = 40$ e $p = 6$ ha $\operatorname{RSS} = 120$. Senza tre delle sue colonne, $\operatorname{RSS}_0 = 150$.

1. Trova $F$ e i suoi gradi di libertà.
2. Il modello ridotto si rifiuta al livello $0.05$, dove $F_{3, 34, 0.05} = 2.883$?
3. Esprimi $F$ con $R^2$ e $R_0^2$ dei due modelli, quando tutti e due contengono l'intercetta.
:::

::: exercise exr:nlm-wh-anscombe {level=2}
Il primo insieme di dati di Anscombe ha $n = 11$, $\bar x = 9$, $S_{xx} = 110$, la retta $\hat y = 3.0001 + 0.5001x$ e $s = 1.2366$ (@ex:ols-anscombe-bands). Usa $F_{2, 9, 0.05} = 4.2565$ e $t_{9, 0.025} = 2.2622$.

1. Trova il moltiplicatore della fascia di Working-Hotelling.
2. Trova le semiampiezze della fascia e dell'intervallo puntuale in $x = 9$ e in $x = 14$.
3. Perché le semiampiezze in $x = 4$ e $x = 14$ sono uguali?
:::

::: exercise exr:nlm-m-positive {level=2}
Sia $G$ una matrice $p \times p$ definita positiva e $C$ una matrice $q \times p$ di rango $q$. Dimostra che $M = CGC^{\mathsf T}$ è definita positiva. In che punto della dimostrazione si usa il rango di $C$?
:::

::: exercise exr:nlm-ellipsoid-order {level=3}
Siano $\Sigma_1$ e $\Sigma_2$ matrici $p \times p$ definite positive con $\Sigma_2 - \Sigma_1$ semidefinita positiva, e $E_i = \{\mathbf{u} : \mathbf{u}^{\mathsf T}\Sigma_i^{-1}\mathbf{u} \le k\}$ per un dato $k > 0$.

1. Usa la dimostrazione della @prop:nlm-scheffe-shadows per dimostrare che $\mathbf{u} \in E_i$ se e solo se $|\mathbf{a}^{\mathsf T}\mathbf{u}| \le \sqrt{k\,\mathbf{a}^{\mathsf T}\Sigma_i\mathbf{a}}$ per ogni $\mathbf{a}$.
2. Deduci che $E_1 \subseteq E_2$.
3. Applica il risultato agli stimatori dell'@ex:nlm-endpoint, e spiega i due punti di contatto nella @fig:nlm-gauss-markov.
:::

::: exercise exr:nlm-restricted {level=3}
Sia $\tilde{\boldsymbol{\beta}} = \hat{\boldsymbol{\beta}} - GC^{\mathsf T}M^{-1}C\hat{\boldsymbol{\beta}}$ lo stimatore vincolato della dimostrazione del @thm:nlm-f-test.

1. Ritrova $\tilde{\boldsymbol{\beta}}$ con un moltiplicatore di Lagrange per il vincolo $C\mathbf{b} = \mathbf{0}$.
2. Dimostra che $\operatorname{Cov}\tilde{\boldsymbol{\beta}} = \sigma^2(G - GC^{\mathsf T}M^{-1}CG)$.
3. Dimostra che sotto $H_0$, $\tilde{\boldsymbol{\beta}}$ è non distorto e la sua matrice di covarianza è al più quella di $\hat{\boldsymbol{\beta}}$ nell'ordine delle matrici semidefinite positive. Perché questo non contraddice il @thm:nlm-gauss-markov?
:::

::: exercise exr:nlm-three-tests {level=3}
Nel contesto del @thm:nlm-f-test, poni $\rho = \frac{\operatorname{RSS}_0}{\operatorname{RSS}}$. Tre statistiche per campioni grandi sono la statistica di Wald $W = n(\rho - 1)$, la statistica del rapporto di verosimiglianza $\mathrm{LR} = n\ln\rho$ e la statistica del punteggio $\mathrm{LM} = n(1 - \frac1\rho)$.

1. Dimostra che $W \ge \mathrm{LR} \ge \mathrm{LM}$.
2. Dimostra che ognuna è una funzione crescente di $F$.
3. Spiega perché i tre test danno le stesse decisioni quando ognuno usa il proprio valore critico esatto, e decisioni diverse quando ognuno usa $\chi^2_{q, \alpha}$.
:::

::: exercise exr:nlm-independence-converse {level=3}
Sia $\mathbf{Z}$ un vettore normale standard in $\mathbb{R}^n$, e siano $A$ e $B$ matrici di proiezione tali che $\mathbf{Z}^{\mathsf T}A\mathbf{Z}$ e $\mathbf{Z}^{\mathsf T}B\mathbf{Z}$ siano indipendenti.

1. Dimostra che $\operatorname{Var}\mathbf{Z}^{\mathsf T}S\mathbf{Z} = 2\operatorname{tr}S^2$ per ogni matrice simmetrica $S$.
2. Applica il risultato a $S = A + B$, e deduci che $\operatorname{tr}(AB) = 0$.
3. Dimostra che $\operatorname{tr}(AB) = \operatorname{tr}\big((BA)^{\mathsf T}BA\big)$, e concludi che $AB = 0$.
:::

::: exercise exr:nlm-cochran-1934 {level=4 source=cochran1934}
Leggi la prima parte dell'articolo di Cochran del 1934 [@cochran1934]. Scrivi il suo teorema sulle forme quadratiche nella notazione del @thm:nlm-cochran. Quali condizioni suppone, e in che cosa la sua dimostrazione differisce da quella per somme dirette di questo capitolo? Poi trova la sua applicazione all'analisi della covarianza, e di' quale decomposizione di $\mathbb{R}^n$ usa.
:::

::: exercise exr:nlm-aitken-1936 {level=4 source=aitken1936}
Leggi l'articolo di Aitken del 1936 [@aitken1936]. Trova il suo stimatore per osservazioni correlate e scrivilo nella forma dell'@eq:nlm-gls. Poi segui la sua dimostrazione che ha la varianza minima, e confrontala con la dimostrazione per sbiancamento del @thm:nlm-aitken.
:::

::: exercise exr:nlm-plackett-1950 {level=4 source=plackett1950}
L'articolo di Plackett del 1950 contiene teoremi sui minimi quadrati [@plackett1950], tra cui un modo di aggiornare la stima quando si aggiunge un'osservazione. Poni $A = X^{\mathsf T}X$ e aggiungi una riga $\mathbf{x}$ con la risposta $y$.

1. Dimostra che $(A + \mathbf{x}\mathbf{x}^{\mathsf T})^{-1} = A^{-1} - \frac{A^{-1}\mathbf{x}\mathbf{x}^{\mathsf T}A^{-1}}{1 + \mathbf{x}^{\mathsf T}A^{-1}\mathbf{x}}$.
2. Dimostra che la nuova stima è $\hat{\boldsymbol{\beta}} + \mathbf{k}(y - \mathbf{x}^{\mathsf T}\hat{\boldsymbol{\beta}})$ con $\mathbf{k} = \frac{A^{-1}\mathbf{x}}{1 + \mathbf{x}^{\mathsf T}A^{-1}\mathbf{x}}$.
3. Confronta le tue formule con quelle dell'articolo.
:::

::: exercise exr:nlm-compute {level=2 compute=true}
Usa i pacchetti `examples/P2/linmodel` e `examples/P2/dist`.

1. Costruisci il disegno per tre gruppi di 5 con `OneWay`. Simula 4000 valori di $F$ con medie di gruppo uguali e $\sigma = 1$ con `SimulateF`, e calcola la loro distanza `KS` da $F(2, 12)$. Confrontala con $\frac{1.36}{\sqrt{4000}}$.
2. Simula di nuovo con le medie di gruppo $0$, $1.5$ e $3$ e $\sigma = 2$. Trova la quota di valori superiori a $F_{2, 12, 0.05}$, e confrontala con `FPower(0.05, 2, 12, 5.625)`.
3. Trova la dimensione di gruppo comune minima che dà la potenza $0.9$ per queste medie.
:::

## Approfondimento

- I minimi quadrati sono il miglior stimatore lineare non distorto. Perché molti statistici preferiscono comunque uno stimatore distorto o non lineare per alcuni dati?
- Uno studio riporta un test $F$ globale significativo, poi sceglie la maggiore differenza tra medie di gruppo per il titolo. Quali intervalli della @sec:nlm-ellipsoids dovrebbero usare gli autori, e perché?
- Un economista riporta sempre errori standard sandwich, anche con 15 osservazioni. Che cosa gli diresti?
