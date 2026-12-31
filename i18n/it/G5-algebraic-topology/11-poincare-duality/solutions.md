---
title: Soluzioni
source: content/G5-algebraic-topology/11-poincare-duality/solutions.md
source_hash: "dca1a1f4"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:pdual-examples
1. Le celle duali sono $4$ vertici nei centri dei triangoli, $6$ lati, uno per ogni lato, e $4$ celle di dimensione $2$. Ogni vertice sta su $3$ lati, quindi la sua cella duale è un triangolo. Formano di nuovo la superficie di un tetraedro: il tetraedro è duale a se stesso.
2. La sua cella duale è un pentagono, e $5$ triangoli incontrano il vertice, uno a ogni angolo del pentagono.
3. Con coefficienti in $\mathbb{Z}/2$ i segni non contano. Il cobordo di $s^*$ è la somma dei simplessi che contengono $s$ come faccia. Il bordo della cella duale di $s$ è la somma delle celle duali degli stessi simplessi.
:::

::: answer chk:pdual-orientation
1. Sia $a < x < b$. L'applicazione di bordo manda $H_1(\mathbb{R} \mid x)$ sul nucleo dell'aumentazione di $H_0(\mathbb{R} \setminus x) \cong \mathbb{Z}^2$, generato da $[b] - [a]$. I due orientamenti locali sono $\pm ([b] - [a])$: «a destra» e «a sinistra».
2. Una varietà connessa il cui gruppo fondamentale ha ordine dispari non ha sottogruppo di indice $2$, quindi si applica la parte 4 della @prop:pdual-orientation-cover.
3. Ogni circonferenza ha due orientamenti, e si possono scegliere indipendentemente. Quindi $M$ ha $4$ orientamenti, e $\hat{M}$ ha $4$ componenti, due sopra ogni circonferenza.
:::

::: answer chk:pdual-fundamental-class
1. Un orientamento di $M$ si restringe a un sottoinsieme aperto $U$, poiché le palle in $U$ sono palle in $M$ e l'escissione identifica i gruppi locali. Se una varietà chiusa connessa fosse orientabile, la parte 1 del @thm:pdual-top-homology darebbe $H_n(M) \cong \mathbb{Z}$.
2. $[S^2] = \pm ([1, 2, 3] - [0, 2, 3] + [0, 1, 3] - [0, 1, 2])$, il bordo del simplesso pieno $[0, 1, 2, 3]$.
3. Sì. Per la @prop:cell-rpn, $H_3(\mathbb{R}P^3) \cong \mathbb{Z}$, poiché $3$ è dispari. Per la parte 2 del @thm:pdual-top-homology una varietà $3$-dimensionale chiusa, connessa e non orientabile ha $H_3 = 0$.
:::

::: answer chk:pdual-cap
1. $\varphi \frown \sigma = \varphi([v_0, v_1, v_2]) \, [v_2, v_3]$.
2. Qui $p = 0$ e $\varphi \frown \sigma = \varphi(v_0) [v_0, v_1]$, quindi $\partial (\varphi \frown \sigma) = \varphi(v_0) (v_1 - v_0)$. Dall'altra parte, $\varphi \frown \partial \sigma = \varphi(v_1) v_1 - \varphi(v_0) v_0$ e $\delta \varphi \frown \sigma = (\varphi(v_1) - \varphi(v_0)) v_1$. La loro differenza è $\varphi(v_0) (v_1 - v_0)$.
3. Per la parte 3, $(\alpha \smile \beta) \frown [T] = \beta \frown (\alpha \frown [T]) = \beta \frown [b]$. Questa è una classe in $H_0(T)$ e la sua aumentazione è $\beta(b) = 1$ per l'@eq:pdual-cap-top, quindi è $[\mathrm{pt}]$. Per l'@eq:cup-torus, $\alpha \smile \beta = \gamma$, e $\gamma \frown [T] = [\mathrm{pt}]$ per il calcolo della Sezione 11.4.
:::

::: answer chk:pdual-duality
1. Per l'@eq:pdual-hc-rn, $H^1_c(\mathbb{R}) \cong \mathbb{Z}$ e gli altri gruppi sono $0$. La dualità dice che $H^0_c(\mathbb{R}) \cong H_1(\mathbb{R}) = 0$ e $H^1_c(\mathbb{R}) \cong H_0(\mathbb{R}) \cong \mathbb{Z}$.
2. $H^2(M) \cong H_1(M) \cong \mathbb{Z}$ per il @thm:pdual-closed. Inoltre $H_2(M) \cong H^1(M) \cong \operatorname{Hom}(H_1(M), \mathbb{Z}) \cong \mathbb{Z}$ per l'@eq:coh-uct-z, poiché $H_0(M)$ è libero.
3. $\mathbb{R}^n$ non è compatto, quindi $H^n_c$ è un limite sugli insiemi compatti e non è $H^n$ dell'intero spazio. Infatti $H^n(\mathbb{R}^n) = 0$, poiché $\mathbb{R}^n$ è contraibile, mentre $H^n_c(\mathbb{R}^n) \cong \mathbb{Z}$.
:::

::: answer chk:pdual-consequences
1. $b_0 = b_4 = 1$, $b_1 = b_3 = 1$ e $b_2 = 3$, quindi $\chi(M) = 1 - 1 + 3 - 1 + 1 = 3$.
2. La matrice ha i blocchi $\left( \begin{smallmatrix} 0 & 1 \\ -1 & 0 \end{smallmatrix} \right)$ due volte sulla diagonale e zeri altrove. Il suo determinante è $1 \cdot 1 = 1$.
3. L'accoppiamento $H^2(\mathbb{C}P^2) \times H^2(\mathbb{C}P^2) \to \mathbb{Z}$. La sua matrice è $(\langle x \smile x, [\mathbb{C}P^2] \rangle)$ e ha determinante $\pm 1$.
:::

## Esercizi

::: solution exr:pdual-torus-form
$Q_T(2 \alpha + \beta, \alpha + \beta) = 2 Q_T(\alpha, \beta) + Q_T(\beta, \alpha) = 2 - 1 = 1$, poiché $Q_T(\alpha, \alpha) = Q_T(\beta, \beta) = 0$. $Q_T(\alpha + \beta, \alpha + \beta) = 0$, poiché la forma è alternata. Nella base $u = \alpha + \beta$, $v = \beta$, ottieni $Q_T(u, v) = Q_T(\alpha, \beta) = 1$ e $Q_T(v, u) = -1$. Quindi la matrice è di nuovo $\left( \begin{smallmatrix} 0 & 1 \\ -1 & 0 \end{smallmatrix} \right)$, con determinante $1$.
:::

::: solution exr:pdual-three-manifold
$H_0 = \mathbb{Z}$, $H_3 = \mathbb{Z}$, $H_1 = \mathbb{Z}^2$ e $H_2 \cong H^1 \cong \operatorname{Hom}(H_1, \mathbb{Z}) \cong \mathbb{Z}^2$. Per l'@eq:coh-uct-z, $H^0 = \mathbb{Z}$, $H^1 = \mathbb{Z}^2$, $H^2 = \mathbb{Z}^2$ e $H^3 = \mathbb{Z}$.

Con $H_1 = \mathbb{Z}^2 \oplus \mathbb{Z}/3$, resta $H_2 \cong H^1 \cong \mathbb{Z}^2$, libero. Allora $H^2 \cong \mathbb{Z}^2 \oplus \mathbb{Z}/3$, dove la torsione sale da $H_1$, e $H^3 \cong \mathbb{Z}$. Questo è coerente con $H^2 \cong H_1$ del @thm:pdual-closed.
:::

::: solution exr:pdual-cpn-betti
$\mathbb{C}P^2$ ha $1, 0, 1, 0, 1$ e $\mathbb{C}P^3$ ha $1, 0, 1, 0, 1, 0, 1$. Tutti e due si leggono allo stesso modo nei due versi. $\mathbb{C}P^n$ ha $n + 1$ celle, tutte di dimensione pari, quindi $\chi(\mathbb{C}P^n) = n + 1$.
:::

::: solution exr:pdual-lean-det
La formula $\det \left( \begin{smallmatrix} a & b \\ c & d \end{smallmatrix} \right) = a d - b c$ dà $0 \cdot 0 - 1 \cdot (-1) = 1$.

```lean
import Mathlib.LinearAlgebra.Matrix.Determinant.Basic
import Mathlib.Tactic

example : Matrix.det !![(0 : ℤ), 1; -1, 0] = 1 := by
  rw [Matrix.det_fin_two_of]
  norm_num
```
:::

::: solution exr:pdual-rp2
Per la @prop:coh-rpn, $H^\bullet(\mathbb{R}P^2) = \mathbb{Z}, 0, \mathbb{Z}/2$. Quindi $H^0 = \mathbb{Z}$ ma $H_2 = 0$, e $H^2 = \mathbb{Z}/2$ ma $H_0 = \mathbb{Z}$. Con coefficienti in $\mathbb{Z}/2$, il @thm:coh-uct-homology dà $H_k(\mathbb{R}P^2; \mathbb{Z}/2) \cong \mathbb{Z}/2$ per $k = 0, 1, 2$: in grado $2$ da $\operatorname{Tor}(\mathbb{Z}/2, \mathbb{Z}/2)$, in grado $1$ da $\mathbb{Z}/2 \otimes \mathbb{Z}/2$. La @prop:coh-rpn dà $\mathbb{Z}/2$ in ogni grado per la coomologia. Quindi i gruppi del @thm:pdual-closed coincidono in ogni grado, e l'applicazione è $a \mapsto a \frown [\mathbb{R}P^2]$ con la classe fondamentale su $\mathbb{Z}/2$.
:::

::: solution exr:pdual-odd-euler
$\chi(\mathbb{R}P^3) = 1 - 0 + 0 - 1 = 0$, $\chi(L(m, r)) = 1 - 0 + 0 - 1 = 0$ e $\chi(T^3) = 1 - 3 + 3 - 1 = 0$. In dimensione $4$, $\chi(\mathbb{C}P^2) = 3$ e $\chi(S^4) = 2$, mentre $S^1 \times S^3$ ha celle nelle dimensioni $0, 1, 3, 4$ e $\chi = 1 - 1 - 1 + 1 = 0$. Per $n = 4$, $(-1)^{4-k} = (-1)^k$, quindi i termini di $k$ e $4 - k$ sono uguali e si sommano invece di cancellarsi.
:::

::: solution exr:pdual-cp2-ring
$\mathbb{C}P^2$ è una varietà chiusa orientabile di dimensione $4$ con $H^2 = \mathbb{Z} x$ e $H^4 \cong \mathbb{Z}$, come nella dimostrazione della @prop:pdual-cpn. L'accoppiamento $H^2 \times H^2 \to \mathbb{Z}$ ha matrice $1 \times 1$ data da $(\langle x \smile x, [\mathbb{C}P^2] \rangle)$, di determinante $\pm 1$ per il @thm:pdual-pairing. Quindi $x^2$ vale $\pm 1$ sul generatore $[\mathbb{C}P^2]$ di $H_4$, e $x^2$ genera $H^4$.

Poiché $f^*$ conserva i prodotti cup, $f^*(x^2) = (d x)^2 = d^2 x^2$. Sia $f_* [\mathbb{C}P^2] = e [\mathbb{C}P^2]$. Per naturalità,
$$ e \langle x^2, [\mathbb{C}P^2] \rangle = \langle x^2, f_* [\mathbb{C}P^2] \rangle = \langle f^* x^2, [\mathbb{C}P^2] \rangle = d^2 \langle x^2, [\mathbb{C}P^2] \rangle , $$
e $\langle x^2, [\mathbb{C}P^2] \rangle = \pm 1$, quindi $e = d^2 \ge 0$.
:::

::: solution exr:pdual-z2-class
Ogni lato di una superficie triangolata sta esattamente in due triangoli. Quindi il bordo della somma di tutti i $10$ triangoli è il doppio della somma dei lati, cioè $0$ modulo $2$. Non ci sono simplessi di dimensione $3$, quindi i $2$-cicli interi sono $H_2(\mathbb{R}P^2) = 0$ per il @thm:shom-simplicial-singular. Una somma dei triangoli con segni $\pm 1$ non è $0$, quindi non è un ciclo. La somma è un elemento non nullo di $H_2(\mathbb{R}P^2; \mathbb{Z}/2) \cong \mathbb{Z}/2$ e per la parte 2 del @thm:pdual-fundamental-class questa è $[\mathbb{R}P^2]$.

Per la bottiglia di Klein, l'@eq:coh-klein-boundary dà $\partial (\sigma + \tau) = 2 b \equiv 0$ modulo $2$. Su $\mathbb{Z}$, $\partial (x \sigma + y \tau) = (y - x) a + (x + y) b + (x - y) c$ è $0$ solo per $x = y = 0$.
:::

::: solution exr:pdual-noncompact
Se $M$ è orientabile su $R$, allora $H_n(M; R) \cong H^0_c(M; R)$. Per un compatto $K \subseteq M$, una classe di $H^0(M \mid K; R)$ è una funzione localmente costante su $M$, quindi una costante, che si annulla su $M \setminus K \ne \emptyset$. Quindi $H^0(M \mid K; R) = 0$ e $H_n(M; R) = 0$.

In generale, sia $z$ un ciclo che rappresenta $\alpha \in H_n(M; R)$. La sua immagine è compatta, quindi è contenuta in un insieme aperto $U$ con chiusura compatta. Sia $V = M \setminus \bar{U}$. Per $x \in V$ la catena $z$ sta in $M \setminus x$, quindi $\alpha_x = 0$. I punti in cui la famiglia coerente $x \mapsto \alpha_x$ si annulla formano un insieme aperto e chiuso, quindi si annulla su tutto $M$, che è connesso. Per la parte 2 del @lem:pdual-compact, l'immagine di $\alpha$ in $H_n(M \mid \bar{U}; R) = H_n(M, V; R)$ è $0$. Nella successione della terna $(M, U \cup V, V)$,
$$ H_{n+1}(M, U \cup V; R) \to H_n(U \cup V, V; R) \to H_n(M, V; R) , $$
il primo gruppo è $H_{n+1}(M \mid \bar{U} \setminus U; R) = 0$ per la parte 1 del @lem:pdual-compact. Quindi $z$ è $0$ in $H_n(U \cup V, V; R) \cong H_n(U; R)$, e $z$ è bordo in $U$, quindi anche in $M$.

Per dualità, $H^k_c(S^1 \times \mathbb{R}) \cong H_{2-k}(S^1)$, che vale $0$, $\mathbb{Z}$, $\mathbb{Z}$ per $k = 0, 1, 2$. $M_g \setminus \{ x \}$ si retrae per deformazione su un wedge di $2 g$ circonferenze, quindi $H^k_c$ vale $0$, $\mathbb{Z}^{2g}$, $\mathbb{Z}$. Il nastro di Möbius aperto ha lo stesso tipo omotopico di una circonferenza e con $\mathbb{Z}/2$ ottieni $H^k_c$ uguale a $0$, $\mathbb{Z}/2$, $\mathbb{Z}/2$.
:::

::: solution exr:pdual-pairing-compute
Il programma di `examples/G5/duality` dà le celle duali $14, 21, 7$ per il toro, $26, 39, 11$ per il genere $2$ e $38, 57, 15$ per il genere $3$, i numeri di triangoli, lati e vertici. Le matrici di accoppiamento hanno dimensioni $2$, $4$ e $6$, sono antisimmetriche e hanno determinante $1$. Per il toro la matrice è $\left( \begin{smallmatrix} 0 & -1 \\ 1 & 0 \end{smallmatrix} \right)$. Per $\mathbb{R}P^2$ l'accoppiamento intero non funziona, poiché non puoi orientare i triangoli in modo coerente, e l'accoppiamento modulo $2$ è $(1)$. I test `TestDualTorus`, `TestDualGenusTwoAndRP2` e `TestPairing` verificano questi valori.
:::

::: solution exr:pdual-top-homology-proof
Per il @thm:coh-uct-homology, $H_k(M \mid x; \mathbb{Z}/2) \cong H_k(M \mid x) \otimes \mathbb{Z}/2 \oplus \operatorname{Tor}(H_{k-1}(M \mid x), \mathbb{Z}/2)$. I gruppi interi sono $\mathbb{Z}$ in grado $n$ e $0$ negli altri gradi, quindi ottieni $\mathbb{Z}/2$ in grado $n$ e $0$ negli altri gradi. Il gruppo $\mathbb{Z}/2$ ha un generatore, quindi esiste esattamente una scelta di $\mu_x$ in ogni punto. Per una palla $B$ la classe non nulla di $H_n(M \mid B; \mathbb{Z}/2) \cong \mathbb{Z}/2$ si restringe alla classe non niente in ogni punto di $B$ per il @lem:pdual-convex. Quindi queste scelte sono localmente coerenti e formano l'unico $\mathbb{Z}/2$-orientamento.

Ora prendi $A = M$ nel @lem:pdual-compact con $R = \mathbb{Z}/2$. La parte 1 dà $H_k(M; \mathbb{Z}/2) = 0$ per $k > n$. La parte 3, applicata all'orientamento, dà una classe con valore non nullo in ogni punto, quindi $H_n(M; \mathbb{Z}/2) \ne 0$. Per la parte 2, una classe è determinata dalla sua famiglia coerente. Per $M$ connessa due famiglie coerenti coincidono su un insieme aperto e chiuso, quindi una famiglia è determinata dal suo valore in un punto. Quel valore sta in $\mathbb{Z}/2$, quindi $H_n(M; \mathbb{Z}/2) \cong \mathbb{Z}/2$. Su $\mathbb{Z}$ l'orientamento entra in gioco nella parte 3: una famiglia i cui valori sono generatori esiste solo se $M$ è orientabile. Con $\mathbb{Z}/2$ questo passaggio è gratuito.
:::

::: solution exr:pdual-cap-cup-proof
Sia $\varphi$ di grado $p$ e scrivi $\sigma \vert [v_i, \ldots, v_j]$ per una faccia di $\sigma \colon \Delta^n \to X$. Allora
$$ f_\# (f^\# \varphi \frown \sigma) = \varphi(f \sigma \vert [v_0, \ldots, v_p]) \, f \sigma \vert [v_p, \ldots, v_n] = \varphi \frown f_\# \sigma . $$
Se $\psi$ ha grado $n - p$, allora $\psi(\varphi \frown \sigma) = \varphi(\sigma \vert [v_0, \ldots, v_p]) \, \psi(\sigma \vert [v_p, \ldots, v_n])$, che è $(\varphi \smile \psi)(\sigma)$ per l'@eq:cup-cup. Se $\psi$ ha grado $q$ con $p + q \le n$, poni $\tau = \sigma \vert [v_p, \ldots, v_n]$. Allora
$$ \psi \frown (\varphi \frown \sigma) = \varphi(\sigma \vert [v_0, \ldots, v_p]) \, \psi(\sigma \vert [v_p, \ldots, v_{p+q}]) \, \sigma \vert [v_{p+q}, \ldots, v_n] , $$
poiché i primi $q + 1$ vertici di $\tau$ sono $v_p, \ldots, v_{p+q}$. Questa è $(\varphi \smile \psi) \frown \sigma$. Tutte e tre le identità sono lineari in $\sigma$, quindi valgono per le catene. Per la @prop:pdual-cap-boundary il prodotto cap di un cociclo e di un ciclo è un ciclo, e cambia di un bordo quando uno dei due cambia di un cobordo o di un bordo. Le identità passano quindi alle classi.
:::

::: solution exr:pdual-duality-rn
L'inviluppo convesso di un insieme compatto $K \subseteq U$ è compatta e contenuta in $U$, quindi i convessi compatti $C \subseteq U$ sono cofinali. Per escissione e per il @lem:pdual-convex, $H_\bullet(U \mid C)$ è $\mathbb{Z} g_C$ in grado $n$ e $0$ altrove, e le restrizioni fra due insiemi di questo tipo sono isomorfismi, poiché tutti e due si restringono isomorficamente a un punto comune. Per il @thm:coh-uct, $H^n(U \mid C; R) \cong \operatorname{Hom}(\mathbb{Z} g_C, R) \cong R$ e gli altri gruppi sono $0$. Quindi $H^n_c(U; R) \cong R$ e $H^k_c(U; R) = 0$ per $k \ne n$. Poiché $U$ è contraibile, $H_0(U; R) \cong R$ per l'aumentazione e $H_j(U; R) = 0$ per $j > 0$.

Quindi nei gradi $k \ne n$ tutti e due i gruppi sono $0$, e nel grado $n$ basta trovare l'immagine di un generatore. Poni $\varphi(g_C) = 1$ e sia $\mu_C = u g_C$ con $u$ unità di $R$. Per l'@eq:pdual-cap-top, $\varepsilon(\varphi \frown \mu_C) = \varphi(\mu_C) = u$. Quindi $D_U$ manda il generatore in $u$ volte il generatore, ed è un isomorfismo. L'orientamento opposto sostituisce $u$ con $-u$.
:::

::: solution exr:pdual-cp2-sum
Sia $M' = M \setminus B$ e $N' = N \setminus B'$, per palle aperte piccole, in modo che $M \# N = M' \cup N'$ dove $M' \cap N'$ è un collare $S^3 \times (-1, 1)$ della sfera di incollaggio $S$. Mayer-Vietoris, con $H^1(S^3) = H^2(S^3) = 0$, dà $H^2(M \# N) \cong H^2(M') \oplus H^2(N')$. Lo stesso ragionamento per $M = M' \cup \bar{B}$ dà $H^2(M) \cong H^2(M')$, e analogamente per $N$. La contrazione $c \colon M \# N \to M \vee N$ di $S$ a un punto induce questi isomorfismi. Conserva i prodotti cup, e per la @prop:cup-wedge i prodotti di classi che vengono da $M$ e da $N$ si annullano. La composizione di $c$ con la contrazione $M \vee N \to M$ è un omeomorfismo vicino a ogni punto interno di $M'$, quindi manda $[M \# N]$ in $[M]$ per il @thm:pdual-top-homology. Quindi $Q_{M \# N} = Q_M \oplus Q_N$.

Per il @thm:cup-kunneth, $H^2(S^2 \times S^2)$ ha base $a = \mathrm{pr}_1^* u$, $b = \mathrm{pr}_2^* u$, con $a^2 = b^2 = 0$ e $a b$ generatore di $H^4$. Quindi la matrice è $\left( \begin{smallmatrix} 0 & 1 \\ 1 & 0 \end{smallmatrix} \right)$, di segnatura $0$. La forma di $\mathbb{C}P^2 \# \mathbb{C}P^2$ è $\left( \begin{smallmatrix} 1 & 0 \\ 0 & 1 \end{smallmatrix} \right)$, di segnatura $2$. Un'equivalenza omotopica $h$ manda $[X]$ in $\pm [Y]$ e dà $Q_Y(a, b) = \pm Q_X(h^* a, h^* b)$ per la @prop:pdual-cap-cup. Quindi conserva il valore assoluto della segnatura, e i due spazi sono diversi.

$\mathbb{C}P^2 \# \overline{\mathbb{C}P^2}$ ha la forma $\left( \begin{smallmatrix} 1 & 0 \\ 0 & -1 \end{smallmatrix} \right)$, di segnatura $0$. Ha un vettore con $Q(v, v) = 1$, che è dispari. Su $S^2 \times S^2$, $Q(x a + y b, x a + y b) = 2 x y$ è sempre pari. Un cambio di segno non modifica la parità, quindi questi due spazi sono diversi anche tra loro.
:::

::: solution exr:pdual-degree-one
Per naturalità (@prop:pdual-cap-cup), $f_*(f^* a \frown [M]) = a \frown f_* [M] = a \frown [N]$. Per il @thm:pdual-closed, ogni $y \in H_k(N)$ è della forma $a \frown [N]$ per un $a \in H^{n-k}(N)$, quindi $y = f_*(f^* a \frown [M])$ e $f_*$ è suriettiva. Se $f^* a = 0$, allora $a \frown [N] = 0$, quindi $a = 0$ e $f^*$ è iniettiva. Un'applicazione $S^2 \to T$ con $f_* [S^2] = [T]$ darebbe un'applicazione suriettiva $H_1(S^2) = 0 \to H_1(T) \cong \mathbb{Z}^2$, e questo è impossibile.
:::

::: solution exr:pdual-hc-mv
Sia $M = S^1 \times \mathbb{R}$ e $C_r = S^1 \times [-r, r]$. Ogni insieme compatto è contenuto in un $C_r$. Lo spazio $M$ ha lo stesso tipo omotopico di $S^1$, e $M \setminus C_r$ è dato da due copie di $S^1$, a meno di omotopia. Nella successione di coomologia della coppia $(M, M \setminus C_r)$ le restrizioni $H^j(M) \cong \mathbb{Z} \to H^j(M \setminus C_r) \cong \mathbb{Z}^2$ per $j = 0, 1$ sono le applicazioni diagonali, che sono iniettive. Quindi $H^0(M \mid C_r) = 0$, e $H^1(M \mid C_r)$ e $H^2(M \mid C_r)$ sono i conuclei $\mathbb{Z}^2 / \Delta \cong \mathbb{Z}$. Le restrizioni per $r < s$ sono isomorfismi, quindi $H^\bullet_c(M) = 0, \mathbb{Z}, \mathbb{Z}$, come prevede la dualità nell'@exr:pdual-noncompact.

Lo spazio $M$ ha lo stesso tipo omotopico di $S^1$, ma $H^2_c(S^1) = H^2(S^1) = 0$. Quindi $H^\bullet_c$ non è un invariante omotopico. Sia $f \colon M \to N$ propria. Per $K \subseteq N$ compatto, $f$ manda $(M, M \setminus f^{-1}(K))$ in $(N, N \setminus K)$ e induce $H^k(N \mid K) \to H^k(M \mid f^{-1}(K)) \to H^k_c(M)$. Queste applicazioni commutano con le restrizioni per $K \subseteq L$. Quindi definiscono un'applicazione sulla somma che annulla le relazioni, e così un'applicazione $H^k_c(N) \to H^k_c(M)$.
:::

::: solution exr:pdual-poincare1899b
Per un $k$-simplesso $s$, la cella duale $s^\vee$ ha dimensione $n - k$ e il suo bordo è l'unione delle celle $t^\vee$ relative ai $(k+1)$-simplessi $t$ che contengono $s$. Orienta $s^\vee$ in modo che $s$ e $s^\vee$ diano insieme l'orientamento di $M$ nel centro di $s$. Allora il bordo cellulare è $\partial s^\vee = \epsilon_k \sum_t [t : s] \, t^\vee$, dove $[t : s]$ è il numero di incidenza di $\delta s^* = \sum_t [t : s] \, t^*$ ed $\epsilon_k = \pm 1$ dipende solo da $k$, come mostra l'@eq:pdual-dual-matrices per $n = 2$. Quindi $s^* \mapsto s^\vee$, con i segni fissati in ogni grado, è un isomorfismo dal complesso delle cocatene di $\mathcal{K}$ al complesso delle catene cellulari delle celle duali, che manda $k$ in $n - k$. Per il @thm:cell-cellular-singular e il @thm:shom-simplicial-singular con il @cor:coh-quasi-iso, questo dà $H_{n-k}(M) \cong H^k(M)$. Allora l'@eq:coh-uct-z dà la simmetria dei numeri di Betti e della torsione, come nel @cor:pdual-betti-symmetry. Per $\mathbb{R}P^2$ non puoi orientare i simplessi in modo coerente, quindi non puoi scegliere i segni $\epsilon_k [t : s]$, e l'isomorfismo esiste solo modulo $2$, come dice la parte 2 della @prop:pdual-dual-surface.
:::

::: solution exr:pdual-lefschetz1926
La curva $c_1$ è $t \mapsto t (p, q)$ per $t \in [0, 1)$, e $c_2$ è $u \mapsto u (r, s)$. Si incontrano dove $t (p, q) - u (r, s) \in \mathbb{Z}^2$, cioè dove $A (t, u) \in \mathbb{Z}^2$ per la matrice $A$ con le colonne $(p, q)$ e $(- r, - s)$. L'insieme $A^{-1} \mathbb{Z}^2$ è un reticolo che contiene $\mathbb{Z}^2$ con indice $|\det A| = |p s - q r|$. I suoi punti in $[0, 1)^2$ rappresentano le classi laterali, quindi ci sono $|p s - q r|$ intersezioni. In ogni intersezione i vettori tangenti sono $(p, q)$ e $(r, s)$, quindi tutte le intersezioni hanno segno $p s - q r$.

In omologia $[c_1] = p [a] + q [b]$ e $[c_2] = r [a] + s [b]$. Poiché $\alpha \frown [T] = [b]$ e $\beta \frown [T] = - [a]$, le classi sono $a_1 = q \alpha - p \beta$ e $a_2 = s \alpha - r \beta$. Per la parte 2 della @prop:pdual-cap-cup,
$$ Q_T(a_1, a_2) = \langle a_2, a_1 \frown [T] \rangle = (s \alpha - r \beta)(p a + q b) = p s - q r . $$
Quindi la forma coincide con il conteggio dei punti di intersezione con i segni.
:::
