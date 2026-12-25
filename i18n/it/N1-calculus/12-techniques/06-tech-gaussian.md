---
title: L'integrale di Gauss
source: content/N1-calculus/12-techniques/06-tech-gaussian.md
source_hash: "e9274da9"
translator: agent
reviewed_by: ""
---

La funzione $y = e^{-x^2}$, con il grafico a campana, non ha una primitiva espressa con una formula, come dice la @sec:tech-table. Eppure l'area totale sotto il grafico ha una forma chiusa: è $\sqrt \pi$. La @fig:tech-gaussian mostra l'area. Diamo una dimostrazione con una sola variabile, derivando un integrale rispetto a un parametro $t$.

::: figure fig:tech-gaussian {fig=n1-gaussian width=0.9}
La curva a campana $y = e^{-x^2}$ su $[-3, 3]$, con la regione sottostante colorata. L'area totale è $\sqrt \pi \approx 1.77245$. La parte su $[-3, 3]$ vale circa $1.77241$, quindi le due code oltre $\pm 3$ insieme valgono meno di $10^{-4}$. La curva tratteggiata $e^{-x}$ sta sopra la curva a campana per $x \ge 1$ e limita la coda destra.
:::

L'integrale converge. Su $[0, 1]$ la funzione è continua, e su $[1, \infty)$ è al massimo $e^{-x}$, come nella parte 1 dell'@ex:tech-comparisons. Quindi $\int_0^\infty e^{-x^2} \, dx$ converge e, poiché $e^{-x^2}$ è pari, converge anche $\int_{-\infty}^{0}$, con lo stesso valore.

## Derivazione sotto il segno di integrale

Sia $h(t, x)$ una funzione di due variabili reali. Per $x$ fisso, indichiamo con $\dot h(t, x)$ e $\ddot h(t, x)$ la derivata prima e la derivata seconda della funzione $t \mapsto h(t, x)$.

::: lemma lem:tech-differentiate-under (Derivazione sotto il segno di integrale)
Sia $J$ un intervallo aperto e sia $h : J \times [a, b] \to \mathbb{R}$. Supponi che

1. per ogni $x \in [a, b]$, la funzione $t \mapsto h(t, x)$ sia due volte derivabile su $J$;
2. per ogni $t \in J$, le funzioni $x \mapsto h(t, x)$ e $x \mapsto \dot h(t, x)$ siano continue su $[a, b]$;
3. esista una costante $M$ con $\lvert \ddot h(t, x) \rvert \le M$ per ogni $t \in J$ e $x \in [a, b]$.

Allora $H(t) = \int_a^b h(t, x) \, dx$ è derivabile su $J$, con $H'(t) = \int_a^b \dot h(t, x) \, dx$.
:::

::: proof
Fissiamo $t \in J$ e $x \in [a, b]$, e sia $s \ne 0$ con $t + s \in J$. Sia $g(\tau) = h(\tau, x)$. Per il teorema di Lagrange (@thm:mean-value) esiste un $\tau$ compreso tra $t$ e $t + s$ tale che $g(t + s) - g(t) = s \, g'(\tau)$. La derivata $g'$ ha derivata $g''$ con $\lvert g'' \rvert \le M$, quindi $\lvert g'(\tau) - g'(t) \rvert \le M \lvert \tau - t \rvert \le M \lvert s \rvert$ per la @prop:mvt-lipschitz. Dunque
$$ \big\lvert h(t + s, x) - h(t, x) - s \, \dot h(t, x) \big\rvert = \lvert s \rvert \, \lvert g'(\tau) - g'(t) \rvert \le M s^2 . $$
Ciò vale per ogni $x \in [a, b]$. Le tre funzioni di $x$ sono continue, quindi sono integrabili, e la proprietà del confronto del @thm:integral-properties dà
$$ \Big\lvert H(t + s) - H(t) - s \int_a^b \dot h(t, x) \, dx \Big\rvert \le M s^2 (b - a) . $$
Dividiamo per $\lvert s \rvert$. Il rapporto incrementale $\frac{H(t + s) - H(t)}{s}$ differisce da $\int_a^b \dot h(t, x) \, dx$ al massimo di $M \lvert s \rvert (b - a)$, che tende a 0 per $s \to 0$.
:::

::: lean lem:tech-differentiate-under
:::

## Il valore dell'integrale

::: theorem thm:gaussian-integral (L'integrale di Gauss)
$$ \int_{-\infty}^{\infty} e^{-x^2} \, dx = \sqrt \pi . $$ {#eq:tech-gaussian}
:::

::: proof
Per $t$ reale poniamo
$$ G(t) = \Big( \int_0^t e^{-x^2} \, dx \Big)^2 , \qquad H(t) = \int_0^1 \frac{e^{-t^2 (1 + x^2)}}{1 + x^2} \, dx . $$
Mostriamo che $G + H$ è costante, e poi facciamo tendere $t$ all'infinito.

Per la prima forma del teorema fondamentale (@thm:ftc-first) e per la regola della catena, $G'(t) = 2 e^{-t^2} \int_0^t e^{-x^2} \, dx$.

Per $H$, poniamo $h(t, x) = e^{-t^2 (1 + x^2)}/(1 + x^2)$. Per il @thm:exp-derivative e la regola della catena,
$$ \dot h(t, x) = -2t \, e^{-t^2 (1 + x^2)} , \qquad \ddot h(t, x) = \big( 4t^2 (1 + x^2) - 2 \big) e^{-t^2 (1 + x^2)} . $$
Su $J = (-T, T)$ e per $x \in [0, 1]$ si ha $\lvert \ddot h \rvert \le 8T^2 + 2$, poiché il fattore esponenziale è al massimo 1. Le altre ipotesi del @lem:tech-differentiate-under sono soddisfatte, perché $h$ e $\dot h$ sono costruite a partire da funzioni continue. Poiché $T$ è arbitrario, il lemma dà per ogni $t$ reale
$$ H'(t) = -2t \int_0^1 e^{-t^2} e^{-t^2 x^2} \, dx = -2 e^{-t^2} \int_0^1 t \, e^{-(tx)^2} \, dx = -2 e^{-t^2} \int_0^t e^{-u^2} \, du . $$
L'ultimo passo è la sostituzione $u = tx$ (@cor:ftc-linear-substitution) per $t \ne 0$, ed entrambi i membri sono 0 per $t = 0$. Quindi $G'(t) + H'(t) = 0$ per ogni $t$, e $G + H$ è costante per la @prop:zero-derivative-constant. Per $t = 0$ si ottiene
$$ G(t) + H(t) = G(0) + H(0) = 0 + \int_0^1 \frac{dx}{1 + x^2} = \arctan 1 = \frac\pi4 , $$
con $\arctan 1 = \pi/4$ dal Capitolo 16.

Ora facciamo tendere $t$ all'infinito. Poiché $e^{-t^2 (1 + x^2)} \le e^{-t^2}$, si ha $0 \le H(t) \le e^{-t^2} \cdot \frac\pi4$, che tende a 0. Quindi $G(t) \to \frac\pi4$. L'integrale $\int_0^t e^{-x^2} \, dx$ è positivo per $t > 0$ e vale $\sqrt{G(t)}$, che tende a $\frac{\sqrt \pi}{2}$ per continuità della radice quadrata. Quindi $\int_0^\infty e^{-x^2} \, dx = \frac{\sqrt \pi}{2}$. Per simmetria l'integrale su $(-\infty, 0]$ ha lo stesso valore, e la somma è $\sqrt \pi$.
:::

Il volume di analisi in più variabili dà la dimostrazione abituale con le coordinate polari, dove $\big( \int e^{-x^2} \, dx \big)^2$ diventa l'integrale di $e^{-(x^2 + y^2)}$ sul piano.

::: example ex:tech-normal-density (La densità normale)
La densità della distribuzione normale standard è $\varphi(x) = \frac{1}{\sqrt{2\pi}} e^{-x^2/2}$. Per $b > 0$, la sostituzione $x = \sqrt 2 \, u$ (@cor:ftc-linear-substitution) dà $\int_0^b e^{-x^2/2} \, dx = \sqrt 2 \int_0^{b/\sqrt 2} e^{-u^2} \, du$. Per $b \to \infty$, questa tende a $\sqrt 2 \cdot \frac{\sqrt \pi}{2}$. Quindi $\int_{-\infty}^{\infty} e^{-x^2/2} \, dx = \sqrt{2\pi}$, e $\int_{-\infty}^{\infty} \varphi = 1$. La probabilità totale è 1, come deve essere. Il volume di probabilità parte da qui.
:::

::: example ex:tech-gaussian-numbers (Quanto è grande la coda?)
La coda oltre 3 è piccola. Per $x \ge 3$ si ha $x^2 \ge 3x$, quindi per la @prop:improper-comparison
$$ \int_3^\infty e^{-x^2} \, dx \le \int_3^\infty e^{-3x} \, dx = \frac{e^{-9}}{3} \approx 4.1 \times 10^{-5} . $$
Quindi $\int_{-3}^{3} e^{-x^2} \, dx$ differisce da $\sqrt \pi$ per meno di $8.3 \times 10^{-5}$. La differenza effettiva è circa $3.9 \times 10^{-5}$.
:::

::: check chk:tech-gaussian
1. Calcola $\int_{-\infty}^{\infty} e^{-4x^2} \, dx$.
2. Calcola $\int_0^\infty x e^{-x^2} \, dx$ con una primitiva. Perché questo integrale è più facile dell'@eq:tech-gaussian?
3. Nella dimostrazione del @thm:gaussian-integral, dove si usa che $t$ può essere negativo, e la dimostrazione potrebbe farne a meno?
:::
