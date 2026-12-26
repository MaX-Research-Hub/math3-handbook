---
title: Scomposizione primaria
source: content/A2-advanced-linear-algebra/05-polynomials-of-operators/05-minp-primary.md
source_hash: "83405fc9"
translator: agent
reviewed_by: ""
---

Quando $m_T$ si fattorizza in fattori coprimi, lo spazio si spezza in pezzi invarianti, uno per ogni fattore. Lo strumento è l'identità di Bézout, ora applicata a $T$.

::: lemma lem:minp-coprime-kernels (Fattori coprimi)
Siano $p$ e $q$ polinomi coprimi, con $sp + tq = 1$. Allora
$$ \ker (pq)(T) = \ker p(T) \oplus \ker q(T), $$
e su $\ker (pq)(T)$ l'operatore $(tq)(T)$ è la proiezione su $\ker p(T)$ lungo $\ker q(T)$.
:::

::: proof
Applichiamo l'identità a $T$: $s(T) p(T) + t(T) q(T) = I$. Sia $E = (tq)(T)$ ed $E' = (sp)(T)$, quindi $E + E' = I$. Sia $W = \ker (pq)(T)$. Sia $E$ sia $E'$ mandano $W$ in $W$, per il @cor:minp-kernel-invariant. Per $w$ in $W$, $p(T) E w = t(T) (pq)(T) w = 0$, quindi $Ew$ sta in $\ker p(T)$. Allo stesso modo $E'w$ sta in $\ker q(T)$. Quindi $w = Ew + E'w$ è somma di un vettore di $\ker p(T)$ e un vettore di $\ker q(T)$. Entrambi i nuclei sono contenuti in $W$. Se $w$ sta in entrambi, allora $w = t(T) q(T) w + s(T) p(T) w = 0$. Quindi la somma è diretta. Infine, $E$ è $I$ su $\ker p(T)$, poiché $E' = s(T)p(T)$ vi è $0$, e $E$ è $0$ su $\ker q(T)$. Quindi $E$ è la proiezione su $\ker p(T)$ lungo $\ker q(T)$.
:::

::: lean lem:minp-coprime-kernels
:::

::: theorem thm:minp-primary-decomposition (Scomposizione primaria) {lean="none: Mathlib has the direct sum of the generalized eigenspaces, but not the primary decomposition for irreducible factors of the minimal polynomial with its projections as polynomials in T"}
Sia $m_T = p_1^{e_1} \cdots p_k^{e_k}$, con $p_i$ irriducibili monici distinti, e sia $V_i = \ker p_i(T)^{e_i}$. Allora:

1. $V = V_1 \oplus \dots \oplus V_k$, e ogni $V_i$ è invariante per $T$;
2. il polinomio minimo della restrizione $T|_{V_i}$ è $p_i^{e_i}$;
3. la proiezione $E_i$ su $V_i$ lungo la somma degli altri $V_j$ è un polinomio in $T$.
:::

::: proof
Sia $f_i = p_i^{e_i}$ e $q_i = m_T / f_i$. Nessun polinomio irriducibile divide tutti i polinomi $q_1, \dots, q_k$: solo $p_1, \dots, p_k$ dividono $m_T$, e $p_i$ non divide $q_i$. Quindi il polinomio monico di minimo grado della forma $s_1 q_1 + \dots + s_k q_k$ è $1$. La dimostrazione è quella della @prop:minp-bezout, con $k$ polinomi al posto di due. Scegliamo $s_i$ con $s_1 q_1 + \dots + s_k q_k = 1$, e poniamo $E_i = (s_i q_i)(T)$. Allora:

- $E_1 + \dots + E_k = I$;
- $E_i E_j = 0$ per $i \neq j$, perché $m_T$ divide $q_i q_j$;
- $E_i = E_i (E_1 + \dots + E_k) = E_i^2$, quindi ogni $E_i$ è una proiezione;
- $f_i(T) E_i = s_i(T)\, m_T(T) = 0$, quindi $\operatorname{im} E_i \subseteq V_i$;
- se $v$ sta in $V_j$ e $i \neq j$, allora $E_i v = 0$, perché $f_j$ divide $q_i$.

Sia $v$ in $V_i$. Per gli ultimi due fatti, $v = E_1 v + \dots + E_k v = E_i v$, quindi $V_i = \operatorname{im} E_i$. Ogni $v$ è $E_1 v + \dots + E_k v$, quindi i $V_i$ generano $V$. Se $v_1 + \dots + v_k = 0$ con $v_i$ in $V_i$, applichiamo $E_j$: tutti i termini tranne $E_j v_j = v_j$ si annullano, quindi $v_j = 0$. La somma è diretta per il Capitolo 4 (@thm:inv-direct-sum-many). Ogni $V_i$ è invariante per il @cor:minp-kernel-invariant. Ciò dimostra i punti 1 e 3.

Per la parte 2, $f_i$ annulla $T|_{V_i}$, quindi il polinomio minimo $g$ di $T|_{V_i}$ divide $f_i$. Allora $g q_i$ annulla $T$: su $V_i$ perché $g$ annulla la restrizione, e su $V_j$ con $j \neq i$ perché $f_j$ divide $q_i$. Quindi $m_T = f_i q_i$ divide $g q_i$, e $f_i$ divide $g$. Entrambi sono monici, quindi $g = f_i$.
:::

Gli spazi $V_i$ sono le [componenti primarie]{.idx} di $T$. In una base formata da basi di $V_1, \dots, V_k$, la matrice di $T$ è a blocchi diagonali, con un blocco per ogni $V_i$ (Capitolo 4, il @thm:inv-block-triangular). Il blocco relativo a $V_i$ ha polinomio minimo $p_i^{e_i}$. Ogni autospazio sta in una componente primaria: $E_\lambda = \ker(T - \lambda I)$ sta in $V_i$ quando $p_i = x - \lambda$.

::: example ex:minp-primary-2x2 (Due rette)
Sia $A = \begin{bmatrix} 4 & -2 \\ 1 & 1 \end{bmatrix}$. Allora $\chi_A = x^2 - 5x + 6 = (x - 2)(x - 3)$ e $m_A = \chi_A$ poiché $A$ non è scalare. La formula di Bézout per $p_1 = x - 2$ e $p_2 = x - 3$ è $(x - 2) - (x - 3) = 1$, quindi $q_1 = x - 3$ con $s_1 = -1$ e $q_2 = x - 2$ con $s_2 = 1$. Le proiezioni sono
$$ E_1 = 3I - A = \begin{bmatrix} -1 & 2 \\ -1 & 2 \end{bmatrix}, \qquad E_2 = A - 2I = \begin{bmatrix} 2 & -2 \\ 1 & -1 \end{bmatrix}. $$
Le loro immagini sono le rette di autovettori: $E_1$ proietta sulla retta di $(1, 1)$, con $A(1, 1) = (2, 2)$, ed $E_2$ sulla retta di $(2, 1)$, con $A(2, 1) = (6, 3)$. Qui $E_1 + E_2 = I$ e $E_1 E_2 = 0$, e le abbiamo trovate senza alcun autovettore.
:::

::: example ex:minp-primary-r4 (Due piani in quattro dimensioni)
Sia $A$ una matrice $4 \times 4$ reale con $m_A = (x^2 + 1)(x - 2)^2$. Entrambi i fattori hanno grado $2$, e il teorema spezza $\mathbb{R}^4$ nei piani $V_1 = \ker(A^2 + I)$ e $V_2 = \ker(A - 2I)^2$. Su $V_1$, $A$ agisce come una rotazione di un angolo retto in una base opportuna. Su $V_2$, agisce come $2I$ più uno scorrimento. Il piano $V_1$ non contiene alcuna retta invariante, e il piano $V_2$ ne contiene una sola, senza un complemento invariante in $V_2$. Quindi $A$ non si spezza ulteriormente (@fig:minp-primary). Il programma `examples/A2/minpoly` trova $E_1$ ed $E_2$ per una matrice di questo tipo, scritta in una base che nasconde i blocchi, e verifica che $E_1 + E_2 = I$, $E_1 E_2 = 0$ e $AE_1 = E_1 A$.
:::

::: figure fig:minp-primary {fig=a2-minp-primary width=0.9}
Le due componenti primarie di una matrice su $\mathbb{R}^4$ con $m_A = (x^2 + 1)(x - 2)^2$, ciascuna disegnata nella propria base. A sinistra: su $V_1$, i vettori $v$, $Av$, $A^2 v = -v$ e $A^3 v = -Av$. A destra: su $V_2$, il vettore $w$ e la sua immagine $Aw = 2w + u$, con $u$ sull'unica retta di autovettori di $V_2$.
:::

L'algoritmo segue la dimostrazione. Richiede i fattori di $m_A$ ma nessun autovettore, e su $\mathbb{Q}$ è esatto.

::: algorithm alg:minp-primary-projections (Proiezioni della scomposizione primaria)
1. ingressi: $A$ e polinomi coprimi $f_1, \dots, f_k$ con $(f_1 \cdots f_k)(A) = 0$
2. per $i = 1, \dots, k$
3. | sia $q_i$ il prodotto degli $f_j$ con $j \neq i$
4. | trova $s_i$ e $t_i$ con $s_i q_i + t_i f_i = 1$, con l'@alg:minp-gcd
5. | poni $E_i = (s_i q_i)(A)$
6. restituisci $E_1, \dots, E_k$
:::

```go file=examples/A2/minpoly/minpoly.go region=projections
es := make([]Matrix, len(fs))
for i, f := range fs {
    q := poly.New(1)
    for j, g := range fs {
        if j != i {
            q = poly.Mul(q, g)
        }
    }
    g, s, _ := poly.ExtGCD(q, f) // s q + t f = 1
    if g.Degree() != 0 {
        return nil, ErrNotCoprime
    }
    es[i] = Eval(poly.Mul(s, q), a) // u_i = s q is 1 mod f_i and 0 mod f_j
}
return es, nil
```

L'algoritmo usa $k$ coppie, non una sola identità con $k$ termini. Ogni $u_i = s_i q_i$ è $1$ modulo $f_i$ e $0$ modulo ogni $f_j$ con $j \neq i$. Quindi $u_1 + \dots + u_k - 1$ è divisibile per ogni $f_j$, e dunque per il loro prodotto, che annulla $A$. Perciò $E_1 + \dots + E_k = I$, come nella dimostrazione.

Poiché ogni $E_i$ è un polinomio in $T$, ogni operatore che commuta con $T$ commuta con ogni $E_i$ e lascia invariante ogni componente primaria. Questo è il passo che il Capitolo 6 usa per costruire la forma di Jordan una componente alla volta.

::: check chk:minp-primary
Sia $A = \begin{bmatrix} 1 & 1 \\ 0 & 2 \end{bmatrix}$. Trova le proiezioni $E_1$ ed $E_2$ della scomposizione primaria da Bézout per $x - 1$ e $x - 2$, e le loro immagini.
:::
