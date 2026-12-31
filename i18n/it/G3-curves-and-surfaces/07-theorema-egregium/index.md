---
title: "Il Theorema Egregium"
source: content/G3-curves-and-surfaces/07-theorema-egregium/index.md
source_hash: "ed1fd591"
translator: agent
reviewed_by: ""
---

Un foglio di carta si può arrotolare in un cilindro o in un cono senza allungarlo né strapparlo, ma non si può avvolgere attorno a una sfera. Le curvature principali cambiano quando il foglio si piega: il foglio piatto ha $k_1 = k_2 = 0$, e il cilindro di raggio $r$ ha $k_1 = 0$ e $k_2 = -1/r$. Il loro prodotto non cambia. Gauss dimostrò nel 1827 che questa è una legge generale. La curvatura gaussiana dipende solo dalla prima forma fondamentale, quindi una piega che conserva tutte le lunghezze conserva $K$. Chiamò questo risultato un teorema eccellente, il Theorema Egregium. La @fig:egr-opening mostra il foglio in tre forme con $K = 0$.

::: figure fig:egr-opening {fig=g3-egr-opening width=1.0}
Un rettangolo di carta (a sinistra) arrotolato in un pezzo di cilindro (al centro) e in un pezzo di cono (a destra) senza allungarlo. Le stesse linee della griglia sono disegnate su tutti e tre. Le curvature principali cambiano, ma $K = 0$ in tutti i punti di tutti e tre.
:::

La dimostrazione esamina le derivate del triedro $\mathbf{x}_u$, $\mathbf{x}_v$, $\mathbf{N}$ di una carta. Le loro parti tangenti sono date dai simboli di Christoffel, che dipendono solo da $E$, $F$, $G$. Le derivate terze miste di $\mathbf{x}$ devono coincidere, e questo dà tre equazioni tra le due forme fondamentali: l'equazione di Gauss e le due equazioni di Codazzi-Mainardi. L'equazione di Gauss esprime $K$ con i simboli di Christoffel. Il capitolo dimostra poi la formula di Brioschi, che scrive $K$ con $E$, $F$, $G$ e le loro derivate e nient'altro. Le equazioni di Gauss e di Codazzi-Mainardi sono anche le uniche condizioni: per il teorema di Bonnet, sei funzioni che le soddisfano sono le due forme di una superficie, uniche a meno di un moto rigido. Questo è l'analogo per le superfici del teorema fondamentale delle curve del Capitolo 1.

## Obiettivi

Dopo questo capitolo saprai:

- scrivere le derivate di $\mathbf{x}_u$, $\mathbf{x}_v$ e $\mathbf{N}$ nel triedro di una carta, e calcolare i simboli di Christoffel da $E$, $F$, $G$;
- ricavare l'equazione di Gauss e le equazioni di Codazzi-Mainardi dall'uguaglianza delle derivate miste;
- dimostrare il Theorema Egregium, e calcolare $K$ da $E$, $F$, $G$ con la formula di Brioschi e con le sue forme per coordinate ortogonali e per coordinate isoterme;
- dimostrare che nessuna applicazione di un pezzo di sfera nel piano conserva le lunghezze, e dare due superfici con lo stesso $K$ nei punti corrispondenti che non sono isometriche;
- enunciare il teorema di Bonnet e dimostrare che le due forme determinano una superficie a meno di un moto rigido;
- classificare le quantità dei Capitoli da 3 a 6 in intrinseche ed estrinseche, e lavorare con una superficie data solo da $E$, $F$, $G$.

## Che cosa ti serve

Ti servono la prima forma fondamentale e le isometrie locali (@def:ffm-first-fundamental-form, @thm:ffm-isometry-criterion) e le coordinate isoterme (@def:ffm-isothermal) del Capitolo 4. Ti servono le equazioni di Weingarten (@thm:gmap-weingarten) del Capitolo 5, e la curvatura gaussiana con la sua formula in una carta (@def:gcv-gauss-curvature, @thm:gcv-formulas) del Capitolo 6. La dimostrazione di unicità segue la dimostrazione del @thm:scv-fundamental e usa il @thm:scv-linear-ode. Da N2 ti servono le [[mixed-partial-derivative|derivate parziali miste]] e il teorema di Schwarz (@thm:schwarz), il [[laplacian|laplaciano]] e gli insiemi [[path-connected|connessi per archi]]. Da A1 ti serve il [[determinant|determinante]] di una matrice $3 \times 3$ e le [[orthogonal-matrix|matrici ortogonali]].
