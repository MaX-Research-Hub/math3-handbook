---
title: L'algebra simmetrica
source: content/A6-modules/08-tensor-algebras/02-talg-symmetric.md
source_hash: "33cd430c"
translator: agent
reviewed_by: ""
---

## Rendere commutative le lettere

Per rendere commutativi gli elementi di $M$, sia $I$ l'ideale bilatero (@def:rng-ideal) di $T(M)$ generato dagli elementi $x \otimes y - y \otimes x$ con $x, y \in M$. Come modulo, $I$ è generato dai prodotti
$$ u \otimes (x \otimes y - y \otimes x) \otimes v , $$ {#eq:talg-ideal-span}
con $u$ e $v$ puri. Questi sono omogenei di grado almeno $2$, quindi $I$ è la somma delle sue parti $I_k = I \cap T^k(M)$, e $I_0 = I_1 = 0$.

::: definition def:talg-symmetric-algebra (Algebra simmetrica)
L'**algebra simmetrica** di un modulo $M$ è $S(M) = T(M)/I$. Scriviamo $x_1 x_2 \cdots x_k$ per la classe di $x_1 \otimes \dots \otimes x_k$. La parte di grado $k$ è $S^k(M) = T^k(M)/I_k$, quindi
$$ S(M) = \bigoplus_{k \geq 0} S^k(M) , \qquad S^0(M) = R , \qquad S^1(M) = M . $$
:::

::: lean def:talg-symmetric-algebra
:::

Gli elementi di $M$ commutano e generano $S(M)$, quindi $S(M)$ è commutativa. Per uno spazio vettoriale $V$, $S^k(V)$ è la potenza simmetrica della @def:wedge-symmetric-power.

## Polinomi

::: theorem thm:talg-polynomials (L'algebra simmetrica e i polinomi)
1. Sia $A$ un'$R$-algebra commutativa e $f: M \to A$ un'applicazione lineare. Esiste esattamente un omomorfismo di algebre $S(M) \to A$ che coincide con $f$ su $M$.
2. Sia $M$ libero con base $e_1, \dots, e_n$. Allora $S(M) \cong R[x_1, \dots, x_n]$, con $e_i \mapsto x_i$, e $S^k(M)$ è libero di rango $\binom{n+k-1}{k}$.
:::

::: proof
1. Sia $F: T(M) \to A$ l'omomorfismo del @thm:talg-universal. Allora $F(x \otimes y - y \otimes x) = f(x)f(y) - f(y)f(x) = 0$, poiché $A$ è commutativa. Quindi $I \subseteq \ker F$, e $F$ induce un omomorfismo $S(M) \to A$ come nella @prop:rquo-universal. È unico, poiché $M$ genera $S(M)$.
2. Il punto 1 fornisce $\Phi: S(M) \to R[x_1, \dots, x_n]$ con $\Phi(e_i) = x_i$, e la @prop:pring-universal, applicata una volta per ogni variabile, fornisce $\Psi$ con $\Psi(x_i) = e_i$. Entrambe le composizioni fissano i generatori, quindi sono identità. $\Phi$ manda $S^k(M)$ sul sottomodulo generato dai monomi $x_1^{a_1} \cdots x_n^{a_n}$ con $\sum a_i = k$. Un monomio di questo tipo corrisponde a una fila di $k$ stelle e $n - 1$ barre, quindi ce ne sono $\binom{n+k-1}{k}$.
:::

::: lean thm:talg-polynomials
:::

Quindi $S(R^n)$ è l'anello dei polinomi senza una scelta di variabili (@fig:talg-symmetric).

::: figure fig:talg-symmetric {fig=a6-talg-symmetric width=0.9}
(a) I monomi $x^a y^b$ di $S(R^2)$ come punti di una griglia; i monomi sulla diagonale $a + b = k$ sono una base di $S^k$. (b) Le quattro parole di $T^2(R^2)$ danno tre elementi di $S^2(R^2)$.
:::

## Un modulo con torsione

::: example ex:talg-sym-z2 (L'algebra simmetrica di $\mathbb{Z}/2$ su $\mathbb{Z}$)
Sia $R = \mathbb{Z}$ e $M = \mathbb{Z}/2$, generato da $e = 1$. Per la @prop:tnsm-cyclic-groups e per induzione, $T^k(M) \cong \mathbb{Z}/2$ è generato da $e^{\otimes k}$ per $k \geq 1$. Quindi
$$ T(\mathbb{Z}/2) = \mathbb{Z} \oplus \mathbb{Z}/2 \oplus \mathbb{Z}/2 \oplus \dots , $$
con $e^{\otimes p} e^{\otimes q} = e^{\otimes (p+q)}$. Ogni elemento di $M$ è $0$ oppure $e$, quindi $x \otimes y - y \otimes x = 0$ sempre, $I = 0$ e $S(\mathbb{Z}/2) = T(\mathbb{Z}/2)$. L'ideale $(2x)$ contiene i polinomi con termine noto $0$ e tutti i coefficienti pari. Quindi $n \notin (2x)$ per $n \neq 0$ e $x^k \notin (2x)$, e $\mathbb{Z}[x]/(2x) = \mathbb{Z} \oplus \bigoplus_{k \geq 1} (\mathbb{Z}/2)\, x^k$. Quindi $e^{\otimes k} \mapsto x^k$ è un isomorfismo $S(\mathbb{Z}/2) \cong \mathbb{Z}[x]/(2x)$. Questo anello non è un dominio d'integrità.
:::

In generale, se $M$ ha generatori $e_i$ e matrice di presentazione $(a_{ij})$, allora $S(M) = R[x_1, \dots, x_n]/(\sum_i a_{ij} x_i)_j$ (@exr:talg-presented-symmetric).

::: check chk:talg-symmetric
1. Trova i ranghi di $S^3(\mathbb{Z}^2)$ e $S^3(\mathbb{Z}^3)$, ed elenca una base di ciascuno.
2. Sviluppa $(x + y)^3$ in $S(\mathbb{Z}^2)$ e confronta con la tua risposta al @chk:talg-tensor-algebra.
3. Descrivi $S(\mathbb{Z}/3)$ su $\mathbb{Z}$ come quoziente di $\mathbb{Z}[x]$.
:::
