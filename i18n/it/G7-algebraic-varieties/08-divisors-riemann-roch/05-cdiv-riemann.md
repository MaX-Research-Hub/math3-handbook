---
title: Il teorema di Riemann
source: content/G7-algebraic-varieties/08-divisors-riemann-roch/05-cdiv-riemann.md
source_hash: "a2ac5eae"
translator: agent
reviewed_by: ""
---

## Il difetto di un divisore

Per la @prop:cdiv-bound $l(D)$ è al più $\deg D + 1$ se $\deg D \ge -1$. Quanto può essere più piccolo? Poni
$$ s(D) = \deg D + 1 - l(D) . $$ {#eq:cdiv-defect}
Su $y^2 = h(x)$ con $\deg h = 2m + 1$ e $\operatorname{char} k \ne 2$, l'@eq:cdiv-hyperelliptic-count dà $s(nO) = m$ per ogni $n$ sufficientemente grande. Per $m = 1$ e $n = 0, 1, 2, 3$ i valori sono $0, 1, 1, 1$. Il teorema di Riemann dice che su ogni curva il difetto è limitato, per tutti i divisori insieme.

::: lemma lem:cdiv-defect (Tre regole) {lean="none: the rules for s(D) = deg D + 1 - l(D) need the finiteness of l(D), which Mathlib does not have for the spaces L(D) of the Lean files"}
1. $s(0) = 0$.
2. Se $D \sim E$, allora $s(D) = s(E)$.
3. Se $D \le E$, allora $s(D) \le s(E)$.
:::

::: proof
La regola 1 è $l(0) = 1$. Divisori equivalenti hanno lo stesso grado e lo stesso $l$. Per la regola 3 passiamo da $D$ a $E$ aggiungendo un punto alla volta. A ogni passo il grado cresce di $1$ e $l$ cresce di al più $1$ (@lem:cdiv-one-step).
:::

::: theorem thm:cdiv-riemann (Teorema di Riemann) {lean="none: Mathlib has no finiteness of l(D) and no bound by the degree, which Riemann's theorem needs"}
Sia $C$ una curva proiettiva liscia.

1. Esiste un intero minimo $g \ge 0$ tale che $l(D) \ge \deg D + 1 - g$ per ogni divisore $D$ su $C$.
2. Esiste un intero $N$ tale che $l(D) = \deg D + 1 - g$ per ogni divisore $D$ con $\deg D \ge N$.
:::

::: proof
*Passo 1. Una famiglia di divisori.* Sia $x \in k(C)$ non costante e sia $n = [k(C) : k(x)]$. Sia $P$ il divisore dei poli di $x$, cioè $P = x^*[\infty]$. Ha grado $n$ (@cor:cdiv-degree-zero). Scegli una base $w_1, \dots, w_n$ di $k(C)$ su $k(x)$. Se $w_j$ ha un polo in un punto $p$ con $x(p) = a \ne \infty$, moltiplichiamo $w_j$ per una potenza di $x - a$ ed eliminiamo questo polo. Il fattore $x - a$ ha poli solo nei punti di $P$. Dopo un numero finito di passi ogni $w_j$ ha poli solo nei punti di $P$, e le $w_j$ sono ancora una base. Esiste quindi $m_0 \ge 0$ tale che $w_j \in L(m_0P)$ per ogni $j$. Per $m \ge m_0$ lo spazio $L(mP)$ contiene le funzioni
$$ x^iw_j \qquad \text{con } 0 \le i \le m - m_0 , \ 1 \le j \le n . $$ {#eq:cdiv-riemann-basis}
Sono linearmente indipendenti su $k$. Quindi $l(mP) \ge n(m - m_0 + 1)$ e
$$ s(mP) \le nm + 1 - n(m - m_0 + 1) = n(m_0 - 1) + 1 . $$ {#eq:cdiv-riemann-bound}
Il secondo membro non dipende da $m$. Lo chiamiamo $c$. Per la regola 3, $s(mP) \le c$ vale per ogni $m \ge 0$.

*Passo 2. Tutti i divisori.* Sia $D$ un divisore qualsiasi. Sia $h$ il prodotto dei fattori $(x - x(p))^{n_p(D)}$ su tutti i punti $p$ con $n_p(D) > 0$ e $x(p) \ne \infty$. In questi punti $\operatorname{ord}_p h \ge n_p(D)$. Negli altri punti con $x \ne \infty$ si ha $\operatorname{ord}_p h \ge 0 \ge n_p(D)$. Quindi $D - \operatorname{div} h$ ha coefficienti positivi solo nei punti di $P$, e $D - \operatorname{div} h \le mP$ per un opportuno $m$. Per le regole 2 e 3, $s(D) = s(D - \operatorname{div} h) \le s(mP) \le c$.

*Passo 3. Il numero $g$.* Gli interi $s(D)$ sono limitati superiormente, quindi hanno un valore massimo $g$. Per la regola 1, $g \ge s(0) = 0$. Questo è il numero minimo nella parte 1.

*Passo 4. Uguaglianza.* Sia $D_0$ un divisore con $s(D_0) = g$ e poni $N = \deg D_0 + g$. Se $\deg D \ge N$, allora la parte 1 dà $l(D - D_0) \ge \deg D - \deg D_0 + 1 - g \ge 1$. Esiste quindi un $f \in L(D - D_0)$ non nullo, e $D_0 \le D + \operatorname{div} f$. Per le regole, $g = s(D_0) \le s(D + \operatorname{div} f) = s(D) \le g$. Quindi $s(D) = g$.
:::

::: definition def:cdiv-genus (Genere)
Il numero $g$ nel @thm:cdiv-riemann è il **genere di una curva proiettiva liscia** $C$. Scriviamo anche $g(C)$.
:::

::: lean def:cdiv-genus
:::

Quindi il genere è il numero di dimensioni che la curva perde rispetto alla retta, per divisori di grado grande. È definito dal campo $k(C)$ su $k$, poiché lo sono i punti e gli ordini (@prop:cdiv-points). Curve isomorfe hanno lo stesso genere. Non si usano coordinate né topologia.

## Calcolo del genere

Per trovare $g$ basta conoscere $l(D_n)$ per una successione di divisori $D_n$ il cui grado tende a infinito: per la parte 2 del teorema $g = \deg D_n + 1 - l(D_n)$ per ogni $n$ sufficientemente grande.

::: example ex:cdiv-genus (Le curve $y^2 = h(x)$)
1. Sulla retta $l(n[\infty]) = n + 1$ per $n \ge 0$. Quindi $\mathbb{P}^1$ ha genere $0$.
2. Sia $\operatorname{char} k \ne 2$ e sia $C$ il modello liscio di $y^2 = h(x)$, dove $h$ ha grado $2m + 1$ e solo radici semplici. Per l'@eq:cdiv-hyperelliptic-count il genere è $m$. Quindi la cubica $y^2 = x^3 - x$ ha genere $1$. La curva $y^2 = x^5 - 1$ ha genere $2$ se $\operatorname{char} k \ne 2, 5$. Ogni numero $m \ge 0$ è il genere di una curva.
:::

La @fig:cdiv-ell confronta i numeri $l(nO)$ con i due limiti.

::: figure fig:cdiv-ell {fig=g7-cdiv-ell width=0.95}
I numeri $l(nO)$ per la retta e per $y^2 = h(x)$ di genere $1$, $2$ e $3$. La linea tratteggiata superiore è $n + 1$, e quella inferiore è $n + 1 - g$. Da $n = 2g - 1$ in poi i punti stanno sulla linea inferiore.
:::

Se $n < g$, allora il limite inferiore $n + 1 - g$ non è positivo e non dice niente. Il numero $N$ nella parte 2 del teorema non è esplicito. Nella Sezione 8.7 vedremo che $N = 2g - 1$ è sempre sufficiente.

::: check chk:cdiv-riemann
1. Sia $D$ un divisore di grado $5$ su una curva di genere $2$. Quali valori di $l(D)$ sono permessi dal @thm:cdiv-riemann e dalla @prop:cdiv-bound?
2. Dimostra che su una curva di genere $g$ ogni divisore $D$ con $\deg D \ge g$ è linearmente equivalente a un divisore effettivo.
3. Le curve $y^2 = x^7 - x$ e $y^2 = x^5 - x$ su $\mathbb{C}$: i loro campi di funzioni sono isomorfi su $\mathbb{C}$?
:::
