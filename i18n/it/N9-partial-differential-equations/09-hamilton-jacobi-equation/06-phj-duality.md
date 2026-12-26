---
title: Da H a L
source: content/N9-partial-differential-equations/09-hamilton-jacobi-equation/06-phj-duality.md
source_hash: "1dffb283"
translator: agent
reviewed_by: ""
---

Lungo una caratteristica il valore di $u$ cresce al tasso $p \cdot DH(p) - H(p)$, e la velocità è $q = DH(p)$. Per una formula per $u$ vogliamo questo tasso come funzione della velocità $q$. Per $H = \frac12 |p|^2$ è $\frac12 |q|^2$.

Sia $H \colon \mathbb{R}^n \to \mathbb{R}$ convessa e [superlineare]{.idx}, cioè
$$ \frac{H(p)}{|p|} \to \infty \qquad \text{per } |p| \to \infty . $$ {#eq:phj-superlinear}
La funzione
$$ L(q) = \max_{p \in \mathbb{R}^n} \big( p \cdot q - H(p) \big) $$ {#eq:phj-lagrangian}
si chiama lagrangiana di $H$. Nell'analisi convessa si chiama coniugato convesso o trasformata di Legendre di $H$. Dalla definizione segue subito
$$ p \cdot q \le H(p) + L(q) \qquad \text{per ogni } p, q \in \mathbb{R}^n . $$ {#eq:phj-young}

Per $n = 1$ e $q$ fissato, $p \cdot q - H(p)$ è l'altezza della retta di pendenza $q$ per l'origine sopra il grafico di $H$. L'altezza massima si trova dove il grafico ha pendenza $q$. Se trasli la retta verso il basso di $L(q)$, tocca il grafico dal basso e interseca l'asse verticale in $-L(q)$. La @fig:phj-duality lo mostra.

::: figure fig:phj-duality {fig=n9-phj-duality width=0.65}
Il grafico di $H(p) = \frac12 p^2 + \frac18 p^4$ e la retta di pendenza $q = \frac32$ per l'origine. L'altezza massima della retta sopra il grafico è $L(q) = \frac78$, in $p = 1$. La retta parallela che tocca il grafico in quel punto interseca l'asse in $-L(q)$.
:::

::: example ex:phj-powers (Potenze)
Sia $H(p) = \frac{|p|^a}{a}$ con $a > 1$, e sia $b$ il numero tale che $\frac1a + \frac1b = 1$. Per $|p| = r$ fissato, il prodotto $p \cdot q$ è al più $r|q|$, con uguaglianza se $p$ ha la direzione e il verso di $q$. La funzione $r|q| - \frac{r^a}{a}$ è massima quando $r^{a - 1} = |q|$. Questo dà $L(q) = r^a \big( 1 - \frac1a \big) = \frac{|q|^b}{b}$, poiché $r^a = |q|^{a/(a - 1)} = |q|^b$. Quindi l'@eq:phj-young è la disuguaglianza di Young. Per $a = 2$ vale $L = H$.
:::

::: proposition prop:phj-duality (L determina H) {lean="none: Mathlib has no Legendre transform of a convex superlinear function with the duality H = L*"}
Sia $H \colon \mathbb{R}^n \to \mathbb{R}$ convessa e superlineare.

1. Il massimo nell'@eq:phj-lagrangian esiste per ogni $q$, e $L$ è convessa e superlineare.
2. Per ogni $p$ esiste $q$ tale che $H(r) \ge H(p) + q \cdot (r - p)$ per ogni $r \in \mathbb{R}^n$.
3. $H(p) = \max_{q \in \mathbb{R}^n} \big( p \cdot q - L(q) \big)$ per ogni $p$.
:::

::: proof
Prima di tutto, una funzione convessa su $\mathbb{R}^n$ è lipschitziana su ogni palla $|p| \le R$, quindi $H$ è continua. Il cubo $[-R - 1, R + 1]^n$ contiene la palla $|p| \le R + 1$, e nel cubo $H$ è al più il suo valore massimo $M$ nei vertici. Lì per convessità vale $H(p) \ge 2H(0) - H(-p) \ge 2H(0) - M$, quindi $|H| \le M'$. Per $|p|, |r| \le R$ con $p \ne r$ prolunga di una lunghezza $1$ il segmento da $p$ a $r$, oltre $r$. Lungo questa retta i rapporti incrementali di $H$ crescono, quindi $\frac{H(r) - H(p)}{|r - p|} \le 2M'$.

Parte 1. Per $q$ fissato, $p \cdot q - H(p) \le |p| \big( |q| - \frac{H(p)}{|p|} \big) \to -\infty$ per $|p| \to \infty$. Quindi i valori all'esterno di una palla grande sono minori del valore in $0$, e la funzione continua ha un massimo. Per $q = (1 - \lambda)q_1 + \lambda q_2$ con $0 \le \lambda \le 1$ e ogni $p$,
$$ p \cdot q - H(p) = (1 - \lambda)(p \cdot q_1 - H(p)) + \lambda(p \cdot q_2 - H(p)) \le (1 - \lambda)L(q_1) + \lambda L(q_2) , $$
quindi $L$ è convessa. Sia $M > 0$ e $q \ne 0$. Con $p = M\frac{q}{|q|}$ ottieni $L(q) \ge M|q| - \max_{|p| = M} H(p)$. Quindi $\liminf_{|q| \to \infty} \frac{L(q)}{|q|} \ge M$, e $M$ era arbitrario.

Parte 2. Se $H$ è differenziabile in $p$, allora $q = DH(p)$ funziona (@prop:ext-convex-tangent). In generale sia $H_\varepsilon(r) = \int \varphi_\varepsilon(y) H(r - y) \, dy$ con un mollificatore $\varphi$ e $0 < \varepsilon \le 1$. Questa funzione è liscia ed è convessa come media di funzioni convesse. Quindi $H_\varepsilon(r) \ge H_\varepsilon(p) + q_\varepsilon \cdot (r - p)$ con $q_\varepsilon = DH_\varepsilon(p)$. Intorno a $p$ tutte le $H_\varepsilon$ hanno la stessa costante di Lipschitz, quindi i vettori $q_\varepsilon$ sono limitati. Una successione di questi vettori converge a un vettore $q$ (@thm:bolzano-weierstrass-rn). Poiché $H$ è continua, $H_\varepsilon(r) \to H(r)$ per ogni $r$, e la disuguaglianza passa al limite.

Parte 3. Per l'@eq:phj-young, $H(p) \ge p \cdot q - L(q)$ per ogni $q$. Sia $q$ il vettore della parte 2. Allora $q \cdot r - H(r) \le q \cdot p - H(p)$ per ogni $r$, quindi $L(q) = q \cdot p - H(p)$. Questa è $H(p) = p \cdot q - L(q)$.
:::

Se $H$ è differenziabile in $p$, allora
$$ H(p) + L(q) = p \cdot q \quad \text{se e solo se} \quad q = DH(p) , $$ {#eq:phj-equality}
poiché $p \cdot q - H(p)$ è una funzione concava di $p$, i cui massimi sono i suoi punti critici. Quindi $L(DH(p)) = p \cdot DH(p) - H(p)$ è il tasso di crescita di $u$ nell'@eq:phj-lines, come volevamo. Per $H$ non convessa la parte 3 non vale, poiché il suo secondo membro è convesso in $p$.

::: check chk:phj-duality
1. Trova $L$ per $H(p) = \frac12 |p|^2 + b \cdot p$ con $b \in \mathbb{R}^n$ fissato.
2. Trova $L$ per $H(p) = e^p$, $n = 1$, dove esiste. Perché non esiste per ogni $q$?
:::
