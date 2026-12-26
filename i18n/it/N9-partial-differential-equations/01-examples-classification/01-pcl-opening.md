---
title: Un'equazione, molte soluzioni
source: content/N9-partial-differential-equations/01-examples-classification/01-pcl-opening.md
source_hash: "709babf7"
translator: agent
reviewed_by: ""
---

L'equazione alle derivate parziali più semplice è $u_x = 0$ per una funzione $u(x, y)$ sul piano. Per ogni $y$ fissato la funzione $x \mapsto u(x, y)$ ha derivata $0$, quindi è costante. La costante può dipendere da $y$, quindi
$$ u(x, y) = g(y) $$
con una qualsiasi funzione $g$. La soluzione dell'equazione ordinaria $u' = 0$ ha una costante libera. Qui c'è una funzione libera. Per scegliere una soluzione devi dare $u$ su una curva che incontra ogni retta orizzontale, come l'asse $y$. I valori sull'asse $x$ non servono: sono tutti uguali e determinano solo $g(0)$. Il ragionamento richiede un dominio che ogni retta orizzontale incontra in un solo intervallo.

::: example ex:pcl-free-functions (Due funzioni libere)
Sia $u$ di classe $C^2$ sul piano con $u_{xx} = 0$. Per $y$ fissato la funzione $x \mapsto u(x, y)$ è affine, quindi $u(x, y) = x g(y) + h(y)$. I valori $h(y) = u(0, y)$ e $g(y) = u_x(0, y)$ sull'asse $y$ fissano $u$. Come regola pratica, un'equazione di ordine $m$ in due variabili ha $m$ funzioni libere di una variabile nella sua soluzione.
:::

Questa regola non è un teorema. La Sezione 1.5 mostra che $u$ e $u_y$ su una retta sono dati sbagliati per l'equazione di Laplace.

## Ordine e linearità

Per un [[multi-index|multi-indice]] $\alpha = (\alpha_1, \dots, \alpha_n)$ poni $D^\alpha u = \partial_{x_1}^{\alpha_1} \cdots \partial_{x_n}^{\alpha_n} u$ e $|\alpha| = \alpha_1 + \dots + \alpha_n$. Scrivi $D^k u$ per l'elenco di tutte le derivate $D^\alpha u$ con $|\alpha| = k$.

::: definition def:pcl-order-linear (Ordine, lineare, semilineare, quasilineare)
Sia $U \subseteq \mathbb{R}^n$ aperto e $m \ge 1$. Un'equazione alle derivate parziali su $U$ è un'equazione
$$ F(x, u, Du, \dots, D^m u) = 0 , \qquad x \in U , $$
per una funzione incognita $u$ su $U$, con una funzione data $F$. L'**ordine di un'equazione alle derivate parziali** è il più grande $m$ per cui compare una derivata di ordine $m$ di $u$. Una soluzione classica è una funzione $u \in C^m(U)$ per cui l'equazione vale in ogni punto di $U$.

1. L'equazione è lineare se ha la forma $\sum_{|\alpha| \le m} a_\alpha(x) D^\alpha u = f(x)$. È omogenea se inoltre $f = 0$.
2. È semilineare se ha la forma $\sum_{|\alpha| = m} a_\alpha(x) D^\alpha u + H(x, u, \dots, D^{m-1} u) = 0$.
3. È una **equazione quasilineare** se è lineare nelle derivate di ordine $m$: queste hanno coefficienti $a_\alpha(x, u, \dots, D^{m-1} u)$, e gli altri termini contengono derivate di ordine al più $m - 1$.
4. È completamente non lineare se non è quasilineare.
:::

::: lean def:pcl-order-linear
:::

Un'equazione lineare è semilineare, e un'equazione semilineare è quasilineare.

::: example ex:pcl-linearity (Quattro equazioni)
L'equazione $x u_{xx} + y^2 u_y = u$ è lineare, omogenea e di ordine $2$. L'equazione $u_t = u_{xx} + u^2$ è semilineare di ordine $2$, poiché il quadrato non contiene derivate di ordine $2$. L'equazione $u_t + u u_x = 0$ è quasilineare di ordine $1$ e non semilineare, poiché il coefficiente di $u_x$ contiene $u$. L'equazione $u_x^2 + u_y^2 = 1$ è completamente non lineare di ordine $1$.
:::

Scrivi un'equazione lineare come $Lu = f$. Se $Lu = f$ e $Lv = g$, allora $L(\alpha u + \beta v) = \alpha f + \beta g$ per tutte le costanti $\alpha$ e $\beta$. Quindi le soluzioni di $Lu = 0$ formano uno spazio vettoriale, e due soluzioni di $Lu = f$ differiscono per una soluzione di $Lu = 0$. Perciò un problema lineare ha al più una soluzione se dati nulli danno solo la soluzione $0$.

::: check chk:pcl-opening
1. Trova tutte le $u \in C^1(\mathbb{R}^2)$ con $u_y = 2y$. Quali dati sulla retta $y = x$ ne individuano una?
2. Quali sono l'ordine e la classe di $u_t + u_{xxx} + u u_x = 0$?
3. Le funzioni $u$ e $v$ risolvono $u_t + u u_x = 0$. Anche $u + v$ deve risolverla?
:::
