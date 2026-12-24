---
title: "Specchi"
source: content/S17-functions-and-graphs/02-moving-graphs/04-tr-reflect.md
source_hash: "a72b73f0"
translator: agent
reviewed_by: ""
---

Una dilatazione con fattore $a > 0$ lascia ogni punto dalla sua parte dell'asse $x$. Un fattore negativo lo ribalta. Metti uno specchio lungo l'asse $x$: l'immagine di un punto sopra l'asse si trova sotto, alla stessa distanza. Il fattore $-1$ sull'uscita fa questo. Il fattore $-1$ sull'ingresso mette lo specchio lungo l'asse $y$.

## Lo specchio sull'asse x

Il simmetrico del punto $(p, q)$ rispetto all'asse $x$ è $(p, -q)$. Il segmento da $(p, q)$ a $(p, -q)$ è verticale e l'asse $x$ lo taglia a metà.

::: theorem thm:tr-mirror-x (Specchio sull'asse x)
Sia $f$ una funzione e sia $g(x) = -f(x)$ sul dominio di $f$. Allora un punto $(p, q)$ appartiene al grafico di $f$ esattamente quando il punto $(p, -q)$ appartiene al grafico di $g$. Quindi il grafico di $g$ è il simmetrico del grafico di $f$ rispetto all'asse $x$.
:::

::: proof
I domini sono gli stessi. Per $p$ nel dominio, $q = f(p)$ vale esattamente quando $-q = -f(p) = g(p)$.
:::

Questa trasformazione è la **simmetria rispetto all'asse x**. Il dominio non cambia. Cambia il segno di ogni valore, quindi l'immagine di $-f$ è l'insieme dei numeri $-y$ con $y$ nell'immagine di $f$. I punti sull'asse $x$ non si muovono, quindi $f$ e $-f$ hanno le stesse radici. I due grafici si incontrano solo in questi punti, perché $f(p) = -f(p)$ dà $f(p) = 0$.

::: example ex:tr-mirror-parabola
Il grafico di $y = -x^2$ è il simmetrico della parabola $y = x^2$ rispetto all'asse $x$. Si apre verso il basso e la sua immagine è $(-\infty, 0]$. Allo stesso modo $y = -\sqrt x$ è la metà inferiore della parabola $x = y^2$, con immagine $(-\infty, 0]$ e dominio $[0, \infty)$.
:::

Un fattore negativo $a$ è una dilatazione insieme a uno specchio. Per $a = -c$ con $c > 0$ si ha $a f(x) = -(c f(x))$. Quindi $y = -3x^2$ è la parabola $y = x^2$ dilatata verticalmente di fattore 3 e poi riflessa rispetto all'asse $x$. S15 ha descritto queste parabole nella @prop:par-ax2.

## Lo specchio sull'asse y

Il simmetrico del punto $(p, q)$ rispetto all'asse $y$ è $(-p, q)$.

::: theorem thm:tr-mirror-y (Specchio sull'asse y)
Sia $f$ una funzione e sia $g(x) = f(-x)$ per ogni $x$ tale che $-x$ sia nel dominio di $f$. Allora un punto $(p, q)$ appartiene al grafico di $f$ esattamente quando il punto $(-p, q)$ appartiene al grafico di $g$. Quindi il grafico di $g$ è il simmetrico del grafico di $f$ rispetto all'asse $y$.
:::

::: proof
Sia $(p, q)$ sul grafico di $f$. Il numero $x = -p$ soddisfa $-x = p$ nel dominio di $f$, e $g(-p) = f(p) = q$. Quindi $(-p, q)$ è sul grafico di $g$. Ora sia $(c, q)$ sul grafico di $g$ e poni $p = -c$. Allora $p$ è nel dominio di $f$ e $q = g(c) = f(-c) = f(p)$. Quindi $(p, q)$ è sul grafico di $f$, e $(c, q) = (-p, q)$.
:::

Questa trasformazione è la **simmetria rispetto all'asse y**. L'immagine non cambia e il dominio si riflette: $x$ è nel dominio di $f(-x)$ esattamente quando $-x$ è nel dominio di $f$. I punti sull'asse $y$ non si muovono.

::: example ex:tr-mirror-root
La funzione $\sqrt{-x}$ è definita quando $-x \ge 0$, cioè per $x \le 0$. Il suo grafico è il simmetrico del grafico di $\sqrt x$ rispetto all'asse $y$. Parte da $(0, 0)$ e va verso sinistra. Per esempio, in $x = -4$ si ottiene $\sqrt{-(-4)} = \sqrt4 = 2$, il valore di $\sqrt x$ in 4. L'immagine resta $[0, \infty)$.
:::

::: example ex:tr-mirror-shape
La @fig:tr-reflect mostra i simmetrici del grafico della funzione $f$ della @fig:tr-shape. Il grafico di $y = -f(x)$ passa per $(-3, -1)$, $(-1, -3)$, $(1, 0)$ e $(3, -2)$, e la sua immagine è $[-3, 0]$. Il grafico di $y = f(-x)$ passa per $(3, 1)$, $(1, 3)$, $(-1, 0)$ e $(-3, 2)$. Il suo dominio è ancora $[-3, 3]$, perché questo intervallo è simmetrico rispetto all'asse $y$.
:::

::: figure fig:tr-reflect {fig=s17-tr-reflect width=1}
La funzione $f$ (tratto pieno) e tre suoi simmetrici (tratteggiati). (a) $y = -f(x)$, il simmetrico rispetto all'asse $x$. (b) $y = f(-x)$, il simmetrico rispetto all'asse $y$. (c) $y = -f(-x)$, l'effetto di entrambi gli specchi: un mezzo giro attorno all'origine.
:::

## Entrambi gli specchi

La funzione $g(x) = -f(-x)$ usa entrambi gli specchi. Per il @thm:tr-mirror-y e il @thm:tr-mirror-x, il punto $(p, q)$ del grafico di $f$ va prima in $(-p, q)$ e poi in $(-p, -q)$. Il punto $(-p, -q)$ si ottiene da $(p, q)$ con un mezzo giro attorno all'origine: l'origine è il punto medio del segmento che li unisce. Quindi il grafico di $y = -f(-x)$ è il grafico di $f$ ruotato di mezzo giro attorno all'origine. Il pannello (c) della @fig:tr-reflect lo mostra.

Alcuni grafici coincidono con il proprio simmetrico. La parabola $y = x^2$ non cambia con lo specchio sull'asse $y$, perché $(-x)^2 = x^2$. Il grafico di $y = x^3$ non cambia con un mezzo giro, perché $-(-x)^3 = x^3$. Il Capitolo 3 studia questi due tipi di simmetria. Chiama pari una funzione con $f(-x) = f(x)$ e dispari una funzione con $f(-x) = -f(x)$.

::: example ex:tr-mirror-cubic
Sia $f(x) = x^3 - 3x + 4$. Allora $f(-x) = -x^3 + 3x + 4$ e $-f(-x) = x^3 - 3x - 4$. Quindi il mezzo giro del grafico di $f$ attorno all'origine è il grafico di $y = x^3 - 3x - 4$. I due grafici sono traslazioni verticali del grafico di $y = x^3 - 3x$, di 4 verso l'alto e di 4 verso il basso.
:::

::: pitfall pit:tr-minus-placement (Dove va il segno meno)
Le tre funzioni $-x^2$, $(-x)^2$ e $-(-x)^2$ sono $-x^2$, $x^2$ e $-x^2$. Il segno meno davanti agisce sull'uscita. Il segno meno dentro le parentesi agisce sull'ingresso. Senza parentesi, $-x^2$ significa $-(x^2)$, perché la potenza viene prima del segno.
:::

::: check chk:tr-reflect
1. Il punto $(2, 5)$ appartiene al grafico di $f$. Quale punto appartiene al grafico di $y = -f(x)$, di $y = f(-x)$ e di $y = -f(-x)$?
2. Trova il dominio e l'immagine di $y = -\sqrt{-x}$ e descrivi il grafico con gli specchi.
3. Sia $f(x) = x^2 - 4x$. Scrivi le formule di $f(-x)$ e $-f(x)$ e indica il vertice di ciascun grafico.
4. Il dominio di $f$ è $[1, 4]$. Qual è il dominio di $y = f(-x)$?
:::
