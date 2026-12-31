---
title: Esercizi
source: content/G7-algebraic-varieties/05-tangent-spaces-of-varieties/exercises.md
source_hash: "a6dc4e51"
translator: agent
reviewed_by: ""
---

Come sempre in questo libro, $k$ è un campo algebricamente chiuso.

::: exercise exr:tspc-cone {level=1}
Sia $X = V(xy - z^3) \subseteq \mathbb{A}^3$. Trova $T_pX$ nell'origine e in $(1, 1, 1)$, in ogni caratteristica. In quali punti di $X$ lo spazio tangente è lo stesso sottospazio di $k^3$ di $(1, 1, 1)$?
:::

::: exercise exr:tspc-singular-cubic {level=1}
Trova i punti singolari della curva $y^2 = x^3 - 3x + 2$ in $\mathbb{A}^2$ in ogni caratteristica. Porta il punto singolare nell'origine e stabilisci se vedi un nodo o una cuspide.
:::

::: exercise exr:tspc-umbrella {level=1}
Trova il luogo singolare della superficie $x^2w = y^2z$ in $\mathbb{P}^3$ in ogni caratteristica.
:::

::: exercise exr:tspc-cusp-map {level=1}
Sia $C = V(y^2 - x^3) \subseteq \mathbb{A}^2$ e $\varphi : \mathbb{A}^1 \to C$, $t \mapsto (t^2, t^3)$. Trova $d_t\varphi$ per ogni $t$. Per quali $t$ è iniettiva, e per quali $t$ è suriettiva su $T_{\varphi(t)}C$? Considera anche le caratteristiche $2$ e $3$.
:::

::: exercise exr:tspc-product {level=2}
Dimostra la @prop:tspc-product. *Suggerimento:* usa le applicazioni $x \mapsto (x, q)$ e $y \mapsto (p, y)$.
:::

::: exercise exr:tspc-chain {level=2}
Dimostra la @prop:tspc-chain.
:::

::: exercise exr:tspc-orthogonal {level=2}
Sia $\mathrm{O}_n(k) = \{ A : A^{\mathsf{T}}A = E \} \subseteq \mathbb{A}^{n^2}$.

1. Sia $\operatorname{char} k \ne 2$. Dimostra che lo spazio tangente in $E$ è lo spazio delle matrici con $A^{\mathsf{T}} = -A$, e trova $\dim_E \mathrm{O}_n(k)$. *Suggerimento:* conta le equazioni per un limite inferiore.
2. Sia $\operatorname{char} k = 2$ e $n = 1$. Che cosa va storto?
:::

::: exercise exr:tspc-linear-space {level=2}
Sia $F$ una forma di grado $d \ge 2$ in $x_0, \dots, x_n$ che si annulla su un sottospazio lineare di $\mathbb{P}^n$ di dimensione $m \ge n/2$. Dimostra che $F$ è una forma singolare. Quali superfici lisce in $\mathbb{P}^3$, con tutte le componenti di dimensione $2$, contengono un piano?
:::

::: exercise exr:tspc-euler {level=2}
Sia $\operatorname{char} k = p > 0$, e sia $F$ una forma di grado $d \ge 2$ in $n + 1$ variabili.

1. Supponi $p \nmid d$. Dimostra che $F$ è singolare esattamente negli zeri comuni delle sue derivate parziali.
2. Supponi $p \mid d$ e $d \ge 3$. Dimostra che $x^d + y^{d - 1}z + z^{d - 1}x$ è una forma liscia, benché le sue derivate parziali abbiano uno zero comune in $\mathbb{P}^2$.
3. Supponi $p \mid d$, e sia $q$ uno zero comune delle derivate parziali di $F$. Trova una forma $G$ di grado $d/p$ tale che $F + G^p$ e tutte le sue derivate si annullino in $q$.
:::

::: exercise exr:tspc-one-equation {level=3}
Sia $X \subseteq \mathbb{A}^n$ una varietà affine e $p \in X$. Dimostra che due enunciati sono equivalenti.

1. $p$ è un punto liscio di $X$ e $\dim_p X = n - 1$.
2. Esiste un polinomio $f \in I(X)$ con $d_pf \ne 0$ che genera l'ideale di $X$ nell'anello locale $\mathcal{O}_{\mathbb{A}^n,p}$.
:::

::: exercise exr:tspc-determinantal {level=3}
Sia $1 \le r < \min(m, n)$, e sia $M_r \subseteq \mathbb{A}^{mn}$ la varietà delle matrici $m \times n$ di rango al più $r$. Dimostra che $\operatorname{Sing} M_r = M_{r - 1}$. *Suggerimento:* per una matrice $A$ di rango minore considera le rette $A + tE_{ij}$. Per il rango $r$ usa matrici invertibili a sinistra e a destra.
:::

::: exercise exr:tspc-finite-iso {level=3}
Sia $\varphi : X \to Y$ un morfismo finito e biiettivo tale che $d_p\varphi$ sia iniettivo per ogni $p \in X$. Dimostra che $\varphi$ è un isomorfismo. Quale ipotesi non vale per $t \mapsto (t^2, t^3)$ sulla cuspide?
:::

::: exercise exr:tspc-group {level=3}
Un *gruppo algebrico* è una varietà quasi-proiettiva $G$ con una struttura di gruppo tale che la moltiplicazione $G \times G \to G$ e l'inversione $G \to G$ siano morfismi. Dimostra che $G$ è liscia, che le sue componenti sono disgiunte, e che hanno tutte la stessa dimensione.
:::

::: exercise exr:tspc-pencil {level=3}
Sia $\operatorname{char} k \ne 2$, $n \ge 2$ e $a_0, \dots, a_n \in k$. Dimostra che, per $a_i$ distinti, la varietà
$$ X = V\Big( \sum_{i = 0}^n x_i^2 , \ \sum_{i = 0}^n a_ix_i^2 \Big) \subseteq \mathbb{P}^n $$
è liscia di dimensione pura $n - 2$. Dimostra che $X$ è singolare se $n = 3$, $a_0 = a_1$ e $a_0, a_2, a_3$ sono distinti.
:::

::: exercise exr:tspc-biduality {level=4 source=harris1992}
Sia $\operatorname{char} k = 0$, e sia $X \subsetneq \mathbb{P}^n$ una varietà proiettiva irriducibile non vuota. Sia $C_X \subseteq \mathbb{P}^n \times \check{\mathbb{P}}^n$ la chiusura dell'insieme delle coppie $(p, H)$ con $p$ punto liscio di $X$ e $\mathbb{T}_pX \subseteq H$.

1. Dimostra che $C_X$ è irriducibile di dimensione $n - 1$, e che la sua immagine in $\check{\mathbb{P}}^n$ è $X^*$.
2. Sia $(p, H)$ un punto generico di $C_X$. Dimostra che $\mathbb{T}_HX^*$ è contenuto nell'iperpiano di tutti gli $H'$ con $p \in H'$. *Suggerimento:* deriva $\sum_i h_ip_i = 0$, e usa il @lem:tspc-generic-surjective.
3. Deduci che $C_X$ e $C_{X^*}$ sono uguali dopo scambio dei due fattori, e che $X^{**} = X$.
:::

::: exercise exr:tspc-kleiman {level=4 source=kleiman1974}
Sia $\operatorname{char} k = 0$, siano $X, Y \subseteq \mathbb{P}^n$ varietà proiettive lisce e irriducibili, e sia $G = \mathrm{GL}_{n + 1}(k)$. Dimostra che esiste un insieme aperto non vuoto $V \subseteq G$ tale che per ogni $g \in V$ le varietà $gX$ e $Y$ si incontrano trasversalmente o non hanno punti in comune. *Suggerimento:* sia $W = \{ (g, x) \in G \times X : gx \in Y \}$. Dimostra che $W$ è liscia, e studia la proiezione $W \to G$.
:::

::: exercise exr:tspc-cubic-count {level=2 compute=true}
Una forma cubica in $x, y, z$ su $\mathbb{F}_q$ ha $10$ coefficienti. A meno di un fattore costante ci sono $(q^{10} - 1)/(q - 1)$ forme così.

1. Sia $F$ una forma che è singolare sulla chiusura algebrica di $\mathbb{F}_q$. Dimostra che ha un punto singolare con coordinate in $\mathbb{F}_q$, $\mathbb{F}_{q^2}$ o $\mathbb{F}_{q^3}$.
2. Conta le forme cubiche lisce e singolari per $q = 2$ e $q = 3$ con un programma. Qual è la quota delle singolari? Confrontala con $1/q$.
:::

::: exercise exr:tspc-fermat-lean {level=2 lean=true}
Dimostra in Lean che le derivate parziali di $x^3 + y^3 + z^3$ hanno come unico zero comune $0$ se $3 \ne 0$ nel campo.

```lean
import Mathlib.Algebra.MvPolynomial.PDeriv

open MvPolynomial in
example {K : Type*} [Field K] (h3 : (3 : K) ≠ 0) (v : Fin 3 → K) :
    (∀ i, eval v (pderiv i (∑ j, X j ^ 3 : MvPolynomial (Fin 3) K)) = 0) ↔ v = 0 := by
  sorry
```
:::

## Approfondimenti

- Spiega a un amico perché il cono ha un piano tangente in ogni punto tranne uno, senza usare la parola «limite».
- Discuti con il tuo gruppo: un disegno reale di una curva non mostra nessuna punta, ma lì la curva è singolare. Come può accadere questo, e di quale test ti fidi?
- Spiega l'idea principale con parole tue: perché un conteggio di coppie (punto, iperpiano) dimostra che la maggior parte delle sezioni piane di una superficie liscia è liscia?
- Progetto: scegli una famiglia di curve piane con un parametro $t$, come ad esempio $y^2 = x^3 + tx + 1$. Trova i valori di $t$ per cui la curva è singolare su $\mathbb{C}$ e su $\overline{\mathbb{F}}_p$ per piccoli $p$. Cerca un primo per cui ogni curva della tua famiglia è singolare.
