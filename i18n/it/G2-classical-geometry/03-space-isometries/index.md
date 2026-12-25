---
title: Isometrie dello spazio
source: content/G2-classical-geometry/03-space-isometries/index.md
source_hash: "870e18b0"
translator: agent
reviewed_by: ""
---

Un dado può appoggiarsi su un tavolo in $24$ modi, uno per ciascuna rotazione che manda il cubo in sé stesso. La sfera di un joystick ruota attorno al proprio centro, e ogni posizione si raggiunge con una singola rotazione attorno a un asse. Una vite entra nel legno con una rotazione e una spinta lungo la stessa retta. Questo capitolo trova tutti i movimenti dello spazio che conservano le distanze, e i gruppi finiti che essi formano. La @fig:isp-opening mostra i cinque solidi i cui gruppi sono il cuore del capitolo.

::: figure fig:isp-opening {fig=g2-isp-opening width=1}
I cinque solidi platonici: il tetraedro $\{3, 3\}$, il cubo $\{4, 3\}$, l'ottaedro $\{3, 4\}$, il dodecaedro $\{5, 3\}$ e l'icosaedro $\{3, 5\}$. Gli spigoli nascosti sono tratteggiati.
:::

Un'isometria dello spazio è un'applicazione $x \mapsto Ax + b$ con $A$ in $O(3)$, ed è un prodotto di al massimo quattro riflessioni rispetto a piani. Il teorema di Eulero dice che ogni rotazione attorno a un punto è una rotazione attorno a un asse, e con esso troviamo tutti i tipi. Esistono rotazioni, traslazioni e moti elicoidali, e riflessioni, glissoriflessioni e rotoriflessioni. Poi ci occupiamo dei solidi platonici. La formula di Eulero $V - E + F = 2$ ne ammette solo cinque, e i loro gruppi di rotazione sono $A_4$, $S_4$ e $A_5$. Un conteggio dei punti fissi sulla sfera mostra che questi tre gruppi, i gruppi ciclici e i gruppi diedrali sono tutti i gruppi finiti di rotazioni. Il capitolo si conclude con un programma che genera i gruppi esattamente.

## Obiettivi

Dopo questo capitolo saprai:

- scrivere ogni isometria dello spazio come prodotto di al massimo quattro riflessioni, e dire di che tipo è;
- trovare l'asse e l'angolo di una matrice di rotazione, e scrivere la matrice di una rotazione con un dato asse e un dato angolo;
- elencare i cinque poliedri regolari con i loro simboli di Schläfli e i loro duali;
- trovare i gruppi di rotazione dei solidi platonici e identificarli con $A_4$, $S_4$ e $A_5$;
- dimostrare che ogni gruppo finito di rotazioni dello spazio è ciclico, diedrale, tetraedrico, ottaedrico o icosaedrico;
- costruire i sottogruppi finiti di $O(3)$ a partire da quelli di $SO(3)$, e calcolare un gruppo dai suoi generatori.

## Prerequisiti

Il Capitolo 2 è il modello per questo capitolo, e usiamo i suoi risultati nel piano, la @prop:ipl-o2 e il @thm:ipl-leonardo. Da A1 ti servono le [[orthogonal-matrix|matrici ortogonali]], il [[cross-product|prodotto vettoriale]], la [[trace|traccia]] e gli [[eigenvalue|autovalori]]. Da A3 ti servono le [[group-action|azioni di gruppo]] con il teorema dell'orbita e dello stabilizzatore, le [[conjugacy-class|classi di coniugio]], i gruppi [[alternating-group|alternati]] e i gruppi [[simple-group|semplici]]. Usiamo la formula di Eulero per i poliedri, che il Capitolo 7 dimostra con le aree sferiche.
