---
title: L'ortocentro e le piegature della carta
source: content/S16-euclidean-geometry/09-centres-of-a-triangle/05-ctr-orthocentre.md
source_hash: "a0933992"
translator: agent
reviewed_by: ""
---

Ora torniamo al triangolo di carta dell'introduzione. Per prima cosa diamo un nome alle rette che le piegature determinano.

::: definition def:ctr-altitude (Altezza di un triangolo)
Un'**altezza di un triangolo** è la retta passante per un vertice e perpendicolare alla retta del lato opposto.
:::

Per il @thm:pll-perpendicular-exists ogni vertice ha esattamente un'altezza. Il suo piede sulla retta opposta è il piede della perpendicolare dal vertice, come nel Capitolo 4. In S7 l'altezza di un triangolo era una lunghezza, la distanza da un vertice alla retta del lato opposto. L'altezza è la retta, e l'altezza come lunghezza è la misura del segmento che va dal vertice al piede.

## Le piegature sono le altezze

Piega la carta attraverso il vertice $A$ in modo che il lato $BC$ ricada su sé stesso, e sia $P$ il punto in cui la piega incontra la retta $BC$. La piegatura porta la parte della retta $BC$ che sta da un lato della piega sulla parte che sta dall'altro lato. Quindi porta l'angolo tra la piega e la semiretta $PB$ sull'angolo tra la piega e la semiretta $PC$, e questi due angoli sono uguali. Formano una coppia di angoli adiacenti, quindi la loro somma è $180^\circ$, e ciascuno di essi è $90^\circ$. La piega è la retta passante per $A$ perpendicolare a $BC$: è l'altezza da $A$.

Quindi la domanda della premessa è: le tre altezze di un triangolo sono concorrenti? Il metodo del @rem:ctr-method non funziona subito, perché non conosciamo nessuna proprietà che descriva i punti di un'altezza, nel modo in cui le distanze uguali descrivono un asse del segmento. Anziché fare così, trasformiamo le altezze in assi del segmento di un triangolo più grande (@fig:ctr-orthocentre).

::: theorem thm:ctr-orthocentre (Le altezze sono concorrenti)
Le tre altezze di un triangolo $ABC$ si incontrano in un punto $H$.
:::

::: figure fig:ctr-orthocentre {fig=s16-ctr-orthocentre width=0.64}
Le rette per $A$, $B$, $C$ parallele da parti opposte formano il triangolo $A'B'C'$. I punti $A$, $B$, $C$ sono i punti medi dei suoi lati, quindi le altezze di $ABC$, tratteggiate, sono gli assi del segmento di $A'B'C'$. Si incontrano in $H$.
:::

::: proof
Per ogni vertice di $ABC$ traccia la retta parallela al lato opposto; per l'assioma delle parallele (@def:pll-axiom-parallel) ce n'è esattamente una. Chiama queste rette $a'$ per $A$, $b'$ per $B$ e $c'$ per $C$. Le rette $b'$ e $c'$ si incontrano. Se fossero parallele, allora $CA \parallel b' \parallel c' \parallel AB$, e per il @cor:pll-transitive le rette $CA$ e $AB$ sarebbero parallele, ma esse si incontrano in $A$. Sia $A'$ il punto dove $b'$ e $c'$ si incontrano. Allo stesso modo, $c'$ e $a'$ si incontrano in $B'$, e $a'$ e $b'$ si incontrano in $C'$.

Il quadrilatero $ABA'C$ ha $AB \parallel CA'$ e $AC \parallel BA'$, quindi è un parallelogramma. I suoi lati opposti sono uguali (@thm:pgm-properties), quindi $BA' = AC$. Allo stesso modo $ACBC'$ è un parallelogramma, e $BC' = AC$. Quindi i punti $A'$ e $C'$ della retta $b'$ sono entrambi alla distanza $AC$ da $B$. Sono punti diversi. Le diagonali $AA'$ e $BC$ del parallelogramma $ABA'C$ si intersecano (@lem:pgm-convex e @lem:pgm-diagonals), quindi la retta $AA'$ non è parallela a $BC$. Quindi $A'$ non sta sulla retta $a'$, che contiene $C'$. Quindi $B$ è il punto medio di $A'C'$. Allo stesso modo, $C$ è il punto medio di $A'B'$ e $A$ è il punto medio di $B'C'$. I punti $A'$, $B'$, $C'$ non sono allineati, perché le rette $A'B'$ e $A'C'$ sono $c'$ e $b'$, che sono rette diverse.

L'altezza da $B$ è perpendicolare a $CA$. La retta $A'C'$, che è $b'$, è parallela a $CA$, quindi l'altezza da $B$ è perpendicolare anche ad $A'C'$ (@cor:pll-perp-to-parallel). Passa per il punto medio $B$ di $A'C'$, quindi è l'asse del segmento $A'C'$. Allo stesso modo, le altezze da $A$ e da $C$ sono gli assi del segmento $B'C'$ e del segmento $A'B'$. Per il @thm:ctr-circumcentre, applicato al triangolo $A'B'C'$, queste tre rette si incontrano in un punto.
:::

::: definition def:ctr-orthocentre (Ortocentro)
Il punto $H$ dove si incontrano le tre altezze è l'**ortocentro** del triangolo.
:::

La parola greca *orthos* significa dritto o verticale, come in un angolo retto. La dimostrazione dice più del teorema: l'ortocentro di $ABC$ è il circocentro del triangolo più grande $A'B'C'$. Questo risponde alla domanda dell'introduzione. Le tre piegature sono le tre altezze, e esse si incontrano nell'ortocentro.

## Dove si trova l'ortocentro?

Per un triangolo acutangolo l'ortocentro sta dentro, come nella @fig:ctr-opening (a). Per un triangolo rettangolo con l'angolo retto in $C$, i cateti $CA$ e $CB$ sono due delle altezze, quindi $H = C$. Per un triangolo con un angolo ottuso in $C$, l'ortocentro sta fuori, oltre $C$, come nella @fig:ctr-opening (b). Lì i piedi delle altezze da $A$ e da $B$ stanno sulle estensioni dei lati, e le piegature della carta si incontrano solo se le estendiamo oltre il tavolo (@exr:ctr-obtuse-h).

::: pitfall pit:ctr-altitude-segments (L'altezza è una retta, non un segmento)
In S7 l'altezza era disegnata come il segmento dal vertice al piede. Per un triangolo ottusangolo questi tre segmenti non hanno un punto in comune: due di essi stanno fuori dal triangolo e si fermano ai loro piedi. Il teorema riguarda le rette. Se sostituisci le rette con dei segmenti, l'enunciato diventa falso.
:::

::: example ex:ctr-isosceles-centres (Un triangolo isoscele)
Sia $AB = AC$, e sia $D$ il punto medio di $BC$. Per il @cor:cgr-isosceles-half la retta $AD$ è perpendicolare a $BC$ e divide a metà $\angle A$. Quindi la retta $AD$ è allo stesso tempo la mediana da $A$, l'altezza da $A$, la bisettrice di $\angle A$ e l'asse del segmento $BC$. I quattro centri $O$, $I$, $G$ e $H$ stanno tutti su questa retta. Per un triangolo equilatero vale lo stesso per ogni vertice, e i quattro centri sono un solo punto.
:::

::: check chk:ctr-orthocentre
1. Un triangolo ha un angolo retto in $B$. Dove sta il suo ortocentro?
2. Nella dimostrazione del @thm:ctr-orthocentre, quale teorema dà $BA' = AC$?
3. Perché il metodo del @rem:ctr-method non funziona subito per le altezze?
4. Un triangolo isoscele ha $AB = AC = 5$ cm e $BC = 6$ cm. A che distanza dal lato $BC$ sta il suo baricentro?
:::
