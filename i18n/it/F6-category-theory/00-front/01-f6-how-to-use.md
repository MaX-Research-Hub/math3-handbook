---
title: Come usare questo libro
source: content/F6-category-theory/00-front/01-f6-how-to-use.md
source_hash: "1ea60ca6"
translator: agent
reviewed_by: ""
---

A3 ha dimostrato che un'applicazione dai generatori di un gruppo libero a un gruppo $G$ si estende a un unico omomorfismo in $G$. A4 ha dimostrato che un omomorfismo di anelli da $R$ a $S$ e una scelta di un elemento di $S$ danno esattamente un omomorfismo di anelli da $R[x]$ a $S$. G1 ha dimostrato che due applicazioni continue in $X$ e in $Y$ danno esattamente un'applicazione continua nel prodotto $X \times Y$. Ciascuno di questi risultati è stato dimostrato per conto suo, nel proprio libro. Sono lo stesso enunciato, e questo libro lo dimostra una volta. La teoria delle categorie è il linguaggio in cui «lo stesso enunciato» ha un significato preciso. Una categoria ha oggetti e frecce tra di essi. I gruppi e gli omomorfismi ne formano una, gli anelli e gli omomorfismi di anelli un'altra, gli spazi e le applicazioni continue una terza, e gli elementi di un insieme parzialmente ordinato con la sua relazione d'ordine una quarta. Un enunciato sulle frecce che vale in ogni categoria vale in tutte e quattro. La @fig:f6-chapter-graph mostra le cinque parti del libro e come dipendono l'una dall'altra.

::: figure fig:f6-chapter-graph {fig=f6-front-chapter-graph width=0.95}
I tredici capitoli di questo libro in cinque parti, con titoli brevi. Ogni parte usa la Parte I, che per questo è disegnata come una striscia sotto le altre. Una freccia da una parte a un'altra dice che un capitolo della seconda parte usa un capitolo della prima. Le parti III, IV e V usano ciascuna la Parte II, e non si usano tra loro, quindi dopo la Parte II puoi leggerle in qualsiasi ordine.
:::

## Perché leggerlo

Le stesse costruzioni tornano in algebra, topologia e logica: prodotti, quozienti, oggetti liberi, duali, nucleo, incollamento di pezzi. La teoria delle categorie le nomina ciascuna una volta sola, per la proprietà che la rende unica, e dimostra una volta sola i fatti su di essa. Il gruppo libero su un insieme, l'abelianizzazione di un gruppo, il modulo libero su un insieme e la compattificazione di Stone-Čech di uno spazio sono tutti aggiunti sinistri. Perciò tutti conservano i colimiti, e un teorema sostituisce quattro dimostrazioni. Il lemma di Yoneda dice che un oggetto è noto quando si conoscono le applicazioni verso di esso, ed è il motivo per cui una proprietà universale determina un oggetto a meno di un unico isomorfismo. La teoria delle categorie è anche il linguaggio dei libri che vengono dopo questo. L'algebra omologica (A10), gli schemi (G13), la teoria dei topos (F10) e le categorie monoidali (F14) sono scritte in questo linguaggio, così come gran parte della ricerca matematica. La libreria Mathlib di Lean ha un'ampia libreria di teoria delle categorie, con le categorie di gruppi, anelli, moduli e spazi, e il Capitolo 13 la legge.

Quando hai finito il libro, puoi:

- riconoscere una categoria, un funtore e una trasformazione naturale in algebra, topologia e teoria dell'ordine, e verificare gli assiomi su un esempio finito;
- decidere quali morfismi sono monomorfismi, epimorfismi e isomorfismi in Set, Grp, Ring, Top e in un insieme parzialmente ordinato, e usare la dualità per dimezzare il lavoro;
- dimostrare che un funtore è un'equivalenza provando che è pieno e fedele e suriettivo sugli oggetti a meno di isomorfismo, e calcolare uno scheletro;
- enunciare e dimostrare il lemma di Yoneda, e usarlo per dimostrare che un oggetto con una proprietà universale è unico a meno di un unico isomorfismo;
- calcolare limiti e colimiti in Set, Grp, Top e in un insieme parzialmente ordinato, costruire ogni limite da prodotti ed equalizzatori, e leggere i prodotti, i sottospazi, i quozienti e gli incollamenti di G1 come limiti e colimiti;
- trovare gli aggiunti di un funtore, dimostrare che gli aggiunti destri conservano i limiti, e leggere il gruppo libero, l'abelianizzazione, la compattificazione di Stone-Čech e la legge esponenziale come aggiunzioni;
- dimostrare il teorema generale del funtore aggiunto di Freyd e usarlo per ottenere i gruppi liberi e la compattificazione di Stone-Čech senza una costruzione;
- calcolare le algebre delle monadi della lista, dell'insieme delle parti e dell'ultrafiltro, e decidere con il teorema di Beck se un funtore è monadico;
- fare inseguimenti di diagrammi in una categoria abeliana: dimostrare il lemma dei cinque e il lemma del serpente, e verificare l'esattezza a sinistra e a destra dei funtori;
- dare le strutture monoidali su Set, sugli spazi vettoriali e sugli endofuntori di una categoria, e decidere se una categoria è cartesiana chiusa;
- calcolare un'estensione di Kan con la formula puntuale, e scrivere un prefascio come colimite di prefasci rappresentabili;
- verificare la condizione di fascio, calcolare le spighe, costruire il fascio associato a un prefascio, e passare tra fasci e spazi étalé;
- leggere e scrivere in Mathlib le definizioni fondamentali della teoria delle categorie.

## A chi è destinato questo libro

Il libro è per studenti del terzo anno universitario che hanno finito A4 Anelli e G1 Topologia. È anche per adulti che studiano da soli e vogliono il linguaggio con cui sono scritti i libri dopo il terzo anno. È il libro di teoria delle categorie della serie. A10 Algebra omologica, G13 Teoria degli schemi, F10 Teoria dei topos, F14 Categorie monoidali e F15 Storia della matematica moderna partono da qui.

Il libro non parte da zero. Molti dei suoi esempi sono teoremi che conosci già, e il libro li richiama con le loro etichette senza dimostrarli di nuovo. Ti servono quanto segue.

- Da A3 Gruppi: il Capitolo 3 su omomorfismi, gruppi quoziente e abelianizzazione, il Capitolo 4 sulle azioni di gruppi, il Capitolo 8 sui gruppi abeliani liberi e il Capitolo 11 sui gruppi liberi.
- Da A4 Anelli: i Capitoli 1 e 2 sugli ideali e gli anelli quoziente, il Capitolo 3 sui campi delle frazioni, il Capitolo 5 sugli anelli di polinomi e il Capitolo 8 sui moduli, moduli liberi e successioni esatte scisse.
- Da A2 Algebra lineare avanzata: il Capitolo 2 sugli spazi quoziente e le successioni esatte, il Capitolo 3 sullo spazio duale, l'applicazione duale e il biduale, e il Capitolo 11 sul prodotto tensoriale.
- Da G1 Topologia: i Capitoli da 1 a 3 su spazi, applicazioni continue, sottospazi, prodotti e quozienti, e il Capitolo 5 sugli spazi compatti. Ti servono anche i Capitoli 8 e 9 sugli ultrafiltri, il teorema di Tychonoff e la compattificazione di Stone-Čech, e il Capitolo 12 sulla legge esponenziale.
- Da F3 Teoria degli insiemi: il Capitolo 1 sulle classi e sul fatto che non esiste l'insieme di tutti gli insiemi, e i Capitoli 6, 7, 9 e 11 sui cardinali, il lemma di Zorn, gli ultrafiltri e gli universi in Lean.

Fai prima il test della @sec:f6-are-you-ready. Ci vogliono circa 45 minuti. Ogni risposta indica la sezione di A2, A3, A4, G1 o F3 che insegna quell'abilità, così una risposta sbagliata ti dice che cosa leggere prima di iniziare.

## Come si sviluppa un capitolo

Ogni capitolo ha le stesse parti.

1. Una figura e un problema che il capitolo risolve.
2. Obiettivi: che cosa sai fare dopo il capitolo.
3. Prerequisiti: i capitoli di questo libro e dei libri precedenti che il capitolo usa.
4. Le sezioni. Ogni sezione inizia con esempi che conosci dai libri precedenti, e poi dà definizioni, teoremi con dimostrazioni complete e altri esempi. Una dimostrazione lunga inizia con il suo piano in passi numerati. Una dimostrazione che è un inseguimento di diagrammi è scritta come un elenco di passi numerati, e ogni passo indica la freccia o il quadrato che usa. Una casella con il nome «Attenzione» segnala un errore facile da commettere.
5. Algoritmi. Alcune sezioni danno un algoritmo, con un programma nel linguaggio Go. I programmi sono nella cartella `examples/F6` del sorgente del libro, con test che li verificano. Costruiscono categorie finite e ne verificano gli assiomi, elencano i funtori e le trasformazioni naturali tra categorie piccole, e calcolano limiti e colimiti di diagrammi finiti. Trovano anche aggiunti tra insiemi parzialmente ordinati finiti, calcolano estensioni di Kan con la formula puntuale e verificano la condizione di fascio su spazi finiti.
6. «Verifica se hai capito» alla fine di ogni sezione: domande brevi, con le risposte alla fine del capitolo.
7. Note: la storia delle idee, dove conducono nella matematica successiva, e altri libri.
8. Un riassunto.
9. Esercizi su una scala di quattro gradini. Una stella (★) è un uso diretto di una sezione. Due stelle (★★) richiedono una scelta di metodo o due sezioni insieme. Tre stelle (★★★) richiedono un'idea, e alcune hanno un suggerimento. Quattro stelle (★★★★) sono problemi più difficili, alcuni tratti da articoli e libri classici. Ogni esercizio ha una soluzione o un suggerimento alla fine del suo capitolo.

I Capitoli da 1 a 12 non hanno caselle con codice Lean. Molti dei loro teoremi sono dimostrati anche nella libreria Mathlib di Lean. Lean è un programma al computer che verifica ogni passo di una dimostrazione, e ogni capitolo ha un esercizio in Lean. Il Capitolo 12 di F1 insegna a leggere Lean, e il Capitolo 13 di questo libro insegna come Mathlib scrive categorie, funtori, limiti e aggiunzioni. Alcuni teoremi del libro sono enunciati e non dimostrati, e il capitolo lo dice ogni volta. Sono il teorema di coerenza di Mac Lane, il teorema di immersione di Freyd-Mitchell e il teorema di Gaifman e Hales sulle algebre di Boole complete libere.

## Come leggere

Le dimostrazioni sono il contenuto principale di questo libro. Leggi ogni dimostrazione con una matita in mano. Prima di leggere una dimostrazione, prova a trovare l'idea da solo per qualche minuto. Dopo averla letta, chiudi il libro e riscrivi la dimostrazione con parole tue.

La teoria delle categorie è astratta, e tre regole ti aiutano a tenerla concreta.

- Trova tre casi della nuova definizione prima di leggere i teoremi su di essa. Il libro li dà, e almeno due dei tre vengono da parti opposte della matematica. Le parti sono gli insiemi finiti, i gruppi e gli anelli, gli spazi vettoriali, gli spazi topologici, e gli ordini e i monoidi visti come categorie piccole. Cinque famiglie di esempi tornano in ogni capitolo. Sono Set e la sua parte FinSet, Grp e Ab, gli spazi vettoriali $\mathrm{Vect}_K$ e i moduli $R$-Mod, Top, e le categorie costruite da un insieme parzialmente ordinato o da un monoide. Quando un capitolo enuncia un teorema, mettilo alla prova su una di esse.
- Disegna il diagramma. Ogni definizione e ogni teorema del libro viene con un diagramma commutativo in una figura. Copialo, poi riempilo con gli insiemi e le applicazioni di un piccolo esempio e verifica che i due cammini attorno a ogni quadrato diano la stessa applicazione. Le figure del libro sono programmi nella cartella `figs/F6` che disegnano il diagramma e verificano che commuta su un esempio finito.
- Esegui il programma del capitolo. I programmi in Go calcolano con categorie abbastanza piccole da verificare a mano, come i divisori di 12 ordinati per divisibilità, con 6 oggetti e 18 morfismi. Fai prima i casi piccoli a mano, poi confronta.

## Notazione

Le categorie si scrivono $\mathcal{C}$, $\mathcal{D}$ ed $\mathcal{E}$, gli oggetti $X$, $Y$ e $Z$, e i funtori $F$, $G$ ed $H$. $\operatorname{Hom}(X, Y)$, o $\mathcal{C}(X, Y)$ quando conta la categoria, è l'insieme dei morfismi da $X$ a $Y$. Il composto di $f \colon X \to Y$ e $g \colon Y \to Z$ è $g \circ f$. Lean scrive lo stesso composto come $f \gg g$, nell'ordine delle frecce, e il Capitolo 13 usa quella forma. $1_X$ è il morfismo identità di $X$. $\mathcal{C}^{\mathrm{op}}$ è la categoria opposta, e $[\mathcal{C}, \mathcal{D}]$ è la categoria di funtori da $\mathcal{C}$ a $\mathcal{D}$ con le trasformazioni naturali come morfismi. Una trasformazione naturale si scrive $\alpha \colon F \Rightarrow G$, con componenti $\alpha_X$.

$F \dashv G$ dice che $F$ è aggiunto sinistro di $G$, e $\eta$ ed $\varepsilon$ sono l'unità e la counità dell'aggiunzione. $\lim$ e $\operatorname{colim}$ sono il limite e il colimite di un diagramma. $X \times Y$ è un prodotto, $X \sqcup Y$ un coprodotto, e $X \oplus Y$ un biprodotto in una categoria additiva. $\operatorname{Lan}_K F$ e $\operatorname{Ran}_K F$ sono l'estensione di Kan sinistra e destra di $F$ lungo $K$. $\int F$ è la categoria degli elementi di un prefascio $F$. Per un prefascio $F$ su uno spazio, $F_x$ è la sua spiga in un punto $x$, e per un'applicazione continua $f$, $f_*$ e $f^{-1}$ sono l'immagine diretta e la controimmagine di fasci. I nomi delle categorie sono in stampato romano: Set, FinSet, Grp, Ab, Ring, CRing, $\mathrm{Vect}_K$, $R$-Mod, Top, Haus e Pos. Un riferimento come «A3, Teorema 11.2» rimanda a un enunciato di A3.

## Le cinque parti

La Parte I, Capitoli da 1 a 4, dà il linguaggio. Inizia con le categorie costruite da gruppi, anelli, spazi e ordini, con monomorfismi, epimorfismi e dualità. Poi passa a funtori, trasformazioni naturali, equivalenze di categorie e al lemma di Yoneda. La Parte II, Capitoli da 5 a 7, è il cuore della teoria: limiti e colimiti, aggiunzioni, e il teorema che gli aggiunti destri conservano i limiti. Si chiude con il teorema generale del funtore aggiunto di Freyd nel Capitolo 7, il teorema principale del libro. La Parte III, Capitoli da 8 a 10, dà tre tipi di struttura su una categoria. Sono le monadi e le loro algebre, con il teorema di Beck; le categorie additive e abeliane, con il lemma dei cinque e il lemma del serpente; e le categorie monoidali e cartesiane chiuse. La Parte IV, Capitoli 11 e 12, dà le estensioni di Kan e il teorema di densità, e i prefasci e i fasci su uno spazio topologico. La Parte V, Capitolo 13, legge in Mathlib le definizioni del libro.

## Percorsi di lettura

Puoi leggere il libro in ordine. I percorsi qui sotto sono più brevi, e ciascuno porta a un gruppo di libri successivi. La @fig:f6-chapter-graph mostra quali parti usa ciascuna parte. Ogni percorso qui sotto contiene i capitoli delle parti precedenti che i suoi capitoli successivi usano.

- Il nucleo, per ogni lettore: i Capitoli 1, 2, 4, 5 e 6.
- Il percorso verso l'algebra omologica (A10): il nucleo, poi i Capitoli 3, 9, 11 e 12.
- Il percorso verso gli schemi (G13): il nucleo, poi i Capitoli 10 e 12.
- Il percorso verso la teoria dei topos e la logica (F10): il nucleo, poi i Capitoli 7, 8, 10 e 12.
- Il percorso verso le categorie monoidali (F14): il nucleo, poi i Capitoli 8, 10 e 11.
- Il percorso verso la matematica formale (F7 e F24): i Capitoli 1, 2, 4, 5, 6 e 13.
- Un corso di un semestre: i Capitoli da 1 a 7 e il 9.
