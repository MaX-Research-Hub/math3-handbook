---
title: Esercizi
source: content/F6-category-theory/10-monoidal-closed/exercises.md
source_hash: "21142aec"
translator: agent
reviewed_by: ""
---

::: exercise exr:mcc-set-sum {level=1}
Dimostra che $(\mathsf{Set}, +, \varnothing)$ è una categoria monoidale, dove $A + B = (\{0\} \times A) \cup (\{1\} \times B)$. Scrivi l'associatore e gli unitori sugli elementi, e verifica il triangolo sugli elementi di $(A + \varnothing) + B$.
:::

::: exercise exr:mcc-set-monoid {level=1}
Su $M = \{0, 1, 2\}$, poni $\mu(a, b) = \max(a, b)$ e $\eta(\ast) = 0$. Verifica le tre equazioni della @def:mcc-monoid-object in $(\mathsf{Set}, \times, 1)$ sugli elementi. Poi dimostra che $\mu(a, b) = \min(a, b)$ con $\eta(\ast) = 0$ non le soddisfa tutte.
:::

::: exercise exr:mcc-set-hom {level=1}
Nella categoria cartesiana chiusa $\mathsf{Set}$, dimostra che $B^1 \cong B$, $1^A \cong 1$ e $B^{\varnothing} \cong 1$. Quanti elementi ha $B^A$ quando $|A| = 2$ e $|B| = 3$? Trova $\operatorname{ev}(g, 1)$ per l'applicazione $g$ con $g(0) = 2$ e $g(1) = 0$.
:::

::: exercise exr:mcc-discrete {level=1}
Sia $(M, \cdot, e)$ un monoide. Dimostra che la categoria discreta su $M$ con $m \otimes n = m \cdot n$ e $I = e$ è una categoria monoidale stretta. Dimostra che un intreccio esiste esattamente quando $M$ è commutativo, e che in tal caso è unico.
:::

::: exercise exr:mcc-set-pentagon {level=2}
In $(\mathsf{Set}, \times, 1)$, sia $\alpha$ l'applicazione $((a, b), c) \mapsto (a, (b, c))$. Dimostra che $\alpha$ è naturale, e che è l'unica trasformazione naturale da $(- \times -) \times -$ a $- \times (- \times -)$. Suggerimento: trova la componente in tre insiemi con un elemento, e usa le applicazioni da un insieme con un elemento. Deduci il pentagono nello stesso modo.
:::

::: exercise exr:mcc-matrix-algebra {level=2}
Sia $M_2(K)$ lo spazio delle matrici $2 \times 2$, con la base delle unità matriciali $E_{ij}$. Trova l'applicazione lineare $\mu \colon M_2(K) \otimes M_2(K) \to M_2(K)$ del prodotto matriciale sulla base $E_{ij} \otimes E_{kl}$, e l'applicazione $\eta \colon K \to M_2(K)$. Verifica le leggi unitarie della @def:mcc-monoid-object sulla base.
:::

::: exercise exr:mcc-cat-ccc {level=2}
Dimostra che $\mathsf{Cat}$ è cartesiana chiusa, con $\mathcal{B}^{\mathcal{A}} = [\mathcal{A}, \mathcal{B}]$. Definisci $\operatorname{ev} \colon [\mathcal{A}, \mathcal{B}] \times \mathcal{A} \to \mathcal{B}$ sugli oggetti e sui morfismi, e verifica che è un funtore mediante la legge di scambio (@thm:fnt-interchange). Per un funtore $F \colon \mathcal{X} \times \mathcal{A} \to \mathcal{B}$, definisci $\hat{F}$.
:::

::: exercise exr:mcc-sign-unique {level=2}
Sia $c$ un elemento non nullo di $K$. Sugli spazi vettoriali graduati, poni $\sigma_{V, W}(v \otimes w) = c^{|v| |w|} \, w \otimes v$ per $v$ e $w$ omogenei. Dimostra che $\sigma$ è un isomorfismo naturale, e che gli esagoni valgono esattamente quando $c^2 = 1$. Suggerimento: i gradi si sommano modulo $2$.
:::

::: exercise exr:mcc-zero-initial {level=2}
Sia $\mathcal{C}$ una categoria cartesiana chiusa con un oggetto iniziale $0$. Dimostra direttamente dall'@eq:mcc-closed che $0 \times X$ è iniziale per ogni $X$. Deduci che ogni morfismo $f \colon X \to 0$ è un isomorfismo.
:::

::: exercise exr:mcc-prove-vect-closed {level=3}
Dimostra il @thm:mcc-vect-closed per spazi a dimensione finita con basi. Sia $\dim U = m$, $\dim V = n$ e $\dim W = p$. Dimostra che la matrice di $h \colon U \otimes V \to W$ è una matrice $p \times m n$, che la matrice di $\varphi(h) \colon U \to \operatorname{Hom}(V, W)$ è una matrice $p n \times m$ e che $\varphi$ sposta gli elementi dell'una nell'altra.
:::

::: exercise exr:mcc-prove-set-ccc {level=3}
Dimostra il @thm:mcc-set-ccc dalla @def:mcc-cartesian-closed. Per $f \colon X \times A \to B$, dimostra che $\hat{f}(x)(a) = f(x, a)$ soddisfa l'@eq:mcc-transpose, e che è l'unica applicazione che lo fa.
:::

::: exercise exr:mcc-prove-presheaf {level=3}
Completa la dimostrazione del @thm:mcc-presheaf-ccc. Dimostra che $G^F$ è un prefascio, che $\operatorname{ev}$ è naturale, che $\hat{h}$ e $\check{g}$ sono trasformazioni naturali, e che sono inverse l'una dell'altra. Poi trova $G^F$ quando $\mathcal{C}$ è la categoria $0 \to 1$ con un morfismo che non è identità.
:::

::: exercise exr:mcc-prove-monads {level=3}
Dimostra che un morfismo di oggetti monoidi $\theta \colon (T, \mu, \eta) \to (T', \mu', \eta')$ in $([\mathcal{C}, \mathcal{C}], \circ, 1_{\mathcal{C}})$ è una trasformazione naturale con $\theta_X \circ \mu_X = \mu'_X \circ T'(\theta_X) \circ \theta_{T(X)}$ e $\theta_X \circ \eta_X = \eta'_X$. Per monoidi $M$ e $N$, dimostra che ogni omomorfismo $M \to N$ dà un morfismo di questo tipo da $M \times -$ a $N \times -$.
:::

::: exercise exr:mcc-prove-distributive {level=3}
Dimostra la @prop:mcc-distributive con il lemma di Yoneda. Trova biiezioni, naturali in $X$,
$$ \mathcal{C}((A + B) \times C, X) \cong \mathcal{C}(A \times C, X) \times \mathcal{C}(B \times C, X) \cong \mathcal{C}((A \times C) + (B \times C), X) , $$
e verifica che la loro composizione deriva dal morfismo dell'enunciato.
:::

::: exercise exr:mcc-coherence {level=4 source=maclane1963natural}
Dimostra la prima parte del @thm:mcc-coherence per parole senza $I$. Dimostra che due cammini di passi mediante $\alpha$ da una parola alla parola con parentesi a destra danno lo stesso morfismo. Usa l'induzione su una misura della parola che ogni passo diminuisce. Usa il pentagono per i passi sovrapposti.
:::

::: exercise exr:mcc-lambek-scott {level=4 source=lambek1986}
Sia $\mathcal{T}$ la categoria i cui oggetti sono i tipi della @sec:mcc-lambda e i cui morfismi $A \to B$ sono i termini $x : A \vdash t : B$ a meno delle equazioni. Dimostra che $\mathcal{T}$ è cartesiana chiusa, con $B^A = A \to B$. Poi dimostra che l'interpretazione $[-]$ in una categoria cartesiana chiusa $\mathcal{C}$ è l'unico funtore $\mathcal{T} \to \mathcal{C}$ che conserva la struttura e prende i valori scelti sui tipi base.
:::

::: exercise exr:mcc-compute {level=2 compute=true}
Con il pacchetto `monoidal`, prendi matrici casuali $a$, $b$ e $c$ con elementi razionali piccoli e dimensioni fino a $3 \times 3$. Verifica la naturalità $\alpha \circ ((a \otimes b) \otimes c) = (a \otimes (b \otimes c)) \circ \alpha$ con `Kron`, `Mul` e `Assoc`, la naturalità dello scambio con `Natural`, e il pentagono e gli esagoni per dimensioni graduate casuali. Poi verifica $|Z^{X \times Y}| = |(Z^Y)^X|$ per tutti gli insiemi con al massimo $3$ elementi, con `Curry`.
:::

::: exercise exr:mcc-lean {level=2 lean=true}
In Mathlib una categoria monoidale chiusa ha l'Hom interno `ihom A`, un aggiunto destro di `tensorLeft A`, il funtore $A \otimes -$, e `ihom.adjunction A` è l'aggiunzione. Dimostra la biiezione dell'@eq:mcc-closed in questa forma.

```lean
import Mathlib.CategoryTheory.Monoidal.Closed.Basic
open CategoryTheory MonoidalCategory

example {C : Type*} [Category C] [MonoidalCategory C] [MonoidalClosed C] (A X Y : C) :
    (A ⊗ X ⟶ Y) ≃ (X ⟶ (ihom A).obj Y) := by
  sorry
```
:::

::: lean exr:mcc-lean
:::

## Parliamone

- L'associatore di $\mathsf{Set}$ è «ovvio», eppure la definizione lo richiede come dato. Rifletti su cosa succede se un libro identifica $(A \times B) \times C$ con $A \times (B \times C)$ come insiemi.
- L'espressione «una monade è un monoide nella categoria degli endofuntori» è una battuta nota. Spiegala a un amico che conosce i monoidi e la monade delle liste, e di' che cosa significa ogni parola.
- Un piccolo progetto: con il pacchetto `monoidal`, costruisci la treccia di tre fili $s_1 s_2 s_1$ come prodotto di incroci su $V \otimes V \otimes V$ per la regola dei segni, e confrontalo con $s_2 s_1 s_2$.
