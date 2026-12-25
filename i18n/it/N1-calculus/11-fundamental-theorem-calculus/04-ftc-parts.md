---
title: Integrazione per parti
source: content/N1-calculus/11-fundamental-theorem-calculus/04-ftc-parts.md
source_hash: "706ec07a"
translator: agent
reviewed_by: ""
---

Ogni regola per le derivate fornisce una regola per gli integrali attraverso la seconda forma. La regola del prodotto dà l'integrazione per parti.

::: theorem thm:integration-by-parts (Integrazione per parti)
Siano $f$ e $g$ derivabili su $[a, b]$, con $f'$ e $g'$ integrabili su $[a, b]$. Allora
$$ \int_a^b f(x) \, g'(x) \, dx = \big[ f g \big]_a^b - \int_a^b f'(x) \, g(x) \, dx . $$ {#eq:ftc-parts}
:::

::: proof
La regola del prodotto (@thm:derivative-rules) dà $(fg)' = f'g + fg'$ in ogni punto di $[a, b]$, e agli estremi la stessa dimostrazione vale per le derivate unilaterali. Le funzioni $f$ e $g$ sono continue (@thm:differentiable-continuous), quindi sono integrabili. Un prodotto di funzioni integrabili è integrabile (@exr:ri-product), così $f'g$ e $fg'$ sono integrabili e per linearità la loro somma $(fg)'$ è integrabile. La seconda forma (@thm:ftc-second) applicata a $fg$ dà
$$ \int_a^b f'g + \int_a^b fg' = [fg]_a^b , $$
che è l'@eq:ftc-parts. Se $f'$ e $g'$ sono continue, i prodotti sono continui e non serve l'@exr:ri-product.
:::

::: lean thm:integration-by-parts
:::

## Il disegno

La @fig:ftc-parts-area mostra la regola per funzioni crescenti. Scrivi $u = f(x)$ e $v = g(x)$. Al crescere di $x$ da $a$ a $b$, il punto $(u, v)$ percorre una curva da $(u(a), v(a))$ a $(u(b), v(b))$. L'integrale $\int v \, du$ è l'area sotto la curva, e $\int u \, dv$ è l'area alla sua sinistra. Le due regioni e il rettangolo piccolo nell'angolo riempiono il rettangolo grande:
$$ \int v \, du + \int u \, dv = u(b) v(b) - u(a) v(a) . $$
Nella notazione dell'@eq:ftc-parts, $\int v \, du = \int_a^b g f'$ e $\int u \, dv = \int_a^b f g'$.

::: figure fig:ftc-parts-area {fig=n1-parts-area width=0.7}
La curva $v = 0.4 + 0.5u^2$ per $u$ da $0.6$ a $2$. L'area sotto la curva è $\int v \, du = 1393/750 \approx 1.8573$, e l'area alla sua sinistra è $\int u \, dv = 1946/750 \approx 2.5947$. La loro somma è $4.452 = 2 \cdot 2.4 - 0.6 \cdot 0.58$, il rettangolo grande meno quello piccolo.
:::

## Come si usa

La regola sposta una derivata da un fattore all'altro. Serve quando $f'$ è più semplice di $f$, e quando conosci una primitiva $g$ dell'altro fattore. Sei tu a scegliere il fattore $g'$ e a trovare una sua primitiva $g$.

::: example ex:ftc-parts-polynomial (Un prodotto di polinomi)
Per calcolare $\int_0^1 x (1 - x)^4 \, dx$, prendi $f(x) = x$ e $g'(x) = (1 - x)^4$, con $g(x) = -(1 - x)^5/5$. Verifica con la regola della catena: $g'(x) = -\tfrac15 \cdot 5 (1 - x)^4 \cdot (-1) = (1 - x)^4$. Allora
$$ \int_0^1 x (1 - x)^4 \, dx = \Big[ -\frac{x (1 - x)^5}{5} \Big]_0^1 + \frac15 \int_0^1 (1 - x)^5 \, dx = 0 + \frac15 \cdot \Big[ -\frac{(1 - x)^6}{6} \Big]_0^1 = \frac{1}{30} . $$
Puoi sviluppare $(1 - x)^4$ e integrare cinque potenze, ma la regola è più breve, e per $(1 - x)^{40}$ è molto più breve.
:::

::: example ex:ftc-parts-recursion (Una ricorsione)
Sia $I_n = \int_0^1 (1 - x^2)^n \, dx$ per $n \ge 0$. Allora $I_0 = 1$. Per $n \ge 1$ prendi $f(x) = (1 - x^2)^n$ e $g'(x) = 1$, $g(x) = x$. Allora $f'(x) = -2n x (1 - x^2)^{n-1}$, e il termine agli estremi è $[x (1 - x^2)^n]_0^1 = 0$. Quindi
$$ I_n = 2n \int_0^1 x^2 (1 - x^2)^{n-1} \, dx = 2n \int_0^1 \big( 1 - (1 - x^2) \big) (1 - x^2)^{n-1} \, dx = 2n (I_{n-1} - I_n) . $$
Dunque $(2n + 1) I_n = 2n \, I_{n-1}$, e
$$ I_1 = \tfrac23 , \qquad I_2 = \tfrac45 \cdot \tfrac23 = \tfrac{8}{15} , \qquad I_3 = \tfrac67 \cdot \tfrac{8}{15} = \tfrac{16}{35} . $$
L'@exr:ftc-wallis-integrals trova la formula generale, e il Capitolo 12 usa la stessa ricorsione per il prodotto di Wallis.
:::

Il secondo esempio mostra uno schema comune. La regola restituisce l'integrale da cui eri partito, e tu risolvi l'equazione rispetto a quell'integrale. Il Capitolo 12 usa questo schema per l'integrale di $\exp(x) \sin(x)$.

::: example ex:ftc-parts-sine (Un prodotto con il seno)
Con le funzioni $\sin$ e $\cos$ del Capitolo 16, dove $\sin' = \cos$ e $\cos' = -\sin$, prendi $f(x) = x$ e $g'(x) = \sin x$, $g(x) = -\cos x$. Allora
$$ \int_0^\pi x \sin x \, dx = \big[ -x \cos x \big]_0^\pi + \int_0^\pi \cos x \, dx = \pi + [\sin x]_0^\pi = \pi . $$
:::

::: pitfall pit:ftc-parts-wrong-choice
La regola non stabilisce quale fattore sia $f$ e quale sia $g'$. Nell'@ex:ftc-parts-polynomial l'altra scelta, $f(x) = (1 - x)^4$ e $g'(x) = x$, dà a destra l'integrale di $x^2 (1 - x)^3$, che è più difficile dell'integrale a sinistra. Se il nuovo integrale è più difficile, torna indietro e scambia i ruoli.
:::

::: check chk:ftc-parts
1. Calcola $\int_0^1 x (1 - x)^3 \, dx$ per parti.
2. Usa la ricorsione dell'@ex:ftc-parts-recursion per trovare $I_4$.
3. Siano $f$ e $g$ come nel @thm:integration-by-parts, con $f(a) = f(b) = 0$. Dimostra che $\int_a^b f g' = -\int_a^b f' g$.
:::
