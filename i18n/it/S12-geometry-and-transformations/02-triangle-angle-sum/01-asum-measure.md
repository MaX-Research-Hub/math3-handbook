---
title: Misurare, strappare e dubitare
source: content/S12-geometry-and-transformations/02-triangle-angle-sum/01-asum-measure.md
source_hash: "78d410ec"
translator: agent
reviewed_by: ""
---

In S7 hai incontrato il fatto che gli angoli di un triangolo hanno per somma $180^\circ$ (@prop:prot-triangle-sum). L'hai trovato in tre modi. In questa sezione chiediamo quanto ci dice ciascuno di questi modi.

## Tre modi visti in S7

Prima hai misurato. Lan, Ben e Kim hanno misurato gli angoli di tre triangoli e hanno ottenuto le somme $178^\circ$, $181^\circ$ e $180^\circ$. Poi hai strappato i tre angoli di un triangolo di carta e li hai messi affiancati. Hanno riempito un angolo piatto (@fig:prot-tear). Infine hai disegnato una retta per un vertice parallela al lato opposto e hai visto due forme a Z (@fig:prot-parallel).

I primi due modi sono verifiche. Una verifica può mostrare che un enunciato è falso, ma non può mostrare che un enunciato è vero per ogni triangolo.

- Un goniometro legge con una precisione di circa un grado. Quindi tre angoli misurati possono essere sbagliati di tre gradi in tutto. Una somma di $181^\circ$ non ci dice se la somma vera è $180^\circ$ o $181^\circ$.
- I triangoli sono più di quanti qualcuno possa disegnarne. Ogni nuova verifica dà un triangolo in più, mai tutti.
- Gli angoli strappati non combaciano mai esattamente, e l'occhio non può vedere una differenza di mezzo grado.

::: example ex:asum-measure-error (Una misura che non decide nulla)
Ben disegna un triangolo e misura $47^\circ$, $71^\circ$ e $63^\circ$. La somma è $181^\circ$. Può dire che gli angoli del suo triangolo hanno per somma $181^\circ$?

No. Ogni lettura può essere sbagliata di un grado in più o in meno. Quindi la somma vera sta tra $178^\circ$ e $184^\circ$. La sua misura è compatibile con $180^\circ$, e anche con $181^\circ$. Una misura non può mai decidere tra due numeri così vicini.
:::

## Un triangolo con tre angoli retti

Un disegno è una dimostrazione? Ecco un motivo per dubitarne. La superficie della Terra è vicina a una sfera. Su una sfera, il percorso più breve tra due punti segue una circonferenza massima, come l'equatore o un meridiano. Le circonferenze massime sono le «rette» della sfera.

Un aereo parte dal Polo Nord $N$ e vola verso sud lungo un meridiano fino al punto $A$ sull'equatore, come nella @fig:asum-ball. Lì vira di un angolo retto e vola verso est lungo l'equatore, per un quarto di giro della Terra, fino a $B$. In $B$ vira di nuovo di un angolo retto e vola verso nord, fino a tornare in $N$. Il percorso è un triangolo con tre lati diritti. I suoi angoli in $A$ e $B$ sono angoli retti. I due meridiani formano in $N$ un quarto di giro, quindi anche l'angolo in $N$ è $90^\circ$.

::: figure fig:asum-ball {fig=s12-asum-ball width=0.45}
Un triangolo su una sfera. I suoi lati sono due meridiani e un quarto di equatore. Tutti e tre gli angoli sono retti, quindi la loro somma è $270^\circ$.
:::

La somma degli angoli di questo triangolo è $3 \times 90^\circ = 270^\circ$. Un triangolo piccolo su una sfera, come un triangolo disegnato su un campo da calcio, ha una somma degli angoli appena maggiore di $180^\circ$. Nessuna misura sul campo può vedere la differenza. Quindi la somma degli angoli di $180^\circ$ non è un fatto valido su ogni superficie. È un fatto sul piano, e la sua dimostrazione deve usare un fatto che è vero nel piano e falso su una sfera.

Il Capitolo 1 ha dato un fatto così. Su una sfera, due circonferenze massime si incontrano sempre, quindi non ci sono due rette parallele. Nel piano, c'è esattamente una parallela a una retta per un punto (@thm:apl-one-parallel), e le rette parallele formano angoli alterni uguali (@thm:apl-alternate). La dimostrazione nella sezione successiva usa questi due fatti.

## Che cosa dava per scontato il ragionamento di S7

Il terzo modo di S7 era un ragionamento, non una verifica. Ma dava per scontati tre fatti.

1. Esiste una retta per $C$ parallela ad $AB$.
2. I due angoli alle estremità di una Z su rette parallele sono uguali. In S7 l'hai visto facendo fare mezzo giro a una Z di carta.
3. In $C$, i tre angoli sono affiancati e riempiono un angolo piatto.

Il Capitolo 1 ha dimostrato il primo fatto con il @thm:apl-one-parallel e il secondo fatto con il @thm:apl-alternate, entrambi dal fatto fondamentale delle rette parallele. Il terzo fatto riguarda la posizione dei punti, e lo leggiamo dalla figura. In questo libro accettiamo fatti di posizione quando la figura li mostra. S16, *Geometria euclidea*, li dimostra a partire dagli assiomi.

::: check chk:asum-measure
1. Lan misura gli angoli di un triangolo: $62^\circ$, $59^\circ$ e $61^\circ$. Dice: «La somma è $182^\circ$, quindi questo triangolo è un'eccezione.» Che cosa le rispondi?
2. Kim strappa gli angoli da 50 triangoli di carta, e ogni volta riempiono un angolo piatto. Questo dimostra il teorema sulla somma degli angoli di un triangolo? Spiega perché.
3. Un triangolo su una sfera ha due angoli retti. Il suo terzo angolo è $0^\circ$? Usa la @fig:asum-ball.
:::
