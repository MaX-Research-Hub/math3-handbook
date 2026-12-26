---
title: Algebre di Banach
source: content/N7-functional-analysis/11-banach-algebras/02-gelf-algebras.md
source_hash: "d7d61dd1"
translator: agent
reviewed_by: ""
---

L'algebra di Wiener, gli operatori su uno spazio di Banach e le funzioni continue su uno spazio compatto hanno la stessa struttura: una norma completa e un prodotto che la norma controlla. Questa sezione definisce questa struttura e le estende lo spettro e la formula di Gelfand del Capitolo 8.

::: definition def:gelf-banach-algebra (Algebra di Banach)
Un'**algebra di Banach** è uno spazio di Banach complesso $A$ con un prodotto $(a, b) \mapsto a b$ associativo e bilineare che soddisfa
$$ \lVert a b \rVert \le \lVert a \rVert \, \lVert b \rVert \qquad (a, b \in A) . $$
Un'unità di $A$ è un elemento $1$ tale che $1 a = a 1 = a$ per ogni $a$ e $\lVert 1 \rVert = 1$. L'algebra è commutativa se $a b = b a$ per ogni $a, b$. Un elemento $a$ è invertibile se $a b = b a = 1$ per qualche $b \in A$, e il suo inverso è $a^{-1}$.
:::

::: lean def:gelf-banach-algebra
:::

Un'unità è unica: se $1$ e $1'$ sono unità, allora $1 = 1 \cdot 1' = 1'$. La disuguaglianza rende continuo il prodotto: $\lVert a b - a' b' \rVert \le \lVert a - a' \rVert \lVert b \rVert + \lVert a' \rVert \lVert b - b' \rVert$. In questo capitolo ogni algebra di Banach ha un'unità, salvo avviso contrario. Una sottoalgebra chiusa di $A$ che contiene $1$ è a sua volta un'algebra di Banach.

## Quattro esempi

1. Per uno spazio di Banach $X \ne \{0\}$, gli operatori limitati $B(X)$ con la norma operatore e il prodotto $S T = S \circ T$ formano un'algebra di Banach con unità $I$. La disuguaglianza $\lVert S T \rVert \le \lVert S \rVert \lVert T \rVert$ segue dalla definizione di norma operatore. Se $\dim X \ge 2$, allora $B(X)$ non è commutativa.
2. Per uno spazio compatto di Hausdorff $K$, le funzioni continue $C(K)$ con la norma del sup e il prodotto puntuale formano un'algebra di Banach commutativa. L'unità è la funzione costante $1$, e $\lVert f g \rVert_\infty \le \lVert f \rVert_\infty \lVert g \rVert_\infty$.
3. Lo spazio $\ell^1(\mathbb{Z})$ con la convoluzione
$$ (x * y)_n = \sum_{k \in \mathbb{Z}} x_k \, y_{n - k} $$ {#eq:gelf-convolution}
è un'algebra di Banach commutativa. La stima della Sezione 11.1 dà $\lVert x * y \rVert_1 \le \lVert x \rVert_1 \lVert y \rVert_1$. L'unità è $e_0$, e $e_m * e_n = e_{m + n}$. L'applicazione $x \mapsto \sum_n x_n e^{i n t}$ è una biiezione lineare di $\ell^1(\mathbb{Z})$ su $W$ che conserva la norma, e per l'@eq:gelf-product manda $x * y$ nel prodotto delle funzioni. Quindi $W$ e $\ell^1(\mathbb{Z})$ sono la stessa algebra di Banach. Le successioni con $x_n = 0$ per $n < 0$ formano una sottoalgebra chiusa $\ell^1(\mathbb{N})$, poiché per queste la somma nell'@eq:gelf-convolution è solo su $0 \le k \le n$.
4. Sia $\overline{\mathbb{D}}$ il disco unitario chiuso. L'algebra del disco $\mathcal{A}(\mathbb{D})$ è la chiusura dei polinomi in $C(\overline{\mathbb{D}})$. È una sottoalgebra chiusa di $C(\overline{\mathbb{D}})$ che contiene $1$, quindi è un'algebra di Banach commutativa.

La @fig:gelf-algebras mostra i quattro esempi commutativi, ciascuno con lo spazio compatto che la Sezione 11.3 gli associa. Per $\ell^1(\mathbb{Z})$ questo spazio è la circonferenza, mentre per $\ell^1(\mathbb{N})$ e $\mathcal{A}(\mathbb{D})$ è il disco chiuso.

::: figure fig:gelf-algebras {fig=n7-gelf-algebras width=0.95}
Quattro algebre di Banach commutative e i loro spazi dei caratteri: $C(K)$ con uno spazio compatto $K$, qui un intervallo chiuso; $\ell^1(\mathbb{Z})$ con la circonferenza unitaria; $\ell^1(\mathbb{N})$ e l'algebra del disco, ciascuna con il disco unitario chiuso. In ogni riquadro il punto evidenziato è un carattere.
:::

## Elementi invertibili

Sia $G(A)$ l'insieme degli elementi invertibili di $A$. Se $a, b \in G(A)$, allora $a b \in G(A)$, con inverso $b^{-1} a^{-1}$. La serie di Neumann (@prop:cmap-neumann) funziona in ogni algebra di Banach.

::: proposition prop:gelf-units-open (Gli elementi invertibili formano un insieme aperto)
1. Se $\lVert a \rVert < 1$, allora $1 - a$ è invertibile, $(1 - a)^{-1} = \sum_{n=0}^{\infty} a^n$, e $\lVert (1 - a)^{-1} \rVert \le 1/(1 - \lVert a \rVert)$.
2. Sia $a \in G(A)$ e $\lVert b - a \rVert < 1 / \lVert a^{-1} \rVert$. Allora $b \in G(A)$. Quindi $G(A)$ è aperto.
3. Nella parte 2, sia $q = \lVert a^{-1} \rVert \lVert b - a \rVert$. Allora $\lVert b^{-1} - a^{-1} \rVert \le \lVert a^{-1} \rVert \, q / (1 - q)$. Quindi l'applicazione $a \mapsto a^{-1}$ è continua su $G(A)$.
:::

::: proof
La parte 1 è la dimostrazione della @prop:cmap-neumann parola per parola, con $a$ al posto dell'operatore. Poiché $\lVert a^n \rVert \le \lVert a \rVert^n$, le somme parziali $s_N = \sum_{n \le N} a^n$ formano una successione di Cauchy, e $(1 - a) s_N = s_N (1 - a) = 1 - a^{N+1} \to 1$.

Per la parte 2, sia $c = a^{-1} (a - b)$. Allora $\lVert c \rVert \le q < 1$, e $b = a (1 - c)$ è un prodotto di due elementi invertibili, per la parte 1.

Per la parte 3, $b^{-1} = (1 - c)^{-1} a^{-1}$, quindi
$$ b^{-1} - a^{-1} = \big( (1 - c)^{-1} - 1 \big) a^{-1} = \sum_{n=1}^{\infty} c^n a^{-1} , $$
con norma al più $\sum_{n \ge 1} q^n \lVert a^{-1} \rVert = \lVert a^{-1} \rVert q / (1 - q)$.
:::

::: lean prop:gelf-units-open
:::

La palla della parte 2 può arrivare fino all'insieme degli elementi non invertibili. La @fig:gelf-units lo mostra nell'algebra delle matrici complesse $2 \times 2$ con la norma operatore, per $a = \operatorname{diag}(2, 1)$, dove $\lVert a^{-1} \rVert = 1$. Disegna il piano delle matrici reali simmetriche $\begin{pmatrix} 2 + s & t \\ t & 1 + s \end{pmatrix}$. La differenza rispetto ad $a$ ha autovalori $s \pm t$, quindi la palla è il quadrato $|s| + |t| < 1$. Le matrici non invertibili soddisfano $(2 + s)(1 + s) = t^2$, e questa curva tocca il quadrato in $s = -1$, $t = 0$.

::: figure fig:gelf-units {fig=n7-gelf-units width=0.6}
Il piano delle matrici simmetriche con diagonale $(2 + s, 1 + s)$ ed elementi $t$ fuori dalla diagonale. Il quadrato in ombra è la palla della parte 2 della @prop:gelf-units-open centrata in $\operatorname{diag}(2, 1)$. Le due curve formano l'insieme delle matrici non invertibili. Questo insieme tocca il quadrato in un vertice.
:::

## Lo spettro

Lo spettro è definito come nel Capitolo 8. Per $a \in A$, $\sigma(a)$ è l'insieme degli $z \in \mathbb{C}$ per cui $z - a$ non è invertibile, e $r(a) = \max \{ |z| : z \in \sigma(a) \}$ è il raggio spettrale. Per $A = B(X)$, un operatore è invertibile in $B(X)$ esattamente quando è una biiezione, per il teorema dell'inverso limitato (@thm:omap-bounded-inverse). Quindi $\sigma(T)$ è lo spettro della @def:sptr-spectrum. Su $\mathbb{C} \setminus \sigma(a)$ sia $R(z) = (z - a)^{-1}$.

L'@exr:sptr-gelfand-ring chiedeva i due risultati seguenti. Ora li dimostriamo. Le dimostrazioni delle Sezioni 8.4 e 8.5 si estendono con tre modifiche: $a$ al posto di $T$, $1$ al posto di $I$, e un funzionale $f \in A^*$ applicato a $R(z)$ al posto di $f(R(z) x)$.

::: proposition prop:gelf-spectrum (Lo spettro è compatto e non vuoto)
Per ogni $a \in A$, $\sigma(a)$ è un sottoinsieme compatto e non vuoto del disco $|z| \le \lVert a \rVert$.
:::

::: proof
Per $|z| > \lVert a \rVert$, scrivi $z - a = z (1 - a / z)$. È invertibile per la parte 1 della @prop:gelf-units-open. Per la parte 2, il complementare di $\sigma(a)$ è aperto. Quindi $\sigma(a)$ è chiuso e limitato, come nel @thm:sptr-closed-bounded, e la risolvente è continua per la parte 3.

L'identità della risolvente @prop:sptr-resolvent-identity vale con la stessa dimostrazione. Per $f \in A^*$, la parte 1 del @lem:sptr-cauchy-riemann vale per $g(z) = f(R(z))$, con $f(R(z)^2)$ al posto di $f(R(z)^2 x)$. Supponi che $\sigma(a)$ sia vuoto. Allora la dimostrazione del @thm:sptr-nonempty dà $f(a^{-1}) = 0$ per ogni $f \in A^*$. Qui $a^{-1} \ne 0$, poiché $a a^{-1} = 1 \ne 0$. Un funzionale normante (@exr:hahn-complex-real) dà un $f$ con $f(a^{-1}) = \lVert a^{-1} \rVert \ne 0$, e questa è una contraddizione.
:::

::: lean prop:gelf-spectrum
:::

::: proposition prop:gelf-radius (Formula di Gelfand)
Per ogni $a \in A$,
$$ r(a) = \lim_{n \to \infty} \lVert a^n \rVert^{1/n} = \inf_{n \ge 1} \lVert a^n \rVert^{1/n} . $$
:::

::: proof
La dimostrazione della @prop:sptr-polynomial-mapping dà $z^n \in \sigma(a^n)$ per $z \in \sigma(a)$, quindi $r(a)^n \le r(a^n) \le \lVert a^n \rVert$. Per l'altra stima, segui la dimostrazione del @thm:sptr-gelfand con $h(z) = z^{n+1} f(R(z))$ e $f \in A^*$. La media di $h$ su una circonferenza grande è $f(a^n)$, quindi $|f(a^n)| \le C_\rho \rho^{n+1} \lVert f \rVert$. Un funzionale normante con $f(a^n) = \lVert a^n \rVert$ e $\lVert f \rVert = 1$ dà $\lVert a^n \rVert \le C_\rho \rho^{n+1}$ per ogni $\rho > r(a)$.
:::

::: lean prop:gelf-radius
:::

Lo spettro dipende dall'algebra. In $C(\mathbb{T})$ la funzione $z$ ha inverso $\overline{z}$, e il suo spettro è $\mathbb{T}$. Nell'algebra del disco il suo spettro è $\overline{\mathbb{D}}$. La parte 3 dell'@exr:sptr-gelfand-ring ha mostrato questo fatto per la chiusura dei polinomi in $C(\mathbb{T})$, che è l'algebra del disco ristretta alla circonferenza, con il principio del modulo massimo. La Sezione 11.4 trova lo stesso effetto per $e_1$ in $\ell^1(\mathbb{Z})$ e in $\ell^1(\mathbb{N})$.

## Il teorema di Gelfand-Mazur

Un'algebra di Banach in cui ogni elemento non nullo è invertibile si dice algebra di Banach con divisione. Il risultato seguente è il **teorema di Gelfand-Mazur**.

::: theorem thm:gelf-mazur (Gelfand-Mazur)
Sia $A$ un'algebra di Banach con unità in cui ogni elemento non nullo è invertibile. Allora $A = \{ z 1 : z \in \mathbb{C} \}$.
:::

::: proof
Sia $a \in A$. Per la @prop:gelf-spectrum esiste $z \in \sigma(a)$. Allora $z - a$ non è invertibile, quindi $z - a = 0$ e $a = z 1$.
:::

::: lean thm:gelf-mazur
:::

Il teorema richiede scalari complessi. Sui numeri reali, $\mathbb{C}$ è un'algebra di Banach con divisione, di dimensione $2$. La Sezione 11.3 applica il teorema ai quozienti di un'algebra di Banach commutativa.

::: check chk:gelf-algebras
1. Sia $\lVert a \rVert < 1$. Dimostra che $\lVert (1 - a)^{-1} - 1 \rVert \le \lVert a \rVert / (1 - \lVert a \rVert)$.
2. Trova $\sigma(f)$ e $r(f)$ per $f(s) = s^2$ in $C[-1, 2]$, e verifica la formula di Gelfand.
3. Sia $N$ la matrice $2 \times 2$ con $1$ nel posto sopra la diagonale e $0$ altrove. Trova $\sigma(N)$, $r(N)$ e $\lVert N \rVert$ in $B(\mathbb{C}^2)$.
:::
