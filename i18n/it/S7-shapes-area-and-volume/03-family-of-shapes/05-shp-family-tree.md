---
title: L'albero genealogico
source: content/S7-shapes-area-and-volume/03-family-of-shapes/05-shp-family-tree.md
source_hash: "d133031d"
translator: agent
reviewed_by: ""
---

Ben non aveva ragione quando ha detto che l'aquilone di Lan è un quadrato tirato. Però è vero il contrario: un quadrato è un aquilone! In questa sezione vedi come una figura può appartenere a molte famiglie. Disegni anche i segmenti che uniscono i vertici opposti di una figura.

## Una figura, molte famiglie

Ogni definizione di questo capitolo dice che cosa una figura deve avere, a volte con la parola «almeno». Non dice mai che cosa una figura non deve avere. Quindi una figura che ha più del necessario appartiene comunque alla famiglia. Un quadrato ha quattro angoli retti, quindi è un rettangolo. Un quadrato ha quattro lati uguali, quindi è un rombo. La @fig:shp-family-tree mette tutte le famiglie dei quadrilateri in un solo disegno.

::: figure fig:shp-family-tree {fig=s7-shp-family-tree width=0.95}
L'albero genealogico dei quadrilateri. Ogni freccia va da una famiglia a una famiglia più piccola, contenuta nella prima.
:::

Leggi una freccia come «ogni ... è un ...», dalla fine all'inizio. La freccia da parallelogramma a rettangolo dice: ogni rettangolo è un parallelogramma. Segui le frecce all'indietro partendo dal quadrato, e visiti tutte le famiglie dell'albero. Quindi un quadrato è un rettangolo, un rombo, un parallelogramma, un aquilone, un trapezio e un quadrilatero.

::: proposition prop:shp-square-family (Un quadrato è un rettangolo e un rombo)
Ogni quadrato è un rettangolo, e ogni quadrato è un rombo.
:::

::: proof (Perché funziona)
Un quadrato ha quattro angoli retti, e a un rettangolo servono quattro angoli retti. Quindi un quadrato è un rettangolo. Un quadrato ha quattro lati uguali, e a un rombo servono quattro lati uguali. Quindi un quadrato è un rombo.
:::

::: proposition prop:shp-rect-para (Un rettangolo è un parallelogramma)
Ogni rettangolo è un parallelogramma.
:::

::: proof (Perché funziona)
Prendi un rettangolo ABCD con AB in basso. I lati DA e BC incontrano entrambi AB formando un angolo retto, quindi sono entrambi perpendicolari ad AB. Due rette perpendicolari alla stessa retta puntano nella stessa direzione, come quando fai scorrere una squadretta lungo un righello nel Capitolo 1. Quindi DA e BC sono paralleli. Allo stesso modo AB e DC sono entrambi perpendicolari a BC, quindi sono paralleli. Due coppie di lati paralleli formano un parallelogramma.
:::

::: proposition prop:shp-rhombus-para (Un rombo è un parallelogramma e un aquilone)
Ogni rombo è un parallelogramma, e ogni rombo è un aquilone.
:::

::: proof (Perché funziona)
Prendi un rombo ABCD. I suoi quattro lati sono uguali, quindi AB e BC sono due lati uguali e consecutivi, e così anche CD e DA. Quindi è un aquilone. Ora traccia il segmento AC. Il triangolo ABC ha due lati uguali, BA e BC, quindi i suoi angoli BAC e BCA sono uguali per la @prop:shp-iso-base. I triangoli ABC e ADC hanno gli stessi tre lati, quindi uno combacia con l'altro, e l'angolo BCA è uguale all'angolo DCA. Quindi l'angolo BAC è uguale all'angolo DCA. Questi due angoli formano una Z con AB, AC e DC. Quando gli angoli di una Z sono uguali, il tratto in alto e quello in basso sono paralleli, quindi AB e DC sono paralleli. Allo stesso modo AD e BC sono paralleli.
:::

Le altre frecce si spiegano in fretta. Un parallelogramma ha due coppie di lati paralleli, quindi ha almeno una coppia: è un trapezio. Un trapezio e un aquilone hanno quattro lati, quindi sono quadrilateri.

::: pitfall pit:shp-backwards (Le frecce vanno in una sola direzione)
Ogni quadrato è un rettangolo. Ma non ogni rettangolo è un quadrato: una pagina di un libro ha quattro angoli retti, ma i suoi lati non sono tutti uguali. Allo stesso modo, ogni rombo è un aquilone, ma l'aquilone di Lan non è un rombo. Una freccia dell'albero vale in un solo verso.
:::

## Diagonali

Una **diagonale** di un poligono è un segmento che unisce due vertici non vicini. Un quadrilatero ha due diagonali. I due bastoni incrociati dell'aquilone di Lan stanno lungo le sue diagonali. La @fig:shp-diagonals mostra le diagonali di cinque quadrilateri.

::: figure fig:shp-diagonals {fig=s7-shp-diagonals width=0.9}
Le diagonali di cinque quadrilateri, tratteggiate. I trattini mostrano le metà uguali, e un quadratino mostra l'angolo retto dove le diagonali si incrociano.
:::

Misura le diagonali nella figura, oppure disegna le tue figure e misura. Trovi queste proprietà.

- In un parallelogramma, ogni diagonale divide l'altra in due metà uguali.
- In un rettangolo, le due diagonali sono anche uguali tra loro. Quindi le quattro metà sono uguali.
- In un rombo, le diagonali si incrociano ad angolo retto.
- In un aquilone, le diagonali si incrociano ad angolo retto, e una diagonale divide l'altra a metà.
- Un quadrato è un rettangolo e un rombo, quindi le sue diagonali hanno tutte queste proprietà.

Qui l'albero genealogico fa risparmiare lavoro. Una proprietà valida per ogni parallelogramma è valida anche per ogni rettangolo, ogni rombo e ogni quadrato, perché sono tutti parallelogrammi.

Un poligono con più lati ha più diagonali. Da ogni vertice, una diagonale va a ogni altro vertice tranne i due accanto. Quindi un poligono con $n$ vertici ha $n - 3$ diagonali da ogni vertice. La @fig:shp-count-diagonals mostra tutte le diagonali di tre poligoni.

::: figure fig:shp-count-diagonals {fig=s7-shp-count-diagonals width=0.65}
Tutte le diagonali di un quadrilatero, un pentagono e un esagono.
:::

::: example ex:shp-count-diagonals (Conta le diagonali di un esagono)
Un esagono ha 6 vertici. Da ogni vertice ci sono $6 - 3 = 3$ diagonali, quindi contiamo $6 \times 3 = 18$. Ma abbiamo contato ogni diagonale due volte, una volta da ogni estremità. Quindi un esagono ha $18 \div 2 = 9$ diagonali. Allo stesso modo, un pentagono ha $5 \times 2 \div 2 = 5$ diagonali, e un ottagono ha $8 \times 5 \div 2 = 20$.
:::

## Gioco: indovina la mia figura

Questo è un gioco per due o più giocatori. Copia le sei carte della @fig:shp-game su cartoncino e ritagliale.

::: figure fig:shp-game {fig=s7-shp-game width=0.85}
Le sei carte del gioco: un quadrato, un rettangolo, un rombo, un parallelogramma, un trapezio e un aquilone.
:::

1. Un giocatore prende una carta in segreto.
2. Gli altri giocatori fanno domande sui lati, gli angoli o le diagonali. La risposta deve essere sì o no. «È un quadrato?» non è permesso.
3. Dopo ogni risposta, i giocatori girano le carte che non vanno bene.
4. Quando resta una sola carta, i giocatori ne dicono il nome. Contate le domande, poi un altro giocatore prende una carta. Vince chi indovina una carta con meno domande.

Kim prende una carta. Ben chiede: «Ha un angolo retto?» «No.» «Ha due coppie di lati paralleli?» «Sì.» «I suoi lati sono tutti uguali?» «No.» «È il parallelogramma, carta S!» A Ben sono bastate tre domande.

::: check chk:shp-family
1. Ogni rombo è un quadrato? Ogni quadrato è un rombo?
2. A quali famiglie dell'albero appartiene un rettangolo?
3. Quante diagonali ha un poligono con 7 lati?
:::
