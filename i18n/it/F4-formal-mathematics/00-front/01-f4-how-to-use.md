---
title: Come usare questo libro
source: content/F4-formal-mathematics/00-front/01-f4-how-to-use.md
source_hash: "1640d0b2"
translator: agent
reviewed_by: ""
---

In A1 si dimostra che un'applicazione lineare da uno spazio di dimensione 5 su uno spazio di dimensione 3 ha nucleo di dimensione 2. La dimostrazione occupa mezzo foglio e l'hai controllata riga per riga. In un articolo di ricerca una dimostrazione può occupare cento pagine e usare mille pagine di altri articoli. Chi controlla tutto questo? Un assistente di dimostrazione è un programma che controlla ogni passaggio di una dimostrazione, fino agli assiomi. Questo libro ti insegna a enunciare e dimostrare matematica nell'assistente di dimostrazione Lean 4, con la sua libreria di matematica, Mathlib. Alla fine della Parte III avrai dimostrato in Lean il teorema rango-nullità di A1, dalle definizioni fino all'ultimo passaggio. La @fig:f4-chapter-graph mostra le quattro parti del libro e come dipendono l'una dall'altra.

::: figure fig:f4-chapter-graph {fig=f4-front-chapter-graph width=0.95}
Gli undici capitoli di questo libro in quattro parti. Una freccia da una parte a un'altra dice che un capitolo della seconda parte usa un capitolo della prima. Le parti III e IV partono entrambe dalla Parte II, e la Parte II parte dalla Parte I.
:::

## Perché leggerlo

F1 ti ha dato un primo sguardo a Lean: una breve sezione alla fine di quasi tutti i capitoli e tutto il Capitolo 12. Lì hai letto e scritto dimostrazioni brevi. Questo libro va più avanti in tre modi. Mostra quali sono gli oggetti di Lean: termini, tipi, proposizioni, tipi induttivi, strutture e classi. Mostra come lavorare in una libreria con più di 100 000 definizioni e 250 000 teoremi. Impari come è organizzata, come sono formati i suoi nomi e come si trova un lemma. Mostra come si pianifica una grande dimostrazione formale e come viene condivisa tra molte persone.

Le dimostrazioni formali fanno ormai parte della ricerca. La dimostrazione della congettura di Keplero sull'impacchettamento di sfere, il teorema dei quattro colori e un teorema centrale della matematica condensata sono state tutte controllate da assistenti di dimostrazione. Ogni libro successivo di questa serie collega i suoi teoremi alle dimostrazioni in Lean, e questo libro ti insegna a leggere e scrivere quelle dimostrazioni.

Quando avrai finito il libro potrai:

- Installare Lean 4 e Mathlib, leggere lo stato dell'obiettivo e i messaggi di errore, e chiedere aiuto;
- Leggere un termine, un tipo e una proposizione, e spiegare perché una dimostrazione è un termine il cui tipo è il suo enunciato;
- Definire tipi induttivi e funzioni per ricorsione, e dimostrare proprietà su di essi per induzione;
- Scrivere una dimostrazione con tattiche, come termine, o come combinazione delle due;
- Definire strutture e classi, e seguire le classi di Mathlib dai monoidi agli spazi vettoriali;
- Trovare un lemma in Mathlib per nome, per enunciato o con una ricerca per parole;
- Scegliere la tattica automatica giusta, e dire che cosa può dimostrare e cosa no;
- Lavorare con insiemi, funzioni e quozienti come fa Mathlib;
- Formalizzare un capitolo di A1 dalle definizioni al teorema rango-nullità;
- Leggere il piano di un progetto grande e contribuire a una sua parte;
- Dire cosa controlla il kernel di Lean, quali assiomi usa una dimostrazione, e come le dimostrazioni in Lean di questa serie sono legate ai libri.

## A chi è destinato questo libro

Il libro è per studenti del secondo anno universitario che hanno finito F1, *Dimostrazioni*, e A1, *Algebra lineare*. È anche per adulti che studiano da soli e vogliono controllare la loro matematica con un computer. Non serve alcuna esperienza di programmazione. Ogni programma del libro è breve, e il libro spiega ogni riga la prima volta che compare.

Ti serve tutto F1, e soprattutto il Capitolo 12. Il Capitolo 9 di questo libro usa anche i Capitoli da 4 a 6 di A1: spazi vettoriali, basi, dimensione e applicazioni lineari. Fai prima il test la @sec:f4-are-you-ready. Ci vogliono circa 40 minuti. Ogni risposta indica la sezione di F1 o di A1 che insegna quell'abilità, così una risposta sbagliata ti dice che cosa leggere prima di iniziare.

F7, *Teoria dei tipi*, segue questo libro. Presenta la teoria alla base di Lean: le regole della teoria dei tipi e le dimostrazioni sulle regole. Questo libro usa le regole senza dimostrare nulla su di esse.

## Come è fatto un capitolo

Ogni capitolo ha le stesse parti.

1. Una figura e un problema che il capitolo risolve.
2. Obiettivi: che cosa saprai fare dopo il capitolo.
3. Prerequisiti: i capitoli di questo libro e dei libri precedenti che il capitolo usa.
4. Le sezioni. Ogni sezione dà definizioni, esempi in Lean e, dove ci sono enunciati di matematica, dimostrazioni. Una casella con il nome «Attenzione» segnala un errore facile da commettere.
5. Programmi nel linguaggio Go, in alcuni capitoli. Ciascuno mostra come funziona una parte di Lean in forma ridotta: un verificatore di tipi, una ricerca di istanze, una forma normale per i polinomi. I programmi stanno nella cartella `examples/F4` del sorgente del libro, con dei test che li controllano.
6. «Controlla te stesso» alla fine di ogni sezione: domande brevi, con le risposte alla fine del capitolo.
7. Note: la storia delle idee, dove conducono e altri libri.
8. Un riassunto.
9. Esercizi su una scala di quattro gradini. Una stella (★) è un uso diretto di una sezione. Due stelle (★★) richiedono una scelta del metodo o due sezioni insieme. Tre stelle (★★★) richiedono un'idea, e alcune hanno un suggerimento. Quattro stelle (★★★★) sono problemi più difficili, alcuni tratti da articoli di ricerca e da libri classici. La maggior parte degli esercizi si svolge in Lean. Ogni esercizio ha una soluzione o un suggerimento alla fine del capitolo.

## Il codice Lean di questo libro

Lean ha controllato tutto il codice Lean di questo libro. Si è usata la versione di Lean e di Mathlib che usano le dimostrazioni in Lean di questa serie: Lean 4.36.0 e la versione di Mathlib con lo stesso numero. Ogni sezione di un capitolo è un file Lean. Inizia con la riga `import Mathlib`, e i suoi blocchi di codice vengono eseguiti in ordine. Quello che Lean stampa, come uno stato dell'obiettivo o un messaggio di errore, compare in una casella grigia senza colori, ed è copiato da Lean, non riscritto a mano.

Lean e Mathlib cambiano ogni mese. Un lemma può prendere un nome nuovo e una tattica può diventare più potente. Se un blocco di questo libro non funziona in una versione più recente, il messaggio di errore di solito indica il cambiamento, e il Capitolo 6 mostra come trovare il nuovo nome. Per ottenere esattamente i risultati del libro, usa le versioni indicate sopra. Il Capitolo 1 mostra come fare.

## Come leggere

Leggi questo libro con Lean aperto. Scrivi tu stesso ogni esempio, non copiarlo. Guarda lo stato dell'obiettivo dopo ogni riga e indovina che cosa fa la riga successiva prima di eseguirla. Quando una dimostrazione non funziona, leggi il primo messaggio di errore, correggi quella riga ed esegui di nuovo.

Prima di leggere una dimostrazione in Lean, scrivila su carta. Un assistente di dimostrazione controlla una dimostrazione, ma non trova l'idea. Dopo aver letto la dimostrazione in Lean, chiudi il libro e riscrivila.

## Notazione

Il codice Lean è scritto con un font a larghezza fissa, come `Nat.succ_le_iff`. La matematica è scritta come negli altri libri della serie, come $n + 1 \le m$. Lean usa gli stessi simboli della matematica dove può: `ℕ`, `ℝ`, `∀`, `∃`, `→`, `∧`, `∨`, `¬`, `↔`, `∈`, `⊆`. Il Capitolo 1 mostra come scriverli. Un riferimento come «F1, Sezione 12.4» indica una sezione di F1, e «A1, Teorema 6.2» indica un enunciato numerato di A1.

## Le quattro parti

La Parte I, Capitoli da 1 a 4, dà il linguaggio: l'editor e lo stato dell'obiettivo, termini e tipi, proposizioni come tipi, dimostrazioni con tattiche e come termini, strutture e classi. La Parte II, Capitoli da 5 a 8, passa alla libreria. Mostra come è organizzata Mathlib e come sono formati i suoi nomi, come si trova un lemma, le tattiche automatiche, e insiemi, funzioni e quozienti in Lean. La Parte III, Capitolo 9, formalizza il Capitolo 6 di A1, dalle definizioni al teorema rango-nullità. La Parte IV, Capitoli 10 e 11, riguarda i progetti grandi. Presenta la storia delle grandi dimostrazioni formali e i piani che permettono a molte persone di condividere una dimostrazione. Mostra anche come sono costruite le dimostrazioni in Lean di questa serie e come sono legate ai libri.

## Percorsi di lettura

Puoi leggere il libro in ordine. I percorsi qui sotto sono più brevi.

- Per usare Lean nella tua matematica: Capitoli da 1 a 4 e da 6 a 9. Arriverai alla dimostrazione formale del teorema rango-nullità.
- Verso F7, *Teoria dei tipi*: Capitoli da 1 a 4, e le Sezioni 8.6 e 8.7. Poi leggi F7.
- Per leggere le dimostrazioni in Lean degli altri libri di questa serie: Capitoli 1 e 2, e Capitolo 11.
- Per contribuire a Mathlib o alle dimostrazioni in Lean di questa serie: Capitoli da 1 a 6, poi Capitoli 10 e 11.
