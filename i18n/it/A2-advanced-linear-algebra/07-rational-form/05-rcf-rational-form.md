---
title: La forma canonica razionale
source: content/A2-advanced-linear-algebra/07-rational-form/05-rcf-rational-form.md
source_hash: "bb4fdb0f"
translator: agent
reviewed_by: ""
---

Ora dimostriamo che i fattori invarianti decidono la similitudine. La dimostrazione ricava il modulo $V_A$ dalla matrice $xI - A$. Lo spazio $F[x]^n$ delle colonne di $n$ polinomi è un modulo su $F[x]$, dove il prodotto di un polinomio per una colonna si calcola componente per componente. È uno spazio vettoriale su $F$ di dimensione infinita, con base $x^k e_i$.

::: lemma lem:rcf-presentation (Una presentazione di $V_A$) {lean="none: Mathlib has the module over F[x] given by an operator, but not this presentation by the matrix x I minus A"}
Sia $A$ una matrice $n \times n$ su $F$ e definiamo $\varphi: F[x]^n \to F^n$ mediante
$$ \varphi(f_1, \dots, f_n) = f_1(A) e_1 + \dots + f_n(A) e_n . $$
Allora $\varphi$ è lineare e suriettiva, $\varphi(x f) = A \varphi(f)$, e il nucleo di $\varphi$ è $(xI - A) F[x]^n$, l'insieme delle colonne $(xI - A) g$ con $g$ in $F[x]^n$. Quindi $V_A$ è isomorfo, come modulo, al quoziente $F[x]^n / (xI - A) F[x]^n$.
:::

::: proof
La linearità e $\varphi(xf) = A\varphi(f)$ sono immediate, e le immagini delle colonne costanti riempiono $F^n$. La colonna $j$ di $xI - A$ è $x e_j - \sum_i a_{ij} e_i$, e $\varphi$ la manda in $A e_j - \sum_i a_{ij} e_i = 0$. Poiché $\varphi(xf) = A\varphi(f)$, $\varphi$ annulla anche ogni multiplo polinomiale di queste colonne, quindi $(xI - A)F[x]^n \subseteq \ker \varphi$.

Per l'inclusione inversa, sia $K = (xI - A)F[x]^n$. Modulo $K$, possiamo sostituire $x e_j$ con la colonna costante $\sum_i a_{ij} e_i$. Ripetiamo l'operazione sul termine di grado massimo. Quindi ogni $f$ è congruo modulo $K$ a una colonna costante $c$, e $\varphi(f) = \varphi(c) = c$. Dunque se $\varphi(f) = 0$, allora $c = 0$ e $f$ appartiene a $K$. Il primo teorema di isomorfismo (@thm:quo-first-isomorphism) dà l'isomorfismo, e rispetta $x$ perché lo fa $\varphi$.
:::

Quindi la matrice $xI - A$ descrive il modulo: $F[x]^n$ dà i generatori $e_1, \dots, e_n$, e le colonne di $xI - A$ danno le relazioni tra loro. Le operazioni elementari cambiano i generatori e le relazioni, ma non il modulo.

::: definition def:rcf-rational-form (Forma canonica razionale)
Una matrice è in **forma canonica razionale** se è $C(d_1) \oplus C(d_2) \oplus \dots \oplus C(d_s)$, con $d_1, \dots, d_s$ monici di grado almeno $1$ e $d_1 \mid d_2 \mid \dots \mid d_s$.
:::

::: lean def:rcf-rational-form
:::

::: theorem thm:rcf-rational-form (La forma canonica razionale) {lean="none: Mathlib has the structure theorem for finitely generated torsion modules over a principal ideal domain, but not the invariant factors of a matrix or the rational canonical form"}
Sia $A$ una matrice $n \times n$ su $F$, con fattori invarianti $d_1 \mid \dots \mid d_s$. Allora $A$ è simile a $C(d_1) \oplus \dots \oplus C(d_s)$, e a nessun'altra matrice in forma canonica razionale. Inoltre $m_A = d_s$ e $\chi_A = d_1 \cdots d_s$.
:::

::: proof
Sia $P(xI - A)Q = D = \operatorname{diag}(1, \dots, 1, d_1, \dots, d_s)$. L'applicazione $f \mapsto Pf$ è un isomorfismo di $F[x]^n$ su sé stesso come modulo, con inversa $f \mapsto P^{-1} f$. Essa manda $(xI - A)F[x]^n$ su $P(xI - A)F[x]^n = P(xI - A)Q F[x]^n = D F[x]^n$, poiché $Q$ manda $F[x]^n$ su sé stesso. Quindi per il @lem:rcf-presentation,
$$ V_A \cong F[x]^n / D F[x]^n . $$
Le colonne $Dg$ sono quelle cuya componente $i$ è un multiplo dell'elemento diagonale $i$ di $D$. Quindi il quoziente si spezza componente per componente nella somma diretta dei quozienti $F[x]/(1) = 0$ e $F[x]/(d_i)$. Per la @prop:quo-polys-mod-p, $F[x]/(d_i)$ ha base $1, x, \dots, x^{k-1}$ con $k = \deg d_i$. La moltiplicazione per $x$ manda ogni vettore della base nel successivo, e manda $x^{k-1}$ in $x^k$, che è uguale a $-a_0 - a_1 x - \dots - a_{k-1} x^{k-1}$ modulo $d_i$. Quindi la sua matrice è $C(d_i)$, e
$$ V_A \cong V_{C(d_1)} \oplus \dots \oplus V_{C(d_s)} = V_R, \qquad R = C(d_1) \oplus \dots \oplus C(d_s). $$
Per la parte 3 della @prop:rcf-dictionary, $A$ è simile a $R$.

Se $A$ fosse anche simile a $C(e_1) \oplus \dots \oplus C(e_t)$ in forma canonica razionale, allora per la @prop:rcf-similar-same e la @prop:rcf-block-companion, i fattori invarianti di $A$ sarebbero $e_1, \dots, e_t$. Quindi $t = s$ e $e_i = d_i$.

La formula del prodotto è l'@eq:rcf-product. Il polinomio minimo di una matrice a blocchi diagonali è il minimo comune multiplo di quelli dei suoi blocchi. Per il @thm:rcf-cyclic-companion, i polinomi minimi dei blocchi sono i $d_i$. Il minimo comune multiplo di $d_1 \mid \dots \mid d_s$ è $d_s$.
:::

Quindi i fattori invarianti costituiscono un elenco completo di invarianti per la similitudine, e la forma canonica razionale è una matrice scelta in ogni classe di similitudine.

::: theorem thm:rcf-similarity (Criterio di similitudine) {lean="none: Mathlib has no invariant factors of a matrix and no rational canonical form"}
Per due matrici $A$ e $B$ di dimensione $n \times n$ su $F$, le seguenti condizioni sono equivalenti:

1. $A$ e $B$ sono simili;
2. $xI - A \approx xI - B$ su $F[x]$;
3. $A$ e $B$ hanno gli stessi fattori invarianti;
4. $A$ e $B$ hanno la stessa forma canonica razionale.
:::

::: proof
La 1 dà la 2 per la @prop:rcf-similar-same. La 2 dà la 3 per l'unicità della forma di Smith, e la 3 dà la 4 per definizione. Se vale la 4, $A$ e $B$ sono simili alla stessa matrice, quindi sono simili tra loro (A1, la @prop:similar-equivalence).
:::

::: corollary cor:rcf-cyclic-test (Operatori ciclici) {lean="none: Mathlib has no invariant factors of an operator, and the proof needs the rational canonical form"}
Un operatore $T$ è ciclico esattamente quando $m_T = \chi_T$, cioè quando $T$ ha un solo fattore invariante.
:::

::: proof
Se $T$ ha un solo fattore invariante $d_1$, allora $T$ ha matrice $C(d_1)$ in una certa base, quindi il primo vettore di quella base è un vettore ciclico. Se $T$ è ciclico, allora $m_T = \chi_T$ per il @thm:rcf-cyclic-companion. Se $m_T = \chi_T$, allora $d_s = d_1 \cdots d_s$, quindi $s = 1$.
:::

::: example ex:rcf-rational-jordan (Una forma canonica razionale)
La matrice $J = J_2(2) \oplus J_1(2)$ ha fattori invarianti $x - 2$ e $(x - 2)^2 = x^2 - 4x + 4$ (@ex:rcf-invariant-jordan). Quindi
$$ J \sim C(x - 2) \oplus C(x^2 - 4x + 4) = \begin{bmatrix} 2 & 0 & 0 \\ 0 & 0 & -4 \\ 0 & 1 & 4 \end{bmatrix}. $$
Non è ciclico: $m_J = (x - 2)^2$ e $\chi_J = (x - 2)^3$.
:::

Gli algoritmi sono brevi una volta che si ha la forma di Smith. La forma canonica razionale mette in diagonale le matrici compagne dei fattori invarianti.

::: algorithm alg:rcf-rational-form (Forma canonica razionale)
1. calcola la forma di Smith di $xI - A$ con l'@alg:rcf-smith
2. conserva gli elementi diagonali di grado almeno $1$: i fattori invarianti
3. restituisci la matrice a blocchi diagonali delle loro matrici compagne
:::

```go file=examples/A2/smith/smith.go region=rational
var blocks []minpoly.Matrix
for _, f := range InvariantFactors(a) {
    blocks = append(blocks, Companion(f))
}
return BlockDiagonal(blocks)
```

Il criterio di similitudine confronta due elenchi di polinomi. Non trova mai una matrice $S$ con $B = SAS^{-1}$. Per trovarla, si calcolano $S_A$ e $S_B$ con $S_A^{-1} A S_A = R = S_B^{-1} B S_B$, a partire da vettori ciclici come nell'@ex:rcf-cyclic-three. Allora $S = S_B S_A^{-1}$.

::: algorithm alg:rcf-similarity-test (Criterio di similitudine)
1. se le dimensioni sono diverse, restituisci false
2. calcola i fattori invarianti di $A$ e di $B$
3. restituisci true esattamente quando i due elenchi sono uguali
:::

```go file=examples/A2/smith/smith.go region=similar
if len(a) != len(b) {
    return false
}
fa, fb := InvariantFactors(a), InvariantFactors(b)
if len(fa) != len(fb) {
    return false
}
for i := range fa {
    if !poly.Equal(fa[i], fb[i]) {
        return false
    }
}
return true
```

::: pitfall pit:rcf-same-min-char (Lo stesso $m$ e lo stesso $\chi$ non bastano)
Per $n \leq 3$, $m_A$ e $\chi_A$ decidono i fattori invarianti, quindi decidono la similitudine. Da $n = 4$ in poi non è più così. Le matrici $J_2(0) \oplus J_2(0)$ e $J_2(0) \oplus J_1(0) \oplus J_1(0)$ hanno entrambe $m = x^2$ e $\chi = x^4$. I loro fattori invarianti sono $x^2, x^2$ e $x, x, x^2$.
:::

::: check chk:rcf-rational-form
Trova i fattori invarianti e la forma canonica razionale di $\operatorname{diag}(1, 1, 2)$. È ciclica?
:::
