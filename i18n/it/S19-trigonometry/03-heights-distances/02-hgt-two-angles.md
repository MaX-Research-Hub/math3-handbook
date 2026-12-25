---
title: "Due angoli e una distanza"
source: content/S19-trigonometry/03-heights-distances/02-hgt-two-angles.md
source_hash: "7b5b0e2d"
translator: agent
reviewed_by: ""
---

Nell'@ex:hgt-tree potevamo camminare fino al piede dell'albero e misurare la distanza. La torre della @fig:hgt-opening sorge oltre un fiume, quindi il suo piede è inaccessibile. Un angolo non basta: una torre bassa vicino al fiume e una torre alta lontana da esso possono dare lo stesso angolo. Serve una seconda misura.

## Camminando indietro lungo una retta

Misura l'elevazione della cima da due punti $A$ e $B$ situati sulla stessa retta del piede, e misura la distanza $AB$ (@fig:hgt-two-angles). Il punto più vicino $B$ dà l'angolo maggiore.

::: figure fig:hgt-two-angles {fig=s19-hgt-two-angles width=0.85}
La cima $P$ di un'altezza $h$, con il piede $F$ su terreno piano. I punti $A$ e $B$ stanno sulla stessa retta di $F$, e $AB = d$. Da $A$ l'elevazione di $P$ è $\alpha$, e da $B$ è $\beta$, con $\alpha < \beta$.
:::

::: proposition prop:hgt-two-angles (Un'altezza da due angoli)
Nella @fig:hgt-two-angles, con $0^\circ < \alpha < \beta < 90^\circ$,
$$ h = \frac{d \tan \alpha \tan \beta}{\tan \beta - \tan \alpha} . $$ {#eq:hgt-two-angles}
:::

::: proof
I triangoli $AFP$ e $BFP$ hanno l'angolo retto in $F$ e il lato comune $FP = h$. In $BFP$, $\tan \beta = \frac{h}{FB}$, quindi $FB = \frac{h}{\tan \beta}$. In $AFP$, nello stesso modo, $FA = \frac{h}{\tan \alpha}$. Poiché $B$ sta tra $A$ e $F$, $FA - FB = d$:
$$ \frac{h}{\tan \alpha} - \frac{h}{\tan \beta} = d, \qquad h \cdot \frac{\tan \beta - \tan \alpha}{\tan \alpha \tan \beta} = d . $$
Poiché $\alpha < \beta$, $\tan \alpha < \tan \beta$ (@prop:rtt-increasing), quindi possiamo dividere per $\tan \beta - \tan \alpha$. Questo dà la formula.
:::

Non c'è bisogno di ricordare @eq:hgt-two-angles. In un problema, scrivi le due equazioni $FA = \frac{h}{\tan \alpha}$ e $FB = \frac{h}{\tan \beta}$ e risolvile. La dimostrazione mostra la strada.

::: example ex:hgt-thirty (Gli angoli 30° e 60°)
Da $A$ l'elevazione della cima di una torre è $30^\circ$. Dopo aver camminato 20 m verso la torre, è $60^\circ$. Allora
$$ h = \frac{20 \cdot \frac{\sqrt3}{3} \cdot \sqrt3}{\sqrt3 - \frac{\sqrt3}{3}} = \frac{20}{\frac{2\sqrt3}{3}} = 10\sqrt3 \approx 17.32 \text{ m}. $$
Questo è l'@ex:spa-two-angles del Capitolo 2, dove abbiamo trovato lo stesso risultato con un triangolo isoscele.
:::

::: example ex:hgt-river (La larghezza di un fiume)
Un albero sorge sulla sponda opposta di un fiume. Da un punto $B$ sulla sponda vicina, di fronte all'albero, l'elevazione della sua cima è $40^\circ$. Da un punto $A$ a 15 m più lontano dal fiume, sulla stessa retta, è $28^\circ$. Trova l'altezza dell'albero e la larghezza del fiume.

Per l'@eq:hgt-two-angles con $d = 15$, $\alpha = 28^\circ$ e $\beta = 40^\circ$,
$$ h = \frac{15 \tan 28^\circ \tan 40^\circ}{\tan 40^\circ - \tan 28^\circ} \approx \frac{15 \cdot 0.5317 \cdot 0.8391}{0.3074} \approx 21.77 \text{ m}. $$
La larghezza del fiume è $FB = \frac{h}{\tan 40^\circ} \approx 25.95$ m. In questo passaggio abbiamo usato il valore esatto di $h$, non quello arrotondato.
:::

## Due angoli da un punto

A volte i due angoli si misurano da un unico punto, verso due oggetti posti uno sopra l'altro.

::: example ex:hgt-flagpole (Un pennone su un edificio)
Un pennone sta sul tetto di un edificio. Da un punto a 40 m dall'edificio, l'elevazione della cima dell'edificio è $35^\circ$, e l'elevazione della cima del pennone è $41^\circ$. Quanto è lungo il pennone?

Entrambe le cime stanno sopra lo stesso piede, alla distanza orizzontale di 40 m. La cima dell'edificio è $40 \tan 35^\circ$ sopra l'occhio, e la cima del pennone è $40 \tan 41^\circ$ sopra l'occhio. La lunghezza del pennone è la differenza:
$$ 40 (\tan 41^\circ - \tan 35^\circ) \approx 40 (0.8693 - 0.7002) \approx 6.76 \text{ m}. $$
L'altezza dell'occhio non conta qui, poiché si elimina.
:::

## Come si propagano gli errori negli angoli

Un clinometro misura un angolo con una precisione di circa un grado. Quanto è grande l'errore sull'altezza? Prendi l'@ex:hgt-river e cambia solo l'angolo in $A$.

| $\alpha$ | $27^\circ$ | $28^\circ$ | $29^\circ$ |
|---|---|---|---|
| $h$ (m) | 19.46 | 21.77 | 24.50 |

Un errore di un grado cambia l'altezza di più del 10%. Il motivo sta nel denominatore dell'@eq:hgt-two-angles. La differenza $\tan \beta - \tan \alpha$ è piccola quando i due angoli sono vicini, e un piccolo errore su un numero piccolo è un grande errore nel quoziente.

::: pitfall pit:hgt-close-angles (Punti troppo vicini)
Se $A$ e $B$ sono molto vicini, i due angoli sono quasi uguali e il risultato è inaffidabile. Scegli i punti in modo che gli angoli differiscano di $10^\circ$ o più. Misura ogni angolo più volte e usa la media.
:::

::: check chk:hgt-two-angles
1. Da $A$ l'elevazione della cima di una scogliera è $20^\circ$, e da $B$, a 50 m più vicino, è $35^\circ$. Trova l'altezza della scogliera.
2. Nella @fig:hgt-two-angles, trova la distanza $AF$ in termini di $d$, $\alpha$ e $\beta$.
3. Una statua alta 3 m sorge su una colonna. Da un punto sul terreno, l'elevazione della cima della statua è $50^\circ$ e l'elevazione del suo piede è $45^\circ$. Quanto dista il punto dalla colonna?
:::
