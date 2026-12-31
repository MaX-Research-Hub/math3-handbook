---
title: Le applicazioni che preservano l'area di N10
source: content/C8-classical-mechanics/07-hamiltonian-mechanics/08-hmec-link-n10.md
source_hash: "7df9d873"
translator: agent
reviewed_by: ""
---

N10 studia applicazioni del piano che preservano l'area. Questa sezione mostra come i flussi di questo capitolo producano queste applicazioni.

## Mappe che preservano l'area {#sec:hmec-link-n10-maps link=N10}

Per un grado di libertà, il flusso $\Phi_t$ in un tempo fisso è un'applicazione che conserva l'area nel senso della @def:apm-area-preserving. Il @lem:apm-flow-omega è la parte 1 del @thm:hmec-liouville in $\mathbb{R}^{2n}$ per un $H$ privo di $t$. Le matrici $X$ tali che $X^{\mathsf T}JX = J$ sono le [[symplectic-matrix|matrici simplettiche]] della @def:apm-symplectic-matrix. Se $H$ dipende da $t$ con periodo $\tau$, anche l'applicazione $\Phi_{\tau,0}$ conserva l'area, e le sue iterazioni danno lo stato dopo ogni periodo.

Una fonte più importante è un sistema con due gradi di libertà. Il suo spazio delle fasi ha dimensione $4$, e ogni livello di $H$ ha dimensione $3$. Una superficie in questo livello che i moti attraversano dà un'applicazione: segui un moto da un attraversamento al successivo. Per il @thm:apm-poincare-section questa applicazione conserva l'area $dq_2\,dp_2$. Così un disegno nel piano mostra l'intero sistema a una data energia. Per il pendolo sferico la costante $p_\varphi$ colloca i punti di questa applicazione su curve. Per la maggior parte dei sistemi con due gradi di libertà non esiste una seconda costante, e i punti possono riempire regioni.

N10 dimostra il @thm:apm-recurrence per queste applicazioni, nello stesso modo di qui, e la @prop:apm-no-attractor: nessun punto può attrarre i suoi vicini. Il capitolo sulle medie chiede qualcosa di più di un ritorno. Chiede quale frazione del tempo uno stato trascorra in ogni regione (@sec:erg-recurrence e le sezioni che lo precedono). Questa domanda è il punto di partenza della meccanica statistica.
