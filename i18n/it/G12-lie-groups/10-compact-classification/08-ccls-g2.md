---
title: Gli ottonioni e il gruppo G2
source: content/G12-lie-groups/10-compact-classification/08-ccls-g2.md
source_hash: "d9a7ddab"
translator: agent
reviewed_by: ""
---

Il più piccolo gruppo eccezionale ha dimensione $14$. Possiamo costruirlo senza algebre di Lie: è il gruppo delle simmetrie di un prodotto su $\mathbb{R}^8$. I numeri complessi sono coppie di numeri reali, e i quaternioni sono coppie di numeri complessi. Raddoppiamo ancora una volta.

::: definition def:ccls-octonions (Ottonioni)
Gli **ottonioni** sono lo spazio vettoriale reale $\mathbb{O} = \mathbb{H} \times \mathbb{H}$ con il prodotto
$$ (a, b)(c, d) = (ac - \bar db, \; da + b\bar c) . $$ {#eq:ccls-octonion-product}
Il coniugato di $x = (a, b)$ è $\bar x = (\bar a, -b)$, e la sua norma è $N(x) = |a|^2 + |b|^2$.
:::

::: lean def:ccls-octonions
:::

Scrivi $a$ per $(a, 0)$, e $\ell = (0, 1)$. Allora $(a, b) = a + b\ell$, e l'@eq:ccls-octonion-product dice che per $a, b \in \mathbb{H}$
$$ a(b\ell) = (ba)\ell , \qquad (a\ell)b = (a\bar b)\ell , \qquad (a\ell)(b\ell) = -\bar ba . $$ {#eq:ccls-octonion-rules}
Siano $e_1, e_2, e_3$ i quaternioni $i, j, k$, e siano $e_4 = \ell$, $e_5 = i\ell$, $e_6 = j\ell$, $e_7 = k\ell$. Ogni $e_i$ ha quadrato $-1$, e quelli diversi anticommutano. Gli altri prodotti sono nella @fig:ccls-fano.

::: figure fig:ccls-fano {fig=g12-ccls-fano width=0.6}
I prodotti delle sette unità. Le sette rette, una delle quali disegnata come una circonferenza, sono le terne $(1,2,3)$, $(1,4,5)$, $(1,7,6)$, $(2,4,6)$, $(2,5,7)$, $(3,4,7)$ e $(3,6,5)$. Per due punti $i$, $j$ che si seguono lungo le frecce, $e_ie_j$ è la terza unità della retta. Contro le frecce è l'opposto di quella unità.
:::

::: pitfall pit:ccls-not-associative (Il prodotto non è associativo)
Dalla figura, $(e_1e_2)e_4 = e_3e_4 = e_7$, ma $e_1(e_2e_4) = e_1e_6 = -e_7$. Quindi le parentesi contano.
:::

Una regola più debole sopravvive. Sia $\langle\ , \ \rangle$ il prodotto scalare standard su $\mathbb{O} = \mathbb{R}^8$, quindi $N(x) = \langle x, x\rangle$. Un ottonione è immaginario se è ortogonale a $1$, cioè se $\bar x = -x$.

::: lemma lem:ccls-octonion-rules (Regole per gli ottonioni) {lean="none: this library has stated only part 1, on the norm and the conjugate of a product"}
Per tutti $x, y, z \in \mathbb{O}$:

1. $N(xy) = N(x)N(y)$ e $\overline{xy} = \bar y\bar x$;
2. $\langle xy, z\rangle = \langle y, \bar xz\rangle$, e $\bar x(xy) = N(x)y = (yx)\bar x$;
3. se $x$ e $y$ sono immaginari e ortogonali, allora $xy = -yx$ è immaginario e ortogonale a $x$ e $y$, e $x(yz) = -y(xz)$.
:::

::: proof
*Parte 1.* Per $x = (a, b)$ e $y = (c, d)$ i termini misti in $N(xy)$ sono $-2\operatorname{Re}(ac\,\bar bd)$ e $2\operatorname{Re}(da\,c\bar b)$. La parte reale di un prodotto di quaternioni non cambia se spostiamo l'ultimo fattore in testa. Quindi i due termini si cancellano, e il resto è $(|a|^2 + |b|^2)(|c|^2 + |d|^2)$. Inoltre $\bar y\bar x = (\bar c, -d)(\bar a, -b) = (\bar c\bar a - \bar bd, -b\bar c - da) = \overline{xy}$.

*Parte 2.* Se sostituiamo $x$ e $y$ in $N(xy) = N(x)N(y)$ con somme e confrontiamo i termini misti, otteniamo $\langle xy, x'y'\rangle + \langle x'y, xy'\rangle = 2\langle x, x'\rangle\langle y, y'\rangle$. Per $x' = 1$ questo dà $\langle xy, y'\rangle = \langle y, (2\langle x, 1\rangle - x)y'\rangle$, e $2\langle x, 1\rangle - x = \bar x$. Per $x' = x$ otteniamo $\langle\bar x(xy), y'\rangle = \langle xy, xy'\rangle = N(x)\langle y, y'\rangle$ per ogni $y'$. L'altra equazione segue per coniugazione.

*Parte 3.* Se sostituiamo $x$ con $x + y$ in $\bar x(xz) = N(x)z$, i termini misti danno
$$ \bar x(yz) + \bar y(xz) = 2\langle x, y\rangle z . $$ {#eq:ccls-polar}
Per $x$ e $y$ immaginari ortogonali questa è $x(yz) = -y(xz)$, e con $z = 1$ si ha $xy = -yx$. Per la parte 2 abbiamo $\langle xy, 1\rangle = \langle y, \bar x\rangle = 0$ e $\langle xy, x\rangle = \langle y, N(x)\rangle = 0$, e lo stesso vale per $y$ perché $xy = -yx$.
:::

## Simmetrie

Un automorfismo di $\mathbb{O}$ è un'applicazione lineare reale biiettiva $g$ tale che $g(xy) = g(x)g(y)$. Quanti ce ne sono? Gli ottonioni immaginari ortonormali $u$, $v$, $w$ formano una terna base se $w$ è ortogonale anche a $uv$. Per esempio $(e_1, e_2, e_4)$ è una terna base.

::: lemma lem:ccls-basic-triples (Terne base) {lean="none: the proof is long and is left to a later pass"}
Per ogni terna base $(u, v, w)$ esiste esattamente un automorfismo $g$ di $\mathbb{O}$ con $g(e_1) = u$, $g(e_2) = v$ e $g(e_4) = w$.
:::

::: proof
I prodotti di $e_1, e_2, e_4$ danno tutte le unità, quindi c'è al più un $g$. Sia $B$ lo spazio generato da $1, u, v, uv$. Per il @lem:ccls-octonion-rules abbiamo $u^2 = v^2 = (uv)^2 = -1$, $uv = -vu$, $u(uv) = -v$ e $(uv)v = -u$. Queste sono le regole di $i, j, k$. Quindi esiste un isomorfismo $a \mapsto a'$ da $\mathbb{H}$ a $B$ con $i' = u$ e $j' = v$. Per $b, c \in B$ abbiamo $\langle bw, c\rangle = \langle w, \bar bc\rangle = 0$, quindi $Bw$ è ortogonale a $B$. Quindi $g(a + b\ell) = a' + b'w$ è un'applicazione lineare biiettiva. Conserva i prodotti se l'@eq:ccls-octonion-rules vale per $w$ al posto di $\ell$, e per $a, b \in B$.

Innanzitutto, $wb = \bar bw$ per $b \in B$, perché $w$ commuta con $1$ e anticommuta con $u, v, uv$. Per la prima regola sia $a$ immaginario, dato che la regola vale per $a$ reale. Per la parte 3 del lemma $a(bw) = a(w\bar b) = -w(a\bar b) = -(b\bar a)w = (ba)w$. Il coniugato di $bw$ è $-bw$. Quindi la coniugazione trasforma la prima regola in $(bw)\bar a = (ba)w$, che è la seconda regola. Per la terza usiamo l'@eq:ccls-polar con $x = -aw$, $y = w$ e $z = b$. Dà $(aw)(wb) = -w((aw)b) - 2\operatorname{Re}(a)b$. Per la seconda regola $(aw)b = (a\bar b)w = w(b\bar a)$, e $w(w(b\bar a)) = -b\bar a$. Quindi $(aw)(wb) = b(\bar a - 2\operatorname{Re}a) = -ba$. Con $\bar b$ al posto di $b$ otteniamo $(aw)(bw) = -\bar ba$.
:::

Quindi il gruppo è grande quanto l'insieme delle terne base. Possiamo calcolarne la dimensione: $u$ sta su una sfera $S^6$, poi $v$ su una sfera $S^5$, e $w$ su una sfera $S^3$. Questo dà $6 + 5 + 3 = 14$.

::: theorem thm:ccls-g2 (Il gruppo $G_2$) {lean="none: the statement uses the Lie group structure of the automorphism group of the octonions, which this library has not defined yet"}
Il gruppo $\operatorname{Aut}(\mathbb{O})$ è un gruppo di Lie compatto, connesso e semplicemente connesso di dimensione $14$ con centro banale. Il suo sistema di radici ha tipo $G_2$. Agisce transitivamente sulla sfera unitaria $S^6$ degli ottonioni immaginari, e il sottogruppo che fissa un punto di $S^6$ è isomorfo a $SU(3)$.
:::

::: proof
Il piano è il seguente. Mostriamo che il gruppo è chiuso in $O(7)$, troviamo il sottogruppo di un punto, e deduciamo tutto il resto dalla sfera $S^6$.

*Un sottogruppo chiuso di $O(7)$.* Sia $x = r + y$ con $r$ reale e $y$ immaginario. Allora $x^2 = r^2 - N(y) + 2ry$. Quindi $x$ è immaginario esattamente quando $x^2$ è un numero reale $\le 0$. Un automorfismo $g$ fissa $1$, quindi conserva lo spazio degli ottonioni immaginari, e lì $N(y) = -y^2$. Quindi $g$ agisce su $\mathbb{R}^7$ come un'applicazione ortogonale. Le equazioni $g(xy) = g(x)g(y)$ sono condizioni chiuse. Quindi $G = \operatorname{Aut}(\mathbb{O})$ è un gruppo di Lie compatto (@thm:gsub-closed-subgroup). Ogni vettore unità $u \in S^6$ appartiene a una terna base, quindi $G$ agisce transitivamente su $S^6$.

*Il sottogruppo $G_u$ che fissa $u$.* Sia $E$ lo spazio ortogonale a $1$ e $u$, di dimensione $6$. Per il @lem:ccls-octonion-rules l'applicazione $x \mapsto ux$ conserva le lunghezze, manda $E$ in se stesso e ha quadrato $-1$. Quindi $E$ è uno spazio vettoriale complesso di dimensione $3$, in cui $i$ agisce con $u$. Ha il prodotto scalare hermitiano $h(x, y) = \langle x, y\rangle + i\langle x, uy\rangle$, lineare in $x$. Un elemento di $G_u$ conserva $h$. Affermazione: il suo determinante è $1$. Per $v, w \in E$ sia $v \times w$ la proiezione ortogonale di $vw$ su $E$. Allora $v \times w = -w \times v$, e $u(vw) = -v(uw)$ mostra che questo prodotto è semilineare coniugato in $w$, e quindi anche in $v$. Così $\omega(z, v, w) = h(z, v \times w)$ è lineare complessa in tutte e tre le variabili. È $0$ per $v = w$. Per $z = v$ è $0$ anche, perché $\langle v, vw\rangle = N(v)\langle 1, w\rangle = 0$ e $\langle v, u(vw)\rangle = -N(v)\langle 1, uw\rangle = 0$. Quindi $\omega$ è una forma alternante di grado $3$ su $E \cong \mathbb{C}^3$. Non è $0$: per una terna base $(u, v, w)$ il prodotto $vw$ sta in $E$, e $\omega(vw, v, w) = N(vw) = 1$. Un elemento $g \in G_u$ conserva $\omega$ e lo moltiplica per $\det g$. Quindi $\det g = 1$, e $G_u$ è un sottogruppo di $SU(E)$.

Una coppia $v, w$ di vettori unità in $E$ ha $h(v, w) = 0$ esattamente quando $(u, v, w)$ è una terna base. Per il @lem:ccls-basic-triples esattamente un elemento di $G_u$ porta una tale coppia in un'altra. Lo stesso vale per $SU(E)$, perché il determinante fissa l'immagine del terzo vettore. Poiché $G_u \subseteq SU(E)$, i due gruppi sono uguali.

*La topologia.* Per la @prop:gsub-orbit $G/G_u$ è diffeomorfo a $S^6$. Quindi $\dim G = 8 + 6 = 14$. Le orbite della componente dell'identità di $G$ su $S^6$ sono aperte, quindi anche questa componente agisce transitivamente. Poiché $G_u$ è connesso, $G$ è connesso. La successione esatta $\pi_1(SU(3)) \to \pi_1(G) \to \pi_1(S^6)$ del @thm:gsub-exact-sequence mostra che $\pi_1(G) = 0$.

*Le radici.* Sia $T$ un toro massimale di $G_u \cong SU(3)$, con i pesi $\theta_1, \theta_2, \theta_3$ su $E$, dove $\theta_1 + \theta_2 + \theta_3 = 0$. Su $\mathbb{R}^7$ solo i multipli di $u$ sono fissi da $T$. Quindi un elemento di $G$ che commuta con $T$ porta $u$ in $\pm u$. Poiché $Z_G(T)$ è connesso (@thm:mtor-centralizer), esso fissa $u$. Quindi $Z_G(T)$ è il centralizzatore di $T$ in $SU(3)$, che è $T$, e $T$ è un toro massimale di $G$. Il rango è $2$, e ci sono $14 - 2 = 12$ radici. $G$ è semisemplice per il @cor:ccls-semisimple. Per il @thm:rsys-rank-two l'unico sistema di radici di rango $2$ con $12$ radici è $G_2$. Il centro è banale per la @prop:ccls-centers.
:::

Le radici sono facili da scrivere. Sei di esse sono le radici $\theta_j - \theta_k$ di $SU(3)$. Le altre sono i pesi di $T$ sullo spazio tangente $E$ di $S^6$ in $u$, che sono $\pm\theta_1, \pm\theta_2, \pm\theta_3$ (@fig:ccls-g2).

::: figure fig:ccls-g2 {fig=g12-ccls-g2 width=1.0}
A sinistra: le $12$ radici di $G_2$. Le sei radici lunghe sono le radici del sottogruppo $SU(3)$ che fissa $u$. Le sei radici corte sono i pesi sullo spazio tangente di $S^6$. A destra: i sette pesi $0, \pm\theta_j$ sugli ottonioni immaginari.
:::

Questo dimostra senza il teorema di Serre che esiste un'algebra di Lie complessa semplice di tipo $G_2$: è $\mathfrak{g}_{\mathbb{C}}$. L'algebra di Lie $\mathfrak{g}$ di $\operatorname{Aut}(\mathbb{O})$ è costituita dalle derivazioni di $\mathbb{O}$, ovvero le applicazioni lineari $D$ tali che $D(xy) = D(x)y + xD(y)$. Anche gli altri gruppi eccezionali sono legati agli ottoni, ma in modo meno diretto [@baez2002].

::: check chk:ccls-g2
1. Calcola $(e_2e_5)e_3$ e $e_2(e_5e_3)$.
2. Perché $\operatorname{Aut}(\mathbb{H}) \cong SO(3)$ è connesso? Cosa sostituisce le terne base?
3. Quale sottogruppo di $G_2$ fissa sia $e_1$ sia $e_2$?
4. Quanti elementi di $S^6$ fissa il toro massimale $T$ di $G_u$?
:::
