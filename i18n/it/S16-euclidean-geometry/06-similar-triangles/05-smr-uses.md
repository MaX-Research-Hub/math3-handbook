---
title: Misurare con triangoli simili
source: content/S16-euclidean-geometry/06-similar-triangles/05-smr-uses.md
source_hash: "e4fbc7fa"
translator: agent
reviewed_by: ""
---

I triangoli simili misurano lunghezze che non possiamo raggiungere con un metro: l'altezza di un albero, la larghezza di un fiume, la distanza da una nave. In ogni caso troviamo un triangolo piccolo che possiamo misurare e un triangolo grande con gli stessi angoli.

## Altezze dalle ombre

Torniamo a Talete e alla @fig:smr-opening. Facciamo tre ipotesi sul mondo reale: i raggi del sole sono paralleli, il terreno è piano e l'altezza della piramide e del bastone sono perpendicolari al terreno. Allora ciascuno dei due triangoli ha un angolo retto al terreno. Il raggio che passa per la cima della piramide e il raggio che passa per la cima del bastone sono paralleli, e il terreno li interseca entrambi, quindi formano angoli corrispondenti uguali con il terreno (@thm:pll-parallel-alternate). Per il @thm:smr-aa i due triangoli sono simili e i lati corrispondenti danno
$$ \frac{H}{L} = \frac{h}{\ell} , \qquad H = \frac{h}{\ell} \cdot L . $$

::: example ex:smr-tree
Un'asta di un metro proietta un'ombra di 1.25 m. Nello stesso momento un albero proietta un'ombra di 14 m. La sua altezza è $H = \tfrac{1}{1.25} \cdot 14 = 11.2$ m.
:::

::: example ex:smr-pyramid
La Grande Piramide ha una base quadrata con lati di circa 230 m. Un bastone di 1 m proietta un'ombra di 1.5 m. Nello stesso momento l'ombra della piramide si estende per 104 m oltre il centro di un lato della base, dalla parte opposta al sole. L'ombra $L$ nella formula parte dal piede dell'altezza, cioè dal centro della base, quindi $L = 115 + 104 = 219$ m. Allora $H = \tfrac{1}{1.5} \cdot 219 = 146$ m, vicino all'altezza che gli storici attribuiscono alla piramide quando era nuova.
:::

La piramide mostra perché la corrispondenza è importante: l'ombra che vediamo parte dal bordo della base, ma il lato del triangolo parte dal piede dell'altezza.

## La larghezza di un fiume

Ti trovi sulla sponda di un fiume e vuoi conoscerne la larghezza, dal palo $A$ sulla tua sponda fino a un albero $T$ proprio di fronte. La @fig:smr-river mostra un metodo che richiede solo un metro e un modo di tracciare angoli retti.

::: figure fig:smr-river {fig=s16-smr-river width=0.68}
Il palo $A$ è di fronte all'albero $T$. Cammini lungo la sponda da $A$ a $B$ e poi fino a $C$, poi ti allontani dal fiume perpendicolarmente fino a $D$, da dove vedi $B$ e $T$ allineati. I triangoli $TAB$ e $DCB$ sono simili.
:::

1. Da $A$, cammina lungo la sponda, perpendicolarmente ad $AT$, pianta un palo in $B$ e continua fino a $C$.
2. In $C$, svolta di novanta gradi allontanandoti dal fiume e cammina finché il palo $B$ nasconde l'albero. Chiama questo punto $D$.
3. Misura $AB$, $BC$ e $CD$.

I triangoli $TAB$ e $DCB$ hanno angoli retti in $A$ e $C$, e gli angoli in $B$ sono angoli opposti al vertice, quindi sono uguali (@thm:prf-vertical-angles). Per il @thm:smr-aa, $\triangle TAB \sim \triangle DCB$, e
$$ \frac{AT}{CD} = \frac{AB}{CB} , \qquad AT = \frac{AB}{CB} \cdot CD . $$

::: example ex:smr-river-numbers
Con $AB = 24$ m, $BC = 12$ m e $CD = 11$ m, la larghezza è $AT = \tfrac{24}{12} \cdot 11 = 22$ m. Se cammini oltre $B$ per una distanza pari a quella da $A$ a $B$, in modo che $BC = AB$, i triangoli sono congruenti e $AT = CD$: misuri il fiume restando all'asciutto.
:::

## Il teorema della bisettrice

La bisettrice di un angolo di un triangolo interseca il lato opposto. I segmenti in cui lo divide stanno nel rapporto dei due lati dell'angolo.

::: theorem thm:smr-angle-bisector (Il teorema della bisettrice)
In un triangolo $ABC$ la bisettrice dell'angolo $A$ incontra $BC$ in $D$. Allora
$$ \frac{BD}{DC} = \frac{AB}{AC} . $$
:::

::: proof
Traccia la retta per $C$ parallela ad $AD$ (@fig:smr-bisector). Interseca la retta $BA$: se non fosse così, $AB$ e $AD$ sarebbero due rette per $A$ parallele a questa retta, contro l'assioma delle parallele (@def:pll-axiom-parallel). Chiama il punto $E$. Il punto $A$ è compreso tra $B$ ed $E$. Infatti la retta $CE$ non interseca la retta $AD$, quindi tutti i suoi punti, $E$ compreso, stanno rispetto ad $AD$ dalla parte di $C$. Il punto $B$ sta dall'altra parte, perché il segmento $BC$ interseca la retta $AD$ in $D$. Allora il segmento $BE$ interseca la retta $AD$ (@def:prf-axiom-plane), e l'unico punto comune delle rette $BE$ e $AD$ è $A$.

Gli angoli $\angle AEC$ e $\angle BAD$ sono angoli corrispondenti delle paralleli $EC$ e $AD$ tagliate dalla retta $BE$, quindi sono uguali. Gli angoli $\angle ACE$ e $\angle DAC$ sono angoli alterni delle stesse parallele tagliate da $AC$, quindi sono uguali anche questi (@thm:pll-parallel-alternate). Poiché $\angle BAD = \angle DAC$, si ha $\angle AEC = \angle ACE$. Un triangolo con due angoli uguali ha i lati opposti uguali (@thm:iso-converse), quindi $AE = AC$.

Ora nel triangolo $BEC$ la retta $AD$ è parallela al lato $EC$, con $A$ su $BE$ e $D$ su $BC$. Per il @thm:smr-intercept, $BD / DC = BA / AE$, e $AE = AC$ dà $BD / DC = AB / AC$.
:::

::: figure fig:smr-bisector {fig=s16-smr-bisector width=0.57}
$AD$ divide a metà l'angolo $A$, e $CE$ è parallela ad $AD$, con $E$ sulla retta $BA$ oltre $A$. Il triangolo $ACE$ è isoscele con $AE = AC$.
:::

L'ordine di $B$, $A$ ed $E$ è importante: il teorema di Talete richiede che $A$ stia sul lato $BE$ del triangolo $BEC$. L'@exr:smr-bisector-converse chiede l'inverso, e l'@exr:smr-external-bisector la bisettrice dell'angolo esterno del triangolo.

::: example ex:smr-bisector-numbers
In un triangolo con $AB = 6$, $AC = 9$ e $BC = 10$, la bisettrice da $A$ divide $BC$ nel rapporto $6 : 9 = 2 : 3$. Quindi $BD = \tfrac{2}{5} \cdot 10 = 4$ e $DC = 6$. Il pezzo più lungo $DC$ è adiacente al lato più lungo $AC$.
:::

::: check chk:smr-uses
1. Un palo di 2 m proietta un'ombra di 3.2 m. Un edificio proietta un'ombra di 40 m nello stesso momento. Quanto è alto?
2. Nella @fig:smr-river, $AB = 30$ m, $BC = 10$ m e $CD = 8$ m. Quanto è largo il fiume?
3. In un triangolo con $AB = 5$, $AC = 7$ e $BC = 9$, la bisettrice da $A$ interseca $BC$ in $D$. Trova $BD$.
4. Quali tre fatti sul mondo reale suppone il metodo delle ombre?
:::
