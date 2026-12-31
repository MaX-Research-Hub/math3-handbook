---
title: Il campione normale
source: content/P2-statistics/02-sampling-laws/05-sdist-normal-sample.md
source_hash: "ab290fa3"
translator: agent
reviewed_by: ""
---

Ora possiamo dimostrare il fatto alla base del riquadro sinistro della @fig:sdist-opening. Siano $X_1, \ldots, X_n$ i.i.d. $\mathcal{N}(\mu, \sigma^2)$. Il vettore dei dati $\mathbf{X} = (X_1, \ldots, X_n)^{\mathsf T}$ è $\mathcal{N}_n(\mu\mathbf{1}, \sigma^2 I)$: è $\mu\mathbf{1} + \sigma\mathbf{Z}$ con $\mathbf{Z}$ un vettore normale standard. La media campionaria e la varianza campionaria sono le due parti della decomposizione di $\mathbf{X}$ lungo la retta generata da $\mathbf{1}$ e il suo complemento ortogonale, che la @fig:sdist-helmert ha rappresentata per $n = 3$.

## Il teorema

::: theorem thm:sdist-normal-sample (La media e la varianza di un campione normale)
Siano $X_1, \ldots, X_n$ i.i.d. $\mathcal{N}(\mu, \sigma^2)$ con $n \ge 2$, e siano $\overline{X}$ e $S^2$ la media campionaria e la varianza campionaria. Allora

1. $\overline{X} \sim \mathcal{N}(\mu, \frac{\sigma^2}{n})$;
2. $\frac{(n - 1)S^2}{\sigma^2} \sim \chi^2(n - 1)$;
3. $\overline{X}$ e $S^2$ sono indipendenti.
:::

::: proof
Scrivi $\mathbf{X} = \mu\mathbf{1} + \sigma\mathbf{Z}$, dove $\mathbf{Z} = \frac{\mathbf{X} - \mu\mathbf{1}}{\sigma}$ è un vettore normale standard in $\mathbb{R}^n$. Sia $P = \frac1n \mathbf{1}\mathbf{1}^{\mathsf T}$, la matrice $n \times n$ con tutti gli elementi uguali a $\frac1n$. È la matrice di proiezione sulla retta generata da $\mathbf{1}$ (@prop:orth-projection-formula), di rango 1. Per ogni vettore $\mathbf{z}$, $P\mathbf{z} = \overline{z}\mathbf{1}$, dove $\overline{z}$ è la media delle componenti, e $(I - P)\mathbf{z} = \mathbf{z} - \overline{z}\mathbf{1}$ è il vettore degli scarti.

Applica questo a $\mathbf{Z}$. Poiché $\overline{X} = \mu + \sigma\overline{Z}$ e $X_i - \overline{X} = \sigma(Z_i - \overline{Z})$,
$$ \overline{X} = \mu + \frac{\sigma}{n} \mathbf{1}^{\mathsf T}P\mathbf{Z} , \qquad \frac{(n - 1)S^2}{\sigma^2} = \sum_{i=1}^n (Z_i - \overline{Z})^2 = \lVert (I - P)\mathbf{Z} \rVert^2 . $$
Per il @thm:sdist-projection-chi-squared con $r = 1$, $\lVert (I - P)\mathbf{Z} \rVert^2 \sim \chi^2(n - 1)$, che è la parte 2. Per lo stesso teorema, $P\mathbf{Z}$ e $(I - P)\mathbf{Z}$ sono indipendenti. La media $\overline{X}$ è una funzione di $P\mathbf{Z}$ e $S^2$ è una funzione di $(I - P)\mathbf{Z}$, quindi sono indipendenti (@prop:jd-functions-independent). Questa è la parte 3. La parte 1 segue dal @thm:sdist-mvn-affine, poiché $\overline{X} = \frac1n \mathbf{1}^{\mathsf T}\mathbf{X}$ è una funzione lineare di un vettore normale, con la media e la varianza della @prop:sdist-mean-of-mean.
:::

::: lean thm:sdist-normal-sample
:::

Gli $n$ scarti $X_i - \overline{X}$ hanno somma 0, quindi appartengono a un sottospazio di dimensione $n - 1$: ecco da dove viene $n - 1$. La matrice di Helmert della @sec:sdist-orthogonal è una base di questo tipo, e l'@exr:sdist-normal-sample-helmert rifà la dimostrazione con essa.

Per la @prop:sdist-chi-squared-mgf, $\frac{(n - 1)S^2}{\sigma^2}$ ha media $n - 1$, il che dà di nuovo $\mathbb{E}[S^2] = \sigma^2$, e varianza $2(n - 1)$, il che dà
$$ \operatorname{Var}(S^2) = \frac{\sigma^4}{(n - 1)^2} \cdot 2(n - 1) = \frac{2\sigma^4}{n - 1} . $$ {#eq:sdist-var-s2}
Per $n = 10$ la deviazione standard di $S^2$ è $\sigma^2\sqrt{2/9} \approx 0.47\sigma^2$.

::: example ex:sdist-bottles (Una macchina che riempie bottiglie)
La macchina di Kenji riempie bottiglie con volumi di legge $\mathcal{N}(\mu, \sigma^2)$ con $\sigma = 2$ ml. Ogni ora misura $n = 10$ bottiglie.

1. La probabilità che $\overline{X}$ sia entro 1 ml da $\mu$ è $\mathbb{P}(|Z| \le \frac{1}{2/\sqrt{10}}) = 2\Phi(1.581) - 1 \approx 0.886$.
2. Kenji vuole un limite di allarme $c$ per la deviazione standard campionaria $S$ tale che $\mathbb{P}(S > c) = 0.025$ quando la macchina funziona bene. Per la parte 2 del teorema, $\frac{9S^2}{4} \sim \chi^2(9)$, e $\chi^2_{9,0.025} = 19.023$. Quindi $c^2 = \frac{4 \cdot 19.023}{9} = 8.455$ e $c \approx 2.91$ ml.
3. La probabilità che in una stessa ora la media sia entro 1 ml da $\mu$ e $S \le 2.91$, è il prodotto $0.886 \cdot 0.975 \approx 0.864$, per la parte 3.
:::

## Solo la legge normale ha questa proprietà

Il riquadro destro della @fig:sdist-opening mostra che la parte 3 non vale per la legge esponenziale: lì $\operatorname{Cov}(\overline{X}, S^2) = \frac{\mu_3}{n}$, con il terzo momento centrale $\mu_3$ (@exr:sdist-var-s2). L'indipendenza caratterizza la legge normale. Eugene Lukacs dimostrò nel 1942 che se $X_1, \ldots, X_n$ sono i.i.d. con varianza finita, $n \ge 2$, e $\overline{X}$ e $S^2$ sono indipendenti, allora la legge di $X_1$ è normale [@lukacs1942]. Enunciamo il risultato senza dimostrazione.

::: pitfall pit:sdist-variance-not-robust (La legge chi-quadrato di $S^2$ richiede dati normali)
Per una legge con quarto momento finito e eccesso di curtosi $\kappa = \frac{\mathbb{E}[(X - \mu)^4]}{\sigma^4} - 3$, un calcolo più lungo dello stesso tipo di quello della @prop:sdist-unbiased-s2 dà
$$ \operatorname{Var}(S^2) = \sigma^4 \Big(\frac{2}{n - 1} + \frac{\kappa}{n}\Big) . $$
Per dati normali $\kappa = 0$ e questo è l'@eq:sdist-var-s2. Per dati esponenziali $\kappa = 6$, e con $n = 10$ la varianza è $0.82\sigma^4$ invece di $0.22\sigma^4$, quasi quattro volte più grande. Il rapporto tra i due termini non tende a 0 al crescere di $n$, quindi gli intervalli e i test per $\sigma^2$ che usano la parte 2 sono errati per leggi con code pesanti, anche per campioni grandi. Le procedure $t$ per $\mu$ si comportano molto meglio (@sec:sdist-large-samples).
:::

::: check chk:sdist-normal-sample
1. Siano $X_1, \ldots, X_{16}$ i.i.d. $\mathcal{N}(50, 64)$. Determina le leggi di $\overline{X}$ e di $\frac{15S^2}{64}$. Quanto valgono $\mathbb{E}[S^2]$ e $\operatorname{Var}(S^2)$?
2. Nella dimostrazione, quale matrice di proiezione dà gli scarti, e quanto vale la sua traccia?
3. Ana dice: «Per qualsiasi campione, la media e la varianza sono non correlate, poiché misurano cose diverse.» Da' una legge per cui si sbaglia.
:::
