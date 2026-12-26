---
title: L'algebra esterna su un anello
source: content/A6-modules/08-tensor-algebras/03-talg-exterior.md
source_hash: "78371e9c"
translator: agent
reviewed_by: ""
---

## Quadrati che si annullano

La costruzione della @prop:wedge-construction funziona su ogni anello commutativo. A2 divide per i tensori con due fattori uguali in posti qualsiasi; qui usiamo i quadrati di elementi contigui, che danno lo stesso ideale per l'@eq:talg-anticommute. Sia $J$ l'ideale di $T(M)$ generato dai quadrati $x \otimes x$ con $x \in M$. Come per $I$, $J$ è la somma delle sue parti $J_k$ di grado $k$, e $J_0 = J_1 = 0$.

::: definition def:talg-exterior-algebra (Algebra esterna su un anello)
L'[[exterior-algebra|algebra esterna]] di un modulo $M$ è $\Lambda(M) = T(M)/J$. Scriviamo $x_1 \wedge \dots \wedge x_k$ per la classe di $x_1 \otimes \dots \otimes x_k$. La parte di grado $k$ è la [[exterior-power|potenza esterna]] $\Lambda^k(M) = T^k(M)/J_k$.
:::

::: lean def:talg-exterior-algebra
:::

In $\Lambda(M)$ si ha $x \wedge x = 0$. Sviluppando $(x + y) \wedge (x + y) = 0$ si ottiene
$$ x \wedge y = -\, y \wedge x \qquad (x, y \in M) . $$ {#eq:talg-anticommute}
Quindi uno scambio di elementi contigui cambia il segno, e un fattore ripetuto dà $0$.

::: pitfall pit:talg-characteristic-two (L'anticommutatività è più debole in caratteristica 2)
Non definire $\Lambda(M)$ tramite l'@eq:talg-anticommute. Su $\mathbb{F}_2$ la relazione $x \otimes y + y \otimes x$ coincide con $x \otimes y - y \otimes x$, e quindi il quoziente è $S(M)$, dove $x^2 \neq 0$. Il problema è che $2$ può non essere invertibile: per $M = \mathbb{Z}$ quel quoziente è $\mathbb{Z}[x]/(2x^2)$, dove $x^2 \neq 0$, mentre $\Lambda(\mathbb{Z}) = \mathbb{Z} \oplus \mathbb{Z}$.
:::

Un'applicazione $k$-lineare $f$ è [[alternating-map|alternante]] quando $f(x_1, \dots, x_k) = 0$ se due elementi contigui sono uguali. Una $f$ di questo tipo si annulla su $J_k$, quindi induce un'applicazione lineare su $\Lambda^k(M)$.

## Determinanti su un anello

La formula dell'@eq:det-formula usa solo somme e prodotti, quindi definisce $\det A$ su un anello commutativo. È $n$-lineare e alternante nelle colonne: se le colonne $i$ e $j$ sono uguali, accoppiamo ogni $\sigma$ pari con $(i\ j) \circ \sigma$. I due termini di una coppia hanno prodotti uguali e segni opposti, quindi si cancellano.

::: theorem thm:talg-exterior-basis (Base delle potenze esterne)
Sia $M$ libero con base $e_1, \dots, e_n$. Per un sottoinsieme $S = \{s_1 < \dots < s_k\}$ di $\{1, \dots, n\}$, poniamo $e_S = e_{s_1} \wedge \dots \wedge e_{s_k}$, con $e_\varnothing = 1$. Allora $\Lambda^k(M)$ è libero e ha per base gli $e_S$ con $|S| = k$. Quindi $\Lambda^k(M)$ ha rango $\binom{n}{k}$, $\Lambda^k(M) = 0$ per $k > n$, e $\Lambda(M)$ ha rango $2^n$.
:::

::: proof
Per il @lem:talg-words, i prodotti $e_{i_1} \wedge \dots \wedge e_{i_k}$ generano. Quelli con un indice ripetuto sono $0$, e gli altri sono $\pm e_S$ per l'@eq:talg-anticommute. Per l'indipendenza, sia $L_S(x_1, \dots, x_k)$ il determinante delle righe $s_1, \dots, s_k$ della matrice con colonne $x_1, \dots, x_k$. È alternante, quindi è una forma lineare su $\Lambda^k(M)$, con $L_S(e_T) = 1$ se $T = S$ e $0$ se $T \neq S$. Applichiamo $L_S$ a una relazione $\sum_T c_T e_T = 0$ per ottenere $c_S = 0$.
:::

::: lean thm:talg-exterior-basis
:::

Lo stesso ragionamento mostra che, se $M$ ha $n$ generatori, allora $\Lambda^k(M) = 0$ per $k > n$.

## Tre lettere

::: example ex:talg-lambda-r3 (L'algebra esterna di $R^3$ con i sottoinsiemi)
Sia $M = R^3$. Per il @thm:talg-exterior-basis, $\Lambda(R^3)$ ha per base gli $8$ prodotti
$$ 1, \quad e_1, e_2, e_3, \quad e_{12}, e_{13}, e_{23}, \quad e_{123} , $$
uno per ogni sottoinsieme di $\{1, 2, 3\}$. Se $S$ e $T$ hanno intersezione non vuota, allora $e_S \wedge e_T = 0$. Altrimenti ordiniamo i fattori con scambi di elementi contigui; ogni coppia $s \in S$, $t \in T$ con $s > t$ richiede uno scambio, quindi
$$ e_S \wedge e_T = (-1)^{N(S, T)} e_{S \cup T} , \qquad N(S, T) = |\{(s, t) \in S \times T : s > t\}| . $$ {#eq:talg-subset-sign}
Ad esempio $e_2 \wedge e_{13} = -e_{123}$ e $e_3 \wedge e_{12} = e_{123}$ (@fig:talg-exterior).
:::

::: figure fig:talg-exterior {fig=a6-talg-exterior width=0.95}
(a) I prodotti $e_S \wedge e_T$ in $\Lambda(R^3)$; una casella vuota è $0$, e una casella $\pm e_{S \cup T}$ ha il segno dell'@eq:talg-subset-sign. (b) I sottoinsiemi come vertici di un cubo.
:::

Quindi i coefficienti di $x \wedge y$ in $\Lambda^2(R^3)$ sono i minori $2 \times 2$ della matrice con colonne $x$ e $y$.

## Somme dirette e le tre serie

::: proposition prop:talg-exterior-sum (L'algebra esterna di una somma diretta) {lean="none: Mathlib has no splitting of the exterior algebra of a direct sum into tensor products of exterior powers"}
Siano $M$ e $N$ liberi di rango finito. Allora per ogni $k$,
$$ \Lambda^k(M \oplus N) \cong \bigoplus_{i + j = k} \Lambda^i(M) \otimes \Lambda^j(N) , $$
con $(x_1 \wedge \dots \wedge x_i) \otimes (y_1 \wedge \dots \wedge y_j) \mapsto x_1 \wedge \dots \wedge x_i \wedge y_1 \wedge \dots \wedge y_j$.
:::

::: proof
Scegliamo una base $e_1, \dots, e_m$ di $M$ e $e_{m+1}, \dots, e_{m+n}$ di $N$. Spezziamo $S$ in $A = S \cap \{1, \dots, m\}$ e $B = S \setminus A$. Allora $e_A \otimes e_B \mapsto e_A \wedge e_B = e_S$, quindi per il @thm:tnsm-free e il @thm:talg-exterior-basis una base va in una base.
:::

Ciò vale per tutti i moduli $M$ e $N$ [@bourbaki1989]. Una serie formale registra i ranghi delle tre algebre (@fig:talg-hilbert).

::: proposition prop:talg-hilbert-series (Serie di Hilbert) {lean="none: the proof needs the ranks of the graded parts and identities of power series, a long computation that is not in Lean yet"}
Sia $M$ libero di rango $n$. Le serie formali $\sum_k (\operatorname{rank} A^k)\, t^k$ per $A^k = T^k(M)$, $S^k(M)$ e $\Lambda^k(M)$ sono
$$ \frac{1}{1 - nt} , \qquad \frac{1}{(1 - t)^n} , \qquad (1 + t)^n . $$ {#eq:talg-hilbert}
:::

::: proof
I ranghi sono $n^k$, $\binom{n+k-1}{k}$ e $\binom{n}{k}$ (@lem:talg-words, @thm:talg-polynomials, @thm:talg-exterior-basis). In $1/(1 - t)^n = (1 + t + t^2 + \dots)^n$ il coefficiente di $t^k$ conta i monomi di grado $k$. Le altre due sono la serie geometrica e il teorema binomiale.
:::

::: figure fig:talg-hilbert {fig=a6-talg-hilbert width=0.85}
I ranghi di $T^k$, $S^k$ e $\Lambda^k$ di $R^2$ per $k \leq 4$: i coefficienti di $1/(1 - 2t)$, $1/(1 - t)^2$ e $(1 + t)^2$.
:::

::: check chk:talg-exterior
1. In $\Lambda(\mathbb{Z}^3)$, calcola $(e_1 + e_3) \wedge (e_2 - e_1)$ e $e_{13} \wedge e_2$.
2. Trova il rango di $\Lambda^2(\mathbb{Z}^4)$ e il rango della parte pari $\bigoplus_k \Lambda^{2k}(\mathbb{Z}^4)$.
3. Dimostra che $\Lambda^2(\mathbb{Z}/6) = 0$ su $\mathbb{Z}$.
:::
