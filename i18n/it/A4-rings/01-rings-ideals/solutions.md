---
title: Soluzioni
source: content/A4-rings/01-rings-ideals/solutions.md
source_hash: "b1e509ba"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:rng-rings
1. Gli interi dispari non formano un anello: $1 + 1 = 2$ non è dispari. Gli interi con $a * b = 0$ non formano un anello nemmeno loro: un'identità $e$ darebbe $a = e * a = 0$ per ogni $a$.
2. $(a - b)(a + b) = a^2 + ab - ba - b^2$ per le proprietà distributive e la @prop:rng-basic-rules. I termini $ab - ba$ si annullano perché $ab = ba$.
3. Per il punto 3, $(-2)(-3) = 2 \cdot 3 = 6 = 0$. Direttamente, $-2 = 4$ e $-3 = 3$, e $4 \cdot 3 = 12 = 0$.
:::

::: answer chk:rng-examples
1. $(1 + 2i)(3 - i) = 3 - i + 6i - 2i^2 = 5 + 5i$, e $(1 + \sqrt{2})^2 = 3 + 2\sqrt{2}$.
2. $(1 + i)(1 + j) = 1 + i + j + k$ e $(1 + j)(1 + i) = 1 + i + j - k$, poiché $ij = k$ e $ji = -k$.
3. $\{1, 2\} + \{2, 3\} = \{1, 3\}$ e $\{1, 2\}\{2, 3\} = \{2\}$. Aggiungi $\{1, 2\}$ a entrambi i membri, usando $A + A = \emptyset$: $X = \{3\} + \{1, 2\} = \{1, 2, 3\}$.
4. $A = E_{12}$ e $B = E_{11}$: per l'@eq:rng-matrix-units, $AB = 0$ e $BA = E_{12} \neq 0$.
:::

::: answer chk:rng-units
1. Gli elementi invertibili sono $1, 2, 4, 7, 8, 11, 13, 14$, con $2^{-1} = 8$, $7^{-1} = 13$, e $1, 4, 11, 14$ sono il proprio inverso. I divisori dello zero sono $3, 5, 6, 9, 10, 12$.
2. $17 = 3 \cdot 5 + 2$ e $5 = 2 \cdot 2 + 1$. Quindi $1 = 5 - 2 \cdot 2 = 5 - 2(17 - 3 \cdot 5) = 7 \cdot 5 - 2 \cdot 17$, e $5^{-1} = 7$. Infatti $35 = 2 \cdot 17 + 1$.
3. In $\mathbb{Z}/8$ i nilpotenti sono $0, 2, 4, 6$, e gli idempotenti sono $0, 1$. In $\mathbb{Z}/10$ l'unico nilpotente è $0$, e gli idempotenti sono $0, 1, 5, 6$.
4. $(1, 1)$ è l'identità, quindi è invertibile. $(2, 1)$ non è invertibile, poiché $2$ non è invertibile in $\mathbb{Z}$. $(2, 0)$ è divisore dello zero: $(2, 0)(0, 1) = (0, 0)$.
:::

::: answer chk:rng-subrings
1. Il primo insieme è un sottoanello: contiene $1$, è chiuso rispetto alle differenze, e $(a + 2bi)(c + 2di) = (ac - 4bd) + 2(ad + bc)i$. Il secondo insieme non contiene $1$, quindi non è un sottoanello.
2. No. Non contiene $0$, e $I_2 + I_2$ ha determinante $4$.
3. Sì. Contiene $I_2$, è chiuso rispetto alle differenze, e $\begin{bmatrix} a & b \\ 0 & a \end{bmatrix} \begin{bmatrix} c & d \\ 0 & c \end{bmatrix} = \begin{bmatrix} ac & ad + bc \\ 0 & ac \end{bmatrix}$. Questo prodotto è simmetrico nei due fattori, quindi il sottoanello è commutativo.
4. $qi = -b + ai + dj - ck$ e $iq = -b + ai - dj + ck$. Coincidono esattamente quando $c = d = 0$.
:::

::: answer chk:rng-homomorphisms
1. $a \mapsto 2a$ non lo è: manda $1$ in $2$. La riduzione $\mathbb{Z}/6 \to \mathbb{Z}/3$ è ben definita poiché $3$ divide $6$, ed è un omomorfismo di anelli.
2. Il nucleo è l'ideale dei polinomi con termine noto $0$, e l'immagine è $\mathbb{Z}$.
3. No. In $\mathbb{Z}/6$, $6 \cdot 1 = 0$, quindi l'immagine di $1$ dovrebbe soddisfare $6 \cdot 1 = 0$ in $\mathbb{Z}$.
4. Il calcolo dell'@ex:rng-homomorphisms funziona con $3$ al posto di $2$, poiché $3^2 = 9 = -1$ in $\mathbb{Z}/5$.
:::

::: answer chk:rng-ideals
1. $\{0, 3, 6, 9\} = (3)$ è un ideale. $\{0, 4, 8, 1\}$ non lo è: contiene l'elemento invertibile $1$ ma non è l'intero anello.
2. $6\mathbb{Z} + 15\mathbb{Z} = 3\mathbb{Z}$, $6\mathbb{Z} \cap 15\mathbb{Z} = 30\mathbb{Z}$ e $(6\mathbb{Z})(15\mathbb{Z}) = 90\mathbb{Z}$.
3. No. I polinomi $2x$ e $-2x + 1$ appartengono all'insieme, ma la loro somma $1$ non vi appartiene.
4. $(1) = \mathbb{Z}/18$ con $18$ elementi, $(2)$ con $9$, $(3)$ con $6$, $(6)$ con $3$, $(9)$ con $2$, e $(18) = 0$ con $1$.
:::

::: answer chk:rng-simple
1. $\mathbb{Z}/7$ e $\mathbb{R}$, i campi. $\mathbb{Z}/8$ ha l'ideale $(2)$, e $\mathbb{Z}[i]$ ha l'ideale $(2)$.
2. No in entrambi i casi. Un omomorfismo $\mathbb{R} \to \mathbb{Z}$ manderebbe $\tfrac12$ in un intero $y$ con $2y = 1$. Un omomorfismo $\mathbb{Z}/5 \to \mathbb{Z}/10$ manderebbe $0 = 5 \cdot 1$ in $5 \cdot 1 = 5 \neq 0$.
3. $E_{11} \cdot E_{11} \cdot E_{11} + E_{21} E_{11} E_{12} = E_{11} + E_{22} = I_2$.
:::

## Esercizi

::: solution exr:rng-z18
1. Gli elementi invertibili sono i numeri coprimi con $18$: $1, 5, 7, 11, 13, 17$. Gli inversi sono $1^{-1} = 1$, $5^{-1} = 11$, $7^{-1} = 13$ e $17^{-1} = 17$, poiché $55 = 3 \cdot 18 + 1$, $91 = 5 \cdot 18 + 1$ e $17 = -1$.
2. I divisori dello zero sono gli altri elementi non nulli: $2, 4, 8, 10, 14, 16$, ciascuno con $a \cdot 9 = 0$; $3, 15$, ciascuno con $a \cdot 6 = 0$; e $6, 12$, ciascuno con $a \cdot 3 = 0$; e $9$, con $9 \cdot 2 = 0$. Ciò dà $11 = 18 - 1 - \varphi(18)$ divisori dello zero.
3. I nilpotenti sono i multipli di $6$: $0, 6, 12$. Gli idempotenti sono $0, 1, 9, 10$, poiché $81 = 4 \cdot 18 + 9$ e $100 = 5 \cdot 18 + 10$.
:::

::: solution exr:rng-subring-sets
1. Sì. Contiene $1$, ed è chiuso rispetto alle differenze e ai prodotti, per la formula della @sec:rng-examples con $a, b, c, d$ razionali.
2. Sì. Contiene $1 = 1/1$. Per $a/b$ e $c/d$ con $b$ e $d$ dispari, la differenza $(ad - bc)/(bd)$ e il prodotto $ac/(bd)$ hanno denominatore dispari $bd$.
3. No. Non contiene la costante $1$. È un ideale, l'ideale $(x)$.
4. Sì. Contiene $1$, e $(f - g)'(0) = 0$ e $(fg)'(0) = f'(0)g(0) + f(0)g'(0) = 0$.
5. Sì. Contiene $I_2$, è chiuso rispetto alle differenze, e il prodotto di due tali matrici è $\begin{bmatrix} aa' + 4bc' & 2(ab' + bd') \\ 2(ca' + dc') & 4cb' + dd' \end{bmatrix}$.
:::

::: solution exr:rng-kernel-product
Ogni coordinata è una riduzione, che rispetta somme e prodotti, e $\varphi(1) = (1, 1)$. Quindi $\varphi$ è un omomorfismo di anelli. Il nucleo è l'insieme degli interi divisibili per $6$ e per $4$, che è $\operatorname{lcm}(4, 6)\mathbb{Z} = 12\mathbb{Z}$. Come applicazione tra gruppi additivi, $\varphi$ identifica le classi laterali di $12\mathbb{Z}$, quindi la sua immagine ha $12$ elementi per A3. Il codominio ha $24$ elementi, quindi $\varphi$ non è suriettivo. Per esempio, $(1, 0)$ non è nell'immagine, poiché $a \equiv 1 \pmod 6$ rende $a$ dispari e $a \equiv 0 \pmod 4$ rende $a$ pari.
:::

::: solution exr:rng-square-of-sum
Prendi $A = E_{12}$ e $B = E_{21}$. Allora $A^2 = B^2 = 0$ e $AB = E_{11}$, quindi $A^2 + 2AB + B^2 = 2E_{11}$. Ma $A + B = \begin{bmatrix} 0 & 1 \\ 1 & 0 \end{bmatrix}$, e $(A + B)^2 = I_2$. In ogni anello, $(a + b)^2 = a^2 + ab + ba + b^2$, quindi $(a + b)^2 = a^2 + 2ab + b^2$ esattamente quando $ab + ba = ab + ab$, cioè quando $ba = ab$.
:::

::: solution exr:rng-nilpotents-zn
1. Se $a^m = 0$ in $\mathbb{Z}/n$, allora ogni $p_i$ divide $a^m$, quindi divide $a$ per il lemma di Euclide (@thm:euclid-lemma). Poiché i $p_i$ sono primi distinti, il loro prodotto divide $a$. Viceversa, se $p_1 \cdots p_r$ divide $a$ ed $e$ è il più grande degli $e_i$, allora $p_i^{e_i}$ divide $a^e$ per ogni $i$, quindi $n$ divide $a^e$.
2. I multipli di $p_1 \cdots p_r$ tra $0, 1, \dots, n - 1$ sono $n/(p_1 \cdots p_r)$. Per $12$, $36$ e $72$ il prodotto dei primi è $6$, e i conteggi sono $2$, $6$ e $12$.
3. Il punto 1 dà $a^e = 0$. Poiché $n \geq p_i^{e_i} \geq 2^{e_i}$, ogni $e_i$ è al più $\log_2 n \leq n$. È per questo che il passo 5 dell'@alg:rng-classify può controllare $a^n$.
:::

::: solution exr:rng-complement-idempotent
1. $(1 - e)^2 = 1 - 2e + e^2 = 1 - 2e + e = 1 - e$, e $e(1 - e) = e - e^2 = 0$, e nello stesso modo $(1 - e)e = 0$.
2. In $\mathbb{Z}/12$: $0 \leftrightarrow 1$ e $4 \leftrightarrow 9$, poiché $1 - 4 = -3 = 9$. In $\mathbb{Z}/36$: $0 \leftrightarrow 1$ e $9 \leftrightarrow 28$. In $\mathbb{Z}/72$: $0 \leftrightarrow 1$ e $9 \leftrightarrow 64$.
3. L'applicazione rispetta somme e prodotti, poiché $(ab)e = (ae)(be)$ per $e^2 = e$ e commutatività, e lo stesso vale per $1 - e$. Se $ae = 0$ e $a(1 - e) = 0$, allora $a = ae + a(1 - e) = 0$, quindi l'applicazione è iniettiva. È anche suriettiva: $(xe, y(1 - e))$ è l'immagine di $xe + y(1 - e)$. Quindi $R \cong Re \times R(1 - e)$. Per $\mathbb{Z}/12$ e $e = 4$ ciò dà $\mathbb{Z}/12 \cong \mathbb{Z}/3 \times \mathbb{Z}/4$.
:::

::: solution exr:rng-gaussian-units
1. $N(zw) = zw\overline{zw} = z\bar z w \bar w = N(z)N(w)$, poiché la coniugazione rispetta i prodotti e $\mathbb{C}$ è commutativo.
2. Se $zw = 1$, allora $N(z)N(w) = N(1) = 1$ con interi positivi $N(z)$ e $N(w)$, quindi $N(z) = 1$. Viceversa, se $N(z) = 1$, allora $z\bar z = 1$ con $\bar z \in \mathbb{Z}[i]$.
3. $a^2 + b^2 = 1$ con interi $a, b$ dà $(a, b) = (\pm 1, 0)$ oppure $(0, \pm 1)$. Quindi gli elementi invertibili sono $\pm 1$ e $\pm i$. Le potenze di $i$ sono $i, -1, -i, 1$, quindi il gruppo è ciclico di ordine $4$, generato da $i$.
:::

::: solution exr:rng-finite-domain
Sia $a \neq 0$. Se $ax = ay$, allora $a(x - y) = 0$, quindi $x - y = 0$, poiché $R$ non ha divisori dello zero. Quindi $x \mapsto ax$ è iniettiva. Un'applicazione iniettiva da un insieme finito in sé stesso è suriettiva, quindi $ab = 1$ per un certo $b$. Poiché $R$ è commutativo, $a$ è invertibile. L'anello $\mathbb{Z}$ mostra che la finitudine è necessaria: non ha divisori dello zero, ma $2$ non è invertibile.
:::

::: solution exr:rng-ideals-zn
1. Se $\pi(a), \pi(b) \in I$, allora $\pi(a - b) = \pi(a) - \pi(b) \in I$ e $\pi(ra) = \pi(r)\pi(a) \in I$. Contiene $n\mathbb{Z}$, poiché $\pi(n) = 0 \in I$.
2. Per il @thm:rng-ideals-of-z, $J = d\mathbb{Z}$ per un certo $d \geq 0$. Poiché $n \in J$, $d$ divide $n$, quindi $d \geq 1$. Allora $I = \pi(J)$ è l'insieme dei multipli di $d$ in $\mathbb{Z}/n$, cioè $(d)$. L'ideale $(d)$ ha $n/d$ elementi, quindi divisori distinti danno ideali distinti.
3. I divisori di $30$ sono $1, 2, 3, 5, 6, 10, 15, 30$, quindi ci sono otto ideali. L'ideale $(d)$ è contenuto in $(e)$ esattamente quando $e$ divide $d$. Poiché $30 = 2 \cdot 3 \cdot 5$, lo schema è il cubo dei sottoinsiemi di $\{2, 3, 5\}$, come nel pannello sinistro della @fig:rng-subset-ring.
:::

::: solution exr:rng-nilpotent-unit
1. Sia $a^m = 0$. Allora $(1 + a)(1 - a + a^2 - \dots + (-1)^{m-1}a^{m-1}) = 1 + (-1)^{m-1}a^m = 1$, e il prodotto nell'altro ordine è lo stesso. Quindi $1 + a$ è invertibile. Applica questo a $-a$, che è anch'esso nilpotente, per vedere che $1 - a$ è invertibile.
2. $u + a = u(1 + u^{-1}a)$. Poiché $R$ è commutativo, $(u^{-1}a)^m = u^{-m}a^m = 0$, quindi $1 + u^{-1}a$ è invertibile per il punto 1, e lo è il prodotto.
3. In $\mathbb{Z}/72$, $6^3 = 216 = 0$, quindi $7^{-1} = 1 - 6 + 36 = 31$. Infatti $7 \cdot 31 = 217 = 3 \cdot 72 + 1$. Per la matrice, $N^2 = E_{13}$ e $N^3 = 0$, quindi $(I_3 + N)^{-1} = I_3 - N + N^2 = \begin{bmatrix} 1 & -1 & 1 \\ 0 & 1 & -1 \\ 0 & 0 & 1 \end{bmatrix}$.
4. $u = E_{12} + E_{21}$ è invertibile, poiché $u^2 = I_2$, e $a = -E_{12}$ è nilpotente. Ma $u + a = E_{21}$ non è invertibile.
:::

::: solution exr:rng-matrix-ideals
Sia $I$ un ideale bilatero non nullo di $M_n(F)$, e sia $A \in I$ con $A_{kl} = c \neq 0$. Per l'@eq:rng-matrix-units, $E_{ik} A E_{lj} = cE_{ij}$ per ogni $i, j$, e questo appartiene a $I$. Moltiplica per $c^{-1}I_n$ per ottenere $E_{ij} \in I$. Allora $I_n = E_{11} + \dots + E_{nn} \in I$, quindi $I = M_n(F)$.

Per un anello commutativo $R$ e un ideale $J$ di $M_n(R)$, sia $I$ l'insieme degli elementi in posizione $(1, 1)$ delle matrici di $J$. È un ideale di $R$: le somme e i multipli per $rI_n$ restano in $J$. Per $A \in J$, $E_{1k}AE_{l1} = A_{kl}E_{11}$ appartiene a $J$, quindi ogni elemento di $A$ appartiene a $I$, e $J \subseteq M_n(I)$. Viceversa, per $c \in I$ qualche $A \in J$ ha $A_{11} = c$, e allora $E_{i1}AE_{1j} = cE_{ij} \in J$. Quindi ogni matrice con elementi in $I$, somma di tali termini, appartiene a $J$. Quindi $J = M_n(I)$. Poiché un ideale $M_n(I)$ soddisfa il criterio per gli ideali, questi sono tutti gli ideali. Per $R = \mathbb{Z}$, gli ideali bilateri di $M_2(\mathbb{Z})$ sono gli insiemi $M_2(m\mathbb{Z})$, per $m \geq 0$.
:::

::: solution exr:rng-boolean
1. $a + a = (a + a)^2 = a^2 + a^2 + a^2 + a^2 = a + a + a + a$, quindi $a + a = 0$.
2. $a + b = (a + b)^2 = a^2 + ab + ba + b^2 = a + ab + ba + b$, quindi $ab + ba = 0$. Per il punto 1, $ba = -ba$, quindi $ab = -ba = ba$.
3. Per ogni $a$, $a(a - 1) = a^2 - a = 0$. Senza divisori dello zero, $a = 0$ oppure $a = 1$. Quindi l'anello è $\{0, 1\}$ con $1 + 1 = 0$, che è $\mathbb{Z}/2$.
:::

::: solution exr:rng-gaussian-to-z5
1. Un omomorfismo di anelli manda $a + bi$ in $a\varphi(1) + b\varphi(i) = a + bx$, quindi è determinato da $x$. Inoltre $x^2 = \varphi(i^2) = \varphi(-1) = -1$.
2. L'applicazione rispetta le somme. Per i prodotti, $(a + bi)(c + di) = (ac - bd) + (ad + bc)i$ va in $ac - bd + (ad + bc)x$, e $(a + bx)(c + dx) = ac + (ad + bc)x + bdx^2$. Questi coincidono poiché $x^2 = -1$. Manda $1$ in $1$.
3. In $\mathbb{Z}/5$, $x^2 = 4$ ha le radici $2$ e $3$, quindi ci sono due omomorfismi. In $\mathbb{Z}/3$ i quadrati sono $0$ e $1$, quindi $x^2 = 2$ non ha radici, e non ce ne sono. In $\mathbb{Z}/13$, $x^2 = 12$ ha le radici $5$ e $8$, poiché $25 = 26 - 1$, quindi ce ne sono due.
:::

::: solution exr:rng-quaternions-division
Entrambi i membri di $\overline{pq} = \bar q \bar p$ sono additivi in $p$ e in $q$, quindi basta verificarlo per $p, q \in \{1, i, j, k\}$. Per esempio, $\overline{ij} = \bar k = -k$ e $\bar j \bar i = (-j)(-i) = ji = -k$. Per $q = a + v$ con $v = bi + cj + dk$, $\bar q = a - v$, quindi $q\bar q = a^2 - v^2 = a^2 + b^2 + c^2 + d^2$ per il punto 2 dell'@exr:rng-hamilton, e $\bar q q$ è lo stesso. Allora $N(pq) = pq\overline{pq} = p q \bar q \bar p = p N(q) \bar p = N(p)N(q)$, poiché il numero reale $N(q)$ commuta con $p$. Per $q \neq 0$, $N(q) > 0$, e $q^{-1} = \bar q / N(q)$. Quindi ogni quaternione non nullo è invertibile, e $\mathbb{H}$ è un anello a divisione. Per $q = 1 + i + j + k$, $N(q) = 4$ e $q^{-1} = (1 - i - j - k)/4$.
:::

::: solution exr:rng-hamilton
1. Poiché $i^2 = -1$, l'inverso di $i$ è $-i$, e nello stesso modo $j^{-1} = -j$ e $k^{-1} = -k$. Moltiplica $ijk = -1$ a destra per $k$: $ij k^2 = -k$, quindi $ij = k$. Moltiplica $ijk = -1$ a sinistra per $i^{-1} = -i$: $jk = i$. Moltiplica $ij = k$ a sinistra per $i$: $-j = ik$. Moltiplicalo a destra per $j$: $-i = kj$. Moltiplica $jk = i$ a sinistra per $j$: $-k = ji$. Infine, $ki = k(jk) = (kj)k = -ik = j$.
2. $v = bi + cj + dk$ ha $v^2 = -(b^2 + c^2 + d^2) + bc(ij + ji) + bd(ik + ki) + cd(jk + kj)$, e ogni parentesi è $0$ per il punto 1. Quindi ogni $v$ con $b^2 + c^2 + d^2 = 1$ è radice di $x^2 + 1$, e ce ne sono infiniti. In un campo, un polinomio di grado $2$ ha al più $2$ radici, poiché $x^2 + 1 = (x - r)(x + r)$ per una radice $r$, e un prodotto di elementi non nulli di un campo è non nullo.
3. Per interi, $N(p)N(q) = N(pq)$, e $pq$ ha coefficienti interi quando $p$ e $q$ li hanno. Scritta esplicitamente, questa è l'identità di Eulero sui quattro quadrati: $(a^2 + b^2 + c^2 + d^2)(e^2 + f^2 + g^2 + h^2)$ è la somma dei quadrati dei quattro coefficienti di $pq$.
4. Scrivi $ij = x + yi + zj$ con $x, y, z$ reali. Moltiplica a sinistra per $i$. Il membro di sinistra è $i^2 j = -j$. Il membro di destra è $xi - y + z\,ij = (zx - y) + (x + zy)i + z^2 j$. Confronta i coefficienti di $j$: $z^2 = -1$, che nessun $z$ reale soddisfa.
:::

::: solution exr:rng-wedderburn
1. Il centro è un sottoanello per la @sec:rng-subrings, è commutativo, e l'inverso di un elemento centrale $a \neq 0$ è centrale, poiché $xa = ax$ dà $a^{-1}x = xa^{-1}$. Quindi $Z$ è un campo finito, con $q \geq 2$ elementi. L'anello $D$ è uno spazio vettoriale su $Z$ con il prodotto come moltiplicazione scalare. Se ha dimensione $n$, allora $|D| = q^n$.
2. $C(a)$ contiene $1$ e $Z$, ed è chiuso rispetto alle differenze, ai prodotti e agli inversi di elementi non nulli, con lo stesso calcolo del punto 1. Quindi è un anello a divisione e uno spazio vettoriale su $Z$, con $q^d$ elementi. La moltiplicazione a sinistra rende $D$ uno spazio vettoriale su $C(a)$, di una certa dimensione $m$. Quindi $q^n = q^{dm}$, e $d$ divide $n$.
3. Il centro del gruppo $D^{\times}$ è $Z^{\times}$, di ordine $q - 1$. Il centralizzatore di $a$ in $D^{\times}$ è $C(a)^{\times}$, di ordine $q^{d_a} - 1$, quindi la classe di $a$ ha $(q^n - 1)/(q^{d_a} - 1)$ elementi per la @prop:act-class-size. Una classe ha più di un elemento esattamente quando $a \notin Z$, cioè quando $d_a < n$. L'equazione delle classi (@thm:act-class-equation) è la formula enunciata.
4. Per un divisore $d < n$ di $n$, $x^n - 1 = \Phi_n(x) \cdot \prod_{e \mid n, e < n} \Phi_e(x)$, e $x^d - 1$ è il prodotto dei $\Phi_e$ con $e \mid d$, ciascuno dei quali compare nel secondo fattore. Quindi $(x^n - 1)/(x^d - 1) = \Phi_n(x) g(x)$ con $g$ prodotto di polinomi a coefficienti interi. Per $x = q$, $\Phi_n(q)$ divide ogni termine della somma e $q^n - 1$, quindi divide $q - 1$.
5. Per $\zeta \neq 1$ sulla circonferenza goniometrica, $|q - \zeta| > q - 1$, poiché $1$ è il punto della circonferenza goniometrica più vicino a $q$. Per $n \geq 2$ tutte le radici $\zeta$ di $\Phi_n$ sono diverse da $1$, quindi $|\Phi_n(q)| = \prod |q - \zeta| > (q - 1)^{\varphi(n)} \geq q - 1$. Ciò contraddice il punto 4, quindi $n = 1$, e $D = Z$ è commutativo.
:::

::: solution exr:rng-classify-compute
1. Per ogni $n \leq 100$ il programma trova $\varphi(n)$ elementi invertibili, $n - 1 - \varphi(n)$ divisori dello zero, $n/(p_1 \cdots p_r)$ nilpotenti e $2^r$ idempotenti, dove $p_1, \dots, p_r$ sono i primi distinti di $n$.
2. Il maggior numero di nilpotenti: $n = 64$, con $32$. Il maggior numero di idempotenti: $8 = 2^3$, per gli otto numeri $30, 42, 60, 66, 70, 78, 84, 90$ con tre fattori primi. Nessun $n \leq 100$ ne ha quattro, poiché $2 \cdot 3 \cdot 5 \cdot 7 = 210$.
3. Questi $n$ sono $44$: i numeri pari da $6$ a $100$ che non sono potenze di $2$. Dimostrazione: più divisori dello zero di elementi invertibili significa $\varphi(n) < (n - 1)/2$. Se $n = 2^k$, allora $\varphi(n) = n/2$, che è troppo grande. Se $n$ è pari con un fattore primo dispari $p$, allora $\varphi(n) \leq n \cdot \tfrac12 \cdot \tfrac23 = n/3 < (n - 1)/2$ per $n \geq 6$. Se $n \leq 100$ è dispari, ha al più due fattori primi, poiché $3 \cdot 5 \cdot 7 = 105$. Allora $\varphi(n) \geq n \cdot \tfrac23 \cdot \tfrac45 > n/2$.

Un breve programma in Go:

```text
for n := 2; n <= 100; n++ {
    c := zn.New(n).Count()
    fmt.Println(n, c.Units, c.ZeroDivisors, c.Nilpotents, c.Idempotents)
}
```
:::
