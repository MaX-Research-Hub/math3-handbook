---
title: Going down
source: content/A7-commutative-algebra/05-integral-extensions/05-intx-going-down.md
source_hash: "de1d7d81"
translator: agent
reviewed_by: ""
---

Il going up partiva da un primo $\mathfrak{q}$ e si spostava verso primi più grandi, attraverso il quoziente $B/\mathfrak{q}$. Il going down si sposta verso primi più piccoli, e qui i quozienti non aiutano. Richiede anche più ipotesi: l'@exr:intx-going-down-fails dà un'estensione intera di domini in cui non vale, perché l'anello di base non è integralmente chiuso. La dimostrazione che segue funziona sopra una base integralmente chiusa. Usa i coniugati di un elemento sul campo delle frazioni, attraverso i polinomi minimi di A5.

## Interi rispetto a un ideale

Il primo passo raffina il @thm:intx-integral-criteria. Un elemento di $\mathfrak{p}B$ è intero, e la sua equazione può essere scelta con tutti i coefficienti, tranne il primo, in $\mathfrak{p}$.

::: lemma lem:intx-ideal-integral (Elementi di un ideale esteso)
Sia $A \subseteq B$ un'estensione intera, $I$ un ideale di $A$ e $y \in IB$. Allora
$$ y^n + a_1 y^{n-1} + \dots + a_n = 0 $$ {#eq:intx-ideal-equation}
per un certo $n \ge 1$ e $a_1, \dots, a_n \in I$.
:::

::: proof
Scriviamo $y = c_1 b_1 + \dots + c_m b_m$ con $c_l \in I$ e $b_l \in B$. Per il punto 2 della @prop:intx-tower, $M = A[b_1, \dots, b_m]$ è un $A$-modulo finito, e $yM \subseteq IM$. Il @lem:intx-determinant-trick, per la moltiplicazione per $y$, dà $a_1, \dots, a_n \in I$ con $(y^n + a_1 y^{n-1} + \dots + a_n) M = 0$. Poiché $1 \in M$, questa è l'@eq:intx-ideal-equation.
:::

::: lean lem:intx-ideal-integral
:::

::: lemma lem:intx-minpoly-ideal (Polinomi minimali sopra un primo)
Sia $A$ un dominio integralmente chiuso con campo delle frazioni $K$, sia $\mathfrak{p}$ un ideale primo di $A$ e sia $L$ un campo che contiene $K$. Se $y \in L$ soddisfa l'@eq:intx-ideal-equation con tutti gli $a_i \in \mathfrak{p}$, allora il suo polinomio minimale sopra $K$ è
$$ m_y = x^r + u_1 x^{r-1} + \dots + u_r \quad \text{con } u_1, \dots, u_r \in \mathfrak{p} . $$
:::

::: proof
Per il @lem:intx-minpoly, $m_y$ appartiene ad $A[x]$. Siano $y_1, \dots, y_r$ le sue radici in un campo di spezzamento su $L$, i coniugati di $y$ su $K$. Poiché $m_y$ divide il polinomio dell'@eq:intx-ideal-equation, ogni $y_j$ soddisfa l'@eq:intx-ideal-equation. Per il punto 2 della @prop:intx-tower, $C = A[y_1, \dots, y_r]$ è un $A$-modulo finito. Ogni $y_j^n = -(a_1 y_j^{n-1} + \dots + a_n)$ appartiene a $\mathfrak{p}C$, quindi $y_j$ appartiene al radicale di $\mathfrak{p}C$. Ogni $u_i$ è, a meno del segno, un polinomio negli $y_j$ a coefficienti interi e senza termine noto. Quindi $u_i$ appartiene anch'esso al radicale, e $c = u_i^t \in \mathfrak{p}C$ per un certo $t$. Per il @lem:intx-ideal-integral con $A \subseteq C$, $c^N = -(e_1 c^{N-1} + \dots + e_N)$ con $e_j \in \mathfrak{p}$. Poiché $c \in A$, il membro di destra appartiene a $\mathfrak{p}$. Quindi $c^N \in \mathfrak{p}$, e $u_i \in \mathfrak{p}$ poiché $\mathfrak{p}$ è primo.
:::

::: lean lem:intx-minpoly-ideal
:::

## Il teorema

::: theorem thm:intx-going-down (Going down)
Sia $A \subseteq B$ un'estensione intera di domini con $A$ integralmente chiuso. Siano $\mathfrak{p}' \subseteq \mathfrak{p}$ primi di $A$ e $\mathfrak{q}$ un primo di $B$ sopra $\mathfrak{p}$. Allora esiste un primo $\mathfrak{q}' \subseteq \mathfrak{q}$ di $B$ sopra $\mathfrak{p}'$.
:::

::: proof
Siano $K$ e $L$ i campi delle frazioni di $A$ e $B$, quindi $K \subseteq L$. L'insieme
$$ U = \{ as : a \in A \setminus \mathfrak{p}', \ s \in B \setminus \mathfrak{q} \} $$
è un insieme moltiplicativo di $B$ che non contiene $0$.

Mostriamo prima che $\mathfrak{p}'B \cap U$ sia vuoto. Supponiamo che $y = as \in \mathfrak{p}'B$ con $a \notin \mathfrak{p}'$ e $s \notin \mathfrak{q}$. Per il @lem:intx-ideal-integral e il @lem:intx-minpoly-ideal, $m_y = x^r + u_1 x^{r-1} + \dots + u_r$ con tutti gli $u_i \in \mathfrak{p}'$. Ora $s = y/a$ con $a \in K$ non nullo, quindi
$$ m_s(x) = a^{-r} m_y(ax) = x^r + v_1 x^{r-1} + \dots + v_r , \qquad v_i = u_i/a^i . $$
Questo polinomio monico è irriducibile su $K$, poiché lo è $m_y$, quindi è il polinomio minimo di $s$. L'elemento $s \in B$ è intero su $A$, quindi $v_i \in A$ per il @lem:intx-minpoly. Allora $a^i v_i = u_i \in \mathfrak{p}'$ e $a \notin \mathfrak{p}'$ danno $v_i \in \mathfrak{p}'$. Quindi $s^r = -(v_1 s^{r-1} + \dots + v_r)$ appartiene a $\mathfrak{p}'B \subseteq \mathfrak{p}B \subseteq \mathfrak{q}$, e $s \in \mathfrak{q}$, una contraddizione.

Quindi $U^{-1}(\mathfrak{p}'B)$ è un ideale proprio di $U^{-1}B$, ed è contenuto in un ideale massimale $\mathfrak{n}$. Per il @thm:lclz-prime-correspondence, la controimmagine $\mathfrak{q}'$ di $\mathfrak{n}$ in $B$ è un primo che contiene $\mathfrak{p}'B$ e non interseca $U$. Poiché $\mathfrak{q}'$ non interseca $B \setminus \mathfrak{q}$, si ha $\mathfrak{q}' \subseteq \mathfrak{q}$. Poiché non interseca $A \setminus \mathfrak{p}'$, si ha $\mathfrak{q}' \cap A \subseteq \mathfrak{p}'$. Inoltre $\mathfrak{p}' \subseteq \mathfrak{p}'B \cap A \subseteq \mathfrak{q}' \cap A$. Quindi $\mathfrak{q}' \cap A = \mathfrak{p}'$.
:::

::: lean thm:intx-going-down
:::

Come per il going up, il teorema solleva un'intera catena, ora dall'alto verso il basso (@fig:intx-going-down). In $\mathbb{Z}[x] \subseteq \mathbb{Z}[i][x]$ la base $\mathbb{Z}[x]$ è un dominio a fattorizzazione unica, quindi è integralmente chiuso per la @prop:intx-ufd-normal. Partiamo da $(x, 2 + i)$ sopra $(x, 5)$, e scendiamo lungo $(5) \subset (x, 5)$. Sia $(2 + i)$ sia $(2 - i)$ stanno sopra $(5)$, poiché $\mathbb{Z}[i][x]/(2 \pm i) \cong \mathbb{F}_5[x]$. Solo $(2 + i)$ è contenuto in $(x, 2 + i)$, poiché $2 - i$ non è un multiplo di $2 + i$ in $\mathbb{Z}[i]$. Quindi il teorema deve scegliere tra i primi sopra $\mathfrak{p}'$, e la dimostrazione lo fa con l'insieme $U$.

::: figure fig:intx-going-down {fig=a7-intx-going-down width=0.8}
Going down in $\mathbb{Z}[x] \subseteq \mathbb{Z}[i][x]$. La catena $(0) \subset (5) \subset (x, 5)$ viene sollevata dal primo $(x, 2 + i)$ verso il basso. Il primo $(2 - i)$ sta anche lui sopra $(5)$, ma non è contenuto in $(x, 2 + i)$, quindi è barrato.
:::

## Quando il going down non vale

Senza una base integralmente chiusa, un primo di $B$ può stare sopra $\mathfrak{p}$ senza contenere nessun primo sopra $\mathfrak{p}'$. L'esempio classico incolla due rette del piano. Sia $B = k[x, y]$ e sia $A$ l'anello degli $f \in B$ con $f(0, y) = f(1, y)$. Allora $x$ è radice di $T^2 - T - (x^2 - x)$ con $x^2 - x \in A$, quindi $B = A[x]$ è intero su $A$. Lo spettro è il piano con la retta $x = 0$ incollata alla retta $x = 1$ (@fig:intx-counterexample). L'origine e il punto $(1, 0)$ diventano un unico punto di $\operatorname{Spec} A$. La retta $x + y = 1$ passa per $(1, 0)$ ma non per l'origine. Sopra il punto incollato, la retta passa solo per $(1, 0)$. Quindi da $(x - 1, y)$ si può scendere al primo di questa retta, mentre da $(x, y)$ no. Lo dimostra l'@exr:intx-going-down-fails.

::: figure fig:intx-counterexample {fig=a7-intx-counterexample width=0.7}
Il going down non vale per $A \subseteq k[x, y]$, dove $A$ incolla la retta $x = 0$ alla retta $x = 1$. L'origine $\mathfrak{q} = (x, y)$ e il punto $(1, 0)$ stanno sopra lo stesso primo di $A$. La retta $x + y = 1$ dà un primo più piccolo di $A$. L'unico primo di $k[x, y]$ sopra di esso è $(x + y - 1)$, la cui retta passa per $(1, 0)$ e non per l'origine.
:::

L'anello di base $A$ non è integralmente chiuso: $x = (x^3 - x^2)/(x^2 - x)$ appartiene al suo campo delle frazioni ed è intero su $A$, ma $x \notin A$.

Anche l'anello $B$ deve essere un dominio. Sia $A = k[x]$ e $B = k[x, y]/(xy, y^2 - y) \cong k[x] \times k$. Il primo $(x, y - 1)$ sta sopra $(x)$ e non contiene altri primi, quindi non contiene nessun primo sopra $(0)$.

La @fig:intx-map raccoglie i risultati di questa sezione e delle tre precedenti. Le algebre finite sono intere, e per le estensioni intere valgono il lying over, il going up e l'incomparabilità. Il going down richiede di più.

::: figure fig:intx-map {fig=a7-intx-map width=0.9}
I risultati del capitolo finora. Un'algebra finita è intera, e un'algebra intera finitamente generata è finita. Per le estensioni intere valgono il lying over, il going up e l'incomparabilità, quindi conservano la dimensione. Il going down richiede in più una base integralmente chiusa e, in alto, un dominio.
:::

::: check chk:intx-going-down
1. Trova i primi di $\mathbb{Z}[i][x]$ sopra $(5)$ che sono contenuti in $(x - 2, 2 - i)$.
2. Nella dimostrazione, perché $U$ non contiene $0$?
3. $\mathbb{Z} \subseteq \mathbb{Z}[\sqrt{-3}]$ rientra nel @thm:intx-going-down? Verifica direttamente che vale il going down.
:::
