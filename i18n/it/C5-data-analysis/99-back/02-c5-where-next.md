---
title: Dove andare avanti
source: content/C5-data-analysis/99-back/02-c5-where-next.md
source_hash: "b1285010"
translator: agent
reviewed_by: ""
---

## C12 Matematica dell'apprendimento automatico

Questo libro ha verificato ogni affermazione sulla previsione su dati che l'adattamento non ha visto. C12 chiede quando una dimostrazione può sostituire quella verifica, per i classificatori del Capitolo 5 e per la scelta di un modello nel Capitolo 6. Maggiora l'errore di un classificatore su dati nuovi con il suo errore sui dati di addestramento più un termine per la dimensione del campione e per la ricchezza della classe. Il suo risultato principale è il teorema fondamentale dell'apprendimento PAC: una classe di classificatori è apprendibile da un campione finito esattamente quando la sua dimensione VC è finita. C12 prosegue con la complessità di Rademacher, i margini, gli spazi di Hilbert a nucleo riproducente del Capitolo 11, la stabilità, dove la penalizzazione ridge del Capitolo 4 spiega perché un metodo generalizza, il boosting e le reti neurali. C12 richiede P8 Alta probabilità in dimensione elevata oltre a questo libro.

## C30 Analisi topologica dei dati

I Capitoli 7 e 9 cercavano gruppi, che sono le forme più semplici nei dati. Punti campionati vicino a una circonferenza formano un gruppo con un anello che nessun algoritmo di clustering vede. C30 misura queste forme con l'omologia persistente. Costruisce un complesso sui dati a ogni scala e registra quando ogni componente, anello o cavità nasce e muore, in un codice a barre. In dimensione $0$ il codice a barre è il clustering a collegamento singolo: le componenti muoiono alle lunghezze degli archi dell'albero ricoprente minimo della Sezione 7.5. Il risultato fondamentale di C30 è il teorema di isometria: la distanza di interlacciamento tra due moduli di persistenza è uguale alla distanza bottleneck («collo di bottiglia») tra i loro codici a barre. Quindi una piccola variazione nei dati modifica di poco il codice a barre. C30 richiede G5 Topologia algebrica e P3 Teoria della probabilità oltre a questo libro.

## C26 Algebra lineare numerica randomizzata

Il Capitolo 10 ha risolto i minimi quadrati su uno sketch, e la Sezione 10.7 ha riletto la SVD randomizzata di C3 come una proiezione casuale. C26 fa degli sketch lo strumento principale per matrici di grandi dimensioni. Il suo risultato fondamentale è la stima di Halko, Martinsson e Tropp per il metodo randomizzato di individuazione dell'immagine. Con uno sketch gaussiano e poche colonne aggiuntive, il suo errore atteso supera il miglior errore di rango $k$ solo per un piccolo fattore. C26 costruisce anche immersioni sparse, precondiziona i minimi quadrati con uno sketch e stima la traccia di una matrice dai suoi prodotti con vettori. La sua approssimazione di Nyström comprime le matrici di Gram del Capitolo 11. C26 richiede C3 Algebra lineare numerica e P8 Alta probabilità in dimensione elevata.

## P3 Teoria della probabilità

Le dimostrazioni del Capitolo 10 si basano su stime per la coda di una somma di variabili indipendenti. P3 costruisce la probabilità sulla misura e mette queste stime al loro posto. La sua Sezione 8.5 dimostra il teorema di Cramér, il tasso esponenziale esatto di queste code. La stima per il chi-quadrato della Sezione 10.3 ha un esponente minore, $(\varepsilon^2/2 - \varepsilon^3/3)/2$ contro $(\varepsilon - \ln(1 + \varepsilon))/2$, quindi è una maggiorazione più debole. La sua Sezione 8.6 dimostra il teorema di Sanov con l'entropia relativa, che nel Capitolo 8 è il divario tra la log-verosimiglianza e la minorazione che EM fa salire. La sua Sezione 10.8 dimostra la disuguaglianza di Azuma e Hoeffding per le martingale a passi limitati. P3 richiede P1 Probabilità e N6 Misura.

## N7 Analisi funzionale

Il Capitolo 11 ha costruito uno spazio di Hilbert di funzioni da un kernel. N7 è la teoria di questi spazi. Il suo Capitolo 2 costruisce le proiezioni ortogonali in uno spazio di Hilbert a partire dal teorema di proiezione di N6, il passo alla base del teorema del rappresentante. Il suo Capitolo 10 dimostra il teorema spettrale per operatori autoaggiunti compatti, e la sua Sezione 10.6 dimostra il teorema di Mercer. Un kernel continuo definito positivo su un insieme compatto è una somma uniformemente convergente di prodotti delle autofunzioni del suo operatore integrale. Questa somma scrive la mappa delle caratteristiche del Capitolo 11 come una successione di coordinate, e le componenti principali kernel approssimano le autofunzioni nei punti dati. N7 richiede N6 Misura e A2 Algebra lineare avanzata.

## Altri libri

The Elements of Statistical Learning di Hastie, Tibshirani e Friedman [@hastie2009] tratta la maggior parte dei metodi di questo libro con più esempi, ed è gratuito sul web. Foundations of Data Science di Blum, Hopcroft e Kannan [@blumhopcroftkannan2020] tratta le dimensioni elevate, le proiezioni casuali, la SVD e il clustering dal lato dell'informatica. Linear Algebra and Learning from Data di Strang [@strang2019] mette in evidenza l'algebra lineare dei Capitoli 3 e 12. Pattern Recognition and Machine Learning di Bishop [@bishop2006] tratta i modelli mistura, EM e i kernel dal lato bayesiano. High-Dimensional Statistics di Wainwright [@wainwright2019] dimostra in modo completo i tassi del lasso, la concentrazione e la ricostruzione di matrici di rango basso.
