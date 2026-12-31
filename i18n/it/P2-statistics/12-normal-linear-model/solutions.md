---
title: Soluzioni
source: content/P2-statistics/12-normal-linear-model/solutions.md
source_hash: "3919c941"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:nlm-model
1. $\hat{\sigma}^2 = \frac{24}{12} = 2$ e $s^2 = \frac{24}{8} = 3$.
2. Per l'@eq:nlm-split, per ogni $\sigma^2$ fissato la verosimiglianza è massima dove $\lVert\mathbf{y} - X\mathbf{b}\rVert^2$ è minimo, e questo punto non dipende da $\sigma^2$.
3. Il residuo $\mathbf{y} - X\hat{\boldsymbol{\beta}}$ è ortogonale allo spazio delle colonne di $X$, e $X(\hat{\boldsymbol{\beta}} - \mathbf{b})$ è in questo spazio.
:::

::: answer chk:nlm-linear-unbiased
1. Sì, i pesi $\frac14, \frac12, \frac14$ hanno somma 1. La varianza è $\sigma^2(\frac1{16} + \frac14 + \frac1{16}) = 0.375\sigma^2$, contro $\frac13\sigma^2$ della media.
2. $\sum_i c_i = \frac{-1 - 1 + 1 + 1}{6} = 0$ e $\sum_i c_ix_i = \frac{-1 - 2 + 4 + 5}{6} = 1$.
3. Sì: $(2, 1, 1) = (1, 1, 0) + (1, 0, 1)$ appartiene allo spazio delle righe. È la somma delle due medie di gruppo.
:::

::: answer chk:nlm-gauss-markov
1. Con $\mathbf{a} = (1, 3)$, lo stimatore agli estremi dà $\sigma^2(1.325 - 2.25 + 1.125) = 0.2\sigma^2$ e i minimi quadrati danno $\sigma^2(1.1 - 1.8 + 0.9) = 0.2\sigma^2$. Tutti e due sono uguali a $\operatorname{Var}\bar Y$.
2. La non distorsione: lo stimatore ridge ha media $(X^{\mathsf T}X + \lambda I)^{-1}X^{\mathsf T}X\boldsymbol{\beta} \ne \boldsymbol{\beta}$.
3. La formula $\operatorname{Var}\mathbf{c}^{\mathsf T}\mathbf{Y} = \sigma^2\lVert\mathbf{c}\rVert^2$ la richiede. Con un'altra matrice di covarianza, la varianza è misurata da un'altra forma quadratica, e la decomposizione ortogonale non dà più il valore minimo.
:::

::: answer chk:nlm-gls
1. I pesi sono proporzionali a $1, \frac14, \frac14$, quindi sono $\frac23, \frac16, \frac16$.
2. $\operatorname{Cov}V^{-1/2}\boldsymbol{\varepsilon} = V^{-1/2}(\sigma^2V)V^{-1/2} = \sigma^2 I_n$.
3. La pendenza pesata, con $0.247\sigma^2$ contro $0.3\sigma^2$. La pendenza ordinaria ha una varianza $1.22$ volte maggiore.
:::

::: answer chk:nlm-quadratic-forms
1. No. La matrice $\begin{pmatrix} 1 & 0.5 \\ 0.5 & 1 \end{pmatrix}$ ha autovalori $1.5$ e $0.5$, non 0 e 1.
2. La media è $4 + 6 = 10$ e la varianza è $8 + 24 = 32$.
3. $\bar Z = \mathbf{b}^{\mathsf T}\mathbf{Z}$ con $\mathbf{b} = \frac1n\mathbf{1}$, e $\sum_i(Z_i - \bar Z)^2 = \mathbf{Z}^{\mathsf T}A\mathbf{Z}$ con $A = I - \frac1n\mathbf{1}\mathbf{1}^{\mathsf T}$. Poiché $A\mathbf{b} = \mathbf{0}$, la proposizione si applica.
:::

::: answer chk:nlm-cochran
1. $\chi^2(1)$, $\chi^2(4)$ e $\chi^2(15)$, indipendenti.
2. Possono avere somma $I_5$, per esempio $\operatorname{diag}(1, 1, 0, 0, 0)$, $\operatorname{diag}(0, 0, 1, \frac12, 0)$ e $\operatorname{diag}(0, 0, 0, \frac12, 1)$. Non possono tutte essere proiezioni, perché allora, per il viceversa, la somma dei ranghi sarebbe 5, non 6.
3. $1$, $3$ e $20$.
:::

::: answer chk:nlm-f-test
1. $F = \frac{12/2}{50/25} = 3$, con gradi di libertà 2 e 25.
2. $\operatorname{RSS}_0$ è un minimo sull'insieme più ristretto dei vettori $\mathbf{b}$ con $C\mathbf{b} = \mathbf{0}$.
3. $\lambda = \frac{1}{\sigma^2}\sum_i n_i(\mu_i - \bar\mu)^2$ è lineare nelle dimensioni dei gruppi quando le medie sono fissate.
:::

::: answer chk:nlm-ellipsoids
1. $\sqrt{3 \cdot 3.10} = 3.05$, circa $1.46$ volte $t_{20, 0.025}$.
2. $X^{\mathsf T}X$ ha il piccolo autovalore $0.845$, perché i carichi sono tutti positivi e le colonne $\mathbf{1}$ e $\mathbf{x}$ puntano in direzioni simili.
3. Più larga. La fascia usa $\sqrt{2F_{2, n-2, \alpha}}$, che è maggiore di $t_{n-2, \alpha/2}$, per coprire tutti gli $x$ contemporaneamente.
:::

::: answer chk:nlm-robustness
1. Senza normalità: la non distorsione di $\hat{\boldsymbol{\beta}}$ e $s^2$, la covarianza $\sigma^2(X^{\mathsf T}X)^{-1}$ e i teoremi di Gauss-Markov e di Aitken. Le leggi esatte $t$, chi-quadrato e $F$, e quindi i livelli e le coperture esatti, richiedono la normalità.
2. No. Il più grande valore di leva non tende a 0, quindi la legge di $F$ dipende dalla legge dell'errore in quel punto.
3. $(1 - 0.6)\sigma^2 = 0.4\sigma^2$.
:::

## Esercizi

::: solution exr:nlm-blue-mean
1. $\mathbf{Y} = \mathbf{1}\mu + \boldsymbol{\varepsilon}$ con $\operatorname{Cov}\boldsymbol{\varepsilon} = \sigma^2\operatorname{diag}(1, 1, 4)$.
2. I pesi sono proporzionali a $1, 1, \frac14$, quindi sono $\frac49, \frac49, \frac19$, e la stima è $\frac{4 \cdot 10.2 + 4 \cdot 9.8 + 10.6}{9} = 10.067$.
3. La varianza è $\sigma^2(\frac{16}{81} + \frac{16}{81} + \frac{4}{81}) = \frac{4}{9}\sigma^2 = 0.444\sigma^2$. La media semplice ha $\frac{1 + 1 + 4}{9}\sigma^2 = 0.667\sigma^2$.
:::

::: solution exr:nlm-one-coefficient
1. $T = \frac{1.5}{0.6} = 2.5$, quindi $F = 6.25$, con gradi di libertà 1 e 20.
2. $6.25 > 4.351$, quindi si rifiuta $H_0$. Il valore $p$ è $0.021$.
3. $s^2 = \frac{40}{20} = 2$, e la parte 1 del @thm:nlm-f-test dà $\operatorname{RSS}_0 - \operatorname{RSS} = qFs^2 = 12.5$, quindi $\operatorname{RSS}_0 = 52.5$.
:::

::: solution exr:nlm-cochran-df
1. $n = 30$, e i gradi di libertà sono 1, 4 e 25.
2. 4 e 25.
3. $4 + 25 = 29 = n - 1$. Le due parti decompongono il sottospazio ortogonale a $\mathbf{1}$, che ha dimensione $n - 1$; il totale delle due somme dei quadrati è $\sum_{i,j}(Y_{ij} - \bar Y)^2$.
:::

::: solution exr:nlm-mle-bias
1. $E\frac{\operatorname{RSS}}{c} = \frac{m\sigma^2}{c}$ e $\operatorname{Var}\frac{\operatorname{RSS}}{c} = \frac{2m\sigma^4}{c^2}$. L'errore quadratico medio è la varianza più il quadrato della distorsione (@thm:pest-bias-variance).
2. Con $u = \frac1c$, minimizza $2mu^2 + (mu - 1)^2$. La derivata $4mu + 2m(mu - 1)$ si annulla per $u = \frac{1}{m + 2}$.
3. $m = 7$. I valori sono $\frac27\sigma^4 = 0.286\sigma^4$ per $c = 7$, $0.222\sigma^4$ per $c = 9$ e $0.230\sigma^4$ per $c = 10$. Lo stimatore di massima verosimiglianza ha $c = n = 10$, e batte $s^2$ non distorto.
:::

::: solution exr:nlm-projection-form
1. $J^2 = 3J$, quindi $A^2 = I - \frac23J + \frac19J^2 = A$ e $B^2 = \frac19J^2 = B$. I ranghi coincidono con le tracce, 2 e 1.
2. $\chi^2(2)$ e $\chi^2(1)$ per il @thm:nlm-idempotent-chi-squared. $AB = \frac13J - \frac19J^2 = 0$, quindi sono indipendenti per la @prop:nlm-craig.
3. $\mathbf{Z}^{\mathsf T}B\mathbf{Z} = \frac13(Z_1 + Z_2 + Z_3)^2 = 3\bar Z^2$ e $\mathbf{Z}^{\mathsf T}A\mathbf{Z} = \sum_i Z_i^2 - 3\bar Z^2 = \sum_i(Z_i - \bar Z)^2$.
:::

::: solution exr:nlm-noncentral-direct
1. $E\,Y_i^2 = \operatorname{Var}Y_i + (EY_i)^2 = 1 + \mu_i^2$. Somma su $i$.
2. $\operatorname{Var}(2\mu_iZ_i + Z_i^2) = 4\mu_i^2 + 2 + 4\mu_i\operatorname{Cov}(Z_i, Z_i^2)$, e $\operatorname{Cov}(Z_i, Z_i^2) = EZ_i^3 = 0$.
3. Gli $Y_i^2$ sono indipendenti, quindi la varianza è $\sum_i(2 + 4\mu_i^2) = 2r + 4\lambda$.
:::

::: solution exr:nlm-two-rss
1. $F = \frac{30/3}{120/34} = 2.833$, con gradi di libertà 3 e 34.
2. No: $2.833 < 2.883$. Il valore $p$ è $0.053$.
3. $\operatorname{RSS} = \operatorname{TSS}(1 - R^2)$ e $\operatorname{RSS}_0 = \operatorname{TSS}(1 - R_0^2)$, quindi $F = \frac{(R^2 - R_0^2)/q}{(1 - R^2)/(n - p)}$.
:::

::: solution exr:nlm-wh-anscombe
1. $\sqrt{2 \cdot 4.2565} = 2.918$.
2. Per $x = 9$, $q = \frac1{11}$, e le semiampiezze sono $2.918 \cdot 1.2366 \cdot 0.3015 = 1.088$ per la fascia e $0.843$ per l'intervallo puntuale. Per $x = 14$, $q = \frac1{11} + \frac{25}{110} = 0.318$, e sono $2.035$ e $1.578$.
3. $q(x)$ dipende da $(x - \bar x)^2$, e tutti e due i punti distano 5 da $\bar x = 9$.
:::

::: solution exr:nlm-m-positive
$M$ è simmetrica, e $\mathbf{u}^{\mathsf T}M\mathbf{u} = (C^{\mathsf T}\mathbf{u})^{\mathsf T}G(C^{\mathsf T}\mathbf{u}) \ge 0$, con uguaglianza solo se $C^{\mathsf T}\mathbf{u} = \mathbf{0}$. Le $q$ righe di $C$ sono indipendenti perché $C$ ha rango $q$, quindi $C^{\mathsf T}\mathbf{u} = \mathbf{0}$ implica $\mathbf{u} = \mathbf{0}$. Senza la condizione di rango, $M$ è solo semi-definita positiva.
:::

::: solution exr:nlm-ellipsoid-order
1. Nel prodotto interno $\mathbf{v}^{\mathsf T}\Sigma_i^{-1}\mathbf{w}$, la disuguaglianza di Cauchy-Schwarz dà $|\mathbf{a}^{\mathsf T}\mathbf{u}| \le \sqrt{\mathbf{a}^{\mathsf T}\Sigma_i\mathbf{a}}\sqrt{\mathbf{u}^{\mathsf T}\Sigma_i^{-1}\mathbf{u}}$, quindi $\mathbf{u} \in E_i$ implica la maggiorazione. Viceversa, prendi $\mathbf{a} = \Sigma_i^{-1}\mathbf{u}$ e $Q = \mathbf{u}^{\mathsf T}\Sigma_i^{-1}\mathbf{u}$: la maggiorazione diventa $Q \le \sqrt{kQ}$, quindi $Q \le k$.
2. Se $\mathbf{u} \in E_1$, allora $|\mathbf{a}^{\mathsf T}\mathbf{u}| \le \sqrt{k\,\mathbf{a}^{\mathsf T}\Sigma_1\mathbf{a}} \le \sqrt{k\,\mathbf{a}^{\mathsf T}\Sigma_2\mathbf{a}}$ per ogni $\mathbf{a}$, quindi $\mathbf{u} \in E_2$.
3. Prendi $\Sigma_1 = \operatorname{Cov}\hat{\boldsymbol{\beta}}$ e $\Sigma_2 = \operatorname{Cov}\tilde{\boldsymbol{\beta}}$. Per $\mathbf{a} = (1, 3)$, $\Sigma_2\mathbf{a} = \Sigma_1\mathbf{a}$, quindi tutte e due le ellissi hanno le stesse due rette tangenti con normale $\mathbf{a}$, e gli stessi punti di contatto $\pm\frac{\sqrt k\,\Sigma_1\mathbf{a}}{\sqrt{\mathbf{a}^{\mathsf T}\Sigma_1\mathbf{a}}}$.
:::

::: solution exr:nlm-restricted
1. Ponisci a zero il gradiente di $\lVert\mathbf{y} - X\mathbf{b}\rVert^2 + 2\boldsymbol{\mu}^{\mathsf T}C\mathbf{b}$: $X^{\mathsf T}X\mathbf{b} = X^{\mathsf T}\mathbf{y} - C^{\mathsf T}\boldsymbol{\mu}$, quindi $\mathbf{b} = \hat{\boldsymbol{\beta}} - GC^{\mathsf T}\boldsymbol{\mu}$. Il vincolo dà $M\boldsymbol{\mu} = C\hat{\boldsymbol{\beta}}$.
2. $\tilde{\boldsymbol{\beta}} = K\hat{\boldsymbol{\beta}}$ con $K = I - GC^{\mathsf T}M^{-1}C$, quindi $\operatorname{Cov}\tilde{\boldsymbol{\beta}} = \sigma^2KGK^{\mathsf T}$. Sviluppa e usa $CGC^{\mathsf T} = M$: due dei termini mistsi si cancellano con l'ultimo termine, e resta $\sigma^2(G - GC^{\mathsf T}M^{-1}CG)$.
3. $E\tilde{\boldsymbol{\beta}} = K\boldsymbol{\beta} = \boldsymbol{\beta} - GC^{\mathsf T}M^{-1}C\boldsymbol{\beta} = \boldsymbol{\beta}$ quando $C\boldsymbol{\beta} = \mathbf{0}$, e la differenza delle covarianze è $\sigma^2GC^{\mathsf T}M^{-1}CG$, che è semi-definita positiva. Il teorema confronta stimatori non distorti per ogni $\boldsymbol{\beta}$, e $\tilde{\boldsymbol{\beta}}$ è non distorto solo sotto $H_0$. Nel modello ridotto, è lo stimatore dei minimi quadrati.
:::

::: solution exr:nlm-three-tests
1. Per $x > 0$, $x - 1 \ge \ln x \ge 1 - \frac1x$. Applica questo con $x = \rho$ e moltiplica per $n$.
2. $\rho = 1 + \frac{qF}{n - p}$ è crescente in $F$, e ogni statistica è crescente in $\rho$.
3. Ogni test rifiuta quando $F$ supera una costante, e il livello esatto fissa la costante in $F_{q, n-p, \alpha}$. Con il punto comune $\chi^2_{q, \alpha}$, le disuguaglianze della parte 1 fanno sì che $W$ rifiuti più spesso e $\mathrm{LM}$ meno spesso.
:::

::: solution exr:nlm-independence-converse
1. Per l'@eq:nlm-weighted-sum, la varianza è $2\sum_j\lambda_j^2 = 2\operatorname{tr}S^2$.
2. L'indipendenza dà $\operatorname{Var}(Q_A + Q_B) = 2\operatorname{tr}A^2 + 2\operatorname{tr}B^2$. La parte 1 dà $2\operatorname{tr}(A + B)^2 = 2\operatorname{tr}A^2 + 2\operatorname{tr}B^2 + 4\operatorname{tr}(AB)$. Quindi $\operatorname{tr}(AB) = 0$.
3. $\operatorname{tr}((BA)^{\mathsf T}BA) = \operatorname{tr}(AB^2A) = \operatorname{tr}(ABA) = \operatorname{tr}(A^2B) = \operatorname{tr}(AB)$. Il primo membro è la somma dei quadrati degli elementi di $BA$, quindi $BA = 0$ e $AB = (BA)^{\mathsf T} = 0$.
:::

::: hint exr:nlm-cochran-1934
Cerca la condizione sui ranghi delle forme che sommano alla somma dei quadrati totale, e confrontala con la condizione $\sum_i r_i = n$ del @thm:nlm-cochran. Per l'analisi di covarianza, individua quali forme egli somma e quanti gradi di libertà ha ognuna.
:::

::: hint exr:nlm-aitken-1936
Trova la matrice che pesa i residui nella sua somma dei quadrati; essa svolge il ruolo di $V^{-1}$. La sua dimostrazione confronta la varianza di qualsiasi combinazione lineare non distorta con quella del suo stimatore, come nella parte 1 del @thm:nlm-gauss-markov.
:::

::: hint exr:nlm-plackett-1950
Per la parte 1, moltiplica il secondo membro per $A + \mathbf{x}\mathbf{x}^{\mathsf T}$ e semplifica. Per la parte 2, scrivi la nuova stima come $(A + \mathbf{x}\mathbf{x}^{\mathsf T})^{-1}(X^{\mathsf T}\mathbf{y} + \mathbf{x}y)$ e usa la parte 1; il vettore $\mathbf{k}$ raccoglie i termini.
:::

::: solution exr:nlm-compute
1. La soglia è $\frac{1.36}{\sqrt{4000}} = 0.0215$, e la distanza dovrebbe essere al di sotto di essa in circa il 95% dei semi. Il test `TestSimulatedFUnderNull` esegue la stessa verifica con $\sigma = 2$ e il seme 12.
2. Qui $\lambda = 5.625$, e la quota superiore a $F_{2, 12, 0.05} = 3.885$ dovrebbe essere entro circa $0.02$ da $0.449$.
3. Con $n$ per gruppo, $\lambda = 1.125n$ e i gradi di libertà sono 2 e $3n - 3$. La potenza è $0.891$ per $n = 12$ e $0.917$ per $n = 13$, quindi servono 13 per gruppo.
:::
