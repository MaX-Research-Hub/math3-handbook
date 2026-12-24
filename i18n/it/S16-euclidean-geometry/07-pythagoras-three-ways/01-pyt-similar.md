---
title: La dimostrazione con i triangoli simili
source: content/S16-euclidean-geometry/07-pythagoras-three-ways/01-pyt-similar.md
source_hash: "384c6e78"
translator: agent
reviewed_by: ""
---

In tutto il capitolo, $ABC$ è un triangolo con angolo retto in $C$. I suoi cateti sono $a = BC$ e $b = CA$, e la sua ipotenusa è $c = AB$. La lettera di ogni lato è la lettera minuscola del vertice opposto.

::: theorem thm:pyt-similar (Pitagora)
In un triangolo $ABC$ con angolo retto in $C$,
$$ a^2 + b^2 = c^2 . $$ {#eq:pyt-main}
:::

La prima dimostrazione traccia l'altezza dal vertice dell'angolo retto. Divide il triangolo in due triangoli più piccoli, e entrambi sono simili al triangolo intero. Prima di usare questo fatto, dobbiamo sapere dove si trova il piede dell'altezza.

::: lemma lem:pyt-foot-between (Il piede si trova sull'ipotenusa)
Sia $H$ il piede della perpendicolare da $C$ alla retta $AB$. Allora $H$ è compreso tra $A$ e $B$, quindi $AH + HB = AB$.
:::

::: proof
Gli angoli in $A$ e $B$ sono acuti, perché la loro somma è $90^\circ$ (@cor:pll-angle-facts). Intanto $H \ne A$: se $H = A$, il triangolo $ABC$ avrebbe angoli retti in $A$ e in $C$, e la loro somma sarebbe già $180^\circ$. Allo stesso modo $H \ne B$. Supponiamo ora che $A$ sia compreso tra $H$ e $B$. Allora $\angle CAH$ e $\angle CAB$ formano una coppia di angoli adiacenti, quindi $\angle CAH = 180^\circ - \angle CAB$ è ottuso. Ma il triangolo $CAH$ ha un angolo retto in $H$, e i suoi angoli sommerebbero più di $180^\circ$. Quindi $A$ non è compreso tra $H$ e $B$, e allo stesso modo $B$ non è compreso tra $H$ e $A$. Quindi $H$ è compreso tra $A$ e $B$ (@cor:prf-one-between).
:::

Nella @fig:pyt-similar (a), indichiamo con $h = CH$ l'altezza, con $p = BH$ e $q = AH$ i due pezzi dell'ipotenusa. Per il @lem:pyt-foot-between, $p + q = c$.

::: figure fig:pyt-similar {fig=s16-pyt-similar width=0.95}
(a) L'altezza $CH$ divide il triangolo rettangolo $ABC$ nei triangoli $ACH$ e $CBH$. I pezzi dell'ipotenusa sono $q = AH$ e $p = BH$. (b) I triangoli $ACH$ e $CBH$, disegnati separatamente. I segni di un colore indicano angoli uguali: ogni triangolino ha entrambi gli angoli acuti di $ABC$.
:::

::: proof (del @thm:pyt-similar)
I triangoli $ACH$ e $ABC$ hanno angoli retti in $H$ e in $C$, e condividono l'angolo in $A$. Per il criterio AA (@thm:smr-aa), sono simili, con la corrispondenza $A \to A$, $H \to C$, $C \to B$. I lati corrispondenti sono in un unico rapporto (@def:smr-similar), quindi
$$ \frac{AH}{AC} = \frac{AC}{AB}, \quad\text{cioè}\quad b^2 = q \cdot c . $$
Allo stesso modo i triangoli $BCH$ e $BAC$ hanno angoli retti in $H$ e in $C$, e condividono l'angolo in $B$. Sono simili con la corrispondenza $B \to B$, $H \to C$, $C \to A$, quindi $BH / BC = BC / BA$, cioè $a^2 = p \cdot c$. Sommiamo le due equazioni e usiamo $p + q = c$:
$$ a^2 + b^2 = p \cdot c + q \cdot c = (p + q) \cdot c = c \cdot c = c^2 . $$
:::

Questa è la dimostrazione che l'@ex:smr-altitude aveva preparato. È breve perché il Capitolo 6 ha fatto il lavoro pesante: il criterio AA si fonda sul teorema di Talete. La dimostrazione dà qualcosa in più del teorema. Fornisce anche le due equazioni $a^2 = pc$ e $b^2 = qc$, e una terza segue dai due triangolini.

::: theorem thm:pyt-altitude (L'altezza relativa all'ipotenusa)
Sia $CH$ l'altezza del triangolo rettangolo $ABC$ relativa all'ipotenusa, con $h = CH$, $p = BH$ e $q = AH$. Allora
$$ h^2 = p \cdot q, \qquad a^2 = p \cdot c, \qquad b^2 = q \cdot c . $$
:::

::: proof
Le ultime due equazioni compaiono nella dimostrazione del @thm:pyt-similar. Per la prima, confronta i due triangolini $AHC$ e $CHB$. Entrambi hanno un angolo retto in $H$. Nel triangolo rettangolo $AHC$, $\angle ACH = 90^\circ - \angle A$ (@cor:pll-angle-facts). Nel triangolo rettangolo $ABC$, $\angle B = 90^\circ - \angle A$ pure. Quindi $\angle ACH = \angle CBH$, e per il criterio AA i triangoli sono simili con la corrispondenza $A \to C$, $H \to H$, $C \to B$. Allora $AH / CH = CH / BH$, cioè $h^2 = q \cdot p$.
:::

L'equazione $h^2 = pq$ dice che $h$ è la media geometrica di $p$ e $q$. Allo stesso modo $a$ è la media geometrica di $p$ e $c$, e $b$ è la media geometrica di $q$ e $c$. Euclide usa il primo fatto nel Libro VI per costruire la media geometrica di due lunghezze date $p$ e $q$ [@heath1908]. Ponile su una retta, una dopo l'altra, e trova il punto $C$ sulla perpendicolare in $H$ che vede $AB$ sotto un angolo retto. Il Capitolo 8 mostra che $C$ appartiene alla circonferenza di diametro $AB$.

::: example ex:pyt-numbers (Tutte le lunghezze a partire da due di esse)
Un triangolo rettangolo ha cateti $a = 15$ e $b = 20$, in centimetri. Per il @thm:pyt-similar, $c^2 = 225 + 400 = 625$, quindi $c = 25$. Per il @thm:pyt-altitude, $p = a^2 / c = 225 / 25 = 9$ e $q = b^2 / c = 400 / 25 = 16$. Allora $h^2 = pq = 144$, quindi $h = 12$. Verifica con le aree: la metà del prodotto dei cateti è $\tfrac12 \cdot 15 \cdot 20 = 150$, e la metà dell'ipotenusa per l'altezza è $\tfrac12 \cdot 25 \cdot 12 = 150$. In generale $ab = ch$, perché entrambi sono il doppio dell'area del triangolo.
:::

::: example ex:pyt-leg (Un cateto mancante)
Un triangolo rettangolo ha ipotenusa 13 cm e un cateto di 5 cm. L'altro cateto $x$ soddisfa $5^2 + x^2 = 13^2$, quindi $x^2 = 169 - 25 = 144$ e $x = 12$ cm. Le lunghezze sono positive, quindi prendiamo la radice positiva.
:::

::: pitfall pit:pyt-which-side (Il quadrato del lato sbagliato)
L'equazione $a^2 + b^2 = c^2$ vale quando $c$ è l'ipotenusa, il lato opposto all'angolo retto. Uno studente che legge l'@ex:pyt-leg come «i lati sono 5 e 13, quindi il terzo lato è $\sqrt{5^2 + 13^2} = \sqrt{194}$» ha usato 13 come cateto. Prima di applicare il teorema, trova l'angolo retto e identifica il lato opposto. L'ipotenusa è il lato più lungo (@cor:iso-longest-side), quindi la risposta per un cateto mancante è sempre più corta dell'ipotenusa.
:::

::: remark rem:pyt-parallel (Dove entra l'assioma delle parallele)
Ogni dimostrazione del teorema di Pitagora richiede l'assioma delle parallele (@def:pll-axiom-parallel). La dimostrazione qui sopra lo usa attraverso il criterio AA, che richiede la somma degli angoli, e attraverso il teorema di Talete. Senza l'assioma il teorema è falso. Sulla superficie di una sfera, con le circonferenze massime come rette, prendi il polo nord e due punti sull'equatore distanti un quarto dell'equatore. Il triangolo che formano ha tre angoli retti e tre lati uguali, quindi $a^2 + b^2 = 2c^2$, non $c^2$. Il Capitolo 3 ha mostrato che gli Assiomi da 1 a 5 non possono dimostrare la somma degli angoli. Non possono dimostrare nemmeno il teorema di Pitagora.
:::

::: check chk:pyt-similar
1. Un triangolo rettangolo ha cateti di 6 cm e 8 cm. Trova l'ipotenusa, l'altezza relativa all'ipotenusa e i due pezzi dell'ipotenusa.
2. In un triangolo rettangolo, l'altezza relativa all'ipotenusa la divide in pezzi di 1 cm e 4 cm. Trova l'altezza.
3. Perché il piede dell'altezza dall'angolo retto non può trovarsi all'esterno dell'ipotenusa?
:::
