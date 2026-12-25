---
title: Riepilogo
source: content/G2-classical-geometry/01-hilbert-axioms/summary.md
source_hash: "dedfd799"
translator: agent
reviewed_by: ""
---

- I postulati di Euclide valgono nel piano razionale, dove le due circonferenze della sua prima proposizione non si intersecano (@ex:hax-rational-plane). L'assioma di Playfair afferma che per un punto fuori da una retta passa al massimo una parallela (@def:hax-playfair).
- Una geometria di incidenza ha punti e rette con gli assiomi da I1 a I3 (@def:hax-incidence-geometry), e un modello è una struttura in cui valgono gli assiomi (@def:hax-model). Il piano di Fano non ha parallele (@prop:hax-fano-no-parallels), quindi l'assioma di Playfair non segue da I1 a I3 (@prop:hax-parallels-independent).
- Gli assiomi dell'ordine da B1 a B4, con l'assioma di Pasch, (@def:hax-betweenness, @def:hax-pasch) danno la separazione del piano: ogni retta divide il piano in due lati (@thm:hax-plane-separation). Una semiretta dal vertice verso l'interno di un angolo incontra il lato opposto (@thm:hax-crossbar).
- Gli assiomi di congruenza da C1 a C6 terminano con il criterio LAL (@def:hax-congruence), e un piano di Hilbert soddisfa gli assiomi di incidenza, ordine e congruenza (@def:hax-hilbert-plane). In un piano di Hilbert gli angoli alla base di un triangolo isoscele sono uguali, valgono i criteri ALA e LLL, e un angolo esterno è maggiore di ciascuno degli angoli interni opposti (@thm:hax-isosceles, @thm:hax-asa, @thm:hax-sss, @thm:hax-exterior-angle).
- Con l'assioma di Archimede (@def:hax-archimedes), la somma degli angoli di ogni triangolo è al massimo $180$ (@thm:hax-saccheri-legendre). L'assioma di Playfair vale esattamente quando la somma degli angoli è $180$, quando esiste un rettangolo, e quando due triangoli sono simili ma non congruenti (@thm:hax-parallel-equivalents).
- Il piano cartesiano è un piano di Hilbert con l'assioma di Playfair (@thm:hax-cartesian-model), e con gli assiomi di Archimede e completezza è l'unico modello (@thm:hax-categorical). Il piano razionale non è un piano di Hilbert (@ex:hax-rational-not-hilbert), e il piano del taxi mostra che il criterio LAL è indipendente (@prop:hax-taxicab-sas).
- Il piano su un campo finito con $q$ elementi è un piano affine finito con $q^2$ punti (@prop:hax-plane-over-field). In ogni piano affine finito esiste un ordine $n$ con $n$ punti su ogni retta e $n^2$ punti in tutto (@prop:hax-finite-affine-counts). @alg:hax-check-axioms verifica gli assiomi di una struttura finita.

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $\ell \parallel m$ | le rette $\ell$ e $m$ sono parallele | @sec:hax-incidence |
| $\angle BAC$ | l'angolo con vertice $A$ e i lati $AB$ e $AC$ | @sec:hax-betweenness |
| $AB \cong CD$ | due segmenti, angoli o triangoli sono congruenti | @sec:hax-congruence |
| $d_T(P, Q)$ | la distanza del taxi dei punti $P$ e $Q$ | @sec:hax-cartesian |
