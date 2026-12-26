---
title: Insiemi densi e spazi separabili
source: content/N3-real-analysis/02-open-closed/05-mtop-dense.md
source_hash: "90a856a3"
translator: agent
reviewed_by: ""
---

N1 ha chiamato un insieme $D$ di numeri reali *denso* quando ogni intervallo $(x, y)$ contiene un punto di $D$ (@def:reals-dense), e ha dimostrato che $\mathbb{Q}$ è denso (@thm:reals-rationals-dense). In uno spazio metrico le palle prendono il posto degli intervalli.

::: definition def:mtop-dense (Insieme denso)
Un insieme $D \subseteq X$ è un **insieme denso** di $X$, oppure è **denso** in $X$, quando $\overline{D} = X$. In altre parole, ogni palla $B(x, r)$ di $X$ contiene un punto di $D$, e ogni punto di $X$ è limite di una successione di punti di $D$.
:::

::: lean def:mtop-dense
:::

Le tre formulazioni coincidono per la @def:mtop-closure e il @thm:mtop-closure-limits. Un insieme denso ci permette di raggiungere ogni punto di $X$ come limite di punti di un insieme più piccolo e più semplice. Un computer lavora con un insieme di questo tipo: memorizza i numeri razionali con forma binaria finita, che sono densi in $\mathbb{R}$.

::: definition def:mtop-separable (Spazio separabile)
Uno spazio metrico è **separabile** quando possiede un sottoinsieme denso numerabile.
:::

::: lean def:mtop-separable
:::

::: example ex:mtop-separable-spaces (Spazi separabili)
1. L'insieme $\mathbb{Q}^n$ dei punti a coordinate razionali è denso in $\mathbb{R}^n$ con $d_2$, ed è numerabile per la @prop:card-product-countable. Ogni scatola $(x_1 - \tfrac{r}{n}, x_1 + \tfrac{r}{n}) \times \dots \times (x_n - \tfrac{r}{n}, x_n + \tfrac{r}{n})$ contiene un punto di $\mathbb{Q}^n$, e questo sta in $B(x, r)$. Quindi $\mathbb{R}^n$ è separabile (@fig:mtop-dense-rationals).
2. Uno spazio discreto è separabile esattamente quando è numerabile. Ogni palla $B(x, \tfrac12) = \{x\}$ deve contenere un punto di un insieme denso, quindi l'unico sottoinsieme denso è l'intero spazio.
3. Lo spazio $\ell^1$ è separabile. Sia $D$ l'insieme delle successioni di numeri razionali con solo un numero finito di termini non nulli. Allora $D$ è numerabile per la @prop:card-countable-union, come unione su $N$ di copie di $\mathbb{Q}^N$. Dati $x \in \ell^1$ e $\varepsilon > 0$, scegliamo $N$ tale che $\sum_{k > N} |x_k| < \varepsilon/2$, e numeri razionali $q_k$ con $|x_k - q_k| < \varepsilon/(2N)$ per $k \le N$. La successione $q = (q_1, \dots, q_N, 0, 0, \dots)$ appartiene a $D$, e $d_1(x, q) < \varepsilon$.
4. Lo spazio $C[a, b]$ con $d_\infty$ è separabile. Per il teorema di approssimazione di Weierstrass (@thm:weierstrass-approximation), i polinomi sono densi. Un polinomio $c_0 + c_1 x + \dots + c_m x^m$ dista meno di $\varepsilon$ dal polinomio con coefficienti razionali $q_k$ se $\sum_k |c_k - q_k| M^k < \varepsilon$ con $M = \max(|a|, |b|, 1)$. I polinomi a coefficienti razionali formano un insieme numerabile.
:::

::: figure fig:mtop-dense-rationals {fig=n3-mtop-dense-rationals width=0.75}
A sinistra: i numeri razionali con denominatore fino a 8 nell'intervallo $[0, 1]$, disegnati come tacche. Ogni intervallo, per breve che sia, contiene un numero razionale. A destra: i punti a coordinate razionali con denominatore fino a 6 nel quadrato unitario, e un piccolo disco che ne contiene diversi.
:::

Non ogni spazio metrico è separabile, e lo spazio $\ell^\infty$ delle successioni limitate è il primo esempio di questo tipo.

::: theorem thm:mtop-linf-not-separable (Le successioni limitate non sono separabili)
Lo spazio $\ell^\infty$ non è separabile.
:::

::: proof
Sia $S$ l'insieme delle successioni i cui termini sono 0 o 1. Ciascuna appartiene a $\ell^\infty$, e per il ragionamento diagonale di Cantor $S$ è non numerabile (@thm:cantor-diagonal). Due successioni distinte $s$ e $t$ di $S$ differiscono in qualche posizione, quindi $d_\infty(s, t) = 1$. Così le palle $B(s, \tfrac12)$ per $s \in S$ sono a due a due disgiunte: un punto $x$ in $B(s, \tfrac12) \cap B(t, \tfrac12)$ darebbe $d_\infty(s, t) < 1$. Un sottoinsieme denso $D$ di $\ell^\infty$ ha un punto in ciascuna di queste palle. Palle diverse danno punti diversi, quindi $D$ è non numerabile.
:::

La dimostrazione mostra di più: uno spazio con un insieme non numerabile di punti a due a due a distanza almeno $\delta > 0$ non è separabile (@fig:mtop-linf-binary). In questo senso $\ell^\infty$ è molto più grande di $\ell^1$ e $C[a, b]$. Il Capitolo 4 dimostra che ogni spazio metrico compatto è separabile. Gli spazi separabili con una metrica completa sono l'ambiente di gran parte dell'analisi moderna e della teoria delle probabilità, sotto il nome di spazi polacchi [@kechris1995].

::: figure fig:mtop-linf-binary {fig=n3-mtop-linf-binary width=0.8}
Due successioni $s$ e $t$ di 0 e 1, con i primi dodici termini disegnati come punti. La palla $B(s, \tfrac12)$ di $\ell^\infty$ contiene le successioni i cui termini cadono nelle barre colorate attorno ai termini di $s$, e analogamente per $t$. In una posizione dove $s$ e $t$ differiscono, qui 3, 6 e 10, le barre non si sovrappongono, quindi le due palle sono disgiunte.
:::

::: check chk:mtop-dense
1. L'insieme dei numeri irrazionali è denso in $\mathbb{R}$? È denso l'insieme $\{ m/2^k : m \in \mathbb{Z}, k \ge 0 \}$?
2. Dimostra che l'insieme $c_{00}$ delle successioni con un numero finito di termini non nulli è denso in $\ell^1$ e non è denso in $\ell^\infty$.
3. In $\mathbb{Q}$ con la distanza 2-adica, $\mathbb{Z}$ è denso? Calcola $|\tfrac12 - n|_2$ per un intero $n$.
:::
