---
title: Progeneratori
source: content/A6-modules/14-morita-equivalence/03-mrt-progenerators.md
source_hash: "73c91208"
translator: agent
reviewed_by: ""
---

Nel @thm:mrt-matrix il modulo $S E_{11}$ di $S = M_n(R)$ fa tutto il lavoro: $E_{11}N$ è $\operatorname{Hom}_S(SE_{11}, N)$.

## Generatori

::: definition def:mrt-generator (Generatore)
Un $R$-modulo sinistro $P$ è un **generatore di una categoria di moduli**, qui di $R\text{-Mod}$, quando $R$ è isomorfo a un addendo diretto di $P^n$ per un certo $n \geq 1$. Allora chiamiamo $P$ un generatore.
:::

::: lean def:mrt-generator
:::

::: lemma lem:mrt-generator (Generatori e quozienti) {lean="none: the three forms of a generator need direct sums of copies of a module and a lift of the unit, a long argument that is not in Lean yet"}
Per un $R$-modulo sinistro $P$ le seguenti condizioni sono equivalenti.

1. $P$ è un generatore.
2. Ogni $R$-modulo sinistro è un quoziente di una somma diretta di copie di $P$.
3. $R$ è un quoziente di $P^n$ per un certo $n \geq 1$.
:::

::: proof
Da 1 segue 3, con la proiezione sull'addendo diretto. Da 3 segue 2: ogni modulo $M$ è un quoziente di un modulo libero $R^{(I)}$, e quindi di $(P^n)^{(I)}$. Se vale 2, esiste un'applicazione suriettiva $g \colon P^{(I)} \to R$. L'elemento $1$ è l'immagine di un elemento con solo un numero finito di componenti non nulle, quindi $g$ ristretta a un opportuno $P^n$ è suriettiva, e vale 3. Se vale 3, l'applicazione suriettiva $P^n \to R$ si spezza, poiché $R$ è proiettivo, e $R$ è un addendo diretto di $P^n$.
:::

Ogni modulo libero non nullo $R^m$ è un generatore. Su $\mathbb{Z}$, un modulo proiettivo finitamente generato è libero per il @thm:proj-pid-free, quindi i generatori proiettivi finitamente generati sono i $\mathbb{Z}^m$ con $m \geq 1$. I moduli $\mathbb{Q}$ e $\mathbb{Z}/2$ non sono generatori, poiché ogni applicazione da $\mathbb{Q}^n$ o $(\mathbb{Z}/2)^n$ a $\mathbb{Z}$ è $0$.

::: definition def:mrt-progenerator (Progeneratore)
Un **progeneratore** è un generatore proiettivo finitamente generato.
:::

::: lean def:mrt-progenerator
:::

## Moduli generati da un idempotente

Sia $e$ un idempotente di $R$. L'ideale sinistro $Re$ è un addendo diretto di $R$, poiché $R = Re \oplus R(1 - e)$, quindi è finitamente generato e proiettivo. L'ideale bilatero $ReR$ è l'insieme delle somme $\sum_i a_i e b_i$. Diciamo che $e$ è **pieno** quando $ReR = R$.

::: proposition prop:mrt-full-idempotent (Il modulo $Re$) {lean="none: this library has stated only part 1, on the maps out of the module"}
Sia $e$ un idempotente di un anello $R$ e $M$ un $R$-modulo sinistro.

1. L'applicazione $f \mapsto f(e)$ è un isomorfismo di gruppi $\operatorname{Hom}_R(Re, M) \to eM$.
2. $\operatorname{End}_R(Re) \cong (eRe)^{\mathrm{op}}$; l'elemento $ebe$ agisce come $x \mapsto xebe$.
3. $Re$ è un generatore esattamente quando $e$ è pieno.
:::

::: proof
1. $f(e) = f(ee) = ef(e)$ appartiene a $eM$. L'applicazione è iniettiva, poiché $f(ae) = af(e)$ per ogni $a$. Per $m \in eM$, l'applicazione $ae \mapsto aem = am$ è ben definita, perché $ae = 0$ implica $aem = 0$, e manda $e$ in $em = m$.

2. Prendiamo $M = Re$ nel punto 1: un endomorfismo $f$ è dato da $x \mapsto xf(e)$ con $f(e) \in eRe$. L'applicazione $f \mapsto f(e)$ manda $f \circ g$ in $g(e)f(e)$, poiché $(f \circ g)(e) = f(g(e)) = g(e)f(e)$. Quindi è un isomorfismo con $(eRe)^{\mathrm{op}}$.

3. Per il punto 1, le applicazioni $Re \to R$ sono del tipo $x \mapsto xc$ con $c \in eR$, quindi l'immagine di ogni applicazione $(Re)^n \to R$ è contenuta in $ReR$. Se $Re$ è un generatore, una di queste applicazioni è suriettiva per il @lem:mrt-generator, quindi $ReR = R$. Viceversa, se $1 = \sum_{i=1}^n a_i e b_i$, allora l'applicazione $(x_i) \mapsto \sum_i x_i e b_i$ da $(Re)^n$ a $R$ manda $(a_1e, \dots, a_ne)$ in $1$. Quindi è suriettiva e $Re$ è un generatore.
:::

::: example ex:mrt-matrix-progenerator (Un idempotente pieno di un anello di matrici)
In $S = M_n(R)$ poniamo $e = E_{11}$. Ogni matrice elementare è $E_{ij} = E_{i1}E_{11}E_{1j}$, e gli $rE_{ij}$ generano $S$, quindi $E_{11}$ è pieno. L'anello $E_{11}SE_{11}$ è l'insieme delle matrici $rE_{11}$, isomorfo a $R$. Quindi $SE_{11}$, le matrici con elementi $0$ fuori dalla prima colonna, è un progeneratore con anello degli endomorfismi $R^{\mathrm{op}}$, e $\operatorname{Hom}_S(SE_{11}, N) \cong E_{11}N$.
:::

::: example ex:mrt-triangular-not-full (Idempotenti di un anello triangolare che non sono pieni)
Sia $\Lambda = T_2(k)$ l'anello delle matrici triangolari superiori $2 \times 2$ su un campo $k$, con base $E_{11}$, $E_{12}$, $E_{22}$. I prodotti non nulli $aE_{11}b$ di elementi della base sono $E_{11}$ ed $E_{11}E_{11}E_{12} = E_{12}$, quindi $\Lambda E_{11}\Lambda = kE_{11} + kE_{12}$. I prodotti non nulli $aE_{22}b$ sono $E_{22}$ ed $E_{12}E_{22}E_{22} = E_{12}$, quindi $\Lambda E_{22}\Lambda = kE_{12} + kE_{22}$. Nessuno dei due ideali contiene $1$. Quindi i moduli proiettivi $\Lambda E_{11} = kE_{11}$ e $\Lambda E_{22} = kE_{12} + kE_{22}$ non sono generatori.
:::

Per $R = M_2(k)$ e $P = RE_{11}$, la @fig:mrt-progenerator mostra $R$ come addendo diretto di $P^n$, qui con $n = 2$.

::: figure fig:mrt-progenerator {fig=a6-mrt-progenerator width=0.9}
Il generatore $P = RE_{11}$ di $R = M_2(k)$, disegnato come insieme di posizioni in una matrice. A sinistra: $P$ è la prima colonna. Al centro: $x \mapsto xE_{12}$ manda $P$ nella seconda colonna $RE_{22}$, ed è iniettiva, quindi $RE_{22} \cong P$. A destra: $R = RE_{11} \oplus RE_{22} \cong P^2$.
:::

::: check chk:mrt-progenerators
1. $\mathbb{Z}/3$ è un generatore su $\mathbb{Z}$? Spiega perché.
2. L'idempotente $E_{22}$ di $M_2(k)$ è pieno?
3. Quanto vale $\operatorname{End}_R(R)$ per la @prop:mrt-full-idempotent con $e = 1$?
:::
