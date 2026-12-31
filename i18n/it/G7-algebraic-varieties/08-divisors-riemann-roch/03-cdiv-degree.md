---
title: Divisori e grado
source: content/G7-algebraic-varieties/08-divisors-riemann-roch/03-cdiv-degree.md
source_hash: "17b1faaa"
translator: agent
reviewed_by: ""
---

## Divisori

Scriviamo tutti gli zeri e i poli di una funzione in una sola somma formale.

::: definition def:cdiv-divisor (Divisore, grado, divisore di una funzione)
Un **divisore su una curva** $C$ è una somma formale finita $D = \sum_p n_p \, p$ di punti di $C$ con interi $n_p$. Il *grado* di $D$ è $\deg D = \sum_p n_p$. Il divisore $D$ è *effettivo* se tutti gli $n_p$ sono $\ge 0$. Scrivi $D \ge E$ se $D - E$ è effettivo. Il *divisore di una funzione* $f \in k(C)$, $f \ne 0$, è
$$ \operatorname{div} f = \sum_{p \in C} (\operatorname{ord}_p f) \, p . $$ {#eq:cdiv-div}
Un divisore di questa forma è *principale*.
:::

::: lean def:cdiv-divisor
:::

La somma nell'@eq:cdiv-div è finita per il @lem:cdiv-finite. I divisori formano un gruppo abeliano libero con i punti come base, e il grado è un omomorfismo in $\mathbb{Z}$. Scriviamo $n_p(D)$ per il coefficiente di $p$ in $D$. Per punti di $\mathbb{P}^1$ dati da numeri usiamo le parentesi quadre: $2[0] - [\infty]$ è un divisore sulla retta, non un numero. Per l'@eq:cdiv-order-rules
$$ \operatorname{div}(fg) = \operatorname{div} f + \operatorname{div} g , \qquad \operatorname{div}(1/f) = -\operatorname{div} f . $$ {#eq:cdiv-div-product}
Se $\operatorname{div} f \ge 0$, allora $f$ è regolare ovunque, quindi $f$ è costante (@cor:mrat-constant). Due funzioni con lo stesso divisore differiscono per un fattore costante.

::: example ex:cdiv-cubic-divisors (Divisori sulla cubica)
Su $y^2 = x^3 - x$ con $\operatorname{char} k \ne 2$, l'@ex:cdiv-cubic-orders dà
$$ \operatorname{div} x = 2 \, (0, 0) - 2 \, O , \qquad \operatorname{div} y = (0, 0) + (1, 0) + (-1, 0) - 3 \, O . $$ {#eq:cdiv-cubic-divisors}
Non ci sono altri zeri, poiché $x = 0$ solo in $(0, 0)$ e $y = 0$ solo in tre punti.
:::

## Il grado di un morfismo

Sia $\varphi : C \to C'$ un morfismo di curve non costante. È suriettivo, e $\varphi^*$ rende $k(C)$ un'estensione di $k(C')$ (@cor:cdiv-fields). Tutti e due i campi sono finitamente generati con grado di trascendenza $1$ su $k$, quindi questa estensione è finita.

::: definition def:cdiv-morphism-degree (Grado e indice di ramificazione) {lean="none: Mathlib has no morphisms of smooth projective curves with pullbacks of functions, so their degree and ramification indices have no statement there"}
Il **grado di un morfismo di curve** $\varphi : C \to C'$ non costante è $\deg \varphi = [k(C) : \varphi^*k(C')]$. L'*indice di ramificazione* di $\varphi$ in $p \in C$ è $e_p = \operatorname{ord}_p(\varphi^*u)$, dove $u$ è un uniformizzante in $\varphi(p)$. Se $e_p > 1$, allora $\varphi$ è *ramificato* in $p$, e $\varphi(p)$ è un *punto di diramazione*.
:::

Il numero $e_p$ non dipende da $u$, poiché $\varphi^*$ manda unità di $\mathcal{O}_{C',\varphi(p)}$ in unità di $\mathcal{O}_{C,p}$. Vale $e_p \ge 1$, e
$$ \operatorname{ord}_p(\varphi^*f) = e_p \cdot \operatorname{ord}_{\varphi(p)} f \qquad \text{per } f \in k(C') . $$ {#eq:cdiv-order-pullback}

La @fig:cdiv-fibres mostra il polinomio $t^3 - 3t$ come morfismo $\mathbb{P}^1 \to \mathbb{P}^1$. Una fibra ha tre punti in generale. Su $2$ e su $\infty$ ci sono meno punti, ma gli indici di ramificazione sommano comunque a $3$.

::: figure fig:cdiv-fibres {fig=g7-cdiv-fibres width=0.85}
Quattro fibre di $\varphi(t) = t^3 - 3t$, con $\operatorname{char} k \ne 2, 3$. I numeri grandi sono gli indici di ramificazione, e quelli piccoli sono i valori di $t$. Per esempio $t^3 - 3t - 2 = (t + 1)^2(t - 2)$. Ogni fibra ha somma $3$.
:::

::: theorem thm:cdiv-degree (Punti nelle fibre) {lean="none: Mathlib has the fundamental identity for Dedekind domains, but not for morphisms of smooth projective curves with the points of a fibre"}
Sia $\varphi : C \to C'$ un morfismo non costante tra curve proiettive lisce. Per ogni $q \in C'$
$$ \sum_{p \in \varphi^{-1}(q)} e_p = \deg \varphi . $$ {#eq:cdiv-fibre-sum}
:::

::: proof
Sia $n = \deg\varphi$, e identifichiamo $k(C')$ con la sua immagine in $k(C)$. Ogni fibra è un insieme chiuso e non è tutto $C$, quindi è finita. Per la @prop:vdim-finite-fibres il morfismo $\varphi$ è finito. Quindi $q$ ha un intorno aperto affine $V$ tale che $\varphi^{-1}(V)$ è affine e $B = k[\varphi^{-1}(V)]$ è un modulo finitamente generato su $A = k[V]$.

*Localizzazione.* Sia $S \subseteq A$ l'insieme delle funzioni con $s(q) \ne 0$. Allora $S^{-1}A = \mathcal{O}_{C',q}$ è un anello di valutazione discreta con uniformizzante $u$. L'anello $B_q = S^{-1}B$ è un modulo finitamente generato su questo anello, senza torsione, poiché è contenuto nel campo $k(C)$. Quindi è libero (A4, @cor:snf-torsion-free). Sia $r$ il suo rango. Invertendo $u$ si ottiene un dominio di dimensione $r$ sul campo $k(C')$. Questo dominio è un campo, e il suo campo delle frazioni è $k(C)$. Quindi è $k(C)$, e $r = n$. Poiché $\mathcal{O}_{C',q}/(u) = k$,
$$ \dim_k B_q/uB_q = n . $$ {#eq:cdiv-fibre-dimension}

*Gli ideali massimali.* Gli ideali massimali di $B$ corrispondono ai punti $p$ di $\varphi^{-1}(V)$. L'ideale di $p$ incontra $\varphi^*(S)$ se e solo se $\varphi(p) \ne q$. Quindi gli ideali massimali di $B_q$ corrispondono ai punti $p_1, \dots, p_s$ della fibra $\varphi^{-1}(q)$, e la localizzazione nell'ideale $\mathfrak{m}_i$ di $p_i$ è $\mathcal{O}_{C,p_i}$. Questi sono anelli di valutazione discreta. Quindi $B_q$ è un dominio di Dedekind (A7, @prop:dede-local), e
$$ uB_q = \mathfrak{m}_1^{e_1} \cdots \mathfrak{m}_s^{e_s} \quad \text{con } e_i = \operatorname{ord}_{p_i}(u) = e_{p_i} $$ {#eq:cdiv-fibre-ideal}
(A7, @thm:dede-factorization). Per il teorema cinese dei resti (A4, @thm:rcrt-crt) $B_q/uB_q$ è il prodotto degli anelli $B_q/\mathfrak{m}_i^{e_i}$. Ognuno di questi è $\mathcal{O}_{C,p_i}/(t_i^{e_i})$ con un uniformizzante $t_i$ in $p_i$. Ha base $1, t_i, \dots, t_i^{e_i - 1}$ su $k$. Quindi $\dim_k B_q/uB_q = e_1 + \dots + e_s$, e l'@eq:cdiv-fibre-dimension dà l'enunciato.
:::

Nel teorema non serve che $k(C)$ sia separabile su $k(C')$.

::: example ex:cdiv-frobenius (L'applicazione di Frobenius)
Sia $\operatorname{char} k = p > 0$, e sia $\varphi : \mathbb{P}^1 \to \mathbb{P}^1$ l'applicazione $t \mapsto t^p$. Allora $\varphi^*k(t) = k(t^p)$, e $\deg\varphi = p$. Un elemento di $k$ ha esattamente una radice $p$-esima, quindi $\varphi$ è biiettiva. Poiché $t^p - a^p = (t - a)^p$, ogni indice di ramificazione è $p$. Quindi ogni fibra è un punto contato $p$ volte. L'applicazione $\varphi$ è un morfismo biiettivo che non è un isomorfismo.
:::

::: corollary cor:cdiv-degree-zero (Tanti zeri quanti poli) {lean="none: Mathlib has no morphism to P^1 from a function on a curve, so the count of zeros and poles by [k(C) : k(f)] has no statement there"}
Sia $f \in k(C)$ non costante. Il numero di zeri di $f$ e il numero di poli di $f$, contati con i loro ordini, sono tutti e due uguali a $[k(C) : k(f)]$. Per ogni $f \in k(C)$ non nullo abbiamo $\deg \operatorname{div} f = 0$.
:::

::: proof
Considera $f$ come un morfismo $C \to \mathbb{P}^1$ (@prop:cdiv-extend). Ha grado $[k(C) : k(f)]$. La coordinata $t$ della retta è un uniformizzante in $0$, e il suo pullback è $f$. Quindi in uno zero $p$ di $f$ abbiamo $e_p = \operatorname{ord}_p f$. In un polo abbiamo $e_p = \operatorname{ord}_p(1/f) = -\operatorname{ord}_p f$. Applica il @thm:cdiv-degree alle fibre di $0$ e $\infty$.
:::

::: corollary cor:cdiv-one-pole (Un polo semplice) {lean="none: Mathlib has no morphism to P^1 from a function on a curve and no degree of morphisms of curves, so this corollary has no statement there"}
Se qualche $f \in k(C)$ ha esattamente un polo e questo polo ha ordine $1$, allora $f : C \to \mathbb{P}^1$ è un isomorfismo.
:::

::: proof
Il grado di $f$ è $1$ per il @cor:cdiv-degree-zero. Quindi $k(C) = k(f)$, e $f$ è un isomorfismo per il @cor:cdiv-fields.
:::

Questo risponde alla domanda iniziale in ogni punto della cubica. Per $\operatorname{char} k \ne 2$ la curva $y^2 = x^3 - x$ non è razionale (@prop:mrat-cubic-not-rational). Quindi nessuna sua funzione ha un polo semplice e nessun altro polo.

## Divisori di rette e di forme

Sia $C \subseteq \mathbb{P}^n$, e sia $G$ una forma di grado $e$ che non si annulla su tutta $C$. In $p \in C$ scegli una forma lineare $L$ con $L(p) \ne 0$ e poni $\operatorname{ord}_p G = \operatorname{ord}_p(G/L^e)$. Questo non dipende da $L$. Per una curva piana liscia sia l'ordine di una funzione sia l'ordine di una forma sono quelli del Capitolo 6 (@def:pcrv-order). Il *divisore di una forma* è $\operatorname{div} G = \sum_p (\operatorname{ord}_p G) \, p$. È effettivo. Se $G$ e $G'$ hanno lo stesso grado, allora
$$ \operatorname{div} G - \operatorname{div} G' = \operatorname{div}(G/G') . $$ {#eq:cdiv-form-quotient}
Quindi il grado di $\operatorname{div} G$ dipende solo da $e$. Scriviamo $H$ per il divisore di una forma lineare e lo chiamiamo *sezione iperpiana*, o sezione con una retta se $n = 2$. Allora $\deg \operatorname{div} G = e \cdot \deg H$. Per una curva piana liscia $C = V(F)$ di grado $d$ l'ordine di $G$ in $p$ è il numero di intersezione $i_p(F, G)$ (@prop:bzt-order). Il teorema di Bézout (@thm:bzt-bezout) dà $\deg \operatorname{div} G = de$. In particolare una sezione con una retta di una curva piana liscia ha grado $d$. Nella @fig:cdiv-divisor-line questo dà i divisori di due funzioni.

::: figure fig:cdiv-divisor-line {fig=g7-cdiv-divisor-line width=0.95}
Tre rette sulla cubica $y^2 = x^3 - x$. La retta $L$ la incontra in $p$, $q$ e $r$. La retta $T$ è la tangente in $p$, e incontra la curva di nuovo in $s$. La retta verticale $M$ passa per $r$, $r'$ e il punto $O$ all'infinito. Quindi $\operatorname{div}(L/M) = p + q - r' - O$ e $\operatorname{div}(T/L) = p + s - q - r$.
:::

Su questa cubica la retta all'infinito dà $3O$. Quindi l'equazione affine $\lambda(x, y) = 0$ di una retta per $p$, $q$ e $r$ è una funzione con
$$ \operatorname{div} \lambda = p + q + r - 3 \, O . $$ {#eq:cdiv-three-points}

## Classi di divisori

::: definition def:cdiv-class-group (Equivalenza lineare, gruppo delle classi)
Due divisori $D$ ed $E$ su $C$ sono *linearmente equivalenti*, $D \sim E$, se $D - E$ è principale. Il **gruppo delle classi di divisori di una curva** $C$ è il gruppo $\operatorname{Cl}(C)$ di tutti i divisori modulo i divisori principali. Le classi di grado $0$ formano il sottogruppo $\operatorname{Cl}^0(C)$.
:::

::: lean def:cdiv-class-group
:::

Per il @cor:cdiv-degree-zero divisori equivalenti hanno lo stesso grado. Quindi il grado è un omomorfismo suriettivo $\operatorname{Cl}(C) \to \mathbb{Z}$ con nucleo $\operatorname{Cl}^0(C)$. Per l'@eq:cdiv-form-quotient tutte le sezioni iperpiane di $C \subseteq \mathbb{P}^n$ stanno in una stessa classe, e $\operatorname{div} G \sim eH$ per una forma di grado $e$.

::: proposition prop:cdiv-line-classes (Classi sulla retta) {lean="none: Mathlib has no isomorphisms of smooth projective curves with P^1 and no degree map on the class group of P^1 as a curve"}
Per una curva proiettiva liscia $C$ si ha $\operatorname{Cl}^0(C) = 0$ se e solo se $C \cong \mathbb{P}^1$. Quindi $\deg : \operatorname{Cl}(\mathbb{P}^1) \to \mathbb{Z}$ è un isomorfismo.
:::

::: proof
Per la Sezione 8.1 ogni divisore di grado $0$ su $\mathbb{P}^1$ è principale. Viceversa, supponi $\operatorname{Cl}^0(C) = 0$, e siano $p \ne q$ punti di $C$. Allora $q - p = \operatorname{div} f$ per qualche $f$. Questa funzione ha un polo, di ordine $1$, e applichiamo il @cor:cdiv-one-pole.
:::

Su una cubica liscia gli elementi di $\operatorname{Cl}^0(C)$ corrispondono ai punti (@exr:cdiv-cubic-classes).

Un morfismo non costante $\varphi : C \to C'$ sposta anche i divisori. Per un punto $q \in C'$ poni $\varphi^*q = \sum_{p \in \varphi^{-1}(q)} e_p \, p$, ed estendi per linearità a tutti i divisori. Per il @thm:cdiv-degree e l'@eq:cdiv-order-pullback
$$ \deg \varphi^*D = \deg\varphi \cdot \deg D , \qquad \varphi^*\operatorname{div} f = \operatorname{div} \varphi^*f . $$ {#eq:cdiv-pullback}
Quindi $\varphi^*$ è un omomorfismo $\operatorname{Cl}(C') \to \operatorname{Cl}(C)$.

## Calcolo di un divisore

Sia $C$ il modello liscio di $y^2 = h(x)$ su $k = \overline{\mathbb{F}}_p$, dove $p$ è dispari, $h$ ha coefficienti in $\mathbb{F}_p$, grado dispari $e$, e solo radici semplici. Una funzione senza poli nel pezzo affine è $f = A(x) + B(x)y$. La sua *norma* è il polinomio
$$ N = (A + By)(A - By) = A^2 - B^2h . $$ {#eq:cdiv-norm}
L'applicazione $(x, y) \mapsto (x, -y)$ trasforma $f$ in $A - By$. Quindi per ogni $a \in k$ l'ordine di $N$ in $x = a$ è la somma degli ordini di $f$ nei punti con $x = a$. I polinomi $A$ e $B$ qui hanno coefficienti in $\mathbb{F}_p$. L'algoritmo trova gli ordini nei punti con coordinate in $\mathbb{F}_p$, e somma gli ordini in tutti gli altri punti.

::: algorithm alg:cdiv-divisor (Divisore di una funzione su $y^2 = h(x)$)
Input: $h$, e una funzione non nulla $f = A(x) + B(x)y$ con coefficienti in $\mathbb{F}_p$. Output: l'ordine di $f$ in $O$ e in ogni punto con coordinate in $\mathbb{F}_p$, e la somma dei suoi ordini negli altri punti.

1. Poni $\operatorname{ord}_O f = -\max(2\deg A, \ 2\deg B + e)$, omettendo il termine di un polinomio nullo.
2. Per un punto $(a, 0)$ siano $m$ e $n$ gli ordini di $A$ e $B$ in $a$. L'ordine di $f$ è $\min(2m, 2n + 1)$.
3. Per un punto $(a, b)$ con $b \ne 0$ estrai la più grande potenza comune: $A = (x - a)^rA_1$ e $B = (x - a)^rB_1$. Se $A_1(a) + B_1(a)b \ne 0$, allora l'ordine è $r$. Altrimenti è $r$ più l'ordine di $A_1^2 - B_1^2h$ in $a$.
4. La somma degli altri ordini è $\deg N$ meno gli ordini di $N$ negli $a \in \mathbb{F}_p$ per cui $h(a)$ è un quadrato in $\mathbb{F}_p$.
:::

```go file=examples/G7/divisors/divisors.go region=divisor
// Div returns the divisor of f, not 0.
func (c Curve) Div(f Func) Divisor {
    d := Divisor{Orders: map[Point]int{}, AtO: 2 - 2*len(f.A)} // the degree of A is len(f.A)-1
    if len(f.B) > 0 {
        d.AtO = min(d.AtO, 3-2*len(f.B)-len(c.H))
    }
    norm := c.Norm(f)
    for x := 0; x < c.P; x++ {
        var n int
        n, norm = c.split(norm, x)
        if points := c.Over(x); len(points) == 0 {
            d.Rest += n
        } else {
            for _, q := range points {
                if o := c.Order(f, q); o != 0 {
                    d.Orders[q] = o
                }
            }
        }
    }
    d.Rest += len(norm) - 1 // zeros over x outside F_p
    return d
}
```

Il passo 1 è l'@eq:cdiv-hyperelliptic-orders: i due ordini dei poli sono diversi, uno pari e uno dispari. Nel passo 2 la funzione $y$ è un uniformizzante, e $x - a$ ha ordine $2$. Quindi anche qui i due termini hanno ordini di parità diversa. Nel passo 3 la funzione $x - a$ è un uniformizzante. Se $f_1 = A_1 + B_1y$ è $0$ in $(a, b)$, allora lì $A_1 - B_1y$ non è $0$. Altrimenti $A_1(a) = 0$ e $2bB_1(a) = 0$, e $A_1$ e $B_1$ avrebbero una radice comune. Quindi $f_1$ ha lo stesso ordine della sua norma. I test verificano che ogni divisore abbia grado $0$, che i prodotti diano somme, e che le rette diano l'@eq:cdiv-three-points.

Per $y - x$ su $y^2 = x^3 - x$ su $\mathbb{F}_7$ il programma trova ordine $1$ in $(0, 0)$, ordine $-3$ in $O$, e la somma $2$ negli altri punti. A mano: $N = x^2 - (x^3 - x) = -x(x^2 - x - 1)$, e $x^2 - x - 1$ non ha radici in $\mathbb{F}_7$, poiché il suo discriminante $5$ non è un quadrato. Le sue due radici in $\overline{\mathbb{F}}_7$ danno gli altri due punti sulla retta $y = x$.

::: check chk:cdiv-degree
1. La funzione $x^2$ su $y^2 = x^3 - x$ dà un morfismo in $\mathbb{P}^1$. Qual è il suo grado, e quali sono gli indici di ramificazione su $0$?
2. Siano $p = (a, b)$ e $q = (a, -b)$ punti su $y^2 = x^3 - x$. Dimostra che $p + q \sim 2O$.
3. Una curva $C$ con $\operatorname{Cl}^0(C) \ne 0$ può avere una funzione con un solo polo, di ordine $2$?
:::
