---
title: Soluzioni
source: content/G7-algebraic-varieties/02-projective-varieties/solutions.md
source_hash: "21765fb7"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:pvar-opening
1. Per $x = 0$ ottieni $(0, -1)$ e per $x = 1$ ottieni $(1, 0)$.
2. La retta genera il piano $2x + 3y = 5z$. Con $z = 0$ si ottiene la retta per $(3, -2, 0)$.
3. Il piano $z = 1$. Non incontra le rette del cono con $z = 0$. Lì $x^2 + y^2 = 0$, quindi sono le rette per $(1, i, 0)$ e $(1, -i, 0)$.
:::

::: answer chk:pvar-space
1. Sta nei pezzi $y \ne 0$ e $z \ne 0$. Nel primo si ha $(x, z) = (0, 2)$ e nel secondo $(x, y) = (0, \tfrac12)$.
2. La differenza delle equazioni è $z = 0$, e allora $x = -y$. Il punto è $[1 : -1 : 0]$.
3. In $\mathbb{P}^4$ si incontrano in un sottospazio lineare di dimensione almeno $2 + 2 - 4 = 0$, quindi in almeno un punto. In $\mathbb{P}^5$ possono essere disgiunti, poiché $2 + 2 = 5 - 1$. Se lo sono, allora per ogni punto fuori da essi passa esattamente una retta che le incontra tutte e due.
:::

::: answer chk:pvar-varieties
1. Il primo è $(x, y^2)$, che è generato da forme, quindi è omogeneo. Il secondo non lo è. Contiene $x + y^2$, ma non $x$, poiché ogni multiplo non nullo di $x + y^2$ ha grado almeno $2$.
2. È l'unione di tre rette per $0$ in $\mathbb{A}^2$.
3. $\binom{2 + 3}{2} = 10$.
:::

::: answer chk:pvar-nullstellensatz
1. Un monomio $x^ay^b$ non appartiene all'ideale esattamente quando $a \le 2$ e $b \le 1$. Il grado massimo di un monomio di questo tipo è $3$, quindi $d = 4$.
2. Gli zeri sono $[1 : 0]$ e $[0 : 1]$. L'ideale è $(xy)$: è radicale, e $(xy)^2 = x^2y \cdot y$ appartiene all'ideale dato.
3. Ponendo $y = 0$ ottieni $x^3 - xz^2 = x(x - z)(x + z) = 0$. I punti sono $[0 : 0 : 1]$, $[1 : 0 : 1]$ e $[-1 : 0 : 1]$. In caratteristica $2$ gli ultimi due coincidono.
:::

::: answer chk:pvar-closure
1. $y^2z = x^3 + x^2z$. Per $z = 0$ ottieni $x^3 = 0$, quindi l'unico punto all'infinito è $[0 : 1 : 0]$.
2. La chiusura è $yz^3 = x^4$, e $y = 1$ dà $z^3 = x^4$.
3. Per esempio $F = xz$. L'insieme $V(F) \cap \mathbb{A}^2$ è la retta $x = 0$, e la sua chiusura è $V(x)$, senza il resto della retta all'infinito.
:::

::: answer chk:pvar-quadrics
1. I ranghi sono $4$ e $2$.
2. Le matrici $\lambda I$ con $\lambda \ne 0$, per il @lem:pvar-pgl.
3. Il vertice ha dimensione $n - r = 0$. È un punto.
:::

::: answer chk:pvar-twisted-cubic
1. L'equazione è $s^3 = t^3$, quindi $t/s$ è una radice terza dell'unità. Con $\omega = e^{2\pi i/3}$ i punti sono $[1 : 1 : 1 : 1]$, $[1 : \omega : \omega^2 : 1]$ e $[1 : \omega^2 : \omega : 1]$.
2. No. I primi tre punti stanno sulla retta $z = 0$.
3. La retta $z = 0$ contiene tre dei punti, quindi è una parte della conica. L'altra parte è la retta $x = y$ per gli altri due punti. La conica è $z(x - y) = 0$.
:::

::: answer chk:pvar-computing
1. $15$ punti, e un piano ne ha $7$.
2. $7$ punti, poiché l'unico punto con $x = 0$ è $[0 : 0 : 1]$.
3. In $\mathbb{F}_3$ l'elemento $-1$ non è un quadrato, quindi $x^2 + y^2 = 0$ dà $x = y = 0$ e il singolo punto $[0 : 0 : 1]$. La forma $x^2 - y^2$ dà due rette, con $2 \cdot 3 + 1 = 7$ punti.
:::

## Esercizi

::: solution exr:pvar-hyperbola-infinity
La chiusura è $x^2 - y^2 = z^2$ per il @cor:pvar-hypersurface-closure. Per $z = 0$ ottieni $(x - y)(x + y) = 0$, quindi i punti all'infinito sono $[1 : 1 : 0]$ e $[1 : -1 : 0]$, le direzioni degli asintoti. In caratteristica $2$ questi sono un solo punto. Lì $x^2 - y^2 - 1 = (x + y + 1)^2$ e la «iperbole» è una retta.
:::

::: solution exr:pvar-parabola-tangent
La chiusura è $x^2 = yz$. Per $z = 0$ ottieni $x^2 = 0$, quindi l'unico punto comune è $[0 : 1 : 0]$, contato due volte. Nel pezzo $y = 1$ con le coordinate $(x, z)$ la curva è $z = x^2$, il punto è l'origine e la retta all'infinito è $z = 0$. Questa è la tangente alla parabola $z = x^2$ nell'origine, perché la derivata di $x^2$ è $0$ in $x = 0$.
:::

::: solution exr:pvar-space-f3
Per la @prop:pvar-count-space, $\mathbb{P}^3(\mathbb{F}_3)$ ha $1 + 3 + 9 + 27 = 40$ punti, e un piano ne ha $1 + 3 + 9 = 13$. Fissa un punto $p$. Ognuno degli altri $39$ punti sta su esattamente una retta per $p$, e ognuna di queste rette ha $4$ punti, quindi altri $3$. Questo dà $39/3 = 13$ rette.
:::

::: solution exr:pvar-rank-xyz
La matrice simmetrica ha $0$ sulla diagonale e $\tfrac12$ in tutte le altre posizioni. Il suo determinante è $2 \cdot (\tfrac12)^3 = \tfrac14 \ne 0$, quindi il rango è $3$. Per la parte 3 del @thm:pvar-quadrics la forma non è prodotto di due forme lineari.
:::

::: solution exr:pvar-homogeneous-ideal
Sia $J$ omogeneo. Le parti omogenee degli elementi di $J$ appartengono a $J$ e ogni elemento è la somma delle sue parti. Quindi queste forme generano $J$. Viceversa, sia $J$ generato da forme $G_j$ di gradi $d_j$. Un elemento è $f = \sum_j h_jG_j$ con un numero finito di termini. La sua parte di grado $e$ è $\sum_j (h_j)_{e - d_j}G_j$, dove $(h_j)_i$ è la parte di $h_j$ di grado $i$. Questa appartiene a $J$.

Se $\operatorname{char} k \ne 2$, l'ideale contiene $2x$ e $2y^2$, quindi è $(x, y^2)$, ed è omogeneo. Se $\operatorname{char} k = 2$, i due generatori sono uguali e l'ideale è $(x + y^2)$. Ogni multiplo non nullo di $x + y^2$ ha grado almeno $2$, quindi $x$ non appartiene all'ideale. L'ideale non è omogeneo.
:::

::: solution exr:pvar-ideal-homogeneous
1. Sia $f = \sum_d f_d$ un elemento di $I(X)$ e sia $a$ un vettore di coordinate di un punto di $X$. Per ogni $\lambda \ne 0$ in $K$ il vettore $\lambda a$ è un vettore di coordinate dello stesso punto. Quindi $0 = f(\lambda a) = \sum_d f_d(a)\lambda^d$. Questo è un polinomio in $\lambda$ con infiniti zeri, quindi tutti i suoi coefficienti $f_d(a)$ sono nulli. Perciò $f_d \in I(X)$ per ogni $d$.
2. L'unico elemento non nullo di $\mathbb{F}_2$ è $1$, quindi il punto ha come unico vettore di coordinate $(1, 0)$. Il polinomio $x^2 + x$ si annulla lì, mentre le sue parti omogenee $x^2$ e $x$ no.
:::

::: solution exr:pvar-linear
Sia $L = \mathbb{P}(V)$ e $M = \mathbb{P}(W)$. Le ipotesi dicono che $V \cap W = 0$ e che $\dim V + \dim W = (\dim L + 1) + (\dim M + 1) = n + 1$. Quindi $k^{n + 1} = V \oplus W$. Sia $p = [a]$ un punto fuori da $L \cup M$ e scrivi $a = v + w$ con $v \in V$ e $w \in W$. Tutti e due sono non nulli, poiché $p$ non appartiene né a $M$ né a $L$. La retta $\mathbb{P}(\operatorname{span}(v, w))$ contiene $p$, il punto $[v]$ di $L$ e il punto $[w]$ di $M$.

Ora sia $N$ una qualsiasi retta per $p$ che incontra $L$ in $[v']$ e $M$ in $[w']$. Questi due punti sono distinti, quindi $N = \mathbb{P}(\operatorname{span}(v', w'))$ e $a = \alpha v' + \beta w'$. La decomposizione di $a$ in $V \oplus W$ è unica, quindi $v = \alpha v'$ e $w = \beta w'$. Quindi $N$ è la retta sopra. Un vettore $\alpha v + \beta w$ sta in $V$ solo per $\beta = 0$, quindi $[v]$ è l'unico punto di $L$ sulla retta, e $[w]$ è l'unico punto di $M$.
:::

::: solution exr:pvar-irreducible-cone
Poiché $X \ne \emptyset$, si ha $I(X) \ne S$, e per la @prop:pvar-cone $I(X)$ è l'ideale di $C(X)$.

*$C(X)$ è irriducibile esattamente quando $I(X)$ è primo.* Questa è la parte 2 del @thm:avar-dictionary.

*Se $I(X)$ è primo, allora $X$ è irriducibile.* Sia $X = X_1 \cup X_2$ con insiemi chiusi $X_i \ne X$. Poiché $X_i = V(I(X_i))$, esistono forme $F_i \in I(X_i)$ che non appartengono a $I(X)$. Il prodotto $F_1F_2$ si annulla su $X$, quindi appartiene a $I(X)$, e $I(X)$ non è primo.

*Se $X$ è irriducibile, allora $I(X)$ è primo.* Supponi che $fg \in I(X)$, ma che $f$ e $g$ non appartengano a $I(X)$. Togli da $f$ e $g$ tutte le parti omogenee che stanno in $I(X)$. Il prodotto resta in $I(X)$, e ora le parti $f_d$ e $g_e$ di grado più alto non stanno in $I(X)$. La parte di grado più alto di $fg$ è $f_dg_e$, e sta in $I(X)$, perché $I(X)$ è omogeneo. Quindi $X$ è l'unione dei suoi sottoinsiemi chiusi $X \cap V(f_d)$ e $X \cap V(g_e)$, e nessuno dei due è $X$. Questa è una contraddizione.
:::

::: solution exr:pvar-closure-irreducible
Per la @prop:pvar-pieces la topologia di $\mathbb{A}^n$ è quella di sottospazio di $\mathbb{P}^n$.

1. Supponi che $X$ sia irriducibile e sia $\overline{X} = Y_1 \cup Y_2$ con insiemi chiusi. Allora $X = (X \cap Y_1) \cup (X \cap Y_2)$, quindi, diciamo, $X \subseteq Y_1$. Poiché $Y_1$ è chiuso, $\overline{X} \subseteq Y_1$.
2. L'unione $\overline{X_1} \cup \dots \cup \overline{X_r}$ è chiusa e contiene $X$, ed è contenuta in $\overline{X}$. Quindi coincide con $\overline{X}$. Ogni $\overline{X_i}$ è irriducibile per la parte 1. Se $\overline{X_i} \subseteq \overline{X_j}$, intersecando con $\mathbb{A}^n$ ottieni $X_i \subseteq X_j$ per il @thm:pvar-closure, quindi $i = j$. Gli insiemi chiusi irriducibili la cui unione è $\overline{X}$ e fra i quali non vi è inclusione sono le componenti irriducibili (@sec:avar-components). Ogni $\overline{X_i}$ contiene l'insieme non vuoto $X_i \subseteq \mathbb{A}^n$, quindi non è contenuto in $H_\infty$.
:::

::: solution exr:pvar-cubic-ideal
1. Modulo le tre forme si ha $x_1^2 \equiv x_0x_2$, $x_1x_2 \equiv x_0x_3$ e $x_2^2 \equiv x_1x_3$. Prendi un monomio in cui $x_1$ e $x_2$ compaiono insieme almeno due volte. Contiene $x_1^2$, $x_1x_2$ oppure $x_2^2$, e si usa la congruenza. Il numero di fattori $x_1$ e $x_2$ diminuisce di $1$ oppure $2$. Dopo un numero finito di passi resta al più un fattore di questo tipo.
2. Le tre forme appartengono a $I(C)$. Sia $F \in I(C)$ una forma di grado $d$. Per la parte 1, $F \equiv G$, dove $G$ è una combinazione dei monomi dell'elenco, e $G \in I(C)$. Poni $x_i = s^{3 - i}t^i$. I monomi dell'elenco diventano
$$ x_0^ax_3^b \mapsto s^{3a}t^{3b} , \qquad x_0^ax_1x_3^b \mapsto s^{3a + 2}t^{3b + 1} , \qquad x_0^ax_2x_3^b \mapsto s^{3a + 1}t^{3b + 2} . $$
Questi sono monomi distinti in $s$ e $t$: l'esponente di $t$ modulo $3$ determina il tipo, e poi gli esponenti determinano $a$ e $b$. Quindi i coefficienti di $G$ sono i coefficienti del polinomio $G(s^3, s^2t, st^2, t^3)$. Si annulla per tutti gli $s, t \in k$, quindi è $0$. Quindi $G = 0$ e $F \in (Q_1, Q_2, Q_3)$. Poiché $I(C)$ è generato da forme, i due ideali sono uguali.
3. Ogni vettore di coordinate di un punto di $C$ ha la forma $(s^3, s^2t, st^2, t^3)$: con $\lambda = \mu^3$, $\lambda(s^3, s^2t, st^2, t^3)$ è il vettore di $(\mu s, \mu t)$. Quindi un polinomio $f$ appartiene a $I(C)$ esattamente quando $f(s^3, s^2t, st^2, t^3) = 0$ in $k[s, t]$. Quindi $I(C)$ è il nucleo di un omomorfismo di anelli da $S$ a $k[s, t]$. Il quoziente $S/I(C)$ è isomorfo a un sottoanello di un dominio, quindi è un dominio.
:::

::: solution exr:pvar-frames
1. Il testo dà un'applicazione proiettiva $T_0$ che porta $[e_0], \dots, [e_n], [u]$ in $p_0, \dots, p_{n + 1}$. Se $T$ fissa tutti i $p_i$, allora $T_0^{-1}TT_0$ fissa $[e_0], \dots, [e_n], [u]$. Sia $A$ la sua matrice. Allora $Ae_i = \lambda_ie_i$ e $Au = \mu u$. Ma $Au = \sum_i \lambda_ie_i$, quindi tutti i $\lambda_i = \mu$ e l'applicazione è l'identità. Quindi $T$ è l'identità. Se $T$ e $T'$ portano tutti e due $p_i$ in $q_i$ per ogni $i$, allora $T^{-1}T'$ fissa tutti i $p_i$ e $T = T'$.
2. Ci sono $q^2 + q + 1$ scelte per il primo punto e $q^2 + q$ per il secondo. Il terzo deve evitare la retta per essi, il che lascia $q^2$ scelte. Il quarto deve evitare tre rette che si incontrano a coppie in tre punti distinti. Hanno in totale $3(q + 1) - 3 = 3q$ punti, il che lascia $q^2 + q + 1 - 3q = (q - 1)^2$ scelte. La dimostrazione della @prop:pvar-frames e la parte 1 valgono su ogni campo. Quindi $\mathrm{PGL}_3(\mathbb{F}_q)$ ha esattamente un elemento per ogni elenco, cioè l'applicazione che porta l'elenco standard in quello. Quindi
$$ |\mathrm{PGL}_3(\mathbb{F}_q)| = (q^2 + q + 1)(q^2 + q)\,q^2(q - 1)^2 . $$
Per $q = 2$ questo dà $7 \cdot 6 \cdot 4 \cdot 1 = 168$.
:::

::: solution exr:pvar-char-two
1. Il punto $p$ non appartiene a $X$, poiché $1 \ne 0$. Gli altri punti della retta per $p$ e $[0 : b : c]$ sono $[t : b : c]$ con $t \in k$. Il punto appartiene a $X$ quando $t^2 = bc$. In caratteristica $2$ l'equazione $t^2 = e^2$ dà $(t - e)^2 = 0$, quindi ogni elemento di $k$ ha esattamente una radice quadrata. Quindi esiste esattamente un punto.
2. Supponi che $p$ abbia questa proprietà. Scegli le coordinate con $p = [1 : 0 : 0]$ e scrivi $Q = \alpha x^2 + x\,\ell(y, z) + g(y, z)$. Se $\alpha = 0$, allora $p$ appartiene alla conica e $\ell \ne 0$, perché altrimenti il rango sarebbe al più $2$. Per $\ell(b, c) \ne 0$ la retta per $p$ e $[0 : b : c]$ contiene un secondo punto, con $t = -g(b, c)/\ell(b, c)$. Questa è una contraddizione. Se $\alpha \ne 0$, allora $\alpha t^2 + \ell(b, c)t + g(b, c)$ ha esattamente uno zero $t$ per ogni $(b, c) \ne 0$. Quindi il suo discriminante $\ell(b, c)^2 - 4\alpha g(b, c)$ è $0$. Poiché $k$ è infinito, $\ell^2 = 4\alpha g$ come polinomi. Allora $Q = \alpha\bigl(x + \ell/(2\alpha)\bigr)^2$, che ha rango $1$.
:::

::: solution exr:pvar-transversals
*Una retta per ogni punto.* Sia $p \in L_1$. Le rette $L_2$ e $L_3$ sono disgiunte, $1 + 1 = 3 - 1$, e $p$ non appartiene a nessuna delle due. Per la parte 2 della @prop:pvar-linear esiste esattamente una retta $T_p$ per $p$ che incontra $L_2$ e $L_3$. Una retta che incontra tutte e tre non è $L_1$, poiché $L_1$ non incontra $L_2$. Quindi incontra $L_1$ in un punto $p$, ed è $T_p$.

*Le rette sono sghembe e l'unione è una quadrica.* Sia $L_i = \mathbb{P}(V_i)$. Allora $k^4 = V_1 \oplus V_2$. Il piano $V_3$ di $k^4$ incontra $V_1$ e $V_2$ solo in $0$. Perciò ogni $v \in V_1$ ha esattamente un $g(v) \in V_2$ tale che $v + g(v) \in V_3$, e $g : V_1 \to V_2$ è un isomorfismo. La retta $T_{[v]}$ è $\mathbb{P}(\operatorname{span}(v, g(v)))$, poiché questa retta contiene $[v]$, $[g(v)]$ e $[v + g(v)]$. Se $\alpha v + \beta g(v) = \alpha'w + \beta'g(w) \ne 0$ con $v, w \in V_1$ non nulli, allora $\alpha v = \alpha'w$ e $\beta v = \beta'w$, quindi $[v] = [w]$. Quindi rette diverse $T_{[v]}$ e $T_{[w]}$ sono sghembe.

Scegli una base $e_1, e_2$ di $V_1$ e scrivi un vettore come $x_0e_1 + x_1e_2 + x_2g(e_1) + x_3g(e_2)$. Per $v = v_1e_1 + v_2e_2$ i punti di $T_{[v]}$ hanno coordinate $(\alpha v_1, \alpha v_2, \beta v_1, \beta v_2)$. Soddisfano
$$ x_0x_3 - x_1x_2 = 0 . $$
Viceversa, se un vettore soddisfa questa equazione, allora $(x_0, x_1)$ e $(x_2, x_3)$ sono linearmente dipendenti, quindi sono multipli di un vettore $(v_1, v_2) \ne 0$. Così l'unione delle rette è questa quadrica. La sua matrice simmetrica ha determinante $\tfrac1{16} \ne 0$ e il rango è $4$.
:::

::: solution exr:pvar-four-points
Un'applicazione proiettiva trasforma l'ideale mediante una sostituzione lineare invertibile, che conserva il numero e i gradi dei generatori. Quindi per la @prop:pvar-frames possiamo supporre $X = \{ [1 : 0 : 0], [0 : 1 : 0], [0 : 0 : 1], [1 : 1 : 1] \}$. Sia
$$ G_1 = xy - xz , \qquad G_2 = xy - yz . $$
Tutte e due si annullano su $X$. Sia $J = (G_1, G_2)$, cosicché $xy \equiv xz \equiv yz$ modulo $J$.

*Monomi.* Chiamiamo un monomio misto se contiene almeno due delle variabili. Dimostriamo per induzione su $d \ge 2$ che tutti i monomi misti di grado $d$ sono congruenti modulo $J$. Per $d = 2$ è la riga precedente. Supponi che valga per $d$ e sia $m$ un monomio misto di grado $d$. Allora
$$ mx \equiv y^{d - 1}z \cdot x = y^{d - 1} \cdot xz \equiv y^{d - 1} \cdot yz \equiv my , \qquad mz \equiv x^{d - 1}y \cdot z = x^{d - 1} \cdot yz \equiv x^{d - 1} \cdot xy \equiv mx . $$
Un monomio misto di grado $d + 1 \ge 3$ è un monomio misto di grado $d$ moltiplicato per una variabile. Quindi tutti sono congruenti.

*Forme.* Sia $F \in I(X)$ una forma di grado $d$. Per $d = 0$, $F = 0$. Per $d = 1$, gli zeri nei primi tre punti danno $F = 0$. Per $d \ge 2$,
$$ F \equiv \alpha x^d + \beta y^d + \gamma z^d + \delta\, x^{d - 1}y \pmod J . $$
Il secondo membro si annulla su $X$. I primi tre punti danno $\alpha = \beta = \gamma = 0$, e poi $[1 : 1 : 1]$ dà $\delta = 0$. Quindi $F \in J$, e $I(X) = J$.
:::

::: solution exr:pvar-pappus
Sia $P_{ij} = A_iB_j \cap A_jB_i$. Usiamo la carta affine dei punti $D(x, y, 1)$, con la retta all'infinito formata dai punti $D(x, y, 0)$. Il punto all'infinito della retta per $D(x, y, 1)$ e $D(x', y', 1)$ è $D(x - x', y - y', 0)$.

*Un criterio.* Sia $\ell$ la retta $y = 0$ e $m$ la retta $x = 0$. Sia $A_i = (a_i, 0)$ e $B_i = (0, b_i)$ con $a_i, b_i \ne 0$. Il punto all'infinito di $A_iB_j$ è $D(a_i, -b_j, 0)$ e quello di $A_jB_i$ è $D(a_j, -b_i, 0)$. Sono uguali esattamente quando esiste un $\lambda \in D$ tale che $\lambda a_i = a_j$ e $\lambda b_j = b_i$. Quindi
$$ P_{ij} \text{ è all'infinito} \iff a_ja_i^{-1} = b_ib_j^{-1} . $$

*Il teorema di Pappo dà $pr = rp$.* Siano $p$ e $r$ elementi non nulli di $D$. Se $p = 1$, $r = 1$ oppure $rp = 1$, essi commutano. Altrimenti poni
$$ a_1 = 1 , \quad a_2 = p , \quad a_3 = rp , \qquad b_1 = pr , \quad b_2 = r , \quad b_3 = 1 . $$
Gli $a_i$ sono distinti, e lo sono anche i $b_i$. Vale $a_2a_1^{-1} = p = b_1b_2^{-1}$ e $a_3a_2^{-1} = r = b_2b_3^{-1}$. Quindi per il criterio i punti $P_{12}$ e $P_{23}$ sono all'infinito. Sono $D(1, -r, 0)$ e $D(p, -1, 0) = D(1, -p^{-1}, 0)$, e sono distinti perché $rp \ne 1$. Per il teorema di Pappo $P_{13}$ sta sulla retta per essi, che è la retta all'infinito. Quindi $a_3a_1^{-1} = b_1b_3^{-1}$, cioè $rp = pr$. Quindi $D$ è commutativo.

*Un campo soddisfa il teorema di Pappo.* Supponi che $D$ sia commutativo. Se $P_{12} = P_{23}$, non c'è nulla da dimostrare. Altrimenti sia $h$ la retta per $P_{12}$ e $P_{23}$. Dobbiamo dimostrare che $P_{13} \in h$.

Nessuno degli $A_i$ e nessuno dei $B_i$ appartiene a $h$. Intanto $P_{ij}$ non è nessuno tra $A_i, A_j, B_i, B_j$: la retta $A_jB_i$ incontra $\ell$ solo in $A_j$ e $m$ solo in $B_i$, e per $A_iB_j$ questi punti sono $A_i$ e $B_j$. Se $A_1 \in h$, allora $h = A_1P_{12} = A_1B_2$. Il punto $P_{23}$ sta su $h$ e su $A_3B_2$, quindi coincide con $B_2$, una contraddizione. Il caso $A_3 \in h$ è lo stesso con $1$ e $3$ scambiati. Se $A_2 \in h$, allora $h = A_2P_{12} = A_2B_1$ e $h = A_2P_{23} = A_2B_3$, ma queste rette sono diverse. Per i $B_i$ si scambiano le lettere $A$ e $B$.

Sia $O = \ell \cap m$. Scegli coordinate in cui $h$ è la retta all'infinito $z = 0$.

- Se $O \notin h$, allora le equazioni di $h$, $\ell$ e $m$ sono forme lineari indipendenti, e possiamo prendere $\ell$ e $m$ come nel criterio. In un $D$ commutativo il criterio dice che $P_{ij}$ è all'infinito esattamente quando $a_ib_i = a_jb_j$. Questo vale per le coppie $12$ e $23$, quindi $a_1b_1 = a_2b_2 = a_3b_3$, e $P_{13}$ è all'infinito.
- Se $O \in h$, allora $\ell$ e $m$ sono parallele in questo caso, e possiamo prendere le equazioni $y = 0$ e $y = 1$. Siano $A_i = (a_i, 0)$ e $B_i = (b_i, 1)$. La retta $A_iB_j$ ha il punto all'infinito $D(b_j - a_i, 1, 0)$. Quindi $P_{ij}$ è all'infinito esattamente quando $b_j - a_i = b_i - a_j$, cioè $a_i + b_i = a_j + b_j$. Di nuovo, le coppie $12$ e $23$ danno la coppia $13$.
:::

::: solution exr:pvar-rational-normal-curve
Un'applicazione proiettiva trasforma una curva normale razionale in una curva normale razionale, poiché una matrice invertibile trasforma una base $F_0, \dots, F_n$ in una base. Siano $p_0, \dots, p_{n + 2}$ i punti. Per la @prop:pvar-frames possiamo supporre
$$ p_i = [e_i] \ (0 \le i \le n) , \qquad p_{n + 1} = [1 : \dots : 1] , \qquad p_{n + 2} = [a_0 : \dots : a_n] . $$
Se $a_i = 0$, allora l'iperpiano $x_i = 0$ contiene $p_{n + 2}$ e gli $n$ punti $p_j$ con $j \le n$, $j \ne i$. Se $a_i = a_j$ con $i \ne j$, allora l'iperpiano $x_i = x_j$ contiene $p_{n + 1}$, $p_{n + 2}$ e $n - 1$ dei punti $p_0, \dots, p_n$. Tutti e due i casi sono impossibili, quindi gli $a_i$ sono non nulli e distinti. Sia $b_i = 1/a_i$.

*Esistenza.* Sia $F_i = \prod_{j \ne i} (t - b_js)$, dove $j$ varia da $0$ a $n$. Questa è una forma di grado $n$. Vale $0$ in $[1 : b_l]$ per $l \ne i$ e non vale $0$ in $[1 : b_i]$. Quindi $F_0, \dots, F_n$ sono indipendenti e, poiché le forme di grado $n$ in $s, t$ hanno dimensione $n + 1$, formano una base. La curva passa per tutti i punti:

- in $[1 : b_i]$ solo $F_i$ non è $0$, e il punto è $p_i$;
- in $[0 : 1]$ tutte le $F_i$ valgono $1$, e il punto è $p_{n + 1}$;
- in $[1 : 0]$ si ha $F_i = \prod_{j \ne i}(-b_j)$, che è una costante moltiplicata per $1/b_i = a_i$, e il punto è $p_{n + 2}$.

*Unicità.* Sia $\gamma$ una curva normale razionale con base $G_0, \dots, G_n$ che passa per i punti, e sia $\tau_i \in \mathbb{P}^1$ un parametro di $p_i$. I $\tau_i$ sono distinti. Un'applicazione proiettiva di $\mathbb{P}^1$ cambia il parametro e lascia invariata la curva, quindi possiamo supporre $\tau_{n + 1} = [0 : 1]$ e $\tau_{n + 2} = [1 : 0]$. Allora $\tau_i = [1 : \beta_i]$ con $\beta_i \ne 0$ per $i \le n$. La forma $G_i$ ha grado $n$ e si annulla negli $n$ punti $\tau_j$ con $j \le n$, $j \ne i$. Quindi $G_i = c_i\prod_{j \ne i}(t - \beta_js)$. In $[0 : 1]$ il punto è $[c_0 : \dots : c_n] = p_{n + 1}$, quindi tutti i $c_i$ sono uguali e possiamo porre $c_i = 1$. In $[1 : 0]$ il punto è $[1/\beta_0 : \dots : 1/\beta_n] = p_{n + 2}$. Quindi esiste un $\lambda \ne 0$ tale che $1/\beta_i = \lambda a_i$, cioè $\beta_i = b_i/\lambda$ per ogni $i$. Ora $G_i(\lambda s, t) = \prod_{j \ne i}(t - b_js) = F_i(s, t)$. Le due curve differiscono solo per un cambio di parametro, quindi sono uguali.
:::

::: solution exr:pvar-conics-f5
Il nucleo di un programma è un ciclo su $\mathbb{P}^5(\mathbb{F}_5)$ attorno a un ciclo su $\mathbb{P}^2(\mathbb{F}_5)$. Tutti e due usano l'@alg:pvar-count.

```go file=examples/G7/projective/projective.go region=by-rank
Count(5, p, func(a []int) int {
    q := Conic(a)
    points := Count(2, p, func(b []int) int { return q.At([3]int(b)) })
    classes[Class{q.Rank(p), points}]++
    return 0
})
```

Il programma trova questi numeri.

| rango | punti | numero di coniche |
|---|---|---|
| $1$ | $6$ | $31$ |
| $2$ | $11$ | $465$ |
| $2$ | $1$ | $310$ |
| $3$ | $6$ | $3100$ |

Il totale è $(5^6 - 1)/4 = 3906$. A mano, una conica di rango $1$ è $\ell^2 = 0$ per una delle $31$ rette. Una conica di rango $2$ che è un prodotto è data da due rette diverse, e ci sono $\binom{31}{2} = 465$ coppie. Le altre coniche di rango $2$ hanno uno dei $31$ punti come vertice. Se il vertice è $[1 : 0 : 0]$, la forma è una forma irriducibile di grado $2$ in $y$ e $z$, a meno di un fattore. Queste corrispondono ai polinomi irriducibili monici di grado $2$ su $\mathbb{F}_5$. Ci sono $25$ polinomi monici di grado $2$, di cui $5 + \binom52 = 15$ sono prodotti, quindi $10$ sono irriducibili. Questo dà $31 \cdot 10 = 310$. Le restanti $3906 - 31 - 465 - 310 = 3100$ coniche hanno rango $3$.
:::

::: solution exr:pvar-homogenize-product
1. Sia $d = \deg f$ ed $e = \deg g$. La parte di grado $d + e$ di $fg$ è il prodotto delle parti di grado massimo di $f$ e $g$. Non è $0$, perché un anello di polinomi su un campo è un dominio. Quindi $\deg(fg) = d + e$, e
$$ (fg)^{\mathrm{h}} = x_0^{d + e}\, f\!\left( \tfrac{x_1}{x_0}, \dots, \tfrac{x_n}{x_0} \right) g\!\left( \tfrac{x_1}{x_0}, \dots, \tfrac{x_n}{x_0} \right) = f^{\mathrm{h}} g^{\mathrm{h}} . $$
2. In Lean i due passaggi sono i lemmi `natDegree_mul`, che richiede $f \ne 0$ e $g \ne 0$, e `Polynomial.homogenize_mul`.

```lean
import Mathlib

open Polynomial

example {k : Type*} [Field k] (f g : k[X]) :
    (f * g).homogenize (f * g).natDegree =
      f.homogenize f.natDegree * g.homogenize g.natDegree := by
  by_cases hf : f = 0
  · simp [hf]
  by_cases hg : g = 0
  · simp [hg]
  rw [natDegree_mul hf hg]
  exact homogenize_mul f g le_rfl le_rfl
```
:::
