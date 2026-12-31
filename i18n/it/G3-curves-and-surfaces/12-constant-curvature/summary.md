---
title: Riepilogo
source: content/G3-curves-and-surfaces/12-constant-curvature/summary.md
source_hash: "d52853e3"
translator: agent
reviewed_by: ""
---

- Una superficie di rotazione con profilo $(\varphi, \psi)$ parametrizzato per lunghezza d'arco ha curvatura costante $K$ esattamente quando $\varphi'' + K\varphi = 0$ (@eq:ccs-profile). Per $K = 1$ otteniamo la sfera, i fusi e i rigonfiamenti, e per $K = -1$ il tipo iperboloide, il tipo conico e la pseudosfera (@thm:ccs-revolution). La pseudosfera è la superficie di rotazione della trattrice, con $K = -1$ e area $2\pi$ (@prop:ccs-pseudosphere).
- In coordinate polari geodetiche una superficie con curvatura costante $K$ ha una metrica che dipende solo da $K$ l'@eq:ccs-polar-metric. Quindi due superfici con la stessa curvatura costante sono localmente isometriche, con un'isometria che in un punto ha il differenziale assegnato (@thm:ccs-minding).
- Il piano iperbolico è il semipiano $v > 0$ con $ds^2 = (du^2 + dv^2)/v^2$. Ha $K = -1$ (@thm:ccs-hyperbolic-curvature), le sue geodetiche sono le rette verticali e le semicirconferenze con centro sull'asse $u$ e sono definite per ogni istante (@thm:ccs-hyperbolic-geodesics), e un triangolo ha area $\pi - (\alpha + \beta + \gamma)$ (@prop:ccs-hyperbolic-area). La pseudosfera è la regione $v > 1$ con $u$ preso modulo $2\pi$ (@ex:ccs-pseudosphere-map).
- Se $k_1$ ha un massimo locale e $k_2$ un minimo locale in un punto che non è ombelicale, allora $K \le 0$ in quel punto (@thm:ccs-hilbert-lemma). Quindi una superficie compatta e connessa con $K$ costante, oppure con $K > 0$ e $H$ costante, è una sfera (@thm:ccs-liebmann, @thm:ccs-constant-mean).
- Una superficie è completa quando le sue geodetiche sono definite per ogni istante, e il teorema di Hopf-Rinow dà condizioni equivalenti (@def:ccs-complete, @thm:ccs-hopf-rinow). Per $K \le 0$ l'applicazione esponenziale è un diffeomorfismo locale su tutto il piano tangente (@thm:ccs-hadamard).
- Su una superficie con $K = -1$ le curve asintotiche formano una rete di Chebyshev, con $E = G = 1$ e $F = \cos\theta$ (@thm:ccs-chebyshev). L'angolo soddisfa l'equazione di sine-Gordon $\theta_{uv} = \sin\theta$ (@thm:ccs-sine-gordon), quindi ogni quadrilatero della rete ha area minore di $2\pi$ (@prop:ccs-net-area). Un disco nel piano iperbolico può avere qualsiasi area, e quindi nessuna superficie completa con $K = -1$ sta in $\mathbb{R}^3$ (@thm:ccs-hilbert).
- Una soluzione dell'equazione di sine-Gordon su una griglia e le equazioni del triedro danno superfici con $K = -1$ al computer (@alg:ccs-goursat, @alg:ccs-surface). Il kink dà la pseudosfera.
- Nessuna superficie completa con $K \le -\delta < 0$ sta nello spazio (@thm:ccs-efimov), ma ogni superficie con un'immersione breve ha immersioni isometriche di classe $C^1$ (@thm:ccs-nash-kuiper), e il toro piatto ne ha una.
