---
title: Geometria e area
source: content/D11-olympiad-combinatorics/05-pigeonhole-arguments/03-php-area.md
source_hash: "d757aba6"
translator: agent
reviewed_by: ""
---

In geometria i cassetti sono pezzi del piano. D1 ha tagliato un quadrato di lato 1 in $n^2$ quadratini piccoli, e ha trovato due tra $n^2 + 1$ punti a distanza al più $\sqrt2/n$ (@ex:pig-square-points). Questa sezione usa lo stesso taglio con un conteggio più grande, e poi sostituisce i punti con l'area.

## Punti in un quadrato

::: example ex:php-fifty-one (Cinquantuno punti)
Cinquantuno punti sono in un quadrato di lato 1. Allora tre di essi stanno in un disco di raggio $\frac17$. Taglia il quadrato in $25$ quadratini piccoli di lato $\frac15$, come nella @fig:php-square-points. Poiché $51 > 2 \cdot 25$, il principio generale mette almeno $\lceil 51/25 \rceil = 3$ punti in un quadratino piccolo. Il disco centrato nel centro di quel quadratino piccolo e passante per i suoi vertici ha raggio metà della diagonale,
$$ \frac{\sqrt2}{10} \approx 0.1414 < 0.1428 \approx \frac17 . $$
Quindi il disco di raggio $\frac17$ con lo stesso centro contiene il quadratino piccolo e i tre punti.
:::

::: figure fig:php-square-points {fig=d11-php-square-points}
Cinquantuno punti casuali in un quadrato di lato 1, tagliato in una griglia $5 \times 5$. Il quadratino piccolo ombreggiato contiene almeno tre dei punti, e il cerchio di raggio $\frac17$ centrato nel suo centro passa all'esterno dei suoi vertici.
:::

I numeri sono stati scelti con cura. Con 25 cassetti, 51 è il numero minimo di punti che ne costringe tre in un cassetto. Il raggio $\frac17$ è un numero tondo poco più grande di $\frac{\sqrt2}{10}$. Nei problemi di questo tipo, ricava il numero di cassetti dal numero dei punti, poi verifica che un cassetto entri nella figura che il problema indica.

## L'area come cassetto

I punti non hanno dimensione, ma le regioni sì. L'area dà un principio dei cassetti per le regioni: se pezzi di area totale maggiore di $A$ stanno in una regione di area $A$, due dei pezzi si sovrappongono. Infatti se a due a due i pezzi non avessero punti in comune, l'area della loro unione sarebbe la somma delle loro aree, cioè maggiore di $A$. Ma l'unione sta nella regione, la cui area è solo $A$.

Un punto a coordinate intere è un punto $(a, b)$ del piano con coordinate intere. Scrivi $\mathbb{Z}^2$ per l'insieme dei punti a coordinate intere. Le rette $x = a$ e $y = b$ con $a$ e $b$ interi tagliano il piano in caselle unitarie, e ogni casella è un quadrato di lato 1 $[a, a+1) \times [b, b+1)$ con un punto a coordinate intere nel vertice in basso a sinistra.

::: theorem thm:php-blichfeldt (Lemma di Blichfeldt)
Sia $R$ una regione limitata del piano con area maggiore di 1. Allora $R$ contiene due punti distinti $x$ e $y$ tali che $x - y$ è un punto a coordinate intere [@blichfeldt1914].
:::

::: proof
Le caselle unitarie tagliano $R$ in un numero finito di pezzi, poiché $R$ è limitata. Per ogni punto a coordinate intere $u$, sia $R_u$ la parte di $R$ nella casella con vertice in basso a sinistra $u$, e spostiamola di $-u$. Il pezzo spostato $R_u - u$ sta nella casella unitaria $[0, 1) \times [0, 1)$, e ha la stessa area di $R_u$. La somma delle aree dei pezzi è l'area di $R$, che è maggiore di 1, l'area della casella. Quindi due pezzi spostati si sovrappongono: esistono punti a coordinate intere $u \ne v$ e un punto $z$ con $z \in R_u - u$ e $z \in R_v - v$. Allora $x = z + u$ sta in $R_u$ e $y = z + v$ sta in $R_v$, entrambi in $R$. Sono distinti, poiché $u \ne v$, e $x - y = u - v$ è un punto a coordinate intere.
:::

La @fig:php-blichfeldt illustra la dimostrazione. L'ellisse ha area circa $1.81$, e la griglia la taglia in sei pezzi. Trasportati in una sola casella, i pezzi coprono parti della casella più di una volta.

::: figure fig:php-blichfeldt {fig=d11-php-blichfeldt}
Primo riquadro: un'ellisse di area circa $1.81$ sopra la griglia di caselle unitarie, tagliata in sei pezzi. Secondo riquadro: i sei pezzi trasportati con vettori a coordinate intere in una sola casella, disegnata a grandezza doppia. Si sovrappongono, e il punto $z$ segnato sta in due di essi. I punti $x$ e $y$ dell'ellisse che finiscono in $z$ differiscono del vettore a coordinate intere $(1, 0)$.
:::

Il lemma ha una seconda forma. Trasla $R$ di $-y$. La regione traslata contiene i punti a coordinate intere $0 = y - y$ e $x - y$. Quindi una regione di area maggiore di 1 può essere traslata in modo da coprire due punti a coordinate intere. Il valore 1 è il migliore possibile: la casella unitaria $[0, 1) \times [0, 1)$ ha area 1. Due qualsiasi dei suoi punti differiscono per un vettore con entrambe le coordinate comprese tra $-1$ e $1$, non entrambi uguali a 0, quindi non per un punto a coordinate intere.

## Teorema di Minkowski

Una regione $R$ è convessa se, per due qualsiasi suoi punti, contiene il segmento che li unisce. È simmetrica rispetto all'origine se, per ogni punto $p$, contiene $-p$. Un disco centrato nell'origine, un quadrato centrato nell'origine e un'ellisse centrata nell'origine sono convessi e simmetrici.

::: theorem thm:php-minkowski (Teorema di Minkowski nel piano)
Sia $R$ una regione convessa limitata del piano, simmetrica rispetto all'origine, con area maggiore di 4. Allora $R$ contiene un punto a coordinate intere diverso dall'origine [@minkowski1896].
:::

::: proof
Sia $\frac12 R$ la regione di tutti i punti $\frac12 p$ con $p$ in $R$. La sua area è un quarto dell'area di $R$, quindi è maggiore di 1. Per il @thm:php-blichfeldt, $\frac12 R$ contiene due punti distinti $\frac12 p$ e $\frac12 q$ la cui differenza è un punto a coordinate intere $w$. Qui $p$ e $q$ stanno in $R$, e anche $-q$, per simmetria. Il punto medio di $p$ e $-q$ è $\frac12 p - \frac12 q = w$, e sta in $R$ per convessità. Poiché $\frac12 p \ne \frac12 q$, il punto a coordinate intere $w$ non è l'origine.
:::

::: lean thm:php-minkowski
:::

Il quadrato aperto di tutti i punti $(x, y)$ con $\lvert x \rvert < 1$ e $\lvert y \rvert < 1$ ha area 4, e il suo unico punto a coordinate intere è l'origine. Quindi la stima 4 è la migliore possibile. La dimostrazione combina tre cose: il lemma di Blichfeldt per l'esistenza di due punti, la simmetria per trasformare $q$ in $-q$, e la convessità per prendere un punto medio. Ciascuna è necessaria, come chiede il @chk:php-area.

Minkowski usò il teorema per studiare numeri, non punti. Una regione definita da disuguaglianze in $x$ e $y$ contiene un punto con coordinate $x$ e $y$ intere, e quel punto soddisfa le disuguaglianze in interi. L'@exr:php-dirichlet-minkowski dimostra in questo modo una forma del teorema di approssimazione di Dirichlet del Capitolo 4 di D1 (@thm:dirichlet-approximation), con la stima $\frac1N$ al posto di $\frac{1}{N+1}$.

::: check chk:php-area
1. Quanti punti servono in un quadrato di lato 1 perché quattro di essi stiano di sicuro in un disco di raggio $\frac17$, con il ragionamento dell'@ex:php-fifty-one?
2. Trova una regione limitata di area maggiore di 4, simmetrica rispetto all'origine ma non convessa, che non contenga alcun punto a coordinate intere diverso dall'origine.
3. Trova una regione convessa limitata di area maggiore di 4, non simmetrica rispetto all'origine, che non contenga alcun punto a coordinate intere.
:::
