---
title: Soluzioni
source: content/C5-data-analysis/08-mixture-models/solutions.md
source_hash: "88a668e6"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:gmm-opening
1. Il tipo lungo ha peso 0.6924, quindi circa il 69 per cento delle eruzioni.
2. Una densità normale ha un solo massimo, nella sua media. La media 72.31 si trova nella valle tra i due massimi dei tempi di attesa, dove cadono poche attese, e la curva è troppo bassa in entrambi i massimi.
3. No. Anche il tipo lungo ha densità positiva in 54. La responsabilità è $0.3076 f(54; 54.20, 4.95^2) / f(54) = 0.997$, vicina a 1 ma inferiore a 1.
:::

::: answer chk:gmm-mixtures
1. $d = 2 + 3 \cdot 2 + 3 \cdot 3 = 17$.
2. Tutti i termini della somma interna sono almeno 0, quindi la somma è almeno ciascuno di essi, e il logaritmo è crescente.
3. La densità è massima in $x = \mu_j$, dove vale $(2\pi)^{-1} \det(\varepsilon I)^{-1/2} = (2\pi\varepsilon)^{-1}$. Quindi quella parte vale al massimo $1 / (4\pi\varepsilon)$.
:::

::: answer chk:gmm-em
1. $\mathcal{Z}$ ha $2^{299}$ elementi, e il passo E calcola $299 \cdot 2 = 598$ responsabilità.
2. La disuguaglianza di Gibbs (@thm:mle-gibbs): la divergenza di Kullback-Leibler è almeno 0.
3. $F(q, \theta_t) = \ell(\theta_t)$, per il caso di uguaglianza nella @prop:gmm-elbo.
:::

::: answer chk:gmm-gaussian
1. $N_1 = 1 + 0.5 + 0 = 1.5$ e $\hat\mu_1 = (1 \cdot 0 + 0.5 \cdot 2 + 0 \cdot 4) / 1.5 = \frac23$.
2. Per un punto lontano da tutte le componenti ogni $a_{ij}$ è un numero negativo grande, e $e^{a_{ij}}$ viene arrotondato a 0, quindi il logaritmo della somma sarebbe $-\infty$. Raccogliendo il più grande $a_{ij}$, il termine maggiore è $e^0 = 1$, e la somma sta tra 1 e $k$.
3. $B = S^{1/2} \Sigma^{-1} S^{1/2}$, che è $I$ quando $\Sigma = S$.
:::

::: answer chk:gmm-hard
1. $\gamma_{i1} = e^{-1/2} / (e^{-1/2} + e^{-3/2}) = 1 / (1 + e^{-1}) = 0.731$.
2. Il punto richiede un centro più vicino unico. In caso di parità, le due responsabilità tendono a $\frac12$ ciascuna.
3. Il k-means assegna a ogni uccello un'etichetta e non ha un modello probabilistico. Le distanze dai centri non dicono quanto è probabile ciascun cluster.
:::

::: answer chk:gmm-convergence
1. Un adattamento con $k$ componenti è anche un adattamento con $k + 1$, con una componente aggiunta di peso 0. Quindi la verosimiglianza massima sulla famiglia più grande è almeno altrettanto grande.
2. Per $\frac12 \log 221 = 2.70$.
3. Che le componenti si sovrappongono e la verosimiglianza è piatta in una certa direzione, quindi i parametri sono determinati male.
:::

::: answer chk:gmm-missing
1. Tutti gli $x_i$ sono osservati, quindi ogni passo M calcola la media e la varianza degli stessi numeri.
2. Nel limite EM aggiunge $m \tau^2 = 6 \cdot 373.25 = 2239.5$, perché $E(y_i^2 \mid x_i) = \hat y_i^2 + \tau^2$: un riempimento è un'ipotesi con dispersione $\tau^2$.
3. Per il fattore $m / n = 0.4$, una volta che la retta è arrivata al limite.
:::

## Esercizi

::: solution exr:gmm-resp-hand
Le due densità normali condividono la loro costante, quindi
$$ \gamma_1(x) = \frac{e^{-x^2/2}}{e^{-x^2/2} + e^{-(x - 2)^2/2}} = \frac{1}{1 + e^{(x^2 - (x - 2)^2)/2}} = \frac{1}{1 + e^{2x - 2}} . $$
In $x = 1.5$ si ha $1 / (1 + e) = 0.269$, e $\gamma_2 = 0.731$.
:::

::: solution exr:gmm-density-hand
Con $\varphi(1) = 0.24197$ per la densità normale standard, la seconda componente ha densità $\frac12 \varphi\big(\frac{1 - 3}{2}\big) = 0.12099$ in 1. Quindi $f(1) = 0.3 \cdot 0.24197 + 0.7 \cdot 0.12099 = 0.07259 + 0.08469 = 0.1573$. La seconda componente ha la responsabilità maggiore, $0.08469 / 0.1573 = 0.538$, benché la sua media sia più lontana, perché ha il peso e la dispersione maggiori.
:::

::: solution exr:gmm-params-hand
Tutti e quattro hanno $k - 1$ pesi e $kp$ medie. Le covarianze aggiungono (a) $kp(p+1)/2$, (b) $kp$, (c) $k$ e (d) $p(p+1)/2$. Per $k = 3$ e $p = 4$ i totali sono 44, 26, 17 e 24.
:::

::: solution exr:gmm-one-normal-bounded
1. Con $k = 1$ ogni responsabilità è 1, quindi $Q(\theta \mid \theta') = \ell(\theta)$, e il @thm:gmm-m-step dice che $\ell$ è massima in $\mu = \bar x$ e $\Sigma = S$. Lì le forme quadratiche danno $\sum_i (x_i - \bar x)^{\mathsf T} S^{-1} (x_i - \bar x) = n \operatorname{tr}(S^{-1} S) = np$, quindi $\ell = -\frac n2 \log\det(2\pi S) - \frac{np}{2}$.
2. Supponi che tutti i punti soddisfino $v^{\mathsf T} x_i = c$ con $\lVert v \rVert = 1$. Prendi $\mu = \bar x$ e $\Sigma_s = (I - v v^{\mathsf T}) + s^2 v v^{\mathsf T}$. Allora $\det\Sigma_s = s^2$ e $\Sigma_s^{-1} = (I - v v^{\mathsf T}) + s^{-2} v v^{\mathsf T}$. Poiché $v^{\mathsf T}(x_i - \bar x) = 0$, le forme quadratiche non dipendono da $s$, e $\ell = c' - n \log s \to \infty$ per $s \to 0$.
:::

::: solution exr:gmm-elbo-kl
Qui $F(q, \theta) = E \log Y$ e
$$ E \, Y = \sum_{z} q(z) \frac{f(x, z; \theta)}{q(z)} = f(x; \theta) . $$
Il logaritmo è concavo, quindi la disuguaglianza di Jensen dà $E \log Y \le \log E \, Y = \ell(\theta)$. Per il caso di uguaglianza questa via richiede la forma stretta della disuguaglianza di Jensen, dalla parte 3 dell'@exr:exp-jensen-cases: per una funzione strettamente concava, l'uguaglianza vale solo quando $Y$ è costante. Allora $f(x, z; \theta) = c \, q(z)$ per ogni $z$, e sommando su $z$ si ottiene $c = f(x; \theta)$, e $q = f(\cdot \mid x; \theta)$.
:::

::: solution exr:gmm-label-switching
1. $\pi f(x; \mu, \sigma^2) + (1 - \pi) f(x; \mu, \sigma^2) = f(x; \mu, \sigma^2)$ per ogni $\pi$. Quindi un intero segmento di parametri dà una sola densità, e il modello non è identificabile lì, nemmeno a meno dell'ordine delle componenti. I dati non possono stimare $\pi$ in un punto simile.
2. La media ha i pesi $\frac12, \frac12$, entrambe le medie $\frac12(\mu_1 + \mu_2)$ ed entrambe le varianze $\frac12(\sigma_1^2 + \sigma_2^2)$. Le sue due componenti sono uguali, quindi è una sola legge normale. Per le attese si ottiene $\mathcal{N}(67.28, 40.44)$, con un solo massimo nella valle dei dati. Le esecuzioni che restituiscono $\theta$ e $\theta^\sigma$ descrivono lo stesso adattamento, quindi le componenti vanno abbinate, per esempio ordinando le medie, prima di fare qualsiasi media.
:::

::: solution exr:gmm-weights-lagrange
Poni $L = \sum_j N_j \log \pi_j - \lambda (\sum_j \pi_j - 1)$. Allora $\partial L / \partial \pi_j = N_j / \pi_j - \lambda = 0$ dà $\pi_j = N_j / \lambda$, e il vincolo dà $\lambda = \sum_j N_j = n$. Quindi $\pi_j = N_j / n > 0$, e i vincoli $\pi_j \ge 0$ sono soddisfatti. La condizione di Lagrange dà solo un punto critico. Qui è un massimo perché $\sum_j N_j \log \pi_j$ è una [[concave-function|funzione concava]] sull'insieme convesso dei pesi. La dimostrazione con $\log u \le u - 1$ confronta $\hat\pi$ direttamente con ogni altro punto, quindi non richiede né derivate né una verifica del secondo ordine.
:::

::: solution exr:gmm-fisher
1. $\nabla \ell(\theta') = \sum_z \nabla_\theta f(x, z; \theta') / f(x; \theta')$, una somma finita di derivate. Il gradiente di $Q(\cdot \mid \theta')$ in $\theta'$ è
$$ \sum_z f(z \mid x; \theta') \frac{\nabla_\theta f(x, z; \theta')}{f(x, z; \theta')} = \sum_z \frac{\nabla_\theta f(x, z; \theta')}{f(x; \theta')} , $$
la stessa somma.
2. In un massimo interno il gradiente di $Q(\cdot \mid \theta')$ è 0, quindi $\nabla \ell(\theta') = 0$ per la parte 1.
3. Per la parte 1 il passo è $\theta_{t+1} = \theta_t + s \nabla \ell(\theta_t)$, cioè ascesa del gradiente su $\ell$.
:::

::: solution exr:gmm-m-step-calculus
1. Con $P = \Sigma^{-1}$, la parte di $Q_j$ che dipende da $\mu$ e $P$ è $\frac12 \sum_i \gamma_{ij} \big( \log\det P - (x_i - \mu)^{\mathsf T} P (x_i - \mu) \big)$. Il gradiente in $\mu$ è $\sum_i \gamma_{ij} P (x_i - \mu)$, che è 0 in $\mu = \hat\mu_j$. Con $\partial \log\det P / \partial P = P^{-1}$ e $\partial \operatorname{tr}(P A) / \partial P = A$, il gradiente in $P$ è $\frac12 \big( N_j P^{-1} - \sum_i \gamma_{ij} (x_i - \mu)(x_i - \mu)^{\mathsf T} \big)$, che è 0 in $P^{-1} = \hat\Sigma_j$. I pesi seguono dall'@exr:gmm-weights-lagrange.
2. Scrivi $\phi(P) = -\log\det P + \operatorname{tr}(P S)$. Lungo una retta $P + tA$, $-\log\det(P + tA) = -\log\det P - \sum_l \log(1 + t \nu_l)$, dove i $\nu_l$ sono gli autovalori di $P^{-1/2} A P^{-1/2}$, ed è convessa in $t$. Quindi $\phi$ è convessa, e per ogni $P^*$ e $P$ nell'insieme, $\phi(P) \ge \phi(P^*) + \operatorname{tr}\big( \nabla\phi(P^*) (P - P^*) \big)$. Prendi $P^* = \Sigma_\varepsilon^{-1}$. Allora $\nabla\phi(P^*) = S - \Sigma_\varepsilon = -K$ con $K = U \operatorname{diag}(\max(\lambda_l, \varepsilon) - \lambda_l) U^{\mathsf T}$, che è semidefinita positiva. Ogni elemento diagonale di $K$ è 0 tranne quando $\max(\lambda_l, \varepsilon) = \varepsilon$, quindi $K (P^* - \varepsilon^{-1} I) = 0$. Quindi
$$ \phi(P) - \phi(P^*) \ge \operatorname{tr}\big( K (P^* - P) \big) = \operatorname{tr}\big( K (\varepsilon^{-1} I - P) \big) \ge 0 , $$
poiché la traccia del prodotto di due matrici semidefinite positive è almeno 0, e $\varepsilon^{-1} I - P$ è semidefinita positiva per ogni $P$ nell'insieme. Poiché $g(\Sigma) = \phi(\Sigma^{-1})$, la matrice $\Sigma_\varepsilon$ minimizza $g$ sull'insieme.
:::

::: solution exr:gmm-hard-unequal
1. Dividi il numeratore e il denominatore di $\gamma_{ij}$ per $\pi_c \exp(-d_{ic} / (2\sigma^2))$. Ogni termine con $l \ne c$ diventa $(\pi_l / \pi_c) \exp(-(d_{il} - d_{ic}) / (2\sigma^2))$, che tende comunque a 0, poiché un fattore fisso non cambia il limite.
2. $\gamma_1(x) = \frac12$ quando $\pi_1 e^{-\lVert x - \mu_1 \rVert^2 / (2\sigma^2)} = \pi_2 e^{-\lVert x - \mu_2 \rVert^2 / (2\sigma^2)}$, cioè $\lVert x - \mu_1 \rVert^2 - \lVert x - \mu_2 \rVert^2 = 2\sigma^2 \log(\pi_1 / \pi_2)$. Con il punto medio $c = \frac12(\mu_1 + \mu_2)$, il primo membro è $2 (x - c)^{\mathsf T} (\mu_2 - \mu_1)$. Quindi l'insieme è l'iperpiano $(x - c)^{\mathsf T} u = \sigma^2 \log(\pi_1 / \pi_2) / \lVert \mu_2 - \mu_1 \rVert$, con $u$ il versore da $\mu_1$ verso $\mu_2$. Quando $\pi_1 > \pi_2$ si sposta verso $\mu_2$, quindi la componente più pesante si prende più spazio. Lo spostamento tende a 0 con $\sigma$.
:::

::: solution exr:gmm-missing-factor
1. Per $i \in \mathcal{M}$ la densità osservata è $\int f(x_i) f(y \mid x_i) \, dy = f(x_i)$. Quindi la verosimiglianza è $\prod_i f(x_i; \mu_x, \sigma_{xx}) \prod_{i \in O} f(y_i \mid x_i; \alpha, \beta, \tau^2)$. L'applicazione da $(\mu_x, \sigma_{xx}, \alpha, \beta, \tau^2)$ ai cinque momenti, con $\mu_y = \alpha + \beta \mu_x$, $\sigma_{xy} = \beta \sigma_{xx}$ e $\sigma_{yy} = \tau^2 + \beta^2 \sigma_{xx}$, è iniettiva, e i due fattori non hanno un parametro in comune. Il primo fattore è un campione normale, massimizzato da $\bar x$ e $\frac1n \sum_i d_i^2$. Il secondo è un modello lineare normale sugli $n - m$ indici di $O$, massimizzato dalla retta dei minimi quadrati e $\tau^2 = \mathrm{RSS}_O / (n - m)$.
2. Questi sono i valori nel limite del @thm:gmm-missing-normal, quindi EM converge alla stima di massima verosimiglianza.
3. $\hat\mu_y = 104.19$ e la correlazione $\hat\sigma_{xy} / (\hat\sigma_{xx} \hat\sigma_{yy})^{1/2} = 0.8639$.
:::

::: solution exr:gmm-dlr-rate
Poiché $M(\theta')$ massimizza $Q(\cdot \mid \theta')$, $\nabla_1 Q(M(\theta'), \theta') = 0$ per $\theta'$ vicino a $\theta^*$, dove $\nabla_1$ è il gradiente nel primo argomento. Deriva in $\theta^*$, con $M(\theta^*) = \theta^*$: $\nabla_{11} Q \, J + \nabla_{12} Q = 0$, quindi $J = I_c^{-1} \nabla_{12} Q(\theta^* \mid \theta^*)$. Scrivi $Q(\theta \mid \theta') = \ell(\theta) + H(\theta \mid \theta')$ come nella dimostrazione del @thm:gmm-em-ascent. Allora $\nabla_{12} Q = \nabla_{12} H$. Per l'@exr:gmm-fisher con $H$ al posto di $Q$, $\nabla_1 H(\theta' \mid \theta') = \sum_z \nabla_\theta f(z \mid x; \theta') = 0$ per ogni $\theta'$, e la derivata di questa identità dà $\nabla_{11} H + \nabla_{12} H = 0$ in $(\theta^*, \theta^*)$. Quindi $\nabla_{12} Q = I_m$ con $I_m = -\nabla_{11} H(\theta^* \mid \theta^*)$, che è semidefinita positiva perché $H(\cdot \mid \theta^*)$ è massima in $\theta^*$ per la disuguaglianza di Gibbs. Inoltre $I_c = I_o + I_m$. Quindi $J = I_c^{-1} I_m = I - I_c^{-1} I_o$. La matrice $J$ ha gli stessi autovalori della matrice simmetrica $I_c^{-1/2} I_m I_c^{-1/2} = I - I_c^{-1/2} I_o I_c^{-1/2}$. La prima forma è semidefinita positiva, quindi gli autovalori sono almeno 0. La seconda forma è $I$ meno una matrice definita positiva, quindi sono minori di 1. La matrice $I_m$ è l'informazione di Fisher delle variabili latenti date le osservazioni: l'informazione che aggiungerebbe un campione completo.
:::

::: solution exr:gmm-wu
Il passo M ha un punto di massimo per ogni $\theta_t$, quindi la successione esiste. Tutti i $\theta_t$ stanno nell'insieme compatto $K = \{\ell \ge \ell(\theta_0)\}$, per il @thm:gmm-em-ascent, e $\ell(\theta_t)$ cresce fino a un limite $\ell^*$, finito perché $\ell$ è continua su $K$. Sia $\theta_{t_s} \to \bar\theta$. Passando a un'altra sottosuccessione, $\theta_{t_s + 1} \to \tilde\theta$ in $K$. Per ogni $\theta$, $Q(\theta_{t_s + 1} \mid \theta_{t_s}) \ge Q(\theta \mid \theta_{t_s})$, e la continuità dà $Q(\tilde\theta \mid \bar\theta) \ge Q(\theta \mid \bar\theta)$: l'applicazione del passo M è chiusa. Per continuità $\ell(\tilde\theta) = \ell(\bar\theta) = \ell^*$. Applica il @thm:gmm-em-ascent al passo da $\bar\theta$ a $\tilde\theta$: $0 = \ell(\tilde\theta) - \ell(\bar\theta) \ge Q(\tilde\theta \mid \bar\theta) - Q(\bar\theta \mid \bar\theta) \ge 0$. Quindi $\bar\theta$ massimizza anche $Q(\cdot \mid \bar\theta)$, e poiché $\Theta$ è aperto e $f(x, z; \theta)$ è derivabile in $\theta$, la parte 2 dell'@exr:gmm-fisher mostra che $\bar\theta$ è un punto critico di $\ell$, con $\ell(\bar\theta) = \ell^*$.
:::

::: solution exr:gmm-bic-faithful
Il programma stampa i valori della tabella nella @sec:gmm-convergence. Per $k = 3$ i pesi e le medie, per il tempo di attesa medio, sono 0.362 in $(55.18, 4.56)$, 0.324 in $(79.19, 3.84)$ e 0.314 in $(84.49, 1.89)$. Per $k = 4$ sono 0.240 in $(52.10, 4.52)$, 0.327 in $(72.48, 4.40)$, 0.133 in $(79.50, 2.98)$ e 0.300 in $(84.63, 1.89)$. La componente delle eruzioni lunghe, larga nelle attese con $k = 2$, si divide in eruzioni dopo attese corte e dopo attese lunghe. Le eruzioni corte restano insieme.
:::

::: solution exr:gmm-waits-bic
Le log-verosimiglianze sono $-1210.49$, $-1157.54$, $-1156.28$ e $-1150.34$, e i valori BIC sono 2432.38, 2343.59, 2358.17 e 2363.39, quindi $k = 2$ ha il BIC minore. Con $k = 4$ la regola scarta 3 delle 20 esecuzioni. Ognuna termina con $\ell = -1141.51$, con i pesi 0.0636, 0.2594, 0.6736 e 0.0033 e le medie 49.52, 55.96, 80.59 e 108.00. Le varianze sono 1.04, 27.27, 48.06 e $10^{-6}$. L'ultima componente sta sull'attesa più lunga, 108 minuti, che si verifica una volta. Il suo peso è $1/299 < 2/299$ e la sua varianza è uguale alla soglia: è il picco della parte 1 del @thm:gmm-unbounded. Il suo BIC è 2345.72. Con la soglia $10^{-7}$ la varianza scende a $10^{-7}$. Il picco contiene un punto e ha un solo autovalore, quindi $\ell$ cresce di $\frac12 \log 10 = 1.15$ e il BIC scende di $\log 10 = 2.30$ a 2343.41, sotto il valore per $k = 2$. Senza la regola, la scelta di $k$ dipenderebbe dalla soglia.
:::

::: solution exr:gmm-penguins-doubt
Numera i 342 uccelli completi da 0, nell'ordine del file dei dati. Gli uccelli 72 e 130 sono Adelie, con le responsabilità maggiori 0.711 e 0.797. Gli uccelli 277, 282, 304, 306, 328 e 338 sono Chinstrap, con 0.881, 0.662, 0.832, 0.553, 0.621 e 0.898. La loro responsabilità per il cluster Gentoo è 0 alle prime tre cifre, quindi il dubbio è tra Adelie e Chinstrap. L'indice di Rand aggiustato tra la mistura e il k-means è 0.8242.
:::

::: solution exr:gmm-auto-rate
Il programma trova
$$ J = \begin{pmatrix} 0.015075 & -7.0516 \\ -9.858 \cdot 10^{-6} & 0.009077 \end{pmatrix} , $$
con gli autovalori 0.020937 e 0.003216, rispetto a $m / n = 0.015075$. Gli errori di $\beta$ sono $-3.58 \cdot 10^{-4}$ all'inizio e $-6.02 \cdot 10^{-6}$, $-1.21 \cdot 10^{-7}$, $-2.52 \cdot 10^{-9}$, $-5.28 \cdot 10^{-11}$ e $-1.11 \cdot 10^{-12}$ dopo i cinque passi. I rapporti sono 0.0168, 0.0201, 0.0208, 0.0209 e 0.0209, e tendono all'autovalore maggiore. Supera $m / n$ perché le auto con lacune sono leggere: i loro $d_i$ hanno somma $-2807$, quindi $C$ accoppia l'intercetta e la pendenza.
:::

::: solution exr:gmm-lean-log
```lean
import Mathlib.Analysis.SpecialFunctions.Log.Basic
import Mathlib.Tactic.Linarith

theorem gmm_log_le_sub_one (x : ℝ) (hx : 0 < x) : Real.log x ≤ x - 1 :=
  Real.log_le_sub_one_of_pos hx

theorem gmm_log_le_sub_one' (x : ℝ) (hx : 0 < x) : Real.log x ≤ x - 1 := by
  have h := Real.add_one_le_exp (Real.log x)
  rw [Real.exp_log hx] at h
  linarith
```
La seconda dimostrazione applica $y + 1 \le e^y$ in $y = \log x$, che dà $\log x + 1 \le e^{\log x} = x$, e `linarith` sposta l'1. Con $x = \pi_j / \hat\pi_j$ questa disuguaglianza dà i pesi del @thm:gmm-m-step, e con $x = Y$ dà il passo da Jensen a Gibbs.
:::
