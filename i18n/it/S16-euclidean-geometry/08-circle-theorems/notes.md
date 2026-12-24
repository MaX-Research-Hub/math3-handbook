---
title: Note
source: content/S16-euclidean-geometry/08-circle-theorems/notes.md
source_hash: "40ab9e4a"
translator: agent
reviewed_by: ""
---

## Storia

Il Libro III degli *Elementi* di Euclide è il libro della circonferenza, e gran parte di questo capitolo vi si trova [@heath1908, Volume 2]. La Proposizione 1 trova il centro di una circonferenza data con l'asse di una corda. La Proposizione 3 afferma che una retta passante per il centro divide a metà una corda esattamente quando le è perpendicolare, ed è il @thm:cir-chord-perp. Dalla Proposizione 16 alla 19 si parla della tangente. La retta perpendicolare a un diametro in un suo estremo resta fuori dalla circonferenza, e la tangente è perpendicolare al raggio nel punto di contatto. Euclide non ha una parola generale per una retta che incontra una curva una sola volta. La sua definizione di retta che «tocca» una circonferenza è quella che usiamo noi, e funziona solo per le circonferenze, come mostra il @pit:cir-touch-cross.

La Proposizione 20 è il teorema dell'angolo alla circonferenza: l'angolo al centro è doppio dell'angolo alla circonferenza quando entrambi insistono sullo stesso arco. Euclide traccia il diametro per il vertice, come fa la nostra dimostrazione, e nelle sue figure il centro compare sia dentro sia fuori dall'angolo. Il commento di Heath discute i casi che Euclide omette. La Proposizione 21 dà il @cor:cir-same-arc, la Proposizione 22 dà il @thm:cir-cyclic, la Proposizione 31 dà l'angolo in una semicirconferenza e la Proposizione 32 dà il @thm:cir-tangent-chord. Le Proposizioni 35 e 36 riguardano le corde che si intersecano e la tangente con una secante. Euclide le enuncia con i rettangoli: il rettangolo di lati $PA$ e $PB$ ha la stessa area del rettangolo di lati $PC$ e $PD$. Le dimostra con il teorema di Pitagora e con le aree, non con i triangoli simili, perché la sua teoria delle proporzioni arriva più avanti, nel Libro V.

L'angolo in una semicirconferenza ha la storia più antica. Diogene Laerzio, scrittore del III secolo, cita una fonte più antica, Panfila. Secondo Panfila, Talete di Mileto fu il primo a inscrivere un triangolo rettangolo in una circonferenza, e sacrificò un bue agli dèi per questa scoperta [@heath1908; @oconnor1999ts]. La storia fu scritta circa ottocento anni dopo la morte di Talete, quindi non è una buona testimonianza. In molti paesi, ma non in Italia, il risultato si chiama teorema di Talete.

Il nome potenza di un punto è molto più recente. Jakob Steiner usò la parola *Potenz* per il prodotto $PA \cdot PB$ in un articolo del 1826, e la usò per studiare famiglie di circonferenze [@steiner1826b]. I libri francesi la chiamano ancora *puissance* del punto. Coxeter e Greitzer danno il trattamento moderno [@coxeter1967].

## Dove porta questo capitolo

Il Capitolo 9 usa la @prop:cir-three-points per assegnare a ogni triangolo una circonferenza passante per i suoi tre vertici, e trova una circonferenza tangente ai tre lati, la circonferenza dell'@ex:cir-tangent-lengths. Molte dimostrazioni di quel capitolo usano il @thm:cir-cyclic-converse per mostrare che quattro punti stanno su una circonferenza, nel modo dell'@exr:cir-altitudes. Il Capitolo 11 enuncia l'assioma secondo il quale due circonferenze si incontrano, e con esso costruisce le due tangenti condotte da un punto esterno: per il @cor:cir-semicircle, i punti di contatto stanno sulla circonferenza di diametro $OP$.

Nel Capitolo 12 la circonferenza di centro $(a, b)$ e raggio $r$ ha equazione $(x - a)^2 + (y - b)^2 = r^2$. Il primo membro meno $r^2$, in un punto $P$, è la potenza di $P$, così la @prop:cir-power diventa un fatto su un'equazione di secondo grado e le sue due radici. In trigonometria, il teorema dell'angolo alla circonferenza dà il teorema dei seni: in un triangolo di lati $a$, $b$, $c$ inscritto in una circonferenza di raggio $R$, $a = 2R \sin A$.

## Altri libri

Kiselev [@kiselev2006] tratta corde, tangenti e angoli alla circonferenza in un capitolo breve e accurato, con molti problemi di costruzione. Hadamard [@hadamard2008] dimostra gli stessi teoremi e aggiunge una lunga serie di esercizi difficili sulle circonferenze, con la potenza di un punto e l'asse radicale. Jacobs [@jacobs2003] dedica due capitoli alle circonferenze e propone molti problemi numerici. Coxeter e Greitzer [@coxeter1967] partono dalla potenza di un punto e passano all'asse radicale e all'inversione. Rusczyk [@rusczyk2006] ha un lungo capitolo sulle circonferenze con problemi di gara, e la sua sezione sulla potenza di un punto è un buon passo successivo dopo l'@exr:cir-power-line.
