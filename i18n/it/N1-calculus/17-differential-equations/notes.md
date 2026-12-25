---
title: Note
source: content/N1-calculus/17-differential-equations/notes.md
source_hash: "bce13f5b"
translator: agent
reviewed_by: ""
---

## Storia

Newton e Leibniz risolsero equazioni differenziali fin dagli inizi dell'analisi, spesso con le serie. Eulero risolse le equazioni lineari con un fattore integrante e descrisse il metodo della @sec:ode-euler nelle sue *Institutiones calculi integralis* del 1768-1770 [@oconnor1998e]. Per molto tempo risolvere significò trovare una formula. Cauchy cambiò il punto di vista nelle sue lezioni degli anni Venti dell'Ottocento: dimostrò che le poligonali di Eulero convergono a una soluzione, cioè diede una dimostrazione di esistenza senza formula. Lipschitz trovò nel 1868 la condizione della @def:lipschitz, sotto la quale questa dimostrazione funziona.

Émile Picard pubblicò il metodo delle approssimazioni successive in un lungo articolo del 1890 sulle equazioni alle derivate parziali [@picard1890]. Ernst Lindelöf applicò il metodo alle equazioni del primo ordine nel 1894 e ampliò l'intervallo su cui le iterate convergono [@lindelof1894]. Nello stesso anno dell'articolo di Picard, Giuseppe Peano dimostrò che la continuità di $f$ basta perché esista una soluzione [@peano1890], e diede un'equazione con molte soluzioni. Thomas Grönwall dimostrò la sua disuguaglianza nel 1919, in un articolo sulla dipendenza delle soluzioni da un parametro [@gronwall1919].

Pierre-François Verhulst propose l'equazione logistica nel 1838, in una breve nota sulla crescita della popolazione di Francia, Belgio e altri paesi [@verhulst1838]. Karl Heun pubblicò il suo metodo nel 1900, e Carl Runge e Wilhelm Kutta trovarono i metodi di ordine superiore dell'@exr:ode-heun-order più o meno nello stesso periodo.

## Dove porta questo capitolo

Il volume sull'analisi in più variabili tratta i sistemi $\mathbf y' = \mathbf f(x, \mathbf y)$, dove la stessa dimostrazione del @thm:picard-lindelof funziona con vettori al posto di numeri. Le linee di flusso di un campo vettoriale sono le soluzioni di un simile sistema. L'algebra lineare del Capitolo 9 di A1 risolve i sistemi lineari $\mathbf x' = A\mathbf x$ con autovettori. Un volume successivo sulle equazioni differenziali ordinarie studia le soluzioni massimali, la stabilità, il piano di fase e i problemi al contorno. Un volume sull'analisi numerica studia i metodi di Runge e Kutta e le equazioni rigide del @pit:ode-euler-unstable. La libreria Lean di Mathlib dimostra il teorema di Picard e Lindelöf e l'unicità tramite la disuguaglianza di Grönwall.

## Altri libri

- Teschl, *Ordinary Differential Equations and Dynamical Systems* [@teschl2012]. Il Capitolo 2 dimostra il teorema di Picard e Lindelöf e il teorema di Peano, e il libro prosegue con la teoria qualitativa. Una versione gratuita è disponibile sulla pagina web dell'autore.
- Hairer, Nørsett e Wanner, *Solving Ordinary Differential Equations I* [@hairer1993]. Il Capitolo I presenta la teoria classica con la sua storia, da Newton ed Eulero a Picard e Peano. Il Capitolo II tratta i metodi di Runge e Kutta, che migliorano il metodo di Heun.
