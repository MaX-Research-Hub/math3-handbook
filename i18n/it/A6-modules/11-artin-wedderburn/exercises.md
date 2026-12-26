---
title: Esercizi
source: content/A6-modules/11-artin-wedderburn/exercises.md
source_hash: "d6f0c431"
translator: agent
reviewed_by: ""
---

::: exercise exr:artw-q-m2q {level=1}
Sia $R = \mathbb{Q} \times M_2(\mathbb{Q})$.

1. Trova gli $R$-moduli semplici a meno di isomorfismo e l'anello degli endomorfismi di ciascuno.
2. Scrivi ${}_R R$ come somma diretta di moduli semplici e verifica la dimensione su $\mathbb{Q}$.
:::

::: exercise exr:artw-m3h {level=1}
Sia $R = M_3(\mathbb{H})$. Trova $\dim_{\mathbb{R}} R$, l'$R$-modulo semplice $S$ e $\dim_{\mathbb{R}} S$. Dimostra che $\operatorname{End}_R(S) \cong \mathbb{H}$ e trova il numero di copie di $S$ in ${}_R R$.
:::

::: exercise exr:artw-c-c4 {level=1}
Dimostra che $\mathbb{C}[C_4] \cong \mathbb{C}^4$, con $C_4 = \langle x \rangle$. Trova l'idempotente primitivo $e$ tale che $xe = ie$.
:::

::: exercise exr:artw-which-simple {level=1}
Stabilisci quali anelli sono semplici e quali sono semisemplici: $M_3(\mathbb{F}_5)$, $\mathbb{Z}/7 \times \mathbb{Z}/7$, $\mathbb{H}$, le matrici triangolari superiori $T_2(\mathbb{Q})$, l'algebra di Weyl $A_1(\mathbb{Q})$ e $\mathbb{Z}$.
:::

::: exercise exr:artw-m2z-ideals {level=2}
1. Trova l'ideale bilatero di $M_2(\mathbb{Z})$ generato da $\begin{bmatrix} 4 & 6 \\ 0 & 10 \end{bmatrix}$.
2. Sia $L$ l'insieme delle matrici a coefficienti interi le cui righe appartengono a $\mathbb{Z}(1, 2)$. Dimostra che $L$ è un ideale sinistro e non un ideale bilatero.
3. Dimostra che $M_2(\mathbb{Z})/M_2(n\mathbb{Z}) \cong M_2(\mathbb{Z}/n)$ e trova gli $n$ per cui è un anello semplice.
:::

::: exercise exr:artw-r-c3 {level=2}
Sia $C_3 = \langle x \rangle$. Dimostra che $\mathbb{R}[C_3] \cong \mathbb{R} \times \mathbb{C}$, con i due idempotenti centrali $\frac{1}{3}(1 + x + x^2)$ e $\frac{1}{3}(2 - x - x^2)$. Scrivi $\mathbb{C}[C_3]$ e $\mathbb{Q}[C_3]$ come prodotti di campi.
:::

::: exercise exr:artw-d4-q8 {level=2}
Sia $D_4 = \langle r, s \mid r^4 = s^2 = 1, \ srs^{-1} = r^{-1} \rangle$.

1. Dimostra che $\mathbb{R}[D_4] \cong \mathbb{R}^4 \times M_2(\mathbb{R})$. Usa gli idempotenti centrali $\frac{1}{2}(1 \pm r^2)$ e manda $r$ e $s$ in $\begin{bmatrix} 0 & -1 \\ 1 & 0 \end{bmatrix}$ e $\begin{bmatrix} 1 & 0 \\ 0 & -1 \end{bmatrix}$.
2. Trova una base del centro di $\mathbb{R}[D_4]$ e confronta la sua dimensione con il punto 1.
:::

::: exercise exr:artw-center-mnd {level=2}
Sia $D$ un anello a divisione. Dimostra che il centro di $M_n(D)$ è l'insieme delle matrici scalari $cI$ con $c$ nel centro di $D$. Deduci che $M_n(D) \cong M_m(D')$ con $D, D'$ campi implica $n = m$ e $D \cong D'$.
:::

::: exercise exr:artw-q-c3c3 {level=2}
Dimostra che $\mathbb{Q}[C_3 \times C_3] \cong \mathbb{Q} \times \mathbb{Q}(\zeta_3)^4$ e $\mathbb{Q}[C_9] \cong \mathbb{Q} \times \mathbb{Q}(\zeta_3) \times \mathbb{Q}(\zeta_9)$. Dimostra che i due anelli non sono isomorfi, benché entrambi diventino $\mathbb{C}^9$ su $\mathbb{C}$.
:::

::: exercise exr:artw-brauer-fails {level=2}
Sia $R = T_3(\mathbb{Q})$ l'anello delle matrici triangolari superiori $3 \times 3$.

1. Dimostra che $\mathbb{Q} E_{11}$ e $\mathbb{Q} E_{13}$ sono ideali sinistri minimali di $R$.
2. Quale di essi è $Re$ per un idempotente $e$, e quale ha un complemento in ${}_R R$? Confronta con il @lem:artw-brauer.
:::

::: exercise exr:artw-weyl-char-p {level=3}
Sia $k$ un campo con $\operatorname{char} k = p > 0$ e sia $A$ l'anello generato su $k$ da $X$ e $\partial$ con $\partial X - X \partial = 1$. Dimostra che $X^p$ è centrale in $A$. Facciamo agire $X$ come la moltiplicazione per $x$ e $\partial$ come $d/dx$. Usa il modulo $k[x]$ per dimostrare che $X^p \neq 0$, e il modulo $k[x]/(x^p)$ per dimostrare che $A X^p \neq A$. Quindi $A$ non è semplice.
:::

::: exercise exr:artw-central-idempotents {level=3}
Sia $R \cong R_1 \times \dots \times R_r$ con ogni $R_i$ semplice. Dimostra che ogni ideale bilatero di $R$ è un prodotto $\prod_{i \in S} R_i$ per un sottoinsieme $S$, quindi $R$ ha esattamente $2^r$ ideali bilateri. Sia $e_i$ l'identità di $R_i$, come elemento di $R$. Dimostra che $e_1, \dots, e_r$ sono i soli idempotenti centrali $e \neq 0$ che non sono somma di due idempotenti centrali ortogonali diversi da $0$.
:::

::: exercise exr:artw-dim8 {level=3}
1. Elenca le $\mathbb{C}$-algebre semisemplici di dimensione $8$ a meno di isomorfismo.
2. Dimostra che $M_2(\mathbb{C})^2$ non è $\mathbb{C}[G]$ per nessun gruppo $G$. Quale delle altre due è $\mathbb{C}[G]$ per un gruppo abeliano $G$?
:::

::: exercise exr:artw-end-infinite {level=3}
Sia $V$ uno spazio vettoriale di dimensione infinita numerabile su un campo $k$, e $R = \operatorname{End}_k(V)$. Dimostra che le applicazioni di rango finito formano un ideale bilatero $I$ con $0 \neq I \neq R$. Sia $v_1, v_2, \dots$ una base di $V$ e $W_m = \langle v_1, \dots, v_m \rangle$. Usa gli ideali sinistri $\{f : f(W_m) = 0\}$ per dimostrare che $R$ non è artiniano a sinistra.
:::

::: exercise exr:artw-wedderburn1908 {level=4 source=wedderburn1908}
Sia $A$ un'algebra di dimensione finita su un campo $k$.

1. Dimostra che la somma di due ideali bilateri nilpotenti è nilpotente. Deduci che $A$ ha un più grande ideale bilatero nilpotente $N$.
2. Dimostra che $A/N$ non ha ideali bilateri nilpotenti diversi da $0$. Deduci con il @thm:artw-no-nilpotent che $A/N$ è semisemplice.
3. Trova $N$ e $A/N$ per $A = T_2(k)$ e dimostra che il tuo $N$ è il più grande ideale nilpotente.
:::

::: exercise exr:artw-artin1927 {level=4 source=artin1927}
Artin supponeva entrambe le condizioni sulle catene sugli ideali sinistri. Questo esercizio mostra fino a dove arriva quella discendente senza l'altra.

1. Sia $R$ un anello artiniano a sinistra senza divisori dello zero, e $a \neq 0$. Usa la catena $Ra \supseteq Ra^2 \supseteq \dots$ per dimostrare che $a$ ha un inverso sinistro. Deduci che $R$ è un anello a divisione.
2. Dimostra che un anello artiniano a sinistra senza elementi nilpotenti diversi da $0$ è un prodotto finito di anelli a divisione.
3. Dimostra che $\mathbb{Z}$ non ha divisori dello zero e non è un anello a divisione. Quale ipotesi non è soddisfatta?
:::

::: exercise exr:artw-compute {level=2 compute=true}
Usa `CyclicQ`, `RealCyclic` e `AbelianQ` di `examples/A6/wedderburn`, oppure un programma tuo che segua l'@alg:artw-blocks.

1. Per $n \leq 24$, elenca le dimensioni dei campi di $\mathbb{Q}[C_n]$ e la coppia $(a, b)$ con $\mathbb{R}[C_n] \cong \mathbb{R}^a \times \mathbb{C}^b$. Verifica che $a + 2b = n$.
2. Per quali $n \leq 24$ gli anelli $\mathbb{Q}[C_n]$ e $\mathbb{R}[C_n]$ hanno lo stesso numero di fattori?
3. Dimostra che i cinque gruppi abeliani di ordine $16$ danno cinque anelli $\mathbb{Q}[G]$ diversi.
:::

::: exercise exr:artw-lean {level=2 lean=true}
In Mathlib, `IsSimpleRing R` afferma che $R$ è un anello semplice. Dimostra che $M_2(\mathbb{Q})$ è semplice, come nel @thm:artw-matrix-simple.

```lean
example : IsSimpleRing (Matrix (Fin 2) (Fin 2) ℚ) := by
  sorry
```
:::
