---
title: Le ipersuperfici bastano
source: content/G7-algebraic-varieties/04-dimension-of-varieties/07-vdim-hypersurface-model.md
source_hash: "57a50f87"
translator: agent
reviewed_by: ""
---

## Proiezione di una curva nello spazio

Sia $\operatorname{char} k \ne 2$ e sia $X \subseteq \mathbb{A}^3$ la curva $y^2 = x + 1$, $z^2 = x - 1$. Proiettiamola su un piano con $(x, y, z) \mapsto (x, u)$ con $u = y + z$. Vale $u^2 = 2x + 2yz$ e $(yz)^2 = x^2 - 1$. Quindi $(u^2 - 2x)^2 = 4(x^2 - 1)$, cioè
$$ u^4 - 4xu^2 + 4 = 0 . $$ {#eq:vdim-plane-model}
Su $X$ si ha $(y + z)(y - z) = 2$, quindi $u \ne 0$ e
$$ y = \tfrac12\Bigl( u + \frac2u \Bigr) , \qquad z = \tfrac12\Bigl( u - \frac2u \Bigr) . $$
Non si perde niente: la curva nello spazio è isomorfa alla curva piana @eq:vdim-plane-model. In generale si perde un poco su un insieme chiuso più piccolo. Ma ogni varietà irriducibile è birazionale a un'ipersuperficie.

## Estensioni separabili

La dimostrazione usa il teorema dell'elemento primitivo, e questo richiede un'estensione separabile. Ecco un esempio di quello che può andare storto in caratteristica $p$. Prendi la retta con campo delle funzioni $k(y)$ e poni $x = y^p$. Allora $x$ è una base di trascendenza di $k(y)$ su $k$, ma $k(y)$ non è separabile su $k(x)$. L'altra scelta, $y$, è quella giusta. Una scelta giusta esiste sempre.

::: lemma lem:vdim-separating (Una base di trascendenza separante) {lean="none: Mathlib has separable extensions and transcendence bases, but not a separating transcendence basis chosen among the generators over a perfect field"}
Sia $k$ un campo perfetto e $K = k(a_1, \dots, a_m)$ un'estensione di campi finitamente generata. Allora alcuni degli elementi $a_i$ formano una base di trascendenza di $K$ su $k$ tale che $K$ sia un'estensione finita separabile del campo che generano su $k$.
:::

::: proof
Per induzione su $m$. Per $m = 0$ prendi l'insieme vuoto. Se $a_1, \dots, a_m$ sono algebricamente indipendenti, prendili tutti. Altrimenti sia $G \in k[T_1, \dots, T_m]$ un polinomio non nullo di grado totale minimo tale che $G(a_1, \dots, a_m) = 0$. Affermiamo che $\partial G/\partial T_i \ne 0$ per qualche $i$.

Supponi che tutte le derivate parziali siano $0$. Poiché $G$ non è costante, questo è impossibile in caratteristica $0$. In caratteristica $p$ tutti gli esponenti in $G$ sono divisibili per $p$. Il campo $k$ è perfetto, quindi tutti i coefficienti di $G$ sono potenze $p$-esime (A5, @thm:sepn-perfect-fields). Quindi $G = H^p$ per un polinomio $H$ su $k$. Allora $H(a_1, \dots, a_m) = 0$ e $H$ ha grado minore di $G$, una contraddizione.

Sia $\partial G/\partial T_i \ne 0$ e sia $L$ il campo generato su $k$ da tutti gli $a_j$ con $j \ne i$. Il polinomio $g(T) = G(a_1, \dots, T, \dots, a_m) \in L[T]$, con $T$ al posto $i$, si annulla in $a_i$. La sua derivata in $a_i$ è $(\partial G/\partial T_i)(a_1, \dots, a_m)$. Questa non è $0$, perché $\partial G/\partial T_i$ è non nullo e ha grado minore di $G$. Quindi $a_i$ è una radice semplice di $g$. Il polinomio minimo di $a_i$ su $L$ divide $g$, quindi $a_i$ è una radice semplice anche di questo, e $a_i$ è separabile su $L$. Per induzione alcuni degli $a_j$ con $j \ne i$ formano una base di trascendenza di $L$ su $k$ tale che $L$ sia finita e separabile sul campo $E$ che generano. Allora $K = L(a_i)$ è finita e separabile su $E$ (A5, @cor:sepn-separable-tower).
:::

Un campo algebricamente chiuso è perfetto (A5, @def:sepn-perfect), quindi il lemma vale per il nostro $k$.

::: theorem thm:vdim-hypersurface-model (Ogni varietà è birazionale a un'ipersuperficie) {lean="none: Mathlib has no birational equivalence of varieties and no primitive element theorem combined with a separating transcendence basis"}
Sia $X$ una varietà quasi-proiettiva irriducibile di dimensione $r$. Allora $X$ è birazionale a un'ipersuperficie irriducibile in $\mathbb{A}^{r + 1}$, e a una in $\mathbb{P}^{r + 1}$.
:::

::: proof
Il campo $K = k(X)$ è finitamente generato su $k$. Per il @lem:vdim-separating esiste una base di trascendenza $t_1, \dots, t_r$ di $K$ su $k$ tale che $K$ sia finita e separabile su $E = k(t_1, \dots, t_r)$. Per il teorema dell'elemento primitivo $K = E(u)$ per qualche $u \in K$ (A5, @thm:sepn-primitive-element).

Moltiplica il polinomio minimo di $u$ su $E$ per un denominatore comune e dividilo per i fattori comuni dei suoi coefficienti. Si ottiene un polinomio $G \in k[t_1, \dots, t_r][T]$ con $G(u) = 0$. È irriducibile su $E$ e i suoi coefficienti non hanno un fattore comune. Per il lemma di Gauss è irriducibile in $k[t_1, \dots, t_r, T]$. Quindi $Y = V(G) \subseteq \mathbb{A}^{r + 1}$ è un'ipersuperficie irriducibile (@prop:avar-hypersurface).

Considera l'omomorfismo $k[t_1, \dots, t_r, T] \to K$ con $T \mapsto u$. Se $H$ appartiene al suo nucleo, allora $G$ divide $H$ in $E[T]$ e, per il lemma di Gauss, anche in $k[t_1, \dots, t_r, T]$. Quindi il nucleo è $(G)$ e $k[Y]$ è isomorfo al sottoanello $k[t_1, \dots, t_r, u]$ di $K$. Questo anello ha come campo delle frazioni $E(u) = K$. Quindi $k(Y) \cong k(X)$, e $X$ e $Y$ sono birazionali (@cor:mrat-birational). Per $\mathbb{P}^{r + 1}$ prendi la chiusura proiettiva di $Y$, che è un'ipersuperficie per il @cor:pvar-hypersurface-closure.
:::

In particolare ogni curva irriducibile è birazionale a una curva piana. Il teorema riduce molte domande su un punto generale di $X$ a una sola equazione. Il Capitolo 5 lo usa per dimostrare che la maggior parte dei punti di una varietà sono lisci. Non afferma che $X$ sia isomorfa a un'ipersuperficie, e un'altra scelta di $u$ può dare un'ipersuperficie diversa. La retta e la cuspide $y^2 = x^3$ sono tutte e due modelli della curva con campo delle funzioni $k(t)$, e non sono isomorfi (@ex:avar-cusp).

::: check chk:vdim-hypersurface-model
1. Quale curva piana ottieni dalla curva $y^2 = x + 1$, $z^2 = x - 1$ proiettandola con $(x, y, z) \mapsto (y, z)$?
2. Sia $\operatorname{char} k = p$. Quali degli elementi $a_1 = t^p$ e $a_2 = t^{p + 1}$ di $k(t)$ formano una base di trascendenza separante come nel @lem:vdim-separating?
3. Dove nella dimostrazione del @thm:vdim-hypersurface-model si usa che $K$ è separabile su $E$?
:::
