---
title: Soluzioni
source: content/A6-modules/09-length-krull-schmidt/solutions.md
source_hash: "a35b178c"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:flen-chains
1. È noetheriano, per il @cor:flen-finitely-generated. Non è artiniano, poiché $2^k\mathbb{Z} \oplus 0$ decresce all'infinito.
2. La catena $0 \oplus 2^k\mathbb{Z}$ decresce all'infinito, e la catena $H_k \oplus 0$ della @prop:flen-prufer cresce all'infinito.
3. Scegliamo vettori di base distinti $e_1, e_2, \dots$. I sottospazi $V_k$ generati da $e_1, \dots, e_k$ crescono. I sottospazi $W_k$ generati da tutti i vettori di base tranne $e_1, \dots, e_k$ decrescono.
:::

::: answer chk:flen-rings
1. Le matrici con $a = c = 0$ e $b \in B$ formano un ideale destro, poiché il fattore moltiplica $b$ per $c' \in \mathbb{Z}$. Quindi $R'$ non è noetheriano a destra. L'applicazione $\begin{bmatrix} a & b \\ 0 & c \end{bmatrix} \mapsto \begin{bmatrix} c & b \\ 0 & a \end{bmatrix}$ inverte i prodotti e manda $R'$ sull'anello $R$ della @prop:flen-left-not-right. Quindi gli ideali sinistri di $R'$ sono gli ideali destri di $R$, e $R'$ è noetheriano a sinistra.
2. Un ideale sinistro è un sottogruppo di $\mathbb{Z}^4$, quindi $M_2(\mathbb{Z})$ è noetheriano a sinistra. Gli ideali $M_2(2^k\mathbb{Z})$ decrescono all'infinito, quindi non è artiniano a sinistra.
3. Ce ne sono quattro: $kE_{12}$, $kE_{11} + kE_{12}$ (seconda riga $0$), $kE_{12} + kE_{22}$ (prima colonna $0$) e $T_2(k)$. Se $L \ni E_{12}$ contiene un elemento $aE_{11} + dE_{22}$ con $a, d \neq 0$, allora $E_{11}$ ed $E_{22}$ appartengono a $L$, e $L = T_2(k)$.
:::

::: answer chk:flen-jordan-holder
1. Le serie corrispondono agli ordini dei fattori primi $2, 2, 3$: $\mathbb{Z}/12 \supset (2) \supset (4) \supset 0$, $\mathbb{Z}/12 \supset (2) \supset (6) \supset 0$ e $\mathbb{Z}/12 \supset (3) \supset (6) \supset 0$. Ce ne sono tre.
2. $\mathbb{Z}/2 \oplus \mathbb{Z}/4 \supset \mathbb{Z}/2 \oplus (2) \supset 0 \oplus (2) \supset 0$, con i fattori $\mathbb{Z}/2$, $\mathbb{Z}/2$ e $\mathbb{Z}/2$.
3. Ogni serie è $0 \subset L \subset V$ con una retta $L$. Ci sono infinite rette, quindi ci sono infinite serie.
:::

::: answer chk:flen-length
1. $72 = 2^3 \cdot 3^2$, quindi $\ell = 5$, con i fattori $\mathbb{Z}/2$ tre volte e $\mathbb{Z}/3$ due volte.
2. $x^4 + x = x(x + 1)(x^2 + x + 1)$, e $x^2 + x + 1$ non ha radici in $\mathbb{F}_2$. Quindi la lunghezza è $3$.
3. $\ell(B) = \ell(\mathbb{Z}/4) + \ell(\mathbb{Z}/6) = 4$, e $|B| = 4 \cdot 6 = 24$.
:::

::: answer chk:flen-fitting
1. I nuclei delle moltiplicazioni per $2, 4, 8$ sono $(6), (3), (3)$, e le immagini sono $(2), (4), (4)$. Quindi $n = 2$ e $\mathbb{Z}/12 = (3) \oplus (4)$, con $(3) \cong \mathbb{Z}/4$ e $(4) \cong \mathbb{Z}/3$.
2. $A^2 = A$, con rango $1$. Quindi $n = 1$, $\ker A = \mathbb{Q}e_1$ e $A(\mathbb{Q}^2) = \mathbb{Q}(1, 1)$.
3. Siano $a/b$ e $c/d$ elementi non nulli di due sottogruppi. Allora $ac = cb \cdot \frac{a}{b} = ad \cdot \frac{c}{d}$ è un elemento non nullo di entrambi. Quindi due sottogruppi non nulli si intersecano sempre.
:::

::: answer chk:flen-local
1. $\mathbb{Z}/9$ è locale, con $\mathfrak{m} = (3)$. $\mathbb{Z}/10$ non lo è, poiché $5 + 6 = 1$. $\mathbb{Q}[x]/(x^2 + 1)$ è un campo, quindi è locale con $\mathfrak{m} = 0$.
2. Gli elementi non invertibili sono $0$, $x$, $x^2$ e $x + x^2$, gli elementi con $a_0 = 0$. Formano l'ideale $(x)$.
3. Sia $N = E_{12}$, quindi $N^2 = 0$. Per $a \neq 0$, $(aI + bN)^{-1} = a^{-1}I - a^{-2}bN$. Gli elementi $bN$ sono nilpotenti, e le loro somme hanno la stessa forma. Quindi $R$ è locale, con $\mathfrak{m} = kN$.
:::

::: answer chk:flen-krull-schmidt
1. $\mathbb{Z}/4 \oplus \mathbb{Z}/3 \oplus \mathbb{Z}/2 \oplus \mathbb{Z}/9$. Ogni $\mathbb{Z}/p^k$ è indecomponibile, poiché i suoi sottogruppi formano una catena.
2. $V_A = \mathbb{Q}e_1 \oplus \mathbb{Q}e_2 \oplus \mathbb{Q}e_3 \cong \mathbb{Q}[x]/(x - 2) \oplus \mathbb{Q}[x]/(x - 2) \oplus \mathbb{Q}[x]/(x - 3)$. Gli addendi non sono unici: $\mathbb{Q}(e_1 + e_2) \oplus \mathbb{Q}e_2 \oplus \mathbb{Q}e_3$ è un'altra scomposizione.
3. No. L'intersezione di due sottogruppi non nulli $a\mathbb{Z}$ e $b\mathbb{Z}$ contiene $ab \neq 0$.
:::

## Esercizi

::: solution exr:flen-z360
$360 = 2^3 \cdot 3^2 \cdot 5$, quindi $\ell = 6$ per la @prop:flen-zn-length. I fattori sono $\mathbb{Z}/2$ tre volte, $\mathbb{Z}/3$ due volte e $\mathbb{Z}/5$. Una serie è $\mathbb{Z}/360 \supset (2) \supset (4) \supset (8) \supset (24) \supset (72) \supset 0$.
:::

::: solution exr:flen-kx3
I sottomoduli sono gli ideali $(x^j)/(x^3)$ per $j = 0, 1, 2, 3$, e formano una catena. Quindi $k[x]/(x^3) \supset (x) \supset (x^2) \supset 0$ è l'unica serie. Per $x^3 - x = x(x - 1)(x + 1)$, due serie sono $M \supset (x) \supset (x(x - 1)) \supset 0$ e $M \supset (x - 1) \supset ((x - 1)(x + 1)) \supset 0$.
:::

::: solution exr:flen-prufer-fg
Sia $S$ un sottoinsieme finito. Ogni elemento ha ordine $p^j$ per un certo $j$, quindi $S \subseteq H_k$ dove $k$ è il più grande di questi $j$. Allora $S$ genera un sottogruppo di $H_k$, e $H_k \neq \mathbb{Z}(p^\infty)$.
:::

::: solution exr:flen-which-finite
$\mathbb{Z}/8 \oplus \mathbb{Z}/9$ ha lunghezza $3 + 2 = 5$. Gli altri hanno lunghezza infinita. $\mathbb{Q}$ ha la catena $2^k\mathbb{Z}$, che decresce all'infinito. $\mathbb{Z}(2^\infty) \oplus \mathbb{Z}/2$ e $\mathbb{Q}/\mathbb{Z}$ contengono $\mathbb{Z}(2^\infty)$, che non è noetheriano.
:::

::: solution exr:flen-matrix-length
1. Per $X \in R$ e $C \in C_1$, la seconda colonna di $XC$ è $X \cdot 0 = 0$. Sia $C \in C_1$ con prima colonna $v \neq 0$. Per ogni colonna $w$ esiste un $X$ con $Xv = w$. Quindi $C$ genera $C_1$, e $C_1$ è semplice.
2. $R = C_1 \oplus C_2$, con $C_2$ le matrici con prima colonna $0$, e $C_2 \cong C_1$. Quindi $\ell({}_R R) = 2$. Il prodotto $E_{ij}X$ ha la riga $j$ di $X$ come sua riga $i$. Quindi un ideale sinistro è l'insieme $L_W$ delle matrici con righe in un sottospazio $W$ di $k^2$. Una serie è $0 \subset L_W \subset R$ con una retta $W$, e $\mathbb{F}_q^2$ ha $q + 1$ rette.
:::

::: solution exr:flen-z8
1. Gli endomorfismi sono le moltiplicazioni per $a \in \mathbb{Z}/8$. Per $a$ pari, $a^3 = 0$, e per $a$ dispari, $a$ è invertibile. Quelli nilpotenti sono $0, 2, 4, 6$.
2. La moltiplicazione per $4$ su $\mathbb{Z}/12$ ha $4^2 = 4$, quindi non è né nilpotente né invertibile. Il @cor:flen-nilpotent-or-unit richiede un modulo indecomponibile, e $\mathbb{Z}/12 = (3) \oplus (4)$.
:::

::: solution exr:flen-fitting-matrix
Le righe di $A$ danno rango $2$. $A^2$ ha righe $0$, $0$ e $(-1, 2, 9)$, e $A^3$ ha righe $0$, $0$ e $(-3, 6, 27)$. Quindi i ranghi sono $2, 1, 1$, e $n = 2$. $\ker A^2$ è il piano $-a + 2b + 9c = 0$, con base $u = (2, 1, 0)$ e $Au = (3, -3, 1)$. $A^2(\mathbb{Q}^3) = \mathbb{Q}e_3$, e $Ae_3 = 3e_3$. Nella base $u, Au, e_3$, la matrice è $\begin{bmatrix} 0 & 0 & 0 \\ 1 & 0 & 0 \\ 0 & 0 & 3 \end{bmatrix}$.
:::

::: solution exr:flen-t2-ideals
1. Sia $L = kX$ con $X = \begin{bmatrix} a & b \\ 0 & d \end{bmatrix}$. Se $d \neq 0$, allora $E_{12}X = dE_{12}$ non è un multiplo di $X$. Quindi $d = 0$, e allora $\begin{bmatrix} p & q \\ 0 & r \end{bmatrix} X = pX$. La risposta è data dalle rette $k(aE_{11} + bE_{12})$ con $(a, b) \neq (0, 0)$.
2. $X \begin{bmatrix} p & q \\ 0 & r \end{bmatrix} = \begin{bmatrix} ap & aq + br \\ 0 & 0 \end{bmatrix}$. Per $p = r = 0$ e $q = 1$ questo è $aE_{12}$, un multiplo di $X$ solo quando $a = 0$. Quindi solo $kE_{12}$ è anche un ideale destro.
:::

::: solution exr:flen-local-examples
$\mathbb{Z}/27$ è locale con $\mathfrak{m} = (3)$. $\mathbb{Z}/12$ non lo è, poiché $4 + 9 = 1$. $\mathbb{R}[x]/(x^2 + 1) \cong \mathbb{C}$ è locale con $\mathfrak{m} = 0$. In $\mathbb{R}[x]/(x^2 - 1)$, i divisori dello zero $\frac{1}{2}(1 + x)$ e $\frac{1}{2}(1 - x)$ hanno somma $1$. $\mathbb{Q}[[x]]$ è locale con $\mathfrak{m} = (x)$. $M_2(k)$ non lo è, poiché $E_{11} + E_{22} = I$.
:::

::: solution exr:flen-length-lattice
1. Per il punto 2 del @thm:modh-isomorphism-theorems e il @thm:flen-length-additive, $\ell(N + K) - \ell(K) = \ell(N) - \ell(N \cap K)$.
2. $N$ ha ordine $15$ e $K$ ha ordine $10$. $N + K = (2)$ ha ordine $30$, e $N \cap K = (12)$ ha ordine $5$. Quindi $\ell(N + K) + \ell(N \cap K) = 3 + 1$ e $\ell(N) + \ell(K) = 2 + 2$.
:::

::: solution exr:flen-noetherian-onto
1. Sia $\ker f^n = \ker f^{n+1}$, e $x \in \ker f$. Poiché $f^n$ è suriettiva, $x = f^n(y)$. Allora $f^{n+1}(y) = 0$, quindi $y \in \ker f^n$ e $x = 0$.
2. Sia $f^n(M) = f^{n+1}(M)$, e $m \in M$. Allora $f^n(m) = f^{n+1}(y)$ per un certo $y$. Quindi $f^n(m - f(y)) = 0$, e $m = f(y)$ poiché $f^n$ è iniettiva.
3. Su $\mathbb{Z}(p^\infty)$, la moltiplicazione per $p$ è suriettiva e non iniettiva. Su $\mathbb{Z}$, la moltiplicazione per $2$ è iniettiva e non suriettiva.
:::

::: solution exr:flen-cancel
Scomponiamo $M$, $N$ e $N'$ in moduli indecomponibili per il @thm:flen-krull-schmidt. Le due scomposizioni di $M \oplus N \cong M \oplus N'$ hanno gli stessi addendi a meno di isomorfismo, con le stesse molteplicità. Togliamo gli addendi di $M$: gli addendi di $N$ e $N'$ coincidono. Quindi $N \cong N'$. Per l'esempio, l'applicazione $(a, (x_1, x_2, \dots)) \mapsto (a, x_1, x_2, \dots)$ è un isomorfismo $\mathbb{Z} \oplus \mathbb{Z}^{(\mathbb{N})} \to \mathbb{Z}^{(\mathbb{N})}$. Quindi $M \oplus N \cong M \oplus N'$, ma $\mathbb{Z} \not\cong 0$.
:::

::: solution exr:flen-local-one-minus
1. Se $R$ è locale e $x$ e $1 - x$ sono non invertibili, la loro somma $1$ è non invertibile, il che è falso. Viceversa, siano $a, b$ non invertibili con $a + b = u$ invertibile. Allora $x = u^{-1}a$ e $1 - x = u^{-1}b$ sono non invertibili, contro l'ipotesi.
2. Se $R$ è locale, la @prop:flen-local-ideal dà l'unico ideale sinistro massimale $\mathfrak{m}$. Viceversa, sia $L$ l'unico ideale sinistro massimale. Per il lemma di Zorn, ogni ideale sinistro $\neq R$ è contenuto in un ideale sinistro massimale, quindi in $L$, poiché l'unione di una catena di ideali sinistri senza $1$ non contiene $1$. Un elemento invertibile non sta in $L$. Sia $x \notin L$. Allora $Rx = R$, quindi $yx = 1$ per un certo $y$.

   Se $1 - xy \notin L$, allora $w(1 - xy) = 1$ per un certo $w$. Moltiplichiamo a destra per $x$: $w(x - xyx) = 0$, quindi $x = 0$, il che è falso. Quindi $1 - xy \in L$. Se $y \in L$, allora $xy \in L$ e $1 \in L$, il che è falso. Quindi $y \notin L$, e $zy = 1$ per un certo $z$. Allora $z = z(yx) = (zy)x = x$, quindi $x$ è invertibile. Quindi $L$ è l'insieme degli elementi non invertibili, e la somma di due elementi non invertibili è non invertibile.
:::

::: solution exr:flen-length-two
Un $\mathbb{Z}$-modulo con questi fattori ha un sottomodulo $N \cong \mathbb{Z}/p$ con $M/N \cong \mathbb{Z}/p$. Quindi $p^2M = 0$ e $|M| = p^2$, e $M$ è $\mathbb{Z}/p^2$ o $(\mathbb{Z}/p)^2$. Il primo è indecomponibile, poiché i suoi sottogruppi formano una catena, e il secondo non lo è. Per $k[x]$, $M$ è $k^2$ con $x$ che agisce con una matrice $A$ con $A^2 = 0$. Se $A = 0$, allora $M \cong (k[x]/(x))^2$. Se $A \neq 0$, allora $M \cong k[x]/(x^2)$, che è indecomponibile, poiché l'unica retta invariante per $A$ è $\ker A$.
:::

::: solution exr:flen-remak1911
1. Un sottogruppo indecomponibile di ordine $4$ è ciclico, poiché $(\mathbb{Z}/2)^2$ è decomponibile. Quelli ciclici sono $\langle (1, 0) \rangle$ e $\langle (1, 1) \rangle$, ed entrambi contengono $(2, 0)$. Un addendo diretto di ordine $2$ non può contenere $(2, 0)$, quindi è $\langle (0, 1) \rangle$ o $\langle (2, 1) \rangle$. Tutte e quattro le coppie vanno bene.
2. $\langle (0, 1) \rangle \neq \langle (2, 1) \rangle$, ma entrambi sono isomorfi a $\mathbb{Z}/2$.
3. Un gruppo abeliano finito è un $\mathbb{Z}$-modulo di lunghezza finita, e i suoi sottogruppi sono i suoi sottomoduli. Quindi il @thm:flen-krull-schmidt dà l'unicità dei fattori indecomponibili.
:::

::: solution exr:flen-lam2001
1. Fissiamo $a \neq 0$ in $I$. Per $b \in I$, $af(b) = f(ab) = bf(a)$, quindi $f(b) = qb$ con $q = f(a)/a$. Se $I = (a)$, allora $qa \in (a)$, quindi $q \in R$.
2. Per $I = 6\mathbb{Z}$, $\operatorname{End}(I) \cong \mathbb{Z}$, e $3 + (-2) = 1$. Per $I = (2, 1 + \sqrt{-5})$, $I^2 = (2)$. Da $qI \subseteq I$ si ottiene $2qR = qI^2 \subseteq I^2 = 2R$, quindi $q \in R$, e $\operatorname{End}(I) \cong R$. Anche qui $3 + (-2) = 1$, con $3$ e $-2$ non invertibili.
3. Il determinante di $(2, 1), (3, 2)$ è $1$, quindi $M = N_1 \oplus N_2$. Il determinante di $(2, 1), (0, 1)$ è $2$, quindi $N_1 \oplus M'$ ha indice $2$ in $M$. Il determinante di $(3, 2), (0, 1)$ è $3$, quindi $N_2 \oplus M'$ ha indice $3$. Il lemma non si applica, poiché $\operatorname{End}(M_1) \cong \mathbb{Z}$ non è locale.
:::

::: solution exr:flen-compute
1. e 2. Il prodotto dei fattori invarianti è $n$. Quindi, per il @thm:flen-length-additive e la @prop:flen-zn-length, la lunghezza è il numero di fattori primi di $n$, e i fattori sono i $\mathbb{Z}/p$ per questi primi. $n = 128$ ha il maggior numero di gruppi, $15$, le partizioni di $7$.
3. $x^{15} - 1 = (x + 1)(x^2 + x + 1)(x^4 + x + 1)(x^4 + x^3 + 1)(x^4 + x^3 + x^2 + x + 1)$ su $\mathbb{F}_2$, quindi la lunghezza è $5$. Su $\mathbb{F}_3$, $x^8 - 1 = (x - 1)(x + 1)(x^2 + 1)(x^2 + x + 2)(x^2 + 2x + 2)$, quindi la lunghezza è $5$.
:::

::: solution exr:flen-lean
L'esponente è $3$, poiché $2^3 = 8 = 0$.

```lean
example : IsNilpotent (2 : ZMod 8) := ⟨3, by decide⟩
```
:::
