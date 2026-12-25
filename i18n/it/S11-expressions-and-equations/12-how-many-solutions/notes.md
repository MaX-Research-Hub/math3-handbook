---
title: Note
source: content/S11-expressions-and-equations/12-how-many-solutions/notes.md
source_hash: "bf9a03b2"
translator: agent
reviewed_by: ""
---

## Storia

Diofanto di Alessandria scrisse la sua *Arithmetica* intorno all'anno 250. Cercava solo soluzioni razionali positive [@oconnor1999b]. Chiamava l'equazione $4 = 4x + 20$ «assurda», perché porta a una risposta che per lui non aveva alcun senso [@oconnor1999b]. Oggi diciamo che questa equazione ha la soluzione $x = -4$. Dipende dai numeri che ammettiamo se un'equazione ha una soluzione oppure no.

::: note {for=history}
Lo sapevi? Per Diofanto $4 = 4x + 20$ non aveva soluzione, mentre per noi ne ha una. L'equazione non è cambiata. È cambiato l'insieme dei numeri. Nell'@exr:how-diophantus studi questa equazione con i numeri interi, con i numeri positivi e con tutti i numeri.
:::

Muhammad ibn Musa al-Khwārizmī lavorò a Baghdad all'inizio del IX secolo, sotto il califfo al-Mamun [@oconnor1999a]. Nel suo libro sull'al-jabr e l'al-muqabala riduce prima di tutto ogni equazione a una di sei forme standard. Una di queste forme è «radici uguali a numeri», che oggi scriviamo come $ax = b$ [@oconnor1999a]. Quindi il piano della @sec:the-form-ax-equals-b, portare un'equazione a una forma standard breve e poi leggere la risposta, ha più di mille anni.

## Dove porta questo capitolo

I tre casi tornano in molti altri contesti. In un volume successivo risolvi due equazioni di primo grado con due incognite contemporaneamente. Ogni equazione è una retta, e due rette si incontrano in un punto, non si incontrano mai oppure sono la stessa retta. Sono di nuovo i tre casi: una soluzione, nessuna soluzione, tutti i punti di una retta. Le equazioni di secondo grado, come $x^2 = 9$, possono avere due soluzioni, una o nessuna. Lì, elevare al quadrato entrambi i membri e dividere per un'espressione con l'incognita diventano passi di tutti i giorni, e le verifiche della @sec:steps-that-change-solutions diventano un'abitudine.

I parametri sono ovunque in matematica e nelle scienze. Una formula come $d = vt$ ha il parametro $v$ quando vuoi sapere quanto dura un viaggio a una velocità fissata. Nella libreria Lean Mathlib [@mathlib2026], fatti come il teorema su $ax = b$ seguono da leggi generali sulla divisione per un numero diverso da $0$.

## Altri libri

Gli *Elementi di algebra* di Eulero [@euler1984], stampati per la prima volta in tedesco nel 1770, risolvono molte equazioni a parole, un passo alla volta. Gelfand e Shen [@gelfand1993] propongono brevi problemi che ti fanno riflettere su ogni passo. Rusczyk [@rusczyk2007] contiene molti problemi più difficili sulle equazioni di primo grado. Wu [@wu2020] scrive per insegnanti e spiega che cosa significa risolvere un'equazione e perché ogni passo di una risoluzione deve avere un motivo.
