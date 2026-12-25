---
title: Rappresentabilità
source: content/F5-computability/09-incompleteness-theorems/03-ginc-representability.md
source_hash: "80ad7c49"
translator: agent
reviewed_by: ""
---

F2 ha affermato che ogni funzione calcolabile è rappresentabile in $\mathsf{Q}$ (@prop:inc-representability) e ha costruito su questa base il lemma diagonale. Questa sezione lo dimostra. Una definizione $\Sigma_1$ del grafo non basta: $\mathsf{Q}$ dimostra $\mathrm{Graph}_P(\bar{n}, \bar{m})$ per l'$m$ corretto, ma deve anche escludere ogni altro $y$, compresi gli elementi dei modelli non standard. Il trucco consiste nel chiedere il testimone minimo, e per farlo $\mathsf{Q}$ deve confrontare un elemento con un numerale.

Scriviamo $x \preceq y$ per la formula $\exists v \, (v + x = y)$. In $\mathfrak{N}$ dice $x \leq y$. La variabile $v$ sta a sinistra, dove gli assiomi Q4 e Q5 della @def:pa-robinson permettono di calcolare con un numerale a destra: $\mathsf{Q} \vdash a + \bar{n} = S^n(a)$ per ogni $n$, per induzione su $n$ fuori dalla teoria.

::: lemma lem:ginc-order (Confronto con numerali) {lean="none: Mathlib has no proof system for first order logic"}
Per ogni $n \in \mathbb{N}$:

1. $\mathsf{Q} \vdash x \preceq \bar{n} \to (x = \bar{0} \vee x = \bar{1} \vee \dots \vee x = \bar{n})$;
2. $\mathsf{Q} \vdash x \preceq \bar{n} \vee \bar{n} \preceq x$.
:::

::: proof
Lavoriamo in un modello di $\mathsf{Q}$ e usiamo l'induzione su $n$. Per la parte 1 con $n = 0$, sia $v + x = 0$. Se $x \neq 0$, allora $x = S(u)$ per Q3, e $v + S(u) = S(v + u) \neq 0$ per Q5 e Q1. Per il passo induttivo, sia $v + x = S(\bar{n})$. Se $x = 0$, abbiamo finito. Altrimenti $x = S(u)$, quindi $S(v + u) = S(\bar{n})$ e $v + u = \bar{n}$ per Q2. Per ipotesi $u$ è uno tra $\bar{0}, \dots, \bar{n}$, quindi $x$ è uno tra $\bar{1}, \dots, \overline{n + 1}$.

Per la parte 2 con $n = 0$, $x + 0 = x$ per Q4, quindi $\bar{0} \preceq x$. Per il passo induttivo, supponiamo $x \preceq \bar{n}$. Allora $x = \bar{k}$ con $k \leq n$ per la parte 1, e $\overline{n + 1 - k} + \bar{k} = \overline{n + 1}$ per la @prop:pa-numerals. Altrimenti $v + \bar{n} = x$. Se $v = 0$, allora $x = \bar{n}$ e $\bar{1} + x = \overline{n + 1}$. Se $v = S(u)$, allora $x = S^{n+1}(u) = u + \overline{n + 1}$, quindi $\overline{n + 1} \preceq x$.
:::

::: theorem thm:ginc-representability (Teorema di rappresentabilità) {lean="none: Mathlib has no proof system for first order logic"}
Ogni funzione calcolabile totale $f : \mathbb{N}^k \to \mathbb{N}$ è rappresentabile in $\mathsf{Q}$, e così ogni insieme decidibile $R \subseteq \mathbb{N}^k$ (@def:inc-representable).
:::

::: proof
Prendiamo $k = 1$; più argomenti non cambiano nulla. Per la @prop:ginc-graph, $f(n) = m$ esattamente quando $\mathfrak{N} \models \exists c \, \exists d \, \exists t \, \varphi[n, m]$ per una formula limitata $\varphi(x, y, c, d, t)$. Sia $\theta(x, y, w)$
$$ y < S(w) \wedge \exists c < S(w) \, \exists d < S(w) \, \exists t < S(w) \; \varphi(x, y, c, d, t) . $$
È limitata, e $f(n) = m$ esattamente quando $\theta(n, m, w)$ vale per un certo $w$, e in tal caso per ogni $w$ più grande. Sia
$$ \psi(x, y) = \exists w \, \bigl( \theta(x, y, w) \wedge \forall z \, (z \preceq w \to \forall u \, (\theta(x, u, z) \to u = y)) \bigr) . $$
Fissato $n$, sia $m = f(n)$ e sia $w_0$ un tale che $\theta(n, m, w_0)$ valga.

Per prima cosa, $\mathsf{Q} \vdash \psi(\bar{n}, \bar{m})$ con testimone $\bar{w}_0$. L'enunciato $\theta(\bar{n}, \bar{m}, \bar{w}_0)$ è vero e limitato, quindi $\mathsf{Q}$ lo dimostra (@prop:pa-delta-zero-absolute). Se $z \preceq \bar{w}_0$, allora $z = \bar{j}$ con $j \leq w_0$ per il @lem:ginc-order. Se $\theta(\bar{n}, u, \bar{j})$, allora $u < S(\bar{j})$, quindi $u = \bar{l}$ con $l \leq j$ per la @prop:pa-numerals. Per $l \neq m$ l'enunciato limitato $\theta(\bar{n}, \bar{l}, \bar{j})$ è falso, e $\mathsf{Q}$ lo confuta. Quindi $u = \bar{m}$.

In secondo luogo, $\mathsf{Q} \vdash \forall y \, (\psi(\bar{n}, y) \to y = \bar{m})$. Sia $\psi(\bar{n}, b)$ vera in un modello di $\mathsf{Q}$, con testimone $a$. Per il @lem:ginc-order, $\bar{w}_0 \preceq a$ oppure $a \preceq \bar{w}_0$. Nel primo caso, prendiamo $z = \bar{w}_0$ e $u = \bar{m}$: allora $\bar{m} = b$. Nel secondo caso, $a = \bar{j}$ per un certo $j \leq w_0$. Allora $\theta(\bar{n}, b, \bar{j})$ dà $b = \bar{l}$ con $l \leq j$, e $\theta(\bar{n}, \bar{l}, \bar{j})$ è vero, quindi $l = m$.

Per un insieme decidibile $R$, sia $\psi$ una formula che rappresenta la sua funzione indicatrice $\chi_R$. Allora $\psi(x, \bar{1})$ rappresenta $R$, poiché $\mathsf{Q} \vdash \bar{0} \neq \bar{1}$.
:::

Quindi il lemma diagonale di F2 (@thm:inc-diagonal), e tutto ciò che vi è stato costruito sopra, si fonda ora su dimostrazioni. La formula $\psi$ contiene già l'idea della sezione successiva. Chiede un testimone senza rivali sotto di sé, e il @lem:ginc-order permette a $\mathsf{Q}$ di confrontare i due.

Per una funzione calcolabile parziale la stessa $\psi$ dà meno. Quando $f(n)$ non è definita, $\mathsf{Q}$ non dimostra alcun $\psi(\bar{n}, \bar{m})$, ma non è nemmeno obbligata a confutarli.

::: check chk:ginc-representability
1. Perché $\mathsf{Q}$ dimostra $a + \bar{2} = S(S(a))$? Che cosa richiederebbe la stessa dimostrazione per $\bar{2} + a$?
2. Nella dimostrazione, perché $\theta$ contiene la congiunzione $y < S(w)$?
3. Usa il @lem:ginc-order per dimostrare che $\mathsf{Q} \vdash x \preceq \bar{2} \vee \bar{3} \preceq x$.
:::
