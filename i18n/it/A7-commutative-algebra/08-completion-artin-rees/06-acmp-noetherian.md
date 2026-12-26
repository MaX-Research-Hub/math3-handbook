---
title: I completamenti sono noetheriani
source: content/A7-commutative-algebra/08-completion-artin-rees/06-acmp-noetherian.md
source_hash: "5e46f3f3"
translator: agent
reviewed_by: ""
---

L'anello $\hat{A}$ può essere molto più grande di $A$: $\mathbb{Z}_p$ e $k[[x]]$ sono non numerabili, anche quando $k$ è finito. I loro ideali sono comunque finitamente generati quando $A$ è noetheriano. La dimostrazione esamina i termini di grado più basso degli elementi, come la dimostrazione del teorema della base in A4 esamina i termini direttori.

## L'anello graduato associato

Per un ideale $\mathfrak{a}$ di un anello $R$, i quozienti di potenze successive formano l'anello graduato
$$ \operatorname{gr}_{\mathfrak{a}}(R) = \bigoplus_{n \ge 0} \mathfrak{a}^n/\mathfrak{a}^{n+1} . $$ {#eq:acmp-graded}
Il prodotto delle classi di $a \in \mathfrak{a}^m$ e $b \in \mathfrak{a}^n$ è la classe di $ab$ in $\mathfrak{a}^{m+n}/\mathfrak{a}^{m+n+1}$. Non dipende dalla scelta di $a$ e $b$. Un elemento $f \in \mathfrak{a}^d$ con $f \notin \mathfrak{a}^{d+1}$ ha la **forma iniziale** $\operatorname{in}(f)$, la sua classe in grado $d$. Per $R = k[x, y]$ e $\mathfrak{a} = (x, y)$, l'anello è di nuovo $k[x, y]$, e $\operatorname{in}(f)$ è formata dai termini di grado più basso. Il Capitolo 9 studia questo anello.

::: lemma lem:acmp-graded (Dall'anello graduato all'anello)
Sia $\mathfrak{a}$ un ideale di un anello $R$ tale che $R$ sia $\mathfrak{a}$-adicamente completo. Se $\operatorname{gr}_{\mathfrak{a}}(R)$ è noetheriano, allora $R$ è noetheriano.
:::

::: proof
Sia $J \neq 0$ un ideale di $R$. Poiché $R$ è completo, $\bigcap \mathfrak{a}^n = 0$, quindi ogni $f \in J$ non nullo ha una forma iniziale. Poiché $\operatorname{gr}_{\mathfrak{a}}(R)$ è noetheriano, l'ideale generato da tutte queste forme è generato da un numero finito di esse, $\operatorname{in}(f_1), \dots, \operatorname{in}(f_s)$ con $f_i \in J$. Sia $d_i$ il grado di $\operatorname{in}(f_i)$ e poniamo $\mathfrak{a}^j = R$ per $j < 0$. Mostriamo che $J = (f_1, \dots, f_s)$.

Per cominciare, sia $g \in J \cap \mathfrak{a}^n$. La classe di $g$ in grado $n$ è $0$ oppure $\operatorname{in}(g)$. Quindi è una somma $\sum c_i \operatorname{in}(f_i)$, dove possiamo prendere i $c_i$ di grado $n - d_i$, con $c_i = 0$ se $n < d_i$. Sollevando i $c_i$ a elementi $u_i \in \mathfrak{a}^{n - d_i}$, con $u_i = 0$ se $n < d_i$, otteniamo
$$ g - \sum_i u_i f_i \in J \cap \mathfrak{a}^{n+1} . $$ {#eq:acmp-correct}

Ora sia $f \in J$. Partiamo da $g_0 = f \in \mathfrak{a}^0$ e applichiamo l'@eq:acmp-correct per $n = 0, 1, 2, \dots$. Otteniamo $u_{i,n} \in \mathfrak{a}^{n - d_i}$ con $g_{n+1} = g_n - \sum_i u_{i,n} f_i \in \mathfrak{a}^{n+1}$. Poiché $R$ è completo, la somma $h_i = \sum_n u_{i,n}$ converge: $h_i$ è l'elemento di $R$ tale che
$$ h_i \equiv \sum_{n < m + d_i} u_{i,n} \pmod{\mathfrak{a}^m} \qquad \text{per ogni } m \ge 0 . $$
Per ogni $m$, modulo $\mathfrak{a}^m$ l'elemento $f - \sum_i h_i f_i$ coincide con $g_n$ per ogni $n$ sufficientemente grande, quindi appartiene a $\mathfrak{a}^m$. Dunque $f - \sum_i h_i f_i \in \bigcap \mathfrak{a}^m = 0$.
:::

::: lean lem:acmp-graded
:::

::: theorem thm:acmp-noetherian (I completamenti sono noetheriani)
Sia $A$ un anello noetheriano e $I$ un ideale di $A$. Allora il completamento $I$-adico $\hat{A}$ è un anello noetheriano.
:::

::: proof
Sia $\mathfrak{a} = I\hat{A}$. Per la @prop:acmp-complete, $\hat{A}$ è $\mathfrak{a}$-adicamente completo, e $\hat{A}/\mathfrak{a}^n \cong A/I^n$ per ogni $n$. Questi isomorfismi sono compatibili, quindi $\mathfrak{a}^n/\mathfrak{a}^{n+1} \cong I^n/I^{n+1}$, e $\operatorname{gr}_{\mathfrak{a}}(\hat{A}) \cong \operatorname{gr}_I(A)$. Sia $I = (a_1, \dots, a_s)$. Le classi degli $a_i$ in $I/I^2$ generano $\operatorname{gr}_I(A)$ come algebra su $A/I$. Quindi $\operatorname{gr}_I(A)$ è un quoziente di $(A/I)[x_1, \dots, x_s]$. Questo anello è noetheriano per il teorema della base di Hilbert (@thm:noeth-hilbert-basis, @cor:noeth-polynomials). Ora il @lem:acmp-graded si applica a $R = \hat{A}$.
:::

::: lean thm:acmp-noetherian
:::

::: corollary cor:acmp-power-series (Gli anelli di serie formali sono noetheriani)
Se $A$ è un anello noetheriano, allora $A[[x_1, \dots, x_n]]$ è noetheriano. In particolare $k[[x_1, \dots, x_n]]$ è noetheriano per ogni campo $k$, e l'anello $\mathbb{Z}_p$ degli interi $p$-adici è noetheriano.
:::

::: proof
Per la @prop:acmp-power-series l'anello $A[[x_1, \dots, x_n]]$ è un completamento di $A[x_1, \dots, x_n]$, che è noetheriano per il @cor:noeth-polynomials. L'anello $\mathbb{Z}_p$ è il completamento di $\mathbb{Z}$ rispetto a $(p)$.
:::

::: lean cor:acmp-power-series
:::

Ogni completamento di un anello noetheriano è un quoziente di un anello di serie formali. Sia $I = (a_1, \dots, a_s)$. L'applicazione $A[x_1, \dots, x_s] \to A$ con $x_i \mapsto a_i$ è suriettiva e rende $A$ un modulo finitamente generato su $A[x_1, \dots, x_s]$, e $(x_1, \dots, x_s)^n A = I^n$. Per il punto 1 del @thm:acmp-exact, l'applicazione tra i completamenti $A[[x_1, \dots, x_s]] \to \hat{A}$ è suriettiva. Quindi gli elementi di $\hat{A}$ sono le serie formali in $a_1, \dots, a_s$ con coefficienti in $A$. Per $A = \mathbb{Z}$ e $I = (p)$ si ottiene $\mathbb{Z}_p \cong \mathbb{Z}[[x]]/(x - p)$ (@exr:acmp-zp-power-series).

::: example ex:acmp-graded-z5 (Due anelli con anelli graduati simili)
Per $R = \mathbb{Z}_5$ e $\mathfrak{a} = (5)$, l'anello $\operatorname{gr}_{\mathfrak{a}}(R)$ è $\mathbb{F}_5[x]$, dove $x$ è la classe di $5$ in $\mathfrak{a}/\mathfrak{a}^2$. L'anello $\mathbb{F}_5[[x]]$ con $\mathfrak{a} = (x)$ ha lo stesso anello graduato. In entrambi gli anelli un elemento è una successione di cifre di $\mathbb{F}_5$, e solo i riporti in $\mathbb{Z}_5$ li distinguono. In $\mathbb{Z}_5$ si ha $5 \cdot 1 \neq 0$, mentre $5 \cdot 1 = 0$ in $\mathbb{F}_5[[x]]$. Un ideale di $\mathbb{F}_5[x]$ generato da elementi omogenei è $0$ oppure $(x^d)$. Per la dimostrazione del @lem:acmp-graded, un ideale non nullo di $\mathbb{Z}_5$ è $(f)$, dove $\operatorname{in}(f)$ ha un certo grado $d$. Allora $f = 5^du$ con $5 \nmid u$, quindi $u$ è invertibile e l'ideale è $(5^d)$. Allo stesso modo ogni ideale non nullo di $\mathbb{F}_5[[x]]$ è $(x^d)$.
:::

::: check chk:acmp-noetherian
1. Trova $\operatorname{in}(f)$ per $f = 50$ in $\mathbb{Z}$ con $\mathfrak{a} = (5)$, e per $f = y^2 - x^2 - x^3$ in $k[x, y]$ con $\mathfrak{a} = (x, y)$.
2. Dimostra che $\operatorname{in}(f)\operatorname{in}(g)$ può essere $0$ per $f$ e $g$ non nulli. Usa $A = k[x]/(x^2)$ e $\mathfrak{a} = (x)$.
3. Il completamento di $k[x, y]/(xy)$ rispetto a $(x, y)$ è noetheriano? È un dominio?
:::
