---
title: Soluzioni
source: content/A6-modules/01-modules-over-rings/solutions.md
source_hash: "0d1cc487"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:lmod-concrete
1. No: $3 \cdot 1 = 3 \neq 0$ in $\mathbb{Z}/6$, quindi $3$ non annulla $\mathbb{Z}/6$. Sì: $3$ annulla $\mathbb{Z}/3 \oplus \mathbb{Z}/3$, quindi è un $\mathbb{Z}/3$-modulo, un piano su $\mathbb{F}_3$.
2. L'unico autovalore è $2$, e i suoi autovettori generano $\langle e_1 \rangle$. Quindi i sottomoduli sono $0$, $\langle e_1 \rangle$ e $\mathbb{Q}^2$.
3. No. I prodotti sono $\begin{pmatrix} 1 & 2 \\ 0 & 2 \end{pmatrix}$ e $\begin{pmatrix} 1 & 1 \\ 0 & 2 \end{pmatrix}$, quindi le matrici non commutano.
:::

::: answer chk:lmod-left
1. $1 - g + g^2 + g - g^2 + g^3 = 1 + g^3 = 2$, poiché $g^3 = 1$.
2. Le rette di $\mathbb{F}_2^2$ sono $\langle e_1 \rangle$, $\langle e_2 \rangle$ e $\langle e_1 + e_2 \rangle$. La matrice $\begin{pmatrix} 1 & 1 \\ 0 & 1 \end{pmatrix}$ manda $e_2$ in $e_1 + e_2$, e $\begin{pmatrix} 1 & 0 \\ 0 & 0 \end{pmatrix}$ manda $e_1 + e_2$ in $e_1$. Quindi solo $\langle e_1 \rangle$ è un sottomodulo, e i sottomoduli sono $0$, $\langle e_1 \rangle$ e $\mathbb{F}_2^2$.
3. Un omomorfismo $D$ dovrebbe soddisfare $D(x \cdot 1) = x D(1)$. Ma $D(x) = 1$ e $xD(1) = 0$.
:::

::: answer chk:lmod-right
1. $\begin{pmatrix} a & b \\ 0 & 0 \end{pmatrix}\begin{pmatrix} p & q \\ r & s \end{pmatrix} = \begin{pmatrix} ap + br & aq + bs \\ 0 & 0 \end{pmatrix}$, quindi l'insieme è chiuso per moltiplicazione a destra. Ma $\begin{pmatrix} 0 & 0 \\ 1 & 0 \end{pmatrix}\begin{pmatrix} a & b \\ 0 & 0 \end{pmatrix} = \begin{pmatrix} 0 & 0 \\ a & b \end{pmatrix}$, quindi non è un ideale sinistro.
2. $i * j = ji = -k$.
3. Un modulo sinistro su $M_2(k)$, tramite $AX$, e un modulo destro su $M_3(k)$, tramite $XB$. Il prodotto $BX$ con $B \in M_3(k)$ non è definito.
:::

::: answer chk:lmod-carry-over
1. $\operatorname{Ann}(e_1)$ è l'insieme delle $\begin{pmatrix} 0 & b \\ 0 & d \end{pmatrix}$, e $\operatorname{Ann}(e_2)$ è l'insieme delle $\begin{pmatrix} a & 0 \\ 0 & 0 \end{pmatrix}$.
2. No. Per $\varphi = \mathrm{id}$ su $M = k^2$ e $r = E_{11}$, l'applicazione $m \mapsto E_{11}m$ non è un omomorfismo, poiché $E_{11}(E_{12}e_2) = e_1$ mentre $E_{12}(E_{11}e_2) = 0$.
3. L'applicazione è un omomorfismo esattamente quando $r$ commuta con tutto $\mathbb{H}$, cioè $r \in \mathbb{R}$, il centro di $\mathbb{H}$.
:::

::: answer chk:lmod-endomorphisms
1. $\operatorname{End}_\mathbb{Z}(\mathbb{Z}/12) \cong \mathbb{Z}/12$, per il @thm:lmod-end-of-r. I suoi idempotenti sono $0$, $1$, $4$ e $9$.
2. $M_2(k)^{\mathrm{op}}$, che è isomorfa a $M_2(k)$ tramite la trasposizione.
3. Il commutante è l'insieme delle matrici a blocchi $\operatorname{diag}(B, c)$ con $B \in M_2(k)$ e $c \in k$. Una tale matrice è idempotente quando $B^2 = B$ e $c \in \{0, 1\}$. Quindi $B$ è $0$, $I$, o una proiezione di rango $1$ lungo un'altra retta, e $c$ è $0$ o $1$.
:::

::: answer chk:lmod-quivers
1. La matrice ha rango $1$, quindi la rappresentazione è $P_1 \oplus S_1 \oplus S_2$.
2. I cammini sono $e_1$, $e_2$, $e_3$, $a : 1 \to 2$, $b : 2 \to 3$ e $ba$. Quindi $\dim kQ = 6$.
3. $kA_2e_1$ ha come base $e_1$ e $a$. Allora $V_1 = e_1(kA_2e_1) = ke_1$ e $V_2 = ka$, e la freccia manda $e_1$ in $a$. Quindi è $P_1$.
:::

::: answer chk:lmod-free
1. Un isomorfismo $\mathbb{Z}^2 \cong \mathbb{Z}^3$ darebbe matrici con $AB = I_2$ e $BA = I_3$. Riducendo modulo $2$ si ottiene lo stesso su $\mathbb{F}_2$, quindi $\mathbb{F}_2^2 \cong \mathbb{F}_2^3$, il che è falso.
2. $v_5 = v_{2 \cdot 2 + 1}$ è dispari. Quindi $s_1t_1(v_5) = s_1(0) = 0$ e $s_2t_2(v_5) = s_2(v_2) = v_5$.
3. $A = \begin{pmatrix} 1 & 0 & 0 \\ 0 & s_1 & s_2 \end{pmatrix}$ e $B = \begin{pmatrix} 1 & 0 \\ 0 & t_1 \\ 0 & t_2 \end{pmatrix}$. Allora $AB = I_2$ e $BA = I_3$ per l'@eq:lmod-cuntz.
:::

## Esercizi

::: solution exr:lmod-z6-z4
1. $n = \operatorname{lcm}(6, 4) = 12$. Quindi $M$ è un $\mathbb{Z}/12$-modulo.
2. $2M = \{0, 2, 4\} \oplus \{0, 2\}$, con $6$ elementi.
3. $2a = 0$ in $\mathbb{Z}/6$ dà $a \in \{0, 3\}$, e $2b = 0$ in $\mathbb{Z}/4$ dà $b \in \{0, 2\}$. Quindi ci sono $4$ tali elementi.
:::

::: solution exr:lmod-nilpotent
1. $A^2 = \begin{pmatrix} 1 - 1 & -1 + 1 \\ 1 - 1 & -1 + 1 \end{pmatrix} = 0$.
2. $A(x, y) = (x - y, x - y)$, quindi $\ker A = \operatorname{im} A = \langle (1, 1) \rangle$. Una retta come sottomodulo è generata da un autovettore, e l'unico autovalore è $0$. Quindi i sottomoduli sono $0$, $\langle (1, 1) \rangle$ e $\mathbb{Q}^2$.
3. Prendiamo $b_2 = e_1$ e $b_1 = Ab_2 = (1, 1)$, e sia $Q$ la matrice con colonne $b_1$, $b_2$. Allora $Q^{-1}AQ = N$. Quindi $P = Q^{-1} = \begin{pmatrix} 0 & 1 \\ 1 & -1 \end{pmatrix}$, e $m \mapsto Pm$ è un isomorfismo $V_A \to V_N$, poiché $PA = NP$.
:::

::: solution exr:lmod-left-ideals
1. Le righe di $BA$ sono combinazioni delle righe di $A$, quindi appartengono a $W$. Ognuna delle due righe può essere un qualsiasi vettore di $W$, quindi $\dim L_W = 2\dim W$.
2. Sia $L$ un ideale sinistro e $W$ lo spazio generato dalle righe di tutte le sue matrici, quindi $L \subseteq L_W$. Se $A \in L$ ha la riga $w$ nella riga $i$, allora $E_{1i}A$ ha prima riga $w$ e seconda riga $0$, e $E_{2i}A$ ha seconda riga $w$ e prima riga $0$. Questi appartengono a $L$, e le loro somme danno tutto $L_W$. Quindi $L = L_W$, e $\dim L = 2$ impone $\dim W = 1$.
3. Una per ogni retta di $\mathbb{F}_2^2$, quindi $3$.
:::

::: solution exr:lmod-matrices-bimodule
Gli assiomi sono le regole dell'algebra di matrici, e $(AX)B = A(XB)$ è l'associatività. L'insieme con ultima colonna $0$ è un sottomodulo sinistro, poiché l'ultima colonna di $AX$ è $A$ per l'ultima colonna di $X$. Per $n \geq 2$ non è un sottobimodulo: se $B$ scambia la prima e l'ultima colonna, allora $XB$ ha come ultima colonna la prima colonna di $X$.
:::

::: solution exr:lmod-transpose-op
1. La trasposizione è additiva, biiettiva e conserva $I$. L'elemento $(i, j)$ di $(BA)^{\mathsf{T}}$ è $\sum_k b_{jk}a_{ki}$, e l'elemento $(i, j)$ del prodotto di $A^{\mathsf{T}}$ e $B^{\mathsf{T}}$ in $M_n(R^{\mathrm{op}})$ è $\sum_k a_{ki} * b_{jk} = \sum_k b_{jk}a_{ki}$. Quindi $(A * B)^{\mathsf{T}} = A^{\mathsf{T}}B^{\mathsf{T}}$ in $M_n(R^{\mathrm{op}})$.
2. $k^{\mathrm{op}} = k$ poiché $k$ è commutativo.
3. Poniamo $A \cdot u = uA^{\mathsf{T}}$. Allora $(AB) \cdot u = uB^{\mathsf{T}}A^{\mathsf{T}} = A \cdot (B \cdot u)$. L'applicazione $u \mapsto u^{\mathsf{T}}$ manda $uA^{\mathsf{T}}$ in $Au^{\mathsf{T}}$, quindi è un isomorfismo sulle colonne.
:::

::: solution exr:lmod-end-zn
1. I $\mathbb{Z}$-omomorfismi di $\mathbb{Z}/n$ sono i suoi $\mathbb{Z}/n$-omomorfismi, quindi il @thm:lmod-end-of-r dà $(\mathbb{Z}/n)^{\mathrm{op}} = \mathbb{Z}/n$. Direttamente, $\varphi$ è $m \mapsto ma$ con $a = \varphi(1)$.
2. $e^2 = e$ significa $n \mid e(e - 1)$. Poiché $\gcd(e, e - 1) = 1$, poniamo $a = \gcd(n, e)$ e $b = \gcd(n, e - 1)$; allora $n = ab$ con $\gcd(a, b) = 1$. Viceversa, per $n = ab$ con $\gcd(a, b) = 1$, il teorema cinese dei resti dà esattamente un $e$ con $e \equiv 0 \bmod a$ e $e \equiv 1 \bmod b$. Ogni potenza di un primo di $n$ va in $a$ o in $b$, quindi ci sono $2^r$ idempotenti.
3. $60 = 4 \cdot 3 \cdot 5$ dà $8$ idempotenti: $0, 1, 16, 21, 25, 36, 40, 45$. L'addendo diretto $e\mathbb{Z}/60$ è $\mathbb{Z}/b$, dove $b$ è il prodotto delle potenze di primi modulo cui $e \equiv 1$. Quindi $16$ dà $\mathbb{Z}/15 \oplus \mathbb{Z}/4$, $21$ dà $\mathbb{Z}/20 \oplus \mathbb{Z}/3$, $25$ dà $\mathbb{Z}/12 \oplus \mathbb{Z}/5$, $36$, $40$ e $45$ danno le stesse tre con gli addendi diretti nell'altro ordine, e $0$ e $1$ danno $0 \oplus \mathbb{Z}/60$ e $\mathbb{Z}/60 \oplus 0$.
:::

::: solution exr:lmod-c2-modules
1. $v_+ = \frac12(v + Tv)$ soddisfa $Tv_+ = v_+$, e $v_- = \frac12(v - Tv)$ soddisfa $Tv_- = -v_-$, poiché $T^2 = I$. Quindi $V$ è la somma degli autospazi relativi a $1$ e $-1$, e la somma è diretta.
2. $T$ è simile a $I$, a $-I$ o a $\operatorname{diag}(1, -1)$, a seconda delle dimensioni dei due autospazi. Questi sono tre moduli non isomorfi.
3. $T^2 = \begin{pmatrix} 1 & 2 \\ 0 & 1 \end{pmatrix} = I$ su $\mathbb{F}_2$. La sua unica retta invariante è $\langle e_1 \rangle$, poiché $Te_2 = e_1 + e_2$ e $T(e_1 + e_2) = e_2$. Quindi $V$ non è somma di due rette. Il punto 1 non vale perché $\frac12$ non esiste in $\mathbb{F}_2$.
:::

::: solution exr:lmod-quaternion-op
Il coniugio è additivo, biiettivo, conserva $1$, e $\overline{pq} = \bar q\,\bar p = \bar p * \bar q$. Quindi è un isomorfismo $\mathbb{H} \to \mathbb{H}^{\mathrm{op}}$. Per un modulo destro, $(pq) \cdot m = m\bar q\,\bar p = p \cdot (q \cdot m)$. Sul modulo destro $\mathbb{H}$, $i \cdot m = m\bar i = -mi$; per esempio $i \cdot j = -ji = k$.
:::

::: solution exr:lmod-ibn-op
Per la @prop:lmod-iso-matrices, $R^m \cong R^n$ dà matrici su $R$ con $AB = I_m$ e $BA = I_n$. Il calcolo dell'@exr:lmod-transpose-op funziona anche per matrici rettangolari, quindi su $R^{\mathrm{op}}$ le trasposte soddisfano $B^{\mathsf{T}}A^{\mathsf{T}} = I_m$ e $A^{\mathsf{T}}B^{\mathsf{T}} = I_n$. Quindi $(R^{\mathrm{op}})^n \cong (R^{\mathrm{op}})^m$. Lo stesso passaggio da $R^{\mathrm{op}}$ a $(R^{\mathrm{op}})^{\mathrm{op}} = R$ dà il viceversa. I moduli destri su $R$ sono moduli sinistri su $R^{\mathrm{op}}$, quindi il numero di base invariante per i moduli destri è la stessa condizione.
:::

::: solution exr:lmod-rotation-c3
1. Un sottomodulo diverso da $0$ e $\mathbb{R}^2$ è una retta che $T$ manda in se stessa, generata da un autovettore reale. Il polinomio caratteristico di $T$ è $x^2 + x + 1$, che non ha radici reali.
2. Gli autovalori sono $\omega = e^{2\pi i/3}$ e $\bar\omega$, con autovettori $(1, -i)$ e $(1, i)$. I sottomoduli sono $0$, $\mathbb{C}(1, -i)$, $\mathbb{C}(1, i)$ e $\mathbb{C}^2$.
3. Gli endomorfismi sono le matrici che commutano con $T$. Poiché $T$ non è scalare, sono della forma $aI + bT$, e $\mathbb{R}[T] \cong \mathbb{R}[x]/(x^2 + x + 1) \cong \mathbb{C}$, un campo.
:::

::: solution exr:lmod-compute-pairs
La funzione `CommutingPairClasses(2)` del pacchetto restituisce $88$ coppie e $28$ classi. A mano: le due matrici scalari commutano con tutte le $16$ matrici, e ciascuna delle altre $14$ matrici ha un commutante di dimensione $2$, con $4$ elementi. Quindi ci sono $2 \cdot 16 + 14 \cdot 4 = 88$ coppie. Le classi si possono contare anche a mano. Fissiamo $A_1$ a meno di coniugio, tra $0$, $I$, $N$, $I + N$, $\operatorname{diag}(1, 0)$ e la matrice compagna $C$ di $x^2 + x + 1$. Per $A_1 = 0$ e $A_1 = I$, $A_2$ è una qualsiasi matrice a meno di coniugio, il che dà $6$ classi ciascuno. Per le altre quattro, il commutante ha $4$ elementi, e gli elementi invertibili del commutante fissano ciascuna di esse per coniugio, il che dà $4$ classi ciascuna. Il totale è $6 + 6 + 4 \cdot 4 = 28$.
:::

::: solution exr:lmod-lean-units
I prodotti sono $E_{12}E_{21} = E_{11}$ e $E_{21}E_{12} = E_{22}$, e questi differiscono nell'elemento $(1, 1)$. Entrambe le matrici hanno elementi in $\mathbb{Z}$ e solo quattro elementi, quindi Lean può calcolarle, e `decide` chiude l'obiettivo:

```lean
example : Matrix.single (0 : Fin 2) (1 : Fin 2) (1 : ℤ) * Matrix.single 1 0 1 ≠
    Matrix.single 1 0 1 * Matrix.single 0 1 1 := by
  decide
```

Una dimostrazione che mostra l'elemento: supponiamo che i due prodotti siano uguali, prendiamo l'elemento $(0, 0)$ di entrambi i membri e semplifica. Il membro sinistro dà $1$ e quello destro dà $0$.

```lean
example : Matrix.single (0 : Fin 2) (1 : Fin 2) (1 : ℤ) * Matrix.single 1 0 1 ≠
    Matrix.single 1 0 1 * Matrix.single 0 1 1 := by
  intro h
  have := congrFun (congrFun h 0) 0
  simp [Matrix.mul_apply, Matrix.single] at this
```

Entrambe le dimostrazioni sono state verificate con Mathlib.
:::

::: solution exr:lmod-end-right
Sia $\varphi$ un endomorfismo di $R_R$, e poniamo $a = \varphi(1)$. Allora $\varphi(r) = \varphi(1 \cdot r) = \varphi(1)r = ar$, quindi $\varphi = \lambda_a$, e ogni $\lambda_a$ è un omomorfismo poiché $\lambda_a(rs) = ars = \lambda_a(r)s$. Ora $\lambda_a\lambda_b(r) = abr = \lambda_{ab}(r)$, quindi l'ordine è conservato. Gli endomorfismi agiscono a sinistra e gli scalari a destra, quindi non interferiscono; per un modulo sinistro entrambi agiscono a sinistra, e appare l'inversione. Se $R$ è commutativo, allora $R^{\mathrm{op}} = R$ ed entrambi dicono $\operatorname{End}_R(R) \cong R$.
:::

::: solution exr:lmod-t2-summands
1. Per $e = \begin{pmatrix} a & b \\ 0 & d \end{pmatrix}$, $e^2 = e$ dà $a^2 = a$, $d^2 = d$ e $b(a + d) = b$. Quindi gli idempotenti sono $0$, $I$, $\begin{pmatrix} 1 & b \\ 0 & 0 \end{pmatrix}$ e $\begin{pmatrix} 0 & b \\ 0 & 1 \end{pmatrix}$ per ogni $b$.
2. $Re_{11}$ è l'insieme delle $\begin{pmatrix} a & 0 \\ 0 & 0 \end{pmatrix}$, una copia del sottomodulo $\langle e_1 \rangle$ delle colonne. $Re_{22}$ è l'insieme delle $\begin{pmatrix} 0 & b \\ 0 & d \end{pmatrix}$, una copia di tutte le colonne $k^2$. Poiché $e_{11} + e_{22} = 1$, ${}_RR = Re_{11} \oplus Re_{22}$.
3. Per il @thm:lmod-end-of-r, gli idempotenti di $\operatorname{End}_R(R)$ sono le applicazioni $r \mapsto re$ per gli idempotenti $e$ di $R$. Per $e = \begin{pmatrix} 1 & b \\ 0 & 0 \end{pmatrix}$, $N = Re$ è l'insieme delle $\begin{pmatrix} x & xb \\ 0 & 0 \end{pmatrix}$ e $K = R(1 - e) = Re_{22}$. Quindi le scomposizioni sono ${}_RR = Re \oplus Re_{22}$, una per ogni $b \in k$. La moltiplicazione a destra per $e_{11}$ è un isomorfismo $Re \to Re_{11}$, quindi gli addendi diretti sono sempre isomorfe a $Re_{11}$ e $Re_{22}$, benché il sottomodulo $Re$ cambi con $b$.
:::

::: solution exr:lmod-double-commutant
1. Con $Je_1 = 0$, $Je_2 = e_1$ e $Je_3 = e_2$, il vettore $e_3$ è ciclico. Se $XJ = JX$, scriviamo $Xe_3 = ae_3 + be_2 + ce_1 = p(J)e_3$ con $p = a + bx + cx^2$. Allora $X$ e $p(J)$ coincidono su $e_3$, $Je_3$ e $J^2e_3$, una base, quindi $X = p(J)$. Le matrici $I$, $J$, $J^2$ sono linearmente indipendenti, quindi la dimensione è $3$.
2. Una matrice commuta con ogni $a + bJ + cJ^2$ esattamente quando commuta con $J$. Quindi $\{J\}'' = \{J\}'$.
3. Il test del pacchetto per $J_3(0)$ dà la dimensione $3$.
:::

::: solution exr:lmod-weyl-charp
1. La moltiplicazione per $x$ manda $(x^p)$ in se stesso. Anche la derivata lo fa, poiché $(x^pg)' = px^{p-1}g + x^pg' = x^pg'$. Quindi entrambe agiscono su $k[x]/(x^p)$, e l'@eq:lmod-weyl vale lì perché vale su $k[x]$. Il quoziente ha dimensione $p$.
2. Le tracce danno $0 = \operatorname{tr}(PQ - QP) = \operatorname{tr}(I) = n \cdot 1$ in $k$, quindi $p \mid n$.
3. Per induzione, $\partial X^n - X^n\partial = nX^{n-1}$: da $n$ a $n + 1$, $\partial X^{n+1} = (X^n\partial + nX^{n-1})X = X^n(X\partial + 1) + nX^n = X^{n+1}\partial + (n + 1)X^n$. Per $n = p$ il membro destro è $0$. Allo stesso modo $X\partial^n - \partial^nX = -n\partial^{n-1}$. Quindi $X^p$ e $\partial^p$ commutano con entrambi i generatori, quindi con tutto $A_1$.
:::

::: solution exr:lmod-kronecker
1. Un isomorfismo è una coppia di scalari non nulli $(f_1, f_2)$ con $f_2a = a'f_1$ e $f_2b = b'f_1$, quindi $(a', b') = (f_2/f_1)(a, b)$.
2. $(0, 0) = (k \rightrightarrows 0) \oplus (0 \rightrightarrows k)$. Una scomposizione di $(a, b)$ in addendi diretti non nulli deve decomporre il vettore di dimensione $(1, 1)$ come $(1, 0) + (0, 1)$, e allora entrambe le applicazioni sono $0$. Quindi $(a, b) \neq (0, 0)$ è indecomponibile, e per il punto 1 le classi sono i punti $(a : b)$ della retta proiettiva.
3. Su un campo infinito la retta proiettiva è infinita. Il grafo del quiver di Kronecker ha un arco doppio, quindi non è un diagramma di Dynkin [@gabriel1972].
:::

::: solution exr:lmod-hamilton
1. Un sottomodulo non nullo contiene qualche $q \neq 0$, quindi $q^{-1}q = 1$, quindi tutto $\mathbb{H}$.
2. $\operatorname{End}_\mathbb{H}(\mathbb{H}) \cong \mathbb{H}^{\mathrm{op}} \cong \mathbb{H}$.
3. Per $w \in \mathbb{C}$, $wj = j\bar w$. Quindi $q = z + wj$ manda $1$ in $1 \cdot z + j\bar w$ e $j$ in $zj + wj^2 = 1 \cdot (-w) + j\bar z$. La sua matrice è $\begin{pmatrix} z & -w \\ \bar w & \bar z \end{pmatrix}$. Quindi $i$, $j$ e $k = ij$ danno $\begin{pmatrix} i & 0 \\ 0 & -i \end{pmatrix}$, $\begin{pmatrix} 0 & -1 \\ 1 & 0 \end{pmatrix}$ e $\begin{pmatrix} 0 & -i \\ -i & 0 \end{pmatrix}$. Il prodotto dei primi due è il terzo, e il suo quadrato è $-I$, quindi $ijk = k^2 = -1$.
4. Un $\mathbb{H}$-modulo $M$ di dimensione finita su $\mathbb{R}$ è generato su $\mathbb{H}$ da un numero finito di elementi. La dimostrazione di A1 che un insieme generatore contiene una base usa solo gli inversi di scalari non nulli, quindi funziona su $\mathbb{H}$, e $M \cong \mathbb{H}^d$. Quindi $\dim_\mathbb{R} M = 4d$, che non è mai $3$.
:::
