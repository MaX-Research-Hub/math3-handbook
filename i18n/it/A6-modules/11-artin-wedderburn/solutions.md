---
title: Soluzioni
source: content/A6-modules/11-artin-wedderburn/solutions.md
source_hash: "64897a34"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:artw-matrix-rings
1. Sei. Per la @prop:artw-left-ideals corrispondono ai sottospazi di $\mathbb{F}_3^2$: $0$, l'intero spazio e le $(9 - 1)/2 = 4$ rette.
2. Le matrici le cui righe hanno tutte il terzo elemento uguale a $0$, cioè quelle con terza colonna $0$.
3. $\mathbb{Z}/6$ non è semplice, poiché $(2)$ è un ideale proprio diverso da $0$. $\mathbb{Z}/7$ è un campo, quindi è semplice.
:::

::: answer chk:artw-simple-rings
1. Per la @prop:artw-matrix-ideals è $M_2(n\mathbb{Z})$ con $n$ il massimo comune divisore degli elementi, quindi è $M_2(3\mathbb{Z})$.
2. $M_3(\mathbb{H})$ è semplice per il @thm:artw-matrix-simple. $M_2(\mathbb{Z}/4)$ non lo è, poiché $M_2(2\mathbb{Z}/4)$ è un ideale proprio diverso da $0$.
3. Usiamo il fatto che $m f_m \neq 0$ in $PX - XP$, e che la derivata $\deg f$-esima di $f$ è una costante non nulla. In caratteristica $p$ entrambi i fatti vengono meno: $\partial^p X - X \partial^p = p \partial^{p-1} = 0$, e $(x^p)' = 0$.
:::

::: answer chk:artw-wedderburn
1. $n = 3$ e $D \cong \mathbb{H}$. L'ideale sinistro minimale è la prima colonna $\mathbb{H}^3$, e $E \cong \mathbb{H}^{\mathrm{op}}$, quindi $E^{\mathrm{op}} \cong \mathbb{H}$.
2. $R \cong M_n(D)$, e il modulo semplice $D^n$ ha $n \dim_k D = 6$. Allora $36 = n^2 \dim_k D = 6n$, quindi $n = 6$ e $D = k$.
3. $E = \operatorname{End}_R(R) \cong R^{\mathrm{op}}$, e $M_2(\mathbb{Q})^{\mathrm{op}} \cong M_2(\mathbb{Q})$ con la trasposizione.
:::

::: answer chk:artw-artin-wedderburn
1. Tre: $\mathbb{C}$ di dimensione $1$, e i due moduli delle colonne $\mathbb{C}^3$ dei due fattori $M_3(\mathbb{C})$. Le due copie di $\mathbb{C}^3$ non sono isomorfe, poiché fattori diversi le annullano.
2. Per il @cor:artw-closed, $5 = \sum n_i^2$, quindi $5 = 1 + 1 + 1 + 1 + 1$ oppure $5 = 4 + 1$. È $\mathbb{C}^5$ oppure $\mathbb{C} \times M_2(\mathbb{C})$.
3. Gli anelli con $r = 1$ nel @thm:artw-artin-wedderburn, cioè gli anelli $M_n(D)$, gli anelli artiniani semplici.
:::

::: answer chk:artw-nilpotent
1. $(6) = \{0, 6\}$, poiché $6^2 = 36 \equiv 0$. $\mathbb{Z}/30 \cong \mathbb{F}_2 \times \mathbb{F}_3 \times \mathbb{F}_5$ è semisemplice.
2. Per $x \in L$, $xa = 3x$, poiché $x E_{12} = 0$ e $x E_{22} = x$. Quindi $La = 3L = L$. Allora $e = a/3 = \begin{bmatrix} 0 & 1/3 \\ 0 & 1 \end{bmatrix}$ appartiene a $L$ e $ea = 3e = a$.
3. No, poiché non è artiniano: $(x) \supsetneq (x^2) \supsetneq \dots$. È un dominio d'integrità, quindi non ha ideali nilpotenti diversi da $0$.
:::

::: answer chk:artw-group-algebras
1. $x^8 - 1 = \Phi_1 \Phi_2 \Phi_4 \Phi_8$, quindi $\mathbb{Q}[C_8] \cong \mathbb{Q} \times \mathbb{Q} \times \mathbb{Q}(i) \times \mathbb{Q}(\zeta_8)$. Su $\mathbb{R}$ le radici reali $\pm 1$ danno $\mathbb{R}^2$, e le $6$ altre radici formano $3$ coppie coniugate, quindi $\mathbb{R}[C_8] \cong \mathbb{R}^2 \times \mathbb{C}^3$.
2. Il numero delle classi è il numero dei fattori, $4$. $G$ non è abeliano, poiché $\mathbb{C}[G]$ non è commutativo.
3. Una classe è $\{1\}$, quindi $\mathbb{C}[G]$ ha un fattore $\mathbb{C}$. Due classi darebbero $12 = 1 + n^2$, e $11$ non è un quadrato.
:::

::: answer chk:artw-commutative
1. Su $\mathbb{Q}$, $x^4 - 1 = (x - 1)(x + 1)(x^2 + 1)$ dà $\mathbb{Q} \times \mathbb{Q} \times \mathbb{Q}(i)$. Su $\mathbb{C}$ si spezza in quattro fattori lineari, e quindi dà $\mathbb{C}^4$.
2. $x^2 + 1$ è irriducibile su $\mathbb{F}_3$, poiché $-1$ non è un quadrato modulo $3$, quindi l'anello è il campo $\mathbb{F}_9$. Su $\mathbb{F}_2$, $x^2 + 1 = (x + 1)^2$, quindi $x + 1$ è un nilpotente non nullo e l'anello non è semisemplice.
3. Esattamente quando $n$ è privo di quadrati. Allora $\mathbb{Z}/n$ è un prodotto di campi $\mathbb{F}_p$. Se $p^2 \mid n$, allora $n/p$ è un nilpotente non nullo.
:::

## Esercizi

::: solution exr:artw-q-m2q
1. I moduli semplici sono $\mathbb{Q}$, su cui $M_2(\mathbb{Q})$ agisce come $0$, e $\mathbb{Q}^2$, su cui $\mathbb{Q}$ agisce come $0$. Entrambi hanno anello degli endomorfismi $\mathbb{Q}$.
2. ${}_R R = \mathbb{Q} \oplus C_1 \oplus C_2$ con $C_j$ le colonne di $M_2(\mathbb{Q})$, ciascuna isomorfa a $\mathbb{Q}^2$. Le dimensioni danno $1 + 2 + 2 = 5$.
:::

::: solution exr:artw-m3h
$\dim_{\mathbb{R}} R = 9 \cdot 4 = 36$. Il modulo semplice è $S = \mathbb{H}^3$, le colonne, con $\dim_{\mathbb{R}} S = 12$. Per il @thm:artw-matrix-simple, $\operatorname{End}_R(S) \cong \mathbb{H}^{\mathrm{op}}$, e $q \mapsto \bar q$ dà $\mathbb{H}^{\mathrm{op}} \cong \mathbb{H}$. Ci sono $36 / 12 = 3$ copie, una per ogni colonna.
:::

::: solution exr:artw-c-c4
$\mathbb{C}[C_4] \cong \mathbb{C}[x]/(x^4 - 1)$, e $x^4 - 1 = (x - 1)(x + 1)(x - i)(x + i)$ ha radici distinte, quindi il @thm:artw-commutative dà $\mathbb{C}^4$. L'idempotente è $e = \frac{1}{4}(1 - ix - x^2 + ix^3)$. Allora $xe = \frac{1}{4}(i + x - ix^2 - x^3) = ie$, quindi $x^k e = i^k e$. Dunque $e \cdot e = \frac{1}{4}(1 - i \cdot i - i^2 + i \cdot i^3) e = \frac{1}{4}(1 + 1 + 1 + 1) e = e$.
:::

::: solution exr:artw-which-simple
$M_3(\mathbb{F}_5)$ e $\mathbb{H}$ sono semplici e semisemplici (@thm:artw-matrix-simple). $\mathbb{Z}/7 \times \mathbb{Z}/7$ è semisemplice, ma non semplice per via dell'ideale $\mathbb{Z}/7 \times 0$. $T_2(\mathbb{Q})$ non è né semplice né semisemplice, poiché $\mathbb{Q} E_{12}$ è un ideale bilatero nilpotente (@thm:artw-no-nilpotent). $A_1(\mathbb{Q})$ è semplice ma non semisemplice, poiché non è artiniano (@prop:artw-weyl-simple). Anche $\mathbb{Z}$ non è né semplice né semisemplice.
:::

::: solution exr:artw-m2z-ideals
1. Il massimo comune divisore di $4, 6, 10$ è $2$, quindi la @prop:artw-matrix-ideals dà $M_2(2\mathbb{Z})$.
2. Le righe di $BA$ sono combinazioni a coefficienti interi delle righe di $A$, quindi $L$ è un ideale sinistro. Per $A = \begin{bmatrix} 1 & 2 \\ 0 & 0 \end{bmatrix} \in L$, $A E_{21} = \begin{bmatrix} 2 & 0 \\ 0 & 0 \end{bmatrix}$ ha la riga $(2, 0) \notin \mathbb{Z}(1, 2)$.
3. La riduzione modulo $n$ di ogni elemento è un omomorfismo suriettivo di anelli $M_2(\mathbb{Z}) \to M_2(\mathbb{Z}/n)$ con nucleo $M_2(n\mathbb{Z})$. I suoi ideali sono $M_2(m\mathbb{Z})/M_2(n\mathbb{Z})$ con $m \mid n$, quindi è semplice esattamente quando $n$ è primo.
:::

::: solution exr:artw-r-c3
$\mathbb{R}[C_3] \cong \mathbb{R}[x]/(x^3 - 1)$, e $x^3 - 1 = (x - 1)(x^2 + x + 1)$ con il secondo fattore irriducibile su $\mathbb{R}$. Quindi il @thm:artw-commutative dà $\mathbb{R} \times \mathbb{C}$. Con $e = \frac{1}{3}(1 + x + x^2)$, $xe = e$ e $e^2 = \frac{1}{3}(1 + x + x^2) e = e$. L'altro idempotente è $1 - e = \frac{1}{3}(2 - x - x^2)$. Su $\mathbb{C}$ le tre radici sono distinte, quindi $\mathbb{C}[C_3] \cong \mathbb{C}^3$, e $\mathbb{Q}[C_3] \cong \mathbb{Q} \times \mathbb{Q}(\zeta_3)$.
:::

::: solution exr:artw-d4-q8
1. $r^2$ è centrale, quindi $e_\pm = \frac{1}{2}(1 \pm r^2)$ sono idempotenti centrali. In $\mathbb{R}[D_4] e_+$, $r^2 = 1$, e questo è $\mathbb{R}[C_2 \times C_2] \cong \mathbb{R}^4$. Le matrici $\rho(r)$ e $\rho(s)$ soddisfano $\rho(r)^4 = \rho(s)^2 = I$ e $\rho(s)\rho(r)\rho(s)^{-1} = \rho(r)^{-1}$, e $\rho(r)^2 = -I$. Quindi $\rho$ è definita su $\mathbb{R}[D_4] e_-$. Poiché $e_- r^2 = -e_-$, questo anello è generato da $e_-$, $e_- r$, $e_- s$, $e_- rs$, quindi la sua dimensione è al più $4$. La sua immagine contiene $I$, $\rho(r)$, $\rho(s)$ e $\rho(rs) = \begin{bmatrix} 0 & 1 \\ 1 & 0 \end{bmatrix}$, una base di $M_2(\mathbb{R})$. Quindi $\mathbb{R}[D_4] e_- \cong M_2(\mathbb{R})$.
2. Come nella dimostrazione del @thm:artw-sum-of-squares, le somme di classe formano una base del centro. Le classi sono $\{1\}$, $\{r^2\}$, $\{r, r^3\}$, $\{s, sr^2\}$ e $\{sr, sr^3\}$, quindi la base è $1$, $r^2$, $r + r^3$, $s + sr^2$, $sr + sr^3$. Il centro di $\mathbb{R}^4 \times M_2(\mathbb{R})$ è $\mathbb{R}^4 \times \mathbb{R} I$, anch'esso di dimensione $5$.
:::

::: solution exr:artw-center-mnd
Sia $A$ centrale. Da $A E_{ij} = E_{ij} A$ per ogni $i, j$, gli elementi di $A$ fuori dalla diagonale sono $0$ e gli elementi diagonali sono uguali, quindi $A = cI$. Da $A (dI) = (dI) A$, $c$ commuta con ogni $d \in D$. Viceversa, i $cI$ di questo tipo sono centrali. Per i campi, un isomorfismo $M_n(D) \cong M_m(D')$ manda il centro $D$ sul centro $D'$, quindi $D \cong D'$. Confrontando le dimensioni rispetto al centro si ottiene $n^2 = m^2$.
:::

::: solution exr:artw-q-c3c3
Per l'@alg:artw-blocks, $C_3 \times C_3$ ha $8$ elementi di ordine $3$, quindi $a_3 = 8/2 = 4$. $C_9$ ha $2$ elementi di ordine $3$ e $6$ di ordine $9$, quindi $a_3 = 1$ e $a_9 = 6/6 = 1$. Il primo anello ha $5$ fattori semplici e il secondo ne ha $3$, quindi sono diversi per l'unicità nel @thm:artw-artin-wedderburn. Su $\mathbb{C}$ entrambi i gruppi sono abeliani di ordine $9$, quindi entrambe le algebre sono $\mathbb{C}^9$.
:::

::: solution exr:artw-brauer-fails
1. Per $A \in R$, $A E_{11} = a_{11} E_{11}$ e $A E_{13} = a_{11} E_{13}$, poiché $A$ è triangolare superiore. Quindi entrambe le rette sono ideali sinistri, e sono minimi poiché hanno dimensione $1$.
2. $\mathbb{Q} E_{11} = R E_{11}$ con $E_{11}^2 = E_{11}$, e $R(1 - E_{11})$ è un complemento. Per $L = \mathbb{Q} E_{13}$, $L^2 = 0$. Per il ragionamento all'inizio della @sec:artw-nilpotent, un ideale sinistro con un complemento è $Re$ con $e^2 = e \in L$, quindi $e = e^2 = 0$. Dunque $L$ non ha complemento. La prima retta soddisfa $L^2 \neq 0$, come richiede il @lem:artw-brauer, e la seconda mostra che questa condizione non si può eliminare.
:::

::: solution exr:artw-weyl-char-p
Per induzione $\partial X^m - X^m \partial = m X^{m-1}$. Per $m = p$ questo è $0$, quindi $X^p$ commuta con $\partial$ e con $X$, ed è centrale. Su $k[x]$, $X^p$ è la moltiplicazione per $x^p$, che non è $0$, quindi $X^p \neq 0$ in $A$. Su $k[x]/(x^p)$ gli operatori sono ben definiti, poiché $\frac{d}{dx}(x^p g) = x^p g'$, e $X^p$ agisce come $0$. Quindi l'ideale bilatero $A X^p$ vi agisce come $0$, mentre $1$ no. Dunque $A X^p \neq A$.
:::

::: solution exr:artw-central-idempotents
Sia $I$ un ideale bilatero e $e_i$ l'identità di $R_i$. Allora $e_i I \subseteq I \cap R_i$, un ideale bilatero di $R_i$, quindi è $0$ o $R_i$. Poiché $x = \sum e_i x$, $I = \prod_{i \in S} R_i$ con $S = \{i : e_i I \neq 0\}$. Un idempotente centrale $e$ ha componenti $ee_i$ centrali e idempotenti nell'anello semplice $R_i$, quindi $R_i ee_i$ è $0$ o $R_i$. Nel secondo caso $e_i = r ee_i$ per un certo $r$, e $ee_i = e_i (ee_i) = r (ee_i)^2 = r ee_i = e_i$, poiché $R_i$ ha identità $e_i$. Quindi $ee_i$ è $0$ o $e_i$. Dunque $e = \sum_{i \in S} e_i$, e non è somma di due idempotenti centrali non nulli ortogonali esattamente quando $|S| = 1$.
:::

::: solution exr:artw-dim8
1. Per il @cor:artw-closed, $8 = \sum n_i^2$ con $n_i \leq 2$. Questo dà $\mathbb{C}^8$, $\mathbb{C}^4 \times M_2(\mathbb{C})$ e $M_2(\mathbb{C})^2$.
2. Il modulo banale dà un fattore $\mathbb{C}$ in $\mathbb{C}[G]$, mentre $M_2(\mathbb{C})^2$ non ne ha nessuno. Un $G$ abeliano dà un $\mathbb{C}[G]$ commutativo, quindi è $\mathbb{C}^8$, che si realizza per $C_8$, $C_4 \times C_2$ e $C_2^3$.
:::

::: solution exr:artw-end-infinite
Il rango di $gf$ e di $fg$ è al più il rango di $f$, e il rango di una somma è al più la somma dei ranghi, quindi $I$ è un ideale bilatero. Contiene la proiezione su $\langle v_1 \rangle$, ma non contiene l'identità. Sia $J_m = \{f : f(W_m) = 0\}$, un ideale sinistro poiché $(gf)(W_m) = 0$. L'applicazione che annulla $W_m$ ed è l'identità sugli altri $v_j$ appartiene a $J_m$ ma non a $J_{m+1}$. Quindi $J_0 \supsetneq J_1 \supsetneq \dots$ non si arresta.
:::

::: solution exr:artw-wedderburn1908
1. Sia $I^a = 0$ e $J^b = 0$. Un prodotto di $a + b - 1$ elementi di $I \cup J$ ha almeno $a$ fattori in $I$ o almeno $b$ in $J$. Poiché $I$ e $J$ sono bilateri, il prodotto appartiene a $I^a$ o a $J^b$, quindi $(I + J)^{a + b - 1} = 0$. Un ideale nilpotente $N$ di dimensione massima contiene allora ogni ideale nilpotente.
2. Se $(I/N)^m = 0$, allora $I^m \subseteq N$ e $I^{mt} = 0$ per $N^t = 0$, quindi $I \subseteq N$. Per l'osservazione dopo il @thm:artw-no-nilpotent, $A/N$ non ha allora ideali sinistri nilpotenti diversi da $0$. Poiché $A/N$ ha dimensione finita, è artiniano, e il @thm:artw-no-nilpotent si applica.
3. $N = k E_{12}$ è un ideale bilatero con $N^2 = 0$. Ogni elemento di un ideale nilpotente è nilpotente, e una matrice nilpotente triangolare superiore ha diagonale $0$, quindi appartiene a $k E_{12}$. Dunque $N$ è il più grande ideale nilpotente, e $A/N \cong k \times k$, la diagonale.
:::

::: solution exr:artw-artin1927
1. La catena si arresta, quindi $Ra^m = Ra^{m+1}$ e $a^m = ra^{m+1}$ per un certo $r$. Allora $(1 - ra)a^m = 0$, e $a^m \neq 0$, quindi $ra = 1$. Inoltre $r \neq 0$ ha un inverso sinistro $s$, quindi $s = s(ra) = a$, e $a$ è un elemento invertibile.
2. Un ideale sinistro nilpotente è formato da elementi nilpotenti, quindi è $0$. Per il @thm:artw-no-nilpotent e il @thm:artw-artin-wedderburn, $R \cong \prod M_{n_i}(D_i)$. Ogni $n_i = 1$, poiché $E_{12}$ è un nilpotente non nullo in $M_n(D)$ per $n \geq 2$.
3. $\mathbb{Z}$ non è artiniano, poiché $(2) \supsetneq (4) \supsetneq \dots$.
:::

::: solution exr:artw-compute
1. Per esempio $n = 8$ dà $1, 1, 2, 4$ e $(2, 3)$, $n = 12$ dà $1, 1, 2, 2, 2, 4$ e $(2, 5)$, e $n = 24$ dà $1, 1, 2, 2, 2, 4, 4, 8$ e $(2, 11)$. Qui $a$ è $1$ o $2$, il numero delle radici reali di $x^n - 1$.
2. Su $\mathbb{Q}$ ci sono $d(n)$ fattori, il numero dei divisori, e su $\mathbb{R}$ ce ne sono $a + (n - a)/2$. Coincidono solo per $n = 1, 2, 3, 4, 6$, i valori di $n$ per cui $\varphi(d) \leq 2$ per ogni $d \mid n$.
3. I numeri $a_d$ per $d = 1, 2, 4, 8, 16$ sono $(1, 1, 1, 1, 1)$ per $C_{16}$, $(1, 3, 2, 2, 0)$ per $C_8 \times C_2$, $(1, 3, 6, 0, 0)$ per $C_4 \times C_4$, $(1, 7, 4, 0, 0)$ per $C_4 \times C_2^2$ e $(1, 15, 0, 0, 0)$ per $C_2^4$. Sono tutti diversi, quindi l'unicità nel @thm:artw-artin-wedderburn distingue gli anelli.
:::

::: solution exr:artw-lean
L'istanza `IsSimpleRing.matrix` dà il risultato su ogni anello semplice, e un campo è semplice.

```lean
example : IsSimpleRing (Matrix (Fin 2) (Fin 2) ℚ) := inferInstance
```
:::
