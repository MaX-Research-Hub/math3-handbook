---
title: Come usare questo libro
source: content/N4-ordinary-differential-equations/00-front/01-n4-how-to-use.md
source_hash: "ab7a4268"
translator: agent
reviewed_by: ""
---

Un pendolo oscilla, una popolazione cresce finché il cibo non finisce, una corrente scorre in un circuito, due specie di pesci competono in un lago. Ognuna di queste situazioni è descritta da un'equazione differenziale: una regola che dà il tasso di variazione di uno stato a partire dallo stato stesso. N1, *Analisi*, ha risolto i primi esempi con formule, e N3, *Analisi reale*, ha dimostrato che la soluzione di un problema di Cauchy esiste ed è unica. La maggior parte delle equazioni non ha soluzione in forma chiusa. Questo libro mostra che cosa si può ancora dire a loro proposito. Puoi dimostrare che una soluzione esiste per ogni tempo o che esplode in tempo finito. Puoi calcolarla con una precisione nota, oppure svilupparla in serie. Puoi decidere se un equilibrio è stabile e dimostrare che esiste un'orbita chiusa senza averne una formula. La @fig:n4-chapter-graph mostra le quattro parti del libro e come dipendono l'una dall'altra.

::: figure fig:n4-chapter-graph {fig=n4-front-chapter-graph width=0.95}
I dodici capitoli di questo libro in quattro parti. Una freccia da una parte a un'altra dice che un capitolo della seconda usa un capitolo della prima. Una freccia che si ricava da una catena di due frecce non è disegnata. Quindi la Parte IV usa comunque la Parte I. Le parti II e III non si usano a vicenda.
:::

## Perché leggerlo

Le equazioni differenziali sono il linguaggio delle scienze naturali e dell'ingegneria. Le leggi di Newton, le equazioni di un circuito, i modelli di epidemie e di reazioni chimiche, e le equazioni di un braccio robotico sono tutti sistemi di equazioni differenziali ordinarie. Le stesse equazioni compaiono nella matematica pura. Le geodetiche su una superficie, i flussi di campi vettoriali in topologia, e le funzioni speciali della teoria dei numeri e della fisica sono soluzioni di tali sistemi.

Il libro guarda un'equazione da due punti di vista. Il primo è il punto di vista di N1: trova la soluzione, con una formula, una serie o un programma. Il secondo punto di vista considera tutte le soluzioni insieme, come orbite di un flusso, e pone domande sulla loro forma. Dove vanno le soluzioni quando il tempo cresce? Quali stati attraggono gli stati vicini? Una soluzione torna al punto di partenza? Il secondo punto di vista risale a Poincaré, e il traguardo del libro, il teorema di Poincaré-Bendixson, è il suo primo risultato principale. Dice quando una soluzione nel piano deve avvicinarsi a un'orbita chiusa.

Quando avrai finito il libro, saprai:

- risolvere le equazioni standard del primo ordine, e leggere il comportamento di un'equazione autonoma dalla sua retta di fase;
- risolvere ogni sistema lineare a coefficienti costanti con l'esponenziale di matrice, e classificare i sistemi lineari nel piano per traccia e determinante;
- dimostrare che esiste una soluzione massimale, decidere se esiste per ogni tempo, e usare il flusso di un sistema autonomo;
- maggiorare la differenza di due soluzioni con la disuguaglianza di Grönwall, derivare una soluzione rispetto al suo dato iniziale, e valutare l'errore di un calcolo di Runge-Kutta;
- lavorare con matrici fondamentali e il wronskiano, e decidere la stabilità di un sistema lineare a coefficienti periodici con la teoria di Floquet;
- trovare soluzioni in serie nei punti ordinari e nei punti singolari regolari, con le equazioni di Legendre e di Bessel come esempi principali;
- risolvere problemi al contorno con funzioni di Green, e sviluppare una funzione nelle autofunzioni di un problema di Sturm-Liouville;
- decidere la stabilità di un equilibrio per linearizzazione e con una funzione di Ljapunov;
- disegnare e leggere ritratti di fase nel piano, dimostrare che un'orbita periodica esiste o non esiste, e applicare il teorema di Poincaré-Bendixson.

## A chi è destinato questo libro

Il libro è per studenti del secondo anno universitario che hanno completato N2, *Analisi in più variabili*, N3, *Analisi reale*, e A2, *Algebra lineare avanzata*. È anche per chi studia da solo e vuole la teoria delle equazioni differenziali con dimostrazioni complete. Scienziati e ingegneri che usano le equazioni differenziali possono seguire un percorso più breve nel libro (vedi «Percorsi di lettura» più sotto). N9, *Equazioni alle derivate parziali*, N10, *Sistemi dinamici*, e N23, *Funzioni speciali, asintotica e approssimazione*, partono da questo libro.

Ti servono le equazioni di N1, Capitolo 17: equazioni a variabili separabili e lineari, campi di direzioni, il teorema di Picard-Lindelöf su un intervallo breve, e il metodo di Eulero. Ti servono l'esponenziale di matrice di A1, Capitolo 9, e A2, Capitolo 6, la derivata e gli integrali di linea di N2, e il principio della contrazione e la compattezza di N3. Fai prima il test della @sec:n4-are-you-ready. Richiede circa 45 minuti. Ogni risposta indica la sezione di N1, N2, N3, A1 o A2 che insegna quella competenza, così una risposta sbagliata ti dice che cosa leggere prima di iniziare.

## Come è strutturato un capitolo

Ogni capitolo ha le stesse parti.

1. Una figura e un problema che il capitolo risolve.
2. Obiettivi: che cosa potrai fare dopo il capitolo.
3. Prerequisiti: i capitoli di questo libro e dei libri precedenti che il capitolo utilizza.
4. Le sezioni. Ogni sezione fornisce definizioni, teoremi con dimostrazioni complete, ed esempi. Un riquadro con il titolo «Attenzione» segnala un errore facile da commettere.
5. Algoritmi. La maggior parte dei capitoli fornisce un algoritmo con un programma nel linguaggio Go. Gli esempi comprendono un risolutore di Runge-Kutta, l'esponenziale di una matrice, una soluzione in serie, un risolutore per problemi al contorno e un'applicazione di Poincaré. I programmi si trovano nella cartella `examples/N4` del sorgente del libro, con test che li verificano. La maggior parte delle figure con ritratti di fase e soluzioni è disegnata con i risultati di un programma di questo tipo.
6. Riquadri con il titolo «In Lean». Alcuni teoremi del libro sono dimostrati anche in Lean, un programma che verifica ogni passo di una dimostrazione. Il riquadro dà il nome del teorema in Lean e il suo enunciato così come Lean lo legge. Puoi saltare questi riquadri. F1, Capitolo 12 insegna come leggerle.
7. «Verifica se hai capito» alla fine di ogni sezione: domande brevi, con le risposte alla fine del capitolo.
8. Note: la storia delle idee, dove portano nella matematica che segue, e altri libri.
9. Un riepilogo.
10. Esercizi su una scala di quattro livelli. Una stella (★) è un uso diretto di una sezione. Due stelle (★★) richiedono una scelta di metodo o due sezioni insieme. Tre stelle (★★★) richiedono un'idea, e alcune hanno un suggerimento. Quattro stelle (★★★★) sono problemi più difficili, alcuni tratti da articoli di ricerca e libri classici. Ogni esercizio ha una soluzione o un suggerimento alla fine del capitolo.

## Come leggere

Prima disegna. Prima di risolvere un'equazione, disegna a mano il suo campo di direzioni o il suo ritratto di fase. Trova gli equilibri, le curve su cui una componente del campo è zero, e la direzione del campo tra loro. Poi controlla il disegno con un programma. La maggior parte dei teoremi delle parti III e IV trasforma un disegno di questo tipo in una dimostrazione.

Leggi ogni dimostrazione con una matita in mano. Le dimostrazioni di esistenza nella Parte I usano il principio della contrazione e la disuguaglianza di Grönwall più volte. Le dimostrazioni nella Parte II usano l'algebra lineare di A1 e A2. Le dimostrazioni nella Parte IV usano il teorema della curva di Jordan di N2. Dopo aver letto una dimostrazione, chiudi il libro e riscrivila con parole tue.

Non fidarti senza motivo di una soluzione calcolata. Un programma fornisce numeri per ogni equazione, anche per un'equazione la cui soluzione esplode o non è unica. Il Capitolo 4 mostra come maggiorare l'errore di un calcolo, e quando non è possibile.

## Notazione

Un punto o un apice indica una derivata rispetto al tempo: $\dot x = x' = dx/dt$. Un sistema di equazioni è $x' = f(t, x)$, con $x$ in $\mathbb{R}^n$, e un sistema autonomo è $x' = f(x)$. Il flusso di un sistema autonomo è $\varphi_t(x)$ o $\varphi(t, x)$: il valore al tempo $t$ della soluzione che parte da $x$. L'esponenziale di una matrice quadrata $A$ è $e^{A}$, e $e^{tA}$ è il flusso di $x' = Ax$. Per un sistema lineare $x' = A(t)x$, una matrice fondamentale è $\Phi(t)$ e la matrice principale è $\Phi(t, s)$. Il wronskiano è $W$, una funzione di Green è $G(t, s)$, e $\dot V$ è la derivata di una funzione $V$ lungo le soluzioni di un sistema. L'insieme $\omega$-limite di un punto $x$ è $\omega(x)$. Un riferimento come «N3, Teorema 8.4» indica un enunciato numerato in N3.

## Le quattro parti

La Parte I, Capitoli da 1 a 4, riguarda le soluzioni. Il Capitolo 1 risolve le equazioni standard del primo ordine e legge le equazioni autonome dalle loro rette di fase. Il Capitolo 2 risolve ogni sistema lineare a coefficienti costanti con l'esponenziale di matrice, e classifica i sistemi lineari nel piano. Il Capitolo 3 dimostra l'esistenza delle soluzioni massimali e costruisce il flusso. Il Capitolo 4 dimostra che le soluzioni dipendono continuamente e in modo differenziabile dai loro dati, e usa le stesse stime per maggiorare l'errore dei metodi numerici. La Parte II, Capitoli da 5 a 8, riguarda le equazioni lineari a coefficienti variabili. I suoi argomenti sono matrici fondamentali e teoria di Floquet, soluzioni in serie e funzioni di Bessel, problemi al contorno e funzioni di Green, e la teoria di Sturm-Liouville degli autovalori e dell'oscillazione. La Parte III, Capitoli 9 e 10, riguarda la stabilità degli equilibri, per linearizzazione e con funzioni di Ljapunov. La Parte IV, Capitoli 11 e 12, riguarda il piano: ritratti di fase, primi integrali, l'indice di una curva, cicli limite, e il teorema di Poincaré-Bendixson, il traguardo del libro.

## Percorsi di lettura

Puoi leggere il libro in ordine. I Capitoli da 1 a 4 sono il nucleo, e ogni percorso inizia con essi, tranne il percorso per scienziati e ingegneri. I percorsi qui sotto aggiungono capitoli per il libro che leggerai dopo.

- Per N9, *Equazioni alle derivate parziali*: il nucleo, poi i Capitoli da 5 a 8.
- Per N10, *Sistemi dinamici*: il nucleo, poi i Capitoli 5 e da 9 a 12.
- Per N23, *Funzioni speciali, asintotica e approssimazione*: il nucleo, poi i Capitoli 5, 6 e 8.
- Per scienziati e ingegneri: Capitoli 1, 2, 4, 7, 9 e 11.
- Un corso di un semestre: Capitoli da 1 a 5 e da 9 a 11.
