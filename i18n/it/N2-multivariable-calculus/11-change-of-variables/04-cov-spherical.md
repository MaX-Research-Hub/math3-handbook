---
title: Coordinate cilindriche e sferiche
source: content/N2-multivariable-calculus/11-change-of-variables/04-cov-spherical.md
source_hash: "8fc166d8"
translator: agent
reviewed_by: ""
---

Nello spazio, i solidi con un asse di simmetria sono semplici in coordinate cilindriche, e le palle, i coni e i gusci sferici sono semplici in coordinate sferiche. Entrambi sono cambi di variabili con un determinante jacobiano noto dal Capitolo 5.

## Coordinate cilindriche

L'applicazione cilindrica $\mathbf{C}(r, \theta, z) = (r\cos\theta, \, r\sin\theta, \, z)$ ha determinante jacobiano $r$ (@eq:chain-cylindrical). La dimostrazione del @thm:polar-integral funziona senza modifiche, con una variabile aggiuntiva $z$. Se $E$ è l'immagine tramite $\mathbf{C}$ di un insieme $D$ compatto e di Jordan misurabile di punti $(r, \theta, z)$ con $r \ge 0$, e $\mathbf{C}$ è iniettiva nell'interno di $D$, allora
$$ \iiint_E f \, dV = \iiint_D f(r\cos\theta, \, r\sin\theta, \, z) \, r \, dr \, d\theta \, dz . $$ {#eq:cov-cylindrical}
La @fig:cov-cylindrical-element mostra la piccola scatola cilindrica di lati $\Delta r$, $r \, \Delta\theta$ e $\Delta z$.

::: figure fig:cov-cylindrical-element {fig=n2-cylindrical-element width=0.6}
Una piccola scatola cilindrica: i punti con $r \le \rho \le r + \Delta r$, $\theta \le \phi \le \theta + \Delta\theta$ e $z \le \zeta \le z + \Delta z$. I suoi lati sono $\Delta r$, circa $r \, \Delta\theta$ e $\Delta z$, quindi il suo volume è circa $r \, \Delta r \, \Delta\theta \, \Delta z$.
:::

::: example ex:cov-cylinder-inertia (Un cilindro pieno)
Sia $E$ il cilindro pieno $x^2 + y^2 \le R^2$, $0 \le z \le H$, con densità costante $\rho_0$ e massa $m = \rho_0 \pi R^2 H$. Il suo momento d'inerzia rispetto all'asse $z$ (@def:moment-of-inertia) è
$$ I = \iiint_E (x^2 + y^2) \, \rho_0 \, dV = \rho_0 \int_0^H \int_0^{2\pi} \int_0^R r^2 \cdot r \, dr \, d\theta \, dz = \rho_0 \, H \, 2\pi \, \frac{R^4}{4} = \frac12 m R^2 . $$
Un anello sottile con la stessa massa e raggio ha $I = mR^2$, poiché tutta la sua massa si trova alla distanza $R$. Il cilindro pieno ne ha la metà, perché gran parte della sua massa è vicina all'asse.
:::

## Coordinate sferiche

::: theorem thm:spherical-integral (Integrali in coordinate sferiche) {lean="none: Mathlib has no spherical coordinates"}
Siano $0 \le a < b$, $0 \le \varphi_1 < \varphi_2 \le \pi$ e $\theta_1 < \theta_2 \le \theta_1 + 2\pi$, e sia $E$ l'immagine della scatola $D = [a, b] \times [\varphi_1, \varphi_2] \times [\theta_1, \theta_2]$ tramite l'applicazione sferica $\mathbf{S}$ (@def:spherical-map). Allora per ogni funzione $f$ continua su $E$,
$$ \iiint_E f \, dV = \int_{\theta_1}^{\theta_2} \int_{\varphi_1}^{\varphi_2} \int_a^b f\big( \mathbf{S}(\rho, \varphi, \theta) \big) \, \rho^2 \sin\varphi \, d\rho \, d\varphi \, d\theta . $$ {#eq:cov-spherical}
:::

::: proof
L'applicazione $\mathbf{S}$ è di classe $C^1$ su $\mathbb{R}^3$, e il suo determinante jacobiano è $\rho^2 \sin\varphi$ (@prop:chain-spherical-determinant). In un punto interno di $D$ si ha $\rho > 0$ e $0 < \varphi < \pi$, quindi il determinante è positivo. L'applicazione è iniettiva lì: $\rho$ è la distanza dall'origine, $\varphi$ è l'angolo dall'asse $z$ positivo, che sta in $(0, \pi)$. L'angolo $\theta$ è determinato a meno di un multiplo di $2\pi$ dalla proiezione del punto sul piano $(x, y)$, che non è l'origine. Quindi il @cor:cov-boundary si applica, e il teorema di Fubini sulla scatola $D$ (@cor:mult-iterated) dà l'integrale iterato.
:::

La stessa dimostrazione funziona quando $\rho$ varia tra due funzioni continue di $(\varphi, \theta)$. La @fig:cov-spherical-element mostra il fattore: una piccola scatola sferica ha i lati $\Delta\rho$, $\rho \, \Delta\varphi$ lungo un meridiano e $\rho\sin\varphi \, \Delta\theta$ lungo un parallelo, come spiegato nel Capitolo 5.

::: figure fig:cov-spherical-element {fig=n2-spherical-element width=0.6}
Una piccola scatola sferica, l'insieme dei punti con $\rho$, $\varphi$ e $\theta$ in intervalli piccoli. I suoi tre lati sono $\Delta\rho$ lungo il raggio dall'origine, $\rho \, \Delta\varphi$ lungo il meridiano, e $\rho \sin\varphi \, \Delta\theta$ lungo il parallelo di raggio $\rho\sin\varphi$. Il suo volume è circa $\rho^2 \sin\varphi \, \Delta\rho \, \Delta\varphi \, \Delta\theta$.
:::

::: example ex:cov-ball-volume (Il volume di una palla)
La palla di raggio $R$ centrata nell'origine è l'immagine di $[0, R] \times [0, \pi] \times [0, 2\pi]$. Il suo volume è
$$ \int_0^{2\pi} \int_0^\pi \int_0^R \rho^2 \sin\varphi \, d\rho \, d\varphi \, d\theta = 2\pi \cdot 2 \cdot \frac{R^3}{3} = \frac43 \pi R^3 . $$
Il fattore centrale è $\int_0^\pi \sin\varphi \, d\varphi = 2$.
:::

::: example ex:cov-cone (Un cono gelato)
Sia $E$ la parte della palla unitaria che sta dentro il cono $\varphi \le \pi/6$ attorno all'asse $z$ positivo. Il suo volume è
$$ \int_0^{2\pi} \int_0^{\pi/6} \int_0^1 \rho^2 \sin\varphi \, d\rho \, d\varphi \, d\theta = 2\pi \cdot \Big( 1 - \frac{\sqrt3}{2} \Big) \cdot \frac13 \approx 0.2806 . $$
In coordinate cilindriche lo stesso solido richiede due pezzi, perché la sua superficie superiore è una sfera e il lato è un cono.
:::

::: example ex:cov-ball-inertia (Il momento d'inerzia di una palla)
Una palla piena di raggio $R$ con densità costante e massa $m$ ha densità $\rho_0 = 3m/(4\pi R^3)$. In coordinate sferiche il quadrato della distanza dall'asse $z$ è $x^2 + y^2 = \rho^2 \sin^2\varphi$, quindi
$$ I = \rho_0 \int_0^{2\pi} \int_0^\pi \int_0^R \rho^2 \sin^2\varphi \cdot \rho^2 \sin\varphi \, d\rho \, d\varphi \, d\theta = \rho_0 \cdot 2\pi \cdot \frac43 \cdot \frac{R^5}{5} = \frac25 m R^2 , $$
poiché $\int_0^\pi \sin^3\varphi \, d\varphi = \frac43$. Una palla rotola lungo un piano inclinato più velocemente di una palla cava con la stessa massa e raggio, perché una minor parte della sua energia cinetica va nella rotazione.
:::

## Singolarità nello spazio

La funzione $\rho^{-p} = (x^2 + y^2 + z^2)^{-p/2}$ sul guscio $\varepsilon \le \rho \le 1$ ha integrale
$$ \int_0^{2\pi} \int_0^\pi \int_\varepsilon^1 \rho^{-p} \rho^2 \sin\varphi \, d\rho \, d\varphi \, d\theta = 4\pi \int_\varepsilon^1 \rho^{2 - p} \, d\rho . $$
Per $\varepsilon \to 0$ questo ha un limite finito se e solo se $p < 3$. Il potenziale gravitazionale di una massa puntiforme è proporzionale a $1/\rho$ e la sua forza a $1/\rho^2$. Entrambi hanno integrali finiti vicino al punto, quindi il potenziale e la forza di un corpo solido con densità limitata sono finiti, anche nei punti interni al corpo.

::: check chk:cov-spherical
1. Usa le coordinate cilindriche per trovare il volume del solido $x^2 + y^2 \le z \le 1$.
2. Calcola $\iiint_B (x^2 + y^2 + z^2) \, dV$ sulla palla unitaria $B$.
3. Trova il volume del guscio $1 \le \rho \le 2$ con $0 \le \varphi \le \pi/2$.
:::
