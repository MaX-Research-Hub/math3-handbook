---
title: "Le $C^*$-algebre"
source: content/N7-functional-analysis/11-banach-algebras/05-gelf-c-star.md
source_hash: "d4db8398"
translator: agent
reviewed_by: ""
---

La trasformata di Gelfand di $\ell^1(\mathbb{Z})$ non è suriettiva su $C(\mathbb{T})$, poiché una funzione continua può non avere una serie di Fourier assolutamente convergente. Inoltre la norma della trasformata è minore della norma di $\ell^1(\mathbb{Z})$ per la maggior parte degli elementi. Questa sezione aggiunge un'involuzione e trova le algebre per cui la trasformata è un'isometria su tutto $C(\Delta(A))$.

::: definition def:gelf-c-star (C\*-algebra)
Un'involuzione su un'algebra di Banach $A$ con unità è un'applicazione $a \mapsto a^*$ da $A$ a se stessa tale che
$$ (a + b)^* = a^* + b^* , \quad (z a)^* = \overline{z} \, a^* , \quad (a b)^* = b^* a^* , \quad a^{**} = a $$
per ogni $a, b \in A$ e $z \in \mathbb{C}$. Un'**algebra di Banach con involuzione** è un'algebra di Banach con unità e un'involuzione tale che $\lVert a^* \rVert = \lVert a \rVert$ per ogni $a$. Una **C\*-algebra** è un'algebra di Banach con involuzione in cui
$$ \lVert a^* a \rVert = \lVert a \rVert^2 \qquad (a \in A) . $$ {#eq:gelf-c-star}
:::

::: lean def:gelf-c-star
:::

Un elemento $a$ è autoaggiunto se $a^* = a$, normale se $a^* a = a a^*$, e unitario se $a^* a = a a^* = 1$. L'unità è autoaggiunta, poiché $1^*$ è un'unità: $1^* a = (a^* 1)^* = a$, e nello stesso modo $a 1^* = a$. Ogni $a$ si scrive come $a = h + i k$ con gli elementi autoaggiunti
$$ h = \tfrac12 (a + a^*) , \qquad k = \tfrac{1}{2 i} (a - a^*) . $$
Se $a$ è invertibile, allora $a^*$ è invertibile, con $(a^*)^{-1} = (a^{-1})^*$. Quindi $\sigma(a^*) = \{ \overline{z} : z \in \sigma(a) \}$.

## Esempi

1. Per uno spazio di Hilbert $H \ne \{0\}$, $B(H)$ con l'aggiunto di Hilbert $T \mapsto T^*$ del Capitolo 8 è una C\*-algebra. Le identità dell'involuzione valgono per il @thm:sptr-adjoint, che dà anche $\lVert T^* \rVert = \lVert T \rVert$ e $\lVert T^* T \rVert = \lVert T \rVert^2$.
2. Una sottoalgebra chiusa di $B(H)$ che contiene $I$ e contiene $T^*$ per ogni $T$ è una C\*-algebra, con la stessa norma e la stessa involuzione. Per esempio, per $T \in B(H)$ sia $C^*(T)$ la più piccola sottoalgebra chiusa di $B(H)$ che contiene $I$, $T$ e $T^*$. È la chiusura dell'insieme dei polinomi in $T$ e $T^*$.
3. Per uno spazio compatto di Hausdorff $K$, $C(K)$ con $f^* = \overline{f}$ è una C\*-algebra commutativa (@exr:gelf-c-star-ck).
4. Su $\ell^1(\mathbb{Z})$, $(x^*)_n = \overline{x_{-n}}$ definisce un'involuzione con $\lVert x^* \rVert_1 = \lVert x \rVert_1$. In termini di $W$, manda $f$ in $\overline{f}$. Quindi $\ell^1(\mathbb{Z})$ è un'algebra di Banach con involuzione. Non è una C\*-algebra (@exr:gelf-c-star-ck).

Nell'esempio 2, se $T$ è normale, allora ogni polinomio in $T$ e $T^*$ commuta con ogni altro, quindi $C^*(T)$ è commutativa. Gli elementi autoaggiunti, normali e unitari di $B(H)$ sono gli operatori [[self-adjoint-operator|autoaggiunti]], [[normal-operator|normali]] e [[unitary-operator|unitari]].

## Lo spettro in una $C^*$-algebra

Per gli operatori autoaggiunti, il @thm:sptr-self-adjoint ha mostrato che lo spettro è reale, e il @thm:sptr-normal-radius che $r(T) = \lVert T \rVert$ per un $T$ normale. I due fatti valgono in ogni C\*-algebra. Le dimostrazioni usano solo l'@eq:gelf-c-star.

::: proposition prop:gelf-self-adjoint-real (Elementi autoaggiunti e normali)
Sia $A$ una C\*-algebra.

1. Se $h \in A$ è autoaggiunto, allora $\sigma(h) \subseteq \mathbb{R}$.
2. Se $a \in A$ è normale, allora $r(a) = \lVert a \rVert$.
:::

::: proof
Per la parte 1, sia $z = \alpha + i \beta \in \sigma(h)$ con $\alpha, \beta$ reali, e sia $t \in \mathbb{R}$. Poiché $(z + i t) - (h + i t) = z - h$, il numero $z + i t$ appartiene a $\sigma(h + i t)$. Quindi per la @prop:gelf-spectrum e l'@eq:gelf-c-star,
$$ |z + i t|^2 \le \lVert h + i t \rVert^2 = \lVert (h - i t)(h + i t) \rVert = \lVert h^2 + t^2 \rVert \le \lVert h \rVert^2 + t^2 . $$
Il primo membro è $\alpha^2 + \beta^2 + 2 \beta t + t^2$. Quindi $\alpha^2 + \beta^2 + 2 \beta t \le \lVert h \rVert^2$ per ogni $t$ reale, e quindi $\beta = 0$.

Per la parte 2, sia prima $h$ autoaggiunto. Allora $\lVert h^2 \rVert = \lVert h^* h \rVert = \lVert h \rVert^2$. Le potenze di $h$ sono autoaggiunte, quindi per induzione $\lVert h^{2^k} \rVert = \lVert h \rVert^{2^k}$. Sia $a$ normale e sia $b = a^{2^k}$. Allora $b^* b = (a^* a)^{2^k}$, poiché $a$ e $a^*$ commutano e $a^* a$ è autoaggiunto. Quindi
$$ \lVert a^{2^k} \rVert^2 = \lVert (a^* a)^{2^k} \rVert = \lVert a^* a \rVert^{2^k} = \lVert a \rVert^{2^{k+1}} . $$
Per $n = 2^k$, la @prop:gelf-radius dà $r(a) = \lVert a \rVert$.
:::

::: lean prop:gelf-self-adjoint-real
:::

La parte 2 mostra che la norma di una C\*-algebra è determinata dalla sua struttura algebrica: $\lVert a \rVert^2 = \lVert a^* a \rVert = r(a^* a)$, e il raggio spettrale usa solo prodotti e inversi.

## Stone-Weierstrass per funzioni complesse

Il teorema di Gelfand e Naimark usa il teorema di Stone-Weierstrass per uno spazio compatto di Hausdorff che può non essere metrico. N3 l'ha dimostrato per gli spazi metrici compatti (@thm:sw-stone-weierstrass). Il Capitolo 7 l'ha dimostrato per ogni spazio compatto di Hausdorff $K$ e scalari reali (@thm:wtop-de-branges). Passiamo ora agli scalari complessi. Una sottoalgebra $\mathcal{B}$ di $C(K)$ è autoaggiunta se $\overline{f} \in \mathcal{B}$ per ogni $f \in \mathcal{B}$.

::: lemma lem:gelf-complex-sw (Stone-Weierstrass complesso)
Sia $K$ uno spazio compatto di Hausdorff, e sia $\mathcal{B}$ una sottoalgebra autoaggiunta dello spazio $C(K)$ complesso che contiene le costanti e separa i punti di $K$. Allora $\mathcal{B}$ è densa in $C(K)$.
:::

::: proof
Sia $\mathcal{B}_{\mathbb{R}}$ l'insieme delle funzioni reali in $\mathcal{B}$. È una sottoalgebra reale dello spazio $C(K)$ reale, e contiene le costanti reali. Per $f \in \mathcal{B}$, $\operatorname{Re} f = \frac12 (f + \overline{f})$ e $\operatorname{Im} f = \operatorname{Re}(- i f)$ appartengono a $\mathcal{B}_{\mathbb{R}}$. Se $f(s) \ne f(t)$, allora $\operatorname{Re} f$ o $\operatorname{Im} f$ assume valori diversi in $s$ e $t$. Quindi $\mathcal{B}_{\mathbb{R}}$ separa i punti, ed è densa nello spazio $C(K)$ reale per il @thm:wtop-de-branges. Sia $g \in C(K)$ e $\varepsilon > 0$. Prendi $u, v \in \mathcal{B}_{\mathbb{R}}$ con $\lVert \operatorname{Re} g - u \rVert_\infty < \varepsilon$ e $\lVert \operatorname{Im} g - v \rVert_\infty < \varepsilon$. Allora $u + i v \in \mathcal{B}$ e $\lVert g - (u + i v) \rVert_\infty < 2 \varepsilon$.
:::

::: lean lem:gelf-complex-sw
:::

Il lemma è falso se la sottoalgebra non è autoaggiunta. L'algebra del disco contiene le costanti e separa i punti di $\overline{\mathbb{D}}$, poiché contiene $u(z) = z$. È chiusa, ma non è tutto $C(\overline{\mathbb{D}})$ (si vede con lo stesso metodo dell'@exr:gelf-not-dense).

## Il teorema commutativo di Gelfand-Naimark

Il **teorema commutativo di Gelfand-Naimark** dice che le C\*-algebre commutative con unità sono esattamente le algebre $C(K)$.

::: theorem thm:gelf-naimark (Gelfand-Naimark commutativo)
Sia $A$ una C\*-algebra commutativa con unità. Allora la trasformata di Gelfand $a \mapsto \hat{a}$ è una biiezione di $A$ su $C(\Delta(A))$ che conserva la norma, manda prodotti in prodotti, e soddisfa $\widehat{a^*} = \overline{\hat{a}}$.
:::

::: proof
Per prima cosa, $\varphi(a^*) = \overline{\varphi(a)}$ per ogni carattere $\varphi$. Scrivi $a = h + i k$ con $h, k$ autoaggiunti. Per il @lem:gelf-character-norm e la parte 1 della @prop:gelf-self-adjoint-real, $\varphi(h) \in \sigma(h) \subseteq \mathbb{R}$, e anche $\varphi(k)$ è reale. Quindi $\varphi(a^*) = \varphi(h - i k) = \varphi(h) - i \varphi(k) = \overline{\varphi(a)}$. Questa è l'identità $\widehat{a^*} = \overline{\hat{a}}$.

Ogni elemento di $A$ è normale, poiché $A$ è commutativa. Per la parte 3 del @thm:gelf-transform e la parte 2 della @prop:gelf-self-adjoint-real, $\lVert \hat{a} \rVert_\infty = r(a) = \lVert a \rVert$. Quindi la trasformata conserva la norma, ed è iniettiva. La sua immagine $\mathcal{B}$ è completa, quindi è chiusa in $C(\Delta(A))$. Per la parte 1 del @thm:gelf-transform e per il primo passo, $\mathcal{B}$ è una sottoalgebra autoaggiunta che contiene le costanti. Separa i punti: se $\varphi \ne \psi$, allora $\hat{a}(\varphi) = \varphi(a) \ne \psi(a) = \hat{a}(\psi)$ per qualche $a$. Per il @lem:gelf-complex-sw, $\mathcal{B}$ è densa, quindi $\mathcal{B} = C(\Delta(A))$.
:::

::: lean thm:gelf-naimark
:::

Il teorema dà il viceversa dell'esempio 3. Ogni C\*-algebra commutativa con unità è $C(K)$ per uno spazio compatto di Hausdorff $K$, e $K = \Delta(A)$ è determinato dall'algebra, per la @prop:gelf-ck-characters.

::: check chk:gelf-c-star
1. Sia $u$ un elemento unitario di una C\*-algebra. Dimostra che $\lVert u \rVert = 1$ e che $\sigma(u) \subseteq \mathbb{T}$.
2. Dimostra che $\lVert a^* \rVert = \lVert a \rVert$ segue dall'@eq:gelf-c-star, per $a \ne 0$.
3. In $B(\mathbb{C}^2)$, sia $h$ la matrice autoaggiunta con righe $(0, 1)$ e $(1, 0)$. Trova $\sigma(h)$ e verifica la parte 2 della @prop:gelf-self-adjoint-real.
:::
