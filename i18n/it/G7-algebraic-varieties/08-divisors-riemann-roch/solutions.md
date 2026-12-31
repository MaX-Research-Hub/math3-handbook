---
title: Soluzioni
source: content/G7-algebraic-varieties/08-divisors-riemann-roch/solutions.md
source_hash: "3546034c"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:cdiv-opening
1. Per $k = \mathbb{C}$ c'è uno zero di ordine $1$ in ognuna delle tre radici di $t^3 = 1$ e un polo di ordine $5$ in $0$. L'ordine in $\infty$ è $5 - 3 = 2$. In caratteristica $3$ si ha $t^3 - 1 = (t - 1)^3$. Quindi gli unici zeri sono $1$, di ordine $3$, e $\infty$, di ordine $2$.
2. Le funzioni $c \, t(t - 1)/(t - 2)^2$ con $c \ne 0$. L'ordine in $\infty$ è $2 - 2 = 0$.
3. Gli ordini sono $-4$ e $-5$. Sulla curva $x^3 - y^2 = x$, quindi l'ultimo ordine è $-2$. I due termini $x^3$ e $y^2$ hanno ordine $-6$ e in parte si cancellano.
:::

::: answer chk:cdiv-curves
1. In $(0, 0)$ gli ordini di $y$ e $x$ sono $1$ e $2$, quindi $y - x$ ha ordine $1$. In $(1, 0)$ il suo valore è $-1$, quindi l'ordine è $0$. In $O$ gli ordini sono $-3$ e $-2$, quindi l'ordine è $-3$.
2. Vicino a $p$ l'applicazione è $[x : y]$. Tutte e due le coordinate sono regolari e $x(p) = 1$. Il valore è $[1 : 0] = \infty$ e $x/y$ ha un polo di ordine $1$.
3. Qui $m = 2$ e $\tilde h(u) = 1 + u^6$. Quindi ci sono due punti, con $u = 0$ e $c = 1$ oppure $c = -1$.
:::

::: answer chk:cdiv-degree
1. I poli di $x^2$ sono $4 \, O$, quindi il grado è $4$. L'unico punto sopra $0$ è $(0, 0)$, con indice $4$.
2. Gli zeri di $x - a$ sono $p$ e $q$, con $p = q$ se $b = 0$, e il suo polo è $2 \, O$. Quindi $p + q - 2 \, O = \operatorname{div}(x - a)$.
3. Sì. La funzione $x$ su $y^2 = x^3 - x$ ha il polo $2 \, O$, e questa curva non è isomorfa a $\mathbb{P}^1$.
:::

::: answer chk:cdiv-spaces
1. Le funzioni sono $(t - 1)P(t)/t^2$ con un polinomio $P$. L'ordine all'infinito è $2 - 1 - \deg P \ge -1$, quindi $\deg P \le 2$. Una base è $(t - 1)/t^2$, $(t - 1)/t$, $t - 1$.
2. Lo spazio $L(3 \, O)$ è formato dalle funzioni $a + bx + cy$. Il valore in $(0, 0)$ è $a$, quindi $L(3 \, O - (0, 0))$ ha base $x, y$. In $a + bx + cy + ex^2$ gli ordini in $(0, 0)$ sono $0, 2, 1, 4$. Ordine almeno $2$ significa $a = c = 0$, e una base è $x, x^2$.
3. $l(O) = l(0) = 1$, quindi $O$ è un punto base di $|O|$. Infatti $|O| = \{ O \}$. Per $|3 \, O|$ le funzioni $1, x, y$ non hanno uno zero comune fuori da $O$, e $l(2 \, O) = l(3 \, O) - 1$. Quindi non ci sono punti base.
:::

::: answer chk:cdiv-riemann
1. $4 \le l(D) \le 6$. (La Sezione 8.7 mostra che è $4$.)
2. $l(D) \ge \deg D + 1 - g \ge 1$. Quindi esiste un $f \in L(D)$ non nullo, e $\operatorname{div} f + D$ è effettivo ed equivalente a $D$.
3. No. I polinomi hanno solo radici semplici, quindi i generi sono $3$ e $2$. Il genere dipende solo dal campo di funzioni su $k$.
:::

::: answer chk:cdiv-repartitions
1. Le funzioni $t^2 + 3/t + c$ con $c \in k$. Sono tutte, poiché la differenza di due di queste non ha poli.
2. Sì: $x$. Ha il polo $2 \, O$ e il suo termine principale è $1/w^2$.
3. Nella dimostrazione del @lem:cdiv-form-divisor abbiamo visto che $\mathcal{R}(\max(D, E)) = \mathcal{R}(D) + \mathcal{R}(E)$. Quindi $\omega$ è un elemento non nullo di $\Omega(\max(D, E))$ e la dimensione di questo spazio è $i(\max(D, E))$.
:::

::: answer chk:cdiv-riemann-roch
1. $l(D) = 2 + l(K - D)$, e $\deg(K - D) = 0$. Quindi $l(K - D) = 1$ se $D \sim K$, e vale $0$ altrimenti. Perciò $l(D) = 3$ per $D$ canonico, e $l(D) = 2$ per tutti gli altri.
2. Se $2p$ è canonico, allora $l(2p) = g = 2$. Se $l(2p) = 2$, allora $2p$ è canonico per il @lem:cdiv-canonical-test, poiché $\deg 2p = 2 = 2g - 2$.
3. Se $\deg D > 0$, allora $l(D) = \deg D$. Se $\deg D < 0$, allora $l(D) = 0$. Per $\deg D = 0$ si ha $l(D) = 1$ se $D \sim 0$, e $l(D) = 0$ altrimenti.
:::

::: answer chk:cdiv-differentials
1. $dy = \frac{1}{2}(3x^2 - 1) \, dx/y$, e $\operatorname{div}(dx/y) = 0$. Quindi $\operatorname{div}(dy) = \operatorname{div}(3x^2 - 1)$. Questa è la somma dei quattro punti con $3x^2 = 1$, meno $4 \, O$. I quattro punti sono distinti, poiché lì $x^3 - x \ne 0$.
2. $\frac{1}{t^2 - 1} = \frac{1}{2}\bigl( \frac{1}{t - 1} - \frac{1}{t + 1} \bigr)$. I residui sono $\frac{1}{2}$ in $1$ e $-\frac{1}{2}$ in $-1$. In $\infty$ e in tutti gli altri punti $\omega$ è regolare, e il residuo è $0$.
3. $4p$ è un divisore canonico, quindi $l(4p) = g = 3$. Allora $K - 3p \sim p$ e $l(3p) = 3 + 1 - 3 + l(p) = 2$.
:::

::: answer chk:cdiv-hurwitz
1. In grado $2$ ogni punto di ramificazione ha $e_p = 2$. Quindi $2g - 2 = 2 \cdot 0 + 4$ e $g = 3$.
2. La formula dà $2g - 2 = -2n$. Poiché $g \ge 0$ e $n \ge 1$, ottieni $g = 0$ e $n = 1$.
3. I punti di ramificazione sono $1$ e $-1$ con $e_p = 2$, e $\infty$ con $e_p = 3$. La formula dice $-2 = 3 \cdot (-2) + 1 + 1 + 2$, ed è vero.
:::

::: answer chk:cdiv-link-g6
1. Il genere è $3$. Quindi la superficie ha $3$ manici e ci sono $3$ differenziali olomorfi indipendenti.
2. Qui: il valore $f(p)$ di una funzione regolare appartiene a $k$, quindi un punto aggiuntivo cambia $l$ di al più $1$ e $\dim \mathcal{R}(D)$ di esattamente $1$. Il teorema dei residui usa anche radici di serie. In G6 l'equazione di Laplace e gli integrali lungo cammini e superfici richiedono $\mathbb{C}$.
:::

## Esercizi

::: solution exr:cdiv-line-function
1. Sia $\operatorname{char} k \ne 2$. Gli zeri sono $1$ e $-1$ di ordine $1$, il polo è $0$ di ordine $3$ e l'ordine in $\infty$ è $3 - 2 = 1$. Quindi $\operatorname{div} f = [1] + [-1] + [\infty] - 3[0]$. Se $\operatorname{char} k = 2$, allora $t^2 - 1 = (t - 1)^2$ e $\operatorname{div} f = 2[1] + [\infty] - 3[0]$.
2. La funzione $tf^2 = (t^2 - 1)^2/t^5$ ha questo divisore. Due funzioni con lo stesso divisore differiscono per un fattore costante. Quindi la risposta è $g = c(t^2 - 1)^2/t^5$ con $c \in k$, $c \ne 0$.
:::

::: solution exr:cdiv-line-spaces
Sia $n = \deg D$, sia $n_a$ il coefficiente di $D$ in $a \in k$ e $n_\infty$ il coefficiente in $\infty$. Poni $h = \prod_a(t - a)^{n_a}$. Sia $f \ne 0$ e $P = fh$. Le condizioni nei punti $a \in k$ dicono che $P$ non ha poli in $k$, quindi $P$ è un polinomio. L'ordine di $h$ in $\infty$ è $-\sum_a n_a = n_\infty - n$. Quindi la condizione in $\infty$ è $-\deg P - (n_\infty - n) \ge -n_\infty$, cioè $\deg P \le n$. Quindi
$$ L(D) = \{ P/h : P \in k[t], \ \deg P \le n \} . $$
Se $n < 0$, questo spazio è $0$. Se $n \ge 0$, le funzioni $t^i/h$ con $0 \le i \le n$ formano una base e $l(D) = n + 1$.
:::

::: solution exr:cdiv-quintic
1. *Forme.* Per $m \ge 0$, il passo 1 nella dimostrazione del @thm:cdiv-plane-genus dà $l(mH) = \dim S_m - \dim S_{m - 5}$. Per $m = 0, 1, 2, 3, 4, 5$ questi numeri sono $1, 3, 6, 10, 15, 20$. Per $m \ge 3$ sono $(m + 1)(m + 2)/2 - (m - 4)(m - 3)/2 = 5m - 5$. Per $m < 0$ il grado è negativo e $l(mH) = 0$.

*Riemann-Roch.* Qui $\deg mH = 5m$, $g = 6$ e $K = 2H$. Quindi $l(mH) = 5m - 5 + l((2 - m)H)$. Per $m \ge 3$ si ha $5m - 5$. Per $m = 2$ si ha $5 + l(0) = 6$. Per $m = 0$ si ha $-5 + l(2H) = 1$. Per $m = 1$ il teorema dice $l(H) = l(H)$, e bisogna contare le forme.
2. Siano $L$ e $M$ forme lineari con rette diverse per $p$, nessuna delle quali tangente a $C$ in $p$. Allora $\operatorname{div} L = p + E$ e $\operatorname{div} M = p + E'$ con divisori effettivi $E, E'$ di grado $4$. Le due rette si incontrano solo in $p$, quindi $E$ ed $E'$ non hanno punti in comune. Perciò $\operatorname{div}(L/M) = E - E'$, e il grado di $L/M$ è $4$.
:::

::: solution exr:cdiv-line-differentials
1. Per $a \in k$ la funzione $t - a$ è un uniformizzante e $dt = d(t - a)$, quindi l'ordine è $0$. Per $\infty$ la funzione $u = 1/t$ è un uniformizzante e $dt = d(u^{-1}) = -u^{-2}du$. Quindi $\operatorname{div}(dt) = -2[\infty]$. Ogni differenziale non nullo è della forma $f \, dt$ e il suo divisore ha grado $0 - 2 = -2$. Quindi ha un polo.
2. Sia $\omega = f \, dt$. La condizione è $\operatorname{div} f \ge [\infty] - [0] - [1]$. Quindi $f = P/(t(t - 1))$ con $P$ polinomio e $2 - \deg P \ge 1$. Così $P = \alpha + \beta t$. Le soluzioni formano uno spazio di dimensione $2$ con base
$$ \frac{dt}{t} , \qquad \frac{dt}{t - 1} , $$
poiché queste due hanno al più poli semplici in $0$, $1$, $\infty$ e sono linearmente indipendenti.
:::

::: solution exr:cdiv-inequivalent
1. Sia $\operatorname{div} f = p + q - 2r$. I tre punti sono distinti, quindi l'unico polo di $f$ è $r$, di ordine $2$. Per il @cor:cdiv-degree-zero $[k(C) : k(f)] = 2$. La fibra di $f$ sopra $\infty$ è il punto $r$, e $e_r = 2$ per il @thm:cdiv-degree.
2. Se $n = 1$, allora $p \sim q$, ed è falso per $g \ge 1$. Quindi $n \ge 2$. L'unico polo di $f$ è $q$, di ordine $n$, quindi $\deg f = n$ per il @cor:cdiv-degree-zero. L'unico zero è $p$, di ordine $n$. Quindi $e_p = e_q = n$. Fai variare $s$ tra i punti $s \ne p, q$. Per l'@eq:cdiv-hurwitz
$$ 2g - 2 = -2n + 2(n - 1) + \sum_s(e_s - 1) , \qquad \text{quindi} \quad \sum_s(e_s - 1) = 2g . $$
:::

::: solution exr:cdiv-two-projections
1. I poli di $y$ sono $3 \, O$, quindi il grado è $3$ e $O$ ha $e = 3$. Sia $(a, b)$ un punto affine. L'indice è l'ordine di $y - b$ in $(a, b)$. La retta tangente è $2b(y - b) = (3a^2 - 1)(x - a)$. Se $3a^2 \ne 1$, la retta $y = b$ non è la tangente e $e = 1$.

Sia $\operatorname{char} k = 3$. Allora $3a^2 - 1 = -1$ e $\infty$ è l'unico punto di diramazione.

Sia $\operatorname{char} k \ne 2, 3$. Esistono due numeri $a$ tali che $3a^2 = 1$. Per questi $b^2 = a(a^2 - 1) = -\frac{2}{3}a \ne 0$. Quindi ci sono quattro punti con $e > 1$, con quattro valori distinti di $b$. Le radici di $x^3 - x - b^2$ hanno somma $0$, quindi la radice doppia $a$ è accompagnata dalla radice $-2a \ne a$, e $e = 2$. I punti di diramazione sono questi quattro valori di $b$ e $\infty$.
2. Il genere di $C$ è $1$, quindi il primo membro è $0$. In caratteristica $0$ il secondo membro è $3 \cdot (-2) + 4 + 2 = 0$. In caratteristica $3$ sarebbe $3 \cdot (-2) + 2 = -4$. Quindi in quel caso la formula è falsa.
:::

::: solution exr:cdiv-bound
Sia $n = \deg D \ge -1$ e sia $p \in C$. Il divisore $D - (n + 1)p$ ha grado $-1$, quindi $l(D - (n + 1)p) = 0$. Aggiungi $p$ per $n + 1$ volte. Per il @lem:cdiv-one-step ogni passo aumenta $l$ di al più $1$. Quindi $l(D) \le n + 1$. Se $\deg D < -1$, allora $l(D) = 0$. Quindi $l(D)$ è sempre finito.

Ora sia $l(D) = n + 1$ e $n \ge 1$. Allora ognuno degli $n + 1$ passi aumenta $l$ di esattamente $1$. Così il divisore $D' = D - (n - 1)p$, che ha grado $1$, soddisfa $l(D') = 2$. Prendi un $f \in L(D')$ non nullo. Il divisore $\operatorname{div} f + D'$ è effettivo di grado $1$, quindi è un punto $q$, e $l(q) = l(D') = 2$. Quindi esiste una funzione in $L(q)$ non costante. Ha esattamente un polo, di ordine $1$, e $C \cong \mathbb{P}^1$ per il @cor:cdiv-one-pole.
:::

::: solution exr:cdiv-third-point
1. La retta è $y = mx$ con $m = b/a$. Sostituisci questa nell'equazione: $x^3 - m^2x^2 - x = 0$. Le radici sono $0$, $a$ e la $x$ di $r$. Dopo la divisione per $x$ il polinomio è $x^2 - m^2x - 1$ e il prodotto delle sue radici è $-1$. Quindi $x(r) = -1/a$ e
$$ r = \Bigl( -\frac{1}{a} , \ -\frac{b}{a^2} \Bigr) . $$
   Vale $r = q$ se e solo se $a^2 = -1$, poiché allora $-b/a^2 = b$. Per questi $q$ la retta è la retta tangente in $q$. Con $b^2 = a^3 - a = -2a \ne 0$ ci sono quattro punti di questo tipo.
2. Sia $p' + q' + r$ una sezione con una retta. Tutte le sezioni con rette sono equivalenti, quindi $p' + q' + r \sim p + q + r$ e $p' + q' \sim p + q$. Viceversa sia $E = p' + q'$ un divisore effettivo con $E \sim p + q$. Allora $E + r \sim H$ per la sezione con una retta $H = p + q + r$. Quindi $E + r = \operatorname{div} f + H$ con $f \in L(H)$. Sia $L_0$ la forma lineare con $\operatorname{div} L_0 = H$. Per la parte 1 nella dimostrazione del @thm:cdiv-plane-genus, $f = L/L_0$ con una forma lineare $L$. Quindi $E + r = \operatorname{div} L$.
:::

::: solution exr:cdiv-genus-two
1. Vale $l(K) = 2$ e $\deg K = 2$. Un elemento non nullo di $L(K)$ dà un divisore canonico effettivo, quindi possiamo supporre $K \ge 0$. Allora $1 \in L(K)$ ed esiste $f \in L(K)$ non costante. Il divisore dei suoi poli è al più $K$, quindi il suo grado è $1$ oppure $2$. Il grado $1$ darebbe $C \cong \mathbb{P}^1$, che ha genere $0$. Quindi il grado è $2$.
2. Sia $f_j$ di grado $2$ e sia $D_j$ il divisore dei suoi poli. Allora $\deg D_j = 2 = 2g - 2$ e $1, f_j \in L(D_j)$ dà $l(D_j) \ge 2 = g$. Per il @lem:cdiv-canonical-test tutti e due i $D_j$ sono canonici. Quindi $l(D_j) = 2$, le funzioni $1, f_j$ sono una base di $L(D_j)$ e $D_1 - D_2 = \operatorname{div} h$ per una qualche $h$. L'applicazione $f \mapsto fh$ è un isomorfismo $L(D_1) \to L(D_2)$. Quindi $1 = h(c + df_1)$ e $f_2 = h(a + bf_1)$ con $a, b, c, d \in k$. Il quoziente è quello che volevamo dimostrare.
3. Per il @thm:cdiv-hurwitz $2 = 2 \cdot (-2) + \sum(e_p - 1)$ e $e_p \le 2$. Quindi ci sono $6$ punti di ramificazione. Non ce ne sono due nella stessa fibra, poiché la somma degli indici in una fibra è $2$. Quindi ci sono $6$ punti di diramazione.
:::

::: solution exr:cdiv-embedding
*Nessun punto base.* Per il @lem:cdiv-one-step ogni punto abbassa $l$ al massimo di $1$. Poiché $l(D - p - q) = l(D) - 2$, si ha $l(D - p) = l(D) - 1$ per ogni $p$, e
$$ L(D - p - q) \ne L(D - p) \ne L(D) \qquad \text{per ogni } p, q \in C . $$
Inoltre $l(D) \ge 2$, quindi $r \ge 1$. Sia $f_0, \dots, f_r$ la base di $L(D)$ che definisce $\varphi = \varphi_D$. Per una forma lineare $\Lambda = \sum a_iX_i$ poni $f_\Lambda = \sum a_if_i$. Per l'@eq:cdiv-hyperplanes si ha $\Lambda(\varphi(p)) = 0$ se e solo se $\operatorname{ord}_pf_\Lambda > -n_p(D)$, cioè se e solo se $f_\Lambda \in L(D - p)$.

*Punti.* Sia $p \ne q$. Scegli $f_\Lambda \in L(D - p)$ che non appartiene a $L(D - p - q)$. Allora non appartiene nemmeno a $L(D - q)$. Quindi l'iperpiano $\Lambda = 0$ contiene $\varphi(p)$ e non contiene $\varphi(q)$. Quindi $\varphi$ è iniettiva.

*Direzioni.* Scegli $f_\Lambda \in L(D - p)$ che non sta in $L(D - 2p)$, e $f_M \in L(D)$ che non sta in $L(D - p)$. Allora gli ordini in $p$ sono $-n_p(D) + 1$ e $-n_p(D)$. La funzione razionale $g = \Lambda/M$ su $\mathbb{P}^r$ è regolare in $\varphi(p)$, e $\varphi^*g = f_\Lambda/f_M$ ha ordine $1$ in $p$.

Per il @lem:cdiv-closed-embedding $\varphi$ è un isomorfismo su una curva proiettiva liscia $C'$. Questa curva non sta in un iperpiano. Per l'@eq:cdiv-hyperplanes il divisore di $\Lambda$ su $C'$ corrisponde a $\operatorname{div} f_\Lambda + D$ su $C$, e il suo grado è $\deg D$.
:::

::: solution exr:cdiv-genus-one-cubic
1. Per il @cor:cdiv-canonical-degree $l(nO) = n$ per $n \ge 1$. Quindi esiste $x \in L(2O)$ che non sta in $L(O) = k$, e $y \in L(3O)$ che non sta in $L(2O)$. I loro ordini di polo sono $2$ e $3$. Le funzioni $1, x, y, x^2, xy, x^3$ hanno ordini di polo $0, 2, 3, 4, 5, 6$. Sono linearmente indipendenti, quindi formano una base di $L(6O)$. La funzione $y^2$ appartiene a $L(6O)$ ma non a $L(5O)$. Quindi
$$ y^2 = c \, x^3 + \text{una combinazione di } xy, x^2, y, x, 1 \qquad \text{con } c \ne 0 . $$
   Moltiplica per $c^2$ e usa $cx$ e $cy$ al posto di $x$ e $y$. Allora i coefficienti di $y^2$ e $x^3$ sono tutti e due $1$, e l'equazione ha la forma @eq:cdiv-weierstrass.
2. Le funzioni $1, x, y$ formano una base di $L(3O)$, e $3 = 2g + 1$. Per la @prop:cdiv-large-degree $\varphi = [1 : x : y]$ è un isomorfismo su una curva liscia $C' \subseteq \mathbb{P}^2$. La dimostrazione della @prop:cdiv-low-genus mostra che $C' = V(F)$ con una forma irriducibile $F$ di grado $3$ che è liscia. La forma omogenea $G$ dell'@eq:cdiv-weierstrass si annulla su $C'$. Quindi $F$ divide $G$, e tutte e due hanno grado $3$. Quindi $G$ è una costante moltiplicata per $F$, e $C'$ è la cubica $G = 0$.
3. Poni $Y = y + \frac{1}{2}(a_1x + a_3)$. L'equazione diventa $Y^2 = h(x)$ con un polinomio $h$ di grado $3$. Il cambio di coordinate è una trasformazione proiettiva, quindi anche questa cubica è liscia. Se $h$ avesse una radice doppia $a$, allora tutte e due le derivate parziali $2Y$ e $-h'(x)$ di $Y^2 - h(x)$ sarebbero nulle nel punto $(a, 0)$ della curva. Quindi $h$ ha solo radici semplici.
:::

::: solution exr:cdiv-cubic-classes
1. *Iniettiva.* Se $p - O \sim q - O$, allora $p \sim q$, e $p = q$ per il @cor:cdiv-one-pole, poiché $C$ ha genere $1$. *Suriettiva.* Sia $E$ di grado $0$. Il grado di $E + O$ è $1 \ge 2g - 1$, quindi $l(E + O) = 1$. Quindi $E + O$ è equivalente a un divisore effettivo di grado $1$, un punto $p$, e $E \sim p - O$. La biiezione trasporta la struttura di gruppo di $\operatorname{Cl}^0(C)$ su $C$, e $O$ corrisponde alla classe $0$.
2. Vale $p + q + r = 0$ nel gruppo se e solo se $p + q + r - 3O \sim 0$ come divisori, cioè se e solo se il divisore $E = p + q + r$ è equivalente a $H = 3O$. Una sezione con una retta è equivalente a $H$. Viceversa, sia $E \sim H$. Allora $E = \operatorname{div} f + H$ con $f \in L(H)$. Per la parte 1 nella dimostrazione del @thm:cdiv-plane-genus, $f = L/L_0$ con forme lineari $L$ e $L_0$, dove $\operatorname{div} L_0 = H$. Quindi $E = \operatorname{div} L$ è una sezione con una retta.
3. La retta all'infinito dà $3O$, quindi si applica la parte 2. Per $p = (a, b)$ la retta verticale $x = a$ dà $\operatorname{div}(x - az) = (a, b) + (a, -b) + O$. Quindi $-(a, b) = (a, -b)$. E $p + p = 0$ significa $p = -p$. Questo vale per $p = O$ e per $b = 0$. I quattro punti sono $O$, $(0, 0)$, $(1, 0)$ e $(-1, 0)$.
:::

::: solution exr:cdiv-lueroth
1. Se il grado è $1$, allora $\varphi^* : k(t) \to k(C)$ è un isomorfismo e $C \cong \mathbb{P}^1$ per il @cor:cdiv-fields. Quindi $g = 0$.
2. Sia $n \ge 1$ il grado. Se $g' = 0$ non c'è niente da dimostrare. Sia $g' \ge 1$. Allora $2g' - 2 \ge 0$ e il @thm:cdiv-hurwitz dà
$$ 2g - 2 = n(2g' - 2) + \sum_p(e_p - 1) \ge 2g' - 2 . $$
   Quindi $g \ge g'$. Per $C = \mathbb{P}^1$ questo dice $g' = 0$.
3. Prendi $z \in M$ con $z \notin k$. Allora $k(t)$ è finito su $k(z)$ (@cor:cdiv-degree-zero) e allo stesso modo $M$. Quindi $M$ è finitamente generato su $k$ con grado di trascendenza $1$. Per il @thm:cdiv-model esiste una curva proiettiva liscia $C'$ con $k(C') \cong M$. L'inclusione $M \subseteq k(t)$ dà un morfismo suriettivo $\mathbb{P}^1 \to C'$ (@cor:cdiv-fields). Per la parte 2, $C'$ ha genere $0$, quindi $C' \cong \mathbb{P}^1$ per la @prop:cdiv-low-genus. Quindi $M \cong k(\mathbb{P}^1)$ e $M = k(s)$, dove $s$ è l'immagine della coordinata.
:::

::: solution exr:cdiv-gaps
1. Il numero $n$ è una lacuna esattamente quando $l(np) = l((n - 1)p)$. Altrimenti $l(np) = l((n - 1)p) + 1$. Se $n - 1 \ge 2g - 1$, allora tutti e due i valori seguono dal @cor:cdiv-canonical-degree e sono diversi. Quindi ogni lacuna è al più $2g - 1$. Per $g = 0$ non ci sono lacune. Sia $g \ge 1$. Vale $l(0) = 1$ e $l((2g - 1)p) = g$. Quindi tra i $2g - 1$ passi da $0$ a $2g - 1$, esattamente $g - 1$ aumentano $l$. Gli altri $g$ passi sono le lacune.
2. Qui $g = 3$ e $K = H$, quindi $l(np) = n - 2 + l(H - np)$ e tutte le lacune sono al più $5$. Per la parte 1 nella dimostrazione del @thm:cdiv-plane-genus, $l(H - np)$ è la dimensione dello spazio delle forme lineari $L$ con $\operatorname{ord}_pL \ge n$. Questa vale $2$ per $n = 1$ e $1$ per $n = 2$. Per $n \ge 3$ vale $1$ se $n \le m$, e $0$ se $n > m$.

| $m$ | $l(np)$ per $n = 0, 1, 2, 3, 4, 5$ | Lacune |
   | --- | --- | --- |
   | $2$ | $1, 1, 1, 1, 2, 3$ | $1, 2, 3$ |
   | $3$ | $1, 1, 1, 2, 2, 3$ | $1, 2, 4$ |
   | $4$ | $1, 1, 1, 2, 3, 3$ | $1, 2, 5$ |
:::

::: solution exr:cdiv-clifford
1. Se $f \in L(D)$ e $f' \in L(K - D)$ non sono nulli, allora $\operatorname{div}(ff') + K = (\operatorname{div} f + D) + (\operatorname{div} f' + K - D) \ge 0$. Quindi $ff'$ è un elemento non nullo di $L(K)$ e $\dim L(K) = g$. In coordinate l'applicazione è data da forme bilineari senza zeri comuni. Quindi è una composizione dell'applicazione di Segre (@prop:mrat-segre) con un'applicazione data da forme lineari, ed è un morfismo (@prop:mrat-forms). Scrivi $E = \operatorname{div} f + D$ ed $E' = \operatorname{div} f' + K - D$. Questi divisori effettivi determinano $[f]$ e $[f']$. Il punto immagine determina il divisore effettivo $E + E'$. Un divisore effettivo è somma di due divisori effettivi solo in un numero finito di modi. Quindi le fibre sono finite.
2. La varietà $X = \mathbb{P}^r \times \mathbb{P}^s$ è irriducibile di dimensione $r + s$ (@prop:vdim-product). La sua immagine $Y$ in $\mathbb{P}^{g - 1}$ è chiusa (@cor:mrat-image) e irriducibile. Poiché le fibre sono finite, $\dim Y = r + s$ (@thm:vdim-fibres). Quindi $r + s \le g - 1$, cioè $l(D) + l(K - D) \le g + 1$. Somma il teorema di Riemann-Roch $l(D) - l(K - D) = \deg D + 1 - g$ e ottieni $2 \, l(D) \le \deg D + 2$.
3. Il genere è $m$ e $K = (2m - 2)O$. Quindi $K - D = (2m - 2 - 2j)O$ è effettivo e le ipotesi sono soddisfatte. Lo spazio $L(2jO)$ ha base $1, x, \dots, x^j$, poiché $y$ ha un polo di ordine $2m + 1 > 2j$. Quindi $l(D) = j + 1 = \frac{1}{2}\deg D + 1$.
:::

::: solution exr:cdiv-tate
Diciamo che un'applicazione lineare ha *rango finito* se la sua immagine ha dimensione finita. La traccia è lineare sulle applicazioni $A \to A$ di rango finito. Se $X : U \to U'$ e $Y : U' \to U$ sono lineari e una delle due ha rango finito, allora $\operatorname{Tr}(XY) = \operatorname{Tr}(YX)$. Basta controllare questa uguaglianza per un'applicazione di rango $1$, e in tal caso tutti e due i membri danno lo stesso valore di una forma lineare.

1. Il nucleo di $1 - \pi$ è $A$. Quindi l'immagine dell'applicazione $(1 - \pi)g : A \to V$ è isomorfa a $(gA + A)/A$ e l'applicazione ha rango finito per ogni $g \in k(C)$. Per $a \in A$ si ha $T_fT_g(a) = \pi f\pi g a = \pi fga - \pi f(1 - \pi)ga$. Poiché $fg = gf$,
$$ [T_f, T_g] = \pi g(1 - \pi)f - \pi f(1 - \pi)g \qquad \text{su } A , $$
   e tutti e due i termini hanno rango finito.

*Indipendenza da $\pi$.* Sia $\pi'$ un'altra proiezione e sia $T'_f = T_f + X_f$, quindi $X_f = (\pi' - \pi)f$ su $A$. L'applicazione $\pi' - \pi$ è $0$ su $A$ e $(fA + A)/A$ ha dimensione finita. Quindi $X_f$ ha rango finito. Allora $[T'_f, T'_g] - [T_f, T_g] = [X_f, T_g] + [T_f, X_g] + [X_f, X_g]$ e ogni commutatore con un'applicazione di rango finito ha traccia $0$.

*Variazione finita.* Siano $\pi' : V \to A'$ e $\rho : A' \to A$ proiezioni e poni $\pi = \rho\pi'$ per $A$. Sia $T'_f$ un operatore di $A'$. L'operatore $T_f\rho$ su $A'$ differisce da $T'_f$ per un operatore di rango finito: su $A$ la differenza è $(1 - \rho)\pi'f$, e $1 - \rho$ ha rango finito su $A'$. Il nucleo di $\rho$ ha dimensione finita. Come prima, $\operatorname{Tr}[T'_f, T'_g] = \operatorname{Tr}[T_f\rho, T_g\rho]$. Poiché $\rho$ è l'identità su $A$, $[T_f\rho, T_g\rho] = [T_f, T_g]\rho$ e la sua traccia è $R_A(f, g)$.

2. Scegli complementari: $V = V_1 \oplus V_2 \oplus V_3 \oplus V_4$ con $A \cap B = V_1$, $A = V_1 \oplus V_2$ e $B = V_1 \oplus V_3$. Allora $A + B = V_1 \oplus V_2 \oplus V_3$. Sia $e_i$ la proiezione su $V_i$. Per un insieme $I$ di indici sia $V_I$ la somma degli $V_i$ con $i \in I$. È stabile se e solo se $e_jfe_i$ ha rango finito per ogni $f$ e ogni $i \in I$, $j \notin I$. Per $A$ sono le coppie $(i, j) = (1, 3), (1, 4), (2, 3), (2, 4)$, e per $B$ le coppie $(1, 2), (1, 4), (3, 2), (3, 4)$. Le coppie per $A \cap B$ sono $(1, 2), (1, 3), (1, 4)$ e quelle per $A + B$ sono $(1, 4), (2, 4), (3, 4)$. Tutte compaiono nei primi due elenchi. Quindi $A \cap B$ e $A + B$ sono stabili. Per ogni coppia negli elenchi poni
$$ c_{ij} = \operatorname{Tr}(e_ige_jfe_i) - \operatorname{Tr}(e_ife_jge_i) . $$
   Per la formula di $[T_f, T_g]$ nella parte 1, $R_{V_I}(f, g)$ è la somma dei $c_{ij}$ con $i \in I$ e $j \notin I$. Quindi
$$ R_A + R_B - R_{A \cap B} - R_{A + B} = c_{23} + c_{32} . $$
   Per le coppie $(2, 3)$ e $(3, 2)$ tutti e quattro i blocchi hanno rango finito. Si ha $\operatorname{Tr}(e_2ge_3 \cdot e_3fe_2) = \operatorname{Tr}(e_3fe_2 \cdot e_2ge_3)$, e lo stesso con $f$ e $g$ scambiati. Quindi $c_{23} + c_{32} = 0$.

3. Scrivi $\mathcal{O} = \mathcal{O}_{C,p}$. È stabile, poiché $f\mathcal{O} = t^n\mathcal{O}$ con $n = \operatorname{ord}_pf$. Ogni elemento di $k(C)$ si scrive in modo unico come somma di un elemento di $\mathcal{O}$ e di una combinazione di $t^{-1}, t^{-2}, \dots$. Sia $\pi$ la proiezione sulla prima componente.

*Potenze di $t$.* Sia $f = t^i$, $g = t^j$ e considera $Z = \pi g(1 - \pi)f$ su $\mathcal{O}$. Se $i \ge 0$, allora $Z = 0$. Sia $i < 0$. Allora $Z$ è $0$ su $t^{-i}\mathcal{O}$. Per $0 \le n < -i$ manda $t^n$ in $t^{n + i + j}$ oppure in $0$. Quindi la sua traccia è $0$ se $i + j \ne 0$, ed è $-i$ se $i + j = 0$. Allo stesso modo troviamo la traccia di $\pi f(1 - \pi)g$. Quindi $R(t^i, t^j) = 0$ se $i + j \ne 0$. Se $i + j = 0$, allora $R(t^i, t^j) = \max(-i, 0) - \max(-j, 0) = j$. Il coefficiente di $t^{-1}$ in $t^i \cdot jt^{j - 1}$ è lo stesso numero.

*Termini piccoli.* Supponi $\operatorname{ord}_pf + \operatorname{ord}_pg \ge 1$. Dimostriamo che $R(f, g) = 0$. Se tutti e due gli ordini sono almeno $0$, allora $T_f$ e $T_g$ sono moltiplicazioni e commutano. Poiché $R(f, g) = -R(g, f)$, possiamo ora supporre $\operatorname{ord}_pf = M > 0$ e $\operatorname{ord}_pg = -m < 0$ con $M > m$. Allora $(1 - \pi)f = 0$ su $\mathcal{O}$. Sia $Y = \pi f(1 - \pi)g$. Per $n \ge m$ è $0$ su $t^n\mathcal{O}$. Per $0 \le n < m$ l'applicazione $(1 - \pi)g$ manda $t^n\mathcal{O}$ in $t^{n - m}\mathcal{O}$, e $Y$ la manda in $t^{n - m + M}\mathcal{O} \subseteq t^{n + 1}\mathcal{O}$. Quindi $Y$ è nilpotente e ha traccia $0$. Il coefficiente di $t^{-1}$ in $f \, dg/dt$ è ancora $0$, poiché questa funzione ha ordine almeno $\operatorname{ord}_pf + \operatorname{ord}_pg - 1 \ge 0$.

*Tutte le funzioni.* Tutti e due i membri sono bilineari in $f$ e $g$. Separiamo un numero finito di termini della serie di Laurent di $f$ e di $g$. Il resto non conta per il secondo caso, e il primo caso conclude la dimostrazione.

4. Sia $\omega = h \, dt = h_1 \, ds$ con due uniformizzanti $t$ e $s$. Allora $h_1 = h \, dt/ds$. Applica la parte 3 a $f = h$ e $g = t$, una volta con l'uniformizzante $t$ e una volta con $s$. Il numero $R_{\mathcal{O}}(h, t)$ è il coefficiente di $t^{-1}$ in $h$, ed è il coefficiente di $s^{-1}$ in $h \, dt/ds = h_1$. Quindi i due residui coincidono. Lo stesso ragionamento mostra che $\operatorname{Res}_p(f \, dg) = R_{\mathcal{O}}(f, g)$ per ogni $f, g \in k(C)$.

5. *Le parti locali.* Lo spazio $A = \mathcal{R}(0)$ è stabile, poiché $f\mathcal{R}(0) = \mathcal{R}(-\operatorname{div} f)$ e $\dim_k \mathcal{R}(E)/\mathcal{R}(D)$ è finito per $D \le E$. Usiamo una proiezione $\pi_p : k(C) \to \mathcal{O}_{C,p}$ in ogni punto, e queste formano una proiezione $\pi : \mathcal{R} \to \mathcal{R}(0)$. Allora $T_f$ e $T_g$ agiscono separatamente in ogni punto. Se $f$ e $g$ sono regolari in $p$, allora le loro parti in $p$ commutano. Questo vale per tutti tranne che per un numero finito di punti $p$. Quindi
$$ R_{\mathcal{R}(0)}(f, g) = \sum_{p \in C} R_{\mathcal{O}_{C,p}}(f, g) = \sum_{p \in C}\operatorname{Res}_p(f \, dg) . $$

*La parte globale.* Su $B = k(C)$ e su $V = \mathcal{R}$ le applicazioni $T_f$ sono moltiplicazioni. Quindi $R_B = R_V = 0$. Lo spazio $A \cap B = L(0) = k$ ha dimensione finita e dalla variazione finita dello spazio $0$ ottieni $R_{A \cap B} = 0$. Lo spazio $A + B = \mathcal{R}(0) + k(C)$ ha codimensione $i(0) = g$ in $\mathcal{R}$ per la @prop:cdiv-index, quindi $R_{A + B} = R_V = 0$. Per la parte 2, $R_A = 0$. Per la formula delle parti locali la somma dei residui di $f \, dg$ è $0$. Ogni differenziale razionale è della forma $f \, dx$ con un $x$ fissato tale che $dx \ne 0$.
:::

::: solution exr:cdiv-count-points
1. Per ogni $x$ il numero dei $y$ tali che $y^2 = x^3 + ax + b$ è $0$, $1$ oppure $2$.

```go file=examples/G7/divisors/divisors.go region=count
// Counts returns, for all smooth cubics y^2 = x^3 + ax + b over F_p with
// p > 3, how often each number of points occurs. The point O is counted.
func Counts(p int) map[int]int {
    r := map[int]int{}
    for a := 0; a < p; a++ {
        for b := 0; b < p; b++ {
            if (4*a*a*a+27*b*b)%p == 0 {
                continue // x^3 + ax + b has a double root
            }
            c, n := Curve{p, Poly{b, a, 0, 1}}, 1
            for x := 0; x < p; x++ {
                n += len(c.Over(x))
            }
            r[n]++
        }
    }
    return r
}
```

Per $p = 13$ ci sono $156$ cubiche lisce.

| $n$ | $7$ | $8$ | $9$ | $10$ | $11$ | $12$ | $13$ | $14$ | $15$ | $16$ | $17$ | $18$ | $19$ | $20$ | $21$ |
   | ------- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
   | cubiche | $2$ | $9$ | $8$ | $15$ | $6$ | $20$ | $12$ | $12$ | $12$ | $20$ | $6$ | $15$ | $8$ | $9$ | $2$ |

Tutti gli $n$ soddisfano $\lvert n - 14 \rvert \le 7 < 2\sqrt{13}$.
2. La cubica è liscia esattamente quando $h = x^3 + ax + b$ ha solo radici semplici. Un polinomio $h$ con una radice multipla $c$ è della forma $(x - c)^2(x + 2c)$, poiché la somma delle radici è $0$. Quindi $a = -3c^2$ e $b = 2c^3$. La radice $c$ appartiene a $\mathbb{F}_p$: se $a \ne 0$, allora $c = -3b/(2a)$, e se $a = 0$, allora $c = 0$. Valori diversi di $c$ danno coppie diverse, per la stessa formula. Quindi ci sono $p$ coppie con una radice multipla, e $p^2 - p$ altre. Per $p = 13$ ottieni $156$, come nella parte 1.
3. Per $x \in \mathbb{F}_p$ sia $h(x) = x^3 + ax + b$ e $h_c(x) = x^3 + c^2ax + c^3b$. Allora $h_c(cx) = c^3h(x)$ e $c^3$ non è un quadrato. Se $h(x) = 0$, tutte e due le curve hanno un punto sopra $x$ e uno sopra $cx$. Se $h(x) \ne 0$, allora esattamente uno tra $h(x)$ e $c^3h(x)$ è un quadrato. Quindi una curva ha due punti e l'altra non ne ha nessuno. In tutti i casi la somma è $2$. Con i due punti $O$ il totale è $2p + 2$.

L'applicazione $(a, b) \mapsto (c^2a, c^3b)$ è una biiezione dell'insieme delle cubiche lisce. Quindi i numeri $n$ e $28 - n$ compaiono con la stessa frequenza nella tabella, e il valore medio è $14$.
:::

::: solution exr:cdiv-lean
Scrivi $f = a/b$ con $a, b \in R$ non nulli. Per la struttura degli ideali di $R$ si ha $a = ut^m$ e $b = vt^n$ con unità $u, v$ e $m, n \ge 0$. Quindi $f = uv^{-1}t^{m - n}$.

```lean
import Mathlib.RingTheory.DiscreteValuationRing.Basic

example {R M : Type*} [CommRing R] [IsDomain R] [IsDiscreteValuationRing R]
    [Field M] [Algebra R M] [IsFractionRing R M] {t : R} (ht : Irreducible t)
    {f : M} (hf : f ≠ 0) :
    ∃ (n : ℤ) (u : Rˣ), f = algebraMap R M u * algebraMap R M t ^ n := by
  obtain ⟨a, b, hb, rfl⟩ := IsFractionRing.div_surjective (A := R) f
  have ha : a ≠ 0 := by
    rintro rfl
    simp at hf
  have hb0 : b ≠ 0 := nonZeroDivisors.ne_zero hb
  obtain ⟨m, u, rfl⟩ := IsDiscreteValuationRing.eq_unit_mul_pow_irreducible ha ht
  obtain ⟨n, v, rfl⟩ := IsDiscreteValuationRing.eq_unit_mul_pow_irreducible hb0 ht
  have htM : algebraMap R M t ≠ 0 := by
    simpa using ht.ne_zero
  have hv : algebraMap R M v ≠ 0 := by
    simp
  have hinv : algebraMap R M ((v⁻¹ : Rˣ) : R) * algebraMap R M v = 1 := by
    rw [← map_mul, ← Units.val_mul, inv_mul_cancel, Units.val_one, map_one]
  refine ⟨m - n, u * v⁻¹, ?_⟩
  rw [zpow_sub₀ htM, zpow_natCast, zpow_natCast, Units.val_mul, map_mul, map_mul,
    map_mul, map_pow, map_pow, div_eq_iff (mul_ne_zero hv (pow_ne_zero n htM))]
  field_simp
  linear_combination -hinv
```

Le prime righe scrivono $f = a/b$ e sostituiscono $a$ e $b$ con un'unità per una potenza. Il resto è il calcolo con $v^{-1}v = 1$ in $M$.
:::
