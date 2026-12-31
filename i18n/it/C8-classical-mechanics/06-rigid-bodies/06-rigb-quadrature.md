---
title: Il tempo tra due ribaltamenti
source: content/C8-classical-mechanics/06-rigid-bodies/06-rigb-quadrature.md
source_hash: "e96d0800"
translator: agent
reviewed_by: ""
---

Due integrali di tre equazioni lasciano un'equazione con un'incognita. Quell'equazione dice quanto tempo aspetta il libro prima di ribaltarsi.

## Un'equazione per la componente intermedia

Sia $I_1 < I_2 < I_3$. Elimina $\Omega_3$ dall'@eq:rigb-integrals, poi elimina $\Omega_1$:
$$ \begin{aligned} I_1(I_3 - I_1)\Omega_1^2 &= 2EI_3 - \lvert\mathbf{M}\rvert^2 - I_2(I_3 - I_2)\Omega_2^2 , \\ I_3(I_3 - I_1)\Omega_3^2 &= \lvert\mathbf{M}\rvert^2 - 2EI_1 - I_2(I_2 - I_1)\Omega_2^2 . \end{aligned} $$ {#eq:rigb-eliminate}
Definisci $A, B \ge 0$ ponendo
$$ A^2 = \frac{2EI_3 - \lvert\mathbf{M}\rvert^2}{I_2(I_3 - I_2)} , \qquad B^2 = \frac{\lvert\mathbf{M}\rvert^2 - 2EI_1}{I_2(I_2 - I_1)} . $$ {#eq:rigb-ab}
Quindi $\Omega_1 = 0$ quando $\lvert\Omega_2\rvert = A$, e $\Omega_3 = 0$ quando $\lvert\Omega_2\rvert = B$. La seconda equazione @eq:rigb-euler-components, elevata al quadrato, diventa
$$ \Omega_2'^2 = \sigma^2(A^2 - \Omega_2^2)(B^2 - \Omega_2^2) $$ {#eq:rigb-quadrature-ode}
con il $\sigma$ dell'@eq:rigb-rate. Inoltre $A^2 - B^2$ ha il segno di $2EI_2 - \lvert\mathbf{M}\rvert^2$, poiché
$$ A^2 - B^2 = \frac{(I_3 - I_1)(2EI_2 - \lvert\mathbf{M}\rvert^2)}{I_2(I_3 - I_2)(I_2 - I_1)} . $$ {#eq:rigb-difference}

::: proposition prop:rigb-quadrature (La componente intermedia come integrale ellittico)
Sia $I_1 < I_2 < I_3$ e sia $\boldsymbol{\Omega}$ una soluzione con $A, B > 0$.

1. Se $A \ne B$, sia $a$ il minore e $b$ il maggiore dei due. Allora $\Omega_2$ oscilla tra $-a$ e $a$. È monotona tra due punti di inversione successivi, e il tempo che li separa è
$$ T_f = \int_{-a}^{a}\frac{dx}{\sigma\sqrt{(b^2 - x^2)(a^2 - x^2)}} = \frac{2}{\sigma b}\,K\!\Bigl(\frac ab\Bigr) . $$ {#eq:rigb-flip-time}
La soluzione ha periodo $2T_f$.
2. Se $A = B$, cioè $\lvert\mathbf{M}\rvert^2 = 2EI_2$, e la soluzione non è costante, allora $\Omega_2(t) = \pm A\tanh\bigl(\sigma A(t - t_0)\bigr)$. Non ha punti di inversione e impiega un tempo infinito per passare da $-A$ ad $A$.
:::

::: proof
Punto 1. Sia $A > B$, quindi $a = B$, $b = A$; l'altro caso è identico con $\Omega_1$ e $\Omega_3$ scambiati. Per l'@eq:rigb-eliminate, $\lvert\Omega_2\rvert \le a < b$, quindi $\Omega_1$ non si annulla mai e mantiene il suo segno. Poni $\Omega_2 = a\sin\alpha$ e $\Omega_3 = \pm\sqrt{I_2(I_2 - I_1)/(I_3(I_3 - I_1))}\;a\cos\alpha$. La seconda equazione @eq:rigb-eliminate dice che questo è possibile con un angolo liscio $\alpha(t)$. Scegli il segno in modo che $\alpha' > 0$ in un istante. Allora l'@eq:rigb-euler-components dà
$$ \alpha' = \sigma\sqrt{b^2 - a^2\sin^2\alpha} > 0 $$
a ogni istante. Quindi $\alpha$ cresce senza limite. La componente $\Omega_2$ inverte il suo moto quando $\alpha$ è un multiplo dispari di $\pi/2$. Tra due di questi angoli il tempo è $\int_{-\pi/2}^{\pi/2}d\alpha/\alpha' = \frac{2}{\sigma b}K(a/b)$ con $K$ come nell'@eq:nwtn-k. La sostituzione $x = a\sin\alpha$ dà l'altro integrale. Dopo che $\alpha$ è cresciuto di $2\pi$, tutte e tre le componenti tornano al loro valore iniziale.

Punto 2. Ora $\Omega_2' = \pm\sigma(A^2 - \Omega_2^2)$, e il segno è costante finché $\Omega_1\Omega_3 \ne 0$. Per l'@eq:rigb-eliminate, $\Omega_1\Omega_3 = 0$ significa $\lvert\Omega_2\rvert = A$ e $\Omega_1 = \Omega_3 = 0$, e questa è una soluzione costante. Quindi il segno non cambia mai, e le soluzioni di questa equazione con $\lvert\Omega_2\rvert < A$ sono quelle date.
:::

::: lean prop:rigb-quadrature
:::

Se $A = 0$ oppure $B = 0$, la soluzione è una rotazione stazionaria attorno al terzo o al primo asse. L'integrale ellittico che compare nel tempo è la stessa funzione del pendolo nel Capitolo 1.

## Numeri per il libro

Per ribaltamento intendiamo il moto di $\Omega_2$ da un punto di inversione al successivo, dal suo valore massimo al suo valore minimo o viceversa. Quindi $T_f$ è il tempo tra due punti di inversione successivi.

::: example ex:rigb-flip (Una partenza vicino all'asse intermedio)
Sia $I = (1, 2, 3)$ e $\boldsymbol{\Omega}(0) = (\varepsilon, 1, 0)$ con $\varepsilon > 0$. Allora $2E = \varepsilon^2 + 2$ e $\lvert\mathbf{M}\rvert^2 = \varepsilon^2 + 4$, quindi l'@eq:rigb-ab dà $A^2 = 1 + \varepsilon^2$ e $B = 1$. Poiché $\Omega_3(0) = 0$, la condizione iniziale è un punto di inversione con il valore massimo $\Omega_2 = 1$. Il punto di inversione successivo ha $\Omega_2 = -1$. Arriva dopo
$$ T_f = \frac{2\sqrt3}{\sqrt{1 + \varepsilon^2}}\,K\!\Bigl(\frac{1}{\sqrt{1 + \varepsilon^2}}\Bigr) . $$ {#eq:rigb-flip-example}
Per $\varepsilon = 10^{-1}, 10^{-2}, 10^{-3}$ ottieni $12.76$, $20.75$ e $28.73$. Una condizione iniziale dieci volte più vicina all'asse aggiunge circa $2\sqrt3\ln10 = 7.98$. Nell'unità di tempo in cui $\Omega_2(0) = 1$, un giro richiede $2\pi$. Quindi anche un errore di $10^{-3}$ produce meno di cinque giri prima che il libro si ribalti.
:::

La @fig:rigb-flip mostra le tre componenti. Per la maggior parte del tempo il libro ruota in modo quasi uniforme attorno al suo asse intermedio, e il passaggio da $1$ a $-1$ è breve.

::: figure fig:rigb-flip {fig=c8-rigb-flip width=0.9}
Le componenti di $\boldsymbol{\Omega}$ per $I = (1, 2, 3)$ e $\boldsymbol{\Omega}(0) = (10^{-3}, 1, 0)$. La componente intermedia salta tra $1$ e $-1$. I suoi punti di inversione distano $T_f = 28.73$.
:::

::: check chk:rigb-quadrature
1. Per $I = (1, 2, 3)$ e $\boldsymbol{\Omega}(0) = (1, 1, 1)$ trova $A$ e $B$. Quale componente non si annulla mai?
2. La condizione iniziale $(0, 1, \varepsilon)$ è anch'essa vicina all'asse intermedio. Quale tra $A$ e $B$ è ora il maggiore, e attorno a quale asse ruota il corpo?
3. Perché il fatto che $T_f \to \infty$ per $\varepsilon \to 0$ non contraddice l'instabilità dell'asse intermedio?
:::
