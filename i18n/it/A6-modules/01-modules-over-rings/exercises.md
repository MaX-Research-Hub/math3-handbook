---
title: Esercizi
source: content/A6-modules/01-modules-over-rings/exercises.md
source_hash: "20ea6c6d"
translator: agent
reviewed_by: ""
---

::: exercise exr:lmod-z6-z4 {level=1}
Sia $M = \mathbb{Z}/6 \oplus \mathbb{Z}/4$ come $\mathbb{Z}$-modulo.

1. Trova il più piccolo $n > 0$ tale che $nM = 0$, e deduci che $M$ è un modulo su $\mathbb{Z}/n$.
2. Trova il sottomodulo $2M$ e il suo numero di elementi.
3. Trova gli elementi $m$ con $2m = 0$. Quanti sono?
:::

::: exercise exr:lmod-nilpotent {level=1}
Sia $A = \begin{pmatrix} 1 & -1 \\ 1 & -1 \end{pmatrix}$ su $\mathbb{Q}$, e sia $V_A$ il $\mathbb{Q}[x]$-modulo della @sec:lmod-concrete.

1. Dimostra che $A^2 = 0$, cosicché $x^2$ annulla $V_A$.
2. Trova tutti i sottomoduli di $V_A$.
3. Trova una $P$ invertibile tale che $PAP^{-1} = \begin{pmatrix} 0 & 1 \\ 0 & 0 \end{pmatrix}$, e quindi un isomorfismo di $V_A$ con $V_N$.
:::

::: exercise exr:lmod-left-ideals {level=1}
Sia $W$ un sottospazio di $k^2$ formato dalle righe, e sia $L_W$ l'insieme delle matrici in $M_2(k)$ le cui due righe appartengono a $W$.

1. Dimostra che $L_W$ è un ideale sinistro di $M_2(k)$ di dimensione $2\dim W$.
2. Dimostra che ogni ideale sinistro di $M_2(k)$ di dimensione $2$ è $L_W$ per una retta $W$. (Suggerimento: una matrice non nulla $A$ nell'ideale ha una riga $w \neq 0$, diciamo la riga $i$, e $E_{1i}A$ e $E_{2i}A$ la pongono rispettivamente in una riga qualsiasi.)
3. Quanti ideali sinistri di dimensione $2$ ha $M_2(\mathbb{F}_2)$?
:::

::: exercise exr:lmod-matrices-bimodule {level=1}
Dimostra che le matrici $m \times n$ su $k$ formano un $(M_m(k), M_n(k))$-bimodulo. L'insieme delle matrici $m \times n$ con ultima colonna nulla è un sottobimodulo?
:::

::: exercise exr:lmod-transpose-op {level=2}
Sia $R$ un anello e $n \geq 1$.

1. Dimostra che la trasposizione è un isomorfismo di anelli $M_n(R)^{\mathrm{op}} \to M_n(R^{\mathrm{op}})$.
2. Deduci che $M_n(k) \cong M_n(k)^{\mathrm{op}}$ per un campo $k$.
3. Usa la trasposizione per trasformare le righe $k^n$, un $M_n(k)$-modulo destro, in un $M_n(k)$-modulo sinistro, e mostra che è isomorfo alle colonne.
:::

::: exercise exr:lmod-end-zn {level=2}
Sia $n \geq 2$.

1. Dimostra che $\operatorname{End}_\mathbb{Z}(\mathbb{Z}/n) \cong \mathbb{Z}/n$ come anelli.
2. Dimostra che gli idempotenti di $\mathbb{Z}/n$ corrispondono alle scomposizioni $n = ab$ con $\gcd(a, b) = 1$, e che un $n$ con $r$ fattori primi distinti dà $2^r$ idempotenti.
3. Elenca gli idempotenti di $\mathbb{Z}/60$ e la scomposizione di $\mathbb{Z}/60$ che ciascuno di essi determina.
:::

::: exercise exr:lmod-c2-modules {level=2}
Sia $C_2 = \{1, g\}$. Un $\mathbb{Q}[C_2]$-modulo di dimensione $2$ è $\mathbb{Q}^2$ con una matrice $T$ per $g$ tale che $T^2 = I$.

1. Dimostra che $T$ è diagonalizzabile con autovalori in $\{1, -1\}$. (Suggerimento: $v = \frac12(v + Tv) + \frac12(v - Tv)$.)
2. Deduci che esistono esattamente tre tali moduli a meno di isomorfismo, ed elencali.
3. Su $\mathbb{F}_2$, mostra che $T = \begin{pmatrix} 1 & 1 \\ 0 & 1 \end{pmatrix}$ dà un $\mathbb{F}_2[C_2]$-modulo che non è somma diretta di due rette. Quale passaggio del punto 1 non funziona?
:::

::: exercise exr:lmod-quaternion-op {level=2}
Dimostra che $q \mapsto \bar q$ è un isomorfismo di anelli $\mathbb{H} \to \mathbb{H}^{\mathrm{op}}$. Deduci che ogni $\mathbb{H}$-modulo destro è un $\mathbb{H}$-modulo sinistro con $q \cdot m = m\bar q$, e scrivi l'azione a sinistra di $i$ sul modulo destro $\mathbb{H}$.
:::

::: exercise exr:lmod-ibn-op {level=2}
Dimostra che $R$ ha numero di base invariante esattamente quando lo ha $R^{\mathrm{op}}$. (Suggerimento: prendi la trasposta delle matrici della @prop:lmod-iso-matrices.) Quindi la condizione può essere enunciata anche per i moduli destri.
:::

::: exercise exr:lmod-rotation-c3 {level=2}
Sia $C_3 = \langle g \rangle$ che agisce su $\mathbb{R}^2$ tramite la rotazione $T$ di angolo $2\pi/3$, come nella @fig:lmod-group-action.

1. Dimostra che il $\mathbb{R}[C_3]$-modulo $\mathbb{R}^2$ ha come unici sottomoduli $0$ e $\mathbb{R}^2$.
2. Su $\mathbb{C}$, trova i sottomoduli di $\mathbb{C}^2$ con la stessa matrice $T$.
3. Trova $\operatorname{End}_{\mathbb{R}[C_3]}(\mathbb{R}^2)$, e mostra che è un campo isomorfo a $\mathbb{C}$.
:::

::: exercise exr:lmod-compute-pairs {level=2 compute=true}
Una struttura di $k[x, y]$-modulo su $k^2$ è una coppia $(A_1, A_2)$ di matrici $2 \times 2$ con $A_1A_2 = A_2A_1$, e due coppie $(A_1, A_2)$ e $(B_1, B_2)$ danno moduli isomorfi esattamente quando $(B_1, B_2) = (PA_1P^{-1}, PA_2P^{-1})$ per una qualche $P$ invertibile. Su $\mathbb{F}_2$, scrivi un programma che elenchi le coppie che commutano e le raggruppi in classi. Quante coppie e quante classi ci sono? Verifica il numero di coppie a mano usando le dimensioni dei commutanti.
:::

::: exercise exr:lmod-lean-units {level=2 lean=true}
In Mathlib, la matrice elementare $E_{ij}$ con elemento $a$ è `Matrix.single i j a`. Dimostra che $E_{12}$ e $E_{21}$ non commutano in $M_2(\mathbb{Z})$. Gli indici variano su `Fin 2`, quindi $E_{12}$ è `Matrix.single 0 1 1`.

```lean
example : Matrix.single (0 : Fin 2) (1 : Fin 2) (1 : ℤ) * Matrix.single 1 0 1 ≠
    Matrix.single 1 0 1 * Matrix.single 0 1 1 := by
  sorry
```

A cosa sono uguali i due prodotti?
:::

::: exercise exr:lmod-end-right {level=3}
Dimostra il gemello del @thm:lmod-end-of-r per i moduli destri: l'anello degli endomorfismi del modulo destro $R_R$ è isomorfo a $R$ stesso, tramite $a \mapsto \lambda_a$ con $\lambda_a(r) = ar$. Perché qui non compare l'anello opposto? Deduci che se $R$ è commutativo, entrambi i teoremi dicono $\operatorname{End}_R(R) \cong R$.
:::

::: exercise exr:lmod-t2-summands {level=3}
Sia $R = T_2(k)$, l'anello delle matrici $2 \times 2$ triangolari superiori.

1. Trova tutti gli idempotenti di $R$. (Suggerimento: la diagonale di un idempotente è $(0, 0)$, $(1, 0)$, $(0, 1)$ oppure $(1, 1)$.)
2. Dimostra che ${}_R R = Re_{11} \oplus Re_{22}$, e descrivi $Re_{11}$ e $Re_{22}$ come moduli sulle colonne.
3. Usa il @thm:lmod-end-of-r e il @thm:lmod-summands-idempotents per trovare tutte le scomposizioni ${}_R R = N \oplus K$ con $N$ e $K$ non nulli. Sono $N$ e $K$ sempre isomorfi a $Re_{11}$ e $Re_{22}$?
:::

::: exercise exr:lmod-double-commutant {level=3}
Sia $J = J_3(0)$ il blocco di Jordan nilpotente di dimensione $3$ su $k$.

1. Dimostra che il commutante $\{J\}'$ è l'insieme dei polinomi $a + bJ + cJ^2$, di dimensione $3$.
2. Dimostra che il doppio commutante $\{J\}''$ coincide con $\{J\}'$.
3. Esegui a mano l'@alg:lmod-commutant sulle $9$ incognite per il punto 1, oppure usa il pacchetto, e verifica la dimensione $3$.
:::

::: exercise exr:lmod-weyl-charp {level=3}
Sia $k$ un campo di caratteristica $p > 0$, e sia $A_1$ il quoziente dell'algebra libera $k\langle X, \partial \rangle$ dell'@ex:lmod-path-algebras per l'ideale bilatero generato da $\partial X - X\partial - 1$, cosicché l'@eq:lmod-weyl vale in $A_1$. (Su un campo di caratteristica $p$ quest'anello è più grande dell'anello degli operatori della @def:lmod-weyl-algebra, poiché $\partial^p$ agisce come $0$ su $k[x]$.)

1. Dimostra che la moltiplicazione per $x$ e la derivata $d/dx$ agiscono sul quoziente $k[x]/(x^p)$, e che soddisfano l'@eq:lmod-weyl. Quindi $A_1$ ha un modulo di dimensione $p$, a differenza della caratteristica $0$.
2. Dimostra che ogni $A_1$-modulo di dimensione finita $n$ su $k$ soddisfa $p \mid n$. (Suggerimento: il ragionamento con la traccia della @prop:lmod-weyl-no-finite.)
3. Dimostra che $X^p$ e $\partial^p$ commutano con $X$ e $\partial$ in $A_1$, e quindi appartengono al centro di $A_1$.
:::

::: exercise exr:lmod-kronecker {level=4 source=gabriel1972}
Una rappresentazione del quiver di Kronecker con vettore di dimensione $(1, 1)$ è una coppia di scalari $(a, b)$, le due applicazioni $k \to k$.

1. Dimostra che $(a, b)$ e $(a', b')$ sono isomorfe esattamente quando $(a', b') = c(a, b)$ per un qualche $c \neq 0$.
2. Dimostra che $(0, 0)$ è decomponibile e ogni altra coppia è indecomponibile. Deduci che le rappresentazioni indecomponibili di dimensione $(1, 1)$ corrispondono ai punti della retta proiettiva su $k$.
3. Concludi che su un campo infinito il quiver di Kronecker ha infinite rappresentazioni indecomponibili, a differenza di $A_2$. Ciò è coerente con il teorema di Gabriel, poiché il grafo del quiver di Kronecker non è un diagramma di Dynkin.
:::

::: exercise exr:lmod-hamilton {level=4 source=hamilton1844}
Hamilton definì i quaternioni mediante $i^2 = j^2 = k^2 = ijk = -1$. Considera $\mathbb{H}$ come modulo sinistro su se stesso.

1. Dimostra che i suoi unici sottomoduli sono $0$ e $\mathbb{H}$.
2. Usa il @thm:lmod-end-of-r e l'@exr:lmod-quaternion-op per mostrare che $\operatorname{End}_\mathbb{H}(\mathbb{H}) \cong \mathbb{H}$.
3. Con $\mathbb{C} = \mathbb{R} + \mathbb{R}i$ che agisce a destra, $\mathbb{H}$ ha base $\mathbb{C}$ data da $1$, $j$. Scrivi le matrici complesse $2 \times 2$ della moltiplicazione a sinistra per $i$, $j$ e $k$, e verifica con esse che $ijk = -1$.
4. Dimostra che $\mathbb{R}^4 = \mathbb{H}$ con la moltiplicazione a sinistra è un modulo su $\mathbb{H}$, ma $\mathbb{R}^3$ non è un modulo su $\mathbb{H}$ per alcuna azione. (Suggerimento: un modulo su un anello a divisione è uno spazio vettoriale su di esso.)
:::
