---
title: Soluzioni
source: content/C5-data-analysis/02-linear-models/solutions.md
source_hash: "d8855182"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:linm-opening
1. $46.217 - 7.647 \cdot 4 = 15.63$ miglia per gallone.
2. Il vettore dei residui è ortogonale allo spazio delle colonne, e la colonna di uni vi appartiene. Quindi $\mathbf{1}^{\mathsf T} e = \sum_i e_i = 0$.
3. Il coefficiente del peso misura la variazione dell'adattamento al crescere del peso con gli altri predittori fissati. Il peso e la potenza hanno correlazione 0.865, quindi con la potenza nel modello, parte dell'effetto del peso passa alla potenza.
:::

::: answer chk:linm-computing
1. Se $X = U \Sigma V^{\mathsf T}$, allora $X^{\mathsf T} X = V \Sigma^2 V^{\mathsf T}$, i cui valori singolari sono i $\sigma_i^2$. Quindi il suo numero di condizionamento è $\sigma_1^2/\sigma_p^2 = \kappa_2(X)^2$.
2. Qui $m = 1$ e $v = 1$, quindi $\kappa + 1/\kappa = 3$ e $\kappa = (3 + \sqrt 5)/2 \approx 2.618$.
3. L'intercetta cambia, poiché diventa l'adattamento al peso medio. La pendenza e i residui non cambiano, poiché lo spazio delle colonne è lo stesso.
:::

::: answer chk:linm-basis
1. $3 + 1 + 4 = 8$.
2. È una combinazione di funzioni di base fissate, quindi l'adattamento dipende linearmente dai coefficienti. Solo la linearità in $\beta$ conta per i minimi quadrati.
3. $B_{j,3}$ è non nulla solo su $(t_j, t_{j+4})$, quindi le B-spline con $j = 2, 3, 4, 5$.
:::

::: answer chk:linm-categorical
1. Sei: l'intercetta, $d_{\mathrm E}$, $d_{\mathrm J}$, $x$, $x d_{\mathrm E}$ e $x d_{\mathrm J}$. Una settima indicatrice $d_{\mathrm{USA}}$ e il suo prodotto renderebbero le colonne dipendenti, poiché $d_{\mathrm{USA}} + d_{\mathrm E} + d_{\mathrm J} = \mathbf{1}$ e lo stesso vale dopo un prodotto con $x$.
2. Un'auto giapponese e un'auto americana dello stesso peso: l'auto giapponese ha un adattamento di 2.327 miglia per gallone superiore.
3. Nella parte 1 lo spostamento cambia $x d_g$ di un multiplo di $d_g$, che appartiene allo spazio delle colonne, quindi lo spazio delle colonne e l'adattamento non cambiano. Nella parte 2 le indicatrici mancano, quindi $x d_g - c\, d_g$ esce dal vecchio spazio delle colonne.
:::

::: answer chk:linm-diagnostics
1. Una curvatura si manifesta come un andamento sistematico dei residui rispetto ai valori adattati, con sequenze di segni. Una varianza non costante si manifesta come una fascia di residui che si allarga o si stringe, un imbuto.
2. La distanza di Cook cresce con il residuo e con il valore di leva (@eq:ols-cook-formula). Un'auto vicina alla media dei predittori ha un valore di leva piccolo, quindi anche un residuo grande muove poco l'adattamento.
3. $e^{-0.35} - 1 = -0.295$, quindi $y$ diminuisce di circa il 29.5 per cento.
:::

::: answer chk:linm-robust
1. $\rho_2(1) = 0.5$, $\rho_2(5) = 2 \cdot 5 - 2 = 8$ e $\psi_2(5) = 2$.
2. La deviazione standard dei residui è essa stessa tirata verso l'alto dai valori anomali, che poi cadono nella parte quadratica della perdita. La MAD ha punto di rottura vicino a $1/2$, quindi alcuni valori anomali non la cambiano molto.
3. I punti con $\lvert r_i \rvert \le c$, quelli nella parte quadratica della perdita.
:::

::: answer chk:linm-quantile
1. $\rho_{0.9}(2) = 1.8$ e $\rho_{0.9}(-2) = 0.2$.
2. $n\tau = 1.5$ non è un intero, quindi l'unico punto di minimo è $y_{(2)} = 2$.
3. Per l'@eq:linm-quantile-count, $b \le 25 \le b + 3$ per il numero $b$ di punti sotto. Quindi $b$ vale 22, 23, 24 o 25.
:::

## Soluzioni

::: solution exr:linm-spline-dim
Una spline di grado $k$ con $K$ nodi ha $k + 1 + K$ coefficienti (@prop:linm-spline-dimension), quindi $3 + 1 + 5 = 9$. La base è $1, x, x^2, x^3, (x - \xi_1)_+^3, \ldots, (x - \xi_5)_+^3$. Una spline lineare ha $1 + 1 + 5 = 7$ coefficienti.
:::

::: solution exr:linm-huber-value
Per $\lvert r \rvert > 1.5$, $\rho_c(r) = 1.5 \lvert r \rvert - 1.125$. Quindi i valori sono $4.875$, $0.5$, $0.125$ e $3.375$, con somma $8.875$. I valori di $\psi_c$ sono $-1.5$, $-1$, $0.5$ e $1.5$, e i pesi sono $0.375$, $1$, $1$ e $0.5$. Osserva che $w_i r_i = \psi_c(r_i)$.
:::

::: solution exr:linm-median-compute
I valori ordinati hanno $y_{(196)} = 22.5$ e $y_{(197)} = 23.0$. Poiché $n/2 = 196$ è un intero, ogni $q$ in $[22.5, 23.0]$ minimizza $\sum_i \lvert y_i - q \rvert$, con minimo 2557.4. La mediana usuale 22.75 è uno di questi. La media 23.45 dà 2565.9. Per $\tau = 0.1$, $n\tau = 39.2$, quindi il punto di minimo è $y_{(40)} = 14.0$. Ci sono 33 valori sotto 14.0 e 52 valori al più 14.0, e $33 \le 39.2 \le 52$. I molti pari a 14 rendono largo l'intervallo.
:::

::: solution exr:linm-centring
Con $T = n(1 + v + m^2)$ e $D = n^2 v$, gli autovalori sono $\lambda_{1,2} = \frac12 \bigl( T \pm \sqrt{T^2 - 4D} \bigr)$. Quindi
$$ \kappa_2(X) = \sqrt{\frac{\lambda_1}{\lambda_2}} = \frac{1 + v + m^2 + \sqrt{(1 + v + m^2)^2 - 4v}}{2\sqrt v} , $$
la radice maggiore di $\kappa^2 - \frac{1 + v + m^2}{\sqrt v} \kappa + 1 = 0$, che è @eq:linm-centring. La funzione $\kappa \mapsto \kappa + 1/\kappa$ cresce per $\kappa \ge 1$, quindi $\kappa_2$ è minimo quando lo è $(1 + v + m^2)/\sqrt v$, cioè a $m = 0$. Per un $x$ centrato scalato per $s$, la varianza è $s^2 v$, quindi $\kappa + 1/\kappa = (1 + s^2 v)/(s\sqrt v) = s\sqrt v + 1/(s\sqrt v)$, che vale 2 esattamente quando $s\sqrt v = 1$. Allora $\kappa = 1$. Per il peso in libbre, $\sqrt v = 848.3$, quindi dopo la centratura $\kappa_2 = 848.3$. In 1000 libbre, $\sqrt v = 0.8483$ e $\kappa_2 = 1/0.8483 = 1.179$.
:::

::: solution exr:linm-huber-convex
Su $\lvert r \rvert < c$, $\rho_c'(r) = r$, e su $\lvert r \rvert > c$, $\rho_c'(r) = c \operatorname{sign}(r)$. In $r = \pm c$ entrambi i pezzi hanno valore $c^2/2$ e pendenza $\pm c$, quindi $\rho_c$ è derivabile anche lì, con $\rho_c' = \psi_c$. La funzione $\psi_c$ è continua, non decrescente e limitata da $c$. Una funzione derivabile di una variabile con derivata non decrescente è convessa. Ciascuna funzione $\beta \mapsto \rho_c(y_i - x_i^{\mathsf T}\beta)$ è una funzione convessa di una applicazione affine, quindi è convessa, e la somma $F$ è convessa. Il suo gradiente è $-\sum_i \psi_c(y_i - x_i^{\mathsf T}\beta)\, x_i$. Una funzione convessa derivabile sta sopra ai suoi piani tangenti, $F(\beta') \ge F(\beta) + \nabla F(\beta)^{\mathsf T} (\beta' - \beta)$. Quindi se $\nabla F(\beta) = 0$, allora $F(\beta') \ge F(\beta)$ per ogni $\beta'$. Viceversa, in un punto di minimo di una funzione derivabile il gradiente è 0. Questa è @eq:linm-huber-equations.
:::

::: solution exr:linm-breakdown-median
Sia $k = \lceil n/2 \rceil$ e sostituisci $m < k$ dei numeri. Allora restano $n - m > n/2$ dei numeri vecchi, e sono tutti in $[a, b]$, l'intervallo dei dati vecchi. Un valore centrale dei nuovi dati ha al più $\lfloor n/2 \rfloor$ valori su ciascun lato stretto. Se fosse sopra $b$, tutti i $n - m > n/2$ valori vecchi starebbero sotto di esso, e la mediana starebbe sopra più della metà dei dati. Quindi i valori centrali, e la loro media, stanno in $[a, b]$. La mediana resta limitata, qualunque siano i valori sostituiti.

Ora sostituisci $k$ numeri con un grande $t$. Per $n = 2k - 1$ dispari, il valore centrale $y_{(k)}$ è uno dei $k$ valori $t$ quando $t$ supera i dati vecchi, quindi la mediana è $t$. Per $n = 2k$ pari, i valori $t$ riempiono le posizioni $k + 1, \ldots, 2k$, quindi i due valori centrali sono un valore vecchio e $t$, e la mediana è almeno $t/2 + a/2$. In entrambi i casi tende a $\infty$ con $t$. Quindi $\varepsilon^* = k/n$.
:::

::: solution exr:linm-quantile-lp-write
Le variabili sono $(\beta_0^+, \beta_1^+, \beta_0^-, \beta_1^-, u_1, u_2, u_3, v_1, v_2, v_3) \ge 0$. Con $X = \begin{bmatrix} 1 & 0 \\ 1 & 1 \\ 1 & 2 \end{bmatrix}$, i vincoli sono $[X \ {-X} \ I \ {-I}]\, z = (1, 0, 4)$, e il costo è $(0, 0, 0, 0, \frac12, \frac12, \frac12, \frac12, \frac12, \frac12)$. Per il @thm:linm-quantile-lp, qualche retta ottima passa per due dei punti. La retta per $(0, 1)$ e $(1, 0)$ è $1 - x$, con residuo 5 nel terzo punto. La retta per $(1, 0)$ e $(2, 4)$ è $-4 + 4x$, con residuo 5 in $x = 0$. La retta per $(0, 1)$ e $(2, 4)$ è $1 + 1.5x$, con residuo $-2.5$ in $x = 1$. Quindi la retta mediana è $1 + 1.5x$, con somma dei residui assoluti 2.5 e obiettivo $1.25$. La retta dei minimi quadrati è $\frac16 + 1.5x$, con residui $\frac56$, $-\frac53$ e $\frac56$ e somma dei valori assoluti $\frac{10}{3} \approx 3.33$.
:::

::: solution exr:linm-irls-general
La dimostrazione del @thm:linm-irls-descent usa solo che $g$ è concava e derivabile su $(0, \infty)$ con $g'(r^2) = \rho'(r)/(2r) = \frac12 w(r)$. La disuguaglianza della retta tangente per la concava $g$ dà $\rho(r) \le \rho(r_0) + \frac12 w(r_0)(r^2 - r_0^2)$. Sommando su $i$ ottieni una forma quadratica pesata $G \ge F$ con $G(\beta^t) = F(\beta^t)$, minimizzata dal passo, e $F(\beta^{t+1}) \le G(\beta^{t+1}) \le G(\beta^t) = F(\beta^t)$. Il limite finito $w(0)$ assegna a ogni residuo 0 un peso, e poiché tutti i pesi sono positivi e $X$ ha rango $p$, la matrice $X^{\mathsf T} W X$ è definita positiva, quindi il passo è unico.

Per la perdita di Huber, la dimostrazione del teorema mostra che $g$ è concava, con $w = \min(1, c/\lvert r \rvert)$. Per $\rho(r) = \sqrt{1 + r^2} - 1$, $g(u) = \sqrt{1 + u} - 1$ ha $g''(u) = -\frac14 (1 + u)^{-3/2} < 0$, e $w(r) = 1/\sqrt{1 + r^2}$. Per $\rho(r) = \log(1 + r^2)$, $g(u) = \log(1 + u)$ ha $g'' = -(1 + u)^{-2} < 0$, e $w(r) = 2/(1 + r^2)$. Quest'ultima perdita non è convessa, quindi l'IRLS scende comunque, ma può fermarsi in un minimo locale.
:::

::: solution exr:linm-quantile-subgradient
La funzione $\rho_\tau$ è convessa con derivata $\tau$ per $u > 0$ e $\tau - 1$ per $u < 0$, e il suo sottodifferenziale in 0 è $[\tau - 1, \tau]$. Per le regole di C4 del Capitolo 2, il sottodifferenziale di $F_\tau$ in $\beta$ è l'insieme dei $-\sum_i d_i x_i$ con $d_i = \tau$ se $r_i > 0$, $d_i = \tau - 1$ se $r_i < 0$ e $d_i \in [\tau - 1, \tau]$ se $r_i = 0$. Una funzione convessa ha un minimo in $\beta$ esattamente quando 0 è un sottogradiente lì, quindi esattamente quando $X^{\mathsf T} d = 0$ per tali $d$. Poni $a = d + (1 - \tau)\mathbf{1}$. Allora $a_i = 1$ per $r_i > 0$, $a_i = 0$ per $r_i < 0$, $a_i \in [0, 1]$ per $r_i = 0$, e $X^{\mathsf T} d = 0$ si scrive $X^{\mathsf T} a = (1 - \tau) X^{\mathsf T} \mathbf{1}$.

Se $X$ ha una colonna di uni, quella riga dell'equazione è $\sum_i a_i = (1 - \tau) n$. La somma è almeno il numero $A$ di punti sopra e al più il numero di punti sopra o sull'intervallo. Quindi $A \le (1 - \tau)n \le n - B$ con $B$ il numero sotto, il che dà $B \le n\tau$, e $(1 - \tau)n \ge A = n - B - Z$ con $Z$ il numero sull'adattamento dà $n\tau \le B + Z$. Questa è @eq:linm-quantile-count.
:::

::: solution exr:linm-quantile-dual
In forma standard, @eq:linm-quantile-lp ha $A = [X \ {-X} \ I \ {-I}]$, $b = y$ e $c = (0, 0, \tau\mathbf{1}, (1 - \tau)\mathbf{1})$. Il duale della @def:lpsx-dual è massimizzare $y^{\mathsf T} d$ con il vincolo $A^{\mathsf T} d \le c$. I quattro blocchi danno $X^{\mathsf T} d \le 0$, $-X^{\mathsf T} d \le 0$, $d \le \tau\mathbf{1}$ e $-d \le (1 - \tau)\mathbf{1}$. I primi due dicono $X^{\mathsf T} d = 0$, e gli ultimi due dicono $\tau - 1 \le d_i \le \tau$. Quindi $a = d + (1 - \tau)\mathbf{1}$ ha $0 \le a_i \le 1$ e $X^{\mathsf T} a = X^{\mathsf T} d + (1 - \tau) X^{\mathsf T}\mathbf{1} = (1 - \tau)X^{\mathsf T}\mathbf{1}$.

Per $X = \mathbf{1}$ il vincolo è $\sum_i a_i = (1 - \tau)n$, e l'obiettivo $y^{\mathsf T} a$ meno una costante è massimo quando il peso va ai $y_i$ più grandi. Quindi un $a$ ottimo pone $a_i = 1$ sui valori più grandi finché la somma $(1 - \tau)n$ non è esaurita. Se $\tau \le (R_i - 1)/n$, allora $(1 - \tau)n \ge n - R_i + 1$, quindi il peso 1 va a tutti i $n - R_i + 1$ valori più grandi, e $y_i$ è uno di essi. Quindi $a_i = 1$. Se $\tau \ge R_i/n$, i $n - R_i$ valori più grandi esauriscono la somma, quindi $a_i = 0$. In mezzo, i $n - R_i$ valori più grandi hanno peso 1 e $a_i = (1 - \tau)n - (n - R_i) = R_i - n\tau$. Quindi
$$ \int_0^1 a_i(\tau)\, d\tau = \frac{R_i - 1}{n} + \int_{(R_i - 1)/n}^{R_i/n} (R_i - n\tau)\, d\tau = \frac{R_i - 1}{n} + \frac{1}{2n} = \frac{R_i - 1/2}{n} . $$
:::

::: solution exr:linm-bases-same
Sviluppa $(x - y)^k = \sum_{r=0}^{k} \binom{k}{r} x^r (-y)^{k-r}$. Entrambi i membri dell'identità di Marsden sono polinomi in $y$, quindi i loro coefficienti di $y^{k-r}$ coincidono. Il coefficiente a destra è $\sum_j c_{j,r} B_{j,k}(x)$, dove $c_{j,r}$ è il coefficiente di $y^{k-r}$ in $\psi_j(y)$. Quindi $\binom{k}{r} (-1)^{k-r} x^r$ è una combinazione delle B-spline, e lo è anche $x^r$.

Ora poni $y = \xi_m = t_q$, un nodo interno semplice. Allora $\psi_j(t_q) = 0$ quando $q$ è tra $j + 1, \ldots, j + k$, cioè per $q - k \le j \le q - 1$. I termini rimanenti si dividono in $j \le q - k - 1$ e $j \ge q$. Una B-spline con $j \le q - k - 1$ è 0 su $[t_q, b]$, poiché il suo supporto $[t_j, t_{j+k+1}]$ termina prima o al più in $t_q$. Una B-spline con $j \ge q$ è 0 su $[a, t_q]$. Sia $s(x) = \sum_{j \ge q} \psi_j(t_q) B_{j,k}(x)$. Per $x \le t_q$, $s(x) = 0$. Per $x \ge t_q$, i termini con $j \le q - k - 1$ si annullano, quindi $s(x) = (x - t_q)^k$. Quindi $s = (x - \xi_m)_+^k$.

Quindi le $K + k + 1$ B-spline generano tutte le funzioni dell'@eq:linm-truncated-power, che formano una base dello spazio delle spline di dimensione $K + k + 1$. Appartengono anche a tale spazio. Un insieme generatore di $K + k + 1$ vettori in uno spazio di quella dimensione è una base, quindi le B-spline sono linearmente indipendenti.
:::

::: solution exr:linm-koenker
Ogni enunciato segue da un cambio di variabile in $F_\tau$.
1. $\rho_\tau(\lambda u) = \lambda \rho_\tau(u)$ per $\lambda > 0$, quindi $F_\tau(\lambda b; \lambda y) = \lambda F_\tau(b; y)$, e $b$ minimizza per $y$ esattamente quando $\lambda b$ minimizza per $\lambda y$.
2. $\rho_\tau(-u) = \rho_{1-\tau}(u)$, poiché $-u(\tau - \mathbf{1}[-u < 0]) = u(1 - \tau - \mathbf{1}[u < 0])$ per $u \ne 0$. Quindi $F_\tau(-b; -y) = F_{1-\tau}(b; y)$.
3. $(y + X\gamma) - X(b + \gamma) = y - Xb$, quindi $F_\tau(b + \gamma; y + X\gamma) = F_\tau(b; y)$.
4. $XA(A^{-1}b) = Xb$, quindi $F_\tau(A^{-1}b; y, XA) = F_\tau(b; y, X)$.

In ogni caso l'applicazione tra i due insiemi di punti di minimo è una biiezione, quindi un punto di minimo di un problema ne dà uno dell'altro. Se $y_i = x_i^{\mathsf T}\beta + e_i$ con errori indipendenti da $x_i$ e una funzione di ripartizione $G$, allora il quantile di ordine $\tau$ di $y$ condizionato a $x$ è $x^{\mathsf T}\beta + G^{-1}(\tau)$. Con un'intercetta, tutte le rette dei quantili hanno la stessa pendenza e differiscono per $G^{-1}(\tau)$ nell'intercetta. Sono parallele. Le rette della @fig:linm-quantile hanno pendenze $-5.83$, $-7.10$ e $-8.86$, quindi per le auto la dispersione degli errori cambia con il peso, e il modello con errori indipendenti non vale.
:::

::: solution exr:linm-huber
Per $\lvert x \rvert > c$, $e^{-\rho_c(x)}/\sqrt{2\pi} = \varphi(c)\, e^{-c(\lvert x \rvert - c)}$, e $\int_c^\infty \varphi(c) e^{-c(x - c)}\, dx = \varphi(c)/c$. Quindi
$$ \int f_0 = (1 - \varepsilon) \Bigl( 2\Phi(c) - 1 + \frac{2\varphi(c)}{c} \Bigr) = (1 - \varepsilon) \Bigl( 1 + \frac{2\varphi(c)}{c} - 2\Phi(-c) \Bigr) , $$
che vale 1 esattamente quando $\varepsilon/(1 - \varepsilon) = 2\varphi(c)/c - 2\Phi(-c)$. Poiché $\rho_c(x) \le x^2/2$, $f_0 \ge (1 - \varepsilon)\varphi$. Quindi $h = (f_0 - (1 - \varepsilon)\varphi)/\varepsilon$ è non negativa con integrale $(1 - (1 - \varepsilon))/\varepsilon = 1$, una densità. La log-verosimiglianza di $\mu$ è $n \log(1 - \varepsilon) - \frac{n}{2}\log(2\pi) - \sum_i \rho_c(x_i - \mu)$, quindi lo stimatore di massima verosimiglianza minimizza $\sum_i \rho_c(x_i - \mu)$. Questo è lo stimatore di Huber. Per $c = 1.345$, $2\varphi(c)/c - 2\Phi(-c) = 0.0615$, quindi $\varepsilon = 0.0615/1.0615 = 0.058$. Quindi la soglia usuale è la migliore difesa contro circa il 6 per cento di contaminazione.
:::

::: solution exr:linm-poly-table
Le somme dei quadrati dei residui e i numeri di condizionamento trasformati coincidono con la tabella della @sec:linm-basis. In doppia precisione i numeri di condizionamento grezzi risultano $322$, $1.29 \cdot 10^5$, $5.53 \cdot 10^7$, $2.73 \cdot 10^{10}$, $1.32 \cdot 10^{13}$ e $6.86 \cdot 10^{15}$ per $d$ da 1 a 6, come nella tabella. Per $d$ da 7 a 10 danno $4.51 \cdot 10^{18}$, $9.71 \cdot 10^{20}$, $5.2 \cdot 10^{23}$ e $1.58 \cdot 10^{27}$, contro $3.88 \cdot 10^{18}$, $2.30 \cdot 10^{21}$, $1.26 \cdot 10^{24}$ e $7.01 \cdot 10^{26}$. Da $d = 7$ in poi, $\kappa_2$ supera $1/u \approx 9.0 \cdot 10^{15}$. Il valore singolare minimo calcolato ha allora grandezza dell'ordine di $u\, \sigma_1$ e non porta cifre corrette, quindi il rapporto calcolato ha solo l'ordine di grandezza giusto.
:::

::: solution exr:linm-lean
Il lemma è `Submodule.sub_starProjection_mem_orthogonal`. L'appartenenza a `Kᗮ` è per definizione l'ortogonalità a ogni `w ∈ K`, quindi il secondo enunciato è il primo applicato a `w`.

```lean
import Mathlib.Analysis.InnerProductSpace.Projection.Basic

open scoped InnerProductSpace

example {E : Type*} [NormedAddCommGroup E] [InnerProductSpace ℝ E]
    (K : Submodule ℝ E) [K.HasOrthogonalProjection] (y : E) :
    y - K.starProjection y ∈ Kᗮ :=
  K.sub_starProjection_mem_orthogonal y

example {E : Type*} [NormedAddCommGroup E] [InnerProductSpace ℝ E]
    (K : Submodule ℝ E) [K.HasOrthogonalProjection] (y w : E) (hw : w ∈ K) :
    ⟪w, y - K.starProjection y⟫_ℝ = 0 :=
  K.sub_starProjection_mem_orthogonal y w hw
```

Per un disegno $X$ di rango $p$, prendi `K` lo spazio delle colonne in `EuclideanSpace ℝ (Fin n)`. Allora `K.starProjection y` è $Hy = \hat y$, e il residuo $y - \hat y$ è ortogonale a ogni colonna.
:::

::: solution exr:linm-log-log
Con entrambi i predittori, $\log y = 10.110 - 0.6735 \log w - 0.3598 \log \text{hp}$, con $R^2 = 0.796$. Con solo $\log w$, $\log y = 11.515 - 1.0575 \log w$, con $R^2 = 0.765$. Nel secondo adattamento un aumento dell'1 per cento del peso moltiplica $y$ per $1.01^{-1.0575}$, una diminuzione di circa l'1.05 per cento. Nel primo adattamento, a parità di potenza, la diminuzione è di circa lo 0.67 per cento. L'elasticità non dipende dal peso, che è la proprietà che rende il logaritmo la scala naturale qui.
:::

::: solution exr:linm-model-year
Con l'anno, $\hat y = -13.719 - 6.4477\, x - 0.0050\, \text{hp} + 0.7487\, \text{year}$, con $\mathrm{RSS} = 4565.65$ e $R^2 = 0.808$, contro 0.706 senza l'anno. La potenza ora non aggiunge quasi nulla. Senza di essa, $\hat y = -14.347 - 6.6321\, x + 0.7573\, \text{year}$, con $\mathrm{RSS} = 4568.95$ e di nuovo $R^2 = 0.808$. Quindi a parità di peso la percorrenza è aumentata di circa 0.76 miglia per gallone all'anno. La percorrenza media è passata da 17.69 per le 29 auto del 1970 a 32.0 per le 30 auto del 1982, circa 1.19 all'anno. La differenza è il peso: il peso medio è sceso da 3373 a 2434 libbre in questi anni, cosa che il modello attribuisce a $6.63 \cdot 0.939 = 6.2$ miglia per gallone, oltre a $12 \cdot 0.757 = 9.1$ dovute agli anni. Il modello non adatta esattamente questi due gruppi, quindi la somma 15.3 è vicina al valore osservato 14.3 ma non vi è uguale.
:::

::: solution exr:linm-quantile-fuel-use
Le rette sono $-0.6359 + 1.5333\, x$, $-0.2709 + 1.6894\, x$ e $0.0004 + 1.9288\, x$ in galloni ogni 100 miglia. Sotto di esse ci sono 38, 194 e 352 automobili. La retta mediana ne ha 3 sopra, e $194 \le 196 \le 197$. Il divario tra la retta 0.9 e la retta 0.1 è 1.43 a 2000 libbre e 2.61 a 5000 libbre. In miglia per gallone le rette si sono avvicinate per le automobili pesanti, mentre nel consumo si separano. Le ampiezze della @sec:linm-diagnostics mostrano la stessa inversione: sulla scala $100/y$, le automobili pesanti con un consumo alto si disperdono di più. La retta più ripida è ora quella 0.9, le automobili che consumano più carburante per il loro peso.
:::
