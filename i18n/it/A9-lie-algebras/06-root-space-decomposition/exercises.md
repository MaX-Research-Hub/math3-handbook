---
title: Esercizi
source: content/A9-lie-algebras/06-root-space-decomposition/exercises.md
source_hash: "583d7b0f"
translator: agent
reviewed_by: ""
---

Se un esercizio non dice altro, $L$ è un'algebra di Lie semisemplice su $\mathbb{C}$, $H$ è una sottoalgebra torale massimale e $\Phi$ è l'insieme delle radici.

::: exercise exr:rtsp-sl3-roots {level=1}
Poni $\alpha_1 = \varepsilon_1 - \varepsilon_2$ e $\alpha_2 = \varepsilon_2 - \varepsilon_3$ in $\mathfrak{sl}_3$. Scrivi tutte e sei le radici come combinazioni di $\alpha_1$ e $\alpha_2$, dai un vettore radice per ciascuna e trova i loro valori in $\operatorname{diag}(3, -1, -2)$.
:::

::: exercise exr:rtsp-toral-sl2 {level=1}
1. Dimostra che le sottoalgebre torali di $\mathfrak{sl}_2(\mathbb{C})$ sono $0$ e le rette $\mathbb{C}x$ con $x \neq 0$ semisemplice.
2. Quali tra le rette generate da $e + h$, $e - f$ e $h + e - f$ sono torali?
:::

::: exercise exr:rtsp-a2-strings {level=1}
Siano $\alpha_1, \alpha_2$ le radici di $\mathfrak{sl}_3$ dell'@exr:rtsp-sl3-roots. Per ogni radice $\alpha \neq \pm\alpha_2$ trova la stringa di $\alpha_2$ lungo $\alpha$, e confronta $r - q$ con $\alpha_2(h_\alpha)$.
:::

::: exercise exr:rtsp-tensor-dual {level=1}
Trova i pesi delle matrici diagonali di $\mathfrak{sl}_3$ su $\mathbb{C}^3 \otimes (\mathbb{C}^3)^*$, con le loro molteplicità. Confrontali con i pesi del modulo aggiunto.
:::

::: exercise exr:rtsp-toral-abelian {level=2}
Dai una seconda dimostrazione della @prop:rtsp-toral-abelian. Siano $x, y$ in una sottoalgebra torale con $[x, y] = ay$ e $a \neq 0$. Applica il @cor:nsol-triangular al sottospazio generato da $\operatorname{ad} x$ e $\operatorname{ad} y$.
:::

::: exercise exr:rtsp-additive {level=2}
Dai una seconda dimostrazione di $L_\alpha V_\mu \subseteq V_{\mu + \alpha}$. Dimostra che $x \otimes v \mapsto xv$ è un omomorfismo di $L$-moduli $L \otimes V \to V$, e trova il peso di $x \otimes v$.
:::

::: exercise exr:rtsp-orthogonality {level=2}
Dai una seconda dimostrazione del punto 1 della @prop:rtsp-orthogonality dalla definizione di $\kappa$ come traccia. Come agisce $\operatorname{ad} x \operatorname{ad} y$ sugli spazi di peso di $L$?
:::

::: exercise exr:rtsp-sp4 {level=2}
Scrivi l'elemento generale di $\mathfrak{sp}_4$ come una matrice $4 \times 4$ con dieci parametri. Ricava $H$, le otto radici e gli spazi delle radici senza usare la @prop:rtsp-classical-roots.
:::

::: exercise exr:rtsp-sln-length {level=2}
Per una radice $\alpha$ di $\mathfrak{sl}_n$ conta le radici $\gamma$ con $\langle\gamma, \alpha\rangle = 2, 1, 0, -1, -2$. Deduci $(\alpha, \alpha) = \tfrac1n$ dall'@eq:rtsp-length.
:::

::: exercise exr:rtsp-direct-sum {level=2}
Sia $L = L_1 \oplus L_2$ con ideali semisemplici $L_1$ e $L_2$, e sia $H_i$ una sottoalgebra torale massimale di $L_i$ con l'insieme delle radici $\Phi_i$. Dimostra che $H = H_1 \oplus H_2$ è una sottoalgebra torale massimale di $L$. Trova le radici di $L$, e dimostra che radici provenienti da addendi diversi sono ortogonali.
:::

::: exercise exr:rtsp-compute {level=2 compute=true}
Usa le funzioni Go `SP`, `SO` e `Roots` per stampare le radici di $\mathfrak{sp}_4$ e $\mathfrak{so}_5$ con le diagonali delle loro coradici. Confronta l'uscita con l'@eq:rtsp-classical-coroots.
:::

::: exercise exr:rtsp-lean {level=2 lean=true}
Dimostra in Lean che gli spazi delle radici di un'algebra di Lie con forma di Killing non degenere hanno dimensione $1$. Usa `LieAlgebra.IsKilling.finrank_rootSpace_eq_one`.

```lean
import Mathlib

open LieAlgebra LieModule

example (K L : Type*) [Field K] [CharZero K] [LieRing L] [LieAlgebra K L]
    [FiniteDimensional K L] [LieAlgebra.IsKilling K L]
    (H : LieSubalgebra K L) [H.IsCartanSubalgebra] [IsTriangularizable K H L]
    (α : Weight K H L) (hα : α.IsNonZero) :
    Module.finrank K (rootSpace H α) = 1 := by
  sorry
```
:::

::: exercise exr:rtsp-dim-one {level=3}
Dai una seconda dimostrazione del @thm:rtsp-dim-one con le tracce. Considera la somma di $\mathbb{C}f_\alpha$, $H$ e tutti gli $L_{k\alpha}$ con $k \geq 1$, e calcola la traccia di $\operatorname{ad} h_\alpha$ su di essa in due modi.
:::

::: exercise exr:rtsp-string {level=3}
Dai una seconda dimostrazione della @prop:rtsp-string che non usi il @cor:sltw-count. Per un intervallo di interi $a \leq i \leq b$ tale che tutti i $\beta + i\alpha$ siano radici e $\beta + (a - 1)\alpha$, $\beta + (b + 1)\alpha$ non lo siano, calcola la traccia di $\operatorname{ad} h_\alpha$ sulla somma degli $L_{\beta + i\alpha}$.
:::

::: exercise exr:rtsp-so-odd {level=3}
Sia $V = \mathbb{C}^{2n+1}$ con la forma simmetrica $B$ della Sezione 6.9. Per $v, w \in V$ sia $\varphi(v \wedge w)$ l'operatore $u \mapsto B(w, u)v - B(v, u)w$. Dimostra che $\varphi$ è un isomorfismo di $\mathfrak{so}_{2n+1}$-moduli da $\Lambda^2V$ su $\mathfrak{so}_{2n+1}$. Deduci le radici di $\mathfrak{so}_{2n+1}$ dai pesi di $V$.
:::

::: exercise exr:rtsp-nilpotent-cartan {level=3}
1. Sia $L$ un'algebra di Lie nilpotente di dimensione finita su $\mathbb{C}$, e sia $K \neq L$ una sottoalgebra. Mostra con il @thm:nsol-engel-common che $N_L(K) \neq K$.
2. Deduci che $L$ è la sua unica sottoalgebra di Cartan. Verifica questo sull'algebra di Heisenberg per $K = \mathbb{C}p$: quali elementi normalizzano $K$?
:::

::: exercise exr:rtsp-sln-conjugate {level=4 source=humphreys1972}
Sia $n \geq 2$, e sia $D$ lo spazio delle matrici diagonali in $\mathfrak{sl}_n(\mathbb{C})$.

1. Sia $T$ una sottoalgebra torale di $\mathfrak{sl}_n$. Dimostra che $gTg^{-1} \subseteq D$ per un certo $g \in \operatorname{SL}_n(\mathbb{C})$.
2. Deduci che ogni sottoalgebra torale massimale di $\mathfrak{sl}_n$ è $gDg^{-1}$ per un certo $g \in \operatorname{SL}_n(\mathbb{C})$.
3. Sia $K$ una sottoalgebra di Cartan di $\mathfrak{sl}_n$. Dimostra che $K$ contiene $x_s$ e $x_n$ per ogni $x \in K$, e che gli $x_s$ formano una sottoalgebra torale $T$ con $[T, K] = 0$.
4. Dimostra che $K = T$, e che $K$ è una sottoalgebra torale massimale. Considera gli spazi di peso di $T$ su $\mathbb{C}^n$, e usa l'@exr:rtsp-nilpotent-cartan.
:::

::: exercise exr:rtsp-g2 {level=4 source=killing1888b}
Killing studiò le radici dell'equazione caratteristica $\det(t - \operatorname{ad} x) = 0$. Sia $\dim H = 2$, e siano $\alpha, \beta \in \Phi$ con $\beta(h_\alpha) = -3$ e $\alpha(h_\beta) = -1$.

1. Dimostra che le $12$ funzioni $\pm\alpha$, $\pm\beta$, $\pm(\alpha + \beta)$, $\pm(2\alpha + \beta)$, $\pm(3\alpha + \beta)$, $\pm(3\alpha + 2\beta)$ sono radici.
2. Trova le lunghezze e gli angoli di questi vettori, e dimostra che non ci sono altre radici.
3. Sia $h \in H$ con $a = \alpha(h)$ e $b = \beta(h)$. Scrivi il polinomio caratteristico di $\operatorname{ad} h$, e trova $\dim L$.
:::
