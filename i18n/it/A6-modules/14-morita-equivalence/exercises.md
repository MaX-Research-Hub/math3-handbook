---
title: Esercizi
source: content/A6-modules/14-morita-equivalence/exercises.md
source_hash: "2fb8eb3d"
translator: agent
reviewed_by: ""
---

::: exercise exr:mrt-simple-modules {level=1}
Usa il @thm:mrt-matrix per dimostrare che $M_3(\mathbb{Q})$ ha un solo modulo sinistro semplice a meno di isomorfismo. Poi trova tutti gli ideali sinistri di $M_3(\mathbb{Q})$ che sono semplici come moduli sinistri.
:::

::: exercise exr:mrt-center-matrix {level=1}
Trova il centro di $M_n(\mathbb{Z})$ con un calcolo diretto con le matrici elementari, e confronta la risposta con il @thm:mrt-center.
:::

::: exercise exr:mrt-z2-columns {level=1}
Dimostra che il modulo delle colonne $\mathbb{Z}^2$ su $M_2(\mathbb{Z})$ è un progeneratore con anello degli endomorfismi $\mathbb{Z}$, e che non è libero.
:::

::: exercise exr:mrt-count-f3 {level=1}
Sia $N$ l'insieme delle matrici $2 \times 3$ su $\mathbb{F}_3$, un modulo sinistro su $M_2(\mathbb{F}_3)$ con $X \mapsto AX$. Quanti sottomoduli ha $N$?
:::

::: exercise exr:mrt-two-units {level=2}
Sia $R$ un anello e $e = E_{11} + E_{22}$ in $S = M_3(R)$. Dimostra che $e$ è pieno e che $eSe \cong M_2(R)$, quindi $M_3(R) \sim M_2(R)$. Quale $M_2(R)$-modulo si ottiene dal modulo delle colonne $R^3$?
:::

::: exercise exr:mrt-basic-product {level=2}
Trova l'anello basico di $M_2(k) \times M_3(k)$ per un campo $k$, con un idempotente $e$ come nel @thm:mrt-basic.
:::

::: exercise exr:mrt-k-kk {level=2}
Senza usare il centro, dimostra che un campo $k$ e $k \times k$ non sono equivalenti secondo Morita. Conta i moduli semplici a meno di isomorfismo.
:::

::: exercise exr:mrt-z6 {level=2}
Sia $R = \mathbb{Z}/6$. Dimostra che $\mathbb{Z}/2$ è un $R$-modulo proiettivo finitamente generato che non è un generatore. Trova tutti i progeneratori di $R$ a meno di isomorfismo, e l'anello $\operatorname{End}_R(P)^{\mathrm{op}}$ per $P = \mathbb{Z}/2 \oplus \mathbb{Z}/2 \oplus \mathbb{Z}/3$.
:::

::: exercise exr:mrt-t3 {level=2}
Sia $\Lambda = T_3(k)$ l'anello delle matrici triangolari superiori $3 \times 3$ su un campo $k$. Calcola $\Lambda e\Lambda$ per $e = E_{11}$, $E_{22}$, $E_{33}$ e $E_{11} + E_{33}$. Quali somme di $E_{ii}$ sono idempotenti pieni? $\Lambda$ è basico?
:::

::: exercise exr:mrt-converse {level=3}
Sia $F \colon R\text{-Mod} \to S\text{-Mod}$ un'equivalenza con inversa $G$, e poni $P = G(S)$. Dimostra che $P$ è un progeneratore, che $\operatorname{End}_R(P)^{\mathrm{op}} \cong S$, e che $F \cong \operatorname{Hom}_R(P, -)$.
:::

::: exercise exr:mrt-artinian {level=3}
Dimostra che «artiniano a sinistra» e «noetheriano a sinistra» sono invarianti di Morita degli anelli.
:::

::: exercise exr:mrt-local {level=3}
Sia $R$ un anello locale. Dimostra che gli anelli equivalenti secondo Morita a $R$ sono, a meno di isomorfismo, gli anelli $M_n(R)$ con $n \geq 1$.
:::

::: exercise exr:mrt-trace {level=3}
L'ideale traccia $\tau(P)$ di un $R$-modulo sinistro $P$ è la somma delle immagini di tutte le applicazioni $P \to R$.

1. Dimostra che $\tau(P)$ è un ideale bilatero, e che $P$ è un generatore esattamente quando $\tau(P) = R$.
2. Dimostra che $\tau(P)P = P$ quando $P$ è proiettivo.
3. Trova $\tau(\mathbb{Z}/2)$ su $\mathbb{Z}/6$.
:::

::: exercise exr:mrt-basic-unique {level=3}
Sia $R$ artiniano a sinistra. Dimostra che l'anello $eRe$ del @thm:mrt-basic non dipende dalla scelta degli $e_i$ e degli $i_j$, a meno di isomorfismo. Poi dimostra che anelli artiniani a sinistra equivalenti secondo Morita hanno anelli basici isomorfi.
:::

::: exercise exr:mrt-morita1958 {level=4 source=morita1958}
L'articolo di Morita del 1958 mostra che il bimodulo di un'equivalenza è un progeneratore da entrambe le parti. Sia $P$ un progeneratore di $R\text{-Mod}$ e $S = \operatorname{End}_R(P)^{\mathrm{op}}$.

1. Dimostra che $P$ è un progeneratore come modulo destro su $S$.
2. Dimostra che $r \mapsto (p \mapsto rp)$ è un isomorfismo di anelli $R \to \operatorname{End}_S(P_S)$.
:::

::: exercise exr:mrt-bass1968 {level=4 source=bass1968}
Il libro di Bass del 1968 descrive un'equivalenza con una coppia di bimoduli. Sia $P$ un progeneratore di $R\text{-Mod}$, $S = \operatorname{End}_R(P)^{\mathrm{op}}$ e $Q = \operatorname{Hom}_R(P, R)$, un $(S, R)$-bimodulo con $(sf)(p) = f(p \cdot s)$ e $(fr)(p) = f(p)r$.

1. Dimostra che $p \otimes f \mapsto f(p)$ è un isomorfismo $P \otimes_S Q \to R$ di $(R, R)$-bimoduli.
2. Dimostra che $f \otimes p \mapsto (x \mapsto f(x)p)$ è un isomorfismo $Q \otimes_R P \to S$ di $(S, S)$-bimoduli.
3. Deduci che $Q \otimes_R -$ è un'equivalenza inversa di $P \otimes_S -$.
:::

::: exercise exr:mrt-compute-basic {level=2 compute=true}
Per un primo $p$ e dimensioni $n_1, \dots, n_r$, poni $R = M_{n_1}(\mathbb{F}_p) \times \dots \times M_{n_r}(\mathbb{F}_p)$, come matrici diagonali a blocchi, e sia $e$ la matrice con un $1$ nella prima posizione di ogni blocco. Per $p = 2$ con dimensioni $(2, 2, 3)$, $p = 3$ con $(1, 2, 2)$, e $p = 5$ con $(3, 1, 1, 2)$, trova $\dim R$, $\dim ReR$ e $\dim eRe$ con un programma, come `BasicAlgebra` in `examples/A6/morita`. Spiega perché $\dim eRe = r$, e perché il programma deve rifiutare $e = 1$ quando un $n_i$ è maggiore di $1$.
:::

::: exercise exr:mrt-lean {level=1 lean=true}
In Mathlib, `Matrix.single i j c` è la matrice con l'elemento $c$ nella posizione $(i, j)$ e $0$ altrove, e `IsIdempotentElem a` afferma $a \cdot a = a$. Dimostra che $E_{11}$ è un idempotente di $M_2(\mathbb{Q})$.

```lean
example : IsIdempotentElem (Matrix.single (0 : Fin 2) (0 : Fin 2) (1 : ℚ)) := by
  sorry
```
:::
