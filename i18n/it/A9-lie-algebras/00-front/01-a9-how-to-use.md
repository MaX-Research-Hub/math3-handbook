---
title: Come usare questo libro
source: content/A9-lie-algebras/00-front/01-a9-how-to-use.md
source_hash: "9a0ee554"
translator: agent
reviewed_by: ""
---

Prendi le tre matrici $e = \begin{pmatrix} 0 & 1 \\ 0 & 0 \end{pmatrix}$, $h = \begin{pmatrix} 1 & 0 \\ 0 & -1 \end{pmatrix}$ e $f = \begin{pmatrix} 0 & 0 \\ 1 & 0 \end{pmatrix}$. I loro commutatori sono $[h, e] = 2e$, $[h, f] = -2f$ e $[e, f] = h$. Queste tre regole decidono ogni modulo di dimensione finita dell'algebra $\mathfrak{sl}_2$ che le matrici generano. C'è un modulo irriducibile in ogni dimensione $m + 1$, e su di esso $h$ ha gli autovalori $m, m - 2, \dots, -m$. In $\mathfrak{sl}_3$ le matrici diagonali prendono il posto di $h$. I loro autovalori sulle sei unità matriciali fuori diagonale sono i sei vertici di un esagono regolare, il sistema di radici $A_2$. Questo libro mostra che ogni algebra di Lie semisemplice su $\mathbb{C}$ nasce da un quadro di questo tipo, e che i quadri sono pochi. La @fig:a9-chapter-graph mostra i dodici capitoli del libro e come dipendono l'uno dall'altro.

::: figure fig:a9-chapter-graph {fig=a9-front-chapter-graph width=0.95}
I dodici capitoli di questo libro in cinque parti, con titoli brevi. Ogni casella indica la propria parte e le caselle di ogni parte condividono un colore. Una freccia da un capitolo a un altro dice che il secondo capitolo usa il primo. Un capitolo usa anche ogni capitolo dal quale un percorso di frecce lo raggiunge.
:::

## Perché leggerlo

Un'algebra di Lie è uno spazio vettoriale con un prodotto, il commutatore, che è bilineare e alternante e soddisfa l'identità di Jacobi. Ogni spazio di matrici chiuso rispetto al commutatore $[x, y] = xy - yx$ è un'algebra di Lie, così come $\mathbb{R}^3$ con il prodotto vettoriale. Lo spazio tangente di un gruppo di matrici nell'identità è un'algebra di Lie.

La prima metà del libro è la teoria della struttura. Un'algebra semisemplice su $\mathbb{C}$ ha una forma di Killing non degenere e una sottoalgebra di Cartan, che agisce sul resto tramite matrici diagonali che commutano. Gli autovalori di questa azione sono le radici. Formano un sistema di radici, e un sistema di radici ha un codice breve, il suo diagramma di Dynkin. Ci sono quattro famiglie infinite di diagrammi, $A_n$, $B_n$, $C_n$ e $D_n$, e cinque eccezionali, $E_6$, $E_7$, $E_8$, $F_4$ e $G_2$. Così le algebre di Lie semisemplici su $\mathbb{C}$ si dispongono in un elenco che sta su una pagina.

La seconda metà è la teoria dei moduli. Per il teorema di Weyl, ogni modulo di dimensione finita di un'algebra semisemplice su $\mathbb{C}$ è una somma diretta di moduli irriducibili. Ogni modulo irriducibile ha un peso massimo. La formula dei caratteri di Weyl dà la dimensione di ciascuno dei suoi spazi di peso, e la formula di Weyl per la dimensione dà quella del modulo come prodotto sulle radici positive.

Quando avrai finito il libro saprai:

- scrivere la tabella del commutatore di una piccola algebra di Lie, verificare l'identità di Jacobi e trovare i suoi ideali, il suo centro e la sua algebra derivata;
- costruire ogni modulo irriducibile di $\mathfrak{sl}_2$, decomporre i prodotti tensoriali con la formula di Clebsch-Gordan e calcolare l'elemento di Casimir su ogni modulo;
- calcolare una forma di Killing, dimostrare i criteri di Cartan e stabilire tramite la forma di Killing se un'algebra è semisemplice;
- dimostrare il teorema di Weyl secondo cui ogni modulo di dimensione finita di un'algebra di Lie semisemplice su $\mathbb{C}$ è semisemplice;
- trovare una sottoalgebra di Cartan e la decomposizione in spazi delle radici di $\mathfrak{sl}_n$, $\mathfrak{so}_n$ e $\mathfrak{sp}_{2n}$, e dimostrare che ogni spazio delle radici ha dimensione 1;
- trovare una base di un sistema di radici, la sua radice massima e il suo gruppo di Weyl, e dimostrare che il gruppo di Weyl agisce liberamente e transitivamente sulle camere di Weyl;
- dimostrare la classificazione dei diagrammi di Dynkin connessi, costruire ogni sistema di radici e leggere da essi la dimensione di ogni algebra di Lie semplice;
- costruire i moduli di Verma e i loro quozienti irriducibili, e dimostrare che $L(\lambda)$ ha dimensione finita esattamente quando $\lambda$ è dominante intero;
- calcolare le molteplicità di peso con la formula di Freudenthal, dimostrare la formula dei caratteri di Weyl e calcolare le dimensioni con la formula di Weyl per la dimensione.

## A chi è destinato questo libro

Il libro è destinato a studenti del quarto anno universitario che hanno completato A6 Moduli. A11 Gruppi algebrici, A19 Rappresentazioni di quiver, A20 Algebre di Kac-Moody, A28 Rango tensoriale, C14 Meccanica quantistica, F25 Categorie tensoriali e G12 Gruppi di Lie partono da questo libro.

Di A6 servono i Capitoli 1, 2, 5, 8, 9 e 10, che formano il percorso di lettura da A6 a questo libro. Forniscono i moduli, le successioni esatte, i prodotti tensoriali, le algebre tensoriale e simmetrica, la lunghezza e i moduli semisemplici con il lemma di Schur.

Da A2 Algebra lineare avanzata servono i capitoli 4, 5, 10, 11 e 12. Trattano gli operatori che commutano, la decomposizione di Jordan-Chevalley, le forme bilineari, i prodotti tensoriali e le potenze simmetrica ed esterna. Il teorema di Lie del Capitolo 3 estende l'autovettore comune di A2, Capitolo 4, dagli operatori che commutano a un'algebra di operatori risolubile.

Da A3 Gruppi servono i capitoli 10 e 11, con la Sezione 7.6. Trattano la serie derivata e la serie centrale discendente, i gruppi risolubili e nilpotenti, le presentazioni e le simmetrie del cubo. Il Capitolo 3 di questo libro riprende le due serie di A3 per le algebre di Lie. I gruppi diedrali e le simmetrie del cubo tornano nel Capitolo 8 come gruppi di Weyl di $A_2$, $B_2$, $G_2$ e $B_n$.

Da A1 Algebra lineare servono il prodotto vettoriale, la traccia, le riflessioni rispetto a un iperpiano e i criteri per una matrice definita positiva. Tra i libri che servono, anche indirettamente, ci sono pure A4, F1, N1 e i volumi scolastici tranne S22. G4 Varietà, A8 Rappresentazioni di gruppi finiti e D2 Combinatoria invece non servono. Quattro sezioni portano verso questi libri, e le puoi saltare: la Sezione 1.9 per G4, la Sezione 2.9 per D2, e le Sezioni 5.8 e 12.10 per A8. Fai prima il test della @sec:a9-are-you-ready. Richiede circa 45 minuti. Ogni risposta indica la sezione di A2, A3 o A6 che insegna la competenza, così una risposta sbagliata ti dice cosa leggere prima di iniziare.

## Come è fatto un capitolo

Ogni capitolo ha le stesse parti.

1. Una figura e una domanda iniziale su una delle algebre della @sec:a9-algebras, ad esempio quali matrici di $\mathfrak{sl}_2$ commutano con $h$. Il capitolo risponde alla domanda a mano su quella algebra prima di enunciare un teorema per tutte le algebre.
2. Obiettivi: cosa sai fare dopo il capitolo.
3. Prerequisiti: i capitoli di questo libro e di libri precedenti che il capitolo utilizza.
4. Le sezioni. Ogni sezione dà definizioni, teoremi con dimostrazioni complete ed esempi svolti. Una dimostrazione lunga inizia con il suo piano in passi numerati, e la dimostrazione segue il piano.
5. Programmi. Ogni capitolo ha un pacchetto nel linguaggio Go, nella cartella `examples/A9` dei sorgenti del libro, con test che lo verificano. Ogni capitolo ha anche da 9 a 11 figure, ciascuna disegnata da un programma nella cartella `figs/A9`.
6. «Verifica se hai capito» alla fine di ogni sezione: domande brevi, con le risposte alla fine del capitolo.
7. Note: la storia delle idee, dove esse conducono nella matematica successiva e altri libri.
8. Un riassunto.
9. Diciotto esercizi su una scala di quattro livelli. Una stella (★) è un uso diretto di una sezione, e quattro stelle (★★★★) sono problemi più difficili, alcuni tratti da articoli classici. Un esercizio ti chiede di calcolare con il programma del capitolo, e uno ti chiede di scrivere una dimostrazione in Lean. Ogni esercizio ha una soluzione o un suggerimento.

Alcuni teoremi sono enunciati senza dimostrazione, perché le loro dimostrazioni richiedono più di quanto questo libro può contenere. Tra essi i teoremi di Levi e di Ado nel Capitolo 5, il coniugio delle sottoalgebre di Cartan nel Capitolo 6 e il teorema di Serre nel Capitolo 9. Il testo li segnala tutti, indica dove trovare la dimostrazione e li verifica sulle algebre del libro.

Lean è un programma al computer che verifica ogni passo di una dimostrazione, e F1, Capitolo 12 insegna a leggerlo. La libreria della serie ha un modulo per ogni capitolo di questo libro. La libreria Lean Mathlib contiene algebre di Lie, i teoremi di Engel e di Lie, la forma di Killing, i sistemi di radici e il gruppo di Weyl. Non contiene il teorema di Weyl sulla completa riducibilità, né il teorema PBW, né la formula dei caratteri di Weyl, quindi questi risultati non hanno ancora una dimostrazione in Lean.

## Come leggere

Le dimostrazioni sono il contenuto principale di questo libro. Leggi ogni dimostrazione con una matita in mano. Prima di leggere la dimostrazione di un teorema generale, verifica il teorema a mano su una delle algebre. Dopo aver letto la dimostrazione, chiudi il libro e riscrivila con parole tue.

Il libro segue tre regole.

- Le stesse algebre attraversano tutto il libro, e la @sec:a9-algebras le elenca. I sistemi di radici $A_2$, $B_2$ e $G_2$ nel piano tornano in ogni capitolo dal Capitolo 6 in poi, e il Capitolo 9 aggiunge $E_8$ in $\mathbb{R}^8$.
- Una figura o un commutatore svolto precede ogni passo astratto, e ogni teorema è seguito da una verifica su una delle algebre.
- Un programma Go ricalcola ogni tabella di commutatori, forma di Killing, sistema di radici, ordine del gruppo di Weyl e carattere del testo, con aritmetica esatta sui razionali.

Puoi verificare alcuni numeri del libro fin d'ora. Nella base $e, h, f$ di $\mathfrak{sl}_2$ la forma di Killing ha $\kappa(e, f) = 4$ e $\kappa(h, h) = 8$. Quindi $\kappa(x, y) = 4 \operatorname{tr}(xy)$, e il determinante della sua matrice è $-128$. Su $\mathfrak{sl}_3$ la forma di Killing è $6 \operatorname{tr}(xy)$, e su $\mathfrak{so}_3$ è $-2$ volte il prodotto scalare. Il modulo di $\mathfrak{sl}_3$ con peso massimo $(2, 2)$ ha dimensione 27, e il suo spazio di peso di peso 0 ha dimensione 3. Il sistema di radici $E_8$ ha 240 radici, e il suo gruppo di Weyl ha ordine 696729600. I capitoli 4, 8, 9 e 12 spiegano questi numeri.

## Notazione

Tutte le algebre di Lie sono su un campo $k$, e dal Capitolo 4 in poi su $\mathbb{C}$ salvo indicazioni contrarie. $L$ è un'algebra di Lie e $\mathfrak{g}$ una semisemplice. $[x, y]$ è il commutatore, e $\operatorname{ad} x$ è l'applicazione $y \mapsto [x, y]$. $\mathfrak{n}_n$ e $\mathfrak{b}_n$ sono le matrici $n \times n$ strettamente triangolari superiori e triangolari superiori. $V(m)$ è il modulo irriducibile di $\mathfrak{sl}_2$ di dimensione $m + 1$. $L^{(i)}$ è la serie derivata, $L^i$ la serie centrale discendente, $Z(L)$ il centro e $\kappa$ la forma di Killing.

$\mathfrak{h}$ è una sottoalgebra di Cartan, $\Phi$ l'insieme delle radici e $L_\alpha$ lo spazio della radice $\alpha$. $\langle \beta, \alpha \rangle = 2(\beta, \alpha)/(\alpha, \alpha)$, e $s_\alpha$ è la riflessione rispetto all'iperpiano ortogonale ad $\alpha$. $\alpha_1, \dots, \alpha_\ell$ sono le radici semplici, $\Phi^+$ le radici positive, $W$ il gruppo di Weyl, $\omega_1, \dots, \omega_\ell$ i pesi fondamentali e $\rho$ il vettore di Weyl. $U(L)$ è l'algebra inviluppante universale, $M(\lambda)$ il modulo di Verma e $L(\lambda)$ il suo quoziente irriducibile.

Le radici si scrivono nella base delle radici semplici, e i pesi nella base dei pesi fondamentali, come $(2, 2)$ per $2\omega_1 + 2\omega_2$. Le matrici di Cartan e la numerazione delle radici semplici seguono Bourbaki: l'elemento $(i, j)$ è $\langle \alpha_i, \alpha_j \rangle$. La lettera $h$ denota l'elemento di $\mathfrak{sl}_2$, e $\mathfrak{h}$ una sottoalgebra di Cartan. Un riferimento come «A2, Teorema 5.4» indica un risultato di A2.

## Le cinque parti

La Parte I, capitoli 1 e 2, riguarda le algebre di Lie e $\mathfrak{sl}_2$. Il Capitolo 1 introduce il commutatore, le algebre classiche, gli ideali, le derivazioni e i moduli, e dimostra che $\mathfrak{sl}_2$ è semplice. Il Capitolo 2 costruisce ogni modulo irriducibile di $\mathfrak{sl}_2$ da una scala di monomi.

La Parte II, capitoli da 3 a 5, riguarda le algebre risolubili e semisemplici. Il Capitolo 3 dimostra i teoremi di Engel e di Lie. Il Capitolo 4 costruisce la forma di Killing e dimostra i criteri di Cartan. Il Capitolo 5 costruisce la decomposizione di Jordan astratta e l'elemento di Casimir, e dimostra il teorema di Weyl.

La Parte III, capitoli da 6 a 8, è la teoria delle radici. Il Capitolo 6 trova la decomposizione in spazi delle radici e una copia di $\mathfrak{sl}_2$ per ogni radice. Il Capitolo 7 enuncia gli assiomi di un sistema di radici e disegna i quattro sistemi di radici di rango 2. Il Capitolo 8 costruisce il gruppo di Weyl e la sua azione sulle camere.

La Parte IV, Capitolo 9, è la classificazione, il traguardo del libro. Dimostra che i diagrammi di Dynkin connessi sono i nove tipi $A_n$, $B_n$, $C_n$, $D_n$, $E_6$, $E_7$, $E_8$, $F_4$ e $G_2$. Poi ritorna dai sistemi di radici alle algebre di Lie semplici.

La Parte V, capitoli da 10 a 12, riguarda i moduli. Il Capitolo 10 costruisce l'algebra inviluppante universale e dimostra il teorema di Poincaré-Birkhoff-Witt. Il Capitolo 11 costruisce i moduli di Verma e mette in corrispondenza i moduli irriducibili di dimensione finita con i pesi dominanti. Il Capitolo 12 dimostra la formula di Freudenthal e le formule di Weyl per il carattere e la dimensione.

## Percorsi di lettura

Puoi leggere il libro in ordine. I percorsi seguenti sono più brevi, e ciascuno conduce a un gruppo di libri successivi. Il programma della @fig:a9-chapter-graph verifica che ogni percorso contenga tutti i capitoli che i suoi capitoli utilizzano.

- Il nucleo, per ogni lettore: capitoli da 1 a 6.
- Il percorso verso il traguardo, e verso A11 Gruppi algebrici e A19 Rappresentazioni di quiver: il nucleo, poi i capitoli 7, 8 e 9. La Sezione 9.7 spiega che cos'è un'algebra di Lie con generatori e relazioni, e la Sezione 10.6 costruisce l'algebra di Lie libera che sta dietro.
- Il percorso verso G12 Gruppi di Lie: il nucleo, poi i capitoli da 7 a 12. G12 usa l'elenco di tutti i tipi nel Capitolo 9 per classificare i gruppi compatti.
- Il percorso verso A20 Algebre di Kac-Moody, F25 Categorie tensoriali, A28 Rango tensoriale e C14 Meccanica quantistica: capitoli da 1 a 12, in ordine.
- Il percorso per un lettore che vuole prima la teoria di $\mathfrak{sl}_2$: capitoli 1 e 2, poi le Sezioni da 10.1 a 10.5 sull'algebra inviluppante universale di $\mathfrak{sl}_2$.
- Un corso di un semestre: capitoli da 1 a 7.
