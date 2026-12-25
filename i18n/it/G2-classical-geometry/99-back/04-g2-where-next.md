---
title: Come andare avanti
source: content/G2-classical-geometry/99-back/04-g2-where-next.md
source_hash: "377499b2"
translator: agent
reviewed_by: ""
---

Ora puoi lavorare in cinque geometrie: il piano e lo spazio euclideo, il piano affine, la sfera, il piano proiettivo e il piano iperbolico. Puoi trovare e classificare le loro isometrie e le loro trasformazioni, e hai dimostrato che ogni isometria di $\mathrm{E}^2$, $S^2$ e $\mathbf{H}^2$ è un prodotto di al massimo tre riflessioni. Sai calcolare con il birapporto, con le coordinate omogenee e con la forma di Lorentz, e sai disegnare il piano iperbolico nel disco e nel semipiano. Il programma di Klein mette tutto questo in un solo quadro: una geometria è uno spazio con un gruppo, e i suoi teoremi sono le proprietà che il gruppo conserva. Molti volumi di questo manuale partono da qui.

## G25 Geometria di incidenza ed edifici

G25 parte dagli assiomi di un piano proiettivo nel Capitolo 8 e si chiede quali piani vengono da un campo. Il teorema di Desargues dà le coordinate da un anello a divisione, e il teorema di Pappo rende l'anello commutativo, come mostra la @sec:rpp-desargues-pappus per i piani $\mathbf{P}^2(D)$. I piani finiti dei Capitoli 1 e 8 portano al teorema di Bruck e Ryser e al piano di ordine 10, che non esiste. I gruppi generati da riflessioni, che hai incontrato nelle tassellazioni del Capitolo 4 e nella @sec:pdh-tilings, diventano gruppi di Coxeter, e gli edifici di Tits li collegano ai gruppi di tipo di Lie. G25 richiede anche A7 Algebra commutativa.

## G3 Curve e superfici

G3 misura la curvatura di una superficie con la prima e la seconda forma fondamentale. La sfera del Capitolo 7 ha curvatura $1$, e il piano iperbolico dei Capitoli 10 e 11 ha curvatura $-1$. La metrica $(dx^2 + dy^2)/y^2$ del semipiano è una prima forma fondamentale. L'area di un triangolo è il suo eccesso sulla sfera e il suo difetto in $\mathbf{H}^2$, ed entrambi sono il primo caso del teorema di Gauss-Bonnet. Il teorema di Hilbert in G3 afferma che nessuna superficie completa in $\mathbb{R}^3$ ha curvatura costante $-1$. È per questo che il Capitolo 10 colloca il piano iperbolico nello spazio di Minkowski e non in $\mathbb{R}^3$. G3 richiede N2 e A2.

## G8 Geometria riemanniana

G8 studia lunghezze, angoli e curvatura su una varietà di qualsiasi dimensione. I suoi spazi a curvatura costante sono la sfera, lo spazio euclideo e lo spazio iperbolico, le tre geometrie del traguardo in ogni dimensione, e l'iperboloide del Capitolo 10 si estende a tutte le dimensioni con la forma $x_1^2 + \cdots + x_n^2 - x_{n+1}^2$. I teoremi di confronto misurano una varietà rispetto a questi tre spazi modello. G8 richiede G3, G4 Varietà e G5 Topologia algebrica.

## N5 Analisi complessa

Le applicazioni di Möbius del Capitolo 11 sono le applicazioni conformi della sfera di Riemann, e N5 le studia con gli strumenti delle funzioni olomorfe. Il teorema della rappresentazione di Riemann, il traguardo di N5, manda conformemente sul disco $\mathbb{D}$ ogni insieme aperto connesso $U \ne \mathbb{C}$ in cui ogni laccio si riduce a un punto. Il lemma di Schwarz-Pick afferma che ogni applicazione olomorfa di $\mathbb{D}$ in sé non aumenta la distanza iperbolica della @sec:pdh-metric. Dopo N5, G6 Superfici di Riemann mostra che ogni superficie di Riemann compatta di genere almeno $2$ è un quoziente di $\mathbb{D}$ per un gruppo di isometrie iperboliche, come suggerisce la tassellazione $\{7, 3\}$ del Capitolo 11.

## A4 Anelli

Questo libro ha dato per noti i campi finiti, oppure li ha costruiti a mano, come il campo con quattro elementi nella @sec:hax-finite-models. A4 costruisce ogni campo finito come quoziente $\mathbb{F}_p[x]/(f)$ con $f$ irriducibile, così i piani $\mathbf{P}^2(\mathbb{F}_q)$ del Capitolo 8 esistono per ogni potenza $q$ di un primo. La sua forma normale di Smith descrive i sottogruppi di $\mathbb{Z}^2$, come i sottoreticoli dei reticoli dei motivi del Capitolo 4. A4 richiede A2 e A3.

## Altri volumi

G7 Varietà algebriche studia gli insiemi di zeri dei polinomi nello spazio proiettivo, e le coniche dei Capitoli 6 e 9 sono i suoi primi esempi. G4 Varietà dà il linguaggio per gli spazi di G8 e per i gruppi $\mathrm{O}(3)$ e $\mathrm{O}^+(2,1)$ come varietà. G5 Topologia algebrica calcola il gruppo fondamentale del piano proiettivo reale della @sec:rpp-topology, un gruppo di ordine $2$, e lo usa per dimostrare che $\mathbb{RP}^2$ non è omeomorfo alla sfera.

## Da dove cominciare

Se ti attraggono gli assiomi e i piani finiti, leggi G25. Se vuoi la curvatura, leggi G3 e poi G8. Se ti sono piaciuti il disco e il semipiano, leggi N5 e poi G6. Se vuoi l'algebra che rende possibili le coordinate di questo libro, leggi A4.
