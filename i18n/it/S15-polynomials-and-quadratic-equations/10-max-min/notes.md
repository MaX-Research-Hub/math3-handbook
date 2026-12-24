---
title: Note
source: content/S15-polynomials-and-quadratic-equations/10-max-min/notes.md
source_hash: "a1d872e2"
translator: agent
reviewed_by: ""
---

## Storia

Il problema di massimo più antico di questo capitolo si trova negli *Elementi* di Euclide, scritti intorno al 300 a.C. Nel libro VI, proposizione 27, Euclide confronta le figure che si possono costruire su una parte di un segmento. Il quadrato costruito sulla metà del segmento è il rettangolo più grande di questo tipo [@joyce1996vi27]. Detto a modo nostro: tra tutti i prodotti $x(s - x)$, il prodotto $\frac{s}{2} \cdot \frac{s}{2}$ è il più grande. L'@exr:mm-euclid lo dimostra con i metodi di questo capitolo. Euclide non aveva né lettere per i numeri né grafici. Confrontava le aree delle figure.

Pierre de Fermat, avvocato in Francia, si trasferì a Bordeaux nella seconda metà degli anni Venti del Seicento, e lì fece un lavoro importante sui massimi e i minimi. In seguito il suo testo *Metodo per determinare massimi e minimi e tangenti alle linee curve* giunse ai matematici di Parigi. Cartesio attaccò il metodo e chiese a Desargues di fare da arbitro. Risultò che aveva ragione Fermat, e Cartesio lo riconobbe [@oconnor2002f]. L'idea di Fermat funziona per molte funzioni, non solo per quelle quadratiche. È un primo passo verso la derivata dell'analisi.

## Dove porta

Il vertice di una parabola è il punto in cui il grafico è, per un istante, orizzontale. L'analisi (volume N1) rende precisa questa idea con la derivata: in un valore massimo o minimo interno a un intervallo, la derivata è 0. Per $ax^2 + bx + c$ la derivata è $2ax + b$, ed è 0 per $x = -\frac{b}{2a}$. Questo è il nostro vertice.

La disuguaglianza della @prop:mm-mean è un caso particolare di una disuguaglianza generale tra la media e la radice di un prodotto, per un numero qualsiasi di numeri positivi. Anche la disuguaglianza dell'@exr:mm-cauchy ha una forma generale, per un numero qualsiasi di coppie. Il Capitolo 12 usa di nuovo il discriminante: una retta e una parabola si incontrano in due punti, in un punto, oppure in nessun punto.

## Altri libri

Gelfand e Shen [@gelfand1993] trovano il valore minimo di una funzione quadratica con il completamento del quadrato e lo usano in diversi problemi. Rusczyk [@rusczyk2007] tratta i massimi e i minimi delle funzioni quadratiche insieme alla disuguaglianza della @prop:mm-mean. Jacobs [@jacobs1979] propone problemi su recinzioni, oggetti lanciati e prezzi. Il libro giapponese per la terza media [@kodaira1992b] studia la funzione $y = ax^2$ e la variazione dei suoi valori.
