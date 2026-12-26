---
title: Note
source: content/N10-dynamical-systems/01-orbits/notes.md
source_hash: "150beba1"
translator: agent
reviewed_by: ""
---

## Storia

Poincaré studiò le curve integrali di un campo vettoriale su un toro nella terza parte della sua memoria sulle curve definite da equazioni differenziali [@poincare1885]. Tagliò il toro lungo una curva chiusa che le curve integrali attraversano, e seguì ogni punto della curva fino alla sua successiva intersezione, il suo *conséquent*. Questa applicazione di ritorno è l'applicazione del @thm:orb-poincare-map. Dimostrò che conserva l'ordine ciclico dei punti, e misurò la sua rotazione media, il numero che il Capitolo 6 chiama numero di rotazione. Quando il numero è razionale, esistono curve integrali chiuse; quando è irrazionale, non ce ne sono. Un flusso divenne un'applicazione della circonferenza, e la questione delle soluzioni periodiche divenne una questione su punti periodici.

George Birkhoff fece di questo punto di vista una disciplina. Il suo libro *Dynamical Systems* del 1927 [@birkhoff1927] studia i moti di un sistema in generale, con i moti ricorrenti, gli insiemi minimali e i punti erranti e non erranti. Lavora con la trasformazione di una superficie di sezione in sé, la forma discreta del flusso, e il titolo del libro divenne il nome della disciplina.

L'applicazione logistica divenne molto nota con la rassegna di Robert May del 1976 [@may1976]. May mostrò che l'equazione $x_{t+1} = a x_t (1 - x_t)$, un modello di una popolazione di insetti con generazioni separate, ha punti fissi, cicli di periodo $2^n$ e orbite senza nessuno schema al crescere di $a$. Chiese che si insegnasse presto, poiché una regola semplice può dare un comportamento complicato. Il diagramma a ragnatela è lo strumento grafico usuale dei primi corsi [@strogatz2018, Capitolo 10]. Il metodo per trovare un ciclo con due puntatori, uno veloce il doppio dell'altro, è dovuto a Floyd [@knuth1997, Sezione 3.1].

Il manuale di Robert Devaney [@devaney2003] uscì per la prima volta nel 1986. Fece della dinamica delle applicazioni della retta e della circonferenza una materia per studenti della laurea triennale, con l'applicazione di raddoppio, la famiglia quadratica, la dinamica simbolica e il metodo di Newton come esempi. La sua definizione di caos, con la transitività, i punti periodici densi e la dipendenza sensibile dai dati iniziali, è l'argomento del Capitolo 10.

## Dove porta

Il Capitolo 2 linearizza un'applicazione in un punto fisso. Un punto fisso senza autovalore di modulo $1$ è iperbolico, e in un suo intorno l'applicazione è coniugata alla sua parte lineare. Il Capitolo 3 dà le varietà stabile e instabile di un punto di questo tipo, e il Capitolo 4 si chiede quali applicazioni conservano la loro classe di coniugazione dopo una perturbazione. Il moltiplicatore $4 + 2\mu - \mu^2$ dell'@ex:orb-logistic-two-cycle attraversa il valore $-1$ in $\mu = 1 + \sqrt6$, e il Capitolo 7 segue i cicli di periodo $2^n$ che nascono lì. I sollevamenti e il grado della @sec:orb-circle portano al numero di rotazione del Capitolo 6. Le cifre binarie dell'applicazione di raddoppio portano alla dinamica simbolica del Capitolo 8, e la sua orbita densa e i suoi punti periodici densi portano al caos nel Capitolo 10.

## Altri libri

[@strogatz2018, Capitolo 10] tratta le applicazioni della retta allo stesso livello di questo capitolo, con punti fissi, ragnatele e l'applicazione logistica, e il suo Capitolo 8 contiene le applicazioni di Poincaré. [@devaney2003, Capitolo 1] tratta orbite, analisi grafica, iperbolicità, la famiglia quadratica e applicazioni della circonferenza con più dettagli, con molti esercizi. [@hirsch2013, Capitolo 15] tratta i sistemi dinamici discreti dopo i flussi, con biforcazioni, l'applicazione logistica e il caos.

Mathlib contiene i punti periodici di un'applicazione: `Function.IsPeriodicPt f n x` dice che $f^n(x) = x$, `Function.minimalPeriod` è il periodo minimo, con valore $0$ per un punto che non è periodico [@mathlib2026]. L'insieme dei punti periodici è `Function.periodicPts`. `Function.Semiconj f ga gb` dice che $f \circ g_a = g_b \circ f$, e `Function.Semiconj.iterate_right` la estende alle iterate, come nella dimostrazione del @thm:orb-conjugacy-keeps. `isFixedPt_of_tendsto_iterate` dice che un limite di un'orbita di un'applicazione continua è un punto fisso. `CircleDeg1Lift` è il tipo dei sollevamenti delle applicazioni della circonferenza di grado $1$, con il numero di traslazione del Capitolo 6. L'@exr:orb-lean usa `Function.minimalPeriod_eq_prime`.
