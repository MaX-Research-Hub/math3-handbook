---
title: Insiemi chiusi, punti di accumulazione e punti isolati
source: content/N3-real-analysis/02-open-closed/03-mtop-closed-sets.md
source_hash: "ae15ccfc"
translator: agent
reviewed_by: ""
---

::: definition def:mtop-closed-set (Insieme chiuso)
Un insieme $F \subseteq X$ è un **insieme chiuso** di $X$ quando il suo complementare $X \setminus F$ è aperto. Diciamo allora anche che $F$ è **chiuso** in $X$.
:::

::: lean def:mtop-closed-set
:::

L'intervallo $[a, b]$ è un insieme chiuso di $\mathbb{R}$, poiché il suo complementare è l'unione degli insiemi aperti $(-\infty, a)$ e $(b, \infty)$. Ogni palla chiusa $\overline{B}(x, r)$ è un insieme chiuso. Se $d(x, y) > r$, allora la palla di centro $y$ e raggio $s = d(x, y) - r$ non incontra $\overline{B}(x, r)$: un punto $z$ con $d(y, z) < s$ soddisfa $d(x, z) \ge d(x, y) - d(y, z) > r$. Lo stesso ragionamento vale per $r = 0$, quindi ogni insieme $\{x\}$ con un solo punto è chiuso.

Aperto e chiuso non sono opposti. L'intervallo $[0, 1)$ non è né aperto né chiuso in $\mathbb{R}$. Gli insiemi $\emptyset$ e $X$ sono sia aperti sia chiusi, e nella metrica discreta ogni insieme lo è, poiché il suo complementare è aperto. Passando ai complementari nel @thm:mtop-open-set-algebra, con le regole di De Morgan (@prop:sets-de-morgan-families), si ottengono le regole per gli insiemi chiusi.

::: corollary cor:mtop-closed-set-algebra (Intersezioni e unioni di insiemi chiusi)
Gli insiemi $\emptyset$ e $X$ sono chiusi. L'intersezione di qualsiasi famiglia di insiemi chiusi è chiusa, e l'unione di un numero finito di insiemi chiusi è chiusa.
:::

::: lean cor:mtop-closed-set-algebra
:::

Anche qui «finito» è essenziale: gli intervalli chiusi $[1/n, 1]$ hanno unione $(0, 1]$, che non contiene il proprio punto di accumulazione $0$. Ogni insieme finito è chiuso, come unione finita di insiemi con un solo punto.

## Insiemi chiusi e limiti

L'intervallo chiuso $[0, 1]$ contiene i limiti delle proprie successioni, ed è questa la proprietà che la definizione tramite complementari cattura.

::: theorem thm:mtop-closed-sequential (Gli insiemi chiusi contengono i loro limiti)
Un insieme $F \subseteq X$ è chiuso esattamente quando ha questa proprietà: se $x_n \in F$ per ogni $n$ e $x_n \to x$ in $X$, allora $x \in F$.
:::

::: proof
Sia $F$ chiuso e sia $x_n \in F$ con $x_n \to x$. Supponiamo $x \notin F$. Il complementare di $F$ è aperto, quindi qualche palla $B(x, r)$ non incontra $F$. Ma $x_n \in B(x, r)$ per $n$ abbastanza grande, e $x_n \in F$. Questa è una contraddizione, quindi $x \in F$.

Viceversa, supponiamo che $F$ abbia la proprietà e sia $x \notin F$. Dimostriamo che esiste una palla centrata in $x$ che non incontra $F$. In caso contrario, ogni palla $B(x, 1/n)$ contiene un punto $x_n$ di $F$. Allora $d(x_n, x) < 1/n$, quindi $x_n \to x$, e la proprietà dà $x \in F$, una contraddizione. Dunque il complementare di $F$ è aperto e $F$ è chiuso.
:::

::: lean thm:mtop-closed-sequential
:::

Il teorema trasforma una questione su tutti i punti del complementare in una questione su successioni, e la seconda forma è spesso più facile da verificare (@fig:mtop-closed-limit). Che un insieme sia chiuso può dipendere dalla metrica, come mostra l'esempio seguente.

::: figure fig:mtop-closed-limit {fig=n3-mtop-closed-limit width=0.55}
Un insieme chiuso $F$ del piano, con il bordo disegnato in tratto continuo poiché appartiene a $F$. Una successione $x_n$ in $F$ converge al punto $x$ del bordo, e $x$ appartiene a $F$. Un punto $y$ esterno a $F$ ha intorno a sé una palla che non incontra $F$.
:::

::: example ex:mtop-closed-depends (Un insieme chiuso per una metrica e non per un'altra)
Sia $F$ l'insieme delle funzioni continue $f$ su $[0, 1]$ con $f(0) = 0$. Con la distanza uniforme $d_\infty$, l'insieme $F$ è chiuso. Se $f_n \in F$ e $d_\infty(f_n, f) \to 0$, allora $|f(0)| = |f(0) - f_n(0)| \le d_\infty(f_n, f) \to 0$, quindi $f(0) = 0$. Con la distanza $d_1$, cioè la distanza $L^1$ della @prop:ms-l1-distance, l'insieme $F$ non è chiuso. Le funzioni $f_n(x) = \min(nx, 1)$ appartengono a $F$, mentre la costante $1$ no. L'area tra i loro grafici è un triangolo, quindi $d_1(f_n, 1) = \tfrac{1}{2n} \to 0$.
:::

## Punti di accumulazione e punti isolati

::: definition def:mtop-limit-point (Punto di accumulazione)
Sia $A \subseteq X$. Un punto $x \in X$ è un **punto di accumulazione** di $A$ quando ogni palla $B(x, r)$ contiene un punto di $A$ diverso da $x$.
:::

::: lean def:mtop-limit-point
:::

::: definition def:mtop-isolated-point (Punto isolato)
Un punto $a \in A$ è un **punto isolato** di $A$ quando qualche palla $B(a, r)$ non contiene punti di $A$ diversi da $a$.
:::

::: lean def:mtop-isolated-point
:::

Un punto di accumulazione di $A$ può non appartenere ad $A$, e un punto di $A$ è o un punto di accumulazione di $A$ o un punto isolato di $A$. In $\mathbb{R}$, ogni punto di $[0, 1]$ è un punto di accumulazione di $(0, 1)$. Ogni punto di $\mathbb{Z}$ è un punto isolato di $\mathbb{Z}$, e $\mathbb{Z}$ non ha punti di accumulazione. Ogni numero reale è un punto di accumulazione di $\mathbb{Q}$. Nella metrica discreta nessun insieme ha punti di accumulazione.

::: example ex:mtop-limit-isolated (Punti di accumulazione e punti isolati di un insieme)
Sia $A = [0, 1) \cup \{2\} \cup \{ 4 - \tfrac1n : n \ge 1 \}$ in $\mathbb{R}$. I punti di accumulazione di $A$ sono i punti di $[0, 1]$ e il punto $4$. I punti isolati di $A$ sono $2$ e i punti $3, 3\tfrac12, 3\tfrac23, \dots$ (@fig:mtop-limit-isolated). Il punto $1$ e il punto $4$ sono punti di accumulazione che non appartengono ad $A$.
:::

::: figure fig:mtop-limit-isolated {fig=n3-mtop-limit-isolated width=0.85}
L'insieme $A = [0, 1) \cup \{2\} \cup \{ 4 - 1/n : n \ge 1 \}$ sulla retta. I suoi punti di accumulazione sono i punti di $[0, 1]$ e il punto $4$, disegnati sotto la retta. I suoi punti isolati, disegnati come punti pieni, sono $2$ e i punti $4 - 1/n$, che si addensano verso $4$.
:::

::: proposition prop:mtop-limit-point-sequence (Punti di accumulazione tramite successioni)
Per $A \subseteq X$ e $x \in X$ le seguenti condizioni sono equivalenti:

1. $x$ è un punto di accumulazione di $A$;
2. esiste una successione di punti di $A \setminus \{x\}$ che converge a $x$;
3. ogni palla di centro $x$ contiene infiniti punti di $A$.
:::

::: proof
Da 1 a 2: scegliamo $a_n \in A \cap B(x, 1/n)$ con $a_n \ne x$; allora $a_n \to x$. Da 2 a 3: sia $a_n \to x$ con $a_n \in A \setminus \{x\}$ e sia $r > 0$. Se $B(x, r)$ contenesse solo un numero finito di punti di $A$, i numeri positivi $d(a_n, x)$ assumerebbero solo un numero finito di valori e non potrebbero tendere a 0. Da 3 a 1: una palla con infiniti punti di $A$ ne contiene almeno uno diverso da $x$.
:::

::: lean prop:mtop-limit-point-sequence
:::

Per il @thm:mtop-closed-sequential e il punto 2, un insieme chiuso contiene tutti i suoi punti di accumulazione. Viceversa, un insieme $F$ che contiene i suoi punti di accumulazione è chiuso: se $x_n \in F$ e $x_n \to x$, allora o $x_n = x$ per qualche $n$, oppure $x$ è un punto di accumulazione di $F$ per il punto 2. In entrambi i casi $x \in F$. Dunque un insieme è chiuso esattamente quando contiene tutti i suoi punti di accumulazione. Questa fu la prima definizione di insieme chiuso, data da Cantor nel 1884 per insiemi di numeri.

::: check chk:mtop-closed-sets
1. Quali tra gli insiemi $\mathbb{Z}$, $\{1/n : n \ge 1\}$ e $\{0\} \cup \{1/n : n \ge 1\}$ sono chiusi in $\mathbb{R}$? Trova i punti di accumulazione di ciascuno.
2. Dimostra che la circonferenza unitaria $\{ x \in \mathbb{R}^2 : x_1^2 + x_2^2 = 1 \}$ è chiusa nel piano, usando le successioni.
3. In $\ell^\infty$, dimostra che l'insieme delle successioni con $x_k \ge 0$ per ogni $k$ è chiuso.
:::
