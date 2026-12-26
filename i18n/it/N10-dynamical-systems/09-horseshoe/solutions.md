---
title: Soluzioni
source: content/N10-dynamical-systems/09-horseshoe/solutions.md
source_hash: "8251d266"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:hors-horseshoe
1. $(\frac14, \frac12) \in V_0$, quindi $f(\frac14, \frac12) = (\frac34, \frac16)$. $(\frac56, \frac13) \in V_1$, quindi $f(\frac56, \frac13) = (3 - \frac52, 1 - \frac19) = (\frac12, \frac89)$. Il punto $(\frac14, \frac12)$ non ha controimmagine in $S$, poiché $\frac12$ non appartiene né a $[0, \frac13]$ né a $[\frac23, 1]$.
2. $T(\frac14) = \frac34$ e $T(\frac34) = \frac34$, quindi l'orbita di $\frac14$ resta in $[0, \frac13] \cup [\frac23, 1]$ e $\frac14 \in C$. Quindi $(\frac14, \frac14) \in \Lambda$, mentre $(\frac14, \frac12)$ e $(\frac12, \frac14)$ non appartengono a $\Lambda$, perché $\frac12 \notin C$.
3. Le condizioni sono $x \in C_2$ e $y \in C_1$, quindi l'area è $\frac49 \cdot \frac23 = \frac{8}{27}$.
:::

::: answer chk:hors-coding
1. Il punto fisso $(\frac34, \frac34)$ appartiene a $V_1$ a ogni istante, quindi il suo codice è $\ldots 111 \ldots$. Il punto $(\frac{3}{10}, \frac{9}{10})$ appartiene a $V_0$ e la sua immagine $(\frac{9}{10}, \frac{3}{10})$ appartiene a $V_1$, quindi il suo codice è $\ldots 0101 \ldots$ con $s_0 = 0$ e $s_1 = 1$.
2. Il codice ripete $001$, quindi $s_0 s_1 = 00$ e $s_{-2} s_{-1} = s_1 s_2 = 01$. Il quadrato sta nella colonna sinistra e nella riga in alto, e infatti $\frac{3}{28} < \frac19$ e $\frac{27}{28} > \frac89$.
3. $\Lambda$ è omeomorfo a $\Sigma_2^{\mathbb{Z}}$, che è non numerabile, mentre i punti periodici sono numerabili: ce ne sono $2^n$ di periodo $n$ per ogni $n$.
:::

::: answer chk:hors-hyperbolic-sets
1. In $(0, 0)$ la derivata è la matrice diagonale con elementi $3$ e $\frac13$. Prendi $E^s$ l'asse $y$ e $E^u$ l'asse $x$, $C = 1$ e $\lambda = \frac13$.
2. No. La derivata è la matrice diagonale con elementi $2$ e $1$ in ogni punto. Il vettore $e_2 = (0, 1)$ è fisso per ogni $Df^n$, quindi per $e_2$ le condizioni 2 e 3 non valgono. Per la parte 1 del @thm:hors-hyperbolic $e_2$ starebbe in $E^s_p$ e in $E^u_p$, quindi nessuna decomposizione è possibile.
3. $A(2, 1) = (5, 3)$ e $A(1, 1) = (3, 2)$. Un'applicazione lineare manda il cono generato da due vettori sul cono generato dalle loro immagini.
:::

::: answer chk:hors-properties
1. $[p, q] = (x_p, y_q) = (0, \frac{2}{27})$ e $[q, p] = (\frac{1}{27}, 0)$. I numeri $\frac{1}{27} = 0.001$ e $\frac{2}{27} = 0.002$ in base $3$ usano solo le cifre $0$ e $2$, quindi appartengono a $C$, e i due punti stanno in $C \times C = \Lambda$. Inoltre $\lVert p - q \rVert = \frac{2}{27} < \frac13$.
2. I simboli $s_0, \ldots, s_5$ fissano $x$ in un intervallo di $C_6$, di lunghezza $3^{-6}$, e $s_{-1}, \ldots, s_{-5}$ fissano $y$ in un intervallo di $C_5$, di lunghezza $3^{-5}$. Quindi $\lVert p - q \rVert \le 3^{-5}$. I punti $f^6(p)$ e $f^6(q)$ stanno in strisce diverse $V_0$ e $V_1$, le cui prime coordinate differiscono di almeno $\frac13$.
3. Qualunque $c < 1$, poiché $d(s, t) \le c < 1$ dà già $d(h(s), h(t)) < 1$ con $h$ l'identità.
:::

::: answer chk:hors-henon
1. $H(1, 1) = (1 - 2 + 1, \frac12) = (0, \frac12)$ e $L(0, \frac12) = (0, 2)$. Inoltre $L(1, 1) = (2, 4)$ e $F(2, 4) = (2 - 4 + 2, 2) = (0, 2)$.
2. $\beta = 1.3$ e la soglia è $\frac14 (5 + 2\sqrt5)\, 1.69 = 4.00198$. Per $a = 6$, $R = (1.3 + \sqrt{25.69})/2 = 3.18427$ e $m = \sqrt{6 - 1.3 \cdot 3.18427} = 1.36399$.
3. Per $a = 4$, $R = 2.75297$ e $m = 0.64895 < 0.65 = \beta/2$. Quindi $\theta = \beta/(2m) > 1$ e niente assicura che $T_s$ sia una contrazione.
:::

::: answer chk:hors-smale-birkhoff
1. $D_0 = \{ \lvert x \rvert \le 0.2/27 \}$, circa $\lvert x \rvert \le 0.0074$, e $D_1 = \{ x \in [0.0889, 0.1333] \}$, con $y \in [-0.2, 1.2]$. Allora $F(D_0) = [-0.2, 0.2] \times [-0.0074, 0.0444]$ e $F(D_1) = [-0.2, 0.2] \times [0.9778, 1.1333]$.
2. $27x = x$ e $y/27 = y$ danno $(0, 0)$, il punto di sella $p$ stesso.
3. $2^{-n} \cdot 1.2 \le 0.2$ significa $2^n \ge 6$, quindi $n = 3$.
:::

::: answer chk:hors-flows
1. $2^7 - 2 = 126$ punti di periodo minimo $7$, in $18$ orbite chiuse; $2^8 - 2^4 = 240$ punti di periodo minimo $8$, in $30$ orbite chiuse.
2. Le orbite con i codici $001$ e $011$, che passano per $(\frac{3}{28}, \frac{27}{28})$ e $(\frac{3}{13}, \frac{9}{13})$.
3. Per $1$ e $-2 \pm i$, $\rho = 2 > \lambda = 1$, quindi la proposizione non vale. Per $2$ e $-1 \pm i$, $\rho = 1 < 2 = \lambda$, e la proposizione vale.
:::

## Esercizi

::: solution exr:hors-itinerary
1. $p \in V_0$, quindi $f(p) = (0.3, 0.26667)$; questo appartiene di nuovo a $V_0$, quindi $f^2(p) = (0.9, 0.08889)$; questo appartiene a $V_1$, quindi $f^3(p) = (0.3, 0.97037)$. Il punto $p$ appartiene a $H_1$, quindi $f^{-1}(p) = (1 - \frac{0.1}{3}, 3 - 2.4) = (0.96667, 0.6)$. La sua seconda coordinata $0.6$ appartiene al terzo centrale, quindi non appartiene a $H_0 \cup H_1$ e non ha controimmagine in $S$.
2. $x = 0.1 \in V_0$ e $y = 0.8 \in H_1$, quindi $p$ sta nella casella con l'etichetta $10$. I simboli sono $s_{-1} = 1$, $s_0 = 0$, $s_1 = 0$, $s_2 = 1$ e $s_3 = 0$.
3. Le prime coordinate sono $0.1, 0.3, 0.9, 0.3, 0.9, \ldots$, tutte in $[0, \frac13] \cup [\frac23, 1]$. Da $k = 1$ in poi, $f^k(p)$ e il punto $f^{k-1}(\frac{3}{10}, \frac{9}{10})$ hanno la stessa prima coordinata e appartengono alle stesse strisce, quindi la distanza tra le loro seconde coordinate si riduce del fattore $3$ a ogni passo.
:::

::: solution exr:hors-henon-inverse
1. $H(H^{-1}(x, y)) = (1 - a y^2/b^2 + x - 1 + a y^2/b^2, \ b \cdot y/b) = (x, y)$, e $H^{-1}(H(x, y)) = (bx/b, \ 1 - a x^2 + y - 1 + a b^2 x^2/b^2) = (x, y)$.
2. $L(H(x, y))$ e $F(L(x, y))$ valgono tutti e due $(a - a^2 x^2 + a y, \ a x)$. L'uguaglianza $L \circ H = F \circ L$ nel punto $H^{-1}(z)$ dà $L(z) = F(L(H^{-1}(z)))$, quindi $L \circ H^{-1} = F^{-1} \circ L$.
3. $H(0, 0) = (1, 0)$, $H^2(0, 0) = (1 - 1.4, 0.3) = (-0.4, 0.3)$ e $H^{-1}(0, 0) = (0, -1)$.
:::

::: solution exr:hors-henon-fixed
1. $y = bx$ e $x = 1 - a x^2 + bx$ danno $a x^2 + (1 - b) x - 1 = 0$. Per $a \ne 0$ ha radici reali se e solo se $(1 - b)^2 + 4a \ge 0$; per $a = 0$ c'è la radice $1/(1 - b)$ quando $b \ne 1$.
2. $x = (-0.7 \pm \sqrt{6.09})/2.8$, quindi $x = 0.63135$ oppure $x = -1.13135$, e i punti fissi sono $(0.6314, 0.1894)$, il punto $p_+$ dell'@ex:hgr-henon, e $(-1.1314, -0.3394)$.
3. $u = w$ e $u = a - u^2 + bu$ danno $u^2 + (1 - b) u - a = 0$. Per $a = 5$ e $b = 0.3$ le radici sono $u = (-0.7 \pm \sqrt{20.49})/2$, cioè $1.91329$ e $-2.61329$.
:::

::: solution exr:hors-period-two
1. La barra segna il blocco che si ripete dal punto $0$ in poi. I punti con $f^2(p) = p$ sono i punti fissi $(0, 0)$ e $(\frac34, \frac34)$, con i codici $\overline{0}$ e $\overline{1}$. Gli altri due sono $(\frac{3}{10}, \frac{9}{10})$ e $(\frac{9}{10}, \frac{3}{10})$, con i codici $\overline{01}$ e $\overline{10}$.
2. $2^4 = 16$ punti. Quelli di periodo $1$ o $2$ sono i $4$ punti della parte 1, quindi $12$ hanno periodo minimo $4$, in $3$ orbite, con i blocchi $0001$, $0011$ e $0111$.
3. $x$ risolve $T_1(T_0(T_0(T_0(x)))) = 3 - 81x = x$, quindi $x = \frac{3}{82}$, e $y$ risolve $T_0(T_0(T_0(T_1(y)))) = 81 - 81y = y$, quindi $y = \frac{81}{82}$. L'orbita è $(\frac{3}{82}, \frac{81}{82}) \mapsto (\frac{9}{82}, \frac{27}{82}) \mapsto (\frac{27}{82}, \frac{9}{82}) \mapsto (\frac{81}{82}, \frac{3}{82}) \mapsto (\frac{3}{82}, \frac{81}{82})$.
:::

::: solution exr:hors-linear-dimension
1. La prima coordinata segue $x \mapsto 4x$ su $[0, \frac14]$ e $x \mapsto 4 - 4x$ su $[\frac34, 1]$, mentre per $f^{-1}$ la seconda coordinata segue $y \mapsto 5y$ su $[0, \frac15]$ e $y \mapsto 5 - 5y$ su $[\frac45, 1]$. La dimostrazione della @prop:hors-product-cantor si adatta con $C'$ e $C''$ al posto di $C$.
2. $\log 2 / \log 4 = 0.5$ e $\log 2 / \log 5 = 0.43068$, con somma $0.93068$.
3. Le dimostrazioni del @lem:hors-tent-itinerary e del @thm:hors-horseshoe-conjugacy usano solo che ogni ramo è un'applicazione affine dal suo intervallo su $[0, 1]$ con pendenza di modulo maggiore di $1$, come nell'@exr:hors-two-branches.
:::

::: solution exr:hors-cat-cones
1. $A = \begin{pmatrix} F_3 & F_2 \\ F_2 & F_1 \end{pmatrix}$, e $A^{n+1} = A^n A$ ha la prima riga $(2F_{2n+1} + F_{2n}, F_{2n+1} + F_{2n}) = (F_{2n+3}, F_{2n+2})$ e la seconda riga $(F_{2n+2}, F_{2n+1})$ nello stesso modo. I lati di $A^n C$ hanno le direzioni delle colonne, con pendenze $F_{2n}/F_{2n+1}$ e $F_{2n-1}/F_{2n}$, e $F_{k-1}/F_k \to S$.
2. Per $v_1, v_2 \ge 0$, $\lVert A v \rVert = 3 v_1 + 2 v_2 \ge 2 (v_1 + v_2)$. Per $v_1 \ge 0 \ge v_2$, $A^{-1} v = (v_1 - v_2, \ 2 v_2 - v_1)$ ha i segni $\ge 0$ e $\le 0$, e $\lVert A^{-1} v \rVert = 2 v_1 + 3 \lvert v_2 \rvert \ge 2 \lVert v \rVert$.
3. I quadranti hanno il ruolo di $C^u$ e $C^s$, con $\mu = 2$. La dimostrazione della @prop:hors-cones, con questi coni e la norma della parte 2, dà la decomposizione con $\lambda = \frac12$ in questa norma.
:::

::: solution exr:hors-jacobian
1. $DH = \begin{pmatrix} -2ax & 1 \\ b & 0 \end{pmatrix}$ ha determinante $-b$, e anche $DF = \begin{pmatrix} -2u & b \\ 1 & 0 \end{pmatrix}$.
2. La formula di Gauss dà l'area $1.48139$. Poiché $H$ moltiplica le aree per $0.3$, l'area di $H^5(Q)$ è $1.48139 \cdot 0.3^5 = 0.0036$.
3. Per $b > 0$ il determinante è negativo. La derivata manda una coppia ordinata positivamente di lati di un quadratino in una coppia ordinata negativamente, quindi il giro attorno all'immagine del quadrato va nel verso opposto.
:::

::: solution exr:hors-henon-period-two
1. Con $u_{-1} = u_1$ la ricorrenza diventa $u_1 = a - u_0^2 + b u_1$ e $u_0 = a - u_1^2 + b u_0$. La differenza dà $(u_1 - u_0)(1 - b) = (u_1 - u_0)(u_1 + u_0)$, quindi $u_0 + u_1 = 1 - b$ quando $u_0 \ne u_1$. La somma dà $(1 - b)^2 = 2a - (u_0^2 + u_1^2) = 2a - (1 - b)^2 + 2 u_0 u_1$, quindi $u_0 u_1 = (1 - b)^2 - a$. Due radici reali distinte esistono se e solo se $(1 - b)^2 - 4((1 - b)^2 - a) > 0$, cioè $4a > 3(1 - b)^2$. Viceversa, una coppia di questo tipo soddisfa le due equazioni.
2. $u^2 - 0.7u - 4.51 = 0$ dà $2.50232$ e $-1.80232$. Con $u_0 = -1.80232$ e $u_1 = 2.50232$ questa è l'orbita del codice $01$ nella Sezione 9.5.
3. $u^2 - 0.7u - 0.91 = 0$ dà $1.36612$ e $-0.66612$, e $x = u/a$ dà $0.97580$ e $-0.47580$. I punti sono $(0.97580, -0.14274)$ e $(-0.47580, 0.29274)$, e $H$ manda ciascuno nell'altro.
:::

::: solution exr:hors-henon-expansive
1. Siano $z \ne z'$ in $\Lambda_F$. Per il @thm:hors-henon i loro codici differiscono in qualche posizione $k$. Allora le prime coordinate $u_k$ e $u'_k$ di $F^k(z)$ e $F^k(z')$ hanno segni opposti e modulo almeno $m$, quindi $\lVert F^k(z) - F^k(z') \rVert \ge 2m > c$.
2. $2m = 2.12394$ per $a = 5$ e $2m = 4.45336$ per $a = 10$.
3. Tutti i punti di $\Lambda_F$ stanno in $Q$, i cui punti distano al più $2R$ nella norma del massimo, quindi nessuna coppia di immagini dista più di $2R$.
:::

::: solution exr:hors-model
1. $2^{-n} \cdot 1.2 \le 0.2$ dà $n = 3$ e $M = 4$. Allora $D_0 = \{ \lvert x \rvert \le 0.0125 \}$ e $D_1 = \{ 0.1 \le x \le 0.15 \}$ sono contenuti in $D = [-0.2, 0.2] \times [-0.2, 1.2]$, e $F(D_0) = [-0.2, 0.2] \times [-0.0125, 0.075]$, $F(D_1) = [-0.2, 0.2] \times [0.975, 1.15]$.
2. $8x - 1 = x$ e $\frac18 y + 1 = y$ danno $(\frac17, \frac87)$. La sua orbita rispetto a $f$ è $(\frac17, \frac87) \mapsto (\frac27, \frac47) \mapsto (\frac47, \frac27) \mapsto (\frac87, \frac17) \mapsto (\frac17, \frac87)$, di periodo $4$.
3. Con $z_0 \in D_0$ e $z_1 = F(z_0) \in D_1$: $8 \cdot 16 x_0 - 1 = x_0$ dà $x_0 = \frac{1}{127}$, e $y_0 = \frac18 \cdot \frac{y_0}{16} + 1$ dà $y_0 = \frac{128}{127}$. Quindi $z_0 = (\frac{1}{127}, \frac{128}{127})$ e $z_1 = (\frac{16}{127}, \frac{8}{127})$.
:::

::: solution exr:hors-compute
1. `Orbit` restituisce
$$ \begin{gathered} (-2.74903, -1.70164, 1.27972, 2.85183) \quad \text{per } 0011 , \\ (-2.04250, 1.65198, 1.65822, 2.74590) \quad \text{per } 0111 , \\ (-2.85366, -2.32300, -1.25241, 2.73458) \quad \text{per } 0001 , \end{gathered} $$
con residui minori di $10^{-15}$.
2. `Periodic` restituisce $2^n$ per ogni $n \le 12$, fino a $4096$, e $2^n$ per $b = -0.3$ e $n \le 4$.
3. $74847$ rettangoli con $4$ codici per $n = 1$, $6433$ con $16$ codici per $n = 2$ e $1755$ con $64$ codici per $n = 3$, nessuno indeciso. Per $a = 4$, sotto la soglia $4.0020$, `Orbit` restituisce l'errore `ErrSmall`.
:::

::: solution exr:hors-lean
```lean
import Mathlib.Basic.Real.Basic
import Mathlib.Tactic.FieldSimp
import Mathlib.Tactic.Ring

/-- Hénon's map `H(x, y) = (1 - a x² + y, b x)`. -/
noncomputable def henon (a b : ℝ) (p : ℝ × ℝ) : ℝ × ℝ :=
  (1 - a * p.1 ^ 2 + p.2, b * p.1)

/-- The candidate inverse `(x, y) ↦ (y / b, x - 1 + a y² / b²)`. -/
noncomputable def henonInv (a b : ℝ) (p : ℝ × ℝ) : ℝ × ℝ :=
  (p.2 / b, p.1 - 1 + a * p.2 ^ 2 / b ^ 2)

theorem henon_henonInv (a b : ℝ) (hb : b ≠ 0) (p : ℝ × ℝ) :
    henon a b (henonInv a b p) = p := by
  obtain ⟨x, y⟩ := p
  simp only [henon, henonInv, Prod.mk.injEq]
  constructor
  · field_simp
    ring
  · field_simp

theorem henonInv_henon (a b : ℝ) (hb : b ≠ 0) (p : ℝ × ℝ) :
    henonInv a b (henon a b p) = p := by
  obtain ⟨x, y⟩ := p
  simp only [henon, henonInv, Prod.mk.injEq]
  constructor
  · field_simp
  · field_simp
    ring
```

`Prod.mk.injEq` divide la coppia nelle sue due coordinate. In ogni coordinata `field_simp` elimina i denominatori $b$ e $b^2$, usando `hb`, e `ring` chiude quello che resta. Il file è verificato con Mathlib.
:::

::: solution exr:hors-two-branches
1. $K = \bigcap_n K_n$, dove $K_n$ è l'insieme dei punti le cui prime $n$ iterate restano in $I_0 \cup I_1$. Ogni $K_n$ è chiuso, quindi $K$ è compatto. Per induzione $K_n$ è un'unione di $2^n$ intervalli di lunghezza al più $\kappa^{-n} \lvert I \rvert$, quindi $K$ non contiene intervalli.
2. La dimostrazione del @lem:hors-tent-itinerary vale parola per parola, con il ramo $g_{w_0}$ al posto del ramo di $T$, e gli intervalli di $K_n$ al posto di quelli di $C_n$.
3. Nel modello le applicazioni $X$ e $Y$ sono di questo tipo, quindi i punti le cui orbite rispetto a $F$ restano in $D_0 \cup D_1$ formano $C_X \times C_Y$, e il codice è una coniugazione come nel @thm:hors-horseshoe-conjugacy.
:::

::: solution exr:hors-cones
Sia $L_n(p) = Df^{-n}(f^n(p))\, C^s$. La condizione (S) in $f^{n+1}(p)$ dà $L_{n+1}(p) \subset L_n(p)$. Ogni $L_n(p)$ è un'unione chiusa di rette in $C^s$, e ognuna incontra $\{ v_2 = 1 \}$ in un punto, quindi $E^s_p = \bigcap_n L_n(p)$ contiene una retta. Per $v \in E^s_p$ vale $Df^n(p) v \in C^s$, e la condizione (S), usata $n$ volte, dà $\lvert v_2 \rvert \ge \mu^n \lvert (Df^n(p) v)_2 \rvert$, da cui $\lVert Df^n(p) v \rVert \le \mu^{-n} \lVert v \rVert$. Se $E^s_p$ contenesse due vettori indipendenti, la linearità darebbe $Df^n(p) w \to 0$ per ogni $w$, in particolare per $e_1 = (1, 0) \in C^u$, mentre (U) dà $\lVert Df^n(p) e_1 \rVert \ge \mu^n$. Infine $Df(p) L_n(p) = L_{n-1}(f(p))$, quindi $Df(p) E^s_p = E^s_{f(p)}$.
:::

::: solution exr:hors-henon-bound
1. Le due orbite stanno in $Q$, quindi $e_k \le 2R$. Per $\lvert k \rvert \le n$ i segni $\epsilon_k$ coincidono e, come nella dimostrazione del @thm:hors-henon, $e_k \le (e_{k+1} + \lvert b \rvert e_{k-1})/(2m) \le \theta \max(e_{k-1}, e_{k+1})$.
2. Sia $\Phi$ l'applicazione che manda una successione $x$ in $\Phi(x)_k = \theta \max(x_{k-1}, x_{k+1})$ per $\lvert k \rvert \le n$ e $\Phi(x)_k = 2R$ negli altri casi. Conserva l'ordine, $e \le \Phi(e)$, e $e \le x^0$ per la successione costante $x^0 = 2R$. Quindi $e \le \Phi^j(x^0)$ per ogni $j$. Per induzione su $j$, $\Phi^j(x^0)_k = 2R\theta^{\min(j, n + 1 - \lvert k \rvert)}$, quindi $e_k \le 2R \theta^{n + 1 - \lvert k \rvert}$. In particolare $e_0 \le 2R\theta^{n+1}$ e $e_{-1} \le 2R\theta^n$.
3. Sia $z_j \in \Lambda_F$ con $h(z_j) \to h(z)$. Per ogni $n$ i codici di $z_j$ e di $z$ coincidono nei posti $\lvert k \rvert \le n$ per $j$ abbastanza grande, e allora $\lVert z_j - z \rVert \le 2R\theta^n$. Quindi $z_j \to z$ e $h^{-1}$ è continua. I codici con simboli assegnati $s_{-n}, \ldots, s_{n-1}$ coincidono nei posti $\lvert k \rvert \le n - 1$, quindi l'insieme ha diametro al più $2R\theta^{n-1}$. Per $a = 5$ e $b = 0.3$ questo vale $5.957 \cdot 0.612^{n-1}$, poiché $2R = 5.957$ e $\theta = 0.612$.
:::

::: solution exr:hors-hyperbolic-limit
Siano $v, w \in K_n(p)$ con prima coordinata $1$. La loro differenza $d = (0, d_2)$ appartiene a $C^s$, quindi (S) dà $\lVert Df^{-n}(p) d \rVert \ge \mu^n \lvert d_2 \rvert$. D'altra parte $Df^{-n}(p) v$ e $Df^{-n}(p) w$ appartengono a $C^u$, e (U) dà $\lVert Df^{-n}(p) v \rVert \le \mu^{-n}$, come nell'@eq:hors-cone-bound, e lo stesso vale per $w$. Quindi $\lvert d_2 \rvert \le 2\mu^{-2n}$.

Per $v \in C^u$ con $v \ne 0$, il vettore $Df^n(f^{-n}(p)) v$ appartiene a $K_n(p)$, e lo stesso vale per $E^u_p$. Quindi le pendenze della retta che passa per $Df^n(f^{-n}(p)) v$ e di $E^u_p$ differiscono al più di $2\mu^{-2n}$, una velocità geometrica. Prendi $v = e_1$. Per $n$ fisso, la pendenza $\sigma_n(p)$ di $Df^n(f^{-n}(p)) e_1$ è continua in $p$, poiché $f^{-n}$ e $Df^n$ sono continue. Le pendenze $\sigma_n$ convergono alla pendenza di $E^u_p$ in modo uniforme in $p$, e un limite uniforme di funzioni continue è continuo.
:::

::: solution exr:hors-smale-source
Smale segue un quadrato in avanti e all'indietro, come nella @fig:hors-opening e nella @fig:hors-nested. I punti che restano per tutto il tempo appartengono a intersezioni annidate di strisce, e ognuno è individuato dalla successione di strisce che visita, e questo trasforma l'applicazione in uno shift. Un punto omoclinico trasversale dà, vicino alla sua orbita, un'iterata che stende un rettangolo sottile attraverso se stesso in questo modo, come nella Sezione 9.6. Così l'iterata ha un insieme di Cantor invariante su cui agisce come uno shift, e il diffeomorfismo ha infiniti punti periodici, vicino all'orbita omoclinica [@smale1965].
:::

::: solution exr:hors-henon-source
L'applicazione di Hénon $(x, y) \mapsto (1 + y - a x^2, b x)$ è l'@eq:hors-henon, e i suoi valori $a = 1.4$ e $b = 0.3$ sono quelli della @fig:hors-henon-attractor. Un programma che calcola le immagini dei quattro lati del quadrilatero verifica che le loro immagini stiano dentro al quadrilatero, come fa il programma della figura con un margine di $0.0007$. Hénon ingrandì più volte un piccolo rettangolo attorno al punto fisso. A ogni scala vide poche curve parallele che si dividevano in ulteriori gruppi di curve, la struttura di un insieme di Cantor di curve [@henon1976].
:::
