---
title: Esercizi
source: content/S23-vectors-and-complex-numbers/09-de-moivre/exercises.md
source_hash: "01cfcbd1"
translator: agent
reviewed_by: ""
---

::: exercise exr:moivre-powers-basic {level=1}
Calcola con il @thm:moivre-formula e dai il risultato nella forma $a + bi$.

(a) $\left(\cos\frac{\pi}{8} + i\sin\frac{\pi}{8}\right)^4$ (b) $(1 + \sqrt{3}\,i)^6$ (c) $(-2 + 2i)^4$
:::

::: exercise exr:moivre-negative-powers {level=1}
Calcola nella forma $a + bi$.

(a) $(1 + i)^{-6}$ (b) $\left(\cos\frac{\pi}{9} + i\sin\frac{\pi}{9}\right)^{-3}$
:::

::: exercise exr:moivre-exp-convert {level=1}
Scrivi i numeri da (a) a (d) in forma esponenziale con l'argomento principale, e scrivi (e) e (f) nella forma $a + bi$.

(a) $5$ (b) $-4$ (c) $3i$ (d) $\sqrt{3} - i$ (e) $2e^{-i\pi/3}$ (f) $\sqrt{2}\,e^{3\pi i/4}$
:::

::: exercise exr:moivre-exp-compute {level=1}
Calcola in forma esponenziale, poi nella forma $a + bi$.

(a) $3e^{i\pi/4} \cdot 2e^{i\pi/12}$ (b) $\dfrac{8e^{i\pi/2}}{2e^{i\pi/6}}$ (c) $\left(2e^{i\pi/6}\right)^3$
:::

::: exercise exr:moivre-sin3-check {level=1}
Verifica @eq:moivre-cos3 e l'@eq:moivre-sin3 per $\theta = \pi/3$ e per $\theta = \pi/2$.
:::

::: exercise exr:moivre-real-power {level=2}
(a) Per quali interi positivi $n$ il numero $(1 + \sqrt{3}\,i)^n$ è reale? Per quali è un reale positivo?

(b) Per quali interi positivi $n$ il numero $(1 + i)^n$ è puramente immaginario, $bi$ con $b \ne 0$?
:::

::: exercise exr:moivre-cos5 {level=2}
Usa il metodo della @prop:moivre-triple per dimostrare che $\cos 5\theta = 16\cos^5\theta - 20\cos^3\theta + 5\cos\theta$.
:::

::: exercise exr:moivre-tan3 {level=2}
Sia $t = \tan\theta$, con $\cos\theta \ne 0$ e $\cos 3\theta \ne 0$. Dimostra
$$ \tan 3\theta = \frac{3t - t^3}{1 - 3t^2}. $$
Usa la formula per trovare $\tan 3\theta$ quando $\tan\theta = \frac{1}{2}$.
:::

::: exercise exr:moivre-sin-power {level=2}
Usa il metodo dell'@ex:moivre-cos-cubed per dimostrare

(a) $\sin^4\theta = \frac{1}{8}(\cos 4\theta - 4\cos 2\theta + 3)$;

(b) $\cos^5\theta = \frac{1}{16}(\cos 5\theta + 5\cos 3\theta + 10\cos\theta)$.
:::

::: exercise exr:moivre-sum-check {level=2}
(a) Calcola $\sin 0 + \sin\frac{\pi}{4} + \sin\frac{\pi}{2} + \sin\frac{3\pi}{4}$ direttamente, poi con il @thm:moivre-cos-sum.

(b) Calcola $\sum_{k = 0}^{11} \cos\frac{k\pi}{6}$.
:::

::: exercise exr:moivre-cos-pi5 {level=2}
Usa il @cor:moivre-full-turn con $n = 5$ e la regola $\cos(\pi - x) = -\cos x$ per dimostrare
$$ \cos\frac{\pi}{5} - \cos\frac{2\pi}{5} = \frac{1}{2}. $$
:::

::: exercise exr:moivre-exp-equal {level=2}
(a) Trova tutti i $\theta$ in $(-\pi, \pi]$ tali che $e^{2i\theta} = e^{i\pi/3}$.

(b) Trova tutti i $\theta$ in $[0, 2\pi)$ tali che $e^{4i\theta} = -1$.
:::

::: exercise exr:moivre-odd-cos-sum {level=3}
Dimostra che
$$ \cos\frac{\pi}{7} + \cos\frac{3\pi}{7} + \cos\frac{5\pi}{7} = \frac{1}{2}. $$
:::

::: exercise exr:moivre-cos36 {level=3}
Sia $c = \cos\frac{\pi}{5}$. Usa l'@exr:moivre-cos-pi5 e $\cos 2x = 2\cos^2 x - 1$ per trovare un'equazione di secondo grado in $c$, e dimostra che $\cos 36^\circ = \frac{1 + \sqrt{5}}{4}$.
:::

::: exercise exr:moivre-binomial-sum {level=3}
Sia $n$ un intero positivo e $\theta$ reale. Dimostra
$$ \sum_{k = 0}^{n} \binom{n}{k} \cos k\theta = \left(2\cos\frac{\theta}{2}\right)^n \cos\frac{n\theta}{2}. $$
:::

::: exercise exr:moivre-chebyshev {level=3}
(a) Usa la @prop:moivre-z-plus-inverse per dimostrare che $\cos(n + 1)\theta + \cos(n - 1)\theta = 2\cos\theta\cos n\theta$.

(b) Sia $T_0(x) = 1$, $T_1(x) = x$ e $T_{n + 1}(x) = 2xT_n(x) - T_{n - 1}(x)$. Dimostra che $\cos n\theta = T_n(\cos\theta)$ per ogni $n \ge 0$.

(c) Calcola $T_4$ e confronta con l'@ex:moivre-cos4. Qual è il coefficiente direttore di $T_n$ per $n \ge 1$?
:::

::: exercise exr:moivre-cos-squares {level=3}
Sia $n \ge 3$. Dimostra
$$ \sum_{k = 0}^{n - 1} \cos^2\frac{2\pi k}{n} = \frac{n}{2}. $$
Qual è la somma per $n = 2$, e perché la dimostrazione non funziona in quel caso?
:::

::: exercise exr:moivre-viete {level=4 source=oconnor2000a}
(a) Dimostra che $\sin 5\theta = 16\sin^5\theta - 20\sin^3\theta + 5\sin\theta$.

(b) Sia $n$ dispari. Dimostra che $\sin n\theta = P(\sin\theta)$ per un opportuno polinomio $P$ di grado $n$.

(c) Viète risolse un'equazione di grado $45$ che nasce da $\sin 45\theta$. Usa $45 = 3 \cdot 3 \cdot 5$ per spiegare come un'equazione di questo tipo si possa risolvere per mezzo di equazioni di grado $3$, $3$ e $5$.
:::

## Parliamone

1. Un amico dice che $(-8)^{1/3} = -2$. Un altro amico usa la formula di De Moivre con $-8 = 8(\cos\pi + i\sin\pi)$ e ottiene $1 + \sqrt{3}\,i$. Discutete chi ha ragione e che cosa ne dice il @pit:moivre-integer-only.
2. Abbiamo definito $e^{i\theta}$ senza dimostrarlo. Discutete la differenza tra una definizione e un teorema in questo caso, e quali motivi rendono buona questa definizione.
3. Dimostra che $\cos 3\theta = 4\cos^3\theta - 3\cos\theta$ con le formule di addizione applicate a $\cos(2\theta + \theta)$. Confronta il lavoro con la dimostrazione della @prop:moivre-triple.
4. La notazione $e^{i\theta}$ va bene anche quando $\theta$ è misurato in gradi? Usa i'@rem:moivre-derivative nella tua risposta.
