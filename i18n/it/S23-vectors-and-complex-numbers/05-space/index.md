---
title: Vettori nello spazio
source: content/S23-vectors-and-complex-numbers/05-space/index.md
source_hash: "ea99ebfd"
translator: agent
reviewed_by: ""
---

Una stanza è profonda 3 m, larga 6 m e alta 2 m. Per una festa, un filo di luci va da un angolo del pavimento all'angolo opposto del soffitto, come nella @fig:space-opening. Quanto deve essere lungo il filo? Che angolo forma con il pavimento? Su una pianta del pavimento, il filo segue la diagonale di un rettangolo. Ma sale anche di 2 m, e la pianta non lo mostra.

::: figure fig:space-opening {fig=s23-space-opening width=0.6}
Una stanza profonda 3 m, larga 6 m e alta 2 m, con un filo di luci dall'angolo $P$ del pavimento all'angolo opposto $Q$ del soffitto.
:::

Per descrivere la stanza servono tre numeri per ogni punto: quanto avanti, quanto di lato e quanto in alto. Quindi i vettori nello spazio hanno tre componenti. Tutto il resto resta come nel piano: somme, multipli, moduli e prodotti scalari funzionano con un termine in più. Il filo di luci è lungo $\sqrt{3^2 + 6^2 + 2^2} = 7$ m, e la @sec:three-axes mostra il perché.

Alcune cose sono nuove nello spazio. Due rette possono non incontrarsi senza essere parallele, e un'equazione $n_1 x + n_2 y + n_3 z = c$ descrive un piano, non una retta. Questo capitolo tratta punti, lunghezze, angoli, rette e piani nello spazio.

## Obiettivi

Dopo questo capitolo saprai:

1. dare le coordinate di punti nello spazio e rappresentare un punto come vertice di una scatola;
2. calcolare il modulo di un vettore, la distanza tra due punti e l'angolo tra due vettori nello spazio;
3. scrivere l'equazione vettoriale di una retta nello spazio e stabilire se due rette si incontrano, sono parallele o sono sghembe;
4. scrivere l'equazione di un piano con un vettore normale e trovare il punto d'incontro tra una retta e un piano;
5. calcolare la distanza da un punto a un piano.

## Che cosa ti serve

Ti serve tutto il Capitolo 4: l'equazione vettoriale di una retta, i vettori normali e la formula della distanza. Dai Capitoli 2 e 3 ti servono le componenti, i vettori posizione e il prodotto scalare nel piano. Dalla geometria ti servono il teorema di Pitagora e l'idea di una retta perpendicolare a un piano.

::: note {for=teachers}
Gli studenti fanno fatica a vedere i punti nello spazio su una pagina piatta. Una scatola disegnata attorno al punto, come nella @fig:space-box, aiuta più di un disegno dei tre assi. Un angolo dell'aula dà tre assi già pronti: la classe può misurare le posizioni di oggetti nella stanza. L'errore più comune è portare nello spazio i fatti del piano senza controllarli. Due rette che non si incontrano non sono per forza parallele (@pit:space-not-parallel). Un'equazione del primo grado è un piano, non una retta (@pit:space-equation-is-plane). Le dimostrazioni ripetono quelle dei Capitoli 3 e 4 con un termine in più, quindi sono un buon ripasso. Il prodotto vettoriale, che dà subito un vettore normale, è rimandato ad A1, *Algebra lineare*; qui un vettore normale si trova risolvendo due equazioni.
:::
