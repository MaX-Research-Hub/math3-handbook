---
title: Soluzioni
source: content/G13-schemes/04-fibre-products/solutions.md
source_hash: "91d0970b"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:fpr-opening
1. Modulo $5$ i quadrati sono $0, 1, 4$, e le soluzioni sono $(\pm 1, 0)$ e $(0, \pm 1)$. Le stesse quattro coppie sono le soluzioni modulo $3$. Per il teorema cinese dei resti (@thm:rcrt-crt) una soluzione modulo $15$ è una coppia formata da una soluzione modulo $3$ e una soluzione modulo $5$. Quindi ce ne sono $4 \cdot 4 = 16$.
2. Qui $x$ è dispari e $y$ è pari. Allora $x^2 = 1$ modulo $8$, quindi $y^2 = 0$ e $y \in \{0, 4\}$. Sono $4 \cdot 2 = 8$ soluzioni.
3. Abbiamo $17 \equiv 1$ e $19 \equiv 3$ modulo $4$. Quindi ci sono $16$ e $20$ soluzioni.
4. Un morfismo $\operatorname{Spec}\mathbb{Z} \to C$ è una coppia di interi con $x^2 + y^2 = 1$. Ce ne sono quattro: $(\pm 1, 0)$ e $(0, \pm 1)$. Su $\mathbb{Q}$ ce ne sono infinite, poiché l'@eq:fpr-circle-lines fornisce una soluzione diversa per ogni $t \in \mathbb{Q}$.
:::

::: answer chk:fpr-base
1. Sono gli omomorfismi di $A$-algebre $A[t] \to A[t]$, e ciascuno è determinato dall'immagine $F \in A[t]$ di $t$. Quindi ce n'è uno per ogni polinomio $F$.
2. Ce n'è uno per ogni $c \in \mathbb{C}$, dato da $t \mapsto c$. L'immagine è il nucleo di $\mathbb{R}[t] \to \mathbb{C}$. Per $c$ reale è $(t - c)$. Per $c$ non reale è l'ideale generato dal polinomio $(t - c)(t - \bar c)$, quindi $c$ e $\bar c$ danno lo stesso punto.
3. Un morfismo $T \to X \times_X Y$ è una coppia $(a, b)$ con $a : T \to X$, $b : T \to Y$ e $a = g \circ b$. Quindi $b$ è un morfismo qualsiasi, e determina $a$. Perciò $Y$ ha la proprietà universale.
4. Sì. La composizione del grafico con la seconda proiezione $q$ è $u$.
:::

::: answer chk:fpr-existence
1. Nel caso affine il @thm:aff-adjunction è usato per uno schema $T$ che non è necessariamente affine. Nel Passo 1 i sottoschemi aperti $T_i$ di $T$ non sono necessariamente affini, anche se $T$ lo è. Perciò la proprietà universale di $P_i$ serve per tutti gli schemi.
2. È vuoto. Un punto $z$ del prodotto avrebbe un'immagine in $S_1 \cap S_2 = \varnothing$.
3. Usa $mn$ aperti affini.
4. Il prodotto è ricoperto da $\operatorname{Spec} k[x, t]$ e $\operatorname{Spec} k[x, t^{-1}]$, che si intersecano in $\operatorname{Spec} k[x, t, t^{-1}]$. Una funzione globale è un elemento di $k[x, t] \cap k[x, t^{-1}] = k[x]$.
:::

::: answer chk:fpr-points
1. Sia $\alpha = \sqrt[3]{2}$ e $K = \mathbb{Q}(\alpha)$. L'anello è $K[x]/(x^3 - 2)$ e $x^3 - 2 = (x - \alpha)(x^2 + \alpha x + \alpha^2)$. Il secondo fattore non ha radici in $K \subseteq \mathbb{R}$, poiché le sue radici non sono reali. Quindi ci sono due punti. I loro campi residui hanno grado $3$ e $6$ su $\mathbb{Q}$.
2. Il punto generico di $xy = 1$ sta sopra $(\eta, \eta)$. Quindi i punti sono il punto generico del piano e i punti generici di tutte le curve irriducibili che non sono rette verticali o orizzontali.
3. L'anello è $k[x]/(x^2(x - 1)) = k[x]/(x^2) \times k$. C'è un punto doppio $x = 0$ e un punto semplice $x = 1$, per ogni campo $k$.
4. Entrambi i campi residui sono $\mathbb{C}$ e $\mathbb{C} \otimes_{\mathbb{R}} \mathbb{C} = \mathbb{C} \times \mathbb{C}$. Quindi ci sono due punti, $(x^2 + 1, y - x)$ e $(x^2 + 1, y + x)$.
:::

::: answer chk:fpr-base-change
1. Gli anelli sono $\mathbb{F}_5[x]/(x^2)$, $(\mathbb{Z}/25)[x]/(x^2 - 5)$ e $\mathbb{Q}(\sqrt{5})$. Solo il terzo è ridotto. Nel secondo anello $x^4 = 25 = 0$ e $x \ne 0$.
2. Sono uguali. Rappresentano entrambi i morfismi $T \to X$ su $S$ per un $S'$-schema $T$, e ogni morfismo di questo tipo ha immagine in $X_U$.
3. Un esempio è lo schema $x^2 - 5xy = 25$ in $\mathbb{A}^2$ su $\mathbb{Z}_{(5)}$. Su $\mathbb{Q}$ poni $u = x$ e $v = x - 5y$. Allora l'equazione diventa $uv = 25$ e la fibra generica è $\operatorname{Spec}\mathbb{Q}[u, u^{-1}]$. Modulo $5$ l'equazione è $x^2 = 0$, quindi la fibra speciale non è ridotta.
:::

::: answer chk:fpr-immersions
1. Sono $\operatorname{Spec}\mathbb{Z}/2^a3^b$ con $a, b \ge 1$.
2. È l'immersione aperta di $D(x)$. Non è un'immersione chiusa, perché la sua immagine non è chiusa. L'omomorfismo $k[x] \to k[x, x^{-1}]$ non è nemmeno suriettivo.
3. L'immagine è aperta e chiusa in $X$. Viceversa, ogni sottoinsieme aperto e chiuso dà un $i$ di questo tipo. Per $X = \operatorname{Spec} A$ corrispondono agli idempotenti di $A$.
4. L'anello è $k[x, y]/(y - x^3, y) = k[x]/(x^3)$. C'è un punto, e l'anello ha dimensione $3$ su $k$. La retta $y = 0$ è una tangente in un punto di flesso.
:::

::: answer chk:fpr-reduced
1. Abbiamo $72 = 2^3 \cdot 3^2$. Il nilradicale di $\mathbb{Z}/72$ è $(6)$, quindi $X_{\mathrm{red}} = \operatorname{Spec}\mathbb{Z}/6$. I sottoschemi chiusi sono $\operatorname{Spec}\mathbb{Z}/d$ per i $12$ divisori $d$ di $72$. Per $d = 1$ ottieni lo schema vuoto.
2. È $\operatorname{Spec}$ dell'immagine di $A \to A_f$. Se $A$ è un dominio e $f \ne 0$, quest'applicazione è iniettiva e l'immagine è $\operatorname{Spec} A$. Se $f$ è nilpotente, allora $A_f = 0$ e l'immagine è vuota.
3. Non sempre. $(X_{\mathrm{red}})_K$ è un sottoschema chiuso di $X_K$ con tutti i punti, quindi contiene $(X_K)_{\mathrm{red}}$. Sono uguali esattamente quando $(X_{\mathrm{red}})_K$ è ridotto. Per $k = \mathbb{F}_p(t)$ e $X = \operatorname{Spec} K$ con $K = k(t^{1/p})$ questo è falso.
:::

::: answer chk:fpr-geometric
1. Per $c \ne 0$ il polinomio è $(x - \sqrt{c}\,y)(x + \sqrt{c}\,y)$ su $\overline{\mathbb{Q}}$, con due fattori distinti. Quindi $X_{\overline{\mathbb{Q}}}$ è ridotto ed è l'unione di due rette distinte. Per $c = 0$ si ha $x^2 = 0$, irriducibile e non ridotto. Quindi è geometricamente irriducibile solo per $c = 0$, e geometricamente ridotto esattamente per $c \ne 0$.
2. Sono tre, una per ogni radice complessa di $x^3 - 2$. Lo schema ha un punto.
3. Sì. Un'estensione $L$ di $K$ è un'estensione di $k$, e $(X_K)_L = X_L$.
4. Si usa nel @lem:vdim-separating, per trovare $t_1, \dots, t_r$ tali che $F$ sia separabile su $k(t_1, \dots, t_r)$. Per $F = \mathbb{F}_p(t^{1/p})$ su $k = \mathbb{F}_p(t)$ si ha $r = 0$, e $F$ non è separabile su $k$.
:::

::: answer chk:fpr-computing
1. Modulo $3$ si ha $g = (x^2 + 1)^2$. Per $d = 1$ ottieni $\gcd(g, x^3 - x) = 1$. Per $d = 2$ il polinomio $x^2 + 1$ divide $x^9 - x$, quindi $h = x^2 + 1$. Per $e = 1$: $g = x^2 + 1$ e $h' = x^2 + 1$, quindi $n_{2, 1} = 0$. Per $e = 2$: $g = 1$ e $h' = 1$, quindi $n_{2, 2} = 1$. La fibra è un punto con campo residuo $\mathbb{F}_9$ e molteplicità $2$.
2. Modulo $2$ il polinomio è $-1$ e la fibra è vuota. Modulo $3$ è $2x - 1 = 2(x - 2)$ e la fibra è un punto con campo residuo $\mathbb{F}_3$. L'anello è $\mathbb{Z}[1/2]$.
3. I punti hanno campi residui $\mathbb{F}_5$ e $\mathbb{F}_{25}$. Il campo $\mathbb{F}_{125}$ non contiene $\mathbb{F}_{25}$. Quindi c'è un punto con valori in $\mathbb{F}_{125}$. Con valori in $\mathbb{F}_{25}$ ce ne sono $1 + 2 = 3$, poiché $\mathbb{F}_{25}$ ha due automorfismi.
4. $N(1000) = N(8)N(125) = 16 \cdot 25 \cdot 4 = 1600$.
:::

## Esercizi

::: solution exr:fpr-quadratic-fibres
Sopra $2$ il polinomio è $x^2 + 1 = (x + 1)^2$, e sopra $3$ è $x^2$. Entrambe le fibre sono un punto con molteplicità $2$ e campo residuo $\mathbb{F}_p$. Sopra $5$ l'elemento $3$ non è un quadrato, quindi la fibra è un punto con campo residuo $\mathbb{F}_{25}$. Sopra $11$ si ha $5^2 = 25 = 3$, e la fibra è formata dai due punti $x = \pm 5$. Sopra $13$ si ha $4^2 = 16 = 3$, e la fibra è formata dai due punti $x = \pm 4$. I punti sopra $5$, $11$ e $13$ sono semplici, e quelli sopra $11$ e $13$ hanno campo residuo $\mathbb{F}_p$.
:::

::: solution exr:fpr-characteristics
L'immagine di $\operatorname{Spec}\mathbb{Q}$ in $\operatorname{Spec}\mathbb{Z}$ è il punto generico, e l'immagine di $\operatorname{Spec}\mathbb{F}_p$ è $(p)$. Un punto del prodotto avrebbe entrambe come immagini. In $\mathbb{Q} \otimes_{\mathbb{Z}} \mathbb{F}_p$ si ha $a \otimes b = (a/p) \otimes pb = 0$. Quindi l'anello è $0$ e il suo spettro è vuoto.
:::

::: solution exr:fpr-basic-intersection
Il prodotto è lo spettro di $A_f \otimes_A A_g$. Per le proprietà universali, un omomorfismo da quest'anello a $B$ è un omomorfismo $A \to B$ che manda $f$ e $g$ in elementi invertibili. Questo equivale a mandare $fg$ in un elemento invertibile. Quindi $A_f \otimes_A A_g = A_{fg}$, e il prodotto è $D(fg) = D(f) \cap D(g)$, come nell'@ex:fpr-open-intersection.
:::

::: solution exr:fpr-gaussian-field
Abbiamo $\mathbb{C} \otimes_{\mathbb{Q}} \mathbb{Q}[x]/(x^2 + 1) = \mathbb{C}[x]/((x - i)(x + i)) = \mathbb{C} \times \mathbb{C}$. Ci sono due punti ed entrambi hanno campo residuo $\mathbb{C}$.
:::

::: solution exr:fpr-sum-ideals
1. Per il @lem:fpr-affine il prodotto è lo spettro di $A/I \otimes_A A/J$. Un omomorfismo da questo anello a $B$ è un omomorfismo $A \to B$ che è $0$ su $I$ e su $J$, cioè su $I + J$. Quindi l'anello è $A/(I + J)$.
2. Lo schema $Z \sqcup Z'$ è lo spettro di $A/I \times A/J$, e il nucleo di $A \to A/I \times A/J$ è $I \cap J$. Per la @prop:fpr-image l'immagine è $\operatorname{Spec} A/(I \cap J)$.
3. L'unione di $L_1$ e $L_2$ ha ideale $(x) \cap (y) = (xy)$. La sua intersezione con $D$ ha anello $k[x, y]/(xy, x - y) = k[x]/(x^2)$. Le intersezioni $D \cap L_1$ e $D \cap L_2$ hanno entrambe ideale $(x, y)$. Quindi la loro unione è l'origine con anello $k$. I due sottoschemi hanno lo stesso punto ma sono diversi: $(I_1 \cap I_2) + J$ è più piccolo di $(I_1 + J) \cap (I_2 + J)$.
:::

::: solution exr:fpr-graph
Usiamo punti con valori in uno schema $T$, e l'@eq:fpr-functor.

1. Un punto a valori in $T$ del cambio di base è una coppia $(x, y) \in (X \times_S Y)(T)$ e $y' \in Y(T)$ con $(u \circ x, y) = (y', y')$. Quindi $y = y' = u \circ x$, e il punto è determinato da $x \in X(T)$, che è arbitrario. Quindi $X$ è il cambio di base. La sua proiezione su $X \times_S Y$ è $x \mapsto (x, u \circ x)$, il grafico.
2. Un punto a valori in $T$ di $E$ è una coppia $h \in X(T)$ e $y \in Y(T)$ con $(u \circ h, v \circ h) = (y, y)$. Quindi i morfismi $T \to E$ sono gli $h$ con $u \circ h = v \circ h$.
3. Sia $S = \operatorname{Spec} R$ e $Y = \operatorname{Spec} B$. La diagonale corrisponde al morfismo suriettivo $B \otimes_R B \to B$, $b \otimes b' \mapsto bb'$. Quindi $\Delta_Y$ è un'immersione chiusa, e lo è anche il suo cambio di base $E \to X$ (@prop:fpr-immersions). Per la retta $Y$ con due origini su $k$ prendi $X = \mathbb{A}^1_k$ e siano $u$ e $v$ le due inclusioni. Un punto $x \ne 0$ ha l'intorno aperto $D(t)$, su cui $u = v$. In $x = 0$ le immagini sono diverse. Quindi $E$ è il sottoschema aperto $\mathbb{A}^1_k \setminus \{0\}$, che non è chiuso.
:::

::: solution exr:fpr-pasting
1. La composizione $\operatorname{Spec}\kappa(s') \to S' \to S$ è uguale a $\operatorname{Spec}\kappa(s') \to \operatorname{Spec}\kappa(s) \to S$ (@prop:schm-points). Per incollamento, il cambio di base di $X$ lungo il primo cammino è $(X_{S'})_{s'}$, e lungo il secondo è $X_s \times_{\kappa(s)} \operatorname{Spec}\kappa(s')$.
2. Applica la parte 1 a $S' = Y$. Con $s$ immagine di $y$, la fibra è $X_s \times_{\kappa(s)} \operatorname{Spec}\kappa(y)$.
3. Il morfismo $u \times \mathrm{id}_Y : X \times_S Y \to X' \times_S Y$ è il cambio di base di $u$ lungo la proiezione $X' \times_S Y \to X'$, per incollamento. Allo stesso modo $\mathrm{id}_{X'} \times v$ è un cambio di base di $v$. Ora $u \times v = (\mathrm{id}_{X'} \times v) \circ (u \times \mathrm{id}_Y)$.
:::

::: solution exr:fpr-chart-of-blowup
Sia $\kappa = \kappa(P)$. La fibra è lo spettro di $\kappa[x, y]/(x - a, xy - b) = \kappa[y]/(ay - b)$.

Se $a \ne 0$, si ha un punto con campo residuo $\kappa$, con $y = b/a$. Se $a = 0$ e $b \ne 0$, l'anello è $0$ e la fibra è vuota. Se $a = b = 0$, allora $P$ è l'origine e la fibra è la retta $\mathbb{A}^1_k$.

Quindi l'immagine è $D(x) \cup \{o\}$ con l'origine $o$. Non è chiusa, poiché contiene il punto generico del piano ma non è tutto il piano. Non è aperta: il suo complementare è la retta $x = 0$ privata dell'origine. La chiusura del punto generico di questa retta contiene $o$, quindi il complementare non è chiuso.
:::

::: solution exr:fpr-surjective
1. Sia $X \to S$ suriettiva e sia $s' \in S'$ con immagine $s$. Esiste $x \in X$ sopra $s$. Per la @prop:fpr-points esiste un punto di $X \times_S S'$ sopra la coppia $(x, s')$.
2. Sia $s \in S$. Prendi $s' \in S'$ sopra $s$ e un punto $z$ di $X_{S'}$ sopra $s'$. L'immagine di $z$ in $X$ sta sopra $s$.
3. Prendi $\operatorname{Spec}\mathbb{C} \to \operatorname{Spec}\mathbb{R}$, un'applicazione tra spazi con un solo punto. Il suo cambio di base a $\operatorname{Spec}\mathbb{C}$ è $\operatorname{Spec}(\mathbb{C} \times \mathbb{C}) \to \operatorname{Spec}\mathbb{C}$. L'unica fibra ha due punti.
:::

::: solution exr:fpr-universally-injective
1. Questa è la parte 3 dell'@exr:fpr-surjective.
2. *Da (a) a (b).* Siano $\alpha, \beta : \operatorname{Spec} K \to X$ con la stessa composizione con $f$. Danno due sezioni di $X_K = X \times_S \operatorname{Spec} K \to \operatorname{Spec} K$. Il morfismo è iniettivo, quindi entrambe le sezioni hanno la stessa immagine $z$, e $\kappa(z)$ è un campo in cui $K \to \kappa(z) \to K$ è l'identità. Quindi $\kappa(z) = K$, e ogni sezione è il morfismo canonico $\operatorname{Spec}\kappa(z) \to X_K$. Perciò $\alpha = \beta$.

*Da (b) a (c).* Sia $f(x) = f(x') = s$. Sia $K$ un campo residuo di $\kappa(x) \otimes_{\kappa(s)} \kappa(x')$, che non è $0$. Otteniamo due punti di $X(K)$ con immagini $x$ e $x'$ e la stessa immagine in $S(K)$. Quindi $x = x'$ e $f$ è iniettiva.

Sia $k = \kappa(s)$ e supponi che $a \in \kappa(x)$ non abbia alcuna potenza $a^{q^n}$ in $k$. Affermiamo che $k(a)$ ha due $k$-omomorfismi in un campo che differiscono in $a$. Se $a$ è trascendente su $k$, prendi $a \mapsto T$ e $a \mapsto T + 1$ in $k(T)$. Sia $a$ algebrico con polinomio minimo $m(T) = m_1(T^{q^n})$, dove $n$ è il più grande possibile se $q > 1$, e $m_1 = m$ se $q = 1$. Allora $m_1$ è irriducibile con $m_1' \ne 0$, quindi è separabile. Il suo grado non è $1$, perché $a^{q^n} \notin k$. Quindi $m_1$ ha due radici distinte in $\overline{k}$, e anche $m$ ha due radici distinte. Questo dimostra l'affermazione. Quindi $w = a \otimes 1 - 1 \otimes a$ ha un'immagine non nulla in un omomorfismo da $k(a) \otimes_k k(a)$ a un campo, e $w$ non è nilpotente. L'anello $k(a) \otimes_k k(a)$ è un sottoanello di $\kappa(x) \otimes_k \kappa(x)$. Quindi $w$ non è nilpotente nemmeno lì, e qualche primo di $\kappa(x) \otimes_k \kappa(x)$ non contiene $w$. Il suo campo residuo $K$ fornisce due elementi distinti di $X(K)$ con la stessa immagine in $S(K)$.

*Da (c) a (a).* Sia $S' \to S$ un morfismo e sia $s' \in S'$ con immagine $s$. Se non esiste alcun punto di $X$ sopra $s$, allora la fibra sopra $s'$ è vuota. Altrimenti esiste esattamente un punto $x$ di questo tipo. Per la @prop:fpr-points i punti sopra $s'$ sono i primi di $B = \kappa(x) \otimes_{\kappa(s)} \kappa(s')$. Sia $u = \sum_i a_i \otimes b_i \in B$. Se $q > 1$, allora per $n$ abbastanza grande si ha $u^{q^n} = \sum_i a_i^{q^n} \otimes b_i^{q^n} \in \kappa(s')$. Se $q = 1$, allora $\kappa(x) = \kappa(s)$ e $B = \kappa(s')$. Quindi ogni elemento di $B$ è un'unità o un nilpotente, e $B$ ha esattamente un primo.
:::

::: solution exr:fpr-dvr-ideal
1. Gli aperti di $X$ sono $\varnothing$, $\{\eta\}$ e $X$. Un ricoprimento aperto di $X$ contiene $X$ stesso, e un ricoprimento aperto di $\{\eta\}$ contiene $\{\eta\}$. Quindi ogni prefascio con valore $0$ su $\varnothing$ è un fascio. La restrizione $\mathcal{I}(X) = 0 \to K$ è la restrizione di $\mathcal{O}_X$, e $\mathcal{I}(U)$ è un ideale di $\mathcal{O}_X(U)$ per ogni $U$.
2. La spiga in $x$ è il valore su $X$, il più piccolo intorno di $x$. Quindi $(\mathcal{O}_X/\mathcal{I})_x = R/0 = R$ e $(\mathcal{O}_X/\mathcal{I})_\eta = K/K = 0$. Quindi $Z = \{x\}$, e la restrizione del fascio è l'anello $R$ su un punto. Se fosse uno schema, sarebbe affine, perché un intorno affine di $x$ è tutto $Z$. Quindi sarebbe $\operatorname{Spec} R$. Ma $\operatorname{Spec} R$ ha due punti.
3. Per il @thm:fpr-closed-affine $Z = \operatorname{Spec} R/I$ per un ideale $I$. Il nucleo ha sezioni $I$ su $X$ e $I_K = I \cdot K$ su $\{\eta\}$. Quindi è uno dei fasci con $\mathcal{I}(X) = I$ e $\mathcal{I}(\{\eta\}) = I \cdot K$. Per $I = 0$ si ottiene il fascio nullo. Per $I = (\pi^n)$, $n \ge 0$, il valore su $\{\eta\}$ è $K$.
:::

::: solution exr:fpr-separable
*Separabile implica ridotto.* Per il @thm:sepn-primitive-element $K = k[x]/(f)$ con $f$ irriducibile separabile. Quindi $K \otimes_k \overline{k} = \overline{k}[x]/(f)$, e $f$ è prodotto di fattori lineari distinti. Per il @thm:tnsm-fields l'anello è $\overline{k}^{[K : k]}$.

*Ridotto implica separabile.* Sia $a \in K$ con polinomio minimo $f$ non separabile. Allora $f$ ha una radice multipla $\alpha \in \overline{k}$, quindi $\overline{k}[x]/(f)$ contiene l'elemento nilpotente non nullo $f/(x - \alpha)$. Questo anello è $k(a) \otimes_k \overline{k}$. È un sottoanello di $K \otimes_k \overline{k}$, perché $\overline{k}$ è piatto su $k$. Quindi $K \otimes_k \overline{k}$ non è ridotto.

*I punti.* L'anello $B = K \otimes_k \overline{k}$ ha dimensione finita su $\overline{k}$. Quindi ogni primo è massimale e il suo campo residuo è un'estensione finita di $\overline{k}$, quindi $\overline{k}$. I primi corrispondono agli omomorfismi $\overline{k}$-lineari $B \to \overline{k}$ tramite il nucleo. Questi sono gli omomorfismi $k$-lineari $K \to \overline{k}$. Il loro numero è $[K : k]_s$ per la @def:sepn-separable-degree.

*L'esempio.* Con $u = t^{1/p} \in \overline{k}$ l'anello è $\overline{k}[x]/(x^p - t) = \overline{k}[x]/((x - u)^p)$. Ha un solo punto, di molteplicità $p$.
:::

::: solution exr:fpr-rational-connected
*Passo 1. La proiezione è un'applicazione aperta.* Sia $K$ un'estensione di $k$. La questione è locale su $X$, quindi sia $X = \operatorname{Spec} A$. Mostriamo che l'immagine di $D(u)$ è aperta per ogni $u \in A \otimes_k K$. L'elemento $u$ appartiene a $A \otimes_k K_0$ per un'estensione finitamente generata $K_0$ di $k$. L'insieme $D(u)$ in $X_K$ è la controimmagine di $D(u)$ in $X_{K_0}$, e $X_K \to X_{K_0}$ è suriettiva per la @prop:fpr-points. Quindi entrambi hanno la stessa immagine in $X$, e possiamo supporre che $K = K_0$. Allora $K$ è finita su un campo $E = k(t_1, \dots, t_r)$, e $X_K \to X$ è la composizione $X_K \to X_E \to X$. Basta che entrambe le applicazioni siano aperte.

*Il campo $E$.* Sia $u \in A \otimes_k E$. Moltiplica per un elemento non nullo di $k[t_1, \dots, t_r]$, un'unità di $E$: puoi supporre che $u \in A[t_1, \dots, t_r]$. I punti di $D(u)$ sopra $\mathfrak{p} \in X$ sono i primi di $\kappa(\mathfrak{p}) \otimes_k E$ che non contengono l'immagine $\bar u$ di $u$. Questo anello è un dominio, un anello di frazioni di $\kappa(\mathfrak{p})[t_1, \dots, t_r]$. Esiste un primo di questo tipo esattamente quando $\bar u \ne 0$, cioè quando un coefficiente di $u$ non appartiene a $\mathfrak{p}$. Quindi l'immagine di $D(u)$ è l'unione degli insiemi $D(c)$ al variare dei coefficienti $c$ di $u$.

*L'estensione finita.* Sia $B = A \otimes_k E$ e $u \in B \otimes_E K$. Questo anello è un $B$-modulo libero di rango $n = [K : E]$. Sia $T^n + c_1T^{n - 1} + \dots + c_n$, con $c_i \in B$, il polinomio caratteristico della moltiplicazione per $u$. Sia $\mathfrak{q}$ un primo di $B$. Allora $D(u)$ non ha punti sopra $\mathfrak{q}$ esattamente quando l'immagine $\bar u$ in $\kappa(\mathfrak{q}) \otimes_E K$ è nilpotente. Ciò avviene esattamente quando tutti i $c_i$ sono nulli in $\kappa(\mathfrak{q})$. In un verso, il polinomio caratteristico di una matrice nilpotente su un campo è $T^n$. Nell'altro verso usa il teorema di Cayley-Hamilton. Quindi l'immagine di $D(u)$ è $\bigcup_i D(c_i)$.

*Passo 2. Per un campo algebrico $K$ la proiezione è chiusa.* Ancora, sia $X = \operatorname{Spec} A$. L'anello $A \otimes_k K$ è intero su $A$, poiché è generato dagli elementi $1 \otimes b$, $b \in K$. Per un ideale $J$ di esso con controimmagine $I$ in $A$, l'anello $(A \otimes_k K)/J$ è intero su $A/I$. Per il @thm:intx-lying-over l'immagine di $V(J)$ è $V(I)$.

*Passo 3. Lo schema $X_{\overline{k}}$ è connesso.* Esso è non vuoto. Sia $X_{\overline{k}} = U \cup V$ con $U$ e $V$ aperti non vuoti e disgiunti. Anch'essi sono chiusi. Quindi le loro immagini in $X$ sono aperte, chiuse e non vuote. Poiché $X$ è connesso, entrambe le immagini sono $X$. Quindi $U$ e $V$ contengono entrambe un punto sopra $x_0$. Ma per la @prop:fpr-points i punti sopra $x_0$ sono quelli di $\operatorname{Spec}(k \otimes_k \overline{k})$, un solo punto. Questa è una contraddizione.

*Passo 4. Tutti gli altri campi.* Sia $K$ un'estensione di $k$. Come nella dimostrazione della @prop:fpr-geometric-test esiste un campo $L$ che contiene $\overline{k}$ e $K$, e $X_L \to X_K$ è suriettiva. L'immagine di uno spazio connesso è connessa. Quindi basta che $X_L = (X_{\overline{k}})_L$ sia connesso. Sia $Y = X_{\overline{k}}$ e sia $Y_L = U \cup V$ con aperti disgiunti. I punti di $Y_L$ sopra $y \in Y$ sono quelli di $\operatorname{Spec}(\kappa(y) \otimes_{\overline{k}} L)$. Per il @lem:fpr-domain questo anello è un dominio, quindi l'insieme di questi punti è irriducibile. Quindi è contenuto in $U$ oppure in $V$. Così le immagini di $U$ e $V$ in $Y$ sono disgiunte. Sono aperte per il Passo 1, che vale su ogni campo, e ricoprono $Y$. Poiché $Y$ è connesso, una delle immagini è vuota. Quindi $U$ o $V$ è vuoto. Questo passo non ha usato $x_0$. Mostra che uno schema $X$ con $X_{\overline{k}}$ connesso è geometricamente connesso.
:::

::: solution exr:fpr-circle-line
1. Sia $\mathbb{P}^1_{\mathbb{Q}}$ con i pezzi $\operatorname{Spec}\mathbb{Q}[t]$ e $\operatorname{Spec}\mathbb{Q}[w]$ con $w = t^{-1}$. Il punto $P = (t^2 + 1)$ del primo pezzo ha campo residuo $\mathbb{Q}(i)$. Nel secondo pezzo è $(w^2 + 1)$. Quindi è un punto chiuso di $\mathbb{P}^1_{\mathbb{Q}}$ e $U = \mathbb{P}^1_{\mathbb{Q}} \setminus \{P\}$ ha i pezzi $D(1 + t^2)$ e $D(1 + w^2)$. Le coppie di funzioni
   $$ \Big( \frac{1 - t^2}{1 + t^2}, \frac{2t}{1 + t^2} \Big) , \qquad \Big( \frac{w^2 - 1}{w^2 + 1}, \frac{2w}{w^2 + 1} \Big) $$
   soddisfano l'equazione di $C$ e coincidono per $w = t^{-1}$. Quindi definiscono un morfismo $\psi : U \to C$.

Gli aperti $C_{1 + x}$ e $C_{1 - x}$ ricoprono $C$, perché $(1 + x) + (1 - x) = 2$ è un'unità. Sul primo pezzo $1 + x = 2/(1 + t^2)$ è un'unità. Sul secondo pezzo $1 + x = 2w^2/(1 + w^2)$ è invertibile esattamente dove $w \ne 0$. Quindi $\psi^{-1}(C_{1 + x}) = D(1 + t^2)$. La restrizione $D(1 + t^2) \to C_{1 + x}$ ha come inversa $t = y/(1 + x)$. Infatti su $C_{1 + x}$ si ha $1 + t^2 = ((1 + x)^2 + y^2)/(1 + x)^2 = 2/(1 + x)$, un'unità. Allora $1 - t^2 = 2x/(1 + x)$, e le due formule restituiscono $x$ e $y$. Nella direzione opposta $y/(1 + x) = t$. Per la simmetria $x \mapsto -x$, $t \mapsto w$, la restrizione $D(1 + w^2) \to C_{1 - x}$ è un isomorfismo con inversa $w = y/(1 - x)$. Quindi $\psi$ è un isomorfismo.
2. Sia $A$ l'anello di $C$ e $F = \mathbb{Q}(i)$. Con $u = x + iy$ e $x - iy = u^{-1}$ si ha $A \otimes_{\mathbb{Q}} F = F[u, u^{-1}]$. Quindi $C_F$ è il sottoschema aperto $\mathbb{A}^1_F \setminus \{0\}$ della retta.

Le unità di $F[u, u^{-1}]$ sono gli elementi $cu^n$ con $c \in F^\times$ e $n \in \mathbb{Z}$. La coniugazione di $F$ agisce su $A \otimes_{\mathbb{Q}} F$, fissa gli elementi di $A$ e manda $u$ in $u^{-1}$. Quindi un'unità $cu^n$ di $A$ soddisfa $cu^n = \bar c u^{-n}$, e quindi $n = 0$, $c \in \mathbb{Q}$. Perciò $A^\times = \mathbb{Q}^\times$. Un sottoschema aperto non vuoto di $\mathbb{A}^1_{\mathbb{Q}}$ che non è la retta intera è $D(F_1)$ per un polinomio $F_1$ di grado positivo, e su questo aperto $F_1$ è un'unità con $F_1 \notin \mathbb{Q}$. Quindi $C$ non vi è isomorfo. Se $C$ è isomorfo a $\mathbb{A}^1_{\mathbb{Q}}$ come schema, allora $A \cong \mathbb{Q}[t]$, e questo è un isomorfismo di $\mathbb{Q}$-algebre. Quindi $F[u, u^{-1}] \cong F[t]$. Questo è falso, poiché le unità di $F[t]$ sono gli elementi di $F^\times$.
:::

::: solution exr:fpr-thickenings
Un sottoschema chiuso di $\mathbb{A}^1_k$ è determinato da un ideale $I$ di $k[x]$. Il morfismo $g$ si fattorizza attraverso di esso esattamente quando $I$ va in $0$ in ogni $k[x]/(x^n)$. Quindi $I \subseteq \bigcap_n (x^n) = 0$, e il sottoschema chiuso è $\mathbb{A}^1_k$. Tutti i punti di $T$ vanno nel punto $0$, che è chiuso. Quindi la chiusura di $g(T)$ è $\{0\}$.

Lo schema $T$ è unione di infiniti aperti non vuoti e disgiunti, quindi $g$ non è quasicompatto. I nuclei non sono compatibili con gli insiemi più piccoli. Per $U = \mathbb{A}^1_k$ si ha $I_U = 0$. Per $U_x = D(x)$ la controimmagine è vuota e $I_{U_x} = k[x, x^{-1}]$. Il passo che non funziona è «$f'^ma' = 0$ per un certo $m$»: per $f = x$ e $a = 1$ nessuna potenza di $x$ è $0$ su $T$.
:::

::: solution exr:fpr-field-dimension
*Campi puramente trascendenti.* Siano $M$ e $N$ basi di trascendenza di $K$ e $L$ su $k$, con $m$ e $n$ elementi. Sia $K' = k(M)$ e $L' = k(N)$. Allora $K \otimes_k L$ è generato da elementi algebrici su $K'$ e $L'$, quindi è intero su $K' \otimes_k L'$. L'omomorfismo $K' \otimes_k L' \to K \otimes_k L$ è iniettivo, poiché possiamo passare da $K'$ a $K$ e da $L'$ a $L$ sul campo $k$. Per il @cor:intx-dimension entrambi gli anelli hanno la stessa dimensione. Quindi possiamo supporre $K = k(M)$ e $L = k(N)$. Allora $K \otimes_k L$ è l'anello delle frazioni dell'anello dei polinomi $k[M, N]$ con denominatori $g h$, dove $0 \ne g \in k[M]$ e $0 \ne h \in k[N]$.

*Stima dall'alto.* L'anello è un anello di frazioni di $L[M]$. Se $m$ è finito, allora $\dim L[M] = m$ (@thm:kpit-polynomial), e un anello di frazioni ha al più questa dimensione. Quindi $\dim(K \otimes_k L) \le m$. Allo stesso modo è al più $n$.

*Stima dal basso.* Sia $r$ un numero finito con $r \le m$ e $r \le n$. Prendi elementi distinti $s_1, \dots, s_r \in M$ e $t_1, \dots, t_r \in N$. Per $0 \le i \le r$ sia $\mathfrak{p}_i = (s_1 - t_1, \dots, s_i - t_i) \subseteq k[M, N]$. Il quoziente per $\mathfrak{p}_i$ è l'anello dei polinomi nelle variabili $M$ e $N \setminus \{t_1, \dots, t_i\}$. Quindi $\mathfrak{p}_i$ è primo. Gli elementi di $M$ vanno in variabili distinte, e lo stesso vale per gli elementi di $N$. Perciò $k[M]$ e $k[N]$ vanno iniettivamente nel quoziente, che è un dominio, e $\mathfrak{p}_i$ non contiene alcun prodotto $gh$ di elementi non nulli. Così $\mathfrak{p}_0 \subsetneq \dots \subsetneq \mathfrak{p}_r$ dà una catena di primi in $K \otimes_k L$. Le inclusioni sono strette, poiché $s_{i + 1} - t_{i + 1} \notin \mathfrak{p}_i$. Quindi la dimensione è almeno $r$.

Le due stime danno $\min(m, n)$. Per $K = k(x)$ e $L = k(y)$ la dimensione è $1$. La catena $(0) \subset (x - y)$ è formata dai punti generici del piano e della diagonale, entrambi sopra $(\eta, \eta)$. Il piano ha dimensione $2$, ma i suoi punti chiusi non stanno sopra questa coppia.
:::

::: solution exr:fpr-frequencies
Esistono $167$ primi di questo tipo. Il test `TestFrequencies` trova $25$ primi con tre punti, $87$ con un punto di grado $1$ e uno di grado $2$, e $55$ con un punto di grado $3$. Le frequenze sono circa $0.150$, $0.521$ e $0.329$. In $S_3$ ci sono $1$ identità, $3$ trasposizioni e $2$ cicli di lunghezza $3$. Le frazioni sono $1/6$, $1/2$ e $1/3$. Un teorema di Chebotarev afferma che le frequenze tendono a queste frazioni. I più piccoli primi con tre punti sono $59$, $101$, $167$ e $173$.
:::

::: solution exr:fpr-lean
Il funtore `Spec` trasforma il pushout di anelli in un pullback di schemi.

```lean
import Mathlib.AlgebraicGeometry.Pullbacks

open CategoryTheory AlgebraicGeometry TensorProduct

universe u

example (R A B : Type u) [CommRing R] [CommRing A] [CommRing B]
    [Algebra R A] [Algebra R B] :
    IsPullback
      (Spec.map (CommRingCat.ofHom
        (Algebra.TensorProduct.includeLeftRingHom : A →+* A ⊗[R] B)))
      (Spec.map (CommRingCat.ofHom
        (Algebra.TensorProduct.includeRight : B →ₐ[R] A ⊗[R] B).toRingHom))
      (Spec.map (CommRingCat.ofHom (algebraMap R A)))
      (Spec.map (CommRingCat.ofHom (algebraMap R B))) :=
  isPullback_SpecMap_of_isPushout _ _ _ _ (CommRingCat.isPushout_tensorProduct R A B)
```
:::
