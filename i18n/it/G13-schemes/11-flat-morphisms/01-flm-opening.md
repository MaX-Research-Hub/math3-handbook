---
title: Quali famiglie sono buone
source: content/G13-schemes/11-flat-morphisms/01-flm-opening.md
source_hash: "f21fe8a2"
translator: agent
reviewed_by: ""
---

## Due famiglie di anelli

Confronta le due famiglie della @fig:flm-opening con i loro anelli di funzioni. Sia $k$ un campo.

La famiglia delle iperboli è il morfismo $\mathbb{A}^2_k \to \mathbb{A}^1_k$, $(x, y) \mapsto xy$. Il suo anello è $B = k[x, y]$, un modulo su $A = k[t]$ con $t = xy$. Per l'@eq:flt-xy-basis è libero, con base
$$ 1,\ x,\ x^2,\ \dots,\ y,\ y^2,\ \dots . $$ {#eq:flm-xy-basis}
L'anello della fibra sopra $t = c$ è $k[x, y]/(xy - c)$, e ha la stessa base su $k$. Questo vale per $c \neq 0$, dove la fibra è una curva liscia, e per $c = 0$, dove è formata da due rette. Una funzione su una fibra è una somma finita $\sum a_ix^i + \sum b_jy^j$. Se gli $a_i$ e i $b_j$ dipendono da $t$, allora ottieni una funzione su tutte le fibre. Nessuna funzione appare o scompare in $t = 0$.

Lo scoppiamento ha una carta con coordinate $x$ e $u$ e l'applicazione $(x, u) \mapsto (x, xu)$ nel piano. Il suo anello $k[x, u]$ è un modulo su $k[x, y]$ con $y = xu$. Le due funzioni $1$ e $u$ soddisfano la relazione
$$ y \cdot 1 - x \cdot u = 0 . $$ {#eq:flm-blow-up-relation}
Sopra un punto $(a, b)$ con $a \neq 0$ questa dice che $u$ è la costante $b/a$. Sopra l'origine dice $0 = 0$, e lì $u$ è libera di muoversi lungo una retta. Quindi la fibra sopra l'origine ha più funzioni delle vicine: $1, u, u^2, \dots$ diventano indipendenti. La relazione ha coefficienti che si annullano nell'origine, e non deriva da relazioni più semplici prive di questo difetto. Il criterio algebrico (A7, @thm:flt-equational) dice che un modulo è piatto esattamente quando questo non accade mai.

## Più e meno punti

::: example ex:flm-small (Quattro piccole famiglie)
1. Sia $B = k[t, y]/(ty)$ su $k[t]$. La fibra sopra $t = c$ è $\operatorname{Spec} k[y]/(cy)$, un punto per $c \neq 0$ e una retta per $c = 0$. La funzione $y$ è $0$ lontano da $t = 0$, e non è $0$ in $t = 0$. Si ha $t \cdot y = 0$, quindi $B$ ha torsione e non è piatto.
2. Sia $B = k[t, x]/(x^2 - t)$. Per $c \neq 0$ la fibra ha due punti $\pm\sqrt{c}$, se la caratteristica non è $2$ e $c$ è un quadrato. Per $c = 0$ ne ha uno. Ma $B$ è libero su $k[t]$ con base $1, x$. La fibra sopra $0$ è $\operatorname{Spec} k[x]/(x^2)$, un punto con anello di dimensione $2$. Quindi conta comunque come due punti.
3. Sia $B = \mathbb{Z}[1/2]$ su $\mathbb{Z}$, come nell'@ex:aff-half-fibres. La fibra sopra ogni primo dispari è un punto, e la fibra sopra $2$ è vuota. $B$ è una localizzazione di $\mathbb{Z}$, quindi è piatto (@prop:flt-limits).
4. Sia $B = \mathbb{Z}[x]/(6x)$. Sopra i primi $2$ e $3$ la fibra è una retta, ed è un punto sopra tutti gli altri punti di $\operatorname{Spec}\mathbb{Z}$. L'elemento $x$ è torsione, e $B$ non è piatto.
:::

Una famiglia piatta può perdere punti: nel terzo esempio il punto $x = 1/2$ sopra $p$ va all'infinito per $p = 2$. Nella @sec:aff-fibres il numero di punti, contati con i gradi, era costante per un'algebra libera di rango finito. La piattezza non lo garantisce. Vieta che qualcosa *appaia* sopra un punto speciale. Per un morfismo finito e piatto nulla può andare all'infinito, e il numero è costante (@exr:flm-degree).

::: check chk:flm-opening
1. Scrivi $x^3y^2 + xy + y^4$ nella base dell'@eq:flm-xy-basis con coefficienti in $k[t]$.
2. Per quali $c$ l'anello $k[x, y]/(xy - c)$ è un dominio? La piattezza vede la differenza?
3. $k[t, x]/(tx - 1)$ è piatto su $k[t]$? Quali fibre sono vuote?
4. Trova un elemento di torsione non nullo di $k[t, x]/(t^2x - t)$ su $k[t]$.
:::
