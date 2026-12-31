---
title: La trasformata stretta e il cono tangente
source: content/G7-algebraic-varieties/09-blowing-up/03-blw-strict.md
source_hash: "e22769c6"
translator: agent
reviewed_by: ""
---

## Curve sullo scoppiamento

Sia $p$ un punto liscio di una superficie $S$, e sia $\sigma : \widetilde{S} \to S$ lo scoppiamento in $p$. Una curva $C$ per $p$ determina due insiemi su $\widetilde{S}$.

::: definition def:blw-transforms (Trasformata totale e trasformata stretta)
Sia $C \subseteq S$ un insieme chiuso di dimensione pura $1$. La **trasformata totale** di $C$ è $\sigma^{-1}(C)$. La **trasformata stretta** $\widetilde{C}$ di $C$ è la chiusura di $\sigma^{-1}(C \setminus \{ p \})$ in $\widetilde{S}$.
:::

::: lean def:blw-transforms
:::

Se $p \in C$, la trasformata totale è $\widetilde{C} \cup E$. La trasformata stretta coincide anche con lo scoppiamento della varietà $C$ in $p$, poiché tutti e due sono la chiusura dello stesso grafico.

Per una curva nel piano si trova la trasformata stretta con una divisione. Sia $f \in k[x, y]$ di molteplicità $m$ nell'origine, $f = f_m + f_{m + 1} + \cdots$ con forme $f_j$ di grado $j$. Una forma soddisfa $f_j(x, xy_1) = x^jf_j(1, y_1)$, quindi
$$ f(x, xy_1) = x^mf_1(x, y_1) , \qquad f_1 = f_m(1, y_1) + xf_{m + 1}(1, y_1) + x^2f_{m + 2}(1, y_1) + \cdots . $$ {#eq:blw-strict}
Chiamiamo il polinomio $f_1$ la trasformata stretta di $f$ nella prima carta. Nella seconda carta si divide $f(x_1y, y)$ per $y^m$ nello stesso modo.

::: proposition prop:blw-strict (L'equazione della trasformata stretta) {lean="none: the strict transform in the first chart needs the factor x^m of f(x, xy) and the irreducibility of f_1, which Mathlib does not give as a short proof"}
Sia $f \in k[x, y]$ non nullo, di molteplicità $m$ e con parte più bassa $f_m$ nell'origine.

1. Se $f$ è irriducibile e non è divisibile per $x$, allora $f_1$ è irriducibile. Vale $(fg)_1 = f_1g_1$ per ogni $g$ non nullo. Se $f$ non ha fattori ripetuti, allora $f_1$ non ne ha.
2. Nella prima carta $V(f_1)$ è la trasformata stretta della curva $V(f)$.
3. La trasformata stretta incontra $E$ nelle direzioni delle tangenti di $f$ nell'origine. Sia $q$ il punto di $E$ con $y_1 = c$. Allora $m_q(f_1)$ è al più la molteplicità $r$ della tangente $y = cx$. Se $m_q(f_1) = r$, allora $E$ non è tangente a $f_1$ in $q$. Se $r = 1$, allora $q$ è un punto liscio di $f_1$.
:::

::: proof
*Parte 1.* Il polinomio $f_m(1, y_1)$ non è $0$, quindi $x$ non divide $f_1$. Le molteplicità si sommano e questo dà la regola del prodotto. Sia $f$ irriducibile e non divisibile per $x$. Allora $f$ è irriducibile in $k[x, 1/x, y] = k[x, 1/x, y_1]$. Lì $f_1 = x^{-m}f$ differisce da $f$ per un'unità. Una fattorizzazione di $f_1$ in $k[x, y_1]$ ha un fattore che diventa un'unità quando invertiamo $x$. Questo fattore è una costante moltiplicata per una potenza di $x$, e quindi è una costante. Quindi $f_1$ è irriducibile. Ritroviamo $f$ da $f_1$ e $m$, a meno di una potenza di $x$. Quindi fattori irriducibili diversi di $f$ hanno trasformate diverse. Il fattore $x$ ha trasformata $1$.

*Parte 2.* Per $x \ne 0$ le equazioni $f_1 = 0$ e $f(x, xy_1) = 0$ sono equivalenti. Se $f_1$ non è una costante, allora $V(f_1)$ ha dimensione pura $1$. Incontra la retta $x = 0$ solo negli zeri di $f_m(1, y_1)$, che sono in numero finito. Quindi nessuna componente di $V(f_1)$ è contenuta in $E$, e $V(f_1)$ è la chiusura della sua parte fuori da $E$.

*Parte 3.* L'equazione $f_1(0, y_1) = f_m(1, y_1)$ dà la prima affermazione. L'ordine dello zero di $f_m(1, y_1)$ in $c$ è $r$. Ora ordina $f_1(x, c + v)$ per grado in $x$ e $v$, e poni $x = 0$. Tutti i termini del risultato $f_1(0, c + v)$ hanno grado almeno $m_q(f_1)$, quindi $r \ge m_q(f_1)$. Se vale l'uguaglianza, la parte più bassa di $f_1$ in $q$ non è divisibile per $x$.
:::

::: example ex:blw-node-cusp (Il nodo e la cuspide)
Sia $\operatorname{char} k \ne 2$. Per il nodo $f = y^2 - x^2 - x^3$ ottieni $f_1 = y_1^2 - 1 - x$. Incontra $E$ nei due punti $y_1 = \pm 1$, uno per ogni tangente.

Per la cuspide $f = y^2 - x^3$ ottieni $f_1 = y_1^2 - x$. Questa curva è liscia. Incontra $E$ in un punto, con la molteplicità $2$ della tangente $y = 0$ della cuspide, e lì è tangente a $E$ (@fig:blw-cusp).
:::

::: figure fig:blw-cusp {fig=g7-blw-cusp width=0.95}
La cuspide $y^2 = x^3$ e la sua trasformata stretta $x = y_1^2$. Il punto della cuspide diventa un punto liscio, e lì la trasformata stretta tocca $E$.
:::

## Il cono tangente

Una varietà in $\mathbb{A}^n$ ha molte equazioni, e noi usiamo le parti più basse di tutte. Per un polinomio $f \ne 0$ sia $f_*$ la parte più bassa di $f$ nell'origine.

::: definition def:blw-tangent-cone (Cono tangente)
Sia $X \subseteq \mathbb{A}^n$ chiuso con $0 \in X$. Il **cono tangente a una varietà** $X$ in $0$ è l'insieme
$$ C_0X = \{ v \in \mathbb{A}^n : f_*(v) = 0 \text{ per ogni } f \in I(X), \ f \ne 0 \} . $$
Per un altro punto $p \in X$ si trasla $p$ nell'origine.
:::

::: lean def:blw-tangent-cone
:::

L'insieme $C_0X$ contiene $0$ e, con $v$, tutti i multipli di $v$. È contenuto nello spazio tangente $T_0X$, perché $f_* = d_0f$ se $d_0f \ne 0$. Per una curva piana $f$ senza fattori ripetuti, tutti gli elementi di $I(X)$ sono prodotti $gf$, e $(gf)_* = g_*f_*$. Quindi $C_0X$ è l'unione delle tangenti di $f$ nell'origine.

::: theorem thm:blw-tangent-cone (L'insieme eccezionale è il cono tangente) {lean="none: Mathlib has no scoppiamenti of a variety with its exceptional set, so its comparison with the tangent cone has no statement there"}
Sia $X \subseteq \mathbb{A}^n$ chiuso con $0 \in X$, e sia $E \subseteq \{ 0 \} \times \mathbb{P}^{n - 1}$ l'insieme eccezionale dello scoppiamento di $X$ in $0$.

1. $E = \{ (0, [v]) : v \in C_0X, \ v \ne 0 \}$.
2. Se $X$ è irriducibile di dimensione $r \ge 1$, allora ogni componente di $E$ ha dimensione $r - 1$, e ogni componente di $C_0X$ ha dimensione $r$.
3. Se $X$ è irriducibile, allora $0$ è un punto liscio di $X$ esattamente quando $C_0X = T_0X$.
:::

::: proof
Usiamo la carta $v_1 = 1$ di $\mathbb{P}^{n - 1}$. Le altre carte sono analoghe. Sul grafico e sulla sua chiusura vale $x_j = x_1v_j$. Quindi su questa carta $\widetilde{X}$ è un sottoinsieme chiuso $\widetilde{X}_1$ dello spazio affine con coordinate $x_1, v_2, \dots, v_n$, e $E$ è il sottoinsieme $x_1 = 0$. I punti del grafico nella carta sono i punti con $x_1 \ne 0$. Scrivi $v = (1, v_2, \dots, v_n)$.

*Parte 1, $\subseteq$.* Sia $f = f_m + f_{m + 1} + \cdots \in I(X)$ con $f_m = f_*$. Sul grafico
$$ 0 = f(x_1v) = x_1^m \bigl( f_m(v) + x_1f_{m + 1}(v) + \cdots \bigr) . $$
Quindi la parentesi si annulla sul grafico, e poi sulla sua chiusura $\widetilde{X}_1$. In un punto con $x_1 = 0$ questo dice che $f_*(v) = 0$.

*Parte 1, $\supseteq$.* Sia $b = (1, b_2, \dots, b_n)$ e supponi che $(0, [b]) \notin \widetilde{X}$. Allora esiste un polinomio $g(x_1, v_2, \dots, v_n)$ che si annulla su $\widetilde{X}_1$, con $g(0, b_2, \dots, b_n) \ne 0$. Sia $N$ almeno il grado di $g$ in $v_2, \dots, v_n$. Allora
$$ h = x_1^Ng \Bigl( x_1, \frac{x_2}{x_1}, \dots, \frac{x_n}{x_1} \Bigr) $$
è un polinomio. Si annulla in tutti i punti di $X$ con $x_1 \ne 0$, quindi $x_1h \in I(X)$. Un termine $x_1^iv^\alpha$ di $g$ dà un termine di grado $N + i$ in $h$. Quindi la parte più bassa di $x_1h$ è $x_1^{N + 1}g(0, x_2/x_1, \dots, x_n/x_1)$. Il suo valore in $b$ è $g(0, b_2, \dots, b_n) \ne 0$, e quindi $b \notin C_0X$.

*Parte 2.* Qui $\widetilde{X}$ è irriducibile di dimensione $r$. Se $\widetilde{X}_1$ non è vuoto, allora è irriducibile di dimensione $r$, e $x_1 \ne 0$ sul grafico. Quindi le componenti del suo sottoinsieme $x_1 = 0$ hanno dimensione $r - 1$ (@thm:vdim-hypersurface). L'insieme $E$ non è vuoto: $\sigma(\widetilde{X})$ è chiuso in $X$, poiché $\mathbb{P}^{n - 1}$ è completo (@thm:mrat-complete), e contiene l'insieme denso $X \setminus \{ 0 \}$. Le componenti di $C_0X$ sono i coni affini sulle componenti di $E$, e queste hanno dimensione $r$ (@lem:vdim-cone).

*Parte 3.* Se $X = \{ 0 \}$, tutte e due le affermazioni sono vere. Sia $r \ge 1$. Il punto $0$ è liscio esattamente quando $\dim T_0X = r$. In questo caso $C_0X$ è un sottoinsieme chiuso di dimensione $r$ in uno spazio lineare di dimensione $r$, e quindi $C_0X = T_0X$. Viceversa, se sono uguali, allora $\dim T_0X = r$ per la parte 2.
:::

::: example ex:blw-cone (Un cono quadratico)
Sia $X = V(xz - y^2) \subseteq \mathbb{A}^3$. L'equazione è una forma, quindi $C_0X = X$. Facciamo lo scoppiamento di $X$ in $0$. Nella carta con $y = xy_1$ e $z = xz_1$ l'equazione diventa $x^2z_1 = x^2y_1^2$. Quindi lì $\widetilde{X}$ è la superficie $z_1 = y_1^2$, isomorfa a $\mathbb{A}^2$ con coordinate $x, y_1$. La carta corrispondente a $z$ è analoga. Nella terza carta $x_1z_1 = 1$, quindi i suoi punti appartengono alle altre due carte. Quindi $\widetilde{X}$ è liscio. La curva $E$ è la conica $xz = y^2$ in $\mathbb{P}^2$, un punto per ogni retta del cono (@fig:blw-cone). Nell'@exr:blw-cone-resolved si dimostra lo stesso per il cono su una curva piana liscia.
:::

::: figure fig:blw-cone {fig=g7-blw-cone width=0.95}
Il cono $xz = y^2$ e il suo scoppiamento nel vertice, su $\mathbb{R}$. Tutte le rette del cono passano per il vertice. Sullo scoppiamento sono disgiunte, e ognuna incontra la curva $E$ in un punto.
:::

::: pitfall pit:blw-generators (Le parti più basse dei generatori non bastano)
Sia $\operatorname{char} k \ne 2$ e $X = V(x + y^2, \ x + z^2) \subseteq \mathbb{A}^3$. Tutti e due i generatori hanno parte più bassa $x$, che definisce un piano. Ma $X$ è una curva, e il suo cono tangente ha dimensione $1$. La differenza $y^2 - z^2$ sta anche lei in $I(X)$. Quindi $C_0X$ è contenuto nell'unione delle due rette $x = 0$, $y = \pm z$, ed è proprio questa unione, perché $X$ è formata da due curve lisce con queste tangenti.
:::

::: check chk:blw-strict
1. Sia $f$ di molteplicità $m$, e supponi che $x = 0$ non sia una tangente di $f$ nell'origine. Perché la prima carta contiene tutti i punti della trasformata stretta sopra l'origine?
2. Una curva ha parte più bassa $x^2y$ nell'origine. In quanti punti la sua trasformata stretta incontra $E$, e quali di questi sono certamente lisci?
3. Calcola il cono tangente di $V(z^2 - x^2y)$ nell'origine e nel punto $(0, 1, 0)$.
:::
