---
title: Conseguenze della dualità
source: content/G5-algebraic-topology/11-poincare-duality/06-pdual-consequences.md
source_hash: "c128c103"
translator: agent
reviewed_by: ""
---

Questa sezione trae le conseguenze del @thm:pdual-closed. Il prodotto cup accoppia la coomologia in gradi complementari, e l'accoppiamento è perfetto. Dà la simmetria dei numeri di Betti, la caratteristica di Eulero delle varietà di dimensione dispari, la forma di intersezione e l'anello di $\mathbb{C}P^n$.

Sia $M$ una varietà $n$-dimensionale chiusa. Ogni varietà compatta ha omologia finitamente generata [@hatcher2002, Corollari A.8 e A.9]. Quindi i numeri di Betti $b_k = b_k(M)$ della @def:shom-betti sono definiti, e $H_k(M; F)$ ha dimensione finita per ogni campo $F$.

## L'accoppiamento

Per la parte 2 della @prop:pdual-cap-cup, $\langle a \smile b, [M] \rangle = \langle b, a \frown [M] \rangle$. Quindi l'accoppiamento del prodotto cup è l'applicazione di dualità seguita dalla valutazione.

::: theorem thm:pdual-pairing (L'accoppiamento del prodotto cup) {lean="none: the statement uses singular cohomology, which Mathlib does not have"}
Sia $M$ una varietà $n$-dimensionale chiusa $R$-orientabile, e considera
$$ H^k(M; R) \times H^{n-k}(M; R) \to R , \qquad (a, b) \mapsto \langle a \smile b, [M] \rangle . $$ {#eq:pdual-pairing}
1. Se $R$ è un campo, l'accoppiamento è non degenere. Per ogni $a \ne 0$ esiste $b$ tale che $\langle a \smile b, [M] \rangle \ne 0$, e per ogni $b \ne 0$ esiste $a$ con la stessa proprietà.
2. Se $R = \mathbb{Z}$, sia $\mathcal{T}^k$ il sottogruppo di torsione di $H^k(M)$. Allora l'accoppiamento induce un accoppiamento tra $H^k(M) / \mathcal{T}^k$ e $H^{n-k}(M) / \mathcal{T}^{n-k}$. La sua matrice in due basi qualsiasi è quadrata con determinante $\pm 1$.
:::

::: proof
1. Sia $a \ne 0$. Allora $D a = a \frown [M] \ne 0$ per il @thm:pdual-closed. Le cocatene $\operatorname{Hom}(C_k(M), R)$ sono le applicazioni $R$-lineari su $C_k(M; R)$, e il duale di una successione esatta di spazi vettoriali è esatto. Quindi l'applicazione di valutazione $H^{n-k}(M; R) \to \operatorname{Hom}_R(H_{n-k}(M; R), R)$ è un isomorfismo, e un $b$ soddisfa $\langle b, D a \rangle \ne 0$. Per l'altro verso, $a \smile b = \pm b \smile a$ per il @thm:cup-commutative, e lo stesso ragionamento vale per $b$.
2. Il valore di una classe di torsione su un ciclo è un elemento di torsione di $\mathbb{Z}$, quindi è $0$. Quindi l'accoppiamento passa ai quozienti. Per l'@eq:coh-uct-z, la valutazione induce un isomorfismo $H^{n-k}(M) / \mathcal{T}^{n-k} \cong \operatorname{Hom}(H_{n-k}(M), \mathbb{Z})$. Ogni omomorfismo in $\mathbb{Z}$ annulla la torsione di $H_{n-k}(M)$. Per il @thm:pdual-closed, $D$ induce un isomorfismo $H^k(M) / \mathcal{T}^k \cong H_{n-k}(M) / \text{torsione}$. Insieme danno un isomorfismo $b \mapsto (a \mapsto \langle b, D a \rangle)$ da $H^{n-k}(M) / \mathcal{T}^{n-k}$ a $\operatorname{Hom}(H^k(M) / \mathcal{T}^k, \mathbb{Z})$. Tutti e due i gruppi sono liberi dello stesso rango. In basi opportune, la matrice di questa applicazione è la matrice dell'accoppiamento, e una matrice a coefficienti interi che induce un isomorfismo di $\mathbb{Z}^r$ ha determinante $\pm 1$.
:::

La parte 1 vale per ogni varietà chiusa con $F = \mathbb{Z}/2$. Su $\mathbb{R}P^2$ l'accoppiamento $H^1 \times H^1 \to \mathbb{Z}/2$ è la matrice $(1)$, quindi $\alpha \smile \alpha \ne 0$, in accordo con l'@ex:cup-rp2.

## Numeri di Betti e caratteristica di Eulero

::: corollary cor:pdual-betti-symmetry (Simmetria dei numeri di Betti) {lean="none: the proof needs Poincaré duality, which Mathlib does not have"}
Sia $M$ una varietà $n$-dimensionale chiusa, connessa e orientabile. Allora $b_k = b_{n-k}$ per ogni $k$, e i sottogruppi di torsione di $H_k(M)$ e $H_{n-k-1}(M)$ sono isomorfi. Per ogni $M$ chiusa, $\dim H_k(M; \mathbb{Z}/2) = \dim H_{n-k}(M; \mathbb{Z}/2)$.
:::

::: proof
Sia $T_j$ il sottogruppo di torsione di $H_j(M)$. Per il @thm:pdual-closed e l'@eq:coh-uct-z,
$$ H_k(M) \cong H^{n-k}(M) \cong \mathbb{Z}^{b_{n-k}} \oplus T_{n-k-1} . $$
Un gruppo abeliano finitamente generato è la somma del suo sottogruppo di torsione e di un gruppo libero, e tutti e due sono determinati a meno di isomorfismi. Quindi $b_k = b_{n-k}$ e $T_k \cong T_{n-k-1}$. L'ultima affermazione segue dal @thm:pdual-closed con $\mathbb{Z}/2$ e dal caso del campo nella dimostrazione del @thm:pdual-pairing.
:::

Per una varietà $3$-dimensionale chiusa, connessa e orientabile questo dà $H_3 \cong \mathbb{Z}$, $H_2 \cong \mathbb{Z}^{b_1}$ libero, e $H_0 \cong \mathbb{Z}$. Tutta la torsione sta in $H_1$. Lo spazio lenticolare $L(m, r)$ ha $H_\bullet = \mathbb{Z}, \mathbb{Z}/m, 0, \mathbb{Z}$. Per $\mathbb{R}P^2$ i gruppi $\mathbb{Z}, \mathbb{Z}/2, 0$ non hanno la simmetria, ma le dimensioni $1, 1, 1$ su $\mathbb{Z}/2$ sì.

::: example ex:pdual-three-torus (Il toro di dimensione 3)
Per la @prop:cup-tn, $H^*(T^3)$ ha la base $1$; $\alpha_1, \alpha_2, \alpha_3$; $\alpha_{23}, \alpha_{13}, \alpha_{12}$; $\alpha_{123}$, con $\alpha_{jk} = \alpha_j \alpha_k$. Quindi $H^3(T^3) \cong \mathbb{Z}$. Per l'@eq:coh-uct-z, $H^3(T^3)$ è la somma di $\mathbb{Z}^{b_3}$ e del sottogruppo di torsione di $H_2(T^3)$. Quindi $b_3 = 1$, e $T^3$ è orientabile per la parte 2 del @thm:pdual-top-homology. Scegli l'orientamento tale che $\langle \alpha_{123}, [T^3] \rangle = 1$.

I numeri di Betti sono $1, 3, 3, 1$, come richiede il @cor:pdual-betti-symmetry. L'accoppiamento $H^1 \times H^2 \to \mathbb{Z}$ del @thm:pdual-pairing manda $(a, b)$ in $\langle a \smile b, [T^3] \rangle$. Un prodotto $\alpha_i \alpha_j \alpha_k$ è $0$ quando due indici sono uguali, poiché $\alpha_i^2 = 0$. Altrimenti è $\pm \alpha_{123}$, e ogni scambio di due elementi vicini cambia il segno. Quindi
$$ \alpha_1 \alpha_{23} = \alpha_{123} , \qquad \alpha_2 \alpha_{13} = - \alpha_{123} , \qquad \alpha_3 \alpha_{12} = \alpha_{123} . $$
Nelle basi $\alpha_1, \alpha_2, \alpha_3$ e $\alpha_{23}, \alpha_{13}, \alpha_{12}$ la matrice dell'accoppiamento è diagonale con elementi $1, -1, 1$. Il suo determinante è $-1$, quindi l'accoppiamento è unimodulare, come dice il @thm:pdual-pairing. L'applicazione di dualità manda la base $\alpha_{23}, \alpha_{13}, \alpha_{12}$ di $H^2$ in una base di $H_1(T^3)$, e la base $\alpha_1, \alpha_2, \alpha_3$ di $H^1$ in una base di $H_2(T^3)$.
:::

La [[euler-characteristic-cw|caratteristica di Eulero]] di una varietà compatta senza bordo è $\chi(M) = \sum_k (-1)^k b_k$. Per il @thm:cell-euler-invariance questo coincide con il numero della @def:cell-euler quando $M$ è un complesso CW finito.

::: proposition prop:pdual-odd-euler (Dimensioni dispari) {lean="none: the proof needs Poincaré duality, which Mathlib does not have"}
Sia $M$ una varietà $n$-dimensionale chiusa. Allora $\chi(M) = \sum_k (-1)^k \dim H_k(M; \mathbb{Z}/2)$. Se $n$ è dispari, allora $\chi(M) = 0$.
:::

::: proof
Sia $t_k$ il numero di addendi ciclici di ordine pari in $H_k(M)$. Per il @thm:coh-uct-homology, $H_k(M; \mathbb{Z}/2)$ è la somma di $H_k(M) \otimes \mathbb{Z}/2$, di dimensione $b_k + t_k$, e di $\operatorname{Tor}(H_{k-1}(M), \mathbb{Z}/2)$, di dimensione $t_{k-1}$. Nella somma alternata ogni $t_k$ compare una volta con segno $(-1)^k$ e una volta con segno $(-1)^{k+1}$, quindi i $t_k$ si cancellano. Ora sia $n$ dispari e $d_k = \dim H_k(M; \mathbb{Z}/2)$. Allora $d_k = d_{n-k}$ per il @cor:pdual-betti-symmetry, e $(-1)^{n-k} = - (-1)^k$. Quindi i termini in $k$ e $n - k$ si cancellano, e la somma è $0$.
:::

La dimostrazione non richiede un orientamento. Per esempio $\mathbb{R}P^3$ ha $b_\bullet = 1, 0, 0, 1$ e $\chi = 0$, e ogni varietà $3$-dimensionale chiusa ha $\chi = 0$. In dimensioni pari non esiste una regola simile: $\chi(S^2) = 2$ e $\chi(T) = 0$.

## La forma di intersezione

Sia $M$ una varietà chiusa orientabile di dimensione pari $n = 2m$, e sia $\mathcal{T}^m$ il sottogruppo di torsione di $H^m(M)$.

::: definition def:pdual-intersection-form (Forma di intersezione) {lean="none: the definition uses singular cohomology, which Mathlib does not have"}
La **forma di intersezione** di $M$ è la forma bilineare
$$ Q_M \colon H^m(M) / \mathcal{T}^m \times H^m(M) / \mathcal{T}^m \to \mathbb{Z} , \qquad Q_M(a, b) = \langle a \smile b, [M] \rangle . $$ {#eq:pdual-intersection-form}
:::

Per il @thm:cup-commutative, $Q_M(b, a) = (-1)^{m^2} Q_M(a, b) = (-1)^m Q_M(a, b)$. Quindi $Q_M$ è simmetrica quando $m$ è pari. Quando $m$ è dispari, $2 \, Q_M(a, a) = 0$, quindi $Q_M$ è alternata (@def:form-alternating). Per il @thm:pdual-pairing la sua matrice ha determinante $\pm 1$: la forma è unimodulare. Cambiare orientamento cambia il segno di $Q_M$. Quando $m$ è pari, la [[signature|segnatura]] di $Q_M$ su $\mathbb{R}$ (@def:form-signature) è la segnatura $\sigma(M)$ di $M$.

Il nome viene dalle curve. Sul toro, $\alpha$ e $\beta$ sono duali dei lacci $a$ e $b$. Per la @prop:cup-surfaces, $Q_T(\alpha, \beta) = 1$, quindi
$$ Q_T = \begin{pmatrix} 0 & 1 \\ -1 & 0 \end{pmatrix} . $$
Le due curve si incontrano una volta, come nella @fig:pdual-intersection-torus e nella @fig:cup-intersection. In generale $Q_M(a, b)$ conta con i segni i punti in cui due cicli duali di $a$ e $b$ si incontrano, ma questo capitolo non lo dimostra.

::: figure fig:pdual-intersection-torus {fig=g5-pdual-intersection-torus width=0.75}
Il toro come quadrato con i lati opposti incollati. Le curve $a$ e $b$ si incontrano una volta. La matrice di $Q_T$ nella base $\alpha$, $\beta$ duale di $a$ e $b$ ha determinante $1$.
:::

Per la superficie $M_g$, la @prop:cup-surfaces dà la matrice a blocchi con $g$ blocchi $Q_T$ sulla diagonale. Le curve $a_i$ e $b_i$ si incontrano una volta, e curve di manici diversi non si incontrano (@fig:pdual-genus-two-form). Su un campo, il @thm:form-symplectic-basis afferma che ogni forma alternata non degenere ha una matrice di questa forma. Per $\mathbb{C}P^2$, la @prop:pdual-cpn qui sotto mostra che $x^2$ genera $H^4$, quindi $Q_{\mathbb{C}P^2} = (1)$ per l'orientamento con $\langle x^2, [\mathbb{C}P^2] \rangle = 1$, e allora $\sigma(\mathbb{C}P^2) = 1$.

::: figure fig:pdual-genus-two-form {fig=g5-pdual-genus-two-form width=0.85}
La superficie di genere $2$ con le curve $a_1$, $b_1$, $a_2$, $b_2$. Ogni $a_i$ incontra $b_i$ una volta, e le altre coppie non si incontrano. La matrice della forma di intersezione ha due blocchi.
:::

::: algorithm alg:pdual-pairing (La matrice dell'accoppiamento)
1. In ingresso: una superficie chiusa data come complesso simpliciale ordinato, e un modulo $\ell$, con $\ell = 0$ per $\mathbb{Z}$
2. trova una classe fondamentale $z$ con l'@alg:pdual-orient; se $\ell = 0$ e i triangoli non possono essere orientati coerentemente, fermati
3. calcola i cocicli $\alpha_1, \ldots, \alpha_r$ di grado $1$ le cui classi formano una base di $H^1$
4. per ogni coppia $(i, j)$, calcola $\alpha_i \smile \alpha_j$ con l'@alg:cup-aw e poni $t_{i j} = (\alpha_i \smile \alpha_j)(z)$, ridotto modulo $\ell$
5. restituisci la matrice $(t_{i j})$ e il suo determinante
:::

Le funzioni `Pairing` e `Det` di `examples/G5/duality/duality.go` seguono l'algoritmo. Sul toro con $7$ vertici danno $\left( \begin{smallmatrix} 0 & -1 \\ 1 & 0 \end{smallmatrix} \right)$, in una base diversa da $\alpha$, $\beta$, con determinante $1$. Su una superficie di genere $2$ con $11$ vertici la matrice $4 \times 4$ ha determinante $1$. Su $\mathbb{R}P^2$ con $6$ vertici il programma si ferma per $\ell = 0$ e dà $(1)$ per $\ell = 2$.

## L'anello degli spazi proiettivi

::: proposition prop:pdual-cpn (Gli anelli degli spazi proiettivi con la dualità) {lean="none: the statement uses singular cohomology, which Mathlib does not have"}
1. $H^*(\mathbb{C}P^n) \cong \mathbb{Z}[x] / (x^{n+1})$, con $x$ generatore di $H^2(\mathbb{C}P^n)$.
2. $H^*(\mathbb{R}P^n; \mathbb{Z}/2) \cong \mathbb{Z}/2[\alpha] / (\alpha^{n+1})$, con $\alpha$ generatore di $H^1(\mathbb{R}P^n; \mathbb{Z}/2)$.
:::

::: proof
*Parte 1.* Lo spazio $\mathbb{C}P^n$ è compatto e di Hausdorff, e gli insiemi $\{ z_i \ne 0 \}$ sono aperti e omeomorfi a $\mathbb{C}^n$. Quindi è una varietà chiusa $2n$-dimensionale. Per la @prop:cell-cpn ha una cella in ogni dimensione pari fino a $2n$, e il suo $2$-scheletro è $\mathbb{C}P^1 = S^2$. Le altre celle hanno dimensione almeno $4$, quindi $\pi_1(\mathbb{C}P^n) \cong \pi_1(S^2) = 1$ per la @prop:svk-higher-cells. Allora la @prop:pdual-orientation-cover mostra che $\mathbb{C}P^n$ è orientabile. Per la @prop:cell-cpn e la @prop:coh-free-case, $H^{2k}(\mathbb{C}P^n) \cong \mathbb{Z}$ per $0 \le k \le n$, e gli altri gruppi sono $0$.

Dimostriamo per induzione su $n$ che $x^k$ genera $H^{2k}(\mathbb{C}P^n)$ per $k \le n$. Per $n = 1$ è vero. Sia $n \ge 2$, e sia $i \colon \mathbb{C}P^{n-1} \to \mathbb{C}P^n$ l'inclusione. Contiene tutte le celle tranne quella superiore, quindi $\mathbb{C}P^{n-1}$ è lo $(2n-1)$-scheletro di $\mathbb{C}P^n$. Per la parte 1 del @lem:cell-skeleta, $H_j(\mathbb{C}P^n, \mathbb{C}P^{n-1})$ è $\mathbb{Z}$ per $j = 2n$ e $0$ altrimenti. Quindi il @thm:coh-uct, applicato al complesso libero $C_\bullet(\mathbb{C}P^n, \mathbb{C}P^{n-1})$, dà $H^j(\mathbb{C}P^n, \mathbb{C}P^{n-1}) = 0$ per $j < 2n$. Per la successione esatta della coppia, $i^*$ è un isomorfismo nei gradi fino a $2n - 2$. Conserva i prodotti cup, quindi $x^k$ genera $H^{2k}(\mathbb{C}P^n)$ per $k \le n - 1$ per induzione. Ora $H^2$ e $H^{2n-2}$ sono $\mathbb{Z}$, senza torsione, e la parte 2 del @thm:pdual-pairing afferma che il loro accoppiamento ha una matrice $1 \times 1$ con determinante $\pm 1$. Quindi $\langle x \smile x^{n-1}, [\mathbb{C}P^n] \rangle = \pm 1$, e $x^n$ genera $H^{2n}$. Quindi $x^k$ genera $H^{2k}$ per ogni $k \le n$, e $x^{n+1} = 0$ poiché $H^{2n+2} = 0$.

*Parte 2.* Come per $\mathbb{C}P^n$, lo spazio $\mathbb{R}P^n$ è compatto e di Hausdorff, e gli insiemi $\{ x_i \ne 0 \}$ sono aperti e omeomorfi a $\mathbb{R}^n$, quindi è una varietà chiusa $n$-dimensionale. La stessa induzione funziona con $\mathbb{R}P^{n-1} \subset \mathbb{R}P^n$, i gruppi $\mathbb{Z}/2$ della @prop:coh-rpn nei gradi da $0$ a $n$, e la parte 1 del @thm:pdual-pairing con $\mathbb{Z}/2$. Lo spazio $\mathbb{R}P^n$ non è sempre orientabile, ma la sua classe fondamentale su $\mathbb{Z}/2$ esiste per il @thm:pdual-fundamental-class. Poiché $H^1 = \{ 0, \alpha \}$ e $\alpha^{n-1} \ne 0$, l'accoppiamento non degenere dà $\alpha^{n-1} \smile \alpha \ne 0$.
:::

Questa dimostrazione usa solo il prodotto cup e la dualità, non la geometria del @thm:cup-projective nella Sezione 10.5.

::: proposition prop:pdual-wedge (Un wedge che non è una varietà) {lean="none: the proof needs the cup product, which Mathlib does not have"}
Lo spazio $\mathbb{C}P^2$ non è omotopicamente equivalente a $S^2 \vee S^4$. Più in generale, $S^2 \vee S^4$ non è omotopicamente equivalente a nessuna varietà chiusa $4$-dimensionale.
:::

::: proof
Sia $X = S^2 \vee S^4$. I suoi gruppi sono $\mathbb{Z}$, $0$, $\mathbb{Z}$, $0$, $\mathbb{Z}$, gli stessi di $\mathbb{C}P^2$. Per la @prop:cup-wedge, il quadrato di ogni classe $a \in H^2(X)$ è $r^* (c \smile c)$ per un $c \in H^2(S^2)$, e $c \smile c \in H^4(S^2) = 0$. Quindi ogni prodotto di due classi di grado $2$ è $0$. Supponi che $X$ sia omotopicamente equivalente a una varietà chiusa $4$-dimensionale $M$. Allora $M$ è connessa con $H_4(M) \cong \mathbb{Z}$, quindi $M$ è orientabile per il @thm:pdual-top-homology. L'accoppiamento $H^2(M) \times H^2(M) \to \mathbb{Z}$ è allora $0$ su $\mathbb{Z} \times \mathbb{Z}$, ma il suo determinante deve essere $\pm 1$ per il @thm:pdual-pairing. È una contraddizione. In particolare $M = \mathbb{C}P^2$ è impossibile.
:::

::: check chk:pdual-consequences
1. Trova tutti i numeri di Betti di una varietà $4$-dimensionale chiusa, connessa e orientabile $M$ con $b_1 = 1$ e $b_2 = 3$, e trova $\chi(M)$.
2. Scrivi la matrice di $Q_{M_2}$ e calcola il suo determinante.
3. Nella dimostrazione della @prop:pdual-cpn per $n = 2$, quale accoppiamento mostra che $x^2$ genera $H^4(\mathbb{C}P^2)$?
:::
