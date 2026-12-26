---
title: Soluzioni
source: content/A9-lie-algebras/02-sl2-representations/solutions.md
source_hash: "383a73ba"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:sltw-opening
1. Per l'@eq:sltw-on-monomials con $m = 5$ e $i = 1$, si ha $e(x^4y) = x^5$, $h(x^4y) = 3x^4y$ e $f(x^4y) = 4x^3y^2$.
2. Solo i multipli di $x^3$. Le immagini di $x^2y$, $xy^2$, $y^3$ sono $x^3$, $2x^2y$, $3xy^2$, che sono linearmente indipendenti.
3. No. Le costanti generano un sottomodulo, così come i polinomi di grado $1$.
:::

::: answer chk:sltw-weights (Risposta)
1. Il peso di $f^3v$ è $5 - 6 = -1$. Il peso di $e^2fv$ è $5 - 2 + 4 = 7$.
2. No, poiché $e(x^2y) = x^3 \ne 0$. L'operatore $e$ annulla $x^3 + x^2$, ma $h(x^3 + x^2) = 3x^3 + 2x^2$ non è un suo multiplo. Quindi non è primitivo.
3. Per l'@eq:sltw-ef-primitive, $ef^4v = 4(3 - 4 + 1)f^3v = 0$.
:::

::: answer chk:sltw-irreducible
1. $e$ ha le righe $(0, 1), (0, 0)$ e $f$ ha le righe $(0, 0), (1, 0)$. Sono le matrici dell'@eq:lalg-efh.
2. No. I pesi di $V(m)$ sono $m, m - 2, \dots, -m$, tutti della stessa parità.
3. La dimensione è almeno $7$, poiché il vettore genera una copia di $V(6)$.
:::

::: answer chk:sltw-weight-diagrams
1. $a_4 = 1$, $a_2 = 2 - 1 = 1$ e $a_0 = 2 - 2 = 0$. Il modulo è $V(4) \oplus V(2)$.
2. No. Qui $n_1 = 2$ e $n_{-1} = 1$, ma per la @prop:sltw-symmetric si ha $n_{-1} = n_1$.
3. Tre. Il peso $0$ compare due volte in $V(4)$ e il peso $1$ compare una volta in $V(5)$, quindi $\dim V_0 + \dim V_1 = 2 + 1 = 3$.
:::

::: answer chk:sltw-triples
1. Per $t = E_{11} - E_{33}$, si ha $[t, E_{13}] = (1 + 1)E_{13} = 2E_{13}$ e $[t, E_{31}] = -2E_{31}$. Inoltre $[E_{13}, E_{31}] = E_{11} - E_{33} = t$.
2. No, poiché $[2E_{12}, 2E_{21}] = 4(E_{11} - E_{22})$. La terna $(2E_{12}, E_{11} - E_{22}, \tfrac12 E_{21})$ è una terna sl2.
3. No. Se $L$ è abeliana, allora $t = [x, y] = 0$, $2x = [t, x] = 0$ e $2y = -[t, y] = 0$. Ma i tre elementi non sono tutti $0$.
:::

::: answer chk:sltw-tensor
1. $V(4) \otimes V(1) = V(5) \oplus V(3)$, con $5 \cdot 2 = 10 = 6 + 4$.
2. Ci sono $4$ addendi: $V(10)$, $V(8)$, $V(6)$ e $V(4)$. Il più piccolo è $V(4)$.
3. $(V(2) \oplus V(0)) \otimes V(1) = V(3) \oplus V(1) \oplus V(1)$. Quindi $V(3)$ compare una volta e $V(1)$ due volte.
:::

::: answer chk:sltw-casimir
1. Su $V(8)$, $c = 8 \cdot 10/2 = 40$. Per $c = 5$ serve $m(m + 2) = 10$. Ma $2 \cdot 4 = 8$ e $3 \cdot 5 = 15$, quindi non esiste un tale $m$.
2. La traccia è $3 \cdot 4 + 2 \cdot \tfrac32 = 15$.
3. In $f^mv \ne 0$, poiché $f^mv = m!\, v_m$, e alla fine, dove dividiamo per $m + 1$.
:::

::: answer chk:sltw-limits
1. Il coefficiente $5$ di $f(x^5) = 5x^4y$ e di $e(y^5) = 5xy^4$. Gli altri sono $1, 2, 3, 4$ e non sono $0$.
2. Sì, poiché $-2$ non è un intero $\ge 0$. Per $c = 2fe + h + \tfrac12h^2$ su $v_0$, lo scalare è $-2 + 2 = 0$.
3. $L_k$ agisce su $\mathbb{C}^3$ come $w \mapsto \mathbf{e}_k \times w$. Il vettore $v = \mathbf{e}_1 + i\mathbf{e}_2$ soddisfa $e'v = v \times v = \mathbf{0}$ e $h'v = 2i\, \mathbf{e}_3 \times v = 2i(\mathbf{e}_2 - i\mathbf{e}_1) = 2v$. Quindi è primitivo di peso $2$.
:::

::: answer chk:sltw-link-d2
1. Le partizioni sono $\emptyset$; $(1)$; $(2)$ e $(1, 1)$; $(2, 1)$; $(2, 2)$. Quindi i pesi $4, 2, 0, -2, -4$ hanno molteplicità $1, 1, 2, 1, 1$, e $S^2V(2) = V(4) \oplus V(0)$.
2. Il peso è $ab$. Il vettore primitivo è $v_0^a$.
3. Nella scatola $2 \times 4$ le grandezze $0, 1, 2, 3, 4$ hanno rispettivamente $1, 1, 2, 2, 3$ partizioni. Quindi $S^2V(4) = V(8) \oplus V(4) \oplus V(0)$, di dimensione $15 = 9 + 5 + 1$.
:::

## Esercizi

::: solution exr:sltw-v3-matrices
Dall'@eq:sltw-action con $\lambda = 3$, si ha $ev_1 = 3v_0$, $ev_2 = 2v_1$, $ev_3 = v_2$, e $fv_0 = v_1$, $fv_1 = 2v_2$, $fv_2 = 3v_3$. Quindi
$$ e = \begin{bmatrix} 0 & 3 & 0 & 0 \\ 0 & 0 & 2 & 0 \\ 0 & 0 & 0 & 1 \\ 0 & 0 & 0 & 0 \end{bmatrix}, \qquad f = \begin{bmatrix} 0 & 0 & 0 & 0 \\ 1 & 0 & 0 & 0 \\ 0 & 2 & 0 & 0 \\ 0 & 0 & 3 & 0 \end{bmatrix}, \qquad h = \operatorname{diag}(3, 1, -1, -3) . $$
I prodotti sono $ef = \operatorname{diag}(3 \cdot 1, 2 \cdot 2, 1 \cdot 3, 0) = \operatorname{diag}(3, 4, 3, 0)$ e $fe = \operatorname{diag}(0, 3, 4, 3)$. La differenza è $\operatorname{diag}(3, 1, -1, -3) = h$.
:::

::: solution exr:sltw-weights-of-tensor
I pesi dei fattori sono $2, 0, -2$ e $1, -1$. Le sei somme sono $3, 1, 1, -1, -1, -3$. Quindi $n_3 = 1$ e $n_1 = 2$, e l'@eq:sltw-multiplicity dà $a_3 = 1$ e $a_1 = 1$. Il modulo è $V(3) \oplus V(1)$, di dimensione $4 + 2 = 6$.
:::

::: solution exr:sltw-adjoint
Il vettore $v_0 = e$ soddisfa $[h, e] = 2e$ e $[e, e] = 0$, quindi è primitivo di peso $2$. Allora $v_1 = [f, e] = -h$ e $v_2 = \tfrac12[f, -h] = \tfrac12[h, f] = -f$. Per il @thm:sltw-classification questi tre vettori seguono l'@eq:sltw-action con $\lambda = 2$, e formano una base di $\mathfrak{sl}_2$. Dunque l'applicazione lineare che manda la base standard $x^2, 2xy, y^2$ di $V(2)$ in $e, -h, -f$ è un isomorfismo di moduli. Come verifica, $[e, v_1] = -[e, h] = 2e = 2v_0$ e $[e, v_2] = -[e, f] = -h = v_1$, come afferma l'@eq:sltw-action.
:::

::: solution exr:sltw-read-multiplicities
Per l'@eq:sltw-multiplicity, $a_4 = 1$, $a_3 = 2$, $a_2 = 2 - 1 = 1$, $a_1 = 2 - 2 = 0$ e $a_0 = 3 - 2 = 1$. Il modulo è $V(4) \oplus 2V(3) \oplus V(2) \oplus V(0)$. La dimensione è $5 + 8 + 3 + 1 = 17$. Il numero di addendi è $5 = n_0 + n_1$.
:::

::: solution exr:sltw-commutation
1. Entrambe valgono per $k = 1$: $[h, e] = 2e$ e $[f, e] = -h$. Se valgono per $k$, allora $[h, e^{k+1}] = [h, e^k]e + e^k[h, e] = 2ke^{k+1} + 2e^{k+1} = 2(k + 1)e^{k+1}$. Per la seconda regola usiamo $he = e(h + 2)$:
$$ \begin{aligned} [f, e^{k+1}] &= [f, e^k]e + e^k[f, e] = -ke^{k-1}(h + k - 1)e - e^kh \\ &= -ke^k(h + k + 1) - e^kh = -(k + 1)e^k(h + k) . \end{aligned} $$
Questa è la regola per $k + 1$.
2. Per l'@eq:sltw-ef-primitive, $ef^kv = k(\lambda - k + 1)f^{k-1}v$. Applichiamo di nuovo $e$ con $k - 1$ al posto di $k$, e così via. Dopo $k$ passi,
$$ e^kf^kv = k!\, \lambda(\lambda - 1) \cdots (\lambda - k + 1)\, v . $$
Quindi $s$ è il prodotto $k!\, \lambda(\lambda - 1) \cdots (\lambda - k + 1)$.
:::

::: solution exr:sltw-c-scalar
Per l'@eq:sltw-action con $\lambda = m$, si ha $efv_i = (i + 1)(m - i)v_i$, $fev_i = i(m - i + 1)v_i$ e $h^2v_i = (m - 2i)^2v_i$. Quindi $cv_i = s_iv_i$ con
$$ \begin{aligned} s_i &= (im - i^2 + m - i) + (im - i^2 + i) + \tfrac12(m^2 - 4im + 4i^2) \\ &= m + \tfrac12m^2 = \tfrac12m(m + 2) . \end{aligned} $$
Tutti i termini con $i$ si cancellano, quindi $c$ è questo scalare. La traccia è $(m + 1) \cdot \tfrac12m(m + 2) = \tfrac12m(m + 1)(m + 2)$.
:::

::: solution exr:sltw-count
1. Per la @prop:sltw-complete-reducibility, $V$ è una somma diretta di moduli $V(m_j)$, e $\ker e$ è la somma diretta dei nuclei negli addendi. In $V(m)$, $ev_0 = 0$ e $ev_i = (m - i + 1)v_{i-1}$, con un coefficiente diverso da $0$, per $1 \le i \le m$. Quindi in questo caso $\ker e$ è generato da $v_0$ e ha dimensione $1$. Quindi $\dim \ker e$ è il numero degli addendi.
2. Basta dimostrare questo per $V = V(m)$. Sia $\lambda \ge -1$. Se $\lambda + 2$ non è un peso di $V(m)$, non c'è nulla da dimostrare. Se lo è, $V_{\lambda+2}$ è generato da qualche $v_i$ con $m - 2i = \lambda + 2 \ge 1$. Quindi $i < m$, e $ev_{i+1} = (m - i)v_i$ con $m - i \ne 0$ mostra che $e$ è suriettiva.
3. Poiché $h(ev) = (\lambda + 2)ev$ per $v \in V_\lambda$, un vettore sta in $\ker e$ esattamente quando le sue componenti negli spazi di peso vi stanno. Quindi $\dim \ker e$ è la somma, su $\lambda$, delle dimensioni del nucleo di $e$ su $V_\lambda$. Per $\lambda < 0$ questo nucleo è $0$, poiché il peso di un vettore primitivo è almeno $0$. Per $\lambda \ge 0$ è $\dim V_\lambda - \dim V_{\lambda+2}$ per il punto 2. Nella somma su $\lambda = 0, 1, 2, \dots$ tutti i termini si cancellano tranne $\dim V_0 + \dim V_1$.
:::

::: solution exr:sltw-square-of-v2
1. I sei prodotti $v_iv_j$ con $i \le j$ formano una base di $S^2V(2)$ e i loro pesi sono $4, 2, 0, 0, -2, -4$. Quindi $a_4 = 1$, $a_2 = 1 - 1 = 0$ e $a_0 = 2 - 1 = 1$, il che dà $V(4) \oplus V(0)$. I prodotti $v_0 \wedge v_1$, $v_0 \wedge v_2$, $v_1 \wedge v_2$ formano una base di $\Lambda^2V(2)$, con pesi $2, 0, -2$. Quindi $\Lambda^2V(2) \cong V(2)$.
2. Il peso $0$ appartiene a $v_1^2$ e $v_0v_2$. Con $ev_1 = 2v_0$ e $ev_2 = v_1$ si ottiene $e(v_1^2) = 2v_1 \cdot 2v_0 = 4v_0v_1$ e $e(v_0v_2) = v_0v_1$. Quindi $v_1^2 - 4v_0v_2$ è primitivo di peso $0$. È il discriminante del polinomio di secondo grado con coefficienti $v_0, v_1, v_2$.
:::

::: solution exr:sltw-sl3
1. Sia $U_i$ il sottomodulo generato da $u_i$. Per il @thm:sltw-classification è irriducibile e possiede una base standard che inizia con $u_i$. In questa base $e$ annulla solo i multipli di $u_i$. Sia $N$ il nucleo dell'applicazione $U_1 \oplus \dots \oplus U_r \to V$ che somma le componenti. Se $N \ne 0$, allora $N$ contiene un vettore primitivo $(w_1, \dots, w_r)$, per la @prop:sltw-primitive-exists. Ciascun $w_i \in U_i$ è annullato da $e$, quindi $w_i = b_iu_i$ per uno scalare $b_i$. Allora $b_1u_1 + \dots + b_ru_r = 0$, quindi tutti i $b_i$ sono $0$, una contraddizione. Perciò $N = 0$ e la somma è diretta.
2. Per la terna dell'@eq:sltw-root-triple, $\operatorname{ad} E_{12}$ annulla $E_{12}$, $E_{13}$, $E_{32}$ e $\operatorname{diag}(1, 1, -2)$. I loro pesi sono $2, 1, 1, 0$. Sono linearmente indipendenti, quindi per il punto 1 generano $V(2) \oplus V(1) \oplus V(1) \oplus V(0)$, di dimensione $3 + 2 + 2 + 1 = 8 = \dim \mathfrak{sl}_3$. Per la terna dell'@eq:sltw-principal-triple, $[x', E_{13}] = 0$ e $[x', x'] = 0$, con pesi $4$ e $2$. Quindi $E_{13}$ e $x'$ generano $V(4) \oplus V(2)$, di dimensione $5 + 3 = 8$. In entrambi i casi la somma è tutto $\mathfrak{sl}_3$.
:::

::: solution exr:sltw-dual
Il modulo duale ha $(z\varphi)(v) = -\varphi(zv)$. Valutiamo su $v_j$ con l'@eq:sltw-action, dove $\varphi_{-1} = \varphi_{m+1} = 0$. Intanto, $(h\varphi_i)(v_j) = -(m - 2j)\varphi_i(v_j)$, quindi $h\varphi_i = -(m - 2i)\varphi_i$. Poi, $(e\varphi_i)(v_j) = -(m - j + 1)\varphi_i(v_{j-1})$ non è $0$ solo per $j = i + 1$, quindi $e\varphi_i = -(m - i)\varphi_{i+1}$. Infine, $(f\varphi_i)(v_j) = -(j + 1)\varphi_i(v_{j+1})$ non è $0$ solo per $j = i - 1$, quindi $f\varphi_i = -i\varphi_{i-1}$.

Dunque $e\varphi_m = 0$ e $h\varphi_m = m\varphi_m$, e $\varphi_m$ è primitivo di peso $m$. Per il @thm:sltw-classification genera una copia di $V(m)$, che ha dimensione $m + 1 = \dim V(m)^*$ e quindi coincide con tutto $V(m)^*$. L'isomorfismo manda $v_k$ in
$$ \frac{1}{k!}f^k\varphi_m = \frac{(-1)^k}{k!}m(m - 1) \cdots (m - k + 1)\, \varphi_{m-k} = (-1)^k\binom{m}{k}\varphi_{m-k} . $$
:::

::: solution exr:sltw-triple-product
La chiamata Go `Tensor(Tensor(Irreducible(4), Irreducible(3)), Irreducible(2))` dà un modulo di dimensione $60$. Le molteplicità dei pesi $9, 7, 5, 3, 1$ sono $1, 3, 6, 9, 11$. La funzione `Summands` restituisce
$$ V(9) \oplus 2V(7) \oplus 3V(5) \oplus 3V(3) \oplus 2V(1) . $$
Le dimensioni danno $10 + 16 + 18 + 12 + 4 = 60 = 5 \cdot 4 \cdot 3$. Il numero di addendi è $1 + 2 + 3 + 3 + 2 = 11$. Tutti i pesi sono dispari, quindi $\dim V_0 + \dim V_1 = 0 + 11$, come afferma il @cor:sltw-count.
:::

::: solution exr:sltw-lean
```lean
import Mathlib.Algebra.Lie.Sl2

example (K L V : Type*) [Field K] [CharZero K] [LieRing L] [LieAlgebra K L]
    [AddCommGroup V] [Module K V] [LieRingModule L V] [LieModule K L V]
    [FiniteDimensional K V] {h e f : L} (t : IsSl2Triple h e f) (v : V) (μ : K)
    (P : t.HasPrimitiveVectorWith v μ) : ∃ n : ℕ, μ = n := by
  exact P.exists_nat
```

Il nome `exists_nat` è la parte $\lambda = m$ del @thm:sltw-classification. Mathlib lo enuncia per un anello degli scalari senza divisori dello zero, di caratteristica $0$, e per un modulo noetheriano senza torsione. Uno spazio vettoriale di dimensione finita su $K$ ha queste proprietà, e Lean le trova.
:::

::: solution exr:sltw-clebsch-gordan-vectors
1. Per l'@eq:sltw-action, $e(v_i \otimes w_{s-i}) = (m - i + 1)v_{i-1} \otimes w_{s-i} + (n - s + i + 1)v_i \otimes w_{s-i-1}$. Il coefficiente di $v_i \otimes w_{s-1-i}$ in $eu_s$ è
$$ c_{i+1}(m - i) + c_i(n - s + i + 1) \qquad (0 \le i \le s - 1) . $$
Per $i \le s - 1 < m$ si ha $m - i \ne 0$. Quindi $eu_s = 0$ esattamente quando $c_{i+1} = -c_i(n - s + i + 1)/(m - i)$ per tutti questi $i$. Quindi $c_0$ determina tutti i $c_i$, e le soluzioni sono i multipli di
$$ c_i = (-1)^i(n - s + i)!\,(m - i)! \qquad (0 \le i \le s) . $$
2. Tutti i $c_i$ sono non nulli, quindi $u_s \ne 0$. È un vettore primitivo di peso $m + n - 2s$. I pesi per $s = 0, \dots, n$ sono distinti, quindi i $u_s$ sono linearmente indipendenti. Per il punto 1 dell'@exr:sltw-sl3 la somma dei sottomoduli che generano è diretta, e $u_s$ genera una copia di $V(m + n - 2s)$. La dimensione della somma è
$$ \sum_{s=0}^{n}(m + n - 2s + 1) = (n + 1)(m + n + 1) - n(n + 1) = (n + 1)(m + 1) , $$
la dimensione di $V(m) \otimes V(n)$. Quindi la somma è tutto il modulo.
3. Qui $m = 3$, $n = 2$ e $s = 1$, quindi $c_0 = 1! \cdot 3! = 6$ e $c_1 = -2! \cdot 2! = -4$. Dopo la divisione per $2$, $u_1 = 3v_0 \otimes w_1 - 2v_1 \otimes w_0$. Come verifica, $eu_1 = 3 \cdot 2\, v_0 \otimes w_0 - 2 \cdot 3\, v_0 \otimes w_0 = 0$.
:::

::: solution exr:sltw-second-proof
1. Il quoziente $V/W$ ha dimensione $1$, quindi è $V(0)$ e $\mathfrak{sl}_2$ vi agisce come $0$. Sia $W \cong V(m)$.

Se $m \ge 1$, allora $c$ è $0$ su $V/W$, quindi $cV \subseteq W$. Su $W$ è lo scalare $m(m + 2)/2 \ne 0$, quindi $cV = W$ e $W \cap \ker c = 0$. Il nucleo di $c$ ha dimensione $\dim V - \dim W = 1$ ed è un sottomodulo perché $c$ è centrale. Quindi $V = W \oplus \ker c$.

Se $m = 0$, ogni elemento di $\mathfrak{sl}_2$ manda $V$ in $W$ e $W$ in $0$. Allora un prodotto di due di questi operatori è $0$. Dunque $h = ef - fe = 0$, e $2e = [h, e] = 0$ e $2f = -[h, f] = 0$. L'azione è $0$, e ogni retta diversa da $W$ è un complemento.
2. Se $W = 0$ oppure $W$ è irriducibile, abbiamo finito per il punto 1. Altrimenti prendiamo un sottomodulo $W'$ con $0 \ne W' \ne W$. In $V/W'$ il sottomodulo $W/W'$ ha codimensione $1$ e dimensione minore di $W$. Per induzione esso ha un complemento $V'/W'$, con $V' + W = V$, $V' \cap W = W'$ e $\dim V' = \dim W' + 1$. Poiché $\dim W' < \dim W$, per induzione $V' = W' \oplus X$ per un sottomodulo $X$ di dimensione $1$. Allora $X \cap W \subseteq X \cap V' \cap W = X \cap W' = 0$. Dunque $V = W \oplus X$.
3. Le applicazioni lineari $V \to W$ formano un modulo, poiché in $z(z'\varphi) - z'(z\varphi)$ i termini $z\varphi(z'v)$ e $z'\varphi(zv)$ si cancellano. Ciò che resta è $[z, z']\varphi(v) - \varphi([z, z']v)$.

Sia $A$ lo spazio delle applicazioni $\varphi$ che sono uno scalare su $W$, e $B$ lo spazio di quelle che sono $0$ su $W$. Se $\varphi$ è lo scalare $a$ su $W$, allora $(z\varphi)(w) = z(aw) - a(zw) = 0$ per ogni $w \in W$. Quindi $zA \subseteq B$, e $A$ e $B$ sono sottomoduli. La dimensione di $A$ è $\dim B + 1$, poiché $W \ne 0$ e una proiezione lineare di $V$ su $W$ appartiene ad $A$ ma non a $B$. Per il punto 2, $A = B \oplus \mathbb{C}\psi$ per un sottomodulo $\mathbb{C}\psi$. Scaliamo $\psi$ in modo che sia l'identità su $W$. Un modulo di dimensione $1$ è banale, quindi $z\psi = 0$, il che significa $z\psi(v) = \psi(zv).$ Quindi $\psi : V \to W$ è un omomorfismo di moduli con $\psi(w) = w$ per ogni $w \in W$. Il suo nucleo è un sottomodulo, e $V = W \oplus \ker \psi$.

Ora l'induzione su $\dim V$ dà la proposizione: se $V$ non è $0$ e non è irriducibile, esso è $W \oplus W'$ per due sottomoduli non nulli di dimensione minore.
:::

::: solution exr:sltw-char-three
1. In $K$ gli autovalori di $h$ su $x^3, x^2y, xy^2, y^3$ sono $0, 1, -1, 0$, e $1 \ne -1$. Supponiamo che $V = T \oplus C$ per un sottomodulo $C$. Poiché $h$ è diagonalizzabile su $V$, è diagonalizzabile su $C$. Su $V/T \cong C$ ha l'autovalore $1$, quindi $C$ contiene un autovettore per $1$. L'autospazio per $1$ in $V$ è $Kx^2y$, quindi $x^2y \in C$. Allora $e(x^2y) = x^3 \in C \cap T = 0$, una contraddizione. In un modulo semisemplice ogni sottomodulo ha un complemento (@thm:ssm-equivalent), quindi $V$ non è semisemplice.
2. Gli operatori $e$, $h$, $f$ annullano $T$, quindi ogni sottospazio di $T$ è un sottomodulo. Sia $W$ un sottomodulo non contenuto in $T$. È la somma delle sue intersezioni con gli autospazi di $h$. Quindi contiene $x^2y$ oppure $xy^2$. Poiché $f(x^2y) = 2xy^2$ ed $e(xy^2) = 2x^2y$ con $2 \ne 0$ in $K$, contiene entrambi. Allora $e(x^2y) = x^3$ e $f(xy^2) = y^3$ stanno in $W$, e $W = V$. Quindi i sottomoduli sono $V$ e i sottospazi di $T$.
:::

::: solution exr:sltw-verma
1. Per l'@eq:sltw-action, $efv_i = (i + 1)(\lambda - i)v_i$ e $fev_i = i(\lambda - i + 1)v_i$. Il calcolo nella soluzione dell'@exr:sltw-c-scalar con $\lambda$ al posto di $m$ dà $cv_i = (\lambda + \tfrac12\lambda^2)v_i$ per ogni $i$.
2. Qui $ev_{m+1} = 0$, quindi $N$ è stabile rispetto a $e$, ed è stabile anche rispetto a $h$ e $f$. Sia $W$ un sottomodulo diverso da $0$ e da $M_m$. I $v_i$ sono autovettori di $h$ con autovalori distinti, quindi $W$ è generato dai $v_i$ che contiene. Sia $i$ l'indice minimo tale che $v_i \in W$. Per la formula di $f$, $v_j \in W$ per ogni $j \ge i$. Poiché $W \ne M_m$, si ha $i \ge 1$. Allora $ev_i = (m - i + 1)v_{i-1} \in W$ e $v_{i-1} \notin W$, quindi $i = m + 1$ e $W = N$.

Il vettore $v_{m+1}$ è primitivo di peso $m - 2(m + 1) = -m - 2$. I vettori $f^jv_{m+1}/j!$ per $j \ge 0$ sono multipli non nulli di $v_{m+1+j}$, quindi formano una base di $N$. Per il punto 1 del @thm:sltw-classification, essi seguono l'@eq:sltw-action con $-m - 2$ al posto di $\lambda$. Dunque $N \cong M_{-m-2}$. Poiché $N$ è l'unico sottomodulo a parte $0$ e $M_m$, non ha un complemento.
3. I pesi di $M_\lambda$ sono $\lambda, \lambda - 2, \dots$. Ciascuno tranne $\lambda$ diventa un peso quando si aggiunge $2$, quindi $M_\lambda$ determina $\lambda$. Dunque $M_\lambda \not\cong M_\mu$ per $\lambda \ne \mu$. Gli scalari coincidono quando $\lambda(\lambda + 2) = \mu(\mu + 2)$, cioè $(\lambda - \mu)(\lambda + \mu + 2) = 0$. Quindi per $\lambda \ne \mu$ coincidono esattamente quando $\mu = -\lambda - 2$, come per $M_m$ e il suo sottomodulo $N$.
:::

::: solution exr:sltw-partitions-in-a-box
1. Sia $v_\pi = v_{i_1} \cdots v_{i_a}$, dove $\pi$ ha le parti $i_1 \ge \dots \ge i_a \ge 0$. Per l'@eq:sltw-symmetric-action, $f$ sostituisce un fattore $v_i$ alla volta con $(i + 1)v_{i+1}$, oppure con $0$ se $i = b$. Se l'indice $i < b$ compare $q_i$ volte, le $q_i$ sostituzioni danno lo stesso prodotto. Quindi
$$ fv_\pi = \sum_{i < b,\ q_i > 0} q_i(i + 1)\, v_{\pi'_i} , $$
dove $\pi'_i$ si ottiene da $\pi$ quando una parte $i$ diventa $i + 1$. Nel diagramma questo aggiunge una casella alla prima riga di lunghezza $i$. Questi sono tutti i modi di aggiungere una casella a $\pi$ dentro la scatola, e i coefficienti sono interi positivi.
2. Il sottospazio generato da $P_s$ è lo spazio di peso per $\lambda = ab - 2s > 0$, per l'@eq:sltw-box-weight. Il modulo è una somma diretta di moduli $V(k)$. In $V(k)$ l'operatore $f$ annulla solo i multipli di $v_k$, di peso $-k \le 0$. Quindi $f$ è iniettiva su ogni spazio di peso di peso positivo. Manda il sottospazio generato da $P_s$ in quello generato da $P_{s+1}$, quindi $p(s) \le p(s + 1)$.
3. La matrice di $f$ dal sottospazio generato da $P_s$ a quello generato da $P_{s+1}$ ha rango $p(s)$. Ha quindi una sottomatrice quadrata di ordine $p(s)$ il cui determinante non è $0$. Nello sviluppo di questo determinante qualche prodotto di elementi non è $0$. Sceglie per ogni $\pi \in P_s$ un diverso $\pi' \in P_{s+1}$ con un elemento non nullo. Per il punto 1, $\pi'$ è $\pi$ con una casella in più.
4. Poniamo $M = \lfloor ab/2 \rfloor$. Per $s < M$ si ha $2s < ab$, e il punto 3 dà un'applicazione iniettiva $P_s \to P_{s+1}$. Il complementare nella scatola trasforma $P_s$ in $P_{ab-s}$ e inverte l'inclusione. Se $s \ge M$, allora $2(ab - s - 1) < ab$. Quindi il punto 3 con il parametro $ab - s - 1$ dà un'applicazione iniettiva $P_{s+1} \to P_s$ che rimuove una casella.

Uniamo ogni partizione alla sua immagine tramite queste applicazioni. Sotto la grandezza $M$ ogni partizione è unita esattamente a una di grandezza immediatamente maggiore, e a al più una di grandezza immediatamente minore, poiché le applicazioni sono iniettive. Sopra $M$ vale lo stesso con maggiore e minore scambiati. Così le partizioni nella scatola si suddividono in catene disgiunte per inclusione, e ogni catena contiene esattamente un elemento di $P_M$. Ci sono $p(M)$ catene. Un'anticatena ha al più un elemento in ogni catena, quindi al più $p(M)$ elementi.
:::

::: solution exr:sltw-spin
1. Ogni matrice complessa $z$ di traccia $0$ è della forma $a + ib$ con $a = \tfrac12(z - z^*)$ e $b = \tfrac{1}{2i}(z + z^*)$ in $\mathfrak{su}_2$. Le due parti sono uniche, poiché $i\,\mathfrak{su}_2$ è costituito dalle matrici con $z^* = z$ e traccia $0$. Quindi $\mathfrak{sl}_2(\mathbb{C}) = \mathfrak{su}_2 \oplus i\,\mathfrak{su}_2$. Se $\mathfrak{su}_2$ agisce su $V$ tramite applicazioni lineari complesse, poniamo $(a + ib)v = av + i(bv)$. La regola del modulo vale per $\mathfrak{su}_2$ ed entrambi i membri sono bilineari complessi, quindi vale anche per $\mathfrak{sl}_2(\mathbb{C})$. Viceversa, basta restringere l'azione. I sottospazi complessi stabili sono gli stessi per entrambe le algebre. Quindi i moduli irriducibili sono i $V(m)$, uno per ogni dimensione $m + 1 = 2j + 1$, con $j = m/2$.
2. $J_k = iu_k = \tfrac12\sigma_k$. Quindi $J_1 = \tfrac12(e + f)$, $J_2 = \tfrac12(-ie + if)$ e $J_3 = \tfrac12h$. Come operatori su un modulo,
$$ J_1^2 + J_2^2 = \tfrac14(e + f)^2 - \tfrac14(e - f)^2 = \tfrac12(ef + fe), \qquad J_3^2 = \tfrac14h^2 . $$
La somma è $\tfrac12(ef + fe + \tfrac12h^2) = \tfrac12c$. Su $V(2j)$ gli autovalori di $J_3$ sono $j, j - 1, \dots, -j$. L'operatore $\tfrac12c$ è lo scalare $\tfrac14 \cdot 2j(2j + 2) = j(j + 1)$.
3. $V(1) \otimes V(1) = V(2) \oplus V(0)$, quindi lo spin totale è $1$ oppure $0$. Con la base $x, y$ di $V(1)$, lo spin $1$ ha gli stati generati da $x \otimes x$, $x \otimes y + y \otimes x$, $y \otimes y$, e lo spin $0$ ha lo stato $x \otimes y - y \otimes x$.
4. $u_3 = -iJ_3 = -\tfrac{i}{2}h$ agisce su $v_k$ come $-\tfrac{i}{2}(m - 2k)$. Quindi $e^{2\pi u_3}$ agisce su $v_k$ come $e^{-\pi i(m - 2k)} = (-1)^{m - 2k} = (-1)^m$. In $SU(2)$ la matrice $e^{2\pi u_3}$ è $-I$, e rappresenta un giro completo attorno al terzo asse. Per lo spin $\tfrac12$, $m = 1$, e un giro completo moltiplica il vettore di stato per $-1$. Due giri completi danno l'identità.
:::
