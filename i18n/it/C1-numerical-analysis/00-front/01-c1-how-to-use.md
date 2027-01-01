---
title: Come usare questo libro
source: content/C1-numerical-analysis/00-front/01-c1-how-to-use.md
source_hash: "0b832b4b"
translator: agent
reviewed_by: ""
---

In un computer, $0.1 + 0.2$ non è $0.3$. La formula risolutiva delle equazioni di secondo grado, scritta così com'è, può perdere tutte le cifre della radice piccola. Il metodo di Newton trova $\sqrt{2}$ a 16 cifre in cinque passi, ma lo stesso metodo su un polinomio con una radice doppia richiede circa cinquanta passi per le stesse cifre. Il polinomio che passa per 21 valori equispaziati della funzione $1/(1 + 25x^2)$ è sbagliato di quasi 60 vicino agli estremi dell'intervallo. Il polinomio per 21 punti ben scelti è sbagliato ovunque di meno di $0.02$. L'eliminazione senza scambi di righe applicata a un sistema di due equazioni con soluzione vicina a $(1, 1)$ restituisce $(0, 1)$. Un passo di Eulero esplicito un po' troppo lungo fa crescere illimitatamente la soluzione calcolata di un'equazione che si smorza. Un metodo a due passi che sembra più accurato di qualsiasi altro metodo del suo genere dà un numero vicino a $-4 \cdot 10^{20}$ dopo 40 passi sull'equazione $y' = y$, dove il valore esatto è circa 55. Questo libro insegna perché accade ciascuna di queste cose, e come fare i calcoli perché non accada. Il suo traguardo è una coppia di teoremi di Germund Dahlquist. Un metodo lineare a più passi converge se e solo se è consistente e zero-stabile. Un metodo lineare a più passi che è stabile per ogni problema lineare che si smorza ha ordine al più 2. La @fig:c1-chapter-graph mostra le quattro parti del libro e come dipendono l'una dall'altra.

::: figure fig:c1-chapter-graph {fig=c1-front-chapter-graph width=0.95}
I dodici capitoli di questo libro in quattro parti, con titoli brevi. Ogni parte usa la Parte I, per cui la Parte I è disegnata come una striscia sotto le altre. Una freccia da una parte a un'altra dice che un capitolo della seconda parte usa un capitolo della prima. La Parte II è usata dalle Parti III e IV, e la Parte III dalla Parte IV.
:::

## Perché leggerlo

N1 *Analisi* si chiude con un primo sguardo ai metodi numerici: numeri in virgola mobile, bisezione, punti fissi, metodo di Newton, regole dei trapezi e di Simpson, estrapolazione di Richardson e metodo di Eulero. A1 e A2 aggiungono l'eliminazione, la fattorizzazione QR, il numero di condizionamento, il metodo delle potenze e il gradiente coniugato. Questo libro continua da lì. Ogni metodo è accompagnato da una dimostrazione della sua velocità di convergenza o dell'ampiezza del suo errore. È accompagnato anche da un'esecuzione con numeri reali che mostra la dimostrazione all'opera, e da un programma che puoi eseguire e modificare. Il libro pone inoltre una domanda che i libri precedenti lasciano aperta: quando un risultato calcolato è sbagliato, la colpa è del problema o del metodo? Le parole per questo sono condizionamento e stabilità, e il Capitolo 1 le definisce. Ogni capitolo successivo le usa.

Quando avrai finito il libro saprai:

- modellare l'aritmetica in virgola mobile, limitare l'errore di arrotondamento di somme, prodotti e valori polinomiali, e distinguere un problema mal condizionato da un algoritmo instabile;
- risolvere un'equazione, e un sistema di equazioni, racchiudendo la radice in un intervallo, con l'iterazione di punto fisso, con il metodo di Newton e con quello delle secanti, e dimostrare l'ordine di ciascun metodo;
- interpolare con la formula baricentrica, limitare l'errore, spiegare il fenomeno di Runge con la costante di Lebesgue, e usare i punti di Chebyshev e le spline cubiche;
- dimostrare il teorema di equioscillazione, calcolare approssimazioni ai minimi quadrati e uniformi, e leggere la regolarità di una funzione dal decadimento dei suoi coefficienti di Chebyshev;
- interpolare dati periodici con somme di seni e coseni, derivare la trasformata rapida di Fourier, e usarla per la convoluzione, per le derivate e per i coefficienti di Chebyshev;
- derivare e integrare numericamente con il passo giusto, dimostrare gli errori delle formule di Newton-Cotes e gaussiane, e scrivere una quadratura adattiva;
- risolvere sistemi lineari per eliminazione con pivoting, spiegare il teorema di Wilkinson sul suo errore all'indietro, e sfruttare le matrici a banda e sparse;
- risolvere grandi sistemi sparsi con Jacobi, Gauss-Seidel, sovrarilassamento (SOR) e gradiente coniugato precondizionato, e prevedere la velocità di convergenza dallo spettro;
- calcolare autovalori con il metodo delle potenze, l'iterazione inversa, l'iterazione con il quoziente di Rayleigh, l'algoritmo QR e le successioni di Sturm, e dire quanto bene è determinato un autovalore;
- risolvere problemi di valore iniziale con Runge-Kutta e metodi a più passi con un controllo del passo, dimostrare che convergono, e scegliere un metodo implicito per un problema rigido;
- enunciare e dimostrare il teorema di equivalenza di Dahlquist e la seconda barriera di Dahlquist.

## A chi è destinato questo libro

Il libro è per studenti del secondo anno universitario che hanno finito N2 *Analisi in più variabili* e A2 *Algebra lineare avanzata*, e quindi N1 *Analisi*, A1 *Algebra lineare* e F1 *Dimostrazioni*. È destinato anche a ingegneri, scienziati e programmatori che usano software numerico e vogliono sapere perché funziona e quando fallisce. C3 *Algebra lineare numerica* e C13 *Metodi Monte Carlo* partono da questo libro, che attraverso C3 porta a C10 *Metodi numerici per le equazioni alle derivate parziali*.

Ti servono N2 e A2, e attraverso di essi N1, A1 e F1. Questo libro ne usa soprattutto alcuni capitoli. Da N1 usa il Capitolo 8 sul teorema del valor medio, il Capitolo 9 sul teorema di Taylor con il resto e il Capitolo 13 sui metodi numerici. Usa anche il Capitolo 14 sulla convergenza uniforme e il teorema di approssimazione di Weierstrass, e il Capitolo 17 sulle equazioni differenziali. Da N2 usa il Capitolo 1 sulle norme e i Capitoli 4 e 5 sulla derivata di un'applicazione di $\mathbb{R}^n$. Da A1 usa i Capitoli 2 e 3 sull'eliminazione e la fattorizzazione LU, e la Sezione 8.8 sul metodo delle potenze. Usa anche i Capitoli da 10 a 13 su ortogonalità, minimi quadrati, matrici simmetriche e numero di condizionamento. Da A2 usa il Capitolo 7 sulle matrici compagne e la Sezione 8.7 sulla trasformata discreta di Fourier. Usa anche il Capitolo 13 sul raggio spettrale e sui limiti degli autovalori, e il Capitolo 14 sulla prima algebra lineare numerica. Molti lettori conoscono anche N3 *Analisi reale*, D12 *Algoritmi* e P1 *Probabilità*. Qui non sono richiesti, ma il testo segnala i punti di contatto. Fai prima il test @sec:c1-are-you-ready. Richiede circa 45 minuti. Ogni risposta indica la sezione che insegna l'abilità, così una risposta sbagliata ti dice cosa leggere prima di iniziare.

## Come è fatto un capitolo

Ogni capitolo ha le stesse parti.

1. Una figura e un problema che il capitolo risolve.
2. Obiettivi: cosa sai fare dopo il capitolo.
3. Prerequisiti: i capitoli di questo libro e dei libri precedenti che il capitolo usa.
4. Le sezioni. Ogni sezione inizia con un piccolo calcolo che puoi seguire con una calcolatrice o un breve programma: $\sqrt{2}$ con quattro metodi, una funzione campionata in undici punti, un sistema di tre equazioni. Poi dà definizioni, algoritmi, teoremi con dimostrazioni complete, ed esempi aggiuntivi. Un riquadro con il nome «Attenzione» segnala un errore facile da commettere.
5. Algoritmi. Ogni algoritmo è scritto in pseudocodice e come programma nel linguaggio Go. I programmi si trovano nella cartella `examples/C1` del sorgente del libro. Ogni pacchetto ha test che verificano i programmi rispetto a risultati noti e rispetto ai limiti d'errore dei teoremi. I programmi usano solo la libreria standard di Go, così non ti serve nient'altro per eseguirli.
6. «Verifica se hai capito» alla fine di ogni sezione: domande brevi, con le risposte alla fine del capitolo.
7. Note: la storia delle idee, dove portano nella matematica successiva e nel software, e altri libri.
8. Un riepilogo.
9. Esercizi su una scala di quattro livelli. Una stella (★) è un uso diretto di una sezione. Due stelle (★★) richiedono una scelta di metodo o due sezioni insieme. Tre stelle (★★★) richiedono un'idea, e alcune hanno un suggerimento. Quattro stelle (★★★★) sono problemi più difficili, alcuni tratti da articoli di ricerca e libri classici. Gli esercizi contrassegnati (Calcolo) ti chiedono di eseguire un programma del capitolo, modificarlo e spiegare ciò che osservi. Ogni esercizio ha una soluzione o un suggerimento alla fine del capitolo.

## Come leggere

Un metodo numerico ha tre aspetti da comprendere: cosa calcola, quanto è grande il suo errore e quanto costa. Prima di leggere una dimostrazione, esegui il metodo sull'esempio della sezione e osserva l'errore passo dopo passo. Per un'iterazione, una dimostrazione di ordine $p > 1$ dice che il numero di cifre corrette cresce di un fattore circa $p$ a ogni passo. Per una formula con passo $h$, dice che l'errore diminuisce di un fattore $2^p$ quando il passo si dimezza. Verifica questo nei numeri. Dopo aver letto una dimostrazione, chiudi il libro e riscrivi la dimostrazione con parole tue.

Poi esegui il programma Go, e confronta ciò che misura con ciò che dice il teorema. La maggior parte delle figure di questo libro sono grafici di esecuzioni reali, con l'errore su scala logaritmica, e la pendenza prevista dal teorema disegnata accanto alla curva misurata. Quando le due non coincidono, c'è un motivo: la funzione non è abbastanza regolare, l'errore di arrotondamento ha preso il sopravvento, oppure il passo è troppo lungo per la stabilità. Il testo dice quale, e gli esercizi ti chiedono di trovarlo da solo.

## Notazione

Il libro scrive $\operatorname{fl}(x)$ per il numero in virgola mobile più vicino a $x$, e $u = 2^{-53}$ per l'unità di arrotondamento in doppia precisione. La precisione di macchina di A2 è $2u$. $\gamma_n = nu/(1 - nu)$, come in A2. $\kappa_f(x)$ è il numero di condizionamento relativo di una funzione $f$ in $x$, e $\kappa(A)$ è il numero di condizionamento di una matrice, come in A1. $f[x_0, \dots, x_k]$ è una differenza divisa, $\Lambda_n$ è una costante di Lebesgue, ed $E_n(f)$ è l'errore della migliore approssimazione uniforme di grado $n$. $T_n$ è il polinomio di Chebyshev di grado $n$ nei Capitoli da 4 a 6. In N1 la stessa lettera è la somma trapezoidale e il polinomio di Taylor, mentre qui entrambi sono scritti a parole. I vettori sono in grassetto minuscolo, come $\mathbf{x}$, e le matrici sono lettere maiuscole, come in A1.

Alcuni simboli hanno in questo libro un significato diverso dal loro significato in altri libri della serie. Nei Capitoli 11 e 12, $\rho(\zeta)$ e $\sigma(\zeta)$ sono i due polinomi caratteristici di un metodo a più passi. Non sono il raggio spettrale di A2 né un valore singolare, e in questi capitoli il libro scrive «il raggio spettrale di $A$» a parole. $R(z)$ è la funzione di stabilità di un metodo nel Capitolo 12, non un resto. La trasformata discreta di Fourier del Capitolo 5 non ha il fattore $1/\sqrt{N}$, a differenza della trasformata unitaria di A2: il libro scrive $\hat c_k = \frac{1}{N}\sum_j f_j e^{-ikx_j}$ e lo dice all'inizio. Lo pseudocodice numera gli array a partire da 1, e i programmi Go li numerano a partire da 0. Tutti i calcoli sono in doppia precisione IEEE, salvo indicazione contraria in una sezione. Un riferimento come «N1, Sezione 13.4» indica una sezione di N1.

## Le quattro parti

La Parte I, Capitoli 1 e 2, dà i fondamenti. Modella l'errore di arrotondamento dell'aritmetica in virgola mobile e definisce il condizionamento di un problema e la stabilità di un algoritmo. Poi risolve un'equazione, e sistemi di equazioni, con metodi di cui dimostra l'ordine. La Parte II, Capitoli da 3 a 6, approssima funzioni. Interpola con polinomi e spline, e spiega perché i punti equispaziati falliscono e i punti di Chebyshev no. Dimostra il teorema di equioscillazione per la migliore approssimazione uniforme e deriva la trasformata rapida di Fourier. Poi costruisce formule per derivate e integrali dagli interpolanti, fino alla quadratura gaussiana e di Clenshaw-Curtis. La Parte III, Capitoli da 7 a 9, risolve sistemi lineari e problemi agli autovalori. Dimostra che l'eliminazione con pivoting parziale è, in pratica, stabile all'indietro, sfrutta le matrici a banda e sparse, itera su grandi sistemi sparsi, e calcola autovalori con il metodo delle potenze, l'algoritmo QR e le successioni di Sturm. La Parte IV, Capitoli da 10 a 12, risolve problemi di valore iniziale. Dimostra la convergenza dei metodi a un passo, costruisce metodi di Runge-Kutta con controllo del passo, dimostra il teorema di equivalenza di Dahlquist per i metodi a più passi, e spiega la rigidità, le regioni di stabilità e la seconda barriera di Dahlquist.

## Percorsi di lettura

Puoi leggere il libro in ordine. I percorsi seguenti sono più brevi, e ciascuno porta a un gruppo di libri successivi.

- Il percorso essenziale, per un semestre: Capitoli 1 e 2 e Sezioni da 3.1 a 3.5, da 4.3 a 4.5, da 5.1 a 5.4 e da 6.1 a 6.5. Poi Sezioni da 7.1 a 7.3, da 8.1 a 8.3 e 8.6, e Capitoli 10 e 11.
- Il percorso verso il traguardo: Sezioni da 1.1 a 1.6, 2.3, 3.1, 3.4 e 6.1, e Capitoli da 10 a 12.
- Il percorso di approssimazione, prima di N3 *Analisi reale* e dei metodi spettrali di C10: Capitolo 1 e Capitoli da 3 a 6.
- Il percorso di algebra lineare, prima di C3 *Algebra lineare numerica*: Capitolo 1 e Capitoli da 7 a 9.
- Il percorso di programmazione, per programmatori: ogni programma Go del libro e ogni esercizio (Calcolo), con le sezioni da cui nasce ciascun programma.
