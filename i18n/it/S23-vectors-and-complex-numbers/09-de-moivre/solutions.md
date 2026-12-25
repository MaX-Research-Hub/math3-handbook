---
title: Soluzioni
source: content/S23-vectors-and-complex-numbers/09-de-moivre/solutions.md
source_hash: "9dc1c06d"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:moivre-powers
1. $\cos\frac{6\pi}{12} + i\sin\frac{6\pi}{12} = \cos\frac{\pi}{2} + i\sin\frac{\pi}{2} = i$.
2. $1 - i = \sqrt{2}\left(\cos\left(-\frac{\pi}{4}\right) + i\sin\left(-\frac{\pi}{4}\right)\right)$, quindi $(1 - i)^8 = 16(\cos(-2\pi) + i\sin(-2\pi)) = 16$.
3. $2^{-5}(\cos(-\pi) + i\sin(-\pi)) = -\frac{1}{32}$.
4. No. $-1 + i = \sqrt{2}\left(\cos\frac{3\pi}{4} + i\sin\frac{3\pi}{4}\right)$, quindi la potenza ha modulo $32$ e argomento $\frac{30\pi}{4} = \frac{15\pi}{2}$, che punta nella direzione di $-\frac{\pi}{2}$. Quindi $(-1 + i)^{10} = -32i$.
:::

::: answer chk:moivre-multiple
1. $\cos 3\theta = 4 \cdot \frac{1}{27} - 3 \cdot \frac{1}{3} = -\frac{23}{27}$.
2. $3 \cdot \frac{1}{2} - 4 \cdot \frac{1}{8} = 1$, e $\sin\frac{\pi}{2} = 1$.
3. $(z - z^{-1})^3 = (z^3 - z^{-3}) - 3(z - z^{-1})$. Per la @prop:moivre-z-plus-inverse il primo membro è $(2i\sin\theta)^3 = -8i\sin^3\theta$, e il secondo è $2i\sin 3\theta - 6i\sin\theta$. Dividi per $-8i$.
:::

::: answer chk:moivre-sums
1. La somma è $\frac{i^8 - 1}{i - 1} = 0$. Inoltre, $1 + i + i^2 + i^3 = 0$, e i quattro termini successivi si ripetono uguali.
2. Con $n = 5$, $1 + \cos 72^\circ + \cos 144^\circ + \cos 216^\circ + \cos 288^\circ = 0$. Poiché $\cos 216^\circ = \cos 144^\circ$ e $\cos 288^\circ = \cos 72^\circ$, la somma è $1 + 2(\cos 72^\circ + \cos 144^\circ) = 0$.
3. Per $\theta = 2\pi$ si ha $z = 1$ e $\sin(\theta/2) = 0$, quindi la formula divide per $0$. Ogni termine $\cos 2\pi k$ vale $1$ e ogni $\sin 2\pi k$ vale $0$, quindi le somme sono $n$ e $0$.
:::

::: answer chk:moivre-exp
1. $-3i = 3e^{-i\pi/2}$ e $1 - \sqrt{3}\,i = 2e^{-i\pi/3}$.
2. $e^{8i\pi/12} = e^{2\pi i/3} = -\frac{1}{2} + \frac{\sqrt{3}}{2}\,i$.
3. $i = e^{i\pi/2}$, quindi per la regola 4 della @prop:moivre-exp-rules, $3\theta = \frac{\pi}{2} + 2\pi k$. Quindi $\theta = \frac{\pi}{6} + \frac{2\pi k}{3}$ per ogni intero $k$.
:::

## Esercizi

::: solution exr:moivre-powers-basic
(a) $\cos\frac{\pi}{2} + i\sin\frac{\pi}{2} = i$. (b) $1 + \sqrt{3}\,i = 2\left(\cos\frac{\pi}{3} + i\sin\frac{\pi}{3}\right)$, quindi la potenza è $64(\cos 2\pi + i\sin 2\pi) = 64$. (c) $-2 + 2i = 2\sqrt{2}\left(\cos\frac{3\pi}{4} + i\sin\frac{3\pi}{4}\right)$, quindi la potenza è $64(\cos 3\pi + i\sin 3\pi) = -64$.
:::

::: solution exr:moivre-negative-powers
(a) $1 + i = \sqrt{2}\left(\cos\frac{\pi}{4} + i\sin\frac{\pi}{4}\right)$, quindi $(1 + i)^{-6} = \frac{1}{8}\left(\cos\left(-\frac{3\pi}{2}\right) + i\sin\left(-\frac{3\pi}{2}\right)\right) = \frac{1}{8}\,i$. Verifica: $(1 + i)^6 = (2i)^3 = -8i$, e $\frac{1}{-8i} = \frac{i}{8}$. (b) $\cos\left(-\frac{\pi}{3}\right) + i\sin\left(-\frac{\pi}{3}\right) = \frac{1}{2} - \frac{\sqrt{3}}{2}\,i$.
:::

::: solution exr:moivre-exp-convert
(a) $5e^{0i}$. (b) $4e^{i\pi}$. (c) $3e^{i\pi/2}$. (d) $2e^{-i\pi/6}$. (e) $2\left(\frac{1}{2} - \frac{\sqrt{3}}{2}\,i\right) = 1 - \sqrt{3}\,i$. (f) $\sqrt{2}\left(-\frac{\sqrt{2}}{2} + \frac{\sqrt{2}}{2}\,i\right) = -1 + i$.
:::

::: solution exr:moivre-exp-compute
(a) $6e^{i\pi/3} = 3 + 3\sqrt{3}\,i$. (b) $4e^{i\pi/3} = 2 + 2\sqrt{3}\,i$. (c) $8e^{i\pi/2} = 8i$.
:::

::: solution exr:moivre-sin3-check
Per $\theta = \pi/3$: $\cos\pi = -1$ e $4 \cdot \frac{1}{8} - 3 \cdot \frac{1}{2} = -1$; $\sin\pi = 0$ e $3 \cdot \frac{\sqrt{3}}{2} - 4 \cdot \frac{3\sqrt{3}}{8} = 0$. Per $\theta = \pi/2$: $\cos\frac{3\pi}{2} = 0 = 4 \cdot 0 - 3 \cdot 0$, e $\sin\frac{3\pi}{2} = -1 = 3 - 4$.
:::

::: solution exr:moivre-real-power
(a) $(1 + \sqrt{3}\,i)^n = 2^n\left(\cos\frac{n\pi}{3} + i\sin\frac{n\pi}{3}\right)$. È reale quando $\sin\frac{n\pi}{3} = 0$, cioè quando $n$ è un multiplo di $3$. È anche positivo quando $\cos\frac{n\pi}{3} = 1$, cioè quando $n$ è un multiplo di $6$. (b) $(1 + i)^n = 2^{n/2}\left(\cos\frac{n\pi}{4} + i\sin\frac{n\pi}{4}\right)$. Serve $\cos\frac{n\pi}{4} = 0$, quindi $\frac{n\pi}{4} = \frac{\pi}{2} + m\pi$ e $n = 2 + 4m$. Quindi $n = 2, 6, 10, \dots$
:::

::: solution exr:moivre-cos5
La parte reale di $(c + is)^5$ è $c^5 - 10c^3 s^2 + 5cs^4$. Con $s^2 = 1 - c^2$ questa diventa $c^5 - 10c^3(1 - c^2) + 5c(1 - c^2)^2 = 16c^5 - 20c^3 + 5c$.
:::

::: solution exr:moivre-tan3
Dalla dimostrazione della @prop:moivre-triple, $\cos 3\theta = c^3 - 3cs^2$ e $\sin 3\theta = 3c^2 s - s^3$. Dividi numeratore e denominatore di $\sin 3\theta/\cos 3\theta$ per $c^3$:
$$ \tan 3\theta = \frac{3t - t^3}{1 - 3t^2}. $$
Per $t = \frac{1}{2}$: $\tan 3\theta = \frac{3/2 - 1/8}{1 - 3/4} = \frac{11}{2}$.
:::

::: solution exr:moivre-sin-power
Sia $z = \cos\theta + i\sin\theta$. (a) $(z - z^{-1})^4 = (z^4 + z^{-4}) - 4(z^2 + z^{-2}) + 6$. Il primo membro è $(2i\sin\theta)^4 = 16\sin^4\theta$, e il secondo è $2\cos 4\theta - 8\cos 2\theta + 6$. Dividi per $16$. (b) $(z + z^{-1})^5 = (z^5 + z^{-5}) + 5(z^3 + z^{-3}) + 10(z + z^{-1})$, quindi $32\cos^5\theta = 2\cos 5\theta + 10\cos 3\theta + 20\cos\theta$. Dividi per $32$.
:::

::: solution exr:moivre-sum-check
(a) Direttamente: $0 + \frac{\sqrt{2}}{2} + 1 + \frac{\sqrt{2}}{2} = 1 + \sqrt{2}$. Con $n = 4$ e $\theta = \pi/4$ il teorema dà $\frac{\sin(\pi/2)}{\sin(\pi/8)}\sin\frac{3\pi}{8} = \frac{\cos(\pi/8)}{\sin(\pi/8)}$. Cioè $\cot\frac{\pi}{8} = 1 + \sqrt{2}$, poiché $\tan\frac{\pi}{8} = \sqrt{2} - 1$. (b) Qui $\frac{\pi}{6} = \frac{2\pi}{12}$, quindi la somma è $0$ per il @cor:moivre-full-turn con $n = 12$.
:::

::: solution exr:moivre-cos-pi5
Per il @cor:moivre-full-turn, $1 + \cos\frac{2\pi}{5} + \cos\frac{4\pi}{5} + \cos\frac{6\pi}{5} + \cos\frac{8\pi}{5} = 0$. Gli ultimi due termini sono uguali ai due centrali, quindi $1 + 2\cos\frac{2\pi}{5} + 2\cos\frac{4\pi}{5} = 0$. Poiché $\cos\frac{4\pi}{5} = -\cos\frac{\pi}{5}$, si ottiene $\cos\frac{\pi}{5} - \cos\frac{2\pi}{5} = \frac{1}{2}$.
:::

::: solution exr:moivre-exp-equal
(a) $2\theta = \frac{\pi}{3} + 2\pi k$, quindi $\theta = \frac{\pi}{6} + \pi k$. In $(-\pi, \pi]$: $\theta = \frac{\pi}{6}$ e $\theta = -\frac{5\pi}{6}$. (b) $-1 = e^{i\pi}$, quindi $4\theta = \pi + 2\pi k$ e $\theta = \frac{\pi}{4} + \frac{\pi k}{2}$. In $[0, 2\pi)$: $\frac{\pi}{4}$, $\frac{3\pi}{4}$, $\frac{5\pi}{4}$ e $\frac{7\pi}{4}$.
:::

::: hint exr:moivre-odd-cos-sum
Usa il @cor:moivre-full-turn con $n = 7$, e $\cos(\pi - x) = -\cos x$.
:::

::: solution exr:moivre-odd-cos-sum
Per il @cor:moivre-full-turn con $n = 7$, $\sum_{k = 0}^{6} \cos\frac{2\pi k}{7} = 0$. Poiché $\cos\frac{2\pi(7 - k)}{7} = \cos\frac{2\pi k}{7}$, questo dà $1 + 2\left(\cos\frac{2\pi}{7} + \cos\frac{4\pi}{7} + \cos\frac{6\pi}{7}\right) = 0$. Poiché $\cos(\pi - x) = -\cos x$, i tre coseni sono $-\cos\frac{5\pi}{7}$, $-\cos\frac{3\pi}{7}$ e $-\cos\frac{\pi}{7}$. Quindi $\cos\frac{\pi}{7} + \cos\frac{3\pi}{7} + \cos\frac{5\pi}{7} = \frac{1}{2}$.
:::

::: hint exr:moivre-cos36
Scrivi $\cos\frac{2\pi}{5} = 2c^2 - 1$.
:::

::: solution exr:moivre-cos36
Per l'@exr:moivre-cos-pi5, $c - (2c^2 - 1) = \frac{1}{2}$, quindi $4c^2 - 2c - 1 = 0$. Le radici sono $c = \frac{1 \pm \sqrt{5}}{4}$. Poiché $\frac{\pi}{5}$ è compreso tra $0$ e $\frac{\pi}{2}$, si ha $c > 0$, quindi $c = \frac{1 + \sqrt{5}}{4}$.
:::

::: hint exr:moivre-binomial-sum
Poni $z = e^{i\theta}$ e sviluppa $(1 + z)^n$. Scrivi $1 + z = e^{i\theta/2}\left(e^{-i\theta/2} + e^{i\theta/2}\right)$.
:::

::: solution exr:moivre-binomial-sum
Sia $z = e^{i\theta}$. Per il teorema del binomio e il @thm:moivre-formula, la parte reale di $(1 + z)^n = \sum_{k = 0}^{n} \binom{n}{k} z^k$ è il primo membro. Per l'@eq:moivre-cos-sin-exp, $1 + z = e^{i\theta/2}\left(e^{-i\theta/2} + e^{i\theta/2}\right) = 2\cos\frac{\theta}{2}\, e^{i\theta/2}$. Quindi $(1 + z)^n = \left(2\cos\frac{\theta}{2}\right)^n e^{in\theta/2}$, e la sua parte reale è il secondo membro.
:::

::: hint exr:moivre-chebyshev
Per la (a), moltiplica $z + z^{-1}$ per $z^n + z^{-n}$. Per la (b), usa l'induzione, con i due casi $n$ e $n - 1$ nel passo.
:::

::: solution exr:moivre-chebyshev
(a) Sia $z = \cos\theta + i\sin\theta$. Allora $(z + z^{-1})(z^n + z^{-n}) = (z^{n + 1} + z^{-(n + 1)}) + (z^{n - 1} + z^{-(n - 1)})$. Per la @prop:moivre-z-plus-inverse questo dice $2\cos\theta \cdot 2\cos n\theta = 2\cos(n + 1)\theta + 2\cos(n - 1)\theta$.

(b) La formula vale per $n = 0$ e $n = 1$. Supponila valida per $n - 1$ e $n$, e sia $x = \cos\theta$. Per la (a), $\cos(n + 1)\theta = 2x\cos n\theta - \cos(n - 1)\theta = 2xT_n(x) - T_{n - 1}(x) = T_{n + 1}(x)$.

(c) $T_2 = 2x^2 - 1$, $T_3 = 4x^3 - 3x$ e $T_4 = 2x(4x^3 - 3x) - (2x^2 - 1) = 8x^4 - 8x^2 + 1$, come nell'@ex:moivre-cos4. Il termine $2xT_n$ raddoppia il coefficiente direttore, e $T_{n - 1}$ ha grado inferiore. Quindi il coefficiente direttore di $T_n$ è $2^{n - 1}$. Sono i polinomi di Čebyšëv.
:::

::: hint exr:moivre-cos-squares
Usa $\cos^2 x = \frac{1}{2}(1 + \cos 2x)$, e poi il @thm:moivre-cos-sum con $\theta = 4\pi/n$.
:::

::: solution exr:moivre-cos-squares
Poiché $\cos^2 x = \frac{1}{2}(1 + \cos 2x)$, la somma è $\frac{n}{2} + \frac{1}{2}\sum_{k = 0}^{n - 1} \cos\frac{4\pi k}{n}$. Sia $\theta = \frac{4\pi}{n}$. Per $n \ge 3$, $0 < \theta < 2\pi$, quindi $\theta$ non è un multiplo di $2\pi$. Inoltre $\sin\frac{n\theta}{2} = \sin 2\pi = 0$. Quindi per il @thm:moivre-cos-sum l'ultima somma è $0$, e il totale è $\frac{n}{2}$. Per $n = 2$ la somma è $\cos^2 0 + \cos^2\pi = 2$, non $1$: qui $\theta = 2\pi$, e il teorema non si applica.
:::

::: hint exr:moivre-viete
(a) Prendi la parte immaginaria di $(c + is)^5$ e usa $c^2 = 1 - s^2$. (b) Nella parte immaginaria di $(c + is)^n$ ogni termine ha una potenza dispari di $s$, quindi la potenza di $c$ è pari. Trova il coefficiente di $s^n$ con $\sum_{k \text{ dispari}} \binom{n}{k} = 2^{n - 1}$. (c) Scrivi $\sin 45\theta$ come polinomio in $\sin 9\theta$, $\sin 9\theta$ come polinomio in $\sin 3\theta$, e $\sin 3\theta$ come polinomio in $\sin\theta$.
:::
