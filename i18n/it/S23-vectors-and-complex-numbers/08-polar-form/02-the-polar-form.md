---
title: La forma trigonometrica
source: content/S23-vectors-and-complex-numbers/08-polar-form/02-the-polar-form.md
source_hash: "fd740ea4"
translator: agent
reviewed_by: ""
---

Sia $z = a + bi \ne 0$, sia $r = |z|$ e sia $\theta$ un argomento di $z$. Per la @def:polar-argument, $a = r\cos\theta$ e $b = r\sin\theta$. Possiamo quindi scrivere $z$ usando solo la distanza e la direzione.

::: definition def:polar-form (Forma trigonometrica)
Sia $z \ne 0$ un numero complesso con modulo $r = |z|$ e con argomento $\theta$. L'espressione
$$ z = r(\cos\theta + i\sin\theta) $$ {#eq:polar-form}
è una **forma trigonometrica** di $z$.
:::

::: lean def:polar-form
:::

I numeri $r$ e $\theta$ sono le coordinate polari del punto $z$. In una forma trigonometrica il fattore $r$ è positivo e lo stesso angolo $\theta$ compare sia nel coseno sia nel seno. Ogni $z \ne 0$ ha molte forme trigonometriche, una per ogni argomento. Quando usiamo $\theta = \arg z$, ne otteniamo una e la chiamiamo forma trigonometrica con argomento principale. Il numero $0$ non ha forma trigonometrica, perché non ha argomento.

## Da una forma all'altra

Dalla forma trigonometrica alla forma $a + bi$, calcola $a = r\cos\theta$ e $b = r\sin\theta$. Da $a + bi$ alla forma trigonometrica, calcola $r = \sqrt{a^2 + b^2}$ e un argomento dal quadrante e dall'@eq:polar-arg-formula.

::: example ex:polar-convert
Scrivi $z = -\sqrt{3} + i$ in forma trigonometrica. Il modulo è $r = \sqrt{3 + 1} = 2$. Il numero si trova nel secondo quadrante, con $a < 0$ e $b > 0$. Quindi $\arg z = \arctan(-1/\sqrt{3}) + \pi = -\pi/6 + \pi = 5\pi/6$ (@fig:polar-form-convert). Quindi
$$ -\sqrt{3} + i = 2\left(\cos\frac{5\pi}{6} + i\sin\frac{5\pi}{6}\right). $$

Nel senso inverso: $4\left(\cos\left(-\frac{2\pi}{3}\right) + i\sin\left(-\frac{2\pi}{3}\right)\right) = 4\left(-\frac{1}{2} - \frac{\sqrt{3}}{2}\,i\right) = -2 - 2\sqrt{3}\,i$.
:::

::: figure fig:polar-form-convert {fig=s23-polar-form-convert width=0.6}
Il numero $z = -\sqrt{3} + i$. Il triangolo rettangolo con cateti $\sqrt{3}$ e $1$ dà l'angolo $\pi/6$ con l'asse reale negativo, quindi $\arg z = \pi - \pi/6 = 5\pi/6$. Il modulo è $r = 2$.
:::

Per gli angoli $\pi/6$, $\pi/4$ e $\pi/3$ e i loro multipli, seni e coseni sono esatti. Per altri numeri, la calcolatrice dà valori decimali: $3 + 4i = 5(\cos\theta + i\sin\theta)$ con $\theta = \arctan(4/3) \approx 0.927$.

## Quando due forme trigonometriche sono uguali?

Due forme trigonometriche possono sembrare diverse e dare lo stesso numero. La proposizione seguente dice esattamente quando.

::: proposition prop:polar-equal (Forme trigonometriche uguali)
Siano $r > 0$ e $s > 0$. Allora $r(\cos\alpha + i\sin\alpha) = s(\cos\beta + i\sin\beta)$ esattamente quando $r = s$ e $\alpha - \beta = 2\pi k$ per un numero intero $k$.
:::

::: proof
Il modulo di $r(\cos\alpha + i\sin\alpha)$ è $\sqrt{r^2\cos^2\alpha + r^2\sin^2\alpha} = r$. Quindi numeri uguali danno $r = s$. Inoltre $\cos\alpha = \cos\beta$ e $\sin\alpha = \sin\beta$, quindi $\alpha$ e $\beta$ sono argomenti dello stesso numero. Per la Sezione 1, differiscono di $2\pi k$. Viceversa, se $r = s$ e $\alpha = \beta + 2\pi k$, i coseni e i seni sono uguali.
:::

::: lean prop:polar-equal
:::

Quindi un numero ha un solo modulo, e i suoi argomenti sono determinati a meno di multipli di $2\pi$. Per la sezione seguente non serve altro.

## Espressioni che non sono forme trigonometriche

Un'espressione con un fattore negativo, o con un segno meno davanti a $i\sin$, non è una forma trigonometrica. Per riscriverla, usa $\cos(\theta + \pi) = -\cos\theta$, $\sin(\theta + \pi) = -\sin\theta$, $\cos(-\theta) = \cos\theta$ e $\sin(-\theta) = -\sin\theta$.

::: example ex:polar-not-polar
L'espressione $-2\left(\cos\frac{\pi}{6} + i\sin\frac{\pi}{6}\right)$ ha il fattore negativo $-2$. La rotazione di $\pi$ cambia entrambi i segni, quindi l'espressione vale $2\left(\cos\frac{7\pi}{6} + i\sin\frac{7\pi}{6}\right)$. Con l'argomento principale è $2\left(\cos\left(-\frac{5\pi}{6}\right) + i\sin\left(-\frac{5\pi}{6}\right)\right)$.

L'espressione $3\left(\cos\frac{\pi}{5} - i\sin\frac{\pi}{5}\right)$ ha un segno meno. Vale $3\left(\cos\left(-\frac{\pi}{5}\right) + i\sin\left(-\frac{\pi}{5}\right)\right)$.
:::

Il secondo esempio è un coniugato. Se $z = r(\cos\theta + i\sin\theta)$, allora
$$ \overline{z} = r(\cos\theta - i\sin\theta) = r\big(\cos(-\theta) + i\sin(-\theta)\big). $$ {#eq:polar-conjugate}
La riflessione rispetto all'asse reale mantiene il modulo e cambia il segno dell'argomento, come nel Capitolo 7. Allo stesso modo $-z = r\big(\cos(\theta + \pi) + i\sin(\theta + \pi)\big)$: il numero opposto è $z$ ruotato di mezzo giro.

Per gli argomenti principali, $\arg \overline{z} = -\arg z$ per tutti i $z$ che non sono numeri reali negativi. Per un numero reale negativo $z$, $\overline{z} = z$ e $\arg \overline{z} = \pi$, non $-\pi$.

::: check chk:polar-form
1. Scrivi $1 + i$, $-3$ e $-2i$ in forma trigonometrica con l'argomento principale.
2. Scrivi $6\left(\cos\frac{\pi}{3} + i\sin\frac{\pi}{3}\right)$ nella forma $a + bi$.
3. $3\left(\cos\frac{\pi}{4} - i\sin\frac{\pi}{4}\right)$ è una forma trigonometrica? Se non lo è, riscrivila.
4. Sia $z = 2\left(\cos\frac{\pi}{5} + i\sin\frac{\pi}{5}\right)$. Scrivi le forme trigonometriche di $\overline{z}$ e $-z$.
:::
