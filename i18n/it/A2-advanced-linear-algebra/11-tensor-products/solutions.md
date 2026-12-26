---
title: Soluzioni
source: content/A2-advanced-linear-algebra/11-tensor-products/solutions.md
source_hash: "15991aab"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:tp-problem
1. La prima applicazione è bilineare: per $w$ fissato è il funzionale lineare $w_2 v_1 - w_1 v_2$ di $v$, e per $v$ fissato è il funzionale lineare $v_1 w_2 - v_2 w_1$ di $w$. La seconda non lo è: per $v = (1, 1)$ dà $1$ per ogni $w$, mentre un funzionale lineare di $w$ vale 0 in $w = 0$.
2. $\beta(e_i, f_j) = m_{ij}$: i valori sono $1, 0, 2$ per $i = 1$ e $j = 1, 2, 3$, e $0, 1, -1$ per $i = 2$.
3. Un'applicazione bilineare è determinata dai $2 \cdot 3 = 6$ valori $\beta(e_i, f_j)$ in $F^4$, che possono essere vettori arbitrari (@prop:tp-bilinear-basis). Quindi la dimensione è $6 \cdot 4 = 24$.
:::

::: answer chk:tp-construction
1. $2\, e_1 \otimes e_1 - 2\, e_1 \otimes e_2 + e_2 \otimes e_1 - e_2 \otimes e_2$.
2. Sì: $3\, e_1 \otimes e_2 + 6\, e_2 \otimes e_2 = (3e_1 + 6e_2) \otimes e_2$.
3. Solo la seconda. L'applicazione $(v, w) \mapsto w \otimes v$ è bilineare, quindi la proprietà universale fornisce lo scambio. La regola $v \otimes w \mapsto v + w$ non definisce nulla: $0 \otimes w = 0$, ma la regola lo manderebbe in $w$.
:::

::: answer chk:tp-bases
1. $2 \cdot 3 \cdot 4 = 24$, e $4 \cdot 3 = 12$.
2. La matrice dei coefficienti ha tutti gli elementi uguali a 1, quindi il rango è 1 e il tensore è $(e_1 + e_2) \otimes (f_1 + f_2)$.
3. $\begin{bmatrix} 1 & 1 \\ 0 & -1 \end{bmatrix}$.
:::

::: answer chk:tp-kronecker
1. Entrambi i prodotti danno $\begin{bmatrix} 2 & -2 \\ 3 & -3 \end{bmatrix}$. Per una riga $a^{\mathsf T}$ e una colonna $u$ entrambi gli ordini danno la matrice $u a^{\mathsf T}$.
2. Qui $n = 3$ e $m = 2$, quindi $\det(A \otimes B) = 2^2 \cdot 5^3 = 500$, e $\operatorname{tr}(I_3 \otimes B) = 3 \cdot 4 = 12$.
3. $\operatorname{vec} X = (1, 3, 2, 4)$. Con $B = I_p$ l'identità dice $\operatorname{vec}(AX) = (I_p \otimes A) \operatorname{vec} X$: la matrice è diagonale a blocchi con $p$ blocchi $A$, uno per ogni colonna di $X$.
:::

::: answer chk:tp-hom
1. L'applicazione manda $e_1$ in $e_2$ e $e_2$ in $e_2$, quindi la sua matrice è $\begin{bmatrix} 0 & 0 \\ 1 & 1 \end{bmatrix}$.
2. $(\varepsilon_1 + 2\varepsilon_2)(3e_1 - e_2) = 3 - 2 = 1$.
3. $\Phi^{-1}(I_n) = \sum_{i=1}^{n} \varepsilon_i \otimes e_i$, di rango $n$, il rango di $I_n$.
:::

::: answer chk:tp-extension
1. $(2 + i)(1 - i) = 3 - i$, quindi il tensore è $(3 - i) \otimes e_1 = 1 \otimes 3e_1 + i \otimes (-e_1)$, cioè $x = (3, 0)$ e $y = (-1, 0)$.
2. $x = (0, 1)$ e $y = (\sqrt2, 0)$, con $a = 0$ e $b = \sqrt2$. Allora $Tx = (-2, 0) = ax - by$ e $Ty = (0, \sqrt2) = bx + ay$.
3. $\mathbb{C}^2$ ha dimensione reale 4, quindi la dimensione è $4 \cdot 3 = 12$.
:::

::: answer chk:tp-rank
1. $M_1 = 5 \cdot 13 = 65$, $M_2 = 7 \cdot 5 = 35$, $M_3 = 1 \cdot (-2) = -2$, $M_4 = 4 \cdot 2 = 8$, $M_5 = 3 \cdot 8 = 24$, $M_6 = 2 \cdot 11 = 22$, $M_7 = (-2) \cdot 15 = -30$. Quindi $C_{11} = 65 + 8 - 24 - 30 = 19$, $C_{12} = -2 + 24 = 22$, $C_{21} = 35 + 8 = 43$ e $C_{22} = 65 - 35 - 2 + 22 = 50$, che è $AB$.
2. $\omega \le \log_3 23 \approx 2.854$. Questo è peggiore di $\log_2 7 \approx 2.807$; servirebbe un rango di 21 o inferiore.
3. Nella ricorsione gli elementi sono blocchi, che sono matrici, e le matrici non commutano. Una formula che usasse $a b = b a$ per gli elementi darebbe un prodotto sbagliato di blocchi.
:::

## Esercizi

::: solution exr:tp-coordinates
1. Per l'@eq:tp-pure-coordinates, $(e_1 + 2e_2) \otimes (f_1 - f_3) = e_1 \otimes f_1 - e_1 \otimes f_3 + 2\, e_2 \otimes f_1 - 2\, e_2 \otimes f_3$, con la tabella $\begin{bmatrix} 1 & 0 & -1 \\ 2 & 0 & -2 \end{bmatrix}$.
2. La tabella è $\begin{bmatrix} 2 & 1 & 0 \\ 4 & 2 & 0 \end{bmatrix} = \begin{bmatrix} 1 \\ 2 \end{bmatrix} \begin{bmatrix} 2 & 1 & 0 \end{bmatrix}$, quindi $t = (e_1 + 2e_2) \otimes (2f_1 + f_2)$.
3. No. La tabella $\begin{bmatrix} 1 & 1 & 0 \\ 0 & 1 & 0 \end{bmatrix}$ ha rango 2 e per la @prop:tp-rank-matrix il tensore ha rango 2.
:::

::: solution exr:tp-complexify
1. $R u = (\cos\theta + i\sin\theta, \sin\theta - i\cos\theta) = (e^{i\theta}, -i e^{i\theta}) = e^{i\theta} u$, quindi l'autovalore è $e^{i\theta} = \cos\theta + i\sin\theta$.
2. $x = (1, 0)$ e $y = (0, -1)$, con $a = \cos\theta$ e $b = \sin\theta$. Allora $Rx = (\cos\theta, \sin\theta) = ax - by$ e $Ry = (\sin\theta, -\cos\theta) = bx + ay$.
3. Il piano è tutto $\mathbb{R}^2$, e la matrice nella base $x, y$ è $\begin{bmatrix} \cos\theta & \sin\theta \\ -\sin\theta & \cos\theta \end{bmatrix}$. La base $x, y$ ha orientazione opposta rispetto a $e_1, e_2$, ed è il motivo per cui il segno di $\theta$ cambia.
:::

::: solution exr:tp-strassen-expand
Per $C_{11}$,
$$ \begin{aligned} M_1 + M_4 - M_5 + M_7 &= (A_{11}B_{11} + A_{11}B_{22} + A_{22}B_{11} + A_{22}B_{22}) + (A_{22}B_{21} - A_{22}B_{11}) \\ &\quad - (A_{11}B_{22} + A_{12}B_{22}) + (A_{12}B_{21} + A_{12}B_{22} - A_{22}B_{21} - A_{22}B_{22}) \\ &= A_{11}B_{11} + A_{12}B_{21}. \end{aligned} $$
Per $C_{12}$, $C_{21}$ e $C_{22}$,
$$ \begin{aligned} M_3 + M_5 &= A_{11}B_{12} - A_{11}B_{22} + A_{11}B_{22} + A_{12}B_{22} = A_{11}B_{12} + A_{12}B_{22}, \\ M_2 + M_4 &= A_{21}B_{11} + A_{22}B_{11} + A_{22}B_{21} - A_{22}B_{11} = A_{21}B_{11} + A_{22}B_{21}, \\ M_1 - M_2 + M_3 + M_6 &= A_{11}B_{11} + A_{11}B_{22} + A_{22}B_{11} + A_{22}B_{22} - A_{21}B_{11} - A_{22}B_{11} \\ &\quad + A_{11}B_{12} - A_{11}B_{22} + A_{21}B_{11} + A_{21}B_{12} - A_{11}B_{11} - A_{11}B_{12} \\ &= A_{21}B_{12} + A_{22}B_{22}. \end{aligned} $$
:::

::: solution exr:tp-rank-2x2
1. Per la @prop:tp-rank-matrix il rango di $t$ è il rango della matrice $[t_{ij}]$ di dimensione $2 \times 2$. Una matrice $2 \times 2$ ha rango 1 esattamente quando non è nulla e il suo determinante $t_{11} t_{22} - t_{12} t_{21}$ è nullo.
2. Il primo ha la matrice $\begin{bmatrix} 0 & 1 \\ -1 & 0 \end{bmatrix}$ con determinante 1, quindi il suo rango è 2, e $e_1 \otimes e_2 + e_2 \otimes (-e_1)$ è una somma di due tensori puri. Il secondo ha la matrice $\begin{bmatrix} 2 & 6 \\ 1 & 3 \end{bmatrix}$ con determinante 0, quindi il suo rango è 1: è $(2e_1 + e_2) \otimes (e_1 + 3e_2)$.
3. Un tensore puro non nullo è $u \otimes w$ con $u, w \ne 0$, e su $\mathbb{F}_2$ l'unico scalare non nullo è 1, quindi $u$ e $w$ sono fissati da $u \otimes w$. Le righe della tabella sono 0 oppure $w$, e $u$ contrassegna le righe uguali a $w$. Esistono $3 \cdot 3 = 9$ tensori di questo tipo, e con 0 si hanno 10 tensori puri.
:::

::: solution exr:tp-kronecker-eigen
1. $A$ ha autovalori 2 e 3, e $B$ ha $i$ e $-i$. Quindi $A \otimes B$ ha autovalori $2i, -2i, 3i, -3i$, e $A \otimes I_2 + I_2 \otimes B$ ha $2 + i, 2 - i, 3 + i, 3 - i$. La matrice $A \otimes B$ è invertibile, poiché 0 non è un autovalore; il suo determinante è $(2i)(-2i)(3i)(-3i) = 36 = (\det A)^2 (\det B)^2$.
2. Per la @prop:tp-kronecker-eigen gli autovalori sono $4 - 2\cos\frac{j\pi}{n+1} - 2\cos\frac{k\pi}{n+1}$ per $j, k = 1, \dots, n$. Per $n = 3$ gli autovalori di $L$ sono $2 - \sqrt2$, $2$ e $2 + \sqrt2$, e la somma minima è $4 - 2\sqrt2 \approx 1.17$.
:::

::: solution exr:tp-sylvester-solve
1. Per una $B$ diagonale, $B^{\mathsf T} \otimes I_2 + I_2 \otimes A$ è diagonale a blocchi con i blocchi $A + I$ e $A + 2I$:
$$ \begin{bmatrix} 2 & 1 & 0 & 0 \\ 0 & 3 & 0 & 0 \\ 0 & 0 & 3 & 1 \\ 0 & 0 & 0 & 4 \end{bmatrix} \operatorname{vec} X = \begin{bmatrix} 3 \\ 3 \\ 4 \\ 4 \end{bmatrix}. $$
La sostituzione all'indietro dà $\operatorname{vec} X = (1, 1, 1, 1)$, quindi $X$ è la matrice con tutti gli elementi uguali a 1. Verifica: $AX + XB = \begin{bmatrix} 2 & 2 \\ 2 & 2 \end{bmatrix} + \begin{bmatrix} 1 & 2 \\ 1 & 2 \end{bmatrix} = C$.
2. Ora i blocchi sono $A - I = \begin{bmatrix} 0 & 1 \\ 0 & 1 \end{bmatrix}$ e $A + 5I = \begin{bmatrix} 6 & 1 \\ 0 & 7 \end{bmatrix}$. La prima colonna di $X$ risolve $(A - I)x = (3, 3)$, quindi $x = (s, 3)$ per ogni $s$. La seconda risolve $(A + 5I)x = (4, 4)$, quindi $x = (4/7, 4/7)$. Quindi $X = \begin{bmatrix} s & 4/7 \\ 3 & 4/7 \end{bmatrix}$ per ogni $s$. Per $C' = \begin{bmatrix} 1 & 0 \\ 0 & 0 \end{bmatrix}$ la prima colonna richiede $(A - I)x = (1, 0)$, ma l'immagine di $A - I$ è la retta per $(1, 1)$, quindi non esiste soluzione. Entrambi i fatti sono coerenti con il @cor:tp-sylvester: $A$ ha autovalore 1 e $-B'$ ha autovalore 1, quindi la matrice del sistema è singolare.
:::

::: solution exr:tp-distributive
1. L'applicazione $(v_1 + v_2, w) \mapsto (v_1 \otimes w, v_2 \otimes w)$ è bilineare, poiché ciascuna componente lo è. Quindi il @thm:tp-universal dà esattamente un'applicazione lineare $\psi$ con i valori indicati. Per l'inversa, le applicazioni bilineari $(v_1, w) \mapsto (v_1 + 0) \otimes w$ su $V_1 \times W$ e $(v_2, w) \mapsto (0 + v_2) \otimes w$ su $V_2 \times W$ forniscono le applicazioni lineari $\chi_1$ e $\chi_2$, e poniamo $\chi(t_1, t_2) = \chi_1(t_1) + \chi_2(t_2)$. Allora $\chi\psi((v_1 + v_2) \otimes w) = (v_1 + 0) \otimes w + (0 + v_2) \otimes w = (v_1 + v_2) \otimes w$, quindi $\chi\psi$ è l'identità sui tensori puri, che generano lo spazio. Inoltre $\psi\chi(v_1 \otimes w, 0) = (v_1 \otimes w, 0)$ e $\psi\chi(0, v_2 \otimes w) = (0, v_2 \otimes w)$, e questi elementi generano la somma diretta. Quindi $\psi$ e $\chi$ sono l'una l'inversa dell'altra.
2. Per induzione su $k$: $F^k = F \oplus F^{k-1}$, quindi $F^k \otimes W \cong (F \otimes W) \oplus (F^{k-1} \otimes W)$, e $F \otimes W \cong W$ per il terzo isomorfismo del @thm:tp-isomorphisms.
:::

::: solution exr:tp-unique
1. L'applicazione $\psi \circ \varphi : T \to T$ è lineare e manda $v \otimes w$ in $v \otimes w$. L'identità di $T$ fa lo stesso. Applichiamo la proprietà universale di $T$ all'applicazione bilineare $\otimes$ stessa: esiste una sola applicazione lineare $\lambda : T \to T$ con $\lambda(v \otimes w) = v \otimes w$, quindi $\psi \circ \varphi$ è l'identità.
2. Allo stesso modo $\varphi \circ \psi$ è l'identità di $T'$, e $\varphi$ è un isomorfismo. È l'unica applicazione lineare con $\varphi(v \otimes w) = v \otimes' w$ per la proprietà universale di $T$.
:::

::: solution exr:tp-rank-matrix
1. Se $t = \sum_{k=1}^{r} v_k \otimes w_k$, allora $C = \sum_k a_k b_k^{\mathsf T}$, dove $a_k$ e $b_k$ sono i vettori delle coordinate di $v_k$ e $w_k$. Ogni colonna di $C$ è quindi una combinazione di $a_1, \dots, a_r$, per cui lo spazio delle colonne di $C$ ha dimensione al massimo $r$ e $\operatorname{rank} C \le r$. Quindi $\operatorname{rank} C$ è al massimo il rango tensoriale.
2. Sia $\operatorname{rank} C = r$ e siano $a_1, \dots, a_r$ una base dello spazio delle colonne di $C$. La colonna $j$ di $C$ è $\sum_k b_{jk} a_k$ per opportuni numeri $b_{jk}$, il che significa $C = \sum_{k=1}^{r} a_k b_k^{\mathsf T}$ con $b_k = (b_{1k}, \dots, b_{nk})$. Scegliamo $v_k \in V$ e $w_k \in W$ che abbiano come coordinate $a_k$ e $b_k$. Allora $t$ e $\sum_k v_k \otimes w_k$ hanno la stessa matrice dei coefficienti, quindi sono uguali, e il rango tensoriale è al massimo $r$.
:::

::: solution exr:tp-associative
1. Fissiamo $w \in W$. L'applicazione $(u, v) \mapsto u \otimes (v \otimes w)$ è bilineare, quindi induce un'applicazione lineare $L_w : U \otimes V \to U \otimes (V \otimes W)$ con $L_w(u \otimes v) = u \otimes (v \otimes w)$.
2. L'applicazione $(x, w) \mapsto L_w(x)$ su $(U \otimes V) \times W$ è lineare in $x$ ed è lineare in $w$ perché $L_{w + w'}$ e $L_w + L_{w'}$ coincidono sui tensori puri $u \otimes v$, che generano lo spazio. Dunque è bilineare e induce un'applicazione lineare $\alpha$ su $(U \otimes V) \otimes W$ con $\alpha((u \otimes v) \otimes w) = u \otimes (v \otimes w)$. L'unicità segue dal fatto che i tensori $(u \otimes v) \otimes w$ generano lo spazio.
3. Con basi $e_i$, $f_j$, $g_k$, l'applicazione $\alpha$ manda la base $(e_i \otimes f_j) \otimes g_k$ del membro di sinistra nella base $e_i \otimes (f_j \otimes g_k)$ del membro di destra, quindi è un isomorfismo.
:::

::: solution exr:tp-complexify-basis
1. Per il @thm:tp-basis, con la base reale $1, i$ di $\mathbb{C}$, i $2n$ tensori $1 \otimes e_k$ e $i \otimes e_k$ formano una base reale di $V_{\mathbb{C}}$. Quindi ogni elemento è $\sum_k a_k (1 \otimes e_k) + \sum_k b_k (i \otimes e_k) = 1 \otimes x + i \otimes y$ con $x = \sum a_k e_k$ e $y = \sum b_k e_k$, e i numeri reali $a_k$, $b_k$ sono unici, dunque anche $x$ e $y$ lo sono.
2. Poiché $i \otimes e_k = i \cdot (1 \otimes e_k)$, il sottospazio complesso generato dagli $1 \otimes e_k$ contiene una base reale e coincide con tutto $V_{\mathbb{C}}$. Se $\sum_k (a_k + i b_k) \cdot (1 \otimes e_k) = 0$ con $a_k$, $b_k$ reali, allora $1 \otimes \sum a_k e_k + i \otimes \sum b_k e_k = 0$, e la parte 1 dà $\sum a_k e_k = \sum b_k e_k = 0$, quindi tutti gli $a_k$ e $b_k$ si annullano.
3. Abbiamo $T_{\mathbb{C}}(1 \otimes x + i \otimes y) = 1 \otimes Tx + i \otimes Ty$. In particolare $T_{\mathbb{C}}(1 \otimes e_j) = 1 \otimes Te_j = \sum_i a_{ij}\,(1 \otimes e_i)$, dove $[a_{ij}]$ è la matrice di $T$.
:::

::: solution exr:tp-kronecker-eigen-proof
Per il @thm:inv-triangularization esistono matrici invertibili $P$ e $Q$ tali che $A = P R P^{-1}$ e $B = Q R' Q^{-1}$, dove $R$ e $R'$ sono triangolari superiori con diagonali $\lambda_1, \dots, \lambda_n$ e $\mu_1, \dots, \mu_m$. Per le regole 1 e 3 della @prop:tp-kronecker-rules,
$$ A \otimes B = (P \otimes Q)(R \otimes R')(P \otimes Q)^{-1}. $$
La matrice $R \otimes R'$ ha blocchi $r_{ij} R'$, che sono nulli sotto la diagonale dei blocchi, e i suoi blocchi diagonali $\lambda_i R'$ sono triangolari superiori. Quindi $R \otimes R'$ è triangolare superiore, con elementi diagonali $\lambda_i \mu_k$. Matrici simili hanno lo stesso polinomio caratteristico, e gli autovalori di una matrice triangolare sono i suoi elementi diagonali. Per la somma, la stessa similitudine trasforma $A \otimes I_m + I_n \otimes B$ in $R \otimes I_m + I_n \otimes R'$, che è triangolare superiore con elementi diagonali $\lambda_i + \mu_k$.
:::

::: solution exr:tp-trace-cyclic
1. Per $x \in V$, $ST(x) = S(\alpha(x) w) = \alpha(x)\gamma(w) v$, quindi $ST = \Phi(\gamma(w)\, \alpha \otimes v)$ e $\operatorname{tr}(ST) = \gamma(w)\alpha(v)$ per la @prop:tp-trace-contraction. Per $y \in W$, $TS(y) = T(\gamma(y) v) = \gamma(y)\alpha(v) w$, quindi $TS = \Phi(\alpha(v)\, \gamma \otimes w)$ e $\operatorname{tr}(TS) = \alpha(v)\gamma(w)$. I due numeri sono uguali.
2. L'applicazione $(S, T) \mapsto \operatorname{tr}(ST) - \operatorname{tr}(TS)$ è bilineare. Per il @thm:tp-hom e la @prop:tp-sum-of-pure ogni $S$ e ogni $T$ è una somma di applicazioni della forma della parte 1, e per la parte 1 l'applicazione è nulla su tali coppie. Quindi è nulla.
3. La parte 2 con $S = AB$ e $T = C$ dà $\operatorname{tr}(ABC) = \operatorname{tr}(CAB)$. Per $A = E_{11}$, $B = E_{12}$ e $C = E_{21}$, $ABC = E_{12}E_{21} = E_{11}$ ha traccia 1, ma $BAC = 0$ poiché $E_{12}E_{11} = 0$.
:::

::: solution exr:tp-sym-alt
1. Poiché $\sigma^2$ è l'identità, $\sigma(t + \sigma t) = t + \sigma t$ e $\sigma(t - \sigma t) = -(t - \sigma t)$. Quindi $t = \frac12(t + \sigma t) + \frac12(t - \sigma t)$ è una somma di un elemento di $\mathrm{Sym}$ e un elemento di $\mathrm{Alt}$. Se $t$ appartiene a entrambi, allora $t = \sigma t = -t$, quindi $2t = 0$ e $t = 0$. Entrambi gli insiemi sono sottospazi, come nuclei di $\sigma - \mathrm{id}$ e $\sigma + \mathrm{id}$.
2. Per $t = \sum t_{ij}\, e_i \otimes e_j$, si ha $\sigma t = \sum t_{ij}\, e_j \otimes e_i$, quindi $\sigma t = t$ esattamente quando $t_{ij} = t_{ji}$ per ogni $i, j$. Un tensore $t$ di questo tipo è $\sum_{i < j} t_{ij}(e_i \otimes e_j + e_j \otimes e_i) + \sum_i \frac{t_{ii}}{2}(2\, e_i \otimes e_i)$, e i tensori elencati sono linearmente indipendenti perché usano insiemi disgiunti di tensori di base. Quindi $\dim \mathrm{Sym} = n(n+1)/2$. Allo stesso modo $\sigma t = -t$ significa $t_{ij} = -t_{ji}$, quindi $t_{ii} = 0$ e $t = \sum_{i < j} t_{ij}(e_i \otimes e_j - e_j \otimes e_i)$, e $\dim \mathrm{Alt} = n(n-1)/2$. La somma è $n^2$, come richiede la parte 1.
3. Le matrici simmetriche e le matrici antisimmetriche ($C^{\mathsf T} = -C$).
4. Su $\mathbb{F}_2$ si ha $-1 = 1$, quindi $\sigma(e_1 \otimes e_1) = e_1 \otimes e_1 = -e_1 \otimes e_1$. La dimostrazione della parte 1 divide per 2, e su $\mathbb{F}_2$ ciò non è possibile.
:::

::: solution exr:tp-strassen-speed
I numeri dipendono dal computer. Sul server della @fig:tp-strassen-speed, con soglia 64, il punto di sorpasso si colloca tra 1024 e 1536. Una soglia più piccola rende il prodotto di Strassen più lento, perché una parte maggiore del lavoro viene dedicata a somme di blocchi piccoli. Una soglia più grande sposta leggermente verso il basso il sorpasso, purché i blocchi alla soglia entrino ancora nella cache. Le somme in matrici già allocate eliminano la maggior parte dell'allocazione e il guadagno di velocità a $n = 2048$ si avvicina al fattore $(8/7)^5 \approx 1.95$ che deriva dal conteggio delle moltiplicazioni. Un report accurato indica il processore, la versione di Go, il numero di esecuzioni e come sono stati misurati i tempi (il test prende il migliore di tre).
:::

::: solution exr:tp-lean-finrank
1. Con `open scoped TensorProduct`:
```lean
example : Module.finrank ℚ ((Fin 2 → ℚ) ⊗[ℚ] (Fin 3 → ℚ)) = 6 := by
  rw [Module.finrank_tensorProduct, Module.finrank_fin_fun, Module.finrank_fin_fun]
```
Dopo la prima riscrittura l'obiettivo è `finrank ℚ (Fin 2 → ℚ) * finrank ℚ (Fin 3 → ℚ) = 6`, e le altre due riscritture lo trasformano in `2 * 3 = 6`, che `rw` chiude per calcolo.
2. Verifica la formula di dimensione @eq:tp-dimension in un caso. Non nomina la base $e_i \otimes f_j$; quella è `Module.Basis.tensorProduct` in Mathlib.
:::

::: hint exr:tp-lean-trace
Il determinante è definito solo su un anello commutativo, poiché un prodotto di elementi lungo una permutazione altrimenti dipende dall'ordine dei fattori; la traccia è una somma e non richiede la commutatività. Per la parte 2, svolgi `Matrix.trace` e `Matrix.diag`, riscrivi gli elementi con `Matrix.kronecker_apply`, spezza la somma sulle coppie con `Fintype.sum_prod_type` e trasforma il prodotto di due somme in una somma doppia con `Finset.sum_mul_sum`. Un solo `simp only` con questi lemmi chiude la dimostrazione.
:::

::: hint exr:tp-rank-r-vs-c
La parte 2 dà $\det(sS_1 + uS_2) = -s^2 - u^2$, che non è nullo per $(s, u) \ne (0, 0)$ reali. Nella parte 3, $S_1$ e $S_2$ sono combinazioni di $M_1$ e $M_2$ con le coordinate di $a_1$ e $a_2$ come coefficienti. Scegli $(s, u)$ con $s a_{11} + u a_{12} = 0$, un'equazione in due incognite. Nella parte 4, sviluppa $z^{\otimes 3}$: la parte reale raccoglie i termini con un numero pari di fattori $i e_2$.
:::

::: hint exr:tp-c-tensor-c
L'applicazione $(z, w) \mapsto (zw, z\bar w)$ è bilineare reale. Sulla base, $\psi(1 \otimes 1) = (1, 1)$, $\psi(1 \otimes i) = (i, -i)$, $\psi(i \otimes 1) = (i, i)$ e $\psi(i \otimes i) = (-1, 1)$; questi quattro vettori sono indipendenti su $\mathbb{R}$ in $\mathbb{C}^2$, che ha dimensione reale 4. Per la parte 3, prova $\frac12(1 \otimes 1 \mp i \otimes i)$. Per la parte 4, $J_{\mathbb{C}} = \mathrm{id} \otimes J$ manda $z \otimes w$ in $z \otimes iw$, e gli autovalori sono $i$ e $-i$.
:::

::: hint exr:tp-winograd
Fonte: S. Winograd, On multiplication of 2 × 2 matrices [@winograd1971]. J. Landsberg fornisce un'esposizione moderna di questo risultato e dei limiti inferiori per matrici di dimensione maggiore [@landsberg2012, Capitolo 11].
:::

::: hint exr:tp-alphatensor
Fonte: A. Fawzi e altri, Discovering faster matrix multiplication algorithms with reinforcement learning [@fawzi2022]. Le decomposizioni si trovano nel repository indicato nell'articolo. Indicizza le righe di $U$, $V$, $W$ con coppie nello stesso ordine dell'articolo e ricorda che l'articolo potrebbe elencare il fattore $W$ per la trasposta di $C$.
:::
