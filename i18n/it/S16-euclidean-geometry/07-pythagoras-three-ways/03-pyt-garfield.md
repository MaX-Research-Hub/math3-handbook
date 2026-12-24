---
title: Il trapezio di Garfield
source: content/S16-euclidean-geometry/07-pythagoras-three-ways/03-pyt-garfield.md
source_hash: "41e2a02d"
translator: agent
reviewed_by: ""
---

Nel 1876 James A. Garfield, allora membro del Congresso degli Stati Uniti, trovò una breve dimostrazione del teorema di Pitagora e la pubblicò sul *New England Journal of Education* [@loomis1940]. Cinque anni dopo divenne presidente degli Stati Uniti. La sua dimostrazione mette affiancate due copie del triangolo rettangolo e aggiunge un altro triangolo. I tre triangoli formano un trapezio e la dimostrazione calcola la sua area in due modi.

La dimostrazione usa i fatti sull'area della @sec:pyt-euclid e un altro da S7, Capitolo 7: un trapezio con i lati paralleli $x$ e $y$ e l'altezza $h$ ha area $\tfrac12 (x + y) h$. Il Capitolo 10 dimostra anch'esso questa formula.

::: theorem thm:pyt-garfield (Dimostrazione di Garfield)
Siano $a$ e $b$ i cateti e $c$ l'ipotenusa di un triangolo rettangolo. Costruisci il trapezio della @fig:pyt-garfield (a) con due copie del triangolo e un triangolo rettangolo isoscele con i cateti $c$. La sua area è sia $\tfrac12 (a + b)^2$ sia $ab + \tfrac12 c^2$. Quindi $a^2 + b^2 = c^2$.
:::

::: figure fig:pyt-garfield {fig=s16-pyt-garfield width=0.95}
(a) Il trapezio di Garfield $PQVU$. I triangoli $UPZ$ e $ZQV$ sono copie del triangolo rettangolo con i cateti $a$ e $b$, e il triangolo $UZV$ ha un angolo retto in $Z$. (b) Quattro copie del triangolo in un quadrato di lato $a + b$. Il trapezio di (a) è la metà di questo quadrato.
:::

::: proof
Su una retta scegli i punti $P$, $Z$ e $Q$ in quest'ordine con $PZ = b$ e $ZQ = a$, quindi $PQ = a + b$. Da un lato della retta, alza le perpendicolari in $P$ e in $Q$ e su di esse scegli i punti $U$ e $V$ con $PU = a$ e $QV = b$ (Assiomi 2 e 4).

Il triangolo $UPZ$ ha i cateti $PU = a$ e $PZ = b$ con un angolo retto tra loro. Per il criterio LAL (@def:cgr-axiom-sas) è congruente al nostro triangolo rettangolo, quindi $UZ = c$. Allo stesso modo il triangolo $ZQV$, con i cateti $ZQ = a$ e $QV = b$, ha $ZV = c$. Sotto la corrispondenza $P \to Q$, $U \to Z$, $Z \to V$ questi due triangoli sono congruenti, quindi $\angle QZV = \angle PUZ$.

Gli angoli in $Z$ da un lato della retta $PQ$ formano un angolo piatto:
$$ \angle PZU + \angle UZV + \angle VZQ = 180^\circ . $$
Nel triangolo rettangolo $UPZ$, $\angle PZU + \angle PUZ = 90^\circ$ (@cor:pll-angle-facts). Sostituiamo $\angle PUZ$ con l'angolo uguale $\angle VZQ$ e otteniamo $\angle PZU + \angle VZQ = 90^\circ$, quindi $\angle UZV = 90^\circ$.

Le rette $PU$ e $QV$ sono entrambe perpendicolari a $PQ$, quindi sono parallele, e $PQVU$ è un trapezio con i lati paralleli $PU = a$ e $QV = b$ e con l'altezza $PQ = a + b$. La sua area è
$$ \tfrac12 (a + b)(a + b) = \tfrac12 (a^2 + 2ab + b^2) . $$
I segmenti $ZU$ e $ZV$ dividono il trapezio in tre triangoli. Due hanno area $\tfrac12 ab$, e il terzo ha i cateti $c$ e $c$ con un angolo retto fra loro, quindi la sua area è $\tfrac12 c^2$. La somma è $ab + \tfrac12 c^2$. Le due espressioni dell'area sono uguali:
$$ \tfrac12 a^2 + ab + \tfrac12 b^2 = ab + \tfrac12 c^2 . $$
Sottrai $ab$ e moltiplica per 2: $a^2 + b^2 = c^2$.
:::

Nella dimostrazione, l'angolo in $Z$ richiede la somma degli angoli, quindi questa dimostrazione usa anche l'assioma delle parallele, come @rem:pyt-parallel afferma che ogni dimostrazione deve fare. La formula dell'area del trapezio la richiede anch'essa, attraverso le proprietà del parallelogramma.

## Quattro triangoli in un quadrato

La figura di Garfield è la metà di una più antica. Metti quattro copie del triangolo rettangolo in un quadrato di lato $a + b$, come nella @fig:pyt-garfield (b). Ogni lato del quadrato grande è diviso nei segmenti $a$ e $b$. L'argomento della dimostrazione qui sopra, a ciascun vertice della figura interna, mostra che la figura interna ha quattro angoli retti. I suoi quattro lati sono ipotenuse, quindi è un quadrato di lato $c$. Ora conta l'area in due modi:
$$ (a + b)^2 = 4 \cdot \tfrac12 ab + c^2, \quad\text{quindi}\quad a^2 + 2ab + b^2 = 2ab + c^2 . $$
Questa è la stessa equazione di quella di Garfield, moltiplicata per 2. Taglia il quadrato di (b) lungo una diagonale del quadrato interno e ottieni due copie del trapezio di Garfield.

::: example ex:pyt-rearrange (Spostare i quattro triangoli)
Molti libri mostrano la stessa idea senza algebra. Nel quadrato di lato $a + b$, disponi prima i quattro triangoli come nella @fig:pyt-garfield (b): la parte non coperta è il quadrato $c^2$. Poi fai scorrere i triangoli in due rettangoli $a \times b$ in due angoli del quadrato grande: la parte non coperta è ora un quadrato $a^2$ e un quadrato $b^2$. I quattro triangoli coprono la stessa area in entrambe le posizioni, quindi le parti non coperte hanno aree uguali: $c^2 = a^2 + b^2$. L'@exr:pyt-rearrange ti chiede di disegnare la seconda posizione.
:::

::: pitfall pit:pyt-picture-proof (Una figura non è ancora una dimostrazione)
Una figura come la @fig:pyt-garfield (b) suggerisce che la figura interna sia un quadrato. Per dimostrarlo, dobbiamo mostrare che i suoi quattro angoli sono retti. Nella dimostrazione del @thm:pyt-garfield questo era il passo con $\angle UZV$, e usava la somma degli angoli. Una dimostrazione che mostra solo la figura ha omesso l'unico passo che richiede la geometria del piano.
:::

::: check chk:pyt-garfield
1. Calcola l'area del trapezio di Garfield per il triangolo con i cateti 3 e 4, in due modi.
2. Nella dimostrazione del @thm:pyt-garfield, perché $PQVU$ è un trapezio?
3. Quale fatto sull'area usa la dimostrazione che la dimostrazione di Euclide non usa?
:::
