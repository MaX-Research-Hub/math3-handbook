---
title: La prima forma fondamentale di G3
source: content/G4-manifolds/07-tensors-lie-derivative/08-tlie-link-g3.md
source_hash: "68f78e59"
translator: agent
reviewed_by: ""
---

G3 misurava lunghezze, angoli e aree su una superficie nello spazio mediante la sua prima forma fondamentale, e dimostrò che la curvatura gaussiana dipende solo da questa forma. In questa sezione leggiamo questi risultati come enunciati sulla metrica indotta della @sec:tlie-metrics.

## La prima forma fondamentale è la metrica indotta {#sec:tlie-link-g3-form link=G3}

Sia $S$ una superficie regolare. G3 definì la [[first-fundamental-form|prima forma fondamentale]] in $\mathbf{p}$ come il prodotto scalare di $\mathbb{R}^3$ sul piano tangente (@def:ffm-first-fundamental-form). Questa è la metrica indotta della @prop:tlie-induced-metric su $S$ come sottovarietà regolare di dimensione $2$. Per una parametrizzazione $\mathbf{x}$, i coefficienti $E$, $F$ e $G$ sono le componenti $g_{11}$, $g_{12}$ e $g_{22}$ della metrica $\mathbf{x}^* \bar{g}$ nelle coordinate $(u, v)$, per l'@eq:tlie-induced-components. La notazione classica $ds^2 = E \, du^2 + 2F \, du \, dv + G \, dv^2$ è l'@eq:tlie-metric-components con i prodotti simmetrici dell'@eq:tlie-symmetric-product. I coefficienti della sfera nell'@eq:ffm-sphere sono la metrica rotonda $\cos^2\varphi \, d\theta^2 + d\varphi^2$ nella carta di longitudine e latitudine, e G3 aveva già enunciato la forma stereografica dell'@eq:tlie-round-metric.

Un'[[isometry-of-surfaces|isometria tra superfici]] (@def:ffm-isometry) è un diffeomorfismo il cui differenziale conserva il prodotto scalare. Questa è un'isometria di varietà riemanniane nel senso della @def:tlie-isometry, per le due metriche indotte. Un'[[local-isometry|isometria locale]] (@def:ffm-local-isometry) è un'applicazione liscia $F$ con $F^* \bar{g}_{\bar S} = g_S$, che può non essere iniettiva. Il @thm:ffm-isometry-criterion afferma che un'applicazione è un'isometria locale quando due carte hanno gli stessi coefficienti $E$, $F$ e $G$. Nel linguaggio di questo capitolo, i pullback delle due metriche con le due carte sono lo stesso campo tensoriale su $U$, per l'@eq:tlie-pullback-tensor.

## La curvatura dalla metrica {#sec:tlie-link-g3-curvature link=G3}

Il [[theorema-egregium|Theorema Egregium]] (@thm:egr-theorema-egregium) calcola la [[gauss-curvature|curvatura gaussiana]] da $E$, $F$, $G$ e dalle loro derivate. La formula non usa la superficie nello spazio. Definisce quindi una funzione $K$ per ogni metrica riemanniana su una varietà $2$-dimensionale, e le isometrie conservano questa funzione. G3 compì il primo passo con la [[abstract-surface-metric|superficie astratta]] della @def:egr-abstract-metric, un insieme aperto di $\mathbb{R}^2$ con una metrica. Una varietà riemanniana $2$-dimensionale è uno spazio incollato da insiemi di questo tipo mediante cambi di coordinate che conservano la metrica.

Il toro piatto dell'@ex:egr-flat-torus è il quadrato $[0, 1]^2$ con i lati opposti identificati e la metrica $du^2 + dv^2$. Il toro piatto dell'@eq:tlie-flat-torus è questo toro dilatato del fattore $2\pi$ in ogni direzione. G3 mostrò che non è isometrico a una superficie in $\mathbb{R}^3$. Qui è una sottovarietà regolare di $\mathbb{R}^4$ con la metrica indotta. La dimostrazione dell'@ex:tlie-killing-tori ha usato il Theorema Egregium per il toro di rotazione, e l'@exr:tlie-tori-not-isometric lo usa per distinguere le due metriche.

G8 sviluppa la curvatura di una varietà riemanniana di dimensione qualsiasi, con le geodetiche, la connessione di Levi-Civita e il tensore di curvatura. La curvatura gaussiana di G3 è il caso di dimensione $2$.
