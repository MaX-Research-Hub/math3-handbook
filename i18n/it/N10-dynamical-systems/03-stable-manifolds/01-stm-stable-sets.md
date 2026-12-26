---
title: Insiemi stabili di un punto fisso
source: content/N10-dynamical-systems/03-stable-manifolds/01-stm-stable-sets.md
source_hash: "83a82fc2"
translator: agent
reviewed_by: ""
---

La sella di un'applicazione attira alcuni punti e ne respinge altri. Il teorema di Hartman-Grobman dice quali: vicino alla sella, un omeomorfismo porta i punti le cui orbite tendono alla sella sul sottospazio stabile della derivata. Questa sezione definisce insiemi di questo tipo per le applicazioni, mostra come costruire l'insieme globale a partire da un pezzo locale e sviluppa un esempio in cui l'insieme stabile è una parabola.

## Insiemi stabile e instabile

In tutto questo capitolo $f$ è un diffeomorfismo di classe $C^1$ da un aperto $W \subseteq \mathbb{R}^n$ su un aperto, e $p \in W$ è un punto fisso di $f$. Come per i flussi (@def:lzn-stable-set), l'*insieme stabile* di $p$ è
$$ W^s(p) = \{ x : f^k(x) \text{ è definito per ogni } k \ge 0 \text{ e } f^k(x) \to p \} , $$
e l'*insieme instabile* $W^u(p)$ è l'insieme stabile di $p$ per $f^{-1}$. Per un intorno $U$ di $p$, l'*insieme stabile locale* $W^s_U(p)$ è l'insieme dei punti $x \in U$ tali che $f^k(x) \in U$ per ogni $k \ge 0$. L'*insieme instabile locale* $W^u_U(p)$ è l'insieme stabile locale di $f^{-1}$.

I due insiemi sono invarianti: se $x \in W^s(p)$, allora $f(x)$ e, quando è definito, $f^{-1}(x)$ appartengono a $W^s(p)$. Per un'applicazione lineare iperbolica $A$, la @prop:hgr-splitting dice che $W^s(0) = E^s$ e $W^u(0) = E^u$. Per un pozzo, $W^s(p)$ è il bacino di attrazione e contiene un intorno di $p$ (@prop:hgr-sink), e $W^u(p) = \{ p \}$.

L'insieme locale è la parte che si può studiare vicino a $p$, e da questa si costruisce l'insieme globale. Scrivi $f^{-k}(S)$ per l'insieme dei punti $x$ tali che $f(x), \dots, f^k(x)$ sono definiti e $f^k(x) \in S$.

::: proposition prop:stm-global (Globale da locale)
Sia $U$ un intorno di $p$ tale che $f^k(x) \to p$ per ogni $x \in W^s_U(p)$. Allora
$$ W^s(p) = \bigcup_{k \ge 0} f^{-k}\big( W^s_U(p) \big) , $$ {#eq:stm-global}
e l'unione è crescente. Lo stesso vale per $W^u(p)$, con $f^k$ al posto di $f^{-k}$, se $f^{-k}(x) \to p$ per ogni $x \in W^u_U(p)$.
:::

::: proof
Sia $x \in W^s(p)$. Poiché $f^k(x) \to p$ e $U$ è un intorno di $p$, esiste $N$ tale che $f^k(x) \in U$ per ogni $k \ge N$, quindi $f^N(x) \in W^s_U(p)$. Viceversa, se $f^N(x) \in W^s_U(p)$, allora $f^{N + k}(x) \to p$ per l'ipotesi su $U$, quindi $x \in W^s(p)$. L'unione è crescente perché $f$ manda $W^s_U(p)$ in se stesso, quindi $f^{-k}(W^s_U(p)) \subseteq f^{-(k+1)}(W^s_U(p))$. L'enunciato per $W^u(p)$ è l'enunciato per $f^{-1}$.
:::

L'ipotesi su $U$ non si può eliminare: se $U$ contiene un secondo punto fisso $q$, allora $q \in W^s_U(p)$ ma $q \notin W^s(p)$. Per un punto fisso iperbolico, il @thm:stm-unstable-manifold dà intorni piccoli $U$ che la soddisfano, nei quali gli insiemi locali sono grafici. Gli insiemi globali sono allora unioni crescenti di immagini di un grafico. Possono curvarsi, ripiegarsi e tornare vicino a $p$, come nella @fig:stm-opening, quindi l'insieme globale può non essere il grafico di nessuna funzione.

## Un insieme stabile che è una parabola

::: proposition prop:stm-parabola (Una parabola come insieme stabile)
L'applicazione
$$ f(x, y) = \Big( \frac{x}{2}, \ 2y - \frac74 x^2 \Big) $$ {#eq:stm-parabola-map}
ha una sella in $0$, con insieme stabile $W^s(0) = \{ (x, y) : y = x^2 \}$ e insieme instabile $W^u(0) = \{ (0, y) : y \in \mathbb{R} \}$.
:::

::: proof
La derivata in $0$ è $\operatorname{diag}(\frac12, 2)$, quindi $0$ è una sella con $E^s$ l'asse $x$ e $E^u$ l'asse $y$. Sia $w(x, y) = y - x^2$. Allora
$$ w(f(x, y)) = 2y - \frac74 x^2 - \frac14 x^2 = 2 (y - x^2) = 2 \, w(x, y) . $$ {#eq:stm-parabola-doubling}
Se $w(x, y) \ne 0$, allora $w(f^k(x, y)) = 2^k w(x, y)$ è illimitato, quindi $f^k(x, y)$ non tende a $0$. Se $w(x, y) = 0$, allora $f^k(x, y) = (x/2^k, x^2/4^k) \to 0$. Quindi $W^s(0)$ è la parabola. L'applicazione inversa è $f^{-1}(x, y) = (2x, \, \frac12 y + \frac72 x^2)$. La prima coordinata raddoppia, quindi un'orbita all'indietro può tendere a $0$ solo se $x = 0$, e sull'asse $y$ vale $f^{-1}(0, y) = (0, y/2)$ che tende a $0$.
:::

La funzione $w$ fa di più. L'applicazione $h(x, y) = (x, \, y - x^2)$ è un diffeomorfismo del piano, e l'@eq:stm-parabola-doubling dice che $h \circ f = A \circ h$ con $A = \operatorname{diag}(\frac12, 2)$. Quindi $f$ è coniugata alla sua parte lineare su tutto il piano, con un'applicazione liscia che porta la parabola su $E^s$. La parabola è tangente a $E^s$ in $0$, come dirà il teorema della varietà stabile, ma non coincide con $E^s$ (@fig:stm-parabola).

::: figure fig:stm-parabola {fig=n10-stm-parabola width=0.62}
Orbite di $f(x, y) = (x/2, \, 2y - \frac74 x^2)$. I punti sulla parabola $y = x^2$ (in colore) si muovono sulla parabola verso la sella in $0$. I punti sopra e sotto si avvicinano all'asse $y$, l'insieme instabile, e la distanza $y - x^2$ raddoppia a ogni passo.
:::

In questo esempio l'insieme stabile è una curva liscia globale, data da una formula. In generale nessuna delle due proprietà vale. Le tre sezioni seguenti dimostrano che l'insieme stabile locale di un punto fisso iperbolico è un disco liscio tangente a $E^s$. L'insieme globale è l'unione delle sue controimmagini, e la @sec:stm-homoclinic mostra quanto può essere intricata questa unione.

::: check chk:stm-stable-sets
1. Per l'applicazione dell'@eq:stm-parabola-map, calcola tre passi delle orbite di $(2, 4)$ e di $(2, 3)$, e i valori di $y - x^2$ lungo le orbite.
2. Dimostra che l'insieme stabile di un pozzo è aperto.
3. Sia $f(x) = \frac12 x + \frac12 x^3$ su $\mathbb{R}$, un diffeomorfismo. Trova i suoi punti fissi e $W^s(0)$, $W^u(1)$ e $W^u(-1)$.
:::
