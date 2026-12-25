---
title: La regola di L'Hôpital
source: content/N1-calculus/08-mean-value/06-mvt-lhopital.md
source_hash: "d5514cd6"
translator: agent
reviewed_by: ""
---

Il Capitolo 5 ha calcolato limiti come $\lim_{x \to 0} \big(\sqrt{1 + x} - 1\big)/x = \tfrac12$ per via algebrica: moltiplicando per $\sqrt{1 + x} + 1$. Quando sia il numeratore sia il denominatore tendono a 0, il limite dipende da quanto rapidamente ciò avviene, e le derivate misurano questa velocità. Vicino a 0 il numeratore è circa $\tfrac12 x$ e il denominatore è $x$, quindi il rapporto è circa $\tfrac12$. Il teorema di Cauchy rende rigoroso questo ragionamento.

::: theorem thm:lhopital (Regola di L'Hôpital)
Siano $f$ e $g$ derivabili su $(a, b)$, con $g'(x) \ne 0$ per ogni $x \in (a, b)$. Supponi che $f(x) \to 0$ e $g(x) \to 0$ per $x \to a^+$, e che
$$ \frac{f'(x)}{g'(x)} \to L \quad \text{per }  x \to a^+ . $$
Allora $g(x) \ne 0$ per $x \in (a, b)$, e $f(x)/g(x) \to L$ per $x \to a^+$. Lo stesso vale per $x \to b^-$, per limiti bilateri in un punto interno e per $L = \infty$ o $L = -\infty$.
:::

::: proof
Poniamo $f(a) = g(a) = 0$. Allora $f$ e $g$ sono continue su $[a, x]$ per ogni $x \in (a, b)$, e derivabili su $(a, x)$, dove $g' \ne 0$. Per il @thm:cauchy-mean-value, $g(x) = g(x) - g(a) \ne 0$, ed esiste un $c_x \in (a, x)$ tale che
$$ \frac{f(x)}{g(x)} = \frac{f(x) - f(a)}{g(x) - g(a)} = \frac{f'(c_x)}{g'(c_x)} . $$
Sia $\varepsilon > 0$ e prendiamo $\delta > 0$ con $|f'(t)/g'(t) - L| < \varepsilon$ per $a < t < a + \delta$. Per $a < x < a + \delta$ il punto $c_x$ appartiene a $(a, a + \delta)$, quindi $|f(x)/g(x) - L| < \varepsilon$. Per $x \to b^-$ la dimostrazione è la stessa con $[x, b]$, e un limite bilatero equivale a due limiti laterali uguali (@prop:cont-two-sides). Per $L = \infty$ si sostituisce la condizione su $\varepsilon$ con $f'(t)/g'(t) > M$.
:::

::: lean thm:lhopital
:::

La @fig:mvt-lhopital illustra la regola per $f(x) = \sqrt{1 + x} - 1$ e $g(x) = x$ intorno a 0.

::: figure fig:mvt-lhopital {fig=n1-lhopital width=1}
(a) Le funzioni $f(x) = \sqrt{1 + x} - 1$ e $g(x) = x$ intorno a 0. Entrambe tendono a 0 e, vicino a 0, il grafico di $f$ è vicino alla retta $\tfrac12 x$, tratteggiata. (b) Il rapporto $f(x)/g(x)$, non definito in 0, e il rapporto delle derivate $f'(x)/g'(x) = 1/\big(2\sqrt{1 + x}\big)$, tracciato a colori. Entrambi tendono a $\tfrac12$ per $x \to 0$.
:::

::: example ex:mvt-lhopital (Limiti con la regola di L'Hôpital)
1. $\displaystyle\lim_{x \to 1} \frac{x^5 - 1}{x^3 - 1} = \lim_{x \to 1} \frac{5x^4}{3x^2} = \frac53$. La regola si applica su intervalli vicino a 1 che non contengono 0, dove $g'(x) = 3x^2 \ne 0$.
2. Per $\displaystyle\lim_{x \to 0} \frac{\sqrt{1 + x} - 1 - x/2}{x^2}$ la regola dà il rapporto $\dfrac{\frac12 (1 + x)^{-1/2} - \frac12}{2x}$, che è di nuovo della forma $0/0$. Si applica di nuovo la regola: il rapporto delle derivate è $-\tfrac14 (1 + x)^{-3/2} / 2$, che tende a $-\tfrac18$. Quindi il secondo rapporto tende a $-\tfrac18$ e, per la regola, anche il primo.
3. Con le derivate $\sin' = \cos$ e $\cos' = -\sin$ del Capitolo 16, e il limite $\sin x / x \to 1$ dello stesso capitolo, $\displaystyle\lim_{x \to 0} \frac{1 - \cos x}{x^2} = \lim_{x \to 0} \frac{\sin x}{2x} = \frac12$.
:::

Nel caso 2 la regola è stata usata due volte. Ogni passo richiede le proprie ipotesi: entrambe le funzioni tendono a 0 e la derivata del denominatore non è 0 vicino al punto. La regola funziona a ritroso: il limite dell'ultimo rapporto dà il limite di quello precedente.

La regola ha altre forme. Per $x \to \infty$, poniamo $F(t) = f(1/t)$ e $G(t) = g(1/t)$ per $t > 0$ piccolo. Per il @thm:chain-rule, $F'(t)/G'(t) = f'(1/t)/g'(1/t)$, quindi la regola in $0^+$ per $F$ e $G$ dà la regola in $\infty$ per $f$ e $g$. La regola vale anche quando $|g(x)| \to \infty$ invece di $f(x), g(x) \to 0$, con la stessa idea di dimostrazione ma con più cura; l'@exr:mvt-lhopital-infinity dimostra questa forma. Con essa e le derivate del Capitolo 16, si trova che, per ogni $r > 0$, $\ln x / x^{r} \to 0$ per $x \to \infty$.

::: pitfall pit:mvt-lhopital-hypotheses
La regola richiede la forma $0/0$ (o $\infty/\infty$). Per $\lim_{x \to 1} (x^2 + 1)/(x + 1)$ il rapporto delle derivate è $2x/1 \to 2$, ma il limite è $2/2 = 1$, per continuità. Inoltre la regola non fornisce informazioni quando $f'/g'$ non ha limite. Per $f(x) = x^2 \sin(1/x)$ e $g(x) = x$, il rapporto $f(x)/g(x) = x \sin(1/x)$ tende a 0, ma $f'(x)/g'(x) = 2x \sin(1/x) - \cos(1/x)$ non ha limite in 0 (Capitolo 16).
:::

::: check chk:mvt-lhopital
1. Calcola $\lim_{x \to 0} \big((1 + x)^{1/3} - 1\big)/x$.
2. Calcola $\lim_{x \to 2} (x^4 - 16)/(x^3 - 8)$.
3. Calcola $\lim_{x \to 0} \big((1 + x)^{1/2} - 1 - x/2 + x^2/8\big)/x^3$ applicando la regola tre volte.
:::
