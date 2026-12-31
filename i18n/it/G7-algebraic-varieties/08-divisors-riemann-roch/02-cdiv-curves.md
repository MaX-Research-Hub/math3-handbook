---
title: Curve proiettive lisce e i loro campi
source: content/G7-algebraic-varieties/08-divisors-riemann-roch/02-cdiv-curves.md
source_hash: "44fbcb54"
translator: agent
reviewed_by: ""
---

## Ordini su una curva liscia

::: definition def:cdiv-curve (Curva proiettiva liscia)
Una **curva proiettiva liscia** è una [[projective-variety|varietà proiettiva]] irriducibile, liscia e di dimensione $1$.
:::

::: lean def:cdiv-curve
:::

In questo capitolo la parola *curva* e la lettera $C$ indicano una curva proiettiva liscia, salvo diversa indicazione. La retta $\mathbb{P}^1$ è una curva. Per il @cor:bzt-smooth-irreducible l'insieme degli zeri $V(F) \subseteq \mathbb{P}^2$ di una forma liscia $F$ di grado $d \ge 1$ è una curva, e la chiamiamo *curva piana liscia* di grado $d$. Usiamo spesso due fatti. Un sottoinsieme chiuso di $C$ che non è $C$ è finito, per la definizione di dimensione. E due aperti non vuoti di $C$ si incontrano, poiché $C$ è irriducibile.

Sia $p \in C$. L'anello locale $\mathcal{O}_{C,p}$ è formato dalle funzioni di $k(C)$ che sono regolari in $p$. Il suo campo delle frazioni è $k(C)$ e la sua dimensione di Krull è $1$. Poiché $p$ è un punto liscio, $\mathcal{O}_{C,p}$ è un [[regular-local-ring|anello locale regolare]] (@thm:tspc-cotangent). Un anello locale regolare di dimensione $1$ è un [[discrete-valuation-ring|anello di valutazione discreta]] (A7, @prop:rlr-dimension-one). Esiste quindi una funzione $t \in \mathcal{O}_{C,p}$ che genera l'ideale massimale $\mathfrak{m}_p$. Ogni elemento non nullo $f \in k(C)$ si scrive come $f = t^n u$ con un unico intero $n$ e un'unica unità $u$ di $\mathcal{O}_{C,p}$. Per $f \in \mathcal{O}_{C,p}$ questo è A7, @lem:dede-powers, e in generale $f$ è un quoziente di due di queste funzioni.

::: definition def:cdiv-order (Ordine in un punto)
L'**ordine in un punto** $p \in C$ di una funzione non nulla $f \in k(C)$ è questo numero $n$, scritto $\operatorname{ord}_p f$. Poni $\operatorname{ord}_p 0 = \infty$. Una funzione $t$ con $\operatorname{ord}_p t = 1$ è un [[uniformizer|uniformizzante]] in $p$. Se $n > 0$, allora $p$ è uno *zero* di $f$ di ordine $n$. Se $n < 0$, allora $p$ è un *polo* di $f$ di ordine $-n$.
:::

::: lean def:cdiv-order
:::

L'ordine è una [[discrete-valuation|valutazione discreta]], quindi
$$ \operatorname{ord}_p(fg) = \operatorname{ord}_p f + \operatorname{ord}_p g , \qquad \operatorname{ord}_p(f + g) \ge \min(\operatorname{ord}_p f, \operatorname{ord}_p g) , $$ {#eq:cdiv-order-rules}
con uguaglianza a destra se i due ordini sono diversi. Le funzioni di ordine almeno $0$ sono quelle regolari in $p$, e hanno un valore $f(p) \in k$. Le funzioni di ordine almeno $1$ sono quelle con $f(p) = 0$.

Sulla retta, $t - a$ è un uniformizzante in $a$ e $1/t$ lo è in $\infty$, quindi gli ordini sono quelli della Sezione 8.1. In un punto $p$ di una curva piana liscia, siano $L$ e $M$ forme lineari con $L(p) = 0$ e $M(p) \ne 0$. Per il @thm:pcrv-dvr la funzione $L/M$ è un uniformizzante in $p$ se $L = 0$ non è la retta tangente in $p$.

::: example ex:cdiv-cubic-orders (Ancora la cubica)
Sia $\operatorname{char} k \ne 2$ e $C : y^2 = x^3 - x$, con il punto $O$ all'infinito. La retta tangente in $O$ è $z = 0$, quindi lì $w = x/y$ è un uniformizzante. Per l'@eq:cdiv-cubic-infinity e l'@eq:cdiv-cubic-orders, $\operatorname{ord}_O x = -2$ e $\operatorname{ord}_O y = -3$. Nel punto $(0, 0)$ la retta tangente è $x = 0$. Quindi $y$ è un uniformizzante, e $x = y^2/(x^2 - 1)$ ha ordine $2$. Allo stesso modo $x - 1$ e $x + 1$ hanno ordine $2$ in $(1, 0)$ e $(-1, 0)$. In un punto $(a, b)$ con $b \ne 0$ la retta tangente non è verticale, e $x - a$ è un uniformizzante.
:::

::: lemma lem:cdiv-finite (Un numero finito di zeri e poli) {lean="none: Mathlib has no function field of a smooth projective curve with its orders at points, so the finiteness of zeros and poles has no statement there"}
Una funzione non nulla $f \in k(C)$ ha solo un numero finito di zeri e poli.
:::

::: proof
Il dominio di definizione di $f$ è un aperto non vuoto, quindi il suo complementare è finito. Questo complementare è l'insieme dei poli. Gli zeri di $f$ sono i poli di $1/f$.
:::

## Le applicazioni razionali sono morfismi

L'applicazione $(x, y) \mapsto [x : y]$ del piano non ha valore in $(0, 0)$, e nessuna scelta di un valore in quel punto dà un morfismo. Su una curva liscia questo non può accadere (@fig:cdiv-extend). Sia $C$ la cubica di prima e $p = (0, 0)$. Per un punto $q \ne p$ della curva affine prendi la retta per $p$ e $q$. Questa è l'applicazione razionale $q \mapsto [x : y]$. Tutte e due le coordinate si annullano in $p$. Dividi tutte e due per $y$, la funzione di ordine minore. Poiché $x/y = y/(x^2 - 1)$, l'applicazione è $[y/(x^2 - 1) : 1]$ vicino a $p$. In $p$ ha valore $[0 : 1]$, che è la retta tangente.

::: figure fig:cdiv-extend {fig=g7-cdiv-extend width=0.72}
I punti reali di $y^2 = x^3 - x$ e alcune rette per $p = (0, 0)$ e un secondo punto $q$ della curva. L'applicazione razionale che manda $q$ nella sua retta a prima vista non ha un valore in $p$. Quando $q$ si avvicina a $p$, le rette tendono alla tangente $x = 0$, e questo è il valore in $p$.
:::

::: proposition prop:cdiv-extend (Applicazioni razionali da una curva liscia) {lean="none: Mathlib has no rational maps from curves to projective varieties, so their extension at smooth points has no statement there"}
Sia $U$ una varietà quasi-proiettiva irriducibile di dimensione $1$ i cui punti sono tutti lisci, e sia $Y$ una varietà proiettiva. Ogni applicazione razionale $\varphi : U \dashrightarrow Y$ è un morfismo: il suo dominio di definizione è $U$.
:::

::: proof
Sia $Y \subseteq \mathbb{P}^n$ e $p \in U$. L'applicazione è $q \mapsto [f_0(q) : \dots : f_n(q)]$ su un aperto non vuoto, con funzioni $f_i \in k(U)$ non tutte nulle. Gli ordini in $p$ delle funzioni di $k(U)$ sono definiti come su $C$, poiché conta solo l'anello locale in $p$. Sia $m$ il più piccolo dei numeri $\operatorname{ord}_p f_i$, e sia $t$ un uniformizzante in $p$. Le funzioni $g_i = t^{-m}f_i$ sono regolari in $p$, e una di queste, diciamo $g_j$, non è nulla in $p$. Sia $V$ un intorno aperto di $p$ in cui tutte le $g_i$ sono regolari e $g_j$ non ha zeri. Allora $\psi : q \mapsto [g_0(q) : \dots : g_n(q)]$ è un morfismo $V \to \mathbb{P}^n$, e coincide con $\varphi$ su un aperto denso di $V$. L'insieme $\psi^{-1}(Y)$ è chiuso in $V$ e contiene questo insieme denso. Quindi $\psi$ manda $V$ in $Y$, e $p$ appartiene al dominio di $\varphi$.
:::

Ogni ipotesi è necessaria. Il piano ha dimensione $2$. Per $\operatorname{char} k \ne 2$ il nodo $y^2 = x^2 + x^3$ non è liscio, e l'applicazione $[x : y]$ ha due limiti nel suo punto doppio. Se $Y$ è $\mathbb{A}^1$ e quindi non è proiettiva, allora $1/t$ non ha valore in $t = 0$. Con $Y = \mathbb{P}^1$ ha valore $\infty$. In questo modo ogni $f \in k(C)$ non costante è un morfismo $f : C \to \mathbb{P}^1$, e i suoi poli sono i punti sopra $\infty$.

::: corollary cor:cdiv-fields (Curve e campi) {lean="none: Mathlib has no morphisms of smooth projective curves and no function fields of them, so the equivalence with fields has no statement there"}
Siano $C$ e $C'$ curve proiettive lisce.

1. Un morfismo $\varphi : C \to C'$ è costante o suriettivo.
2. L'applicazione $\varphi \mapsto \varphi^*$ è una biiezione dalle applicazioni suriettive $C \to C'$ agli omomorfismi di $k$-algebre $k(C') \to k(C)$.
3. Se $k(C) \cong k(C')$ come $k$-algebre, allora $C \cong C'$.
:::

::: proof
1. L'immagine $\varphi(C)$ è chiusa (@cor:mrat-image). Se non è $C'$, è finita. È anche irriducibile, quindi è un punto.
2. Per il @thm:mrat-function-fields gli omomorfismi corrispondono alle applicazioni razionali dominanti. Per la @prop:cdiv-extend queste sono morfismi, e per la parte 1 un morfismo dominante è suriettivo.
3. Sia $\varphi$ un isomorfismo dei campi e $\psi$ la sua inversa. Allora $\psi \circ \varphi$ e $\varphi \circ \psi$ sono le applicazioni identità dei campi. Per la parte 2 sono le applicazioni identità di $C$ e $C'$.
:::

Quindi un'applicazione birazionale tra curve proiettive lisce è un isomorfismo. Per le superfici questo è falso, e il Capitolo 9 riguarda la differenza.

## I punti sono anelli di valutazione

::: proposition prop:cdiv-points (Punti e anelli di valutazione discreta) {lean="none: Mathlib has no local rings of a smooth projective curve at its points, so the bijection with discrete valuation rings of k(C) has no statement there"}
L'applicazione $p \mapsto \mathcal{O}_{C,p}$ è una biiezione dai punti di $C$ agli anelli di valutazione discreta $V$ con $k \subseteq V$ e campo delle frazioni $k(C)$.
:::

::: proof
*Iniettiva.* Siano $p \ne q$ punti di $C \subseteq \mathbb{P}^n$. Esistono forme lineari $L$ e $M$ tali che $L(p) = 0$, $L(q) \ne 0$, e $M$ non sia $0$ né in $p$ né in $q$. La funzione $L/M$ appartiene a $\mathfrak{m}_p$ ed è un'unità di $\mathcal{O}_{C,q}$. Quindi i due anelli hanno ideali massimali diversi.

*Suriettiva.* Sia $V$ un anello con la valutazione $v$ e siano $x_0, \dots, x_n$ le coordinate di $\mathbb{P}^n$. Possiamo supporre che $x_0$ non si annulli su tutto $C$ e porre $f_i = x_i/x_0 \in k(C)$. Scegli $j$ tale che $v(f_j)$ sia il più piccolo possibile. Allora $f_j \ne 0$, poiché $f_0 = 1$, e $f_i/f_j \in V$ per ogni $i$. Queste funzioni generano l'anello delle coordinate $A$ del pezzo affine $C \cap \{ x_j \ne 0 \}$, quindi $A \subseteq V$. Sia $\mathfrak{n}$ l'ideale massimale di $V$. L'ideale primo $\mathfrak{n} \cap A$ non è $0$. Altrimenti tutti gli elementi non nulli di $A$ sarebbero unità di $V$ e $V$ conterrebbe il campo delle frazioni $k(C)$ di $A$. Un ideale primo non nullo di $A$ corrisponde a un sottoinsieme chiuso irriducibile proprio del pezzo affine, che è un punto $p$. Gli elementi di $A$ fuori da questo ideale sono unità di $V$, quindi $\mathcal{O}_{C,p} \subseteq V$.

Supponi che $V$ contenga un elemento $f \notin \mathcal{O}_{C,p}$. Allora $f = t^{-n}u$ con un uniformizzante $t$ in $p$, un'unità $u$ e $n \ge 1$. Quindi $t^{-1} = t^{n - 1}u^{-1}f \in V$, e $V$ contiene tutti gli elementi $t^{m}u'$ con $m \in \mathbb{Z}$ e $u'$ unità di $\mathcal{O}_{C,p}$. Allora $V = k(C)$, ma un anello di valutazione discreta non è un campo. Quindi $V = \mathcal{O}_{C,p}$.
:::

Per $k(t)$ questo dice che i suoi anelli di valutazione discreta su $k$ sono gli anelli dei punti $a \in k$, e uno in più, l'anello di $\infty$.

## Ogni campo ha una curva

Sia $M$ un'estensione di campo di $k$ finitamente generata di grado di trascendenza $1$. Cerchiamo una curva con questo campo di funzioni. Per il @thm:vdim-hypersurface-model esiste una curva piana, ma può avere punti singolari. La chiusura integrale li elimina.

::: theorem thm:cdiv-model (Il modello proiettivo liscio) {lean="none: Mathlib has no smooth projective model of a function field of transcendence degree 1, which needs the normalization of curves"}
Sia $M$ un'estensione di campo di $k$ finitamente generata con $\operatorname{trdeg}_k M = 1$. Esiste una curva proiettiva liscia $C$ con $k(C) \cong M$ come $k$-algebre, e due curve così sono isomorfe. I punti di $C$ corrispondono agli anelli di valutazione discreta $V$ con $k \subseteq V$ e campo delle frazioni $M$.
:::

::: proof
L'unicità è la parte 3 del @cor:cdiv-fields, e l'ultima frase è la @prop:cdiv-points. Costruiamo $C$.

*Passo 1. Due anelli.* Il campo $k$ è perfetto, poiché è algebricamente chiuso. Per il @lem:vdim-separating esiste $x \in M$ tale che $M$ è un'estensione separabile finita di $k(x)$, e $x$ è trascendente su $k$. Siano $B_1$ e $B_2$ le [[integral-closure|chiusure integrali]] di $k[x]$ e di $k[1/x]$ in $M$. Gli anelli $k[x]$ e $k[1/x]$ sono domini a ideali principali. Per A7, @prop:dede-closure, $B_1$ e $B_2$ sono [[dedekind-domain|domini di Dedekind]] con campo delle frazioni $M$. Sono finitamente generati come moduli su $k[x]$ e $k[1/x]$, quindi sono $k$-algebre finitamente generate. Invertiamo $x$ in $B_1$ e $1/x$ in $B_2$. In tutti e due i casi otteniamo la chiusura integrale di $k[x, 1/x]$ in $M$ (A7, @prop:intx-normal-local), quindi
$$ B_1[1/x] = B_2[x] . $$ {#eq:cdiv-two-rings}

*Passo 2. Le coordinate.* Siano $b_1, \dots, b_r$ elementi che generano $B_1$ insieme a $x$ come $k$-algebra, e siano $c_1, \dots, c_s$ elementi che generano $B_2$ insieme a $1/x$. Per l'@eq:cdiv-two-rings esiste $N \ge 1$ con $x^{-N}b_i \in B_2$ e $x^Nc_j \in B_1$ per ogni $i$ e $j$. Ogni $b_i$ e ogni $c_j$ soddisfa un'equazione
$$ b_i^e + a_1(x) \, b_i^{e - 1} + \dots + a_e(x) = 0 , \qquad c_j^e + a_1'(1/x) \, c_j^{e - 1} + \dots + a_e'(1/x) = 0 $$ {#eq:cdiv-integral-equations}
con polinomi $a_l$ e $a_l'$ che dipendono da $i$ e $j$, come $e$. Ingrandiamo $N$ finché è almeno uguale a tutti i gradi di questi polinomi. Considera l'elenco
$$ 1, \ x, \ x^2, \ \dots, \ x^N, \ b_1, \ \dots, \ b_r, \ x^Nc_1, \ \dots, \ x^Nc_s $$ {#eq:cdiv-model-list}
di elementi $f_0, \dots, f_m$ di $M$. Sia $J \subseteq k[X_0, \dots, X_m]$ l'ideale generato dalle forme $G$ con $G(f_0, \dots, f_m) = 0$. È il nucleo dell'omomorfismo $X_i \mapsto f_iT$ nell'anello dei polinomi $M[T]$. Quindi $J$ è un ideale primo omogeneo, e $C = V(J) \subseteq \mathbb{P}^m$ è una varietà proiettiva irriducibile con $I(C) = J$ (@thm:pvar-nullstellensatz). Non è vuota, poiché nessuna potenza di $X_0$ appartiene a $J$.

*Passo 3. Due pezzi affini.* L'anello delle coordinate del pezzo $X_i \ne 0$ di $C$ è l'anello $k[f_0/f_i, \dots, f_m/f_i] \subseteq M$, se $f_i \ne 0$. Per $f_0 = 1$ tutte le $f_j$ stanno in $B_1$, e comprendono $x$ e le $b_i$. Quindi l'anello è $B_1$. Per $f_N = x^N$ i quozienti sono $x^{-N}, \dots, x^{-1}, 1$, le $x^{-N}b_i$ e le $c_j$. Stanno in $B_2$ e lo generano. Quindi l'anello è $B_2$. Quindi $k(C) = M$ e $\dim C = 1$ (@thm:vdim-trdeg). Gli anelli locali di $C$ nei punti dei due pezzi sono localizzazioni di $B_1$ e $B_2$ in ideali massimali. Sono anelli di valutazione discreta (A7, @prop:dede-local), quindi sono regolari, e questi punti sono lisci.

*Passo 4. Nessun altro punto.* Supponi che $q \in C$ abbia $X_0(q) = 0$ e $X_N(q) = 0$. Le forme $X_i^N - X_0^{N - i}X_N^i$ per $0 < i < N$ stanno in $J$, quindi $X_i(q) = 0$ anche per questi $i$. Sia $X$ la coordinata di $b_i$. Nella prima equazione dell'@eq:cdiv-integral-equations abbiamo $\deg a_l \le N \le Nl$. Quindi ogni potenza di $x$ in $a_l(x)$ è un prodotto di $l$ elementi tra $1, x, \dots, x^N$, e $a_l(x) = A_l(1, x, \dots, x^N)$ con una forma $A_l$ di grado $l$. La forma $X^e + A_1X^{e - 1} + \dots + A_e$ in $X, X_0, \dots, X_N$ sta in $J$. In $q$ tutte le $A_l$ sono nulle, quindi $X(q) = 0$. Ora sia $X$ la coordinata di $x^Nc_j$. Moltiplica la seconda equazione per $x^{Ne}$. Allora i coefficienti sono $x^{Nl}a_l'(1/x)$. Questo è un polinomio in $x$ di grado al più $Nl$, poiché $\deg a_l' \le Nl$. Quindi è di nuovo una forma di grado $l$ in $1, x, \dots, x^N$, e $X(q) = 0$ come prima. Tutte le coordinate di $q$ sono nulle, ed è impossibile.

Quindi $C$ è l'unione dei due pezzi, ed è una curva proiettiva liscia.
:::

::: example ex:cdiv-hyperelliptic-model (La radice quadrata di un polinomio)
Sia $\operatorname{char} k \ne 2$, sia $h \in k[x]$ di grado $2m + 1$ o $2m + 2$ con $m \ge 0$ e con sole radici semplici, e sia $M = k(x, y)$ con $y^2 = h(x)$. La curva affine $y^2 = h(x)$ è liscia: un punto singolare avrebbe $2y = 0$ e $h'(x) = 0$, quindi $x$ sarebbe una radice doppia. Quindi $k[x, y]/(y^2 - h)$ è integralmente chiusa (A7, @prop:dede-local), ed è $B_1$. Sia $u = 1/x$ e $c = y/x^{m + 1}$. Allora
$$ c^2 = u^{2m + 2} \, h(1/u) = \tilde h(u) , $$ {#eq:cdiv-chart-infinity}
e $\tilde h$ è un polinomio con sole radici semplici, di grado $2m + 2$ o $2m + 1$. Quindi $B_2 = k[u, c]$. Possiamo prendere $N = m + 1$, e $b_1 = x^Nc_1 = y$. Il modello proiettivo liscio è la chiusura dell'immagine di
$$ (x, y) \mapsto [1 : x : x^2 : \dots : x^{m + 1} : y] \in \mathbb{P}^{m + 2} . $$ {#eq:cdiv-hyperelliptic-model}
Ha uno o due punti sopra $x = \infty$, quelli con $u = 0$ e $c^2 = \tilde h(0)$. Se $\deg h = 2m + 1$, allora $\tilde h(0) = 0$. C'è un solo punto, che chiamiamo $O$, e lì $c$ è un uniformizzante. La funzione $u$ ha ordine $2$. Quindi
$$ \operatorname{ord}_O x = -2 , \qquad \operatorname{ord}_O y = \operatorname{ord}_O (c \, u^{-m - 1}) = -(2m + 1) . $$ {#eq:cdiv-hyperelliptic-orders}
:::

Qui $N = m + 1$ basta: l'equazione $y^2 - h(x) = 0$ ha il coefficiente $a_2 = -h$ di grado al più $2N$, e il passo 4 richiede solo $\deg a_l \le Nl$. Per $m \ge 2$ la chiusura proiettiva di $y^2 = h(x)$ in $\mathbb{P}^2$ *non* è il modello liscio. Se $\deg h = 2m + 1 \ge 5$, la sua equazione è $y^2z^{2m - 1} = \dots$, e nel pezzo $y = 1$ ogni termine ha grado almeno $2$ in $x$ e $z$. Quindi $[0 : 1 : 0]$ è un punto singolare. Lo stesso vale per $\deg h = 2m + 2 \ge 4$. La Sezione 8.8 mostra che per $m = 2$ il modello liscio non è isomorfo a nessuna curva piana liscia.

::: check chk:cdiv-curves
1. Calcola $\operatorname{ord}_p(y - x)$ per $p = (0, 0)$, $p = (1, 0)$ e $p = O$ su $y^2 = x^3 - x$, $\operatorname{char} k \ne 2$.
2. Scrivi la funzione $x/y$ su questa curva come morfismo in $\mathbb{P}^1$ vicino a $p = (1, 0)$, e trova il suo valore lì.
3. Nell'esempio, sia $h = x^6 + 1$ con $\operatorname{char} k \ne 2, 3$. Quali punti del modello liscio stanno sopra $x = \infty$?
:::
