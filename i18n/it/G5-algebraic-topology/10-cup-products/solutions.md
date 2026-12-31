---
title: Soluzioni
source: content/G5-algebraic-topology/10-cup-products/solutions.md
source_hash: "4d7738fd"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:cup-examples
1. Per $T^2$ e $W$ il complesso è $\mathbb{Z} \xleftarrow{0} \mathbb{Z}^2 \xleftarrow{0} \mathbb{Z}$.
2. Per la @prop:cell-surfaces, $M_2$ ha $H_0 \cong \mathbb{Z}$, $H_1 \cong \mathbb{Z}^4$ e $H_2 \cong \mathbb{Z}$. Per l'@eq:exc-wedge, il wedge di quattro circonferenze e una sfera ha gli stessi gruppi.
3. Un $0$-simplesso è un punto $x$, e le sue $0$-facce anteriore e posteriore sono tutte e due $x$. Quindi il prodotto è $\varphi(x) \psi(x)$.
:::

::: answer chk:cup-product
1. $(\varphi \smile \psi)(\sigma) = \varphi(\sigma | [v_0, v_1]) \, \psi(\sigma | [v_1, v_2])$ e $(\psi \smile \varphi)(\sigma) = \psi(\sigma | [v_0, v_1]) \, \varphi(\sigma | [v_1, v_2])$. Sia $\sigma$ il simplesso affine $[0, e_1, e_1 + e_2]$ in $\mathbb{R}^2$. Sia $\varphi$ uguale a $1$ sul lato $\sigma | [v_0, v_1]$ e a $0$ su tutti gli altri $1$-simplessi, e sia $\psi$ uguale a $1$ solo su $\sigma | [v_1, v_2]$. Allora i valori sono $1$ e $0$.
2. Sia $\sigma$ un cammino da $x_0$ a $x_1$. Allora $\delta(\varphi \psi)(\sigma) = \varphi(x_1) \psi(x_1) - \varphi(x_0) \psi(x_0)$. Il secondo membro dell'@eq:cup-leibniz è $(\varphi(x_1) - \varphi(x_0)) \psi(x_1) + \varphi(x_0) (\psi(x_1) - \psi(x_0))$, cioè lo stesso.
3. $\varepsilon_0, \ldots, \varepsilon_4 = 1, -1, -1, 1, 1$. Per $p = q = 1$: $\varepsilon_2 = -1 = (-1)^1 \varepsilon_1 \varepsilon_1$.
:::

::: answer chk:cup-computations
1. $(\alpha + \beta)(\alpha - \beta) = \alpha^2 - \alpha \beta + \beta \alpha - \beta^2 = - 2 \gamma$, e $(\alpha + \beta)^2 = \alpha \beta + \beta \alpha = 0$.
2. Su $\sigma$ i fattori valgono $c$ e $b$, e su $\tau$ valgono $b$ e $a$. Poiché $\varphi(b) = 0$, tutti e due i valori sono $0$.
3. $H^*(S^1 \vee S^2)$ ha base $1$, $x$, $y$ nei gradi $0$, $1$, $2$. Per la @prop:cup-wedge, $x y = 0$, e $x^2 = r^*(u^2) = 0$ poiché $H^2(S^1) = 0$. Quindi tutti i prodotti di $x$ e $y$ sono $0$.
:::

::: answer chk:cup-kunneth
1. La base è $1$, $x = u \times 1$, $y = 1 \times v$ e $x y = u \times v$ nei gradi $0$, $2$, $4$, $6$, con $x^2 = 0$ e $y^2 = 0$. La sfera $S^6$ non ha classi nei gradi $2$ e $4$.
2. I primi due fattori danno $\alpha_1 \alpha_2 + \alpha_1 \alpha_3 + \alpha_2 \alpha_3$. Moltiplicando per $\alpha_1 + \alpha_3$ resta $\alpha_1 \alpha_2 \alpha_3 + \alpha_2 \alpha_3 \alpha_1 = 2 \alpha_1 \alpha_2 \alpha_3$.
3. Sul campo $\mathbb{Z}/2$ il teorema si applica. L'anello è $\mathbb{Z}/2[a, b] / (a^3, b^3)$, con dimensioni $1, 2, 3, 2, 1$ nei gradi da $0$ a $4$.
:::

::: answer chk:cup-projective
1. $\alpha^k \ne 0$ per $0 \le k \le 5$. $H^k(\mathbb{C}P^3) \ne 0$ per $k = 0, 2, 4, 6$.
2. $P = \{ z_2 = 0 \}$, $Q = \{ z_0 = 0 \}$, $\Pi = \{ z_1 = 0 \}$ e $x = [0 : 1 : 0]$.
3. $H^2(\mathbb{C}P^2) = \mathbb{Z} \alpha$, quindi $f^* \alpha = d \alpha$, e $f^*(\alpha^2) = (f^* \alpha)^2 = d^2 \alpha^2$.
:::

::: answer chk:cup-borsuk-ulam
1. L'uguaglianza $x^2 + y = x^2 - y$ dà $y = 0$, quindi i punti sono $(\pm 1, 0)$.
2. L'inclusione di $S^{n-1}$ come equatore di $S^n$. Il teorema vieta solo le applicazioni dispari verso una sfera di dimensione inferiore.
3. Sì, l'inclusione. Con tre misure, come temperatura, pressione e umidità, il teorema non dà nessuna coppia.
:::

::: answer chk:cup-hopf
1. Per $n = 1$ le celle di dimensione $n$ e $2n$ sono consecutive. Quindi $C_f = S^1 \cup_d e^2$ ha $H^2 \cong \mathbb{Z}/|d|$ per $d \ne 0$, senza generatore $b$, e per $d = 2$ è $\mathbb{R}P^2$.
2. $h(\lambda, 0) = [\lambda : 0] = [1 : 0]$, e $h(z_1, z_2) = [1 : 0]$ impone $z_2 = 0$ e $|z_1| = 1$. La fibra per $(0, 1)$ è $\{ (0, \lambda) : |\lambda| = 1 \}$.
3. Qui $n = 3$ è dispari, quindi si applica la parte 1.
:::

## Esercizi

::: solution exr:cup-torus-table
1. $(x^* \smile y^*)(\sigma) = x^*(a) y^*(b)$ e $(x^* \smile y^*)(\tau) = x^*(b) y^*(a)$. Quindi $a^* \smile b^* = \sigma^*$, $b^* \smile a^* = \tau^*$, e gli altri sette prodotti sono $0$.
2. $(a^* + c^*) \smile (b^* + c^*) = a^* \smile b^* = \sigma^*$, e allo stesso modo $(b^* + c^*) \smile (a^* + c^*) = \tau^*$, mentre tutti e due i quadrati sono $0$.
3. In nessun triangolo $c$ è il lato anteriore o quello posteriore. Quindi ogni prodotto con $c^*$ è $0$, benché $\delta c^* = - \sigma^* - \tau^*$.
:::

::: solution exr:cup-s2xs2
1. La base è $1$, $x$, $y$, $u \times u$, nei gradi $0$, $2$, $2$, $4$. Per la @prop:cup-cross-ring, $x^2 = u^2 \times 1 = 0$, $y^2 = 0$ e $x y = u \times u$, e $y x = x y$ poiché i gradi sono pari.
2. $(x + y)^2 = x^2 + x y + y x + y^2 = 2 \, u \times u$.
3. Tutti e due hanno $\mathbb{Z}$, $\mathbb{Z}^2$, $\mathbb{Z}$ nei gradi $0$, $2$, $4$. Nel wedge ogni prodotto di due classi di grado $2$ è $0$, per la @prop:cup-wedge e poiché $H^4(S^2) = 0$. In $S^2 \times S^2$, $x y \ne 0$.
:::

::: solution exr:cup-odd-square
1. Per il @thm:cup-commutative, $b a = (-1)^{p q} a b = - a b$. Quindi $(a + b)^2 = a^2 + a b + b a + b^2 = a^2 + b^2$, e $(a b)^2 = a (b a) b = - a^2 b^2$.
2. $2 a^k = (2 a^2) a^{k-2} = 0$.
3. $2 \alpha^2 = 0$, e $H^2(T^n) \cong \mathbb{Z}^{\binom{n}{2}}$ è libero, quindi $\alpha^2 = 0$. Direttamente, $(\sum c_i \alpha_i)^2 = \sum_{i < j} c_i c_j (\alpha_i \alpha_j + \alpha_j \alpha_i) = 0$.
:::

::: solution exr:cup-h0
1. Un $0$-cociclo $\varphi$ soddisfa $\varphi(x_1) = \varphi(x_0)$ per ogni cammino da $x_0$ a $x_1$, quindi è costante. Non ci sono cobordi in grado $0$.
2. La classe $r$ è la cocatena costante $r$, e $(r \smile \varphi)(\sigma) = r \varphi(\sigma)$.
3. I cocicli sono le funzioni costanti su ogni componente. Le identità valgono punto per punto.
:::

::: solution exr:cup-klein
1. Per $x = s \alpha + t \beta$, $x^2 = s t (\alpha \beta + \beta \alpha) + t^2 \beta^2 = t [\sigma^*]$, poiché $[\sigma^*] = [\tau^*]$ e $2 = 0$. Quindi $x^2 \ne 0$ esattamente per $x = \beta$ e $x = \alpha + \beta$.
2. Sul toro $x^2 = 0$ per ogni $x \in H^1(T^2; \mathbb{Z}/2)$ (@ex:cup-klein). Un isomorfismo di anelli conserverebbe i quadrati.
3. $(x + y)^2 = x^2 + y^2 + x y + y x$, e $x y + y x = 0$ per il @thm:cup-commutative. Il nucleo è $\{ 0, \alpha \}$.
:::

::: solution exr:cup-genus
1. Scrivi $x = \sum (s_i \alpha_i + t_i \beta_i)$. Se $s_i \ne 0$, prendi $y = \beta_i$, con $x y = s_i \gamma$. Se $t_i \ne 0$, prendi $y = \alpha_i$, con $x y = - t_i \gamma$.
2. Supponi $M_g \simeq X \vee Y$. Per la @prop:cup-wedge, $H^*(M_g)$ nei gradi positivi è $H^*(X) \oplus H^*(Y)$, e i prodotti tra le due parti si annullano. Poiché $H^2 \cong \mathbb{Z}$, uno tra $H^2(X)$, $H^2(Y)$ è $0$, per esempio $H^2(Y) = 0$. Allora $\tilde{H}^*(Y) = H^1(Y)$, e una classe $x \ne 0$ lì soddisfa $x \smile y \in H^2(Y) = 0$ per $y$ che viene da $Y$, e $x \smile y = 0$ per $y$ che viene da $X$. Questo contraddice la parte 1.
3. L'applicazione ha la matrice della @prop:cup-surfaces, il cui determinante è $1$. Quindi il rango è $2 g$.
:::

::: solution exr:cup-cpn-maps
1. Tutti e due hanno $\mathbb{Z}$ nei gradi $0, 2, 4, 6$. In $S^2 \times S^4$ la classe $x = u \times 1$ di grado $2$ ha $x^2 = 0$, mentre $\alpha^2 \ne 0$ in $\mathbb{C}P^3$.
2. $f^* \alpha \in H^2(S^4) = 0$, quindi $f^*(\alpha^2) = (f^* \alpha)^2 = 0$, e $\alpha^2$ genera $H^4$.
3. La coppia $(\mathbb{C}P^2, \mathbb{C}P^1)$ è buona e $H^3(\mathbb{C}P^1) = H^4(\mathbb{C}P^1) = 0$, quindi $q^*$ è un isomorfismo su $H^4$, come nella Sezione 10.5. Se $q s \simeq 1$, allora $s^* q^* = 1$ su $H^4(S^4) \cong \mathbb{Z}$. Ma $s^* = 0$ su $H^4$ per la parte 2.
:::

::: solution exr:cup-s1xs2
1. La base è $1$, $x = u \times 1$, $y = 1 \times v$ e $x y = u \times v$, nei gradi $0, 1, 2, 3$, con $x^2 = y^2 = 0$.
2. Tutti e due hanno $\mathbb{Z}$ in ogni grado da $0$ a $3$, per il @thm:cup-kunneth e l'@eq:exc-wedge.
3. Nel wedge il prodotto delle classi di grado $1$ e $2$ è $0$ per la @prop:cup-wedge. Tutti e due i gruppi fondamentali sono $\mathbb{Z}$, per la @prop:fgrp-product, la @prop:svk-wedge e la @prop:fgrp-sphere.
:::

::: solution exr:cup-torus-degree
1. $f^* \gamma = f^* \alpha \smile f^* \beta = k n \, \alpha \beta + l m \, \beta \alpha = (k n - l m) \gamma$, usando $\alpha^2 = \beta^2 = 0$.
2. Allora $k = n = 1$ e $l = m = 0$.
3. L'applicazione $(z, w) \mapsto (z^5, w)$ ha $f^* \alpha = 5 \alpha$ e $f^* \beta = \beta$.
:::

::: solution exr:cup-compute
1. `TestLeibniz` e `TestAssociativeUnit` in `cup_test.go` verificano le due identità su cocatene casuali di tutti gli esempi, con $m = 0$, $2$ e $5$.
2. Per il toro i test trovano la matrice antisimmetrica di rango $2$, e per $M_2$ la matrice a blocchi della @prop:cup-surfaces, modulo $2$ e $3$. Modulo $2$ trovano la matrice $(1)$ per $\mathbb{R}P^2$ e una matrice di rango $2$ con un elemento diagonale non nullo per la bottiglia di Klein. Le basi differiscono da quelle della Sezione 10.3, quindi le matrici sono congruenti a quelle del testo. Modulo $3$ tutti e due gli spazi hanno $H^2 = 0$ per il @thm:coh-uct, poiché $H_2 = 0$ e $\operatorname{Ext}(\mathbb{Z}/2, \mathbb{Z}/3) = 0$, quindi `Table` non trova nessun generatore di $H^2$ e restituisce un errore.
3. La matrice ha rango $3$. L'applicazione quoziente che contrae le due diagonali dell'esagono manda $N_3$ su un wedge di tre copie di $\mathbb{R}P^2$. Come per $M_g$, la base duale $x_1, x_2, x_3$ ha $x_i^2$ generatore e $x_i x_j = 0$ per $i \ne j$, quindi la matrice è l'identità.
:::

::: solution exr:cup-lean-square
Il primo enunciato è `ExteriorAlgebra.ι_sq_zero`. Per il secondo, espandi $(x + y)^2 = 0$ ed elimina i quadrati. Resta $x y + y x = 0$.

```lean
import Mathlib.LinearAlgebra.ExteriorAlgebra.Basic

example {M : Type*} [AddCommGroup M] [Module ℤ M] (x : M) :
    ExteriorAlgebra.ι ℤ x * ExteriorAlgebra.ι ℤ x = 0 := by
  exact ExteriorAlgebra.ι_sq_zero x

example {M : Type*} [AddCommGroup M] [Module ℤ M] (x y : M) :
    ExteriorAlgebra.ι ℤ x * ExteriorAlgebra.ι ℤ y =
      -(ExteriorAlgebra.ι ℤ y * ExteriorAlgebra.ι ℤ x) := by
  have h := ExteriorAlgebra.ι_sq_zero (R := ℤ) (x + y)
  simp only [map_add, add_mul, mul_add, ExteriorAlgebra.ι_sq_zero, zero_add, add_zero] at h
  exact eq_neg_of_add_eq_zero_right h
```
:::

::: solution exr:cup-commutative-proof
1. $n(n+1)/2 - (n-1)n/2 = n$. Con $j = n - i$, il termine $i$ di $\partial \kappa \sigma$ ha segno $\varepsilon_n (-1)^i$, e il termine $j$ di $\kappa \partial \sigma$ ha $\varepsilon_{n-1} (-1)^{n-i}$. Questi coincidono poiché $(-1)^i = (-1)^{n} (-1)^{n-i}$ e $\varepsilon_n = (-1)^n \varepsilon_{n-1}$.
2. Sviluppa: $(p+q)(p+q+1) = p(p+1) + q(q+1) + 2 p q$. Il simplesso invertito ha vertici $v_{p+q}, \ldots, v_0$. I suoi primi $q + 1$ vertici sono $v_{p+q}, \ldots, v_p$ e gli ultimi $p + 1$ sono $v_p, \ldots, v_0$.
3. $D \sigma = \sigma_\sharp b$ è una catena sull'immagine di $\sigma$, quindi sta in $A$ quando $\sigma$ sta in $A$. Quindi $\kappa$, $D$ e l'identità agiscono su $C_\bullet(X) / C_\bullet(A)$, e le cocatene relative sono le duali di questo quoziente. I passi 3 e 4 valgono parola per parola.
:::

::: solution exr:cup-rpn-proof
1. $\mathbb{R}P^n / \mathbb{R}P^{n-1} \cong S^n$ per la @prop:cw-projective, quindi $H^k(\mathbb{R}P^n, \mathbb{R}P^{n-1}; \mathbb{Z}/2) = 0$ per $k < n$. Per $k < n - 1$ la successione della coppia dà l'enunciato. Per $k = n - 1$ dà un'applicazione iniettiva tra gruppi $\mathbb{Z}/2$ (@prop:coh-rpn), quindi biiettiva. Come per $\mathbb{C}P^n$, basta dimostrare che un prodotto di generatori nei gradi $i$ e $n - i$ è il generatore in grado $n$.
2. Con coordinate reali, $P = \{ x_{i+1} = \cdots = x_n = 0 \}$ e $Q = \{ x_0 = \cdots = x_{i-1} = 0 \}$ si incontrano in $x = [e_i]$. Sia $A = X \setminus Q$, $B = X \setminus P$, $U = \{ x_i \ne 0 \} \cong \mathbb{R}^i \times \mathbb{R}^{n-i}$. Il diagramma è l'@eq:cup-projective-diagram con i gradi $i$, $n - i$, $n$ e coefficienti $\mathbb{Z}/2$.
3. Le retrazioni per riduzione delle coordinate funzionano come prima, con $A \simeq \mathbb{R}P^{i-1}$, $B \simeq \mathbb{R}P^{n-i-1}$ e $X \setminus x \simeq \mathbb{R}P^{n-1}$, la cui coomologia a coefficienti in $\mathbb{Z}/2$ si annulla sopra le loro dimensioni. Quindi le applicazioni verticali sono isomorfismi con gli stessi ragionamenti. La dimostrazione del @lem:cup-local funziona con coefficienti in $\mathbb{Z}/2$, poiché il @thm:cup-kunneth vale sul campo $\mathbb{Z}/2$. Quindi $\alpha^i \alpha^{n-i}$ genera $H^n$.
:::

::: solution exr:cup-borsuk-ulam-proof
1. Un'applicazione dispari $g \colon S^n \to S^{n-1} \subseteq \mathbb{R}^n$ avrebbe un punto con $g(x) = g(-x) = -g(x)$, quindi $g(x) = 0$, che non sta sulla sfera.
2. La parte 2 dà $x$ con $f(x) = f(-x)$. Se $d(x, F_i) = 0$ per un $i \le n$, allora sia $x$ sia $-x$ stanno nell'insieme chiuso $F_i$. Altrimenti nessuno dei due sta in $F_1, \ldots, F_n$, quindi tutti e due stanno in $F_{n+1}$.
3. La parte 2 dà $g(x) = g(-x) = -g(x)$, quindi $g(x) = 0$.
:::

::: solution exr:cup-ham-sandwich
1. Gli insiemi $A_i \cap S_u$ e $A_i \cap S_v$ differiscono per un sottoinsieme di $A_i \cap (S_u \triangle S_v)$.
2. Sia $u' \ne 0$. Per $|x| \le r$ il valore $v' \cdot x - v_0$ tende a $u' \cdot x - u_0$ uniformemente, quindi la differenza simmetrica sta in una striscia $|u' \cdot x - u_0| \le \eta$ per $v$ vicino a $u$, con $\eta \to 0$. La striscia incontra la palla in un volume che tende a $0$. Per $u = (1, 0)$, la palla sta in $S_v$ quando $|v'| r < v_0$, e questo vale vicino a $u$, quindi $f(v) = f(u)$. Il caso $(-1, 0)$ è analogo con insiemi vuoti.
3. Poni un disco di raggio $\varepsilon$ attorno a ogni punto e applica il teorema per $n = 2$. Per $\varepsilon \to 0$, una sottosuccessione delle rette converge, poiché le rette incontrano un disco fisso. Un punto a distanza positiva dalla retta limite sta da una parte sola per $\varepsilon$ piccolo. Quindi ogni semipiano aperto contiene al più metà dei punti di ogni insieme, e i punti sulla retta si possono distribuire in modo da pareggiare le due metà.
:::

::: solution exr:cup-tn-cover
1. Per la @prop:cup-tn, $\alpha_1 \cdots \alpha_n$ è l'elemento della base $\alpha_S$ di $H^n(T^n) \cong \mathbb{Z}$ con $S = \{ 1, \ldots, n \}$, quindi non è $0$. Un prodotto di $n + 1$ classi di grado positivo ha grado almeno $n + 1$, e $H^k(T^n) = 0$ per $k > n$.
2. Sia $i \colon U \to X$ l'inclusione e $c$ un'applicazione costante omotopa a $i$. Per la parte 2 del @thm:cup-properties, $i^* = c^*$, che si fattorizza attraverso la coomologia di un punto, $0$ in grado $k \ge 1$. Quindi $i^* a = 0$, e la successione esatta $H^k(X, U) \to H^k(X) \to H^k(U)$ del @thm:coh-cohomology-axioms dà la classe.
3. Siano $a_1, \ldots, a_m$ di grado positivo, e solleva ogni $a_i$ a $b_i \in H^*(X, U_i; R)$ per la parte 2. Applicando l'@eq:cup-relative $m - 1$ volte, $b_1 \cdots b_m$ sta in $H^*(X, U_1 \cup \cdots \cup U_m; R) = H^*(X, X; R) = 0$. Il prodotto relativo coincide con quello assoluto dopo le applicazioni $j^*$, quindi $a_1 \cdots a_m = 0$. Per $T^n$ il prodotto $\alpha_1 \cdots \alpha_n$ di $n$ classi non è $0$, per la parte 1.
:::

::: solution exr:cup-whitney1938b
1. Prendi gli ordini $0 < 1 < 2 < 3$ e $3 < 2 < 1 < 0$, e sia $\varphi = \{ 0, 1 \}^*$ e $\psi = \{ 1, 2 \}^*$. Per il primo ordine, $(\varphi \smile \psi)(\{ 0, 1, 2 \}) = 1$. Per il secondo, il triangolo è $[2, 1, 0]$ con lato anteriore $\{ 1, 2 \}$ e lato posteriore $\{ 0, 1 \}$, e il valore è $0$.
2. Gli ordini danno complessi Delta $X_1$ e $X_2$ con gli stessi simplessi. Un simplesso $s$ è $[w_0, \ldots, w_n]$ in $X_1$ e $[w_{\pi(0)}, \ldots, w_{\pi(n)}]$ in $X_2$, per una permutazione $\pi = \pi_s$. L'applicazione $c(s) = \operatorname{sgn}(\pi_s) \, s$ è un isomorfismo di catene $C_\bullet(X_2) \to C_\bullet(X_1)$, poiché tutti e due i complessi sono le catene orientate dello stesso complesso simpliciale. Quindi $c^\sharp$ identifica i gruppi di cocatene, con i segni $\operatorname{sgn}(\pi_s)$. Le applicazioni di catene $\theta_2$ e $\theta_1 c$ verso le catene singolari coincidono in grado $0$ e mandano $s$ in catene contenute in $s$. Come nel passo 2 del @thm:cup-commutative, sono omotope come applicazioni di catene, quindi $\theta_2^* = c^* \theta_1^*$. Per la parte 3 del @thm:cup-properties ogni $\theta_i^*$ manda il prodotto singolare nel prodotto del suo ordine, quindi $c^*$ manda il primo prodotto nel secondo in coomologia.
3. $\psi(\varphi \frown \sigma) = \varphi(\sigma | [v_0, \ldots, v_p]) \, \psi(\sigma | [v_p, \ldots, v_n])$, che è l'@eq:cup-cup.
:::

::: solution exr:cup-hopf1931
1. L'uguaglianza $h(z_1, z_2) = [1 : 0]$ significa $z_2 = 0$, quindi $|z_1| = 1$. Analogamente per $[0 : 1]$.
2. Con $z_1 = x_1 + i x_2$ e $z_2 = x_3 + i x_4$, la proiezione da $(0, 0, -1, 0)$ è $(x_1, x_2, x_4) / (1 + x_3)$. Manda $C_1$ sulla circonferenza unitaria nel piano delle prime due coordinate, e $C_2$ sul terzo asse. L'asse incontra il disco unitario solo nel suo centro.
3. Su $S^3 \setminus C_1$, $z_2 \ne 0$. Le applicazioni $(z_1, z_2) \mapsto ((1 - t) z_1, z_2) / | \cdot |$ lo retraggono per deformazione su $C_2$. Quindi $\pi_1(S^3 \setminus C_1) \cong \mathbb{Z}$, generato da $C_2$, e $C_2$ non è nullomotopa lì. L'invariante di Hopf di $h$ è il numero di allacciamento $1$ delle due circonferenze, e coincide con $H(h) = \pm 1$ del @thm:cup-hopf-map.
:::
