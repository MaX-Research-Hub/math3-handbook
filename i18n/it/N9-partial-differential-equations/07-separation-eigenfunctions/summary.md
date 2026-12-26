---
title: Riepilogo
source: content/N9-partial-differential-equations/07-separation-eigenfunctions/summary.md
source_hash: "e169b43f"
translator: agent
reviewed_by: ""
---

- La separazione delle variabili trova le soluzioni che sono prodotti e poi le somma (@def:psv-separation). Per una barra la somma è soluzione per tutti i dati continui che si annullano agli estremi (@thm:psv-rod). Per una corda è di classe $C^2$ se i dati sono regolari e soddisfano le condizioni agli angoli (@prop:psv-string).
- Su un rettangolo i prodotti di seni e coseni sono completi (@prop:psv-rectangle). Su un disco i prodotti di $J_m(j_{m,k} r)$ con $\cos m\theta$ e $\sin m\theta$ sono completi, con autovalori $j_{m,k}^2$ (@thm:psv-disc).
- I polinomi armonici di grado $l$ sulla sfera formano uno spazio di dimensione $2l + 1$, con autovalore $l(l+1)$ (@prop:psv-dimension), e sono completi (@thm:psv-spherical-harmonics). L'integrale di Poisson sulla palla è $\sum r^l Y_l$ (@prop:psv-laplace-series).
- Su ogni aperto limitato esiste un sistema ortonormale completo di autofunzioni nello spazio dell'energia. Sono regolari all'interno, e $\lambda_k \to \infty$ (@thm:psv-eigenfunctions). Su un insieme connesso $\lambda_1$ è semplice e $\varphi_1$ non ha zeri (@prop:psv-first).
- La serie $\sum c_k e^{-\lambda_k t} \varphi_k$ risolve l'equazione del calore per tutti i dati in $L^2(U)$, è regolare per $t > 0$ e decade come $e^{-\lambda_1 t}$ (@prop:psv-heat-general).
- Il numero $\lambda_k$ è un min-max del quoziente di Rayleigh (@thm:psv-minmax). Quindi insiemi più grandi hanno autovalori più piccoli (@cor:psv-monotone), e ogni funzione test dà una maggiorazione di $\lambda_1$.
- Se il bordo è un insieme di misura nulla, allora $N(\lambda) \lambda^{-n/2} \to \frac{\omega_n |U|}{(2\pi)^n}$ (@thm:psv-weyl).
- La matrice a cinque punti con iterazione inversa calcola $\lambda_1$ (@alg:psv-inverse-iteration). Un angolo rientrante o un bordo curvo rende l'errore più grande.

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $J_m$ | la funzione di Bessel di ordine intero $m$ | @sec:psv-disc |
| $j_{m,k}$ | lo zero positivo numero $k$ della funzione di Bessel $J_m$ | @sec:psv-disc |
| $\mathcal{H}_l$ | i polinomi armonici omogenei di grado $l$ su $\mathbb{R}^3$ | @sec:psv-sphere |
| $P_l$ | il polinomio di Legendre di grado $l$ | @sec:psv-sphere |
| $Y_l$ | la componente di grado $l$ di una funzione sulla sfera | @sec:psv-sphere |
| $V(U)$ | lo spazio dell'energia dell'aperto $U$ | @sec:psv-general |
| $D(u, v)$ | l'integrale del prodotto dei gradienti di $u$ e $v$ | @sec:psv-general |
| $\lambda_k$ | l'autovalore di Dirichlet numero $k$, in ordine crescente con ripetizioni | @sec:psv-general |
| $\varphi_k$ | l'autofunzione relativa all'autovalore di Dirichlet numero $k$, con norma $1$ | @sec:psv-general |
| $e^{t\Delta}$ | l'applicazione dal dato iniziale alla soluzione dell'equazione del calore al tempo $t$ | @sec:psv-evolution |
| $N(\lambda)$ | il numero degli autovalori di Dirichlet che sono al più $\lambda$ | @sec:psv-minmax |
| $\lambda_1^h$ | il più piccolo autovalore della matrice a cinque punti con passo $h$ | @sec:psv-computing |
