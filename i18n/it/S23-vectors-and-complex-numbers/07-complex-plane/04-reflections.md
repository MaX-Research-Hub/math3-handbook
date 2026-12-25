---
title: Il coniugato come riflessione, e una prima rotazione
source: content/S23-vectors-and-complex-numbers/07-complex-plane/04-reflections.md
source_hash: "b6e43b10"
translator: agent
reviewed_by: ""
---

## Tre immagini simmetriche

Il coniugato di $z = a + bi$ è $\overline{z} = a - bi$. Il punto $(a, b)$ va nel punto $(a, -b)$, quindi $\overline{z}$ è l'immagine simmetrica di $z$ rispetto all'asse reale. Allo stesso modo $-z = -a - bi$ è il punto $(-a, -b)$, l'immagine di $z$ per un mezzo giro attorno a 0. E $-\overline{z} = -a + bi$ è l'immagine simmetrica di $z$ rispetto all'asse immaginario (@fig:plane-reflections).

::: figure fig:plane-reflections {fig=s23-plane-reflections width=0.62}
Il numero $z = 3 + 2i$ e tre sue immagini. Il coniugato $\overline{z}$ è l'immagine simmetrica rispetto all'asse reale, $-\overline{z}$ è l'immagine simmetrica rispetto all'asse immaginario e $-z$ è l'immagine per un mezzo giro attorno a 0. I quattro punti sono i vertici di un rettangolo con centro 0.
:::

La figura spiega le regole del coniugato nel Capitolo 6. Una riflessione conserva le distanze, quindi $|\overline{z}| = |z|$. I punti che nella riflessione restano fermi sono quelli dello specchio: $\overline{z} = z$ esattamente quando $z$ è reale (@prop:cx-conj-rules (d)). Allo stesso modo $\overline{z} = -z$ esattamente quando $z$ sta sull'asse immaginario. Il punto medio tra $z$ e $\overline{z}$ è $\frac{z + \overline{z}}{2} = \operatorname{Re} z$, un punto dello specchio.

## Coppie coniugate

Per il @thm:cx-quadratic, un'equazione di secondo grado a coefficienti reali con $D < 0$ ha due soluzioni coniugate. Nel piano sono immagini simmetriche rispetto all'asse reale. La @fig:plane-root-pairs segue le soluzioni di $z^2 - 2z + c = 0$ al crescere di $c$. La somma delle soluzioni è sempre 2, quindi il loro punto medio è sempre 1. Per $c < 1$ sono $1 \pm \sqrt{1 - c}$ sull'asse reale e si avvicinano l'una all'altra. Per $c = 1$ si incontrano in 1. Per $c > 1$ sono $1 \pm i\sqrt{c - 1}$ e si staccano dall'asse reale, una verso l'alto e una verso il basso, come una coppia di immagini simmetriche.

::: figure fig:plane-root-pairs {fig=s23-plane-root-pairs width=0.5}
Le due soluzioni di $z^2 - 2z + c = 0$ per $c = -3, 0, 1, 2, 5, 10$. Per $c < 1$ stanno sull'asse reale; per $c = 1$ si incontrano in 1; per $c > 1$ sono coniugate sulla retta $\operatorname{Re} z = 1$. Le etichette sono accanto alle soluzioni in alto; quelle in basso sono le loro immagini simmetriche.
:::

## Moltiplicare per $i$ è un quarto di giro

Moltiplichiamo $z = a + bi$ per $i$:
$$ iz = ai + bi^2 = -b + ai. $$
Il punto $(a, b)$ va nel punto $(-b, a)$. Nel Capitolo 3 abbiamo visto che il vettore $(-b, a)$ è il vettore $(a, b)$ ruotato di $90^\circ$ in senso antiorario.

::: proposition prop:plane-i-turn (Moltiplicazione per $i$)
Per ogni numero complesso $z$, il punto $iz$ è il punto $z$ ruotato attorno a 0 di $90^\circ$ in senso antiorario. Il punto $-z$ è $z$ ruotato di $180^\circ$, e $-iz$ è $z$ ruotato di $90^\circ$ in senso orario.
:::

::: proof
Per $z = a + bi$ si ha $iz = -b + ai$, il punto $(-b, a)$. La @sec:angle mostra che $(-b, a)$ è $(a, b)$ ruotato di $90^\circ$ in senso antiorario. Allora $-z = i(iz)$ è $z$ ruotato due volte di $90^\circ$, cioè di $180^\circ$, e $-iz = i(-z)$ è $z$ ruotato di $270^\circ$ in senso antiorario, che equivale a $90^\circ$ in senso orario.
:::

::: lean prop:plane-i-turn
:::

Verifica con l'@rem:plane-dot: $\overline{z} \cdot iz = i|z|^2$ è puramente immaginario, quindi le frecce di $z$ e $iz$ sono perpendicolari (@fig:plane-turn (a)), e $|iz| = |i|\,|z| = |z|$.

::: figure fig:plane-turn {fig=s23-plane-turn width=0.85}
(a) La freccia di $iz = -b + ai$ è la freccia di $z = a + bi$ ruotata di $90^\circ$ attorno a 0. (b) Moltiplica ogni punto di una figura $H$ per $i$: la figura ruota di $90^\circ$. Quattro quarti di giro la riportano com'era, perché $i^4 = 1$.
:::

Ora la regola $i^2 = -1$ si può vedere. Moltiplicare per $-1$ è un mezzo giro del piano, e moltiplicare per $i$ è un quarto di giro. Due quarti di giro formano un mezzo giro (@fig:plane-opening). Il mistero del Capitolo 6 era un numero sulla retta dei numeri il cui quadrato sia $-1$. Sulla retta un numero così non esiste, ma nel piano sì, a un passo dalla retta.

Se moltiplichi ogni punto di una figura per $i$, l'intera figura ruota di $90^\circ$ attorno a 0 (@fig:plane-turn (b)). Anche una rotazione attorno a un altro punto $c$ è semplice: il punto $z$ va in $c + i(z - c)$, perché $z - c$ è la freccia da $c$ a $z$.

::: example ex:plane-square
I punti $A = 1 + i$ e $B = 4 + 2i$ sono due vertici consecutivi di un quadrato $ABCD$, in ordine antiorario. Trova $C$ e $D$.

La freccia da $A$ a $B$ è $B - A = 3 + i$. La freccia da $B$ a $C$ è questa freccia ruotata di $90^\circ$ in senso antiorario, cioè $i(3 + i) = -1 + 3i$. Quindi
$$ C = B + (-1 + 3i) = 3 + 5i, \qquad D = A + (-1 + 3i) = 4i. $$
Verifica: $|C - B| = |-1 + 3i| = \sqrt{10} = |B - A|$, e i punti medi delle diagonali sono entrambi $\frac{A + C}{2} = 2 + 3i = \frac{B + D}{2}$.
:::

Il Capitolo 8 mostra che moltiplicare per un numero complesso qualsiasi diverso da 0 ruota e dilata il piano. L'angolo della rotazione è l'[[argument>|argomento]] del numero, e la dilatazione è il suo modulo. Questo porta alla [[polar-form>|forma trigonometrica]] di un numero complesso.

::: check chk:plane-reflections
1. Sia $z = -2 + 5i$. Scrivi $\overline{z}$, $-z$, $iz$ e l'immagine simmetrica di $z$ rispetto all'asse immaginario.
2. Moltiplica per $i$ i vertici $0$, $1$, $1 + i$ e $i$ di un quadrato. Disegna il quadrato e la sua immagine.
3. Quale punto ottieni ruotando $5$ di $90^\circ$ in senso antiorario attorno a $2$?
:::
