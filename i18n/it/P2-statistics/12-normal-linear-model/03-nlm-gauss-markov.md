---
title: Il teorema di Gauss-Markov
source: content/P2-statistics/12-normal-linear-model/03-nlm-gauss-markov.md
source_hash: "7c85c509"
translator: agent
reviewed_by: ""
---

L'@ex:nlm-slopes ha trovato tre stimatori non distorti della pendenza e i minimi quadrati avevano la varianza più piccola. Questa sezione dimostra il **teorema di Gauss-Markov**: nessuno stimatore lineare non distorto può fare meglio, con qualsiasi disegno e per qualsiasi funzione lineare dei coefficienti. La dimostrazione è un'applicazione del teorema di Pitagora.

## Il teorema

Come nella @sec:nlm-linear-unbiased, gli errori soddisfano $E\boldsymbol{\varepsilon} = \mathbf{0}$ e $\operatorname{Cov}\boldsymbol{\varepsilon} = \sigma^2 I_n$, e non serve che siano normali. La matrice del disegno $X$ ha rango $p$, e $\hat{\boldsymbol{\beta}} = (X^{\mathsf T}X)^{-1}X^{\mathsf T}\mathbf{Y}$.

::: theorem thm:nlm-gauss-markov (Teorema di Gauss-Markov)
Supponi $\mathbf{Y} = X\boldsymbol{\beta} + \boldsymbol{\varepsilon}$, con $\operatorname{rank} X = p$, $E\boldsymbol{\varepsilon} = \mathbf{0}$ e $\operatorname{Cov}\boldsymbol{\varepsilon} = \sigma^2 I_n$.

1. Per ogni $\mathbf{a} \in \mathbb{R}^p$, lo stimatore $\mathbf{a}^{\mathsf T}\hat{\boldsymbol{\beta}}$ è il miglior stimatore lineare non distorto di $\mathbf{a}^{\mathsf T}\boldsymbol{\beta}$. Ogni altro stimatore lineare non distorto di $\mathbf{a}^{\mathsf T}\boldsymbol{\beta}$ ha varianza strettamente maggiore.
2. Se $C$ è una matrice $p \times n$ con $CX = I_p$, allora $\tilde{\boldsymbol{\beta}} = C\mathbf{Y}$ è non distorto per $\boldsymbol{\beta}$, e $\operatorname{Cov}\tilde{\boldsymbol{\beta}} - \operatorname{Cov}\hat{\boldsymbol{\beta}}$ è semidefinita positiva.
:::

::: proof
1. Sia $\mathbf{c}_* = X(X^{\mathsf T}X)^{-1}\mathbf{a}$. Allora $\mathbf{c}_*^{\mathsf T}\mathbf{Y} = \mathbf{a}^{\mathsf T}\hat{\boldsymbol{\beta}}$, e $X^{\mathsf T}\mathbf{c}_* = \mathbf{a}$, quindi questo stimatore è non distorto per l'@eq:nlm-unbiased. Sia $\mathbf{c}^{\mathsf T}\mathbf{Y}$ uno stimatore lineare non distorto di $\mathbf{a}^{\mathsf T}\boldsymbol{\beta}$, e poni $\mathbf{d} = \mathbf{c} - \mathbf{c}_*$. Allora $X^{\mathsf T}\mathbf{d} = \mathbf{a} - \mathbf{a} = \mathbf{0}$, quindi $\mathbf{d}$ è ortogonale a ogni colonna di $X$. Il vettore $\mathbf{c}_*$ è una combinazione delle colonne di $X$, quindi $\mathbf{c}_*^{\mathsf T}\mathbf{d} = 0$ e
$$ \operatorname{Var}\mathbf{c}^{\mathsf T}\mathbf{Y} = \sigma^2\lVert \mathbf{c}_* + \mathbf{d} \rVert^2 = \sigma^2\lVert \mathbf{c}_* \rVert^2 + \sigma^2\lVert \mathbf{d} \rVert^2 \ge \operatorname{Var}\mathbf{a}^{\mathsf T}\hat{\boldsymbol{\beta}} . $$
L'uguaglianza vale solo se $\mathbf{d} = \mathbf{0}$, cioè $\mathbf{c} = \mathbf{c}_*$.
2. La media è $E\,C\mathbf{Y} = CX\boldsymbol{\beta} = \boldsymbol{\beta}$. Sia $A = (X^{\mathsf T}X)^{-1}X^{\mathsf T}$ e $D = C - A$. Allora $DX = CX - AX = I_p - I_p = 0$. Quindi $AD^{\mathsf T} = (X^{\mathsf T}X)^{-1}(DX)^{\mathsf T} = 0$ e $DA^{\mathsf T} = 0$. Quindi
$$ \operatorname{Cov}\tilde{\boldsymbol{\beta}} = \sigma^2 CC^{\mathsf T} = \sigma^2(A + D)(A + D)^{\mathsf T} = \sigma^2 AA^{\mathsf T} + \sigma^2 DD^{\mathsf T} = \operatorname{Cov}\hat{\boldsymbol{\beta}} + \sigma^2 DD^{\mathsf T} . $$
La matrice $DD^{\mathsf T}$ è semidefinita positiva, poiché $\mathbf{u}^{\mathsf T}DD^{\mathsf T}\mathbf{u} = \lVert D^{\mathsf T}\mathbf{u} \rVert^2 \ge 0$.
:::

::: lean thm:nlm-gauss-markov
:::

Le due parti dicono la stessa cosa. La parte 2 dà $\mathbf{a}^{\mathsf T}(\operatorname{Cov}\tilde{\boldsymbol{\beta}} - \operatorname{Cov}\hat{\boldsymbol{\beta}})\mathbf{a} \ge 0$, che è la parte 1 per lo stimatore $\mathbf{a}^{\mathsf T}C\mathbf{Y}$. Viceversa, la parte 1 per ogni $\mathbf{a}$ dà la parte 2, per la @def:positive-semidefinite. La forma matriciale serve di più. Dice che la traccia di $\operatorname{Cov}\tilde{\boldsymbol{\beta}}$, cioè la somma delle varianze delle componenti, è almeno quella dei minimi quadrati. Dice anche che ogni ellissoide della forma $\{\mathbf{b} : \mathbf{b}^{\mathsf T}\Sigma^{-1}\mathbf{b} \le k\}$ per $\hat{\boldsymbol{\beta}}$ è contenuto in quello per $\tilde{\boldsymbol{\beta}}$ (@exr:nlm-ellipsoid-order).

Il vettore $\mathbf{c}_*$ è la soluzione più corta di $X^{\mathsf T}\mathbf{c} = \mathbf{a}$. Le soluzioni formano una traslazione del [[orthogonal-complement|complemento ortogonale]] dello [[column-space|spazio delle colonne]] di $X$, e la più corta è l'unica soluzione nello spazio delle colonne. Questa è la situazione dell'@ex:nlm-weighted-means in ogni dimensione.

::: example ex:nlm-endpoint (La retta degli estremi contro i minimi quadrati)
Per la molla, adatta una retta per gli estremi: la pendenza $\tilde\beta_1 = \frac{Y_5 - Y_1}{4}$, e l'intercetta $\tilde\beta_0 = \bar{Y} - 3\tilde\beta_1$, così che la retta passi per $(3, \bar Y)$. Tutti e due sono lineari e non distorti. Un calcolo diretto dà
$$ \operatorname{Cov}\tilde{\boldsymbol{\beta}} = \sigma^2 \begin{pmatrix} 1.325 & -0.375 \\ -0.375 & 0.125 \end{pmatrix} , \qquad \operatorname{Cov}\hat{\boldsymbol{\beta}} = \sigma^2 \begin{pmatrix} 1.1 & -0.3 \\ -0.3 & 0.1 \end{pmatrix} . $$
La differenza è $0.025\,\sigma^2 \begin{pmatrix} 9 & -3 \\ -3 & 1 \end{pmatrix}$, che è semidefinita positiva di rango 1. Si annulla nella direzione $\mathbf{a} = (1, 3)$: tutti e due gli stimatori danno $\bar Y$ per la risposta media $\beta_0 + 3\beta_1$ in $x = 3$, quindi lì coincidono.
:::

La @fig:nlm-gauss-markov mostra la forma matriciale in una simulazione. Le due nubi di punti hanno lo stesso centro, poiché tutti e due gli stimatori sono non distorti. La nube dei minimi quadrati è più stretta in ogni direzione tranne una.

::: figure fig:nlm-gauss-markov {fig=p2-nlm-gauss-markov width=1}
Le stime $(\tilde\beta_0, \tilde\beta_1)$ della retta degli estremi e $(\hat\beta_0, \hat\beta_1)$ dei minimi quadrati per 300 insiemi simulati di cinque letture della molla, con $\boldsymbol{\beta} = (1.3, 0.9)$, $\sigma = 0.8$ ed errori normali (seme 12). Le curve sono le ellissi che contengono il 95% di ogni legge normale. L'ellisse dei minimi quadrati è contenuta nell'altra e la tocca in due punti, dove la direzione $(1, 3)$ dell'@ex:nlm-endpoint dà varianze uguali.
:::

## Che cosa il teorema non dice

Il teorema confronta i minimi quadrati solo con stimatori lineari non distorti. Due tipi di rivali stanno fuori da questa classe.

Stimatori distorti possono avere un errore quadratico medio più piccolo. La regressione ridge (@thm:ols-ridge-mse) avvicina $\hat{\boldsymbol{\beta}}$ a $\mathbf{0}$ e aggiunge una distorsione, ma toglie più varianza di quanto valga il quadrato della distorsione quando le colonne di $X$ sono quasi dipendenti. Questo non contraddice il teorema, poiché la [[ridge-regression|regressione ridge]] è distorta.

Stimatori non lineari possono avere una varianza più piccola quando gli errori non sono normali. Se gli errori hanno code pesanti, una mediana degli $Y_i$ stima meglio il centro di una legge simmetrica di quanto faccia la media, e gli adattamenti resistenti ai valori anomali superano i minimi quadrati. P7, *Statistica matematica*, tratta questi adattamenti e la loro teoria asintotica.

Con errori normali, il secondo tipo di rivali sparisce. Per la @sec:nlm-model, la coppia $(\hat{\boldsymbol{\beta}}, \operatorname{RSS})$ è sufficiente e completa. Lo stimatore $\mathbf{a}^{\mathsf T}\hat{\boldsymbol{\beta}}$ è una funzione non distorta di questa coppia, quindi per il teorema di Lehmann e Scheffé (@thm:pest-lehmann-scheffe) ha la varianza più piccola tra tutti gli stimatori non distorti di $\mathbf{a}^{\mathsf T}\boldsymbol{\beta}$, lineari o meno. Per lo stesso motivo $s^2$ è il miglior stimatore non distorto di $\sigma^2$.

::: pitfall pit:nlm-best-in-class (Miglior stimatore lineare non distorto non significa miglior stimatore)
La parola «migliore» in BLUE si riferisce a una classe ristretta. Con errori a code pesanti, i minimi quadrati possono essere molto peggiori di un adattamento resistente ai valori anomali, e con colonne quasi dipendenti, un adattamento ridge può avere un errore quadratico medio molto più piccolo. Il teorema è una ragione per usare i minimi quadrati quando gli errori sono quasi normali e il disegno è ben condizionato. Non è una dimostrazione che i minimi quadrati siano la scelta giusta per ogni insieme di dati.
:::

## Il nome

Gauss diede il teorema nella sua memoria sulla combinazione delle osservazioni, pubblicata in parti nel 1821 e 1823 [@gauss1995]. Questa era la sua seconda giustificazione dei minimi quadrati. La prima, nel 1809, supponeva errori normali e trovava i valori più probabili; la seconda non richiedeva nessuna legge per gli errori, solo le loro varianze. Nel 1934 Jerzy Neyman chiamò il risultato teorema di Markoff, perché riteneva che il lavoro di un russo fosse stato trascurato [@neyman1934; @miller2026g]. Robin Plackett dimostrò nel 1949 che Markov non era andato oltre Gauss [@plackett1949]. Il nome composto Gauss-Markov divenne standard dopo i libri degli anni 1950 [@miller2026g].

::: check chk:nlm-gauss-markov
1. Nell'@ex:nlm-endpoint, trova la varianza di $\tilde\beta_0 + 3\tilde\beta_1$ e di $\hat\beta_0 + 3\hat\beta_1$.
2. Quale condizione del teorema non è soddisfatta per lo stimatore ridge?
3. Perché la dimostrazione della parte 1 richiede $\operatorname{Cov}\boldsymbol{\varepsilon} = \sigma^2 I_n$ e non solo $E\boldsymbol{\varepsilon} = \mathbf{0}$?
:::
