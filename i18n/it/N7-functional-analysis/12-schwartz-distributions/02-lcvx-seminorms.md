---
title: Seminorme e spazi localmente convessi
source: content/N7-functional-analysis/12-schwartz-distributions/02-lcvx-seminorms.md
source_hash: "5eee7590"
translator: agent
reviewed_by: ""
---

Le funzioni $p_k$ della Sezione 12.1 hanno tutte le proprietà di una norma tranne una: un vettore non nullo può avere valore $0$.

::: definition def:lcvx-seminorm (Seminorma)
Una **seminorma** su uno spazio vettoriale complesso (o reale) $X$ è una funzione $p : X \to [0, \infty)$ tale che
$$ p(x + y) \le p(x) + p(y) \quad \text{e} \quad p(\lambda x) = |\lambda| \, p(x) \qquad (x, y \in X , \ \lambda \in \mathbb{C}) . $$
Una famiglia $\mathcal{P}$ di seminorme su $X$ è separante se per ogni $x \ne 0$ esiste $p \in \mathcal{P}$ con $p(x) \ne 0$.
:::

::: lean def:lcvx-seminorm
:::

La Sezione 4.2 ha incontrato le seminorme nel teorema di Hahn-Banach complesso. Ogni seminorma ha $p(0) = 0$ e $|p(x) - p(y)| \le p(x - y)$, e il suo nucleo $\{ x : p(x) = 0 \}$ è un sottospazio. Il massimo di un numero finito di seminorme è una seminorma.

## La topologia di una famiglia di seminorme

Sia $\mathcal{P}$ una famiglia di seminorme su $X$. Per $x \in X$, un numero finito di $p_1, \dots, p_k \in \mathcal{P}$ e $r > 0$, poni
$$ U(x; p_1, \dots, p_k; r) = \{ y \in X : \max_{i \le k} p_i(y - x) < r \} . $$ {#eq:lcvx-basic}
Chiama $G \subseteq X$ aperto se ogni $x \in G$ ha un insieme @eq:lcvx-basic contenuto in $G$. Due insiemi @eq:lcvx-basic in $x$ contengono un terzo, con l'unione dei due elenchi e il raggio minore. Un punto $y$ di un insieme @eq:lcvx-basic ha un $U(y; p_1, \dots, p_k; r - s)$ contenuto in questo insieme, dove $s = \max_i p_i(y - x)$. Quindi gli insiemi aperti formano una topologia, e gli insiemi @eq:lcvx-basic sono aperti.

La @fig:lcvx-seminorms mostra due seminorme su $\mathbb{R}^2$. L'insieme $p_1 < 1$ con $p_1(x) = |x_1|$ è una striscia, poiché $p_1$ si annulla sull'asse $x_2$. Per $p_2(x) = \frac12 (|x_1| + |x_2|)$ è un quadrato, e per $\max(p_1, p_2)$ è un esagono.

::: figure fig:lcvx-seminorms {fig=n7-lcvx-seminorms width=0.95}
A sinistra: la striscia dove $|x_1| < 1$. Al centro: il quadrato dove $\frac12 (|x_1| + |x_2|) < 1$. A destra: l'insieme dove valgono le due disuguaglianze. Ogni insieme è convesso e simmetrico rispetto a $0$.
:::

::: definition def:lcvx-locally-convex (Spazio localmente convesso)
Uno **spazio vettoriale topologico** è uno spazio vettoriale complesso (o reale) con una topologia di Hausdorff in cui l'addizione $X \times X \to X$ e la moltiplicazione per scalari $\mathbb{C} \times X \to X$ (o $\mathbb{R} \times X \to X$) sono continue. Uno **spazio localmente convesso** è uno spazio vettoriale complesso (o reale) $X$ con una famiglia separante $\mathcal{P}$ di seminorme e con la topologia di $\mathcal{P}$.
:::

::: lean def:lcvx-locally-convex
:::

Uno spazio localmente convesso è uno spazio vettoriale topologico. Per $x \ne y$ scegli un $p \in \mathcal{P}$ con $p(x - y) > 0$. Allora $U(x; p; r)$ e $U(y; p; r)$ con $r = \frac12 p(x - y)$ sono disgiunti. Le operazioni sono continue, poiché
$$ p((x + y) - (x_0 + y_0)) \le p(x - x_0) + p(y - y_0) , $$
$$ p(\lambda x - \lambda_0 x_0) \le |\lambda - \lambda_0| \, \big( p(x_0) + p(x - x_0) \big) + |\lambda_0| \, p(x - x_0) . $$
Una successione ha $x_j \to x$ esattamente quando $p(x_j - x) \to 0$ per ogni $p \in \mathcal{P}$. Ogni insieme @eq:lcvx-basic è convesso, e questo dà il nome.

::: example ex:lcvx-spaces (Spazi localmente convessi)
1. Uno spazio normato, con la famiglia $\{ \lVert \cdot \rVert \}$.
2. $C(\mathbb{R})$ con le seminorme $p_k$ della Sezione 12.1. La topologia è quella della convergenza compatta di G1.
3. $C^\infty[0, 1]$ con le norme $q_k$ della Sezione 12.1.
4. Lo spazio $\mathbb{R}^{\mathbb{N}}$ di tutte le successioni reali, con scalari reali e $p_n(x) = |x_n|$. Una successione converge esattamente quando ogni coordinata converge, quindi questa è la topologia prodotto.
5. Per uno spazio normato $X$, le seminorme $x \mapsto |f(x)|$ con $f \in X^*$ danno la topologia debole (@def:wtop-weak), e le seminorme $f \mapsto |f(x)|$ su $X^*$ danno la topologia debole\* (@def:wtop-weak-star).
:::

## Applicazioni lineari continue

::: proposition prop:lcvx-continuity (Continuità tramite seminorme)
Siano $X$ e $Y$ spazi localmente convessi con le famiglie $\mathcal{P}$ e $\mathcal{Q}$, e sia $T : X \to Y$ lineare. Le seguenti proprietà sono equivalenti.

1. $T$ è continuo.
2. $T$ è continuo in $0$.
3. Per ogni $q \in \mathcal{Q}$ esiste una costante $C$ e un numero finito di $p_1, \dots, p_k \in \mathcal{P}$ tali che
$$ q(T x) \le C \max_{i \le k} p_i(x) \qquad (x \in X) . $$ {#eq:lcvx-bound}
:::

::: proof
La parte 1 implica la parte 2. Supponi la parte 2 e sia $q \in \mathcal{Q}$. La controimmagine di $\{ y : q(y) < 1 \}$ contiene un insieme $U(0; p_1, \dots, p_k; r)$. Sia $m = \max_i p_i(x)$. Se $m > 0$, allora $t x$ con $t = r/(2 m)$ appartiene a questo insieme, quindi $q(T x) < 1/t = 2 m / r$. Se $m = 0$, allora $q(T x) < 1/t$ per ogni $t > 0$, quindi $q(T x) = 0$. Questa è l'@eq:lcvx-bound con $C = 2/r$.

Supponi la parte 3 e sia $U(T x; q_1, \dots, q_l; r)$ un insieme di base. Scrivi le maggiorazioni @eq:lcvx-bound per $q_1, \dots, q_l$ con un'unica costante $C > 0$ e un unico elenco $p_1, \dots, p_k$. Se $\max_i p_i(y - x) < r/C$, allora $q_j(T y - T x) < r$ per ogni $j$. Quindi $T$ è continuo in $x$.
:::

::: lean prop:lcvx-continuity
:::

Dunque un funzionale lineare $f$ su $X$ è continuo esattamente quando $|f(x)| \le C \max_{i \le k} p_i(x)$ per qualche $C$ e qualche $p_i \in \mathcal{P}$. Lo stesso ragionamento mostra che una seminorma $q$ su $X$ è continua esattamente quando $q \le C \max_{i \le k} p_i$. I funzionali lineari continui su $X$ formano il duale $X'$.

## Il teorema di Hahn-Banach

Le dimostrazioni della Sezione 4.6 usano la norma in un punto: una palla dentro un insieme convesso aperto dà una maggiorazione del suo funzionale di Minkowski. Un insieme di base ha lo stesso ruolo.

::: theorem thm:lcvx-hahn-banach (Teorema di Hahn-Banach in uno spazio localmente convesso)
Sia $X$ uno spazio localmente convesso con la famiglia $\mathcal{P}$.

1. Sia $M$ un sottospazio di $X$ e sia $g$ un funzionale lineare su $M$ con $|g(x)| \le C \max_{i \le k} p_i(x)$ per $x \in M$, dove $p_1, \dots, p_k \in \mathcal{P}$. Allora $g$ ha un'estensione $f \in X'$ con la stessa maggiorazione su $X$.
2. Sia $A$ un sottoinsieme convesso chiuso non vuoto di $X$ e sia $x_0 \notin A$. Allora esiste $f \in X'$ con $\sup_{x \in A} \operatorname{Re} f(x) < \operatorname{Re} f(x_0)$.
3. Per ogni $x \ne 0$ esiste $f \in X'$ con $f(x) \ne 0$.
:::

::: proof
Parte 1. La funzione $C \max_i p_i$ è una seminorma su $X$. Per il @thm:hahn-complex, $g$ ha un'estensione lineare $f$ con $|f| \le C \max_i p_i$ su $X$, e $f \in X'$ per la @prop:lcvx-continuity.

Parte 2. Supponi prima che $V$ sia un insieme convesso aperto con $0 \in V$ e $x_0 \notin V$. La dimostrazione del @lem:hahn-point-open si adatta, con $X$ come spazio reale, con due modifiche. $V$ contiene un insieme di base $U(0; p_1, \dots, p_k; r)$ al posto di una palla, quindi il funzionale di Minkowski soddisfa $p_V \le \max_i p_i / r$. Inoltre $V = \{ p_V < 1 \}$, poiché $V$ è aperto. Il funzionale reale $F$ di quella dimostrazione soddisfa $F \le p_V$, quindi $|F| \le \max_i p_i / r$, e $F(x) < F(x_0)$ per $x \in V$. Allora $f(x) = F(x) - i F(i x)$ appartiene a $X'$, con $\operatorname{Re} f = F$.

Ora sia $A$ chiuso e trasla in modo che $0 \in A$. Esistono $p_1, \dots, p_k$ e $\eta > 0$ tali che $U(x_0; p_1, \dots, p_k; \eta) \cap A = \emptyset$. Sia $W = U(0; p_1, \dots, p_k; \eta)$. Allora $V = A + W$ è aperto, convesso, contiene $0$ e non contiene $x_0$. Il primo passo dà un $f$ con $\operatorname{Re} f(a) + \operatorname{Re} f(w) < \operatorname{Re} f(x_0)$ per $a \in A$ e $w \in W$. Poiché $f \ne 0$ e $W$ è assorbente, $s = \sup_W \operatorname{Re} f > 0$, e $\sup_A \operatorname{Re} f \le \operatorname{Re} f(x_0) - s$.

Parte 3. Scegli un $p \in \mathcal{P}$ con $p(x) > 0$ e applica la parte 1 a $M = \mathbb{C} x$ e $g(t x) = t \, p(x)$, per cui $|g(t x)| = p(t x)$.
:::

::: lean thm:lcvx-hahn-banach
:::

## Uno spazio senza norma continua

::: corollary cor:lcvx-no-norm (Uno spazio senza norma continua)
Nessuna norma su $\mathbb{R}^{\mathbb{N}}$ è continua rispetto alla topologia prodotto. Quindi nessuna norma induce la topologia prodotto.
:::

::: proof
Sia $\lVert \cdot \rVert$ una norma continua. Per l'osservazione dopo la @prop:lcvx-continuity, $\lVert x \rVert \le C \max_{n \le N} |x_n|$ per qualche $C$ e qualche $N$. Il vettore unitario $e_{N + 1}$ ha $\max_{n \le N} |(e_{N + 1})_n| = 0$, quindi $\lVert e_{N + 1} \rVert = 0$, e questo è assurdo per una norma. Una norma che induce la topologia è continua rispetto a questa, quindi nessuna norma la induce.
:::

::: lean cor:lcvx-no-norm
:::

La stessa dimostrazione funziona per $C(\mathbb{R})$, con un $g$ non nullo che si annulla su $[-k, k]$. Lo spazio $C^\infty[0, 1]$ ha norme continue, le $q_k$, ma nessuna norma induce la sua topologia (@exr:lcvx-smooth-no-norm).

::: check chk:lcvx-seminorms
1. La funzione $p(x) = |x_1 - x_2|$ è una seminorma su $\mathbb{R}^2$? Descrivi l'insieme $p < 1$.
2. Su $C(\mathbb{R})$, dimostra che l'operatore $T g(x) = g(2 x)$ è continuo, con una maggiorazione @eq:lcvx-bound.
3. Su $C(\mathbb{R})$, il funzionale $g \mapsto \int_0^5 g(x) \, dx$ è continuo? Indica $C$ e la seminorma.
:::
