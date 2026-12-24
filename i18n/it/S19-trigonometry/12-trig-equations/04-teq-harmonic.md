---
title: Equazioni con un seno e un coseno
source: content/S19-trigonometry/12-trig-equations/04-teq-harmonic.md
source_hash: "809fbe1e"
translator: agent
reviewed_by: ""
---

L'equazione
$$ a\sin x + b\cos x = c $$
contiene il seno e il coseno dello stesso angolo, entrambi al primo grado. La risolviamo in due modi: con la forma $R\sin(x + \varphi)$ del Capitolo 9 e con la sostituzione $t = \tan\frac{x}{2}$ del Capitolo 10.

## Un'onda

Per il @thm:afm-harmonic, $a\sin x + b\cos x = R\sin(x + \varphi)$ con $R = \sqrt{a^2 + b^2}$. Quindi l'equazione diventa l'equazione fondamentale $\sin(x + \varphi) = \frac{c}{R}$.

::: example ex:teq-harmonic (L'equazione $\sin x + \sqrt3\cos x = 1$)
Qui $R = \sqrt{1 + 3} = 2$, con $\cos\varphi = \frac12$ e $\sin\varphi = \frac{\sqrt3}{2}$, quindi $\varphi = \frac{\pi}{3}$. L'equazione diventa $2\sin\left(x + \frac{\pi}{3}\right) = 1$, cioè $\sin\left(x + \frac{\pi}{3}\right) = \frac12$. Per il @thm:teq-sine,
$$ x + \frac{\pi}{3} = \frac{\pi}{6} + 2k\pi \qquad \text{oppure} \qquad x + \frac{\pi}{3} = \frac{5\pi}{6} + 2k\pi . $$
Quindi $x = -\frac{\pi}{6} + 2k\pi$ oppure $x = \frac{\pi}{2} + 2k\pi$. In $[0, 2\pi)$ le soluzioni sono $\frac{\pi}{2}$ e $\frac{11\pi}{6}$, come mostra la @fig:teq-harmonic.
:::

::: figure fig:teq-harmonic {fig=s19-teq-harmonic width=0.85}
Il grafico di $y = \sin x + \sqrt3\cos x$, che è $y = 2\sin\left(x + \frac{\pi}{3}\right)$, e la retta $y = 1$. Si incontrano in $x = \frac{\pi}{2}$ e $x = \frac{11\pi}{6}$.
:::

L'onda $R\sin(x + \varphi)$ assume tutti i valori da $-R$ a $R$ e nessun altro. Questo ci dice subito quando l'equazione ha una soluzione.

::: proposition prop:teq-solvable (Quando l'equazione ha una soluzione)
Siano $a$ e $b$ numeri, non entrambi nulli. L'equazione $a\sin x + b\cos x = c$ ha una soluzione esattamente quando $c^2 \le a^2 + b^2$.
:::

::: proof
Per il @thm:afm-harmonic, l'equazione è $\sin(x + \varphi) = \frac{c}{R}$ con $R = \sqrt{a^2 + b^2}$. Per il @thm:teq-sine ha una soluzione esattamente quando $-1 \le \frac{c}{R} \le 1$, cioè quando $c^2 \le R^2$.
:::

Per esempio, $3\sin x + 4\cos x = 6$ non ha soluzioni, poiché $36 > 9 + 16$. Il valore massimo di $3\sin x + 4\cos x$ è 5.

## La sostituzione con l'angolo metà

Per il @thm:dha-t, $\sin x = \frac{2t}{1 + t^2}$ e $\cos x = \frac{1 - t^2}{1 + t^2}$ con $t = \tan\frac{x}{2}$. Allora l'equazione diventa un'equazione in $t$ senza seno e coseno.

::: example ex:teq-half-angle (L'equazione $2\sin x - \cos x = 1$)
Con $t = \tan\frac{x}{2}$, moltiplica per $1 + t^2$:
$$ 4t - (1 - t^2) = 1 + t^2 , $$
quindi $4t = 2$ e $t = \frac12$. Allora $\frac{x}{2} = \arctan\frac12 + k\pi$, e $x = 2\arctan\frac12 + 2k\pi \approx 0.9273 + 2k\pi$.

Il valore $x = \pi$ non ha un $t$ corrispondente, quindi lo verifichiamo a parte (@pit:dha-lost-pi): $2\sin\pi - \cos\pi = 0 + 1 = 1$. Quindi anche $x = \pi + 2k\pi$ sono soluzioni. La soluzione generale è $x = 2\arctan\frac12 + 2k\pi$ oppure $x = \pi + 2k\pi$.
:::

In questo esempio l'equazione in $t$ aveva grado 1, perché i termini in $t^2$ si sono semplificati. Si semplificano esattamente quando $x = \pi$ è una soluzione. In generale l'equazione in $t$ ha grado 2 e allora ha 0, 1 oppure 2 radici.

::: pitfall pit:teq-lost-pi (Verifica l'angolo che $t$ perde)
La sostituzione $t = \tan\frac{x}{2}$ perde tutte le soluzioni della forma $x = \pi + 2k\pi$. Verifica $x = \pi$ nell'equazione prima o dopo la sostituzione.
:::

## Quale metodo?

La forma $R\sin(x + \varphi)$ mostra l'andamento del grafico e il numero di soluzioni, e funziona bene quando $\varphi$ è un angolo del Capitolo 2. La sostituzione non richiede alcun angolo $\varphi$ e trasforma l'equazione in algebra. I due metodi danno le stesse soluzioni. Nell'@ex:teq-half-angle, $2\arctan\frac12$ è l'angolo con la tangente $\frac43$, come nel Capitolo 11.

::: check chk:teq-harmonic
1. Risolvi $\sin x - \cos x = 1$ con la forma $R\sin(x + \varphi)$.
2. Per quali valori di $c$ l'equazione $5\sin x + 12\cos x = c$ ha una soluzione?
3. Risolvi $\sin x + \cos x = -1$ con $t = \tan\frac{x}{2}$. Non dimenticare $x = \pi$.
:::
