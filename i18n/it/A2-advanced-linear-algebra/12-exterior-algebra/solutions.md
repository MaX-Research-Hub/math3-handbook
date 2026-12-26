---
title: Soluzioni
source: content/A2-advanced-linear-algebra/12-exterior-algebra/solutions.md
source_hash: "05694983"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:wedge-multilinear
1. Entrambe sono alternanti. Il prodotto misto è $\det[u \; v \; w]$, che è 0 quando due vettori sono uguali, e $u \times u = 0$ per la @def:cross-product.
2. $f(e_3, e_1, e_2) = 2$, perché la permutazione ciclica $(1\,2\,3) \mapsto (3\,1\,2)$ è composta da due scambi. $f(e_1 + e_2, e_2, e_3) = f(e_1, e_2, e_3) + f(e_2, e_2, e_3) = 2 + 0 = 2$.
3. Tutte le forme 3-lineari: $2^3 = 8$. Quelle alternanti: 0, perché tre vettori di $F^2$ sono sempre dipendenti.
:::

::: answer chk:wedge-powers
1. $e_1 \wedge e_2 + 3\, e_1 \wedge e_3 + e_2 \wedge e_3$. Il termine $-2\, e_3 \wedge e_1$ diventa $+2\, e_1 \wedge e_3$, e $-e_3 \wedge e_2$ diventa $e_2 \wedge e_3$.
2. $1, 5, 10, 10, 5, 1$.
3. $+e_1 \wedge e_2 \wedge e_3 \wedge e_4$: nell'ordine $4, 2, 1, 3$ le quattro coppie $(4, 2)$, $(4, 1)$, $(4, 3)$ e $(2, 1)$ sono in ordine inverso, quindi servono quattro scambi per ordinarlo.
:::

::: answer chk:wedge-determinant
1. $T e_1 = e_1$ e $T e_2 = e_1 + 2 e_2$, quindi $T e_1 \wedge T e_2 = 2\, e_1 \wedge e_2$ e $\det T = 2$.
2. $C_2(A)$ è una matrice $3 \times 3$, e $C_3(A)$ è la matrice $[\det A]$ di ordine 1.
3. I minori $2 \times 2$ di $A$ sulle colonne $\{1, 2\}$, $\{1, 3\}$, $\{2, 3\}$ sono $1$, $1$ e $-1$, e quelli di $B = A^{\mathsf T}$ sulle stesse righe sono uguali. Quindi $\det(AB) = 1 + 1 + 1 = 3$. Direttamente, $AA^{\mathsf T} = \begin{bmatrix} 2 & 1 \\ 1 & 2 \end{bmatrix}$ ha determinante 3.
:::

::: answer chk:wedge-algebra
1. $e_1 \wedge e_2 \wedge e_3 + e_2 \wedge e_3 \wedge e_4$, poiché $e_4 \wedge e_2 \wedge e_3$ richiede due scambi.
2. Le coppie $(2, 1)$, $(4, 1)$ e $(4, 3)$ sono in ordine inverso, quindi $e_{\{2, 4\}} \wedge e_{\{1, 3\}} = -e_1 \wedge e_2 \wedge e_3 \wedge e_4$.
3. No. $(1, 1, 0) \wedge (0, 1, 1) = e_1 \wedge e_2 + e_1 \wedge e_3 + e_2 \wedge e_3$, e il suo prodotto esterno con $e_1 - e_3$ è $-e_{123} + e_{123} = 0$. Infatti $(1, 0, -1) = (1, 1, 0) - (0, 1, 1)$.
4. $2^5 = 32$, e la parte pari ha $1 + 10 + 5 = 16$.
:::

::: answer chk:wedge-plucker
1. $(p_{12}, p_{13}, p_{14}, p_{23}, p_{24}, p_{34}) = (0, 1, 1, 1, 1, 0)$, e $0 \cdot 0 - 1 \cdot 1 + 1 \cdot 1 = 0$.
2. Il primo: è $e_1 \wedge (e_2 + e_3 + e_4)$, e la sua relazione è $0 - 0 + 0 = 0$. Il secondo ha $p_{13} = p_{24} = 1$, e la relazione dà $0 - 1 + 0 = -1 \ne 0$.
3. Vengono tutte moltiplicate per 3, per la parte 1 della @prop:wedge-subspace.
:::

::: answer chk:wedge-volume
1. La matrice di Gram è $\begin{bmatrix} 3 & 0 \\ 0 & 2 \end{bmatrix}$ con determinante 6. Il prodotto esterno è $-e_1 \wedge e_2 - 2\, e_1 \wedge e_3 - e_2 \wedge e_3$, e $1 + 4 + 1 = 6$. L'area è $\sqrt 6$.
2. $\star e_1 = e_2 \wedge e_3 \wedge e_4$, e $\star (e_1 \wedge e_3) = -e_2 \wedge e_4$, perché $e_1 \wedge e_3 \wedge e_2 \wedge e_4 = -\mathrm{vol}$.
3. Su $\Lambda^1 \mathbb{R}^4$, $\star \star = (-1)^{1 \cdot 3} = -\mathrm{id}$. Su $\Lambda^2 \mathbb{R}^4$, $\star \star = (-1)^{2 \cdot 2} = \mathrm{id}$.
:::

::: answer chk:wedge-symmetric
1. $\dim S^2 F^3 = \binom{4}{2} = 6$ e $\dim S^3 F^2 = \binom{4}{3} = 4$. La base di $S^2 F^3$ è $e_1^2, e_1 e_2, e_1 e_3, e_2^2, e_2 e_3, e_3^2$.
2. $\begin{bmatrix} 1 & 2 \\ 2 & 3 \end{bmatrix}$: il termine $4 x_1 x_2$ è suddiviso equamente tra le due posizioni fuori diagonale.
3. $M = \begin{bmatrix} 1 & 1 \\ 1 & 3 \end{bmatrix} + \begin{bmatrix} 0 & 1 \\ -1 & 0 \end{bmatrix}$.
:::

## Esercizi

::: solution exr:wedge-compute
1. $e_1 \wedge e_3 - e_1 \wedge e_4 + e_2 \wedge e_3 - e_2 \wedge e_4$.
2. Intanto $(e_1 + 2e_3) \wedge (e_2 + e_3) = e_1 \wedge e_2 + e_1 \wedge e_3 - 2\, e_2 \wedge e_3$. Il prodotto esterno con $e_1$ annulla i primi due termini e dà $-2\, e_2 \wedge e_3 \wedge e_1 = -2\, e_{123}$. Il prodotto esterno con $-e_4$ dà $-e_{124} - e_{134} + 2\, e_{234}$. Il risultato è $-2\, e_{123} - e_{124} - e_{134} + 2\, e_{234}$, dove $e_{ijk} = e_i \wedge e_j \wedge e_k$.
3. I termini $e_1 \wedge e_1 \wedge e_2$ e $e_2 \wedge e_1 \wedge e_2$ sono nulli, quindi il risultato è $e_{134} + e_{234}$.
:::

::: solution exr:wedge-alternating-check
1. Bilineare e alternante: $u_1 u_2 - u_2 u_1 = 0$.
2. Bilineare e simmetrica, non alternante: $u = v = e_1 + e_2$ dà 2.
3. Bilineare, perché il prodotto tra matrici è bilineare, e alternante, perché $AA - AA = 0$.
4. Trilineare, perché il prodotto vettoriale è bilineare. Non alternante: $e_1 \times (e_1 \times e_2) = e_1 \times e_3 = -e_2 \ne 0$. L'applicazione è 0 quando $v = w$, ma l'alternanza richiede 0 per ogni coppia di argomenti uguali.
5. Bilineare, perché la derivata è lineare, e alternante: $p p' - p' p = 0$.
:::

::: solution exr:wedge-dims
1. $1, 6, 15, 20, 15, 6, 1$, con somma $2^6 = 64$. Il più grande è $\Lambda^3 V$.
2. $\binom{7}{2} = 21$ e $\binom{8}{3} = 56$.
3. $36 = 21 + 15$, come afferma la @prop:wedge-tensor-square quando $1 + 1 \ne 0$. Le dimensioni coincidono su ogni campo.
:::

::: solution exr:wedge-independence-test
1. $\omega = (e_1 + e_3) \wedge (e_2 + e_4) = e_1 \wedge e_2 + e_1 \wedge e_4 - e_2 \wedge e_3 + e_3 \wedge e_4$.
2. $(1, 1, 1, 1) = v_1 + v_2$, e infatti $(v_1 + v_2) \wedge v_1 \wedge v_2 = 0$, quindi appartiene al sottospazio generato. Per $w = (1, 1, 0, 0)$ il calcolo dà $w \wedge \omega = -e_{123} - e_{124} + e_{134} + e_{234} \ne 0$, quindi $w$ non appartiene al sottospazio generato.
:::

::: solution exr:wedge-cauchy-binet-compute
$AB = \begin{bmatrix} 2 & 3 \\ 1 & 4 \end{bmatrix}$, quindi $\det(AB) = 5$. I minori di $A$ sulle colonne $\{1, 2\}$, $\{1, 3\}$, $\{2, 3\}$ sono $1$, $1$, $2$, e quelli di $B$ sulle stesse righe sono $2$, $5$, $-1$. Quindi $1 \cdot 2 + 1 \cdot 5 + 2 \cdot (-1) = 5$. Il prodotto $BA$ è una matrice $3 \times 3$ che passa per $F^2$, quindi il caso $k = 3 > 2$ del @cor:wedge-cauchy-binet dà $\det(BA) = 0$.
:::

::: solution exr:wedge-planes-meet
1. Siano $u_1, \dots, u_k$ e $w_1, \dots, w_l$ le basi. Se $x \ne 0$ appartiene a $U \cap W$, allora $x = \sum a_i u_i = \sum b_j w_j$ con coefficienti non tutti nulli, e i $k + l$ vettori sono dipendenti. Viceversa, una dipendenza $\sum a_i u_i + \sum b_j w_j = 0$ con coefficienti non tutti nulli dà $x = \sum a_i u_i = -\sum b_j w_j$ in $U \cap W$, e $x \ne 0$ perché ogni base è indipendente. Quindi $U \cap W = 0$ se e solo se i $k + l$ vettori sono indipendenti, e il @thm:wedge-independence completa la dimostrazione.
2. $\omega_U = e_{13} + e_{14} + e_{23} + e_{24}$. Il primo piano interseca $U$: $e_1 + e_2 + e_3 + e_4$ appartiene a entrambi i piani, e il prodotto esterno $\omega_U \wedge (e_1 + e_3) \wedge (e_2 + e_4)$ è 0. Per il piano generato da $e_1$ ed $e_3$, sopravvive solo $e_{24} \wedge e_{13} = -e_{1234}$, quindi i due piani si intersecano solo in 0.
3. Un piano con coordinate $p_{ij}$ interseca $U$ se e solo se $\omega \wedge \omega_U = 0$. Con i segni del @thm:wedge-decomposable questo è $(-p_{13} + p_{14} + p_{23} - p_{24})\, e_{1234} = 0$, un'unica equazione lineare $p_{14} + p_{23} - p_{13} - p_{24} = 0$. Per i due piani della parte 2 il membro di sinistra è $0$ e $-1$.
:::

::: solution exr:wedge-lagrange
1. Il membro di sinistra è $\sum_{i, j} u_i^2 v_j^2 - \sum_{i, j} u_i v_i u_j v_j$. I termini con $i = j$ si annullano. Per $i < j$ i quattro termini rimanenti con gli indici $i$ e $j$ sono $u_i^2 v_j^2 + u_j^2 v_i^2 - 2 u_i v_i u_j v_j = (u_i v_j - u_j v_i)^2$.
2. Il membro di destra non è negativo, quindi $\langle u, v \rangle^2 \le |u|^2 |v|^2$. L'uguaglianza vale se e solo se tutti i $u_i v_j - u_j v_i$ sono nulli, cioè $u \wedge v = 0$, e per il @thm:wedge-independence questo significa che $u$ e $v$ sono dipendenti.
3. Per l'@ex:wedge-cross le coordinate di $u \times v$ sono $p_{23}$, $-p_{13}$ e $p_{12}$, quindi $|u \times v|^2$ è il membro di destra dell'identità.
:::

::: solution exr:wedge-hodge-r4
1. $\star e_{12} = e_{34}$, $\star e_{13} = -e_{24}$, $\star e_{14} = e_{23}$, $\star e_{23} = e_{14}$, $\star e_{24} = -e_{13}$, $\star e_{34} = e_{12}$. Per esempio $e_{14} \wedge e_{23} = e_1 \wedge e_4 \wedge e_2 \wedge e_3$ richiede due scambi, quindi $\varepsilon(\{1, 4\}) = 1$.
2. Qui $k(n - k) = 4$, quindi $\star \star = \mathrm{id}$ e gli autovalori sono $\pm 1$. Una base per $1$ è $e_{12} + e_{34}$, $e_{13} - e_{24}$, $e_{14} + e_{23}$, e una base per $-1$ è $e_{12} - e_{34}$, $e_{13} + e_{24}$, $e_{14} - e_{23}$.
3. Poniamo $\alpha = \omega$ e $\beta = \star \omega$ nell'@eq:wedge-hodge: $\omega \wedge \star \star \omega = \langle \omega, \star \omega \rangle \mathrm{vol}$, e $\star \star \omega = \omega$. Se $\star \omega = \omega \ne 0$, allora $\omega \wedge \omega = |\omega|^2 \mathrm{vol} \ne 0$, mentre un 2-vettore decomponibile $\omega = u \wedge v$ ha $\omega \wedge \omega = 0$.
:::

::: solution exr:wedge-symmetric-construction
1. L'applicazione $(v_1, \dots, v_k) \mapsto$ la classe di $v_1 \otimes \dots \otimes v_k$ è $k$-lineare. Uno scambio di due argomenti modifica il tensore di un elemento di $B_k$, quindi la classe non cambia, e l'applicazione è simmetrica. Per una $f$ simmetrica, l'applicazione lineare $\tilde L$ su $V^{\otimes k}$ definita da $\tilde L(v_1 \otimes \dots \otimes v_k) = f(v_1, \dots, v_k)$ è 0 sulle differenze generatrici di $B_k$, quindi è 0 su $B_k$, e il @thm:quo-universal fornisce $L$ sul quoziente. Le classi dei tensori puri generano il quoziente, quindi $L$ è unica.
2. Una differenza $u \otimes v - v \otimes u$ è bilineare in $(u, v)$, quindi è una combinazione delle differenze per vettori della base, e queste sono $0$ e $\pm(e_1 \otimes e_2 - e_2 \otimes e_1)$. Quindi $B_2$ ha base $e_1 \otimes e_2 - e_2 \otimes e_1$, e il quoziente ha dimensione $4 - 1 = 3 = \binom{3}{2}$.
:::

::: solution exr:wedge-plucker-proof
1. Qui $p_{ij} = u_i v_j - u_j v_i$. Il termine $u_a v_b u_c v_d$ deriva da $p_{ab} p_{cd}$ con segno $+$, e da $p_{ad} p_{bc}$, come prodotto di $u_a v_d$ e $-u_c v_b$, con segno $-$. Gli altri dieci termini si annullano nello stesso modo, quindi $R = 0$.
2. Se si scambiano $a$ e $b$, i tre termini diventano $-p_{ab} p_{cd}$, $-p_{ad} p_{bc}$ e $+p_{ac} p_{bd}$, quindi $R$ cambia segno. Gli scambi di $b$ con $c$ e di $c$ con $d$ cambiano anch'essi il segno, e questi tre scambi generano tutte le permutazioni.
3. Il coefficiente di $e_i \wedge e_j$ in $u \wedge v$ è $p_{ai} p_{bj} - p_{aj} p_{bi}$. Se $i$ e $j$ non appartengono a $\{a, b\}$, allora $R(a, b, i, j) = 0$ per la parte 2, e con $p_{ab} = 1$ ciò dà $p_{ij} = p_{ai} p_{bj} - p_{aj} p_{bi}$. Se $i = a$, il coefficiente è $p_{aa} p_{bj} - p_{aj} p_{ba} = p_{aj}$, e se $i = b$ è $p_{ab} p_{bj} - p_{aj} p_{bb} = p_{bj}$. Il caso $j \in \{a, b\}$ è analogo.
4. Per la parte 4 della @prop:wedge-product-rules, un termine con un indice ripetuto è nullo. Sei termini danno $e_a \wedge e_b \wedge e_c \wedge e_d$: le coppie $\{a, b\}$ e $\{c, d\}$ in entrambi gli ordini con segno $+$, le coppie $\{a, c\}$ e $\{b, d\}$ con segno $-$, e le coppie $\{a, d\}$ e $\{b, c\}$ con segno $+$. La somma è $2 R(a, b, c, d)$.
:::

::: solution exr:wedge-inner-proof
Il determinante della matrice per la coppia scambiata è il determinante della trasposta, quindi $B$ è simmetrica per la @prop:det-transpose. Per insiemi $S$ e $T$ con $k$ elementi, la matrice $[\langle e_{s_i}, e_{t_j} \rangle]$ è l'identità se $S = T$. Se $S \ne T$, qualche $s_i$ non appartiene a $T$, e la riga $i$ è nulla. Quindi $B(e_S, e_T)$ è 1 per $S = T$ e 0 altrimenti. Nelle coordinate della base $e_S$, $B$ è il prodotto scalare di A1, quindi è definita positiva.
:::

::: solution exr:wedge-hodge-unique
Scriviamo $\gamma = \sum_T c_T e_T$ sugli insiemi $T$ con $n - k$ elementi. Per un insieme $S$ con $k$ elementi, $e_S \wedge e_T$ è 0 a meno che $T = S'$, quindi $e_S \wedge \gamma = \varepsilon(S)\, c_{S'} \, \mathrm{vol} = 0$, e $c_{S'} = 0$. Ogni $T$ è $S'$ per $S = T'$, quindi $\gamma = 0$. Se due applicazioni soddisfano l'@eq:wedge-hodge, allora per ogni $\beta$ la differenza $\gamma$ dei loro valori soddisfa $\alpha \wedge \gamma = 0$ per ogni $\alpha$, quindi le due applicazioni coincidono.
:::

::: solution exr:wedge-lean-finrank
1. Con `import Mathlib`:
```lean
example : Module.finrank ℚ (⋀[ℚ]^2 (Fin 4 → ℚ)) = 6 := by
  rw [exteriorPower.finrank_eq, Module.finrank_fin_fun]
  rfl
```
Dopo le due riscritture l'obiettivo è `Nat.choose 4 2 = 6`, che `rfl` chiude per calcolo.
2. Verifica la formula $\dim \Lambda^k V = \binom{n}{k}$ per $n = 4$ e $k = 2$. Non nomina la base $e_S$.
:::

::: solution exr:wedge-lean-dependent
```lean
example {M N : Type*} [AddCommGroup M] [Module ℚ M] [AddCommGroup N] [Module ℚ N]
    (f : M [⋀^Fin 3]→ₗ[ℚ] N) (v : Fin 3 → M) (h : ¬ LinearIndependent ℚ v) : f v = 0 :=
  f.map_linearDependent v h
```
Questa è la parte 4 della @prop:wedge-alternating-rules. Mathlib enuncia il lemma per un anello senza divisori di zero (`IsDomain`) e con un codominio senza torsione (`IsTorsionFree`). La dimostrazione ottiene $g\, f(v) = 0$ per un coefficiente non nullo $g$ di una dipendenza, e deve cancellare $g$.
:::

::: solution exr:wedge-go-volume
1. Un test con `math/rand` estrae gli elementi uniformemente da $[-s, s]$ e registra $|a - b| / a$ con $a$ = `Norm(WedgeVectors(u, v, w))` e $b$ = `GramVolume(u, v, w)`. In un'esecuzione con 1000 terne, la massima differenza relativa è stata circa $1.5 \cdot 10^{-14}$ per $s = 1$ e circa $3 \cdot 10^{-13}$ per $s = 10^6$. Moltiplicare i vettori per $s$ moltiplica entrambi i valori per $s^3$, quindi la scala non conta. Le maggiori differenze provengono da terne vicine alla dipendenza, dove il determinante di Gram perde cifre per cancellazione.
2. In un'esecuzione con 1000 piani, il valore massimo di `PluckerRelation` è stato circa $3 \cdot 10^{-16}$, dell'ordine di un errore di arrotondamento.
:::

::: hint exr:wedge-n-minus-one
L'applicazione $v \mapsto v \wedge \omega$ è lineare in $v$ e a valori nella retta $\Lambda^n V$, quindi $\varphi_\omega$ è un funzionale lineare, e dipende linearmente da $\omega$. È iniettiva: per $\omega = \sum_T c_T e_T$, $e_i \wedge \omega = \pm c_{T} e_{1 \cdots n}$ per l'insieme $T$ che manca di $i$, quindi $\varphi_\omega = 0$ implica che tutti i $c_T = 0$. Entrambi gli spazi hanno dimensione $n$, quindi è un isomorfismo. Per $\omega \ne 0$ sia $U = \ker \varphi_\omega$, di dimensione $n - 1$, con base $u_1, \dots, u_{n-1}$, e sia $\eta = u_1 \wedge \dots \wedge u_{n-1} \ne 0$. Allora $\varphi_\eta$ è un funzionale non nullo che è 0 su $U$, quindi $\varphi_\eta = c\, \varphi_\omega$ con $c \ne 0$, e $\omega = c^{-1} \eta$.
:::

::: hint exr:wedge-charpoly
Per la parte 1, l'elemento di $C_k(A)$ nella riga $S$ e nella colonna $S$ è $\det A[S, S]$ per la @prop:wedge-compound. Per la parte 2, la colonna $j$ di $tI - A$ è $t e_j - a_j$. Sviluppa il determinante per linearità in ogni colonna. Per ogni insieme $S$, scegli $-a_j$ per $j \in S$ e $t e_j$ per $j \notin S$. Sviluppando lungo le colonne $t e_j$ si ottiene $t^{n - k} (-1)^k \det A[S, S]$. Per la parte 3, $A[S, S]$ è triangolare con diagonale $\lambda_s$, $s \in S$.
:::

::: hint exr:wedge-compound-det
$\det C_k(A) = \det C_k(P) \det C_k(T) \det C_k(P)^{-1} = \det C_k(T)$. Se $s_i > r_i$ per un certo $i$, le righe $s_i, \dots, s_k$ e le colonne $r_1, \dots, r_i$ di $T[S, R]$ formano un blocco di zeri di dimensione $(k - i + 1) \times i$, e $(k - i + 1) + i > k$ impone $\det T[S, R] = 0$. Quindi un elemento non nullo ha $s_i \le r_i$ per ogni $i$, e allora $S$ viene prima di $R$ o gli è uguale nell'ordine lessicografico. L'elemento diagonale per $S$ è $\prod_{s \in S} \lambda_s$, e ogni indice appartiene a $\binom{n-1}{k-1}$ degli insiemi $S$. Per la @fig:wedge-compound, $(-7)^{\binom{2}{1}} = 49$.
:::

::: hint exr:wedge-forms-r3
Fonte: H. Flanders, Differential Forms with Applications to the Physical Sciences [@flanders1963], i capitoli sull'algebra esterna e sulla derivata esterna. Per $d(d\omega) = 0$, le derivate seconde $\partial_i \partial_j f$ sono simmetriche in $i$ e $j$ mentre $dx_i \wedge dx_j$ è alternante, quindi i termini si annullano a coppie.
:::
