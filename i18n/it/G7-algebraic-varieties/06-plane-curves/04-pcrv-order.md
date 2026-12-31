---
title: Punti lisci
source: content/G7-algebraic-varieties/06-plane-curves/04-pcrv-order.md
source_hash: "0972e683"
translator: agent
reviewed_by: ""
---

## Ordini su una circonferenza

Considera la circonferenza $x^2 + y^2 = 1$ vicino al punto $(1, 0)$, per $\operatorname{char} k \ne 2$. Le funzioni $y$ e $x - 1$ lì si annullano tutte e due. Sulla circonferenza $(x - 1)(x + 1) = -y^2$. Quindi $x - 1$ è $y^2$ volte l'unità $-1/(x + 1)$ dell'anello locale, e il suo insieme degli zeri è la retta tangente. In un punto liscio ogni funzione può essere confrontata con un'altra funzione in questo modo.

::: theorem thm:pcrv-dvr (L'anello locale in un punto liscio) {lean="none: Mathlib has discrete valuation rings, but no local ring of a plane curve at a smooth point to compare with them"}
Sia $F$ una forma non costante in $k[x, y, z]$, oppure sia $f$ un polinomio non costante in $k[x, y]$, senza fattori ripetuti. Sia $C$ la varietà $V(F)$ o $V(f)$, e sia $p$ un punto liscio di $C$. Allora l'anello locale $\mathcal{O}_{C, p}$ è un anello di valutazione discreta. L'equazione di ogni retta per $p$ diversa dalla retta tangente è un uniformizzante.
:::

Per una forma usiamo un pezzo affine che contiene $p$. La caratteristica di $k$ è arbitraria.

::: proof
Porta $p$ nell'origine di un pezzo affine e sia $f$ la sua equazione. Non ha fattori ripetuti e solo una componente passa per $p$ (@prop:tspc-one-component). Per la @prop:pcrv-local-ring $\mathcal{O}_{C, p} = R/(f)$ con $R = k[x, y]_{(x, y)}$. L'anello $R$ è regolare di dimensione $2$ (@prop:rlr-polynomial-local). Sia $\mathfrak{n} = (x, y)R$ il suo ideale massimale. Per la @prop:pcrv-simple la parte di grado più basso $f_1$ di $f$ ha grado $1$. La classe di $f$ in $\mathfrak{n}/\mathfrak{n}^2 = kx \oplus ky$ è $f_1 \ne 0$, quindi $f \notin \mathfrak{n}^2$. Per il @cor:rlr-hypersurface l'anello $R/(f)$ è regolare. La sua dimensione è $1$ (@prop:hsam-plane-curve). Quindi è un anello di valutazione discreta per la @prop:rlr-dimension-one.

Sia $\ell = \alpha x + \beta y$ l'equazione di una retta che non è la tangente $f_1 = 0$. Allora $\ell$ e $f_1$ formano una base di $\mathfrak{n}/\mathfrak{n}^2$. Per il lemma di Nakayama (@thm:jrad-nakayama) $\ell$ e $f$ generano $\mathfrak{n}$. Quindi la classe di $\ell$ genera l'ideale massimale $\mathfrak{m}_p$ di $R/(f)$. Un generatore dell'ideale massimale di un anello di valutazione discreta ha valore $1$, per il @lem:dede-powers e la @def:dede-uniformizer.
:::

Sia $\operatorname{ord}_p$ la valutazione di $\mathcal{O}_{C, p}$ e poni $\operatorname{ord}_p(0) = \infty$. Se $t$ è un uniformizzante, allora $\operatorname{ord}_p(g) = n$ significa che $g = ut^n$ con $u(p) \ne 0$. Chiamiamo $\operatorname{ord}_p(g)$ l'*ordine* di $g$ in $p$. Gli ordini dei prodotti si sommano. Una forma non è una funzione su $C$, ma anche lei ha un ordine.

::: definition def:pcrv-order (Ordine di una forma) {lean="none: Mathlib has no local ring of a plane curve at a smooth point as a discrete valuation ring, so the order of a form has no statement there"}
Sia $F$ una curva senza fattori ripetuti e $p$ un punto liscio di $C = V(F)$. Sia $G \in k[x, y, z]$ uguale a $0$ o una forma di grado $e$. L'*ordine* di $G$ in $p$ è $\operatorname{ord}_p(G) = \operatorname{ord}_p(G/L^e)$, dove $L$ è una forma lineare con $L(p) \ne 0$.
:::

La scelta di $L$ non conta. Per un'altra scelta $L'$ il quoziente $(L/L')^e$ è un'unità di $\mathcal{O}_{C, p}$, quindi il suo ordine è $0$.

L'ordine può essere infinito. Sia $F_1$ la componente di $F$ per cui passa $p$. Ce n'è solo una per la @prop:pcrv-simple. Allora $\operatorname{ord}_p(G) = \infty$ esattamente quando $F_1$ divide $G$. Per vederlo, osserva che gli altri fattori irriducibili di $f$ sono unità di $R$. Quindi $R/(f) = R/(f_1)$ con il polinomio irriducibile $f_1$ di $F_1$, e $g$ è $0$ in quest'anello esattamente quando $f_1$ divide $g$.

::: example ex:pcrv-order-infinity (Un punto all'infinito)
Sia $\operatorname{char} k \ne 2$ e $F = y^2z - x^3 + xz^2$, la curva di $y^2 = x^3 - x$. Il suo unico punto con $z = 0$ è $p = [0 : 1 : 0]$. Nel pezzo affine $y = 1$ l'equazione è $z = x^3 - xz^2$. La parte lineare è $z$, quindi $p$ è un punto liscio con tangente $z = 0$, e $x$ è un uniformizzante. Da $z(1 + xz) = x^3$ ottieni $\operatorname{ord}_p(z) = 3$.
:::

## Rette per un punto

In ogni punto, anche in uno singolare, possiamo restringere l'equazione a una retta.

::: proposition prop:pcrv-lines (Rette per un punto) {lean="none: Mathlib has no restriction of a form to a line of P^2 with the order of its zero, so the comparison with the multiplicity has no statement there"}
Sia $F$ una curva di grado $d$, $p \in \mathbb{P}^2$, e $L$ una retta per $p$. Se $L$ non è una componente di $F$, sia $r$ l'ordine dello zero della forma $F|_L$ in $p$, con $r = 0$ se $F(p) \neq 0$.

1. Se $L$ non è una componente di $F$, allora $m_p(F) \le r \le d$. Si ha $r = m_p(F)$ esattamente quando $L$ non è una retta tangente di $F$ in $p$.
2. Se $L$ è una componente di $F$, allora $L$ è una retta tangente di $F$ in ognuno dei suoi punti.
3. Se $q \ne p$ è un secondo punto di $L$ e $m_p(F) + m_q(F) > d$, allora $L$ è una componente di $F$.
4. Se $p$ è un punto liscio di $F$, $F$ non ha fattori ripetuti e $L$ non è una componente, allora $r = \operatorname{ord}_p(L)$, l'ordine della forma lineare $L$ su $V(F)$.
:::

::: proof
Poni $p$ nell'origine di un pezzo affine e sia $L$ l'insieme dei punti $(t\alpha, t\beta)$. Con $m = m_p(F)$ la restrizione è
$$ f(t\alpha, t\beta) = t^m f_m(\alpha, \beta) + t^{m + 1} f_{m + 1}(\alpha, \beta) + \cdots . $$
Quindi il suo ordine in $t = 0$ è almeno $m$, ed è $m$ esattamente quando $f_m(\alpha, \beta) \ne 0$, cioè quando $L$ non è una retta tangente. Una forma non nulla di grado $d$ in due variabili ha uno zero di ordine al più $d$. Questo dimostra la parte 1. Se $L$ è una componente, tutti gli $f_j(\alpha, \beta)$ sono $0$, in particolare $f_m(\alpha, \beta)$. Questo dimostra la parte 2. Nel punto 3, se $L$ non fosse una componente, la forma $F|_L$ di grado $d$ avrebbe zeri di ordine totale maggiore di $d$.

Per la parte 4 sia $\ell$ l'equazione di $L$ nell'origine. L'anello $R/(f, \ell)$ è il quoziente di $R/(\ell) \cong k[t]_{(t)}$ per la classe $f(t\alpha, t\beta)$, quindi la sua dimensione su $k$ è $r$. È anche il quoziente dell'anello di valutazione $R/(f)$ per $\ell = u\pi^n$ con $n = \operatorname{ord}_p(\ell)$, un'unità $u$ e un uniformizzante $\pi$. La sua dimensione è $n$, poiché ogni quoziente $\mathfrak{m}_p^i/\mathfrak{m}_p^{i + 1}$ ha dimensione $1$. Quindi $r = n$.
:::

Quindi $m_p(F)$ è l'ordine più piccolo con cui una retta per $p$ incontra la curva (@fig:pcrv-line-order).

::: figure fig:pcrv-line-order {fig=g7-pcrv-line-order width=0.62}
Rette per la cuspide di $y^2 = x^3$. Una retta $y = cx$ con $c \neq 0$ ha uno zero di ordine $2$ nella cuspide e incontra la curva ancora una volta in $(c^2, c^3)$. La tangente $y = 0$ ha uno zero di ordine $3$ e nessun altro punto.
:::

La quarta parte conta lo stesso numero una volta sulla retta e una volta sulla curva. Il Capitolo 7 associa un numero simile a due curve qualsiasi senza una componente comune.

::: check chk:pcrv-order
1. Sia $C$ la parabola $y = x^2$ e $p$ l'origine. Trova gli ordini di $x$, $y$, $y - x$ e $y^3 - x^5$ in $p$.
2. Una curva $F$ ha grado $4$ e due punti tripli. Dimostra che $F$ ha una retta come componente.
3. Dove la dimostrazione del @thm:pcrv-dvr non funziona per la cuspide $y^2 = x^3$ nell'origine?
:::
