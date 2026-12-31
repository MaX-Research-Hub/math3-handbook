---
title: Risposte e soluzioni
source: content/G12-lie-groups/04-lie-correspondence/solutions.md
source_hash: "0ff5e29d"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:lcor-opening
1. Il quaternione è $\cos(\theta/2) + \sin(\theta/2)\mathbf{n}$. Per $\theta = 6\pi$ si ha $\cos 3\pi = -1$. Un numero dispari di giri completi termina in $-1$.
2. Solo l'omomorfismo $q \mapsto I$. Ha differenziale $0$, e $SU(2)$ è connesso, quindi non ce n'è un altro.
3. Per gli interi $c$. Un omomorfismo con questo differenziale manda $e^{ix}$ in $e^{icx}$. Per $x = 2\pi$ questo dà $e^{2\pi ic} = 1$, quindi $c \in \mathbb{Z}$. Viceversa $z \mapsto z^c$ è un omomorfismo per ogni intero $c$.
:::

::: answer chk:lcor-subgroups
1. Il gruppo $SL(n, \mathbb{R})$. È un sottogruppo di Lie connesso (@prop:gliea-connected) con l'algebra $\mathfrak{sl}(n, \mathbb{R})$ e per la parte 2 del @thm:lcor-subgroup ce n'è solo uno.
2. $H_1 \subseteq H_2$, poiché $\exp \mathfrak{h}_1 \subseteq \exp \mathfrak{h}_2$. L'applicazione esponenziale di $H_2$ è la restrizione di $\exp$. Quindi $H_1$ è anche il sottogruppo di Lie connesso di $H_2$ con l'algebra $\mathfrak{h}_1$.
3. Nel passo 1, dove $X * Y$ è una serie di parentesi di $X$ e $Y$ e quindi sta in $\mathfrak{h}$. I cambi di carta e il prodotto usano questo fatto. Il passo 4 lo usa di nuovo per $\operatorname{Ad}(\exp Z)\mathfrak{h} = \mathfrak{h}$.
:::

::: answer chk:lcor-universal-cover
1. Il gruppo è $\mathbb{R}^n$ con la proiezione $\mathbb{R}^n \to \mathbb{R}^n/\mathbb{Z}^n$ e il nucleo è $\mathbb{Z}^n$.
2. Il gruppo deve essere connesso. Il rivestimento universale di G5 esiste per gli spazi connessi per archi. La dimostrazione usa inoltre che il rivestimento sia connesso ogni volta che confronta due sollevamenti.
3. No. Lo spazio ha il tipo di omotopia della figura a otto e il gruppo fondamentale della figura a otto non è abeliano (@ex:svk-figure-eight). Per la @prop:lcor-pi1-abelian questo non può accadere per un gruppo di Lie.
:::

::: answer chk:lcor-integrate
1. Solo quello banale. Il differenziale $\varphi$ soddisfa $\varphi([X, Y]) = [\varphi(X), \varphi(Y)] = 0$, perché $\mathfrak{h}$ è abeliano. Poiché $\mathfrak{g} = [\mathfrak{g}, \mathfrak{g}]$, si ha $\varphi = 0$.
2. Sia $G = H = \mathbb{R}/\mathbb{Z}$ e $\varphi(x) = \sqrt2 \, x$. Allora $K$ è la retta di pendenza $\sqrt2$ passante per $(0, 0)$ sul toro $G \times H$. È densa e non chiusa.
3. La velocità a sinistra di $\gamma$ è $2\pi i$. Quindi $h^{-1}h' = 2\pi ic$ e $h(t) = e^{2\pi ict}$. Il laccio $\gamma$ genera $\pi_1(U(1))$. Quindi $\varphi$ si integra esattamente quando $h(1) = e^{2\pi ic} = 1$, cioè $c \in \mathbb{Z}$.
:::

::: answer chk:lcor-third
1. Quello semplicemente connesso è $\mathbb{R}$. I suoi sottogruppi discreti sono $a\mathbb{Z}$ con $a \ge 0$, e $x \mapsto x/a$ manda $a\mathbb{Z}$ in $\mathbb{Z}$ per $a > 0$. Quindi i gruppi sono $\mathbb{R}$ e $\mathbb{R}/\mathbb{Z} \cong U(1)$.
2. In $[\mathfrak{g}, \mathfrak{g}] \ne \mathfrak{g}$, che dà l'ideale $\mathfrak{n}$ di codimensione $1$. L'ideale è di nuovo risolubile, quindi l'induzione può continuare.
3. Sì. Il nucleo di $\operatorname{Ad} \colon G \to GL(\mathfrak{g})$ è il centro del gruppo connesso $G$ (@cor:gliea-center). Quindi $\operatorname{Ad}$ è iniettivo e $G$ è isomorfo a un sottogruppo di Lie di $GL(\mathfrak{g})$.
:::

::: answer chk:lcor-spin
1. Gli elementi sono $(i, i)$ e $(-i, -i)$. L'applicazione fissa $1$ e $i$. Manda $j$ in $ij\bar i = -iji = -j$ e $k$ in $-k$.
2. No. Tutti e due hanno l'algebra $\mathfrak{so}(4)$, e l'@ex:lcor-so4-groups mostra che non sono isomorfi.
3. Le due matrici $\operatorname{diag}(e, e^{-1})$ e $-\operatorname{diag}(e, e^{-1})$.
:::

::: answer chk:lcor-not-matrix
1. Che sia semplicemente connesso. Solo per questa ragione $\varphi_{\mathbb{C}}$ è integrabile.
2. Sì. È $SU(n) \times \mathbb{R}$ per l'@ex:lcor-un-cover. La coppia $(A, t)$ va nella matrice a blocchi con blocchi $A$ e $\begin{pmatrix} 1 & t \\ 0 & 1 \end{pmatrix}$.
3. Sì. L'algebra è $\mathfrak{sl}(2, \mathbb{R})$, che è fatta di matrici.
:::

::: answer chk:lcor-unitary-trick
1. I due passaggi che portano dall'algebra al gruppo: da $\mathfrak{su}(n)$ a $SU(n)$, e da $\mathfrak{sl}(n, \mathbb{C})$ a $SL(n, \mathbb{C})$. Gli altri passaggi richiedono solo che i gruppi siano connessi.
2. Sì. Sia $F$ una rappresentazione continua di $U(1)$ con $dF(i) = iB$. Allora $e^{2\pi iB} = I$, quindi $B$ è diagonalizzabile con autovalori interi. Quindi $F$ è una somma di applicazioni $z \mapsto z^k$ con $k \in \mathbb{Z}$, e queste si estendono a $\mathbb{C}^\times$. L'estensione è unica, perché il suo differenziale è lineare complesso. Per le algebre l'enunciato è falso: $ix \mapsto icx$ si integra solo per $c \in \mathbb{Z}$.
3. $V_0$, $V_2$ e $V_4$, di dimensioni $1$, $3$ e $5$.
:::

::: answer chk:lcor-computing
1. A $\cos 540° + \sin 540° \, \mathbf{n} = -1$, poiché si tratta di tre giri completi.
2. Il vettore $(a + d, c - b)$ è $(2, -2)$. Quindi $\theta = -45°$.
3. È $0$. Per una matrice $g$ simmetrica definita positiva si ha $g = R(0)g$, quindi $\theta = 0$ sempre.
:::

## Esercizi

::: solution exr:lcor-so3-groups
Il gruppo semplicemente connesso è $SU(2)$ e il suo centro è $\{1, -1\}$ (@ex:gliea-center-sun). Questo gruppo ha i due sottogruppi $\{1\}$ e $\{1, -1\}$. Per il @cor:lcor-equivalence i gruppi sono $SU(2)$ e $SU(2)/\{1, -1\} \cong SO(3)$. Non sono isomorfi, perché i loro gruppi fondamentali hanno uno e due elementi.
:::

::: solution exr:lcor-spin4-kernel
Due coppie danno la stessa applicazione esattamente quando differiscono per il fattore $(1, 1)$ oppure $(-1, -1)$. Quindi basta trovare una coppia per ogni applicazione.

La coppia $(1, -1)$ dà $x \mapsto -x$, e lo fa anche $(-1, 1)$. Poiché $\overline{(\bar p)} = p$, la coppia $(\bar p, \bar p)$ dà $x \mapsto \bar pxp$, e lo fa anche $(-\bar p, -\bar p)$. La coppia $(p, q)$ fissa $1$ esattamente quando $p\bar q = 1$, cioè $p = q$.
:::

::: solution exr:lcor-abelian-groups
Il gruppo semplicemente connesso è $\mathbb{R}^n$ con l'addizione. È il proprio centro. Un sottogruppo discreto è $\Gamma = \mathbb{Z}v_1 + \dots + \mathbb{Z}v_k$ con vettori linearmente indipendenti (@lem:gexp-discrete). Un automorfismo lineare di $\mathbb{R}^n$ manda $v_1, \dots, v_k$ nei primi $k$ vettori della base standard. Quindi per il @cor:lcor-equivalence il gruppo è isomorfo a $\mathbb{R}^n/(\mathbb{Z}^k \times \{0\}) = (\mathbb{R}/\mathbb{Z})^k \times \mathbb{R}^{n - k}$, con $0 \le k \le n$. Un gruppo abeliano connesso ha un'algebra abeliana, quindi questi sono tutti.

Non sono isomorfi per valori diversi di $k$, perché il gruppo fondamentale è $\mathbb{Z}^k$. È di nuovo il @thm:gexp-abelian.
:::

::: solution exr:lcor-not-product
Prendi $K = \{(q, q) : q \in SU(2)\}$. È chiuso, poiché è l'insieme dei punti in cui le due coordinate sono uguali. È connesso come immagine di $SU(2)$. Se $K = H_1 \times H_2$, allora $H_1$ e $H_2$ sono le immagini di $K$ con le due proiezioni, quindi tutti e due sono $SU(2)$. Ma $(1, -1) \notin K$. L'algebra di Lie è $\{(X, X) : X \in \mathfrak{su}(2)\}$.
:::

::: solution exr:lcor-so3-su2
Sia $F \colon SO(3) \to SU(2)$ un omomorfismo. Il nucleo di $dF_I$ è un ideale di $\mathfrak{so}(3)$, che è semplice. Se fosse tutto $\mathfrak{so}(3)$, allora $dF_I = 0$ e $F$ sarebbe banale, poiché $SO(3)$ è connesso.

Supponi che il nucleo sia $0$. Allora $dF_I$ è biiettiva, perché tutte e due le dimensioni sono $3$. Il gruppo $SU(2)$ è semplicemente connesso, quindi $F$ è un isomorfismo per il @lem:lcor-covering-hom. Questo è falso, poiché $\pi_1(SO(3))$ ha due elementi.
:::

::: solution exr:lcor-heisenberg-groups
La varietà di $\mathrm{Heis}$ è $\mathbb{R}^3$, quindi $\mathrm{Heis}$ è il gruppo semplicemente connesso. Per l'@eq:gliea-heisenberg gli elementi $(x, y, z)$ e $(x', y', z')$ commutano esattamente quando $xy' = x'y$. Quindi il centro è $\{(0, 0, z)\} \cong \mathbb{R}$. I suoi sottogruppi discreti sono $\{0\}$ e $\Gamma_c = \{(0, 0, cm) : m \in \mathbb{Z}\}$ con $c > 0$ (@lem:gexp-discrete).

Per $s \ne 0$ l'applicazione $(x, y, z) \mapsto (x, sy, sz)$ è un automorfismo di $\mathrm{Heis}$, perché $s(z + z' + xy') = sz + sz' + x(sy')$. Per $s = 1/c$ manda $\Gamma_c$ in $\Gamma_1$. Quindi per il @cor:lcor-equivalence ci sono due gruppi a meno di isomorfismo, $\mathrm{Heis}$ e $\mathrm{Heis}/\Gamma_1$. I loro gruppi fondamentali sono il gruppo banale e $\mathbb{Z}$.
:::

::: solution exr:lcor-derivation
Sia $\alpha_t(x, y, z) = (e^tx, e^{-t}y, z)$. È un omomorfismo, perché $(e^tx)(e^{-t}y') = xy'$, e $\alpha_{-t}$ è la sua inversa. Il suo differenziale in $e$ ha matrice $\operatorname{diag}(e^t, e^{-t}, 1) = e^{tD}$. Poiché $\mathrm{Heis}$ è connesso, non esiste altro automorfismo con questo differenziale.

In $\mathrm{Heis} \rtimes \mathbb{R}$ sia $(h, s)$ un elemento del centro. Commuta con $(e, s')$ esattamente quando $\alpha_{s'}(h) = h$. Per ogni $s'$ questo dà $h = (0, 0, z)$. Allora $h$ è centrale in $\mathrm{Heis}$, e $(h, s)$ commuta con $(h', 0)$ esattamente quando $\alpha_s(h') = h'$. Per ogni $h'$ questo dà $s = 0$. Quindi il centro è $\{((0, 0, z), 0) : z \in \mathbb{R}\} \cong \mathbb{R}$.
:::

::: solution exr:lcor-light-cone
1\. Una matrice $X$ con $X^* = X$, $\det X = 0$ e $\operatorname{tr} X > 0$ ha autovalori $0$ e $\lambda = \operatorname{tr} X > 0$. Sia $u$ un autovettore unitario relativo a $\lambda$. Allora $X = \lambda uu^* = vv^*$ con $v = \sqrt\lambda \, u$. Viceversa $vv^*$ ha rango $1$ e traccia $|v|^2 > 0$. Se $vv^* = ww^*$, allora le immagini coincidono, quindi $w = cv$, e $|c|^2vv^* = vv^*$ dà $|c| = 1$. Viceversa $w = cv$ con $|c| = 1$ dà $ww^* = vv^*$.

2\. Una retta isotropa contiene esattamente una tra $X$ e $-X$ con traccia positiva, poiché la traccia di $X \ne 0$ è il suo autovalore non nullo. Quindi le rette isotrope corrispondono alle rette complesse $\mathbb{C}v$ in $\mathbb{C}^2$, e queste ai numeri $\zeta = v_1/v_2$. Vale $A(vv^*)A^* = (Av)(Av)^*$. Quindi per $A = \begin{pmatrix} a & b \\ c & d \end{pmatrix}$ l'azione è
$$ \zeta \mapsto \frac{a\zeta + b}{c\zeta + d} , \qquad \infty \mapsto \frac{a}{c} , $$
dove una frazione con denominatore $0$ è $\infty$.

3\. Un elemento $A$ del nucleo fissa ogni retta isotropa, quindi manda ogni retta complessa in $\mathbb{C}^2$ in se stessa. Quindi $A = cI$ e $c^2 = \det A = 1$. Sia $I$ che $-I$ stanno nel nucleo.
:::

::: solution exr:lcor-wedge
1\. Gli elementi di grado $2$ soddisfano $\omega \wedge \eta = \eta \wedge \omega$, quindi $B$ è simmetrica. Sia $e_{ij} = e_i \wedge e_j$. Allora
$$ B(e_{12}, e_{34}) = 1 , \quad B(e_{13}, e_{24}) = -1 , \quad B(e_{14}, e_{23}) = 1 , $$
e tutti gli altri prodotti di due elementi della base distinti, e tutti i $B(e_{ij}, e_{ij})$, sono uguali a $0$. Quindi $B$ è non degenere. Una matrice $A$ agisce su $\Lambda^4\mathbb{C}^4$ con $\det A$. Quindi $B(A\omega, A\eta) = \det A \cdot B(\omega, \eta)$, e $SL(4, \mathbb{C})$ lascia invariata $B$.

2\. Nello spazio reale $\Lambda^2\mathbb{R}^4$ ognuna delle tre coppie genera un piano su cui $B$ ha un segno più e un segno meno: prendi $e_{12} \pm e_{34}$, e così via. Quindi $B$ ha segnatura $(3, 3)$. Il gruppo $SL(4, \mathbb{R})$ è connesso, quindi va in $SO(3, 3)_0$. Se $A$ agisce come l'identità, allora $(Au) \wedge (Av) = u \wedge v$ per ogni $u$ e $v$. Quindi $A$ manda in sé ogni piano, e anche ogni retta, che è intersezione di due piani. Quindi $A = cI$, e $c^2 = 1$. Quindi il nucleo è $\{I, -I\}$ e il differenziale è iniettivo (@prop:gliea-constant-rank). Tutte e due le dimensioni sono $15$. Per il @lem:lcor-covering-hom l'applicazione è suriettiva.
:::

::: solution exr:lcor-un-characters
L'algebra $\mathfrak{u}(1)$ è abeliana, quindi $\varphi$ è $0$ su tutti i commutatori. Mostriamo che $\varphi$ è $0$ su $\mathfrak{su}(n)$. Per $n = 1$ questa algebra è $0$. Per $n \ge 2$ l'algebra $\mathfrak{sl}(n, \mathbb{C})$ è semisemplice (@ex:kill-semisimple), quindi è generata dai suoi commutatori (@cor:kill-ideals). È $\mathfrak{su}(n) + i \, \mathfrak{su}(n)$ (@eq:gliea-skew-hermitian), e i suoi commutatori stanno nella somma di $[\mathfrak{su}(n), \mathfrak{su}(n)]$ e $i[\mathfrak{su}(n), \mathfrak{su}(n)]$. Quindi $\mathfrak{su}(n) = [\mathfrak{su}(n), \mathfrak{su}(n)]$, e $\varphi$ è $0$ lì. La traccia manda $\mathfrak{u}(n)$ su $i\mathbb{R}$ con nucleo $\mathfrak{su}(n)$. Quindi $\varphi = c \operatorname{tr}$ con $c \in \mathbb{R}$, e ognuna di queste applicazioni è un omomorfismo.

Il laccio $\gamma(t) = \operatorname{diag}(e^{2\pi it}, 1, \dots, 1)$ è $\exp(tX)$ con $X = \operatorname{diag}(2\pi i, 0, \dots, 0)$. Se $F$ è un omomorfismo con differenziale $\varphi$, allora $F(\gamma(t)) = e^{t\varphi(X)} = e^{2\pi ict}$. Per $t = 1$ ottieni $e^{2\pi ic} = 1$. Quindi $\varphi$ si integra sul laccio esattamente quando $c \in \mathbb{Z}$, e questa condizione è necessaria. È anche sufficiente: per $c \in \mathbb{Z}$ l'omomorfismo $F(A) = (\det A)^c$ ha differenziale $c \operatorname{tr}$. Gli omomorfismi $U(n) \to U(1)$ sono quindi le potenze $\det^c$ con $c \in \mathbb{Z}$.
:::

::: solution exr:lcor-su2-gl2r
Sia $F$ un omomorfismo continuo. È liscio (@thm:gexp-continuous-smooth). Sia $\varphi \colon \mathfrak{su}(2) \to \mathfrak{gl}(2, \mathbb{R})$ il suo differenziale. Poiché $\mathfrak{su}(2)$ è semplice, è generato da parentesi e $\ker \varphi$ è $0$ oppure tutto $\mathfrak{su}(2)$. La traccia di un commutatore è $0$, quindi l'immagine di $\varphi$ sta in $\mathfrak{sl}(2, \mathbb{R})$. Se $\ker \varphi = 0$, allora $\varphi$ è un isomorfismo da $\mathfrak{su}(2)$ a $\mathfrak{sl}(2, \mathbb{R})$, perché tutte e due hanno dimensione $3$. Questo contraddice la @prop:gliea-two-real-forms. Quindi $\varphi = 0$ e $F$ è banale perché $SU(2)$ è connesso.
:::

::: solution exr:lcor-center-sl2
Identifica l'algebra di $\widetilde G$ con $\mathfrak{sl}(2, \mathbb{R})$ con $dp$. Allora $\operatorname{Ad}(x) = \operatorname{Ad}(p(x))$ per $x \in \widetilde G$, perché $p \circ C_x = C_{p(x)} \circ p$. Il centro di un gruppo connesso è il nucleo di $\operatorname{Ad}$ (per il @cor:gliea-center). Quindi $Z(\widetilde G) = p^{-1}(Z(SL(2, \mathbb{R})))$. Una matrice che commuta con tutte le matrici di $SL(2, \mathbb{R})$ commuta con $\operatorname{diag}(2, \frac12)$ e con $R(\pi/2)$. Quindi è della forma $cI$ e $c^2 = 1$. Quindi $Z(\widetilde G) = p^{-1}(\{I, -I\})$.

Sia $r \colon \mathbb{R} \to \widetilde G$ il sollevamento di $\theta \mapsto R(\theta)$ con $r(0) = \tilde e$. È un omomorfismo, l'integrale della stessa applicazione di algebre. Per la Sezione 4.7 il nucleo di $p$ è ciclico infinito con generatore $r(2\pi)$. Poiché $p(r(\pi)) = -I$, l'insieme $p^{-1}(-I)$ è $r(\pi)\ker p$. Quindi $Z(\widetilde G) = \ker p \cup r(\pi)\ker p$, e $r(\pi)^2 = r(2\pi)$. Quindi $r(\pi)$ genera $Z(\widetilde G)$. Ha ordine infinito, perché lo ha il suo quadrato. Il sottogruppo $\ker p$ è formato dalle potenze pari, quindi il suo indice è $2$.
:::

::: solution exr:lcor-automorphisms
*Il gruppo $\operatorname{Aut}(\mathfrak{g})$.* È l'insieme degli $a \in GL(\mathfrak{g})$ con $a[X, Y] = [aX, aY]$ per ogni $X$ e $Y$, quindi è un sottogruppo chiuso. Per il @thm:gsub-closed-subgroup è un gruppo di Lie, e la sua algebra è formata dai $D \in \mathfrak{gl}(\mathfrak{g})$ con $e^{tD} \in \operatorname{Aut}(\mathfrak{g})$ per ogni $t$. Se $D$ è un'applicazione di questo tipo, allora la derivata di $e^{tD}[X, Y] = [e^{tD}X, e^{tD}Y]$ in $t = 0$ mostra che $D$ è una derivazione. Viceversa, per una derivazione $D$ ogni $e^{tD}$ è un automorfismo, per il passo 1 della dimostrazione del @lem:lcor-semidirect. Quindi l'algebra è $\operatorname{Der}(\mathfrak{g})$.

*Il gruppo $\operatorname{Aut}(G)$.* Per la parte 3 del @cor:lcor-equivalence l'applicazione $f \mapsto df_e$ è un isomorfismo di gruppi da $\operatorname{Aut}(G)$ a $\operatorname{Aut}(\mathfrak{g})$. Dotiamo $\operatorname{Aut}(G)$ della struttura liscia per cui è un isomorfismo di gruppi di Lie. Allora $df_e$ è una funzione liscia di $f$. Il Passo 3 della dimostrazione del @lem:lcor-semidirect, con $\operatorname{Aut}(G)$ al posto di $H$ e $G$ al posto di $N$, mostra che $(f, g) \mapsto f(g)$ è liscia. Quel passo usa solo che $a_h$ è una funzione liscia di $h$ e che $N$ è connesso.
:::

::: solution exr:lcor-ideal-closed
Il quoziente $\mathfrak{g}/\mathfrak{n}$ è un'algebra di Lie. Per il @thm:lcor-lie-third esiste un gruppo semplicemente connesso $Q$ con questa algebra. Per un quoziente qualsiasi questo usa il teorema di Ado. Per il @thm:lcor-integrate la proiezione $\mathfrak{g} \to \mathfrak{g}/\mathfrak{n}$ si integra in un omomorfismo $F \colon G \to Q$. Il nucleo di $F$ è un sottogruppo normale chiuso con algebra $\mathfrak{n}$ (@prop:gliea-constant-rank). Sia $N$ la componente dell'identità di $\ker F$. È chiuso in $\ker F$ e quindi in $G$. È un sottogruppo di Lie connesso di $G$ con algebra $\mathfrak{n}$. Quindi è il sottogruppo del @thm:lcor-subgroup. Il coniugio per $g \in G$ è un omeomorfismo di $\ker F$ che fissa $e$, quindi manda $N$ in se stesso e $N$ è normale.

Nel toro $\mathbb{R}^2/\mathbb{Z}^2$ ogni sottospazio dell'algebra è un ideale. La retta $\mathbb{R}(1, \sqrt2)$ determina un sottogruppo denso, che non è chiuso.
:::

::: solution exr:lcor-heisenberg-not-matrix
Il gruppo $\mathrm{Heis}$ è un gruppo di matrici per l'@eq:gliea-heisenberg. Come nell'@exr:lcor-heisenberg-groups, sia $\Gamma = \{(0, 0, cm) : m \in \mathbb{Z}\}$ con $c > 0$. Sia $F \colon \mathrm{Heis}/\Gamma \to GL(n, \mathbb{C})$ un omomorfismo. Mostriamo che $F$ non è iniettiva. La dimostrazione non richiede che $F$ sia continua.

Scegli un numero primo $p > n$ e sia $u$ la classe di $(0, 0, c/p)$. Sta nel centro e $u^p$ è l'elemento neutro. Inoltre è il commutatore $xyx^{-1}y^{-1}$ delle classi $x$ di $(1, 0, 0)$ e $y$ di $(0, c/p, 0)$.

Supponi che $F(u) \ne I$. Poiché $F(u)^p = I$, la matrice $F(u)$ è diagonalizzabile e ha un autovalore $\zeta \ne 1$ con $\zeta^p = 1$. Sia $W$ il suo autospazio. Le matrici $F(x)$ e $F(y)$ commutano con $F(u)$, quindi mandano $W$ in sé. Su $W$ il commutatore di $F(x)$ e $F(y)$ ha determinante $1$. È anche $\zeta I$, con determinante $\zeta^{\dim W}$. Quindi $\zeta^{\dim W} = 1$ e $p$ divide $\dim W$. Ma $1 \le \dim W \le n < p$, e questa è e questa è una contraddizione.

Quindi $F(u) = I$. La classe $u$ non è l'elemento neutro, perché $0 < c/p < c$. Quindi $F$ non è iniettiva.
:::

::: solution exr:lcor-solvable-subgroups
Usiamo induzione su $\dim G$. Per la dimensione $0$ non c'è nulla da dimostrare. Sia $\dim G \ge 1$, sia $\mathfrak{h}$ una sottoalgebra di $\mathfrak{g}$ e sia $H$ il suo sottogruppo di Lie connesso.

*Il gruppo $G$.* Come nel caso 2 della dimostrazione del @thm:lcor-lie-third, sia $\mathfrak{n}$ un ideale di codimensione $1$ che contiene $[\mathfrak{g}, \mathfrak{g}]$. Sia $N$ il gruppo semplicemente connesso con algebra $\mathfrak{n}$. Il gruppo semplicemente connesso è unico, quindi possiamo prendere $G = N \rtimes \mathbb{R}$. L'insieme $N = \{(n, 0)\}$ è chiuso in $G$ e la sua algebra è risolubile.

*Caso 1: $\mathfrak{h} \subseteq \mathfrak{n}$.* Allora $H$ è un sottogruppo di Lie connesso di $N$. Per induzione è chiuso in $N$ e semplicemente connesso.

*Caso 2: $\mathfrak{h}$ non sta in $\mathfrak{n}$.* Scegli $y \in \mathfrak{h}$ la cui componente in $\mathbb{R}$ è $1$, e poni $\mathfrak{h}' = \mathfrak{h} \cap \mathfrak{n}$. Allora $\mathfrak{h} = \mathfrak{h}' \oplus \mathbb{R}y$, e $\mathfrak{h}'$ è un ideale di $\mathfrak{h}$. Sia $H'$ il sottogruppo di Lie connesso di $N$ con algebra $\mathfrak{h}'$. Per induzione è chiuso in $N$ e semplicemente connesso. In particolare è una sottovarietà regolare (la @prop:gsub-embedded-closed).

La proiezione $G \to \mathbb{R}$ è un omomorfismo, quindi $\exp ty = (c(t), t)$ con una curva liscia $c$ in $N$. L'applicazione
$$ \Psi \colon N \times \mathbb{R} \to G , \qquad \Psi(n, t) = n \exp ty = (n \, c(t), \, t) $$
è un diffeomorfismo, con inversa $(n, t) \mapsto (n \, c(t)^{-1}, t)$. Quindi $H'' = \Psi(H' \times \mathbb{R})$ è chiuso in $G$ e diffeomorfo a $H' \times \mathbb{R}$. È connesso e semplicemente connesso.

L'insieme $H''$ è un sottogruppo: $\operatorname{Ad}(\exp ty) = e^{t \operatorname{ad} y}$ manda l'ideale $\mathfrak{h}'$ di $\mathfrak{h}$ in se stesso, quindi $\exp ty$ normalizza $H'$. L'algebra di Lie del sottogruppo chiuso $H''$ contiene $\mathfrak{h}'$ e $y$, e la sua dimensione è $\dim \mathfrak{h}' + 1 = \dim \mathfrak{h}$. Quindi è $\mathfrak{h}$, e $H'' = H$ per il @thm:lcor-subgroup.
:::

::: solution exr:lcor-ten-paths
Il programma dà
$$ 0, \; -2, \; -6, \; -12, \; -20, \; -30, \; -42, \; -56, \; -72, \; -90 , $$
con $4000$ passi uguali per ogni cammino. Questi numeri sono $j - j^2$. Infatti il primo fattore percorre $j$ volte la circonferenza in senso positivo. Il secondo fattore può essere deformato in $R(-2\pi j^2t)$, e ha numero di avvolgimento $-j^2$. Per l'@eq:lcor-winding-sum il numero di avvolgimento del prodotto è $j - j^2$.

Con $100$ passi uguali l'algoritmo dà $10$ per $\gamma_{10}$. In ogni passo il secondo fattore compie esattamente un giro completo, quindi in tutti i punti campionati vale $I$. L'algoritmo vede solo il cammino $R(20\pi t)$. L'angolo varia di più di $\pi$ in un passo, quindi i dati in ingresso non sono ammessi. Il test `TestTenPaths` contiene tutti e due i risultati.
:::

::: solution exr:lcor-lean-kernel
Sia $q = a + bi + cj + dk$ con $a^2 + b^2 + c^2 + d^2 = 1$. Il coefficiente di $i$ in $qi\bar q$ è $a^2 + b^2 - c^2 - d^2$, ed è $1$ per ipotesi. Quindi $c = d = 0$. Il coefficiente di $j$ in $qj\bar q$ è $a^2 - b^2 + c^2 - d^2 = 1$, quindi $b = 0$. Allora $a^2 = 1$.

```lean
import Mathlib.Algebra.Quaternion
import Mathlib.Basic.Real.Basic

open Quaternion

theorem kernel_conj (q : ℍ[ℝ]) (hq : normSq q = 1)
    (h : ∀ x : ℍ[ℝ], q * x * star q = x) : q = 1 ∨ q = -1 := by
  have h1 := congrArg QuaternionAlgebra.imI (h ⟨0, 1, 0, 0⟩)
  have h2 := congrArg QuaternionAlgebra.imJ (h ⟨0, 0, 1, 0⟩)
  rw [normSq_def'] at hq
  simp at h1 h2
  have hb : q.imI ^ 2 = 0 := by nlinarith [sq_nonneg q.imI, sq_nonneg q.imK]
  have hc : q.imJ ^ 2 = 0 := by nlinarith [sq_nonneg q.imJ, sq_nonneg q.imK]
  have hd : q.imK ^ 2 = 0 := by nlinarith [sq_nonneg q.imJ, sq_nonneg q.imK]
  have ha : (q.re - 1) * (q.re + 1) = 0 := by nlinarith
  have hb' := pow_eq_zero_iff two_ne_zero |>.1 hb
  have hc' := pow_eq_zero_iff two_ne_zero |>.1 hc
  have hd' := pow_eq_zero_iff two_ne_zero |>.1 hd
  rcases mul_eq_zero.1 ha with h3 | h3
  · left
    have h4 : q.re = 1 := by linarith
    ext <;> simp [h4, hb', hc', hd']
  · right
    have h4 : q.re = -1 := by linarith
    ext <;> simp [h4, hb', hc', hd']
```
```
:::
