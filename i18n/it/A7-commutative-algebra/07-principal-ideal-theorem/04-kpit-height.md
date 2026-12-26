---
title: Il teorema dell'altezza
source: content/A7-commutative-algebra/07-principal-ideal-theorem/04-kpit-height.md
source_hash: "df093d96"
translator: agent
reviewed_by: ""
---

Ogni nuova equazione abbassa la dimensione al più di uno. Il **teorema dell'altezza di Krull** lo dice in modo preciso.

::: theorem thm:kpit-height (Teorema dell'altezza di Krull)
Sia $A$ un anello noetheriano, $I = (x_1, \dots, x_n)$ e $\mathfrak{p}$ un primo minimale sopra $I$. Allora $\operatorname{ht}(\mathfrak{p}) \le n$. In particolare $\operatorname{ht}(I) \le n$ quando $I \neq A$.
:::

::: proof
Procediamo per induzione su $n$. Per $n = 0$ il primo $\mathfrak{p}$ è minimale, di altezza $0$, e il caso $n = 1$ è il @thm:kpit-principal. Sia $n \ge 2$. Come in quella dimostrazione, possiamo sostituire $A$ con $A_{\mathfrak{p}}$ e supporre che $A$ sia locale con ideale massimale $\mathfrak{p}$. Allora $\mathfrak{p}$ è l'unico primo che contiene $I$.

*Un primo immediatamente sotto $\mathfrak{p}$.* Sia $\mathfrak{q} \subsetneq \mathfrak{p}$ un primo tale che tra $\mathfrak{q}$ e $\mathfrak{p}$ non ci siano altri primi. Mostriamo che $\operatorname{ht}(\mathfrak{q}) \le n - 1$. Questo basta. Sia $\mathfrak{p}_0 \subsetneq \dots \subsetneq \mathfrak{p}_s = \mathfrak{p}$ una catena con $s \ge 1$. L'insieme dei primi $\mathfrak{q}$ tali che $\mathfrak{p}_{s - 1} \subseteq \mathfrak{q} \subsetneq \mathfrak{p}$ è non vuoto e ha un elemento massimale poiché $A$ è noetheriano. Tra questo elemento e $\mathfrak{p}$ non ci sono altri primi, e la sua altezza è almeno $s - 1$. Dunque $s - 1 \le n - 1$.

*Il cambio di generatori.* Poiché $\mathfrak{p}$ è minimale sopra $I$, un generatore sta fuori da $\mathfrak{q}$, diciamo $x_n$. L'unico primo che contiene $\mathfrak{q} + (x_n)$ è $\mathfrak{p}$, quindi $\operatorname{rad}(\mathfrak{q} + (x_n)) = \mathfrak{p}$. Per la @prop:nart-radical-power esiste $r \ge 1$ tale che $\mathfrak{p}^r \subseteq \mathfrak{q} + (x_n)$. Dunque per $i < n$,
$$ x_i^r = y_i + a_i x_n , \qquad y_i \in \mathfrak{q} , \ a_i \in A . $$ {#eq:kpit-change}
Poniamo $J = (y_1, \dots, y_{n - 1}) \subseteq \mathfrak{q}$. Un primo che contiene $J$ e $x_n$ contiene ogni $x_i^r$, quindi contiene $I$, quindi è uguale a $\mathfrak{p}$.

*L'induzione.* In $A/J$ il primo $\mathfrak{p}/J$ è dunque minimale sopra l'ideale principale generato dalla classe di $x_n$. Per il @thm:kpit-principal la sua altezza è al più $1$. Contiene strettamente $\mathfrak{q}/J$, quindi $\mathfrak{q}/J$ ha altezza $0$, cioè $\mathfrak{q}$ è minimale sopra $J$. Poiché $J$ ha $n - 1$ generatori, l'induzione dà $\operatorname{ht}(\mathfrak{q}) \le n - 1$.
:::

::: lean thm:kpit-height
:::

Il trucco dell'@eq:kpit-change sostituisce $x_1, \dots, x_{n - 1}$ con elementi $y_i$ di $\mathfrak{q}$, mentre $\mathfrak{p}$ resta l'unico primo sopra $(y_1, \dots, y_{n - 1}, x_n)$. Per esempio, sia $A = k[x, y]_{(x, y)}$, $\mathfrak{p} = (x, y)$ e $\mathfrak{q} = (y^2 - x^3)$, un primo immediatamente sotto $\mathfrak{p}$, con generatori $x_1 = y$ e $x_2 = x$. Allora $x \notin \mathfrak{q}$, e $y^2 = (y^2 - x^3) + x^2 \cdot x$ è l'@eq:kpit-change con $r = 2$. Dunque $y_1 = y^2 - x^3$, e $\mathfrak{q}$ è minimale sopra questo unico elemento. Perciò $\operatorname{ht}(\mathfrak{q}) \le 1$ e $\operatorname{ht}(\mathfrak{p}) \le 2$.

La @fig:kpit-cutting mostra la geometria. Su un campo algebricamente chiuso, ogni equazione abbassa la dimensione di una componente al più di uno.

::: figure fig:kpit-cutting {fig=a7-kpit-cutting width=0.9}
Un solido tagliato dalle equazioni. In (a) un blocco pieno in $\mathbb{R}^3$, di dimensione $3$. In (b) l'equazione $z = x^2 + y^2$ lo riduce a una superficie, e in (c) la seconda equazione $z = 1$ la riduce a una circonferenza. Per il @thm:kpit-height ogni primo minimale sopra $n$ elementi ha altezza al più $n$.
:::

## Gli anelli locali hanno dimensione finita

Sia $(A, \mathfrak{m}, k)$ un anello locale noetheriano. Ogni catena di primi si prolunga fino ad avere $\mathfrak{m}$ come ultimo termine, quindi $\dim A = \operatorname{ht}(\mathfrak{m})$. Il numero minimo di generatori di $\mathfrak{m}$ è $\dim_k \mathfrak{m}/\mathfrak{m}^2$, per la @prop:jrad-minimal-generators.

::: corollary cor:kpit-local-finite (Gli anelli locali hanno dimensione finita)
1. Un anello locale noetheriano $(A, \mathfrak{m}, k)$ soddisfa
$$ \dim A \le \dim_k \mathfrak{m}/\mathfrak{m}^2 < \infty . $$ {#eq:kpit-embedding-bound}
2. Ogni primo $\mathfrak{p}$ di un anello noetheriano ha altezza finita, al più il numero di generatori di $\mathfrak{p}$.
:::

::: lean cor:kpit-local-finite
:::

La dimostrazione è l'@exr:kpit-local-finite. Il Capitolo 1 lo aveva promesso. La dimensione di un anello noetheriano può comunque essere infinita, come mostra l'esempio di Nagata nella @sec:kpit-examples. Per $k[x, y]$ localizzato in $(x, y)$ entrambi i membri dell'@eq:kpit-embedding-bound valgono $2$. Per la cuspide, $A = k[x, y]_{(x, y)}/(y^2 - x^3)$, il primo membro è $1$ e il secondo è $2$, poiché $y^2 - x^3 \in \mathfrak{m}^2$. Il Capitolo 11 studia gli anelli locali in cui vale l'uguaglianza, cioè gli anelli locali regolari.

::: check chk:kpit-height
1. Sia $\mathfrak{p}$ un primo di $k[x_1, \dots, x_5]$ minimale sopra $(f, g)$. Quali altezze può avere $\mathfrak{p}$?
2. Nella dimostrazione, perché almeno un generatore $x_i$ sta fuori da $\mathfrak{q}$?
:::
