---
title: Come usare questo libro
source: content/N7-functional-analysis/00-front/01-n7-how-to-use.md
source_hash: "64c62206"
translator: agent
reviewed_by: ""
---

Una corda di lunghezza 1 è fissata a entrambe le estremità e una forza $f$ la spinge. La sua forma $u$ risolve $-u'' = f$ con $u(0) = u(1) = 0$. La soluzione è $u = Kf$, dove $(Kf)(x) = \int_0^1 (\min(x, y) - xy) f(y) \, dy$. Per $f = 1$ si ottiene $u(x) = x(1 - x)/2$, e si può verificare che $-u'' = 1$. Le funzioni $\sin(n\pi x)$ soddisfano $K \sin(n\pi x) = \sin(n\pi x)/(n^2\pi^2)$. Quindi $K$ le trasforma come una matrice diagonale con elementi $1/(n^2\pi^2)$. Per una matrice, la somma degli elementi diagonali è la somma degli autovalori. Per $K$, l'integrale del suo nucleo lungo la diagonale è $\int_0^1 (x - x^2) \, dx = 1/6$. Se la regola per le matrici vale anche per $K$, allora la somma di $1/(n^2\pi^2)$ è $1/6$, e la somma di $1/n^2$ è $\pi^2/6$. La regola vale davvero per $K$, e questo libro lo dimostra. Mostra anche dove regole di questo tipo non valgono. L'operatore di Volterra $(Vf)(x) = \int_0^x f$ non ha autovalori, benché ogni matrice che lo approssima ne abbia. La @fig:n7-chapter-graph mostra i dodici capitoli del libro in quattro parti e come dipendono l'uno dall'altro.

::: figure fig:n7-chapter-graph {fig=n7-front-chapter-graph width=0.95}
I dodici capitoli di questo libro, con titoli brevi, in riquadri per le quattro parti. I Capitoli da 1 a 5, in ombra, sono il nucleo. Una freccia da un capitolo a un altro dice che il secondo usa il primo. Un capitolo usa anche ogni capitolo da cui lo si raggiunge seguendo le frecce, quindi il Capitolo 12 usa i Capitoli da 1 a 5. Spesso di un altro capitolo servono solo alcune sezioni, e i percorsi di lettura più avanti ne tengono conto. Le frecce che si ottengono concatenandone altre non sono disegnate.
:::

## Perché leggerlo

L'algebra lineare risolve equazioni in uno spazio di dimensione finita. Molte equazioni dell'analisi sono anch'esse lineari, ma le loro incognite sono funzioni, e lo spazio delle funzioni ha dimensione infinita. Un'equazione differenziale, un'equazione integrale e un problema di migliore approssimazione sono tutti di questo tipo. L'analisi funzionale tratta ciascuno spazio di funzioni come un unico oggetto dotato di una norma. Poi si chiede quali teoremi dell'algebra lineare sopravvivono al passaggio alla dimensione infinita. La risposta è che alcuni sopravvivono, alcuni sopravvivono con un'ipotesi in più, e alcuni cadono. Una matrice quadrata complessa ha sempre un autovalore, ma $V$ non ne ha. Un'applicazione lineare su uno spazio di dimensione finita è sempre continua, ma la derivazione sui polinomi con la norma del sup su $[0, 1]$ non lo è. Il libro dimostra i teoremi che sopravvivono e per ciascuno di quelli che cadono dà un esempio. Il suo traguardo è il teorema spettrale per operatori compatti autoaggiunti, insieme all'alternativa di Fredholm. Questi due teoremi risolvono il problema della corda qui sopra, e insieme molti problemi di vibrazione e di calore. Il libro si conclude con le distribuzioni, che permettono di derivare una funzione con un punto angoloso e su cui si regge la teoria delle equazioni alle derivate parziali.

Alla fine del libro saprai:

- calcolare norme di successioni, funzioni e operatori, e decidere se uno spazio normato è completo, separabile, strettamente convesso o uniformemente convesso;
- trovare il punto più vicino di un sottospazio chiuso di uno spazio di Hilbert, sviluppare una funzione in una base ortonormale e risolvere un problema al contorno debole con il teorema di Lax-Milgram;
- identificare i duali di $c_0$, $\ell^p$, $L^p$ e $C(K)$, e dimostrare che $\ell^1$, $L^1$ e $C[0, 1]$ non sono riflessivi;
- prolungare un funzionale con il teorema di Hahn-Banach, separare insiemi convessi con un iperpiano chiuso e costruire un limite di Banach;
- usare il principio di limitatezza uniforme, il teorema dell'applicazione aperta e il teorema del grafico chiuso, e dire quale ipotesi di completezza serve a ciascuno;
- lavorare con la convergenza debole e debole\*, dimostrare il teorema di Banach-Alaoglu dal teorema di Tychonoff e trovare i punti estremi di una palla unitaria;
- calcolare l'aggiunto e lo spettro di un operatore, dividere lo spettro nelle parti puntuale, continuo e residuo, e calcolare un raggio spettrale con la formula di Gelfand;
- dimostrare l'alternativa di Fredholm per $I - K$ con $K$ compatto, descrivere lo spettro di un operatore compatto e calcolare l'indice di un operatore di Fredholm;
- dimostrare il teorema spettrale per operatori compatti autoaggiunti, il principio min-max e il teorema di Mercer, e calcolare con essi le somme $1/n^2$ e $1/n^4$;
- calcolare la trasformata di Gelfand di $\ell^1(\mathbb{Z})$ e dimostrare il lemma di Wiener;
- derivare una distribuzione, calcolare la soluzione fondamentale del laplaciano nel piano e spiegare perché lo spazio delle funzioni test non ha una norma che ne descriva la convergenza.

## A chi è rivolto questo libro

Il libro è per studenti del terzo anno universitario che hanno finito N6, *Misura*, e A2, *Algebra lineare avanzata*. È anche per adulti che studiano da soli. È il secondo libro di analisi del terzo anno, dopo N6. Partono da qui N8, *Analisi di Fourier*, N15, *Analisi complessa in più variabili*, e N16, *Teoria ergodica*, e lo usa anche N20, *Teoria geometrica della misura*. Partono da qui anche P6, *Calcolo stocastico*, P8, *Probabilità in dimensione alta*, C17, *Analisi convessa*, F22, *Estrazione di dimostrazioni*, e X6, *Matematica condensata*.

Ti servono il nucleo di N6 e i suoi Capitoli 7, 8, 9 e 12, come N6 indica nel suo percorso verso questo libro. Danno gli spazi $L^p$ con la disuguaglianza di Hölder, il teorema di proiezione in $L^2$, il teorema di Radon-Nikodym e la rappresentazione di Riesz dei funzionali su $C(K)$ con misure. Bisogna conoscere il percorso di analisi di A2, i Capitoli da 1 a 6, 8, 9 e 13. Dà gli spazi duali e biduale, i prodotti scalari e gli aggiunti, il teorema spettrale per operatori normali, e le norme e il raggio spettrale delle matrici.

Da N3 ti servono il nucleo, cioè i Capitoli da 1 a 7, e i Capitoli 8, 9, 12 e 13, come N3 indica nel suo percorso verso questo libro. Danno gli spazi normati e gli spazi di Banach, le applicazioni lineari limitate, la serie di Neumann e il teorema di Baire con il principio di limitatezza uniforme. Danno anche le funzioni a variazione limitata con l'integrale di Riemann-Stieltjes, e la completezza di $L^1[a, b]$. Questo libro usa inoltre tre parti di N3 che il suo percorso verso questo libro non nomina. La prima è il teorema di Arzelà-Ascoli con gli operatori compatti del Capitolo 10 di N3. La seconda è il teorema di Stone-Weierstrass del Capitolo 14 di N3. La terza è il teorema della funzione inversa della Sezione 11.6 di N3, che la Sezione 5.7 usa. Da G1 ti servono i Capitoli da 1 a 3, da 5 a 7, 9, 11 e 12, come G1 indica nel suo percorso verso questo libro. Il Capitolo 7 di questo libro usa anche le reti del Capitolo 8 di G1. Da F3 ti servono l'assioma di scelta e il lemma di Zorn, F3, Sezioni 1.6 e 7.3. La Sezione 8.4 e il Capitolo 12 usano il teorema di Green della Sezione 13.4 di N2, e il Capitolo 12 usa il teorema di Gauss della Sezione 15.5 di N2.

Tra i prerequisiti ci sono anche A1, F1, N1 e N2, e i volumi della scuola. Prima fai il test della @sec:n7-are-you-ready. Ci vogliono circa 45 minuti. Ogni risposta indica la sezione di N6, A2, A1, N3 o G1 che insegna la competenza, così una risposta sbagliata ti dice che cosa leggere prima di iniziare.

## Come è fatto un capitolo

Ogni capitolo ha le stesse parti.

1. Una figura e un problema che il capitolo risolve.
2. Gli obiettivi: che cosa saprai fare dopo il capitolo.
3. I prerequisiti: i capitoli di questo libro e dei libri precedenti che il capitolo usa.
4. Le sezioni. Ogni sezione si apre con uno spazio o un operatore su cui puoi fare i conti a mano. Poi dà le definizioni, i teoremi con le dimostrazioni complete e altri esempi. Una dimostrazione lunga inizia con il suo piano in passi numerati, e la dimostrazione segue il piano. Un riquadro con il titolo «Attenzione» segnala un errore facile da commettere.
5. Gli algoritmi. Ogni capitolo dà algoritmi con programmi nel linguaggio Go. Esempi sono la norma di una matrice che approssima $V$, gli autovalori di una matrice che approssima $K$ e i coefficienti di $1/f$ nel lemma di Wiener. I programmi sono nella cartella `examples/N7` del sorgente del libro, con test che confrontano i loro numeri con valori esatti.
6. I riquadri con il titolo «In Lean». Lean è un programma che controlla ogni passo di una dimostrazione. La sua libreria Mathlib contiene una gran parte dell'analisi funzionale. Molte definizioni e teoremi di questo libro portano il loro nome in Mathlib, e ogni capitolo ha un esercizio in Lean. Il Capitolo 12 di F1 insegna a leggere Lean.
7. «Verifica se hai capito» alla fine di ogni sezione: domande brevi, con le risposte alla fine del capitolo.
8. Le note: la storia delle idee, dove portano nella matematica successiva, e altri libri.
9. Un riepilogo.
10. Gli esercizi, su quattro livelli. Una stella (★) è un uso diretto di una sezione. Due stelle (★★) richiedono una scelta di metodo o due sezioni insieme. Tre stelle (★★★) richiedono un'idea, e alcune hanno un suggerimento. Quattro stelle (★★★★) sono problemi più duri, alcuni tratti da articoli e libri classici. Ogni esercizio ha una soluzione o un suggerimento alla fine del capitolo.

Alcuni teoremi sono enunciati senza dimostrazione, perché le loro dimostrazioni sono lunghe o richiedono strumenti di libri successivi. Il testo lo dice ogni volta, indica dove trovare la dimostrazione e li verifica su esempi. Alcuni capitoli si chiudono con una sezione il cui titolo inizia con «Collegamento». Mostra dove il capitolo incontra un libro che non è fra i prerequisiti, come N4, *Equazioni differenziali*, o N5, *Analisi complessa*. Nessuna sezione successiva di questo libro usa una sezione «Collegamento».

## Come leggere

Le dimostrazioni sono la parte principale di questo libro. Leggi ogni dimostrazione con una matita in mano. Prima di leggere una dimostrazione, prova a trovarne l'idea da solo per qualche minuto. Dopo averla letta, chiudi il libro e riscrivi la dimostrazione con parole tue.

Calcola prima di leggere un teorema. Quattro operatori tornano in ogni capitolo.

- L'operatore di Volterra $V$ su $L^2[0, 1]$, con $(Vf)(x) = \int_0^x f$. Manda $1$ in $x$, $x$ in $x^2/2$ e $x^{n-1}/(n-1)!$ in $x^n/n!$. La sua norma è $2/\pi$, non ha autovalori e il suo spettro è $\{0\}$.
- Lo shift a destra $S$ su $\ell^2$, con $S(x_1, x_2, \ldots) = (0, x_1, x_2, \ldots)$. Conserva ogni norma, ma non è suriettivo e non ha autovalori. Il suo spettro è il disco unitario chiuso. Per lo shift a sinistra ogni $z$ con $|z| < 1$ è un autovalore, con autovettore $(1, z, z^2, \ldots)$.
- L'operatore di moltiplicazione $M$ su $L^2[0, 1]$, con $(Mf)(x) = x f(x)$. È autoaggiunto, il suo spettro è $[0, 1]$ e non ha autovalori.
- L'operatore $K$ della corda qui sopra. È compatto e autoaggiunto, con autovalori $1/(n^2\pi^2)$ e autofunzioni $\sqrt{2} \sin(n\pi x)$.

Prima di leggere un teorema generale, verificalo su uno di questi operatori.

Verifica prima ogni teorema sulle matrici. La maggior parte dei teoremi di questo libro ha una versione per matrici che A1 o A2 hanno dimostrato. Scrivi quella versione, poi chiediti quale passo della sua dimostrazione richiede la dimensione finita. Il testo fa lo stesso, e poi mostra che cosa non vale o cambia in dimensione infinita.

Esegui il programma del capitolo dopo aver risolto un caso semplice a mano. La norma di una matrice che approssima $V$ tende a $2/\pi \approx 0.6366$, e puoi vedere questa convergenza. Il più grande autovalore di una matrice che approssima $K$ tende a $1/\pi^2 \approx 0.1013$.

## Notazione

$X$ e $Y$ sono spazi normati e $\|x\|$ è la norma di $x$. $H$ è uno spazio di Hilbert e $\langle x, y \rangle$ è il suo prodotto scalare. $B(X, Y)$ è lo spazio degli operatori lineari limitati da $X$ a $Y$ con la norma operatore $\|T\|$, e $B(X) = B(X, X)$. $I$ è l'applicazione identità. $X^*$ è il duale di $X$, lo spazio dei funzionali lineari limitati su $X$, e $X^{**}$ è il suo biduale. Per $x \in X$ e $f \in X^*$, l'accoppiamento $\langle x, f \rangle$ è il numero $f(x)$. Le stesse parentesi indicano un accoppiamento e un prodotto scalare, e il testo dice di quale si tratta quando compaiono entrambi. Per $T \in B(X, Y)$, $T'$ è l'aggiunto di Banach in $B(Y^*, X^*)$. Per $T \in B(H)$, $T^*$ è l'aggiunto nello spazio di Hilbert, come per le matrici in A2.

$\sigma(T)$ è lo spettro di un operatore $T$, e $r(T)$ è il suo raggio spettrale. Libri precedenti usano queste lettere in altri modi. In N6, $\sigma(\mathcal{C})$ è la σ-algebra generata da una famiglia $\mathcal{C}$ di insiemi, e in A1, $\sigma_i$ è un valore singolare di una matrice. A2 scrive il raggio spettrale di una matrice come $\rho(A)$. In questo libro $\sigma(T)$ è sempre uno spettro e $r(T)$ è sempre un raggio spettrale. $\ell^p$ è lo spazio delle successioni con $\sum |x_n|^p < \infty$, o delle successioni limitate per $p = \infty$, e $c_0$ è lo spazio delle successioni che tendono a 0. $L^p$ è lo spazio di N6, e $C(K)$ è lo spazio delle funzioni continue su uno spazio compatto $K$ con la norma del sup. In questo libro $K$ è anche l'operatore della corda, e il testo tiene distinte le due cose. Per un insieme aperto $\Omega$ in $\mathbb{R}^n$, $\mathcal{D}(\Omega)$ è lo spazio delle funzioni test su $\Omega$ e $\mathcal{D}'(\Omega)$ è lo spazio delle distribuzioni su $\Omega$. Un rimando come «N6, Sezione 8.7» indica una sezione di N6. Un enunciato numerato di un libro precedente si cita nello stesso modo, con il nome del libro per primo, come «N3, Teorema» seguito dal numero.

## Le quattro parti

La parte I, Capitoli da 1 a 3, introduce gli spazi e gli operatori. Il Capitolo 1 costruisce gli spazi di Banach $\ell^p$, $c_0$, $C[0, 1]$ e $L^p$, con quozienti, basi e la forma della palla unitaria. Il Capitolo 2 tratta gli spazi di Hilbert: la proiezione ortogonale, il teorema di Riesz-Fréchet, le basi ortonormali e il teorema di Lax-Milgram. Il Capitolo 3 presenta i quattro operatori, la norma operatore, la serie di Neumann e gli spazi duali. La parte II, Capitoli da 4 a 7, contiene i grandi teoremi e la dualità. Sono il teorema di Hahn-Banach con la separazione, e i teoremi della limitatezza uniforme, dell'applicazione aperta e del grafico chiuso. Vengono poi i duali di $L^p$ con la riflessività, e le topologie debole e debole\* con i teoremi di Banach-Alaoglu e Krein-Milman. La parte III, Capitoli da 8 a 10, tratta gli operatori e i loro spettri: aggiunti e spettro, operatori compatti e alternativa di Fredholm, e il teorema spettrale per operatori compatti autoaggiunti. La parte IV, Capitoli 11 e 12, va oltre gli operatori su uno spazio di Banach in due direzioni. Il Capitolo 11 studia le algebre di Banach, la trasformata di Gelfand e le C\*-algebre. Il Capitolo 12 lascia gli spazi normati per gli spazi localmente convessi, con le funzioni test e le distribuzioni.

## Percorsi di lettura

Puoi leggere il libro in ordine. I percorsi qui sotto sono più brevi, e ogni percorso dopo il nucleo porta a un gruppo di libri successivi. Ogni percorso contiene tutte le sezioni che le sue sezioni usano.

- Il nucleo, per ogni lettore: Capitoli da 1 a 5.
- Il percorso verso il traguardo e verso N12, *Teoria spettrale*: il nucleo, poi le Sezioni 7.1 e 7.2, e i Capitoli 8, 9 e 10. Per il calcolo funzionale, aggiungi le Sezioni 7.4 e 7.5 e il Capitolo 11.
- Il percorso verso N8, *Analisi di Fourier*, e da lì verso N9, *Equazioni alle derivate parziali*, e N11, *Equazioni ellittiche*: il nucleo, poi i Capitoli da 6 a 10 e 12.
- Il percorso verso la probabilità (P6 e P8): il nucleo, poi i Capitoli 6 e 7, le Sezioni da 8.1 a 8.6, le Sezioni 9.1 e 9.2, e le Sezioni da 10.1 a 10.6.
- Un corso di un semestre: Capitoli da 1 a 5, Sezioni 7.1 e 7.2, e Capitoli da 8 a 10, con le Sezioni da 7.3 a 7.5 come progetto.
