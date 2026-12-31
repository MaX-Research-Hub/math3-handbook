---
title: La legge normale multivariata
source: content/P2-statistics/02-sampling-laws/02-sdist-mvn.md
source_hash: "1ab0d1be"
translator: agent
reviewed_by: ""
---

Un campione $X_1, \ldots, X_n$ è un vettore aleatorio $\mathbf{X}$ in $\mathbb{R}^n$. Per studiare insieme $\overline{X}$ e $S^2$, abbiamo bisogno della legge congiunta di $\mathbf{X}$ e delle sue immagini lineari. Per i campioni normali, le leggi normali multivariate contengono tutto questo. P1 ha trattato il caso di due variabili (@def:bivariate-normal); questa sezione costruisce il caso generale a partire da variabili normali standard indipendenti, come P1 ha costruito $\mathcal{N}(\mu, \sigma^2)$ come $\mu + \sigma Z$.

## Vettori delle medie e matrici di covarianza

I vettori sono colonne, scritte in grassetto, e $\mathbf{a}^{\mathsf T}$ è la trasposta. Sia $\mathbf{X} = (X_1, \ldots, X_p)^{\mathsf T}$ un vettore aleatorio le cui componenti hanno varianze finite. Il suo valore atteso è il vettore $\mathbb{E}[\mathbf{X}]$ con componenti $\mathbb{E}[X_i]$. La sua **matrice di covarianza** è la matrice $p \times p$
$$ \operatorname{Cov}(\mathbf{X}) = \mathbb{E}\big[(\mathbf{X} - \mathbb{E}\mathbf{X})(\mathbf{X} - \mathbb{E}\mathbf{X})^{\mathsf T}\big] , $$
il cui elemento $(i, j)$ è $\operatorname{Cov}(X_i, X_j)$ (@def:covariance). La diagonale contiene le varianze. La matrice è simmetrica, poiché $\operatorname{Cov}(X_i, X_j) = \operatorname{Cov}(X_j, X_i)$.

Sia $B$ una matrice $q \times p$ e $\mathbf{c}$ un vettore in $\mathbb{R}^q$. Il valore atteso è lineare, quindi $\mathbb{E}[B\mathbf{X} + \mathbf{c}] = B \, \mathbb{E}[\mathbf{X}] + \mathbf{c}$. Il vettore $B\mathbf{X} + \mathbf{c}$ meno il suo valore atteso è $B(\mathbf{X} - \mathbb{E}\mathbf{X})$, quindi
$$ \operatorname{Cov}(B\mathbf{X} + \mathbf{c}) = \mathbb{E}\big[B(\mathbf{X} - \mathbb{E}\mathbf{X})(\mathbf{X} - \mathbb{E}\mathbf{X})^{\mathsf T} B^{\mathsf T}\big] = B \operatorname{Cov}(\mathbf{X}) \, B^{\mathsf T} . $$ {#eq:sdist-cov-rule}
Con $B = \mathbf{a}^{\mathsf T}$, una singola riga, la regola dà $\operatorname{Var}(\mathbf{a}^{\mathsf T}\mathbf{X}) = \mathbf{a}^{\mathsf T} \operatorname{Cov}(\mathbf{X}) \, \mathbf{a}$. Una varianza non è mai negativa, quindi una matrice di covarianza è semidefinita positiva (@def:positive-semidefinite), come la matrice di covarianza campionaria di A1 (@thm:covariance-psd). È singolare quando qualche combinazione $\mathbf{a}^{\mathsf T}\mathbf{X}$ ha varianza 0, cioè quando $\mathbf{X}$ sta su un iperpiano con probabilità 1.

## La definizione

Un vettore normale standard in $\mathbb{R}^k$ è un vettore $\mathbf{Z} = (Z_1, \ldots, Z_k)^{\mathsf T}$ di variabili normali standard indipendenti. Il suo valore atteso è $\mathbf{0}$ e la sua matrice di covarianza è l'identità $I_k$.

::: definition def:sdist-mvn (Legge normale multivariata)
Un vettore aleatorio $\mathbf{X}$ in $\mathbb{R}^p$ ha una **legge normale multivariata** se $\mathbf{X} = \boldsymbol{\mu} + A\mathbf{Z}$ per un vettore $\boldsymbol{\mu}$ in $\mathbb{R}^p$, una matrice $A$ di tipo $p \times k$ e un vettore normale standard $\mathbf{Z}$ in $\mathbb{R}^k$. Ponendo $\Sigma = AA^{\mathsf T}$, scriviamo $\mathbf{X} \sim \mathcal{N}_p(\boldsymbol{\mu}, \Sigma)$.
:::

::: lean def:sdist-mvn
:::

Per l'@eq:sdist-cov-rule, $\boldsymbol{\mu}$ è il valore atteso di $\mathbf{X}$ e $\Sigma = A I_k A^{\mathsf T}$ è la sua matrice di covarianza. Molte matrici $A$ danno un unico $\Sigma$; la funzione generatrice dei momenti mostra che la legge dipende solo da $\boldsymbol{\mu}$ e $\Sigma$. Per un vettore aleatorio, è $M_{\mathbf{X}}(\mathbf{t}) = \mathbb{E}[e^{\mathbf{t}^{\mathsf T}\mathbf{X}}]$ per $\mathbf{t}$ in $\mathbb{R}^p$. Poni $\mathbf{s} = A^{\mathsf T}\mathbf{t}$, così che $\mathbf{t}^{\mathsf T} A \mathbf{Z} = \mathbf{s}^{\mathsf T}\mathbf{Z} = \sum_j s_j Z_j$. Le $Z_j$ sono indipendenti, e $\mathbb{E}[e^{sZ_j}] = e^{s^2/2}$ (@prop:mgf-normal), quindi
$$ M_{\mathbf{X}}(\mathbf{t}) = e^{\mathbf{t}^{\mathsf T}\boldsymbol{\mu}} \prod_{j=1}^k e^{s_j^2 / 2} = \exp\Big(\mathbf{t}^{\mathsf T}\boldsymbol{\mu} + \frac12 \mathbf{t}^{\mathsf T}\Sigma\mathbf{t}\Big) , $$ {#eq:sdist-mvn-mgf}
perché $\sum_j s_j^2 = \mathbf{s}^{\mathsf T}\mathbf{s} = \mathbf{t}^{\mathsf T}AA^{\mathsf T}\mathbf{t}$. La funzione generatrice dipende solo da $\boldsymbol{\mu}$ e $\Sigma$. Il teorema di unicità (@thm:mgf-uniqueness) vale per i vettori aleatori: due vettori le cui funzione generatrice sono finite e uguali in un intorno di $\mathbf{0}$ hanno la stessa legge. Lo usiamo senza dimostrazione; la dimostrazione passa per le funzioni caratteristiche in $\mathbb{R}^p$ [@billingsley1995]. Quindi la legge $\mathcal{N}_p(\boldsymbol{\mu}, \Sigma)$ è ben definita.

Ogni matrice semidefinita positiva $\Sigma$ è la matrice di covarianza di un vettore normale. Il teorema spettrale (@thm:spectral-real) scrive $\Sigma = Q\Lambda Q^{\mathsf T}$ con $Q$ ortogonale e $\Lambda$ diagonale con elementi $\lambda_i \ge 0$. La matrice $A = Q\Lambda^{1/2}$, con gli elementi $\sqrt{\lambda_i}$ sulla diagonale di $\Lambda^{1/2}$, soddisfa $AA^{\mathsf T} = \Sigma$.

## Applicazioni affini

::: theorem thm:sdist-mvn-affine (Immagini affini di vettori normali)
Sia $\mathbf{X} \sim \mathcal{N}_p(\boldsymbol{\mu}, \Sigma)$, sia $B$ una matrice $q \times p$ e sia $\mathbf{c}$ un vettore in $\mathbb{R}^q$. Allora
$$ B\mathbf{X} + \mathbf{c} \sim \mathcal{N}_q(B\boldsymbol{\mu} + \mathbf{c}, \, B\Sigma B^{\mathsf T}) . $$
In particolare, ogni componente $X_i$ è $\mathcal{N}(\mu_i, \Sigma_{ii})$, e ogni combinazione $\mathbf{a}^{\mathsf T}\mathbf{X}$ è $\mathcal{N}(\mathbf{a}^{\mathsf T}\boldsymbol{\mu}, \mathbf{a}^{\mathsf T}\Sigma\mathbf{a})$.
:::

::: proof
Scrivi $\mathbf{X} = \boldsymbol{\mu} + A\mathbf{Z}$ con $AA^{\mathsf T} = \Sigma$. Allora $B\mathbf{X} + \mathbf{c} = (B\boldsymbol{\mu} + \mathbf{c}) + (BA)\mathbf{Z}$, che ha la forma della @def:sdist-mvn con la matrice $BA$. La sua matrice di covarianza è $BA(BA)^{\mathsf T} = BAA^{\mathsf T}B^{\mathsf T} = B\Sigma B^{\mathsf T}$. Per i casi particolari, prendi per $B$ la riga $\mathbf{e}_i^{\mathsf T}$ o la riga $\mathbf{a}^{\mathsf T}$, con $\mathbf{c} = \mathbf{0}$.
:::

::: lean thm:sdist-mvn-affine
:::

Il teorema afferma che la famiglia è chiusa rispetto alle applicazioni affini e che i parametri si trasformano secondo le regole dell'@eq:sdist-cov-rule. Per $p = 1$ si ha la regola per cui $a X + b$ è normale (@thm:normal-affine).

::: example ex:sdist-two-tests (Quale test va meglio?)
I punteggi di uno studente in due test sono $(X_1, X_2) \sim \mathcal{N}_2(\boldsymbol{\mu}, \Sigma)$ con $\boldsymbol{\mu} = (60, 65)^{\mathsf T}$, deviazioni standard 10 e 12 e correlazione 0.6. Quindi $\Sigma$ ha le righe $(100, 72)$ e $(72, 144)$. Qual è la probabilità che Minh, uno studente scelto a caso, ottenga un punteggio più alto nel secondo test? La differenza è $X_2 - X_1 = \mathbf{a}^{\mathsf T}\mathbf{X}$ con $\mathbf{a} = (-1, 1)^{\mathsf T}$. Per il @thm:sdist-mvn-affine è normale con media $65 - 60 = 5$ e varianza
$$ \mathbf{a}^{\mathsf T}\Sigma\mathbf{a} = 100 - 2 \cdot 72 + 144 = 100 . $$
Quindi $\mathbb{P}(X_2 > X_1) = \mathbb{P}(\mathcal{N}(5, 100) > 0) = \Phi(0.5) \approx 0.691$.
:::

## La densità

Quando $\Sigma$ è singolare, $\mathbf{X}$ vive su un sottospazio affine proprio di $\mathbb{R}^p$, e non ha densità. Quando $\Sigma$ è definita positiva, ne ha una.

::: proposition prop:sdist-mvn-density (La densità di un vettore normale) {lean="none: Mathlib has no density of the multivariate Gaussian law; the change of variables by a square root of the covariance matrix is long"}
Sia $\mathbf{X} \sim \mathcal{N}_p(\boldsymbol{\mu}, \Sigma)$ con $\Sigma$ definita positiva. Allora $\mathbf{X}$ ha densità
$$ f(\mathbf{x}) = \frac{1}{(2\pi)^{p/2} \sqrt{\det \Sigma}} \exp\Big(-\frac12 (\mathbf{x} - \boldsymbol{\mu})^{\mathsf T}\Sigma^{-1}(\mathbf{x} - \boldsymbol{\mu})\Big) , \qquad \mathbf{x} \in \mathbb{R}^p . $$ {#eq:sdist-mvn-density}
:::

::: proof
Poiché la legge dipende solo da $\boldsymbol{\mu}$ e $\Sigma$, possiamo prendere $\mathbf{X} = \boldsymbol{\mu} + A\mathbf{Z}$ con $A$ quadrata invertibile, per esempio il fattore di Cholesky, così che $k = p$. Il vettore $\mathbf{Z}$ ha densità $(2\pi)^{-p/2} e^{-\mathbf{z}^{\mathsf T}\mathbf{z}/2}$. L'applicazione $\mathbf{z} \mapsto \boldsymbol{\mu} + A\mathbf{z}$ è una biiezione di $\mathbb{R}^p$ con inversa $\mathbf{x} \mapsto A^{-1}(\mathbf{x} - \boldsymbol{\mu})$, la cui matrice jacobiana è $A^{-1}$. Per il cambio di variabile (@thm:change-of-variables), nella forma del @thm:jd-change-of-variables per $p$ variabili, $\mathbf{X}$ ha densità
$$ f(\mathbf{x}) = (2\pi)^{-p/2} \exp\Big(-\frac12 \lVert A^{-1}(\mathbf{x} - \boldsymbol{\mu}) \rVert^2\Big) \, |\det A^{-1}| . $$
Ora $\lVert A^{-1}\mathbf{y} \rVert^2 = \mathbf{y}^{\mathsf T}(A^{-1})^{\mathsf T}A^{-1}\mathbf{y} = \mathbf{y}^{\mathsf T}(AA^{\mathsf T})^{-1}\mathbf{y} = \mathbf{y}^{\mathsf T}\Sigma^{-1}\mathbf{y}$, e $\det \Sigma = (\det A)^2$, quindi $|\det A^{-1}| = (\det \Sigma)^{-1/2}$.
:::

Per $p = 2$, l'@eq:sdist-mvn-density è la densità normale bivariata di P1 (@def:bivariate-normal). La densità è costante sugli insiemi in cui la forma quadratica $(\mathbf{x} - \boldsymbol{\mu})^{\mathsf T}\Sigma^{-1}(\mathbf{x} - \boldsymbol{\mu})$ è costante. Con $\Sigma = Q\Lambda Q^{\mathsf T}$, questi insiemi sono ellissoidi centrati in $\boldsymbol{\mu}$ con gli assi lungo gli autovettori di $\Sigma$ e i semiassi proporzionali a $\sqrt{\lambda_i}$. La @fig:sdist-mvn-contours li disegna nel piano.

::: figure fig:sdist-mvn-contours {fig=p2-sdist-mvn-contours width=1}
Curve di livello di tre densità normali nel piano, ognuna ai livelli dove $(\mathbf{x} - \boldsymbol{\mu})^{\mathsf T}\Sigma^{-1}(\mathbf{x} - \boldsymbol{\mu}) = 1, 4, 9$. I segmenti sono gli assi delle ellissi: gli autovettori di $\Sigma$ moltiplicati per $\sqrt{\lambda_i}$. A sinistra: $\Sigma = I$, circonferenze. Al centro: $\Sigma$ diagonale con elementi 2 e 0.5. A destra: $\Sigma$ con varianze 1 e correlazione 0.8, autovalori 1.8 e 0.2 e assi lungo le diagonali.
:::

## Componenti non correlate sono indipendenti

Per variabili aleatorie qualsiasi, l'indipendenza implica covarianza nulla, ma il viceversa non vale. Per le componenti di un vettore normale il viceversa vale.

::: theorem thm:sdist-mvn-independence (Blocchi non correlati di un vettore normale sono indipendenti)
Sia $\mathbf{X} \sim \mathcal{N}_p(\boldsymbol{\mu}, \Sigma)$, e dividi $\mathbf{X}$ in due blocchi $\mathbf{X}_1$ in $\mathbb{R}^{p_1}$ e $\mathbf{X}_2$ in $\mathbb{R}^{p_2}$, con $\Sigma$ divisa allo stesso modo nei blocchi $\Sigma_{11}$, $\Sigma_{12}$, $\Sigma_{21}$ e $\Sigma_{22}$. Allora $\mathbf{X}_1$ e $\mathbf{X}_2$ sono indipendenti se e solo se $\Sigma_{12} = 0$, cioè se ogni componente di $\mathbf{X}_1$ è non correlata con ogni componente di $\mathbf{X}_2$. Lo stesso vale per più di due blocchi.
:::

::: proof
Se i blocchi sono indipendenti, la covarianza di una componente di un blocco con una componente dell'altro è 0 (@thm:expectation-product-independent). Viceversa, sia $\Sigma_{12} = 0$; allora $\Sigma_{21} = \Sigma_{12}^{\mathsf T} = 0$. Dividi $\mathbf{t}$ in $\mathbf{t}_1$ e $\mathbf{t}_2$. La forma quadratica nell'@eq:sdist-mvn-mgf non ha termini misti: $\mathbf{t}^{\mathsf T}\Sigma\mathbf{t} = \mathbf{t}_1^{\mathsf T}\Sigma_{11}\mathbf{t}_1 + \mathbf{t}_2^{\mathsf T}\Sigma_{22}\mathbf{t}_2$. Quindi
$$ M_{\mathbf{X}}(\mathbf{t}) = \exp\Big(\mathbf{t}_1^{\mathsf T}\boldsymbol{\mu}_1 + \frac12 \mathbf{t}_1^{\mathsf T}\Sigma_{11}\mathbf{t}_1\Big) \exp\Big(\mathbf{t}_2^{\mathsf T}\boldsymbol{\mu}_2 + \frac12 \mathbf{t}_2^{\mathsf T}\Sigma_{22}\mathbf{t}_2\Big) . $$
Per il @thm:sdist-mvn-affine, $\mathbf{X}_1 \sim \mathcal{N}_{p_1}(\boldsymbol{\mu}_1, \Sigma_{11})$ e $\mathbf{X}_2 \sim \mathcal{N}_{p_2}(\boldsymbol{\mu}_2, \Sigma_{22})$. Siano $\mathbf{Y}_1$ e $\mathbf{Y}_2$ vettori indipendenti con queste due leggi. La funzione generatrice della coppia $(\mathbf{Y}_1, \mathbf{Y}_2)$ è il prodotto delle loro funzione generatrice, che è il secondo membro qui sopra. Per unicità, i due blocchi di $\mathbf{X}$ sono indipendenti.
:::

::: lean thm:sdist-mvn-independence
:::

Il teorema richiede che la legge congiunta sia normale: due variabili normali con covarianza 0 possono non essere indipendenti.

::: check chk:sdist-mvn
1. Sia $\mathbf{X} \sim \mathcal{N}_3(\mathbf{0}, I_3)$. Determina la legge di $X_1 + X_2 + X_3$ e la legge della coppia $(X_1 + X_2, X_1 - X_2)$. Le due componenti della coppia sono indipendenti?
2. La matrice con le righe $(1, 2)$ e $(2, 1)$ può essere la matrice di covarianza di un vettore aleatorio?
3. Sia $\mathbf{X} \sim \mathcal{N}_2(\mathbf{0}, \Sigma)$ con varianze 4 e 9 e covarianza 3. Trova il numero $b$ per cui $X_2 - bX_1$ è indipendente da $X_1$.
:::
