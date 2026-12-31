---
title: Due centri fissi
source: content/C8-classical-mechanics/09-hamilton-jacobi/06-hjac-two-centers.md
source_hash: "d061146a"
translator: agent
reviewed_by: ""
---

Un punto in un piano è attratto da due centri fissi. Il suo momento angolare non è costante, ma il problema è comunque risolto per integrali. Le coordinate opportune sono ellissi e iperboli che hanno come fuochi i centri [@arnold1989, §47], [@jacobi1866, Lezione 29].

## Coordinate ellittiche

::: definition def:hjac-elliptic-coordinates (Coordinate ellittiche)
Sia $c > 0$. Le **coordinate ellittiche** $(\xi, \eta)$ di un punto del piano, con $\xi > 0$ e $\eta$ modulo $2\pi$, sono date da
$$ x = c\cosh\xi\cos\eta , \qquad y = c\sinh\xi\sin\eta . $$ {#eq:hjac-elliptic}
:::

Le curve $\xi = \text{const}$ sono le ellissi con fuochi $(\pm c, 0)$, e le curve $\eta = \text{const}$ sono archi di iperboli con gli stessi fuochi. Siano $r_1$ e $r_2$ le distanze da $(-c, 0)$ e da $(c, 0)$. Allora
$$ r_1 = c(\cosh\xi + \cos\eta) , \qquad r_2 = c(\cosh\xi - \cos\eta) , $$ {#eq:hjac-elliptic-distances}
come si verifica elevando al quadrato. Le formule dell'@eq:hjac-elliptic sono una biiezione tra $\xi > 0$ e il piano senza il segmento tra i centri. Per $\xi = 0$ non funzionano: $\eta$ e $-\eta$ danno lo stesso punto del segmento.

## La separazione

Sia la massa $1$, e siano $k_1, k_2 > 0$ le intensità dei centri $(-c, 0)$ e $(c, 0)$.

::: proposition prop:hjac-two-centers (Due centri fissi)
Sia $H = \frac12(p_x^2 + p_y^2) - k_1/r_1 - k_2/r_2$.

1. In coordinate ellittiche, lontano dal segmento tra i centri,
$$ H = \frac{p_\xi^2 + p_\eta^2 - 2c(k_1 + k_2)\cosh\xi + 2c(k_1 - k_2)\cos\eta}{2c^2(\cosh^2\xi - \cos^2\eta)} . $$ {#eq:hjac-two-centers-h}
2. L'equazione di Hamilton-Jacobi è separabile. Con i parametri $E$ e $F$, i momenti sono
$$ \tfrac12p_\xi^2 = Ec^2\cosh^2\xi + c(k_1 + k_2)\cosh\xi - F , \qquad \tfrac12p_\eta^2 = F - c(k_1 - k_2)\cos\eta - Ec^2\cos^2\eta . $$ {#eq:hjac-two-centers-momenta}
3. Il parametro $F$ è il valore della funzione
$$ F = \tfrac12\bigl( (xp_y - yp_x)^2 + c^2p_x^2 \bigr) + cx\Bigl( \frac{k_1}{r_1} - \frac{k_2}{r_2} \Bigr) , $$ {#eq:hjac-two-centers-f}
che è costante lungo ogni moto che non colpisce un centro.
:::

Lo dimostri nell'@exr:hjac-two-centers con il caso 2 della @prop:hjac-separation. La formula dell'@eq:hjac-two-centers-f è liscia anche sul segmento, lontano dai suoi estremi. Quindi $F$ resta costante quando il punto attraversa il segmento.

## Le regioni del moto

Tutti e due i secondi membri dell'@eq:hjac-two-centers-momenta devono essere almeno $0$. Quindi ellissi e iperboli confocali delimitano la regione del moto. Sia $E < 0$. Il primo secondo membro è un polinomio di secondo grado in $\cosh\xi$ con coefficiente principale $Ec^2 < 0$. Quindi $\cosh\xi$ resta limitato e nessun moto va all'infinito.

::: example ex:hjac-two-centers (Due orbite)
Sia $c = 1$, $k_1 = 0.2$ e $k_2 = 1$. La @fig:hjac-two-centers mostra due moti.

(a) Parti da $(2, 0)$ con velocità $(0.4, 0.8)$. Allora $E = -2/3$ e $F = -0.506667$. Per l'@eq:hjac-two-centers-momenta, $\cosh\xi \le 2.152996$ e $\cos\eta \ge 0.458301$. Quindi il corpo resta dentro un'ellisse e da un lato di un ramo di un'iperbole.

(b) Parti da $(2.2, 0)$ con velocità $(0, 1.1)$. Allora $E = -0.290833$ e $F = 1.232367$. Il secondo membro per $\eta$ è sempre positivo, e $1.926074 \le \cosh\xi \le 2.2$. Il corpo gira attorno a tutti e due i centri tra due ellissi confocali.

Lungo le soluzioni di Runge-Kutta, fino a $t = 20$ e $t = 40$, i valori calcolati di $E$ e $F$ restano costanti a meno di $10^{-8}$.
:::

::: figure fig:hjac-two-centers {fig=c8-hjac-two-centers width=1.0}
Due moti attorno ai centri $(\pm1, 0)$ con intensità $0.2$ e $1$. (a) Il moto resta dentro l'ellisse e a destra dell'iperbole (linee tratteggiate). (b) Il moto resta tra due ellissi confocali (linee tratteggiate).
:::

## Coordinate paraboliche

Se un fuoco va all'infinito, le ellissi e le iperboli diventano parabole. Le coordinate sono
$$ x = \tfrac12(\sigma^2 - \tau^2) , \qquad y = \sigma\tau , \qquad r = \tfrac12(\sigma^2 + \tau^2) . $$ {#eq:hjac-parabolic}
In queste coordinate il problema di Keplero in un campo uniforme, $U = -k/r + bx$, si separa (@exr:hjac-parabolic). La @fig:hjac-parabolic mostra un'orbita. Il campo modifica l'ellisse a ogni giro, ma il corpo resta dentro due parabole con fuoco $0$.

::: figure fig:hjac-parabolic {fig=c8-hjac-parabolic width=0.6}
Una massa unitaria con $k = 1$ e $b = 0.03$, da $(1, 0)$ con velocità $(0.2, 1.05)$, fino a $t = 25$. Le curve sottili sono le parabole $\sigma = \text{const}$ e $\tau = \text{const}$. Quelle tratteggiate, $\sigma = 1.444627$ e $\tau = 1.770447$, delimitano la regione del moto.
:::

::: check chk:hjac-two-centers
1. Calcola $F$ per un punto fermo in $(0, y)$ con $k_1 = k_2$, e per un punto che si muove lungo l'asse $x$ con $x > c$.
2. Che cosa diventano l'@eq:hjac-two-centers-h e l'@eq:hjac-two-centers-f per $k_1 = k_2 = 0$?
3. Nell'@ex:hjac-two-centers (b), perché il corpo non può attraversare il segmento tra i centri?
:::
