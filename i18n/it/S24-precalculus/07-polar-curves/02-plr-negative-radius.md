---
title: "Molti nomi per un punto"
source: content/S24-precalculus/07-polar-curves/02-plr-negative-radius.md
source_hash: "10017a8a"
translator: agent
reviewed_by: ""
---

Nelle coordinate cartesiane ogni punto ha esattamente una coppia $(x, y)$. Nelle coordinate polari questo non vale. Una nave che si trova a 5 km con angolo $\frac{\pi}{9}$ si trova anche a 5 km con angolo $\frac{\pi}{9} + 2\pi$, perché dopo un giro completo il raggio del radar torna sulla stessa semiretta. Questa sezione elenca tutti i nomi polari di un punto e ammette anche $r$ negativo.

## Giri completi

Per la @def:plr-coordinates, l'angolo $\theta$ può essere un qualsiasi angolo il cui secondo lato sia la semiretta $OP$. Aggiungere $2\pi$ non cambia la semiretta, quindi $(r, \theta)$ e $(r, \theta + 2\pi k)$ sono nomi dello stesso punto per ogni intero $k$. Il polo è il caso estremo: $(0, \theta)$ è un suo nome per ogni $\theta$.

## Un raggio negativo

Le equazioni polari sono più semplici se $r$ può essere anche negativo. L'idea è di guardare nella direzione $\theta$ e camminare all'indietro per la distanza $|r|$.

::: definition def:plr-negative (Raggio negativo)
Per $r < 0$, la coppia $(r, \theta)$ indica il punto con coordinate polari $(|r|, \theta + \pi)$. Si trova alla distanza $|r|$ da $O$, sulla semiretta opposta a quella di angolo $\theta$.
:::

Le formule della @prop:plr-convert valgono ancora. Per $r < 0$ il punto è
$$ \big(|r|\cos(\theta + \pi),\ |r|\sin(\theta + \pi)\big) = \big(-|r|\cos\theta,\ -|r|\sin\theta\big) = (r\cos\theta,\ r\sin\theta). $$
D'ora in poi, ogni coppia di numeri reali $(r, \theta)$ è un nome del punto $(r\cos\theta, r\sin\theta)$, e la distanza di quel punto da $O$ è $|r|$.

::: pitfall pit:plr-negative-direction (Un raggio negativo punta nella direzione opposta)
Il punto di nome $\left(-2, \frac{\pi}{3}\right)$ non si trova nella direzione $\frac{\pi}{3}$. Si trova nella direzione opposta $\frac{4\pi}{3}$, nel terzo quadrante: $\left(-2\cos\frac{\pi}{3}, -2\sin\frac{\pi}{3}\right) = (-1, -\sqrt{3})$.
:::

Ora possiamo elencare tutti i nomi di un punto.

::: proposition prop:plr-names (Tutti i nomi di un punto)
Sia $P \neq O$ di nome $(r, \theta)$. I nomi di $P$ sono esattamente
$$ (r,\ \theta + 2\pi k) \quad\text{e}\quad (-r,\ \theta + \pi + 2\pi k), \qquad k \text{ intero}. $$
:::

::: proof
Le coppie dei due tipi sono nomi di $P$: il primo perché $\cos$ e $\sin$ si ripetono dopo $2\pi$, il secondo perché $-r\cos(\theta + \pi) = r\cos\theta$ e $-r\sin(\theta + \pi) = r\sin\theta$.

Viceversa, sia $(s, \varphi)$ un nome di $P$. La distanza da $O$ dà $|s| = |r|$, quindi $s = r$ oppure $s = -r$, e $s \neq 0$. Se $s = r$, allora $r\cos\varphi = r\cos\theta$ e $r\sin\varphi = r\sin\theta$. Dividendo per $r$: gli angoli $\varphi$ e $\theta$ hanno lo stesso coseno e lo stesso seno. Allora, come nella @sec:argument, differiscono di un numero intero di giri completi, quindi $\varphi = \theta + 2\pi k$. Se $s = -r$, allora $\cos\varphi = -\cos\theta = \cos(\theta + \pi)$, e lo stesso vale per il seno, quindi $\varphi = \theta + \pi + 2\pi k$.
:::

::: example ex:plr-names (Quattro nomi)
Il punto $P = (1, \sqrt{3})$ ha $r = 2$ e $\theta = \frac{\pi}{3}$. I suoi nomi con $-2\pi \le \theta < 2\pi$ sono
$$ \left(2, \tfrac{\pi}{3}\right), \quad \left(2, -\tfrac{5\pi}{3}\right), \quad \left(-2, \tfrac{4\pi}{3}\right), \quad \left(-2, -\tfrac{2\pi}{3}\right). $$
La @fig:plr-names mostra come i nomi con $r = -2$ raggiungono $P$: guarda lungo la semiretta di angolo $\frac{4\pi}{3}$ e cammina all'indietro attraverso $O$.
:::

::: figure fig:plr-names {fig=s24-plr-names width=0.4}
Il punto $P = (1, \sqrt{3})$ e due dei suoi nomi. Il nome $\left(2, \frac{\pi}{3}\right)$ va avanti di 2 lungo la semiretta di angolo $\frac{\pi}{3}$. Il nome $\left(-2, \frac{4\pi}{3}\right)$ guarda lungo la semiretta tratteggiata di angolo $\frac{4\pi}{3}$ e va indietro di 2, attraverso $O$, fino allo stesso punto $P$.
:::

## Equazioni in $r$ e $\theta$

Poiché $x = r\cos\theta$, $y = r\sin\theta$ e $x^2 + y^2 = r^2$ valgono per ogni nome di un punto, un'equazione in $x$ e $y$ può essere riscritta in $r$ e $\theta$, e viceversa. Dato che un punto ha molti nomi, serve una regola per interpretare un'equazione in $r$ e $\theta$. La regola è che un punto soddisfa un'equazione di questo tipo se almeno uno dei suoi nomi la soddisfa.

Per esempio, l'equazione $r = 3$ descrive la circonferenza di raggio 3 con centro in $O$. Il punto $(-3, 0)$ ha il nome $(-3, 0)$, che non soddisfa $r = 3$, ma ha anche il nome $(3, \pi)$, che lo soddisfa. Quindi $(-3, 0)$ appartiene alla circonferenza, come ci si aspetta. L'equazione $r = -3$ descrive la stessa circonferenza, poiché $(r, \theta)$ soddisfa $r = 3$ esattamente quando $(-r, \theta + \pi)$ soddisfa $r = -3$.

L'equazione $\theta = \frac{\pi}{4}$ descrive tutti i punti $\left(r, \frac{\pi}{4}\right)$ con $r$ numero reale qualsiasi. Dato che $r$ può essere negativo, non è solo una semiretta: è tutta la retta $y = x$ per $O$.

::: proposition prop:plr-circle-pole (Una circonferenza passante per il polo)
Sia $a \neq 0$. La circonferenza con centro $(a, 0)$ e raggio $|a|$ è descritta da
$$ r = 2a\cos\theta. $$
Allo stesso modo, $r = 2b\sin\theta$ con $b \neq 0$ descrive la circonferenza con centro $(0, b)$ e raggio $|b|$.
:::

::: proof
Un punto $(x, y)$ appartiene alla circonferenza quando $(x - a)^2 + y^2 = a^2$, cioè quando $x^2 + y^2 = 2ax$. Per ogni nome $(r, \theta)$ del punto questa si scrive $r^2 = 2ar\cos\theta$, cioè $r(r - 2a\cos\theta) = 0$.

Se un punto $P \neq O$ appartiene alla circonferenza, ogni suo nome ha $r \neq 0$, quindi ogni nome soddisfa $r = 2a\cos\theta$. Il polo appartiene alla circonferenza, e il suo nome $\left(0, \frac{\pi}{2}\right)$ soddisfa $r = 2a\cos\theta$. Viceversa, se un nome di un punto soddisfa $r = 2a\cos\theta$, allora soddisfa $r^2 = 2ar\cos\theta$, quindi il punto appartiene alla circonferenza. La seconda affermazione ha la stessa dimostrazione con $y$ al posto di $x$.
:::

::: check chk:plr-names
1. Indica altri due nomi del punto $\left(3, \frac{\pi}{4}\right)$, uno dei quali con $r$ negativo.
2. Trova le coordinate cartesiane del punto di nome $\left(-4, \frac{\pi}{2}\right)$.
3. Scrivi l'equazione $x^2 + y^2 = 6y$ in forma polare e di' che curva è.
4. Il punto $P$ ha il nome $(-2, 0)$. Appartiene alla curva $r = 2$? Alla curva $\theta = 0$?
:::
