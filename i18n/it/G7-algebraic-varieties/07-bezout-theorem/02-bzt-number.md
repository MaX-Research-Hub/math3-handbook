---
title: Il numero di intersezione
source: content/G7-algebraic-varieties/07-bezout-theorem/02-bzt-number.md
source_hash: "4a2fa237"
translator: agent
reviewed_by: ""
---

## La definizione

Intorno a un punto comune $p$, due curve $f = 0$ e $g = 0$ hanno un anello loro: l'anello locale del piano in $p$, modulo $f$ e $g$. Per la parabola $f = y - x^2$ e la retta $g = y$ questo anello è $k[x]/(x^2)$, di dimensione $2$ su $k$. Per $g = y - x$ è $k$, di dimensione $1$. Prendiamo questa dimensione come numero.

Sia $\mathcal{O}_p = \mathcal{O}_{\mathbb{P}^2, p}$ l'anello locale del piano in $p$. Una forma $F$ di grado $d$ non è una funzione, ma $F/L^d$ appartiene a $\mathcal{O}_p$ se $L$ è una forma lineare con $L(p) \ne 0$. Un'altra scelta $L'$ moltiplica $F/L^d$ per l'unità $(L/L')^d$. Quindi per forme non nulle $F$ e $G$ di gradi $d$ ed $e$ l'ideale
$$ (F, G)_p = \left( \frac{F}{L^d}, \frac{G}{L^e} \right) \subseteq \mathcal{O}_p $$
non dipende da $L$.

::: definition def:bzt-number (Numero di intersezione)
Siano $F$ e $G$ forme non nulle in $k[x, y, z]$ e $p \in \mathbb{P}^2$. Fattori ripetuti e fattori comuni sono ammessi. Il **numero di intersezione di due curve piane** $F$ e $G$ in $p$ è
$$ i_p(F, G) = \dim_k \mathcal{O}_p/(F, G)_p , $$
un intero $\ge 0$ oppure $\infty$. Per polinomi non nulli $f, g \in k[x, y]$ e $p \in \mathbb{A}^2$ poni $i_p(f, g) = \dim_k \mathcal{O}_{\mathbb{A}^2, p}/(f, g)$.
:::

::: lean def:bzt-number
:::

Le due versioni coincidono. Se $p = [a : b : 1]$, prendi $L = z$. Allora $\mathcal{O}_p$ è la localizzazione di $k[x, y]$ nell'ideale massimale $(a, b)$ (@prop:mrat-local-ring), e $F/z^d$ è la deomogeneizzazione $f = F(x, y, 1)$. Quindi $i_p(F, G) = i_{(a, b)}(f, g)$, e lo stesso vale negli altri pezzi affini. Un cambio di coordinate $T$ di $\mathbb{P}^2$ induce un isomorfismo $\mathcal{O}_{T(p)} \to \mathcal{O}_p$, $u \mapsto u \circ T$. Trasforma $(F, G)_{T(p)}$ in $(F \circ T, G \circ T)_p$. Quindi il numero non dipende dalle coordinate.

Per una retta conosciamo già il numero. Sia $f = y$ e $p = (a, 0)$. Allora $\mathcal{O}_p/(y, g)$ è il quoziente di $k[x]_{(x - a)}$ per $g(x, 0)$, e quindi
$$ i_{(a, 0)}(y, g) = \text{ordine dello zero di } g(x, 0) \text{ in } x = a , $$ {#eq:bzt-line}
che è $\infty$ se $g(x, 0) = 0$. Dopo un cambio di coordinate, questo è il numero della @prop:pcrv-lines per una retta qualsiasi.

::: proposition prop:bzt-finite (Quando il numero è zero o infinito) {lean="none: the Lean files define the intersection number as a dimension over k, but its finiteness needs the Nullstellensatz for the ideal (f, g) in the local ring, which Mathlib does not give as a short proof"}
Siano $F$ e $G$ forme non nulle in $k[x, y, z]$ e $p \in \mathbb{P}^2$.

1. $i_p(F, G) = 0$ se e solo se $F(p) \ne 0$ oppure $G(p) \ne 0$.
2. $i_p(F, G)$ è finito se e solo se $F$ e $G$ non hanno un fattore irriducibile comune che si annulla in $p$.
:::

::: proof
Sia $p$ l'origine di un pezzo affine, con $f$ e $g$ le deomogeneizzazioni. Sia $\mathcal{O} = k[x, y]_{(x, y)}$ con ideale massimale $\mathfrak{m} = (x, y)\mathcal{O}$. Un fattore irriducibile di $F$ che si annulla in $p$ diventa un fattore irriducibile di $f$ che si annulla nell'origine, e viceversa (@lem:pvar-homogenization).

*Parte 1.* Il quoziente è $0$ esattamente quando $(f, g) = \mathcal{O}$. In un anello locale questo significa che $f$ oppure $g$ è un'unità, cioè non è $0$ nell'origine.

*Parte 2, un fattore comune.* Sia $h$ un fattore irriducibile comune con $h(0, 0) = 0$, e supponi che $\mathcal{O}/(f, g)$ abbia dimensione finita $N$. Allora il suo quoziente $M = \mathcal{O}/(h)$ ha dimensione al più $N$. Per il lemma di Nakayama (@thm:jrad-nakayama) la catena $M \supseteq \mathfrak{m}M \supseteq \mathfrak{m}^2M \supseteq \cdots$ è stretta finché raggiunge $0$. Quindi $\mathfrak{m}^NM = 0$, e $x^N$ e $y^N$ appartengono a $h\mathcal{O}$. Elimina i denominatori: $ux^N = ha$ con polinomi $u$ e $a$, e $u(0, 0) \ne 0$. L'irriducibile $h$ non divide $u$, quindi divide $x$. Allo stesso modo divide $y$. Questo è impossibile.

*Parte 2, nessun fattore comune.* Scrivi $f = cf_1$ e $g = cg_1$, dove $c$ è un massimo comune divisore di $f$ e $g$. Per ipotesi $c(0, 0) \neq 0$. Quindi $c$ è un'unità di $\mathcal{O}$ e $(f, g)\mathcal{O} = (f_1, g_1)\mathcal{O}$. L'insieme $V(f_1, g_1)$ è finito (@prop:avar-plane-closed). Scegli un polinomio $u$ con $u(0, 0) \neq 0$ che si annulla nei punti di $V(f_1, g_1)$ diversi dall'origine. Allora $ux$ e $uy$ si annullano su $V(f_1, g_1)$. Per il Nullstellensatz (@thm:avar-dictionary) esiste $N$ tale che $(ux)^N, (uy)^N \in (f_1, g_1)$. Poiché $u$ è un'unità di $\mathcal{O}$, sia $x^N$ sia $y^N$ appartengono a $(f, g)\mathcal{O}$.

Quindi $\mathcal{O}/(f, g)$ è un quoziente di $\mathcal{O}/(x^N, y^N)$. In $k[x, y]/(x^N, y^N)$ ogni polinomio con termine costante non nullo è invertibile, perché è una costante più un elemento nilpotente. Quindi questo anello è già $\mathcal{O}/(x^N, y^N)$. La sua dimensione è $N^2$.
:::

## Conteggio dei monomi

::: example ex:bzt-cusp-node (Una cuspide e un nodo)
Siano $F = y^2z - x^3$ e $G = y^2z - x^3 - x^2z$. Nell'origine si ha $g - f = -x^2$, quindi l'ideale è
$$ (y^2 - x^3, x^2) = (y^2, x^2) . $$
Il quoziente ha base $1, x, y, xy$, e il numero è $4$.

In un punto comune vale $x^2z = 0$. Se $z = 0$, allora $x = 0$ per $F = 0$. Quindi l'unico altro punto comune è $q = [0 : 1 : 0]$. Nella parte $y = 1$ le equazioni sono $z = x^3$ e $z = x^3 + x^2z$. L'ideale è $(z - x^3, x^2z) = (z - x^3, x^5)$, e il quoziente è $k[x]/(x^5)$. Quindi $i_q(F, G) = 5$, e $4 + 5 = 9 = 3 \cdot 3$. Questo vale in ogni caratteristica (@fig:bzt-cusp-node).
:::

::: figure fig:bzt-cusp-node {fig=g7-bzt-cusp-node width=0.95}
La cuspide $y^2 = x^3$ e il nodo $y^2 = x^3 + x^2$ (tratteggiato) in due pezzi affini del piano. A sinistra la parte $z = 1$ con il numero $4$ nell'origine, a destra la parte $y = 1$ con il numero $5$ nel punto $[0 : 1 : 0]$. Nessuna delle due parti mostra tutti e due i punti.
:::

In generale una base di monomi ha l'aspetto di una scala. Una seconda coppia nell'origine lo mostra: $f = y^2 - x^3$ e $g = x^2y$. Qui $y^2$ è uguale a $x^3$, e $x^5 = x^2y^2 = 0$ e $y^3 = x^3y = 0$. Quindi i sette monomi
$$ 1, \; x, \; x^2, \; x^3, \; x^4, \; y, \; xy $$
generano il quoziente. Vedremo nella @sec:bzt-rules che il numero è $7$, quindi formano una base (@fig:bzt-stairs).

::: figure fig:bzt-stairs {fig=g7-bzt-stairs width=0.85}
La casella nella colonna $a$ e riga $b$ rappresenta $x^ay^b$. Le caselle riempite danno una base di $\mathcal{O}/(f, g)$, a sinistra per $(y^2 - x^3, x^2)$ e a destra per $(y^2 - x^3, x^2y)$. Gli altri monomi sono $0$ nel quoziente oppure uguali a uno della base, come $y^2 = x^3$ a destra.
:::

::: check chk:bzt-number
1. Calcola $i_p(y - x^2, y - x^3)$ in $p = (0, 0)$ e in $p = (1, 1)$.
2. Per quali punti $p$ il numero $i_p(xy, xz)$ è infinito?
:::
