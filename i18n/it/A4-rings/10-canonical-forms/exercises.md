---
title: Esercizi
source: content/A4-rings/10-canonical-forms/exercises.md
source_hash: "3b5a4d97"
translator: agent
reviewed_by: ""
---

::: exercise exr:canf-rational-from-factors {level=1}
Una matrice $A$ su $\mathbb{Q}$ ha fattori invarianti $x + 1$, $(x + 1)(x - 2)$ e $(x + 1)(x - 2)^2$. Trova la sua dimensione, $\chi_A$ e $m_A$, e scrivi la sua forma canonica razionale.
:::

::: exercise exr:canf-jordan-from-divisors {level=1}
Una matrice $A$ su $\mathbb{C}$ ha divisori elementari $(x - 1)^3$, $x - 1$, $(x + 2)^2$, $x + 2$ e $x - i$. Scrivi la sua forma di Jordan e i suoi fattori invarianti, e trova $\chi_A$ e $m_A$.
:::

::: exercise exr:canf-similar-three {level=1}
Quali due tra queste matrici su $\mathbb{Q}$ sono simili? Usa i fattori invarianti.
$$ A = \begin{pmatrix} 2 & 1 & 0 \\ 0 & 2 & 0 \\ 0 & 0 & 2 \end{pmatrix}, \quad B = \begin{pmatrix} 2 & 0 & 1 \\ 0 & 2 & 0 \\ 0 & 0 & 2 \end{pmatrix}, \quad C = \begin{pmatrix} 2 & 1 & 0 \\ 0 & 2 & 1 \\ 0 & 0 & 2 \end{pmatrix} . $$
:::

::: exercise exr:canf-cayley-check {level=1}
Sia $A = \begin{pmatrix} 1 & 2 \\ 3 & 4 \end{pmatrix}$. Trova $\chi_A$, verifica che $\chi_A(A) = 0$ e trova i fattori invarianti di $A$.
:::

::: exercise exr:canf-smith-three {level=2}
Sia
$$ A = \begin{pmatrix} 3 & 1 & 0 \\ -1 & 1 & 0 \\ 0 & 0 & 2 \end{pmatrix} . $$
Riduci $xI - A$ alla sua forma normale di Smith su $\mathbb{Q}[x]$ mediante operazioni per righe e per colonne. Poi scrivi la forma canonica razionale e la forma di Jordan di $A$.
:::

::: exercise exr:canf-minpoly-from-smith {level=2}
La forma normale di Smith di $xI - A$, per una matrice $A$ su $\mathbb{Q}$, di dimensioni $6 \times 6$, è $\operatorname{diag}(1, 1, 1, x, x(x - 1), x(x - 1)^2)$. Trova $\chi_A$, $m_A$, la forma di Jordan e il rango di $A$. $A$ è diagonalizzabile?
:::

::: exercise exr:canf-nilpotent-classes {level=2}
Elenca le classi di similitudine delle matrici nilpotenti $3 \times 3$, con i fattori invarianti e i ranghi di $N$ e $N^2$ per ciascuna. Quante classi di matrici nilpotenti $5 \times 5$ esistono?
:::

::: exercise exr:canf-transpose {level=2}
Dimostra che ogni matrice quadrata $A$ su un campo è simile alla sua trasposta $A^{\mathsf T}$, usando il @thm:canf-similarity. Confronta la tua dimostrazione con l'@exr:rcf-transpose.
:::

::: exercise exr:canf-f2-classes {level=2}
Elenca le classi di similitudine delle matrici $2 \times 2$ sul campo con $2$ elementi, con una matrice per ogni classe e la dimensione di ciascuna classe. Quante di esse sono classi di coniugio di $\mathrm{GL}_2$? Confronta con le classi di coniugio del gruppo simmetrico $S_3$.
:::

::: exercise exr:canf-diagonalizable {level=2}
Decidi quali di queste sono diagonalizzabili su $\mathbb{Q}$, su $\mathbb{R}$ e su $\mathbb{C}$.

1. $\begin{pmatrix} 0 & 1 \\ -1 & 0 \end{pmatrix}$.
2. $\begin{pmatrix} 1 & 1 \\ 0 & 1 \end{pmatrix}$.
3. Una matrice $A$ con $A^3 = A$.
4. La matrice della permutazione ciclica $e_1 \mapsto e_2 \mapsto e_3 \mapsto e_1$ di $F^3$.

Per il punto 3, che cosa cambia sul campo con $2$ elementi?
:::

::: exercise exr:canf-presentation-dimension {level=3}
Questo esercizio dimostra la seconda inclusione del @thm:canf-presentation contando le dimensioni.

1. Sia $K = (xI - A)F[x]^n$. Dimostra che le classi delle colonne generano $F[x]^n / K$ su $F$, così che la sua dimensione è al più $n$.
2. Deduci che l'applicazione suriettiva $F[x]^n / K \to V_A$ indotta da $\varepsilon$ è un isomorfismo.
3. Trova la dimensione di $F[x]^n / K$ in un secondo modo, dalla forma normale di Smith di $xI - A$ e dal grado di $\det(xI - A)$.
:::

::: exercise exr:canf-real-similar {level=3}
Dimostra il punto 2 della @prop:canf-field-extension per $F = \mathbb{R}$ e $E = \mathbb{C}$ senza usare i fattori invarianti. Sia $AS = SB$ con $S = U + iV$ invertibile e $U$, $V$ reali. Dimostra che $A(U + tV) = (U + tV)B$ per ogni numero reale $t$. Poi mostra che $\det(U + tV)$ è un polinomio in $t$ non nullo, e trova un reale $t$ tale che $U + tV$ sia invertibile.
:::

::: exercise exr:canf-classes-three {level=3}
Sia $F$ un campo finito con $q$ elementi. Dimostra che esistono $q^3 + q^2 + q$ classi di similitudine di matrici $3 \times 3$ su $F$, e che $\mathrm{GL}_3(F)$ ha $q^3 - q$ classi di coniugio. Verifica il primo conteggio con l'@exr:rcf-f2-classes.
:::

::: exercise exr:canf-commuting {level=3}
Sia $A$ una matrice $n \times n$ su $F$.

1. Dimostra che una matrice $S$, di dimensioni $n \times n$, commuta con $A$ esattamente quando l'applicazione $v \mapsto Sv$ è un omomorfismo di $F[x]$-moduli $V_A \to V_A$.
2. Sia $V_A$ ciclico, $V_A \cong F[x]/(d)$. Dimostra che ogni omomorfismo $F[x]/(d) \to F[x]/(d)$ è il prodotto per una certa classe $\bar g$. Deduci che le matrici che commutano con $A$ sono i polinomi $g(A)$, e che queste matrici formano uno spazio di dimensione $n$.
3. Per una $A$ generale con fattori invarianti $d_1, \dots, d_s$, mostra che le matrici che commutano con $A$ formano uno spazio di dimensione $\sum_{i, j} \deg \gcd(d_i, d_j)$. Usa il fatto che $\operatorname{Hom}(F[x]/(a), F[x]/(b)) \cong F[x]/(\gcd(a, b))$, come per i gruppi ciclici nella @prop:modh-hom-cyclic.
:::

::: exercise exr:canf-weierstrass {level=4 source=weierstrass1868}
Weierstrass classificò le coppie di forme quadratiche, cioè i fasci $xB - A$ di matrici simmetriche, mediante i divisori elementari di $xB - A$ su $F[x]$ [@weierstrass1868]. Due fasci $xB - A$ e $xB' - A'$ di matrici $n \times n$ su $F$ sono *strettamente equivalenti* se $P(xB - A)Q = xB' - A'$ per matrici costanti invertibili $P$ e $Q$.

1. Siano $B$ e $B'$ invertibili. Dimostra che $xB - A$ è strettamente equivalente a $xI - B^{-1}A$.
2. Dimostra il teorema di Weierstrass per questi fasci: $xB - A$ e $xB' - A'$ sono strettamente equivalenti esattamente quando hanno la stessa forma normale di Smith su $F[x]$.
3. Trova il nome che l'articolo dà ai divisori elementari, e la condizione sul determinante del fascio che l'articolo usa al posto di «$B$ è invertibile».
:::

::: exercise exr:canf-frobenius {level=4 source=frobenius1879}
Frobenius lesse i fattori invarianti di $xI - A$ dagli MCD dei suoi minori [@frobenius1879]. L'ultimo di essi dà il polinomio minimo. Sia $\Delta_{n-1}$ l'MCD monico dei minori $(n - 1) \times (n - 1)$ di $xI - A$.

1. Dimostra che $m_A = \chi_A / \Delta_{n-1}$, usando la @prop:snf-minors e il @thm:canf-cayley-hamilton.
2. Gli elementi dell'aggiunta $\operatorname{adj}(xI - A)$ sono questi minori, a meno di segno. Quindi $\operatorname{adj}(xI - A) = \Delta_{n-1} C(x)$ per una matrice $C(x)$ su $F[x]$. Dimostra che $(xI - A) C(x) = m_A(x) I$.
3. Verifica entrambe le parti per la matrice $A$ dell'@ex:canf-ranks.
:::

::: exercise exr:canf-compute {level=2 compute=true}
Usa il pacchetto `examples/A4/canonical`.

1. Trova i fattori invarianti e la forma canonica razionale della matrice $A$ dell'@ex:canf-ranks, e di $A + A^{\mathsf T}$.
2. Costruisci $J = J_3(1) \oplus J_2(1) \oplus J_1(-2)$, e nascondila come $SJS^{-1}$ con una matrice $S$ casuale, a elementi interi e invertibile. Verifica che `Jordan` ritrova i blocchi di $J$.
3. Genera $10^4$ matrici casuali $3 \times 3$ con elementi da $-2$ a $2$. Conta quante volte $V_A$ è ciclico, cioè quante volte $A$ ha un solo fattore invariante, e quante volte `Jordan` segnala che $\chi_A$ si spezza su $\mathbb{Q}$.
:::

## Parliamone

- A2 ha fornito tre dimostrazioni: una per la forma razionale, una per la forma di Jordan e una per il teorema di Cayley-Hamilton. Questo capitolo ha dato un teorema e ne ha ricavate tutte e tre. Discuti con un amico che cosa fa capire ciascun approccio che l'altro nasconde.
- La forma di Jordan richiede gli autovalori, la forma razionale no. Rifletti su quale forma calcoleresti in aritmetica esatta e quale in virgola mobile, dove una piccola variazione di $A$ può cambiare i blocchi.
- Un piccolo progetto: per $q = 2, 3, 5$, elenca tutte le matrici $2 \times 2$ sul campo con $q$ elementi, classificale in classi secondo i loro fattori invarianti, e confronta le dimensioni delle classi con la @prop:canf-classes-gl2.
