---
title: Sostituzione
source: content/N1-calculus/11-fundamental-theorem-calculus/05-ftc-substitution.md
source_hash: "a8320888"
translator: agent
reviewed_by: ""
---

La regola della catena fornisce la seconda regola di calcolo. A scuola è la regola «poni $u = g(x)$ e $du = g'(x) \, dx$». Ecco il teorema che sta dietro.

::: theorem thm:substitution (Sostituzione)
Sia $g$ derivabile su $[a, b]$ con derivata continua $g'$. Sia $f$ continua su un intervallo $J$ che contiene $g([a, b])$. Allora
$$ \int_a^b f\big( g(x) \big) \, g'(x) \, dx = \int_{g(a)}^{g(b)} f(u) \, du . $$ {#eq:ftc-substitution}
:::

::: proof
La funzione $g$ è continua su $[a, b]$, quindi per il teorema di Weierstrass (@thm:extreme-value) e il teorema dei valori intermedi (@thm:intermediate-value) la sua immagine $g([a, b])$ è un intervallo chiuso $[p, q]$ contenuto in $J$. Se $p = q$, allora $g$ è costante, $g' = 0$, ed entrambi i membri dell'@eq:ftc-substitution sono 0. Sia $p < q$.

Estendiamo $f$ e $g$ a $\mathbb{R}$, così che la regola della catena del @thm:chain-rule, che è enunciata su intervalli aperti, sia applicabile. Poniamo $\tilde f(u) = f(p)$ per $u < p$, $\tilde f(u) = f(u)$ per $p \le u \le q$, e $\tilde f(u) = f(q)$ per $u > q$. Questa funzione è continua su $\mathbb{R}$. Poniamo $\tilde g(x) = g(a) + g'(a)(x - a)$ per $x < a$, $\tilde g(x) = g(x)$ su $[a, b]$, e $\tilde g(x) = g(b) + g'(b)(x - b)$ per $x > b$. Le derivate unilaterali in $a$ e $b$ coincidono da entrambe le parti, quindi $\tilde g$ è derivabile su $\mathbb{R}$.

Sia $F(u) = \int_{p}^{u} \tilde f$ per $u \in \mathbb{R}$, con la convenzione sull'orientamento (@eq:ri-additivity-any-order). Per il @cor:ftc-continuous su ogni intervallo $[-r, r]$, $F$ è derivabile su $\mathbb{R}$ con $F' = \tilde f$. La regola della catena dà, per ogni $x$ in $[a, b]$,
$$ (F \circ \tilde g)'(x) = \tilde f\big( \tilde g(x) \big) \, \tilde g'(x) = f\big( g(x) \big) \, g'(x) , $$
con le derivate unilaterali in $a$ e $b$. Il secondo membro è continuo su $[a, b]$, quindi è integrabile. La seconda forma (@thm:ftc-second) dà
$$ \int_a^b f\big( g(x) \big) \, g'(x) \, dx = F\big( g(b) \big) - F\big( g(a) \big) = \int_{g(a)}^{g(b)} f(u) \, du , $$
dove il passo finale è l'additività nella forma dell'@eq:ri-additivity-any-order.
:::

::: lean thm:substitution
:::

Il teorema non richiede che $g$ sia crescente, e nemmeno iniettiva. Se $g$ sale e poi torna indietro, la parte che $g$ copre due volte dà due contributi di segno opposto, che si annullano. È ammesso anche $g(b) < g(a)$, con la convenzione sull'orientamento.

## Il disegno della sostituzione

La @fig:ftc-substitution-stretch mostra la regola per una $g$ crescente. La funzione $u = g(x)$ dilata l'intervallo $[a, b]$ su $[g(a), g(b)]$. Un pezzetto di ampiezza $\Delta x$ vicino a $x$ diventa un pezzetto di ampiezza circa $g'(x) \Delta x$ vicino a $g(x)$. Quindi un rettangolo di altezza $f(g(x))$ sul pezzetto immagine ha approssimativamente la stessa area di un rettangolo di altezza $f(g(x)) g'(x)$ sul pezzetto originale. Il fattore $g'(x)$ compensa la dilatazione.

::: figure fig:ftc-substitution-stretch {fig=n1-substitution-stretch width=1}
La sostituzione $u = g(x) = x^2/2$ su $[0, 2]$, con $f(u) = 1 + 0.6u - 0.2u^2$. (a) La regione sotto $f(g(x)) \, g'(x)$ su $[0, 2]$. (b) La regione sotto $f$ su $[g(0), g(2)] = [0, 2]$. I punti $x_k = k/4$ sono equidistanti in (a), e le loro immagini $u_k = x_k^2/2$ in (b) si addensano vicino a 0 e si diradano vicino a 2. Entrambe le regioni hanno area $8/3$.
:::

## Usare la regola da sinistra a destra

Nel primo uso, riconosci il primo membro dell'@eq:ftc-substitution: una funzione di $g(x)$ moltiplicata per la derivata $g'(x)$.

::: example ex:ftc-substitution-forward (Riconoscere $g$ e la sua derivata)
1. In $\int_0^1 x (1 + x^2)^3 \, dx$, poni $g(x) = 1 + x^2$, con $g'(x) = 2x$, e $f(u) = u^3/2$. Allora
$$ \int_0^1 x (1 + x^2)^3 \, dx = \int_1^2 \frac{u^3}{2} \, du = \Big[ \frac{u^4}{8} \Big]_1^2 = \frac{16 - 1}{8} = \frac{15}{8} . $$
2. In $\int_0^2 x \sqrt{1 + x^2} \, dx$, la stessa $g$ e $f(u) = \sqrt{u}/2$ danno
$$ \int_1^5 \frac{\sqrt{u}}{2} \, du = \Big[ \frac{u^{3/2}}{3} \Big]_1^5 = \frac{5 \sqrt5 - 1}{3} \approx 3.393 . $$
:::

La notazione scolastica $du = g'(x) \, dx$ è un ausilio mnemonico per il fattore $g'(x)$. Non dimenticare di cambiare gli estremi di integrazione: $x = a$ diventa $u = g(a)$.

::: corollary cor:ftc-linear-substitution (Sostituzioni lineari)
Sia $f$ continua su un intervallo che contiene i punti $c a + d$ e $c b + d$ e tutti i punti compresi tra essi, e sia $c \ne 0$. Allora
$$ \int_a^b f(c x + d) \, dx = \frac1c \int_{ca + d}^{cb + d} f(u) \, du . $$
In particolare $\int_a^b f(x + d) \, dx = \int_{a + d}^{b + d} f(u) \, du$ (una traslazione) e $\int_a^b f(c x) \, dx = \frac1c \int_{ca}^{cb} f(u) \, du$ (una dilatazione).
:::

::: proof
Applichiamo il @thm:substitution a $g(x) = c x + d$, che ha $g'(x) = c$, e alla funzione $f/c$.
:::

## Usare la regola da destra a sinistra

Nel secondo uso, parti da $\int_\alpha^\beta f(u) \, du$ e poni $u = g(x)$ per una funzione $g$ che scegli tu. Ti servono $a$ e $b$ tali che $g(a) = \alpha$ e $g(b) = \beta$, e poi l'@eq:ftc-substitution letta da destra a sinistra dà $\int_a^b f(g(x)) g'(x) \, dx$.

::: example ex:ftc-substitution-backward (Una sostituzione che elimina una radice)
Per calcolare $\int_0^3 \frac{u}{\sqrt{1 + u}} \, du$, poni $u = g(x) = x^2 - 1$ su $[1, 2]$. Allora $g(1) = 0$, $g(2) = 3$, $g'(x) = 2x$ e $\sqrt{1 + g(x)} = x$ per $x \ge 1$. Quindi
$$ \int_0^3 \frac{u}{\sqrt{1 + u}} \, du = \int_1^2 \frac{x^2 - 1}{x} \, 2x \, dx = \int_1^2 (2x^2 - 2) \, dx = \Big[ \frac{2x^3}{3} - 2x \Big]_1^2 = \frac{8}{3} . $$
:::

::: pitfall pit:ftc-substitution-domain
La sostituzione deve essere derivabile su tutto l'intervallo $[a, b]$. L'integrale $\int_{-1}^1 \frac{dx}{1 + x^2}$ è positivo, poiché l'integranda è positiva. Ponendo $x = 1/u$, formalmente si ha $dx = -du/u^2$ e $\frac{1}{1 + x^2} = \frac{u^2}{u^2 + 1}$. I nuovi estremi sono $u = -1$ e $u = 1$, e il calcolo dà
$$ \int_{-1}^{1} \frac{u^2}{1 + u^2} \cdot \Big( -\frac{1}{u^2} \Big) \, du = -\int_{-1}^1 \frac{du}{1 + u^2} , $$
quindi l'integrale sarebbe uguale al proprio opposto, cioè 0. Ecco l'errore: $x = 1/u$ non è definita in $u = 0$, quindi nessuna funzione $g$ derivabile su $[-1, 1]$ porta $[-1, 1]$ in $[-1, 1]$ in questo modo.
:::

::: check chk:ftc-substitution
1. Calcola $\int_0^1 x^2 (1 + x^3)^4 \, dx$ con $u = 1 + x^3$.
2. Usa il @cor:ftc-linear-substitution per calcolare $\int_0^1 (2x + 1)^5 \, dx$.
3. Sia $f$ continua su $[-c, c]$ e dispari, cioè $f(-x) = -f(x)$. Usa la sostituzione $u = -x$ per dimostrare che $\int_{-c}^{c} f = 0$.
:::
