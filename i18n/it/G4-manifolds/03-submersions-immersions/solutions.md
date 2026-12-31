---
title: Soluzioni
source: content/G4-manifolds/03-submersions-immersions/solutions.md
source_hash: "bb3a8b3e"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:sie-rank
1. La matrice jacobiana è $\operatorname{diag}(2x, 1)$. Il suo rango è $2$ dove $x \ne 0$ e $1$ sulla retta $x = 0$. Quindi $F$ è una submersione esattamente sull'insieme aperto $\{ x \ne 0 \}$.
2. La velocità $(-\sin t, \cos t, 1)$ non si annulla mai, quindi l'elica è un'immersione. Il differenziale di $x^2 + y^2$ ha matrice $(2x, 2y, 0)$, che è nulla sull'asse $z$. Quindi l'applicazione non è una submersione, benché lo sia sul complementare dell'asse $z$.
3. Un'immersione richiede un'applicazione lineare iniettiva $T_pS^3 \to \mathbb{R}^2$, da uno spazio di dimensione $3$ a uno spazio di dimensione $2$. Non esiste.
:::

::: answer chk:sie-rank-theorem
1. $\varphi^{-1}(u, v) = (u - v^2, v)$, e $F \circ \varphi^{-1}(u, v) = u - v^2 + v^2 = u$.
2. Qui $Q(x, y) = x + y$ e $\varphi(x, y) = (x + y, y)$. Allora $F \circ \varphi^{-1}(u, y) = (u, u^2)$, quindi $\tilde{R}(u, y) = u^2$ e $S(u) = u^2$.
3. Il rango di $x^3$ è $0$ in $0$ e $1$ altrove, quindi non è costante vicino a $0$. La forma con $r = 0$ renderebbe $F$ costante vicino a $0$. La forma con $r = 1$ renderebbe $F = \psi^{-1} \circ \varphi$ un diffeomorfismo locale, con $F'(0) \ne 0$. Tutte e due sono false.
:::

::: answer chk:sie-embeddings
1. No. L'applicazione non è derivabile in $t = 0$, poiché non lo è $|t|$.
2. È un'immersione iniettiva, e la sua inversa sull'immagine è l'angolo in $(0, 2\pi)$, che è continua sulla circonferenza unitaria privata del punto $(1, 0)$. Quindi si tratta di un embedding liscio. Non è propria: la controimmagine della circonferenza unitaria compatta è $(0, 2\pi)$, che non è compatta.
3. Allora $\gamma(t + 2) = \gamma(t)$, quindi $\gamma$ non è iniettiva. La sua immagine è una curva chiusa, l'immagine dell'embedding $[t] \mapsto \gamma(t)$ della circonferenza unitaria $\mathbb{R}/2\mathbb{Z}$, e non è densa.
:::

::: answer chk:sie-submanifolds
1. La carta identità di $\mathbb{R}^2$ è una carta adattata di dimensione $1$ in ogni punto, poiché manda l'asse in $\mathbb{R} \times 0$. La sua carta $\hat\varphi$ è $(x, 0) \mapsto x$.
2. No. Non è aperto in $\mathbb{R}^2$ né discreto, quindi la sua dimensione sarebbe $1$. Per la @prop:sie-tangent-subspace esisterebbe una curva liscia $\gamma(t) = (\gamma_1(t), 0)$ nella semiretta con $\gamma(0) = (0, 0)$ e $\gamma'(0) \ne 0$. Ma $\gamma_1 \ge 0$ e $\gamma_1(0) = 0$, quindi $\gamma_1$ ha un minimo in $0$ e $\gamma_1'(0) = 0$.
3. La curva $t \mapsto (t, t^2)$ appartiene a $S$ e ha velocità $(1, 2)$ in $t = 1$. Quindi $T_{(1,1)}S$ è la retta dei vettori $(a, 2a)$.
:::

::: answer chk:sie-level-sets
1. Il differenziale ha matrice $(2x, -2y)$, che si annulla solo nell'origine. Poiché $f(\mathbf{0}) = 0$, il valore $0$ è critico e non regolare. L'insieme di livello $f^{-1}(1)$ non contiene l'origine, quindi $1$ è un valore regolare.
2. $\dim O(4) = 4 \cdot 3/2 = 6$ e $\dim SL(3, \mathbb{R}) = 9 - 1 = 8$.
3. Con $f(\mathbf{x}) = \lVert \mathbf{x} \rVert^2$, si ha $df_{\mathbf{p}}(\mathbf{v}) = 2\,\mathbf{p} \cdot \mathbf{v}$. Il suo nucleo è $\mathbf{p}^\perp$.
:::

::: answer chk:sie-submersions
1. $H(1/\sqrt{2}, i/\sqrt{2}) = \big( 2 \cdot \tfrac{1}{\sqrt{2}} \cdot \tfrac{-i}{\sqrt{2}}, \ \tfrac12 - \tfrac12 \big) = (-i, 0)$, il punto $(0, -1, 0)$ di $S^2$.
2. No. In $(x, y) \in S^1$ la retta tangente è generata da $(-y, x)$ e il differenziale la manda in $-y$. Questo è nullo in $(\pm 1, 0)$, che sono punti critici.
3. Per la @prop:sie-open-map l'immagine sarebbe aperta e compatta, quindi chiusa. Poiché $S^1 \times \mathbb{R}$ è connesso, l'immagine sarebbe tutto $S^1 \times \mathbb{R}$. Ma $S^1 \times \mathbb{R}$ non è compatto.
:::

::: answer chk:sie-immersed
1. Solo nell'origine. L'insieme $E \setminus \{(0, 0)\}$ è aperto in tutte e due le strutture, ed è una sottovarietà regolare (@exr:sie-eight-not-submanifold). Per l'unicità nel @thm:sie-slice-chart tutte e due le strutture si restringono alla stessa struttura su di esso, con le stesse rette tangenti.
2. Sì. Con la topologia e la struttura ristrette, l'inclusione è la composizione dell'inclusione di un sottoinsieme aperto, che è un diffeomorfismo locale, e dell'inclusione di $S$. Sono tutte e due immersioni.
3. Sì. Come applicazione in $E_\beta$ è $\beta$ composta con $t \mapsto t/2$, e $\beta$ è un diffeomorfismo di $(-\pi, \pi)$ su $E_\beta$.
:::

::: answer chk:sie-link-g3
1. È $f^{-1}(4)$ per $f = x^2 + y^2 + z^2$. Nel punto $(0, 0, 2)$ il gradiente è $(0, 0, 4)$, quindi il piano tangente è l'insieme dei vettori $(a, b, 0)$.
2. L'applicazione $(x, y, z) \mapsto (x, y, z - x^2 + y^2)$ è un diffeomorfismo di $\mathbb{R}^3$ che manda la superficie sul piano $z = 0$.
:::

## Esercizi

::: solution exr:sie-rank-square
In coordinate reali $F(x, y) = (x^2 - y^2, 2xy)$, con matrice jacobiana
$$ \begin{pmatrix} 2x & -2y \\ 2y & 2x \end{pmatrix} , \qquad \det = 4(x^2 + y^2) . $$
Il rango è $2$ per $z \ne 0$ e $0$ in $z = 0$. Per il teorema della funzione inversa, $F$ è un diffeomorfismo locale su $\mathbb{C} \setminus \{0\}$. L'unico punto critico è $0$, quindi l'unico valore critico è $F(0) = 0$. Ogni $w \ne 0$ ha le due radici quadrate $\pm\sqrt{w}$, quindi $F^{-1}(w)$ ha due punti, mentre $F^{-1}(0) = \{0\}$ ne ha uno.
:::

::: solution exr:sie-torus-critical
Per $c = 0$ l'equazione $(2 + \cos v)\sin u = 0$ significa $\sin u = 0$, poiché $2 + \cos v \ge 1$. Quindi $u = 0$ oppure $u = \pi$, e $h^{-1}(0)$ è l'unione delle due circonferenze $v \mapsto X(0, v)$ e $v \mapsto X(\pi, v)$.

Per $c = 2$ occorre $\sin u = 2/(2 + \cos v)$, che è al più $1$ solo quando $\cos v \ge 0$. Per $|v| < \pi/2$ ci sono due soluzioni $u$ e $\pi - u$, con $u \in (0, \pi/2)$, e queste coincidono in $u = \pi/2$ quando $v = \pm\pi/2$. Quindi le soluzioni formano una curva chiusa attorno al punto $(\pi/2, 0)$ di massimo, e $h^{-1}(2)$ è una circonferenza.

I valori $c \ne \pm 1, \pm 3$ sono regolari, quindi i loro insiemi di livello sono sottovarietà regolari. Per $c = \pm 3$ l'insieme di livello è un singolo punto, una sottovarietà regolare di dimensione $0$. Per $c = 1$ poni $u = \pi/2 + a$ e $v = \pi + b$. Allora $\hat{h} = (2 - \cos b)\cos a = 1 + b^2/2 - a^2/2 + O(4)$. Quindi vicino al punto critico l'insieme di livello è dato da due curve che si incontrano con pendenze $\pm 1$, e come nell'@exr:sie-eight-not-submanifold non è una sottovarietà regolare in quel punto. Il valore $-1$ è analogo, per la simmetria $u \mapsto -u$. Quindi la risposta è $c = \pm 1$.
:::

::: solution exr:sie-sl2
Il gradiente di $ad - bc$ è $(d, -c, -b, a)$. Si annulla solo nella matrice nulla, che non appartiene a $SL(2, \mathbb{R})$. Quindi $1$ è un valore regolare e $SL(2, \mathbb{R})$ è una sottovarietà regolare chiusa di dimensione $3$. In $I$ il gradiente è $(1, 0, 0, 1)$ e lo spazio tangente è $\{ a + d = 0 \}$, le matrici di traccia $0$. In $A = \operatorname{diag}(2, 1/2)$ il gradiente è $(1/2, 0, 0, 2)$ e lo spazio tangente è l'insieme delle matrici $\begin{pmatrix} \alpha & \beta \\ \gamma & \delta \end{pmatrix}$ con $\alpha/2 + 2\delta = 0$. È l'insieme $\{ AB : \operatorname{tr} B = 0 \}$. Le matrici $\operatorname{diag}(t, 1/t)$ appartengono a $SL(2, \mathbb{R})$ per ogni $t > 0$, quindi non è limitato né compatto.
:::

::: solution exr:sie-curve-immersion
La velocità $c'(t) = (3t^2 - 1, 2t)$ si annulla solo se $t = 0$ e $3t^2 = 1$, il che è impossibile. Quindi $c$ è un'immersione su ogni intervallo. Se $c(s) = c(t)$ con $s \ne t$, allora $s^2 = t^2$ dà $s = -t$, e $t^3 - t = -(t^3 - t)$ dà $t^3 = t$, quindi $\{s, t\} = \{1, -1\}$. L'unico punto doppio è $c(1) = c(-1) = (0, 1)$.

- Su $\mathbb{R}$, $c$ è un'immersione non iniettiva.
- Su $(-1, \infty)$, $c$ è un'immersione iniettiva. Quando $t \to -1$ il punto $c(t)$ tende a $c(1)$, quindi come nella @prop:sie-figure-eight l'immagine di $(1/2, 3/2)$ non è aperta nell'immagine, e $c$ non è un embedding.
- Su $(-1, 1)$, $c$ è un embedding liscio. Si estende a un'applicazione iniettiva continua della circonferenza $[-1, 1]/(-1 \sim 1)$, un omeomorfismo sulla sua immagine compatta, e $c$ è la sua restrizione alla circonferenza privata di un punto.

L'applicazione $(t^3, t^2)$ è iniettiva ed è un omeomorfismo sulla sua immagine, con inversa $(x, y) \mapsto x^{1/3}$. La sua velocità $(3t^2, 2t)$ si annulla in $0$, quindi non è un'immersione e non è un embedding liscio.
:::

::: solution exr:sie-eight-not-submanifold
Supponi che $E$ sia una sottovarietà regolare di dimensione $k$. Non è discreta, quindi $k \ge 1$. Le curve $\beta$ e $\tilde\beta$ sono lisce in $\mathbb{R}^2$, a valori in $E$, e passano per l'origine in $t = 0$ con le velocità $(2, 1)$ e $(2, -1)$. Per la @prop:sie-tangent-subspace tutte e due stanno in $T_{(0,0)}E$, quindi $k = 2$. Allora $E$ sarebbe aperta in $\mathbb{R}^2$. Ma ogni punto di $E$ soddisfa $x^2 = 4y^2(1 - y^2)$, poiché $\sin^2 2t = 4\sin^2 t \cos^2 t$, e un polinomio non nullo non si annulla su un disco aperto. Quindi $E$ non è una sottovarietà regolare.

L'insieme $E \setminus \{(0, 0)\}$ è l'immagine di $(-\pi, 0) \cup (0, \pi)$, e le due parti sono gli insiemi aperti $\{ y < 0 \}$ e $\{ y > 0 \}$ di esso. Su $(0, \pi)$ l'applicazione $\beta$ si estende a un'applicazione continua e iniettiva della circonferenza $[0, \pi]/(0 \sim \pi)$, un omeomorfismo sulla sua immagine compatta. Quindi $\beta$ è un omeomorfismo di $(0, \pi)$ sul laccio privato dell'origine. Lo stesso vale su $(-\pi, 0)$. Quindi $\beta$ ristretta a $(-\pi, 0) \cup (0, \pi)$ è un embedding liscio, e la sua immagine $E \setminus \{(0, 0)\}$ è una sottovarietà regolare di dimensione $1$.
:::

::: solution exr:sie-tangent-on
Con il nucleo di $dF_A(B) = B^{\mathsf{T}} A + A^{\mathsf{T}} B$: scrivi $B = AC$ con $C = A^{\mathsf{T}} B$. Allora $B^{\mathsf{T}} A = C^{\mathsf{T}} A^{\mathsf{T}} A = C^{\mathsf{T}}$ e $A^{\mathsf{T}} B = C$, quindi $dF_A(B) = C^{\mathsf{T}} + C$, che è nullo esattamente quando $C$ è antisimmetrica.

Con le curve: la moltiplicazione a sinistra $L_A(X) = AX$ è un isomorfismo lineare di $M(n, \mathbb{R})$ che manda $O(n)$ su se stessa. Una curva $\gamma$ in $O(n)$ passante per $I$ con $\gamma'(0) = C$ dà la curva $A\gamma$ passante per $A$ con velocità $AC$, e ogni curva passante per $A$ viene dalla curva $A^{-1}\gamma$ passante per $I$. Per la @prop:sie-tangent-subspace le velocità danno $T_A O(n) = A \, T_I O(n)$.

Per $A = \operatorname{diag}(1, -1)$ e $C = \begin{pmatrix} 0 & -s \\ s & 0 \end{pmatrix}$, si ha $AC = \begin{pmatrix} 0 & -s \\ -s & 0 \end{pmatrix}$. Quindi $T_A O(2)$ è la retta delle matrici simmetriche a diagonale nulla.
:::

::: solution exr:sie-graph-saddle
L'applicazione $\varphi(x, y, z) = (x, y, z - xy)$ è un diffeomorfismo di $\mathbb{R}^3$, con inversa $\varphi^{-1}(u_1, u_2, u_3) = (u_1, u_2, u_3 + u_1 u_2)$, e trasforma $S$ nel piano $u_3 = 0$. Il gradiente di $F = z - xy$ è $(-y, -x, 1)$, che non si annulla mai, quindi $0$ è un valore regolare e $S = F^{-1}(0)$.

In $p = (1, 2, 2)$, dove $(u_1, u_2) = (1, 2)$, i vettori coordinati di $\varphi$ sono le colonne di $D\varphi^{-1}$: $\partial/\partial u_1 = (1, 0, u_2) = (1, 0, 2)$ e $\partial/\partial u_2 = (0, 1, u_1) = (0, 1, 1)$. Per l'@eq:sie-kernel il piano tangente è il nucleo di $\nabla F(p) = (-2, -1, 1)$, il piano $-2a - b + c = 0$. Tutti e due i vettori soddisfano questa equazione, quindi le due descrizioni coincidono.
:::

::: solution exr:sie-cone
1. Sull'insieme aperto $\mathbb{R}^3 \setminus \{\mathbf{0}\}$ la funzione $g = x^2 + y^2 - z^2$ non ha punti critici, quindi $C \setminus \{\mathbf{0}\} = g^{-1}(0) \cap (\mathbb{R}^3 \setminus \{\mathbf{0}\})$ è una sottovarietà regolare dell'insieme aperto, e le carte adattate dell'insieme aperto sono carte adattate di $\mathbb{R}^3$.
2. La proiezione è continua e ha l'inversa continua $(x, y) \mapsto (x, y, \sqrt{x^2 + y^2})$.
3. Supponi che $C_+$ sia una sottovarietà regolare. La sua dimensione è $2$, perché $C_+ \setminus \{\mathbf{0}\}$ è un sottoinsieme aperto della superficie della parte 1. Sia $P = T_{\mathbf{0}} C_+$ e scegli un piano coordinato sul quale la proiezione $p$ di $P$ sia iniettiva. Allora $d(p \circ \iota)_{\mathbf{0}}$ è un isomorfismo. Quindi per il teorema della funzione inversa, $p$ manda un intorno di $\mathbf{0}$ in $C_+$ in modo diffeomorfo su un insieme aperto del piano, e vicino a $\mathbf{0}$ l'insieme $C_+$ è il grafico di una funzione differenziabile su quel piano. Sul piano $(x, y)$ la funzione è $\sqrt{x^2 + y^2}$, che non è differenziabile in $\mathbf{0}$. Sul piano $(x, z)$ è impossibile, perché i punti $(0, t, t)$ e $(0, -t, t)$ di $C_+$ stanno sopra lo stesso punto $(0, t)$. Lo stesso vale per il piano $(y, z)$. Quindi $C_+$ non è una sottovarietà regolare.
:::

::: solution exr:sie-hopf-fibre
$H(1/\sqrt{2}, 1/\sqrt{2}) = (2 \cdot \tfrac12, \tfrac12 - \tfrac12) = (1, 0)$, il punto $(1, 0, 0)$. Per la @prop:sie-hopf-map la fibra è $e^{it}(1, 1)/\sqrt{2}$, i punti $(\cos t, \sin t, \cos t, \sin t)/\sqrt{2}$ di $\mathbb{R}^4$. La sua immagine stereografica è
$$ t \mapsto \frac{(\cos t, \sin t, \cos t)}{\sqrt{2} - \sin t} , $$
dove si ha $x_1 = x_3$. Incontra l'asse $x_3$ solo se $\cos t = \sin t = 0$, il che è impossibile.
:::

::: solution exr:sie-rank-normal-form
La matrice jacobiana è $\begin{pmatrix} 1 & 1 \\ 2(x + y) & 2(x + y) \end{pmatrix}$. Le sue righe sono proporzionali e la prima non è nulla, quindi il rango è $1$ ovunque. Il Passo 2 della dimostrazione usa $Q(x, y) = x + y$ e $\varphi(x, y) = (x + y, y)$, un isomorfismo lineare con $\varphi^{-1}(u, v) = (u - v, v)$. Allora $F \circ \varphi^{-1}(u, v) = (u, u^2)$, quindi $S(u) = u^2$. Il Passo 4 usa $\psi(a, b) = (a, b - a^2)$, un diffeomorfismo di $\mathbb{R}^2$ con inverso $(a, b) \mapsto (a, b + a^2)$. Allora $\psi \circ F \circ \varphi^{-1}(u, v) = (u, 0)$. L'immagine di $F$ è la parabola $b = a^2$, e l'insieme di livello sopra $(a, a^2)$ è la retta $x + y = a$.
:::

::: solution exr:sie-level-set-chart
Su $\{ z > 0 \}$ le equazioni $u = x$, $v = y$, $s = x^2 + y^2 + z^2 - 1$ hanno l'unica soluzione $z = \sqrt{1 + s - u^2 - v^2}$ purché $1 + s - u^2 - v^2 > 0$. Quindi $\varphi$ è una biiezione del semispazio sull'insieme aperto $\{ 1 + s > u^2 + v^2 \}$, con l'inversa liscia
$$ \varphi^{-1}(u, v, s) = \big( u, v, \sqrt{1 + s - u^2 - v^2} \big) . $$
Un punto appartiene a $S^2$ esattamente quando $s = 0$, quindi $\varphi$ è una carta adattata in cui la coordinata che si annulla è l'ultima. La sua carta $\hat\varphi(x, y, z) = (x, y)$ è la proiezione dell'emisfero superiore sul disco. La carta grafico della @prop:sie-graph per $z = \sqrt{1 - x^2 - y^2}$ viene da un'altra carta adattata, $(x, y, z - \sqrt{1 - x^2 - y^2})$, definita sul cilindro sopra il disco aperto, ma fornisce la stessa carta $\hat\varphi$.
:::

::: solution exr:sie-dense-not-embedded
Se $(U, \varphi)$ è una carta adattata, allora $U \cap S = \varphi^{-1}\big( \varphi(U) \cap (\mathbb{R}^k \times 0) \big)$ è chiuso in $U$. Quindi una sottovarietà regolare è localmente chiusa.

Supponi che $S$ sia localmente chiuso e denso, e sia $p \in S$ con $U$ come sopra. Poiché $U$ è aperto e $S$ è denso, $U \cap S$ è denso in $U$. È anche chiuso in $U$, quindi $U \cap S = U$, e $U \subseteq S$. Quindi $S$ è aperto.

Per $c \in \mathbb{R}$ sia $\gamma_c(t) = (e^{2\pi i t}, e^{2\pi i (\alpha t + c)})$. Se $\gamma_c(t) = \gamma(s)$, allora $t - s \in \mathbb{Z}$ e $\alpha(t - s) + c \in \mathbb{Z}$, quindi $c \in \mathbb{Z} + \alpha\mathbb{Z}$. Questo insieme è numerabile, quindi possiamo scegliere $c$ al di fuori di esso. Allora $\gamma_c(\mathbb{R})$ è contenuto in $T^2 \setminus L$ ed è denso, poiché è l'immagine di $L$ con la rotazione del secondo fattore data da $e^{2\pi i c}$. Se $L$ fosse una sottovarietà regolare, sarebbe aperta e non vuota, e incontrerebbe l'insieme denso $\gamma_c(\mathbb{R})$, il che è impossibile.
:::

::: solution exr:sie-hopf-cpn
Nella carta su $\{ z_j \ne 0 \}$, $\pi$ ha come componenti $z_k/z_j$ per $k \ne j$, che sono lisce sull'insieme aperto $z_j \ne 0$ di $\mathbb{C}^{n+1}$. Ogni retta contiene versori, quindi $\pi$ è suriettiva. Due versori generano la stessa retta esattamente quando $w = \lambda z$ con $|\lambda| = 1$, il che dà le fibre.

Sia $z \in S^{2n+1}$ con $z_j \ne 0$ e sia $(c_k)_{k \ne j}$ un vettore qualsiasi di $\mathbb{C}^n$. Sia $v$ tale che $v_j = 0$ e $v_k = c_k z_j$. La derivata di $z_k/z_j$ lungo $v$ è $(v_k z_j - z_k v_j)/z_j^2 = c_k$. Le funzioni $z_k/z_j$ sono costanti lungo la direzione radiale $z$, quindi lo stesso vale per $v' = v - \operatorname{Re}\langle v, z \rangle z$, che è ortogonale a $z$ e quindi tangente a $S^{2n+1}$. Quindi $d\pi_z$ è suriettiva e $\pi$ è una submersione.

Per $n = 1$, con le coordinate $(z_1, z_2)$, la carta su $\{ z_2 \ne 0 \}$ è $[z] \mapsto z_1/z_2$. Per l'@eq:sie-hopf-chart, $H = \Phi \circ \pi$ con il diffeomorfismo $\Phi \colon \mathbb{C}P^1 \to S^2$, $\Phi([z]) = \varphi_N^{-1}(z_1/z_2)$ e $\Phi([1 : 0]) = N$.
:::

::: solution exr:sie-compact-no-submersion
Ogni $dF_p$ è un'applicazione lineare iniettiva tra spazi della stessa dimensione, quindi è un isomorfismo, e $F$ è una submersione e un diffeomorfismo locale. Per la @prop:sie-open-map, $F$ è suriettiva e $N$ è compatta. Ogni punto ha un intorno su cui $F$ è iniettiva, quindi ogni fibra è discreta. È anche chiusa nella varietà compatta $M$, quindi è compatta e finita. Il piano $\mathbb{R}^2$ e il cilindro $S^1 \times \mathbb{R}$ sono connessi e non compatti, quindi non esiste un'immersione di questo tipo di $S^2$ o di $T^2$.
:::

::: solution exr:sie-hopf
Scrivi $X_3 = x_3/(1 - x_4)$ per la terza coordinata dell'immagine stereografica.

1. La fibra sopra il polo sud è $(0, e^{it})$, i punti $(0, 0, \cos t, \sin t)$, con le immagini $(0, 0, \cos t/(1 - \sin t))$. L'immagine incontra il piano $X_3 = 0$ solo per $t = -\pi/2$, nell'origine, che appartiene a $D$. Il punto $t = \pi/2$ è il polo della proiezione.
2. Sia $r = \sqrt{1 + |a|^2}$ e $a \ne 0$. Sulla fibra, $x_3 = \cos t/r$ e $x_4 = \sin t/r$, quindi $X_3 = 0$ esattamente quando $\cos t = 0$. Per $t = \pi/2$ il punto $z_1 = ia/r$ si proietta in un punto alla distanza $(|a|/r)/(1 - 1/r) = |a|/(r - 1)$ dall'asse. Poiché $r < 1 + |a|$, questa distanza è maggiore di $1$. Per $t = -\pi/2$ la distanza è $|a|/(r + 1) < 1$. Quindi esattamente uno dei due punti appartiene a $D$.
3. Per $t = -\pi/2$, $dx_3/dt = -\sin t/r = 1/r$ e $x_3 = 0$, quindi $dX_3/dt = (1/r)/(1 + 1/r) \ne 0$. La fibra attraversa quindi il disco $D$ in modo trasversale in un punto, e l'altro suo attraversamento del piano è fuori dal disco chiuso. Quindi il conteggio con segno degli attraversamenti con $D$ è $\pm 1$, e il numero di allacciamento è $\pm 1$. Per la parte 1 vale lo stesso per la fibra sopra il polo sud.
:::

::: solution exr:sie-whitney
1. La matrice jacobiana ha colonne $(2x, y, 0)$ e $(0, x, 1)$. La seconda colonna non è nulla. Se la prima fosse un multiplo $\lambda$ di essa, i terzi elementi darebbero $\lambda = 0$, quindi $x = y = 0$. Quindi $W$ è un'immersione tranne che nell'origine.
2. $X = x^2 \ge 0$ e $Y^2 = x^2 y^2 = XZ^2$. Viceversa, supponi $Y^2 = XZ^2$ e $X \ge 0$. Se $Z \ne 0$, allora $W(Y/Z, Z) = (Y^2/Z^2, Y, Z) = (X, Y, Z)$. Se $Z = 0$, allora $Y = 0$ e $W(\sqrt{X}, 0) = (X, 0, 0)$.
3. $W(x, y) = W(x', y')$ dà $y = y'$, $x^2 = x'^2$ e $xy = x'y$. Se $x' = -x \ne 0$, allora $xy = 0$, quindi $y = 0$. Quindi i punti doppi sono $W(x, 0) = W(-x, 0) = (x^2, 0, 0)$, sul semiasse $X > 0$.
4. In breve. I punti doppi di $W$ formano una curva che termina nell'immagine dell'origine. Vicino a un punto doppio in cui i due rami si incontrano in modo trasversale, i punti doppi di un'applicazione formano una curva senza estremi, per il @thm:sie-regular-level-set applicato alla differenza di due parametrizzazioni locali. Whitney mostrò che dopo una piccola perturbazione la curva dei punti doppi conserva comunque un estremo vicino all'origine. In quell'estremo l'applicazione non può essere un'immersione con intersezioni trasversali, quindi il punto singolare non può essere rimosso.
:::

::: solution exr:sie-compute
1. `RankAt` restituisce $2$ in ognuno dei $1000$ punti. A mano, $X_u = (2 + \cos v)(-\sin u, 0, \cos u)$ e $X_v = (-\sin v \cos u, \cos v, -\sin v \sin u)$. Sono ortogonali, con lunghezze $2 + \cos v$ e $1$. Quindi $dX^{\mathsf{T}} dX = \operatorname{diag}\big( (2 + \cos v)^2, 1 \big)$ e i valori singolari sono $2 + \cos v$ e $1$. `SingularValues` è d'accordo entro $10^{-10}$ e il valore singolare minimo non scende mai sotto $1$.
2. Con $n = 20$ e $n = 200$ il programma trova i quattro punti $(\pm\pi/2, 0)$ e $(\pm\pi/2, -\pi)$. Con $n = 50$ elenca due volte i due punti $(\pm\pi/2, 0)$. In quella griglia $\pi/2$ si trova esattamente a metà tra due valori della griglia di $u$, il gradiente ha la stessa lunghezza in tutti e due e tutti e due i valori superano il test di minimo locale. Il metodo di Newton porta tutti e due allo stesso punto. Un programma per uso generale unisce i punti che distano meno di una tolleranza.
3. Il gradiente è $\big( (2 + \cos v)\cos u - 0.3\sin u, \ -\sin v \sin u \big)$. Se $\sin u = 0$, la prima componente è $\pm(2 + \cos v) \ne 0$. Quindi $\sin v = 0$. Per $v = 0$, $\tan u = 10$, e per $v = \pi$, $\tan u = 10/3$. Ci sono quattro punti critici, approssimativamente $(1.4711, 0)$, $(-1.6705, 0)$, $(1.2793, \pi)$ e $(-1.8623, \pi)$, con i valori critici $\pm\sqrt{9.09} \approx \pm 3.01496$ e $\pm\sqrt{1.09} \approx \pm 1.04403$. `Critical` trova gli stessi quattro punti, con $-\pi$ al posto di $\pi$.
:::

::: solution exr:sie-lean
Il lemma `contMDiff_coe_sphere` di Mathlib afferma che l'inclusione della sfera unitaria è liscia.

```lean
open Metric Module in
open scoped Manifold ContDiff in
example {E : Type*} [NormedAddCommGroup E] [InnerProductSpace ℝ E] {n : ℕ}
    [Fact (finrank ℝ E = n + 1)] :
    ContMDiff (𝓡 n) 𝓘(ℝ, E) ∞ ((↑) : sphere (0 : E) 1 → E) := by
  exact contMDiff_coe_sphere
```

Mathlib dà alla sfera la sua struttura liscia con le carte stereografiche, come nel Capitolo 1. Il fatto che l'inclusione sia un'immersione, cosicché la sfera è una sottovarietà regolare, è il contenuto del @thm:sie-regular-level-set per $\lVert \mathbf{x} \rVert^2$.
:::
