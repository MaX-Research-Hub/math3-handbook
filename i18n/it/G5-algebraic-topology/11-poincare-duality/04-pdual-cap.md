---
title: Il prodotto cap
source: content/G5-algebraic-topology/11-poincare-duality/04-pdual-cap.md
source_hash: "cf648ff2"
translator: agent
reviewed_by: ""
---

Il prodotto cup moltiplica due cocatene. Con il prodotto cap una cocatena agisce su una catena e ne abbassa la dimensione. Il cap con la classe fondamentale è l'applicazione del teorema di dualità.

## La definizione

Come nella Sezione 10.2, per un simplesso singolare $\sigma \colon \Delta^n \to X$ scrivi $\sigma | [v_0, \ldots, v_p]$ per la sua $p$-faccia anteriore e $\sigma | [v_p, \ldots, v_n]$ per la sua $(n - p)$-faccia posteriore.

::: definition def:pdual-cap (Prodotto cap) {lean="none: the definition uses singular cochains, which Mathlib does not have"}
Sia $\varphi \in C^p(X; R)$ e sia $\sigma$ un $n$-simplesso singolare con $n \ge p$. Il **prodotto cap** di $\varphi$ e $\sigma$ è la catena
$$ \varphi \frown \sigma = \varphi(\sigma | [v_0, \ldots, v_p]) \, \sigma | [v_p, \ldots, v_n] \in C_{n-p}(X; R) . $$ {#eq:pdual-cap}
Si estende linearmente a un'applicazione $C^p(X; R) \times C_n(X; R) \to C_{n-p}(X; R)$.
:::

La cocatena legge la faccia anteriore, e la faccia posteriore è quello che resta (@fig:pdual-cap). Per $p = 0$ la cocatena è una funzione sui punti, e $\varphi \frown \sigma = \varphi(\sigma(v_0)) \, \sigma$. Per $p = n$ il risultato è un multiplo dell'ultimo vertice, e l'aumentazione $\varepsilon \colon C_0(X; R) \to R$, la somma dei coefficienti, dà
$$ \varepsilon(\varphi \frown \sigma) = \varphi(\sigma) . $$ {#eq:pdual-cap-top}

::: figure fig:pdual-cap {fig=g5-pdual-cap width=0.8}
Il prodotto cap di una $1$-cocatena $\varphi$ con un $2$-simplesso $\sigma$. La cocatena legge il lato anteriore $[v_0, v_1]$. Il risultato è il lato posteriore $[v_1, v_2]$, con coefficiente $\varphi(\sigma | [v_0, v_1])$.
:::

## La formula del bordo

::: proposition prop:pdual-cap-boundary (Il bordo di un prodotto cap) {lean="none: the statement uses the cap product, which this library has not defined yet"}
Per $\varphi \in C^p(X; R)$ e $\sigma \in C_n(X; R)$,
$$ \partial (\varphi \frown \sigma) = (-1)^p \left( \varphi \frown \partial \sigma - \delta \varphi \frown \sigma \right) . $$ {#eq:pdual-cap-boundary}
:::

::: proof
Basta considerare un simplesso $\sigma$. Scrivi $[i, \ldots, j]$ per $\sigma | [v_i, \ldots, v_j]$, e un cappello per un vertice che manca. La faccia di $\sigma$ senza $v_i$ ha $p$-faccia anteriore $[0, \ldots, \hat{i}, \ldots, p+1]$ se $i \le p$, e $[0, \ldots, p]$ se $i > p$. Quindi
$$ \varphi \frown \partial \sigma = \sum_{i=0}^{p} (-1)^i \varphi([0, \ldots, \hat{i}, \ldots, p+1]) \, [p+1, \ldots, n] + \sum_{i=p+1}^{n} (-1)^i \varphi([0, \ldots, p]) \, [p, \ldots, \hat{i}, \ldots, n] . $$
Inoltre $\delta \varphi \frown \sigma = \sum_{i=0}^{p+1} (-1)^i \varphi([0, \ldots, \hat{i}, \ldots, p+1]) \, [p+1, \ldots, n]$. Nella differenza i termini con $i \le p$ si cancellano. Il termine $i = p + 1$ di $- \delta \varphi \frown \sigma$ è $(-1)^p \varphi([0, \ldots, p]) \, [p+1, \ldots, n]$, il termine mancante $i = p$ della seconda somma. Quindi
$$ \varphi \frown \partial \sigma - \delta \varphi \frown \sigma = \sum_{i=p}^{n} (-1)^i \varphi([0, \ldots, p]) \, [p, \ldots, \hat{i}, \ldots, n] = (-1)^p \, \partial(\varphi \frown \sigma) . $$
:::

Sia $\varphi$ un cociclo. Se $\sigma$ è un ciclo, l'@eq:pdual-cap-boundary mostra che $\varphi \frown \sigma$ è un ciclo. Se $\sigma = \partial \tau$, allora $\varphi \frown \sigma = (-1)^p \partial(\varphi \frown \tau)$ è un bordo. Se $\sigma$ è un ciclo e $\psi$ è una $(p-1)$-cocatena, allora $\delta \psi \frown \sigma = (-1)^p \partial(\psi \frown \sigma)$ è un bordo. Quindi il prodotto cap di classi è ben definito:
$$ H^p(X; R) \times H_n(X; R) \to H_{n-p}(X; R) , \qquad [\varphi] \frown [\sigma] = [\varphi \frown \sigma] . $$
È bilineare su $R$.

Esistono due forme relative. Se $\sigma$ sta in $A \subseteq X$, ci sta anche $\varphi \frown \sigma$. Così il prodotto cap passa a $C_\bullet(X, A)$ e induce $H^p(X; R) \times H_n(X, A; R) \to H_{n-p}(X, A; R)$. Se $\varphi$ si annulla sulle catene di $A$, allora $\varphi \frown \sigma = 0$ per $\sigma$ in $A$, poiché la faccia anteriore di $\sigma$ sta in $A$. Ottieni così
$$ H^p(X, A; R) \times H_n(X, A; R) \to H_{n-p}(X; R) . $$ {#eq:pdual-cap-relative}
La seconda forma è quella che usa la dualità, con $A = M \setminus K$ per un insieme compatto $K$.

## Naturalità e prodotto cup

::: proposition prop:pdual-cap-cup (Naturalità e prodotto cup) {lean="none: the statement uses the cap product, which this library has not defined yet"}
Sia $f \colon X \to Y$ un'applicazione, $\varphi \in C^p(Y; R)$, $\psi \in C^q(X; R)$ e $\sigma \in C_n(X; R)$.

1. *Naturalità.* $f_\sharp(f^\sharp \varphi \frown \sigma) = \varphi \frown f_\sharp \sigma$. Quindi $f_*(f^* a \frown x) = a \frown f_* x$ per le classi, e lo stesso vale per le applicazioni di coppie in tutte e due le forme relative.
2. *Valutazione.* Per $\varphi \in C^p(X; R)$ e $\psi \in C^{n-p}(X; R)$, $\psi(\varphi \frown \sigma) = (\varphi \smile \psi)(\sigma)$. Per le classi, $\langle b, a \frown x \rangle = \langle a \smile b, x \rangle$, dove $\langle b, y \rangle$ è il valore di $b$ su $y$.
3. *Prodotti.* Per $\varphi \in C^p(X; R)$ e $\psi \in C^q(X; R)$, $(\varphi \smile \psi) \frown \sigma = \psi \frown (\varphi \frown \sigma)$, e $1 \frown \sigma = \sigma$.
:::

::: proof
1. Per un simplesso $\sigma$, $(f \circ \sigma) | [v_0, \ldots, v_p] = f \circ (\sigma | [v_0, \ldots, v_p])$, e lo stesso per la faccia posteriore. Quindi tutti e due i membri sono $\varphi(f \circ \sigma | [v_0, \ldots, v_p]) \, f \circ \sigma | [v_p, \ldots, v_n]$.
2. Tutti e due i membri sono $\varphi(\sigma | [v_0, \ldots, v_p]) \, \psi(\sigma | [v_p, \ldots, v_n])$, per l'@eq:pdual-cap e l'@eq:cup-cup.
3. Tutti e due i membri sono $\varphi(\sigma | [v_0, \ldots, v_p]) \, \psi(\sigma | [v_p, \ldots, v_{p+q}]) \, \sigma | [v_{p+q}, \ldots, v_n]$. Per l'unità, la cocatena $1$ ha valore $1$ sul vertice $v_0$.
:::

La parte 3 rende $H_\bullet(X; R)$ un modulo destro sull'anello $H^\bullet(X; R)$, con $x \cdot a = a \frown x$, poiché allora $(x \cdot a) \cdot b = x \cdot (a \smile b)$. La parte 2 trasformerà la dualità in un enunciato sul prodotto cup nella Sezione 11.6.

Questo libro mette la cocatena a sinistra e le fa leggere la faccia anteriore, come in [@hatcher2002, Sezione 3.3]. Alcuni libri fanno leggere alla cocatena la faccia posteriore. Allora la parte 2 diventa $\langle \alpha \smile \beta, \mu \rangle = \langle \alpha, \beta \frown \mu \rangle$, con lo stesso contenuto.

## Il toro

Prendi il complesso Delta del toro $T$ della @prop:cup-torus, con $[T] = [\sigma - \tau]$. I lati anteriore e posteriore sono $a$ e $b$ per $\sigma$, e $b$ e $a$ per $\tau$. Per il cociclo $a^* + c^*$ di $\alpha$,
$$ (a^* + c^*) \frown \sigma = 1 \cdot b , \qquad (a^* + c^*) \frown \tau = 0 \cdot a , $$
quindi $\alpha \frown [T] = [b]$. Allo stesso modo $\beta \frown [T] = - [a]$ per $\beta = [b^* + c^*]$. Il cociclo $a^* + c^*$ conta le intersezioni con la curva verticale $A'$ della @fig:cup-torus-delta, e il cap con $[T]$ dà la classe di quella curva, poiché $A'$ è parallela a $b$. Per il generatore $\gamma = [\sigma^*]$ di $H^2(T)$, $\sigma^* \frown (\sigma - \tau)$ è il vertice $v$, quindi $\gamma \frown [T]$ è la classe di un punto. In tutti i gradi $a \mapsto a \frown [T]$ è un isomorfismo $H^k(T) \to H_{2-k}(T)$.

::: check chk:pdual-cap
1. Calcola $\varphi \frown \sigma$ per una $2$-cocatena $\varphi$ e il $3$-simplesso $\sigma = [v_0, v_1, v_2, v_3]$.
2. Sia $\varphi$ una $0$-cocatena e $\sigma = [v_0, v_1]$ un $1$-simplesso. Calcola tutti e due i membri dell'@eq:pdual-cap-boundary, e verifica che coincidano.
3. Sul toro, trova $(\alpha \smile \beta) \frown [T]$ in due modi, con la parte 3 della @prop:pdual-cap-cup e con l'@eq:cup-torus.
:::
