---
title: Vettori
source: content/A1-linear-algebra/01-vectors/index.md
source_hash: "c9f4894f"
translator: agent
reviewed_by: ""
---

::: figure fig:vectors-opening {fig=a1-vectors-opening width=0.85}
Un vettore, due punti di vista. La freccia dice «3 a est e 2 a nord», e la colonna a destra contiene gli stessi due numeri. Le frecce grigie hanno la stessa lunghezza e la stessa direzione, quindi sono lo stesso vettore disegnato a partire da altri punti.
:::

Un robot su una griglia può compiere due tipi di spostamenti. Lo spostamento $\mathbf{u}$ lo porta 2 quadretti a est e 1 a nord; lo spostamento $\mathbf{v}$ lo porta 1 quadretto a est e 3 a nord. Può anche compiere uno spostamento all'indietro, oppure solo una frazione. Il robot riesce ad arrivare dall'origine al punto $(8, 9)$? Quali punti può raggiungere con spostamenti interi, e quali con frazioni di spostamenti? La domanda richiede due idee insieme: una freccia che puoi disegnare, e una lista di numeri con cui puoi calcolare. Un vettore è tutte e due le cose.

Questo capitolo costruisce i due punti di vista uno accanto all'altro. Nel piano e nello spazio puoi disegnare ogni idea prima di dimostrarla. La somma di due frecce è la diagonale di un parallelogramma. Il prodotto scalare è una lunghezza moltiplicata per un'ombra. Un piano è determinato da una freccia che gli è perpendicolare. L'algebra poi lavora con un numero qualsiasi di componenti, dove i disegni non arrivano più, ed è lì che l'algebra lineare fa la maggior parte del suo lavoro. La @sec:linear-combinations risponde alla domanda sul robot.

## Obiettivi

Dopo questo capitolo saprai:

- calcolare somme, multipli, combinazioni lineari, prodotti scalari, lunghezze, angoli e prodotti vettoriali tra vettori;
- stabilire se un vettore appartiene al sottospazio generato da altri vettori in $\mathbb{R}^2$ e $\mathbb{R}^3$, e descrivere il sottospazio generato come una retta, un piano o tutto lo spazio;
- dimostrare la disuguaglianza di Cauchy-Schwarz e la disuguaglianza triangolare, e spiegarle con un disegno;
- scrivere le equazioni di rette e piani, e calcolare la distanza da un punto a un piano;
- spiegare quali fatti sui vettori valgono in $\mathbb{R}^n$ per ogni $n$ e quali valgono solo in $\mathbb{R}^3$.

## Prerequisiti

Ti servono le coordinate nel piano e l'algebra che si studia a scuola, il teorema di Pitagora, il teorema del coseno per un triangolo e la risoluzione di due [[linear-equation>|equazioni lineari]] in due incognite. Dal volume sulle dimostrazioni questo capitolo usa il linguaggio degli [[set>|insiemi]], come $\{\, x \mid \dots \,\}$, e un vettore con $n$ componenti viene letto una volta come una [[function>|funzione]] su $\{1, \dots, n\}$.
