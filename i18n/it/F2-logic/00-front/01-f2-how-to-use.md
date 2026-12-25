---
title: Come usare questo libro
source: content/F2-logic/00-front/01-f2-how-to-use.md
source_hash: "30909813"
translator: agent
reviewed_by: ""
---

In F1 hai usato la logica per dimostrare teoremi su numeri, insiemi e funzioni. Questo libro fa della logica stessa l'oggetto di studio. Una formula è una stringa di simboli, una dimostrazione è un albero che un programma può verificare e una struttura è un insieme con funzioni e relazioni su di esso. Con questi tre oggetti possiamo porre domande sulla matematica nel suo complesso. Ogni conseguenza vera di un insieme di assiomi è dimostrabile da esso? Un insieme di assiomi può descrivere i numeri naturali e nient'altro? Esiste un programma che decide se un enunciato è un teorema? Il libro risponde alla prima domanda con il teorema di completezza di Gödel: una teoria del primo ordine è coerente se e solo se ha un modello. Il teorema di compattezza e i teoremi di Löwenheim-Skolem ne seguono, e rispondono alla seconda domanda con «no». L'ultimo capitolo espone i teoremi di incompletezza, che rispondono alla terza domanda per l'aritmetica, e mostra la strada verso le loro dimostrazioni in F5. La @fig:f2-chapter-graph mostra le quattro parti del libro e come dipendono l'una dall'altra.

::: figure fig:f2-chapter-graph {fig=f2-front-chapter-graph width=0.95}
Gli undici capitoli di questo libro in quattro parti, con titoli brevi. Ogni parte usa la Parte I, per questo la Parte I è disegnata come una striscia sotto le altre. Una freccia da una parte a un'altra dice che un capitolo della seconda parte usa un capitolo della prima. Ogni parte usa tutte le parti che la precedono.
:::

## Perché leggerlo

La logica è il linguaggio in cui è scritta tutta la matematica, e questo libro studia quel linguaggio con i metodi della matematica. I risultati ti dicono che cosa una dimostrazione può fare e che cosa non può fare. Un computer che verifica dimostrazioni, come Lean, segue regole del genere di quelle che i Capitoli 3 e 6 scrivono. Un programma che decide se un circuito è corretto risolve il problema della soddisfacibilità del Capitolo 2. Un teorema su tutti i campi di caratteristica 0 spesso segue da fatti sui campi finiti, per il teorema di compattezza del Capitolo 8. I libri successivi su calcolabilità, teoria dei tipi, teoria dei modelli e teoria degli insiemi partono da qui.

Quando avrai finito il libro, potrai:

- leggere e scrivere formule proposizionali e del primo ordine come oggetti, dimostrare fatti su tutte le formule per induzione sulla loro costruzione e definire funzioni su di esse per ricorsione;
- mettere una formula in forma normale congiuntiva o disgiuntiva, decidere la soddisfacibilità con l'algoritmo DPLL e calcolare in un'algebra di Boole;
- scrivere derivazioni in deduzione naturale e dimostrare che il sistema è corretto e completo per la logica proposizionale;
- definire strutture, soddisfazione e modelli, e decidere i casi piccoli calcolando su strutture finite;
- dimostrare il teorema di completezza di Gödel con il metodo di Henkin e ricavarne il teorema di compattezza e i teoremi di Löwenheim-Skolem;
- usare la compattezza e gli ultraprodotti per costruire modelli non standard, e decidere se una classe di strutture è descrivibile da enunciati del primo ordine;
- dimostrare che una teoria è completa con il criterio di Vaught, con un gioco di Ehrenfeucht-Fraïssé o con l'eliminazione dei quantificatori;
- distinguere il sistema di Peano di F1 dall'aritmetica di Peano del primo ordine, e descrivere l'ordine di un modello non standard dell'aritmetica;
- codificare formule con numeri, dimostrare il lemma diagonale e il teorema di Tarski, ed esporre i due teoremi di incompletezza insieme alla strada verso le loro dimostrazioni.

## A chi è destinato

Il libro è per studenti del secondo anno universitario che hanno finito F1, *Dimostrazioni*. È anche per adulti che studiano da soli e vogliono sapere che cos'è una dimostrazione e fino a che cosa può arrivare. F5, *Calcolabilità*, F7, *Teoria dei tipi*, F8, *Teoria dei modelli*, F9, *Forcing* e F10, *Teoria dei topos*, partono da qui.

Ti serve tutto F1. Questo libro usa soprattutto cinque dei suoi capitoli: i Capitoli 1 e 2 sui connettivi e sui quantificatori, il Capitolo 7 su induzione e ricorsione, il Capitolo 10 sugli insiemi numerabili e il Capitolo 11 sul sistema di Peano. Molti lettori hanno anche letto D1, *Matematica discreta*, A1, *Algebra lineare*, e F4, *Matematica formale*. Questo libro non li richiede, ma indica dove si incontrano. Prima di cominciare fai il test della @sec:f2-are-you-ready. Ci vogliono circa 40 minuti. Ogni risposta indica la sezione di F1 che insegna quell'abilità, così una risposta sbagliata ti dice che cosa leggere prima di iniziare.

## Come si sviluppa un capitolo

Ogni capitolo ha le stesse parti.

1. Una figura e un problema che il capitolo risolve.
2. Obiettivi: che cosa saprai fare dopo il capitolo.
3. Prerequisiti: i capitoli di questo libro e di F1 che il capitolo usa.
4. Le sezioni. Ogni sezione comincia con un piccolo esempio che puoi controllare a mano o con un programma: una tavola di verità, una derivazione di tre righe, una struttura con quattro elementi. Poi dà definizioni, teoremi con dimostrazioni complete e altri esempi. Un riquadro con il titolo «Attenzione» segnala un errore facile da commettere.
5. Algoritmi. Alcune sezioni danno un algoritmo, con un programma nel linguaggio Go. I programmi stanno nella cartella `examples/F2` del sorgente del libro, con test che li verificano. Analizzano formule e calcolano tavole di verità, decidono la soddisfacibilità con DPLL, controllano derivazioni, valutano formule del primo ordine su strutture finite, costruiscono modelli di termini, giocano partite di Ehrenfeucht-Fraïssé, calcolano in aritmetica e calcolano numeri di Gödel.
6. «Verifica se hai capito» alla fine di ogni sezione: domande brevi, con le risposte alla fine del capitolo.
7. Note: la storia delle idee, dove conducono nella matematica successiva e altri libri.
8. Un riepilogo.
9. Esercizi su una scala di quattro gradini. Una stella (★) è un uso diretto di una sezione. Due stelle (★★) richiedono una scelta di metodo o due sezioni insieme. Tre stelle (★★★) richiedono un'idea, e alcune hanno un suggerimento. Quattro stelle (★★★★) sono problemi più difficili, alcuni tratti da articoli di ricerca e da libri classici. Ogni esercizio ha una soluzione o un suggerimento alla fine del capitolo.

Questo libro non ha riquadri con codice Lean. Molti dei suoi teoremi sono dimostrati anche in Lean, un programma che controlla ogni passo di una dimostrazione, nella libreria Lean della serie. F1, Capitolo 12 insegna a leggere Lean, e le Sezioni 3.9 e 6.8 confrontano le regole di questo libro con quelle di Lean.

## Come leggere

Le dimostrazioni sono il contenuto principale di questo libro, e molte sono dimostrazioni per induzione sulle formule o sulle derivazioni. Leggi ogni dimostrazione con una matita in mano. Prima di leggerla, prova a trovare l'idea per qualche minuto. Dopo averla letta, chiudi il libro e riscrivi la dimostrazione con parole tue.

Tieni separati due livelli. Una formula come $p \to q$ è un oggetto che il libro studia. Un enunciato come «se $\Gamma \vdash \varphi$, allora $\Gamma \models \varphi$» è un'affermazione che il libro fa su questi oggetti, e la sua dimostrazione usa la logica di F1. Molti errori di logica nascono dal mescolare i due livelli.

Metti alla prova ogni definizione su casi piccoli. Una formula con due variabili, una derivazione di tre righe e una struttura con tre o quattro elementi mostrano la maggior parte delle idee del libro. Scrivile per intero e verifica su di esse ogni nuovo teorema prima di leggerne la dimostrazione. I programmi in Go del libro controllano i casi più grandi.

## Notazione

I simboli $\neg$, $\wedge$, $\vee$, $\to$, $\leftrightarrow$ e $\bot$ appartengono alle formule che il libro studia. F1 scrive $\Rightarrow$ e $\Leftrightarrow$ per «implica» e «se e solo se» tra enunciati. Questo libro conserva $\Rightarrow$ e $\Leftrightarrow$ per i suoi enunciati sulle formule, e il Capitolo 1 mostra i due livelli in una figura. Le variabili proposizionali sono $p$, $q$, $r$ e $p_0$, $p_1$, $p_2$. Le formule sono $\varphi$, $\psi$ e $\chi$, e gli insiemi di formule sono $\Gamma$ e $\Delta$. Una assegnazione $v$ prende i valori 0 e 1, mentre F1 scrive F e T. $\Gamma \models \varphi$ dice che $\varphi$ è una conseguenza di $\Gamma$, e $\Gamma \vdash \varphi$ dice che $\varphi$ è derivabile da $\Gamma$.

Una struttura si scrive $\mathfrak{A}$ oppure $\mathfrak{B}$, e il suo universo è $A$ oppure $B$. Molti libri e la libreria Lean scrivono $M$ e $N$. $\mathfrak{A} \models \varphi[s]$ dice che $\mathfrak{A}$ soddisfa $\varphi$ rispetto all'assegnazione $s$, e $\mathrm{Th}(\mathfrak{A})$ è l'insieme degli enunciati veri in $\mathfrak{A}$. $\mathfrak{A} \cong \mathfrak{B}$ è l'isomorfismo, $\mathfrak{A} \equiv \mathfrak{B}$ è l'equivalenza elementare e $\mathfrak{A} \preccurlyeq \mathfrak{B}$ dice che $\mathfrak{A}$ è un sottoinsieme elementare di $\mathfrak{B}$. $\varphi(t/x)$ è il risultato della sostituzione del termine $t$ alle occorrenze libere di $x$ in $\varphi$. In aritmetica, $S$ è il simbolo di successore, $\bar{n}$ è il numero scritto con $n$ copie di $S$ applicato a $0$, e $\ulcorner \varphi \urcorner$ è il numero di Gödel di $\varphi$. Un riferimento come «F1, Sezione 7.5» punta a una sezione di F1.

## Le quattro parti

La Parte I, dal Capitolo 1 al Capitolo 4, studia la logica proposizionale. Definisce formule e assegnazioni, dimostra il teorema di leggibilità unica e usa l'induzione sulle formule. Dà le forme normali, le algebre di Boole e il problema della soddisfacibilità con l'algoritmo DPLL. Introduce la deduzione naturale e dimostra che deriva esattamente le conseguenze. La Parte II, i Capitoli 5 e 6, aggiunge i quantificatori: linguaggi del primo ordine, strutture, la definizione di soddisfazioni di Tarski e la deduzione naturale con le regole per $\forall$, $\exists$ e $=$. La Parte III, i Capitoli 7 e 8, dimostra il teorema di completezza di Gödel con il metodo di Henkin e ne ricava il teorema di compattezza, gli ultraprodotti e i teoremi di Löwenheim-Skolem. La Parte IV, dal Capitolo 9 al Capitolo 11, studia le teorie: insiemi definibili, teorie complete e categoriche, eliminazione dei quantificatori, aritmetica di Peano con i suoi modelli non standard, e gli enunciati dei teoremi di incompletezza.

## Percorsi di lettura

Puoi leggere il libro in ordine. I percorsi qui sotto sono più brevi, e ciascuno porta a un gruppo di libri successivi.

- Il percorso essenziale, per un semestre: i Capitoli 1, 3, 5 e 7, e le Sezioni da 4.1 a 4.5, da 6.1 a 6.6, 8.1, 8.2 e da 8.4 a 8.6.
- Il percorso verso F5, *Calcolabilità*: i Capitoli 1, 3, 5 e 11, e le Sezioni da 6.1 a 6.5, 7.1, 7.7 e da 10.1 a 10.3.
- Il percorso verso F7, *Teoria dei tipi*: i Capitoli 1 e 3, la Sezione 4.1, e le Sezioni da 6.1 a 6.5 e 6.8.
- Il percorso di teoria dei modelli, verso F8, *Teoria dei modelli*: il Capitolo 1, le Sezioni da 2.3 a 2.6, i Capitoli 5, 7, 8 e 9, e le Sezioni 10.4 e 10.5.
- Il percorso sul calcolo: il Capitolo 1, le Sezioni 2.1, 2.2, 2.7 e 2.8, le Sezioni 3.8, 5.6 e 6.7, la Sezione 9.4 e la Sezione 11.1, con i programmi in Go.
