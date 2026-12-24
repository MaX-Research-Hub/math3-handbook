---
title: Triangoli speciali e triangoli a lati interi
source: content/S16-euclidean-geometry/07-pythagoras-three-ways/05-pyt-special.md
source_hash: "b95120e7"
translator: agent
reviewed_by: ""
---

Due triangoli rettangoli ricompaiono di continuo: metà di un quadrato e metà di un triangolo equilatero. I loro lati si ricavano dal teorema di Pitagora e i loro angoli dai capitoli precedenti. Dopo di essi, questa sezione si chiede quali triangoli rettangoli abbiano lati interi.

## Metà di un quadrato e metà di un triangolo equilatero

I due triangoli sono mostrati nella @fig:pyt-special.

::: proposition prop:pyt-special (I due triangoli speciali)
(a) In un triangolo rettangolo con angoli $45^\circ$, $45^\circ$ e $90^\circ$ e cateti $s$, l'ipotenusa è $s\sqrt2$.

(b) In un triangolo rettangolo con angoli $30^\circ$, $60^\circ$ e $90^\circ$ e ipotenusa $2s$, il cateto opposto all'angolo di $30^\circ$ è $s$, e il cateto opposto all'angolo di $60^\circ$ è $s\sqrt3$.
:::

::: figure fig:pyt-special {fig=s16-pyt-special width=0.85}
(a) La diagonale divide un quadrato di lato $s$ in due triangoli con angoli $45^\circ$, $45^\circ$ e $90^\circ$. (b) Il triangolo $ABC$ con angoli di $30^\circ$ in $A$ e di $60^\circ$ in $B$, e la sua immagine simmetrica $ACD$. Insieme formano il triangolo equilatero $ABD$.
:::

::: proof
(a) I due angoli acuti sono uguali, quindi i cateti sono uguali (@thm:iso-converse), ed entrambi valgono $s$. Per il teorema di Pitagora l'ipotenusa $c$ soddisfa $c^2 = s^2 + s^2 = 2s^2$, dunque $c = s\sqrt2$.

(b) Sia l'angolo retto in $C$, con $\angle A = 30^\circ$ e $\angle B = 60^\circ$, e $AB = 2s$. Sulla semiretta opposta a $CB$ scegli il punto $D$ con $CD = CB$, come nella @fig:pyt-special (b). I triangoli $ACB$ e $ACD$ hanno il lato comune $AC$, i lati uguali $CB = CD$ e angoli retti in $C$, quindi sono congruenti lato-angolo-lato. Quindi $AD = AB$, $\angle D = \angle B = 60^\circ$ e $\angle CAD = \angle CAB = 30^\circ$. Il triangolo $ABD$ ha angoli di $60^\circ$ in $A$, $B$ e $D$, quindi è equilatero (@cor:iso-equilateral), e $BD = AB = 2s$. Poiché $C$ è il punto medio di $BD$, $BC = s$. Infine $AC^2 = (2s)^2 - s^2 = 3s^2$, quindi $AC = s\sqrt3$.
:::

I lati del primo triangolo stanno quindi nel rapporto $1 : 1 : \sqrt2$ e quelli del secondo nel rapporto $1 : \sqrt3 : 2$. Per il @thm:smr-aa ogni triangolo con questi angoli è simile a questi, quindi i rapporti valgono per tutti.

::: example ex:pyt-equilateral (L'altezza e l'area di un triangolo equilatero)
Un triangolo equilatero di lato $t$ ha altezza $\tfrac{\sqrt3}{2} t$. L'altezza lo divide in due triangoli con angoli $30^\circ$, $60^\circ$ e $90^\circ$ e ipotenusa $t$ (@prop:iso-apex-line), quindi usiamo la @prop:pyt-special (b) con $2s = t$. La sua area è $\tfrac12 \cdot t \cdot \tfrac{\sqrt3}{2} t = \tfrac{\sqrt3}{4} t^2$. Per $t = 10$ cm, l'altezza è circa 8.66 cm e l'area è circa 43.3 cm².
:::

::: pitfall pit:pyt-half-angle (Metà dell'angolo non significa metà del lato)
Nella @prop:pyt-special (b), il cateto opposto a $30^\circ$ è la metà dell'ipotenusa. Non segue però che il cateto opposto a $15^\circ$ sia un quarto dell'ipotenusa, né che il cateto opposto a $60^\circ$ sia il doppio del cateto opposto a $30^\circ$: è lungo $\sqrt3 \approx 1.73$ volte tanto. Le lunghezze non sono proporzionali agli angoli. Il Capitolo 4 ha già fatto la stessa osservazione dopo il @thm:iso-larger-side.
:::

## Terne pitagoriche

Il triangolo con lati 3, 4 e 5 ha lati di numero intero. Lo stesso vale per il triangolo con 5, 12 e 13. Tre numeri interi $x$, $y$, $z$ con $x^2 + y^2 = z^2$ si dicono una terna pitagorica. Per il @thm:pyt-converse, ogni terna determina un triangolo rettangolo, e la corda dell'introduzione funziona per ogni terna. Se $(x, y, z)$ è una terna, lo è anche $(kx, ky, kz)$ per ogni numero intero $k \ge 1$, perché $(kx)^2 + (ky)^2 = k^2 (x^2 + y^2) = (kz)^2$. Quindi le terne $(6, 8, 10)$ e $(9, 12, 15)$ non sono nuove. Una terna i cui tre numeri non hanno un fattore comune maggiore di 1 si dice primitiva. Euclide dà una regola per generare terne, nel Libro X degli *Elementi* [@heath1908].

::: proposition prop:pyt-euclid-formula (Formula di Euclide)
Per numeri interi $m > n \ge 1$, i numeri
$$ x = m^2 - n^2, \qquad y = 2mn, \qquad z = m^2 + n^2 $$
formano una terna pitagorica.
:::

::: proof
I numeri sono interi e positivi, perché $m > n$. Sviluppiamo:
$$ x^2 + y^2 = m^4 - 2m^2n^2 + n^4 + 4m^2n^2 = m^4 + 2m^2n^2 + n^4 = (m^2 + n^2)^2 = z^2 . $$
:::

| $m$ | $n$ | $m^2 - n^2$ | $2mn$ | $m^2 + n^2$ |
| --- | --- | --- | --- | --- |
| 2 | 1 | 3 | 4 | 5 |
| 3 | 2 | 5 | 12 | 13 |
| 4 | 1 | 15 | 8 | 17 |
| 4 | 3 | 7 | 24 | 25 |
| 5 | 2 | 21 | 20 | 29 |
| 5 | 4 | 9 | 40 | 41 |
| 3 | 1 | 8 | 6 | 10 |

L'ultima riga è $2 \cdot (4, 3, 5)$, non primitiva: quando $m$ e $n$ sono entrambi dispari, tutti e tre i numeri sono pari. Anche l'inverso della proposizione è vero. Ogni terna primitiva con $y$ pari deriva dalla formula di Euclide con $m$ e $n$ privi di fattore comune e non entrambi dispari. L'@exr:pyt-all-triples abbozza la dimostrazione, che appartiene più alla teoria dei numeri che alla geometria.

::: example ex:pyt-triple-leg (Una terna con un cateto dato)
Esiste un triangolo rettangolo a lati interi con un cateto pari a 20? La formula di Euclide con $2mn = 20$, cioè $mn = 10$, dà $(m, n) = (5, 2)$ oppure $(10, 1)$, e le terne $(21, 20, 29)$ e $(99, 20, 101)$. Con $m^2 - n^2 = 20$ si ottiene $(m, n) = (6, 4)$ e la terna $(20, 48, 52)$, che è $4 \cdot (5, 12, 13)$. La formula non produce ogni terna: anche $5 \cdot (3, 4, 5) = (15, 20, 25)$ ha il cateto 20. È 5 volte la terna $(3, 4, 5)$, che la formula produce.
:::

::: check chk:pyt-special
1. Un quadrato ha diagonale 10 cm. Trova il suo lato.
2. In un triangolo con angoli $30^\circ$, $60^\circ$ e $90^\circ$, il lato minore è 7 cm. Trova gli altri due lati.
3. Trova la terna dalla formula di Euclide con $m = 6$ e $n = 1$. È primitiva?
:::
