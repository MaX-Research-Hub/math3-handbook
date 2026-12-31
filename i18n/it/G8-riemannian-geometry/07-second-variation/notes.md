---
title: Note
source: content/G8-riemannian-geometry/07-second-variation/notes.md
source_hash: "aaa9a170"
translator: agent
reviewed_by: ""
---

## Storia

Bonnet studiò le geodetiche minime su superfici di curvatura positiva nel 1855. Synge calcolò la variazione seconda della lunghezza in ogni dimensione [@synge1926]. Nel 1935 lui e Myers pubblicarono il limite per la lunghezza di una geodetica minima, nello stesso volume di una rivista, e Myers aggiunse che il gruppo fondamentale è finito [@myers1935]. La versione con la curvatura di Ricci sta in [@myers1941]. Le esposizioni [@ziller2014] e [@petersen2003] raccontano questa storia e differiscono su ciò che sta nell'articolo di Bonnet.

Synge usò geodetiche chiuse in [@synge1936]. Weinstein trovò i punti fissi dell'@exr:svar-weinstein [@weinstein1968]. Frankel chiamò il suo teorema una continuazione del metodo di Synge [@frankel1961]. Morse trovò la relazione tra l'indice e i punti coniugati, e [@milnor1963, Sezione 15] dà il suo teorema. Il caso di uguaglianza nel limite per il diametro è dovuto a Cheng [@cheng1975]. Per le poche varietà compatte note con curvatura sezionale positiva vedi [@ziller2014].

## Dove porta

Il Capitolo 9 confronta le forme indice per due limiti della curvatura. Usa anche il dominio di taglio e il lemma di Klingenberg per limitare dal basso il raggio di iniettività. Il Capitolo 12 ritorna a $\operatorname{Ric} > 0$ e $\operatorname{Ric} \ge 0$ con le forme differenziali. Il volume pianificato G9 contiene la teoria di Morse. Il volume pianificato G11 contiene la periodicità di Bott, che si può dimostrare con questo indice. Il volume pianificato G41 contiene il teorema di Cheng.

Il caso delle superfici è nel Capitolo 12 di G3. I rivestimenti sono nel Capitolo 4 di G5, e l'elenco delle superfici è nel Capitolo 5.

## Altri libri

[@docarmo1992] contiene i teoremi di Bonnet, Myers, Synge e Weinstein nel Capitolo 9 e il luogo di taglio nel Capitolo 13. [@milnor1963, Sezioni da 13 a 19] dimostra il teorema dell'indice e il teorema di Myers per lo studio dei cammini. [@lee2018, Capitoli 10 e 12] e [@cheegerebin1975, Capitoli 1 e 5] trattano gli stessi argomenti.

Mathlib non contiene ancora la variazione seconda, il luogo di taglio o il teorema di Bonnet-Myers [@mathlib2026].
