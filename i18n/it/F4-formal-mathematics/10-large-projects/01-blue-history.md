---
title: Le prime grandi dimostrazioni
source: content/F4-formal-mathematics/10-large-projects/01-blue-history.md
source_hash: "f8ebf492"
translator: agent
reviewed_by: ""
---

L'idea che una macchina possa verificare un intero libro di matematica è più antica della maggior parte degli assistenti di dimostrazione di oggi. Questa sezione racconta come nacquero le prime grandi dimostrazioni formali e che cosa insegnò ciascuna di esse. La @fig:blue-timeline le colloca su un unico asse.

## Automath e i Grundlagen

Nel 1967 Nicolaas de Bruijn avviò il linguaggio Automath a Eindhoven [@debruijn1970]. In Automath una dimostrazione è un termine e un enunciato è il suo tipo: è l'idea delle proposizioni come tipi che il Capitolo 2 espone. Un computer controlla ogni riga. De Bruijn voleva mostrare che tutta la matematica può essere scritta in questo modo, quindi il suo gruppo aveva bisogno di un libro vero per provarlo. Bert van Benthem Jutting prese i *Grundlagen der Analysis* di Landau [@landau1930], che costruisce i numeri naturali, le frazioni, i numeri reali e i numeri complessi a partire dagli assiomi di Peano. Entro la sua tesi del 1977 aveva scritto l'intero libro in Automath, e il computer lo accettò [@vanbenthemjutting1977]. Il testo formale era molto più lungo del libro, ma nessun passaggio fu lasciato al lettore. Il rapporto tra la lunghezza di un testo formale e la lunghezza dello stesso testo su carta è ancora oggi una misura comune del costo di una formalizzazione.

## Il teorema dei quattro colori

Nel 1976 Appel e Haken dimostrarono che ogni carta geografica nel piano può essere colorata con quattro colori, in modo che i paesi con un confine comune ricevano colori diversi [@appel1977]. Un computer verificò più di mille casi della loro dimostrazione, e nessun essere umano poteva verificarli tutti. Robertson, Sanders, Seymour e Thomas diedero una dimostrazione più breve nel 1997, sempre con un computer [@robertson1997]. Nel 2005 Georges Gonthier e Benjamin Werner verificarono l'intera dimostrazione nell'assistente di dimostrazione Coq, la matematica e i programmi per i casi insieme [@gonthier2008]. Nella dimostrazione non restava più nessuna parte da accettare sulla fiducia. Gonthier sostituì la topologia del piano con un modello combinatorio delle carte e creò per questo lavoro il linguaggio di dimostrazione SSReflect.

## Il teorema dell'ordine dispari

Nel 1963 Feit e Thompson dimostrarono che ogni gruppo finito di ordine dispari è risolubile, in un articolo di 255 pagine [@feitthompson1963]. Nel 2006 un gruppo di quindici persone, guidato da Gonthier, iniziò a verificarla in Coq e nel settembre 2012 terminarono [@gonthier2013]. I loro file avevano più di 150 000 righe. La maggior parte del lavoro andò nelle librerie: gruppi finiti, algebra lineare, teoria dei caratteri, teoria di Galois. La dimostrazione di Feit e Thompson poggia su di esse. Questa è la prima lezione dei grandi progetti: una grande dimostrazione richiede una grande libreria, e la libreria vale più del singolo teorema.

## La congettura di Kepler

Nel 1611 Kepler affermò che nessun impacchettamento di sfere uguali nello spazio è più denso della pila di arance di un fruttivendolo. Nel 1998 Thomas Hales e Samuel Ferguson annunciarono una dimostrazione. Usava lunghi calcoli: molti programmi lineari e una ricerca in un grande elenco di grafi planari. I revisori lavorarono per quattro anni. Dichiararono di essere sicuri al 99 per cento, ma non poterono verificare tutti i calcoli. Così nel gennaio 2003 Hales avviò il progetto Flyspeck, per verificare formalmente l'intera dimostrazione. Il progetto terminò il 10 agosto 2014. Usava due sistemi: HOL Light per la maggior parte della dimostrazione e Isabelle per l'elenco dei grafi planari [@hales2017]. L'articolo ha 22 autori di diversi paesi e il lavoro corresse molti piccoli errori della dimostrazione su carta. Questa è la seconda lezione: una grande dimostrazione richiede molte persone, e queste hanno bisogno di un piano per condividere il lavoro.

::: figure fig:blue-timeline {fig=f4-blue-timeline width=1.0}
Le grandi dimostrazioni formali di questa sezione e di questo capitolo su un asse temporale, con il sistema che le ha verificate. Una barra mostra gli anni di lavoro, dove sono noti, e un punto mostra la fine. Il progetto FLT della Sezione 10.5 è ancora in corso, quindi la sua barra non ha fine.
:::

## Da Coq e HOL a Lean

I progetti di questa sezione nacquero da piccoli gruppi di esperti in un singolo sistema. I progetti delle sezioni successive nacquero da una comunità ampia e aperta: gli utenti di Lean e Mathlib, molti dei quali matematici che hanno imparato Lean da adulti. Avevano bisogno di un modo per dividere una dimostrazione in piccole parti che un principiante possa affrontare. La Sezione 10.2 spiega questo metodo.

::: check chk:blue-history
1. Che cosa verificò van Benthem Jutting in Automath e in quale anno terminò?
2. Perché Flyspeck aveva bisogno di due sistemi?
3. Esponi con parole tue le due lezioni di questa sezione.
:::
