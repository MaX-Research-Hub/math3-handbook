---
title: La dimostrazione di Euclide con i quadrati
source: content/S16-euclidean-geometry/07-pythagoras-three-ways/02-pyt-euclid.md
source_hash: "8c7f728e"
translator: agent
reviewed_by: ""
---

Euclide non moltiplicava lunghezze. Per lui il teorema di Pitagora era un enunciato sui quadrati: il quadrato costruito sull'ipotenusa ha la stessa area dei due quadrati costruiti sui cateti. È la Proposizione 47 del Libro I degli *Elementi* [@heath1908], e la sua figura è una delle immagini più note della matematica. La dimostrazione di questa sezione segue Euclide. Usa questi fatti sulle aree dal Capitolo 7 della Sezione S7:

1. triangoli congruenti hanno aree uguali;
2. se una figura è suddivisa in due pezzi, la sua area è la somma delle aree dei pezzi;
3. un rettangolo di lati $x$ e $y$ ha area $xy$;
4. un triangolo ha area $\tfrac12 \cdot \text{base} \cdot \text{height}$, dove la base è un lato qualsiasi e l'altezza è la distanza dal vertice opposto alla retta contenente quel lato.

Il Capitolo 10 prende alcuni di questi fatti come assiomi delle aree e dimostra gli altri a partire da essi. Le sue dimostrazioni non usano il teorema di Pitagora, così possiamo usare qui i fatti.

## La figura

Disegna i quadrati sui tre lati del triangolo rettangolo $ABC$, ciascuno dal lato della retta opposto al triangolo, come nella @fig:pyt-euclid. Il quadrato su $AB$ è $ABDE$, il quadrato su $AC$ è $ACFG$ e il quadrato su $BC$ è $BCMN$. Sia $H$ il piede della perpendicolare da $C$ ad $AB$, e sia la retta $CH$ a incontrare $ED$ in $L$. Per il @lem:pyt-foot-between, $H$ è compreso tra $A$ e $B$. Le rette $AE$, $HL$ e $BD$ sono tutte perpendicolari ad $AB$, quindi sono parallele (@thm:pll-alternate-parallel), e $HL$ taglia il quadrato $ABDE$ nei due rettangoli $AHLE$ e $HBDL$.

::: figure fig:pyt-euclid {fig=s16-pyt-euclid width=0.95}
(a) I quadrati sui tre lati. I triangoli $GAB$ e $CAE$ sono congruenti: ruota uno di un quarto di giro attorno ad $A$ e coincide con l'altro. (b) Il quadrato $ACFG$ e il rettangolo $AHLE$ hanno la stessa area, e così anche il quadrato $BCMN$ e il rettangolo $HBDL$.
:::

::: theorem thm:pyt-euclid (Euclide I.47)
Nella figura qui sopra, il quadrato $ACFG$ ha la stessa area del rettangolo $AHLE$, e il quadrato $BCMN$ ha la stessa area del rettangolo $HBDL$. Quindi il quadrato sull'ipotenusa ha la stessa area dei due quadrati sui cateti insieme.
:::

::: proof
Dimostriamo il primo enunciato in quattro passi. Il secondo ha la stessa dimostrazione con $B$ al posto di $A$.

*Passo 1: i punti $B$, $C$ e $F$ sono allineati.* Gli angoli $\angle ACB$ e $\angle ACF$ sono angoli retti, e $B$ e $F$ stanno da parti opposte della retta $AC$. Quindi i due angoli insieme formano un angolo piatto, e $F$ sta sulla semiretta opposta a $CB$. Allo stesso modo $A$, $C$ e $M$ sono allineati.

*Passo 2: i triangoli $GAB$ e $CAE$ sono congruenti.* Abbiamo $GA = CA$ e $AB = AE$, perché sono lati degli stessi quadrati. L'angolo $\angle GAB$ è formato dall'angolo retto $\angle GAC$ e dall'angolo $\angle CAB$. L'angolo $\angle CAE$ è formato dall'angolo $\angle CAB$ e dall'angolo retto $\angle BAE$. Quindi $\angle GAB = 90^\circ + \angle A = \angle CAE$, e il criterio LAL (@def:cgr-axiom-sas) dà $\triangle GAB \cong \triangle CAE$. In particolare i due triangoli hanno la stessa area.

*Passo 3: il triangolo $GAB$ è la metà del quadrato $ACFG$.* Prendi $AG$ come base. La retta $BF$ è perpendicolare ad $AC$ per il Passo 1, quindi è parallela ad $AG$. Quindi la distanza da $B$ alla retta $AG$ è la distanza tra le rette parallele $AG$ e $CF$, che è $AC$ (@cor:pgm-parallel-segments). L'area del triangolo è $\tfrac12 \cdot AG \cdot AC = \tfrac12 b^2$, la metà dell'area del quadrato.

*Passo 4: il triangolo $CAE$ è la metà del rettangolo $AHLE$.* Prendi $AE$ come base. Il punto $C$ sta sulla retta $HL$, che è parallela ad $AE$. Quindi la distanza da $C$ alla retta $AE$ è la distanza $AH$ tra queste rette parallele. L'area del triangolo è $\tfrac12 \cdot AE \cdot AH$, la metà dell'area del rettangolo $AHLE$.

Per i Passi 2-4, il quadrato $ACFG$ e il rettangolo $AHLE$ sono entrambi il doppio della stessa area, quindi sono uguali. Col secondo enunciato, il quadrato $ABDE$, che è formato dai due rettangoli, ha l'area dei due quadrati $ACFG$ e $BCMN$ insieme.
:::

In numeri, il rettangolo $AHLE$ ha lati $AE = c$ e $AH = q$, quindi la dimostrazione mostra $b^2 = qc$, e allo stesso modo $a^2 = pc$. Queste sono le due equazioni del @thm:pyt-altitude. Le due dimostrazioni arrivano alle stesse equazioni per strade diverse: una con i rapporti tra triangoli simili, l'altra con le aree. Sommando le equazioni si ottiene $a^2 + b^2 = (p + q)c = c^2$, che è @eq:pyt-main.

::: example ex:pyt-euclid-numbers (I rettangoli nei numeri)
Sia $a = 6$ e $b = 8$, in centimetri, quindi $c = 10$. Il quadrato su $AC$ ha area $64$, e il rettangolo $AHLE$ ha il lato $AE = 10$, quindi $AH = 6.4$. Allo stesso modo $BH = 36 / 10 = 3.6$. La retta $CL$ divide il quadrato di area 100 in rettangoli di 64 e 36.
:::

::: remark rem:pyt-euclid-steps (Perché la dimostrazione ruota un triangolo)
Il Passo 2 è il cuore della dimostrazione. Il quadrato su $AC$ e il rettangolo $AHLE$ hanno forme diverse, e nessuna unica isometria del piano trasforma uno nell'altro. La dimostrazione passa per due triangoli. Ciascun triangolo è la metà di una delle forme, perché ha la stessa base e la stessa altezza di quella forma. E i due triangoli sono congruenti: il quarto di giro attorno ad $A$ che porta $C$ in $G$ porta $E$ in $B$. Il Capitolo 10 rende generale questa idea: triangoli con la stessa base tra le stesse rette parallele hanno la stessa area.
:::

::: check chk:pyt-euclid
1. Nella @fig:pyt-euclid, indica il triangolo congruente a $\triangle CBD$ e il quarto di giro che trasforma uno nell'altro.
2. Un triangolo rettangolo ha cateti $BC = 5$ cm e $CA = 12$ cm. Calcola le aree dei due rettangoli $AHLE$ e $HBDL$, e la lunghezza $AH$.
3. Quale dei quattro fatti sulle aree usa il Passo 3 della dimostrazione?
:::
