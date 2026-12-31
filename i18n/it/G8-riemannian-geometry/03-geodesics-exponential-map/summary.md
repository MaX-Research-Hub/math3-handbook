---
title: Riepilogo
source: content/G8-riemannian-geometry/03-geodesics-exponential-map/summary.md
source_hash: "02dd61da"
translator: agent
reviewed_by: ""
---

- Una geodetica è una curva con $D_t \gamma' = 0$ (@def:rgeo-geodesic). In una carta questa è l'@eq:rgeo-geodesic. La sua velocità è costante e le isometrie mandano geodetiche in geodetiche.
- Per ogni $v \in TM$ esiste un'unica geodetica $\gamma_v$ su un intervallo massimale. Le curve $\gamma_v'$ sono il flusso di un campo liscio su $TM$. Su una varietà compatta sono definite per tutti i tempi (@thm:rgeo-geodesic-flow).
- Le geodetiche di $\mathbb{R}^n$, $S^n$ e $\mathbb{H}^n$ sono date dall'@eq:rgeo-models.
- $\exp_p(v) = \gamma_v(1)$ è un diffeomorfismo vicino a $0$, con derivata $1$ in $0$ (@prop:rgeo-exp-local). Vicino a ogni punto uno stesso raggio va bene per tutti i centri (@lem:rgeo-uniformly-normal).
- In coordinate normali $g_{ij} = \delta_{ij}$ e $\Gamma^k_{ij} = 0$ nel centro (@prop:rgeo-normal-coordinates).
- Un'isometria locale di una varietà connessa è determinata dal suo valore e dalla sua derivata in un punto (@thm:rgeo-isometry-rigidity). Le componenti dell'insieme dei punti fissi di un'isometria sono totalmente geodetiche (@prop:rgeo-fixed-set).
- Le semirette da $p$ restano ortogonali alle sfere geodetiche (@thm:rgeo-gauss-lemma). Quindi in una palla normale le geodetiche radiali sono le curve minime, e $d(p, \exp_p v) = |v|$ (@thm:rgeo-locally-shortest).
- I pezzi corti di geodetiche sono minimi, e le curve minime a velocità costante sono geodetiche (@cor:rgeo-shortest-is-geodesic). Su una varietà compatta $\operatorname{inj}(M) > 0$ (@prop:rgeo-injectivity-compact).
- La variazione prima (@eq:rgeo-first-variation) mostra che le curve critiche dell'energia sono le geodetiche (@cor:rgeo-critical). Le curve minime tra sottovarietà sono ortogonali a tutte e due (@cor:rgeo-perpendicular).
- Le palle piccole sono fortemente convesse (@thm:rgeo-convex). Quindi ogni varietà ha un ricoprimento buono (@cor:rgeo-good-cover).
- Un campo di Killing $X$ dà la costante $\langle X, \gamma' \rangle$ (@prop:rgeo-killing-clairaut). Per una metrica biinvariante le geodetiche sono $g \exp(tX)$ (@prop:rgeo-lie-group).
- Una geodetica che è orizzontale in un istante lo è sempre, e si proietta su una geodetica (@prop:rgeo-horizontal). Tutte le geodetiche di $\mathbb{CP}^n$ sono chiuse, con lunghezza $\pi$ (@ex:rgeo-cpn).
- I passi d'ordine $4$ seguono una geodetica (@alg:rgeo-flow), e i passi di Newton ne trovano una tra due punti (@alg:rgeo-shooting).

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $\gamma_v$ | la geodetica con velocità $v$ nell'istante $0$ | @sec:rgeo-geodesics |
| $UM$ | il fibrato tangente unitario di $M$ | @sec:rgeo-geodesics |
| $\exp_p$ | l'applicazione esponenziale in $p$ | @sec:rgeo-exp |
| $B_\rho(p)$ | la palla aperta per la distanza $d$ | @sec:rgeo-gauss |
| $\operatorname{inj}(p)$ | il raggio di iniettività in $p$ | @sec:rgeo-gauss |
| $L(c)$ | la lunghezza della curva $c$ | @sec:rgeo-first-variation |
| $E(c)$ | l'energia della curva $c$ | @sec:rgeo-first-variation |
