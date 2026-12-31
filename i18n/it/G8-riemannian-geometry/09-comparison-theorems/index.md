---
title: I teoremi di confronto di Rauch e Toponogov
source: content/G8-riemannian-geometry/09-comparison-theorems/index.md
source_hash: "bfa89296"
translator: agent
reviewed_by: ""
---

In questo capitolo $R(X, Y)Z = \nabla_X \nabla_Y Z - \nabla_Y \nabla_X Z - \nabla_{[X, Y]} Z$, quindi la sfera unitaria ha curvatura $+1$. Due punti lasciano $q$ con velocità unitaria, in due direzioni che formano un angolo $\alpha$. A che distanza stanno al tempo $1$? Su una superficie di curvatura costante $k$ una formula dà la risposta. Più $k$ è grande, più i due punti sono vicini (@fig:rtop-opening).

::: figure fig:rtop-opening {fig=g8-rtop-opening width=1.0}
(a) Due lati di lunghezza $1$ con angolo $60°$, in coordinate polari attorno al punto comune. Il terzo lato è disegnato per le curvature $1$ (curva esterna), $0$ (retta) e $-1$ (curva interna). (b) La distanza degli estremi in funzione dell'angolo, per $k = 1$ (più bassa), $0$ e $-1$ (più alta). A $60°$ vale $0.86851$, $1$ e $1.11633$.
:::

Questo capitolo tratta varietà la cui curvatura non è costante, ma è limitata superiormente. Il teorema di Rauch confronta geodetiche vicine. Il teorema di Toponogov confronta triangoli interi per $K \ge k$, anche oltre i punti di taglio, dove nessun campo di Jacobi aiuta. Danno una minorazione per il raggio di iniettività, teoremi sulla sfera e una limitazione per il numero di generatori di $\pi_1(M)$.

## Obiettivi

Dopo questo capitolo potrai:

- confrontare le soluzioni di $f'' + Kf = 0$ per due funzioni $K$;
- limitare l'hessiana di una funzione distanza e la lunghezza dei campi di Jacobi con gli spazi modello;
- enunciare il teorema di Toponogov con le sue ipotesi esatte e dimostrarlo;
- limitare il raggio di iniettività di una varietà compatta di dimensione pari con $0 < K \le 1$;
- usare i punti critici di una funzione distanza per dimostrare che una varietà è una sfera;
- limitare il numero di generatori di $\pi_1(M)$ per $K \ge 0$;
- calcolare cerniere su una superficie e confrontarli con i modelli.

## Prerequisiti

Capitolo 2: l'[[riemannian-hessian|hessiana]] (@def:lcc-hessian). Capitolo 3: il lemma di Gauss (@thm:rgeo-gauss-lemma). Capitolo 5: i [[jacobi-field|campi di Jacobi]], i [[conjugate-point-geodesic|punti coniugati]] e l'equazione radiale di curvatura (@prop:jac-radial). Capitolo 6: il [[hopf-rinow-theorem|teorema di Hopf-Rinow]] (@thm:hori-hopf-rinow). Capitolo 7: il [[cut-locus|luogo di taglio]] (@thm:svar-cut-domain), il lemma di Klingenberg (@lem:svar-klingenberg) e i teoremi di Synge e di Bonnet-Myers. G4: partizioni dell'unità (@thm:pou-partition-exists).
