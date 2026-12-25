---
title: Come usare questo libro
source: content/S21-counting-and-probability/00-front/01-s21-how-to-use.md
source_hash: "caf2d89c"
translator: agent
reviewed_by: ""
---

Quante password di otto caratteri esistono? In quanti modi dieci ospiti possono sedersi a un tavolo? Un test medico per una malattia rara dà esito positivo. Qual è la probabilità che tu abbia la malattia? Le prime due domande chiedono «quanti sono», la terza chiede «quanto è probabile». Questo libro risponde a entrambi i tipi di domanda e mostra che sono strettamente collegati.

In S13 hai incontrato la probabilità come un numero da 0 a 1. Hai contato gli esiti di un dado o di due monete, hai disegnato alberi e tabelle e hai trovato il valore atteso di un gioco. Lì gli esiti erano pochi e potevi elencarli tutti. In questo libro gli esiti sono troppi per essere elencati. Una mano di cinque carte da un mazzo di 52 è una delle 2 598 960 possibili. Impariamo quindi a contare senza fare elenchi, e poi usiamo i conteggi per trovare le probabilità.

## Che cosa saprai fare alla fine

Quando avrai finito il libro, saprai decidere se l'ordine conta e contare in quanti modi si mettono in fila o si scelgono degli oggetti. Saprai calcolare numeri come $\binom{52}{5}$ e usare il triangolo di Tartaglia. Saprai sviluppare $(a + b)^n$ per ogni $n$ con il teorema binomiale. Saprai contare i casi che non ti interessano e contare l'unione di insiemi che si sovrappongono. Saprai calcolare la probabilità di un evento, la probabilità di un evento quando se ne conosce un altro e la probabilità che un test positivo sia corretto. Saprai trovare il valore atteso e la dispersione di un numero che dipende dal caso, e la probabilità di $k$ successi in $n$ prove.

## Il percorso nel libro

I dodici capitoli formano tre gruppi.

1. Contare. Il Capitolo 1 dà le due regole su cui si basano tutti i conteggi: moltiplica per «e poi», somma per «o». Il Capitolo 2 conta i modi di mettersi in fila e in cerchio e introduce $n!$. Il Capitolo 3 conta le scelte in cui l'ordine non importa, con i coefficienti binomiali $\binom{n}{k}$.
2. Regolarità nei conteggi. Il Capitolo 4 dispone i coefficienti binomiali nel triangolo di Tartaglia e ne dimostra le regolarità. Il Capitolo 5 dimostra il teorema binomiale. Il Capitolo 6 conta il complementare di un insieme e conta un'unione con il principio di inclusione-esclusione.
3. Probabilità. Il Capitolo 7 usa i conteggi per trovare le probabilità quando tutti gli esiti sono equiprobabili. Il Capitolo 8 definisce la probabilità condizionata e il Capitolo 9 gli eventi indipendenti. Il Capitolo 10 rovescia una probabilità condizionata con il teorema di Bayes e spiega il test medico. Il Capitolo 11 assegna un numero a ogni esito e ne trova il valore atteso e la varianza. Il Capitolo 12 conta i successi in prove ripetute con la distribuzione binomiale.

Leggi i capitoli in questo ordine. Tra i capitoli di probabilità, solo il Capitolo 12 richiede i Capitoli 4 e 5. Quindi un lettore che ha fretta può leggere prima i Capitoli 1, 2, 3, 6 e 7, e tornare ai Capitoli 4 e 5 prima del Capitolo 12.

## Come è fatto un capitolo

Ogni capitolo ha le stesse parti.

1. Una domanda e una figura. Il capitolo risponde poi alla domanda.
2. Una nota per gli insegnanti, poi gli obiettivi del capitolo e un elenco di ciò che ti serve dai capitoli precedenti e dai libri precedenti.
3. Le sezioni. Ogni sezione inizia con un esempio, poi dà una definizione, enunciati e relative dimostrazioni, ed esempi svolti. Alla fine di ogni sezione, prova le domande in «Verifica se hai capito» prima di andare avanti. Le loro soluzioni sono alla fine del capitolo.
4. Riquadri intitolati «Attenzione». Descrivono un errore che fanno molti studenti. Quando lo conosci, puoi evitarlo.
5. Note. Raccontano la storia delle idee e dicono dove le idee portano nei libri successivi.
6. Un riepilogo e una tabella dei nuovi simboli.
7. Esercizi. Una stella ★ indica un esercizio di routine, due stelle ★★ indicano un esercizio che richiede qualche riflessione. Tre stelle ★★★ indicano un problema che richiede un'idea. Quattro stelle ★★★★ indicano una sfida, spesso tratta da una gara o da un libro classico. Le soluzioni di tutti gli esercizi sono alla fine del libro e gli esercizi ★★★ e ★★★★ hanno un suggerimento prima della soluzione.
8. Parliamone. Sono domande su cui parlare con un amico o in classe, e un piccolo progetto.

## Dimostrazioni

Ogni enunciato in questo libro è accompagnato da una dimostrazione. Nel calcolo combinatorio molte dimostrazioni si assomigliano: contiamo lo stesso insieme in due modi e le due risposte devono essere uguali. Altre dimostrazioni mettono in corrispondenza gli oggetti di un insieme con gli oggetti di un altro insieme, in modo biunivoco, così che i due insiemi abbiano lo stesso numero di elementi. Una buona corrispondenza di questo tipo trasforma spesso un conteggio difficile in uno facile. Alcune dimostrazioni usano l'induzione su $n$, come in S20.

In probabilità, un piccolo esempio può trarre in inganno. Un modo di contare può dare il risultato giusto con 3 oggetti ed essere sbagliato con 4. Quindi verifica ogni formula su un caso che puoi elencare a mano, e fidatene solo dopo una dimostrazione.

## Che cosa tenere a portata di mano

- Carta e una matita.
- Una calcolatrice. I numeri nel calcolo combinatorio crescono in fretta: $20!$ ha 19 cifre. Molte calcolatrici calcolano direttamente $n!$ e $\binom{n}{k}$. Il libro mostra anche come fare lo stesso calcolo a mano.
- Due dadi, alcune monete e un mazzo di 52 carte da gioco, per gli esperimenti. Un mazzo ha 4 semi (cuori, quadri, fiori, picche) di 13 carte ciascuno (un asso, i numeri da 2 a 10, un fante, una donna e un re).

## Prima di cominciare

Fai il test «Sei pronto?» nelle pagine seguenti. Ti dice quali parti dei libri precedenti rileggere.

## Alla fine del libro

Alla fine del libro c'è una verifica di tappa, lunga quanto il test «Sei pronto?», con le relative soluzioni. Se superi la verifica di tappa, sei pronto per S22, *Statistica*, e per S24, *Precalcolo*. I conteggi di questo libro ritornano in tutto lo studio successivo della probabilità.
