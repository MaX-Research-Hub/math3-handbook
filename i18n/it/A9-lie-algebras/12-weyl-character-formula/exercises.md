---
title: Esercizi
source: content/A9-lie-algebras/12-weyl-character-formula/exercises.md
source_hash: "c422807a"
translator: agent
reviewed_by: ""
---

::: exercise exr:wchf-dims-sl3 {level=1}
1. Trova $\dim L(a, b)$ per $\mathfrak{sl}_3$ e per tutti gli $a, b \geq 0$ con $a + b \leq 3$.
2. Perché $\tfrac12(a + 1)(b + 1)(a + b + 2)$ è sempre un numero intero?
:::

::: exercise exr:wchf-product-sl2 {level=1}
Sia $x = e^{\omega_1}$ per $\mathfrak{sl}_2$.

1. Scrivi $\operatorname{ch}(V(2) \otimes V(1))$ come polinomio di Laurent in $x$.
2. Scompongi $V(2) \otimes V(1)$ in moduli irriducibili.
:::

::: exercise exr:wchf-rho-g2 {level=1}
Sia $\alpha_1$ la radice semplice corta di $G_2$. Elenca le radici positive e dimostra che $\rho = 5\alpha_1 + 3\alpha_2$. Poi verifica con $\langle\alpha_1, \alpha_2\rangle = -1$ e $\langle\alpha_2, \alpha_1\rangle = -3$ che $\langle\rho, \alpha_1\rangle = \langle\rho, \alpha_2\rangle = 1$.
:::

::: exercise exr:wchf-tensor-other-side {level=2}
Scompongi $L(1, 1) \otimes L(1, 0)$ per $\mathfrak{sl}_3$ ancora una volta, ora aggiungendo i pesi di $L(1, 0)$ a $(1, 1) + \rho$. Confronta il lavoro con quello dell'@ex:wchf-tensor-adjoint.
:::

::: exercise exr:wchf-rho-pairs {level=2}
Dimostra la @prop:wchf-rho in un altro modo, senza calcolare $s_i\rho$.

1. Dimostra che $\sum \langle\beta, \alpha_i\rangle = 0$, dove $\beta$ varia tra le radici positive diverse da $\alpha_i$. Accoppia $\beta$ con $s_i\beta$.
2. Deduci che $\langle\rho, \alpha_i\rangle = 1$ e $\rho = \omega_1 + \dots + \omega_\ell$.
:::

::: exercise exr:wchf-casimir-lowest {level=2}
Sia $\lambda \in \Lambda^+$ e sia $w_0$ l'elemento più lungo di $W$.

1. Calcola il valore dell'elemento di Casimir della forma di Killing su $L(\lambda)$ a partire da un vettore $u \neq 0$ di peso $w_0\lambda$. Dimostra che il risultato è il numero della @prop:wchf-casimir-value.
2. Calcola l'elemento di Casimir della forma $\operatorname{tr}(xy)$ di $\mathfrak{sl}_3$ sul vettore $e_1 \in \mathbb{C}^3$ a partire dalle matrici $E_{ij}$. Confronta con l'@eq:wchf-casimir-sl3.
:::

::: exercise exr:wchf-zero-weight {level=2}
Usa la formula di Freudenthal per dimostrare che il peso $0$ del modulo $L(1, 1)$ di $\mathfrak{sl}_3$ ha molteplicità $2$.
:::

::: exercise exr:wchf-a2-denominator {level=2}
Dimostra l'identità del denominatore per $A_2$ moltiplicando il prodotto. Scrivi $a = e^{\alpha_1/2}$ e $b = e^{\alpha_2/2}$ e trova l'elemento $w$ per ciascuno dei sei termini.
:::

::: exercise exr:wchf-g2-dims {level=2}
Per $G_2$ costruisci una tabella con i numeri $(\lambda + \rho, \alpha)$ per le sei radici positive $\alpha$ e per $\lambda = 0$, $(1, 0)$, $(0, 1)$, $(2, 0)$ e $(1, 1)$. Usa $(\alpha_1, \alpha_1) = 2$. Deduci le dimensioni $7$, $14$, $27$ e $64$.
:::

::: exercise exr:wchf-linked {level=2}
Questo esercizio dimostra un'implicazione del @thm:wchf-harish-chandra.

1. Sia $\tau \in \Lambda$, sia $\alpha_i$ una radice semplice e poni $\tau' = s_i(\tau + \rho) - \rho$. Dimostra che $\tau' = \tau - k\alpha_i$ con $k = \langle\tau + \rho, \alpha_i\rangle$.
2. Dimostra che $\chi_\tau = \chi_{\tau'}$. Usa il @lem:hwm-simple-step per $k \geq 1$.
3. Dimostra che $\chi_\tau = \chi_{w(\tau + \rho) - \rho}$ per ogni $w \in W$ e ogni $\tau \in H^*$. Per $z$ fisso, dimostra prima che $\chi_\tau(z)$ è un polinomio nelle coordinate di $\tau$.
:::

::: exercise exr:wchf-strings {level=3}
Dimostra il @thm:wchf-freudenthal con i moduli di $\mathfrak{sl}_2$ al posto dell'@eq:wchf-trace-step. Sia $V = L(\lambda)$, sia $\mu \in \Lambda$ e $\alpha \in \Phi^+$, e siano $e, h, f$ la terna di $\alpha$.

1. In $V(m)$ con la base $v_0, \dots, v_m$ dimostra che $efv_i = (i + 1)(m - i)v_i$, e che questo numero è la somma degli autovalori di $h$ su $v_0, \dots, v_i$.
2. Scompongi $\bigoplus_{k \in \mathbb{Z}} V_{\mu + k\alpha}$ rispetto a $e, h, f$. Dimostra che la traccia di $ef$ su $V_\mu$ è $\sum_{k \geq 0} \langle\mu + k\alpha, \alpha\rangle\, m(\mu + k\alpha)$. Considera con cura gli addendi $V(m)$ privi di vettori in $V_\mu$.
3. Dimostra la formula di Freudenthal.
:::

::: exercise exr:wchf-laplacian {level=3}
Dimostra il @thm:wchf-character-formula senza moduli di Verma. Lavora con coefficienti complessi nell'anello di gruppo di $\tfrac12\Lambda$ e scrivi $\chi = \operatorname{ch} L(\lambda)$. Definisci le applicazioni lineari $\mathcal{L}(e^\mu) = (\mu, \mu)e^\mu$ e $\nabla_\alpha(e^\mu) = (\mu, \alpha)e^\mu$, e l'applicazione bilineare $B(e^\mu, e^\nu) = (\mu, \nu)e^{\mu + \nu}$.

1. Dimostra che $\mathcal{L}(fg) = \mathcal{L}(f)g + 2B(f, g) + f\mathcal{L}(g)$.
2. Sia $G_\alpha = \sum_\mu g_\alpha(\mu)e^\mu$ con le tracce $g_\alpha(\mu)$ della dimostrazione del @thm:wchf-freudenthal. Dimostra che $(1 - e^{-\alpha})G_\alpha = \nabla_\alpha(\chi)$ e $(\lambda, \lambda + 2\rho)\chi = \mathcal{L}(\chi) + \sum_{\alpha \in \Phi^+} (1 + e^{-\alpha})G_\alpha$.
3. Deduci che $\mathcal{L}(D\chi) = \lvert\lambda + \rho\rvert^2D\chi$.
4. Dimostra la formula dei caratteri.
:::

::: exercise exr:wchf-q-dimension {level=3}
Sia $\lambda \in \Lambda^+$. Per un peso $\mu = \lambda - \sum k_i\alpha_i$ di $L(\lambda)$ chiama $\sum k_i$ la sua profondità. Sia $d_j$ la somma delle molteplicità dei pesi di profondità $j$.

1. Applica l'identità del denominatore al sistema di radici duale $\Phi^\vee$ e dimostra che per $q > 0$ reale con $q \neq 1$ vale
$$ \sum_{j \geq 0} d_jq^j = \prod_{\alpha \in \Phi^+} \frac{1 - q^{\langle\lambda + \rho, \alpha\rangle}}{1 - q^{\langle\rho, \alpha\rangle}} . $$
2. Deduci il @thm:wchf-dimension per un limite.
3. Trova tutti i $d_j$ per il modulo $L(2, 2)$ di $\mathfrak{sl}_3$.
:::

::: exercise exr:wchf-kostant-recursion {level=3}
Dimostra la @prop:wchf-kostant dalla formula dei caratteri senza dividere per $D$.

1. Dimostra che $\sum_{w \in W} \varepsilon(w)\,m_\lambda(\mu + \rho - w\rho)$ è $\varepsilon(u)$ se $\mu + \rho = u(\lambda + \rho)$ per un certo $u \in W$, e $0$ altrimenti.
2. Dimostra che $\sum_{w \in W} \varepsilon(w)\,p(\gamma - (\rho - w\rho))$ è $1$ per $\gamma = 0$ e $0$ per tutti gli altri $\gamma \in Q$. Usa solo il @lem:wchf-verma-character e l'identità del denominatore.
3. Dimostra che il secondo membro dell'@eq:wchf-kostant ha la proprietà del punto 1. Deduci la proposizione per induzione dal peso massimo verso il basso.
:::

::: exercise exr:wchf-kostant-source {level=4 source=kostant1959}
L'articolo di Kostant esprime le molteplicità mediante la funzione di partizione. Ecco due conseguenze della sua formula.

1. Siano $\lambda \in \Lambda^+$ e $\gamma = \sum k_i\alpha_i \in Q^+$, e supponiamo che $\langle\lambda, \alpha_j\rangle \geq k_i$ per tutti $i$ e $j$. Dimostra che $m_\lambda(\lambda - \gamma) = p(\gamma)$. Quindi nelle vicinanze del peso massimo, $L(\lambda)$ assomiglia al modulo di Verma.
2. Sia $\mathfrak{g} = \mathfrak{sl}_3$ e sia $\mu = \lambda - k\alpha_1 - l\alpha_2$ dominante con $\lambda = (a, b)$ e $k, l \geq 0$. Dimostra che $m_\lambda(\mu) = \min(k, l, a, b) + 1$.
3. Verifica il punto 2 per i cinque pesi dominanti di $L(2, 2)$.
:::

::: exercise exr:wchf-adjoint-zero {level=4 source=freudenthal1954}
Questo esercizio usa la formula dell'articolo di Freudenthal del 1954. Sia $\mathfrak{g}$ semplice, quindi $\Phi$ è irriducibile.

1. Sia $\theta$ la radice massima, quindi $\mathfrak{g} \cong L(\theta)$. Dimostra dalla formula di Freudenthal in $\mu = 0$ che $\dim H = \sum_{\alpha \in \Phi} (\alpha, \alpha)$, e dimostra questa uguaglianza anche dall'@eq:rtsp-form-as-sum.
2. Chiama corte le radici di lunghezza minima. Dimostra che esattamente una radice corta $\theta_s$ è dominante.
3. Dimostra che i pesi non nulli di $L(\theta_s)$ sono le radici corte, con molteplicità $1$. Poi dimostra che il peso $0$ ha molteplicità $N_s/(1 + \langle\rho, \theta_s\rangle)$, dove $N_s$ è il numero delle radici corte.
4. Trova $\dim L(\theta_s)$ per $B_n$, $C_n$, $F_4$ e $G_2$. Per $F_4$ usa le radici $\pm\varepsilon_i$, $\pm\varepsilon_i \pm \varepsilon_j$ e $\tfrac12(\pm\varepsilon_1 \pm \varepsilon_2 \pm \varepsilon_3 \pm \varepsilon_4)$, con $\rho = \tfrac12(11, 5, 3, 1)$.
:::

::: exercise exr:wchf-compute {level=2 compute=true}
1. Scrivi un programma per l'@alg:wchf-freudenthal. Trova le molteplicità dei pesi dominanti dei moduli $L(2, 2)$ e $L(3, 3)$ di $\mathfrak{sl}_3$. Verifica le dimensioni $27$ e $64$.
2. Scrivi un programma per l'@alg:wchf-dimension. Trova $\dim L(\omega_8)$ e $\dim L(\omega_1)$ per $E_8$.
:::

::: exercise exr:wchf-lean {level=2 lean=true}
Dimostra in Lean che il prodotto sulle tre radici positive di $\mathfrak{sl}_3$ nella formula di Weyl per la dimensione è $27$ in $(2, 2)$ e $64$ in $(3, 3)$.

```lean
import Mathlib

example :
    ((2 + 1) / 1 * ((2 + 1) / 1) * ((2 + 2 + 2) / 2) : ℚ) = 27 ∧
      ((3 + 1) / 1 * ((3 + 1) / 1) * ((3 + 3 + 2) / 2) : ℚ) = 64 := by
  sorry
```
:::
