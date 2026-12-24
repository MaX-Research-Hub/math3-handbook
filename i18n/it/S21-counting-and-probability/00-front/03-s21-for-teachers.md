---
title: Una nota per insegnanti e genitori
source: content/S21-counting-and-probability/00-front/03-s21-for-teachers.md
source_hash: "c5bc1623"
translator: agent
reviewed_by: ""
---

Questo libro è per studenti degli ultimi anni della scuola superiore, all'incirca tra i 16 e i 18 anni. Fa seguito a S20. Gli studenti sanno lavorare con frazioni e percentuali, sviluppare e scomporre polinomi, calcolare una somma finita con il simbolo di sommatoria e dimostrare un enunciato per induzione. Da S13 conoscono la probabilità con un numero finito di esiti equiprobabili, i diagrammi ad albero e le tabelle a doppia entrata, e il valore atteso di un gioco.

## Che cosa insegna il libro

Il libro ha due metà. I Capitoli da 1 a 6 trattano il calcolo combinatorio. Cominciano dal principio di moltiplicazione e dal principio di addizione, e costruiscono le permutazioni, le combinazioni, il triangolo di Tartaglia, il teorema binomiale e il principio di inclusione-esclusione. I Capitoli da 7 a 12 usano i conteggi per la probabilità. Definiscono la probabilità condizionata e l'indipendenza, dimostrano il teorema di Bayes e concludono con le variabili aleatorie, il valore atteso, la varianza e la distribuzione binomiale.

Il libro presenta il calcolo combinatorio come l'arte di una buona corrispondenza. Per contare un insieme, si trova un altro insieme della stessa grandezza più facile da contare, e si stabilisce una corrispondenza biunivoca tra i due insiemi. Una scelta di 3 persone tra 10 corrisponde a una stringa di 10 lettere con tre S e sette N. Un cammino su una griglia corrisponde a una stringa di passi a destra e passi in alto. Lo strumento principale nella parte sulla probabilità è la probabilità condizionata. La regola del prodotto, la formula della probabilità totale, l'indipendenza e il teorema di Bayes derivano tutti dall'unica definizione $P(A \mid B) = \frac{P(A \cap B)}{P(B)}$.

Alla fine del libro, lo studente sa contare i modi di ordinare e di scegliere degli oggetti, sviluppare $(a + b)^n$ con il teorema binomiale e calcolare probabilità usando la probabilità condizionata, il teorema di Bayes e la distribuzione binomiale.

## Dimostrazioni a questo livello

Ogni enunciato nel libro ha una dimostrazione completa. La maggior parte delle dimostrazioni nei Capitoli da 1 a 6 conta un insieme in due modi, oppure stabilisce una corrispondenza biunivoca tra due insiemi. La regola di Tartaglia, per esempio, si ottiene dividendo le scelte di $k$ oggetti tra $n + 1$ in due gruppi: quelle che contengono un oggetto fissato e quelle che non lo contengono. Il libro fornisce anche le dimostrazioni algebriche, così gli studenti vedono che le due strade danno lo stesso risultato. L'induzione, studiata in S20, dimostra il teorema binomiale e alcune regolarità del triangolo di Tartaglia.

La probabilità nel libro è finita. Uno spazio campionario è un insieme finito di esiti, e un evento è un suo sottoinsieme. La probabilità di un evento è la somma delle probabilità dei suoi esiti. Con questo impianto, ogni regola di probabilità ha una dimostrazione breve, e non serve alcun limite né integrale. Gli spazi campionari infiniti e le distribuzioni continue sono rimandati a P1.

## Quattro difficoltà abituali

### L'ordine conta?

Il passo più difficile in un problema di calcolo combinatorio arriva prima di qualsiasi formula: lo studente deve decidere se due elenchi con gli stessi oggetti in ordine diverso siano risposte diverse. Un comitato di tre persone è una scelta senza ordine, mentre un presidente, un segretario e un tesoriere sono una scelta in ordine. Chiedi agli studenti di scrivere due degli oggetti da contare, con gli stessi elementi in ordine diverso, e di dire se sono lo stesso oggetto o due oggetti diversi. Il Capitolo 3 parte da questo test.

### Contare due volte lo stesso caso

Uno studente che conta le mani di 5 carte con almeno un asso come «scegli un asso, poi scegli altre 4 carte» conta due volte una mano con due assi. La risposta sembra ragionevole ma è troppo grande. Il Capitolo 6 mostra due rimedi: contare il complementare, oppure dividere i casi in modo che ogni oggetto cada in un solo gruppo. Chiedi agli studenti di scrivere un oggetto che il loro metodo produce in due modi. Se ne trovano uno, il metodo conta troppo.

### $P(A \mid B)$ e $P(B \mid A)$

La probabilità che una persona malata abbia un test positivo non è la probabilità che una persona con un test positivo sia malata. Anche molti adulti confondono le due cose. Il Capitolo 10 usa una tabella di 10 000 persone, con numeri interi in ogni cella, prima di usare la formula. Chiedi agli studenti di esprimere ogni probabilità condizionata a parole, «tra le persone che ..., la frazione che ...», prima di calcolare.

### Eventi indipendenti ed eventi incompatibili

Gli studenti pensano spesso che due eventi senza esiti in comune siano indipendenti. In realtà due eventi incompatibili con probabilità positive non sono mai indipendenti: se uno si verifica, l'altro non può verificarsi, quindi il primo evento dice molto sul secondo. Il Capitolo 9 lo dimostra e dà esempi dei due tipi. Chiedi agli studenti di verificare l'indipendenza con la regola del prodotto $P(A \cap B) = P(A) P(B)$ e mai con un disegno.

## Come usare il libro in classe

Ogni capitolo ha quattro o cinque sezioni, che richiedono due o tre lezioni ciascuna. Le domande «Verifica se hai capito» alla fine di ogni sezione sono un buon modo di cominciare la lezione successiva. Gli esercizi con una e due stelle sono esercizi di allenamento per tutti. Quelli con tre stelle vanno bene per un gruppo che lavora insieme. Le domande di «Parliamone» alla fine di ogni capitolo servono per una discussione a coppie o in classe, e ogni capitolo si chiude con un piccolo progetto che gli studenti possono presentare agli altri.

Nella probabilità gli esperimenti aiutano. Gli studenti che lanciano due dadi 100 volte e registrano le somme vedono che 7 esce più spesso di 2, e vogliono sapere perché. La risposta è un conteggio. Una classe che riunisce i propri risultati si avvicina alle probabilità che il libro calcola.
