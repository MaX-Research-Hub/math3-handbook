---
title: Esercizi
source: content/C5-data-analysis/03-pca/exercises.md
source_hash: "2345b732"
translator: agent
reviewed_by: ""
---

::: exercise exr:eym-iris-share {level=1}
La matrice di covarianza dei 150 fiori di iris ha autovalori 4.2282, 0.2427, 0.0782 e 0.0238. Trova la varianza totale, la quota di ciascuna componente e il numero minimo di componenti che contengono il 95 per cento della varianza.
:::

::: exercise exr:eym-rank-one {level=1}
Sia $A = \begin{pmatrix} 3 & 1 \\ 1 & 3 \end{pmatrix}$. Trova la sua SVD, la migliore approssimazione $A_1$ di rango 1 e gli errori $\lVert A - A_1 \rVert_2$ e $\lVert A - A_1 \rVert_F$.
:::

::: exercise exr:eym-double-centre {level=1}
Tre punti su una retta si trovano in 0, 1 e 3. Scrivi la matrice $D$ delle loro distanze al quadrato e calcola la sua doppia centratura $B$ con @eq:eym-double-centre. Dimostra che $B$ ha rango 1 e trova i punti che lo scaling classico fornisce in dimensione 1.
:::

::: exercise exr:eym-ky-fan-small {level=1 compute=true}
Sia $A = X_c$ la matrice centrata $150 \times 4$ dei fiori di iris. Trova i suoi valori singolari dagli autovalori dell'@exr:eym-iris-share e da $\sigma_j^2 = (n - 1) \lambda_j$. Poi trova l'errore minimo di un'approssimazione di rango 1 nella norma 2, nella norma di Frobenius, nella norma nucleare e nella norma di Ky Fan 2, e indica la matrice che li realizza tutti e quattro.
:::

::: exercise exr:eym-gauge-monotone {level=2}
Fornisci una seconda dimostrazione della @prop:eym-gauge-monotone. Sia $0 \le x_i \le y_i$ per ogni $i$. Dimostra che $x$ appartiene all'inviluppo convesso dei $2^\nu$ vettori $D y$, dove $D$ varia tra le matrici diagonali con elementi $\pm 1$. Usa l'induzione su $\nu$. Poi concludi $\Phi(x) \le \Phi(y)$ dalla convessità di $\Phi$.
:::

::: exercise exr:eym-ui-gauge {level=2}
Questo esercizio completa due dettagli della @prop:eym-ui-gauge.

1. Sia $m = 2$ e $n = 3$. Per lo scambio $P$ delle due componenti di $x \in \mathbb{R}^2$, scrivi le matrici ortogonali $\tilde P$ e $\tilde P'$ tali che $\operatorname{diag}(Px) = \tilde P \operatorname{diag}(x) \tilde P'^{\mathsf T}$.
2. Sia $\Phi(x) = \lvert x_1 \rvert + 2 \lvert x_2 \rvert$ su $\mathbb{R}^2$, una norma che non è simmetrica. Dimostra che $N(A) = \Phi(\sigma(A))$ non è una norma sulle matrici $2 \times 2$, usando $\operatorname{diag}(1, 0)$ e $\operatorname{diag}(0, 1)$.
:::

::: exercise exr:eym-gram-trick {level=2}
Dimostra la @prop:eym-gram-trick dalla SVD sottile $X_c = U \Sigma V^{\mathsf T}$. Per $n = 100$ e $p = 20000$, confronta i costi dei problemi agli autovalori di $G$ e di $S$ al primo ordine.
:::

::: exercise exr:eym-two-norm-unique {level=2}
Sia $A = \operatorname{diag}(2, 1)$ e $k = 1$. Dimostra che ogni $B = \operatorname{diag}(b, 0)$ con $1 \le b \le 3$ è una migliore approssimazione di rango 1 nella norma 2. Quale di queste è la migliore nella norma di Frobenius? Spiega perché questo non contraddice il @thm:eym-frobenius-unique.
:::

::: exercise exr:eym-standardize {level=2 compute=true}
Siano $Z$ i dati standardizzati di $X$, con matrice di correlazione $R = Z^{\mathsf T} Z / (n - 1)$. Dimostra che gli autovalori di $R$ sommano a $p$, e quindi che la regola di Kaiser conserva le componenti con $\lambda_j > 1$. Verifica la somma per i pinguini. Poi calcola gli autovalori della matrice di covarianza dei pinguini grezzi, con il becco e la pinna in mm e la massa corporea prima in g e poi in kg. In ogni caso trova il numero di componenti secondo la regola di Kaiser, la quota della prima componente e la variabile con il carico massimo su di essa. Che cosa ci dice questo sulle componenti principali della matrice di covarianza?
:::

::: exercise exr:eym-schatten-direct {level=3}
Sia $1 \le p < \infty$ e $\operatorname{rank} B \le k$. Dimostra $\lVert A - B \rVert_{S_p}^p \ge \sum_{j > k} \sigma_j^p$ direttamente dall'@eq:eym-weyl-shift, senza funzioni gauge. Poi dimostra il caso della norma 2 del @thm:eym-mirsky-approximation nello stesso modo. Quale passaggio della dimostrazione generale sostituisce ciascuno di questi?
:::

::: exercise exr:eym-frobenius-unique {level=3}
1. Sia $A = \operatorname{diag}(1, 1, 0)$ e $k = 1$. Dimostra che $B = A w w^{\mathsf T}$ è una migliore approssimazione di rango 1 nella norma di Frobenius per ogni vettore unitario $w$ nello spazio generato da $e_1$ e $e_2$. Quindi il @thm:eym-frobenius-unique richiede $\sigma_k > \sigma_{k+1}$.
2. Dimostra che ogni migliore approssimazione $B$ nella norma di Frobenius soddisfa $B = PA$, dove $P$ è il proiettore ortogonale sullo spazio delle colonne di $B$.
:::

::: exercise exr:eym-torgerson {level=3}
1. Dimostra che i punti $Y = Q_r \Lambda_r^{1/2}$ del @thm:eym-torgerson hanno media 0, cioè $\mathbf{1}^{\mathsf T} Y = 0$.
2. Quattro punti formano un ciclo in cui i vicini sono a distanza 1 e i punti opposti sono a distanza 2. Verifica che questa è una metrica. Scrivi $D$, calcola $B$ e i suoi autovalori, e concludi che non ci sono quattro punti in nessun $\mathbb{R}^k$ ha queste distanze.
:::

::: exercise exr:eym-direction-stability {level=3}
Dimostra la seconda affermazione del @thm:eym-direction-stability. Usa il teorema di Weyl (@cor:man-weyl) per mostrare $\lambda_k(S) \ge \lambda_k(\Sigma) - \lVert S - \Sigma \rVert_2$ e deduci $\delta \ge g / 2$ quando $\lVert S - \Sigma \rVert_2 \le g / 2$. Poi sia $p = 2$ e $\Sigma = \operatorname{diag}(1, 0)$. Per ogni $\varepsilon > 0$, trova $S$ con $\lVert S - \Sigma \rVert_2 = \frac12 + \varepsilon$ la cui prima direzione è perpendicolare a quella di $\Sigma$. Quindi la condizione $\lVert S - \Sigma \rVert_2 \le g / 2$ non può essere indebolita.
:::

::: exercise exr:eym-mirsky-gauge {level=4 source=mirsky1960}
Dimostra il viceversa della @prop:eym-ui-gauge, come fece Mirsky: per ogni funzione di gauge simmetrica $\Phi$ la funzione $A \mapsto \Phi(\sigma(A))$ soddisfa la disuguaglianza triangolare. Sia $\Phi^D(y) = \max \{ x^{\mathsf T} y : \Phi(x) \le 1 \}$ la funzione di gauge duale. Dimostra che $\Phi^D$ è una funzione di gauge simmetrica e che $\Phi(x) = \max \{ x^{\mathsf T} y : \Phi^D(y) \le 1 \}$. Poi usa la disuguaglianza di traccia di von Neumann @eq:cond-trace-inequality per mostrare
$$ \Phi(\sigma(A)) = \max \{ \operatorname{tr}(B^{\mathsf T} A) : \Phi^D(\sigma(B)) \le 1 \} , $$
un massimo di funzioni lineari di $A$.
:::

::: exercise exr:eym-ppca {level=4 source=tipping1999}
Deriva il @thm:eym-ppca, seguendo Tipping e Bishop. Scrivi la log-verosimiglianza del modello come $\ell = -\frac n2 \bigl( p \log 2\pi + \log \det C + \operatorname{tr}(C^{-1} S_n) \bigr)$ dopo $\hat \mu = \bar x$. Dimostra che in un punto stazionario $S_n C^{-1} W = W$. Scrivi la SVD $W = U L R^{\mathsf T}$ e mostra che ogni colonna di $U$ con $l_j > 0$ è un autovettore di $S_n$, per un autovalore $\lambda$ con $l_j^2 = \lambda - \sigma^2$. Poi trova $\hat \sigma^2$ e mostra che il massimo prende i $q$ autovalori più grandi.
:::

::: exercise exr:eym-digits-tails {level=2 compute=true}
Usa il pacchetto `examples/C5/pca` o il tuo programma sulle cifre.

1. Trova il numero minimo di componenti che contengono l'80, il 90 e il 95 per cento della varianza.
2. Per $k = 1, \dots, 40$, calcola la norma 2, la norma di Frobenius e la norma nucleare di $X_c - A_k$ dai valori singolari di questa matrice. Confrontale con le code dei valori singolari di $X_c$.
3. Per $k = 13$, confronta le tre norme relative e l'errore nella norma di Ky Fan 2.
:::

::: exercise exr:eym-cities-chord {level=2 compute=true}
Usa le 20 città di `cities.csv` e una sfera di raggio 6371 km.

1. Eleva al quadrato le distanze ortodromiche, applica la doppia centratura e conta gli autovalori positivi e negativi di $B$.
2. Fai lo stesso per le distanze per corda $2 \cdot 6371 \sin(\theta_{ij} / 2)$, dove $\theta_{ij}$ è l'angolo tra le città visto dal centro della Terra. Dimostra che $B$ ha rango 3 e che lo scaling classico in dimensione 3 restituisce le distanze per corda.
3. Per le distanze ortodromiche, quale quota degli autovalori positivi contengono due e tre dimensioni?
:::

::: exercise exr:eym-lean-trace {level=2 lean=true}
In Lean con Mathlib, dimostra che la traccia di una matrice reale simmetrica è la somma dei suoi autovalori. Applicato a $S$, questo afferma che la varianza totale $\operatorname{tr} S$ è la somma delle varianze $\lambda_j$ delle componenti. Il lemma `Matrix.IsHermitian.trace_eq_sum_eigenvalues` lo enuncia con una coercizione agli scalari, e `simpa` elimina la coercizione.

```lean
import Mathlib.Analysis.Matrix.Spectrum

theorem eym_trace_eq_sum_eigenvalues {n : Type*} [Fintype n] [DecidableEq n]
    (S : Matrix n n ℝ) (hS : S.IsHermitian) :
    S.trace = ∑ i, hS.eigenvalues i := by
  sorry
```
:::

::: lean exr:eym-lean-trace
:::

## Approfondimenti

- La regola di Kaiser, l'analisi parallela e la quota di varianza danno rispettivamente 14, 9 e 13 componenti per le cifre. Quale sceglieresti e che cosa diresti sulle altre?
- Il bootstrap afferma che il primo carico dei pinguini è stabile. Un carico stabile significa che misura qualcosa di reale negli uccelli?
- Lo scaling classico mette Londra e Lagos quasi nello stesso punto. Quando una mappa che distorce alcune distanze è comunque utile?
