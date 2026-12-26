---
title: Fattori invarianti e similitudine
source: content/A2-advanced-linear-algebra/07-rational-form/04-rcf-invariant-factors.md
source_hash: "977338d7"
translator: agent
reviewed_by: ""
---

Applichiamo la forma di Smith alla matrice caratteristica $xI - A$ di una matrice quadrata $A$. Il suo determinante è $\chi_A$, che non è $0$, quindi la forma di Smith non ha zeri sulla diagonale.

::: definition def:rcf-invariant-factors (Fattori invarianti)
Sia $A$ una matrice $n \times n$ su $F$ e sia $\operatorname{diag}(1, \dots, 1, d_1, \dots, d_s)$ la forma di Smith di $xI - A$, con $\deg d_i \geq 1$. I polinomi $d_1 \mid d_2 \mid \dots \mid d_s$ sono i **fattori invarianti** di $A$. I fattori invarianti di un operatore $T$ sono quelli della sua matrice in una qualsiasi base.
:::

::: lean def:rcf-invariant-factors
:::

L'ultima frase richiede la proposizione seguente: un cambio di base non li modifica. Poiché $\det P$ e $\det Q$ in $P(xI - A)Q$ sono costanti non nulle, e i $d_i$ sono monici,
$$ d_1 d_2 \cdots d_s = \det(xI - A) = \chi_A, \qquad \deg d_1 + \dots + \deg d_s = n . $$ {#eq:rcf-product}

::: proposition prop:rcf-similar-same (Matrici simili hanno gli stessi fattori invarianti)
Se $B = SAS^{-1}$ con $S$ invertibile su $F$, allora $xI - B \approx xI - A$. Quindi $A$ e $B$ hanno gli stessi fattori invarianti.
:::

::: proof
$xI - B = S(xI - A)S^{-1}$. Per il @thm:invertible-elementary la matrice invertibile $S$ su $F$ è un prodotto di matrici elementari su $F$, e così anche $S^{-1}$. Queste sono matrici elementari anche su $F[x]$. Quindi $xI - B$ si ottiene da $xI - A$ mediante operazioni elementari, e l'unicità del @thm:rcf-smith-form dà la stessa forma di Smith.
:::

::: lean prop:rcf-similar-same
:::

Il viceversa è il teorema principale della sezione seguente. Prima di esso, troviamo i fattori invarianti dei blocchi che il teorema usa.

::: lemma lem:rcf-companion-smith (La forma di Smith di una matrice compagna) {lean="none: Mathlib has no companion matrix of a polynomial"}
Per $p$ monico di grado $d$, $xI - C(p) \approx \operatorname{diag}(1, \dots, 1, p)$. Quindi $C(p)$ ha un solo fattore invariante, $p$.
:::

::: proof
Cancelliamo la riga $1$ e la colonna $d$ di $xI - C(p)$. Ciò che resta ha $-1$ sulla diagonale e zeri sotto di essa, quindi questo minore $(d - 1) \times (d - 1)$ vale $(-1)^{d-1}$. Quindi $D_{d-1} = 1$, e allora $D_j = 1$ per ogni $j < d$. Infatti $D_j$ divide $D_{j+1}$, poiché un minore di ordine $j + 1$, sviluppato lungo una riga, è una combinazione di minori di ordine $j$. Per il @thm:rcf-cyclic-companion, $D_d = \det(xI - C(p)) = p$. Il @thm:rcf-smith-form dà $d_1 = \dots = d_{d-1} = 1$ e $d_d = p$.
:::

Per una matrice a blocchi diagonali, la matrice caratteristica è anch'essa a blocchi diagonali, e le operazioni su un blocco non toccano gli altri. La proposizione seguente usa questo fatto.

::: proposition prop:rcf-block-companion (Fattori invarianti di una matrice compagna a blocchi) {lean="none: Mathlib has no companion matrix of a polynomial"}
Siano $d_1 \mid d_2 \mid \dots \mid d_s$ monici di grado almeno $1$. Allora i fattori invarianti di $C(d_1) \oplus \dots \oplus C(d_s)$ sono $d_1, \dots, d_s$.
:::

::: proof
Riduciamo ogni blocco di $xI - (C(d_1) \oplus \dots \oplus C(d_s))$ mediante il @lem:rcf-companion-smith. Il risultato è una matrice diagonale con gli elementi $d_1, \dots, d_s$ e degli uni. Scambiamo le righe, e nello stesso modo le colonne, per portare gli uni all'inizio. La matrice $\operatorname{diag}(1, \dots, 1, d_1, \dots, d_s)$ è in forma di Smith, perché $d_1 \mid \dots \mid d_s$.
:::

La divisibilità è essenziale. Per $p = x$ e $q = x + 1$, la matrice $C(x) \oplus C(x + 1) = \operatorname{diag}(0, -1)$ ha matrice caratteristica $\operatorname{diag}(x, x + 1)$. La sua forma di Smith è $\operatorname{diag}(1, x(x + 1))$, per il @chk:rcf-smith, non $\operatorname{diag}(x, x + 1)$. Quindi il suo unico fattore invariante è $x^2 + x$, ed è simile a $C(x^2 + x)$.

::: example ex:rcf-invariant-jordan (Fattori invarianti da una forma di Smith)
Per l'@ex:rcf-smith-jordan, $J = J_2(2) \oplus J_1(2)$ ha fattori invarianti $x - 2$ e $(x - 2)^2$. Il loro prodotto è $(x - 2)^3 = \chi_J$, come afferma l'@eq:rcf-product. L'ultimo è $m_J = (x - 2)^2$. La @fig:rcf-divisibility-ladder disegna i fattori invarianti di una matrice più grande.
:::

::: figure fig:rcf-divisibility-ladder {fig=a2-rcf-divisibility-ladder width=0.85}
I fattori invarianti $d_1 = x - 1$, $d_2 = (x - 1)(x^2 + 1)$ e $d_3 = (x - 1)^2 (x^2 + 1)$ di una matrice $8 \times 8$ su $\mathbb{Q}$. Ogni gradino verso l'alto moltiplica per un polinomio, quindi ogni $d_i$ divide il successivo. Il più alto è $m_A$, e il prodotto di tutti e tre è $\chi_A$.
:::

I fattori invarianti danno subito $m_A$ e $\chi_A$. L'ultimo è $m_A$: ciò segue dalla forma canonica razionale nella sezione seguente (@thm:rcf-rational-form). Il prodotto è $\chi_A$, per l'@eq:rcf-product. Ma dicono più di questi due polinomi: $A$ e $B$ all'inizio del capitolo hanno lo stesso $\chi$, e i fattori invarianti $x^2 + 1, x^2 + 1$ e $(x^2 + 1)^2$ le distinguono.

::: check chk:rcf-invariant-factors
Una matrice $A$ di dimensione $7 \times 7$ ha tre fattori invarianti. I primi due sono $x - 3$ e $(x - 3)(x^2 + 1)$, e $\chi_A = (x - 3)^3 (x^2 + 1)^2$. Trova il terzo e $m_A$.
:::
