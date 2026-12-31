---
title: Come usare questo libro
source: content/G6-riemann-surfaces/00-front/01-g6-how-to-use.md
source_hash: "bc86c315"
translator: agent
reviewed_by: ""
---

La radice quadrata ha due valori in ogni punto del piano tranne in 0, e nessuna scelta continua di uno dei due funziona lungo un laccio attorno a 0. Prendi due copie del piano, taglia ognuna lungo l'asse reale positivo e incolla il bordo superiore di ogni taglio al bordo inferiore dell'altro. Sulla superficie che ottieni, $\sqrt{z}$ ha un solo valore in ogni punto, ed è olomorfa. È stata l'idea di Riemann nel 1851: una funzione con molti valori è una funzione con un solo valore su un'altra superficie. La curva $y^2 = x^5 - 1$ dà una superficie nello stesso modo, con due fogli sopra il piano $x$ che si incontrano nelle cinque radici di $x^5 = 1$ e in $\infty$. Il Capitolo 2 conta il suo genere con la formula di Riemann-Hurwitz, $2g - 2 = 2 \cdot (-2) + 6$, quindi $g = 2$. Il Capitolo 3 trova due differenziali olomorfi su questa superficie, $dx/y$ e $x \, dx/y$, e il Capitolo 4 dimostra che una superficie compatta di genere $g$ ne ha esattamente $g$. Le funzioni il cui unico polo è in $\infty$, di ordine al più 3, sono le $a + bx$, e il teorema di Riemann-Roch del Capitolo 6 prevede questo conteggio a partire dal genere. Il metodo dell'intero libro è lo stesso: calcola un nuovo oggetto su una superficie che puoi disegnare, poi dimostra il teorema che lo dà su ogni superficie compatta. La @fig:g6-chapter-graph mostra i dieci capitoli del libro in quattro parti e come dipendono l'uno dall'altro.

::: figure fig:g6-chapter-graph {fig=g6-front-chapter-graph width=0.95}
I dieci capitoli di questo libro, con titoli brevi, in riquadri per le quattro parti. I capitoli 1-6, in grigio, sono il nucleo. Una freccia da un capitolo a un altro dice che il secondo capitolo usa il primo. Un capitolo usa anche tutti i capitoli dai quali un cammino di frecce lo raggiunge, così il Capitolo 10 usa i capitoli 1-6 e il 9. Un capitolo spesso usa solo poche sezioni di un capitolo che usa, e i percorsi di lettura qui sotto tengono conto di questo. Sono disegnate solo le frecce che nessun altro cammino di frecce già dà.
:::

## Perché leggerlo

N5, *Analisi complessa* lavora sugli insiemi aperti del piano. Molte funzioni di N5 non stanno bene nel piano: $\sqrt{z}$ e $\log z$ hanno molti valori, e le funzioni ellittiche di N5, Capitolo 13 sono funzioni su un toro. Una superficie di Riemann è una superficie su cui l'analisi complessa funziona, perché le sue carte cambiano per applicazioni olomorfe. Su una superficie di Riemann compatta l'analisi incontra la topologia di G5 e l'algebra dei polinomi. Il numero dei differenziali olomorfi è il genere, che G5 definisce per via topologica. Il teorema di Riemann-Roch, il traguardo del libro, conta le funzioni meromorfe con poli assegnati a partire dal genere e dal grado dei poli. La sua conseguenza è che ogni superficie di Riemann compatta è la curva di un sistema di equazioni polinomiali nello spazio proiettivo. La jacobiana è un toro complesso compatto di dimensione $g$ nel quale la superficie si trova. Il teorema di uniformizzazione mostra che ogni superficie di Riemann è un quoziente della sfera, del piano o del disco, così la maggior parte delle superfici ha una metrica di curvatura $-1$.

Alla fine del libro potrai:

- costruire una superficie di Riemann a partire da carte, da una curva piana o da una funzione algebrica, e decidere se è compatta;
- calcolare il grado e i punti di diramazione di un'applicazione olomorfa, e il genere di una superficie con la formula di Riemann-Hurwitz;
- scrivere una base dei differenziali olomorfi di una superficie iperellittica o di una curva piana liscia, e calcolare residui e periodi;
- spiegare perché una superficie di Riemann compatta ammette funzioni meromorfe non costanti, per mezzo dei differenziali armonici e della decomposizione di Hodge;
- calcolare i divisori di funzioni e di differenziali, gli spazi $L(D)$ e l'applicazione di una superficie nello spazio proiettivo data da un sistema lineare;
- enunciare e dimostrare il teorema di Riemann-Roch e la dualità di Serre, e usarli per trovare i punti di Weierstrass;
- calcolare una matrice dei periodi, costruire la jacobiana e decidere con il teorema di Abel se un divisore di grado 0 è il divisore di una funzione;
- dare un embedding di una superficie di Riemann compatta nello spazio proiettivo, trovare il suo campo di funzioni e calcolare la sua curva canonica;
- enunciare il teorema di uniformizzazione e ordinare le superfici di Riemann secondo i loro rivestimenti universali;
- trovare un dominio fondamentale di un gruppo fuchsiano, e calcolare il genere, i punti ellittici e le cuspidi di una curva modulare.

## A chi è destinato questo libro

Il libro è per studenti del quarto anno universitario che hanno finito N5, *Analisi complessa*, G4, *Varietà* e G5, *Topologia algebrica*. È anche per adulti che studiano fuori dall'università, con amici o in un gruppo di studio. Tre libri successivi partono da questo: G15, *Geometria complessa*, G31, *Varietà iperboliche di dimensione 3* e T7, *Forme modulari*. La @sec:g6-where-next in fondo al libro dice che cosa ognuno prende da questo libro.

Da N5 ti servono tutti e tredici i capitoli. Il percorso di N5 verso questo libro ne indica il nucleo, i capitoli 1-6 e i capitoli 9-13, con la Sezione 8.6. Questo libro usa anche il resto dei capitoli 7 e 8. Il Capitolo 7 dà il principio dell'argomento, la forma locale $z \mapsto z^k$ di un'applicazione olomorfa e il teorema dell'applicazione aperta, per i capitoli 1 e 2. Il Capitolo 8 dà la proprietà del valor medio, il principio del massimo, la formula di Poisson, il problema di Dirichlet nel disco e il principio di Harnack, per i capitoli 4 e 9. Il Capitolo 9 di N5 dà le applicazioni di Möbius e gli automorfismi del disco e del semipiano, per i capitoli 1, 9 e 10. Il Capitolo 10 dà il teorema di rappresentazione conforme di Riemann, per la dimostrazione dell'uniformizzazione. Il Capitolo 11 dà il teorema di Mittag-Leffler, per la Sezione 6.3. Il Capitolo 12 dà il prolungamento analitico e il teorema di monodromia, per il Capitolo 1, e la funzione theta, per la Sezione 7.7. Il Capitolo 13 dà il toro $\mathbb{C}/\Lambda$, la funzione $\wp$, il gruppo modulare e l'invariante $j$, per quasi ogni capitolo.

Da G4 servono il suo percorso principale, i capitoli 1-5 e 7-9 con le sezioni 10.1-10.4, più due pezzi. Il Capitolo 6 dà i fibrati vettoriali con le loro funzioni di transizione, per i fibrati in rette del Capitolo 5. La Sezione 10.7 dà il teorema di de Rham, per i periodi della Sezione 3.5 e la decomposizione di Hodge della Sezione 4.5. La Sezione 2.4 usa anche il teorema secondo cui ogni varietà liscia ammette una triangolazione, che G4 enuncia nella Sezione 4.8. Da G5 ti serve il suo percorso verso questo libro: i capitoli 1-8, le sezioni 9.1-9.5 e 10.1-10.3, e il Capitolo 11. G5 dà i rivestimenti, la classificazione delle superfici chiuse e la prima omologia di una superficie con la sua forma di intersezione.

La chiusura di questo libro comprende anche A1-A4, F1, F3, G1, N1, N2 e N3, e i volumi scolastici. Da N2 ti serve il teorema delle funzioni implicite, per le curve piane della Sezione 1.6, e il teorema della funzione inversa, per la Sezione 7.6, tutti e due da N2, Capitolo 8. Da G1 ti serve lo spazio delle orbite della Sezione 3.5, per i quozienti della Sezione 2.7. Da N3 ti serve il completamento di uno spazio metrico della Sezione 3.5, per le forme a quadrato integrabile della Sezione 4.3. Da A3 ti servono i gruppi abeliani liberi della Sezione 8.2, per i divisori del Capitolo 5. Da A4 ti serve il campo delle frazioni della Sezione 3.5, e da A2 il grado di un'estensione di campi della Sezione 1.7, per i campi di funzioni del Capitolo 8.

Fai prima il test @sec:g6-are-you-ready. Servono circa 45 minuti. Ogni risposta indica la sezione di N5, G4 o G5 che insegna quell'abilità, così una risposta sbagliata ti dice che cosa leggere prima di iniziare.

## Come è fatto un capitolo

Ogni capitolo ha le stesse parti.

1. Una figura e una domanda a cui il capitolo risponde.
2. Obiettivi: che cosa potrai fare dopo il capitolo.
3. Prerequisiti: i capitoli di questo libro e dei libri precedenti che il capitolo usa.
4. Le sezioni. Ogni sezione comincia con una superficie su cui puoi calcolare a mano. Poi dà le definizioni, i teoremi con le dimostrazioni complete e altri esempi. Una dimostrazione lunga, come quella del teorema di Riemann-Roch o quella dell'uniformizzazione, comincia con il suo piano in passi numerati, e la dimostrazione segue il piano. Un riquadro con il titolo «Attenzione» segnala un errore facile da commettere.
5. Algoritmi. Ogni capitolo dà algoritmi con programmi nel linguaggio Go. Esempi: il prolungamento di una radice di $F(x, y) = 0$ lungo un cammino, il genere di una superficie a partire dalla sua monodromia e il genere della curva modulare $X_0(N)$. I programmi stanno nella cartella `examples/G6` del codice sorgente del libro, con test che confrontano i loro numeri con valori che puoi calcolare a mano.
6. Lean. Lean è un programma che controlla ogni passo di una dimostrazione. La sua libreria Mathlib contiene varietà complesse, applicazioni di rivestimento, il semipiano superiore e il gruppo modulare. Non contiene il teorema di Riemann-Roch. Molte definizioni e teoremi di questo libro sono associati ai loro nomi in Mathlib, e ogni capitolo ha un esercizio in Lean. F1, Capitolo 12 insegna a leggere Lean.
7. «Verifica se hai capito» alla fine di ogni sezione: domande brevi, con le risposte alla fine del capitolo.
8. Note: la storia delle idee, dove portano nella matematica successiva e altri libri.
9. Un riepilogo.
10. Esercizi su una scala di quattro passi. Una stella (★) è un uso diretto di una sezione. Due stelle (★★) richiedono una scelta di metodo o due sezioni insieme. Tre stelle (★★★) richiedono un'idea, e alcune hanno un suggerimento. Quattro stelle (★★★★) sono problemi più difficili, alcuni tratti da articoli e libri classici. Ogni esercizio ha una soluzione o un suggerimento alla fine del suo capitolo.

Alcuni teoremi sono enunciati senza dimostrazione, perché le loro dimostrazioni sono lunghe o richiedono gli strumenti dei libri successivi. Esempi: il teorema di Radó secondo cui ogni superficie di Riemann ha una base numerabile, il teorema di annullamento di Riemann e il teorema di Chow sugli insiemi analitici nello spazio proiettivo. Il testo li contrassegna tutti, dice dove trovare la dimostrazione e la verifica su esempi. Molti capitoli finiscono con una sezione il cui titolo comincia con «Collegamento». Mostra dove il capitolo incontra un libro fuori dalla chiusura: G2, *Geometria classica*, G3, *Curve e superfici*, N7, *Analisi funzionale*, A5, *Teoria di Galois*, F6, *Teoria delle categorie* o T4, *Curve ellittiche*. Nessuna sezione successiva di questo libro usa una di queste sezioni.

## Come leggere

Le dimostrazioni sono il contenuto principale di questo libro. Leggi ogni dimostrazione con una matita in mano. Prima di leggere una dimostrazione, prova a trovarne l'idea da solo per qualche minuto. Dopo averla letta, chiudi il libro e riscrivi la dimostrazione con parole tue.

Calcola prima di leggere un teorema. Cinque superfici tornano in ogni capitolo, e ogni nuovo oggetto viene prima calcolato su queste.

- La sfera di Riemann $\mathbb{P}^1$, con le due carte $z$ e $1/z$. Ha genere 0, e le sue funzioni meromorfe sono le funzioni razionali.
- Il toro $\mathbb{C}/\Lambda$ di un reticolo $\Lambda$. Ha genere 1, il suo differenziale olomorfo è $dz$, e le sue funzioni sono le funzioni ellittiche di N5.
- La superficie di $y^2 = x^5 - 1$, con due fogli sopra il piano $x$. Ha genere 2, i suoi differenziali olomorfi sono $dx/y$ e $x \, dx/y$, e le funzioni con poli solo in $\infty$ sono i polinomi in $x$ e $y$.
- La quartica di Klein $x^3 y + y^3 z + z^3 x = 0$ nel piano proiettivo. Ha genere 3, 168 automorfismi e 24 punti di Weierstrass, e 24 ettagoni del piano iperbolico la ricoprono.
- Le curve di Fermat $x^d + y^d = z^d$. La curva di grado $d$ ha genere $(d - 1)(d - 2)/2$, così $d = 3$ dà un toro e $d = 4$ una superficie di genere 3.

Ogni capitolo calcola il suo oggetto su queste cinque, dal genere nel Capitolo 2 alla tassellazione con ettagoni nel Capitolo 10. Le risposte sono brevi. Su $y^2 = x^5 - 1$ lo spazio $L(n\infty)$ ha come base le $x^i y^j$ con $j \leq 1$ e $2i + 5j \leq n$, quindi $l(3\infty) = 2$, e gli ordini di polo 1 e 3 in $\infty$ mancano. Prima di leggere un teorema generale, verificalo su una delle cinque. Poi chiediti che cosa deve fare la dimostrazione generale che l'esempio non mostra. Il testo fa lo stesso.

Disegna i fogli. Quasi tutte le superfici di questo libro rivestono la sfera più volte, con punti di diramazione dove i fogli si incontrano. Disegna i punti di diramazione nel piano, i tagli tra loro e i fogli sopra i tagli. Segui un piccolo laccio attorno a ogni punto di diramazione e scrivi come permuta i fogli. Queste permutazioni danno il genere, i periodi e la base canonica di omologia.

Esegui il programma del capitolo dopo aver risolto a mano un caso piccolo. Il programma del Capitolo 8 ritrova la relazione $y^2 = x^5 - 1$ a partire dai dieci monomi $x^i y^j$ di ordine di polo al più 10 in $\infty$, che stanno in uno spazio di dimensione 9. Il programma del Capitolo 10 trova che $X_0(N)$ ha genere 0 per $N = 1$-10, 12, 13, 16, 18 e 25, e genere 1 per $N = 11$.

## Notazione

$X$ e $Y$ sono superfici di Riemann, connesse per definizione, e $g(X)$, o $g$, è il genere di una superficie compatta. $\mathbb{P}^1$ è la sfera di Riemann, che N5 scrive $\hat{\mathbb{C}}$, e $\mathbb{P}^n$ è lo spazio proiettivo complesso. $\mathbb{C}/\Lambda$ è il toro di un reticolo $\Lambda$. $\mathbb{D}$ è il disco unitario e $H$ è il semipiano superiore $\operatorname{Im} z > 0$. G4 scrive $\mathbb{H}^n$ per un semispazio chiuso, che questo libro non usa. Per una funzione meromorfa $f$ e un punto $p$, $\operatorname{ord}_p f$ è l'ordine di $f$ in $p$, ed $e_p$ è la molteplicità di un'applicazione olomorfa in $p$. $\partial$ e $\bar\partial$ sono le parti di tipo $(1, 0)$ e $(0, 1)$ della derivata esterna $d$, e $\star$ è l'operatore stella sulle 1-forme. $\operatorname{Res}_p \omega$ è il residuo di un differenziale meromorfo $\omega$ in $p$. N5 scrive $\operatorname{Res}(f, a)$ per il residuo di una funzione, che qui è $\operatorname{Res}_a f(z) \, dz$.

$\operatorname{div} f$ è il divisore di una funzione o di un differenziale, $\deg D$ è il grado di un divisore $D$, e $D \geq 0$ dice che $D$ non ha coefficienti negativi. $L(D)$ è lo spazio delle funzioni meromorfe $f$ con $\operatorname{div} f + D \geq 0$, e $l(D)$ è la sua dimensione. $K$ è un divisore canonico, il divisore di un differenziale meromorfo. $|D|$ è il sistema lineare completo di $D$ e $\varphi_D$ è la sua applicazione nello spazio proiettivo. $O(D)$ è il fibrato in rette di $D$. $H^1(D)$ è lo spazio delle code di Laurent modulo le funzioni globali della Sezione 6.3, e $h^1(D)$ è la sua dimensione. $\operatorname{Jac} X$ è la jacobiana di $X$, $A$ è l'applicazione di Abel-Jacobi, $\operatorname{Sym}^g X$ è la potenza simmetrica e $\theta(z, Z)$ è la funzione theta di Riemann di una matrice dei periodi $Z$. In genere 1 è la funzione theta di N5. $\operatorname{PSL}(2, \mathbb{R})$ è il gruppo delle applicazioni di Möbius di $H$, $\Gamma_0(N)$ e $\Gamma(N)$ sono i sottogruppi di congruenza di $\operatorname{PSL}(2, \mathbb{Z})$, $X_0(N)$ è la curva modulare di $\Gamma_0(N)$ e $j$ è l'invariante $j$. Un riferimento come «G5, Sezione 11.6» indica una sezione di G5. Un enunciato numerato di un libro precedente è citato nello stesso modo, prima con il nome del libro, come «N5, Teorema» e il suo numero.

## Le quattro parti

La Parte I, capitoli 1 e 2, riguarda superfici e applicazioni. Il Capitolo 1 definisce le superfici di Riemann per carte, costruisce le cinque superfici guida e dimostra che un'applicazione olomorfa ha forma locale $z \mapsto z^k$, così un'applicazione non costante tra superfici compatte è suriettiva. Il Capitolo 2 conta il grado di un'applicazione di questo tipo, dimostra la formula di Riemann-Hurwitz e trova il genere di ogni superficie guida. Dimostra anche il teorema di esistenza di Riemann e la maggiorazione $84(g - 1)$ di Hurwitz sugli automorfismi.

La Parte II, capitoli 3-6, riguarda le forme e il teorema di Riemann-Roch. Il Capitolo 3 studia i differenziali olomorfi e meromorfi, con i loro periodi e residui. Il Capitolo 4 dimostra la decomposizione di Hodge su una superficie e ne deduce che una superficie compatta di genere $g$ ha $g$ differenziali olomorfi e molte funzioni meromorfe. Il Capitolo 5 definisce i divisori, gli spazi $L(D)$ e i fibrati in rette, e manda una superficie nello spazio proiettivo per mezzo di un sistema lineare. Il Capitolo 6 dimostra la dualità di Serre e il teorema di Riemann-Roch, e trova i punti di Weierstrass.

La Parte III, capitoli 7 e 8, riguarda le jacobiane e le curve. Il Capitolo 7 costruisce la matrice dei periodi e la jacobiana, e dimostra il teorema di Abel e l'inversione di Jacobi, con la funzione theta. Il Capitolo 8 dà un embedding di ogni superficie compatta nello spazio proiettivo per mezzo di un divisore di grado grande, mostra che l'immagine è una curva algebrica liscia e mette in corrispondenza le superfici compatte con i loro campi di funzioni meromorfe.

La Parte IV, capitoli 9 e 10, riguarda l'uniformizzazione. Il Capitolo 9 dimostra con il metodo di Perron che ogni superficie di Riemann semplicemente connessa è $\mathbb{P}^1$, $\mathbb{C}$ o $\mathbb{D}$, e trova ogni superficie come quoziente di una di queste. Il Capitolo 10 studia i gruppi fuchsiani attraverso i loro domini fondamentali, dimostra il teorema del poligono di Poincaré per i poligoni compatti e calcola il genere delle curve modulari.

## Percorsi di lettura

Puoi leggere il libro in ordine. I percorsi qui sotto sono più brevi, e quasi tutti i percorsi dopo il nucleo porta a un libro successivo. Ogni percorso contiene tutte le sezioni che le sue sezioni usano.

- Il nucleo, per ogni lettore: i capitoli 1-6.
- Il percorso verso il traguardo e la sua conseguenza: il nucleo, poi i capitoli 7 e 8. Chi vuole solo le curve può prendere le sezioni 8.1-8.6 dopo il nucleo.
- Il percorso verso G15, *Geometria complessa*: i capitoli 1-8.
- Il percorso verso G31, *Varietà iperboliche di dimensione 3*: i capitoli 1-5, le sezioni 6.1-6.5 e i capitoli 9 e 10.
- Il percorso verso T7, *Forme modulari*: il nucleo, poi i capitoli 9 e 10.
- Un corso di un semestre: il nucleo e le sezioni 8.1-8.4, con il Capitolo 9 come progetto.
