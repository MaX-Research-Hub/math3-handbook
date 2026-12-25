---
title: Note
source: content/N1-calculus/07-derivative/notes.md
source_hash: "d0328e00"
translator: agent
reviewed_by: ""
---

## Storia

Isaac Newton pose le basi dell'analisi negli anni Sessanta del Seicento, mentre l'università di Cambridge era chiusa per la peste. Pensava una quantità come qualcosa che scorre nel tempo, e chiamò flussione il suo tasso di variazione. Il suo trattato sul metodo delle flussioni fu scritto nel 1671 ma uscì solo nel 1736 [@oconnor2000n]. Gottfried Wilhelm Leibniz sviluppò la sua analisi a Parigi tra il 1672 e il 1676. Il suo primo articolo sull'argomento apparve nel 1684 sulla rivista *Acta Eruditorum*, con la notazione $d$ e le regole per potenze, prodotti e quozienti, ma senza dimostrazioni [@oconnor1998l]. In seguito i due e i loro seguaci si disputarono a lungo la priorità. La notazione di Leibniz si impose sul continente, e $\frac{dy}{dx}$ è ancora in uso.

Sia Newton sia Leibniz lavorarono con quantità «infinitesime» ma non nulle, e i critici dell'analisi chiedevano che cosa fosse una quantità del genere. La risposta di questo capitolo, un limite di rapporti incrementali, arrivò con il lavoro di Cauchy negli anni Venti dell'Ottocento. Hairer e Wanner [@hairer2008] seguono questa storia, con i calcoli originali.

Per lungo tempo i matematici credettero che una funzione continua avesse una derivata nella maggior parte dei punti. Nel 1872 Weierstrass diede una funzione continua priva di derivata in ogni punto [@oconnor1998w]. Nel 1899 Baire dimostrò nella sua tesi che il limite di una successione di funzioni continue è continuo nei punti di un insieme denso [@baire1899]. Una derivata è un limite di questo tipo, e da qui viene l'@exr:der-baire.

## Dove porta questo capitolo

Il Capitolo 8 dimostra il teorema del valor medio e ricava le conseguenze del segno di $f'$: dove è positivo, $f$ cresce. Il Capitolo 9 aggiunge le derivate superiori alla retta tangente e ottiene i polinomi di Taylor, con stime per l'errore. Il Capitolo 11 mostra che la derivazione è l'operazione inversa dell'integrazione. Il Capitolo 13 usa la retta tangente per risolvere equazioni col metodo di Newton, e tratta gli errori di arrotondamento dell'@exr:der-quotient-compute. Il Capitolo 16 dimostra che $\exp' = \exp$, $\sin' = \cos$ e $\cos' = -\sin$, e poi il @thm:inverse-derivative dà le derivate di $\ln$, $\arcsin$ e $\arctan$. Per funzioni di più variabili, la derivata in un punto è l'applicazione lineare della @prop:linear-approximation, e la regola della catena diventa un prodotto di matrici.

## Altri libri

Spivak [@spivak2008, Capitoli 9 e 10] sviluppa la derivata e le sue regole con molti esercizi, e tratta la derivata di una funzione inversa nel Capitolo 12. Abbott [@abbott2015, Capitolo 5] parte dalla domanda «le derivate sono continue?» e costruisce una funzione continua priva di derivata in ogni punto. Rudin [@rudin1976, Capitolo 5] dà le definizioni e le regole in poche pagine, con la regola della catena dimostrata come nella @sec:der-rules.
