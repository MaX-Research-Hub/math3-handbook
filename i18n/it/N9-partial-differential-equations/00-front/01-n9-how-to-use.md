---
title: Come usare questo libro
source: content/N9-partial-differential-equations/00-front/01-n9-how-to-use.md
source_hash: "7f5f0482"
translator: agent
reviewed_by: ""
---

Prendi una palla piena di raggio 1 in $\mathbb{R}^3$ e fai tre domande.

Prima domanda. Mantieni la metà superiore della sua superficie alla temperatura 1 e la metà inferiore alla temperatura 0, e aspetta finché non cambia più niente. Quanto è caldo il punto di altezza $1/2$ sull'asse? La temperatura $u$ risolve l'equazione di Laplace $\Delta u = 0$ nella palla, e la formula di Poisson dà $u \approx 0.829$ in questo punto.

Seconda domanda. All'inizio la palla ha temperatura 1 e tutto lo spazio intorno temperatura 0, poi il calore si diffonde. Quanto è caldo un punto a distanza 5 dal centro? La temperatura risolve l'equazione del calore $u_t = \Delta u$. Per $t = 1$ è circa $0.0003$, e per $t = 5$ circa $0.0024$. È positiva in ogni istante $t > 0$, per quanto piccolo, quindi il calore arriva ovunque subito.

Terza domanda. La palla emette un suono: all'istante 0 la pressione è 0 e la sua velocità di variazione è 1 dentro la palla e 0 fuori. Quando il punto a distanza 5 lo sente? La pressione risolve l'equazione delle onde $u_{tt} = \Delta u$. È esattamente 0 fino a $t = 4$, sale a $0.05$ per $t = 5$, e da $t = 6$ in poi è di nuovo esattamente 0. Il suono ha un inizio netto e una fine netta. Nel piano gli stessi dati danno un suono che non finisce mai.

Tre equazioni che si somigliano danno tre comportamenti diversi. Questo libro spiega perché. Per ogni equazione si chiede se esiste una soluzione, se è unica, e se una piccola variazione dei dati cambia poco la soluzione. La @fig:n9-chapter-graph mostra gli undici capitoli del libro in quattro parti e come dipendono l'uno dall'altro.

::: figure fig:n9-chapter-graph {fig=n9-front-chapter-graph width=0.95}
Gli undici capitoli di questo libro, con titoli brevi, in riquadri per le quattro parti. I Capitoli 3, 4, 5, 6 e 8, in ombra, contengono la dimostrazione del risultato principale. Una freccia da un capitolo a un altro dice che il secondo capitolo usa il primo. Un capitolo usa anche ogni capitolo da cui lo raggiunge un percorso di frecce, quindi il Capitolo 8 usa i Capitoli da 1 a 7. Spesso di un altro capitolo servono solo poche sezioni, e i percorsi di lettura qui sotto tengono conto di questo. Mancano le frecce che si ricavano da un percorso di altre frecce. La freccia dal Capitolo 5 al Capitolo 10 incrocia la freccia dal Capitolo 2 al Capitolo 6.
:::

## Perché leggerlo

Un'equazione differenziale ordinaria segue un punto nel tempo. Un'equazione alle derivate parziali segue una funzione intera: la temperatura di un corpo, la forma di un tamburo, la densità delle auto su una strada. La funzione incognita dipende da più variabili, e l'equazione lega le sue derivate parziali. Calore, suono, luce, corpi elastici, fluidi e prezzi sono descritti da equazioni di questo tipo. In geometria e in probabilità sono strumenti di dimostrazione.

Non esiste una teoria unica di tutte le equazioni alle derivate parziali. La materia nasce da poche equazioni modello, e questo libro tratta ciascuna con metodi propri. Il risultato principale del libro è l'esistenza e l'unicità per tre problemi modello. Il problema di Dirichlet in una palla si risolve con la formula di Poisson, e il principio del massimo dimostra che non c'è una seconda soluzione. Il problema di Cauchy per l'equazione del calore si risolve con il nucleo del calore. Il problema di Cauchy per l'equazione delle onde in $\mathbb{R}^3$ si risolve con la formula di Kirchhoff, e il metodo dell'energia dà l'unicità.

Alla fine del libro saprai:

- classificare un'equazione lineare del secondo ordine come ellittica, parabolica o iperbolica, e trovare le sue curve caratteristiche;
- risolvere un'equazione del primo ordine con le caratteristiche, e trovare l'istante in cui la soluzione si rompe;
- dimostrare la proprietà del valor medio e il principio del massimo in $\mathbb{R}^n$, e usarli per l'unicità e per stime d'errore;
- scrivere le funzioni di Green di un semispazio e di una palla, e risolvere il problema di Dirichlet in una palla;
- risolvere il problema di Cauchy per l'equazione del calore, e dire perché l'unicità richiede una condizione sulla crescita della soluzione;
- risolvere l'equazione delle onde nelle dimensioni 1, 2 e 3, e spiegare perché un suono in $\mathbb{R}^3$ ha una fine netta;
- sviluppare soluzioni in autofunzioni su un rettangolo, un disco e una palla, e dimostrare la legge di Weyl per gli autovalori di un aperto limitato;
- dimostrare l'unicità e la velocità finita di propagazione con l'energia;
- risolvere un'equazione di Hamilton-Jacobi con la formula di Hopf-Lax, e una legge di conservazione scalare con i suoi urti;
- trovare soluzioni fondamentali con la trasformata di Fourier.

## A chi è rivolto questo libro

Il libro è per studenti del quarto anno universitario che hanno finito N4, *Equazioni differenziali* e N8, *Analisi di Fourier*. È anche per adulti che studiano da soli. Partono da qui N11, *Equazioni ellittiche*, C15, *Relatività generale*, e C23, *Biologia matematica*. Con N11 porta a N17, *Calcolo delle variazioni*, a N22, *Equazioni di evoluzione*, e a C18, *Meccanica dei continui e campi*.

Non servono né gli spazi di Sobolev né le varietà, e il testo non li nomina. Ti servono queste parti dei libri precedenti.

- Da N4: il nucleo, cioè i Capitoli da 1 a 4, e i Capitoli da 5 a 8, come N4 indica nel suo percorso verso questo libro. Danno i flussi e la loro dipendenza regolare dal dato iniziale, le funzioni di Bessel, i problemi al contorno su un intervallo con le loro funzioni di Green, e gli sviluppi di Sturm-Liouville.
- Da N8: il suo percorso verso questo libro. Sono i Capitoli 1, 2, 3, 5 e 6, le Sezioni 4.5, 4.6 e da 7.1 a 7.3, e i Capitoli 8 e 12. Danno l'equazione del calore sulla circonferenza, la trasformata di Fourier su $\mathbb{R}^n$ e le distribuzioni temperate. Solo il Capitolo 11 di questo libro usa le distribuzioni temperate in una dimostrazione.
- Da N7: il suo percorso verso N8. Qui si usano gli spazi di Hilbert, il teorema spettrale per operatori compatti e le distribuzioni, i primi due nei Capitoli 7 e 8 e le ultime nel Capitolo 11.
- Da N6: il nucleo, cioè i Capitoli da 1 a 6, e i Capitoli 7, 8, 10 e 11, come N6 indica nel suo percorso verso le equazioni alle derivate parziali. Danno il teorema di Fubini, i mollificatori, gli insiemi compatti in $L^p$, i punti di Lebesgue e le coordinate polari in $\mathbb{R}^n$.
- Da N5: il Capitolo 4, per le stime di Cauchy, e il Capitolo 8, che ha la teoria delle funzioni armoniche nel piano. I Capitoli 3 e 4 di questo libro dimostrano gli stessi risultati in $\mathbb{R}^n$ con altri mezzi.
- Da N2: il laplaciano del Capitolo 6, il teorema della funzione inversa del Capitolo 8, gli integrali dei Capitoli 10, 11 e 14, e il teorema della divergenza del Capitolo 15. Quasi ogni capitolo di questo libro usa il teorema della divergenza.

Tra i prerequisiti ci sono anche A1, A2, F1, F3, G1, N1 e N3, e i volumi della scuola. Prima fai il test della @sec:n9-are-you-ready. Ci vogliono circa 45 minuti. Ogni risposta indica la sezione che insegna l'abilità, così una risposta sbagliata ti dice che cosa leggere prima di iniziare.

## Come è fatto un capitolo

Ogni capitolo ha le stesse parti.

1. Una figura e un problema che il capitolo risolve.
2. Gli obiettivi: che cosa saprai fare dopo il capitolo.
3. I prerequisiti: i capitoli di questo libro e dei libri precedenti che il capitolo usa.
4. Le sezioni. Vedi ogni metodo prima su un problema di cui puoi calcolare a mano la soluzione. Poi vengono le definizioni, i teoremi con le dimostrazioni complete, e altri esempi. Una dimostrazione lunga inizia con il suo piano in passi numerati, e la dimostrazione segue il piano. Un riquadro con il titolo «Attenzione» segnala un errore facile da commettere.
5. Gli algoritmi. Ogni capitolo dà algoritmi con programmi nel linguaggio Go. Esempi sono lo schema upwind, il rilassamento per l'equazione di Laplace, la formula di Kirchhoff con una quadratura e lo schema di Godunov per gli urti. I programmi sono nella cartella `examples/N9` del sorgente del libro, con test che confrontano i loro valori con valori esatti.
6. I riquadri con il titolo «In Lean». Lean è un programma che controlla ogni passo di una dimostrazione. La sua libreria Mathlib contiene il laplaciano, le funzioni armoniche con la formula di Poisson nel disco, e la trasformata di Fourier. Non ha l'equazione del calore, né l'equazione delle onde, né le leggi di conservazione, quindi la maggior parte dei teoremi di questo libro aspetta ancora una dimostrazione formale. Ogni capitolo ha un esercizio in Lean. Il Capitolo 12 di F1 insegna a leggere Lean.
7. «Verifica se hai capito» alla fine di ogni sezione: domande brevi, con le risposte alla fine del capitolo.
8. Le note: la storia delle idee, dove portano nella matematica successiva, e altri libri.
9. Un riepilogo.
10. Gli esercizi, su quattro livelli. Una stella (★) è un uso diretto di una sezione. Due stelle (★★) richiedono una scelta di metodo o due sezioni insieme. Tre stelle (★★★) richiedono un'idea, e alcune hanno un suggerimento. Quattro stelle (★★★★) sono problemi più difficili, alcuni tratti da articoli e libri classici. Ogni esercizio ha una soluzione o un suggerimento alla fine del capitolo.

Alcuni teoremi sono enunciati senza dimostrazione, perché le loro dimostrazioni richiedono strumenti di libri successivi. Il criterio di Wiener per i punti del bordo di un dominio e l'equazione di Lewy senza soluzione sono due esempi. Il testo li segnala tutti e dice dove trovare la dimostrazione. Sei capitoli finiscono con una sezione il cui titolo comincia con «Link». Mostra dove il capitolo incontra un libro fuori dalla chiusura. Questi libri sono C8, *Meccanica classica*, C1, *Analisi numerica*, P4, *Processi stocastici* e N11, *Equazioni ellittiche*. Nessuna sezione successiva di questo libro usa una sezione «Collegamento».

## Come leggere

Le dimostrazioni sono la parte principale di questo libro. Leggi ogni dimostrazione con una matita in mano. Prima di leggere una dimostrazione, prova a trovarne l'idea da solo per qualche minuto. Dopo averla letta, chiudi il libro e riscrivi la dimostrazione con parole tue.

Le parole della fisica ti aiutano a indovinare che cosa è vero, ma non lo dimostrano. Il calore passa dal caldo al freddo, quindi ti aspetti che una temperatura raggiunga il suo massimo all'inizio o sul bordo. Il principio del massimo lo dimostra dall'equazione. Leggi così ogni frase di fisica, come una domanda a cui un teorema dà la risposta.

Controlla una formula in due modi. Sostituiscila nell'equazione e deriva, poi calcola un valore con il programma del capitolo. Alcune soluzioni tornano in più capitoli, e puoi mettere alla prova ogni teorema nuovo su di loro.

- La funzione $|x|^{-1}$ su $\mathbb{R}^3$ privato dello 0. È armonica, e con il fattore $1/(4\pi)$ è il potenziale di una carica puntiforme.
- Il nucleo del calore $K_t(x) = (4\pi t)^{-n/2} e^{-|x|^2/(4t)}$. Ha integrale 1 su $\mathbb{R}^n$ per ogni $t > 0$.
- L'onda $F(x - ct) + G(x + ct)$ sulla retta, con velocità $c > 0$ e due funzioni $F$ e $G$ di classe $C^2$. È una somma di due profili che si muovono senza cambiare forma.
- Il prodotto $e^{-k^2 t}\sin kx$ per $k = 1, 2, \ldots$. Risolve l'equazione del calore su $[0, \pi]$ e si annulla in entrambi gli estremi.
- La funzione $u(x, t) = |x| - t/2$ per $|x| \ge t$ e $x^2/(2t)$ per $|x| \le t$. Risolve $u_t + u_x^2/2 = 0$ con dato iniziale $|x|$. La sua derivata in $x$ è un'onda che si apre a ventaglio.

Fai tre domande su ogni problema nuovo. Esiste una soluzione? È unica? Una piccola variazione dei dati cambia poco la soluzione? Le risposte possono sorprendere. L'equazione del calore sulla retta ha una soluzione non nulla che parte da 0. L'equazione di Laplace con dati di Cauchy può trasformare un errore di ordine $e^{-10}$ in uno di ordine $10^{36}$. Un'equazione non lineare può partire in modo liscio e rompersi in un tempo finito.

## Notazione

$U$ è un aperto di $\mathbb{R}^n$, limitato se il testo non dice altro, $\partial U$ è il suo bordo, e $\nu$ è il versore normale esterno. $\Delta$ è il laplaciano, la somma delle derivate seconde in $x_1, \ldots, x_n$. Scriviamo le derivate anche con gli indici, quindi $u_t = \partial u/\partial t$ e $u_{xx} = \partial^2 u/\partial x^2$. $\nabla u$ è il gradiente nelle variabili spaziali. $U_T = U \times (0, T]$ è un cilindro nello spazio e nel tempo, e $\Gamma_T$ è il suo bordo parabolico, il fondo e i lati. $\omega_n$ è il volume della palla unitaria di $\mathbb{R}^n$, quindi la sfera unitaria ha area $n\omega_n$. $dS$ è la misura di area su una superficie. $M_u(x, r)$ è la media di $u$ sulla sfera di centro $x$ e raggio $r$. Le lettere $g$, $h$ e $f$ sono i valori iniziali o al bordo, una velocità iniziale e una sorgente. La lettera $c$ è la velocità di un'onda. Nel Capitolo 10, $f$ è il flusso.

I segni di tre funzioni sono fissati in tutto il libro. $\Phi$ è la soluzione fondamentale con $-\Delta\Phi = \delta$. In $\mathbb{R}^3$ è $1/(4\pi|x|)$, quindi è positiva. N7 prende una soluzione fondamentale $E$ di $\Delta$ stesso, con $\Delta E = \delta$, quindi $\Phi = -E$. $G(x, y)$ è la funzione di Green di $-\Delta$, ed è sempre non negativa, come la funzione di Green di $-y''$ in N4, Capitolo 7. Gli autovalori $\lambda_1 \le \lambda_2 \le \cdots$ di un aperto limitato sono quelli di $-\Delta$ con valore 0 sul bordo, quindi sono positivi. $N(\lambda)$ è il numero di quelli che sono al più $\lambda$.

La trasformata di Fourier è quella di N8,
$$ \hat{f}(\xi) = \int_{\mathbb{R}^n} f(x)\,e^{-2\pi i x \cdot \xi}\,dx , $$
senza fattore davanti. Quindi la trasformata di $\Delta f$ è $-4\pi^2|\xi|^2 \hat{f}(\xi)$. $K_t$ è il nucleo del calore su $\mathbb{R}^n$, e $H_t$ è il nucleo del calore sulla circonferenza, come in N8. La lettera $H$ senza indice è l'hamiltoniana del Capitolo 9, e $L$ è la sua lagrangiana. $E(t)$ è l'energia di una soluzione all'istante $t$. Un rimando come «N4, Sezione 7.3» indica una sezione di N4.

## Le quattro parti

La parte I, Capitoli 1 e 2, fa i primi passi. Il Capitolo 1 ricava le equazioni modello dalle leggi di bilancio, classifica le equazioni del secondo ordine, e dimostra il teorema di Cauchy-Kovalevskaya per dati analitici. Il Capitolo 2 risolve equazioni del primo ordine seguendo le loro curve caratteristiche. La parte II, Capitoli da 3 a 6, riguarda le tre equazioni modello. Il Capitolo 3 dimostra la proprietà del valor medio e il principio del massimo per le funzioni armoniche. Il Capitolo 4 trova le funzioni di Green, dimostra la formula di Poisson e risolve il problema di Dirichlet con il metodo di Perron. Il Capitolo 5 tratta l'equazione del calore con il suo nucleo, il suo principio del massimo e i limiti dell'unicità. Il Capitolo 6 risolve l'equazione delle onde nelle dimensioni 1, 2 e 3.

La parte III, Capitoli 7 e 8, riguarda i domini con bordo. Il Capitolo 7 separa le variabili, presenta le funzioni di Bessel e le armoniche sferici, e dimostra la legge di Weyl. Il Capitolo 8 dimostra unicità, decadimento e velocità finita con un solo metodo, l'integrale dell'energia. La parte IV, Capitoli da 9 a 11, riguarda le equazioni non lineari e le trasformate. Il Capitolo 9 tratta l'equazione di Hamilton-Jacobi e la formula di Hopf-Lax. Il Capitolo 10 tratta le leggi di conservazione, dove le soluzioni hanno salti e una condizione di entropia sceglie quella giusta. Il Capitolo 11 torna alle equazioni lineari con la trasformata di Fourier, e dimostra che ogni equazione lineare a coefficienti costanti ha una soluzione fondamentale.

## Percorsi di lettura

Puoi leggere il libro in ordine. I percorsi qui sotto sono più brevi. Ogni percorso contiene tutte le sezioni che le sue sezioni usano, e il programma della @fig:n9-chapter-graph lo verifica sezione per sezione.

- Il risultato principale: Capitolo 1, Sezione 2.1, Sezioni da 3.1 a 3.3, e Sezioni 4.1, 4.2 e 4.4. Dopo queste vengono le Sezioni 5.1, 5.2, 5.5 e 5.6, le Sezioni 6.1, 6.2, 6.4 e 6.5, e le Sezioni 8.1, 8.4 e 8.5.
- Il percorso verso N11, *Equazioni ellittiche*: Capitoli 1, 3 e 4, Sezioni 5.1, 5.2 e 5.5, Capitolo 7, e Sezioni da 8.1 a 8.3.
- Il percorso verso N22, *Equazioni di evoluzione*: Capitoli 1, 2 e 3, Sezione 4.1, Capitoli 5 e 6, Sezioni 7.1, 7.5 e 7.6, e Capitoli da 8 a 11.
- Il percorso verso l'equazione di Hamilton-Jacobi in N17, *Calcolo delle variazioni* e verso gli urti in C18, *Meccanica dei continui e campi*: Sezioni da 1.1 a 1.5 e Capitolo 2. Dopo queste vengono le Sezioni 5.1, 5.2, 5.5 e 5.6, e i Capitoli 9 e 10.
- Il percorso verso C15, *Relatività generale* e C23, *Biologia matematica*: Capitoli da 1 a 7. Per C15 aggiungi le Sezioni 8.1, 8.4 e 8.5.
- Un corso di un semestre: Capitoli da 1 a 3 e Sezioni da 4.1 a 4.4, da 5.1 a 5.6 e da 6.1 a 6.6. Dopo queste vengono le Sezioni da 7.1 a 7.5 e da 8.1 a 8.6. Il Capitolo 9 può servire come progetto.
