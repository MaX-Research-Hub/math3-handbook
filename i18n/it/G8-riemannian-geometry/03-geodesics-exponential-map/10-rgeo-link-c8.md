---
title: Moto libero su una varietà
source: content/G8-riemannian-geometry/03-geodesics-exponential-map/10-rgeo-link-c8.md
source_hash: "ea2b114d"
translator: agent
reviewed_by: ""
---

## Equazioni di Hamilton {#sec:rgeo-c8-link link=C8}

Nella meccanica classica l'equazione geodetica descrive il moto di una particella con energia cinetica e senza potenziale. La metrica identifica $TM$ con $T^*M$ tramite $v \mapsto \xi = \langle v, \cdot \rangle$, quindi $\xi_i = g_{ij} v^j$ in una carta. L'energia $\frac12 |v|^2$ diventa la funzione
$$ H(x, \xi) = \tfrac12 \, g^{ij}(x) \, \xi_i \xi_j . $$ {#eq:rgeo-hamiltonian}
Si usa la forma simplettica canonica di $T^*M$. Per l'@eq:dfm-hamilton-equations le curve integrali di $X_H$ soddisfano
$$ \dot{x}^i = g^{ij} \xi_j , \qquad \dot{\xi}_k = -\tfrac12 \, \partial_k g^{ij} \, \xi_i \xi_j = \tfrac12 \, \partial_k g_{ij} \, \dot{x}^i \dot{x}^j . $$ {#eq:rgeo-hamilton}
Qui abbiamo usato $\partial_k g^{ij} = -g^{ia} \, \partial_k g_{ab} \, g^{bj}$. La prima equazione dice che $\xi$ corrisponde al vettore $\dot{x}$. Allora la seconda diventa $\frac{d}{dt}(g_{kj} \dot{x}^j) = \frac12 \partial_k g_{ij} \dot{x}^i \dot{x}^j$. Con l'@eq:lcc-christoffel questa equivale all'@eq:rgeo-geodesic. Quindi il flusso geodetico è il flusso hamiltoniano di $H$.

Per il @thm:dfm-hamiltonian-flow, $H$ si conserva, quindi la velocità è costante. Inoltre si conserva la forma di volume $\omega^n$ di $T^*M$ e ogni insieme di livello di $H$. Insieme, queste due proprietà danno una misura liscia sul fibrato tangente unitario $UM$ che il flusso conserva. Se $M$ è compatta, la sua massa totale è finita. Un campo di Killing $X$ dà la funzione $\xi(X)$, che è lineare nell'impulso e costante lungo il flusso. Questa è la @prop:rgeo-killing-clairaut, un caso del teorema di Noether: ogni simmetria dà una quantità conservata.

La dinamica del flusso dipende dalla curvatura. Su un toro piatto due geodetiche vicine si separano al più linearmente nel tempo. Su una superficie compatta con curvatura $-1$ si separano esponenzialmente e quasi ogni geodetica è densa. N10 studia questi flussi.
