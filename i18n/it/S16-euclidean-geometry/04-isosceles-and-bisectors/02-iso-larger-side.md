---
title: Il lato maggiore e l'angolo maggiore
source: content/S16-euclidean-geometry/04-isosceles-and-bisectors/02-iso-larger-side.md
source_hash: "607731e3"
translator: agent
reviewed_by: ""
---

Lati uguali sono opposti ad angoli uguali. E se due lati non sono uguali? Disegna un triangolo lungo e sottile: l'angolo maggiore è opposto al lato più lungo. Questa sezione lo dimostra, insieme al suo teorema inverso. La dimostrazione è di Euclide (Libro I, Proposizioni 18 e 19 [@heath1908]) e il suo passo principale è la disuguaglianza dell'angolo esterno del Capitolo 3.

::: theorem thm:iso-larger-side (Il lato maggiore è opposto all'angolo maggiore)
Sia $ABC$ un triangolo.

(a) Se $AC > AB$, allora $\angle B > \angle C$.

(b) Se $\angle B > \angle C$, allora $AC > AB$.
:::

A parole: tra due lati di un triangolo, quello più lungo è opposto all'angolo maggiore; tra due angoli, quello maggiore è opposto al lato più lungo. La @fig:iso-larger-side mostra l'idea della dimostrazione di (a).

::: figure fig:iso-larger-side {fig=s16-iso-larger-side width=0.5}
$AC > AB$, quindi il punto $D$ di $AC$ con $AD = AB$ è compreso tra $A$ e $C$. Il triangolo $ABD$ è isoscele e $\angle ADB$ è un angolo esterno di $\triangle BDC$.
:::

::: proof
(a) Ipotesi $AC > AB$. Sulla semiretta $AC$ esiste un punto $D$ con $AD = AB$ (Assioma 2). Poiché $AD = AB < AC$, il punto $D$ è compreso tra $A$ e $C$, come nella @fig:iso-larger-side. Confrontiamo tre angoli.

| Enunciato | Motivo |
| --- | --- |
| 1. $\angle ABD = \angle ADB$ | $AB = AD$, e @thm:cgr-base-angles in $\triangle ABD$ |
| 2. $\angle ADB > \angle C$ | $\angle ADB$ è un angolo esterno di $\triangle BDC$, e $C$ è un angolo interno non adiacente: @thm:pll-exterior-inequality |
| 3. $D$ è interno all'angolo $\angle ABC$ | $D$ è compreso tra $A$ e $C$ |
| 4. $\angle ABC = \angle ABD + \angle DBC > \angle ABD$ | 3, e Assioma 4 (c) |
| 5. $\angle ABC > \angle ADB > \angle C$ | 4, 1 e 2 |

Quindi $\angle B > \angle C$.

(b) Ipotesi $\angle B > \angle C$. Dimostriamo $AC > AB$ per assurdo, quindi supponiamo che $AC \le AB$. Ci sono due casi. Se $AC = AB$, allora $\angle B = \angle C$ per il @thm:cgr-base-angles. Se $AC < AB$, allora $\angle C > \angle B$ per la parte (a), con $B$ e $C$ scambiati. Entrambi i casi contraddicono $\angle B > \angle C$. Quindi $AC > AB$.
:::

La riga 3 va giustificata. Un punto compreso tra $A$ e $C$ sta dalla stessa parte della retta $BA$ rispetto a $C$ e dalla stessa parte della retta $BC$ rispetto ad $A$, per il @lem:prf-ray-one-side. D'ora in poi usiamo fatti di questo tipo sull'interno di un triangolo senza commentarli.

La parte (b) mostra un modo comune di dimostrare un inverso. Per due lunghezze ci sono tre possibilità: minore, uguale o maggiore. Se due di queste portano a una contraddizione, vale la terza. Lo stesso metodo dimostra altri inversi nei capitoli successivi.

::: corollary cor:iso-longest-side (Il lato più lungo)
In un triangolo rettangolo l'ipotenusa è più lunga di ogni cateto. In un triangolo con un angolo ottuso, il lato opposto all'angolo ottuso è il lato più lungo.
:::

::: proof
Per il @thm:pll-angle-sum, i tre angoli hanno somma $180^\circ$. Se un angolo è di $90^\circ$ o più, gli altri due hanno somma $90^\circ$ o meno, quindi ciascuno è minore di $90^\circ$ e minore del primo. Per il @thm:iso-larger-side (b), il lato opposto al primo angolo è più lungo di ciascuno degli altri lati.
:::

::: example ex:iso-order (Ordinare i lati e gli angoli)
(a) Un triangolo $PQR$ ha $\angle P = 35^\circ$ e $\angle Q = 65^\circ$. Allora $\angle R = 80^\circ$. Gli angoli in ordine crescente sono $P$, $Q$, $R$, quindi i lati in ordine crescente sono i lati opposti: $QR < PR < PQ$.

(b) Un triangolo ha lati $AB = 5$, $BC = 7$ e $CA = 9$. Il lato più lungo $CA$ è opposto a $B$, e il lato più corto $AB$ è opposto a $C$. Quindi $\angle C < \angle A < \angle B$.
:::

::: example ex:iso-inside-base (Un segmento dal vertice alla base)
In $\triangle ABC$, $AB = AC$, e $D$ è un punto compreso tra $B$ e $C$. Dimostriamo che $AD < AB$.

| Enunciato | Motivo |
| --- | --- |
| 1. $\angle ADB > \angle C$ | $\angle ADB$ è un angolo esterno di $\triangle ADC$: @thm:pll-exterior-inequality |
| 2. $\angle C = \angle B$ | $AB = AC$, e @thm:cgr-base-angles |
| 3. $\angle ADB > \angle B$ | 1 e 2 |
| 4. $AB > AD$ | 3, e @thm:iso-larger-side (b) in $\triangle ABD$ |

Quindi ogni segmento dal vertice a un punto interno alla base è più corto dei lati uguali. L'@exr:iso-cevian-shorter chiede lo stesso fatto in un triangolo qualsiasi.
:::

::: pitfall pit:iso-proportional (Maggiore, ma non in proporzione)
Il @thm:iso-larger-side confronta grandezze. Non dice che i lati sono proporzionali agli angoli. Taglia un triangolo equilatero a metà lungo il segmento da un vertice al punto medio del lato opposto. Ogni metà ha angoli $30^\circ$, $60^\circ$ e $90^\circ$ (@cor:iso-equilateral e @prop:iso-apex-line). Il suo lato più lungo è un lato del triangolo equilatero, e il suo lato più corto è metà di quel lato, quindi il lato più lungo è il doppio del più corto. Ma l'angolo maggiore è tre volte quello minore. Il teorema dà l'ordine e nient'altro.
:::

::: check chk:iso-larger-side
1. In $\triangle ABC$, $\angle A = 72^\circ$ e $\angle B = 54^\circ$. Quale lato è il più lungo? Quali due lati sono uguali?
2. Un triangolo ha lati 4, 6 e 8. Indica l'angolo maggiore, dicendo a quale lato è opposto.
3. In $\triangle KLM$, $KL = 7$, $LM = 7$ e $KM = 9$. Quali angoli sono uguali? Quale angolo è il maggiore?
:::
