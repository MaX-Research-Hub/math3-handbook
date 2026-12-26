---
title: Esercizi
source: content/A2-advanced-linear-algebra/11-tensor-products/exercises.md
source_hash: "56575def"
translator: agent
reviewed_by: ""
---

::: exercise exr:tp-coordinates {level=1}
In $F^2 \otimes F^3$ siano $e_1, e_2$ e $f_1, f_2, f_3$ le basi canoniche.

1. Scrivi $(e_1 + 2e_2) \otimes (f_1 - f_3)$ nella base $e_i \otimes f_j$ e come tabella $2 \times 3$ di coefficienti.
2. Scrivi $t = 2\, e_1 \otimes f_1 + e_1 \otimes f_2 + 4\, e_2 \otimes f_1 + 2\, e_2 \otimes f_2$ come un singolo tensore puro $v \otimes w$.
3. Il tensore $e_1 \otimes f_1 + e_1 \otimes f_2 + e_2 \otimes f_2$ è puro?
:::

::: exercise exr:tp-complexify {level=1}
Sia $R = \begin{bmatrix} \cos\theta & -\sin\theta \\ \sin\theta & \cos\theta \end{bmatrix}$ con $0 < \theta < \pi$.

1. Dimostra che $u = (1, -i)$ è un autovettore di $R_{\mathbb{C}}$ e trova il suo autovalore.
2. Scrivi $u = x + iy$ con $x$ e $y$ reali e verifica le formule @eq:tp-real-plane.
3. Quale piano fornisce qui la @prop:tp-real-plane e qual è la matrice di $R$ nella base $x, y$?
:::

::: exercise exr:tp-strassen-expand {level=1}
Sviluppa $M_1 + M_4 - M_5 + M_7$, $M_2 + M_4$ e $M_1 - M_2 + M_3 + M_6$ dall'@eq:tp-strassen-products, con l'elemento di $A$ a sinistra in ogni termine. Verifica che siano gli elementi $C_{11}$, $C_{21}$ e $C_{22}$ di $AB$.
:::

::: exercise exr:tp-rank-2x2 {level=2}
Un tensore in $F^2 \otimes F^2$ è $t = \sum_{i, j} t_{ij}\, e_i \otimes e_j$.

1. Dimostra che $t$ ha rango 1 esattamente quando $t \ne 0$ e $t_{11} t_{22} - t_{12} t_{21} = 0$.
2. Trova il rango di $e_1 \otimes e_2 - e_2 \otimes e_1$ e di $2\, e_1 \otimes e_1 + 6\, e_1 \otimes e_2 + e_2 \otimes e_1 + 3\, e_2 \otimes e_2$, e scrivi ciascuno come somma di tanti tensori puri quanti è il rango.
3. Sul campo $\mathbb{F}_2$ con due elementi, $\mathbb{F}_2^2 \otimes \mathbb{F}_2^2$ ha 16 elementi. Quanti di essi sono tensori puri?
:::

::: exercise exr:tp-kronecker-eigen {level=2}
1. Sia $A = \begin{bmatrix} 2 & 1 \\ 0 & 3 \end{bmatrix}$ e $B = \begin{bmatrix} 0 & 1 \\ -1 & 0 \end{bmatrix}$. Trova gli autovalori di $A \otimes B$ e di $A \otimes I_2 + I_2 \otimes B$. La matrice $A \otimes B$ è invertibile?
2. Sia $L$ la matrice $n \times n$ con 2 sulla diagonale, $-1$ accanto alla diagonale e 0 altrove. I suoi autovalori sono $2 - 2\cos\bigl(k\pi/(n+1)\bigr)$ per $k = 1, \dots, n$. La matrice $L \otimes I_n + I_n \otimes L$ è il laplaciano discreto su una griglia $n \times n$ di punti. Trova i suoi autovalori e il suo autovalore minimo per $n = 3$.
:::

::: exercise exr:tp-sylvester-solve {level=2}
Sia $A = \begin{bmatrix} 1 & 1 \\ 0 & 2 \end{bmatrix}$ e $C = \begin{bmatrix} 3 & 4 \\ 3 & 4 \end{bmatrix}$.

1. Per $B = \begin{bmatrix} 1 & 0 \\ 0 & 2 \end{bmatrix}$, scrivi la matrice $4 \times 4$ del sistema @eq:tp-sylvester e risolvi $AX + XB = C$.
2. Per $B' = \begin{bmatrix} -1 & 0 \\ 0 & 5 \end{bmatrix}$, mostra che $AX + XB' = C$ ha infinite soluzioni e trova una matrice $C'$ per cui $AX + XB' = C'$ non ne ha alcuna. Spiega entrambi i fatti con il @cor:tp-sylvester.
:::

::: exercise exr:tp-distributive {level=2}
Siano $V_1$, $V_2$ e $W$ a dimensione finita.

1. Dimostra il quarto isomorfismo del @thm:tp-isomorphisms: esiste esattamente un'applicazione lineare $\psi : (V_1 \oplus V_2) \otimes W \to (V_1 \otimes W) \oplus (V_2 \otimes W)$ con $\psi((v_1 + v_2) \otimes w) = (v_1 \otimes w, v_2 \otimes w)$, ed è un isomorfismo. (Scrivi $v_1 + v_2$ per l'elemento $(v_1, v_2)$ di $V_1 \oplus V_2$.)
2. Deduci che $F^k \otimes W$ è isomorfo alla somma diretta di $k$ copie di $W$.
:::

::: exercise exr:tp-unique {level=2}
Siano $(T, \otimes)$ e $(T', \otimes')$ due prodotti tensoriali di $V$ e $W$, e siano $\varphi : T \to T'$ e $\psi : T' \to T$ le applicazioni lineari con $\varphi(v \otimes w) = v \otimes' w$ e $\psi(v \otimes' w) = v \otimes w$.

1. Applica la proprietà universale di $T$ all'applicazione bilineare $\otimes$ stessa e deduci che $\psi \circ \varphi$ è l'identità di $T$.
2. Mostra che $\varphi$ è un isomorfismo, il che completa la parte 2 del @thm:tp-universal.
:::

::: exercise exr:tp-rank-matrix {level=2}
Dimostra in dettaglio la @prop:tp-rank-matrix.

1. Se $t$ è una somma di $r$ tensori puri, mostra che la sua matrice dei coefficienti $C$ ha rango al massimo $r$.
2. Se $\operatorname{rank} C = r$, usa una base dello spazio delle colonne di $C$ per scrivere $t$ come somma di $r$ tensori puri.
:::

::: exercise exr:tp-associative {level=2}
Dimostra il secondo isomorfismo del @thm:tp-isomorphisms.

1. Per $w \in W$ fissato, trova un'applicazione lineare $L_w : U \otimes V \to U \otimes (V \otimes W)$ con $L_w(u \otimes v) = u \otimes (v \otimes w)$.
2. Mostra che $(x, w) \mapsto L_w(x)$ è bilineare su $(U \otimes V) \times W$ e deduci un'applicazione lineare $\alpha$ con $\alpha((u \otimes v) \otimes w) = u \otimes (v \otimes w)$.
3. Mostra con le basi che $\alpha$ è un isomorfismo.
:::

::: exercise exr:tp-complexify-basis {level=2}
Dimostra in dettaglio la @prop:tp-complex-basis: mostra che $x$ e $y$ nella parte 1 sono unici, che i tensori $1 \otimes e_k$ sono indipendenti su $\mathbb{C}$ e che la matrice di $T_{\mathbb{C}}$ è la matrice di $T$.
:::

::: exercise exr:tp-kronecker-eigen-proof {level=2}
Completa la dimostrazione della @prop:tp-kronecker-eigen. Mostra che $R \otimes R'$ è triangolare superiore con elementi diagonali $\lambda_i \mu_k$, e che la stessa similitudine trasforma $A \otimes I_m + I_n \otimes B$ in una matrice triangolare superiore con elementi diagonali $\lambda_i + \mu_k$.
:::

::: exercise exr:tp-trace-cyclic {level=2}
Siano $V$ e $W$ a dimensione finita, $T : V \to W$ e $S : W \to V$.

1. Sia $T = \Phi(\alpha \otimes w)$ e $S = \Phi(\gamma \otimes v)$ con $\alpha \in V^{*}$, $w \in W$, $\gamma \in W^{*}$ e $v \in V$. Calcola $ST$ e $TS$ come immagini tramite $\Phi$ e mostra con la @prop:tp-trace-contraction che $\operatorname{tr}(ST) = \operatorname{tr}(TS)$.
2. Deduci $\operatorname{tr}(ST) = \operatorname{tr}(TS)$ per ogni $S$ e $T$.
3. Mostra che $\operatorname{tr}(ABC) = \operatorname{tr}(CAB)$ per matrici quadrate e trova matrici $2 \times 2$ con $\operatorname{tr}(ABC) \ne \operatorname{tr}(BAC)$.
:::

::: exercise exr:tp-sym-alt {level=2}
Sia $V$ uno spazio con base $e_1, \dots, e_n$ su un campo in cui $2 \ne 0$, e sia $\sigma : V \otimes V \to V \otimes V$ lo scambio $v \otimes w \mapsto w \otimes v$. Sia $\mathrm{Sym}$ l'insieme dei tensori con $\sigma t = t$ e $\mathrm{Alt}$ l'insieme dei tensori con $\sigma t = -t$.

1. Dimostra che $V \otimes V = \mathrm{Sym} \oplus \mathrm{Alt}$.
2. Mostra che i tensori $e_i \otimes e_j + e_j \otimes e_i$ con $i \le j$ formano una base di $\mathrm{Sym}$ e i tensori $e_i \otimes e_j - e_j \otimes e_i$ con $i < j$ una base di $\mathrm{Alt}$. Trova le due dimensioni.
3. Con l'@eq:tp-matrices, quali matrici corrispondono a $\mathrm{Sym}$ e a $\mathrm{Alt}$?
4. Su $\mathbb{F}_2$, mostra che $e_1 \otimes e_1$ appartiene a entrambi gli insiemi. Quale parte della dimostrazione della parte 1 non funziona?
:::

::: exercise exr:tp-strassen-speed {level=2 compute=true}
Il test `TestCrossover` in `examples/A2/strassen` misura `Plain` e `Strassen` e stampa una riga per ogni dimensione. Eseguilo sul tuo computer con `STRASSEN_TIMES=1 GOMAXPROCS=1 go test -run TestCrossover -v ./A2/strassen/` dalla cartella `examples`.

1. Trova la dimensione a partire dalla quale il prodotto di Strassen è più veloce sul tuo computer e confrontala con la @fig:tp-strassen-speed.
2. Cambia la soglia da 64 a 16, 32, 128 e 256, e ripeti. Quale soglia è migliore a $n = 1024$?
3. Modifica le funzioni `add` e `sub` in modo che scrivano in una matrice allocata una sola volta per ogni livello, e misura di nuovo.
:::

::: exercise exr:tp-lean-finrank {level=2 lean=true}
In Mathlib il prodotto tensoriale di due moduli è `TensorProduct R M N`, scritto `M ⊗[R] N`. Il teorema `Module.finrank_tensorProduct` afferma che la `finrank` di un prodotto tensoriale è il prodotto dei due valori di `finrank`, e `Module.finrank_fin_fun` afferma che `finrank R (Fin n → R) = n`.

1. Enuncia e dimostra in Lean che `Module.finrank ℚ ((Fin 2 → ℚ) ⊗[ℚ] (Fin 3 → ℚ)) = 6`.
2. Spiega quale parte del @thm:tp-basis questo verifica e quale parte non verifica.
:::

::: lean exr:tp-lean-finrank
:::

::: exercise exr:tp-lean-trace {level=3 lean=true}
In Mathlib, `A ⊗ₖ B` è il prodotto di Kronecker di matrici (dopo `open scoped Kronecker`), indicizzato da coppie, e `Matrix.trace_kronecker` è la regola 4 della @prop:tp-kronecker-rules.

1. Trova `Matrix.trace_kronecker` e `Matrix.det_kronecker` in Mathlib e confronta i loro enunciati con la @prop:tp-kronecker-rules e la @prop:tp-kronecker-det. Perché `det_kronecker` richiede un anello commutativo e `trace_kronecker` no?
2. Dimostra `Matrix.trace (A ⊗ₖ B) = Matrix.trace A * Matrix.trace B` per matrici quadrate su un anello commutativo senza usare `trace_kronecker`. (I lemmi `Matrix.kronecker_apply`, `Fintype.sum_prod_type` e `Finset.sum_mul_sum` aiutano.)
:::

::: lean exr:tp-lean-trace
:::

::: exercise exr:tp-rank-r-vs-c {level=3}
Sia $t = e_1 \otimes e_1 \otimes e_1 - e_1 \otimes e_2 \otimes e_2 - e_2 \otimes e_1 \otimes e_2 - e_2 \otimes e_2 \otimes e_1$ in $\mathbb{R}^2 \otimes \mathbb{R}^2 \otimes \mathbb{R}^2$. Scrivi $t = e_1 \otimes S_1 + e_2 \otimes S_2$, dove $S_1, S_2 \in \mathbb{R}^2 \otimes \mathbb{R}^2$ sono letti come matrici $2 \times 2$ tramite l'@eq:tp-matrices.

1. Verifica che $t = (e_1 + e_2) \otimes e_1 \otimes e_1 + (e_2 - e_1) \otimes e_2 \otimes e_2 - e_2 \otimes (e_1 + e_2) \otimes (e_1 + e_2)$, così che il rango di $t$ su $\mathbb{R}$ sia al massimo 3.
2. Calcola $\det(sS_1 + uS_2)$ per $s$ e $u$ reali.
3. Supponi $t = a_1 \otimes M_1 + a_2 \otimes M_2$ con $a_k \in \mathbb{R}^2$ e matrici $M_k$ di rango al massimo 1. Trova $(s, u) \ne (0, 0)$ reali per cui $sS_1 + uS_2$ è un multiplo di $M_2$, e ricava una contraddizione con la parte 2. Concludi che $t$ ha rango 3 su $\mathbb{R}$.
4. Con $z = e_1 + i e_2$ e $\bar z = e_1 - i e_2$ in $\mathbb{C}^2$, dimostra che $t = \tfrac12\, z \otimes z \otimes z + \tfrac12\, \bar z \otimes \bar z \otimes \bar z$. Quindi $t$ ha rango 2 su $\mathbb{C}$.
:::

::: exercise exr:tp-c-tensor-c {level=3}
Rendi $\mathbb{C} \otimes_{\mathbb{R}} \mathbb{C}$ uno spazio vettoriale complesso tramite il fattore sinistro, come nella @def:tp-complexification, così che sia la complessificazione del piano reale $\mathbb{C}$.

1. Mostra che esiste esattamente un'applicazione lineare reale $\psi : \mathbb{C} \otimes_{\mathbb{R}} \mathbb{C} \to \mathbb{C}^2$ con $\psi(z \otimes w) = (zw, z\bar w)$, e che è lineare complessa.
2. Calcola $\psi$ sulla base reale $1 \otimes 1$, $1 \otimes i$, $i \otimes 1$, $i \otimes i$, e dimostra che $\psi$ è un isomorfismo.
3. Trova i tensori che $\psi$ manda su $(1, 0)$ e su $(0, 1)$.
4. L'operatore $J$ di moltiplicazione per $i$ sul piano reale $\mathbb{C}$ ha matrice $\begin{bmatrix} 0 & -1 \\ 1 & 0 \end{bmatrix}$. Mostra che i due tensori della parte 3 sono autovettori di $J_{\mathbb{C}}$ e trova gli autovalori.
:::

::: exercise exr:tp-winograd {level=4 source=winograd1971}
Dimostra che il tensore $\langle 2, 2, 2 \rangle$ dell'@eq:tp-matmul-tensor ha rango esattamente 7: nessun algoritmo bilineare moltiplica due matrici $2 \times 2$ con sei prodotti. Segui l'articolo di Winograd. Un modo è partire da una decomposizione con sei termini e scegliere un prodotto il cui funzionale lineare in $A$ non è nullo. Si restringe poi $A$ al nucleo di quel funzionale, quindi rimane un'applicazione bilineare con meno prodotti. Un conteggio dei valori che questa applicazione deve ancora produrre porta alla contraddizione.
:::

::: exercise exr:tp-alphatensor {level=4 source=fawzi2022 compute=true}
Una decomposizione di $\langle n, n, n \rangle$ con $r$ termini è data da tre matrici $U$, $V$, $W$ di dimensione $n^2 \times r$: la colonna $k$ contiene i coefficienti di $u_k$, $v_k$ e $W_k$.

1. Scrivi un programma che verifichi una decomposizione: per ogni $i, j, j', l, i', l'$ confronta $\sum_k U[(i, j), k]\, V[(j', l), k]\, W[(i', l'), k]$ con 1 quando $j = j'$, $i = i'$ e $l = l'$, e con 0 altrimenti. Fallo funzionare sugli interi e modulo 2.
2. Testalo sulla decomposizione di Strassen, letta dalla @fig:tp-strassen-products, e sulla decomposizione con 49 termini che due livelli del metodo di Strassen danno per matrici $4 \times 4$.
3. Fawzi e altri hanno pubblicato le loro decomposizioni con il loro articolo. Prendi la decomposizione di $\langle 4, 4, 4 \rangle$ con 47 termini modulo 2 e verificala con il tuo programma.
:::

## Parliamone

- Un tensore con tre indici è una scatola di numeri, e molti enunciati sulle matrici non valgono per le scatole: il rango è difficile da calcolare, dipende dal campo e i limiti possono aumentarlo. Rifletti su quale proprietà delle matrici ti mancherebbe di più e perché le dimostrazioni per le matrici non si estendono.
- Il metodo di Strassen è più veloce per matrici grandi ma perde precisione in alcuni elementi, e gli algoritmi più veloci per $\omega$ non vengono mai usati. Rifletti su quando un metodo con esponente minore ne giustifica il costo in pratica.
- Insegna l'identità $\operatorname{tr}(ST) = \operatorname{tr}(TS)$ a qualcuno usando le figure con i fili della @fig:tp-contraction, senza indici e senza somme.
- Piccolo progetto: disegna su un cartellone i sette prodotti di Strassen, come nella @fig:tp-strassen-products, e mostra con i colori come i quattro elementi di $C$ li raccolgono. Oppure misura il metodo di Strassen sul tuo computer (@exr:tp-strassen-speed) e mostra il grafico del punto di sorpasso.
