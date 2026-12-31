---
title: Dove andare ora
source: content/F6-category-theory/99-back/02-f6-where-next.md
source_hash: "2f391f59"
translator: agent
reviewed_by: ""
---

Ora puoi vedere una categoria, un funtore e una trasformazione naturale in algebra, topologia e teoria dell'ordine, e puoi verificare gli assiomi su un piccolo esempio. Puoi dimostrare che un funtore è un'equivalenza, e puoi usare il lemma di Yoneda per dimostrare che una proprietà universale determina un oggetto a meno di un unico isomorfismo. Puoi calcolare limiti, colimiti e aggiunti, e conosci i teoremi del funtore aggiunto di Freyd, che danno i gruppi liberi e la compattificazione di Stone-Čech senza una costruzione. Hai incontrato le monadi e le loro algebre, le categorie abeliane con i lemmi dei cinque e del serpente, le categorie monoidali e cartesiane chiuse, le estensioni di Kan e i fasci su uno spazio topologico. Puoi leggere le definizioni della teoria delle categorie in Mathlib. Queste competenze aprono diverse strade.

## A10 Algebra omologica

Il Capitolo 9 ha dimostrato il lemma dei cinque e il lemma del serpente in una categoria abeliana e ha verificato l'esattezza a sinistra e a destra dei funtori. A10 misura quanto una successione esatta smette di essere esatta quando si applica un funtore. Costruisce risoluzioni proiettive e iniettive, i funtori derivati Ext e Tor, la coomologia dei gruppi, le successioni spettrali e la categoria derivata. Il suo traguardo è la successione spettrale di Grothendieck per un composto di funtori derivati. Richiede A6 Moduli oltre a questo libro.

## G13 Teoria degli schemi

Il Capitolo 12 ha definito i fasci su uno spazio topologico, le loro spighe e la fascificazione di un prefascio. G13 parte dai fasci di anelli. Costruisce lo spettro di un anello come spazio localmente anellato e incolla gli spettri in schemi. La dualità tra anelli commutativi e schemi affini è un'equivalenza di categorie nel senso del Capitolo 3. I prodotti fibrati di schemi sono i limiti del Capitolo 5, e il funtore dei punti di uno schema è un'applicazione del lemma di Yoneda del Capitolo 4. Richiede G7 oltre a questo libro.

## F10 Teoria dei topos

I prefasci su una categoria piccola e i fasci su uno spazio formano categorie cartesiane chiuse, come il Capitolo 10 ha mostrato per i prefasci. F10 studia le categorie di fasci su un sito, dette topos, che si comportano come un universo di insiemi variabili. Ogni topos ha una logica interna, e la teoria dei fasci in geometria e il forcing in teoria degli insiemi si rivelano un'unica costruzione. Il suo traguardo è il topos classificante di una teoria geometrica. Richiede F2 Logica oltre a questo libro.

## F14 Categorie monoidali

Il Capitolo 10 ha dato le definizioni di categorie monoidali e il teorema di coerenza. F14 le sviluppa: categorie monoidali intrecciate e simmetriche, duali e categorie rigide, e i diagrammi di stringhe, che permettono di calcolare con esse disegnando. Il suo traguardo è la ricostruzione di Tannaka: un gruppo finito si recupera dalla sua categoria di rappresentazioni con il funtore dimenticante. Richiede A8 Rappresentazioni di gruppi finiti oltre a questo libro.

## F15 Storia della matematica moderna

Le note di ogni capitolo hanno raccontato la storia delle rispettive idee, da Eilenberg e Mac Lane nel 1945 attraverso Kan, Grothendieck e Freyd fino alle biblioteche di Lean. F15 studia come strutture, categorie e computer sono giunti al centro della matematica nel ventesimo secolo, con i metodi della ricerca storica: archivi, lettere, interviste e dati sulle pubblicazioni. Richiede F12 Storia della matematica e F5 Calcolabilità oltre a questo libro.

## In parallelo con questo libro

A6 Moduli è un altro libro del terzo anno. Il prodotto tensoriale di moduli è aggiunto sinistro di Hom, l'aggiunzione della sezione di collegamento del Capitolo 6, e i suoi moduli proiettivi e iniettivi sono gli oggetti proiettivi e iniettivi del Capitolo 9. Anche F7 Teoria dei tipi è un libro del terzo anno. Le categorie cartesiane chiuse del Capitolo 10 sono i modelli del suo $\lambda$-calcolo con tipi semplici, e il Capitolo 13 mostra come Lean, la cui logica F7 spiega, scriva le definizioni di questo libro. Per approfondire la teoria delle categorie al livello di questo libro, le note di ogni capitolo indicano altri libri, tra cui quelli di Mac Lane, Riehl e Leinster.
