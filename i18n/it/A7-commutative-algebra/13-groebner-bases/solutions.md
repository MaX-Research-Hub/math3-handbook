---
title: Soluzioni
source: content/A7-commutative-algebra/13-groebner-bases/solutions.md
source_hash: "7f638779"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:grob-opening
1. $(x + 1)(y^2 - 1) = xy^2 + y^2 - x - 1$ e $x(xy - 1) = x^2y - x$. La somma di questi due con $2x + 1$ è $x^2y + xy^2 + y^2$.
2. Sottraiamo $xy(x - y)$, il che lascia $2xy^2 + y^2$. Sottraiamo $2y^2(x - y)$, il che lascia $2y^3 + y^2$. Sottraiamo $2y(y^2 - 1)$ e poi $1 \cdot (y^2 - 1)$, il che lascia $2y + 1$.
3. No. Entrambi i generatori sono $0$ in $(1, 1)$, quindi in quel punto ogni elemento dell'ideale vale $0$, ma $2x + 1$ vale $3$.
:::

::: answer chk:grob-orders
1. Lex: $x^3, xyz, xz^2, y^4, y^2z$. Grlex: $y^4, x^3, xyz, xz^2, y^2z$. Grevlex: $y^4, x^3, xyz, y^2z, xz^2$.
2. Lex: $7x^3$. Grlex: $3x^2z^2$. Grevlex: $-5xy^3$.
3. Non vale la proprietà 2, poiché $1$ è il monomio più grande. La proprietà 1 vale. L'ordine non è un buon ordine, perché $1 > x > x^2 > \cdots$.
:::

::: answer chk:grob-division
1. Il risultato è lo stesso dell'@eq:grob-division-run. Il termine $x^3$ non è divisibile per $xy$, quindi il primo passo usa $x^2 - y$. Il passo successivo usa $xy - 1$ con il fattore $3$, e $y$ e $3$ passano al resto.
2. Con $x - y$ per primo: $x^2 \to xy \to y^2$, quindi il resto è $y^2$. Con $x - z$ per primo: $x^2 \to xz \to z^2$, quindi il resto è $z^2$.
3. Per $s = 0$ non ci sono divisori e $r = f$. Se $f_i$ è una costante non nulla, allora $\mathrm{LM}(f_i) = 1$ divide ogni monomio, quindi $r = 0$.
:::

::: answer chk:grob-bases
1. No. L'ideale contiene $(x - z) - (x - y) = y - z$, e il suo monomio direttore $y$ non è un multiplo di $x$.
2. Sì. È un insieme finito di elementi non nulli di $I$. I suoi monomi direttori appartengono a $\operatorname{in}(I)$, e quelli di $G$ lo generano già.
3. Sì. La divisione trasforma $x^3y^2$ in $y^4$ e poi in $y^2$. Quindi il resto di $x^3y^2 - y^2$ è $0$.
:::

::: answer chk:grob-buchberger
1. $L = x^2y^2$, e $S(f, g) = \frac{y}{2} f - \frac{x}{3} g = -\frac{x}{3} - \frac{yz}{2}$.
2. Per $(2, 4)$: $S = z(x^3 - z) - x^2(xz - y^2) = x^2y^2 - z^2$. Sottraendo $y^2(x^2 - y)$ si ottiene $y^3 - z^2$, e nessun monomio direttore di $g_1, \dots, g_4$ divide $y^3$ o $z^2$. Per $(3, 4)$: $S = z(xy - z) - y(xz - y^2) = y^3 - z^2 = g_5$, quindi il resto è $0$.
3. $S = (x + 2y) - (x + y) = y$, e la base ridotta è $\{x, y\}$. Per i polinomi di grado $1$ un S-polinomio con $\mathrm{LM}(f) = \mathrm{LM}(g)$ è un'operazione elementare per righe, e la base ridotta è la forma a scala ridotta per righe.
:::

::: answer chk:grob-elimination
1. La base ridotta lessicografica è $\{x - y, y^2 - 1\}$, come suggerisce la @sec:grob-opening e dimostra l'@exr:grob-reduced-example. Quindi $I_1 = (y^2 - 1)$. Gli zeri sono $(1, 1)$ e $(-1, -1)$, che coincidono in caratteristica $2$.
2. A mano, $t = x - 1$ e $y = (x - 1)^2$. In ordine lessicografico con $t > x > y$, la base ridotta di $(x - t - 1, y - t^2)$ è $\{t - x + 1,\ x^2 - 2x - y + 1\}$. Quindi l'ideale di eliminazione è generato da $x^2 - 2x - y + 1$.
3. $\{x^2 - y\}$ è una base di Gröbner in ordine lessicografico, quindi $I_1 = (0)$ e il suo insieme degli zeri è tutto l'asse. La proiezione è formata dai punti con $y \ge 0$, poiché $y = x^2$.
:::

::: answer chk:grob-hilbert
1. I monomi standard sono $1$ e $y$, quindi la dimensione è $2$.
2. $\operatorname{in}((f)) = (m)$ con $m = \mathrm{LM}(f)$ di grado $e$. In grado $d$ ci sono $d + 1$ monomi, e $d - e + 1$ di essi sono multipli di $m$ se $d \ge e$. Quindi $H_{P/(f)}(d) = d + 1$ per $d < e$, e $H_{P/(f)}(d) = e$ per $d \ge e$.
3. $S(f, g) = w(xz - y^2) - z(xw - yz) = yz^2 - y^2w = -y(yw - z^2)$. In ordine lessicografico $y^2w > yz^2$. Quindi questa è una rappresentazione standard mediante $f$, $g$ e $yw - z^2$.
:::

::: answer chk:grob-decide
1. Sì. La base ridotta di $(x^2, y^3, 1 - t(x + y))$ in $k[t, x, y]$ è $\{1\}$. A mano, ogni termine $x^iy^{4 - i}$ di $(x + y)^4$ ha $i \ge 2$ oppure $4 - i \ge 3$, quindi $(x + y)^4 \in (x^2, y^3)$.
2. No, in $\mathbb{R}^2$ non ce n'è nessuno, poiché $x^2 + 1 > 0$. Ma la base non è $\{1\}$, perché ci sono zeri comuni in $\mathbb{C}^2$, vale a dire $x = \pm i$, $y = \pm 1$. La base ridotta in ordine lessicografico è $\{x^2 + 1, y^2 - 1\}$.
3. Sia $U = (tx, (1 - t)y)$. L'S-polinomio di $tx$ e $ty - y$ è $y \cdot tx - x(ty - y) = xy$. La base ridotta in ordine lessicografico con $t > x > y$ è $\{tx, ty - y, xy\}$, quindi $(x) \cap (y) = (xy)$.
:::

## Esercizi

::: solution exr:grob-order-quadrics
Lex e grlex: $x^2, xy, xz, y^2, yz, z^2$. I gradi sono uguali, quindi grlex usa lex e i due elenchi coincidono. Grevlex: $x^2, xy, y^2, xz, yz, z^2$. Qui si confronta prima la potenza di $z$ e vince quella più piccola. Così $xz$ e $y^2$ si scambiano di posto.
:::

::: solution exr:grob-two-remainders
Con $xy - 1$ per primo, ciò che resta diventa via via
$$ x^2y + xy^2 + y^2 \ \to\ xy^2 + y^2 + x \ \to\ y^2 + x + y \ \to\ x + y + 1 . $$
I multipli sono $x(xy - 1)$, $y(xy - 1)$ e $y^2 - 1$, e poi non si può più dividere nulla. Con $y^2 - 1$ per primo, $x^2y$ è ancora multiplo solo di $xy$, e
$$ x^2y + xy^2 + y^2 \ \to\ xy^2 + y^2 + x \ \to\ y^2 + 2x \ \to\ 2x + 1 , $$
con i multipli $x(xy - 1)$, $x(y^2 - 1)$ e $y^2 - 1$.

Per $x^2y^2$, con $xy - 1$ per primo si ottiene $x^2y^2 \to xy \to 1$. Con $y^2 - 1$ per primo si ottiene $x^2y^2 \to x^2$, e $x^2$ è il resto. Entrambi i resti differiscono da $x^2y^2$ per un elemento dell'ideale. Quindi $x^2 - 1 \in (xy - 1, y^2 - 1)$.
:::

::: solution exr:grob-leading
In lex e in grlex con $x > y > z$ i termini direttori sono $-x^2$ e $-x^3$, che generano $(x^2)$. Non generano $\operatorname{in}(I)$. Infatti $x(y - x^2) - (z - x^3) = xy - z$ appartiene a $I$ e in entrambi gli ordini il suo monomio direttore è $xy$, che non sta in $(x^2)$.

In lex con $z > y > x$ i termini direttori sono $y$ e $z$, e generano $\operatorname{in}(I)$. Altrimenti un certo elemento non nullo $f \in I$ avrebbe un monomio direttore privo di $y$ e $z$. Si tratterebbe di una potenza di $x$, quindi tutti i monomi più piccoli sarebbero potenze di $x$ e $f \in k[x]$. Sostituiamo $y = x^2$ e $z = x^3$. Ogni elemento di $I$ diventa $0$, ma $f$ non cambia. Dunque $f = 0$, una contraddizione.
:::

::: solution exr:grob-well-ordered
1. Se $1 > m$ per un monomio $m$, allora la moltiplicazione per $m^i$ dà $m^i > m^{i + 1}$ per ogni $i \ge 0$. Quindi $1 > m > m^2 > \cdots$ e l'insieme delle potenze di $m$ non ha elemento minimo. Questo dimostra un'implicazione. L'altra è la @prop:grob-well-ordered. Ecco una seconda dimostrazione. Supponiamo che $m_1 > m_2 > \cdots$ sia una successione infinita. Gli ideali $(m_1, \dots, m_i)$ formano una catena crescente, quindi per un certo $i$ il monomio $m_{i + 1}$ appartiene a $(m_1, \dots, m_i)$. Quindi è un multiplo di un certo $m_j$ con $j \le i$, e $m_{i + 1} \ge m_j$, una contraddizione. Un insieme non vuoto senza elemento minimo conterrebbe una tale successione.
2. Se $a + b\sqrt{2} = c + d\sqrt{2}$, allora $(b - d)\sqrt{2}$ è un intero, quindi $b = d$ e $a = c$. Quindi l'ordine è totale, perché lo è quello dei numeri reali. Moltiplicando per $x^uy^v$ si aggiunge $u + v\sqrt{2}$ a entrambi i numeri, e questo dà la proprietà 1. La proprietà 2 vale perché $a + b\sqrt{2} \ge 0$. Poiché $1 < \sqrt{2} < 2$, si ha $x < y < x^2$.
:::

::: solution exr:grob-unique-remainder
1. Per $f \in P$ con resto $r$ si ha $f = (f - r) + r \in I + W$. Un elemento di $I \cap W$ è $0$, per il punto 1 della @prop:grob-macaulay. Quindi $P = I \oplus W$, il resto è la componente in $W$ e una proiezione è lineare. Siano $r$ e $r'$ i resti di $f$ e $g$. Allora $fg - rr' = f(g - r') + r'(f - r)$ appartiene a $I$. Per il @cor:grob-membership, $fg$ e $rr'$ hanno lo stesso resto.
2. Sia $f \in I$ non nullo. Se nessun $\mathrm{LM}(g)$ con $g \in G$ divide $\mathrm{LM}(f)$, allora il primo passo della divisione sposta $\mathrm{LT}(f)$ nel resto, per ogni ordine di $G$. Tutti i termini successivi sono più piccoli, quindi resta lì e il resto non è $0$. Ciò contraddice l'ipotesi. Quindi $\mathrm{LM}(f)$ è un multiplo di un certo $\mathrm{LM}(g)$ e i monomi direttori di $G$ generano $\operatorname{in}(I)$.
:::

::: solution exr:grob-s-pair
Il minimo comune multiplo è $xy^2$, e $S = y(xy - 1) - x(y^2 - 1) = x - y$. Né $x$ né $y$ sono divisibili per $xy$ o per $y^2$, quindi il resto è $x - y \ne 0$. Per il @thm:grob-criterion l'insieme non è una base di Gröbner. Direttamente, $x - y$ appartiene all'ideale e il suo monomio direttore $x$ non sta in $(xy, y^2)$.

Per $xy - a$ e $y^2 - b$ si ottiene $S = -ay + bx$, che coincide con il suo resto. È $0$ esattamente quando $a = b = 0$. Quindi solo $\{xy, y^2\}$ è una base di Gröbner.
:::

::: solution exr:grob-reduced-example
Dall'esercizio precedente si ha $x - y \in I$. Inoltre $xy - 1 = y(x - y) + (y^2 - 1)$, quindi $I = (x - y, y^2 - 1)$. L'S-polinomio di questi due elementi è
$$ y^2(x - y) - x(y^2 - 1) = x - y^3 = (x - y) - y(y^2 - 1) , $$
una rappresentazione standard, poiché $x > y^3$ nell'ordine lessicografico. Quindi i due elementi formano una base di Gröbner. Entrambi i coefficienti direttori sono $1$. Nessun termine di $x - y$ è multiplo di $y^2$, e nessun termine di $y^2 - 1$ è multiplo di $x$. Quindi la base è ridotta.

I monomi standard sono $1$ e $y$, quindi la dimensione è $2$. Sostituiamo $x$ con $y$ e $y^2$ con $1$. Allora $x^2y + xy^2 + y^2 \to 2y^3 + y^2 \to 2y + 1$, e anche $x + y + 1$ e $2x + 1$ danno $2y + 1$. I due resti dell'apertura del capitolo sono diversi, ma modulo $I$ sono lo stesso elemento.
:::

::: solution exr:grob-node
Con coefficiente direttore $1$ i generatori sono $g_1 = t^2 - x - 1$ e $t^3 - t - y$. Sottraiamo $t g_1$ dal secondo per ottenere $tx - y$, poiché $t^3 - t - y - t^3 + tx + t = tx - y$. Quindi $I = (g_1, g_2)$ con $g_2 = tx - y$. Allora
$$ S(g_1, g_2) = x(t^2 - x - 1) - t(tx - y) = ty - x^2 - x , $$
che è nuovo: chiamiamolo $g_3$. Poi
$$ S(g_2, g_3) = y(tx - y) - x(ty - x^2 - x) = x^3 + x^2 - y^2 , $$
che è nuovo: chiamiamolo $g_4$. Le altre coppie hanno rappresentazioni standard:

- $S(g_1, g_3) = y g_1 - t g_3 = tx^2 + tx - xy - y = (x + 1) g_2$;
- $S(g_1, g_4) = x^3 g_1 - t^2 g_4 = (y^2 - x^2) g_1 - (x + 1) g_4$, con monomio direttore $t^2x^2$;
- $S(g_2, g_4) = x^2 g_2 - t g_4 = -tx^2 + ty^2 - x^2y = -x g_2 + y g_3$;
- $S(g_3, g_4) = x^3 g_3 - ty g_4 = (y^2 - x^2) g_3 - (x^2 + x) g_4$.

Quindi la base ridotta è $\{t^2 - x - 1,\ tx - y,\ ty - x^2 - x,\ x^3 + x^2 - y^2\}$. Per il @thm:grob-elimination, $I \cap k[x, y] = (x^3 + x^2 - y^2)$. Il nodo è $(0, 0)$, dove $t^2 = 1$ e $t^3 = t$. Quindi si ottiene per $t = 1$ e per $t = -1$, che sono distinti se $2 \ne 0$.
:::

::: solution exr:grob-quotient
Poiché $P$ è un dominio, $g \in (f)$ determina $g/f \in P$. Se $h \in (I : f)$, allora $hf \in I \cap (f)$ e $h = (hf)/f$. Viceversa, se $g \in I \cap (f)$, allora $(g/f) f = g \in I$, quindi $g/f \in (I : f)$. Se $g = \sum_i a_i h_i$, allora $g/f = \sum_i a_i (h_i/f)$, il che dimostra l'enunciato sui generatori.

Per $I = (x^2, xy)$ si ha $I \subseteq (x)$, quindi $I \cap (x) = I$ e $(I : x) = (x, y)$. Un monomio appartiene a $I \cap (y)$ esattamente quando è un multiplo di $y$ e di $x^2$ oppure di $xy$, cioè un multiplo di $xy$. Quindi $I \cap (y) = (xy)$ e $(I : y) = (x)$.
:::

::: solution exr:grob-division
Sia $\Delta_i$ l'insieme dei monomi che $\mathrm{LM}(f_i)$ divide e che nessun $\mathrm{LM}(f_j)$ con $j < i$ divide, e sia $\Delta_0$ l'insieme dei monomi che nessun $\mathrm{LM}(f_i)$ divide. Gli insiemi $\Delta_0, \dots, \Delta_s$ sono disgiunti e contengono tutti i monomi. Le condizioni dicono che i monomi di $r$ appartengono a $\Delta_0$, e che $m\,\mathrm{LM}(f_i) \in \Delta_i$ per ogni monomio $m$ di $q_i$.

*Esistenza.* L'algoritmo usa il primo $i$ per cui $\mathrm{LM}(f_i)$ divide $\mathrm{LM}(p)$. Quindi $\mathrm{LM}(p) = \mathrm{LM}(t f_i) \in \Delta_i$ per ogni termine $t$ che entra in $q_i$.

*Unicità.* Le condizioni valgono per le differenze e per i multipli per costanti, perché riguardano solo quali monomi compaiono. Dunque basta mostrare che da $\sum_i q_i f_i + r = 0$ segue $q_1 = \dots = q_s = r = 0$. Il monomio direttore di un $q_i f_i$ non nullo è $\mathrm{LM}(q_i)\,\mathrm{LM}(f_i) \in \Delta_i$, e quello di un $r$ non nullo appartiene a $\Delta_0$. Quindi questi monomi direttori sono tutti distinti. Se alcuni addendi non sono nulli, il più grande di questi monomi non si annulla con nessun altro, una contraddizione.

*Linearità.* Siano $q_i, q_i'$ i quozienti e $r, r'$ i resti di $f$ e $g$, e sia $a \in k$. Allora $q_i + a q_i'$ e $r + a r'$ soddisfano le condizioni per $f + ag$. Per l'unicità sono i suoi quozienti e il suo resto.
:::

::: solution exr:grob-criterion
1. Una rappresentazione standard di $S(g_i, g_j)$ ha tutti i $\mathrm{LM}(a_l g_l) \le \mathrm{LM}(S(g_i, g_j)) < L_{ij}$. Se $S(g_i, g_j) = 0$, tutti gli $a_l$ sono $0$. Quindi la coppia è buona. Nella dimostrazione che (3) implica (1) nel @thm:grob-criterion la rappresentazione standard si usa una sola volta, per limitare $v_j a_{jl} g_l$. Qui $e$ è l'ultimo indice in $J$, e $v_j L_{je} = x^\delta$ per il punto 2 del @lem:grob-cancellation. Se la coppia $(j, e)$ è buona, allora $\mathrm{LM}(v_j a_{jl} g_l) < v_j L_{je} = x^\delta$. Questo è tutto ciò di cui la dimostrazione ha bisogno.
2. Poiché $\mathrm{LM}(g_i)$ e $\mathrm{LM}(g_l)$ dividono $L_{ij}$, anche $L_{il}$ lo divide, e nello stesso modo $L_{lj}$ divide $L_{ij}$. Per l'@eq:grob-s-polynomial i termini con $g_l$ si annullano in
$$ \frac{L_{ij}}{L_{il}}\, S(g_i, g_l) + \frac{L_{ij}}{L_{lj}}\, S(g_l, g_j) = S(g_i, g_j) . $$
Inseriamo le due espressioni per le coppie buone. Ogni prodotto è allora minore di $(L_{ij}/L_{il}) L_{il} = L_{ij}$ oppure $(L_{ij}/L_{lj}) L_{lj} = L_{ij}$. Quindi $(i, j)$ è buona. Una coppia e quella scambiata sono buone insieme, poiché $S(g_j, g_i) = -S(g_i, g_j)$.

I monomi direttori sono $x^2, x^3, xy, xz, y^3$. Basta controllare le cinque coppie $(1, 2)$, $(1, 3)$, $(1, 4)$, $(3, 4)$ e $(3, 5)$. Le altre si ricavano in questo ordine. Poiché $x^2$ divide $x^3y$ e $x^3z$, le coppie $(2, 3)$ e $(2, 4)$ seguono da $(1, 2)$ con $(1, 3)$ e $(1, 4)$. Poiché $xy$ divide $x^2y^3$ e $xy^3z$, la coppia $(1, 5)$ segue da $(1, 3)$ e $(3, 5)$, e $(4, 5)$ da $(3, 4)$ e $(3, 5)$. Poiché $x^2$ divide $x^3y^3$, la coppia $(2, 5)$ segue da $(1, 2)$ e $(1, 5)$.

L'ordine conta. Una coppia si può omettere solo grazie a coppie che sappiamo già buone. Per $x,\ x - y,\ x - z$ in ordine lessicografico ogni coppia si ricaverebbe dalle altre due. Ma $S(x, x - y) = y$ non è divisibile per $x$, quindi l'insieme non è una base di Gröbner.
:::

::: solution exr:grob-reduced
1. Rimuovere $g$ non cambia l'ideale generato dai monomi direttori, quindi l'insieme resta una base di Gröbner. Alla fine nessun monomio direttore divide un altro. Ora sia $r$ il resto di $g$ nella divisione per gli altri. Il primo passo sposta $\mathrm{LT}(g)$ nel resto, poiché nessun altro monomio direttore lo divide. Dunque $\mathrm{LT}(r) = \mathrm{LT}(g)$. Inoltre $r \in I$, quindi il nuovo insieme è ancora una base di Gröbner, con gli stessi monomi direttori. Nessun termine di $r$ è divisibile per il monomio direttore di un altro elemento. Questo resta valido nei passi successivi, perché i monomi direttori non cambiano. Dopo un giro completo, e dopo la divisione per i coefficienti direttori, la base è ridotta. Per il @thm:grob-reduced è la base ridotta.
2. Sono uguali. Intanto, $xy - z = x(y - x^2) - (z - x^3)$ appartiene al primo ideale, e anche $x^2 - y$. Viceversa, $x^3 - z = x(x^2 - y) + (xy - z)$ appartiene al secondo. Si potrebbero anche confrontare le basi ridotte, che sono entrambe l'@eq:grob-cubic-lex.
3. Sia $G$ la base di Gröbner ridotta di $I$. Genera $IK$ su $K[x_1, \dots, x_n]$. Gli S-polinomi e le divisioni sono gli stessi calcoli in $P$ e in $K[x_1, \dots, x_n]$, quindi tutti i resti sono $0$. Per il @thm:grob-criterion, $G$ è una base di Gröbner di $IK$, e nella @def:grob-reduced il campo non compare. Dunque è quella ridotta. Sia $f \in IK \cap P$. Il suo resto nella divisione per $G$ è $0$, e la divisione avviene in $P$. Dunque $f \in I$. L'altra inclusione vale perché $I \subseteq IK$.
:::

::: solution exr:grob-elimination
1. Se $\mathrm{LM}(g)$ contiene solo $x_{l + 1}, \dots, x_n$, allora lo contengono anche tutti i monomi minori, per la proprietà di eliminazione. Questo è l'unico punto della dimostrazione del @thm:grob-elimination in cui si usa l'ordine lessicografico. Il resto vale senza modifiche, con l'ordine dato ristretto ai monomi in $x_{l + 1}, \dots, x_n$.
2. Due monomi diversi sono confrontati al più tardi da grevlex, quindi l'ordine è totale. È transitivo, perché confronta coppie, un grado e un monomio, in modo lessicografico. Moltiplicando per un monomio si aggiunge lo stesso numero a entrambi i gradi e si conserva il confronto grevlex, e questo dà la proprietà 1. Il grado in $x_1, \dots, x_l$ è almeno $0$, e $1$ è il minimo in grevlex, il che dà la proprietà 2. Un monomio che contiene uno tra $x_1, \dots, x_l$ ha un grado positivo in essi. Quindi è maggiore di un monomio che non li contiene.
3. Siano $h_1 = x^2 - y$, $h_2 = xy - z$ e $h_3 = y^2 - xz$. Per il punto 2 dell'@exr:grob-reduced, $I = (h_1, h_2)$. In grevlex i monomi direttori sono $x^2$, $xy$, $y^2$. Abbiamo
$$ \begin{gathered} S(h_1, h_2) = xz - y^2 = -h_3 , \qquad S(h_2, h_3) = x^2z - yz = z h_1 , \\ S(h_1, h_3) = x^3z - y^3 = xz h_1 - y h_3 . \end{gathered} $$
Quindi $h_3 \in I$, e tutti e tre sono rappresentazioni standard. Nell'ultima, i prodotti hanno monomi direttori $x^3z$ e $y^3$, e $x^3z$ ha grado $4$. La base è ridotta. Nessun suo elemento appartiene a $k[y, z]$. Ma $I_1 = (y^3 - z^2)$ non è $0$. Quindi il @thm:grob-elimination non vale per grevlex.
:::

::: solution exr:grob-finite
1. Per la @prop:grob-macaulay la dimensione di $P/I$ è il numero di monomi standard. Questa è anche la dimensione di $P/\operatorname{in}(I)$. Per la @prop:noeth-standard-basis, è finita esattamente quando per ogni $i$ una certa potenza $x_i^N$ appartiene a $\operatorname{in}(I)$. Questo significa che un certo $\mathrm{LM}(g)$ con $g \in G$ divide $x_i^N$, quindi $\mathrm{LM}(g)$ è una potenza di $x_i$. Viceversa, una potenza di $x_i$ che è un monomio direttore appartiene a $\operatorname{in}(I)$.
2. Siano $a^{(1)}, \dots, a^{(m)} \in \overline{k}^n$ zeri distinti di $I$. Per $i \ne j$ scegliamo una coordinata $c$ con $a^{(i)}_c \ne a^{(j)}_c$ e sia $p_i$ il prodotto, su $j \ne i$, dei fattori $(x_c - a^{(j)}_c)/(a^{(i)}_c - a^{(j)}_c)$. Allora $p_i(a^{(i)}) = 1$ e $p_i(a^{(j)}) = 0$ per $j \ne i$. Supponiamo che $\sum_i c_i p_i$ con $c_i \in \overline{k}$ appartenga all'ideale generato da $I$ su $\overline{k}$. Il valore in $a^{(i)}$ è $0$, quindi $c_i = 0$. Dunque le classi degli $p_i$ sono indipendenti e $m$ è al più la dimensione del quoziente su $\overline{k}$. Per il punto 3 dell'@exr:grob-reduced la base di Gröbner ridotta non cambia, quindi questa dimensione è $\dim_k P/I$.
3. Se $x = 0$, allora $y^2 = x^3 = 0$, il che dà $(0, 0)$. Se $x \ne 0$, allora $xy^2 = x$ dà $y^2 = 1$ e poi $x^3 = 1$. Poiché $6 \ne 0$, ci sono tre valori di $x$ e due di $y$ di questo tipo. Questo dà altri sei zeri, quindi in tutto sono $7 < 8$. Dunque la limitazione del punto 2 può non essere raggiunta. Lo mostra anche l'ideale $(x_1^2)$ per $n = 1$, con un solo zero e dimensione $2$.
:::

::: solution exr:grob-buchberger-thesis
Una guida. La Sezione 5 studia i minimi comuni multipli e la Sezione 6 dà l'algoritmo semplificato.

1. Dividiamo $f$ e $g$ per i loro coefficienti direttori, così che $f = u - f'$ e $g = v - g'$ con $u = \mathrm{LM}(f)$ e $v = \mathrm{LM}(g)$. Nessuna variabile compare sia in $u$ sia in $v$, quindi $L = uv$, e
$$ S(f, g) = vf - ug = (g + g')f - (f + f')g = g' f - f' g . $$
Se $f' = 0$ oppure $g' = 0$, resta al più un prodotto e la rappresentazione è standard. Altrimenti i monomi direttori sono $\mathrm{LM}(g')u$ e $\mathrm{LM}(f')v$. Se fossero uguali, $u$ dividerebbe $\mathrm{LM}(f')v$, e quindi anche $\mathrm{LM}(f')$, poiché $u$ e $v$ non hanno variabili in comune. Ma $\mathrm{LM}(f') < u$. Quindi sono diversi, il più grande è $\mathrm{LM}(S(f, g))$ e la rappresentazione è standard.
2. Siano $g_1 = x^2 + x - 2y$, $g_2 = xz - z$ e $g_3 = z^2 + y - 2z$. Una freccia indica la divisione per gli elementi trovati finora. Tre coppie danno nuovi elementi:
$$ S(g_1, g_2) = 2xz - 2yz \to -2(yz - z) , \qquad g_4 = yz - z , $$
$$ S(g_2, g_3) = -xy + 2xz - z^2 \to -(xy - y) , \qquad g_5 = xy - y , $$
$$ S(g_3, g_4) = y^2 - 2yz + z^2 \to y^2 - y , \qquad g_6 = y^2 - y . $$
Qui un resto entra nell'elenco dopo la divisione per il suo coefficiente direttore. I monomi direttori sono $x^2, xz, z^2, yz, xy, y^2$. La regola esclude le sei coppie $(1, 3)$, $(1, 4)$, $(1, 6)$, $(2, 6)$, $(3, 5)$ e $(3, 6)$, in cui i monomi direttori non hanno variabili in comune. Le altre sei coppie danno $0$:
$$ S(g_1, g_5) = 2xy - 2y^2 \to 2y - 2y = 0 , \qquad S(g_2, g_4) = xz - yz \to z - z = 0 , $$
$$ S(g_4, g_5) = -xz + yz \to -z + z = 0 , \qquad S(g_5, g_6) = xy - y^2 \to y - y = 0 , $$
$$ S(g_2, g_5) = -yz + yz = 0 , \qquad S(g_4, g_6) = -yz + yz = 0 . $$
Così abbiamo trattato tutte le quindici coppie. Nessun termine di un $g_i$ è divisibile per il monomio direttore di un altro, quindi i sei polinomi formano la base ridotta. I monomi standard $1, x, y, z$ danno una base di $\mathbb{Q}[x, y, z]/I$. Questa è la base che trova la tesi.
:::

::: solution exr:grob-mayr-meyer
1. *Lex.* Sostituiamo $x_{n - 1}$ con $x_n^d$ nel generatore che precede, e così via. Si ottiene $x_i - x_n^{d^{n - i}} \in I$ per $1 \le i < n$, e questi polinomi generano $I$. I loro monomi direttori $x_1, \dots, x_{n - 1}$ non hanno variabili comuni a due a due. Per il punto 1 dell'@exr:grob-buchberger-thesis formano una base di Gröbner, ed è ridotta. Il grado massimo è $d^{n - 1}$. *Grevlex.* Poiché $d \ge 2$, i monomi direttori dei generatori dati sono $x_2^d, \dots, x_n^d$. Anche qui non hanno variabili comuni a due a due. Quindi $\{x_{i + 1}^d - x_i : 1 \le i < n\}$ è la base ridotta, di grado $d$.
2. Una guida. Secondo [@swanson2003] il numero di variabili degli ideali di Mayr-Meyer cresce linearmente in $n$, e il grado dei generatori cresce linearmente in $d$. Un certo elemento dell'ideale richiede coefficienti il cui grado è doppiamente esponenziale in $n$. La limitazione di Hermann è doppiamente esponenziale nel numero di variabili, quindi le due hanno la stessa forma. Nel punto 1 ogni nuova variabile moltiplica il grado per $d$. Cerca di capire come un livello dei loro generatori si costruisce a partire da quello precedente.
:::

::: solution exr:grob-compute
Le funzioni `Buchberger` e `Reduced` dell'@alg:grob-buchberger danno $x^2 - y$, $xy - z$, $xz - y^2$, $y^3 - z^2$ per $x > y > z$. Per $z > y > x$ danno $z - x^3$ e $y - x^2$, cioè i generatori stessi. I loro monomi direttori $z$ e $y$ non hanno variabili in comune, quindi l'unico S-polinomio ha resto $0$. Con l'ordine $z > y > x$ si ricavano $z$ e $y$ in funzione del parametro $x$. Con l'ordine $x > y > z$ si cercano relazioni senza $x$, e queste non si vedono nei generatori. Le prove in `examples/A7/groebner` contengono tutti e due i calcoli.
:::

::: solution exr:grob-lean
Il teorema della libreria richiede che i coefficienti direttori siano elementi invertibili, il che vale in un campo. Dà i quozienti come una funzione a supporto finito, e `Finsupp.linearCombination` è la somma dei prodotti.

```lean
import Mathlib

open scoped MonomialOrder

example (F σ : Type*) [Field F] (m : MonomialOrder σ) (s : ℕ)
    (b : Fin s → MvPolynomial σ F) (hb : ∀ i, b i ≠ 0) (f : MvPolynomial σ F) :
    ∃ (q : Fin s → MvPolynomial σ F) (r : MvPolynomial σ F),
      f = ∑ i, q i * b i + r ∧
      (∀ i, m.degree (b i * q i) ≼[m] m.degree f) ∧
      ∀ c ∈ r.support, ∀ i, ¬ m.degree (b i) ≤ c := by
  have hu : ∀ i, IsUnit (m.leadingCoeff (b i)) := fun i =>
    (m.leadingCoeff_ne_zero_iff.mpr (hb i)).isUnit
  obtain ⟨q, r, hf, hq, hr⟩ := m.div hu f
  refine ⟨q, r, ?_, hq, hr⟩
  rw [hf, Finsupp.linearCombination_apply, Finsupp.sum_fintype _ _ (by simp)]
  simp [smul_eq_mul]
```
:::
