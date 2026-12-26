---
title: Seno, coseno e loro parenti
source: content/N5-complex-analysis/02-complex-power-series/05-cps-trigonometric.md
source_hash: "dfa23dbc"
translator: agent
reviewed_by: ""
---

Le serie del seno e del coseno di N1 hanno raggio infinito, quindi definiscono funzioni su tutto il piano.

::: definition def:cps-sin-cos (Seno e coseno complessi)
Il **seno complesso** e il **coseno complesso** sono le funzioni su $\mathbb{C}$ definite da
$$ \sin z = \sum_{k=0}^{\infty} \frac{(-1)^k z^{2k+1}}{(2k + 1)!} , \qquad \cos z = \sum_{k=0}^{\infty} \frac{(-1)^k z^{2k}}{(2k)!} . $$ {#eq:cps-sin-cos}
Il seno iperbolico e il coseno iperbolico complessi sono $\sinh z = (e^z - e^{-z})/2$ e $\cosh z = (e^z + e^{-z})/2$.
:::

::: lean def:cps-sin-cos
:::

Le serie nell'@eq:cps-sin-cos sono le parti di grado dispari e di grado pari della serie di $e^{iz}$, come nella dimostrazione della @prop:cps-euler-formula, ma ora con un $z$ complesso. Quindi
$$ e^{iz} = \cos z + i \sin z , \qquad \cos z = \frac{e^{iz} + e^{-iz}}{2} , \qquad \sin z = \frac{e^{iz} - e^{-iz}}{2i} $$ {#eq:cps-sin-cos-exp}
per ogni $z$ complesso. Il coseno è pari e il seno è dispari. La derivazione termine a termine dà $\sin' = \cos$ e $\cos' = -\sin$, quindi entrambe le funzioni sono olomorfe su $\mathbb{C}$. Le formule @eq:cps-sin-cos-exp mostrano inoltre che $\cos(iz) = \cosh z$ e $\sin(iz) = i \sinh z$.

## Le identità valgono

Ogni identità tra seno, coseno ed esponenziale che N1 ha dimostrato per i numeri reali vale anche per i numeri complessi. Le formule @eq:cps-sin-cos-exp e la regola di addizione dell'esponenziale danno
$$ \cos^2 z + \sin^2 z = \frac{(e^{iz} + e^{-iz})^2 - (e^{iz} - e^{-iz})^2}{4} = \frac{4 e^{iz} e^{-iz}}{4} = 1 , $$
e nello stesso modo
$$ \sin(z + w) = \sin z \cos w + \cos z \sin w , \qquad \cos(z + w) = \cos z \cos w - \sin z \sin w . $$ {#eq:cps-addition}
Il periodo $2\pi i$ dell'esponenziale dà il periodo $2\pi$ di $\sin z$ e $\cos z$, poiché $e^{i(z + 2\pi)} = e^{iz} e^{2\pi i} = e^{iz}$.

## Parte reale e parte immaginaria

Le formule di addizione @eq:cps-addition con $z = x$ e $w = iy$ danno la parte reale e la parte immaginaria:
$$ \sin(x + iy) = \sin x \cosh y + i \cos x \sinh y , \qquad \cos(x + iy) = \cos x \cosh y - i \sin x \sinh y . $$ {#eq:cps-sin-parts}
Con $\cosh^2 y = 1 + \sinh^2 y$ e $\sin^2 x + \cos^2 x = 1$, i moduli sono
$$ |\sin(x + iy)|^2 = \sin^2 x + \sinh^2 y , \qquad |\cos(x + iy)|^2 = \cos^2 x + \sinh^2 y . $$ {#eq:cps-sin-modulus}
Sull'asse reale entrambe le funzioni sono limitate da $1$. Nel piano non lo sono affatto: sull'asse immaginario $|\sin(iy)| = |\sinh y|$, che cresce come $e^{|y|}/2$, e in generale $|\sin z| \le \cosh(\operatorname{Im} z)$. Il Capitolo 4 dimostra che una funzione olomorfa limitata su $\mathbb{C}$ è costante, quindi deve essere così.

La @fig:cps-sin-rectangle mostra l'immagine di un rettangolo tramite il seno. Per l'@eq:cps-sin-parts una retta orizzontale $y = b > 0$ va nella metà superiore dell'ellisse con semiassi $\cosh b$ e $\sinh b$, con fuochi $\pm 1$.

::: figure fig:cps-sin-rectangle {fig=n5-cps-sin-rectangle width=0.8}
(a) Il rettangolo $-\pi/2 \le x \le \pi/2$, $0 \le y \le 1$ con una griglia. (b) La sua immagine tramite $\sin z$, la metà superiore dell'ellisse con semiassi $\cosh 1 = 1.543$ e $\sinh 1 = 1.175$. Le rette orizzontali della griglia vanno in semiellissi con fuochi $\pm 1$, e quelle verticali in archi di iperboli con gli stessi fuochi.
:::

## Gli zeri

::: proposition prop:cps-trig-zeros (Gli zeri del seno e del coseno sono reali)
Gli zeri di $\sin z$ in $\mathbb{C}$ sono i numeri $k\pi$, e gli zeri di $\cos z$ sono i numeri $\pi/2 + k\pi$, per $k$ interi.
:::

::: proof
Per l'@eq:cps-sin-modulus, $\sin(x + iy) = 0$ significa $\sin^2 x + \sinh^2 y = 0$. Entrambi i termini sono $\ge 0$, quindi $\sinh y = 0$ e $\sin x = 0$. Il primo dà $y = 0$, e il secondo dà $x = k\pi$ per la @prop:elem-periodic. Il coseno soddisfa $\cos z = \sin(\pi/2 - z)$ per l'@eq:cps-addition, quindi i suoi zeri sono i numeri $\pi/2 - k\pi$.
:::

::: lean prop:cps-trig-zeros
:::

## La tangente e le funzioni iperboliche

La tangente $\tan z = \sin z / \cos z$ è olomorfa ovunque tranne negli zeri $\pi/2 + k\pi$ del coseno, e ha periodo $\pi$. Vicino a ogni zero del coseno, $|\tan z| \to \infty$; il Capitolo 5 chiama questi punti poli. Quando $\operatorname{Im} z \to \infty$, $\tan z \to i$, poiché
$$ \tan z = -i \, \frac{e^{2iz} - 1}{e^{2iz} + 1} $$
e $|e^{2iz}| = e^{-2 \operatorname{Im} z} \to 0$. La funzione $\cosh z = \cos(iz)$ ha zeri $i(\pi/2 + k\pi)$, e $\sinh z$ ha zeri $ik\pi$.

::: check chk:cps-trigonometric
1. Calcola $\cos i$ e $\sin(\pi/2 + i)$ come numeri reali.
2. Dimostra che $\sin \bar z = \overline{\sin z}$ per ogni $z$.
3. Trova tutti gli $z$ tali che $\cos z = 3$.
:::
