---
title: Riepilogo
source: content/C8-classical-mechanics/10-liouville-arnold/summary.md
source_hash: "692b14f0"
translator: agent
reviewed_by: ""
---

- Un sistema con $n$ gradi di libertà è un sistema integrabile di Liouville se possiede $n$ integrali in involuzione indipendenti tranne che su un insieme di misura nulla (@def:larn-involution, @def:larn-integrable).
- Su una componente regolare di un insieme di livello i campi hamiltoniani degli $n$ integrali commutano e generano gli spazi tangenti (@prop:larn-commuting).
- Se la componente è compatta, i flussi definiscono un'azione transitiva di $\mathbb{R}^n$ con stabilizzatore discreto $\Gamma$ (@prop:larn-action, @lem:larn-open-orbit, @lem:larn-stabilizer-discrete).
- Ogni sottogruppo discreto di $\mathbb{R}^n$ ha una base (@prop:larn-discrete-subgroups). Quindi la componente è un toro e il moto è $\varphi(t) = \varphi(0) + t\nu$ (@thm:larn-tori, @thm:larn-liouville-arnold).
- Se $\nu$ è non risonante, ogni orbita è densa e le medie nel tempo coincidono con le medie sul toro (@prop:larn-weyl). Se $\nu$ è risonante, nessuna orbita è densa.
- La forma $\omega$ si annulla sui tori (@prop:larn-lagrangian). Le azioni $I_j = \frac1{2\pi}\oint_{\gamma_j}p\,dq$ sono quindi ben definite (@prop:larn-action-well-defined). Sono coordinate trasversali ai tori (@lem:larn-actions-independent).
- Vicino a una componente regolare compatta esistono coordinate canoniche $(\varphi, I)$ con $H = E(I)$ (@thm:larn-action-angle). Non esistono negli equilibri e sulle separatrici.
- Per $n = 1$ il periodo è $T = 2\pi\,dI/dE$ (@cor:larn-period). L'azione del pendolo sulla sua separatrice è $8/\pi$ (@prop:larn-pendulum).
- Un campo centrale ha azioni $I_\theta = M$ e $I_r$ (@prop:larn-central-frequencies). Per il potenziale $-k/r$ le frequenze coincidono e tutte le orbite limitate con $M \ne 0$ sono chiuse (@prop:larn-kepler-degenerate).
- In un sistema non degenere i tori risonanti sono densi, ma hanno misura nulla (@prop:larn-resonant-dense).

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $F$, $f$ | gli integrali $(F_1, \dots, F_n)$ e i loro valori | @sec:larn-level-sets |
| $M_f$, $\mathcal{T}$ | un insieme di livello comune e una sua componente regolare | @sec:larn-level-sets |
| $g^\tau$, $\Theta$ | l'azione di $\tau \in \mathbb{R}^n$ e l'applicazione dell'orbita | @sec:larn-action |
| $\Gamma$, $v_j$ | lo stabilizzatore di un punto e una sua base | @sec:larn-lattices |
| $T^n$, $\varphi$ | il toro $(\mathbb{R}/2\pi\mathbb{Z})^n$ e le variabili angolari | @sec:larn-lattices |
| $\mathrm{GL}_n(\mathbb{Z})$ | le matrici intere con inversa intera | @sec:larn-lattices |
| $\nu$, $\nu(I)$ | il vettore delle frequenze e l'applicazione delle frequenze | @sec:larn-theorem |
| $\gamma_j$, $I_j$ | una curva chiusa fondamentale su un toro e la sua azione | @sec:larn-actions |
| $E(I)$ | l'energia come funzione delle azioni | @sec:larn-angles |
| $\kappa$, $K(\kappa)$ | il modulo e l'integrale ellittico completo | @sec:larn-examples |
| $T_r$, $\Delta\theta$ | il periodo radiale e la crescita dell'angolo in esso | @sec:larn-examples |
