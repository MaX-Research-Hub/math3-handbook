---
title: Come usare questo libro
source: content/G12-lie-groups/00-front/01-g12-how-to-use.md
source_hash: "37f4a810"
translator: agent
reviewed_by: ""
---

Fai ruotare una sfera attorno al suo centro. Le sue posizioni formano il gruppo $SO(3)$, poiché un giro dopo un altro è ancora un giro. Le posizioni formano anche uno spazio. Vicino a ogni posizione tre numeri descrivono le altre, nessuna posizione manca e un cammino conduce da ognuna a tutte le altre. Il prodotto di due giri dipende in modo liscio da tutti e due. Quali altri spazi sono gruppi in questo modo?

In dimensione 1 c'è solo la circonferenza, e in dimensione 2 solo il toro. In dimensione 3 ce ne sono tre. Sono il toro $T^3$, il gruppo $SO(3)$ e il gruppo $SU(2)$, il cui spazio è la sfera $S^3$. Le dimensioni 4 e 5 hanno ognuna quattro gruppi di questo tipo, e la dimensione 6 ne ha otto. Al tuo elenco potrebbe mancarne uno a cui nessuno ha ancora pensato. Come puoi esserne sicuro?

La risposta è un disegno che puoi tracciare con una matita. Ogni gruppo di Lie compatto e connesso contiene un toro massimale, e il toro dà un reticolo, uno schema regolare di punti. Nel reticolo si trova un insieme finito di vettori, le radici. Il reticolo, le radici e i loro vettori duali determinano il gruppo. Ogni disegno di questo tipo che rispetta poche regole brevi viene da un gruppo. Così una domanda sugli spazi curvi diventa una domanda su insiemi finiti di vettori.

Lo stesso disegno elenca tutti i modi in cui il gruppo agisce per matrici su uno spazio vettoriale complesso. Per $SU(2)$ esiste un'azione irriducibile in ogni dimensione $d = 1, 2, 3, \dots$. Un elemento con autovalori $e^{it}$ e $e^{-it}$ vi agisce con traccia $\sin(dt)/\sin t$. Hermann Weyl trovò la formula che prende il posto di queste frazioni per ogni gruppo compatto e connesso. La classificazione e la formula di Weyl sono il traguardo di questo libro. La @fig:g12-chapter-graph mostra i dodici capitoli del libro in quattro parti e come dipendono l'uno dall'altro.

::: figure fig:g12-chapter-graph {fig=g12-front-chapter-graph width=0.95}
I dodici capitoli di questo libro, con titoli brevi, in riquadri per le quattro parti. I capitoli 1-10 colorati contengono la dimostrazione del traguardo. Una freccia da un capitolo a un altro dice che il secondo capitolo usa il primo. Un capitolo usa anche i capitoli dai quali arriva un cammino di frecce. Sono disegnate solo le frecce che nessun altro cammino di frecce sostituisce. Dei capitoli 6-10, il Capitolo 11 usa solo le Sezioni 8.1-8.5 e 10.4, e queste non usano niente dei capitoli 6, 7 e 9. Così puoi passare dal Capitolo 5, attraverso queste sei sezioni, al Capitolo 11. Il Capitolo 12 usa solo i capitoli 1, 2, 3 e 5.
:::

## Perché leggerlo

Una simmetria di una figura, di un'equazione o di una legge fisica è un elemento di un gruppo. Quando le simmetrie possono variare in modo continuo, il gruppo è un gruppo di Lie. Le rotazioni dello spazio, le trasformazioni della relatività ristretta e le matrici unitarie della meccanica quantistica sono esempi. Sophus Lie vide che un gruppo di questo tipo è quasi determinato dal suo spazio tangente nell'elemento neutro, con una parentesi di Lie. Questo trasforma le domande su uno spazio curvo in algebra lineare.

La prima domanda del libro è quanto sa l'algebra di Lie. Conosce il prodotto vicino all'elemento neutro, con una serie esplicita di parentesi di Lie. Non sa se un laccio nel gruppo si può contrarre a un punto. Questi due fatti insieme danno una risposta completa.

La seconda domanda è come un gruppo agisce sui vettori. Per un gruppo compatto si possono prendere medie su tutto il gruppo. Allora ogni rappresentazione si spezza in irriducibili, e ogni funzione continua sul gruppo è limite di somme delle suoi coefficienti matriciali. È di nuovo la serie di Fourier, con matrici al posto dei numeri $e^{int}$.

Quando avrai finito il libro saprai:

- trovare l'algebra di Lie, la dimensione, le componenti e il centro di un gruppo di matrici;
- moltiplicare due esponenziali con la formula di Baker-Campbell-Hausdorff, e dire quanto è grande l'errore;
- decidere quando un sottogruppo è un gruppo di Lie e quando un quoziente è una varietà;
- calcolare i gruppi fondamentali dei gruppi classici;
- passare da un omomorfismo di algebre di Lie a un omomorfismo di gruppi, e dire quando questo non è possibile;
- integrare su un gruppo, trovare la sua funzione modulare ed estrarre una rotazione casuale con legge uniforme;
- spezzare una rappresentazione di $SU(2)$ o $SO(3)$ in irriducibili con i caratteri;
- sviluppare una funzione su un gruppo compatto nei coefficienti matriciali, e usarli per studiare un cammino casuale;
- trovare un toro massimale, le radici e il gruppo di Weyl di un gruppo compatto;
- calcolare caratteri e dimensioni con le formule di Weyl;
- leggere un gruppo compatto dal suo dato radicale, ed elencare tutti i gruppi compatti e connessi con una data algebra di Lie;
- fattorizzare una matrice con le decomposizioni di Cartan, Iwasawa e Bruhat;
- decidere quando un insieme di reticoli in $\mathbb{R}^n$ ha chiusura compatta, e dimostrare che $SL(n, \mathbb{Z})$ ha covolume finito in $SL(n, \mathbb{R})$.

## A chi è destinato questo libro

Il libro è per studenti del primo anno di un programma di dottorato che conoscono varietà, rivestimenti, algebre di Lie semisemplici e operatori compatti. È anche per adulti che studiano da autodidatti. N26 Analisi armonica astratta, N42 Teoria ergodica liscia e rigidità, T11 Forme automorfe, C16 Teoria quantistica dei campi e X8 Dinamica omogenea partono da esso.

Non servono la geometria riemanniana, la geometria algebrica o le rappresentazioni dei gruppi finiti. Servono queste parti di libri precedenti.

- Da G4 Varietà: capitoli 1-5, 8, 9, 11 e 12, e le Sezioni 10.5 e 10.6 sul grado di un'applicazione. Il Capitolo 12, sui gruppi di Lie, è quello più usato.
- Da G5 Topologia algebrica: capitoli 1, 2 e 4, con il gruppo fondamentale, i rivestimenti e il rivestimento universale.
- Da A9 Algebre di Lie: tutti e dodici i capitoli. I capitoli 1-6 si usano fin dall'inizio, e i capitoli 7-12 dal Capitolo 8 di questo libro in poi. Questo libro non dimostra di nuovo ciò che A9 dimostra sulle radici.
- Da N6 Misura: capitoli 1-8, 11 e 12, con il teorema di Fubini, il cambio di variabili e le misure di Radon.
- Da N7 Analisi funzionale: capitoli 2, 3, 9 e 10, con il teorema spettrale per operatori autoaggiunti compatti.
- Da N3 Analisi reale: il teorema di Ascoli e il teorema di Stone-Weierstrass.
- Da A2, A4 e A6: il teorema spettrale e la decomposizione polare di una matrice, i sottogruppi di $\mathbb{Z}^n$ con le loro basi, e il lemma di Schur.

La catena dei prerequisiti comprende anche A1, A3, F1, F3, G1, N1 e N2, e volumi scolastici. Fai prima il test @sec:g12-are-you-ready. Richiede circa 70 minuti. Ogni risposta indica la sezione che insegna l'abilità, quindi una risposta sbagliata ti dice che cosa leggere prima di iniziare.

## Come è fatto un capitolo

Ogni capitolo ha le stesse parti.

1. Una figura e un problema che il capitolo risolve. La maggior parte di questi problemi riguarda rotazioni, matrici piccole o numeri che si possono calcolare.
2. Obiettivi: che cosa saprai fare dopo il capitolo.
3. Prerequisiti: i capitoli di questo libro e di libri precedenti che il capitolo usa.
4. Le sezioni. Un'idea si vede prima sulla circonferenza, su $SU(2)$ e $SO(3)$, o sul gruppo delle applicazioni $x \mapsto ax + b$. Poi vengono $U(n)$ e gli altri gruppi classici, e il gruppo generale arriva per ultimo. I teoremi hanno dimostrazioni complete, e una dimostrazione lunga inizia con il suo piano in parole. Un riquadro con il titolo «Attenzione» segnala un errore facile da commettere.
5. Algoritmi. Ogni capitolo dà algoritmi con programmi nel linguaggio Go. Esempi sono la serie di parentesi di Lie per un prodotto, una rotazione casuale, i caratteri di un gruppo compatto e il vettore più corto di un reticolo. I programmi si trovano nella cartella `examples/G12` del codice sorgente del libro, con test che confrontano i loro valori con valori esatti.
6. Lean. Lean è un programma al computer che controlla ogni passo di una dimostrazione. La sua libreria Mathlib contiene l'algebra di Lie di un gruppo di Lie, la misura di Haar con la funzione modulare e i sistemi di radici. Non contiene l'applicazione esponenziale di un gruppo di Lie né il teorema di Peter e Weyl, così la maggior parte dei teoremi di questo libro attende ancora una dimostrazione formale. Ogni capitolo ha un esercizio in Lean. F1, Capitolo 12 insegna a leggere Lean.
7. «Verifica se hai capito» alla fine di ogni sezione: domande brevi, con le risposte alla fine del capitolo.
8. Note: la storia delle idee, dove portano nella matematica successiva, e altri libri.
9. Un riassunto.
10. Esercizi su una scala di quattro livelli. Una stella (★) è un uso diretto di una sezione. Due stelle (★★) richiedono una scelta di metodo o due sezioni insieme. Tre stelle (★★★) richiedono un'idea, e alcune hanno un suggerimento. Quattro stelle (★★★★) sono problemi più difficili, molti dei quali tratti dagli articoli originali. Ogni esercizio ha una soluzione o un suggerimento alla fine del suo capitolo.

Alcuni teoremi sono enunciati senza dimostrazione, perché le loro dimostrazioni richiedono altri strumenti. Il teorema di Gleason-Yamabe sui gruppi senza sottogruppi piccoli è uno di essi. Il teorema di Borel-Weil è un altro nella sua forma usuale con sezioni olomorfe. La Sezione 9.8 dimostra una forma che parla solo di funzioni sul gruppo. Il teorema del valore medio di Siegel nella Sezione 12.6 è enunciato per ogni $n$ e dimostrato per $n = 2$. La classificazione nella Sezione 10.6 usa il teorema di Serre per quattro tipi eccezionali, e A9 enuncia quel teorema senza dimostrazione. Il testo contrassegna ognuno di essi e dice dove trovare la sua dimostrazione. Le ultime sezioni dei capitoli 6 e 11 mostrano dove il capitolo incontra un libro fuori dalla catena dei prerequisiti. Questi libri sono A8 Rappresentazioni dei gruppi finiti e G8 Geometria riemanniana. La Sezione 12.10 guarda in avanti allo stesso modo a G30 Reticoli e rigidità. Nessuna altra sezione di questo libro usa uno di questi tre libri.

## Come leggere

Leggi con una matita in mano, e prova ogni enunciato su un gruppo piccolo. Un teorema sui gruppi di Lie ha almeno tre ipotesi che possono mancare, quindi fatti tre domande.

Prima, il gruppo è connesso? L'algebra di Lie vede solo la componente dell'identità. $O(3)$ e $SO(3)$ hanno la stessa algebra di Lie.

Seconda, il gruppo è semplicemente connesso? Se lo è, ogni omomorfismo di algebre di Lie viene da un omomorfismo di gruppi. $SU(2)$ è semplicemente connesso e $SO(3)$ no, e la maggior parte degli errori di segno deriva da questa differenza.

Terza, il gruppo è compatto? Per un gruppo compatto si possono prendere medie, e l'applicazione esponenziale di uno connesso è suriettiva. Tutte e due le cose possono fallire per $SL(2, \mathbb{R})$.

Alcuni gruppi tornano in molti capitoli. Verifica ogni nuovo teorema su di essi.

- La circonferenza $U(1)$ e il toro $T^n$, dove il libro diventa la teoria delle serie di Fourier e dei reticoli.
- $SU(2)$ e $SO(3)$, i più piccoli gruppi compatti e connessi non abeliani.
- $SU(3)$ con le sue sei radici, il più piccolo gruppo semplice per cui il disegno ha dimensione 2.
- Il gruppo delle applicazioni $x \mapsto ax + b$ con $a > 0$, le cui misure di Haar a sinistra e destra differiscono.
- Il gruppo di Heisenberg delle matrici triangolari $3 \times 3$ con $1$ sulla diagonale, per cui la serie di parentesi di Lie si ferma dopo una parentesi.
- $SL(2, \mathbb{R})$, che muove il piano iperbolico, e il suo sottogruppo $SL(2, \mathbb{Z})$.

## Notazione

$G$ è un gruppo di Lie con elemento neutro $e$ e algebra di Lie $\mathfrak{g}$, e ogni enunciato dice se $G$ è connesso o compatto. $G_0$ è la componente di $e$. $H$ è un sottogruppo chiuso, $K$ un gruppo compatto e $T$ un toro, con algebre $\mathfrak{h}$, $\mathfrak{k}$ e $\mathfrak{t}$. Come in G4, la parentesi di Lie di $\mathfrak{g}$ viene dai campi vettoriali invarianti a sinistra. Per matrici è $XY - YX$. $\mathrm{Ad}$ e $\mathrm{ad}$ sono le rappresentazioni aggiunte di $G$ e di $\mathfrak{g}$.

I libri differiscono nel nome dei gruppi simplettici. Qui $Sp(n)$ è il gruppo compatto delle matrici $n \times n$ quaternioniche unitarie, così $Sp(1)$ è $SU(2)$. I gruppi $Sp(2n, \mathbb{R})$ e $Sp(2n, \mathbb{C})$ conservano una forma alternante, e il numero nel nome è la dimensione della matrice.

$\mu_G$ è una misura di Haar a sinistra su $G$, e ha massa totale 1 se $G$ è compatto. La funzione modulare $\Delta_G$ è definita da
$$ \mu_G(Ag) = \Delta_G(g)\,\mu_G(A) . $$
Alcuni libri scrivono $\Delta_G$ per l'inverso di questa funzione. $V_m$ è la rappresentazione irriducibile di $SU(2)$ di dimensione $m + 1$, e $\chi_V$ è il carattere di $V$.

Le radici di un gruppo compatto $G$ con un toro massimale $T$ sono reali su $i\mathfrak{t}$, come in A9. Così $e^\lambda$ è il carattere di $T$ con $e^\lambda(\exp H) = e^{\lambda(H)}$ per $H \in \mathfrak{t}$. $X^*(T)$ è il reticolo di questi pesi $\lambda$, e $X_*(T)$ è il reticolo duale in $i\mathfrak{t}$. $\Phi$ è l'insieme delle radici, $\alpha^\vee$ è la coradice di $\alpha$, $W$ è il gruppo di Weyl e $\rho$ è metà della somma delle radici positive. $V(\lambda)$ è la rappresentazione irriducibile di peso massimo $\lambda$, che A9 indica con $L(\lambda)$.

Un rimando come «A9, Sezione 12.6» indica una sezione di A9.

## Le quattro parti

Parte I, capitoli 1-4, riguarda un gruppo di Lie e la sua algebra di Lie. Il Capitolo 1 presenta i gruppi classici, le loro componenti e la rappresentazione aggiunta. Il Capitolo 2 trova il prodotto di due esponenziali con parentesi di Lie. Il Capitolo 3 dimostra che ogni sottogruppo chiuso è un gruppo di Lie e che le sue classi laterali formano una varietà. Il Capitolo 4 dice quali applicazioni e quali sottogruppi vengono dall'algebra.

Parte II, capitoli 5-7, riguarda l'integrazione e le rappresentazioni. Il Capitolo 5 costruisce la misura che un gruppo conserva, e prende medie su un gruppo compatto. Il Capitolo 6 trova tutte le rappresentazioni di $SU(2)$ e $SO(3)$. Il Capitolo 7 dimostra il teorema di Peter e Weyl, la serie di Fourier di un gruppo compatto.

Parte III, capitoli 8-10, dimostra il traguardo. Il Capitolo 8 mostra che tutti i tori massimali di un gruppo compatto e connesso sono coniugati, e trova le radici e il gruppo di Weyl. Il Capitolo 9 calcola l'integrale sul gruppo con un integrale sul toro, e ne segue la formula dei caratteri di Weyl. Il Capitolo 10 classifica i gruppi con i loro dati radicali, e costruisce il gruppo $G_2$ dagli ottonioni.

Parte IV, capitoli 11 e 12, lascia i gruppi compatti. Il Capitolo 11 fattorizza un gruppo semisemplice in un gruppo compatto, un gruppo di matrici diagonali e un gruppo di matrici triangolari. Il Capitolo 12 studia i sottogruppi discreti con un quoziente di volume finito. Il suo esempio principale è $SL(n, \mathbb{Z})$, e il criterio di Mahler dice quali insiemi di reticoli hanno chiusura compatta.

## Percorsi di lettura

Puoi leggere il libro in ordine. I percorsi seguenti sono più corti. Ogni percorso contiene ogni sezione che le sue sezioni usano, e il programma della @fig:g12-chapter-graph lo verifica sezione per sezione. Due dimostrazioni usano inoltre il risultato di un esercizio. La dimostrazione nella Sezione 3.7 usa l'@exr:gliea-un-quotient, e quella nella Sezione 12.7 usa l'@exr:mahl-cocompact.

- Il traguardo. Per le parti I e II leggi le Sezioni 1.1-1.7, 2.1-2.6, 3.1-3.8, 4.1-4.6 e 4.8. Prosegui con le Sezioni 5.1-5.3, 5.5, 5.6, 6.1-6.3, 7.1-7.4 e 7.6. Per la Parte III leggi le Sezioni 8.1-8.8, 9.1-9.6 e 10.1-10.7.
- Analisi armonica sui gruppi compatti, senza radici. Leggi le Sezioni 1.1-1.7, 2.1-2.7, 3.1-3.8, 4.1-4.4 e 4.8. Poi leggi le Sezioni 5.1-5.4, 5.6, 6.1-6.4, 7.1-7.6 e 7.9.
- Il percorso verso N26 Analisi armonica astratta. Leggi le Sezioni 1.1-1.7, 2.1-2.6, 3.1-3.8, 4.1-4.4, 4.8 e 5.1-5.6. Poi leggi le Sezioni 6.1-6.4, 6.6, 6.7, 7.1-7.4, 7.6-7.8, 8.1-8.5, 10.4 e 11.1-11.6.
- Il percorso verso X8 Dinamica omogenea e G30 Reticoli e rigidità. Leggi le Sezioni 1.1-1.7, 2.1-2.6, 3.1-3.8 e 4.1-4.4. Poi leggi le Sezioni 5.1-5.6, 8.1-8.5, 10.4, 11.1-11.7 e 12.1-12.8.
- Il percorso verso T11 Forme automorfe: capitoli 1-7, le Sezioni 8.1-8.5 e 10.4, e i capitoli 11 e 12.
- Il percorso verso C16 Teoria quantistica dei campi: capitoli 1-10, e le Sezioni 11.1-11.4 e 11.8.
- Il percorso verso N42 Teoria ergodica liscia e rigidità. Leggi le Sezioni 1.1-1.6, 2.1-2.5, 3.1, 3.2 e 3.4-3.6. Poi leggi le Sezioni 5.1-5.3 e 5.5.
- Un corso di un semestre. Inizia con le Sezioni 1.1-1.8, 2.1-2.6, 3.1-3.8, 4.1-4.4 e 4.8. Poi vengono le Sezioni 5.1-5.6, 6.1-6.4, 7.1-7.4, 7.6, 8.1-8.8 e 9.1-9.6.
