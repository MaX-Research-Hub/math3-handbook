---
title: "Il teorema del coseno"
source: content/S19-trigonometry/04-sine-cosine-laws/03-law-cosines.md
source_hash: "b40aef12"
translator: agent
reviewed_by: ""
---

Il teorema dei seni richiede un angolo e il lato opposto. Nel caso del lago della @fig:law-opening conosciamo due lati e l'angolo compreso tra essi, e nessun lato è opposto a un angolo noto. Quindi il teorema dei seni non si può usare. Ci serve una formula che metta in relazione i tre lati con un angolo.

## Il teorema di Pitagora con una correzione

::: theorem thm:law-cosines (Il teorema del coseno)
In ogni triangolo $ABC$,
$$ c^2 = a^2 + b^2 - 2ab \cos C . $$ {#eq:law-cosines}
Analogamente, $a^2 = b^2 + c^2 - 2bc \cos A$ e $b^2 = c^2 + a^2 - 2ca \cos B$.
:::

::: proof
Metti il triangolo in un piano cartesiano con $C$ nell'origine e $B = (a, 0)$ sul semiasse positivo delle $x$, e con $A$ sopra l'asse delle $x$ (@fig:law-cosines). L'angolo $C$ ha il vertice nell'origine, un lato lungo il semiasse positivo delle $x$, e il punto $A$ sul suo secondo lato alla distanza $b$. Quindi per la @def:law-obtuse, $\cos C = \frac{x}{b}$ e $\sin C = \frac{y}{b}$ se $A = (x, y)$. Cioè $A = (b \cos C, b \sin C)$. Questo vale per un angolo $C$ acuto, retto o ottuso. Per la formula della distanza (@cor:pyt-distance),
$$ c^2 = (b \cos C - a)^2 + (b \sin C)^2 = b^2 \cos^2 C - 2ab \cos C + a^2 + b^2 \sin^2 C . $$
Poiché $\cos^2 C + \sin^2 C = 1$, si ottiene $a^2 + b^2 - 2ab \cos C$.
:::

::: figure fig:law-cosines {fig=s19-law-cosines width=1}
Il vertice $C$ nell'origine e $B = (a, 0)$. Il vertice $A$ è il punto $(b \cos C, b \sin C)$. (a) Per un angolo $C$ acuto la sua prima coordinata è positiva. (b) Per un angolo $C$ ottuso è negativa.
:::

Il **teorema del coseno** contiene il teorema di Pitagora. Se $C = 90^\circ$, allora $\cos C = 0$ e $c^2 = a^2 + b^2$. Per gli altri angoli il termine $-2ab \cos C$ corregge la somma $a^2 + b^2$. Se $C$ è acuto, $\cos C > 0$, e $c^2$ è minore di $a^2 + b^2$. Se $C$ è ottuso, $\cos C < 0$, e $c^2$ è maggiore di $a^2 + b^2$. Questo è il criterio di S16 per triangoli acutangoli, rettangoli e ottusangoli (@thm:pyt-acute-obtuse), ora con una quantità esatta.

::: example ex:law-lake (Attraversare il lago)
Nella @fig:law-opening, sia $a = CB = 320$ m, $b = CA = 250$ m e $C = 72^\circ$. Allora
$$ c^2 = 320^2 + 250^2 - 2 \cdot 320 \cdot 250 \cos 72^\circ \approx 102400 + 62500 - 49442.7 = 115457.3 , $$
quindi la distanza attraverso il lago è $c \approx 339.8$ m.
:::

## Gli angoli da tre lati

Risolvi la @eq:law-cosines rispetto a $\cos C$:

::: corollary cor:law-cos-angle (Gli angoli dai lati)
In ogni triangolo $ABC$,
$$ \cos C = \frac{a^2 + b^2 - c^2}{2ab}, \qquad \cos A = \frac{b^2 + c^2 - a^2}{2bc}, \qquad \cos B = \frac{c^2 + a^2 - b^2}{2ca} . $$
:::

Per la @prop:law-cosine-fixes, il coseno determina l'angolo. Quindi i tre lati determinano i tre angoli, come prometteva il criterio LLL di S16 (@thm:cgr-sss). Ora possiamo calcolarli.

::: example ex:law-sss (Il triangolo con i lati 4, 5 e 6)
Sia $a = 4$, $b = 5$ e $c = 6$. Allora
$$ \cos C = \frac{16 + 25 - 36}{40} = \frac18, \qquad \cos A = \frac{25 + 36 - 16}{60} = \frac34 . $$
Quindi $C \approx 82.82^\circ$ e $A \approx 41.41^\circ$, e $B = 180^\circ - A - C \approx 55.77^\circ$. L'angolo maggiore è acuto, quindi il triangolo è acutangolo. Osserva i numeri: $C$ è il doppio di $A$. L'@exr:law-double lo dimostra.
:::

::: example ex:law-walk (Un viaggio in un triangolo)
Nell'@ex:hgt-two-legs, un escursionista percorre 10 km con azimut $030^\circ$ fino a $T$, e poi 6 km con azimut $110^\circ$ fino a $E$. In $T$, l'azimut inverso verso il punto di partenza $S$ è $210^\circ$ (@prop:hgt-back), e l'azimut verso $E$ è $110^\circ$. Quindi l'angolo $STE$ è $210^\circ - 110^\circ = 100^\circ$. Per il teorema del coseno,
$$ SE^2 = 10^2 + 6^2 - 2 \cdot 10 \cdot 6 \cos 100^\circ \approx 136 + 20.84 = 156.84 , $$
e $SE \approx 12.52$ km, come nel Capitolo 3. Qui il coseno dell'angolo ottuso è negativo, quindi il termine di correzione si aggiunge a $136$.
:::

::: pitfall pit:law-order (Calcola nell'ordine giusto)
In $a^2 + b^2 - 2ab \cos C$, moltiplica prima di sottrarre. Un errore comune è calcolare $(a^2 + b^2 - 2ab) \cos C$. Verifica con $C = 90^\circ$: la formula corretta dà $a^2 + b^2$, mentre quella sbagliata dà 0.
:::

::: check chk:law-cosines
1. Un triangolo ha $b = 5$, $c = 8$ e $A = 60^\circ$. Trova $a$ esattamente.
2. Trova l'angolo maggiore del triangolo con i lati 7, 8 e 13.
3. Il triangolo con i lati 6, 9 e 11 è acutangolo, rettangolo o ottusangolo?
:::
