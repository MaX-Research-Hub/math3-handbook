---
title: Come usare questo libro
source: content/G2-classical-geometry/00-front/01-g2-how-to-use.md
source_hash: "12af7f53"
translator: agent
reviewed_by: ""
---

Prendi un triangolo disegnato su carta e spostalo in un'altra posizione sulla pagina senza cambiarne le dimensioni e la forma. Puoi farlo con al massimo tre pieghe della carta, e ogni piega è una riflessione rispetto a una retta. Prendi un triangolo disegnato su una sfera e spostalo nello stesso modo: anche qui bastano tre riflessioni rispetto a grandi circonferenze massime. Nel piano iperbolico, dove gli angoli di un triangolo hanno somma minore di $\pi$, vale lo stesso enunciato. Felix Klein propose nel 1872 questa idea: una geometria è un insieme dotato di un gruppo di moti, e i teoremi della geometria sono le proprietà che i moti conservano. Questo libro segue il suo programma. Studia il piano e lo spazio euclidei con i loro gruppi di isometrie, la geometria affine e proiettiva con i loro gruppi più ampi, e la sfera e il piano iperbolico con gruppi di matrici $3 \times 3$. Si conclude con il teorema secondo cui ogni isometria del piano euclideo, della sfera e del piano iperbolico è un prodotto di al massimo tre riflessioni, dimostrato una volta per tutte e tre. La @fig:g2-chapter-graph mostra i dodici capitoli e come dipendono gli uni dagli altri.

::: figure fig:g2-chapter-graph {fig=g2-front-chapter-graph width=0.95}
I dodici capitoli di questo libro con titoli brevi, colorati per parte. Una freccia da un capitolo a un altro dice che il secondo capitolo usa direttamente il primo. La fila in alto va dagli assiomi del piano al modello dell'iperboloide. La fila centrale contiene i gruppi dei motivi e i capitoli di geometria affine, e la fila inferiore attraversa la geometria proiettiva fino al programma di Erlangen.
:::

## Perché leggerlo

La geometria è la parte più antica della matematica che viene ancora insegnata nella forma dei suoi primi libri. Gli Elementi di Euclide sono stati il modello di una dimostrazione per duemila anni. Nel XIX secolo il modello si ruppe: i geometri trovarono piani in cui il postulato delle parallele non vale, piani con punti all'infinito e piani con un numero finito di punti. Questo libro racconta ciò che è uscito da quella rottura. Gli strumenti sono quelli di A2 e A3: matrici, forme quadratiche e gruppi.

Questi strumenti hanno usi anche fuori dalla matematica. Un cristallo ha uno dei 230 gruppi di simmetrie, e i 17 gruppi del Capitolo 4 sono la loro forma piana. Una macchina fotografica porta il piano di una pagina sul piano di una fotografia mediante una trasformazione proiettiva, e il Capitolo 9 calcola l'applicazione che elimina la prospettiva. La navigazione sulla Terra usa la trigonometria sferica (Capitolo 7). La relatività ristretta usa il gruppo di Lorentz, che è il gruppo dei moti del piano iperbolico del Capitolo 10. In matematica questo libro porta a G25 Geometria di incidenza ed edifici, a G3, *Curve e superfici*, dove il piano iperbolico riappare come superficie di curvatura costante $-1$, e a G8, *Geometria riemanniana*.

Alla fine del libro potrai:

- leggere i postulati di Euclide e gli assiomi di Hilbert, dimostrare teoremi della geometria neutra da essi e costruire modelli finiti degli assiomi di incidenza;
- classificare le isometrie del piano e dello spazio e scriverle come prodotti di riflessioni;
- trovare i gruppi finiti di rotazioni dello spazio e i gruppi di simmetria dei cinque solidi platonici;
- riconoscere in un motivo i sette gruppi di fregio e i diciassette gruppi cristallografici piani;
- lavorare nello spazio affine con le coordinate baricentriche e dimostrare i teoremi di Ceva, Menelao, Carathéodory, Radon e Helly;
- classificare coniche e quadriche a meno di isometria e a meno di trasformazioni affini, con la segnatura di una forma;
- risolvere triangoli sferici e trovare l'area di un triangolo sferico a partire dai suoi angoli;
- lavorare nel piano proiettivo su un campo qualsiasi, con i teoremi di Desargues e di Pappo e con i piani finiti;
- usare le trasformazioni proiettive, il teorema fondamentale e il birapporto, e dimostrare il teorema di Pascal;
- calcolare nel modello dell'iperboloide del piano iperbolico e risolvere triangoli iperbolici;
- passare dal modello dell'iperboloide al disco di Poincaré, al semipiano e al modello di Klein, usando l'inversione come strumento;
- esporre il programma di Erlangen di Klein e dimostrare il teorema delle tre riflessioni per il piano euclideo, la sfera e il piano iperbolico.

## A chi è destinato questo libro

Il libro è per studenti del secondo anno universitario che hanno finito A2, *Algebra lineare avanzata*, e A3, *Gruppi*. È anche per adulti che studiano da autodidatti e vogliono rivedere la geometria della scuola con gli strumenti dell'algebra lineare e della teoria dei gruppi. Puoi leggerlo in gruppo con alcuni amici: le figure di ogni sezione si possono disegnare a mano e i risultati si possono verificare con un righello, un compasso o un breve programma.

Da A1, *Algebra lineare*, ti servono i vettori, il prodotto scalare e il prodotto vettoriale (Capitolo 1) e le coordinate omogenee (Sezione 6.7). Ti servono anche i determinanti (Capitolo 7), gli autovalori (Capitolo 8), le matrici ortogonali (Capitolo 10) e il teorema spettrale con gli assi principali (Capitolo 12). Da A2 ti servono i campi (Capitolo 1) e le forme bilineari e quadratiche con la loro segnatura (Capitolo 10). Da A3 ti servono i gruppi e i gruppi diedrali (Capitolo 1), i sottogruppi e i laterali (Capitolo 2) e gli omomorfismi e i quozienti (Capitolo 3). Ti servono anche le azioni di gruppo con orbite e stabilizzatori (Capitolo 4), i gruppi alternati (Capitolo 6) e i prodotti semidiretti (Capitolo 7). Ti serve inoltre la geometria della scuola: triangoli congruenti e simili, la somma degli angoli di un triangolo e il teorema del coseno, come li insegnano S12, S16 e S19. Questo libro non insegna di nuovo questi argomenti. Ogni capitolo inizia con un breve paragrafo che richiama i risultati che usa, con un riferimento, e poi prosegue.

Fai prima il test della @sec:g2-are-you-ready. Ci vogliono circa 60 minuti. Ogni risposta indica la sezione di A1, A2, A3 o del libro di scuola che insegna quell'abilità, così una risposta sbagliata ti dice che cosa leggere prima di iniziare.

## Come si sviluppa un capitolo

Ogni capitolo ha le stesse parti.

1. Una figura e un problema che il capitolo risolve.
2. Obiettivi: che cosa potrai fare dopo il capitolo.
3. Prerequisiti: i capitoli di questo libro e dei libri precedenti che il capitolo usa.
4. Le sezioni. Ogni sezione inizia con una figura e poi dà definizioni, teoremi con dimostrazioni complete ed esempi. Un riquadro con il titolo «Attenzione» segnala un errore facile da commettere.
5. Algoritmi. L'ultima sezione di ogni capitolo dà algoritmi, con programmi nel linguaggio Go. I programmi si trovano nella cartella `examples/G2` del codice sorgente del libro, con test che li verificano. Verificano gli assiomi di un piano finito, scrivono un'isometria come prodotto di riflessioni, elencano le rotazioni dell'icosaedro e identificano il gruppo di un motivo a murale. Altri trovano la conica per cinque punti, risolvono triangoli sferici e iperbolici, calcolano in piani proiettivi finiti, eliminano la prospettiva da una fotografia e disegnano tassellazioni del piano iperbolico.
6. «Verifica se hai capito» alla fine di ogni sezione: domande brevi, con le risposte alla fine del capitolo.
7. Note: la storia delle idee, dove portano nella matematica successiva e altri libri.
8. Un riepilogo.
9. Esercizi su una scala di quattro livelli. Una stella (★) è un uso diretto di una sezione. Due stelle (★★) richiedono una scelta di metodo o due sezioni insieme. Tre stelle (★★★) richiedono un'idea, e alcune hanno un suggerimento. Quattro stelle (★★★★) sono problemi più difficili, alcuni tratti dagli articoli originali. Ogni esercizio ha una soluzione o un suggerimento alla fine del capitolo.

Questo libro non contiene riquadri con codice Lean. Alcuni dei suoi risultati sono dimostrati anche in Lean, un programma che verifica ogni passo di una dimostrazione, nella libreria Lean della serie. Il Capitolo 12 di F1 insegna a leggere Lean. La libreria Lean Mathlib contiene inversione, riflessioni, spazi affini, spazi proiettivi e semipiano superiore. Non contiene ancora il birapporto, i gruppi cristallografici piani né il modello dell'iperboloide, quindi alcuni teoremi di questo libro non hanno ancora una dimostrazione formale.

## Come leggere

Disegna la figura. Prima di leggere una dimostrazione, disegna con righello e compasso la configurazione dell'enunciato, oppure fai disegnarla da un computer a partire dalle coordinate. Poi introduci le coordinate e verifica l'enunciato su un esempio con i numeri. La maggior parte delle dimostrazioni di questo libro si può fare in due modi, con un ragionamento sintetico con rette e circonferenze e con un calcolo con le matrici. Quando il testo ne dà uno, prova l'altro.

Nei Capitoli da 7 a 12 lo stesso oggetto ha molti modelli. Il piano iperbolico è una falda di un iperboloide, un disco e un semipiano, e una sua retta è la sezione con un piano, un arco di circonferenza o una corda. Tieni un esempio, come il triangolo con vertici in tre punti dati, e seguilo in ogni modello.

## Notazione

Un punto è $P$, $Q$ o $R$, una retta è $\ell$, $m$ o $n$, e un piano nello spazio è $\Pi$. La distanza di due punti è $|PQ|$ e l'angolo in $Q$ è $\angle PQR$. $\mathrm{E}^2$ e $\mathrm{E}^3$ sono il piano e lo spazio euclidei, $S^2$ è la sfera unitaria in $\mathbb{R}^3$ e $\mathbf{H}^2$ è il piano iperbolico. Il disco è $\mathbb{D}$ e il semipiano superiore è $U$. Il piano proiettivo su un campo $F$ è $\mathbf{P}^2(F)$, e un suo punto in coordinate omogenee è $[x : y : z]$, come in A1, Sezione 6.7.

I gruppi sono quelli di A1 e A3: $\mathrm{GL}_n$, $\mathrm{SL}_n$ e $\mathrm{O}(n)$. I gruppi nuovi sono $\mathrm{SO}(n)$, il gruppo $\mathrm{E}(n)$ delle isometrie di $\mathrm{E}^n$, il gruppo affine $\mathrm{AGL}_n(F)$, il gruppo proiettivo $\mathrm{PGL}_{n+1}(F)$ e il gruppo di Lorentz $\mathrm{O}(2,1)$ con il suo sottogruppo $\mathrm{O}^+(2,1)$. $\operatorname{Isom}(X)$ è il gruppo delle isometrie di una geometria $X$. La riflessione rispetto a una retta $\ell$ è $\sigma_\ell$, la rotazione di centro $P$ e angolo $\theta$ è $\rho_{P,\theta}$ e la traslazione di vettore $\mathbf{v}$ è $\tau_{\mathbf{v}}$. Il birapporto di quattro punti è $(A, B; C, D)$ (Capitolo 9) e l'inversione rispetto alla circonferenza di centro $O$ e raggio $r$ è $\iota_{O,r}$ (Capitolo 11). Nei Capitoli da 10 a 12, $\langle \mathbf{x}, \mathbf{y} \rangle$ è la forma di Lorentz $x_1 y_1 + x_2 y_2 - x_3 y_3$, non il prodotto scalare. Un riferimento come «A3, Sezione 4.3» indica una sezione di A3.

## Le quattro parti

La Parte I, Capitoli da 1 a 4, studia il piano e lo spazio euclidei. Il Capitolo 1 costruisce il piano a partire dagli assiomi di Hilbert e chiede che cosa aggiunge il postulato delle parallele. Il Capitolo 2 classifica le isometrie del piano e dimostra per esso il teorema delle tre riflessioni. Il Capitolo 3 fa lo stesso per lo spazio e trova i gruppi finiti di rotazioni, con i solidi platonici. Il Capitolo 4 trova i gruppi dei motivi su una striscia e su una parete. La Parte II, Capitoli 5 e 6, dimentica la distanza e conserva rette e rapporti: la geometria affine e le coniche e le quadriche di una forma quadratica. La Parte III, Capitoli da 7 a 9, studia la sfera e il piano proiettivo, dove due rette qualsiasi si incontrano. La Parte IV, Capitoli da 10 a 12, costruisce il piano iperbolico a partire da una forma di segnatura $(2, 1)$ e lo rappresenta nel disco e nel semipiano con l'inversione. Il suo ultimo capitolo raccoglie tutte le geometrie del libro nel programma di Klein.

## Percorsi di lettura

Puoi leggere il libro in ordine. I percorsi qui sotto sono più brevi e ciascuno porta a un gruppo di libri successivi.

- Il percorso essenziale, per un semestre: Capitoli 1, 2, 5 e da 7 a 10, e Capitolo 12.
- Il percorso breve verso il traguardo: Capitoli 2, 7 e 10, con le Sezioni 12.1, 12.3 e 12.5.
- Il percorso sulle simmetrie, verso la cristallografia e G25: Capitoli da 2 a 4.
- Il percorso proiettivo, verso G7, *Varietà algebriche*, e G25: Capitoli 5, 6, 8 e 9.
- Il percorso iperbolico, verso N5, *Analisi complessa*, G3 e G8: Capitoli 7 e da 10 a 12.
- Il percorso di calcolo: l'ultima sezione di ogni capitolo, letta dopo le sezioni che la precedono nello stesso capitolo.
