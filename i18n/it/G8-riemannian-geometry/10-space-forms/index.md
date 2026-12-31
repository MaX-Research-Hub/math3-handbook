---
title: Spazi a curvatura costante
source: content/G8-riemannian-geometry/10-space-forms/index.md
source_hash: "373e9413"
translator: agent
reviewed_by: ""
---

Prendi un dodecaedro solido e incolla ogni faccia alla faccia opposta. Il pentagono opposto punta nella direzione contraria, quindi serve una rotazione, e la più piccola è $\frac{1}{10}$ di un giro completo (@fig:scc-opening). L'incollaggio mette insieme tre spigoli in ogni punto. Ma l'angolo diedro di un dodecaedro è $116.565°$, e tre di essi formano $349.7°$. Quindi gli spigoli non si chiudono e resta aperta una piccola fessura.

::: figure fig:scc-opening {fig=g8-scc-opening width=1.0}
(a) Un dodecaedro regolare. La faccia inferiore viene spostata verso l'alto lungo l'asse e ruotata di $36°$, in modo che si adatti sulla faccia superiore. Il suo vertice $1$ va nel vertice $1'$. (b) La sezione di tre dodecaedri lungo uno spigolo, con gli angoli $116.565°$ di $\mathbb{R}^3$. Lasciano una fessura di $10.3°$. In $S^3$ esiste un dodecaedro con angoli di $120°$, e la fessura si chiude.
:::

Su una sfera gli angoli sono maggiori. In $S^3$ esiste un dodecaedro regolare con angoli esattamente di $120°$. Se incolli le sue facce, il risultato è una varietà chiusa di dimensione $3$ in cui ogni punto ha un intorno isometrico a una palla di $S^3$. La sua curvatura è la costante $1$, ma non è la sfera. Il segno di $R$ è quello di tutto il libro, $R(X, Y)Z = \nabla_X \nabla_Y Z - \nabla_Y \nabla_X Z - \nabla_{[X, Y]} Z$, quindi le sfere hanno curvatura positiva.

La domanda di questo capitolo è: quali varietà complete hanno curvatura costante? La Sezione 10.2 la trasforma in una domanda sui gruppi. Ognuna di queste varietà è il quoziente di una sfera, di $\mathbb{R}^n$ o di $\mathbb{H}^n$ per un gruppo di isometrie. La Sezione 10.3 raccoglie la geometria di questi tre modelli. Le Sezioni 10.4 e 10.5 cercano i gruppi sulle sfere, le Sezioni 10.6 e 10.7 quelli su $\mathbb{R}^n$. Per $\mathbb{H}^n$ non esiste un elenco. La Sezione 10.8 costruisce esempi da poligoni e poliedri, e la Sezione 10.9 calcola le geodetiche chiuse di uno di questi.

## Obiettivi

Dopo questo capitolo potrai:

- scrivere una varietà completa a curvatura costante come quoziente, e decidere quando due quozienti sono isometrici;
- risolvere triangoli nelle tre geometrie con una sola formula;
- escludere gruppi finiti che non possono agire liberamente per isometrie su una sfera;
- decidere quali spazi lenticolari sono isometrici;
- dimostrare che una varietà piatta compatta ha un toro piatto come rivestimento finito;
- elencare le superfici piatte compatte, e trovare il punto del semipiano superiore che corrisponde a un toro piatto;
- verificare che un incollaggio di poligoni o poliedri dà una varietà a curvatura costante;
- calcolare lunghezze di geodetiche chiuse di una superficie iperbolica con interi esatti.

## Prerequisiti

Capitolo 1 di questo libro: i modelli, i quozienti per gruppi e i tori piatti. Capitoli 3 e 5: rigidità delle isometrie, insiemi di punti fissi, campi di Jacobi e isometrie locali a curvatura costante. Capitolo 6: le isometrie locali da varietà complete sono rivestimenti. Capitolo 7: il teorema di Synge, per confronto. Capitolo 8: assi delle isometrie. Da G4: il rivestimento doppio $SU(2) \to SO(3)$. Da G5: rivestimenti, trasformazioni di rivestimento, la classificazione delle superfici e l'omologia delle varietà chiuse.
