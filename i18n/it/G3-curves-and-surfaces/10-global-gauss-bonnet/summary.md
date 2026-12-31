---
title: Riepilogo
source: content/G3-curves-and-surfaces/10-global-gauss-bonnet/summary.md
source_hash: "7cbdf18a"
translator: agent
reviewed_by: ""
---

- Una regione regolare è un insieme compatto il cui bordo è formato da un numero finito di poligoni curvilinei disgiunti (@def:ggb-regular-region). Una triangolazione la divide in triangoli che si incontrano solo in un vertice o in un intero spigolo, e ogni spigolo interno appartiene a due triangoli (@def:ggb-triangulation). Le triangolazioni esistono (@thm:ggb-triangulations-exist). Il toro ha una triangolazione a griglia per $m, n \ge 3$ e una con $7$ vertici.
- La caratteristica di Eulero di una triangolazione è $\chi = V - E + F$ (@def:ggb-euler-characteristic). Aggiungere un vertice dentro un triangolo o dentro uno spigolo non la cambia (@thm:ggb-refinement). Un poliedro convesso soddisfa $V - E + F = 2$, e lo dimostriamo come Legendre con le aree dei poligoni sferici (@thm:ggb-euler-polyhedra).
- Per una regione regolare, $\sum \int_{C_i} \kappa_g\,ds + \iint_R K\,dA + \sum \theta_l = 2\pi\chi(\mathcal{T})$ (@thm:ggb-gauss-bonnet-region). Per una superficie compatta orientabile, $\iint_S K\,dA = 2\pi\chi(S)$ (@thm:ggb-gauss-bonnet). Quindi $\chi$ non dipende dalla triangolazione e un diffeomorfismo la conserva (@thm:ggb-chi-invariant).
- Ogni superficie diffeomorfa alla sfera ha curvatura totale $4\pi$, e ogni superficie diffeomorfa al toro ha curvatura totale $0$ e punti con $K < 0$ (@prop:ggb-torus-total). Quando incolliamo due regioni lungo curve lisce, le loro caratteristiche di Eulero si sommano (@lem:ggb-gluing), e la sfera con $k$ buchi ha $\chi = 2 - k$.
- Una superficie compatta e connessa di genere $g$, una sfera con $g$ manici (@def:ggb-genus), ha $\chi = 2 - 2g$ e $\iint K\,dA = 4\pi(1 - g)$ (@prop:ggb-genus-chi). Il genere determina la superficie a meno di diffeomorfismo (@thm:ggb-classification). Se $K > 0$, allora $S$ è diffeomorfa alla sfera (@prop:ggb-positive-sphere) e due geodetiche chiuse semplici si incontrano (@prop:ggb-closed-geodesics-meet).
- L'indice di uno zero isolato di un campo vettoriale è il numero di avvolgimento del campo lungo una piccola circonferenza in una carta (@def:ggb-index). Non dipende dalla circonferenza né dalla carta (@prop:ggb-index-independent). La somma degli indici di un campo su una superficie compatta orientata è $\chi(S)$ (@thm:ggb-poincare-hopf). Quindi ogni campo su una superficie con $\chi \ne 0$, come la sfera, ha uno zero (@thm:ggb-hairy-ball), mentre il toro ha campi senza zeri.
- La somma dei difetti angolari di un poliedro convesso è $4\pi$ (@thm:ggb-descartes). Su una maglia chiusa la somma è $2\pi(V - E + F)$ (@thm:ggb-discrete-gauss-bonnet). L'@alg:ggb-discrete conta $V$, $E$, $F$ e i difetti e, su maglie di genere da $0$ a $3$, trova $\chi = 2, 0, -2, -4$ e le somme $2\pi\chi$ a meno degli arrotondamenti.
