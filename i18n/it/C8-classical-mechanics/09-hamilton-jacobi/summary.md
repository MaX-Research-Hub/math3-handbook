---
title: Riepilogo
source: content/C8-classical-mechanics/09-hamilton-jacobi/summary.md
source_hash: "58347b13"
translator: agent
reviewed_by: ""
---

- Una funzione $S(q, P)$ con derivata mista invertibile genera un'applicazione canonica vicino a ogni punto con $p = \partial S/\partial q$, $Q = \partial S/\partial P$ (@prop:hjac-generating). Le applicazioni vicine all'identità hanno questo tipo. L'identità non ha alcuna funzione $S(q, Q)$ (@prop:hjac-types).
- Se $S$ dipende da $t$, la nuova funzione hamiltoniana è $H + \partial S/\partial t$ (@prop:hjac-time).
- Un integrale completo dell'equazione di Hamilton-Jacobi ha $n$ parametri. Dà tutti i moti vicino a un punto senza un'equazione differenziale (@thm:hjac-jacobi).
- L'azione lungo i moti con punto iniziale fisso soddisfa $d\mathcal{S} = p\,dq - H\,dt$ (@thm:hjac-principal-function), dove il primo momento è una funzione liscia dell'estremo $(q, t)$. La funzione caratteristica soddisfa $dW = p\,dq + t\,dE$.
- Per una catena e per alcuni quozienti le variabili si separano (@prop:hjac-separation). Allora il moto si ottiene con gli integrali (@alg:hjac-quadrature).
- Nelle variabili di Delaunay $H = -mk^2/(2\Lambda^2)$ e solo $\ell$ varia (@prop:hjac-delaunay). Non funzionano per orbite circolari e per orbite nel piano $x_3 = 0$.
- Due centri fissi si separano in coordinate ellittiche, ed ellissi e iperboli confocali delimitano le orbite (@prop:hjac-two-centers).
- I moti con il momento $dS$ sono raggi normali ai fronti $S = \text{const}$ nella metrica dell'energia cinetica. Dove $S$ è liscia, sono le curve più brevi per la metrica di Jacobi (@prop:hjac-fronts).

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $S$ | una funzione generatrice, oppure un integrale completo | @sec:hjac-opening |
| $K$ | la funzione hamiltoniana nelle nuove coordinate | @sec:hjac-equation |
| $\mathcal{S}$ | la funzione principale di Hamilton | @sec:hjac-principal-function |
| $W$ | la funzione caratteristica di Hamilton | @sec:hjac-principal-function |
| $w_j$ | un momento separato | @sec:hjac-separation |
| $\Lambda$, $\ell$ | il primo momento di Delaunay $\sqrt{mka}$, e l'anomalia media | @sec:hjac-kepler |
| $g$ | l'angolo dal nodo ascendente al punto più vicino | @sec:hjac-kepler |
| $h$ | la longitudine del nodo ascendente | @sec:hjac-kepler |
| $\xi$ | la coordinata ellittica $\xi > 0$ | @sec:hjac-two-centers |
| $\eta$ | l'angolo delle coordinate ellittiche | @sec:hjac-two-centers |
