---
title: Forme quadratiche nei vettori normali
source: content/P2-statistics/12-normal-linear-model/05-nlm-quadratic-forms.md
source_hash: "04aa5ed6"
translator: agent
reviewed_by: ""
---

Una somma dei quadrati in statistica è una [[quadratic-form|forma quadratica]] $\mathbf{Y}^{\mathsf T}A\mathbf{Y}$ nei dati. La somma dei quadrati dei residui ha $A = I - H$, la somma dei quadrati di un modello adattato ha $A = H$, e il numeratore della statistica $F$ ha $A = H - P_0$. Qui $P_0$ è la matrice cappello di un modello più piccolo. Il Capitolo 2 ha trovato la legge di $\mathbf{Z}^{\mathsf T}P\mathbf{Z}$ per una proiezione $P$ (@thm:sdist-projection-chi-squared). Questa sezione mostra che le proiezioni sono le uniche matrici che danno una legge chi-quadrato, dice quando due forme sono indipendenti e trova la legge quando la media non è 0.

## Quali forme sono chi-quadrato

Sia $\mathbf{Z}$ un vettore normale standard in $\mathbb{R}^n$ e $A$ una matrice simmetrica $n \times n$. Per il teorema spettrale (@thm:spectral-real), $A = U\Lambda U^{\mathsf T}$ con $U$ ortogonale e $\Lambda = \operatorname{diag}(\lambda_1, \dots, \lambda_n)$. Il vettore $\mathbf{W} = U^{\mathsf T}\mathbf{Z}$ è normale standard (@prop:sdist-orthogonal-invariance), quindi
$$ \mathbf{Z}^{\mathsf T}A\mathbf{Z} = \mathbf{W}^{\mathsf T}\Lambda\mathbf{W} = \sum_{j=1}^n \lambda_j W_j^2 . $$ {#eq:nlm-weighted-sum}
Ogni forma quadratica in un vettore normale standard è una somma pesata di variabili indipendenti $\chi^2(1)$, con gli autovalori di $A$ come pesi. La sua media è $\sum_j \lambda_j = \operatorname{tr} A$ e la sua varianza è $2\sum_j \lambda_j^2$. La [[moment-generating-function|funzione generatrice dei momenti]] di $W_j^2$ è $(1 - 2t)^{-1/2}$ per $t < \frac12$ (@prop:sdist-chi-squared-mgf), quindi per $t$ vicino a 0,
$$ E\,e^{t\mathbf{Z}^{\mathsf T}A\mathbf{Z}} = \prod_{j=1}^n (1 - 2\lambda_j t)^{-1/2} . $$ {#eq:nlm-qf-mgf}

::: theorem thm:nlm-idempotent-chi-squared (Forme quadratiche con legge chi-quadrato)
Sia $\mathbf{Z}$ un vettore normale standard in $\mathbb{R}^n$ e $A$ una matrice simmetrica $n \times n$. Allora $\mathbf{Z}^{\mathsf T}A\mathbf{Z} \sim \chi^2(r)$ se e solo se $A^2 = A$ e $\operatorname{rank} A = r$.
:::

::: proof
Supponi $A^2 = A$ con rango $r$. Ogni autovalore soddisfa $\lambda^2 = \lambda$, quindi è 0 oppure 1, e il numero di autovalori uguali a 1 è il rango $r$. Per l'@eq:nlm-weighted-sum, $\mathbf{Z}^{\mathsf T}A\mathbf{Z}$ è una somma di $r$ variabili indipendenti $\chi^2(1)$, che ha legge $\chi^2(r)$.

Viceversa, supponi $\mathbf{Z}^{\mathsf T}A\mathbf{Z} \sim \chi^2(r)$. Le due funzioni generatrici dei momenti coincidono vicino a 0, quindi per l'@eq:nlm-qf-mgf, elevando al quadrato e passando agli inversi,
$$ \prod_{j=1}^n (1 - 2\lambda_j t) = (1 - 2t)^r $$
per ogni $t$ in un intorno di 0. Tutti e due i membri sono polinomi in $t$, e due polinomi che coincidono su un intervallo sono uguali. Il secondo membro ha l'unica radice $t = \frac12$, di molteplicità $r$, e grado $r$. Il primo membro ha una radice $\frac{1}{2\lambda_j}$ per ogni $\lambda_j \ne 0$, e il suo grado è il numero di $\lambda_j$ non nulli. Quindi esattamente $r$ autovalori sono non nulli, e ognuno vale 1. Allora $\Lambda^2 = \Lambda$, quindi $A^2 = U\Lambda^2U^{\mathsf T} = A$, e $\operatorname{rank} A = r$.
:::

::: lean thm:nlm-idempotent-chi-squared
:::

Una matrice simmetrica con $A^2 = A$ è una [[projection-matrix|matrice di proiezione]] ortogonale (@prop:orth-projection-matrix), quindi il teorema dice: una forma quadratica in un vettore normale standard è chi-quadrato esattamente quando la sua matrice è una proiezione. I suoi gradi di libertà sono allora il rango, che coincide con la traccia.

La @fig:nlm-quadratic-form mostra il teorema in una simulazione. La media $\operatorname{tr} A$ da sola non determina la legge. Una matrice con la traccia giusta ma con autovalori diversi da 0 e 1 dà una forma diversa.

::: figure fig:nlm-quadratic-form {fig=p2-nlm-quadratic-form width=1}
Istogrammi di $\mathbf{Z}^{\mathsf T}A\mathbf{Z}$ per 20000 vettori normali standard $\mathbf{Z}$ in $\mathbb{R}^6$ (seme 5), con la densità $\chi^2(3)$. Riquadro (a): $A$ è la proiezione su un sottospazio scelto a caso di dimensione 3, e l'istogramma segue la densità. Riquadro (b): $A = \operatorname{diag}(2, 0.5, 0.5, 0, 0, 0)$ ha la stessa traccia 3, quindi la stessa media, ma la varianza è $2(4 + 0.25 + 0.25) = 9$ invece di 6, e l'istogramma ha una coda più lunga.
:::

## Forme indipendenti

::: proposition prop:nlm-craig (Forme quadratiche indipendenti)
Sia $\mathbf{Z}$ un vettore normale standard in $\mathbb{R}^n$ e siano $A$ e $B$ matrici simmetriche $n \times n$ con $AB = 0$. Allora $\mathbf{Z}^{\mathsf T}A\mathbf{Z}$ e $\mathbf{Z}^{\mathsf T}B\mathbf{Z}$ sono indipendenti. Se $\mathbf{b} \in \mathbb{R}^n$ soddisfa $A\mathbf{b} = \mathbf{0}$, allora $\mathbf{b}^{\mathsf T}\mathbf{Z}$ e $\mathbf{Z}^{\mathsf T}A\mathbf{Z}$ sono indipendenti.
:::

::: proof
Siano $L_A$ e $L_B$ gli spazi delle colonne di $A$ e $B$, e $P_A$ e $P_B$ le proiezioni su questi spazi. Poiché $A$ è simmetrica, il suo nucleo è il complemento ortogonale di $L_A$. La condizione $AB = 0$ dice che ogni colonna di $B$ sta nel nucleo di $A$, quindi $L_B$ è ortogonale a $L_A$. Inoltre $A = P_AAP_A$, perché $AP_A = A$ (le colonne di $A$ stanno in $L_A$) e $P_AA = (AP_A)^{\mathsf T} = A$. Quindi
$$ \mathbf{Z}^{\mathsf T}A\mathbf{Z} = (P_A\mathbf{Z})^{\mathsf T}A(P_A\mathbf{Z}) , \qquad \mathbf{Z}^{\mathsf T}B\mathbf{Z} = (P_B\mathbf{Z})^{\mathsf T}B(P_B\mathbf{Z}) . $$
La prima è una funzione di $P_A\mathbf{Z}$ e la seconda di $P_B\mathbf{Z}$. Questi due vettori sono indipendenti per il @cor:sdist-independent-projections, quindi le due forme sono indipendenti. Per il secondo enunciato, $A\mathbf{b} = \mathbf{0}$ mette $\mathbf{b}$ nel complemento ortogonale di $L_A$, e $\mathbf{b}^{\mathsf T}\mathbf{Z} = \mathbf{b}^{\mathsf T}P\mathbf{Z}$, dove $P$ è la proiezione sulla retta generata da $\mathbf{b}$. Vale lo stesso ragionamento.
:::

::: lean prop:nlm-craig
:::

Per il modello lineare, prendi $A = I - H$ e $B = H$. Allora $AB = H - H^2 = 0$, e la proposizione dà di nuovo l'indipendenza tra la somma dei quadrati dei residui e l'adattamento.

## La legge chi-quadrato non centrale

Sotto un'ipotesi alternativa, i vettori che entrano in una statistica del test hanno media non nulla. Sia $\mathbf{Y} \sim \mathcal{N}_r(\boldsymbol{\mu}, I_r)$. Scegli una matrice ortogonale $Q$ tale che $Q\boldsymbol{\mu} = \lVert\boldsymbol{\mu}\rVert\mathbf{e}_1$. Allora $Q\mathbf{Y} \sim \mathcal{N}_r(\lVert\boldsymbol{\mu}\rVert\mathbf{e}_1, I_r)$ per la @prop:sdist-orthogonal-invariance, e $\lVert Q\mathbf{Y} \rVert = \lVert \mathbf{Y} \rVert$. Quindi la legge di $\lVert\mathbf{Y}\rVert^2$ dipende da $\boldsymbol{\mu}$ solo attraverso $\lVert\boldsymbol{\mu}\rVert^2$.

::: definition def:nlm-noncentral-chi-squared (Leggi chi-quadrato e F non centrali)
Sia $\mathbf{Y} \sim \mathcal{N}_r(\boldsymbol{\mu}, I_r)$ e $\lambda = \lVert\boldsymbol{\mu}\rVert^2$. La legge di $\lVert\mathbf{Y}\rVert^2$ è la **legge chi-quadrato non centrale** con $r$ gradi di libertà e **noncentralità** $\lambda$, che si scrive $\chi^2(r, \lambda)$. Se $U \sim \chi^2(q, \lambda)$ e $W \sim \chi^2(m)$ sono indipendenti, la legge di $\frac{U/q}{W/m}$ è la **legge F non centrale** $F(q, m, \lambda)$.
:::

::: lean def:nlm-noncentral-chi-squared
:::

Per $\lambda = 0$ queste sono le leggi $\chi^2(r)$ e $F(q, m)$ del Capitolo 2.

::: proposition prop:nlm-noncentral-mean (Proprietà della legge chi-quadrato non centrale)
Sia $U \sim \chi^2(r, \lambda)$.

1. $E\,U = r + \lambda$ e $\operatorname{Var}U = 2r + 4\lambda$.
2. $E\,e^{tU} = (1 - 2t)^{-r/2}\exp\big(\frac{\lambda t}{1 - 2t}\big)$ per $t < \frac12$.
3. $U$ ha la legge di una miscela di Poisson: se $J \sim \operatorname{Poisson}(\frac{\lambda}{2})$ e, dato $J = j$, $U' \sim \chi^2(r + 2j)$, allora $U'$ ha la stessa legge di $U$.
4. Se $\mathbf{Y} \sim \mathcal{N}_n(\boldsymbol{\mu}, I_n)$ e $A$ è simmetrica con $A^2 = A$ e rango $r$, allora $\mathbf{Y}^{\mathsf T}A\mathbf{Y} \sim \chi^2(r, \boldsymbol{\mu}^{\mathsf T}A\boldsymbol{\mu})$.
:::

::: proof
2. Prendi $\boldsymbol{\mu} = \sqrt\lambda\,\mathbf{e}_1$. Allora $U = (\sqrt\lambda + Z_1)^2 + Z_2^2 + \dots + Z_r^2$ con $Z_j$ normali standard indipendenti. Completando il quadrato nell'integrale si ottiene, per $t < \frac12$,
$$ E\,e^{t(a + Z)^2} = \int_{-\infty}^{\infty} \frac{1}{\sqrt{2\pi}} e^{t(a + z)^2 - z^2/2}\,dz = (1 - 2t)^{-1/2}\exp\Big(\frac{a^2t}{1 - 2t}\Big) . $$
Moltiplica per $(1 - 2t)^{-(r-1)/2}$ per gli altri $r - 1$ termini.
1. Il logaritmo della funzione nella parte 2 è $K(t) = -\frac r2\ln(1 - 2t) + \frac{\lambda t}{1 - 2t}$. Allora $K'(0) = r + \lambda$ e $K''(0) = 2r + 4\lambda$, che sono la media e la varianza (@thm:mgf-moments).
3. La miscela ha funzione generatrice
$$ \sum_{j=0}^\infty e^{-\lambda/2}\frac{(\lambda/2)^j}{j!}(1 - 2t)^{-r/2 - j} = (1 - 2t)^{-r/2}\exp\Big(-\frac\lambda2 + \frac{\lambda/2}{1 - 2t}\Big) , $$
e $-\frac\lambda2 + \frac{\lambda/2}{1 - 2t} = \frac{\lambda t}{1 - 2t}$. Le due funzioni coincidono per $t < \frac12$, quindi le leggi coincidono per il @thm:mgf-uniqueness.
4. Scrivi $A = \sum_{j=1}^r \mathbf{u}_j\mathbf{u}_j^{\mathsf T}$ con $\mathbf{u}_j$ ortonormali, per il @thm:spectral-real. Allora $\mathbf{Y}^{\mathsf T}A\mathbf{Y} = \sum_{j=1}^r (\mathbf{u}_j^{\mathsf T}\mathbf{Y})^2$. Il vettore $(\mathbf{u}_1^{\mathsf T}\mathbf{Y}, \dots, \mathbf{u}_r^{\mathsf T}\mathbf{Y})$ è normale con covarianza $I_r$ e media $(\mathbf{u}_j^{\mathsf T}\boldsymbol{\mu})_j$, la cui lunghezza al quadrato è $\sum_j (\mathbf{u}_j^{\mathsf T}\boldsymbol{\mu})^2 = \boldsymbol{\mu}^{\mathsf T}A\boldsymbol{\mu}$.
:::

::: lean prop:nlm-noncentral-mean
:::

La parte 3 dà un modo per calcolare. La funzione di ripartizione di $\chi^2(r, \lambda)$ è una media di Poisson di quelle centrali, e la funzione `NoncentralChiSquaredCDF` di `linmodel` somma questa serie. La parte 1 mostra che la noncentralità sposta la media a destra di $\lambda$ e allarga la legge.

::: example ex:nlm-chi-squared-power (La potenza di un test chi-quadrato)
Tre strumenti misurano le stesse quantità con errori di varianza 1, e le letture hanno medie $\boldsymbol{\mu} \in \mathbb{R}^3$. Il test di $\boldsymbol{\mu} = \mathbf{0}$ al livello $0.05$ rifiuta quando $\lVert\mathbf{Y}\rVert^2 > \chi^2_{3, 0.05} = 7.815$. Sotto l'alternativa, $\lVert\mathbf{Y}\rVert^2 \sim \chi^2(3, \lVert\boldsymbol{\mu}\rVert^2)$, e la @fig:nlm-noncentral dà la potenza: $0.192$ quando $\lVert\boldsymbol{\mu}\rVert^2 = 2$, $0.441$ quando vale 5 e $0.761$ quando vale 10. La potenza dipende da $\boldsymbol{\mu}$ solo attraverso la sua lunghezza.
:::

::: figure fig:nlm-noncentral {fig=p2-nlm-noncentral width=1}
Le densità di $\chi^2(3, \lambda)$ per $\lambda = 0, 2, 5, 10$, con le loro medie $3 + \lambda$ indicate sull'asse. La linea tratteggiata è il quantile superiore al 5% $7.815$ di $\chi^2(3)$. L'area alla sua destra è $0.05$, $0.192$, $0.441$ e $0.761$.
:::

::: pitfall pit:nlm-noncentrality (Tre convenzioni per la noncentralità)
Questo libro usa $\lambda = \lVert\boldsymbol{\mu}\rVert^2$, così che la media sia $r + \lambda$. Alcuni libri e programmi chiamano noncentralità $\frac{\lambda}{2}$, che è la media della variabile di Poisson $J$ nella parte 3, e altri chiamano $\sqrt\lambda = \lVert\boldsymbol{\mu}\rVert$ con questo nome. Una potenza calcolata con la convenzione sbagliata è molto lontana dal valore giusto. Prima di usare una tavola o una funzione di una libreria, controllala con la media $r + \lambda$.
:::

::: check chk:nlm-quadratic-forms
1. $Z_1^2 + Z_1Z_2 + Z_2^2$ è chi-quadrato per un vettore normale standard $(Z_1, Z_2)$? Usa gli autovalori della sua matrice.
2. Trova la media e la varianza di $\chi^2(4, 6)$.
3. Sia $\mathbf{Z}$ normale standard in $\mathbb{R}^n$. Perché $\bar Z$ e $\sum_i (Z_i - \bar Z)^2$ sono indipendenti, per la @prop:nlm-craig?
:::
