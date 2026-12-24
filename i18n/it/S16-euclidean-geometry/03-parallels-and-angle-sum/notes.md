---
title: Note
source: content/S16-euclidean-geometry/03-parallels-and-angle-sum/notes.md
source_hash: "03fd7ef9"
translator: agent
reviewed_by: ""
---

## Storia

Euclide scrisse gli *Elementi* ad Alessandria intorno al 300 a.C. Il suo quinto postulato dice: se una retta cade su due rette e forma da una parte angoli interni che insieme sono minori di due angoli retti, allora le due rette, prolungate senza limite, si incontrano da quella parte [@heath1908]. Questo è il @thm:pll-euclid-fifth. Euclide dimostra le prime 28 proposizioni del Libro I senza usarlo. La Proposizione 16 è la disuguaglianza dell'angolo esterno, il @thm:pll-exterior-inequality, e le Proposizioni 27 e 28 sono i criteri di parallelismo della @sec:pll-alternate. La Proposizione 29, l'inverso @thm:pll-parallel-alternate, è il primo punto in cui egli usa il postulato. La Proposizione 32 è la somma degli angoli. Il nostro ordine dei teoremi è l'ordine di Euclide.

Il postulato è più lungo e meno evidente degli altri quattro, e i lettori fin dall'inizio cercarono di dimostrarlo a partire da quelli. Nel V secolo, Proclo scrisse un commento al Libro I. Riporta un tentativo di Tolomeo, lo respinge e dà una dimostrazione sua [@heath1908]. Per prima cosa sostiene che una retta che incontra una delle due parallele incontra anche l'altra. Questo è l'enunciato dell'@exr:pll-proclus, ed è il postulato in un'altra forma. Il suo ragionamento suppone, senza dirlo, che due rette parallele non si allontanino mai. Molte dimostrazioni successive fallirono nello stesso modo: ciascuna supponeva un enunciato equivalente al postulato. La forma dell'Assioma 6 è dovuta a John Playfair, che la usò nella sua edizione degli *Elementi* di Euclide del 1795 [@oconnor1999pl].

Nel 1733 il sacerdote italiano Giovanni Girolamo Saccheri pubblicò un libro intitolato «Euclide liberato da ogni difetto» [@oconnor2009sa]. Studiò il quadrilatero dell'@exr:pll-saccheri. I suoi due angoli uguali possono essere retti, ottusi o acuti. Saccheri dimostrò che il caso ottuso è impossibile, e dedicò molte pagine al caso acuto, sperando in una contraddizione. Una vera contraddizione non la trovò, ma lungo la strada dimostrò molti teoremi di una nuova geometria. Adrien-Marie Legendre dimostrò che la somma degli angoli di un triangolo è al massimo $180^\circ$ senza il postulato (@exr:pll-legendre). Inserì questo risultato e varie dimostrazioni del postulato stesso nelle edizioni del suo libro di testo, la prima nel 1794, e ogni dimostrazione del postulato aveva una lacuna [@oconnor1999le].

Intorno al 1817 Carl Friedrich Gauss era convinto che una geometria con il caso acuto non contiene contraddizioni, ma non pubblicò nulla a riguardo [@oconnor1996ne]. La risposta apparve a stampa nel 1829 e nel 1832. Nikolaj Lobačevskij a Kazan pubblicò una geometria di questo tipo nel 1829 [@oconnor2000lo], e János Bolyai in Ungheria la pubblicò nel 1831 e nel 1832, come appendice a un libro di suo padre [@oconnor2004bo]. Nella loro geometria, per un punto che non sta su una retta passano molte parallele, e la somma degli angoli di ogni triangolo è minore di $180^\circ$. Gli storici non sono sicuri che Gauss volesse usare il suo triangolo per mettere alla prova l'Assioma 6, ma la misura può valere come una prova [@miller1972; @breitenberger1984; @scholz2004].

L'ultimo passo fu dimostrare che la nuova geometria è priva di contraddizioni se lo è quella di Euclide. Eugenio Beltrami ne diede un modello nel 1868, costruito all'interno dello spazio euclideo [@oconnor1996ne]. Quindi l'Assioma 6 non segue dagli altri assiomi. David Hilbert lo incluse nei suoi assiomi della geometria nel 1899 [@hilbert1902], con l'assioma delle parallele nella forma di Playfair. La parte greca di questa storia si trova in [@heath1921v1].

## Dove porta questo capitolo

La geometria di Lobačevskij e Bolyai è ora chiamata geometria iperbolica. In questa geometria la somma degli angoli di un triangolo è $180^\circ$ meno un numero positivo, e tale numero è proporzionale all'area del triangolo. I triangoli piccoli hanno somma degli angoli vicina a $180^\circ$, quindi una misurazione su una piccola porzione di spazio non può distinguere le due geometrie. Su una sfera, con le circonferenze massime come rette, la somma degli angoli è maggiore di $180^\circ$, come mostra il @rem:pll-sphere. Nella teoria della relatività generale, la geometria dello spazio dipende dalla materia che lo contiene, per cui la domanda che la storia pone a Gauss è una domanda di fisica.

In questo libro, l'Assioma 6 rimane con noi. Il Capitolo 4 usa la somma degli angoli per il lato maggiore opposto all'angolo maggiore e per il criterio dei triangoli rettangoli. Il Capitolo 5 usa il @thm:pll-parallel-alternate per ogni teorema sui parallelogrammi. Il Capitolo 6 ha bisogno di triangoli simili di dimensioni diverse, e John Wallis dimostrò nel 1663 che la loro esistenza è un'altra forma del postulato delle parallele [@oconnor1996ne]. Le somme degli angoli del @thm:pll-polygon-sum tornano con gli angoli alla circonferenza del Capitolo 8.

## Altri libri

Kiselev [@kiselev2006] ha lo stesso ordine: la disuguaglianza dell'angolo esterno prima delle parallele, poi l'assioma, poi la somma degli angoli e i poligoni. Jacobs [@jacobs2003] propone molti esercizi sulle rette parallele e sulle somme degli angoli con dimostrazioni su due colonne. Hadamard [@hadamard2008] dimostra i teoremi di questo capitolo con cura e ha molti esercizi più difficili, alcuni sulle somme di angoli. Rusczyk [@rusczyk2006] ha un capitolo di problemi sugli angoli tratti da gare, nello stile dell'@exr:pll-star e dell'@exr:pll-bisectors-angle.
