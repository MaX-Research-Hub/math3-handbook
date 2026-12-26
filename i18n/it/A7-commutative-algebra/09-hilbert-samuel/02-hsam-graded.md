---
title: Anelli e moduli graduati
source: content/A7-commutative-algebra/09-hilbert-samuel/02-hsam-graded.md
source_hash: "b3ba64bc"
translator: agent
reviewed_by: ""
---

Un polinomio è la somma delle sue parti di grado $0, 1, 2, \dots$, e quando si moltiplica i gradi si sommano. Questi due fatti sono la definizione di graduazione.

::: definition def:hsam-graded-ring (Anello graduato)
Un **anello graduato** è un anello $S$ con sottogruppi additivi $S_0, S_1, S_2, \dots$ tali che $S = \bigoplus_{n \ge 0} S_n$ e $S_m S_n \subseteq S_{m + n}$ per ogni $m, n \ge 0$. Gli elementi di $S_n$ sono omogenei di grado $n$. L'anello $S$ è generato in grado $1$ quando ogni elemento di $S$ è un polinomio in elementi di $S_1$ con coefficienti in $S_0$.
:::

::: lean def:hsam-graded-ring
:::

L'elemento $1$ appartiene a $S_0$. Scriviamo $1 = \sum_i e_i$ con $e_i \in S_i$. Per $s \in S_n$, confrontando le parti di grado $n$ in $s = \sum_i s e_i$ si ottiene $s = se_0$. Quindi anche $e_0$ è un'identità di $S$, e $e_0 = 1$. Perciò $S_0$ è un anello, $S$ è un'algebra su $S_0$ e ogni $S_n$ è un modulo su $S_0$. L'insieme $S_+ = \bigoplus_{n \ge 1} S_n$ è un ideale con $S/S_+ \cong S_0$.

L'anello dei polinomi $A[x_1, \dots, x_r]$ su un anello qualsiasi $A$ è graduato con il grado totale, con $S_0 = A$, ed è generato in grado $1$. La @fig:hsam-graded mostra i pezzi per due variabili.

::: figure fig:hsam-graded {fig=a7-hsam-graded width=0.5}
I monomi $x^a y^b$ di $k[x, y]$ come punti $(a, b)$ di una griglia. Il pezzo di grado $n$ è la diagonale $a + b = n$, con $n + 1$ punti.
:::

::: definition def:hsam-graded-module (Modulo graduato)
Sia $S$ un anello graduato. Un **modulo graduato** su $S$ è un $S$-modulo $M$ con sottogruppi additivi $M_0, M_1, \dots$ tali che $M = \bigoplus_{n \ge 0} M_n$ e $S_m M_n \subseteq M_{m + n}$ per ogni $m, n \ge 0$. Un sottomodulo $N$ è graduato quando $N = \bigoplus_n (N \cap M_n)$.
:::

::: lean def:hsam-graded-module
:::

Ogni $M_n$ è un $S_0$-modulo. Per un sottomodulo graduato $N$ il quoziente $M/N$ è graduato, con pezzi $M_n/(N \cap M_n)$. Un elemento non nullo $x \in S_1$ determina un'applicazione $M \to M$ che manda $M_n$ in $M_{n + 1}$, e il suo nucleo e la sua immagine sono sottomoduli graduati.

::: definition def:hsam-homogeneous (Ideale omogeneo)
Un **ideale omogeneo** di un anello graduato $S$ è un ideale $I$ che contiene le parti omogenee di ciascuno dei suoi elementi, quindi $I = \bigoplus_n (I \cap S_n)$.
:::

::: lean def:hsam-homogeneous
:::

Un ideale è omogeneo esattamente quando è generato da elementi omogenei. Se $I$ è omogeneo, lo generano le parti omogenee dei suoi generatori. Viceversa, siano gli elementi omogenei $f_i$ dei generatori di $I$ e sia $g = \sum_i h_i f_i$. La parte di $g$ di grado $n$ è $\sum_i h_i' f_i$, dove $h_i'$ è la parte di $h_i$ di grado $n - \deg f_i$. Quindi appartiene a $I$.

Perciò $(xz - y^2)$ e $(x^2, xy)$ sono omogenei, mentre $(y^2 - x^3)$ non lo è. Il quoziente $S/I$ per un ideale omogeneo è un anello graduato, e l'anello del cono della @sec:hsam-opening è un esempio.

::: proposition prop:hsam-graded-noetherian (Anelli graduati noetheriani)
Sia $S$ un anello graduato.

1. $S$ è noetheriano se e solo se $S_0$ è noetheriano e $S$ è generato come $S_0$-algebra da un numero finito di elementi.
2. Se $S$ è noetheriano e $M$ è un $S$-modulo graduato finitamente generato, allora ogni $M_n$ è un $S_0$-modulo finitamente generato.
:::

::: proof
1. Se vale la condizione, $S$ è un quoziente dell'anello dei polinomi $S_0[T_1, \dots, T_r]$, che è noetheriano per il @cor:noeth-polynomials. Viceversa, sia $S$ noetheriano. Allora $S_0 \cong S/S_+$ è noetheriano. L'ideale $S_+$ è finitamente generato, e proprio da elementi omogenei $s_1, \dots, s_r$ di gradi $c_1, \dots, c_r \ge 1$. Dimostriamo per induzione su $n$ che $S_n \subseteq S_0[s_1, \dots, s_r]$. Per $n = 0$ vale. Per $n \ge 1$ scriviamo $s \in S_n$ come $\sum_i h_i s_i$. Prendendo le parti di grado $n$, possiamo supporre che $h_i \in S_{n - c_i}$, e $h_i = 0$ se $c_i > n$. Per induzione ogni $h_i$ appartiene a $S_0[s_1, \dots, s_r]$, quindi anche $s$.
2. Prendiamo $s_1, \dots, s_r$ come nel punto 1, e generatori omogenei $u_1, \dots, u_l$ di $M$. Allora $M_n$ è generato su $S_0$ dai prodotti $s_1^{a_1} \cdots s_r^{a_r} u_j$ di grado totale $n$. Sono finiti, perché ogni $c_i \ge 1$.
:::

::: lean prop:hsam-graded-noetherian
:::

## L'anello graduato associato

Un anello locale come $k[x, y]_{(x, y)}/(y^2 - x^3)$ non ha una graduazione utile, perché la sua equazione non è omogenea. Ma le potenze di un ideale filtrano l'anello, e i livelli della filtrazione formano un anello graduato.

::: definition def:hsam-associated-graded (Anello graduato associato)
Sia $I$ un ideale di un anello $A$. L'**anello graduato associato** di $I$ è
$$ \operatorname{gr}_I(A) = \bigoplus_{n \ge 0} I^n/I^{n + 1}, \qquad (a + I^{m + 1})(b + I^{n + 1}) = ab + I^{m + n + 1} $$
per $a \in I^m$ e $b \in I^n$, con $I^0 = A$. Per un $A$-modulo $M$ poniamo $\operatorname{gr}_I(M) = \bigoplus_{n \ge 0} I^nM/I^{n + 1}M$, un modulo graduato su $\operatorname{gr}_I(A)$ con la stessa regola.
:::

::: lean def:hsam-associated-graded
:::

Il prodotto è ben definito. Se $a$ varia di un elemento di $I^{m + 1}$, allora $ab$ varia di un elemento di $I^{m + n + 1}$, e lo stesso vale per $b$.

::: lemma lem:hsam-associated-graded (L'anello graduato associato è finitamente generato)
Sia $A$ un anello noetheriano, $I = (a_1, \dots, a_r)$ un ideale e $M$ un $A$-modulo finitamente generato. Allora le classi di $a_1, \dots, a_r$ in $I/I^2$ generano $\operatorname{gr}_I(A)$ come algebra su $A/I$. Perciò $\operatorname{gr}_I(A)$ è noetheriano ed è generato in grado $1$. Il modulo $\operatorname{gr}_I(M)$ è finitamente generato su di esso.
:::

::: proof
L'ideale $I^n$ è generato dai monomi di grado $n$ in $a_1, \dots, a_r$, quindi le loro classi generano $I^n/I^{n + 1}$ su $A/I$. Queste classi sono prodotti delle classi degli $a_i$ in $I/I^2$. Ora si applica il punto 1 della @prop:hsam-graded-noetherian, poiché $A/I$ è noetheriano. Il pezzo $I^nM/I^{n + 1}M$ è il prodotto di $I^n/I^{n + 1}$ e $M/IM$. Perciò le classi in $M/IM$ di generatori di $M$ generano $\operatorname{gr}_I(M)$.
:::

::: lean lem:hsam-associated-graded
:::

## Il cono tangente

Sia $R = k[x_1, \dots, x_r]_{(x_1, \dots, x_r)}$, con ideale massimale $\mathfrak{M}$. L'**ordine** di un polinomio non nullo è il grado minimo dei suoi termini, e la sua forma iniziale è la somma dei termini di quel grado. Le forme iniziali si moltiplicano, perché $k[x_1, \dots, x_r]$ è un dominio d'integrità. Per una frazione $g = p/u$ con $u(0) \ne 0$ poniamo $\operatorname{ord}(g) = \operatorname{ord}(p)$, e come forma iniziale prendiamo quella di $p$ divisa per $u(0)$. Questo non dipende dalla frazione. Infatti se $p/u = p'/u'$, allora $pu' = p'u$, e le forme iniziali $p_0$ di $p$ e $p_0'$ di $p'$ soddisfano $u'(0)p_0 = u(0)p_0'$. L'ideale $\mathfrak{M}^n$ è formato da $0$ e dagli elementi di ordine almeno $n$. Mandiamo un elemento di $\mathfrak{M}^n$ nella sua forma iniziale se il suo ordine è $n$, e in $0$ altrimenti. Questa applicazione è additiva, il suo nucleo è $\mathfrak{M}^{n + 1}$ e la sua immagine è lo spazio delle forme di grado $n$. Le forme iniziali si moltiplicano, quindi queste applicazioni rispettano i prodotti, e
$$ \operatorname{gr}_{\mathfrak{M}}(R) \cong k[x_1, \dots, x_r] . $$ {#eq:hsam-gr-regular}

::: lemma lem:hsam-lowest-form (La forma iniziale di un'ipersuperficie)
Sia $f \in k[x_1, \dots, x_r]$ non nullo con $f(0) = 0$, sia $f_s$ la sua forma iniziale, di grado $s \ge 1$, e sia $A = R/(f)$ con ideale massimale $\mathfrak{m}$. Allora $\operatorname{gr}_{\mathfrak{m}}(A) \cong k[x_1, \dots, x_r]/(f_s)$.
:::

::: proof
L'applicazione $\mathfrak{M}^n/\mathfrak{M}^{n + 1} \to \mathfrak{m}^n/\mathfrak{m}^{n + 1}$ è suriettiva. Il suo nucleo è formato dalle classi degli elementi di $\mathfrak{M}^n \cap (fR + \mathfrak{M}^{n + 1})$, quindi dalle classi dei prodotti $fh$ di ordine almeno $n$. Per l'@eq:hsam-gr-regular la classe di un $fh$ di questo tipo è nulla, oppure è il prodotto di $f_s$ con la forma iniziale di $h$. Viceversa, ogni $f_s p$ con $p$ forma di grado $n - s$ è la classe di $fp$. Perciò il nucleo è la parte di grado $n$ di $(f_s)$.
:::

::: lean lem:hsam-lowest-form
:::

Il nodo $y^2 = x^2 + x^3$ ha forma iniziale $y^2 - x^2$, e la cuspide $y^2 = x^3$ ha forma iniziale $y^2$. La curva $f_s = 0$ è il **cono tangente** nell'origine, disegnato nella @fig:hsam-tangent-cone. Per il nodo su un campo con $2 \ne 0$ è formato dalle due tangenti $y = \pm x$. Per la cuspide è la retta $y = 0$ contata due volte, e $\operatorname{gr}_{\mathfrak{m}}(A) \cong k[x, y]/(y^2)$ ha elementi nilpotenti benché $A$ sia un dominio d'integrità. Per il cono $xz = y^2$ l'equazione coincide con la sua forma iniziale.

Lo stesso vale per ogni cono. Il prossimo lemma dice che l'anello locale nel vertice ricorda l'anello graduato.

::: lemma lem:hsam-vertex (Il vertice di un cono)
Sia $S$ un anello graduato con $S_0 = k$ un campo, generato da un numero finito di elementi di $S_1$. Allora $S_+$ è un ideale massimale. Per $A = S_{S_+}$ con ideale massimale $\mathfrak{m}$ si ha $A/\mathfrak{m}^n \cong S/S_+^n$ per ogni $n \ge 0$, e $\operatorname{gr}_{\mathfrak{m}}(A) \cong S$.
:::

::: proof
L'ideale $S_+$ è massimale perché $S/S_+ \cong k$. Un elemento $s \in S$ fuori da $S_+$ è della forma $b + s'$ con $b \in k$ non nullo e $s' \in S_+$. La classe di $s'$ in $S/S_+^n$ è nilpotente, quindi lì la classe di $s$ è invertibile. Perciò localizzare in $S_+$ non cambia $S/S_+^n$. La localizzazione commuta con i quozienti (@prop:lclz-operations), quindi $A/\mathfrak{m}^n \cong S/S_+^n$, e anche $\mathfrak{m}^n/\mathfrak{m}^{n + 1} \cong S_+^n/S_+^{n + 1}$. Poiché $S_1$ genera $S$ su $k$, si ha $S_+^n = \bigoplus_{i \ge n} S_i$. Perciò l'$n$-esimo livello è $S_n$, con il prodotto di $S$.
:::

::: lean lem:hsam-vertex
:::

::: figure fig:hsam-tangent-cone {fig=a7-hsam-tangent-cone width=0.85}
A sinistra, il nodo $y^2 = x^2 + x^3$ e il suo cono tangente $y^2 = x^2$, due rette. A destra, la cuspide $y^2 = x^3$ e il suo cono tangente $y^2 = 0$, una retta doppia.
:::

Per un ideale con più generatori, le loro forme iniziali non bastano. L'ideale $(x, x + y^2)$ di $k[x, y]_{(x, y)}$ coincide con $(x, y^2)$, e l'anello graduato associato del suo quoziente è $k[x, y]/(x, y^2)$. Ma entrambi i generatori dati hanno forma iniziale $x$.

::: check chk:hsam-graded
1. $(x + y^2, y^2)$ è un ideale omogeneo di $k[x, y]$? E $(x + y^2)$?
2. Descrivi $\operatorname{gr}_{(p)}(\mathbb{Z})$ per un numero primo $p$.
3. Trova il cono tangente di $y = x^2$ nell'origine, e di $x^2 y = x^4 + y^4$.
:::
