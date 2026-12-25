---
title: Le radici n-esime di un numero qualsiasi
source: content/S23-vectors-and-complex-numbers/10-roots-of-unity/02-nth-roots.md
source_hash: "f1fc2122"
translator: agent
reviewed_by: ""
---

Quali numeri $z$ soddisfano $z^3 = 8i$? Nei numeri reali la domanda non ha senso, perché $8i$ non è reale. Nei numeri complessi ha tre risposte, e la forma trigonometrica le trova nello stesso modo della Sezione 1.

::: definition def:uni-nth-root (Radice n-esima)
Sia $w$ un numero complesso e sia $n \ge 1$ un numero intero. Un numero complesso $z$ con $z^n = w$ è una **radice n-esima** di $w$. Per $n = 2$ e $n = 3$ diciamo anche radice quadrata e radice cubica.
:::

::: lean def:uni-nth-root
:::

Per un numero reale positivo $\rho$ scriviamo $\rho^{1/n}$ per la sua radice $n$-esima reale positiva, come nei volumi precedenti. Quindi $8^{1/3} = 2$ e $16^{1/4} = 2$.

::: theorem thm:uni-nth-roots (Le radici n-esime di un numero complesso)
Sia $w \ne 0$ nella forma trigonometrica $w = \rho(\cos\varphi + i\sin\varphi)$ e sia $n \ge 1$. Allora $w$ ha esattamente $n$ radici $n$-esime distinte,
$$ z_k = \rho^{1/n}\left(\cos\frac{\varphi + 2\pi k}{n} + i\sin\frac{\varphi + 2\pi k}{n}\right), \qquad k = 0, 1, \dots, n - 1. $$ {#eq:uni-nth-roots}
Sono $z_k = z_0\,\omega^k$. Per $n \ge 3$ sono i vertici di un poligono regolare con centro in $0$ sulla circonferenza di raggio $\rho^{1/n}$.
:::

::: proof
Per la formula di De Moivre, $z_0^n = \rho\,(\cos\varphi + i\sin\varphi) = w$. Quindi $z_0$ è una radice $n$-esima di $w$ e $z_0 \ne 0$. Per ogni numero complesso $z$,
$$ z^n = w \iff z^n = z_0^n \iff \left(\frac{z}{z_0}\right)^n = 1. $$
Per il @thm:uni-roots-of-unity l'ultima equazione vale esattamente quando $\frac{z}{z_0} = \omega^k$ per un $k$ in $0, 1, \dots, n - 1$. Quindi le radici $n$-esime di $w$ sono gli $n$ numeri distinti $z_0\,\omega^k$.

Per moltiplicare in forma trigonometrica si moltiplicano i moduli e si sommano gli angoli (Capitolo 8). Quindi $z_0\,\omega^k$ ha modulo $\rho^{1/n}$ e angolo $\frac{\varphi}{n} + \frac{2\pi k}{n}$, ed è il numero $z_k$ dell'@eq:uni-nth-roots. Moltiplicare per $z_0$ fa ruotare il piano attorno a $0$ e lo dilata. Quindi trasforma il poligono regolare delle radici dell'unità in un poligono regolare della stessa forma.
:::

::: lean thm:uni-nth-roots
:::

Il numero $0$ ha una sola radice $n$-esima, cioè $0$ stesso, perché $z^n = 0$ impone $|z|^n = 0$. Quindi il @thm:uni-nth-roots e questa osservazione coprono tutti i numeri complessi.

Il teorema dà un metodo breve: trova una radice $n$-esima $z_0$ e moltiplicala per le radici $n$-esime dell'unità per ottenere le altre (@fig:unity-copy).

::: figure fig:unity-copy {fig=s23-unity-copy width=0.9}
(a) Le radici quarte dell'unità. (b) Le radici quarte di $-16$ sono lo stesso quadrato moltiplicato per $z_0 = \sqrt{2} + \sqrt{2}\,i$: ruotato di $\frac{\pi}{4}$ e dilatato di $2$.
:::

::: example ex:uni-cube-roots-8i
Troviamo tutte le radici cubiche di $8i$.

Il numero $8i$ ha modulo $8$ e argomento $\frac{\pi}{2}$. Per l'@eq:uni-nth-roots le radici cubiche hanno modulo $8^{1/3} = 2$ e angoli $\frac{\pi/2 + 2\pi k}{3}$, cioè $\frac{\pi}{6}$, $\frac{5\pi}{6}$ e $\frac{3\pi}{2}$. Quindi
$$ z_0 = 2\left(\cos\frac{\pi}{6} + i\sin\frac{\pi}{6}\right) = \sqrt{3} + i, \quad z_1 = -\sqrt{3} + i, \quad z_2 = -2i. $$
Verifica l'ultima: $(-2i)^3 = -8\,i^3 = -8 \cdot (-i) = 8i$. Le tre radici sono i vertici di un triangolo equilatero sulla circonferenza di raggio $2$ (@fig:unity-cube-roots-8i).
:::

::: figure fig:unity-cube-roots-8i {fig=s23-unity-cube-roots-8i width=0.55}
Le radici cubiche di $8i$. La prima ha angolo $\frac{\pi}{6}$, un terzo dell'angolo $\frac{\pi}{2}$ di $8i$, e le altre seguono a passi di $\frac{2\pi}{3}$.
:::

::: example ex:uni-fourth-roots
Risolviamo $z^4 = -16$.

Il numero $-16$ ha modulo $16$ e argomento $\pi$. Una radice quarta è $z_0 = 2\left(\cos\frac{\pi}{4} + i\sin\frac{\pi}{4}\right) = \sqrt{2} + \sqrt{2}\,i$. Le radici quarte dell'unità sono $1, i, -1, -i$. Quindi le quattro soluzioni sono
$$ \sqrt{2} + \sqrt{2}\,i, \quad -\sqrt{2} + \sqrt{2}\,i, \quad -\sqrt{2} - \sqrt{2}\,i, \quad \sqrt{2} - \sqrt{2}\,i. $$
:::

## Radici quadrate nella forma a + bi

Per le radici quadrate c'è un secondo metodo, senza angoli. Dà risposte esatte anche quando l'angolo di $w$ non è un angolo noto.

::: example ex:uni-square-root
Troviamo le radici quadrate di $w = 3 + 4i$.

Sia $z = a + bi$ con $a$ e $b$ reali. Allora $z^2 = a^2 - b^2 + 2abi$, quindi $z^2 = w$ significa $a^2 - b^2 = 3$ e $2ab = 4$. Una terza equazione viene dal modulo: $|z|^2 = |z^2| = |w| = 5$, quindi $a^2 + b^2 = 5$. Sommiamo la prima e la terza equazione: $2a^2 = 8$, quindi $a = 2$ oppure $a = -2$. Allora $b = \frac{2}{a}$ dà $b = 1$ oppure $b = -1$. Le radici quadrate sono $2 + i$ e $-2 - i$.

La verifica è un calcolo breve: $(2 + i)^2 = 4 + 4i + i^2 = 3 + 4i$. L'angolo di $2 + i$ è metà dell'angolo di $w$ (@fig:unity-square-root).
:::

::: figure fig:unity-square-root {fig=s23-unity-square-root width=0.55}
Le radici quadrate di $w = 3 + 4i$. L'angolo di $2 + i$ è metà dell'angolo $\varphi$ di $w$, e il suo modulo $\sqrt{5}$ è la radice quadrata di $|w| = 5$. L'altra radice è $-2 - i$.
:::

## Equazioni di secondo grado con coefficienti complessi

Siano $a \ne 0$, $b$ e $c$ numeri complessi. Il completamento del quadrato si fa come per i numeri reali:
$$ az^2 + bz + c = 0 \iff \left(z + \frac{b}{2a}\right)^2 = \frac{b^2 - 4ac}{4a^2}. $$
Sia $s$ una radice quadrata del discriminante $D = b^2 - 4ac$. Allora il secondo membro ha le due radici quadrate $\pm\frac{s}{2a}$, e le soluzioni sono
$$ z = \frac{-b \pm s}{2a}. $$ {#eq:uni-quadratic}
Questa è la formula risolutiva, con $s$ al posto di $\sqrt{D}$. Poiché ogni numero complesso ha una radice quadrata, ogni equazione di secondo grado ha una soluzione in $\mathbb{C}$. Ne ha due, oppure una sola quando $D = 0$.

::: example ex:uni-quadratic
Risolviamo $z^2 - 2z + (1 - 2i) = 0$.

Qui $D = 4 - 4(1 - 2i) = 8i$. Una radice quadrata di $8i$ è $s = 2 + 2i$, perché $(2 + 2i)^2 = 4 + 8i - 4 = 8i$. Per l'@eq:uni-quadratic, $z = \frac{2 \pm (2 + 2i)}{2}$, quindi $z = 2 + i$ oppure $z = -i$. Verifica la seconda: $(-i)^2 - 2(-i) + 1 - 2i = -1 + 2i + 1 - 2i = 0$.

Le due soluzioni non sono coniugate tra loro. Le coppie di radici coniugate vengono da equazioni a coefficienti reali, come mostra il Capitolo 11.
:::

::: pitfall pit:uni-root-sign (Il segno di radice)
Per un numero reale positivo $\rho$, $\sqrt{\rho}$ è la radice quadrata positiva. Per gli altri numeri complessi nessuna radice quadrata è preferita all'altra, e per loro questo libro non usa il segno $\sqrt{\phantom{x}}$. La regola $\sqrt{a}\,\sqrt{b} = \sqrt{ab}$ vale per $a$ e $b$ positivi e in generale non vale: con $\sqrt{-1} = i$ darebbe $i \cdot i = \sqrt{(-1)(-1)} = \sqrt{1} = 1$, ma $i \cdot i = -1$.
:::

::: check chk:uni-nth-roots
1. Trova le radici cubiche di $-8$.
2. Trova le radici quadrate di $-5 + 12i$ nella forma $a + bi$.
3. Una radice sesta di un numero $w$ è $1 + i$. Trova altre due radici seste di $w$ senza calcolare $w$.
:::
