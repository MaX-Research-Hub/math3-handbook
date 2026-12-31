---
title: Note
source: content/D11-olympiad-combinatorics/08-colouring-tiling/notes.md
source_hash: "3d9649ca"
translator: agent
reviewed_by: ""
---

## Storia

La scacchiera mutilata dell'@ex:tile-mutilated è più antica della sua soluzione con i colori. Il filosofo M. Black la propose nel 1946 in un libro sul ragionamento, e M. Gardner e S. W. Golomb la resero poi famosa. R. E. Gomory trovò la dimostrazione del @thm:tile-gomory mediante un unico cammino chiuso. R. Honsberger la pubblicò nel 1973, in un libro di brevi dimostrazioni per il lettore generale [@honsberger1973].

Golomb inventò il nome poliomino nel 1954, in un articolo che usava colorazioni per stabilire quali scacchiere i poliomini ricoprono [@golomb1954]. L'induzione per quarti del @thm:tile-tromino proviene da quest'articolo. Il suo libro successivo raccoglie quattro decenni di risultati sui poliomini [@golomb1994]. D. W. Walkup dimostrò nel 1965 che i tetramini a T ricoprono la scacchiera $m \times n$ esattamente quando 4 divide sia $m$ sia $n$ [@walkup1965]. La condizione della @prop:tile-t-tetromino è la metà relativa ai colori del suo teorema.

N. G. de Bruijn studiò nel 1969 quali mattoni riempiono una scatola e introdusse a questo scopo la colorazione complessa della @sec:tile-weights [@debruijn1969]. Il teorema del lato intero del @thm:tile-integer-side divenne famoso grazie a S. Wagon, che nel 1987 ne raccolse quattordici dimostrazioni [@wagon1987]. La dimostrazione con la mezza unità e quella con l'integrale dell'@exr:tile-integer-side-complex sono due di queste.

I due problemi olimpici del capitolo provengono da due Olimpiadi Internazionali di Matematica. Il Problema 3 delle XXXIV Olimpiadi, tenutesi a Istanbul nel 1993, è il solitario della @prop:tile-solitaire [@imo1993]. Il Problema 3 delle XLV Olimpiadi, tenutesi ad Atene nel 2004, è il problema dei ganci dell'@exr:tile-hooks [@imo2004]. In entrambi i problemi una colorazione dà la condizione necessaria, e la maggior parte del lavoro consiste nella costruzione.

I giri del cavallo sono tra i problemi sulle scacchiere più antichi, ed Eulero ne scrisse nel 1759. A. J. Schwenk trovò nel 1991 esattamente quali scacchiere rettangolari hanno un giro chiuso del cavallo [@schwenk1991]. Una scacchiera con al massimo tante righe quante colonne ne ha uno, a meno che entrambi i lati siano dispari, che abbia 1, 2 o 4 righe, oppure che sia una delle scacchiere $3 \times 4$, $3 \times 6$ e $3 \times 8$. Il caso di quattro righe è la @prop:tile-knight.

P. W. Kasteleyn [@kasteleyn1961] e, indipendentemente, H. N. V. Temperley e M. E. Fisher [@temperley1961] trovarono la formula dell'@eq:tile-kasteleyn nel 1961. Volevano conoscere il numero di modi di disporre molecole di due atomi, i dimeri, su una superficie cristallina. Kasteleyn scrisse il numero degli accoppiamenti perfetti di un grafo planare come pfaffiano, una radice quadrata di un determinante, e questo metodo conta ancora le tassellazioni della maggior parte delle regioni.

## Dove porta

Una tassellazione a domino di una scacchiera è un [[perfect-matching|accoppiamento perfetto]] del suo grafo della griglia. Il Capitolo 12 di D1 dimostra il teorema di Hall, che stabilisce quando un grafo bipartito ha un accoppiamento perfetto, e la condizione di colorazione della @prop:tile-balance è il caso più semplice della condizione di Hall. Il Capitolo 2 di D3 dimostra il teorema di Tutte per gli accoppiamenti in grafi qualsiasi. Il Capitolo 10 di D3 esprime i conteggi nei grafi come determinanti, il metodo dietro l'@eq:tile-kasteleyn.

Il programma della @sec:tile-counting è un esempio del metodo della matrice di trasferimento del Capitolo 6 di D2. La tabella dei profili passa da una colonna alla successiva mediante una matrice fissa, per cui i conteggi $T(m, n)$ con $m$ fisso soddisfano una ricorrenza lineare in $n$, e la loro funzione generatrice è razionale. Le ricorrenze per due, tre e quattro righe in questo capitolo sono tre casi di questo fatto.

Le colorazioni che usano qualcosa di più dei numeri portano ai gruppi di tassellazione di J. H. Conway e J. C. Lagarias, e alle funzioni altezza di W. P. Thurston. Decidono alcune domande sulle tassellazioni che nessuna colorazione risolve. Le tassellazioni a domino di regioni grandi hanno anche una teoria loro propria. Su una scacchiera a forma di rombo, le tassellazioni scelte a caso sono ordinate vicino ai vertici e disordinate all'interno di un cerchio, un fatto scoperto negli anni novanta.

## Altri libri

[@engel1998] contiene un capitolo di dimostrazioni per colorazione con molti problemi olimpici, e un capitolo su giochi e invarianti. [@golomb1994] è il libro di riferimento sui poliomini, dai piccoli rompicapo ai teoremi su quali scacchiere ogni forma ricopre. [@honsberger1973] presenta la dimostrazione di Gomory e diverse altre brevi dimostrazioni su scacchiere nello stile di questo capitolo. [@wagon1987] è una breve e chiara panoramica, e le sue quattordici dimostrazioni mostrano quanti colori diversi può avere uno stesso problema.
