---
title: Come usare questo libro
source: content/N1-calculus/00-front/01-n1-how-to-use.md
source_hash: "9e4f22dc"
translator: agent
reviewed_by: ""
---

Somma $\tfrac12 + \tfrac14 + \tfrac18 + \cdots$: dopo dieci termini il totale è $0.9990234375$. Nessun numero di termini lo fa superare $1$. Somma $1 + \tfrac12 + \tfrac13 + \cdots$: il totale supera $2$ dopo quattro termini, $3$ dopo undici e $10$ dopo $12367$, e alla fine supera ogni numero. Gli undici termini $1 + 1 + \tfrac12 + \tfrac16 + \cdots + \tfrac1{10!}$ danno $e = 2.7182818\ldots$ con sette decimali esatti, e il teorema di Taylor dimostra che tutti e sette sono corretti. L'equazione $x^3 = x + 1$ ha una sola radice reale, $1.324717957244746$. Il metodo di bisezione guadagna circa $0.3$ cifre a ogni passo, e il metodo di Newton partendo da $1.5$ raggiunge tutte le $16$ cifre di un numero `float64` dopo $5$ passi. La formula di Machin e la serie dell'arcotangente danno i primi $1000$ decimali di $\pi$ con $934$ termini, con una dimostrazione che ogni decimale è corretto. La funzione di Takagi è una somma di onde triangolari: è continua in ogni punto e non ha derivata in nessun punto. Questo libro spiega ciascuno di questi fatti. Parte dagli assiomi dei numeri reali e dimostra i teoremi che l'analisi della scuola usa senza dimostrarli: limiti, continuità, derivate, integrali e serie. Il suo traguardo è il teorema fondamentale del calcolo, dimostrato partendo dall'assioma di completezza (@thm:ftc-first, @thm:ftc-second), con $\exp$, $\ln$, $\sin$ e $\cos$ costruiti dalle loro serie di potenze nel Capitolo 16. La @fig:n1-chapter-graph mostra le cinque parti del libro e il modo in cui dipendono l'una dall'altra.

::: figure fig:n1-chapter-graph {fig=n1-front-chapter-graph width=0.95}
I diciassette capitoli di questo libro in cinque parti, con titoli brevi. Una freccia da una parte a un'altra dice che un capitolo della seconda parte usa un capitolo della prima. Una freccia che segue da una catena di frecce non è disegnata. Quindi la Parte III usa anche la Parte I, la Parte IV usa anche le Parti I e II, e la Parte V usa anche le Parti II e III. La freccia tratteggiata è l'unico uso che torna indietro: il Capitolo 12 usa il seno, il coseno e il numero $\pi$ del Capitolo 16.
:::

## Perché leggerlo

A scuola, l'analisi è un insieme di regole. La derivata di $x^3$ è $3x^2$, la derivata di $\sin x$ è $\cos x$ e l'integrale di $x^2$ da $0$ a $1$ è $\tfrac13$. Le regole danno le risposte giuste per le funzioni della scuola, ma nessuno dice perché. Alcune non valgono più per altre funzioni. La funzione $x^2 \sin(1/x)$, con valore $0$ in $0$, ha una derivata in ogni punto, ma la sua derivata non è continua in $0$. I termini di $1 - \tfrac12 + \tfrac13 - \cdots$ si possono riordinare in modo che la somma sia qualunque numero tu scelga. Una successione di funzioni continue può convergere in ogni punto a una funzione non continua. Per sapere quando una regola vale, serve la sua dimostrazione, e le dimostrazioni richiedono una descrizione esatta dei numeri reali.

Questo libro dà quella descrizione e le dimostrazioni. Il Capitolo 1 espone gli assiomi di un campo ordinato completo, e ogni teorema successivo ne segue. Le dimostrazioni usano il linguaggio di F1 Dimostrazioni: quantificatori, insiemi, funzioni e induzione. Quindi il libro è anche il posto in cui impari a usare quel linguaggio su problemi concreti, con $\varepsilon$ e $\delta$. Gli stessi ragionamenti tornano in ogni libro successivo di analisi, di probabilità e di calcolo numerico.

Il libro fa anche i conti. Il metodo di bisezione, il metodo di Newton, la regola dei trapezi, la regola di Simpson, il metodo di Eulero e le serie delle funzioni elementari sono accompagnati ciascuno da una stima dell'errore. Ciascuno è anche un breve programma in Go, i cui test verificano la stima. Quando il libro dice che un programma dà $\ln 2 = 0.6931471805599453$, dimostra anche quante di queste cifre sono esatte.

Alla fine del libro potrai:

- esporre gli assiomi dei numeri reali, trovare l'estremo superiore e l'estremo inferiore di un insieme, e dimostrare che $\sqrt{2}$ esiste e che i numeri reali non sono numerabili;
- dimostrare dalla definizione che una successione ha un dato limite, calcolare limiti con l'algebra dei limiti e il teorema del confronto, e dimostrare che una successione monotona e limitata converge;
- dimostrare il teorema di Bolzano-Weierstrass, usare le successioni di Cauchy e calcolare il limite superiore e il limite inferiore;
- stabilire se una serie converge con i criteri del confronto, del rapporto, della radice e delle serie alterne, e spiegare perché una serie convergente condizionalmente si può riordinare in una somma qualunque;
- dimostrare che una funzione è continua con $\varepsilon$ e $\delta$, e usare il teorema dei valori intermedi, il teorema di Weierstrass e la continuità uniforme;
- dimostrare le regole di derivazione, il teorema del valor medio e la regola di L'Hôpital, e tracciare un grafico a partire dai segni di $f'$ e $f''$;
- stimare l'errore di un polinomio di Taylor e stabilire con le derivate superiori se un punto critico è un massimo o un minimo;
- definire l'integrale di Riemann con le somme inferiori e superiori, dimostrare che le funzioni continue e monotone sono integrabili e dimostrare il teorema fondamentale del calcolo;
- integrare per parti, per sostituzione e con i fratti semplici, stabilire se un integrale improprio converge, e dimostrare che $\int_{-\infty}^{\infty} e^{-x^2} \, dx = \sqrt{\pi}$ e la formula di Stirling;
- spiegare come un computer conserva un numero, e trovare radici e integrali con la bisezione, l'iterazione di punto fisso, il metodo di Newton, la regola dei trapezi, la regola di Simpson e la tabella di Romberg, con una stima dell'errore per ciascuno;
- stabilire se una successione di funzioni converge uniformemente, scambiare un limite con un integrale o una derivata nelle condizioni dei teoremi, e dimostrare il teorema di approssimazione di Weierstrass;
- trovare il raggio di convergenza di una serie di potenze, derivarla termine a termine e calcolare $\pi$ con molte cifre con una stima d'errore dimostrata;
- definire $\exp$, $\ln$, $a^x$, $\sin$, $\cos$ e $\pi$ con le serie di potenze, dimostrare le loro identità principali e dimostrare che $e$ e $\pi$ sono irrazionali;
- risolvere equazioni differenziali del primo ordine separabili e lineari, dimostrare il teorema di Picard e Lindelöf e stimare l'errore del metodo di Eulero.

## A chi è destinato questo libro

È per gli studenti del primo anno universitario che hanno letto F1 Dimostrazioni o che lo leggono nello stesso tempo. È anche per ingegneri, scienziati, economisti e programmatori che usano l'analisi ogni giorno e vogliono sapere perché le sue regole valgono e quando falliscono. Molti lettori hanno già incontrato derivate e integrali a scuola, e i capitoli spesso partono dalla regola scolastica. Il libro non dà nulla per scontato. Definisce di nuovo ogni limite, derivata e integrale e dimostra ogni regola.

Ti servono F1 Dimostrazioni e l'algebra della scuola. Da F1 il libro usa i quantificatori, la dimostrazione per assurdo, insiemi e funzioni, i maggioranti, l'induzione e il simbolo $\sum$, e gli insiemi numerabili. Dalla scuola ti servono le frazioni, le potenze, i valori assoluti, le radici quadrate e l'abitudine di rappresentare i numeri su una retta. A1 Algebra lineare e D1 Matematica discreta sono libri dello stesso anno. Questo libro non li richiede, e puoi leggerli in qualunque ordine accanto a questo. Fai prima il test della @sec:n1-are-you-ready. Ci vogliono circa 40 minuti. Ogni risposta indica la sezione di F1 o di un libro di scuola in cui si insegna quell'abilità, così una risposta sbagliata ti dice che cosa leggere prima di cominciare.

Molti lettori affrontano questa materia con altre persone. Quattordici capitoli concludono gli esercizi con una parte intitolata «Parliamone». Contiene domande da discutere con un compagno o in un gruppo, come se $0.999\ldots = 1$ sia un fatto o una definizione, e piccoli progetti da condividere. Una dimostrazione che spieghi a un amico, passo per passo, è una dimostrazione che hai capito.

## Come è fatto un capitolo

Ogni capitolo ha le stesse parti.

1. Una figura e un problema che il capitolo risolve.
2. Obiettivi: che cosa saprai fare dopo il capitolo.
3. Prerequisiti: i capitoli di questo libro e di F1 che il capitolo usa.
4. Le sezioni. Ogni sezione dà definizioni, teoremi con dimostrazioni complete ed esempi con numeri. Una dimostrazione lunga comincia con il suo schema. Un riquadro con il titolo «Attenzione» segnala un errore facile da commettere, come annullare un limite che non esiste o scambiare due limiti senza un teorema che lo consenta.
5. Algoritmi. Sedici algoritmi sono scritti in pseudocodice e come programmi nel linguaggio Go. I programmi sono nella cartella `examples/N1` del codice sorgente del libro, nel modulo `github.com/tamnd/math3-handbook/examples`. Ci sono quattordici pacchetti, uno per argomento, da `bisection` nei Capitoli 1 e 6 a `euler` nel Capitolo 17. Ogni pacchetto ha test che verificano i programmi rispetto alle stime dei teoremi. I programmi usano solo la libreria standard di Go, così non ti serve nient'altro per eseguirli.
6. Riquadri con il titolo «In Lean». La maggior parte dei teoremi del libro è dimostrata anche in Lean, un programma che controlla ogni passo di una dimostrazione, e 111 delle 115 sezioni hanno un riquadro di questo tipo. Il riquadro dà il nome del teorema in Lean e il suo enunciato così come Lean lo legge. Puoi saltare questi riquadri. F1, Capitolo 12 insegna a leggerle.
7. «Verifica se hai capito» alla fine di ogni sezione: domande brevi, con le risposte alla fine del capitolo.
8. Note: la storia delle idee, dove portano nella matematica successiva e gli altri libri.
9. Un riepilogo, con una tabella dei simboli del capitolo e la sezione in cui ciascuno è definito.
10. Esercizi su quattro livelli. Una stella (★) è un uso diretto di una sezione. Due stelle (★★) richiedono una scelta del metodo o due sezioni insieme. Tre stelle (★★★) richiedono un'idea, e alcune hanno un suggerimento. Quattro stelle (★★★★) sono problemi più difficili, alcuni tratti da libri classici. Gli esercizi contrassegnati con (Calcola) chiedono di eseguire un programma, modificarlo e spiegare ciò che si osserva. Ogni esercizio ha una soluzione o un suggerimento alla fine del capitolo.

## Come leggere

Le dimostrazioni sono il contenuto principale di questo libro, e la maggior parte è breve. Leggi ogni dimostrazione con una matita in mano. Prima di leggerla, prova a trovare l'idea per qualche minuto. Dopo averla letta, chiudi il libro e riscrivi la dimostrazione con parole tue. Poi spiegala a qualcuno. La definizione di limite ha tre quantificatori, «per ogni $\varepsilon > 0$ esiste un $N$ tale che per ogni $n \ge N$», e la maggior parte degli errori in questo libro nasce dal loro ordine. Quando una dimostrazione sceglie $N$ o $\delta$, chiediti da quali numeri può dipendere.

Calcola prima di dimostrare. Prima di cercare di dimostrare che $\sqrt[n]{n} \to 1$, calcola $\sqrt[n]{n}$ per $n = 10$, $100$ e $1000$. Prima di cercare di dimostrare che una serie converge, sommane i primi termini con una calcolatrice o con il programma del capitolo. Una tabella di numeri mostra ciò che è vero e spesso suggerisce il perché. Non dimostra nulla: la serie armonica sembra limitata in virgola mobile, perché un computer smette di aggiungere termini più piccoli dell'ultima cifra del totale.

Fai un disegno per ogni definizione. Una successione che converge a $L$ entra nella fascia tra $L - \varepsilon$ e $L + \varepsilon$ e ci resta. Una funzione continua in $a$ manda un intervallo piccolo intorno ad $a$ in una fascia intorno a $f(a)$. Una somma inferiore è una scala sotto un grafico. La maggior parte delle dimostrazioni del libro parte da un disegno di questo tipo, e le figure di ogni capitolo lo mostrano già fatto.

Metti alla prova ogni teorema con un esempio in cui non vale. Il teorema di Weierstrass richiede un intervallo chiuso e limitato e una funzione continua. Trova una funzione su $(0, 1)$, e una funzione con un salto su $[0, 1]$, che non hanno valore massimo. Ogni ipotesi di un teorema c'è perché esiste una funzione che viola il teorema senza di essa, e il capitolo di solito mostra quella funzione.

## Notazione

$\mathbb{N} = \{0, 1, 2, \dots\}$ è l'insieme dei numeri naturali, come in F1, e $\mathbb{Z}$, $\mathbb{Q}$ e $\mathbb{R}$ sono i numeri interi, i numeri razionali e i numeri reali. Una successione $(a_n)$ è una funzione sui numeri interi positivi, a meno che non si dica che l'indice comincia da $0$, come in $(r^n)_{n \ge 0}$. $[a, b]$ è un intervallo chiuso e $(a, b)$ uno aperto, e il contesto distingue un intervallo aperto da una coppia di numeri. $\sup S$ e $\inf S$ sono l'estremo superiore e l'estremo inferiore di un insieme $S$. $a_n \to L$ dice che la successione $(a_n)$ tende a $L$, e $\infty$ non è un numero reale. $x \to a^+$ e $x \to a^-$ danno i limiti di una funzione rispettivamente a destra e a sinistra.

$f'$ e $\dfrac{df}{dx}$ sono la derivata, e $f''$ e $f^{(n)}$ le derivate superiori. $C^k$ è la classe delle funzioni con $k$ derivate continue. $T_n$ è il polinomio di Taylor di grado $n$ e $R_n$ il suo resto. Nel Capitolo 13, invece, $T_n(f)$ è la regola dei trapezi. $\int_a^b f$ è l'integrale, $[G]_a^b = G(b) - G(a)$, e $\int_a^\infty f$ è un integrale improprio. Ogni capitolo definisce gli altri simboli dove li usa per la prima volta, come le somme di Riemann del Capitolo 10, il numero memorizzato $\operatorname{fl}(x)$ del Capitolo 13 e la norma uniforme del Capitolo 14. Il riepilogo di ogni capitolo elenca i suoi simboli in una tabella.

$\exp$, $\ln$, $\sin$, $\cos$, $\tan$, $\arctan$, $\sinh$ e $\cosh$ sono le funzioni elementari del Capitolo 16, e $a^x = \exp(x \ln a)$ per $a > 0$. Il Capitolo 11 scrive $\ell(x) = \int_1^x dt/t$ per $\ln$, prima che il Capitolo 16 dimostri che $\ell = \ln$. Gli angoli sono in radianti. Il numero $\pi$ ha il suo significato scolastico negli esempi dei Capitoli da 1 a 15, e il Capitolo 16 lo definisce come il doppio del primo zero positivo del coseno (@def:pi). Lo pseudocodice numera gli array a partire da 1, e i programmi Go a partire da 0. Un rimando come «F1, Sezione 7.2» indica una sezione di F1.

## Le cinque parti

La Parte I, Capitoli da 1 a 6, dà i numeri reali e i limiti. Il Capitolo 1 espone gli assiomi di un campo ordinato completo e dimostra la proprietà archimedea, l'esistenza delle radici e il fatto che i numeri reali non sono numerabili. Il Capitolo 2 definisce il limite di una successione e l'algebra dei limiti. Il Capitolo 3 usa la completezza per dimostrare che le successioni monotone e limitate convergono, per definire $e$ e per dimostrare i teoremi di Bolzano-Weierstrass e di Cauchy. Il Capitolo 4 tratta le serie di numeri e i loro criteri. Il Capitolo 5 definisce il limite di una funzione e la continuità, con una galleria di funzioni strane. Il Capitolo 6 dimostra il teorema dei valori intermedi e il teorema di Weierstrass, e tratta la continuità uniforme e le funzioni inverse.

La Parte II, Capitoli da 7 a 9, dà le derivate. Il Capitolo 7 definisce la derivata come limite del rapporto incrementale, la scrive come la migliore approssimazione lineare e ne dimostra le regole. Il Capitolo 8 dimostra il teorema del valor medio e ne ricava la monotonia, la regola di L'Hôpital, la convessità e il modo di tracciare un grafico. Il Capitolo 9 dimostra il teorema di Taylor con i resti di Lagrange, Cauchy e Peano, e mostra una funzione liscia che non è la somma della sua serie di Taylor.

La Parte III, Capitoli da 10 a 13, dà gli integrali. Il Capitolo 10 definisce l'integrale di Riemann con le somme inferiori e superiori. Il Capitolo 11 dimostra il teorema fondamentale del calcolo, il traguardo del libro, e definisce il logaritmo come un integrale. Il Capitolo 12 dà le tecniche di integrazione e gli integrali impropri, fino all'integrale di Gauss e alla formula di Stirling. Il Capitolo 13 passa al calcolo numerico: numeri in virgola mobile, bisezione, punti fissi, metodo di Newton, integrazione numerica ed estrapolazione di Richardson.

La Parte IV, Capitoli da 14 a 16, dà le serie di funzioni e le funzioni elementari. Il Capitolo 14 tratta la convergenza uniforme, la funzione di Takagi e il teorema di approssimazione di Weierstrass. Il Capitolo 15 tratta le serie di potenze, il teorema di Abel e le cifre di $\pi$. Il Capitolo 16 costruisce $\exp$, $\ln$, $\sin$, $\cos$ e le funzioni affini con le serie di potenze, definisce $\pi$ e dimostra che $e$ e $\pi$ sono irrazionali.

La Parte V, Capitolo 17, è un primo sguardo alle equazioni differenziali. Risolve le equazioni della crescita, del raffreddamento e dell'oscillatore, dimostra il teorema di Picard e Lindelöf e calcola soluzioni con i metodi di Eulero e di Heun.

## Percorsi di lettura

Puoi leggere il libro in ordine. I percorsi qui sotto sono più brevi, e ciascuno porta a un gruppo di libri successivi.

- Il nucleo, per ogni lettore: Capitoli da 1 a 11. Danno i numeri reali, i limiti, le derivate, gli integrali e il teorema fondamentale.
- Un corso di un semestre: il nucleo, omettendo le Sezioni 1.8, 3.5 e 4.7. Tra i capitoli successivi, solo i Capitoli 15 e 16 usano queste tre sezioni.
- Un secondo corso: le Sezioni 3.5 e 4.7, poi i Capitoli 14, 15, 16, 12, 13 e 17, in questo ordine.
- Il percorso verso A2 Algebra lineare avanzata: i Capitoli da 1 a 4, poi la Sezione 13.1. A2 usa le successioni e le serie della Parte I per le norme delle matrici, e i numeri in virgola mobile della Sezione 13.1 per il suo ultimo capitolo. La Sezione 8.7 di A2 usa anche l'integrale del Capitolo 10, che richiede i Capitoli 5 e 6.
- Il percorso verso N2 Analisi in più variabili, N3 Analisi reale e P1 Probabilità: tutto il libro. N2 e N3 citano sezioni di tutte e cinque le parti, e P1 cita sezioni delle prime quattro. P1 usa soprattutto i Capitoli 4, 12, 15 e 16: serie, integrali impropri, formula di Stirling, serie di potenze e il limite $(1 + x/n)^n \to e^x$.
- Il percorso verso il calcolo, per C1 Analisi numerica dopo N2 e A2: il nucleo, poi il Capitolo 13, la Parte IV e il Capitolo 17.

Il Capitolo 12 usa il seno, il coseno e $\pi$ del Capitolo 16. Se leggi in ordine, nel Capitolo 12 usa il loro significato scolastico, e controlla più avanti che il Capitolo 16 dimostri ogni fatto che hai usato.
