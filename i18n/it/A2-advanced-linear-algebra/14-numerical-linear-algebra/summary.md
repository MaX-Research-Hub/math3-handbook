---
title: Riepilogo
source: content/A2-advanced-linear-algebra/14-numerical-linear-algebra/summary.md
source_hash: "d76b4e5e"
translator: agent
reviewed_by: ""
---

- Ogni operazione reale in virgola mobile è esatta entro un errore relativo al massimo $u = \varepsilon_{\mathrm{mach}} / 2$ (@def:nla-machine-epsilon, @eq:nla-model). I prodotti di $n$ fattori di questo tipo danno la costante $\gamma_n = nu / (1 - nu)$ (@lem:nla-gamma) e un prodotto scalare ha errore $\gamma_n \sum \lvert x_i y_i \rvert$ (@prop:nla-dot).
- Un algoritmo è stabile all'indietro se la sua risposta è quella esatta per dati entro una piccola distanza relativa da quelli veri (@def:nla-backward-stable). Allora l'errore in avanti è al massimo circa $\kappa$ volte l'errore all'indietro (@eq:nla-rule).
- La QR di Householder è stabile all'indietro (@prop:nla-householder-stable). L'eliminazione con pivoting parziale è stabile all'indietro entro il fattore di crescita $\rho_n \le 2^{n - 1}$, che in pratica è piccolo (@prop:nla-growth).
- Ogni matrice quadrata è ortogonalmente simile a una matrice di Hessenberg superiore (@thm:nla-hessenberg) e un passo QR con shift mantiene questa forma e gli autovalori (@thm:nla-qr-step).
- L'algoritmo QR è insieme il metodo delle potenze e l'iterazione inversa. Con lo shift di Wilkinson l'ultimo elemento della sottodiagonale tende a 0 rapidamente e bastano circa due passi per autovalore (@alg:nla-qr).
- Il metodo di Arnoldi costruisce una base ortonormale del sottospazio di Krylov $\mathcal{K}_k(A, b)$ e la matrice di Hessenberg $H_k = Q_k^{\mathsf T} A Q_k$ (@def:nla-krylov-subspace, @prop:nla-arnoldi). Per una matrice $A$ simmetrica si riduce alla ricorrenza a tre termini di Lanczos (@eq:nla-lanczos), i cui valori di Ritz individuano prima gli autovalori estremi.
- Il metodo del gradiente coniugato minimizza la norma $A$ dell'errore su $\mathcal{K}_k(A, b)$ (@thm:nla-cg-optimal) e l'errore decresce almeno come $\bigl((\sqrt{\kappa} - 1)/(\sqrt{\kappa} + 1)\bigr)^k$ (@eq:nla-cg-bound).
- Un campione casuale di $\ell \ge \operatorname{rank} A$ vettori genera l'immagine di $A$ con probabilità 1 (@prop:nla-range-exact). Con qualche campione in più l'errore è vicino a $\sigma_{k + 1}$ (@eq:nla-halko) e i passi di potenziamento lo avvicinano ulteriormente.

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $\varepsilon_{\mathrm{mach}}$ | l'epsilon di macchina, la distanza da 1 al successivo numero in virgola mobile | @sec:nla-floating-point |
| $\mathcal{K}_{k}(A, b)$ | il sottospazio di Krylov generato da $b, Ab, \dots, A^{k - 1} b$ | @sec:nla-krylov |
