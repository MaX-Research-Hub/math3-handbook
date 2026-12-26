---
title: Sottoalgebre e ideali
source: content/A9-lie-algebras/01-lie-algebras/04-lalg-ideals.md
source_hash: "9aca46b5"
translator: agent
reviewed_by: ""
---

## Sottoalgebre, ideali e quozienti

::: definition def:lalg-subalgebra (Sottoalgebra di Lie)
Una **sottoalgebra di Lie** di un'algebra di Lie $L$ è un sottospazio $K$ di $L$ tale che $[x, y] \in K$ per ogni $x, y \in K$.
:::

::: lean def:lalg-subalgebra
:::

Le algebre della Sezione 1.3 sono sottoalgebre di Lie di $\mathfrak{gl}_n$ o $\mathfrak{gl}_{2n}$, e ogni retta $kx$ lo è. Per sottospazi $I$ e $J$ di $L$, scriviamo $[I, J]$ per il sottospazio generato dalle parentesi di Lie $[x, y]$ con $x \in I$ e $y \in J$.

::: definition def:lalg-ideal (Ideale di Lie)
Un **ideale di Lie** di un'algebra di Lie $L$ è un sottospazio $I$ di $L$ tale che $[x, y] \in I$ per ogni $x \in L$ e $y \in I$, cioè tale che $[L, I] \subseteq I$.
:::

::: lean def:lalg-ideal
:::

D'ora in poi diciamo semplicemente ideali. Poiché $[y, x] = -[x, y]$, gli ideali sinistri e destri coincidono. Ogni parentesi di Lie in $\mathfrak{gl}_n$ ha traccia $0$, quindi $\mathfrak{sl}_n$ è un ideale di $\mathfrak{gl}_n$. La Sezione 1.3 ha mostrato che $[\mathfrak{b}_n, \mathfrak{b}_n] \subseteq \mathfrak{n}_n$, quindi $\mathfrak{n}_n$ è un ideale di $\mathfrak{b}_n$. Ma $\mathfrak{b}_n$ non è un ideale di $\mathfrak{gl}_n$ per $n \ge 2$, poiché $[E_{21}, E_{11}] = E_{21}$.

Somme e intersezioni di ideali sono ideali, e allo stesso modo $[I, J]$ è un ideale per ideali $I$ e $J$. Per $x \in L$, $a \in I$ e $b \in J$, la forma @eq:lalg-jacobi-leibniz dell'identità di Jacobi dà $[x, [a, b]] = [[x, a], b] + [a, [x, b]]$, ed entrambi i termini appartengono a $[I, J]$, poiché $[x, a] \in I$ e $[x, b] \in J$.

::: definition def:lalg-quotient (Algebra di Lie quoziente)
Sia $I$ un ideale di un'algebra di Lie $L$. L'**algebra di Lie quoziente** $L/I$ è lo spazio quoziente della @def:quo-quotient-space con la parentesi di Lie $[x + I, y + I] = [x, y] + I$.
:::

::: lean def:lalg-quotient
:::

La parentesi di Lie è ben definita: per $x' = x + a$ e $y' = y + b$ con $a, b \in I$, si ha $[x', y'] = [x, y] + [x, b] + [a, y] + [a, b]$, e gli ultimi tre termini appartengono a $I$. Le regole della @def:lalg-lie-algebra valgono in $L/I$ perché valgono in $L$, e l'applicazione quoziente conserva le parentesi di Lie. Una sottoalgebra non basta. Per $K = kx$ nell'algebra con $[x, y] = y$, gli elementi $0$ e $x$ hanno la stessa classe, ma $[0, y] = 0$ e $[x, y] = y$ hanno classi diverse.

## Il centro e l'algebra derivata

::: definition def:lalg-center (Centro di un'algebra di Lie)
Il **centro di un'algebra di Lie** $L$ è $Z(L) = \{ z \in L : [z, x] = 0 \text{ per ogni } x \in L \}$.
:::

::: lean def:lalg-center
:::

::: definition def:lalg-derived-algebra (Algebra derivata)
L'**algebra derivata** di un'algebra di Lie $L$ è il sottospazio $[L, L]$, il sottospazio generato da tutte le parentesi di Lie $[x, y]$.
:::

::: lean def:lalg-derived-algebra
:::

Entrambi sono ideali, poiché $[x, z] = 0 \in Z(L)$ e ogni parentesi di Lie appartiene a $[L, L]$. $L$ è abeliana esattamente quando $Z(L) = L$, ed esattamente quando $[L, L] = 0$. Per un ideale $I$, il quoziente $L/I$ è abeliano esattamente quando $[L, L] \subseteq I$. Quindi $[L, L]$ è l'ideale più piccolo con quoziente abeliano, come il sottogruppo dei commutatori per i gruppi.

Nell'algebra con $[x, y] = y$, l'algebra derivata è $ky$. In $\mathfrak{sl}_2$ le parentesi di Lie $2e$, $-2f$ e $h$ mostrano che l'algebra derivata è $\mathfrak{sl}_2$ fuori dalla caratteristica $2$.

::: proposition prop:lalg-derived-gl (L'algebra derivata e il centro di $\mathfrak{gl}_n$) {lean="none: a computation with matrix units; Mathlib does not state the derived algebra or the center of gl n"}
Per $n \ge 1$ e per ogni campo $k$, $[\mathfrak{gl}_n, \mathfrak{gl}_n] = \mathfrak{sl}_n$, e $Z(\mathfrak{gl}_n)$ è la retta $kI$ delle matrici scalari.
:::

::: proof
Ogni parentesi di Lie ha traccia $0$, quindi $[\mathfrak{gl}_n, \mathfrak{gl}_n] \subseteq \mathfrak{sl}_n$. Per l'inclusione inversa, sia $i \ne j$. Per l'@eq:lalg-matrix-units, $[E_{ii}, E_{ij}] = E_{ij}$ e $[E_{ij}, E_{ji}] = E_{ii} - E_{jj}$. Le matrici $E_{ij}$ con $i \ne j$ e le differenze $E_{ii} - E_{i+1, i+1}$ sono $n^2 - 1$ matrici linearmente indipendenti di traccia $0$, quindi generano $\mathfrak{sl}_n$.

Le matrici scalari sono centrali. Viceversa, supponiamo che $x$ commuti con ogni $E_{ij}$, $i \ne j$. Il prodotto $x E_{ij}$ ha la colonna $i$ di $x$ nella colonna $j$, e $E_{ij} x$ ha la riga $j$ di $x$ nella riga $i$, con zeri altrove. Quindi la colonna $i$ di $x$ è $0$ fuori dalla riga $i$, e $x_{ii} = x_{jj}$. Dunque $x$ è diagonale con elementi diagonali uguali.
:::

Quando la caratteristica di $k$ non divide $n$, $\mathfrak{gl}_n = \mathfrak{sl}_n \oplus kI$ è una somma diretta di ideali (@exr:lalg-gl-split).

## Algebre di Lie semplici

::: definition def:lalg-simple (Algebra di Lie semplice)
Un'algebra di Lie $L$ è un'**algebra di Lie semplice** se non è abeliana e i suoi unici ideali sono $0$ e $L$.
:::

::: lean def:lalg-simple
:::

Un'algebra semplice ha $Z(L) = 0$ e $[L, L] = L$, poiché entrambi sono ideali e l'altra possibilità renderebbe $L$ abeliana. La condizione «non abeliana» esclude l'algebra di dimensione $1$.

::: theorem thm:lalg-sl2-simple ($\mathfrak{sl}_2$ è semplice) {lean="none: Mathlib does not prove that sl2 over a field is simple; the proof is a computation in the standard basis"}
Se la caratteristica di $k$ non è $2$, allora $\mathfrak{sl}_2$ è un'algebra di Lie semplice. In caratteristica $2$, la retta $kh$ è un ideale di $\mathfrak{sl}_2$.
:::

::: proof
Supponiamo che la caratteristica non sia $2$. L'algebra non è abeliana, poiché $[e, f] = h \ne 0$. Sia $I$ un ideale non nullo e sia $x = ae + bh + cf$ un elemento non nullo di $I$. Per l'@eq:lalg-sl2-table, con $[e, h] = -2e$ e $[f, h] = 2f$,
$$ [e, x] = -2b e + c h, \qquad [e, [e, x]] = -2c e, \qquad [f, x] = -a h + 2b f, \qquad [f, [f, x]] = -2a f . $$
Tutti e quattro appartengono a $I$.

Se $c \ne 0$, allora $e \in I$, quindi $h = [e, f] \in I$ e $-2f = [h, f] \in I$. Se $a \ne 0$, allora $f \in I$, quindi $h \in I$ e $2e = [h, e] \in I$. Se $a = c = 0$, allora $h \in I$, quindi $2e$ e $-2f$ appartengono a $I$. In ogni caso $I = \mathfrak{sl}_2$.

In caratteristica $2$, la tabella dell'@eq:lalg-sl2-table dà $[h, e] = 0$ e $[h, f] = 0$. Quindi $h$ appartiene al centro, e la retta $kh$ è un ideale.
:::

In caratteristica $2$, $h = \operatorname{diag}(1, -1)$ è la matrice identità. L'@exr:lalg-sl2-simple fornisce una seconda dimostrazione tramite gli autovettori dell'applicazione $y \mapsto [h, y]$, e mostra che $\mathfrak{sl}_2$ in caratteristica $2$ è una copia dell'algebra di Heisenberg.

## Gli ideali di due algebre piccole

::: example ex:lalg-ideals-b2-gl2 (Gli ideali di $\mathfrak{b}_2$ e $\mathfrak{gl}_2$)
In $\mathfrak{b}_2$ prendiamo la base $a = E_{11}$, $n = E_{12}$, $d = E_{22}$, e poniamo $z = a + d = I$. Le parentesi di Lie sono $[a, n] = n$, $[d, n] = -n$ e $[a, d] = 0$. Sia $K$ un ideale e $u = \alpha a + \beta n + \gamma d \in K$. Allora $[a, u] = \beta n$ e $[n, u] = (\gamma - \alpha) n$ appartengono a $K$. Quindi $n \in K$ a meno che $u \in kz$. Dunque o $K \subseteq kz$, oppure $n \in K$, e in tal caso ogni sottospazio che contiene $n$ è un ideale, poiché ogni parentesi di Lie appartiene a $kn$. Gli ideali di $\mathfrak{b}_2$ sono quindi $0$, $kz$, $kn$, ogni piano che contiene $n$, e $\mathfrak{b}_2$.

Ora supponiamo che la caratteristica di $k$ sia diversa da $2$ e sia $K$ un ideale di $\mathfrak{gl}_2$. L'intersezione $K \cap \mathfrak{sl}_2$ è un ideale di $\mathfrak{sl}_2$, quindi per il @thm:lalg-sl2-simple è $\mathfrak{sl}_2$ oppure $0$. Nel primo caso $K$ è $\mathfrak{sl}_2$ o $\mathfrak{gl}_2$. Nel secondo, $[\mathfrak{gl}_2, K] \subseteq K \cap \mathfrak{sl}_2 = 0$, quindi $K \subseteq Z(\mathfrak{gl}_2) = kI$ per la @prop:lalg-derived-gl. Gli ideali di $\mathfrak{gl}_2$ sono $0$, $kI$, $\mathfrak{sl}_2$ e $\mathfrak{gl}_2$ (@fig:lalg-ideal-lattice).
:::

::: figure fig:lalg-ideal-lattice {fig=a9-lalg-ideal-lattice width=0.95}
Gli ideali di $\mathfrak{b}_2$ (a sinistra) e di $\mathfrak{gl}_2$ (a destra), ordinati per inclusione. In $\mathfrak{b}_2$ i piani che contengono $n = E_{12}$ formano una famiglia, uno per ogni retta di $\mathfrak{b}_2 / kn$.
:::

::: check chk:lalg-ideals
1. $\mathfrak{so}_n$ è un ideale di $\mathfrak{gl}_n$ per $n = 2$? Usa $[E_{11}, E_{12} - E_{21}]$.
2. Nell'algebra con $[x, y] = y$, dimostra che ogni $z$ con $[x, z] = 0$ è un multiplo di $x$. Concludi che il centro è $0$.
3. In $\mathfrak{b}_2$, il piano generato da $a$ e $n$ è un ideale?
:::
