---
title: SU(2) e SO(3)
source: content/G4-manifolds/12-lie-groups/07-lgp-su2-so3.md
source_hash: "a1f6130b"
translator: agent
reviewed_by: ""
---

Identifica $\mathbb{R}^3$ con i quaternioni puri $v = bi + cj + dk$, quelli con parte reale $0$. Per un quaternione unitario $q$ l'applicazione $v \mapsto q v \bar{q}$ risulta essere una rotazione. Prendi $q = i$. Allora $i \, i \, \bar{i} = i$, mentre $i \, j \, \bar{i} = -ij i = -k i = -j$ e $i \, k \, \bar{i} = -iki = ji = -k$. Quindi $q = i$ dà la rotazione di $\pi$ attorno all'asse $i$. Per $q = (1 + i)/\sqrt{2}$ lo stesso calcolo dà $j \mapsto k$ e $k \mapsto -j$, la rotazione di $\pi/2$ attorno all'asse $i$. L'angolo della rotazione è il doppio dell'angolo di $q$ rispetto a $1$, e da questo angolo dimezzato viene tutto il resto della sezione.

Per i quaternioni puri $v$ e $w$ le regole del prodotto dell'@eq:lgp-hamilton danno
$$ vw = -\, v \cdot w + v \times w , $$ {#eq:lgp-pure-product}
dove il prodotto scalare e il prodotto vettoriale sono quelli di $\mathbb{R}^3$. In particolare $v^2 = -\lVert v \rVert^2$, e $vw = -wv$ quando $v \perp w$. Un quaternione $p$ è puro esattamente quando $\bar{p} = -p$, e $\overline{pq} = \bar{q} \, \bar{p}$.

::: theorem thm:lgp-su2-so3 (Il rivestimento doppio di SO(3)) {lean="none: the proof is long and is left to a later pass"}
Per un quaternione unitario $q \in S^3$ sia $\rho(q)(v) = q v \bar{q}$ per $v$ puro.

1. $\rho(q) \in SO(3)$, e $q \mapsto \rho(q)$ è un omomorfismo di gruppi di Lie $\rho \colon S^3 \to SO(3)$.
2. Per un quaternione unitario puro $\mathbf{n}$ e $\theta \in \mathbb{R}$, $\rho(q)$ è la rotazione $R(\mathbf{n}, \theta)$ per $q = \cos\frac{\theta}{2} + \sin\frac{\theta}{2} \, \mathbf{n}$.
3. $\rho$ è suriettiva, e il suo nucleo è $\{1, -1\}$.
4. $d\rho_1(w) = 2\hat{w}$ per $w$ puro. Quindi $\rho$ è un diffeomorfismo locale, e induce un diffeomorfismo da $S^3 / \{\pm 1\} = \mathbb{R}P^3$ su $SO(3)$.
:::

::: proof
1. Se $v$ è puro, allora $\overline{q v \bar{q}} = q \bar{v} \bar{q} = -q v \bar{q}$, quindi $\rho(q)(v)$ è puro, e $\rho(q)$ è lineare. Poiché $|q v \bar{q}| = |q| \, |v| \, |\bar{q}| = |v|$, $\rho(q)$ è ortogonale. Inoltre $\rho(pq)(v) = pq v \bar{q} \bar{p} = \rho(p) \rho(q) (v)$, e gli elementi di $\rho(q)$ sono polinomi di secondo grado nelle coordinate di $q$, quindi $\rho$ è un omomorfismo liscio in $O(3)$. La funzione $q \mapsto \det \rho(q)$ è continua su $S^3$, che è connessa, con valori $\pm 1$, e vale $1$ in $q = 1$. Quindi $\rho(q) \in SO(3)$.
2. Scrivi $c = \cos\frac{\theta}{2}$ e $s = \sin\frac{\theta}{2}$. Poiché $q$commuta con $\mathbf{n}$, $\rho(q)(\mathbf{n}) = q \bar{q} \mathbf{n} = \mathbf{n}$. Sia $v \perp \mathbf{n}$ puro. Allora $v \mathbf{n} = -\mathbf{n} v$, quindi $v \bar{q} = v(c - s\mathbf{n}) = (c + s\mathbf{n}) v = qv$. Quindi
$$ \rho(q)(v) = q^2 v = (c^2 - s^2 + 2cs \, \mathbf{n}) v = \cos\theta \, v + \sin\theta \, \mathbf{n} \times v , $$
per l'@eq:lgp-pure-product con $\mathbf{n} \cdot v = 0$. Questa è la rotazione di $\theta$ attorno a $\mathbf{n}$ nel piano $\mathbf{n}^{\perp}$.
3. Ogni rotazione è una $R(\mathbf{n}, \theta)$ per il @lem:smf-axis, quindi $\rho$ è suriettiva per la parte 2. Se $\rho(q) = I$, allora $qv = vq$ per ogni $v$ puro. Con $q = a + bi + cj + dk$, la relazione $qi = iq$ dà $c = d = 0$, e $qj = jq$ dà $b = 0$. Quindi $q = a = \pm 1$.
4. Per $w$ puro la curva $q(t) = (1 + tw)/|1 + tw|$ ha $q(t) = 1 + tw + O(t^2)$, quindi $\rho(q(t))(v) = v + t(wv - vw) + O(t^2) = v + 2t \, w \times v + O(t^2)$ per l'@eq:lgp-pure-product. Quindi $d\rho_1(w) = 2\hat{w}$, che è iniettiva. I due spazi hanno dimensione $3$, quindi $d\rho_1$ è un isomorfismo. Da $\rho \circ L_q = L_{\rho(q)} \circ \rho$, $d\rho_q$ è un isomorfismo per ogni $q$, e $\rho$ è un diffeomorfismo locale per il @thm:tgt-inverse-function. Per la parte 3, $\rho(p) = \rho(q)$ esattamente quando $p = \pm q$. Quindi $\rho$ induce una biiezione da $\mathbb{R}P^3 = S^3/\{\pm 1\}$ su $SO(3)$, che è un diffeomorfismo locale, quindi un diffeomorfismo.
:::

L'omomorfismo $\rho$ è il **rivestimento doppio di SO(3)**, detto anche rivestimento spinoriale. Nelle matrici dell'@eq:lgp-quaternion-matrix è un omomorfismo $SU(2) \to SO(3)$, e la parte 4 dice che la sua derivata manda la base $X_k$ di $\mathfrak{su}(2)$ della @sec:lgp-lie-algebra in $A_k$. Quindi l'isomorfismo di algebre di Lie $\mathfrak{su}(2) \cong \mathfrak{so}(3)$ trovato lì è la derivata di un'applicazione tra gruppi che non è un isomorfismo. La parte 4 dà anche una seconda dimostrazione della @prop:smf-so3-ball (@fig:lgp-su2 disegna il rivestimento). Nella palla di raggio $\pi$, il punto $\theta \mathbf{n}$ è $\rho(q)$ per $q = \cos\frac{\theta}{2} + \sin\frac{\theta}{2}\mathbf{n}$. Quindi la palla è l'immagine della semisfera chiusa superiore di $S^3$, dove la parte reale è almeno $0$, con i punti del bordo incollati a coppie.

::: figure fig:lgp-su2 {fig=g4-lgp-su2 width=1.0}
Il rivestimento doppio $\rho \colon S^3 \to SO(3)$. (a) La circonferenza massima $q(\theta) = \cos\frac{\theta}{2} + \sin\frac{\theta}{2} k$ di $S^3$, disegnata nell'immagine stereografica di $S^3$ dal punto $-i$, con $q$ e $-q$ segnati con lo stesso colore. Tutti e due vanno nella stessa rotazione. (b) L'applicazione di elevazione al quadrato di una circonferenza: l'angolo $\frac{\theta}{2}$ di $q$ sulla circonferenza interna rispetto all'angolo $\theta$ di $\rho(q)$ sulla circonferenza esterna. Al crescere di $\theta$ di un giro completo sulla circonferenza esterna, il punto interno ne fa metà, da $1$ a $-1$.
:::

La rotazione $R(\mathbf{n}, \theta)$ torna a $I$ per $\theta = 2\pi$, ma il suo sollevamento $q(\theta) = \cos\frac{\theta}{2} + \sin\frac{\theta}{2}\mathbf{n}$ arriva a $-1$. Serve $\theta = 4\pi$ per tornare a $1$. Questa è la radice dello spin nella meccanica quantistica, dove lo stato di un elettrone si trasforma con $SU(2)$ e non con $SO(3)$.

## Calcolo del rivestimento

La matrice di $\rho(q)$ per $q = a + bi + cj + dk$ si ottiene dall'@eq:lgp-pure-product sviluppando $q e_j \bar{q}$ per $e_1, e_2, e_3 = i, j, k$:
$$ \rho(q) = \begin{pmatrix} a^2 + b^2 - c^2 - d^2 & 2(bc - ad) & 2(bd + ac) \\ 2(bc + ad) & a^2 - b^2 + c^2 - d^2 & 2(cd - ab) \\ 2(bd - ac) & 2(cd + ab) & a^2 - b^2 - c^2 + d^2 \end{pmatrix} . $$ {#eq:lgp-rotation-matrix}
Gli elementi sono di secondo grado, quindi $q$ e $-q$ danno la stessa matrice, come dice la parte 3. I programmi di grafica memorizzano le rotazioni come quaternioni unitari per questo motivo: un prodotto di rotazioni costa un solo prodotto di quaternioni, e gli errori di arrotondamento si correggono dividendo per $|q|$.

::: algorithm alg:lgp-su2-so3 (La rotazione di un quaternione unitario)
In ingresso: un quaternione unitario $q = a + bi + cj + dk$.

1. Per $j = 1, 2, 3$ sia $e_j$ il $j$-esimo tra $i, j, k$.
2. Calcola $v = q e_j \bar{q}$ con due prodotti di Hamilton.
3. Metti le coordinate $i, j, k$ di $v$ nella colonna $j$.

In uscita: la matrice dell'@eq:lgp-rotation-matrix di $\rho(q)$.
:::

```go file=examples/G4/liegroup/liegroup.go region=su2so3
// Quat is the quaternion a + b i + c j + d k.
type Quat [4]float64

// QMul returns the Hamilton product pq, with i^2 = j^2 = k^2 = ijk = -1.
func QMul(p, q Quat) Quat {
    return Quat{
        p[0]*q[0] - p[1]*q[1] - p[2]*q[2] - p[3]*q[3],
        p[0]*q[1] + p[1]*q[0] + p[2]*q[3] - p[3]*q[2],
        p[0]*q[2] - p[1]*q[3] + p[2]*q[0] + p[3]*q[1],
        p[0]*q[3] + p[1]*q[2] - p[2]*q[1] + p[3]*q[0],
    }
}

// Conj returns the conjugate a - b i - c j - d k.
func Conj(q Quat) Quat { return Quat{q[0], -q[1], -q[2], -q[3]} }

// RotationOf returns the matrix of the map v -> q v q* on the pure quaternions, for a unit quaternion q. Its
// column j is q e_j q*, where e_1, e_2, e_3 are i, j, k.
func RotationOf(q Quat) Mat {
    r := Zero(3)
    for j := 0; j < 3; j++ {
        var e Quat
        e[j+1] = 1
        v := QMul(QMul(q, e), Conj(q))
        for i := 0; i < 3; i++ {
            r[i][j] = v[i+1]
        }
    }
    return r
}
```

I test verificano, per quaternioni unitari casuali, che `RotationOf(q)` è ortogonale con determinante $1$, che $q$ e $-q$ danno la stessa matrice, e che $\rho(pq) = \rho(p) \rho(q)$. Per un asse e un angolo dato, confrontano anche `RotationOf` di $\cos\frac{\theta}{2} + \sin\frac{\theta}{2}\mathbf{n}$ con l'@eq:lgp-rodrigues per $\theta\mathbf{n}$: è la parte 2 del @thm:lgp-su2-so3 in virgola mobile.

## Un laccio che non si contrae

Sia $\gamma(t) = R(e_3, t)$ per $t \in [0, 2\pi]$, un laccio in $SO(3)$ in $I$, e sia $\gamma^2$ il laccio $R(e_3, t)$ per $t \in [0, 4\pi]$, che compie due giri completi. Per confrontarli solleviamo i cammini con $\rho$. Per $g \in SO(3)$ scegli $q_g$ con $\rho(q_g) = g$, e sia
$$ V_g = \{ A \in SO(3) : \operatorname{tr}(g^{-1}A) > -1 \} , $$
le rotazioni $g \, R(\mathbf{n}, \theta)$ con $|\theta| < \pi$. Su $V_I$ scriviamo un'inversa di $\rho$. Per $A \in V_I$ sia $s(A) = a + bi + cj + dk$, dove
$$ a = \tfrac{1}{2}\sqrt{1 + \operatorname{tr} A} , \qquad (b, c, d) = \frac{(A_{32} - A_{23}, \; A_{13} - A_{31}, \; A_{21} - A_{12})}{4a} . $$ {#eq:lgp-section}
Poiché $\operatorname{tr} A > -1$ su $V_I$, lì $a > 0$, e $s$ è continua. Per $q = a + bi + cj + dk$ in $S^3$, l'@eq:lgp-rotation-matrix dà $\operatorname{tr} \rho(q) = 3a^2 - b^2 - c^2 - d^2 = 4a^2 - 1$. Gli elementi danno anche $\rho(q)_{32} - \rho(q)_{23} = 4ab$, $\rho(q)_{13} - \rho(q)_{31} = 4ac$ e $\rho(q)_{21} - \rho(q)_{12} = 4ad$. Quindi se $\rho(q) = A \in V_I$, allora $a \ne 0$, e $s(A)$ è $q$ se $a > 0$ e $-q$ se $a < 0$. Poiché $\rho$ è suriettiva, $\rho \circ s$ è l'identità di $V_I$, e $\rho^{-1}(V_I)$ è unione disgiunta di $s(V_I)$, dove $a > 0$, e $-s(V_I)$, dove $a < 0$. Poiché $\rho(q_g q) = g \rho(q)$, la controimmagine $\rho^{-1}(V_g)$ è $q_g \rho^{-1}(V_I)$, l'unione disgiunta degli insiemi aperti $\pm q_g \, s(V_I)$. Su ognuno di essi $\rho$ è una biiezione continua su $V_g$ con inversa continua $A \mapsto \pm q_g \, s(g^{-1}A)$.

::: lemma lem:lgp-lifting (Sollevamento con il rivestimento doppio) {lean="none: this library has not stated it yet"}
Sia $K$ un intervallo $[a, b]$ o un rettangolo $[a, b] \times [c, d]$, sia $f \colon K \to SO(3)$ continua, sia $k_0$ un vertice di $K$, e sia $\rho(q_0) = f(k_0)$. Esiste esattamente un $\tilde{f} \colon K \to S^3$ continuo con $\rho \circ \tilde{f} = f$ e $\tilde{f}(k_0) = q_0$.
:::

::: proof
Prima l'unicità. Se $\tilde{f}_1$ e $\tilde{f}_2$ sono due sollevamenti di questo tipo, allora $\tilde{f}_2(k) = \pm \tilde{f}_1(k)$ in ogni $k$ per la parte 3 del @thm:lgp-su2-so3. Gli insiemi dove $\tilde{f}_2 = \tilde{f}_1$ e dove $\tilde{f}_2 = -\tilde{f}_1$ sono chiusi, disgiunti e coprono $K$. Poiché $K$ è connesso e il primo contiene $k_0$, il primo è tutto $K$. Ora l'esistenza. Gli insiemi $f^{-1}(V_g)$ formano un ricoprimento aperto del compatto $K$. Esiste un numero di Lebesgue $\lambda > 0$: ogni palla in $K$ di raggio $\lambda$ è contenuta in un elemento del ricoprimento. In caso contrario esisterebbero punti $k_m \in K$ per cui la palla di raggio $1/m$ attorno a $k_m$ non è contenuta in alcun elemento. Una sottosuccessione converge a un punto $k$, che appartiene a un elemento $f^{-1}(V_g)$ con una palla di raggio $r$, e questa palla contiene la palla attorno a $k_m$ quando $1/m < r/2$ e $|k_m - k| < r/2$. Ora dividi $K$ in piccoli intervalli o quadrati di diametro minore di $\lambda$, e prendili in ordine, riga per riga dal vertice $k_0$. Ogni pezzo $Q$ soddisfa $f(Q) \subseteq V_g$ per qualche $g$, e incontra l'unione dei pezzi precedenti in un insieme connesso, oppure solo in $k_0$ per il primo pezzo. Su $Q$ poni $\tilde{f} = \pm q_g \, s(g^{-1} f)$, con il segno che coincide con il sollevamento precedente in un punto dell'intersezione. Per l'unicità i due coincidono su tutto quell'insieme connesso, e i pezzi si incastrano in un sollevamento continuo.
:::

::: proposition prop:lgp-loop (Il laccio delle rotazioni di $2\pi$) {lean="none: the proof needs the lemma on lifting through the double cover, which this library has not stated yet"}
1. Il laccio $\gamma$ non è omotopo al laccio costante in $I$ fissando gli estremi.
2. Il laccio $\gamma^2$ è omotopo al laccio costante in $I$ fissando gli estremi.
:::

::: proof
1. Per il @thm:lgp-su2-so3 il sollevamento di $\gamma$ con $\tilde{\gamma}(0) = 1$ è $\tilde{\gamma}(t) = \cos\frac{t}{2} + \sin\frac{t}{2} k$, e $\tilde{\gamma}(2\pi) = -1$. Supponi che $H \colon [0, 2\pi] \times [0, 1] \to SO(3)$ sia un'omotopia (@def:fsp-homotopy) da $\gamma$ al laccio costante che tiene fermi gli estremi, cioè tale che $H(0, u) = H(2\pi, u) = I$ per ogni $u$. Solleviamola con il @lem:lgp-lifting con $\tilde{H}(0, 0) = 1$. Sul lato $t = 0$, $H = I$, quindi $\tilde{H}(0, u) \in \{\pm 1\}$, ed è costantemente $1$, poiché il lato è connesso. Sul lato $u = 0$, $\tilde{H}$ solleva $\gamma$ da $1$, quindi è $\tilde{\gamma}$, e $\tilde{H}(2\pi, 0) = -1$. Allo stesso modo $\tilde{H}(2\pi, u) = -1$ per ogni $u$. Sul lato $u = 1$, $\tilde{H}$ solleva il laccio costante da $1$, quindi è costantemente $1$ per unicità, e $\tilde{H}(2\pi, 1) = 1$. Questo contraddice $\tilde{H}(2\pi, 1) = -1$.
2. Il sollevamento di $\gamma^2$ da $1$ è $\tilde{\delta}(t) = \cos\frac{t}{2} + \sin\frac{t}{2} k$ per $t \in [0, 4\pi]$, una circonferenza massima chiusa che non passa per il punto $i$. Una carta stereografica $\sigma$ della @sec:smf-examples, composta con una rotazione di $\mathbb{R}^4$ che porta $i$ al polo nord, manda $S^3 \setminus \{i\}$ in modo omeomorfo su $\mathbb{R}^3$. L'omotopia per linee rette $G(t, u) = (1 - u)\,\sigma(\tilde{\delta}(t)) + u\,\sigma(1)$ in $\mathbb{R}^3$ collega $\sigma \circ \tilde{\delta}$ alla costante $\sigma(1)$. I suoi estremi restano fissi, poiché $\tilde{\delta}(0) = \tilde{\delta}(4\pi) = 1$ dà $G(0, u) = G(4\pi, u) = \sigma(1)$. Allora $\rho \circ \sigma^{-1} \circ G$ è l'omotopia che cerchiamo in $SO(3)$, con valore $I$ ai due estremi.
:::

Nel linguaggio di G5, il gruppo fondamentale di $SO(3)$ ha due elementi, e $\gamma$ è quello non banale. Il trucco della cintura mostra la parte 2 con una cintura. Fissa un'estremità di una cintura e ruota l'altra estremità di $2\pi$ attorno alla linea della cintura: la torsione non si può togliere muovendo l'estremità libera senza ruotarla. Ruotala di $4\pi$ e la torsione si può togliere. Le sezioni trasversali della cintura formano un cammino in $SO(3)$ da $I$, e i movimenti dell'estremità libera formano un'omotopia. La @fig:lgp-belt disegna l'omotopia della dimostrazione come una cintura.

::: figure fig:lgp-belt {fig=g4-lgp-belt width=1.0}
Il trucco della cintura. (a) Due cinture con un'estremità fissa e l'altra ruotata attorno alla linea della cintura, di $2\pi$ e di $4\pi$. La sezione trasversale all'altezza $t$ è ruotata di $R(e_3, 2\pi t)$ oppure $R(e_3, 4\pi t)$. (b) Tre fasi dell'omotopia della parte 2 della @prop:lgp-loop, applicata alla cintura da $4\pi$. In ogni fase la sezione trasversale all'altezza $t$ è ruotata con $\rho \circ \sigma^{-1} \circ G$, e nell'ultima fase la cintura è piatta.
:::

::: check chk:lgp-su2-so3
1. Trova la rotazione $\rho(q)$ per $q = (1 + j)/\sqrt{2}$, e verificala con l'@eq:lgp-rotation-matrix.
2. Quali quaternioni unitari danno la rotazione di $\pi$ attorno a $\mathbf{n}$? Quali danno l'identità?
3. Sia $q = \cos\frac{\theta}{2} + \sin\frac{\theta}{2}\mathbf{n}$. Dimostra che $q = \exp(\frac{\theta}{2}\mathbf{n})$, dove $\exp$ è l'applicazione esponenziale di $S^3 = SU(2)$, e che $\rho(\exp(\frac{\theta}{2}\mathbf{n})) = \exp(\theta\hat{\mathbf{n}})$, come prevede la parte 1 del @thm:lgp-homomorphism.
:::
