---
title: Esercizi
source: content/A9-lie-algebras/11-highest-weight-modules/exercises.md
source_hash: "e64bcebf"
translator: agent
reviewed_by: ""
---

::: exercise exr:hwm-fundamental-a2 {level=1}
1. Risolvi $\langle\omega_i, \alpha_j\rangle = \delta_{ij}$ per $A_2$ con $\omega_i = x\alpha_1 + y\alpha_2$. Dimostra che $\omega_1 = \tfrac13(2\alpha_1 + \alpha_2)$ e $\omega_2 = \tfrac13(\alpha_1 + 2\alpha_2)$.
2. Supponi che le radici abbiano lunghezza $\sqrt2$. Calcola $\lvert\omega_1\rvert$ e l'angolo tra $\omega_1$ e $\omega_2$.
:::

::: exercise exr:hwm-index-a2 {level=1}
Siano $\Lambda$ e $Q$ i reticoli di $A_2$. Non usare la @prop:hwm-index.

1. Dimostra che $a\omega_1 + b\omega_2 \in Q$ se e solo se $a - b$ è divisibile per $3$.
2. Deduci che $\Lambda/Q$ ha ordine $3$ e che $0$, $\omega_1$ e $\omega_2$ rappresentano i suoi elementi.
:::

::: exercise exr:hwm-triangles {level=1}
Sia $\mathfrak{g} = \mathfrak{sl}_3$, con radici semplici $\alpha_1$ e $\alpha_2$.

1. Scrivi i pesi di $\mathbb{C}^3$ e del suo duale nella forma $\lambda - k\alpha_1 - l\alpha_2$, dove $\lambda$ è il peso massimo.
2. Per ciascuno dei sei pesi $\mu$ trova la coppia $(\mu(h_{\alpha_1}), \mu(h_{\alpha_2}))$.
:::

::: exercise exr:hwm-partition {level=1}
1. Per $\mathfrak{sl}_3$ elenca le famiglie che $p(2\alpha_1 + 2\alpha_2) = 3$ conta.
2. Siano le radici positive $\alpha_1$, $\alpha_2$, $\alpha_1 + \alpha_2$ e $\alpha_1 + 2\alpha_2$, come in $B_2$. Elenca le famiglie per $\alpha_1 + 2\alpha_2$.
3. Dimostra che $p(\gamma) \geq 1$ per ogni $\gamma \in Q^+$, e che $p(k\alpha_i) = 1$ per ogni radice semplice $\alpha_i$ e ogni intero $k \geq 0$.
:::

::: exercise exr:hwm-index-rank-two {level=2}
1. Per $B_2$ dimostra direttamente che $a\omega_1 + b\omega_2 \in Q$ se e solo se $b$ è pari. Per $G_2$ dimostra direttamente che $\omega_1$ e $\omega_2$ appartengono a $Q$.
2. Per $A_{n-1}$ dimostra che $\Lambda/Q$ è ciclico di ordine $n$, generato dalla classe di $\omega_1$. Usa l'applicazione $\sum c_i\varepsilon_i \mapsto \sum c_i$.
:::

::: exercise exr:hwm-finite-dominant {level=2}
Questa è una seconda dimostrazione della @prop:hwm-finite-dominant. Sia $V$ un modulo irriducibile di dimensione finita e sia $h \in H$ l'elemento tale che $\alpha_i(h) = 1$ per ogni $i$.

1. Sia $\lambda$ un peso di $V$ per cui la parte reale di $\lambda(h)$ è la più grande possibile. Dimostra che ogni $v \in V_\lambda$ non nullo è un vettore di peso massimo.
2. Dimostra che $\mu(h) < \lambda(h)$ per ogni altro peso $\mu$ di $V$, nel senso che $\lambda(h) - \mu(h)$ è un intero $\geq 1$.
3. Applica questo a $\mu = s_i\lambda$ e deduci che $\lambda$ è dominante.
:::

::: exercise exr:hwm-sl-n-fundamental {level=2}
Sia $\mathfrak{g} = \mathfrak{sl}_n$.

1. Dimostra che un vettore di $\Lambda^k\mathbb{C}^n$ annullato da $E_{12}, E_{23}, \dots, E_{n-1,n}$ è un multiplo di $e_1 \wedge \dots \wedge e_k$. Deduci con il teorema di Weyl che $\Lambda^k\mathbb{C}^n$ è irriducibile.
2. Siano $p_1, \dots, p_{n-1} \geq 0$ interi. Trova un vettore di peso massimo di peso $\sum p_k\omega_k$ in un prodotto tensoriale di potenze esteriori di $\mathbb{C}^n$.
3. Deduci, senza il @thm:hwm-dominant-finite, che $L(\lambda)$ ha dimensione finita per ogni peso dominante $\lambda$ di $\mathfrak{sl}_n$.
:::

::: exercise exr:hwm-verma-free {level=2}
Questa è una seconda dimostrazione della @prop:hwm-verma-free, senza somme dirette di prodotti tensoriali. Sia $I_\lambda$ l'ideale sinistro di $U(\mathfrak{g})$ generato da $\mathfrak{n}^+$ e da tutti gli $h - \lambda(h)$ con $h \in H$.

1. Dimostra che $U(\mathfrak{g}) = U(\mathfrak{n}^-) \oplus I_\lambda$ come spazi vettoriali.
2. Dimostra che $U(\mathfrak{g})/I_\lambda$ è un modulo di peso massimo di peso massimo $\lambda$, e che le classi dei monomi $y^a$ ne costituiscono una base.
3. Dimostra che $U(\mathfrak{g})/I_\lambda \cong M(\lambda)$. Deduci che i vettori $y^av_\lambda$ sono linearmente indipendenti.
:::

::: exercise exr:hwm-sl2-verma {level=2}
Sia $\mathfrak{g} = \mathfrak{sl}_2$ e $\lambda \in \mathbb{C}$. Questo esercizio trova i sottomoduli di $M(\lambda)$ in un secondo modo. Usa solo le formule @eq:hwm-sl2-action e il fatto che $c$ è il numero $\tfrac12\lambda(\lambda + 2)$ su $M(\lambda)$.

1. Sia $W \neq 0$ un sottomodulo e sia $i$ l'indice più piccolo tale che $v_i \in W$. Dimostra che $i$ esiste e che $v_i$ è un vettore di peso massimo.
2. Usa $c$ per dimostrare che $i = 0$, oppure che $\lambda$ è un intero $\geq 0$ e $i = \lambda + 1$. Trova tutti i sottomoduli di $M(\lambda)$.
3. Calcola $\dim \operatorname{Hom}(M(\mu), M(\lambda))$ per tutti $\lambda, \mu \in \mathbb{C}$.
:::

::: exercise exr:hwm-endomorphisms {level=2}
Sia $V$ un modulo di peso massimo di peso massimo $\lambda$.

1. Dimostra che ogni omomorfismo $V \to V$ è una moltiplicazione per un numero.
2. Dimostra che ogni elemento del centro di $U(\mathfrak{g})$ agisce su $V$ come un numero, e che questo numero dipende solo da $\lambda$.
:::

::: exercise exr:hwm-depth {level=2 compute=true}
La profondità del peso $\lambda - (k_1\alpha_1 + \dots + k_\ell\alpha_\ell)$ di $M(\lambda)$ è $k_1 + \dots + k_\ell$.

1. Usa l'@alg:hwm-verma-dims per calcolare $p(a\alpha_1 + b\alpha_2)$ per $\mathfrak{sl}_3$ e tutti $a + b \leq 4$. Sia $d_k$ la somma delle molteplicità in profondità $k$. Calcola $d_0, \dots, d_4$.
2. Fai lo stesso per $B_2$, con le radici positive dell'@exr:hwm-partition.
3. Dimostra che $d_k = \lfloor (k + 2)^2/4 \rfloor$ per $\mathfrak{sl}_3$ e ogni $k \geq 0$.
:::

::: exercise exr:hwm-lean {level=2 lean=true}
In Mathlib, `LieModule.genWeightSpace M χ` è lo spazio di peso generalizzato di una funzione `χ` in un modulo `M` su un'algebra di Lie nilpotente. La dimensione di `M` può essere infinita. Dimostra in Lean che due di questi spazi, per funzioni diverse, hanno intersezione $0$. Usa `LieModule.iSupIndep_genWeightSpace`, che afferma che tutti questi spazi sono indipendenti.

```lean
import Mathlib

example (L M : Type*) [LieRing L] [LieAlgebra ℂ L] [LieRing.IsNilpotent L]
    [AddCommGroup M] [Module ℂ M] [LieRingModule L M] [LieModule ℂ L M]
    (χ ψ : L → ℂ) (h : χ ≠ ψ) :
    Disjoint (LieModule.genWeightSpace M χ) (LieModule.genWeightSpace M ψ) := by
  sorry
```
:::

::: exercise exr:hwm-structure {level=3}
Sia $V$ un modulo di peso massimo di peso massimo $\lambda$, generato dal vettore di peso massimo $v$. Definiamo la funzione lineare $\xi : V \to \mathbb{C}$ ponendo $\xi(v) = 1$ e $\xi(V_\mu) = 0$ per $\mu \neq \lambda$. Sia
$$ V' = \{w \in V : \xi(uw) = 0 \text{ per ogni } u \in U(\mathfrak{g})\} . $$

1. Dimostra che $V'$ è un sottomodulo, che $V' \neq V$ e che $V'$ contiene ogni sottomodulo $W \neq V$. Questa è una seconda dimostrazione del punto 4 del @thm:hwm-structure.
2. Dimostra che è sufficiente verificare la condizione per $u \in U(\mathfrak{n}^+)$.
3. Siano $\mathfrak{g} = \mathfrak{sl}_3$ e $V = M(\lambda)$, e poni $a = \lambda(h_{\alpha_1})$, $b = \lambda(h_{\alpha_2})$. Applica $E_{23}E_{12}$ e $E_{12}E_{23}$ a $E_{21}E_{32}v$ e a $E_{32}E_{21}v$. Calcola la dimensione di $L(\lambda)$ nel peso $\lambda - \alpha_1 - \alpha_2$ per tutti $a, b \in \mathbb{C}$. Confronta il risultato con le figure della @sec:hwm-opening.
:::

::: exercise exr:hwm-dominant-finite {level=3}
Sia $\lambda$ un peso dominante, $m_i = \langle\lambda, \alpha_i\rangle$ e sia $v = v_\lambda$ il vettore di peso massimo di $M(\lambda)$. Sia $N'$ il sottomodulo di $M(\lambda)$ generato dai vettori $f_1^{m_1+1}v, \dots, f_\ell^{m_\ell+1}v$.

1. Dimostra che $M(\lambda)/N' \neq 0$.
2. Dimostra che $M(\lambda)/N'$ ha dimensione finita.
3. Deduci che $N' = N(\lambda)$.
4. Per $\mathfrak{sl}_3$ e $\lambda = \omega_1$ calcola la dimensione di $L(\lambda)$ in $\lambda - \alpha_1 - \alpha_2$ a partire da queste relazioni.
:::

::: exercise exr:hwm-dual {level=3}
Sia $V = L(\lambda)$ con $\lambda \in \Lambda^+$.

1. Dimostra che $V_{w_0\lambda}$ è generato da un vettore $u$ e che $f_iu = 0$ per ogni $i$.
2. Sia $\xi \in V^*$ uguale a $1$ su $u$ e a $0$ su tutti gli altri spazi di peso. Dimostra che $\xi$ è un vettore di peso massimo di $V^*$ e calcola il suo peso. Deduci la @prop:hwm-dual una seconda volta, con il teorema di Weyl o con il @cor:hwm-irreducible.
3. Dimostra che il prodotto esterno dà un omomorfismo non nullo di moduli di $\mathfrak{sl}_n$, $\Lambda^k\mathbb{C}^n \otimes \Lambda^{n-k}\mathbb{C}^n \to \Lambda^n\mathbb{C}^n$, e che l'ultimo modulo è banale. Deduci $(\Lambda^k\mathbb{C}^n)^* \cong \Lambda^{n-k}\mathbb{C}^n$.
4. Per quali $(a, b)$ il modulo $L(a, b)$ di $\mathfrak{sl}_3$ è isomorfo al suo duale?
:::

::: exercise exr:hwm-small-modules {level=3}
1. Sia $\mathfrak{g}$ di tipo $B_2$ e sia $v$ un vettore di peso massimo di $L(0, 1)$. Dimostra che $v$, $f_2v$, $f_1f_2v$ e $f_2f_1f_2v$ formano una base. Calcola l'azione di $e_1, e_2, f_1, f_2$ su di essi.
2. Calcola i pesi di $L(0, 1) \otimes L(0, 1)$ con le loro molteplicità e decomponi questo modulo in irriducibili.
3. Sia $\mathfrak{g}$ di tipo $G_2$ e sia $v$ un vettore di peso massimo di $L(1, 0)$. Dimostra che $f_1f_2f_1^2f_2f_1v \neq 0$ ed elenca i pesi dei sette vettori lungo il cammino.
4. Per $G_2$ calcola le molteplicità dei pesi di $\Lambda^2L(1, 0)$. Dimostra che $\Lambda^2L(1, 0) \cong L(0, 1) \oplus L(1, 0)$.
:::

::: exercise exr:hwm-verma-maps {level=4 source=verma1968}
Sia $\mathfrak{g} = \mathfrak{sl}_3$, $\beta = \alpha_1 + \alpha_2$, $f_1 = E_{21}$ e $f_2 = E_{32}$. Per $\lambda \in H^*$ poniamo $A = (\lambda + \rho)(h_{\alpha_1})$ e $B = (\lambda + \rho)(h_{\alpha_2})$. Allora $(\lambda + \rho)(h_\beta) = A + B$. Supponiamo che $n = A + B$ sia un intero $\geq 1$. Cerchiamo un vettore di peso massimo di peso $\lambda - n\beta$ in $M(\lambda)$.

1. Per $n = 1$ trova numeri $c_1, c_2$, non entrambi nulli, tali che $(c_1f_1f_2 + c_2f_2f_1)v_\lambda$ sia un vettore di peso massimo.
2. Per ogni $A \in \mathbb{C}$ poniamo
$$ F(A) = \sum_{k=0}^{n} (-1)^k \binom{A}{k} f_1^{n-k} (\operatorname{ad} f_1)^k(f_2^n) \in U(\mathfrak{n}^-) . $$
Dimostra che $F(A) \neq 0$, e che $f_1^{A-n}F(A) = f_2^nf_1^A$ per ogni intero $A \geq n$.
3. Sia $A \geq n$ un intero. Dimostra che $F(A)v_\lambda$ è un vettore di peso massimo.
4. Dimostra la stessa cosa per ogni $A \in \mathbb{C}$. Deduci per $\mathfrak{sl}_3$ che $\mu \preceq \lambda$ implica l'esistenza di un omomorfismo non nullo $M(\mu) \to M(\lambda)$.
:::

::: exercise exr:hwm-harish-chandra {level=4 source=harishchandra1951}
Questo esercizio costruisce il modulo irriducibile $L(\lambda)$ come quoziente di $U(\mathfrak{g})$, senza prodotti tensoriali. Sia $\lambda \in H^*$.

1. Dimostra che $U(\mathfrak{g}) = U(H) \oplus \bigl(\mathfrak{n}^-U(\mathfrak{g}) + U(\mathfrak{g})\mathfrak{n}^+\bigr)$.
2. Sia $\pi : U(\mathfrak{g}) \to U(H)$ la proiezione e sia $\psi(u)$ il valore di $\lambda$ su $\pi(u)$: l'omomorfismo di algebre $U(H) \to \mathbb{C}$ con $h \mapsto \lambda(h)$ è applicato a $\pi(u)$. Dimostra che $\psi(uh) = \lambda(h)\psi(u)$ e $\psi(ux) = 0$ per $u \in U(\mathfrak{g})$, $h \in H$ e $x \in \mathfrak{n}^+$.
3. Sia $J_\lambda = \{u \in U(\mathfrak{g}) : \psi(u'u) = 0 \text{ per ogni } u' \in U(\mathfrak{g})\}$. Dimostra che $J_\lambda$ è un ideale sinistro diverso da $U(\mathfrak{g})$ che contiene $\mathfrak{n}^+$ e tutti gli elementi $h - \lambda(h)$.
4. Dimostra che $J_\lambda$ è l'unico ideale sinistro massimale contenente questi elementi, e che $U(\mathfrak{g})/J_\lambda \cong L(\lambda)$.
:::
