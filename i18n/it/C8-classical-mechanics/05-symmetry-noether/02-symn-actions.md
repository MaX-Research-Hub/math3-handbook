---
title: Gruppi che agiscono su Q
source: content/C8-classical-mechanics/05-symmetry-noether/02-symn-actions.md
source_hash: "6efed370"
translator: agent
reviewed_by: ""
---

Una simmetria di un quadrato è un'applicazione del quadrato in sé. Una simmetria di un sistema meccanico è un'applicazione del suo spazio delle configurazioni che non cambia la lagrangiana. Ma $L$ è una funzione su $TQ$. Quindi prima facciamo agire le applicazioni di $Q$ sulle velocità [@arnold1989, §20; @marsdenratiu1999, Capitolo 9].

## Il sollevamento tangente

::: definition def:symn-tangent-lift (Sollevamento tangente)
Sia $h \colon Q \to Q$ un'applicazione liscia. Il suo **sollevamento tangente** è l'applicazione
$$ Th \colon TQ \to TQ , \qquad Th(p, v) = \bigl( h(p), dh_p(v) \bigr) . $$ {#eq:symn-tangent-lift}
:::

::: lean def:symn-tangent-lift
:::

In una carta, $Th(q, v) = (h(q), Dh(q)v)$ con la matrice jacobiana $Dh$. La definizione ha senso per i moti. Se $\gamma$ è una curva in $Q$, allora per la regola della catena (@thm:tgt-chain-rule) la curva $h \circ \gamma$ ha velocità $dh_{\gamma(t)}(\gamma'(t))$. Quindi il sollevamento di $h \circ \gamma$ è $Th$ applicato al sollevamento di $\gamma$. La regola della catena dà anche $T(h \circ k) = Th \circ Tk$. Nella @fig:symn-tangent-lift l'applicazione piega la griglia e trasporta la velocità insieme alla curva.

::: figure fig:symn-tangent-lift {fig=c8-symn-tangent-lift width=0.95}
Un'applicazione $h$ del piano e il suo sollevamento tangente. (a) Una curva con la sua velocità $v$ nel punto $p$, su una griglia quadrata. (b) L'immagine della curva e della griglia con $h$. La velocità della nuova curva in $h(p)$ è $dh_p(v)$.
:::

Per una traslazione $h(\mathbf{x}) = \mathbf{x} + \mathbf{b}$ il sollevamento è $(\mathbf{x} + \mathbf{b}, \mathbf{v})$. Per una rotazione $h(\mathbf{x}) = R\mathbf{x}$ è $(R\mathbf{x}, R\mathbf{v})$.

## Simmetrie

::: definition def:symn-symmetry (Simmetria di un sistema lagrangiano)
Una **simmetria di un sistema lagrangiano** $(Q, L)$ è un [[diffeomorphism|diffeomorfismo]] $h \colon Q \to Q$ il cui sollevamento tangente lascia invariata $L$:
$$ L\bigl( h(p), dh_p(v) \bigr) = L(p, v) \qquad \text{per ogni } (p, v) \in TQ . $$ {#eq:symn-symmetry}
Se $L$ dipende da $t$, questa uguaglianza deve valere a ogni istante $t$, con la stessa applicazione $h$.
:::

::: lean def:symn-symmetry
:::

La composizione di due simmetrie è una simmetria, e anche l'inversa di una simmetria lo è. Quindi le simmetrie formano un gruppo.

::: proposition prop:symn-maps-motions (Una simmetria trasforma i moti in moti)
Sia $h$ una simmetria di $(Q, L)$ e $\gamma$ un moto. Allora $h \circ \gamma$ è un moto.
:::

::: proof
Sia $(V, q)$ una carta che $\gamma$ attraversa. Allora $q \circ h^{-1}$ è una carta su $h(V)$. In queste due carte $h$ ha la forma $q \mapsto q$, e il suo sollevamento tangente ha la forma $(q, v) \mapsto (q, v)$ nelle carte naturali. Per l'@eq:symn-symmetry, $L$ è la stessa funzione $L(q, v, t)$ in tutte e due. Quindi le coordinate di $\gamma$ nella prima carta e di $h \circ \gamma$ nella seconda sono la stessa curva, e soddisfano le stesse equazioni. Per il @thm:lagm-coordinate-free, le equazioni valgono allora per $h \circ \gamma$ in ogni carta.
:::

::: lean prop:symn-maps-motions
:::

Per i sistemi meccanici la condizione si divide in due parti che puoi verificare a occhio.

::: proposition prop:symn-natural (Simmetrie di un sistema naturale)
Sia $L(p, v) = \frac12\lvert v\rvert_g^2 - U(p)$ un [[natural-mechanical-system|sistema meccanico naturale]] (@def:lagm-natural-system). Un diffeomorfismo $h$ di $Q$ è una simmetria esattamente quando è un'isometria della metrica $g$ e $U \circ h = U$.
:::

::: proof
Se $h$ è un'isometria e lascia invariata $U$, lascia invariati tutti e due i termini di $L$. Viceversa, poni $v = 0$ nell'@eq:symn-symmetry. Si ottiene $U(h(p)) = U(p)$. Quindi $\lvert dh_p(v)\rvert_g = \lvert v\rvert_g$ per ogni $v$. Per l'identità $4\langle v, w\rangle = \lvert v + w\rvert^2 - \lvert v - w\rvert^2$, l'applicazione $dh_p$ lascia invariati anche tutti i prodotti scalari.
:::

::: lean prop:symn-natural
:::

Le masse sono parte della metrica $g$. Per punti nello spazio con $T = \frac12\sum_i m_i\lvert\mathbf{x}_i'\rvert^2$, l'applicazione che sposta ogni punto della stessa traslazione $\mathbf{b}$ è un'isometria. Lo è anche l'applicazione che ruota ogni punto con la stessa rotazione $R \in SO(3)$. Se $U$ dipende solo dalle distanze tra i punti, tutte e due sono simmetrie.

## Gruppi a un parametro

Una singola simmetria, come una riflessione, dà un nuovo moto a partire da uno vecchio. Non dà un integrale. Per un integrale serve una famiglia di simmetrie che parte dall'identità.

Un gruppo a un parametro di applicazioni di $Q$ è un'[[smooth-group-action|azione liscia]] del gruppo $(\mathbb{R}, +)$ su $Q$ (@def:lgp-smooth-action). Lo scriviamo come applicazione $h_s$ con $h_0 = \mathrm{id}$ e $h_{s + r} = h_s \circ h_r$. Il suo generatore infinitesimale è il campo vettoriale
$$ X(p) = \frac{d}{ds}\Big|_{s=0} h_s(p) , $$ {#eq:symn-generator}
e $h_s$ è il flusso di $X$. Se un gruppo di Lie $G$ agisce su $Q$ e $\gamma$ è un sottogruppo a un parametro di $G$ (@def:lgp-one-parameter-subgroup), allora $h_s(p) = \gamma(s) \cdot p$ è un gruppo di questo tipo. Il suo generatore è il campo dell'@eq:lgp-generator. Questi sono gli esempi che usiamo.

| Applicazioni $h_s$ | Generatore $X$ |
| --- | --- |
| traslazione, $\mathbf{x} \mapsto \mathbf{x} + s\mathbf{b}$ | $\mathbf{b}$ |
| rotazione attorno al versore $\mathbf{n}$ dell'angolo $s$ | $\mathbf{n} \times \mathbf{x}$ |
| elica: rotazione attorno a $\mathbf{e}_3$ di $s$ e traslazione di $\beta s\mathbf{e}_3$ | $\mathbf{e}_3 \times \mathbf{x} + \beta\mathbf{e}_3$ |
| traslazione di una coordinata, $q^1 \mapsto q^1 + s$ | $\partial/\partial q^1$ |

Molti campi hanno un flusso definito solo per tempi brevi, o solo su una parte di $Q$. Per questi serve la forma infinitesimale della condizione. In una carta sia $X = \sum_i X^i\,\partial/\partial q^i$.

::: lemma lem:symn-infinitesimal (La condizione infinitesimale)
Sia $h_s$ il flusso di $X$, definito per i punti e gli istanti per i quali esiste. Allora $L \circ Th_s = L$ ovunque $h_s$ sia definito, esattamente quando in ogni carta naturale
$$ \sum_i X^i\frac{\partial L}{\partial q^i} + \sum_{i,j}\frac{\partial X^i}{\partial q^j}v^j\frac{\partial L}{\partial v^i} = 0 . $$ {#eq:symn-infinitesimal}
:::

::: proof
Nella carta, $Th_s(q, v) = (h_s(q), Dh_s(q)v)$. La derivata in $s = 0$ ha componenti $X^i(q)$ e $\sum_j (\partial X^i/\partial q^j)v^j$, poiché le derivate in $s$ e in $q$ si possono scambiare. Quindi il primo membro dell'@eq:symn-infinitesimal è la derivata di $s \mapsto L(Th_s(q, v))$ in $s = 0$. Se $L \circ Th_s = L$, è $0$. Viceversa, supponi che sia $0$ in ogni punto. Poiché $Th_{s + r} = Th_r \circ Th_s$, la derivata di $s \mapsto L(Th_s(q, v))$ in un $s$ è il primo membro dell'@eq:symn-infinitesimal nel punto $Th_s(q, v)$. Questo è $0$, quindi $L(Th_s(q, v))$ non dipende da $s$.
:::

Diciamo che il campo $X$ lascia invariata $L$ se vale l'@eq:symn-infinitesimal. Per $X = \partial/\partial q^1$ la condizione è $\partial L/\partial q^1 = 0$. Quindi una coordinata è ciclica esattamente quando le traslazioni di questa coordinata lasciano invariata $L$. Per il moto libero su una [[riemannian-metric|varietà riemanniana]], $L = \frac12\lvert v\rvert_g^2$, i campi che lasciano invariata $L$ sono i campi di Killing (@def:tlie-killing), poiché i loro flussi sono isometrie.

::: pitfall pit:symn-equations (Una simmetria delle equazioni non basta)
Per l'oscillatore $L = \frac12x'^2 - \frac12x^2$ sulla retta, le applicazioni $h_s(x) = e^sx$ trasformano i moti in moti, poiché l'equazione $x'' = -x$ è lineare. Ma $L \circ Th_s = e^{2s}L$. Queste applicazioni non sono simmetrie del sistema e non danno un integrale. Torneremo su queste applicazioni nella @sec:symn-similarity.
:::

::: check chk:symn-actions
1. Trova il sollevamento tangente di $h(x, y) = (x + y^2, y)$ nel punto $(0, 1)$ con la velocità $(1, 1)$.
2. Per quali numeri $a$ l'applicazione $h(x) = ax$ è una simmetria di $L = \frac12x'^2 - \frac12x^2$ sulla retta?
3. Usa l'@eq:symn-infinitesimal per dimostrare che $X = -y\,\partial/\partial x + x\,\partial/\partial y$ lascia invariata $L = \frac12(x'^2 + y'^2) - U(x^2 + y^2)$.
:::
