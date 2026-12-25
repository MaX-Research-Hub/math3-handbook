---
title: Riepilogo
source: content/A1-linear-algebra/14-data-pca/summary.md
source_hash: "d66879c7"
translator: agent
reviewed_by: ""
---

- Un insieme di dati con $N$ campioni e $d$ caratteristiche è una matrice $X$, $N \times d$. Il centraggio sottrae la media $\mathbf{m}$ da ogni riga e dà $X_c = X - \mathbf{1}\mathbf{m}^{\mathsf T}$, le cui colonne hanno somma 0 (@def:centred-data).
- La matrice di covarianza campionaria $S = X_c^{\mathsf T}X_c/(N - 1)$ contiene le varianze sulla diagonale e le covarianze fuori dalla diagonale. È simmetrica e semidefinita positiva, e la sua traccia è la varianza totale (@thm:covariance-psd).
- La varianza dei dati lungo un versore $\mathbf{w}$ è $\mathbf{w}^{\mathsf T}S\mathbf{w}$. Il suo massimo è il più grande autovalore di $S$, raggiunto nella prima direzione principale; ogni direzione successiva dà la varianza massima perpendicolare alle precedenti (@thm:pca-variance).
- I punteggi $Z = X_cW$ sono le coordinate dei punti centrati lungo le direzioni principali. I punteggi lungo direzioni diverse sono non correlati, e le loro varianze sono gli autovalori di $S$.
- Se $X_c = U\Sigma W^{\mathsf T}$, le direzioni principali sono le colonne di $W$, le varianze sono $\sigma_k^2/(N - 1)$ e i punteggi sono $U\Sigma$ (@thm:pca-svd). I buoni programmi calcolano la PCA da questa SVD e non formano mai $S$.
- Il sottospazio generato dalle prime $k$ direzioni principali è il sottospazio di dimensione $k$ più vicino ai dati centrati nel senso della somma dei quadrati delle distanze, con somma $(N - 1)(\lambda_{k+1} + \dots + \lambda_d)$ (@thm:best-subspace). Il piano migliore passa per la media.
- La retta migliore della PCA misura distanze perpendicolari, la retta di regressione scarti verticali. La pendenza della PCA è compresa tra le pendenze delle due rette di regressione.
- La PCA dipende dalle unità di misura, non dà risposta quando le varianze sono uguali, trova solo strutture piatte, e un punto lontano può ruotarne le direzioni.

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $X_c$ | la matrice dei dati centrati, i dati a cui si è tolta la media, riga per riga | @sec:data-matrix |
| $S$ | la matrice di covarianza campionaria di una matrice di dati | @sec:covariance |
