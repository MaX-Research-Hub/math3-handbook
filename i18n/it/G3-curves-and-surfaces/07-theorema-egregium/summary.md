---
title: Riepilogo
source: content/G3-curves-and-surfaces/07-theorema-egregium/summary.md
source_hash: "a7e414f3"
translator: agent
reviewed_by: ""
---

- Il triedro $\mathbf{x}_u$, $\mathbf{x}_v$, $\mathbf{N}$ di una carta ha derivate date dalle equazioni di Gauss-Weingarten, cioè dall'@eq:egr-frame e dall'@eq:gmap-weingarten. I coefficienti tangenti sono i simboli di Christoffel $\Gamma^k_{ij}$ (@def:egr-christoffel). Risolvono tre sistemi lineari con la matrice di $E$, $F$, $G$, quindi dipendono solo dalla prima forma fondamentale (@prop:egr-christoffel-formulas).
- L'uguaglianza delle derivate terze miste di $\mathbf{x}$ dà due tipi di equazioni. L'equazione di Gauss esprime $-EK$ con i simboli e le loro derivate (@thm:egr-gauss-equation). Le due equazioni di Codazzi-Mainardi sono lineari in $e$, $f$, $g$ (@thm:egr-codazzi). Quasi nessuna scelta di sei funzioni le soddisfa (@ex:egr-not-compatible).
- Il Theorema Egregium: $K$ dipende solo da $E$, $F$, $G$ e dalle loro derivate, quindi ogni isometria locale lo conserva (@thm:egr-theorema-egregium). La formula di Brioschi esprime $K$ come differenza di due determinanti $3 \times 3$ (@thm:egr-brioschi). Con $F = 0$ e in coordinate isoterme diventa l'@eq:egr-orthogonal e $K = -\Delta(\log\lambda)/(2\lambda)$ (@thm:egr-isothermal). In virgola mobile il passo migliore per le seconde differenze è vicino a $\varepsilon^{1/4}$ (@alg:egr-brioschi).
- Nessun insieme aperto di una sfera è localmente isometrico al piano, quindi nessuna carta della Terra conserva le lunghezze (@prop:egr-no-map). Un foglio piegato ha $K = 0$, quindi non può piegarsi in due direzioni nello stesso punto (@ex:egr-pizza). La curvatura media non è intrinseca. Avere la stessa curvatura nei punti corrispondenti non rende isometriche due superfici (@prop:egr-same-k-not-isometric).
- Teorema di Bonnet: sei funzioni che soddisfano le equazioni di Gauss e di Codazzi-Mainardi sono localmente le forme di una superficie (@thm:egr-bonnet). Su un insieme connesso per archi la determinano a meno di un moto rigido, per l'unicità delle soluzioni del sistema lineare dell'@eq:egr-frame-system (@thm:egr-bonnet-unique).
- Una quantità è intrinseca quando ogni isometria locale la conserva (@def:egr-intrinsic). Lunghezze, angoli, aree, i simboli di Christoffel e $K$ sono intrinseci; la normale, la seconda forma, $k_1$, $k_2$ e $H$ non lo sono (@ex:egr-sorting). Una superficie astratta è un insieme aperto con una metrica $E$, $F$, $G$, senza alcuna immersione nello spazio (@def:egr-abstract-metric). Il semipiano con $(du^2 + dv^2)/v^2$ ha $K = -1$, e nessuna superficie regolare nello spazio è isometrica al toro piatto (@ex:egr-half-plane, @ex:egr-flat-torus).
