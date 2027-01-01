---
title: Riepilogo
source: content/C5-data-analysis/03-pca/summary.md
source_hash: "ccf9790f"
translator: agent
reviewed_by: ""
---

- I carichi sono i vettori singolari destri dei dati centrati $X_c = U \Sigma V^{\mathsf T}$, i punteggi sono $X_c V_k = U_k \Sigma_k$, e $\lambda_j = \sigma_j^2 / (n - 1)$ (@def:eym-scores, @eq:eym-s-from-svd).
- La ricostruzione con $k$ componenti è la SVD troncata, con errore al quadrato $(n - 1) \sum_{j > k} \lambda_j$ (@prop:eym-reconstruction-error).
- Un programma calcola la SVD di $X_c$ e non forma mai $S$, che eleverebbe al quadrato il rapporto $\sigma_1 / \sigma_j$ (@alg:eym-pca). Con più variabili che righe può usare la matrice di Gram $X_c X_c^{\mathsf T}$ (@prop:eym-gram-trick).
- Il numero di componenti si ricava dalla quota di varianza, dallo scree plot (@def:eym-scree), dalla regola di Kaiser o dall'analisi parallela (@alg:eym-parallel). Per le cifre la quota dell'80 per cento dà 13, la regola di Kaiser 14 e l'analisi parallela 9, e lo scree plot non presenta un gomito netto.
- Una norma unitariamente invariante è una funzione di gauge simmetrica dei valori singolari (@def:eym-symmetric-gauge, @prop:eym-ui-gauge), e una funzione di gauge è monotona rispetto ai valori assoluti (@prop:eym-gauge-monotone).
- Il teorema di Eckart-Young-Mirsky: in ogni norma unitariamente invariante la SVD troncata $A_k$ è una migliore approssimazione di rango $k$. Il suo errore è la norma della coda dei valori singolari (@thm:eym-mirsky-approximation, @cor:eym-ky-fan, @cor:eym-nuclear). Nella norma di Frobenius è l'unica quando $\sigma_k > \sigma_{k+1}$ (@thm:eym-frobenius-unique).
- Il sottospazio principale campionario è entro $\lVert S - \Sigma \rVert_2 / \delta$ da quello vero, nel seno del più grande angolo canonico (@thm:eym-direction-stability).
- Una matrice di distanze al quadrato deriva da punti esattamente quando la sua doppia centratura è semidefinita positiva (@def:eym-double-centring, @thm:eym-torgerson). Lo scaling classico conserva gli autovettori principali di $B$, è ottimo nella norma di Frobenius e fornisce i punteggi principali quando le distanze derivano da punti (@def:eym-classical-mds, @thm:eym-mds-optimal, @alg:eym-mds).
- Il biplot rappresenta punteggi e carichi su un unico piano. Le componenti principali probabilistiche hanno la SVD come stimatore di massima verosimiglianza (@def:eym-ppca, @thm:eym-ppca). Un solo valore anomalo può spostare notevolmente le componenti.

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $V_k$ | la matrice $p \times k$ dei primi $k$ carichi | @sec:eym-svd |
| $A_k$ | la SVD troncata di rango $k$ di una matrice $A$ | @sec:eym-svd |
| $\Phi(x)$ | una funzione di gauge simmetrica, una norma su $\mathbb{R}^\nu$ invariante per permutazioni e cambi di segno | @sec:eym-milestone |
| $\lVert A \rVert_*$ | la norma nucleare di una matrice, la somma dei suoi valori singolari | @sec:eym-milestone |
| $B$ | la matrice con doppia centratura $-JDJ/2$ di una matrice $D$ di distanze al quadrato | @sec:eym-mds |
