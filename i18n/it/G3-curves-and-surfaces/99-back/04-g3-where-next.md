---
title: Che cosa leggere dopo
source: content/G3-curves-and-surfaces/99-back/04-g3-where-next.md
source_hash: "bc2a9d7b"
translator: agent
reviewed_by: ""
---

Ora sai calcolare la curvatura e la torsione di una curva nello spazio e la curvatura di una curva piana, e conosci i teoremi globali sulle curve chiuse piane. Su una superficie puoi calcolare le due forme fondamentali, le curvature principali, $K$ e $H$. Sai che $K$ dipende solo dalla metrica e sai trovare geodetiche e usare il trasporto parallelo. Hai dimostrato il teorema di Gauss-Bonnet, $\iint_S K\,dA = 2\pi\chi(S)$, e lo hai usato per legare la curvatura al genere, ai campi vettoriali e alle maglie triangolari. Molti volumi di questo manuale partono da qui.

## G8 Geometria riemanniana

G8 toglie lo spazio $\mathbb{R}^3$ attorno alla superficie e conserva solo la metrica, come suggerisce il Capitolo 7. Una metrica riemanniana su una varietà di qualsiasi dimensione prende il posto della prima forma fondamentale, e la derivata covariante del Capitolo 8 diventa la connessione di Levi-Civita. La curvatura gaussiana diventa il tensore di curvatura e la curvatura sezionale. Le geodetiche, l'applicazione esponenziale e il teorema di Hopf-Rinow del Capitolo 12 tornano in ogni dimensione. La @sec:geo-polar-curvature misurava $K$ con la lunghezza di una piccola circonferenza geodetica, e in G8 il volume di una piccola palla misura la curvatura scalare nello stesso modo. I teoremi di confronto di Bonnet e Myers e di Cartan e Hadamard estendono i risultati del Capitolo 12 sulle superfici a curvatura costante. Per G8 servono G3, G4 e G5.

## G4 Varietà

Le superfici regolari del Capitolo 3 sono le sottovarietà di dimensione $2$ in $\mathbb{R}^3$. G4 definisce una varietà solo con le sue carte, e ci costruisce sopra gli spazi tangenti, i campi vettoriali e le forme differenziali. Il suo teorema di Stokes contiene il teorema di Green che il Capitolo 9 ha usato per il teorema di Gauss-Bonnet locale. G4 dimostra anche che ogni superficie compatta in $\mathbb{R}^3$ è orientabile, un fatto che il Capitolo 10 ha preso dalla topologia, ed enuncia il teorema di Cairns e Whitehead secondo cui ogni varietà liscia ha una triangolazione. Per G4 servono G1, *Topologia*, A2 e N2.

## G5 Topologia algebrica

Il Capitolo 10 ha dimostrato che $\chi$ non dipende dalla triangolazione, con il teorema di Gauss-Bonnet e quindi con una metrica, e ha enunciato la classificazione delle superfici compatte. G5 dimostra tutte e due le cose con l'omologia, per ogni superficie triangolata. L'indice di rotazione del Capitolo 2 è il grado di un'applicazione dalla circonferenza alla circonferenza. G5 definisce il grado di qualsiasi applicazione tra superfici compatte orientate. Allora $\iint_S K\,dA$ è $4\pi$ volte il grado dell'applicazione di Gauss, e il teorema di Poincaré-Hopf della Sezione 10.6 diventa un enunciato sulla classe di Eulero. Per G5 servono G1 e A4.

## G11 Classi caratteristiche

Il teorema di Gauss-Bonnet ha una forma per una varietà riemanniana compatta orientabile di ogni dimensione pari, che è il teorema di Chern-Gauss-Bonnet. L'integrale di un polinomio nella curvatura, lo pfaffiano, è un multiplo fisso di $\chi$. G11 costruisce la classe di Eulero e le classi di Chern e Pontryagin dalla curvatura di una connessione, e mostra che i loro integrali non dipendono dalla metrica. Per G11 servono G5 e G8.

## N5 Analisi complessa e G6 Superfici di Riemann

Il Capitolo 11 ha usato le coordinate isoterme, in cui la metrica è $\lambda^2(du^2 + dv^2)$, e le formule di Weierstrass-Enneper, che costruiscono una superficie minima da dati olomorfi. Ogni superficie orientabile ha coordinate isoterme, e i loro cambi sono olomorfi, quindi ogni superficie orientabile è una superficie di Riemann. N5 dà gli strumenti per le funzioni olomorfe. G6 dimostra il teorema di uniformazione: ogni superficie di Riemann compatta di genere $g \ge 2$ ha una metrica con $K = -1$ nella sua classe conforme. Il teorema di Gauss-Bonnet mostra che il segno di questa costante deve essere il segno di $\chi$. Per G6 servono N5, G4 e G5.

## G26 Geometria convessa

Il Capitolo 2 ha dimostrato la disuguaglianza isoperimetrica e il teorema dei quattro vertici, e gli esercizi del Capitolo 6 hanno trovato l'area delle superfici parallele di un poliedro convesso. G26 studia i corpi convessi in ogni dimensione. La disuguaglianza di Brunn-Minkowski dà la disuguaglianza isoperimetrica in $\mathbb{R}^n$, e il problema di Minkowski chiede un corpo convesso quando la sua curvatura gaussiana è assegnata come funzione della normale. Per G26 serve N6, *Misura*.

## Altri volumi

G20, *Flussi geometrici*, fa muovere una curva o una metrica secondo la sua curvatura. Il flusso di accorciamento delle curve trasforma ogni curva piana chiusa semplice in una curva convessa e poi quasi circolare, e il flusso di Ricci su una superficie compatta rende $K$ costante. Per G20 servono G8 e N11. N4, *Equazioni differenziali*, dimostra i teoremi di esistenza e di dipendenza dai dati iniziali che i Capitoli 1 e 8 hanno usato per le equazioni di Frenet e per le geodetiche. G1, *Topologia*, dà la compattezza e la connessione che servono al Capitolo 10, ed è il primo passo verso G4 e G5.

## Da dove cominciare

Se vuoi la curvatura in dimensioni superiori, leggi G4 e poi G8. Se ti interessano soprattutto i teoremi globali del Capitolo 10, leggi G5 e poi G11. Se ti sono piaciute le superfici minime e le coordinate isoterme, leggi N5 e poi G6. Se ti sono piaciute le curve chiuse piane del Capitolo 2, leggi N6 e poi G26.
