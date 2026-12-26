---
title: La decomposizione di Jordan astratta
source: content/A9-lie-algebras/05-semisimple-weyl/02-ssla-jordan.md
source_hash: "859501b7"
translator: agent
reviewed_by: ""
---

Un'algebra di Lie semisemplice $L$ porta con sé un modulo che non richiede alcuna scelta, il modulo aggiunto. Spezziamo $\operatorname{ad} x$ nelle sue due parti e mostriamo che entrambe le parti provengono da elementi di $L$.

## Le parti di una derivazione

::: lemma lem:ssla-derivation-parts (Le parti di una derivazione) {lean="none: needs the Jordan decomposition of a derivation as derivations; Mathlib does not state it"}
Sia $L$ un'algebra di Lie di dimensione finita su $\mathbb{C}$ e sia $D$ una derivazione di $L$. Sia $D = D_s + D_n$ la sua decomposizione di Jordan-Chevalley come operatore su $L$. Allora $D_s$ e $D_n$ sono derivazioni di $L$.
:::

::: proof
Per $a \in \mathbb{C}$ sia $L_a$ l'[[generalized-eigenspace|autospazio generalizzato]] di $D$, lo spazio degli $x \in L$ tali che $(D - a)^kx = 0$ per un certo $k$. Lo spazio $L$ è la somma diretta degli $L_a$. Verifichiamo prima di tutto che $D_s$ sia l'operatore che moltiplica $L_a$ per $a$. Se $D_sx = ax$, allora $(D - a)x = D_nx$. Poiché $D_n$ commuta con $D$, segue che $(D - a)^kx = D_n^kx$, che è $0$ per $k$ sufficientemente grande. Dunque l'autospazio di $D_s$ relativo ad $a$ è contenuto in $L_a$. Entrambe le famiglie di spazi hanno somma diretta $L$, quindi coincidono.

Ora sia $x \in L_a$ e $y \in L_b$. La regola della derivazione dà
$$ (D - a - b)[x, y] = [(D - a)x, y] + [x, (D - b)y] . $$
Applichiamo questa regola $k$ volte. Come nel teorema binomiale, usando $\binom{k}{i} + \binom{k}{i-1} = \binom{k+1}{i}$ nel passo induttivo,
$$ (D - a - b)^k[x, y] = \sum_{i=0}^{k} \binom{k}{i} \left[(D - a)^ix, (D - b)^{k-i}y\right] . $$ {#eq:ssla-binomial}
Per $k$ sufficientemente grande, ogni termine ha $(D - a)^ix = 0$ oppure $(D - b)^{k-i}y = 0$. Dunque $[x, y] \in L_{a+b}$, e
$$ D_s[x, y] = (a + b)[x, y] = [D_sx, y] + [x, D_sy] . $$
Entrambi i membri sono bilineari in $x$ e $y$, e gli spazi $L_a$ generano $L$. Dunque $D_s$ è una derivazione. Le derivazioni formano uno spazio vettoriale, quindi anche $D_n = D - D_s$ lo è.
:::

## La decomposizione in $L$

::: theorem thm:ssla-abstract-jordan (Decomposizione di Jordan astratta) {lean="none: Mathlib has no abstract Jordan decomposition in a semisimple Lie algebra"}
Sia $L$ un'algebra di Lie semisemplice su $\mathbb{C}$ e sia $x \in L$. Esistono elementi unici $x_s$ e $x_n$ in $L$ tali che

1. $x = x_s + x_n$;
2. $\operatorname{ad} x_s$ è diagonalizzabile e $\operatorname{ad} x_n$ è nilpotente;
3. $[x_s, x_n] = 0$.

Se $y \in L$ e $[x, y] = 0$, allora $[x_s, y] = [x_n, y] = 0$.
:::

::: proof
Il centro $Z(L)$ è un ideale abeliano, quindi è $0$ (@prop:nsol-no-abelian). Dunque l'applicazione $x \mapsto \operatorname{ad} x$ è iniettiva. Per il @thm:kill-derivations-inner la sua immagine è tutto $\operatorname{Der} L$.

Sia $D = \operatorname{ad} x$. Per il @lem:ssla-derivation-parts, $D_s$ e $D_n$ sono derivazioni. Dunque $D_s = \operatorname{ad} x_s$ e $D_n = \operatorname{ad} x_n$ per unici $x_s, x_n \in L$. Da $\operatorname{ad}(x_s + x_n) = \operatorname{ad} x$ si ricava il punto 1. Il punto 2 vale per la scelta di $D_s$ e $D_n$. Inoltre $\operatorname{ad}[x_s, x_n] = [D_s, D_n] = 0$, quindi $[x_s, x_n] = 0$.

Per l'unicità, sia $x = s + n$ con le tre proprietà. Allora $\operatorname{ad} x = \operatorname{ad} s + \operatorname{ad} n$ è una somma di un operatore diagonalizzabile e di uno nilpotente che commutano. Per il @thm:minp-jordan-chevalley questi operatori sono $D_s$ e $D_n$. Poiché $\operatorname{ad}$ è iniettiva, $s = x_s$ e $n = x_n$.

Infine, sia $[x, y] = 0$. Allora $Dy = 0$, quindi $y \in L_0$, e $D_s$ è $0$ su $L_0$. Dunque $[x_s, y] = D_sy = 0$ e $[x_n, y] = Dy - D_sy = 0$.
:::

::: definition def:ssla-abstract-jordan (Decomposizione di Jordan astratta) {lean="none: Mathlib has no abstract Jordan decomposition in a semisimple Lie algebra"}
Sia $L$ un'algebra di Lie semisemplice su $\mathbb{C}$ e sia $x \in L$. L'equazione $x = x_s + x_n$ del @thm:ssla-abstract-jordan è la **decomposizione di Jordan astratta** di $x$. Chiamiamo $x_s$ la parte semisemplice e $x_n$ la parte nilpotente di $x$.
:::

::: definition def:ssla-semisimple-element (Elemento semisemplice)
Sia $L$ un'algebra di Lie semisemplice su $\mathbb{C}$. Un elemento $x \in L$ è un **elemento semisemplice di un'algebra di Lie** quando $\operatorname{ad} x$ è diagonalizzabile.
:::

::: lean def:ssla-semisimple-element
:::

Dunque $x$ è semisemplice esattamente quando $x_n = 0$. È [[ad-nilpotent-element|ad-nilpotente]] (@def:nsol-ad-nilpotent) esattamente quando $x_s = 0$. Solo $x = 0$ soddisfa entrambe le condizioni: un operatore che è contemporaneamente diagonalizzabile e nilpotente è $0$, e $\operatorname{ad}$ è iniettiva.

## Le parti di una matrice

Quando $L$ è costituito da matrici, $x$ ha anche delle parti come matrice. Confrontiamo le due coppie.

Sia $V$ uno spazio di dimensione finita su $\mathbb{C}$ e sia $x = s + n$ la decomposizione di Jordan-Chevalley di $x \in \mathfrak{gl}(V)$. Scegliamo una base di $V$ tale che $s = \operatorname{diag}(a_1, \dots, a_m)$. Allora $[s, E_{ij}] = (a_i - a_j)E_{ij}$, quindi $\operatorname{ad} s$ è diagonalizzabile su $\mathfrak{gl}(V)$. L'applicazione $\operatorname{ad} n$ è nilpotente per il @lem:nsol-ad-of-nilpotent. Le due commutano, poiché $[\operatorname{ad} s, \operatorname{ad} n] = \operatorname{ad}[s, n] = 0$. Dunque su $\mathfrak{gl}(V)$
$$ (\operatorname{ad} x)_s = \operatorname{ad} s, \qquad (\operatorname{ad} x)_n = \operatorname{ad} n . $$ {#eq:ssla-ad-parts}

Ora sia $L \subseteq \mathfrak{gl}(V)$ semisemplice con $x \in L$. Se $s$ e $n$ appartengono a $L$, allora $\operatorname{ad} s$ e $\operatorname{ad} n$ mandano $L$ in sé. Su $L$ sono ancora diagonalizzabile e nilpotente rispettivamente. Dunque $x_s = s$ e $x_n = n$ per l'unicità del @thm:ssla-abstract-jordan. Per $L = \mathfrak{sl}_n$ abbiamo visto nella Sezione 5.1 che $s$ e $n$ appartengono a $L$. Quindi in $\mathfrak{sl}_n$ la decomposizione astratta coincide con quella delle matrici. La Sezione 5.6 dimostra la stessa cosa per ogni $L \subseteq \mathfrak{gl}(V)$ semisemplice.

::: example ex:ssla-ad-sl3 (L'applicazione aggiunta della matrice della Sezione 5.1)
Prendiamo $x = s + n$ dall'@ex:ssla-sl3-parts. La matrice $s$ è coniugata a $\operatorname{diag}(1, 1, -2)$, e il coniugio è un automorfismo di $\mathfrak{sl}_3$. Dunque gli autovalori di $\operatorname{ad} s$ su $\mathfrak{sl}_3$ sono le differenze $a_i - a_j$ per $i \neq j$ e $0$ due volte, per le matrici diagonali di traccia $0$. Ciò dà $3$ e $-3$, ciascuno due volte, e $0$ quattro volte. Il numero totale di autovalori è $8$.

Per $n = E_{12}$ si ha $n^2 = 0$, quindi $(\operatorname{ad} n)^3 = 0$ (@lem:nsol-ad-of-nilpotent). Inoltre
$$ (\operatorname{ad} n)^2E_{21} = [E_{12}, E_{11} - E_{22}] = -2E_{12} \neq 0 . $$
Dunque $\operatorname{ad} x$ ha gli stessi autovalori di $\operatorname{ad} s$, ma non è diagonalizzabile.
:::

::: example ex:ssla-sl2-parts (Le parti in $\mathfrak{sl}_2$)
Per l'@ex:ssla-sl2-types ogni $x \in \mathfrak{sl}_2(\mathbb{C})$ è diagonalizzabile o nilpotente come matrice. Dunque $x = x_s$ quando $\det x \neq 0$, e $x = x_n$ quando $\det x = 0$. Gli elementi nilpotenti $\alpha e + \beta h + \gamma f$ sono quelli con $\beta^2 + \alpha\gamma = 0$, un cono in $\mathfrak{sl}_2$. L'applicazione $x \mapsto x_s$ non è lineare. Per esempio, $e_s = f_s = 0$, ma $(e + f)_s = e + f$.
:::

Il teorema richiede un'algebra $L$ semisemplice. Nell'algebra $\mathbb{C}x$ di dimensione $1$, $\operatorname{ad}$ è $0$ e non distingue nulla. Nell'algebra di Heisenberg tutte le $\operatorname{ad} x$ sono nilpotenti, e $x_n$ non sarebbe unico, poiché si potrebbe aggiungere a esso un elemento del centro.

::: check chk:ssla-jordan
1. Trova la decomposizione di Jordan astratta di $h + e$ in $\mathfrak{sl}_2(\mathbb{C})$.
2. Sia $L = L_1 \oplus L_2$ la somma di due ideali semisemplici su $\mathbb{C}$ e sia $x = y + z$ con $y \in L_1$ e $z \in L_2$. Esprimi $x_s$ mediante le parti di $y$ e $z$.
3. Sia $x \in L$ e $a \in \mathbb{C}$. Trova $(ax)_s$.
:::
