---
title: Soluzioni
source: content/A6-modules/03-projective-modules/solutions.md
source_hash: "713cfc64"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:proj-free
1. Un sollevamento è un omomorfismo $g: \mathbb{Z} \to \mathbb{Z}$ con $g(1) \equiv 5 \pmod 6$. Quindi i sollevamenti sono le moltiplicazioni per $5 + 6t$, uno per ogni $t \in \mathbb{Z}$.
2. Prendiamo i generatori $e_1$, $e_2$ e la relazione $4e_1 = 0$. La successione $\mathbb{Z} \xrightarrow{A} \mathbb{Z}^2 \to \mathbb{Z}/4 \oplus \mathbb{Z} \to 0$ con $A = \begin{pmatrix} 4 \\ 0 \end{pmatrix}$ è esatta.
3. $ae_2$ è la seconda colonna di $a$, e ogni colonna è la seconda colonna di una qualche matrice, quindi l'applicazione è suriettiva. Il suo nucleo è l'insieme delle matrici con seconda colonna $0$, che è $Se_{11}$.
:::

::: answer chk:proj-lifting
1. Una sezione $s$ di $\mathbb{Z} \to \mathbb{Z}/3$ soddisferebbe $3s(1) = s(0) = 0$, quindi $s(1) = 0$, e allora $p(s(1)) = 0 \neq 1$. Quindi $0 \to \mathbb{Z} \xrightarrow{3} \mathbb{Z} \to \mathbb{Z}/3 \to 0$ non si spezza, e $\mathbb{Z}/3$ non è proiettivo per la forma 2.
2. $Q$ è un addendo diretto di un modulo libero, quindi è proiettivo per la forma 3.
3. Un $k$-modulo è uno spazio vettoriale, quindi ha una base ed è libero. I moduli liberi sono proiettivi.
:::

::: answer chk:proj-examples
1. Gli idempotenti sono $0$, $1$, $5$ e $6$, poiché $25 \equiv 5$ e $36 \equiv 6 \pmod{10}$. Con $R = \mathbb{Z}/10$, $R = 5R \oplus 6R$, dove $5R = \{0, 5\} \cong \mathbb{Z}/2$ e $6R = \{0, 2, 4, 6, 8\} \cong \mathbb{Z}/5$. Un $R$-modulo libero ha $10^n$ elementi, quindi nessuno dei due addendi è libero.
2. Ciascun $Se_{jj}$ è isomorfo alle colonne $k^3$, quindi la somma ha dimensione $6$. Un $S$-modulo libero ha dimensione che è un multiplo di $9$, quindi non è libero.
3. No. $\mathbb{Q}$ è generato da $1$, e $\mathbb{Q}[x]$ è un dominio a ideali principali, quindi se $\mathbb{Q}$ fosse proiettivo sarebbe libero per il @thm:proj-pid-free. Un $\mathbb{Q}[x]$-modulo libero non nullo ha dimensione infinita su $\mathbb{Q}$, mentre $\mathbb{Q}$ ha dimensione $1$.
:::

::: answer chk:proj-ideal
1. Per l'@eq:proj-ideal: $4$ e $6$ stanno in $I$ ($b = 0$), $3 + \sqrt{-5}$ sta in $I$, mentre $1 + 2\sqrt{-5}$ non ci sta, poiché $1 \not\equiv 2 \pmod 2$.
2. $\varphi(2) = (-2, 1 - \sqrt{-5})$ e $\varphi(1 + \sqrt{-5}) = \bigl(-1 - \sqrt{-5}, \tfrac{(1 - \sqrt{-5})(1 + \sqrt{-5})}{2}\bigr) = (-1 - \sqrt{-5}, 3)$. Queste sono le due colonne dell'@eq:proj-ideal-idempotent.
3. $(r, s) = (-1 - \sqrt{-5}, 2)$, poiché $2(-1 - \sqrt{-5}) + (1 + \sqrt{-5}) \cdot 2 = 0$.
:::

::: answer chk:proj-idempotents
1. $e^2 = \begin{pmatrix} 4 - 2 & -4 + 2 \\ 2 - 1 & -2 + 1 \end{pmatrix} = e$, e $\operatorname{tr} e = 1$. Per colonne, l'immagine è la retta generata da $(2, 1)$ e il nucleo è la retta generata da $(1, 1)$.
2. No. Il coniugio mantiene il rango, l'identità ha rango $2$, e un idempotente di traccia $1$ in $M_2(\mathbb{Q})$ ha rango $1$ per la @prop:proj-trace-rank.
3. $ue = (3u_1, u_2)$, quindi l'immagine è $3R \oplus R$, con $2 \cdot 6 = 12$ elementi. È proiettivo, ma non libero, poiché un modulo libero su $R$ ha $6^n$ elementi.
:::

::: answer chk:proj-stably-free
1. Sì: $2 \cdot (-1) + 3 \cdot 1 = 1$. Il nucleo ha base $(-3, 2)$, per l'@exr:proj-length-two.
2. $K \oplus R \cong R^3$ per la @prop:proj-sphere, quindi $R \oplus R \oplus K \cong R \oplus R^3 = R^4$.
3. No. Se $3R \oplus R^m \cong R^n$, contando gli elementi si ottiene $2 \cdot 6^m = 6^n$, il che è impossibile, poiché il membro di sinistra è $2^{m + 1}3^m$.
:::

::: answer chk:proj-resolutions
1. $0 \to \mathbb{Z}^2 \xrightarrow{D} \mathbb{Z}^2 \to \mathbb{Z}/4 \oplus \mathbb{Z}/6 \to 0$ con $D = \operatorname{diag}(4, 6)$.
2. $d_1(y, -x) = xy - yx = 0$. Poiché $d_2(r) = (-yr, xr)$, l'elemento $r = -1$ dà $(y, -x)$.
3. La successione è esatta, ma non è una risoluzione libera, poiché $kx$ ha dimensione $1$ su $k$ e un modulo libero su $R$ ha dimensione pari.
:::

## Esercizi

::: solution exr:proj-z2-z4
1. $p(n) = 0$ esattamente quando $n$ è pari, quindi $\ker p = \{0, 2\}$. L'applicazione $\mathbb{Z}/2 \to 2R$, $1 \mapsto 2$, è una biiezione ed è $R$-lineare, poiché $r \cdot 2 = 2(r \bmod 2)$ in $R$.
2. Sia $s$ un omomorfismo e $x = s(1)$. Allora $2x = s(2 \cdot 1) = s(0) = 0$, quindi $x \in \{0, 2\}$ e $p(x) = 0 \neq 1$.
3. Per il punto 2 la successione $0 \to 2R \to R \xrightarrow{p} \mathbb{Z}/2 \to 0$ non si spezza, quindi $\mathbb{Z}/2$ non è proiettivo per la forma 2 del @thm:proj-equivalent. Per il punto 1 è isomorfo al sottomodulo $2R$ di $R$.
:::

::: solution exr:proj-z2-z6
1. Sia $s(n \bmod 2) = 3n \bmod 6$. È ben definita, poiché $3 \cdot 2 = 0$ in $R$, è $R$-lineare e $p(3) = 1$. Quindi la riduzione si spezza, $\mathbb{Z}/2$ è un addendo diretto di $R$ ed è proiettivo. Nella notazione della @prop:proj-crt-summands, $s$ è l'isomorfismo $\mathbb{Z}/2 \cong 3R$.
2. $9^2 = 81 = 6 \cdot 12 + 9$, quindi $9$ è un idempotente. Il modulo $9R = \{0, 9, 6, 3\}$ è ciclico di ordine $4$, e l'applicazione $R \to 9R$, $r \mapsto 9r$, ha nucleo $\{0, 4, 8\} = 4R$, quindi $9R \cong R/4R \cong \mathbb{Z}/4$. È un addendo diretto di $R$ per l'@eq:proj-ring-split, quindi $\mathbb{Z}/4$ è proiettivo su $\mathbb{Z}/12$.
3. No. Come nell'@exr:proj-z2-z4, una sezione $s$ della riduzione $R \to \mathbb{Z}/2$ soddisfa $2s(1) = 0$, quindi $s(1) \in \{0, 6\}$, che è pari. Quindi la successione non si spezza.
:::

::: solution exr:proj-zn-not-projective
1. Una sezione $s$ di $\mathbb{Z} \to \mathbb{Z}/n$ soddisfa $ns(1) = s(0) = 0$ in $\mathbb{Z}$, quindi $s(1) = 0$, e allora $p(s(1)) = 0 \neq 1$. La successione non si spezza.
2. $\mathbb{Z}/n$ è generato da $1$. Se fosse proiettivo, sarebbe libero per il @thm:proj-pid-free, quindi isomorfo a $\mathbb{Z}^r$. Ma $\mathbb{Z}/n$ è finito e non nullo, mentre $\mathbb{Z}^r$ è $0$ oppure infinito.
3. Per $f: \mathbb{Z}/n \to \mathbb{Z}$, $nf(1) = f(0) = 0$, quindi $f = 0$. Un sollevamento $g$ dell'identità avrebbe $pg = \mathrm{id}$, ma $g = 0$ e $\mathrm{id} \neq 0$.
:::

::: solution exr:proj-trace-rank
1. Le righe di $e^2$ sono $(1, 0, 2)e = (1, 0, 2)$, $(0, 1, 3)e = (0, 1, 3)$ e $0$. Quindi $e^2 = e$, $\operatorname{tr} e = 2$ e $e$ ha rango $2$, come prevede la @prop:proj-trace-rank.
2. Le colonne $(1, 0, 0)$, $(0, 1, 0)$ e $(2, 3, 0)$ generano il piano $v_3 = 0$, che è l'immagine. Il nucleo è dato da $v_1 + 2v_3 = 0$ e $v_2 + 3v_3 = 0$, quindi è la retta generata da $(-2, -3, 1)$.
3. Sia $g$ la matrice con colonne $(1, 0, 0)$, $(0, 1, 0)$ e $(-2, -3, 1)$, una base dell'immagine seguita da una base del nucleo. Il suo determinante è $1$, e $eg$ ha colonne $(1, 0, 0)$, $(0, 1, 0)$ e $0$, cioè è $g \operatorname{diag}(1, 1, 0)$.
4. La riduzione è $\begin{pmatrix} 1 & 0 & 0 \\ 0 & 1 & 1 \\ 0 & 0 & 0 \end{pmatrix}$. Riducendo $e^2 = e$ modulo $2$ si vede che è idempotente. La sua traccia è $2 = 0$ in $\mathbb{F}_2$ e il suo rango è $2$.
:::

::: solution exr:proj-sum-projective
1. Per la @prop:proj-crt-summands, $3R \oplus 4R = R$, che è libero di rango $1$.
2. Per la @prop:proj-direct-sum sarebbe necessario che $\mathbb{Z}/2$ fosse proiettivo, il che non avviene, come mostra l'@exr:proj-zn-not-projective.
3. Per la @prop:proj-columns, $S \cong V^2 = V \oplus V$.
:::

::: solution exr:proj-rank-one-q
1. Se $e$ è idempotente di rango $1$, allora $\operatorname{tr} e = 1$ per la @prop:proj-trace-rank, quindi $d = 1 - a$, e $\det e = 0$, poiché il rango è minore di $2$. Quindi $a(1 - a) - bc = 0$. Viceversa, se $d = 1 - a$ e $a(1 - a) = bc$, allora $\operatorname{tr} e = 1$ e $\det e = 0$, e l'identità del suggerimento dice $e^2 - e = 0$. Poiché $\det e = 0$ e $e \neq 0$, il suo rango è $1$.
2. Con $a = 0$: $d = 1$ e $bc = 0$. Quindi gli idempotenti sono $\begin{pmatrix} 0 & b \\ 0 & 1 \end{pmatrix}$ per $b \in \mathbb{Q}$ e $\begin{pmatrix} 0 & 0 \\ c & 1 \end{pmatrix}$ per $c \in \mathbb{Q}$.
3. Hanno lo stesso rango, quindi sono coniugati per la @prop:proj-trace-rank. Per $f = \begin{pmatrix} 0 & 1 \\ 0 & 1 \end{pmatrix}$, l'immagine è generata da $(1, 1)$ e il nucleo da $(1, 0)$. Con $g = \begin{pmatrix} 1 & 1 \\ 1 & 0 \end{pmatrix}$, $fg$ ha colonne $(1, 1)$ e $0$, quindi $fg = g\operatorname{diag}(1, 0)$.
:::

::: solution exr:proj-q-not-projective
Supponiamo che $F = i(\mathbb{Q}) \oplus Q'$ con $F$ libero su $(b_j)$ e $i$ iniettiva. Allora $i(1) = \sum c_j b_j \neq 0$, quindi qualche $c_j \in \mathbb{Z}$ non è $0$. Per ogni $t$, $i(1) = 2^t i(2^{-t})$, e le coordinate di $i(2^{-t})$ sono numeri interi, quindi $2^t$ divide $c_j$ per ogni $t$. Ciò è impossibile se $c_j \neq 0$. Dunque $\mathbb{Q}$ non è un addendo diretto di un modulo libero, e non è proiettivo per il @thm:proj-equivalent.
:::

::: solution exr:proj-triangular
1. $e_{11}$ e $e_{22}$ sono idempotenti con $e_{11} + e_{22} = 1$, quindi l'@eq:proj-ring-split con $e = e_{11}$ dà $R = Re_{11} \oplus Re_{22}$. Il prodotto $ae_{jj}$ mantiene la colonna $j$ di $a$. La colonna $1$ di una matrice triangolare superiore ha solo l'elemento $(1, 1)$, quindi $Re_{11}$ è l'insieme delle matrici $\begin{pmatrix} x & 0 \\ 0 & 0 \end{pmatrix}$, di dimensione $1$, e $Re_{22}$ è l'insieme delle $\begin{pmatrix} 0 & y \\ 0 & z \end{pmatrix}$, di dimensione $2$.
2. $R$ ha dimensione $3$, quindi un modulo libero ha dimensione che è un multiplo di $3$. Né $1$ né $2$ lo è. Gli addendi diretti hanno dimensioni diverse, quindi non sono isomorfi.
3. Sia $q\begin{pmatrix} 0 & y \\ 0 & z \end{pmatrix} = z$. Poiché $\begin{pmatrix} a & b \\ 0 & d \end{pmatrix}\begin{pmatrix} 0 & y \\ 0 & z \end{pmatrix} = \begin{pmatrix} 0 & ay + bz \\ 0 & dz \end{pmatrix}$, l'applicazione $q$ è $R$-lineare ed è suriettiva. Supponiamo che $s$ sia una sezione. Allora $v = s(1)$ soddisfa $q(v) = 1$, quindi $v = \begin{pmatrix} 0 & y \\ 0 & 1 \end{pmatrix}$ per un certo $y$. La matrice $e_{12} = \begin{pmatrix} 0 & 1 \\ 0 & 0 \end{pmatrix}$ ha $d = 0$, quindi agisce su $S_2$ come $0$, e $e_{12}v = s(e_{12} \cdot 1) = 0$. Ma $e_{12}v = \begin{pmatrix} 0 & 1 \\ 0 & 0 \end{pmatrix} \neq 0$. Quindi $q$ non ha sezione e $S_2$ non è proiettivo.
:::

::: solution exr:proj-length-two
1. $(a_1\ a_2)(-a_2, a_1) = 0$. Sia $a_1u + a_2v = 0$ e $t = b_1v - b_2u$. Allora $ta_1 = a_1b_1v - b_2a_1u = a_1b_1v + a_2b_2v = v$ e $-ta_2 = -b_1a_2v + a_2b_2u = a_1b_1u + a_2b_2u = u$. Quindi $(u, v) = t(-a_2, a_1)$. Se $t(-a_2, a_1) = 0$, allora $t = t(a_1b_1 + a_2b_2) = 0$. Quindi $(-a_2, a_1)$ è una base.
2. Il suo determinante è $a_1b_1 + a_2b_2 = 1$, un elemento invertibile, quindi è invertibile.
3. $(1 + x) \cdot 1 + x \cdot (-1) = 1$, quindi $b = (1, -1)$. Il nucleo ha per base $(-x, 1 + x)$, e la riga è la prima riga di $\begin{pmatrix} 1 + x & x \\ 1 & 1 \end{pmatrix}$, di determinante $1$.
:::

::: solution exr:proj-resolve-z4
1. La moltiplicazione per $2$ su $\mathbb{Z}/4$ ha nucleo $\{0, 2\}$ e immagine $\{0, 2\}$, e anche il nucleo della riduzione $R \to \mathbb{Z}/2$ è $\{0, 2\}$. Quindi la successione è esatta in ogni posizione.
2. Supponiamo che $0 \to R^{n_t} \to \cdots \to R^{n_0} \to \mathbb{Z}/2 \to 0$ sia esatta. Gli ordini sono $4^{n_i}$ e $2$, e il @lem:exsq-alternating-product dice che il loro prodotto alternato è $1$. Ha la forma $2^{\pm 1} \cdot 4^c = 2^{2c \pm 1}$ con $c \in \mathbb{Z}$, che non è mai $1$, poiché $2c \pm 1$ è dispari.
:::

::: solution exr:proj-compute-ideal
1. Se $v = c + d\sqrt{-5}$, allora $3u + (1 + \sqrt{-5})v$ ha $a - b = 3(u_1 - u_2) - 6d$ per $u = u_1 + u_2\sqrt{-5}$, quindi $a \equiv b \pmod 3$. Viceversa, $a + b\sqrt{-5} = b(1 + \sqrt{-5}) + (a - b)$ con $3 \mid a - b$.
2. Per $x = 3u + (1 + \sqrt{-5})v$, $\tfrac{-1 + \sqrt{-5}}{3}x = (-1 + \sqrt{-5})u - 2v \in R$, poiché $(1 + \sqrt{-5})(-1 + \sqrt{-5}) = -6$. Allora $\psi\varphi(x) = 3x + (1 + \sqrt{-5})\tfrac{-1 + \sqrt{-5}}{3}x = 3x - 2x = x$.
3. Le colonne sono $\varphi(3) = (3, -1 + \sqrt{-5})$ e $\varphi(1 + \sqrt{-5}) = (1 + \sqrt{-5}, -2)$, quindi $e = \begin{pmatrix} 3 & 1 + \sqrt{-5} \\ -1 + \sqrt{-5} & -2 \end{pmatrix}$. Gli elementi di $e^2$ sono $9 - 6 = 3$, $(3 - 2)(1 + \sqrt{-5})$, $(3 - 2)(-1 + \sqrt{-5})$ e $-6 + 4 = -2$, quindi $e^2 = e$, e $\operatorname{tr} e = 1$. `TestIdealThree` verifica queste proprietà e il rango $1$.
4. $e = 1 - e_I$, dove $e_I$ è la matrice dell'@eq:proj-ideal-idempotent. Quindi l'immagine di $e$, che è $\varphi(Q) \cong Q$, è l'immagine di $1 - e_I$, che è il nucleo dell'applicazione $\psi$ dell'@eq:proj-psi-phi, isomorfa a $I$ per il @thm:proj-ideal-not-free. Quindi $Q \cong I$, come mostra a mano l'@exr:proj-ideal-three.
:::

::: solution exr:proj-lean-projective
Il prodotto di due moduli liberi è libero, e Mathlib lo contiene come istanza. L'istanza `Module.Projective.of_free` lo rende allora proiettivo, e `infer_instance` trova la catena.

```lean
example : Module.Projective ℤ (ℤ × ℤ) := by
  infer_instance
```
:::

::: solution exr:proj-dual-basis
Supponiamo che $P$ sia proiettivo. Scegliamo un modulo libero $F$ con base $(b_j)_{j \in J}$ e un'applicazione suriettiva $\psi: F \to P$, e sia $\varphi$ una sezione, che esiste per la forma 2 del @thm:proj-equivalent. Poniamo $x_j = \psi(b_j)$ e sia $f_j(x)$ la coordinata $j$ di $\varphi(x)$. Ciascuna $f_j$ è un omomorfismo, solo un numero finito di coordinate di $\varphi(x)$ è non nulla, e $x = \psi\varphi(x) = \psi\bigl(\sum f_j(x)b_j\bigr) = \sum f_j(x)x_j$.

Viceversa, sia $\psi: R^{(J)} \to P$ che manda $b_j$ in $x_j$, e sia $\varphi(x) = \sum f_j(x)b_j$. Allora $\varphi$ è un omomorfismo e $\psi\varphi(x) = x$, quindi $P$ è un addendo diretto di un modulo libero, ed è proiettivo.

Per $I$, l'@eq:proj-psi-phi dà $x_1 = 2$, $x_2 = 1 + \sqrt{-5}$, $f_1(x) = -x$ e $f_2(x) = \tfrac{1 - \sqrt{-5}}{2}x$, e infatti $-2x + 3x = x$.
:::

::: solution exr:proj-ideal-three
1. Un generatore $\alpha$ dividerebbe $3$ e $1 + \sqrt{-5}$, quindi la sua norma dividerebbe $N(3) = 9$ e $N(1 + \sqrt{-5}) = 6$, e dunque dividerebbe $3$. Nessun elemento ha norma $a^2 + 5b^2 = 3$, e un elemento di norma $1$ è $\pm 1$, che non sta in $Q$ per l'@exr:proj-compute-ideal, poiché $1 \not\equiv 0 \pmod 3$.
2. Sia $\lambda = \tfrac{1 + \sqrt{-5}}{2}$. Allora $\lambda \cdot 2 = 1 + \sqrt{-5}$ e $\lambda(1 + \sqrt{-5}) = \tfrac{-4 + 2\sqrt{-5}}{2} = -2 + \sqrt{-5}$, ed entrambi stanno in $Q$. Quindi $\lambda I = (1 + \sqrt{-5}, -2 + \sqrt{-5})$, che sta in $Q$ e contiene $(1 + \sqrt{-5}) - (-2 + \sqrt{-5}) = 3$, dunque $\lambda I = Q$. La moltiplicazione per $\lambda \neq 0$ nel campo $\mathbb{Q}(\sqrt{-5})$ è iniettiva e $R$-lineare, quindi $I \cong Q$.
3. $Q \cong I$, che è proiettivo e non libero per il @thm:proj-ideal-not-free.
:::

::: solution exr:proj-not-projective-m
1. $R^n/\mathfrak{m}R^n = (R/\mathfrak{m})^n = k^n$. L'ideale $\mathfrak{m}$ è generato su $k$ dai monomi $x^iy^j$ con $i + j \geq 1$, e $\mathfrak{m}^2 = (x^2, xy, y^2)$ è generato da quelli con $i + j \geq 2$. Quindi le immagini di $x$ e $y$ formano una base di $\mathfrak{m}/\mathfrak{m}^2$.
2. $\mathfrak{m}(M \oplus N) = \mathfrak{m}M \oplus \mathfrak{m}N$, e l'applicazione quoziente funziona in ogni componente.
3. Per il @thm:proj-koszul, $0 \to R \xrightarrow{d_2} R^2 \xrightarrow{d_1} \mathfrak{m} \to 0$ è esatta, poiché $d_1$ ha immagine $\ker \varepsilon = \mathfrak{m}$. Se $\mathfrak{m}$ fosse proiettivo, questa successione si spezzerebbe per il punto 2, quindi $R^2 \cong \mathfrak{m} \oplus R$. Per i punti 1 e 2, le dimensioni dopo la riduzione darebbero $2 = 2 + 1$. Quindi $\mathfrak{m}$ non è proiettivo.
:::

::: solution exr:proj-conjugate
1. Siano $\alpha: R^n e \to R^n f$ e $\beta: R^n(1 - e) \to R^n(1 - f)$ isomorfismi, e sia $\theta(u) = \alpha(ue) + \beta(u(1 - e))$. Per il punto 2 del @thm:proj-idempotent, $R^n = R^n e \oplus R^n(1 - e) = R^n f \oplus R^n(1 - f)$, quindi $\theta$ è biiettiva. È un endomorfismo del modulo sinistro $R^n$, quindi $\theta(u) = ug$ per una certa $g \in M_n(R)$ (@thm:lmod-end-free), e analogamente $\theta^{-1}(u) = uh$. Allora $ugh = uhg = u$ per ogni $u$, quindi $gh = hg = 1$.
2. $ueg = \theta(ue) = \alpha(ue)$ appartiene a $R^n f$, quindi $uegf = ueg$. Inoltre $u(1 - e)g = \beta(u(1 - e))$ appartiene a $R^n(1 - f)$, quindi $u(1 - e)gf = 0$. Sommando, $ugf = ueg$ per ogni $u$, quindi $gf = eg$ e $f = g^{-1}eg$.
3. Su un campo, gli idempotenti $e$ e $f$ di rango $r$ hanno immagini di dimensione $r$ e complementi di dimensione $n - r$, e gli spazi vettoriali della stessa dimensione sono isomorfi. Quindi $e$ e $f$ sono coniugati per il punto 2. Matrici coniugate hanno lo stesso rango.
:::

::: solution exr:proj-kaplansky
1. Supponiamo $M \neq 0$ e prendiamo generatori $m_1, \dots, m_n$ con $n \geq 1$ il più piccolo possibile. Poiché $m_1 \in \mathfrak{m}M$ e ogni elemento di $M$ è una combinazione degli $m_i$, si ha $m_1 = r_1m_1 + \cdots + r_nm_n$ con tutti gli $r_i \in \mathfrak{m}$. Se $1 - r_1$ non fosse un elemento invertibile, starebbe in $\mathfrak{m}$, e allora anche $1 = r_1 + (1 - r_1)$ vi starebbe. Quindi $1 - r_1$ è un elemento invertibile, e $m_1 = (1 - r_1)^{-1}(r_2m_2 + \cdots + r_nm_n)$. Allora $m_2, \dots, m_n$ generano $M$, contro la scelta di $n$.
2. Sia $N = Rx_1 + \cdots + Rx_n$. Poiché le immagini degli $x_i$ generano $P/\mathfrak{m}P$, si ha $P = N + \mathfrak{m}P$. Quindi $M = P/N$ è finitamente generato con $M = \mathfrak{m}M$, e per il punto 1 $M = 0$.
3. $p$ è suriettiva per il punto 2, quindi si spezza per la forma 2 del @thm:proj-equivalent, e $R^n \cong P \oplus K$ con $K = \ker p$. Allora $K$ è finitamente generato, come quoziente di $R^n$. Riducendo modulo $\mathfrak{m}$ si ottiene $k^n \cong P/\mathfrak{m}P \oplus K/\mathfrak{m}K$, quindi $n = n + \dim_k K/\mathfrak{m}K$. Dunque $K = \mathfrak{m}K$, $K = 0$ per il punto 1, e $p$ è un isomorfismo.
4. In $\mathbb{Z}/4$ gli elementi non invertibili sono $0$ e $2$, che formano l'ideale $2\mathbb{Z}/4$. In $k[x]/(x^2)$, $a + bx$ con $a \neq 0$ ha inverso $a^{-1} - a^{-2}bx$, quindi gli elementi non invertibili sono quelli della forma $bx$, che formano l'ideale $kx$. $\mathbb{Z}/2$ è generato da un solo elemento, quindi se fosse proiettivo su $\mathbb{Z}/4$ sarebbe libero, con $4^n$ elementi. Ha $2$.
:::

::: solution exr:proj-unimodular-completion
1. Agiamo sulle colonne. La prima coordinata di $gv$ è $a_1v_1 + \cdots + a_nv_n$, quindi $\ker a = \{v : gv \in Re_2 \oplus \cdots \oplus Re_n\} = g^{-1}(Re_2 \oplus \cdots \oplus Re_n)$. Poiché $g^{-1}$ è un isomorfismo, $\ker a$ è libero con base $g^{-1}e_2, \dots, g^{-1}e_n$.
2. Per il punto 1 il modulo $K$ della @prop:proj-sphere sarebbe libero, e non lo è.
3. Sviluppiamo lungo l'ultima riga: il determinante è $a_1b_1 - a_2(-b_2) = a_1b_1 + a_2b_2 = 1$.
4. Sia $a \cdot b = 1$. Allora $R^n = \ker a \oplus Rb$ per l'@eq:proj-unimodular. Quindi $\ker a$ è finitamente generato e proiettivo, ed è libero per il @thm:proj-quillen-suslin, di rango $n - 1$ poiché gli anelli commutativi hanno numero di base invariante (@cor:lmod-ibn-commutative). Sia $v_2, \dots, v_n$ una base, e sia $h$ la matrice che ha per colonne $b, v_2, \dots, v_n$. Queste formano una base di $R^n$, quindi $h$ è invertibile e $ah = (1, 0, \dots, 0)$. Quindi $a$ è la prima riga di $h^{-1}$.
:::
