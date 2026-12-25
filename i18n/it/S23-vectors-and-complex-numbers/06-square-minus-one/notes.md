---
title: Note
source: content/S23-vectors-and-complex-numbers/06-square-minus-one/notes.md
source_hash: "54adac33"
translator: agent
reviewed_by: ""
---

## Storia

La storia della cubica nella Sezione 1 segue le biografie MacTutor [@oconnor2005; @oconnor1998]. L'*Ars Magna* di Cardano del 1545 contiene già un calcolo con radici quadrate di numeri negativi. Cardano chiese due numeri la cui somma fosse 10 e il cui prodotto fosse 40. Trovò $5 + \sqrt{-15}$ e $5 - \sqrt{-15}$ e li moltiplicò ottenendo $25 - (-15) = 40$. Scrisse che il risultato era tanto sottile quanto inutile [@oconnor1998].

Rafael Bombelli nacque a Bologna nel 1526. Lavorò come ingegnere e per molti anni lavorò alla bonifica delle paludi della Val di Chiana, nell'Italia centrale [@oconnor2000d]. Durante un'interruzione di quel lavoro scrisse la sua *Algebra*: voleva un libro chiaro, che potesse seguire anche chi aveva poca preparazione matematica. In seguito conobbe l'*Arithmetica* di Diofanto, e 143 dei 272 problemi del Libro III dell'*Algebra* vengono da lì. I primi tre libri dell'*Algebra* apparvero nel 1572, l'anno in cui Bombelli probabilmente morì [@oconnor2000d].

Per due secoli dopo Bombelli, molti matematici usarono i numeri complessi nei calcoli senza fidarsene. La lettera $i$ per $\sqrt{-1}$ risale a Leonhard Euler (Eulero) [@nahin2010]. Le Note del Capitolo 7 raccontano come i numeri complessi abbiano ottenuto una rappresentazione grafica.

## Dove porta questo capitolo

Il Capitolo 7 rappresenta ogni numero complesso $a + bi$ come il punto $(a, b)$ di un piano. Il numero reale $z\overline{z} = a^2 + b^2$ della @prop:cx-conj-rules diventa il quadrato della distanza da 0 a $z$, e il coniugato diventa una riflessione. Il Capitolo 8 mostra che la moltiplicazione ruota e dilata il piano. Il Capitolo 9 calcola potenze come $(1 + i)^8$ con la formula di De Moivre, e il Capitolo 10 risolve $z^n = 1$. Il Capitolo 11 enuncia che ogni equazione polinomiale ha una soluzione complessa, quindi dopo $\mathbb{C}$ non servono altri numeri.

Nella libreria Lean di questo libro, un numero complesso è una coppia di numeri reali con una parte reale e una parte immaginaria, come nell'@rem:cx-pairs, e $i$ è il numero `Complex.I`.

## Altri libri

Nahin [@nahin2010, Capitolo 1] racconta con più dettagli la storia della cubica e di Bombelli. Stillwell [@stillwell2010, Capitolo 14] colloca i primi usi dei numeri complessi nella storia dell'algebra. Needham [@needham2023, Capitolo 1] inizia con la stessa storia e passa subito alle immagini. Andreescu e Andrica [@andreescu2005, Capitolo 1] hanno molti problemi sulla forma algebrica, a livello di gare di matematica. Rusczyk [@rusczyk2009] offre altri esercizi sull'aritmetica dei numeri complessi e con le equazioni di secondo grado.
