---
title: Riepilogo
source: content/N9-partial-differential-equations/08-energy-methods/summary.md
source_hash: "ee96369e"
translator: agent
reviewed_by: ""
---

- Moltiplica l'equazione per $u$ o per $u_t$, integra per parti e leggi il segno (@def:pne-energy-method). Per la differenza di due soluzioni questo dà l'unicità.
- Le soluzioni di $-\Delta u = f$ di classe $C^2$ su $\bar U$ sono uniche per le condizioni di Dirichlet e di Robin, e uniche a meno di una costante su ogni componente per le condizioni di Neumann (@prop:pne-elliptic).
- Una funzione armonica di classe $C^2$ su $\bar U$ ha l'integrale di Dirichlet minimo tra tutte le funzioni con gli stessi valori al bordo (@thm:pne-dirichlet). Ma esistono valori al bordo continui per i quali tutti questi integrali sono infiniti (@prop:pne-hadamard).
- Nello spazio dell'energia $V(U)$ l'energia $\frac12 D(v) - \int_U f v \, dx$ ha uno e un solo minimo per ogni $f \in L^2(U)$, su ogni aperto limitato. È la soluzione debole di $-\Delta u = f$ (@thm:pne-weak).
- L'energia di un'onda su un insieme limitato con bordo fisso o libero è costante, e la soluzione è unica (@thm:pne-wave-uniqueness).
- L'energia in un cono che si restringe con velocità $1$ non cresce (@thm:pne-cone). Quindi le onde hanno velocità finita in ogni dimensione. In $\mathbb{R}^3$ il problema di Cauchy è ben posto (@cor:pne-wave-r3).
- Per il calore con pareti fredde $\lVert u \rVert^2$ decresce almeno con il tasso $2\lambda_1$, e $D(u) \le \frac{\lVert g \rVert^2}{2t}$ (@prop:pne-heat-decay). Il logaritmo di $\lVert u \rVert$ è convesso, quindi il passato è unico (@thm:pne-backward).
- Lo smorzamento dà un decadimento esponenziale su un insieme limitato, e lo smorzamento migliore è $2\sqrt{\lambda_1}$ (@prop:pne-damped). Sulla retta le due metà dell'energia diventano uguali (@prop:pne-equipartition).
- Lo schema di Crank-Nicolson diminuisce la norma a ogni passo (@prop:pne-crank). Lo schema leapfrog conserva un'energia discreta, che è positiva per $\lambda < 1$ (@prop:pne-leapfrog).

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $D(v)$ | l'integrale di Dirichlet di $v$ | @sec:pne-laplace |
| $D(u, v)$ | l'integrale del prodotto dei gradienti di $u$ e $v$ | @sec:pne-counterexample |
| $J(v)$ | l'energia di $v$ con la sorgente $f$ | @sec:pne-counterexample |
| $E(t)$ | l'energia di un'onda al tempo $t$ | @sec:pne-waves |
| $e(t)$ | l'energia nella fetta di un cono al tempo $t$ | @sec:pne-cone |
| $\langle V, W \rangle$ | il prodotto scalare discreto di due righe | @sec:pne-schemes |
| $E^{k+1/2}$ | l'energia discreta delle righe $k$ e $k + 1$ dello schema leapfrog | @sec:pne-schemes |
