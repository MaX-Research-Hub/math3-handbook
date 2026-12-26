---
title: Come usare questo libro
source: content/N8-fourier-analysis/00-front/01-n8-how-to-use.md
source_hash: "b5853a54"
translator: agent
reviewed_by: ""
---

Un sottile anello di metallo ha lunghezza $2\pi$, e $u(\theta, t)$ è la temperatura all'angolo $\theta$ al tempo $t$. Al tempo 0 metà dell'anello ha temperatura 1 e l'altra metà ha temperatura $-1$. Quindi $u(\theta, 0)$ è l'onda quadra $\operatorname{sign}\theta$ su $(-\pi, \pi)$. Il calore fluisce secondo l'equazione $u_t = u_{\theta\theta}$. Fourier scrisse l'onda quadra come somma di onde:
$$ \operatorname{sign}\theta = \frac{4}{\pi}\Bigl(\sin\theta + \frac{\sin 3\theta}{3} + \frac{\sin 5\theta}{5} + \cdots\Bigr) . $$
L'onda $\sin k\theta$ risolve l'equazione del calore una volta moltiplicata per $e^{-k^2 t}$. Quindi la temperatura è
$$ u(\theta, t) = \frac{4}{\pi}\sum_{k \text{ dispari}} e^{-k^2 t}\,\frac{\sin k\theta}{k} . $$
Per $t = 1$ l'onda $\sin 3\theta$ porta il fattore $e^{-9} \approx 0.0001$. Quindi dopo un'unità di tempo la temperatura è quasi una sola onda, e $u(\pi/2, 1) \approx 4/(\pi e) \approx 0.468$. La stessa serie solleva tre domande per $t = 0$. In $\theta = \pi/2$ dà la serie di Leibniz $1 - 1/3 + 1/5 - \cdots = \pi/4$. Vicino al salto in 0 le sue somme parziali superano il valore $1$, e il loro picco tende a $1.17898$ e non a 1. L'identità di Parseval trasforma i suoi coefficienti nella somma $(8/\pi^2)\sum_{k \text{ dispari}} 1/k^2 = 1$, e da qui $\sum 1/n^2 = \pi^2/6$ segue in due righe. Questo libro dice quando una serie di questo tipo converge, e in che senso. Poi sostituisce la serie con un integrale per una funzione sulla retta reale, e con una somma finita per una funzione su un gruppo finito. La @fig:n8-chapter-graph mostra i dodici capitoli del libro in quattro parti e come dipendono l'uno dall'altro.

::: figure fig:n8-chapter-graph {fig=n8-front-chapter-graph width=0.95}
I dodici capitoli di questo libro, con titoli brevi, in riquadri per le quattro parti. I Capitoli 1, 2, 3, 5 e 6, colorati, sono il nucleo. Una freccia da un capitolo a un altro dice che il secondo capitolo usa il primo. Un capitolo usa anche ogni capitolo da cui lo raggiunge un percorso di frecce, quindi il Capitolo 12 usa i Capitoli da 1 a 8. Spesso di un altro capitolo servono solo poche sezioni, e i percorsi di lettura qui sotto tengono conto di questo. Mancano le frecce che si ricavano da un percorso di altre frecce. La freccia dal Capitolo 3 al Capitolo 10 incrocia la freccia dal Capitolo 5 al Capitolo 6, e nessun disegno di queste frecce evita tutti gli incroci.
:::

## Perché leggerlo

L'analisi di Fourier scrive una funzione come somma di onde. Un'onda $e^{in\theta}$ sulla circonferenza, o $e^{2\pi i x\xi}$ sulla retta, è la funzione più semplice per le derivate, le traslazioni e le convoluzioni. Ognuna di queste operazioni moltiplica l'onda per un numero. Quindi un'equazione lineare a coefficienti costanti diventa, per ogni onda, un'equazione fra numeri. Così abbiamo risolto l'equazione del calore qui sopra. La stessa idea calcola $\zeta(2) = \pi^2/6$, e dimostra il teorema di Weyl secondo cui le parti frazionarie di $n\sqrt{2}$ riempiono $[0, 1]$ uniformemente. Dei primi 1000 multipli $n\sqrt{2}$, 501 hanno parte frazionaria minore di $1/2$. L'analisi di Fourier spiega perché un segnale campionato abbastanza spesso si può ricostruire dai suoi campioni. Dà anche la trasformata rapida di Fourier, che calcola la trasformata discreta su 1024 punti con 5120 moltiplicazioni invece di $1\,048\,576$.

Le domande difficili riguardano la convergenza. La serie di Fourier di una funzione continua può divergere in un punto, mentre le medie delle sue somme parziali convergono sempre alla funzione. Sulla retta la serie diventa un integrale, la trasformata di Fourier. Il risultato principale del libro dice che la trasformata di Fourier è un isomorfismo dello spazio delle distribuzioni temperate che si restringe a un'applicazione unitaria di $L^2(\mathbb{R}^n)$. Con questa sola applicazione anche la delta e i polinomi hanno una trasformata.

Alla fine del libro saprai:

- calcolare i coefficienti di Fourier di una funzione periodica, leggere la sua regolarità dal loro decadimento, e usarli per sommare serie come $\sum 1/n^2$, $\sum 1/n^4$ e $\sum 1/(1 + n^2)$;
- decidere se una serie di Fourier converge in un punto con i criteri di Dini e di Dirichlet e Jordan, e sommarla con le medie di Cesàro e di Abel quando non converge;
- usare i nuclei di Dirichlet, Fejér e Poisson, e spiegare il fenomeno di Gibbs;
- dimostrare l'identità di Parseval, fare i conti negli spazi di Sobolev della circonferenza, e dimostrare la disuguaglianza isoperimetrica e il teorema di equidistribuzione di Weyl con le serie di Fourier;
- calcolare trasformate di Fourier su $\mathbb{R}^n$, invertirle nello spazio di Schwartz, ed estendere la trasformata a un'applicazione unitaria di $L^2$ con il teorema di Plancherel;
- dimostrare la formula di somma di Poisson, la legge di trasformazione della funzione theta e il teorema del campionamento;
- calcolare la trasformata di Fourier di una distribuzione temperata, come la delta, un polinomio o il pettine di Dirac, ed enunciare e dimostrare il risultato principale;
- calcolare i caratteri e la trasformata di Fourier di un gruppo abeliano finito, e contare le operazioni della trasformata rapida di Fourier;
- indicare i gruppi duali di $\mathbb{R}^n$, della circonferenza, di $\mathbb{Z}$ e dei gruppi abeliani finiti, ed enunciare il teorema di dualità di Pontryagin;
- dimostrare i principi di indeterminazione di Heisenberg e di Hardy e il teorema di Paley-Wiener;
- risolvere le equazioni del calore, delle onde, di Laplace e di Schrödinger su $\mathbb{R}^n$ con la trasformata di Fourier.

## A chi è rivolto questo libro

Il libro è per studenti del quarto anno universitario che hanno finito N5, *Analisi complessa*, e N7, *Analisi funzionale*. È anche per adulti che studiano da soli. È il primo libro di analisi del quarto anno. Partono da qui N9, *Equazioni alle derivate parziali*, N12, *Teoria spettrale*, N13, *Analisi armonica*, N23, *Funzioni speciali, asintotica e approssimazione*, e N24, *Equazioni integrali*. Partono da qui anche D8, *Combinatoria additiva*, e C6, *Elaborazione dei segnali*.

Da N7 ti servono il nucleo, cioè i Capitoli da 1 a 5, e i Capitoli da 6 a 10 e 12, come N7 indica nel suo percorso verso questo libro. Danno le basi ortonormali con l'identità di Parseval, il teorema di Banach-Steinhaus, la topologia debole\* e le distribuzioni. Questo libro usa anche le algebre di Banach del Capitolo 11 di N7, che quel percorso non indica. La Sezione 3.5 incontra l'algebra di Wiener, e le Sezioni 10.3 e 10.4 usano la trasformata di Gelfand di quel capitolo.

Da N5, che non ha un percorso verso questo libro, ti servono il nucleo, cioè i Capitoli da 1 a 6, e i Capitoli 8, 11 e 12. Danno gli integrali di Fourier per residui, il nucleo di Poisson del disco e l'ordine di una funzione intera. Danno anche la funzione theta, e il Capitolo 7 di questo libro dimostra la sua legge di trasformazione.

Da N6 ti servono il nucleo, cioè i Capitoli da 1 a 6, e i Capitoli 7, 8, 10 e 11, come N6 indica nel suo percorso verso l'analisi armonica e le equazioni alle derivate parziali. Danno il teorema di Fubini e la convoluzione, gli spazi $L^p$ con la disuguaglianza di Young, la funzione massimale, i punti di Lebesgue e gli integrali gaussiani su $\mathbb{R}^n$. La Sezione 3.6 e il Capitolo 10 usano anche il teorema di rappresentazione di Riesz e la misura di Haar del Capitolo 12 di N6, che anche N7 usa.

Da N3 ti servono il nucleo, cioè i Capitoli da 1 a 7, e i Capitoli 8, 9, 12 e 13, come N3 indica nel suo percorso verso N6 e N7. Danno il criterio di Weierstrass, una funzione continua la cui serie di Fourier diverge, e le funzioni a variazione limitata. I Capitoli da 2 a 4 usano anche la densità dei polinomi trigonometrici, che il Capitolo 14 di N3 dimostra con il teorema di Stone-Weierstrass. Da A2 ti serve il percorso di analisi, cioè i Capitoli da 1 a 6, 8, 9 e 13. Il suo Capitolo 8 costruisce la trasformata discreta di Fourier e calcola i coefficienti dell'onda a dente di sega. Per il Capitolo 10 ti servono da G1 i gruppi topologici del Capitolo 3, gli spazi compatti del Capitolo 5, il teorema di Tychonoff del Capitolo 9 e la topologia compatto-aperta del Capitolo 12. I Capitoli 4 e 12 usano il teorema di Green e l'equazione del calore dei Capitoli 13 e 15 di N2. Il Capitolo 5 usa gli integrali impropri del Capitolo 12 di N1. Il Capitolo 9 usa le classi di resto del Capitolo 9 di F1 e le radici dell'unità del Capitolo 10 di S23.

Tra i prerequisiti ci sono anche A1 e F3, e i volumi della scuola. Prima fai il test della @sec:n8-are-you-ready. Ci vogliono circa 45 minuti. Ogni risposta indica la sezione di N5, N6, N7, N3 o A2 che insegna la competenza, così una risposta sbagliata ti dice che cosa leggere prima di iniziare.

## Come è fatto un capitolo

Ogni capitolo ha le stesse parti.

1. Una figura e un problema che il capitolo risolve.
2. Gli obiettivi: che cosa saprai fare dopo il capitolo.
3. I prerequisiti: i capitoli di questo libro e dei libri precedenti che il capitolo usa.
4. Le sezioni. Ogni sezione si apre con una funzione di cui puoi calcolare a mano i coefficienti o la trasformata. Poi dà le definizioni, i teoremi con le dimostrazioni complete e altri esempi. Una dimostrazione lunga inizia con il suo piano in passi numerati, e la dimostrazione segue il piano. Un riquadro con il titolo «Attenzione» segnala un errore facile da commettere.
5. Gli algoritmi. Ogni capitolo dà algoritmi con programmi nel linguaggio Go. Esempi sono le somme parziali dell'onda quadra, la somma della funzione theta, la trasformata rapida di Fourier e l'equazione del calore su un intervallo lungo. I programmi sono nella cartella `examples/N8` del sorgente del libro, con test che confrontano i loro valori con valori esatti.
6. I riquadri con il titolo «In Lean». Lean è un programma che controlla ogni passo di una dimostrazione. La sua libreria Mathlib ha le serie di Fourier sulla circonferenza, la trasformata di Fourier su $\mathbb{R}^n$ con la sua inversione, e la formula di somma di Poisson. Ha anche lo spazio di Schwartz, le distribuzioni temperate e il duale di Pontryagin. Molte definizioni e teoremi di questo libro portano il loro nome in Mathlib, e ogni capitolo ha un esercizio in Lean. Il Capitolo 12 di F1 insegna a leggere Lean.
7. «Verifica se hai capito» alla fine di ogni sezione: domande brevi, con le risposte alla fine del capitolo.
8. Le note: la storia delle idee, dove portano nella matematica successiva, e altri libri.
9. Un riepilogo.
10. Gli esercizi, su quattro livelli. Una stella (★) è un uso diretto di una sezione. Due stelle (★★) richiedono una scelta di metodo o due sezioni insieme. Tre stelle (★★★) richiedono un'idea, e alcune hanno un suggerimento. Quattro stelle (★★★★) sono problemi più difficili, alcuni tratti da articoli e libri classici. Ogni esercizio ha una soluzione o un suggerimento alla fine del capitolo.

Alcuni teoremi sono enunciati senza dimostrazione, perché le loro dimostrazioni sono lunghe o richiedono strumenti di libri successivi. Il teorema di Carleson, che dice che la serie di Fourier di una funzione in $L^2$ converge quasi ovunque, è uno di questi. Il testo lo dice ogni volta, indica dove trovare la dimostrazione e li verifica su esempi. Sette capitoli si chiudono con una sezione «Collegamento»: le Sezioni 2.9, 4.8, 5.8, 7.7, 9.8, 10.8 e 12.7. Ognuna mostra dove il capitolo incontra un libro che non è fra i prerequisiti: N4, *Equazioni differenziali*, N10, *Sistemi dinamici*, P3, *Teoria della probabilità*, C1, *Analisi numerica*, e A8, *Rappresentazioni dei gruppi finiti*. Nessuna sezione successiva di questo libro usa una sezione «Collegamento».

## Come leggere

Le dimostrazioni sono la parte principale di questo libro. Leggi ogni dimostrazione con una matita in mano. Prima di leggere una dimostrazione, prova a trovarne l'idea da solo per qualche minuto. Dopo averla letta, chiudi il libro e riscrivi la dimostrazione con parole tue.

Calcola prima di leggere un teorema. Cinque funzioni tornano in tutto il libro.

- L'onda quadra $\operatorname{sign}\theta$ su $(-\pi, \pi)$. I suoi coefficienti sono $2/(\pi i n)$ per $n$ dispari e 0 per $n$ pari. Decadono come $1/n$, come i coefficienti di una funzione con un salto. Le sue somme parziali superano il valore, vicino al salto, di circa il 9 per cento del salto.
- L'onda triangolare $|\theta|$ su $[-\pi, \pi]$. I suoi coefficienti sono $\pi/2$ per $n = 0$, $-2/(\pi n^2)$ per $n$ dispari e 0 per gli altri $n$ pari. La sua serie converge uniformemente. In $\theta = 0$ dà $\sum_{k \text{ dispari}} 1/k^2 = \pi^2/8$, e l'identità di Parseval dà $\sum 1/n^4 = \pi^4/90 \approx 1.0823$.
- L'onda a dente di sega $\theta$ su $(-\pi, \pi)$, da A2 e dalla Sezione 2.6 di N7. I suoi coefficienti sono $(-1)^n i/n$ per $n \neq 0$ e 0 per $n = 0$.
- La gaussiana $e^{-\pi x^2}$ su $\mathbb{R}$. È uguale alla sua trasformata di Fourier, e il suo integrale è 1.
- Il nucleo di Poisson $P_r(\theta) = (1 - r^2)/(1 - 2r\cos\theta + r^2)$ di N5, per $0 \le r < 1$. I suoi coefficienti sono $r^{|n|}$. Sulla retta la sua forma $y/(\pi(x^2 + y^2))$, per $y > 0$, ha trasformata $e^{-2\pi y|\xi|}$.

Prima di leggere un teorema generale, verificalo su una di queste funzioni.

Guarda ogni teorema prima sulla circonferenza o su un gruppo finito. La maggior parte dei teoremi su $\mathbb{R}^n$ ha una versione sulla circonferenza, dove la trasformata è una successione, e su un gruppo finito, dove è una somma finita. Scrivi quella versione e verificala. Il testo fa lo stesso, e poi mostra che cosa cambia su $\mathbb{R}^n$.

Esegui il programma del capitolo dopo aver risolto a mano un caso piccolo. Il picco delle somme parziali dell'onda quadra è 1.1823 con 5 termini non nulli, 1.1798 con 10 e 1.1790 con 50, e tende a 1.17898. La funzione theta $\vartheta(t) = \sum_{n \in \mathbb{Z}} e^{-\pi n^2 t}$ ha $\vartheta(1) \approx 1.0864$, e il programma confronta questo valore con una forma chiusa. La trasformata rapida di Fourier su 1024 punti richiede 5120 moltiplicazioni, mentre la somma diretta richiede $1024^2 = 1\,048\,576$.

## Notazione

$\mathbb{T}$ è la circonferenza $\mathbb{R}/2\pi\mathbb{Z}$, e una funzione su $\mathbb{T}$ è una funzione di periodo $2\pi$ su $\mathbb{R}$. Gli integrali su $\mathbb{T}$ usano la misura $d\theta/2\pi$, così $\mathbb{T}$ ha misura 1. N6 scrive $\mathbb{T}$ per la circonferenza unitaria in $\mathbb{C}$, e l'applicazione $\theta \mapsto e^{i\theta}$ identifica le due. Per $f$ su $\mathbb{T}$, $\hat{f}(n)$ è il suo $n$-esimo coefficiente di Fourier, e $S_N f$ è la somma parziale della sua serie da $-N$ a $N$. $D_N$, $F_N$ e $P_r$ sono i nuclei di Dirichlet, Fejér e Poisson. Quindi $S_N f = f * D_N$, e $F_N$ è una media dei nuclei $D_n$. $f * g$ è la convoluzione di $f$ e $g$, su $\mathbb{T}$, su $\mathbb{R}^n$ o su un gruppo. Per $f$ su $\mathbb{R}^n$, $\hat{f}$ e $\mathcal{F}f$ sono la sua trasformata di Fourier, e $\check{f}$ è la sua trasformata inversa. $e(x)$ è $e^{2\pi i x}$. $\mathcal{S}(\mathbb{R}^n)$ è lo spazio di Schwartz e $\mathcal{S}'(\mathbb{R}^n)$ è lo spazio delle distribuzioni temperate. $H^s$ è lo spazio di Sobolev di ordine $s$, su $\mathbb{T}$ o su $\mathbb{R}^n$. Per un gruppo abeliano $G$, $\widehat{G}$ è il suo gruppo duale.

Due convenzioni valgono in tutto il libro. Sulla circonferenza i coefficienti sono
$$ \hat{f}(n) = \frac{1}{2\pi}\int_{-\pi}^{\pi} f(\theta)\,e^{-in\theta}\,d\theta , $$
e su $\mathbb{R}^n$ la trasformata e la sua inversa sono
$$ \hat{f}(\xi) = \int_{\mathbb{R}^n} f(x)\,e^{-2\pi i x \cdot \xi}\,dx , \qquad f(x) = \int_{\mathbb{R}^n} \hat{f}(\xi)\,e^{2\pi i x \cdot \xi}\,d\xi . $$
Con la seconda convenzione $e^{-\pi x^2}$ è uguale alla sua trasformata, e la formula di inversione non ha costanti. Mathlib usa la stessa convenzione. La Sezione 6.5 di N5 usa invece il nucleo $e^{-i\xi x}$ su $\mathbb{R}$. Il suo integrale $\int f(x)\,e^{-i\xi x}\,dx$ è $\hat{f}(\xi/2\pi)$ in questo libro.

Alcune lettere hanno altri significati nei libri precedenti. N5 scrive $\theta$ per la funzione theta, e questo libro scrive $\vartheta$, poiché $\theta$ è l'angolo sulla circonferenza. Qui $H^s$ è uno spazio di Sobolev, mentre N6 scrive $\mathcal{H}^s$ per la misura di Hausdorff. $H$ è la trasformata di Hilbert. Il nucleo del calore è $H_t$ sulla circonferenza nel Capitolo 4 e $K_t$ su $\mathbb{R}^n$ nel Capitolo 12. Un rimando come «N6, Sezione 8.6» indica una sezione di N6. Un enunciato numerato di un libro precedente si cita nello stesso modo, con il nome del libro per primo, come «N5, Proposizione» seguito dal numero.

## Le quattro parti

La parte I, Capitoli da 1 a 4, riguarda le serie di Fourier. Il Capitolo 1 calcola i coefficienti, legge la regolarità dal loro decadimento e dimostra il lemma di Riemann-Lebesgue. Il Capitolo 2 si chiede quando la serie converge in un punto. Presenta i nuclei di Dirichlet, Fejér e Poisson, il fenomeno di Gibbs, e una funzione continua la cui serie diverge. Il Capitolo 3 dà l'identità di Parseval, gli spazi di Sobolev della circonferenza e le misure sulla circonferenza. Il Capitolo 4 mette la serie al lavoro sulla disuguaglianza isoperimetrica, sul teorema di equidistribuzione di Weyl e sull'equazione del calore sulla circonferenza. La parte II, Capitoli da 5 a 8, riguarda la trasformata di Fourier su $\mathbb{R}^n$. Il Capitolo 5 la costruisce e dimostra la formula di inversione nello spazio di Schwartz. Il Capitolo 6 dimostra il teorema di Plancherel e presenta le funzioni di Hermite e la trasformata di Hilbert. Il Capitolo 7 dimostra la formula di somma di Poisson, con la funzione theta e il teorema del campionamento. Il Capitolo 8 estende la trasformata alle distribuzioni temperate e dimostra il risultato principale. La parte III, Capitoli 9 e 10, riguarda i gruppi. Il Capitolo 9 dà la trasformata su un gruppo abeliano finito e la trasformata rapida di Fourier. Il Capitolo 10 unifica la serie, la trasformata su $\mathbb{R}^n$ e la trasformata finita come casi di un'unica trasformata, e dimostra la dualità di Pontryagin. La parte IV, Capitoli 11 e 12, riguarda l'indeterminazione e le equazioni. Il Capitolo 11 dimostra che una funzione e la sua trasformata non possono essere entrambe piccole. Il Capitolo 12 risolve le equazioni del calore, delle onde, di Laplace e di Schrödinger su $\mathbb{R}^n$.

## Percorsi di lettura

Puoi leggere il libro in ordine. I percorsi qui sotto sono più brevi, e ogni percorso dopo il nucleo porta a un gruppo di libri successivi. Ogni percorso contiene tutte le sezioni che le sue sezioni usano, e il programma della @fig:n8-chapter-graph lo verifica sezione per sezione.

- Il nucleo, per ogni lettore: Capitoli 1, 2, 3, 5 e 6.
- Il percorso verso N9, *Equazioni alle derivate parziali*, e N11, *Equazioni ellittiche*: il nucleo, poi le Sezioni 4.1, 4.5 e 4.6, le Sezioni da 7.1 a 7.3, e i Capitoli 8 e 12.
- Il percorso verso N12, *Teoria spettrale*, e N13, *Analisi armonica*: il nucleo, poi le Sezioni 4.1, 4.5 e 4.6, le Sezioni da 7.1 a 7.3 e 7.6, e il Capitolo 8. Dopo queste vengono le Sezioni da 9.1 a 9.3 e i Capitoli 10 e 11.
- Il percorso verso C6, *Elaborazione dei segnali*: il nucleo, poi le Sezioni 4.1, 4.5 e 4.6 e le Sezioni da 7.1 a 7.3 e 7.6. Dopo queste vengono il Capitolo 9 e le Sezioni 11.1, 11.2 e 11.7.
- Il percorso verso D8, *Combinatoria additiva*: Capitolo 1, Sezioni da 2.1 a 2.6, Capitolo 3, Sezione 4.4, Capitolo 9 e Sezione 11.6.
- Un corso di un semestre: Capitoli da 1 a 3, Sezioni da 4.1 a 4.6, Capitoli 5 e 6, e Sezioni da 7.1 a 7.4 e da 8.1 a 8.5. Il Capitolo 9 può servire come progetto.
