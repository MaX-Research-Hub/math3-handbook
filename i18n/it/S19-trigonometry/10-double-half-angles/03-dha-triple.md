---
title: Formule di triplicazione e l'angolo di 36 gradi
source: content/S19-trigonometry/10-double-half-angles/03-dha-triple.md
source_hash: "c338ff2c"
translator: agent
reviewed_by: ""
---

Il Capitolo 2 ha trovato $\cos 36^\circ$ grazie al triangolo aureo. In questa sezione lo ritroviamo con una formula di triplicazione, senza alcuna figura. La stessa formula spiega perché $\cos 20^\circ$ è diverso.

## Le formule di triplicazione

::: proposition prop:dha-triple (Le formule di triplicazione)
Per ogni angolo $a$,
$$ \sin 3a = 3\sin a - 4\sin^3 a , \qquad \cos 3a = 4\cos^3 a - 3\cos a . $$ {#eq:dha-triple}
:::

::: proof
Scrivi $3a = 2a + a$ e usa la formula di addizione, poi @eq:dha-double:
$$ \sin 3a = \sin 2a \cos a + \cos 2a \sin a = 2\sin a \cos^2 a + \left(1 - 2\sin^2 a\right)\sin a . $$
Sostituisci $\cos^2 a$ con $1 - \sin^2 a$. Si ottiene $2\sin a - 2\sin^3 a + \sin a - 2\sin^3 a = 3\sin a - 4\sin^3 a$. La formula per $\cos 3a$ segue nello stesso modo da $\cos 3a = \cos 2a \cos a - \sin 2a \sin a$, con $\cos 2a = 2\cos^2 a - 1$ e $\sin^2 a = 1 - \cos^2 a$.
:::

Le chiamiamo le **formule di triplicazione**. Verificale con $a = 30^\circ$. Allora $\sin 90^\circ = 3 \cdot \frac12 - 4 \cdot \frac18 = 1$ e $\cos 90^\circ = 4 \cdot \frac{3\sqrt3}{8} - 3 \cdot \frac{\sqrt3}{2} = 0$. Entrambi sono corretti.

## L'angolo di 36 gradi

::: theorem thm:dha-cos36 (Il coseno di $36^\circ$)
$$ \cos 36^\circ = \frac{1 + \sqrt5}{4} , \qquad \sin 18^\circ = \frac{\sqrt5 - 1}{4} . $$ {#eq:dha-cos36}
:::

::: proof
Sia $a = 36^\circ$, e poni $s = \sin a$ e $c = \cos a$. Allora $3a = 180^\circ - 2a$. Due angoli la cui somma è $180^\circ$ hanno lo stesso seno (@thm:uci-symmetry), quindi $\sin 3a = \sin 2a$. Per le formule di triplicazione e di duplicazione,
$$ 3s - 4s^3 = 2sc . $$
Dividi per $s$, che non è 0, e sostituisci $s^2$ con $1 - c^2$. Si ottiene $3 - 4\left(1 - c^2\right) = 2c$, cioè $4c^2 - 2c - 1 = 0$. Le radici sono $c = \frac{2 \pm \sqrt{4 + 16}}{8} = \frac{1 \pm \sqrt5}{4}$. Poiché $36^\circ$ è acuto, $c > 0$, e quindi $c = \frac{1 + \sqrt5}{4}$. Infine, $\sin 18^\circ = \cos 72^\circ = 2c^2 - 1$, e
$$ 2c^2 - 1 = \frac{2\left(6 + 2\sqrt5\right)}{16} - 1 = \frac{6 + 2\sqrt5 - 8}{8} = \frac{\sqrt5 - 1}{4} . $$
:::

Questi sono i valori del @cor:spa-golden-values. Confronta le due dimostrazioni. Il Capitolo 2 aveva bisogno del triangolo aureo, di una bisettrice e di triangoli simili. Qui ci è bastato il fatto che $3 \cdot 36^\circ + 2 \cdot 36^\circ = 180^\circ$ e un'equazione di secondo grado. Il rapporto aureo $\frac{1 + \sqrt5}{2}$ è $2\cos 36^\circ$ e deriva dalla radice di $4c^2 - 2c - 1 = 0$.

La stessa idea funziona per altri angoli $a$ per cui un multiplo di $a$ è un angolo noto. L'@exr:dha-golden-again usa solo la formula di duplicazione.

## Un angolo senza radici quadrate

::: example ex:dha-cubic (Un'equazione per $\cos 20^\circ$)
Poni $a = 20^\circ$ nella formula per $\cos 3a$. Poiché $\cos 60^\circ = \frac12$, il numero $c = \cos 20^\circ$ soddisfa $4c^3 - 3c = \frac12$, cioè
$$ 8c^3 - 6c - 1 = 0 . $$
Questa è un'equazione di grado 3. Le sue radici non si possono scrivere con numeri interi, le quattro operazioni aritmetiche e radici quadrate. Quindi $\cos 20^\circ$ non ha una formula del tipo di quelle che abbiamo per $\cos 15^\circ$ e $\cos 36^\circ$. Le note ne dicono di più.
:::

Per lo stesso motivo, le formule di bisezione e le formule di addizione e sottrazione permettono di arrivare ai multipli di $3^\circ$, come diceva il Capitolo 2, ma mai a $1^\circ$ né a $20^\circ$.

::: check chk:dha-triple
1. Sia $\sin a = \frac13$. Trova $\sin 3a$.
2. Usa la formula di triplicazione per il coseno con $a = 45^\circ$ e verifica il risultato.
3. Usa @eq:dha-cos36 e $\sin 54^\circ = \cos 36^\circ$ per dimostrare che $\sin 54^\circ - \sin 18^\circ = \frac12$.
:::
