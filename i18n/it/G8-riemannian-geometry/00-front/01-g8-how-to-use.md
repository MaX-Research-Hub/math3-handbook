---
title: Come usare questo libro
source: content/G8-riemannian-geometry/00-front/01-g8-how-to-use.md
source_hash: "103ba9a8"
translator: agent
reviewed_by: ""
---

Vivi in uno spazio di tre dimensioni senza bordo e senza punti mancanti, e la luce percorre i suoi cammini più brevi. Non puoi lasciare questo spazio e non puoi vederlo dall'esterno. Che cosa puoi scoprire sulla sua forma complessiva?

Fai un solo tipo di misura. Da un punto invii un sottile cono di luce e misuri l'area della sua sezione trasversale a una piccola distanza $t$. Nello spazio ordinario quest'area è una costante per $t^2$. Qui è sempre più piccola, in ogni punto e in ogni direzione. È l'area ordinaria moltiplicata per un fattore $1 - ct^2 + \cdots$, dove $c$ dipende dal punto e dalla direzione. In tutte le tue misure $c$ è almeno $1/3$.

Esiste uno spazio con $c = 1/3$ ovunque, la sfera $S^3$ di raggio 1 in $\mathbb{R}^4$. Il fattore lì è $(\sin t/t)^2$, che vale 0.9967 per $t = 0.1$. Il tuo spazio potrebbe avere una forma diversa da una sfera, e hai misurato solo vicino a ogni punto. Può continuare all'infinito?

No. Due punti dello spazio non hanno mai distanza maggiore di $\pi$. Lo spazio è compatto. Esiste inoltre un numero $N$ tale che ogni cammino chiuso, percorso $N$ volte, si può contrarre a un punto. Questo è il teorema di Bonnet-Myers, la pietra miliare di questo libro. La sfera $S^3$ mostra che il numero $\pi$ è ottimale. Il teorema richiede inoltre un unico limite $c \ge 1/3$ per tutti i punti. Esistono spazi completi che continuano all'infinito e hanno comunque $c > 0$ ovunque, con $c$ vicino a 0 in lontananza. La @fig:g8-chapter-graph mostra i dodici capitoli del libro in quattro parti e come dipendono l'uno dall'altro.

::: figure fig:g8-chapter-graph {fig=g8-front-chapter-graph width=0.95}
I dodici capitoli di questo libro, con titoli brevi, in riquadri per le quattro parti. I Capitoli da 1 a 7 evidenziati contengono la dimostrazione della pietra miliare. Una freccia da un capitolo a un altro significa che il secondo capitolo usa il primo. Un capitolo usa anche i capitoli dai quali arriva un cammino di frecce, quindi ognuno dei Capitoli da 8 a 12 richiede il Capitolo 7 e i capitoli che lo precedono. Spesso un capitolo usa solo alcune sezioni di quello da cui dipende, e i percorsi di lettura più avanti ne tengono conto. Sono disegnate solo le frecce che nessun altro cammino di frecce rende superflue.
:::

## Perché leggerlo

Una metrica riemanniana dà a ogni spazio tangente di una varietà un prodotto scalare e quindi misura lunghezze e angoli. Tutto il resto in questo libro viene da qui: le rette, la distanza, il volume e la curvatura. La relatività generale usa le stesse idee per lo spazio e il tempo. Un braccio robotico, un insieme di immagini o una famiglia di distribuzioni di probabilità è spesso uno spazio curvo, e una media o un cammino più breve al suo interno richiede gli strumenti di questo libro.

La domanda principale del libro va dal piccolo al grande. La curvatura è un numero che puoi calcolare vicino a un punto. Che cosa dice sullo spazio intero? La curvatura positiva chiude uno spazio. La curvatura mai positiva lo distende, in modo che il suo rivestimento universale sia una copia di $\mathbb{R}^n$. Una curvatura compresa tra due limiti rende i suoi triangoli più sottili o più grassi di quelli di uno spazio noto. La curvatura costante lascia solo un elenco di quozienti di tre modelli.

Quando avrai finito il libro, potrai:

- costruire metriche con prodotti, quozienti, submersioni e prodotti distorti, e su gruppi di Lie;
- derivare sezioni di un fibrato vettoriale, trasportare vettori lungo curve e calcolare la connessione di Levi-Civita;
- trovare geodetiche dalla loro equazione, dalla simmetria e dalle submersioni;
- calcolare la curvatura sezionale, di Ricci e scalare a mano e con un programma;
- usare i campi di Jacobi per trovare punti coniugati e confrontare volumi;
- stabilire se una varietà è completa e trovare geodetiche minime;
- dimostrare i teoremi di Bonnet-Myers e di Synge;
- descrivere una varietà a curvatura non positiva con il suo rivestimento universale e il suo gruppo fondamentale;
- confrontare i triangoli con quelli di uno spazio modello, con i teoremi di Rauch e Toponogov;
- elencare gli spazi a curvatura costante come quozienti di tre modelli;
- calcolare la curvatura e i sottospazi piatti massimali di uno spazio simmetrico;
- trasformare un limite sulla curvatura in un limite su forme armoniche, campi di Killing e autovalori.

## A chi è destinato questo libro

Il libro è destinato a studenti del primo anno di una laurea magistrale che conoscono varietà, superfici e gruppo fondamentale. È adatto anche a chi studia in autonomia. G11 Classi caratteristiche, C15 Relatività generale e i volumi di ricerca G20, G30, G44, N21 e N34 partono da questo libro.

Non sono necessarie connessioni, analisi funzionale o equazioni alle derivate parziali. Servono queste parti di libri precedenti.

- Da G4 Varietà: Capitoli da 1 a 10, Sezioni 11.1-11.4 e Capitolo 12. I campi tensoriali, la derivata di Lie e i campi di Killing nel Capitolo 7 e i gruppi di Lie nel Capitolo 12 sono i più usati.
- Da G3 Curve e superfici: il percorso che porta a questo libro, Capitoli da 3 a 10 e 12. G3 tratta geodetiche, curvatura e il teorema di Gauss-Bonnet per le superfici. Questo libro introduce ognuno di questi argomenti a partire dal caso delle superfici e non riprende quel caso.
- Da G5 Topologia algebrica: Capitoli da 1 a 5. Danno il gruppo fondamentale, i sollevamenti, il rivestimento universale e l'elenco delle superfici compatte. La Sezione 9.7 contiene un fatto supplementare che descrive il primo gruppo di coomologia con omomorfismi.
- Da N3 Analisi reale: i teoremi del Capitolo 8 sulle equazioni differenziali e il teorema delle funzioni implicite nel Capitolo 11.
- Da G1 Topologia: le applicazioni proprie e il teorema di Ascoli nella Sezione 12.5.
- Da A2 Algebra lineare avanzata: la segnatura di una forma, la contrazione dei tensori e la stella di Hodge.

Tra i volumi che questo libro presuppone ci sono anche A1, A3, A4, F1, F3, N1 e N2, e i volumi per la scuola. Fai prima il test @sec:g8-are-you-ready. Richiede circa 60 minuti. Ogni risposta indica la sezione che insegna l'abilità corrispondente, quindi una risposta sbagliata ti dice che cosa leggere prima di iniziare.

## Come si svolge un capitolo

Ogni capitolo ha le stesse parti.

1. Una figura e un problema che il capitolo risolve. Spesso il problema è il caso di una superficie che conosci da G3, con una domanda a cui una superficie non può rispondere.
2. Obiettivi: che cosa potrai fare dopo il capitolo.
3. Prerequisiti: i capitoli di questo libro e di libri precedenti che il capitolo usa.
4. Le sezioni. Un'idea viene prima illustrata sulla sfera, sul piano piatto e sul piano iperbolico. Poi seguono le definizioni, i teoremi con dimostrazioni complete e esempi in cui la curvatura non è costante. Una dimostrazione lunga inizia con il suo piano in parole. Un riquadro intitolato «Attenzione» segnala un errore facile da commettere.
5. Algoritmi. Ogni capitolo dà algoritmi, con programmi nel linguaggio Go. Esempi: la curvatura di una metrica data da una funzione, i punti coniugati di un ellissoide, una curva che si accorcia fino a diventare una geodetica e la media di matrici definite positive. I programmi stanno nella cartella `examples/G8` del codice sorgente del libro, con test che confrontano i risultati con valori esatti.
6. Lean. Lean è un programma che verifica ogni passo di una dimostrazione. La sua libreria Mathlib contiene metriche riemanniane, la lunghezza di cammini, derivate covarianti e la loro torsione, e applicazioni di rivestimento. Non contiene il tensore di curvatura né geodetiche di una varietà riemanniana, quindi la maggior parte dei teoremi di questo libro attende ancora una dimostrazione formale. Ogni capitolo ha un esercizio in Lean. F1, Capitolo 12 insegna a leggere il Lean.
7. «Verifica se hai capito» alla fine di ogni sezione: domande brevi, con le risposte alla fine del capitolo.
8. Note: la storia delle idee, dove portano nella matematica successiva, e altri libri.
9. Un riepilogo.
10. Esercizi su una scala di quattro livelli. Una stella (★) è un uso diretto di una sezione. Due stelle (★★) richiedono una scelta di metodo o due sezioni insieme. Tre stelle (★★★) richiedono un'idea, e alcune hanno un suggerimento. Quattro stelle (★★★★) sono problemi più difficili, molti dei quali tratti dagli articoli originali. Ogni esercizio ha una soluzione o un suggerimento alla fine del capitolo.

Alcuni teoremi sono enunciati senza dimostrazione, perché le loro dimostrazioni richiedono altri strumenti. Il teorema di Hodge sulle forme armoniche è uno di essi, e l'altro è il teorema secondo cui le isometrie di una varietà formano un gruppo di Lie. Il testo lo dice ogni volta e indica dove trovare la dimostrazione. Sei capitoli terminano con una sezione il cui titolo inizia con «Collegamento». Mostra dove il capitolo incontra un libro che questo non presuppone. Questi libri sono G11 Classi caratteristiche, C8 Meccanica classica, G17 Teoria geometrica dei gruppi, G41 Geometria del confronto, G31 Varietà iperboliche a 3 dimensioni e G12 Gruppi di Lie. Nessuna sezione successiva di questo libro usa una sezione di questo tipo.

## Come leggere

Leggi con una matita in mano e calcola in due modi. Una formula con indici ti dice come calcolare, e una formula senza indici ti dice che cosa è l'oggetto. Quando il testo ne dà una, scrivi l'altra per la sfera unitaria di dimensione 2. Gli errori con il tensore di curvatura sono quasi sempre errori di segno, e la sfera li rivela, poiché la sua curvatura deve risultare $+1$.

Per ogni teorema che ha un'ipotesi sulla curvatura, poni tre domande.

Primo, quale curvatura è? Un limite sulla curvatura sezionale riguarda ogni piano e controlla i triangoli. Un limite sulla curvatura di Ricci riguarda una media sui piani che contengono una data direzione. Controlla i volumi, i diametri e le 1-forme chiuse. Un limite sulla curvatura scalare dice molto meno.

Secondo, dove si usa la completezza? La semisfera superiore aperta ha la stessa curvatura della sfera e non è compatto. Quasi ogni teorema dal Capitolo 7 in poi non vale per esso.

Terzo, per quale spazio l'enunciato è ottimale? Lì vedi ogni disuguaglianza della dimostrazione diventare un'uguaglianza.

Alcuni spazi ricorrono in molti capitoli. Verifica ogni nuovo teorema su di essi.

- La sfera $S^n$, il toro piatto $T^n$ e lo spazio iperbolico $\mathbb{H}^n$, con curvature 1, 0 e $-1$.
- Il prodotto $S^1 \times S^2$. La sua curvatura di Ricci è almeno 0 e il suo gruppo fondamentale è infinito, quindi sta al confine della pietra miliare.
- Il paraboloide $z = x^2 + y^2$, che è completo con curvatura positiva e non è compatto.
- Lo spazio proiettivo complesso $\mathbb{C}P^n$ con $n \ge 2$, le cui curvature sezionali riempiono l'intervallo da 1 a 4.
- Il gruppo $SU(2)$ e lo spazio delle matrici definite positive, dove la geometria diventa algebra.

## Notazione

$(M, g)$ è una varietà riemanniana connessa di dimensione $n$ senza bordo, e ogni enunciato precisa se è completa o compatta. $\langle X, Y \rangle$ è $g(X, Y)$ e $|X|$ è la lunghezza di $X$. $\mathfrak{X}(M)$ è lo spazio dei campi vettoriali e $\Gamma(E)$ lo spazio delle sezioni di un fibrato $E$. $\nabla_X Y$ è una derivata covariante, e $D_t$ è la derivata covariante lungo una curva. Dalla Sezione 2.7 in poi, $\nabla$ è la connessione di Levi-Civita. $\nabla f$ è il gradiente di una funzione, che G4 scrive $\operatorname{grad} f$. Una somma su un indice che appare una volta in alto e una volta in basso è scritta senza simbolo di sommatoria.

I libri differiscono nel segno del tensore di curvatura. Qui
$$ R(X, Y)Z = \nabla_X\nabla_Y Z - \nabla_Y\nabla_X Z - \nabla_{[X, Y]}Z , \qquad K(u, v) = \frac{\langle R(u, v)v, u \rangle}{|u|^2|v|^2 - \langle u, v \rangle^2} , $$
e la sfera unitaria ha $K = 1$. Il libro di do Carmo ha il segno opposto per $R$ e lo stesso $K$. $\mathrm{Ric}(Y, Z)$ è la traccia dell'applicazione $X \mapsto R(X, Y)Z$, e $\mathrm{scal}$ è la traccia di $\mathrm{Ric}$, quindi la sfera unitaria ha $\mathrm{Ric} = (n - 1)g$ e $\mathrm{scal} = n(n - 1)$.

$\exp_p$ è l'applicazione esponenziale in $p$, e $d(p, q)$ è la distanza riemanniana. $J$ è un campo di Jacobi lungo una geodetica $\gamma$. La funzione $\mathrm{sn}_k$ risolve $f'' + kf = 0$ con $f(0) = 0$ e $f'(0) = 1$. È $\sin t$ per $k = 1$, $t$ per $k = 0$ e $\sinh t$ per $k = -1$. $M_k^n$ è lo spazio modello di dimensione $n$ e curvatura $k$.

Come in G4, $\Delta f$ è la divergenza di $\nabla f$, quindi $\Delta = \sum_i \partial_i^2$ su $\mathbb{R}^n$. Il laplaciano di Hodge sulle forme è $\Delta_H = d\delta + \delta d$. Ha il segno opposto sulle funzioni, $\Delta_H f = -\Delta f$. Un rimando come «G4, Sezione 7.7» indica una sezione di G4.

## Le quattro parti

Parte I, Capitoli da 1 a 3, costruisce gli strumenti. Il Capitolo 1 presenta molte metriche, la maggior parte su varietà che nessuna figura in $\mathbb{R}^3$ mostra. Il Capitolo 2 trova l'unico modo naturale di derivare un campo vettoriale su una varietà riemanniana. Il Capitolo 3 studia le geodetiche: il flusso che formano, l'applicazione esponenziale e la dimostrazione che le geodetiche brevi sono curve minime.

Parte II, Capitoli da 4 a 6, riguarda la curvatura e la completezza. Il Capitolo 4 definisce il tensore di curvatura e le sue tracce, le calcola per gli esempi del Capitolo 1 e dimostra il teorema di Gauss-Bonnet per ogni metrica su una superficie compatta. Il Capitolo 5 misura la rapidità con cui le geodetiche si allontanano, con l'equazione di Jacobi. Il Capitolo 6 dimostra il teorema di Hopf-Rinow: in una varietà completa una geodetica minima unisce due punti qualsiasi.

Parte III, Capitoli da 7 a 9, passa dalla curvatura alla topologia. Il Capitolo 7 dimostra la pietra miliare con la variazione seconda della lunghezza. Il Capitolo 8 dimostra il teorema di Cartan-Hadamard per la curvatura mai positiva e ricava che cosa dice sul gruppo fondamentale. Il Capitolo 9 confronta i triangoli con quelli di uno spazio modello e dimostra un teorema della sfera.

Parte IV, Capitoli da 10 a 12, tratta tre argomenti. Il Capitolo 10 elenca gli spazi a curvatura costante. Il Capitolo 11 studia gli spazi con una simmetria in ogni punto. Usa anche il Capitolo 8. Il Capitolo 12 conta le forme armoniche e i campi di Killing con il metodo di Bochner, e usa le varietà piatte del Capitolo 10. Puoi leggere i Capitoli 11 e 12 in qualsiasi ordine.

## Percorsi di lettura

Puoi leggere il libro in ordine. I percorsi seguenti sono più brevi. Ogni percorso contiene ogni sezione necessaria a quelle indicate, e il programma della @fig:g8-chapter-graph lo verifica sezione per sezione.

- La pietra miliare: Sezioni 1.1-1.3, 1.5, 1.6, 2.1-2.5, 2.7 e 3.1-3.5. Poi leggi le Sezioni 4.1-4.4, 4.6, 5.1-5.4, 6.1-6.3, 6.6, 7.1, 7.2 e 7.6.
- Il percorso verso G11 Classi caratteristiche: Capitoli 1 e 2, e Sezioni 3.1-3.5, 4.1-4.4 e 4.6-4.9.
- Il percorso verso G20 Flussi geometrici e G41 Geometria del confronto: Capitoli da 1 a 10 e 12.
- Il percorso verso N21 Trasporto ottimo: Capitoli da 1 a 7. Per N34 Superfici minime e teoria min-max e per G44 Superfici minime e curvatura scalare, leggi anche le Sezioni 12.1-12.3 e 12.6-12.8.
- Il percorso verso G30 Reticoli e rigidezza e G31 Varietà iperboliche a 3 dimensioni: Capitoli da 1 a 8, 10 e 11.
- Il percorso verso C15 Relatività generale: Capitoli da 1 a 5, e Sezioni 6.1-6.3 e 7.1-7.3.
- Un corso di un semestre: Sezioni 1.1-1.8, 2.1-2.5, 2.7, 2.8 e 3.1-3.7 per gli strumenti. Poi seguono le Sezioni 4.1-4.6, 4.8, 5.1-5.7, 6.1-6.4, 6.6 e 6.7. Infine le Sezioni 7.1-7.3, 7.6-7.8 e 8.1-8.3.
