---
title: Quozienti per gruppi finiti
source: content/G6-riemann-surfaces/02-branched-coverings/07-brc-quotients.md
source_hash: "e13aa94b"
translator: agent
reviewed_by: ""
---

Questa sezione fa il quoziente di una superficie di Riemann compatta $X$ per un gruppo finito di automorfismi. Il quoziente è a sua volta una superficie di Riemann compatta, e la formula di Riemann-Hurwitz limita la dimensione del gruppo in funzione del genere di $X$.

## Gli stabilizzatori sono ciclici

Sia $G$ un gruppo finito di automorfismi di una superficie di Riemann compatta $X$ e, per $p \in X$, sia $G_p$ lo stabilizzatore di $p$. Scrivi $hk$ per $h \circ k$.

::: lemma lem:brc-stabilizer-cyclic (Gli stabilizzatori sono ciclici) {lean="none: the proof needs a chart that the stabilizer keeps, made by an average over the stabilizer, and Mathlib has no such construction"}
Sia $p \in X$ e $m = |G_p|$. Esiste una carta $w$ in $p$, con $w(p) = 0$, il cui dominio è un disco $|w| < \varepsilon$ mandato in sé da $G_p$, e un generatore $h_0$ di $G_p$ tale che $w \circ h_0 = e^{2 \pi i / m} w$. In particolare $G_p$ è ciclico, e un punto $p$ con $G_p \ne 1$ è un punto fisso isolato di ogni $h \in G_p$, $h \ne 1$.
:::

::: proof
Sia $z$ una carta in $p$ con $z(p) = 0$. Ogni $h \in G_p$ fissa $p$, quindi vicino a $p$ possiamo scrivere $z \circ h = a_h z + O(z^2)$, con $a_h \ne 0$ poiché $h$ ha un'inversa olomorfa. Per la regola della catena, $a_{hk} = a_h a_k$. Vicino a $p$ poni
$$ w = \frac{1}{m} \sum_{k \in G_p} a_k^{-1} \, (z \circ k) . $$ {#eq:brc-average-chart}
Allora $w = z + O(z^2)$, quindi $w$ è una carta in un intorno di $p$. Per $h \in G_p$, sostituendo $k$ con $kh$ nella somma ottieni $w \circ h = a_h w$. Quindi l'applicazione $h \mapsto a_h$ è un omomorfismo da $G_p$ a $\mathbb{C}^\ast$, e $|a_h| = 1$ poiché $a_h^m = a_{h^m} = 1$. Se $a_h = 1$, allora $h$ è l'identità vicino a $p$, quindi $h = 1$ per la @prop:rsurf-identity. L'immagine è un sottogruppo di ordine $m$ di $\mathbb{C}^\ast$, e ogni suo elemento è una radice di $u^m = 1$. Questo polinomio ha $m$ radici, quindi l'immagine è il gruppo delle radici $m$-esime dell'unità, generato da $e^{2 \pi i / m}$. Sia $h_0$ l'elemento con $a_{h_0} = e^{2 \pi i / m}$. Per $\varepsilon$ abbastanza piccolo, il disco $|w| < \varepsilon$ è conservato da ogni $h \in G_p$, poiché $w \circ h = a_h w$ con $|a_h| = 1$. Per $h \ne 1$ l'applicazione $w \mapsto a_h w$ fissa solo $0$.
:::

Quindi i punti con stabilizzatore non banale formano un sottoinsieme discreto della superficie compatta $X$, e sono in numero finito.

## La superficie quoziente

::: theorem thm:brc-quotient (Quoziente per un gruppo finito) {lean="none: Mathlib has no complex structure on the quotient of a surface by a finite group with fixed points, and no Riemann-Hurwitz formula"}
Sia $X$ una superficie di Riemann compatta di genere $g$, sia $G$ un gruppo finito di automorfismi di $X$ e sia $q \colon X \to Y = X / G$ l'applicazione nello spazio delle orbite (@def:spq-orbit-space). Allora $Y$ è una superficie di Riemann compatta, $q$ è olomorfa di grado $|G|$, ed è $e_p = |G_p|$ per ogni $p \in X$. Se $Y$ ha genere $h$, e $y_1, \dots, y_r$ sono i punti di diramazione di $q$, con $m_i = |G_p|$ per $p$ sopra $y_i$, allora
$$ 2g - 2 = |G| \Big( 2h - 2 + \sum_{i=1}^{r} \Big( 1 - \frac{1}{m_i} \Big) \Big) . $$ {#eq:brc-quotient-rh}
:::

::: proof
*Lo spazio.* L'applicazione $q$ è continua e aperta (@prop:spq-orbit-open), quindi $Y$ è compatta e connessa, e le immagini di una base numerabile di $X$ formano una base numerabile di $Y$. Siano $Gp \ne Gp'$ due orbite distinte. Sono finite, quindi hanno intorni aperti disgiunti $W$ e $W'$. Gli insiemi $\bigcap_{h \in G} h W$ e $\bigcap_{h \in G} h W'$ sono aperti, disgiunti e conservati da $G$, e contengono le due orbite. Le loro immagini sono insiemi aperti disgiunti in $Y$, quindi $Y$ è di Hausdorff.

*Carte.* Sia $p \in X$, $m = |G_p|$ e sia $w$ la carta del @lem:brc-stabilizer-cyclic. Riduci $\varepsilon$ in modo che il disco $\Delta = \{ |w| < \varepsilon \}$ non intersechi $h \Delta$ per $h \notin G_p$. Due punti di $\Delta$ stanno allora nella stessa orbita esattamente quando stanno nella stessa orbita di $G_p$, cioè quando i loro valori di $w$ differiscono per una radice $m$-esima dell'unità. Questo vale esattamente quando hanno lo stesso valore di $u = w^m$. Quindi $u$ induce un omeomorfismo dall'insieme aperto $q(\Delta)$ sul disco $|u| < \varepsilon^m$. Prendi queste applicazioni come carte su $Y$. Sia $u'$ una seconda carta di questo tipo, proveniente da un disco $\Delta'$ con carta $w'$. Un punto $x \in \Delta$ diverso da $p$ ha stabilizzatore banale, quindi $q$ manda un piccolo disco vicino a $x$ omeomorficamente su un intorno di $q(x)$. Lì l'applicazione di transizione è $w'^{m'} \circ h \circ v$, dove $v$ è un'inversa locale di $w^m$ e $h \in G$ porta $x$ in $\Delta'$, quindi è olomorfa. È continua nei centri delle carte, quindi è olomorfa anche lì (@thm:laur-riemann-removable).

*L'applicazione.* Nelle carte $w$ e $u$, l'applicazione $q$ è $w \mapsto w^m$. Quindi $q$ è olomorfa, con $e_p = m = |G_p|$. La fibra sopra $q(p)$ è l'orbita $Gp$, con $|G| / m$ punti per il teorema orbite-stabilizzatore (@thm:act-orbit-stabilizer), e tutti hanno uno stabilizzatore dello stesso ordine $m$, poiché $G_{hp} = h G_p h^{-1}$. Quindi le molteplicità sopra $q(p)$ hanno somma $|G|$, e $\deg q = |G|$ per il @thm:brc-degree. Sopra $y_i$ ci sono $|G| / m_i$ punti, ognuno con $e_p - 1 = m_i - 1$. Contribuiscono $|G| (1 - 1/m_i)$ alla somma nell'@eq:brc-riemann-hurwitz, il che dà l'@eq:brc-quotient-rh.
:::

L'elenco $(h; m_1, \dots, m_r)$ è la segnatura dell'azione. Su $Y$ meno i punti di diramazione, $G$ agisce liberamente, e $q$ è il rivestimento normale del @thm:covr-orbit con gruppo delle trasformazioni di rivestimento $G$. I rivestimenti costruiti da un gruppo nella Sezione 2.6 sono di questo tipo, con $Y = \mathbb{P}^1$.

::: example ex:brc-quotient-examples (Due involuzioni)
Sul toro $E = \mathbb{C} / \Lambda$, l'applicazione $z \mapsto -z$ è un automorfismo di ordine $2$. I suoi punti fissi sono le soluzioni di $2z \in \Lambda$, il punto $0$ e i tre semiperiodi dell'@eq:brc-half-periods. Quindi l'@eq:brc-quotient-rh dà $0 = 2 (2h - 2 + 4 \cdot \frac{1}{2})$, e $h = 0$ (@fig:brc-quotient). La funzione $\wp$ è pari, quindi è costante sulle orbite e induce un'applicazione $E / \{ \pm 1 \} \to \mathbb{P}^1$ di grado $1$, un omeomorfismo olomorfo.

Su una superficie iperellittica di genere $g$, con $y^2 = h(x)$, l'applicazione $\iota(x, y) = (x, -y)$ è un automorfismo di ordine $2$, l'involuzione iperellittica. Le sue orbite sono le fibre di $x$, quindi $X / \langle \iota \rangle$ è $\mathbb{P}^1$, e i suoi punti fissi sono i $2g + 2$ punti di ramificazione di $x$ (@prop:brc-hyperelliptic-genus). La formula dà $2g - 2 = 2 (-2 + (2g + 2) \cdot \frac{1}{2})$.
:::

::: figure fig:brc-quotient {fig=g6-brc-quotient width=0.8}
Il quoziente di un toro per $z \mapsto -z$. A sinistra, il parallelogramma dei periodi con i quattro punti fissi, $0$ e i tre semiperiodi; l'applicazione accoppia $z$ con $-z$, quindi metà del parallelogramma è una regione fondamentale. A destra, la sfera quoziente, con le quattro immagini dei punti fissi come punti di diramazione.
:::

## La maggiorazione di Hurwitz

::: theorem thm:brc-hurwitz-bound (Teorema degli automorfismi di Hurwitz) {lean="none: the proof needs quotients of surfaces by finite groups and the Riemann-Hurwitz formula, which Mathlib does not have"}
Sia $X$ una superficie di Riemann compatta di genere $g \ge 2$ e $G$ un gruppo finito di automorfismi di $X$. Allora $|G| \le 84 (g - 1)$. L'uguaglianza vale esattamente quando $X / G$ ha genere $0$ e la segnatura è $(0; 2, 3, 7)$.
:::

::: proof
Sia $A = 2h - 2 + \sum_i (1 - 1/m_i)$. Per l'@eq:brc-quotient-rh, $|G| A = 2g - 2 > 0$, quindi $A > 0$ e $|G| = (2g - 2) / A$. Dimostriamo che $A \ge 1/42$, con uguaglianza solo per $(0; 2, 3, 7)$. Ogni $m_i \ge 2$, quindi ogni termine $1 - 1/m_i$ è almeno $1/2$.

Se $h \ge 2$, allora $A \ge 2$. Se $h = 1$, allora $A = \sum_i (1 - 1/m_i) > 0$, quindi $r \ge 1$ e $A \ge 1/2$. Poni $h = 0$, così che $A = -2 + \sum_i (1 - 1/m_i)$. Ogni termine è minore di $1$, quindi $r \ge 3$. Se $r \ge 5$, allora $A \ge -2 + 5/2 = 1/2$. Se $r = 4$, i $m_i$ non sono tutti uguali a $2$, altrimenti $A = 0$, quindi $A \ge -2 + 3/2 + 2/3 = 1/6$.

Poni $r = 3$, con $m_1 \le m_2 \le m_3$, così che $A = 1 - (1/m_1 + 1/m_2 + 1/m_3)$. Se $m_1 \ge 3$, la terna non è $(3, 3, 3)$, quindi $m_3 \ge 4$ e $A \ge 1 - (1/3 + 1/3 + 1/4) = 1/12$. Se $m_1 = 2$, allora $1/m_2 + 1/m_3 < 1/2$, quindi $m_2 \ge 3$. Per $m_2 \ge 5$, $A \ge 1 - (1/2 + 1/5 + 1/5) = 1/10$. Per $m_2 = 4$, $m_3 \ge 5$ e $A \ge 1 - (1/2 + 1/4 + 1/5) = 1/20$. Per $m_2 = 3$, $m_3 \ge 7$ e $A \ge 1 - (1/2 + 1/3 + 1/7) = 1/42$, con uguaglianza solo per $m_3 = 7$. Quindi $A \ge 1/42$, e $|G| \le 42 (2g - 2) = 84 (g - 1)$.
:::

Questo è il **teorema degli automorfismi di Hurwitz** [@hurwitz1893], e $84 (g - 1)$ è la maggiorazione di Hurwitz. La @fig:brc-hurwitz-values mostra i valori di $A$ per $h = 0$ e $r = 3$. Un capitolo successivo dimostra che il gruppo di tutti gli automorfismi degli automorfismi di una superficie di genere $g \ge 2$ è finito, quindi il teorema lo limita.

::: figure fig:brc-hurwitz-values {fig=g6-brc-hurwitz-values width=0.8}
I valori $0 < A \le 1/6$ di $A = 1 - (1/m_1 + 1/m_2 + 1/m_3)$ per terne $2 \le m_1 \le m_2 \le m_3$, rappresentati come tacche su una retta da $0$ a $1/6$ per $m_3 \le 36$. I valori $1/6 - 1/m_3$ di $(2, 3, m_3)$ si accumulano verso $1/6$, e quelli con $m_3 > 36$ riempiono la fascia tratteggiata. I tre più piccoli sono $1/42$ in $(2, 3, 7)$, $1/24$ in $(2, 3, 8)$ e $1/20$ in $(2, 4, 5)$, e il più piccolo con $m_1 = 3$ è $1/12$ in $(3, 3, 4)$, quindi $|G| = (2g - 2)/A$ è massimo per $(2, 3, 7)$.
:::

## La quartica di Klein

La quartica di Klein è la curva piana
$$ K \colon \; x^3 y + y^3 z + z^3 x = 0 $$ {#eq:brc-klein}
in $\mathbb{P}^2$ [@klein1879]. Sia $\zeta = e^{2 \pi i / 7}$.

::: proposition prop:brc-klein-automorphisms (Automorfismi della quartica di Klein)
La curva $K$ è liscia di genere $3$. Le applicazioni
$$ \alpha (x : y : z) = (\zeta x : \zeta^4 y : \zeta^2 z) , \qquad \beta (x : y : z) = (y : z : x) $$ {#eq:brc-klein-maps}
sono automorfismi di $K$ di ordini $7$ e $3$, con $\beta \alpha \beta^{-1} = \alpha^4$, e generano un gruppo di ordine $21$. L'applicazione $\alpha$ fissa tre punti di $K$ e $K / \langle \alpha \rangle$ ha genere $0$. L'applicazione $\beta$ fissa due punti e $K / \langle \beta \rangle$ ha genere $1$.
:::

::: proof
La curva $K$ è liscia per la @prop:rsurf-fermat-klein-smooth, quindi ha genere $(4 - 1)(4 - 2)/2 = 3$ per la @prop:brc-plane-curve-genus. Sia $F = x^3 y + y^3 z + z^3 x$.

Con $\alpha$ i tre monomi di $F$ vengono moltiplicati per $\zeta^{3 + 4}$, $\zeta^{12 + 2}$ e $\zeta^{6 + 1}$, tutti uguali a $1$. Con $\beta$ sono permutati ciclicamente. Quindi tutte e due le applicazioni conservano $K$, e sono automorfismi di $\mathbb{P}^2$ che si restringono ad automorfismi di $K$. La potenza $\alpha^k$ moltiplica le coordinate per $\zeta^k$, $\zeta^{4k}$ e $\zeta^{2k}$. Per $k \not\equiv 0 \pmod 7$ questi tre numeri sono distinti, quindi $\alpha^k \ne 1$, e i suoi punti fissi in $\mathbb{P}^2$ sono gli autospazi $(1 : 0 : 0)$, $(0 : 1 : 0)$ e $(0 : 0 : 1)$, che appartengono a $K$. Inoltre, $\beta \alpha \beta^{-1} (x : y : z) = \beta (\zeta z : \zeta^4 x : \zeta^2 y) = (\zeta^4 x : \zeta^2 y : \zeta z)$, e questa è $\alpha^4$, poiché $\zeta^{16} = \zeta^2$ e $\zeta^8 = \zeta$. Quindi $\langle \alpha \rangle$ è normale in $\langle \alpha, \beta \rangle$, che ha ordine $7 \cdot 3 = 21$.

I tre punti fissi di $\alpha$ hanno stabilizzatore $\langle \alpha \rangle$, di ordine $7$, e gli altri punti hanno stabilizzatore banale. Quindi l'@eq:brc-quotient-rh dà $4 = 7 (2h - 2 + 3 \cdot \frac{6}{7}) = 14 h + 4$, e $h = 0$. I punti fissi di $\beta$ sono i punti con $(y, z, x) = \lambda (x, y, z)$, cioè $(1 : \lambda : \lambda^2)$ con $\lambda^3 = 1$. Poiché $F(1, \lambda, \lambda^2) = \lambda + \lambda^5 + \lambda^6$, che vale $3$ per $\lambda = 1$ e $0$ per $\lambda = e^{\pm 2 \pi i / 3}$, due di essi appartengono a $K$. Quindi $4 = 3 (2h - 2 + 2 \cdot \frac{2}{3}) = 6 h - 2$, e $h = 1$.
:::

::: lean prop:brc-klein-automorphisms
:::

Il gruppo di ordine $21$ è un sottogruppo del gruppo di tutti gli automorfismi di $K$. Klein dimostrò che questo gruppo ha ordine $168$ ed è isomorfo a $\operatorname{PSL}(2, \mathbb{F}_7)$ [@klein1879; @elkies1999], fatto che enunciamo senza dimostrazione. Poiché $168 = 84 (3 - 1)$, la quartica di Klein raggiunge la maggiorazione di Hurwitz, e per il @thm:brc-hurwitz-bound il suo quoziente è $\mathbb{P}^1$ con segnatura $(0; 2, 3, 7)$.

::: check chk:brc-quotients
1. Dimostra che $z \mapsto i z$ è un automorfismo di $\mathbb{C} / (\mathbb{Z} + i \mathbb{Z})$, trova i suoi punti fissi e gli stabilizzatori, e la segnatura del quoziente.
2. Trova la segnatura dell'azione di $\langle \iota \rangle$ sulla superficie $y^2 = x^5 - 1$, e dell'applicazione $(x, y) \mapsto (\zeta_5 x, y)$ con $\zeta_5 = e^{2 \pi i / 5}$.
3. Un gruppo $G$ agisce su una superficie di genere $g \ge 2$ con $h = 0$ e $r = 4$. Dimostra che $|G| \le 12 (g - 1)$.
:::
