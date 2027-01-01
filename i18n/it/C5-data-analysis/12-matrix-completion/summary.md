---
title: Riepilogo
source: content/C5-data-analysis/12-matrix-completion/summary.md
source_hash: "108e5f12"
translator: agent
reviewed_by: ""
---

- Il completamento di matrici trova gli elementi nascosti di una matrice prossima a una matrice di rango basso. Sulle cifre con metà dei pixel nascosti riduce l'errore sugli elementi nascosti dallo 0.555 delle medie di colonna a 0.406 (@sec:mcp-opening).
- La norma nucleare è la somma dei valori singolari. È la norma duale della norma spettrale (@eq:mcp-dual) e l'inviluppo convesso del rango sulla palla unitaria spettrale (@prop:mcp-fazel). I suoi sottogradienti in $U_r \Sigma_r V_r^{\mathsf T}$ sono $U_r V_r^{\mathsf T} + W$ con $W$ ortogonale a entrambi gli spazi e $\lVert W \rVert_2 \le 1$ (@thm:mcp-subdifferential). È il valore minimo di $\frac12 (\lVert U \rVert_F^2 + \lVert V \rVert_F^2)$ tra tutte le fattorizzazioni $Z = U V^{\mathsf T}$ (@thm:mcp-variational).
- La soglia sui valori singolari $\mathcal{D}_\lambda$ è l'operatore prossimale di $\lambda \lVert \cdot \rVert_*$ (@thm:mcp-svt). La soglia rigida risolve il problema con il rango (@sec:mcp-svt).
- Una matrice con la massa concentrata in pochi elementi, o una maschera con una riga vuota, non è completabile (@prop:mcp-unrecoverable). Per matrici incoerenti, dell'ordine di $r (n_1 + n_2) \log^2 n_2$ campioni uniformi bastano alla minimizzazione della norma nucleare (@thm:mcp-recovery).
- Soft-impute riempie gli elementi nascosti e applica la soglia. Diminuisce la funzione obiettivo penalizzata a ogni passo, e ogni punto limite della sua successione è un punto di minimo (@thm:mcp-soft-impute, @alg:mcp-soft-impute).
- I minimi quadrati alternati su $U V^{\mathsf T}$ risolvono una regressione ridge per ogni riga (@prop:mcp-als-ridge). Il metodo diminuisce la propria funzione obiettivo, che non è mai inferiore a quella convessa e ne ha lo stesso valore minimo quando $k$ è abbastanza grande (@thm:mcp-als-descent).
- L'inseguimento delle componenti principali scompone una matrice in una parte di rango basso e una parte sparsa (@prop:mcp-rpca).

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $\lVert A \rVert_*$ | la norma nucleare di $A$ | @sec:mcp-nuclear |
| $\langle A, B \rangle$ | il prodotto scalare $\operatorname{tr}(A^{\mathsf T} B)$ tra matrici | @sec:mcp-nuclear |
| $\mathcal{D}_\lambda(A)$ | la soglia sui valori singolari di $A$ in $\lambda$ | @sec:mcp-svt |
| $H_\tau(A)$ | la soglia rigida di $A$ in $\tau$ | @sec:mcp-svt |
| $\Omega$ | l'insieme delle posizioni osservate | @sec:mcp-problem |
| $P_\Omega$ | l'operatore di campionamento | @sec:mcp-problem |
| $\mu(\mathcal{U})$ | la coerenza di un sottospazio | @sec:mcp-problem |
| $f(Z)$ | la funzione obiettivo penalizzata di soft-impute | @sec:mcp-soft-impute |
| $F(U, V)$ | la funzione obiettivo dei minimi quadrati alternati | @sec:mcp-als |
