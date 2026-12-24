---
title: Figure su una griglia
source: content/S14-linear-functions/05-parallel-perpendicular/04-ppl-shapes.md
source_hash: "c7f69936"
translator: agent
reviewed_by: ""
---

Bao disegna una figura con quattro vertici su carta millimetrata. Sembra un rettangolo, ma i suoi lati non seguono le linee della griglia, così non può contare i quadratini per verificare gli angoli. Un goniometro dà angoli che sono solo approssimativamente giusti. La figura è un rettangolo o no? Con le pendenze possiamo decidere con numeri esatti. In questa sezione verifichiamo se parallelogrammi, rettangoli e triangoli rettangoli su una griglia lo sono davvero.

## Angoli retti in un triangolo

Ogni vertice di un triangolo su una griglia è il punto d'incontro di due lati. Per il @thm:ppl-perp, possiamo verificare se l'angolo in quel vertice è retto con le pendenze dei due lati.

::: proposition prop:ppl-right-angle (Un angolo retto in un vertice)
Siano $A$, $B$ e $C$ tre punti non allineati. Supponi che le rette $BA$ e $BC$ non siano verticali, con pendenze $m_1$ e $m_2$. Allora l'angolo $ABC$ è retto esattamente quando $m_1 \times m_2 = -1$. Se una delle due rette è verticale, l'angolo è retto esattamente quando l'altra è orizzontale.
:::

::: proof
L'angolo $ABC$ è retto esattamente quando le rette $BA$ e $BC$ sono perpendicolari. Quando entrambe le rette hanno una pendenza, questo accade esattamente quando $m_1 \times m_2 = -1$, per il @thm:ppl-perp. Quando $BA$ è verticale, l'unica retta per $B$ perpendicolare a $BA$ è la retta orizzontale per $B$, per S12. Quindi l'angolo è retto esattamente quando $BC$ è orizzontale. Lo stesso vale scambiando i nomi $A$ e $C$.
:::

::: example ex:ppl-right-triangle (Un triangolo rettangolo)
Dimostra che il triangolo con vertici $P = (0, 0)$, $Q = (4, 1)$ e $R = (-1, 4)$ ha un angolo retto.

Passo 1. La pendenza di $PQ$ è $\tfrac{1}{4}$ e la pendenza di $PR$ è $\frac{4}{-1} = -4$.

Passo 2. Il prodotto è $\tfrac{1}{4} \times (-4) = -1$.

Passo 3. Per la @prop:ppl-right-angle, l'angolo in $P$ è retto.
:::

::: example ex:ppl-almost (Un controesempio)
Cambiamo di poco un vertice: $P = (0, 0)$, $Q = (5, 1)$ e $R = (-1, 4)$. Le pendenze di $PQ$ e $PR$ sono $\tfrac{1}{5}$ e $-4$, con prodotto $-\tfrac{4}{5}$. Quindi l'angolo in $P$ non è retto. La pendenza di $QR$ è $\frac{4 - 1}{-1 - 5} = -\tfrac{1}{2}$. I suoi prodotti con $\tfrac{1}{5}$ e $-4$ sono $-\tfrac{1}{10}$ e 2, quindi nemmeno gli angoli in $Q$ e $R$ sono retti. In un disegno, l'angolo in $P$ sembra retto: è di circa 93 gradi. Solo i numeri dicono la verità.
:::

## Parallelogrammi e rettangoli

Ricorda da S12 che un parallelogramma è una figura con quattro vertici i cui lati opposti sono paralleli, e che un rettangolo è un parallelogramma con un angolo retto. Allora tutti e quattro i suoi angoli sono retti. Un quadrato è un rettangolo con quattro lati uguali.

::: example ex:ppl-rectangle (La figura di Bao)
La figura di Bao ha vertici $A = (0, 0)$, $B = (4, 2)$, $C = (3, 4)$ e $D = (-1, 2)$, in quest'ordine. È un rettangolo? La @fig:ppl-shapes la mostra.

Passo 1. Trova le pendenze dei quattro lati. $AB$: $\frac{2}{4} = \tfrac{1}{2}$. $BC$: $\frac{4 - 2}{3 - 4} = -2$. $CD$: $\frac{2 - 4}{-1 - 3} = \tfrac{1}{2}$. $DA$: $\frac{0 - 2}{0 - (-1)} = -2$.

Passo 2. Confronta i lati opposti. $AB$ e $CD$ hanno entrambi pendenza $\tfrac{1}{2}$. Sono rette diverse, perché $D$ non sta sulla retta $AB$: $\tfrac{1}{2} \times (-1) = -\tfrac{1}{2} \neq 2$. Quindi sono parallele. Allo stesso modo $BC$ e $DA$ sono parallele. Quindi $ABCD$ è un parallelogramma.

Passo 3. Verifica un angolo. In $A$ i lati hanno pendenze $\tfrac{1}{2}$ e $-2$, con prodotto $-1$. Quindi l'angolo in $A$ è retto.

Passo 4. Quindi $ABCD$ è un rettangolo. Non è un quadrato: $AB^{2} = 4^{2} + 2^{2} = 20$, ma $AD^{2} = 1^{2} + 2^{2} = 5$.
:::

::: figure fig:ppl-shapes {fig=s14-ppl-shapes width=0.55}
La figura di Bao con vertici $A = (0, 0)$, $B = (4, 2)$, $C = (3, 4)$ e $D = (-1, 2)$. I lati lunghi hanno pendenza $\tfrac{1}{2}$ e i lati corti hanno pendenza $-2$. Il prodotto è $-1$, quindi ogni vertice è un angolo retto.
:::

Il controllo del Passo 2 richiede attenzione all'ordine dei vertici. I lati di $ABCD$ sono $AB$, $BC$, $CD$ e $DA$. I segmenti $AC$ e $BD$ sono le diagonali, non i lati.

## Riconoscere un parallelogramma con un solo spostamento

C'è un criterio più breve per riconoscere un parallelogramma. Nella figura di Bao, lo spostamento da $A$ a $B$ è di 4 in orizzontale e 2 in verticale, e lo spostamento da $D$ a $C$ è pure di 4 in orizzontale e 2 in verticale.

::: proposition prop:ppl-same-walk (Spostamenti uguali danno un parallelogramma)
Siano $A$, $B$, $C$ e $D$ quattro punti, con $D$ non sulla retta $AB$. Supponi che lo spostamento da $A$ a $B$ sia uguale allo spostamento da $D$ a $C$: stesso numero di unità in orizzontale e stesso numero di unità in verticale. Allora $ABCD$ è un parallelogramma.
:::

::: proof
Sia lo spostamento da $A$ a $B$ e da $D$ a $C$ di $u$ unità in orizzontale e $v$ in verticale. Allora anche lo spostamento da $A$ a $D$ e da $B$ a $C$ è uguale. Infatti, se $A = (a_1, a_2)$ e $D = (d_1, d_2)$, allora $B = (a_1 + u, a_2 + v)$ e $C = (d_1 + u, d_2 + v)$. Quindi lo spostamento da $B$ a $C$ è di $d_1 - a_1$ unità in orizzontale e $d_2 - a_2$ in verticale, che è lo spostamento da $A$ a $D$.

Due spostamenti uguali danno rette con la stessa direzione: se $u \neq 0$, le rette $AB$ e $DC$ hanno entrambe pendenza $\frac{v}{u}$. Se $u = 0$, entrambe le rette sono verticali. Le rette sono diverse, perché $D$ non sta sulla retta $AB$. Quindi $AB$ e $DC$ sono parallele, per la Sezione 1.

Anche le rette $AD$ e $BC$ sono diverse. Poiché $D$ non sta sulla retta $AB$, i punti $A$, $B$ e $D$ non sono allineati, quindi $B$ non sta sulla retta $AD$. Gli spostamenti da $A$ a $D$ e da $B$ a $C$ sono uguali, quindi $AD$ e $BC$ sono parallele allo stesso modo. Quindi $ABCD$ è un parallelogramma.
:::

Questo criterio dà subito il quarto vertice di un parallelogramma. Se $A = (1, 1)$, $B = (5, 2)$ e $D = (2, 4)$, allora $C$ si ottiene spostando $D$ secondo lo spostamento da $A$ a $B$, cioè 4 in orizzontale e 1 in verticale: $C = (6, 5)$.

::: pitfall pit:ppl-wrong-pairs (Lati accoppiati male)
Nam verifica se $ABCD$ è un parallelogramma confrontando le pendenze di $AB$ e $BC$. Questi lati si incontrano in $B$, quindi non possono mai essere paralleli. Per un parallelogramma, confronta i lati opposti: $AB$ con $CD$ e $BC$ con $DA$. Per un angolo retto, confronta due lati che si incontrano in un vertice. Scrivi i quattro lati in ordine prima di iniziare.
:::

::: check chk:ppl-shapes
1. Il triangolo con vertici $(1, 1)$, $(3, 5)$ e $(7, 3)$ ha un angolo retto? In quale vertice?
2. La figura con vertici $(0, 0)$, $(3, 1)$, $(4, 4)$ e $(1, 3)$, in quest'ordine, è un parallelogramma? È un rettangolo?
3. Tre vertici di un parallelogramma $ABCD$ sono $A = (-2, 1)$, $B = (3, 2)$ e $D = (0, 5)$. Trova $C$.
4. Quali pendenze hanno le diagonali del quadrato con vertici $(0, 0)$, $(2, 0)$, $(2, 2)$ e $(0, 2)$? Sono perpendicolari?
:::
