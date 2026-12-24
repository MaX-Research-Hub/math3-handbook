---
title: Tutto con la tangente dell'angolo metà
source: content/S19-trigonometry/10-double-half-angles/04-dha-tangent-half.md
source_hash: "56fe7771"
translator: agent
reviewed_by: ""
---

Il seno e il coseno di un angolo sono legati dall'identità $\sin^2 x + \cos^2 x = 1$ e per ricavare l'uno dall'altro serve una radice quadrata. In questa sezione scriviamo entrambi con un unico numero $t$, senza radici quadrate. Poi usiamo questo risultato per trovare tutti i triangoli rettangoli con lati interi.

## Seno e coseno come frazioni in $t$

::: theorem thm:dha-t (Il seno e il coseno da $t$)
Sia $x$ un angolo con $\cos\frac{x}{2} \ne 0$ e sia $t = \tan\frac{x}{2}$. Allora
$$ \sin x = \frac{2t}{1 + t^2} , \qquad \cos x = \frac{1 - t^2}{1 + t^2} , $$ {#eq:dha-t}
e se inoltre $\cos x \ne 0$, allora $\tan x = \frac{2t}{1 - t^2}$.
:::

::: proof
Scrivi $b = \frac{x}{2}$. Per l'@eq:dha-double, e poiché $\cos^2 b + \sin^2 b = 1$,
$$ \sin x = \frac{2\sin b \cos b}{\cos^2 b + \sin^2 b} , \qquad \cos x = \frac{\cos^2 b - \sin^2 b}{\cos^2 b + \sin^2 b} . $$
Dividi numeratore e denominatore di ogni frazione per $\cos^2 b$, che non è 0. Allora $\frac{\sin b}{\cos b} = t$ dà le due formule. La formula per $\tan x$ è l'@eq:dha-tan-double con $a = b$.
:::

Queste sono le **formule parametriche**. Gli angoli $x$ con $\cos\frac{x}{2} = 0$ sono i multipli dispari di $\pi$, come $\pi$ e $-\pi$. Per tutti gli altri angoli, le tre funzioni di $x$ sono frazioni con polinomi in $t$ al numeratore e al denominatore. Il Capitolo 12 usa questo fatto per trasformare alcune equazioni goniometriche in equazioni in $t$.

::: example ex:dha-t-2 (Da $t$ alle tre funzioni)
Sia $\tan\frac{x}{2} = 2$. Allora
$$ \sin x = \frac{4}{5} , \qquad \cos x = \frac{1 - 4}{5} = -\frac35 , \qquad \tan x = \frac{4}{1 - 4} = -\frac43 . $$
Non è stata necessaria alcuna radice quadrata e non si è dovuto scegliere alcun segno.
:::

::: pitfall pit:dha-lost-pi (L'angolo che $t$ non vede)
Il valore $t = \tan\frac{x}{2}$ non esiste per $x = \pi$. Quindi un metodo che lavora con $t$ non può trovare la soluzione $x = \pi$ di un'equazione. Per esempio, $\sin x + \cos x = -1$ diventa $2t + 1 - t^2 = -1 - t^2$, quindi $t = -1$ e $x = -\frac{\pi}{2}$. Ma $x = \pi$ è anch'essa una soluzione. Controlla sempre separatamente $x = \pi$.
:::

## Punti della circonferenza goniometrica con coordinate razionali

Il punto $\left(\frac35, \frac45\right)$ sta sulla circonferenza goniometrica, poiché $\frac{9}{25} + \frac{16}{25} = 1$. Entrambe le sue coordinate sono frazioni. Ora troviamo tutti questi punti. L'idea è nella @fig:dha-rational: traccia rette per il punto $A = (-1, 0)$ con pendenze razionali.

::: figure fig:dha-rational {fig=s19-dha-rational width=0.7}
Le rette per $A = (-1, 0)$ con pendenze $t = \frac13$, $\frac12$ e $\frac23$ intersecano di nuovo la circonferenza goniometrica in punti le cui coordinate sono frazioni.
:::

::: proposition prop:dha-rational-points (I punti razionali della circonferenza goniometrica)
Per ogni numero razionale $t$, il punto
$$ P_t = \left( \frac{1 - t^2}{1 + t^2} , \frac{2t}{1 + t^2} \right) $$
sta sulla circonferenza goniometrica e le sue coordinate sono razionali. Ogni punto della circonferenza goniometrica con coordinate razionali, diverso da $A = (-1, 0)$, è $P_t$ per un opportuno numero razionale $t$.
:::

::: proof
Le coordinate di $P_t$ sono rapporti di numeri razionali, quindi sono razionali. Il punto sta sulla circonferenza, poiché $\left(1 - t^2\right)^2 + (2t)^2 = 1 + 2t^2 + t^4 = \left(1 + t^2\right)^2$.

Ora sia $(x, y)$ un punto della circonferenza con coordinate razionali, diverso da $A$. Allora $x \ne -1$, poiché $A$ è l'unico punto della circonferenza con $x = -1$. Poni $t = \frac{y}{x + 1}$, un numero razionale. Allora $y = t(x + 1)$ e $x^2 + y^2 = 1$ diventa $x^2 + t^2(x + 1)^2 = 1$. Porta l'1 a sinistra e raccogli:
$$ (x + 1)\left( \left(1 + t^2\right)x - \left(1 - t^2\right) \right) = 0 . $$
Il primo fattore non è 0, quindi $x = \frac{1 - t^2}{1 + t^2}$ e allora $y = t(x + 1) = \frac{2t}{1 + t^2}$. Quindi $(x, y) = P_t$.
:::

La dimostrazione ha trovato $t$ come pendenza della retta $AP$. Per la @fig:dha-half, questa pendenza è $\tan\frac{x}{2}$ quando $P$ è il punto dell'angolo $x$. Sia $x$ un angolo che non sia un multiplo dispari di $\pi$. Allora la @prop:dha-rational-points afferma che $\cos x$ e $\sin x$ sono entrambi razionali esattamente quando $\tan\frac{x}{2}$ è razionale. È il @thm:dha-t letto sulla circonferenza.

## Terne pitagoriche

Una terna pitagorica (@def:pyth-triple) è una lista $a$, $b$, $c$ di numeri interi con $a^2 + b^2 = c^2$. Dividi per $c^2$: allora $\left(\frac{a}{c}, \frac{b}{c}\right)$ è un punto della circonferenza goniometrica con coordinate razionali. Quindi le terne e i punti razionali sono due facce della stessa cosa.

::: example ex:dha-triples (Terne da frazioni)
Siano $m$ e $n$ numeri interi con $0 < n < m$ e poni $t = \frac{n}{m}$. Moltiplica numeratore e denominatore di entrambe le coordinate di $P_t$ per $m^2$:
$$ P_t = \left( \frac{m^2 - n^2}{m^2 + n^2} , \frac{2mn}{m^2 + n^2} \right) , \qquad \text{quindi} \qquad \left(m^2 - n^2\right)^2 + (2mn)^2 = \left(m^2 + n^2\right)^2 . $$
Quindi $m^2 - n^2$, $2mn$, $m^2 + n^2$ è una terna pitagorica per ogni scelta di $m$ e $n$:

| $m$, $n$ | 2, 1 | 3, 2 | 4, 1 | 4, 3 | 5, 2 | 5, 4 |
| --- | --- | --- | --- | --- | --- | --- |
| terna | 3, 4, 5 | 5, 12, 13 | 15, 8, 17 | 7, 24, 25 | 21, 20, 29 | 9, 40, 41 |

La terna 8, 15, 17 di S12 appare qui con i cateti nell'ordine opposto.
:::

Ogni terna $a$, $b$, $c$ dà un punto razionale $\left(\frac{a}{c}, \frac{b}{c}\right)$ nel primo quadrante e per la @prop:dha-rational-points questo punto è $P_t$ per una frazione $t = \frac{n}{m}$ compresa tra 0 e 1. Quindi ogni triangolo rettangolo a lati interi ha la stessa forma di un triangolo ottenuto dalla regola della tabella. Per il triangolo 3, 4, 5 con l'angolo $x$ opposto al lato 4, si ottiene $\tan\frac{x}{2} = \frac{4/5}{1 + 3/5} = \frac12$.

::: check chk:dha-tangent-half
1. Sia $\tan\frac{x}{2} = \frac13$. Trova $\sin x$, $\cos x$ e $\tan x$.
2. Trova la terna per $m = 6$ e $n = 1$ e verificala.
3. Quale valore di $t$ dà il punto $\left(\frac{5}{13}, \frac{12}{13}\right)$?
:::
