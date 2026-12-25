---
title: Rotazioni del piano
source: content/S23-vectors-and-complex-numbers/08-polar-form/04-rotations.md
source_hash: "f51dc70a"
translator: agent
reviewed_by: ""
---

Una rotazione del piano fa girare ogni punto attorno a un centro fisso, di un angolo fisso. Le distanze dal centro restano le stesse. Le rotazioni attorno a $0$ sono moltiplicazioni, e le rotazioni attorno ad altri centri richiedono un passo in più.

## Rotazioni attorno all'origine

Sia $u = \cos\alpha + i\sin\alpha$. Allora $|u| = 1$ e $\arg u$ differisce da $\alpha$ di un multiplo di $2\pi$. Per il @thm:polar-product, la moltiplicazione per $u$ ruota ogni $z$ attorno a $0$ di un angolo $\alpha$ e non dilata. Quindi la rotazione attorno a $0$ di angolo $\alpha$ è
$$ z \mapsto uz, \qquad u = \cos\alpha + i\sin\alpha. $$
Due rotazioni attorno a $0$, una dopo l'altra, di angolo $\alpha$ e poi $\beta$, danno una rotazione di angolo $\alpha + \beta$. In numeri: $(\cos\beta + i\sin\beta)(\cos\alpha + i\sin\alpha) = \cos(\alpha + \beta) + i\sin(\alpha + \beta)$.

::: example ex:polar-rotate-origin
Ruota $z = 4 + 2i$ attorno a $0$ di un angolo $\pi/3$. Con $u = \frac{1}{2} + \frac{\sqrt{3}}{2}\,i$,
$$ uz = \left(\tfrac{1}{2} + \tfrac{\sqrt{3}}{2}\,i\right)(4 + 2i) = (2 - \sqrt{3}) + (1 + 2\sqrt{3})i. $$
Verifica: $|uz|^2 = (2 - \sqrt{3})^2 + (1 + 2\sqrt{3})^2 = 7 - 4\sqrt{3} + 13 + 4\sqrt{3} = 20 = |z|^2$.
:::

## Rotazioni attorno a un centro qualsiasi

Per ruotare attorno a un punto $c$, si porta $c$ in $0$, si ruota attorno a $0$ e si riporta $0$ in $c$ (@fig:polar-rotate-about).

::: proposition prop:polar-rotate-about (Rotazione attorno a un centro)
La rotazione attorno al punto $c$ di angolo $\alpha$ trasforma $z$ in
$$ z' = c + u(z - c), \qquad u = \cos\alpha + i\sin\alpha. $$ {#eq:polar-rotate-about}
:::

::: proof
La rotazione mantiene la distanza da $c$ e ruota la freccia da $c$ a $z$ di un angolo $\alpha$. La freccia da $c$ a $z$ è il numero complesso $z - c$, e la freccia da $c$ a $z'$ è $z' - c$. Quindi $z' - c$ è $z - c$ ruotato attorno a $0$ di un angolo $\alpha$, cioè $z' - c = u(z - c)$.
:::

::: lean prop:polar-rotate-about
:::

::: figure fig:polar-rotate-about {fig=s23-polar-rotate-about width=0.95}
La rotazione attorno a $c = 3 + 2i$ di angolo $\pi/2$, applicata a $z = 5 + 3i$. (a) Porta $c$ in $0$: $z - c = 2 + i$. (b) Rotazione attorno a $0$: $i(z - c) = -1 + 2i$. (c) Riporta $0$ in $c$: $z' = c + i(z - c) = 2 + 4i$.
:::

::: example ex:polar-rotate
Ruota $z = 5 + 3i$ attorno a $c = 3 + 2i$ di un angolo $\pi/2$. Qui $u = i$, $z - c = 2 + i$ e $i(2 + i) = -1 + 2i$. Quindi $z' = 3 + 2i + (-1 + 2i) = 2 + 4i$. Verifica: $|z' - c| = |-1 + 2i| = \sqrt{5} = |z - c|$.
:::

La rotazione di $180°$ attorno a $c$, con $u = -1$, trasforma $z$ in $c - (z - c) = 2c - z$. È la simmetria di centro $c$, e $c$ è il punto medio tra $z$ e $2c - z$.

## Quadrati e triangoli equilateri

Con le rotazioni si trovano in fretta i vertici di figure regolari.

::: example ex:polar-equilateral
Sia $a = 1 + i$ e $b = 4 + 2i$. Trova il terzo vertice $c$ di un triangolo equilatero con lato $ab$.

Il lato da $a$ a $c$ è il lato da $a$ a $b$ ruotato attorno ad $a$ di un angolo $\pi/3$. Con $u = \frac{1}{2} + \frac{\sqrt{3}}{2}\,i$ e $b - a = 3 + i$,
$$ c = a + u(b - a) = 1 + i + \left(\tfrac{3 - \sqrt{3}}{2} + \tfrac{1 + 3\sqrt{3}}{2}\,i\right) = \frac{5 - \sqrt{3}}{2} + \frac{3 + 3\sqrt{3}}{2}\,i. $$
La rotazione di angolo $-\pi/3$ dà il secondo triangolo, sull'altro lato di $ab$: $c' = a + \overline{u}(b - a)$ (@fig:polar-equilateral).
:::

::: figure fig:polar-equilateral {fig=s23-polar-equilateral width=0.5}
I due triangoli equilateri sul lato da $a = 1 + i$ a $b = 4 + 2i$. Il terzo vertice è $c = a + u(b - a)$ oppure $c' = a + \overline{u}(b - a)$, con $u = \cos\frac{\pi}{3} + i\sin\frac{\pi}{3}$.
:::

Per un quadrato con lato $ab$, ruota invece di un angolo $\pi/2$. Il vertice accanto a $b$ è $b + i(b - a)$, e il vertice accanto ad $a$ è $a + i(b - a)$. L'@exr:polar-square chiede entrambi i quadrati.

Nel Capitolo 3 abbiamo verificato gli angoli retti con il prodotto scalare. Qui un angolo retto corrisponde al fattore $i$: per punti $p$ e $q$ diversi da $c$, l'angolo $pcq$ è retto esattamente quando $q - c = t\,i\,(p - c)$ per un numero reale $t \ne 0$. Nel Capitolo 10, i vertici di un poligono regolare con centro in $0$ sono le potenze di un numero di modulo $1$.

::: check chk:polar-rotations
1. Ruota $3$ attorno a $0$ di un angolo $\pi/3$.
2. Ruota $2 + i$ attorno a $1$ di un angolo $\pi$.
3. Il segmento da $0$ a $2$ è un lato di un quadrato sopra l'asse reale. Trova gli altri due vertici.
:::
