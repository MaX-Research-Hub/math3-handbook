---
title: Somme di coseni e seni
source: content/S23-vectors-and-complex-numbers/09-de-moivre/03-sums.md
source_hash: "a10c61c1"
translator: agent
reviewed_by: ""
---

Quanto vale $\cos\theta + \cos 2\theta + \dots + \cos 10\theta$? Con i soli numeri reali questa somma è difficile. Con i numeri complessi è la parte reale di una serie geometrica, e una serie geometrica la sappiamo sommare.

## Una serie geometrica

Sia $z = \cos\theta + i\sin\theta$ con $z \ne 1$. Per un numero intero positivo $n$,
$$ 1 + z + z^2 + \dots + z^{n - 1} = \frac{z^n - 1}{z - 1}. $$ {#eq:moivre-geometric}
Per verificarlo, moltiplica entrambi i membri per $z - 1$. Per il @thm:moivre-formula, il primo membro è
$$ \sum_{k = 0}^{n - 1} \cos k\theta + i \sum_{k = 0}^{n - 1} \sin k\theta. $$
Quindi le due somme che cerchiamo sono la parte reale e la parte immaginaria del secondo membro dell'@eq:moivre-geometric. Per trovare queste parti, scriviamo il numeratore e il denominatore in forma trigonometrica. Ci pensa il lemma seguente.

::: lemma lem:moivre-half-angle (Metà angolo)
Per ogni $\varphi$ reale,
$$ 1 - (\cos\varphi + i\sin\varphi) = -2i\sin\frac{\varphi}{2}\left(\cos\frac{\varphi}{2} + i\sin\frac{\varphi}{2}\right). $$
:::

::: proof
Sia $u = \cos\frac{\varphi}{2} + i\sin\frac{\varphi}{2}$. Per il @thm:moivre-formula, $u^2 = \cos\varphi + i\sin\varphi$, e per la @prop:moivre-z-plus-inverse, $u^{-1} - u = -2i\sin\frac{\varphi}{2}$. Quindi
$$ 1 - u^2 = u(u^{-1} - u) = -2i\sin\frac{\varphi}{2} \cdot u. $$
:::

::: lean lem:moivre-half-angle
:::

## La formula di somma

::: theorem thm:moivre-cos-sum (Somme di coseni e seni)
Sia $\theta$ un numero reale che non è multiplo di $2\pi$, e sia $n$ un numero intero positivo. Allora
$$ \sum_{k = 0}^{n - 1} \cos k\theta = \frac{\sin(n\theta/2)}{\sin(\theta/2)} \cos\frac{(n - 1)\theta}{2}, \qquad \sum_{k = 0}^{n - 1} \sin k\theta = \frac{\sin(n\theta/2)}{\sin(\theta/2)} \sin\frac{(n - 1)\theta}{2}. $$ {#eq:moivre-cos-sum}
:::

::: proof
Sia $z = \cos\theta + i\sin\theta$. Poiché $\theta$ non è multiplo di $2\pi$, si ha $z \ne 1$ e $\sin(\theta/2) \ne 0$. In questa dimostrazione scriviamo $\operatorname{cis}\varphi$ per $\cos\varphi + i\sin\varphi$. Per il @thm:moivre-formula, $z^n = \operatorname{cis} n\theta$. Per il @lem:moivre-half-angle con $\varphi = n\theta$ e con $\varphi = \theta$,
$$ \frac{z^n - 1}{z - 1} = \frac{1 - z^n}{1 - z} = \frac{-2i\sin(n\theta/2)\operatorname{cis}(n\theta/2)}{-2i\sin(\theta/2)\operatorname{cis}(\theta/2)} = \frac{\sin(n\theta/2)}{\sin(\theta/2)} \operatorname{cis}\frac{(n - 1)\theta}{2}. $$
Nell'ultimo passo abbiamo usato la @prop:polar-quotient. La parte reale e la parte immaginaria di questo numero sono i secondi membri delle due formule nell'@eq:moivre-cos-sum. Per l'@eq:moivre-geometric sono uguali alle due somme.
:::

::: lean thm:moivre-cos-sum
:::

::: example ex:moivre-sum-30
Sia $n = 6$ e $\theta = \pi/6$. Allora $n\theta/2 = \pi/2$ e $(n - 1)\theta/2 = 5\pi/12$. Quindi
$$ \sum_{k = 0}^{5} \cos\frac{k\pi}{6} = \frac{\cos(5\pi/12)}{\sin(\pi/12)} = 1, \qquad \sum_{k = 0}^{5} \sin\frac{k\pi}{6} = \frac{\sin(5\pi/12)}{\sin(\pi/12)} = 2 + \sqrt{3}. $$
Il primo valore è $1$ poiché $\cos 75^\circ = \sin 15^\circ$. Per il secondo, $\sin 75^\circ/\sin 15^\circ = \cot 15^\circ = 2 + \sqrt{3}$. Verifica la prima somma direttamente: $1 + \frac{\sqrt{3}}{2} + \frac{1}{2} + 0 - \frac{1}{2} - \frac{\sqrt{3}}{2} = 1$.
:::

La @fig:moivre-sum-arc mostra la geometria. Le frecce $1, z, \dots, z^{n - 1}$ hanno modulo $1$, e ciascuna ruota di $\theta$ in più. Messe una in coda all'altra, seguono un poligono regolare. Le somme parziali sono $\frac{1 - z^k}{1 - z} = \frac{1}{1 - z} - \frac{z^k}{1 - z}$, quindi tutte distano $\frac{1}{|1 - z|}$ dal punto $\frac{1}{1 - z}$. La somma è la corda da $0$ all'ultimo estremo.

::: figure fig:moivre-sum-arc {fig=s23-moivre-sum-arc width=0.95}
La somma $1 + z + \dots + z^5$ con $z = \cos 30^\circ + i\sin 30^\circ$. (a) Le sei frecce unitarie, una in coda all'altra, ciascuna ruotata di $30^\circ$ rispetto alla precedente. (b) I loro estremi stanno su una circonferenza di centro $\frac{1}{1 - z}$. (c) La somma è la corda da $0$ all'ultimo estremo, lunga $1/\sin 15^\circ$.
:::

## Un giro completo

::: corollary cor:moivre-full-turn (Un giro completo)
Sia $n \ge 2$ e $\theta = 2\pi/n$. Allora
$$ \sum_{k = 0}^{n - 1} \cos\frac{2\pi k}{n} = 0 \quad\text{e}\quad \sum_{k = 0}^{n - 1} \sin\frac{2\pi k}{n} = 0. $$
:::

::: proof
Qui $\theta$ non è multiplo di $2\pi$, e $\sin(n\theta/2) = \sin\pi = 0$. Quindi entrambe le somme nell'@eq:moivre-cos-sum sono $0$.
:::

::: lean cor:moivre-full-turn
:::

Nella figura, le $n$ frecce fanno in tutto un giro completo, quindi si chiudono in un poligono regolare di $n$ lati e tornano a $0$ (@fig:moivre-closed-polygon). È anche un fatto sulle forze: $n$ forze uguali nelle direzioni di un poligono regolare sono in equilibrio.

::: figure fig:moivre-closed-polygon {fig=s23-moivre-closed-polygon width=0.8}
Per $\theta = 2\pi/n$ le frecce $1, z, \dots, z^{n - 1}$, una in coda all'altra, si chiudono in un poligono regolare, quindi la loro somma è $0$. (a) $n = 5$. (b) $n = 8$.
:::

::: check chk:moivre-sums
1. Calcola $1 + i + i^2 + \dots + i^7$.
2. Usa il @cor:moivre-full-turn con $n = 5$ per dimostrare che $\cos 72^\circ + \cos 144^\circ = -\frac{1}{2}$.
3. Perché il @thm:moivre-cos-sum esclude $\theta = 2\pi$? Quanto valgono le due somme per $\theta = 2\pi$?
:::
