---
title: Vedere un gruppo attraverso i suoi quozienti finiti
source: content/G17-geometric-group-theory/01-cayley-graphs/08-wmet-residual.md
source_hash: "b1c37abd"
translator: agent
reviewed_by: ""
---

Un intero $k \ne 0$ non è $0$ modulo un certo $m$. Così i quozienti finiti di $\mathbb{Z}$ vedono ogni elemento. Per quali gruppi vale questo?

::: definition def:wmet-residually-finite (Gruppi residualmente finiti)
Un gruppo $G$ è un **gruppo residualmente finito** se per ogni $g \ne 1$ in $G$ esiste un omomorfismo $\varphi$ da $G$ a un gruppo finito con $\varphi(g) \ne 1$.
:::

Per il @lem:wmet-finitely-many questo significa che i sottogruppi di indice finito in $G$ hanno intersezione $\{ 1 \}$. La proprietà passa ai sottogruppi, per restrizione di $\varphi$.

::: proposition prop:wmet-integer-matrices (Gruppi di matrici intere)
Ogni sottogruppo di $\mathrm{GL}(n, \mathbb{Z})$ è residualmente finito.
:::

::: proof
Sia $A \ne I$ in $\mathrm{GL}(n, \mathbb{Z})$. Scegli un intero $m$ maggiore dei valori assoluti di tutti gli elementi di $A - I$. La riduzione modulo $m$ è un omomorfismo nel gruppo finito $\mathrm{GL}(n, \mathbb{Z}/m)$. Qualche elemento di $A - I$ non è $0$, quindi non è $0$ modulo $m$, e $A$ non va in $I$.
:::

Quindi $\mathbb{Z}^n$ e $H(\mathbb{Z})$ sono residualmente finiti. Per $BS(1, 2)$ riduci le applicazioni $u \mapsto 2^ku + d$ modulo un primo dispari grande. Per $L_2$ immagina la strada che si avvicina a una circonferenza con molte lampade. Malcev dimostrò che ogni gruppo finitamente generato di matrici sopra un campo qualsiasi è residualmente finito [@malcev1940]. Noi non usiamo questo risultato. Il gruppo deve essere finitamente generato: le matrici $\begin{pmatrix} 1 & q \\ 0 & 1 \end{pmatrix}$ con $q \in \mathbb{Q}$ formano un gruppo isomorfo a $\mathbb{Q}$, che non è residualmente finito (@exr:wmet-rationals).

::: proposition prop:wmet-free-residual (Gruppi liberi)
Ogni gruppo libero $F(S)$ è residualmente finito.
:::

::: proof
Sia $w = x_1 \cdots x_k$ una parola ridotta con $k \ge 1$. Cerchiamo permutazioni $\sigma_s$ di $\{ 0, 1, \dots, k \}$, una per ogni $s \in S$, tali che $w$ mandi $k$ in $0$. La lettera $x_i$ deve mandare $i$ in $i - 1$. Quindi per $x_i = s$ chiediamo $\sigma_s(i) = i - 1$, e per $x_i = s^{-1}$ chiediamo $\sigma_s(i - 1) = i$. Queste richieste non entrano in conflitto. Due di loro potrebbero dare due valori a $\sigma_s(i)$, o lo stesso valore $i$ a due punti, solo se $x_ix_{i+1}$ è $ss^{-1}$ o $s^{-1}s$, ma $w$ è ridotta. Così ogni $\sigma_s$ è un'applicazione iniettiva tra due sottoinsiemi di un insieme finito, e si estende a una permutazione. Per il @thm:pres-universal le $\sigma_s$ danno un omomorfismo da $F(S)$ a un gruppo finito, e $w$ non va in $1$.
:::

## Due conseguenze

::: definition def:wmet-hopfian (Gruppi hopfiani)
Un gruppo $G$ è un **gruppo hopfiano** se ogni omomorfismo suriettivo $G \to G$ è un isomorfismo.
:::

::: theorem thm:wmet-malcev (Teorema di Malcev)
Ogni gruppo finitamente generato e residualmente finito è hopfiano.
:::

::: proof
Sia $\varphi \colon G \to G$ suriettivo con $\varphi(g) = 1$ per qualche $g \ne 1$. Scegli un omomorfismo $\psi$ in un gruppo finito $Q$ con $\psi(g) \ne 1$. Per $n \ge 0$ poni $\psi_n = \psi \circ \varphi^n$. Poiché $\varphi^n$ è suriettivo, esiste $g_n$ con $\varphi^n(g_n) = g$. Allora $\psi_n(g_n) = \psi(g) \ne 1$, ma $\psi_m(g_n) = 1$ per ogni $m > n$, poiché $\varphi^m(g_n) = \varphi^{m-n}(g) = 1$. Quindi gli omomorfismi $\psi_0, \psi_1, \dots$ sono tutti diversi. Ma un omomorfismo da $G$ a $Q$ è determinato dalle immagini di un numero finito di generatori, quindi ce ne sono solo in numero finito.
:::

Per esempio, se $n$ elementi generano $F_n$, allora sono una base: l'omomorfismo che manda le lettere in questi elementi è suriettivo, quindi è un isomorfismo. Non ogni gruppo finitamente generato è hopfiano. Baumslag e Solitar scoprirono che $BS(2, 3)$ non lo è [@baumslagsolitar1962]. L'applicazione con $a \mapsto a^2$ e $t \mapsto t$ è un omomorfismo suriettivo, poiché l'immagine contiene $a^2$ e $ta^2t^{-1} = a^3$. Manda $[tat^{-1}, a]$ in $[a^3, a^2] = 1$. Il Capitolo 6 mostra che questo commutatore non è $1$ in $BS(2, 3)$. Quindi $BS(2, 3)$ non è residualmente finito.

::: theorem thm:wmet-mckinsey (I quozienti finiti risolvono il problema della parola)
Ogni gruppo finitamente presentato e residualmente finito ha problema della parola risolubile.
:::

::: proof
Sia $G = \langle S \mid R \rangle$ con $S$ e $R$ finiti, e sia $w$ una parola in $S$. Esegui due ricerche a turno, un passo per volta. La prima elenca tutti i prodotti di coniugati degli elementi $r^{\pm 1}$, e si ferma se appare la forma ridotta di $w$. La seconda percorre $m = 1, 2, \dots$ e tutte le famiglie di permutazioni $\sigma_s \in S_m$ con $s \in S$. Controlla se ogni relatore va in $1$, così che la famiglia dà un omomorfismo $G \to S_m$, e si ferma se $w$ non va in $1$. Se $w = 1$ in $G$, si ferma solo la prima ricerca. Se $w \ne 1$, si ferma solo la seconda: qualche quoziente finito di $G$ vede $w$, e un gruppo finito si immerge in qualche $S_m$.
:::

McKinsey usò questo principio per classi di algebre nel 1943 [@mckinsey1943]. Non richiede una stima della funzione di Dehn, ma non dà nemmeno una stima del tempo. Con il @thm:pres-novikov-boone mostra che qualche gruppo finitamente presentato non è residualmente finito.

::: check chk:wmet-residual
1. Trova un quoziente finito di $\mathbb{Z}^2$ in cui $(6, 10)$ non sia $0$.
2. Quali permutazioni dà la dimostrazione della @prop:wmet-free-residual per $w = ab$?
3. $\mathbb{Z}^\infty = \bigoplus_{\mathbb{N}} \mathbb{Z}$ è hopfiano?
:::
