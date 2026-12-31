---
title: Differenziali
source: content/G7-algebraic-varieties/08-divisors-riemann-roch/08-cdiv-differentials.md
source_hash: "b7092e9f"
translator: agent
reviewed_by: ""
---

## Differenziali del campo delle funzioni

Vogliamo trovare la classe canonica su una curva data. Su $\mathbb{P}^1$ la forma dell'@ex:cdiv-line-form si legge come coefficiente di uno sviluppo in $\infty$. Questo è il residuo di un differenziale.

Una *derivazione* di $k(C)$ è un'applicazione $k$-lineare $\delta : k(C) \to k(C)$ con $\delta(fg) = f\delta(g) + g\delta(f)$. Un esempio sulla retta è $d/dt$. Le derivazioni formano uno spazio vettoriale su $k(C)$.

::: lemma lem:cdiv-derivations (Derivazioni del campo delle funzioni) {lean="none: Mathlib has derivations, but not that the derivations of a function field of transcendence degree 1 form a space of dimension 1, which needs a separating transcendental element"}
Lo spazio delle derivazioni di $k(C)$ ha dimensione $1$ su $k(C)$.
:::

::: proof
Per il @lem:vdim-separating esiste $x$ tale che $k(C)$ sia finita e separabile su $k(x)$. Allora $k(C) = k(x)(y)$ per una qualche $y$ (A5, @thm:sepn-primitive-element). Sia $G(x, Y)$ il polinomio minimo di $y$ su $k(x)$. Allora $G_Y(x, y) \ne 0$. Per una derivazione $\delta$, $0 = \delta(G(x, y)) = G_x(x, y)\delta(x) + G_Y(x, y)\delta(y)$. Quindi $\delta(x)$ determina $\delta(y)$, e quindi $\delta$. La dimensione è al più $1$.

Viceversa, per $a \in k(x)[Y]$ poni $\delta(a(x, y)) = a_x(x, y) - a_Y(x, y) \, G_x(x, y)/G_Y(x, y)$. Se $a(x, y) = 0$, allora $a = bG$. In questo caso $a_x(x, y) = b(x, y)G_x(x, y)$ e $a_Y(x, y) = b(x, y)G_Y(x, y)$, e il secondo membro è $0$. Quindi $\delta$ è ben definita. È una derivazione con $\delta(x) = 1$.
:::

::: definition def:cdiv-differential (Differenziale razionale)
Un **differenziale razionale** su $C$ è un'applicazione $k(C)$-lineare dallo spazio delle derivazioni di $k(C)$ a $k(C)$. Per $f \in k(C)$ il differenziale $df$ è l'applicazione $\delta \mapsto \delta(f)$.
:::

::: lean def:cdiv-differential
:::

Per il lemma i differenziali razionali formano uno spazio vettoriale di dimensione $1$ su $k(C)$. Vale $d(fg) = f \, dg + g \, df$, e $dc = 0$ per $c \in k$. Se $dx \ne 0$, allora ogni differenziale razionale è $f \, dx$ con un unico $f \in k(C)$. In caratteristica $0$, $dx \ne 0$ per ogni $x$ non costante, poiché $k(C)$ è separabile su $k(x)$. In caratteristica $p > 0$, $d(x^p) = px^{p - 1}dx = 0$.

::: lemma lem:cdiv-uniformizer-differential (Differenziali in un punto) {lean="none: Mathlib has no Taylor series in a uniformizer at a point of a curve, so the differential of f in terms of dt has no statement there"}
Sia $t$ un uniformizzante in $p \in C$.

1. $dt \ne 0$.
2. Sia $f$ regolare in $p$ con serie di Taylor $\sum_n c_nt^n$. Allora $df = h \, dt$, dove $h$ è regolare in $p$ con serie di Taylor $\sum_n nc_nt^{n - 1}$.
:::

::: proof
Sia $\delta$ una derivazione non nulla. L'anello $\mathcal{O}_{C,p}$ è una localizzazione di un anello $k[y_1, \dots, y_m]$. Le funzioni $\delta(y_i)$, in numero finito, hanno ordine almeno $-N$ in $p$ per un qualche $N \ge 0$. Per le regole sui prodotti e sui quozienti, $\operatorname{ord}_p\delta(f) \ge -N$ per ogni $f \in \mathcal{O}_{C,p}$. Per la @prop:tspc-power-series abbiamo $f = \sum_{n < M}c_nt^n + t^Mh_M$ con $h_M \in \mathcal{O}_{C,p}$ per ogni $M \ge 1$. Quindi
$$ \delta(f) = \Bigl( \sum_{n < M}nc_nt^{n - 1} + Mt^{M - 1}h_M \Bigr) \delta(t) + t^M\delta(h_M) . $$ {#eq:cdiv-derivation-series}
Se $\delta(t) = 0$, allora $\operatorname{ord}_p\delta(f) \ge M - N$ per ogni $M$. Quindi $\delta(f) = 0$ per ogni $f \in \mathcal{O}_{C,p}$, e $\delta = 0$, che è falso. Questo dimostra la parte 1. Ora sostituisci $\delta$ con $\delta/\delta(t)$, così $\delta(t) = 1$ e $df = \delta(f)dt$. Per l'@eq:cdiv-derivation-series $\delta(f) - \sum_{n < M}nc_nt^{n - 1}$ ha ordine almeno $M - 1 - N$ per ogni $M$. Per $M$ grande questo mostra che $\delta(f)$ è regolare e ha la serie dichiarata.
:::

Sia $\omega \ne 0$ un differenziale razionale e $\omega = h \, dt$ con un uniformizzante $t$ in $p$. Poni $\operatorname{ord}_p\omega = \operatorname{ord}_ph$. Se $s$ è un altro uniformizzante, allora $s = c_1t + \dots$ con $c_1 \ne 0$. Per la parte 2 $ds = h'dt$ con $h'(p) = c_1 \ne 0$. Quindi l'ordine non dipende da $t$. Diciamo che $\omega$ è *regolare* in $p$ se $\operatorname{ord}_p\omega \ge 0$.

Solo un numero finito di questi ordini non è $0$. Infatti sia $\omega = f \, dx$, e sia $\delta$ la derivazione con $\delta(x) = 1$. Sia $k[y_1, \dots, y_m]$ l'anello di un sottoinsieme aperto affine $U$ di $C$ su cui $x$ è regolare. Fuori da un sottoinsieme finito di $U$ tutte le $\delta(y_i)$ sono regolari. Per un punto così $p$, $\delta$ manda $\mathcal{O}_{C,p}$ in se stesso. Sia $s$ un uniformizzante in $p$ e $dx = a \, ds$. Allora $a$ è regolare in $p$ per il lemma. La funzione $1/a = \delta(s)$ è regolare in $p$ anche lei, quindi $\operatorname{ord}_p dx = 0$. Abbiamo quindi un divisore
$$ \operatorname{div}\omega = \sum_{p \in C}(\operatorname{ord}_p\omega) \, p , \qquad \operatorname{div}(f\omega) = \operatorname{div} f + \operatorname{div}\omega . $$ {#eq:cdiv-differential-divisor}
I divisori dei differenziali non nulli formano una classe.

::: example ex:cdiv-cubic-differential (Un differenziale senza zeri e poli)
Su $y^2 = x^3 - x$ con $\operatorname{char} k \ne 2$ abbiamo $2y \, dy = (3x^2 - 1)dx$. Sia $\omega = dx/y$. In un punto $(a, b)$ con $b \ne 0$ la funzione $x - a$ è un uniformizzante e $y$ non è $0$. Quindi l'ordine di $\omega$ è $0$. In un punto con $y = 0$ la funzione $y$ è un uniformizzante. Lì $\omega = 2 \, dy/(3x^2 - 1)$ ha ordine $0$, poiché la radice $x$ di $x^3 - x$ è semplice. In $O$ abbiamo $x = w^{-2}(1 + wv)$, e $wv$ ha ordine $4$. Quindi $dx = (-2w^{-3} + \dots)dw$ ha ordine $-3$, come $y$. L'ordine di $\omega$ è di nuovo $0$. Perciò $\operatorname{div}(dx/y) = 0$.
:::

## Residui

Sia $\omega = h \, dt$ in $p$. Se $h$ ha un polo di ordine $N$ in $p$, allora $t^Nh$ ha una serie di Taylor. Quindi $h$ ha una serie di Laurent $\sum_{n \ge -N}a_nt^n$ con coefficienti in $k$. Per ogni $n \ne -1$ il termine $t^ndt$ è un multiplo di $d(t^{n + 1})$, se $\operatorname{char} k = 0$. Il coefficiente $a_{-1}$ sopravvive.

::: definition def:cdiv-residue (Residuo)
Sia $\operatorname{char} k = 0$. Il **residuo di un differenziale razionale** $\omega = h \, dt$ in $p$ è $\operatorname{Res}_p\omega = a_{-1}$, il coefficiente di $t^{-1}$ nella serie di Laurent di $h$ in un uniformizzante $t$ in $p$.
:::

::: lean def:cdiv-residue
:::

::: lemma lem:cdiv-residue (Il residuo non dipende da $t$) {lean="none: Mathlib has Laurent series, but not the invariance of the residue under a change of the variable s = c_1 t + c_2 t^2 + ..."}
Sia $\operatorname{char} k = 0$. Sia $s = c_1t + c_2t^2 + \dots \in k[[t]]$ con $c_1 \ne 0$, e sia $s'$ la sua derivata. Se le serie di Laurent $h = \sum a_nt^n$ e $\sum b_ns^n$ soddisfano $h = s' \sum b_ns^n$, allora $a_{-1} = b_{-1}$.
:::

::: proof
La derivata di una serie di Laurent in $t$ non ha termine $t^{-1}$. Per $n \ne -1$ abbiamo $s^ns' = (s^{n + 1}/(n + 1))'$, quindi questa serie non ha termine $t^{-1}$. Per $n = -1$ scrivi $s = tv$, dove $v$ è una serie di potenze con $v(0) = c_1$. Allora $s'/s = 1/t + v'/v$, e $v'/v$ è una serie di potenze. Quindi il coefficiente è $1$. I termini con $n \ge 0$ formano nel loro insieme una serie di potenze. Perciò $a_{-1} = b_{-1}$.
:::

Sia $s$ un altro uniformizzante in $\mathcal{O}_{C,p}$. Per il @lem:cdiv-uniformizer-differential $ds = s'dt$, quindi il lemma mostra che $\operatorname{Res}_p\omega$ è ben definito. È $0$ se $\omega$ è regolare in $p$. Il lemma ammette anche una serie $s$ che non è una funzione su $C$. Ci serve nella dimostrazione successiva.

::: proposition prop:cdiv-residues (Teorema dei residui) {lean="none: Mathlib has no residues of rational differentials at the points of a curve, so the residue theorem has no statement there"}
Sia $\operatorname{char} k = 0$. Per ogni differenziale razionale $\omega$ su una curva proiettiva liscia $C$ abbiamo $\sum_{p \in C}\operatorname{Res}_p\omega = 0$.
:::

::: proof
*La retta.* Una funzione $f \in k(t)$ è una combinazione lineare delle funzioni $t^j$ con $j \ge 0$ e $(t - a)^{-j}$ con $j \ge 1$. Tranne per $j = 1$ nella seconda famiglia, $f \, dt = dF$ per una funzione $F$, e tutti i residui sono $0$. Il differenziale $dt/(t - a)$ ha residuo $1$ in $a$. In $\infty$ poni $u = 1/t$. Allora $dt = -u^{-2}du$, e $dt/(t - a) = -u^{-1}(1 - au)^{-1}du$ ha residuo $-1$. È regolare altrove.

*Riduzione alla retta.* Sia $x \in k(C)$ non costante e consideralo come un morfismo $x : C \to \mathbb{P}^1$. Sia $\omega = f \, dx$ e sia $\operatorname{Tr}$ la [[field-trace|traccia]] di $k(C)$ su $k(x)$. Mostriamo che per ogni $q \in \mathbb{P}^1$
$$ \sum_{p \in x^{-1}(q)}\operatorname{Res}_p(f \, dx) = \operatorname{Res}_q(\operatorname{Tr}(f) \, dx) . $$ {#eq:cdiv-trace-residue}
La somma su tutti i $q$ è allora $0$ per la prima parte. Sia $s \in k(x)$ un uniformizzante in $q$. Il differenziale $dx$ è il prodotto di $ds$ per una funzione in $k(x)$, e $\operatorname{Tr}$ è lineare su $k(x)$. Quindi possiamo sostituire $f \, dx$ con $h \, ds$ nell'@eq:cdiv-trace-residue.

*Forma locale della traccia.* Sia $p \in x^{-1}(q)$ e $e = e_p$. Un uniformizzante $t$ in $p$ dà $s = t^ev$, dove $v$ è una serie di potenze in $t$ con $v(0) \ne 0$. In caratteristica $0$ una serie di questo tipo ha una radice $e$-esima: $k$ è algebricamente chiuso, e determiniamo i coefficienti della radice uno dopo l'altro, dividendo per $e$ ogni volta. Quindi esiste una serie di potenze $\tau = \tau_p$ in $t$ di ordine $1$ con $\tau^e = s$. Sia $h = \sum_jb_j\tau^j$ la serie di Laurent di $h$ in $\tau$ in $p$. Affermiamo che
$$ \operatorname{Tr}(h) = \sum_{p \in x^{-1}(q)} \ \sum_i e_p \, b_{ie_p}^{(p)}s^i $$ {#eq:cdiv-trace-series}
come serie di Laurent in $s$. Tutti e due i membri sono compatibili con la moltiplicazione per potenze di $s$, quindi possiamo supporre che $h$ sia regolare in tutti i punti sopra $q$. Usiamo l'anello $B_q$ della dimostrazione del @thm:cdiv-degree. È libero su $\mathcal{O}_{\mathbb{P}^1,q}$, e $h \in B_q$. Quindi $\operatorname{Tr}(h)$ modulo $s^M$ è la traccia della moltiplicazione per $h$ sul modulo libero $B_q/s^MB_q$ su $k[s]/(s^M)$. Per il teorema cinese dei resti questo modulo è il prodotto degli anelli $\mathcal{O}_{C,p}/(t^{Me_p}) = k[\tau]/(\tau^{Me_p})$. Le potenze $1, \tau, \dots, \tau^{e_p - 1}$ sono una base su $k[s]/(s^M)$. La moltiplicazione per $\tau^j$ manda questi elementi di base in multipli di altri elementi di base se $e_p$ non divide $j$, e la sua traccia è $0$. Se $j = ie_p$, è moltiplicazione per $s^i$ con traccia $e_ps^i$. Questo dimostra l'@eq:cdiv-trace-series modulo $s^M$ per ogni $M$.

*Conclusione.* Il secondo membro dell'@eq:cdiv-trace-residue è il coefficiente di $s^{-1}$ nell'@eq:cdiv-trace-series, la somma dei numeri $e_pb_{-e_p}^{(p)}$. A sinistra, $ds = e\tau^{e - 1}\tau'dt$. Quindi a $h \, ds$ corrisponde la serie $\sum_jeb_j\tau^{j + e - 1}$ in $\tau$, e per il @lem:cdiv-residue il suo residuo è il coefficiente con $j = -e$. Questo è $eb_{-e}$.
:::

::: proposition prop:cdiv-canonical (I differenziali danno la classe canonica) {lean="none: Mathlib has no residues of rational differentials at the points of a curve and no duality of repartitions, so this statement is not there"}
Sia $\operatorname{char} k = 0$, e sia $\omega \ne 0$ un differenziale razionale su $C$. L'applicazione
$$ r \mapsto \sum_{p \in C}\operatorname{Res}_p(r_p \, \omega) $$ {#eq:cdiv-residue-pairing}
è un elemento non nullo di $\Omega$, e il suo divisore nel senso del @lem:cdiv-form-divisor è $\operatorname{div}\omega$. Quindi $\operatorname{div}\omega$ è un divisore canonico, e ogni divisore canonico è di questa forma.
:::

::: proof
Per quasi tutti i $p$ sia $r_p$ sia $\omega$ sono regolari in $p$, quindi la somma è finita. È $k$-lineare in $r$. Per $r = f \in k(C)$ è $0$ per il teorema dei residui applicato a $f\omega$. Se $r \in \mathcal{R}(\operatorname{div}\omega)$, allora ogni $r_p\omega$ è regolare in $p$, e la somma è $0$. Quindi l'applicazione appartiene a $\Omega(\operatorname{div}\omega)$.

Sia $D$ un divisore tale che non sia $\le \operatorname{div}\omega$. Allora $n_p(D) \ge m + 1$ in qualche punto $p$, dove $m = \operatorname{ord}_p\omega$. Sia $t$ un uniformizzante in $p$ e $\omega = (ct^m + \dots)dt$ con $c \ne 0$. La ripartizione $r$ con $r_p = t^{-m - 1}$ e $0$ altrove appartiene a $\mathcal{R}(D)$, e l'applicazione ha valore $c \ne 0$ in $r$. Quindi non appartiene a $\Omega(D)$. Perciò $\operatorname{div}\omega$ è il più grande divisore per questa applicazione, ed è un divisore canonico. I divisori canonici formano una classe, e i divisori $\operatorname{div}(f\omega)$ sono questa classe.
:::

Quindi in caratteristica $0$ lo spazio $L(\operatorname{div}\omega)$ corrisponde allo spazio dei differenziali senza poli, con $f \mapsto f\omega$. La sua dimensione è il genere. Sulla cubica questo spazio è $k \cdot dx/y$. I residui di $r_O \, dx/y$ e $r_p \, dx/y$ danno la condizione $a + b = 0$ dell'@ex:cdiv-cubic-condition.

Che cosa non funziona se $\operatorname{char} k = p > 0$? Nel @lem:cdiv-residue abbiamo diviso per $n + 1$, che può essere $0$ in $k$. E una serie $s = t^ev$ può non avere una radice $e$-esima se $p$ divide $e$. Tutte e due le proposizioni restano vere. Nell'@exr:cdiv-tate dimostri con un altro metodo che $a_{-1}$ non dipende da $t$ e che la somma dei residui è $0$ in ogni caratteristica. La dimostrazione della @prop:cdiv-canonical funziona allora senza modifiche.

## Curve piane

Il teorema seguente vale in ogni caratteristica, e la sua dimostrazione non usa differenziali.

::: theorem thm:cdiv-plane-genus (Genere di una curva piana liscia) {lean="none: Mathlib has no Riemann-Roch theorem and no differentials on plane curves with their divisors, so the genus formula has no statement there"}
Sia $F$ una forma liscia di grado $d \ge 1$ in tre variabili, sia $C = V(F) \subseteq \mathbb{P}^2$, e sia $H$ una sezione di $C$ per una retta. Il genere di $C$ è
$$ g = \frac{(d - 1)(d - 2)}{2} , $$ {#eq:cdiv-plane-genus}
e $(d - 3)H$ è un divisore canonico.
:::

::: proof
Per il @cor:bzt-smooth-irreducible $C$ è irriducibile, e $I(C) = (F)$ (@prop:tspc-smooth-form). Sia $L$ una forma lineare non nulla su tutta $C$. Possiamo prendere $H = \operatorname{div} L$. Allora $\deg H = d$.

*Passo 1. Gli spazi $L(mH)$ per $m \ge 0$.* Una forma $G \in S_m$ dà la funzione $G/L^m \in L(mH)$. Questa funzione è $0$ esattamente se $F$ divide $G$. Mostriamo che ogni $f \in L(mH)$ non nullo è di questa forma. Scrivi $f = A/B$ con forme $A$ e $B$ dello stesso grado $b$, dove $B$ non è $0$ su tutta $C$ (@prop:mrat-function-field). Se $b = 0$, moltiplichiamo tutti e due per $L$, quindi $b \ge 1$. Per ipotesi $\operatorname{div}(AL^m) - \operatorname{div} B = \operatorname{div} f + mH \ge 0$. Questo significa $i_p(F, AL^m) \ge i_p(F, B)$ in ogni $p \in C$. La forma $F$ è irriducibile e non divide $B$, quindi $F$ e $B$ non hanno fattori comuni. Tutti i punti di $C$ sono lisci su $F$. Per il @cor:bzt-noether-smooth
$$ AL^m = PF + QB $$ {#eq:cdiv-noether}
con forme $P$ e $Q$, e $\deg Q = m$. Su $C$ questo dà $f = A/B = Q/L^m$.

*Passo 2. Il genere.* Per il passo 1, $l(mH) = \dim S_m - \dim S_{m - d}$, dove $S_j = 0$ per $j < 0$. Per $m \ge d - 2$ la formula $\dim S_{m - d} = (m - d + 1)(m - d + 2)/2$ vale, anche per $m = d - 1$ e $m = d - 2$, dove tutti e due i membri sono $0$. Quindi
$$ l(mH) = \frac{(m + 1)(m + 2) - (m - d + 1)(m - d + 2)}{2} = dm + 1 - \frac{(d - 1)(d - 2)}{2} . $$ {#eq:cdiv-plane-count}
Poiché $\deg mH = dm$, la parte 2 del teorema di Riemann per $m$ grande dà il genere.

*Passo 3. La classe canonica.* Il grado di $(d - 3)H$ è $d(d - 3) = (d - 1)(d - 2) - 2 = 2g - 2$. Se $d \ge 3$, allora $l((d - 3)H) = \dim S_{d - 3} = (d - 2)(d - 1)/2 = g$ per il passo 1. Se $d \le 2$, allora $g = 0$. In tutti e due i casi $l((d - 3)H) \ge g$, e il @lem:cdiv-canonical-test si applica.
:::

Il numero $g$ è il conteggio dei monomi nella @fig:cdiv-genus-table. Per la @prop:cdiv-plane-differentials che segue, i prodotti di questi monomi per un differenziale sono una base dei differenziali senza poli.

::: figure fig:cdiv-genus-table {fig=g7-cdiv-genus-table width=0.95}
Il genere di una curva piana liscia di grado $d$ è il numero dei monomi $x^iy^j$ con $i + j \le d - 3$. Per $d = 1, \dots, 7$ è $0, 0, 1, 3, 6, 10, 15$. I numeri $2, 4, 5, 7, 8, 9$ non compaiono.
:::

La curva $y^2 = x^5 - 1$ con $\operatorname{char} k \ne 2, 5$ ha genere $2$. Quindi non è isomorfa a una curva piana liscia.

::: proposition prop:cdiv-plane-differentials (Differenziali su una curva piana) {lean="none: Mathlib has no differentials on plane curves with their divisors, so the differential dx/f_y has no statement there"}
Sia $C = V(F)$ come nel @thm:cdiv-plane-genus, e supponi che $z$ non divida $F$. Sia $f(x, y) = F(x, y, 1)$ e $H_\infty = \operatorname{div} z$. Allora $f_x \, dx = -f_y \, dy$ su $C$, e il differenziale
$$ \omega = \frac{dx}{f_y} = -\frac{dy}{f_x} $$ {#eq:cdiv-plane-differential}
ha divisore $(d - 3)H_\infty$. I differenziali senza poli sono le $h\omega$, dove $h$ è un polinomio in $x$ e $y$ di grado al più $d - 3$.
:::

::: proof
La prima equazione è $df = 0$. Le funzioni $f_x$ e $f_y$ non sono tutte e due $0$ su $C$, quindi almeno una delle due espressioni nell'@eq:cdiv-plane-differential ha senso, e coincidono se tutte e due hanno senso. Sia $p = (a, b)$ un punto della curva affine. Se $f_y(p) \ne 0$, allora la retta tangente in $p$ non è $x = a$, e $x - a$ è un uniformizzante (@thm:pcrv-dvr). Quindi $\operatorname{ord}_p\omega = 0$. Se $f_y(p) = 0$, allora $f_x(p) \ne 0$, e $y - b$ è un uniformizzante. Ancora $\operatorname{ord}_p\omega = 0$.

Sia $p \in C$ un punto con $z = 0$ e $x \ne 0$. Lì poni $u = z/x$ e $v = y/x$, quindi nelle coordinate affini $x = 1/u$ e $y = v/u$. Lì la curva ha equazione $\tilde f(u, v) = F(1, v, u) = u^df(1/u, v/u)$. Quindi $\tilde f_v = u^{d - 1}f_y$, e
$$ \omega = \frac{dx}{f_y} = \frac{-u^{-2} \, du}{u^{1 - d}\tilde f_v} = -u^{d - 3} \, \frac{du}{\tilde f_v} . $$ {#eq:cdiv-differential-infinity}
Per la prima parte della dimostrazione $du/\tilde f_v$ ha ordine $0$ in $p$. Quindi $\operatorname{ord}_p\omega = (d - 3)\operatorname{ord}_pu$, e $\operatorname{ord}_pu$ è il coefficiente di $p$ in $H_\infty$. Se $\tilde f_v = 0$ su $C$, usa $-dv/\tilde f_u$ al posto di $du/\tilde f_v$; il calcolo con $dy$ e $f_x$ è analogo. Se $x = 0$ in $p$, allora $y \ne 0$, e scambiamo $x$ e $y$.

Un differenziale $h\omega$ non ha poli se e solo se $h \in L((d - 3)H_\infty)$. Se $d \ge 3$, allora per il passo 1 della dimostrazione precedente con $L = z$ queste sono le $G/z^{d - 3}$ con forme $G$ di grado $d - 3$, cioè i polinomi $h(x, y)$ di grado al più $d - 3$. Se $d \le 2$, tutti e due gli insiemi sono $\{ 0 \}$.
:::

::: example ex:cdiv-fermat-quartic (La quartica di Fermat)
Sia $F = x^4 + y^4 + z^4$ e $\operatorname{char} k \ne 2, 3$. Le derivate parziali $4x^3, 4y^3, 4z^3$ non hanno uno zero comune, quindi $F$ è una forma liscia. Il genere è $3$, e $K = H$: i divisori canonici effettivi sono le sezioni con una retta. Quindi $\varphi_K$ è l'inclusione $C \subseteq \mathbb{P}^2$, a meno di un cambio di coordinate (@fig:cdiv-canonical). Questo vale per ogni quartica piana liscia.

I punti di $C$ con $xyz = 0$ sono speciali. Ce ne sono $4$ con $x = 0$, e $12$ in tutto. Sia $p = [0 : b : c]$ con $b^4 = -c^4$. La retta tangente in $p$ è $b^3y + c^3z = 0$, cioè $cy = bz$. Su questa retta $y^4 + z^4 = 0$, quindi la restrizione di $F$ è $x^4$. La tangente incontra $C$ solo in $p$, e $4p$ è un divisore canonico. Il determinante delle derivate seconde di $F$ è $12^3x^2y^2z^2$, e il suo divisore su $C$ è
$$ \operatorname{div}(x^2y^2z^2) = 2 \sum_{xyz(p) = 0}p , \qquad \deg = 6 \cdot 4 = 24 = 2 \cdot 12 . $$ {#eq:cdiv-fermat-flexes}
Quindi ognuno dei $12$ flessi conta due volte in $24$.
:::

::: figure fig:cdiv-canonical {fig=g7-cdiv-canonical width=0.62}
I punti reali di una quartica piana liscia e di una retta. I quattro punti della retta formano un divisore canonico, e l'applicazione $\varphi_K$ è l'inclusione della curva nel piano. Per altre quartiche o rette alcuni dei quattro punti non sono reali.
:::

::: check chk:cdiv-differentials
1. Trova il divisore di $dy$ su $y^2 = x^3 - x$, con $\operatorname{char} k \ne 2, 3$.
2. Trova tutti i residui di $\omega = \frac{dt}{t^2 - 1}$ su $\mathbb{P}^1$ in caratteristica $0$.
3. Sia $p$ uno dei $12$ punti speciali della quartica di Fermat. Trova $l(4p)$ e $l(3p)$.
:::
